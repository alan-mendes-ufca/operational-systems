# Dia 1 - Gerenciamento de memória: base, proteção e alocação

## Objetivo da revisão

Ao final deste estudo, o aluno deve conseguir:

1. Explicar por que a RAM precisa ser gerenciada pelo sistema operacional.
2. Diferenciar endereço lógico/virtual de endereço físico.
3. Usar registradores base e limite para traduzir e validar acessos.
4. Explicar ligação de endereços em compilação, carga e execução.
5. Comparar partições fixas e alocação contígua dinâmica.
6. Diferenciar mapa de bits, lista encadeada e Quick Fit para controlar memória livre.
7. Aplicar First Fit, Best Fit e Worst Fit.
8. Diferenciar fragmentação externa, fragmentação interna, coalescência e compactação.
9. Explicar o papel e o alto custo do swapping.

O modelo mental central é este:

> A RAM é um recurso físico compartilhado. Cada processo deve enxergar apenas sua própria área lógica; o hardware traduz e valida acessos, enquanto o SO escolhe onde cada processo fica e como reaproveitar regiões livres.

---

## 1. Por que gerenciar memória?

A CPU só executa instruções e manipula dados que estão em registradores, cache ou memória principal. A RAM é rápida em comparação ao armazenamento persistente, mas é limitada, volátil e compartilhada por kernel, processos e dispositivos de E/S.

Sem gerenciamento, dois programas poderiam usar os mesmos endereços físicos e destruir código ou dados um do outro. Um programa também poderia ler dados privados, alterar o kernel ou acessar uma região que não lhe pertence.

O gerenciador de memória precisa equilibrar objetivos que podem entrar em conflito:

| Objetivo | Pergunta que o SO responde |
|---|---|
| Proteção | Um processo pode acessar esta região? |
| Isolamento | Como processos com endereços lógicos iguais não colidem? |
| Alocação | Onde cabe um novo processo ou uma nova região? |
| Liberação | Como a memória volta a ficar disponível? |
| Reutilização | Como regiões livres pequenas viram uma região útil? |
| Eficiência | Como reduzir desperdício e tempo de busca? |

```mermaid
flowchart LR
    P1[Processo A] -->|endereço lógico 100| MMU[MMU]
    P2[Processo B] -->|endereço lógico 100| MMU
    MMU -->|tradução e validação| RAM[Memória física]
    SO[Sistema operacional] -->|configura regras| MMU
    SO -->|aloca e libera regiões| RAM
```

Gatilho de prova:

> “Mesmo endereço” não implica “mesma posição na RAM”. O endereço gerado pelo processo é lógico; a posição efetivamente acessada é física.

---

## 2. Espaço de endereçamento e proteção

Cada processo trabalha em seu próprio **espaço de endereçamento lógico**. Ele pode começar em zero e conter código, dados, heap e pilha sem conhecer a posição real desses elementos na RAM.

| Conceito | Definição |
|---|---|
| Endereço lógico ou virtual | endereço produzido pela CPU durante a execução do processo |
| Endereço físico | posição efetiva na RAM |
| Espaço lógico | conjunto de endereços que o processo pode tentar usar |
| Espaço físico | conjunto de posições reais da memória RAM |
| MMU | unidade de hardware que traduz e verifica acessos |

Em uma máquina sem abstração, um programa precisaria conhecer seu endereço físico. Isso impede realocação fácil e torna perigoso executar vários programas ao mesmo tempo. A abstração de endereços permite que processos usem a mesma visão lógica sem disputar a mesma região física.

```mermaid
flowchart TB
    subgraph LA[Espaço lógico do processo A]
        A0[0]
        A1[100]
        A2[4999]
    end
    subgraph LB[Espaço lógico do processo B]
        B0[0]
        B1[100]
        B2[4999]
    end
    subgraph RAM[Memória física]
        R1[Base de A: 12000]
        R2[Base de B: 30000]
    end
    A1 -->|+ 12000| R1
    B1 -->|+ 30000| R2
```

---

## 3. Registradores base e limite

O mecanismo mais simples de relocação e proteção usa dois registradores controlados pelo kernel:

- **Base** ou registrador de relocação: primeiro endereço físico permitido ao processo.
- **Limite**: tamanho da região lógica válida do processo.

Para um endereço lógico `L`, a regra é:

```text
se 0 <= L < limite:
    endereço físico = base + L
senão:
    gera exceção de proteção
```

Exemplo:

```text
base = 12000
limite = 5000
```

| Endereço lógico solicitado | Teste | Resultado |
|---:|---|---|
| 0 | 0 < 5000 | físico 12000 |
| 234 | 234 < 5000 | físico 12234 |
| 4999 | 4999 < 5000 | físico 16999 |
| 5000 | 5000 não é menor que 5000 | exceção; não há acesso à RAM |

```mermaid
flowchart TD
    A[CPU gera endereço lógico L] --> B{0 <= L < limite?}
    B -->|Sim| C[Somar base + L]
    C --> D[Acessar endereço físico]
    B -->|Não| E[Exceção de proteção]
```

### Por que base e limite protegem?

Se o processo A usa base 12000 e limite 5000, ele só alcança os endereços físicos de 12000 a 16999. Mesmo que ele tente gerar um grande valor lógico para alcançar a região do processo B, a comparação com o limite falha antes da soma e do acesso físico.

Condições essenciais:

- a verificação deve ocorrer em **todo** acesso de modo usuário;
- somente código privilegiado pode alterar base e limite;
- em uma troca de processo, o kernel carrega os registradores do processo que passará a executar.

> Base sem limite permite que o processo some deslocamentos arbitrariamente grandes. Limite sem base não permite realocação. Proteção exige ambos no modelo contíguo simples.

---

## 4. Quando um endereço recebe valor físico?

O nome de uma variável no código-fonte passa por mais de uma transformação antes de chegar à RAM. Essa associação entre uma referência e uma posição é chamada de **ligação de endereços** (*address binding*).

| Momento da ligação | Como funciona | Consequência |
|---|---|---|
| Tempo de compilação | compilador gera endereços físicos absolutos | se a posição mudar, o programa precisa ser recompilado |
| Tempo de carga | compilador gera código relocável; carregador escolhe base ao iniciar | pode mudar de posição entre execuções, mas não durante a execução |
| Tempo de execução | hardware/MMU traduz cada acesso enquanto o processo executa | o processo pode ser realocado durante a vida; exige suporte de hardware |

```mermaid
flowchart LR
    SRC[Código-fonte: variável x] --> COMP[Compilador]
    COMP --> OBJ[Código objeto]
    OBJ --> LOAD[Carregador]
    LOAD --> PROC[Processo em execução]
    PROC --> MMU[MMU]
    MMU --> PA[Endereço físico]
```

Em ligação em tempo de execução, o programa usa apenas endereços lógicos. A MMU aplica a base atual e a validação. Essa ideia prepara o terreno para paginação: no Dia 2, em vez de uma única base para o processo inteiro, há mapeamentos por página.

### Exemplo de realocação

Considere que o mesmo programa usa endereço lógico `800`.

```text
execução 1: base = 4000  -> físico = 4800
execução 2: base = 26000 -> físico = 26800
```

O código do programa não muda. Apenas o valor configurado pelo kernel na MMU é diferente.

Gatilho de prova:

> Compilação escolhe instruções; carga pode escolher uma posição; execução traduz acessos dinamicamente.

---

## 5. Alocação contígua

Na alocação contígua, cada processo ocupa um único intervalo contínuo de memória física. É o modelo natural para base e limite: um valor de base identifica o começo, e o limite define o tamanho do único intervalo.

```mermaid
flowchart LR
    K[Kernel] --- A[Processo A] --- H1[Livre] --- B[Processo B] --- H2[Livre] --- C[Processo C]
```

Uma região livre é frequentemente chamada de **buraco** (*hole*). Para admitir um processo de tamanho `S`, o SO precisa encontrar um buraco contíguo de tamanho pelo menos `S`.

### Partições fixas

Uma forma antiga de alocação contígua divide a memória em partições pré-definidas.

| Vantagem | Limitação |
|---|---|
| Simples de implementar e controlar | limita o número de processos simultâneos |
| Não precisa procurar tamanhos variáveis | um processo não pode exceder o tamanho da partição |
| Pode reservar regiões previsíveis | causa fragmentação interna se o processo for menor que a partição |

### Partições variáveis

Na alocação dinâmica, o SO cria uma região com o tamanho solicitado a partir de um buraco livre. Isso reduz desperdício dentro de uma partição fixa, mas cria buracos de tamanhos variados entre processos e, portanto, fragmentação externa.

```text
Antes de alocar 30 MB:
[Processo A 40][Livre 70][Processo B 25]

Depois de alocar 30 MB:
[Processo A 40][Novo processo 30][Livre 40][Processo B 25]
```

---

## 6. Como registrar memória livre

O SO precisa saber quais partes da RAM estão livres e quais estão ocupadas. Duas representações clássicas são mapa de bits e lista encadeada.

### Mapa de bits

O mapa divide a memória em unidades de alocação e usa um bit por unidade. A convenção pode ser `0 = livre, 1 = ocupado` ou o inverso; a questão deve informar ou o aluno deve declarar a convenção.

```text
Unidades:  0 1 2 3 4 5 6 7 8 9 10 11
Mapa:      1 1 0 0 0 1 1 0 0 1  1  0
```

Nesse exemplo, há um intervalo livre de três unidades nas posições 2 a 4.

| Aspecto | Mapa de bits |
|---|---|
| Espaço de controle | 1 bit por unidade de alocação |
| Busca por espaço | pode exigir varredura para encontrar sequência contígua de bits livres |
| Granularidade | unidade menor reduz desperdício, mas aumenta o mapa |
| Vantagem | estrutura simples e representação direta de todas as unidades |
| Limitação | localizar rapidamente um intervalo grande pode ser custoso |

### Lista encadeada de regiões

Uma lista mantém entradas para regiões ocupadas e livres, normalmente ordenadas por endereço. Cada nó registra pelo menos início, tamanho e estado.

```text
[Processo A, início 0, tamanho 20]
        -> [Livre, início 20, tamanho 15]
        -> [Processo B, início 35, tamanho 30]
        -> [Livre, início 65, tamanho 25]
```

| Aspecto | Lista encadeada |
|---|---|
| Espaço de controle | um nó por região, não por unidade mínima |
| Busca por espaço | percorre regiões livres conforme a política escolhida |
| Liberação | pode fundir nós livres vizinhos se a lista estiver por endereço |
| Vantagem | descreve diretamente buracos e processos de tamanhos variáveis |
| Limitação | busca linear e manutenção de nós podem custar tempo |

### Quick Fit

Quick Fit mantém listas separadas para tamanhos de alocação solicitados com frequência.

| Vantagem | Limitação |
|---|---|
| Encontrar um bloco de tamanho comum é rápido | unir blocos livres vizinhos fica mais difícil, pois eles podem estar em listas diferentes |
| Evita percorrer toda a lista em alguns casos | exige manutenção de várias listas e não atende bem tamanhos incomuns |

> A estrutura de dados controla o custo de descobrir espaço livre; a política de alocação decide qual buraco escolher.

---

## 7. Políticas de alocação: First Fit, Best Fit e Worst Fit

Quando há vários buracos possíveis, o SO precisa de uma política para selecionar um deles.

| Política | Regra | Intuição | Risco |
|---|---|---|---|
| First Fit | escolhe o primeiro buraco que comporta o pedido | termina a busca cedo | pode concentrar fragmentos no início da memória |
| Best Fit | escolhe o menor buraco que ainda comporta o pedido | preserva buracos grandes | tende a gerar sobras minúsculas e inúteis |
| Worst Fit | escolhe o maior buraco disponível | tenta deixar sobra ainda utilizável | consome grandes blocos e costuma ter pior aproveitamento |

### Simulação guiada

Buracos livres, em ordem de endereço:

```text
20 MB, 60 MB, 35 MB, 100 MB, 50 MB
```

Pedido:

```text
40 MB
```

| Política | Buraco escolhido | Sobra | Estado relevante depois da alocação |
|---|---:|---:|---|
| First Fit | 60 MB | 20 MB | 20, 20, 35, 100, 50 |
| Best Fit | 50 MB | 10 MB | 20, 60, 35, 100, 10 |
| Worst Fit | 100 MB | 60 MB | 20, 60, 35, 60, 50 |

Ritual para a prova:

1. Ignore buracos menores que o pedido.
2. Para First Fit, pare no primeiro que cabe.
3. Para Best Fit, compare todos os que cabem e escolha o menor.
4. Para Worst Fit, compare todos os que cabem e escolha o maior.
5. Substitua o buraco escolhido pela sobra, se houver.
6. Mantenha a ordem dos endereços quando a questão a usar.

```mermaid
flowchart TD
    A[Nova solicitação de tamanho S] --> B[Examinar regiões livres]
    B --> C{Há buraco com tamanho >= S?}
    C -->|Não| D[Falha de alocação ou outra estratégia]
    C -->|Sim| E{Política}
    E -->|First Fit| F[Primeiro buraco compatível]
    E -->|Best Fit| G[Menor buraco compatível]
    E -->|Worst Fit| H[Maior buraco compatível]
    F --> I[Alocar S e registrar sobra]
    G --> I
    H --> I
```

---

## 8. Fragmentação: por que memória livre pode não servir?

Fragmentação ocorre quando parte da memória deixa de ser aproveitável para uma solicitação, embora a soma de espaços livres pareça suficiente.

### Fragmentação externa

Memória livre existe, mas está espalhada em buracos separados. O problema aparece em alocação contígua dinâmica.

```text
[A 20][Livre 10][B 30][Livre 15][C 25][Livre 20]

Total livre = 45 MB
Pedido = 30 MB
Resultado = falha, pois não existe buraco contíguo de 30 MB
```

### Fragmentação interna

Parte de uma região já alocada fica sem uso. É comum quando a unidade de alocação é fixa ou quando uma partição é maior que o processo.

```text
Partição alocada: 64 KB
Processo usa:     50 KB
Desperdício interno: 14 KB
```

| Tipo | Onde está o desperdício? | Exemplo |
|---|---|---|
| Externa | entre regiões alocadas, em vários buracos | há 45 MB livres no total, mas nenhum bloco de 30 MB |
| Interna | dentro de uma região que já pertence a um processo | partição de 64 KB usada por processo de 50 KB |

Gatilho de prova:

> Externa: o espaço livre está fora dos processos, mas espalhado. Interna: o espaço desperdiçado está dentro de uma região já entregue a um processo.

---

## 9. Coalescência e compactação

As duas técnicas tentam reduzir fragmentação externa, mas fazem operações diferentes.

### Coalescência

Coalescência une buracos livres que já são adjacentes. Ela não move processos.

```text
Antes:
[Processo A][Livre 100 KB][Livre 200 KB][Processo B]

Depois:
[Processo A][Livre 300 KB][Processo B]
```

Para ser eficiente, a lista de regiões deve permitir descobrir vizinhos no endereço físico.

### Compactação

Compactação move processos para juntar todos os buracos em uma única região grande.

```text
Antes:
[A][Livre 100][B][Livre 200][C]

Depois:
[A][B][C][Livre 300]
```

| Técnica | Move processos? | Condição | Custo |
|---|---|---|---|
| Coalescência | Não | buracos livres devem ser vizinhos | baixo; atualiza estrutura de regiões |
| Compactação | Sim | processos precisam poder ser realocados | alto; copia muitos bytes e interrompe trabalho útil |

Compactação só é possível quando endereços podem ser ajustados durante a execução, por exemplo com relocação dinâmica. Se um processo possui endereços físicos absolutos embutidos, movê-lo quebraria suas referências.

> Coalescência junta espaços livres que já se tocam. Compactação cria adjacência movendo processos.

---

## 10. Swapping: trocar processos entre RAM e armazenamento

Swapping é uma técnica na qual um processo inteiro, ou grande parte dele, é temporariamente transferido entre RAM e armazenamento secundário para liberar memória para outro processo.

```mermaid
flowchart LR
    RAM[RAM: Processo A] -->|swap out| DISK[Área de swap ou backing store]
    DISK -->|swap in| RAM
    RAM -->|executa| CPU[CPU]
```

Fluxo simplificado:

1. Falta RAM para carregar ou executar outro processo.
2. O SO escolhe processo que não precisa da CPU naquele momento.
3. Copia seu estado de memória para área de swap.
4. Reutiliza a RAM liberada.
5. Quando o processo voltar a executar, copia seu estado de volta para a RAM.

Swapping é caro porque transfere grande quantidade de dados e envolve latência de armazenamento. A CPU pode ficar sem trabalho útil se o sistema troca processos com muita frequência.

Cuidados críticos:

- um processo com E/S pendente para seu próprio buffer não deve ser movido de forma ingênua, pois o dispositivo poderia escrever em memória que já pertence a outro processo;
- relocação em tempo de execução permite que o processo volte para uma posição física diferente;
- sistemas modernos usam paginação e outras técnicas mais granulares na maior parte do tempo, mas swapping ainda ajuda a entender a pressão de memória.

---

## 11. Como os conceitos se conectam

```mermaid
mindmap
  root((Memória sem paginação))
    Proteção
      Base
      Limite
      Exceção em acesso inválido
    Relocação
      Endereço lógico
      MMU soma base
      Processo pode mudar de posição
    Alocação contígua
      Buracos livres
      First Fit
      Best Fit
      Worst Fit
    Fragmentação
      Externa entre processos
      Interna dentro da alocação
      Coalescência
      Compactação
    Pressão de memória
      Swapping
      Alto custo de disco
```

Sequência causal para memorizar:

```text
Vários processos compartilham RAM
-> precisam de isolamento
-> base e limite traduzem e protegem
-> processos ocupam regiões contíguas
-> alocação e liberação criam buracos
-> buracos causam fragmentação externa
-> coalescência e compactação tentam recuperar regiões grandes
-> swapping alivia falta de RAM, mas é caro
-> paginação surge como alternativa mais flexível no Dia 2
```

---

## 12. Erros comuns em prova

1. Confundir endereço lógico com endereço físico.
2. Somar a base antes de validar o limite.
3. Aceitar `L = limite`; o limite é exclusivo no modelo `0 <= L < limite`.
4. Achar que o processo pode alterar registradores base e limite em modo usuário.
5. Dizer que First Fit escolhe o menor buraco ou que Best Fit escolhe o primeiro.
6. Aplicar Best Fit sem examinar todos os buracos compatíveis.
7. Confundir espaço livre espalhado com desperdício dentro de uma partição.
8. Dizer que coalescência move processos; ela só une buracos adjacentes.
9. Dizer que compactação une buracos sem mover processos.
10. Tratar swapping como acesso normal à RAM ou como mecanismo gratuito.
11. Ignorar que E/S pendente torna a troca de processo mais delicada.
12. Afirmar que alocação contígua elimina fragmentação externa; ela é justamente vulnerável a ela.

---

## 13. Perguntas de pensamento crítico

1. Por que dois processos podem usar endereço lógico 0 sem necessariamente sobrescrever dados?
2. Por que a alteração de base e limite deve ser privilegiada?
3. Qual acesso físico resulta de base 8000, limite 2000 e endereço lógico 1750?
4. Por que o endereço lógico 2000 do exemplo anterior deve falhar?
5. O que muda se um programa precisa ser movido durante sua execução?
6. Por que alocação contígua exige um buraco único, e não apenas memória livre total suficiente?
7. Em qual situação First Fit pode ser preferível a Best Fit?
8. Por que Best Fit pode piorar a fragmentação apesar de deixar sobras pequenas?
9. Por que Worst Fit tenta deixar sobras grandes, mas ainda pode ter desempenho ruim?
10. Como saber se um exemplo mostra fragmentação interna ou externa?
11. Quando coalescência resolve um problema que compactação também resolveria, mas com custo menor?
12. Por que compactação depende de relocação dinâmica?
13. Por que swapping excessivo reduz desempenho mesmo quando a CPU é rápida?
14. Por que uma operação de E/S pendente cria cuidado adicional ao mover um processo?

---

## 14. Folha de memorização

```text
RAM:
  recurso limitado, volátil e compartilhado.

Endereço lógico:
  produzido pelo processo/CPU.

Endereço físico:
  posição real acessada na RAM.

Base:
  início físico da região do processo.

Limite:
  tamanho válido da região lógica.

Proteção:
  se 0 <= lógico < limite, físico = base + lógico.
  caso contrário, exceção.

First Fit:
  primeiro buraco que cabe.

Best Fit:
  menor buraco que cabe.

Worst Fit:
  maior buraco que cabe.

Fragmentação externa:
  memória livre total existe, mas está espalhada entre processos.

Fragmentação interna:
  parte de uma região já alocada fica sem uso.

Coalescência:
  une buracos livres adjacentes; não move processos.

Compactação:
  move processos para juntar buracos; exige relocação dinâmica.

Swapping:
  move processo entre RAM e armazenamento; é caro.
```

---

## 15. Referências usadas e recomendadas

- Tanenbaum, Andrew S.; Bos, Herbert. *Sistemas Operacionais Modernos*, capítulo 3, seções 3.1 e 3.2.
- Maziero/UFPR - [Hardware de memória](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-14.pdf).
- Maziero/UFPR - [Uso da memória](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-15.pdf).
- Maziero/UFPR - [Alocação de memória](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-16.pdf).
- UIC - [Main Memory](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/8_MainMemory.html).
- Berkeley CS162 - [Virtual Memory 1](https://cs162.org/static/lectures/14-1up.pdf).
- OSTEP - [Address Spaces](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf).
- OSTEP - [Free-Space Management](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf).
