# Dia 2 - Memória virtual, paginação e substituição de páginas

## Sumário

- [Folha de memorização](#dia-02-folha-memorizacao)
- [Modelo mental, páginas, molduras e tradução de endereços](#dia-02-traducao) (seções 1 a 4)
- [TLB, entrada da tabela de páginas e page fault](#dia-02-tlb-page-fault) (seções 4 a 6)
- [Custos, thrashing e localidade](#dia-02-localidade) (seções 7 e 8)
- [Substituição de páginas: FIFO, LRU, Ótimo, Segunda Chance, Relógio e NRU](#dia-02-substituicao) (seções 9 a 16)
- [Simulações e exemplos guiados](#dia-02-simulacoes) (seções 17 a 19)
- [Revisão: erros comuns e perguntas](#dia-02-revisao) (seções 20 e 21)
- [Referências](#dia-02-referencias) (seção 22)

<a id="dia-02-folha-memorizacao"></a>

## Folha de memorização

```text
Página virtual:
  bloco do espaço virtual do processo.

Moldura física:
  bloco da RAM.

Tabela de páginas:
  mapeia página virtual para moldura física.

TLB:
  cache de traduções página virtual -> moldura.
  TLB miss não implica page fault.

Tradução:
  página = endereço virtual // tamanho da página
  deslocamento = endereço virtual % tamanho da página
  endereço físico = moldura * tamanho da página + deslocamento

Bit de presença:
  1 = página na RAM
  0 = página ausente; acesso válido gera page fault

Página válida ausente:
  pode vir de arquivo, swap ou ser criada zerada.

Bit R:
  página referenciada recentemente.

Bit M:
  página modificada.
  Se não houver cópia atualizada, precisa gravar antes de remover.

FIFO:
  remove a página mais antiga.

LRU:
  remove a página usada há mais tempo.

Ótimo:
  remove a página que demorará mais para ser usada novamente.

Segunda Chance:
  FIFO + bit R.

Relógio:
  Segunda Chance em estrutura circular.

NRU:
  usa combinações de R e M.
  melhor vítima: R = 0, M = 0.
  escolhe qualquer página da menor classe não vazia.

Regra de simulação:
  hit não substitui página.
  fault com moldura livre não substitui página.
  fault com memória cheia escolhe vítima.
```

## Objetivo da revisão

Ao final deste estudo, o aluno deve conseguir:

1. Explicar por que sistemas operacionais usam memória virtual.
2. Diferenciar página virtual, moldura física, endereço virtual e endereço físico.
3. Traduzir endereços virtuais usando tabela de páginas.
4. Identificar quando ocorre um page fault.
5. Distinguir TLB miss, page fault e violação de proteção.
6. Interpretar bits importantes de uma entrada da tabela de páginas.
7. Simular FIFO, LRU, algoritmo ótimo, Segunda Chance, Relógio e NRU.

O ponto central não é apenas decorar fórmulas. É construir este modelo mental: cada processo enxerga um espaço virtual próprio; o hardware traduz cada acesso; o sistema operacional define quais páginas estão na RAM e como obter as demais quando forem necessárias.

---

<a id="dia-02-traducao"></a>

## 1. Modelo mental geral

Memória virtual é uma abstração que permite a cada processo enxergar um espaço de endereços próprio, aparentemente contínuo e isolado. O programa não precisa saber onde seus dados estão fisicamente na RAM nem se todas as suas páginas estão carregadas.

Na prática:

- o processo gera endereços virtuais;
- a CPU/MMU traduz esses endereços;
- a tabela de páginas informa o mapeamento;
- a RAM armazena apenas as páginas residentes;
- páginas ausentes podem ser buscadas no executável, em um arquivo mapeado, na área de swap ou podem ser criadas zeradas;
- o sistema operacional trata exceções como page faults.

```mermaid
flowchart LR
    P[Processo] -->|gera| EV[Endereço virtual]
    EV --> MMU[MMU / hardware de tradução]
    MMU --> TP[Tabela de páginas do processo]
    TP -->|página presente| EF[Endereço físico]
    EF --> RAM[Memória RAM]
    TP -->|página ausente| PF[Page fault]
    PF --> SO[Sistema operacional]
    SO --> DISCO[Arquivo, swap ou página nova]
    SO --> RAM
```

Gatilho de prova:

> Se a questão fala no endereço produzido pelo programa, pense em endereço virtual. Se fala na posição real acessada na RAM, pense em endereço físico.

---

## 2. Página virtual, moldura física e tabela de páginas

A paginação divide o espaço virtual e a memória física em blocos de tamanho fixo. Cada espaço virtual é dividido em páginas; a RAM é dividida em molduras.

| Conceito | Onde existe | Papel |
|---|---|---|
| Página virtual | Espaço virtual do processo | Unidade lógica usada pelo programa |
| Moldura física ou frame | Memória RAM | Unidade real onde uma página pode ser carregada |
| Tabela de páginas | Estrutura mantida pelo SO e usada pelo hardware | Mapeia páginas virtuais para molduras físicas |
| Deslocamento | Dentro da página/moldura | Indica a posição interna do dado |

Páginas e molduras têm o mesmo tamanho. Isso permite que qualquer página virtual caiba em qualquer moldura física, sem exigir um bloco contíguo de RAM para o processo inteiro.

Consequência importante:

- a paginação elimina a fragmentação externa da alocação física de páginas;
- ainda pode haver fragmentação interna na última página de uma região alocada;
- a tabela de páginas e a granularidade fixa têm custo de espaço.

```mermaid
flowchart TB
    subgraph V["Espaço virtual do processo P1"]
        VP0["Página virtual 0"]
        VP1["Página virtual 1"]
        VP2["Página virtual 2"]
        VP3["Página virtual 3"]
    end

    subgraph T["Tabela de páginas de P1"]
        E0["VP0 -> frame 3"]
        E1["VP1 -> frame 7"]
        E2["VP2 -> ausente"]
        E3["VP3 -> frame 1"]
    end

    subgraph R["Memória física / RAM"]
        F0["Frame 0"]
        F1["Frame 1: VP3"]
        F2["Frame 2"]
        F3["Frame 3: VP0"]
        F7["Frame 7: VP1"]
    end

    VP0 --> E0 --> F3
    VP1 --> E1 --> F7
    VP2 --> E2
    VP3 --> E3 --> F1
```

Gatilho de prova:

> Página pertence ao espaço virtual do processo. Moldura pertence à memória física.

---

## 3. Tradução de endereços

Um endereço virtual é decomposto em duas partes:

```text
endereço virtual = [número da página virtual | deslocamento]
endereço virtual = número da página * tamanho da página + deslocamento
```

As fórmulas que precisam estar automáticas são:

```text
número da página = endereço virtual // tamanho da página
deslocamento = endereço virtual % tamanho da página
endereço físico = moldura * tamanho da página + deslocamento
```

O deslocamento não muda na tradução. Página e moldura têm o mesmo tamanho, portanto ele continua apontando para a mesma posição interna, agora dentro da moldura física.

```mermaid
flowchart TD
    A[Endereço virtual] --> B[Dividir pelo tamanho da página]
    B --> C["Página virtual = divisão inteira"]
    B --> D["Deslocamento = resto"]
    C --> E[Consultar tabela de páginas]
    E --> F{Página presente?}
    F -->|Sim| G[Obter número da moldura]
    G --> H["Endereço físico = moldura * tamanho da página + deslocamento"]
    F -->|Não| I[Gerar page fault]
```

Exemplo:

```text
endereço virtual = 2500
tamanho da página = 1024 bytes

número da página = 2500 // 1024 = 2
deslocamento = 2500 % 1024 = 452
```

Se a página 2 estiver na moldura 7:

```text
endereço físico = 7 * 1024 + 452
endereço físico = 7620
```

Gatilhos de prova:

- Divisão inteira encontra a página.
- Resto da divisão encontra o deslocamento.
- O deslocamento não é traduzido.
- A tabela de páginas traduz página virtual em moldura física, não o endereço inteiro diretamente.

---

<a id="dia-02-tlb-page-fault"></a>

## 4. Visão por bits

Quando o tamanho da página é uma potência de 2, a separação entre página e deslocamento também pode ser pensada em bits.

Exemplo:

```text
tamanho da página = 4096 bytes = 2^12
```

Logo:

- os 12 bits menos significativos representam o deslocamento;
- os bits restantes representam o número da página virtual.

```mermaid
flowchart LR
    VA["Endereço virtual"] --> VPN["Bits mais altos: número da página virtual"]
    VA --> OFF["Bits mais baixos: deslocamento"]
    VPN --> TP["Índice na tabela de páginas"]
    TP --> PFN["Número da moldura física"]
    PFN --> PA["Endereço físico"]
    OFF --> PA
```

Gatilho de prova:

> Se a página tem tamanho 2^n, então o deslocamento usa n bits.

### TLB: cache de traduções

A **TLB** (*Translation Lookaside Buffer*) é uma pequena cache na MMU que guarda traduções recentes de página virtual para moldura física, normalmente também com as permissões associadas. Ela existe porque consultar a tabela de páginas em memória a cada acesso seria caro.

```mermaid
flowchart TD
    A[Endereço virtual] --> B{Há tradução na TLB?}
    B -->|TLB hit| C[Obtém moldura e permissões da TLB]
    B -->|TLB miss| D[Consulta a tabela de páginas]
    D --> E{Página presente e acesso permitido?}
    E -->|Sim| F[Atualiza TLB e obtém moldura]
    E -->|Não presente| G[Page fault]
    E -->|Proteção negada| H[Exceção de proteção]
    C --> I[Combina moldura e deslocamento]
    F --> I
```

Não confunda:

| Evento | O que significa | A página está necessariamente ausente? |
|---|---|---|
| TLB hit | A tradução estava na cache da MMU | Não |
| TLB miss | A tradução não estava na TLB; a tabela de páginas ainda será consultada | Não |
| Page fault | O acesso é legal, mas a página não está residente | Sim |
| Falha de proteção | A página ou região não permite aquele acesso | Não necessariamente |

> TLB miss não é page fault. Um TLB miss pode terminar com a página presente e acesso normal à RAM.

---

## 5. Entrada da tabela de páginas

Uma entrada da tabela de páginas (*page-table entry*, PTE) não guarda apenas o número da moldura. Seus campos exatos dependem da arquitetura, mas normalmente ela também contém informações de residência, proteção e uso recente.

| Campo | Significado | Como interpretar em prova |
|---|---|---|
| Moldura / frame | Onde a página está na RAM | Usada para calcular o endereço físico |
| Bit de presença | Indica se a página está residente na RAM | P = 0 em um acesso legal gera page fault |
| Bits de proteção | Controlam leitura, escrita e execução | Acesso proibido gera exceção |
| Bit R ou A | Página foi referenciada/acessada recentemente | Usado por Segunda Chance, Relógio e NRU; o SO o limpa periodicamente quando necessário |
| Bit M ou D | Página foi modificada (*dirty*) | Ao remover, pode exigir escrita no armazenamento de origem |
| Bit válido | Indica se a página pertence ao espaço virtual válido do processo | Acesso inválido tende a ser erro do programa |

```mermaid
flowchart LR
    PTE["Entrada da tabela de páginas"]
    PTE --> PFN["Moldura física"]
    PTE --> P["Presença: está na RAM?"]
    PTE --> PROT["Proteção: R/W/X"]
    PTE --> R["R: referenciada?"]
    PTE --> M["M: modificada?"]
    PTE --> V["Válida: pertence ao processo?"]
```

Diferenças importantes:

- Página válida e ausente: o acesso pode ser atendido pelo SO. A página pode vir de um arquivo, do swap ou ser criada zerada.
- Página inválida: o processo tentou acessar algo que não pertence a ele; isso tende a ser erro de programação ou violação de proteção.
- Página presente, mas sem permissão: não é page fault de paginação sob demanda; é uma falha de proteção, por exemplo, escrita em página somente leitura.

O bit M não significa que toda remoção sempre escreve no swap. Uma página limpa que possui cópia atualizada em seu arquivo de origem pode ser descartada e relida depois. Uma página modificada sem cópia atualizada precisa ser gravada antes de reutilizar sua moldura.

Gatilho de prova:

> Page fault por ausência não é necessariamente erro fatal. Acesso inválido ou violação de proteção normalmente não é resolvido carregando uma página.

---

## 6. Page fault

Um page fault de paginação sob demanda ocorre quando o processo faz um acesso válido a uma página que não está presente na RAM. Ele é uma exceção normal do mecanismo de memória virtual, não necessariamente um erro do programa.

Sequência típica:

1. O processo executa uma instrução que acessa memória.
2. A CPU gera um endereço virtual.
3. A MMU consulta a tabela de páginas.
4. A entrada indica que a página não está residente.
5. O hardware gera uma exceção para o sistema operacional.
6. O tratador confirma que o endereço e a operação são válidos; caso contrário, encerra ou sinaliza o processo.
7. O SO identifica a origem da página: arquivo executável, arquivo mapeado, swap ou uma página nova preenchida com zero.
8. O SO escolhe uma moldura livre ou uma vítima para remoção.
9. Se a vítima estiver modificada e não tiver cópia atualizada no armazenamento, ela é gravada antes da reutilização.
10. A página solicitada é carregada ou criada na moldura.
11. A tabela de páginas e, quando aplicável, a TLB são atualizadas.
12. A instrução que causou o fault é reiniciada.

```mermaid
flowchart TD
    A[Processo acessa memória] --> B[MMU consulta tabela de páginas]
    B --> C{Presença = 1?}
    C -->|Sim| D[Traduz e acessa RAM]
    C -->|Não| E[Page fault]
    E --> F[SO valida o acesso e identifica a origem]
    F --> G{Há moldura livre?}
    G -->|Sim| H[Carrega ou cria a página]
    G -->|Não| I[Escolhe página vítima]
    I --> J{Vítima precisa ser gravada?}
    J -->|Sim| K[Grava a vítima]
    J -->|Não| L[Reutiliza a moldura]
    K --> H
    L --> H
    H --> M[Atualiza PTE e TLB]
    M --> N[Reinicia a instrução]
```

Gatilhos de prova:

- Page fault acontece antes do cálculo final do endereço físico.
- Substituição só é necessária se não houver moldura livre.
- Página modificada costuma custar mais para remover porque pode exigir escrita no armazenamento.

---

<a id="dia-02-localidade"></a>

## 7. O custo da memória virtual

Memória virtual melhora isolamento, flexibilidade e uso da RAM, mas tem custos.

Custos principais:

- a tradução de endereço precisa acontecer a cada acesso à memória; a TLB reduz esse custo quando há hit;
- tabelas de páginas podem ocupar espaço significativo;
- page faults são caros porque envolvem o sistema operacional e, em geral, E/S no armazenamento;
- uma política ruim de substituição pode causar muitos faults.

O tamanho da página é uma escolha de compromisso:

| Páginas menores | Páginas maiores |
|---|---|
| Menor fragmentação interna e leitura de menos dados desnecessários | Menos entradas na tabela de páginas e melhor aproveitamento de acesso sequencial |
| Tabelas de páginas maiores e mais metadados | Maior fragmentação interna e mais dados trazidos sem uso em acessos esparsos |

Modelo crítico:

```mermaid
flowchart LR
    MV[Memória virtual] --> B1[Isolamento entre processos]
    MV --> B2[Espaço virtual maior e mais conveniente]
    MV --> B3[Uso sob demanda da RAM]
    MV --> C1[Custo de tradução]
    MV --> C2[Custo de armazenar tabelas]
    MV --> C3[Custo alto de page fault]
    MV --> C4[Risco de thrashing]
```

Thrashing ocorre quando o sistema passa tempo demais carregando e removendo páginas, e tempo de menos executando trabalho útil. Em geral, isso acontece quando o conjunto de trabalho (*working set*), isto é, as páginas que os processos usam ativamente em um intervalo, não cabe nas molduras disponíveis.

Gatilho de prova:

> Memória virtual não torna a RAM infinita. Ela cria uma abstração útil, mas desempenho depende de localidade e boa substituição.

---

## 8. Localidade: a hipótese por trás dos algoritmos

Os algoritmos de substituição tentam adivinhar quais páginas serão usadas no futuro.

Eles se apoiam no princípio da localidade:

- localidade temporal: se uma página foi usada recentemente, pode ser usada novamente em breve;
- localidade espacial: se um endereço foi acessado, endereços próximos podem ser acessados em breve.

```mermaid
mindmap
  root((Localidade))
    Temporal
      "Uso recente sugere uso futuro"
      "Base do LRU, Segunda Chance e Relógio"
    Espacial
      "Endereços próximos tendem a ser acessados"
      "Justifica trazer blocos/páginas inteiras"
    Falhas da heurística
      "Acesso aleatório reduz previsibilidade"
      "Varredura sequencial pode prejudicar LRU e FIFO"
```

Gatilho de prova:

> LRU não é mágico. Ele é uma heurística: usa o passado como aproximação do futuro.

---

<a id="dia-02-substituicao"></a>

## 9. Substituição de páginas

Quando ocorre page fault e não há moldura livre, o sistema precisa escolher uma página vítima. Essa escolha é feita por um algoritmo de substituição.

O objetivo é reduzir o número de page faults e de escritas no armazenamento. O algoritmo só escolhe uma vítima em um fault quando não há moldura livre.

```mermaid
flowchart TD
    A[Page fault com RAM cheia] --> B[Escolher uma vítima]
    B --> C{Critério do algoritmo}
    C --> FIFO[FIFO: mais antiga]
    C --> LRU[LRU: usada há mais tempo]
    C --> OPT[Ótimo: uso mais distante no futuro]
    C --> SC[Segunda Chance / Relógio: usa bit R]
    C --> NRU[NRU: usa bits R e M]
    FIFO --> E[Remove ou grava se M = 1]
    LRU --> E
    OPT --> E
    SC --> E
    NRU --> E
```

---

## 10. FIFO

FIFO significa First-In, First-Out.

Regra:

```text
Remove a página que entrou há mais tempo na memória.
```

Vantagem:

- é simples de implementar.

Problema:

- não considera se a página foi usada recentemente;
- pode remover uma página importante apenas porque ela é antiga;
- pode sofrer anomalia de Belady, em que aumentar o número de molduras piora o número de faults em certas sequências.

FIFO não é um algoritmo de pilha: o conjunto de páginas mantido com `n` molduras não precisa estar contido no conjunto mantido com `n + 1`. Por isso a anomalia de Belady é possível.

```mermaid
flowchart LR
    A["Entrada mais antiga"] --> B["Página 2"]
    B --> C["Página 5"]
    C --> D["Página 1"]
    D --> E["Entrada mais recente"]
    A -. vítima FIFO .-> B
```

Gatilho de prova:

> FIFO olha para a ordem de chegada, não para o último uso.

---

## 11. LRU

LRU significa Least Recently Used.

Regra:

```text
Remove a página que está há mais tempo sem ser usada.
```

Vantagem:

- aproveita localidade temporal;
- costuma ter melhor desempenho que FIFO em cargas com repetição de acesso.

Problema:

- LRU exato é caro, pois exigiria atualizar histórico a cada acesso à memória;
- na prática, sistemas usam aproximações.

Em uma simulação, um hit também atualiza a recência: a página acessada passa a ser a mais recente. LRU, assim como o algoritmo ótimo, é um algoritmo de pilha e não sofre anomalia de Belady.

```mermaid
flowchart LR
    A["Passado distante"] --> P2["Página 2"]
    P2 --> P5["Página 5"]
    P5 --> P1["Página 1"]
    P1 --> B["Agora"]
    A -. vítima LRU .-> P2
```

Gatilho de prova:

> LRU olha para trás: qual página não é usada há mais tempo?

---

## 12. Algoritmo ótimo

Regra:

```text
Remove a página cujo próximo uso está mais distante no futuro.
```

Se uma página não aparecer novamente na sequência, seu próximo uso é considerado infinito: ela é a melhor vítima possível.

Vantagem:

- produz o menor número possível de page faults para uma sequência conhecida.

Problema:

- não é implementável em um sistema real, pois exige conhecer o futuro.

Uso:

- serve como limite teórico;
- permite comparar se FIFO, LRU ou outro algoritmo estão próximos do melhor possível.

```mermaid
flowchart LR
    A["Agora"] --> P1["Página 1 usada em breve"]
    P1 --> P5["Página 5 usada depois"]
    P5 --> P2["Página 2 usada muito depois"]
    P2 -. vítima ótima .-> X["Remover página 2"]
```

Gatilho de prova:

> Ótimo olha para o futuro. LRU olha para o passado. FIFO olha para a entrada.

---

## 13. Segunda Chance

Segunda Chance é uma melhoria do FIFO usando o bit R.

Regra:

- se a página mais antiga tem R = 0, ela pode ser removida;
- se tem R = 1, ela recebe uma segunda chance;
- o sistema zera R e move a página para o fim da fila.

Se todas as páginas tiverem `R = 1`, uma passagem zera todos os bits; na passagem seguinte, a primeira página examinada com `R = 0` será escolhida. Em exercícios, acompanhe sempre a ordem da fila e os bits R.

```mermaid
flowchart TD
    A[Ver página mais antiga] --> B{R = 1?}
    B -->|Sim| C[Zera R]
    C --> D[Move para o fim da fila]
    D --> A
    B -->|Não| E[Remove a página]
```

Gatilho de prova:

> Segunda Chance é FIFO com uma proteção para páginas usadas recentemente.

---

## 14. Relógio

Relógio é uma implementação eficiente da Segunda Chance.

Ideia:

- as páginas ficam em uma lista circular;
- um ponteiro, chamado ponteiro do relógio, examina uma página por vez;
- se R = 1, zera R e avança;
- se R = 0, escolhe a página como vítima.

Depois de substituir a vítima, a nova página normalmente entra com `R = 1` e o ponteiro avança para a próxima posição. Para simular Relógio, registre a posição do ponteiro; a ordem visual das molduras não muda.

```mermaid
flowchart LR
    P0["P0 R=1"] --> P1["P1 R=0"]
    P1 --> P2["P2 R=1"]
    P2 --> P3["P3 R=0"]
    P3 --> P0
    HAND["ponteiro"] -. aponta .-> P0
    P1 -. primeira vítima possível .-> V["Vítima"]
```

Gatilho de prova:

> Relógio é Segunda Chance com estrutura circular e ponteiro.

---

## 15. NRU

NRU significa Not Recently Used.

Ele usa os bits R e M para classificar páginas em grupos. A ideia é preferir remover páginas que não foram usadas recentemente e que não foram modificadas. O SO limpa os bits R periodicamente para que “recentemente” tenha uma janela de tempo definida.

| Classe | R | M | Interpretação | Preferência de remoção |
|---|---:|---:|---|---|
| 0 | 0 | 0 | Não usada recentemente e limpa | Melhor vítima |
| 1 | 0 | 1 | Não usada recentemente, mas modificada | Boa, mas exige escrita |
| 2 | 1 | 0 | Usada recentemente e limpa | Evitar se possível |
| 3 | 1 | 1 | Usada recentemente e modificada | Pior vítima |

NRU escolhe uma página arbitrária dentro da classe não vazia de menor número. Portanto, duas respostas podem escolher vítimas diferentes e ainda estarem corretas se pertencerem à mesma melhor classe disponível.

```mermaid
flowchart TB
    A[Escolher vítima com NRU] --> C0["Classe 0: R=0, M=0<br/>não recente e limpa<br/>melhor vítima"]
    A --> C1["Classe 1: R=0, M=1<br/>não recente e modificada<br/>exige escrita"]
    A --> C2["Classe 2: R=1, M=0<br/>recente e limpa<br/>evitar se possível"]
    A --> C3["Classe 3: R=1, M=1<br/>recente e modificada<br/>pior vítima"]
    C0 --> P[Prioridade mais alta de remoção]
    C1 --> P
    C2 --> Q[Prioridade menor]
    C3 --> Q
```

Gatilho de prova:

> A melhor vítima é R = 0 e M = 0: não foi usada recentemente e não precisa ser gravada no disco.

---

## 16. Comparação entre algoritmos

| Algoritmo | Olha para | Critério | Implementável? | Comentário crítico |
|---|---|---|---|---|
| FIFO | Ordem de chegada | Remove a mais antiga | Sim | Simples, mas ignora uso recente |
| LRU | Passado | Remove a menos recentemente usada | Parcialmente, geralmente aproximado | Bom quando há localidade temporal |
| Ótimo | Futuro | Remove a que será usada mais tarde | Não, na prática | Referência teórica |
| Segunda Chance | Ordem + bit R | Poupa quem foi referenciado | Sim | Aproxima LRU com baixo custo |
| Relógio | Ordem circular + bit R | Varre até achar R = 0 | Sim | Implementação prática da Segunda Chance |
| NRU | Bits R e M | Prefere páginas não recentes e limpas | Sim | Considera custo de escrita no disco |

Para a prova, use a estrutura de estado compatível com cada algoritmo:

| Algoritmo | Estado que deve ser anotado |
|---|---|
| FIFO | Fila da mais antiga para a mais nova |
| LRU | Ordem da menos recentemente usada para a mais recente |
| Ótimo | Próxima ocorrência futura de cada página residente |
| Segunda Chance | Fila FIFO e bit R de cada página |
| Relógio | Conteúdo das molduras, bit R e posição do ponteiro |
| NRU | Bits R e M e a menor classe não vazia |

Mapa mental:

```mermaid
mindmap
  root((Substituição de páginas))
    FIFO
      "Mais antiga sai"
      "Simples"
      "Pode remover página útil"
    LRU
      "Menos recente sai"
      "Usa histórico"
      "Caro se exato"
    Ótimo
      "Uso mais distante no futuro sai"
      "Menor número de faults"
      "Não implementável na prática"
    Segunda Chance
      "FIFO + bit R"
      "R=1 recebe segunda chance"
    Relógio
      "Lista circular"
      "Ponteiro zera R e avança"
    NRU
      "Usa R e M"
      "Prefere R=0 M=0"
```

---

<a id="dia-02-simulacoes"></a>

## 17. Como simular em prova

Em questões com sequência de referências, use sempre o mesmo ritual:

1. Anote o número de molduras disponíveis.
2. Percorra a sequência da esquerda para a direita.
3. Para cada página, verifique se ela já está na memória.
4. Se estiver, marque hit.
5. Se não estiver, marque page fault.
6. Se houver espaço livre, carregue a página.
7. Se a memória estiver cheia, aplique o algoritmo.
8. Atualize a estrutura auxiliar do algoritmo, inclusive em hit quando o algoritmo exigir.
9. Conte os faults no final.

```mermaid
flowchart TD
    A[Próxima referência] --> B{Página está na memória?}
    B -->|Sim| C[Hit]
    C --> D[Atualizar estado do algoritmo se necessário]
    B -->|Não| E[Page fault]
    E --> F{Há moldura livre?}
    F -->|Sim| G[Carregar página]
    F -->|Não| H[Escolher vítima]
    H --> I[Remover vítima]
    I --> G
    G --> D
    D --> J{Há próxima referência?}
    J -->|Sim| A
    J -->|Não| K[Somar faults]
```

Gatilho de prova:

> Não há substituição em hit. Substituição só acontece em page fault com memória cheia.

Convenções que evitam erro de correção:

- Declare a ordem que sua tabela usa, por exemplo, “FIFO: mais antiga -> mais nova”.
- Em LRU, o acesso que dá hit muda a ordem de recência.
- Em Segunda Chance e Relógio, informe quando os bits R são zerados e para onde o ponteiro avança.
- Em NRU, informe se a questão determina quando R é reiniciado; sem essa informação, mantenha os bits fornecidos no enunciado.

---

## 18. Exemplo guiado de tradução

Considere:

```text
tamanho da página = 1000 bytes
endereço virtual = 3456
tabela de páginas:
  página 0 -> presente, moldura 4
  página 1 -> presente, moldura 8
  página 2 -> válida, ausente
  página 3 -> presente, moldura 6
```

Passo 1:

```text
número da página = 3456 // 1000 = 3
```

Passo 2:

```text
deslocamento = 3456 % 1000 = 456
```

Passo 3: verificar presença e obter a moldura.

```text
página 3 está presente -> moldura 6
```

Passo 4:

```text
endereço físico = 6 * 1000 + 456 = 6456
```

Conclusão:

```text
endereço virtual 3456 -> endereço físico 6456
```

Agora, se o endereço virtual fosse 2456:

```text
número da página = 2456 // 1000 = 2
deslocamento = 2456 % 1000 = 456
```

Como a página 2 é válida, mas está ausente, ocorre page fault. O endereço físico só poderá ser calculado depois que o SO tornar a página residente.

---

## 19. Exemplo curto de substituição

Considere 3 molduras e a sequência:

```text
1, 2, 3, 1, 4, 1, 2, 5
```

### FIFO

Na coluna de memória, a ordem é **mais antiga -> mais nova**.

| Acesso | Memória após acesso | Resultado | Vítima |
|---:|---|---|---|
| 1 | 1 | Fault | - |
| 2 | 1, 2 | Fault | - |
| 3 | 1, 2, 3 | Fault | - |
| 1 | 1, 2, 3 | Hit | - |
| 4 | 2, 3, 4 | Fault | 1 |
| 1 | 3, 4, 1 | Fault | 2 |
| 2 | 4, 1, 2 | Fault | 3 |
| 5 | 1, 2, 5 | Fault | 4 |

Total FIFO:

```text
7 page faults
```

### LRU

Na coluna de memória, a ordem é **menos recentemente usada -> mais recentemente usada**. Por isso ela muda também nos hits.

| Acesso | Memória após acesso | Resultado | Vítima |
|---:|---|---|---|
| 1 | 1 | Fault | - |
| 2 | 1, 2 | Fault | - |
| 3 | 1, 2, 3 | Fault | - |
| 1 | 2, 3, 1 | Hit | - |
| 4 | 3, 1, 4 | Fault | 2 |
| 1 | 3, 4, 1 | Hit | - |
| 2 | 4, 1, 2 | Fault | 3 |
| 5 | 1, 2, 5 | Fault | 4 |

Total LRU:

```text
6 page faults
```

Observe a diferença crítica:

- FIFO removeu a página 1 no acesso à página 4 porque ela era a mais antiga.
- LRU manteve a página 1 porque ela tinha sido usada recentemente.

---

<a id="dia-02-revisao"></a>

## 20. Erros comuns em prova

1. Confundir página virtual com moldura física.
2. Trocar o deslocamento durante a tradução.
3. Usar divisão real em vez de divisão inteira.
4. Calcular o endereço físico antes de verificar o bit de presença.
5. Tratar todo page fault como erro fatal.
6. Substituir página em caso de hit.
7. Aplicar FIFO usando "menos usada" em vez de "mais antiga".
8. Aplicar LRU olhando para o futuro.
9. Aplicar ótimo olhando para o passado.
10. Ignorar que uma vítima modificada sem cópia atualizada precisa ser gravada antes da remoção.
11. Ignorar que bits de proteção podem gerar exceção mesmo com a página presente.
12. Não atualizar o estado do algoritmo após hits, especialmente em LRU.
13. Confundir TLB miss com page fault.
14. Assumir que toda página ausente vem obrigatoriamente do swap.
15. Em Relógio, esquecer de avançar o ponteiro ou de zerar R antes de continuar a varredura.
16. Em NRU, escolher uma página de classe maior quando existe uma página em classe menor.

---

## 21. Perguntas de pensamento crítico

Use estas perguntas para testar se o modelo mental está sólido:

1. Por que o deslocamento não muda durante a tradução?
2. Por que uma página modificada é mais cara de remover?
3. Por que o algoritmo ótimo não é usado diretamente em sistemas reais?
4. Em qual tipo de sequência FIFO pode se comportar mal?
5. Por que LRU pode ser melhor que FIFO quando há localidade temporal?
6. Por que LRU exato é difícil de implementar em hardware/software?
7. O que muda entre uma página ausente válida e uma página inválida?
8. Por que page fault é muito mais caro que um acesso normal à RAM?
9. Por que Segunda Chance e Relógio são aproximações práticas de LRU?
10. Como o aumento da memória pode não melhorar FIFO em alguns casos?
11. Qual é a diferença entre TLB miss e page fault?
12. Por que paginação elimina fragmentação externa, mas não a interna?
13. Quais são as possíveis origens de uma página válida que está ausente?
14. Por que duas vítimas NRU distintas podem estar corretas na mesma questão?

---

<a id="dia-02-referencias"></a>

## 22. Referências usadas e recomendadas

- Tanenbaum, Andrew S.; Bos, Herbert. *Sistemas Operacionais Modernos*, capítulo 3, seções 3.3 e 3.4.
- Maziero/UFPR - Paginação em disco: https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-17.pdf
- Maziero/UFPR - Tópicos em gestão de memória: https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-18.pdf
- UIC - Virtual Memory: https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/9_VirtualMemory.html
- MIT 6.S081 - Page Tables: https://youtu.be/f1Hpjty3TT8
- MIT OCW - Virtual Memory: https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec4_notes/
- MIT OCW - Page Table Translation: https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec4_handout/
- Berkeley CS162 - Virtual Memory 2: https://cs162.org/static/lectures/15-1up.pdf
- Berkeley CS162 - Virtual Memory 3: https://cs162.org/static/lectures/16-1up.pdf
- OSTEP - Address Translation: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-mechanism.pdf
- OSTEP - Introduction to Paging: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf
- OSTEP - Swapping: Mechanisms: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys.pdf
- OSTEP - Swapping: Policies: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf
