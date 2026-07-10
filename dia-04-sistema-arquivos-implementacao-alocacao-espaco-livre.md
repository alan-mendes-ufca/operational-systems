# Dia 4 - Sistema de arquivos: implementação, alocação e espaço livre

## Sumário

- [Folha de memorização](#dia-04-folha-memorizacao)
- [Caminho até os blocos, tamanho de bloco e metadados](#dia-04-fundamentos) (seções 1 a 3)
- [Alocação contígua, encadeada, FAT e i-nodes](#dia-04-alocacao) (seções 4 a 9)
- [Espaço livre, desempenho, cache e consistência](#dia-04-espaco-livre) (seções 10 e 11)
- [Fluxo de leitura, revisão e perguntas](#dia-04-revisao) (seções 12 a 14)
- [Referências](#dia-04-referencias) (seção 15)

<a id="dia-04-folha-memorizacao"></a>

## Folha de memorização

```text
Arquivo:
  sequência lógica de blocos 0, 1, 2, ...

Bloco físico:
  posição real no volume/dispositivo.

FCB ou i-node:
  metadados do arquivo e referências aos seus blocos.

Alocação contígua:
  bloco físico = início + bloco lógico.
  rápida para acesso sequencial e aleatório.
  sofre com fragmentação externa e crescimento difícil.

Lista encadeada:
  cada bloco aponta para o próximo.
  cresce facilmente e evita fragmentação externa.
  acesso aleatório é lento.

FAT:
  lista encadeada com ponteiros em tabela global.
  melhora navegação da cadeia ao manter tabela em memória.
  pode consumir muita memória em volumes grandes.

i-node:
  metadados e ponteiros por arquivo.
  diretos para arquivos pequenos; indiretos para arquivos grandes.

Bitmap livre:
  um bit por bloco; indica livre ou ocupado.

Bloco grande:
  menos metadados, mais desperdício interno.

Bloco pequeno:
  menos desperdício interno, mais metadados e acessos.
```

## Objetivo da revisão

Ao final deste estudo, o aluno deve conseguir:

1. Explicar como um nome de arquivo chega a seus blocos de dados no armazenamento.
2. Diferenciar bloco lógico do arquivo e bloco físico do dispositivo.
3. Comparar alocação contígua, lista encadeada, FAT e i-node.
4. Explicar os efeitos do tamanho de bloco sobre desperdício, metadados e desempenho.
5. Descrever como o sistema de arquivos controla blocos livres.
6. Justificar por que uma técnica favorece acesso sequencial, aleatório, arquivos pequenos ou arquivos grandes.
7. Analisar os custos de crescimento do arquivo, fragmentação, memória e confiabilidade.

O modelo mental central é este:

> Um arquivo é uma sequência lógica de blocos numerados `0, 1, 2, ...`. O sistema de arquivos precisa manter metadados que respondam: “onde está o bloco físico que guarda o bloco lógico `k` deste arquivo?” Cada técnica de alocação responde a essa pergunta de modo diferente.

---

<a id="dia-04-fundamentos"></a>

## 1. Do caminho aos blocos: Dia 3 e Dia 4

No Dia 3, um caminho como `/home/ana/relatorio.pdf` foi tratado como uma forma de localizar um arquivo. Agora, a pergunta muda: depois de localizar o arquivo, como o sistema encontra seus bytes no armazenamento?

```mermaid
flowchart LR
    PATH["/home/ana/relatorio.pdf"] --> DIR[Diretórios resolvem o nome]
    DIR --> META[Metadados do arquivo: FCB ou i-node]
    META --> MAP[Mapa de blocos lógicos para físicos]
    MAP --> DEV[Blocos do dispositivo]
    DEV --> DATA[Dados do arquivo]
```

Separação que evita confusão:

| Camada | Pergunta respondida | Exemplo |
|---|---|---|
| Diretório | Qual objeto possui este nome? | `relatorio.pdf` aponta para um i-node |
| Metadados do arquivo | Qual é tamanho, dono, permissão e mapa de dados? | i-node contém tamanho e ponteiros |
| Técnica de alocação | Onde está o bloco lógico `k`? | FAT, ponteiro encadeado ou índice |
| Dispositivo | Como ler/gravar aquele bloco físico? | driver envia pedido ao SSD ou HDD |

> Diretório localiza o arquivo; a estrutura de alocação localiza os blocos do arquivo. Um não substitui o outro.

---

## 2. Blocos: a unidade de trabalho do armazenamento

O sistema de arquivos não aloca um byte de disco por vez. Ele divide o volume em blocos de tamanho fixo e aloca arquivos como conjuntos desses blocos.

| Conceito | Significado |
|---|---|
| Bloco físico | unidade endereçável no dispositivo ou no sistema de arquivos |
| Bloco lógico do arquivo | posição `k` dentro da sequência de blocos de um arquivo |
| Metadado | dado que descreve o sistema de arquivos ou o arquivo, não seu conteúdo principal |
| Fragmento final | espaço não usado no último bloco alocado a um arquivo |

Exemplo com blocos de 4 KiB:

```text
Arquivo com 10 KiB:

bloco lógico 0: 4 KiB de dados
bloco lógico 1: 4 KiB de dados
bloco lógico 2: 2 KiB de dados + 2 KiB não utilizados
```

O arquivo precisa de três blocos, mesmo que o último não esteja cheio. Esse espaço ocioso é fragmentação interna no nível do sistema de arquivos.

### Tamanho de bloco é um compromisso

| Blocos menores | Blocos maiores |
|---|---|
| menos desperdício no final de arquivos pequenos | mais desperdício interno em arquivos pequenos |
| mais blocos, ponteiros e metadados para o mesmo arquivo | menos entradas de metadados e menos operações para arquivos grandes |
| mais operações de E/S para transferir grandes sequências | pode melhorar transferência sequencial e leitura antecipada |
| bitmap de espaço livre maior | bitmap de espaço livre menor |

Não existe tamanho universalmente ideal. A escolha depende do perfil de arquivos, do hardware e das metas de desempenho.

Gatilho de prova:

> Bloco grande reduz metadados, mas aumenta desperdício interno. Bloco pequeno reduz desperdício, mas aumenta metadados e quantidade de acessos.

---

## 3. Metadados, FCB e i-node

Um sistema de arquivos precisa registrar mais do que os bytes do usuário. Uma estrutura genérica chamada **FCB** (*file control block*) contém os metadados necessários para usar um arquivo. Em sistemas Unix-like, o i-node é a realização clássica dessa ideia.

Metadados típicos:

- tipo de arquivo;
- tamanho em bytes;
- proprietário, grupo e permissões;
- datas relevantes;
- contador de links, quando aplicável;
- ponteiros ou outra forma de encontrar blocos de dados.

```mermaid
flowchart TB
    NAME[Entrada de diretório: relatorio.pdf] --> INODE[i-node ou FCB]
    INODE --> ATTR[Metadados: tamanho, dono, permissões]
    INODE --> PTR[Referências aos blocos de dados]
    PTR --> B1[Bloco físico 81]
    PTR --> B2[Bloco físico 240]
    PTR --> B3[Bloco físico 19]
```

Quando um arquivo é aberto, o SO localiza seus metadados e mantém uma representação em memória, normalmente em cache ou na tabela de arquivos abertos. Vários processos podem compartilhar metadados em cache, mas cada abertura pode possuir estado próprio, como posição corrente de leitura.

> Um i-node não é o conteúdo do arquivo. É a estrutura que descreve o arquivo e permite encontrar seu conteúdo.

---

<a id="dia-04-alocacao"></a>

## 4. Alocação contígua

Na alocação contígua, todos os blocos de um arquivo ficam em posições consecutivas. Os metadados precisam guardar principalmente o bloco inicial e o comprimento.

```text
Arquivo A: início = 40, tamanho = 4 blocos

Bloco lógico:  0    1    2    3
Bloco físico: 40   41   42   43
```

Para localizar o bloco lógico `k`:

```text
bloco físico = bloco inicial + k
```

```mermaid
flowchart LR
    META["Arquivo: início 40, 4 blocos"] --> B40[40: bloco lógico 0]
    B40 --> B41[41: bloco lógico 1]
    B41 --> B42[42: bloco lógico 2]
    B42 --> B43[43: bloco lógico 3]
```

### Consequências

| Aspecto | Efeito da alocação contígua |
|---|---|
| Acesso sequencial | excelente; blocos ficam próximos |
| Acesso aleatório | excelente; cálculo direto por soma |
| Metadados por arquivo | muito poucos: início e tamanho |
| Crescimento | difícil se o bloco seguinte já estiver ocupado |
| Espaço livre | precisa de um intervalo contínuo grande |
| Fragmentação externa | pode ocorrer entre arquivos |

O maior problema é prever o tamanho final. Reservar espaço demais desperdiça capacidade; reservar pouco pode exigir mover todo o arquivo quando ele cresce.

### Extents: compromisso prático

Muitos sistemas modernos usam **extents**: cada arquivo possui poucos intervalos contíguos, em vez de exigir apenas um intervalo único. Assim, mantém boa localidade para cada trecho e permite crescimento com novo extent quando necessário.

> Contíguo não significa necessariamente “um único bloco”; significa que os blocos de cada extent são consecutivos.

---

## 5. Alocação por lista encadeada

Na alocação encadeada, cada bloco de dados aponta para o próximo bloco do mesmo arquivo. Os blocos podem ficar em qualquer posição livre do disco.

```text
Arquivo B:

bloco lógico 0        1        2        3
bloco físico 20  ->   7   ->  31   ->  12   -> fim
```

```mermaid
flowchart LR
    FIRST[Metadados: primeiro bloco = 20] --> B20[20: dados + próximo 7]
    B20 --> B7[7: dados + próximo 31]
    B7 --> B31[31: dados + próximo 12]
    B31 --> B12[12: dados + fim]
```

### Consequências

| Aspecto | Efeito da lista encadeada |
|---|---|
| Acesso sequencial | possível; basta seguir ponteiros |
| Acesso aleatório | ruim; para chegar ao bloco `k`, percorre os anteriores |
| Crescimento | simples; qualquer bloco livre pode ser anexado |
| Fragmentação externa | não impede alocação, pois um bloco livre basta a cada expansão |
| Overhead | cada bloco reserva espaço para ponteiro |
| Confiabilidade | ponteiro corrompido pode perder o restante da cadeia |

A lista encadeada evita o problema de encontrar um buraco contínuo, mas pode espalhar blocos pelo dispositivo. Em HDDs, isso também aumenta movimentação mecânica; em SSDs, ainda aumenta acessos e reduz localidade lógica, embora não exista busca mecânica.

Gatilho de prova:

> Lista encadeada cresce facilmente e evita fragmentação externa, mas não oferece acesso aleatório eficiente porque os ponteiros precisam ser seguidos em ordem.

---

## 6. FAT: lista encadeada com ponteiros centralizados

FAT significa *File Allocation Table*. Ela mantém a cadeia de blocos de todos os arquivos em uma tabela separada. Cada entrada corresponde a um bloco físico e informa o próximo bloco da cadeia, um marcador de fim ou que o bloco está livre.

```text
Arquivo começa no bloco 20

Entrada FAT[20] = 7
Entrada FAT[7]  = 31
Entrada FAT[31] = 12
Entrada FAT[12] = FIM
```

```mermaid
flowchart TB
    DIR[Diretório: primeiro bloco 20] --> FAT[FAT em memória ou cache]
    FAT --> E20["FAT[20] = 7"]
    E20 --> E7["FAT[7] = 31"]
    E7 --> E31["FAT[31] = 12"]
    E31 --> E12["FAT[12] = FIM"]
    E20 -. localiza .-> B20[Bloco de dados 20]
    E7 -. localiza .-> B7[Bloco de dados 7]
    E31 -. localiza .-> B31[Bloco de dados 31]
    E12 -. localiza .-> B12[Bloco de dados 12]
```

### O que a FAT melhora?

Na lista encadeada tradicional, para seguir um ponteiro é necessário ler o bloco de dados atual, pois o ponteiro está nele. Na FAT, a cadeia pode ser percorrida na tabela, mantida em memória ou cache. Isso evita leituras de disco apenas para descobrir o próximo bloco.

Ainda assim, para obter o bloco lógico `k`, é preciso seguir `k` entradas da cadeia, salvo otimizações adicionais. Portanto, FAT é melhor que lista encadeada tradicional para acesso aleatório, mas não tem a localização direta da alocação contígua ou de um índice por posição.

### Custo de escala

Uma FAT tem uma entrada para **todo bloco do volume**, inclusive blocos livres e de arquivos que ninguém abriu. Em volume grande com blocos pequenos, a tabela pode consumir muita memória para permanecer rápida.

Exemplo aproximado:

```text
Volume de 1 TiB, blocos de 4 KiB:
2^40 / 2^12 = 2^28 blocos

Com 4 bytes por entrada FAT:
2^28 * 4 bytes = 1 GiB de FAT
```

> FAT centraliza ponteiros e acelera sua consulta, mas troca esse ganho por uma tabela global que cresce com o número de blocos do volume.

---

## 7. Alocação indexada e i-nodes

Na alocação indexada, cada arquivo possui uma estrutura de índice que contém referências a seus blocos de dados. Um i-node implementa uma forma eficiente dessa estratégia ao combinar ponteiros diretos e indiretos.

```mermaid
flowchart TB
    I[i-node] --> D0[Ponteiro direto -> bloco 81]
    I --> D1[Ponteiro direto -> bloco 240]
    I --> S[Ponteiro indireto simples]
    S --> S1[Bloco de índice]
    S1 --> B1[Bloco de dados]
    S1 --> B2[Bloco de dados]
    I --> DD[Ponteiro indireto duplo]
    DD --> L1[Índice de primeiro nível]
    L1 --> L2[Índice de segundo nível]
    L2 --> B3[Bloco de dados]
```

### Ponteiros diretos e indiretos

| Tipo de ponteiro | Caminho até o dado | Melhor uso |
|---|---|---|
| Direto | i-node -> bloco de dados | arquivos pequenos; poucas leituras de metadados |
| Indireto simples | i-node -> bloco de índice -> bloco de dados | arquivos maiores |
| Indireto duplo | i-node -> índice -> índice -> dado | arquivos muito grandes |
| Indireto triplo | i-node -> três níveis de índice -> dado | arquivos gigantes, quando suportado |

Para localizar bloco lógico `k`, o i-node escolhe a região correspondente: ponteiro direto para os primeiros blocos, indireto simples para a faixa seguinte e assim por diante. Há mais leituras de índice para blocos distantes, mas o sistema não precisa percorrer todos os blocos anteriores.

### Por que i-nodes podem usar menos memória que FAT?

| FAT | i-node |
|---|---|
| tabela global com entrada para cada bloco do volume | metadados pertencem a cada arquivo |
| para bom desempenho, grande parte da FAT tende a ficar em memória | o SO mantém em memória principalmente i-nodes de arquivos abertos ou acessados recentemente |
| cresce com capacidade total do volume | memória em uso acompanha mais diretamente arquivos ativos |

Essa comparação não significa que i-nodes não ocupam espaço em disco. Eles ocupam. A diferença é que uma FAT tradicional precisa representar globalmente todos os blocos, enquanto o cache de i-nodes pode priorizar o conjunto de trabalho atual.

Gatilho de prova:

> O i-node reúne metadados e referências de um arquivo. Ponteiros diretos favorecem arquivos pequenos; indireções permitem arquivos grandes sem uma tabela global na RAM.

---

## 8. Mesmo arquivo, quatro mapas de blocos

Considere um arquivo de quatro blocos lógicos armazenado nos blocos físicos `20`, `7`, `31` e `12`.

| Técnica | Metadado necessário | Como localizar bloco lógico 2 |
|---|---|---|
| Contígua | início `20` e tamanho `4`, se os blocos fossem 20, 21, 22 e 23 | calcular `20 + 2 = 22` |
| Lista encadeada | primeiro bloco `20`; cada bloco aponta para o próximo | ler 20, seguir para 7, seguir para 31 |
| FAT | primeiro bloco `20`; FAT contém sucessores | seguir em memória `FAT[20] = 7`, `FAT[7] = 31` |
| Indexada/i-node | vetor de referências do arquivo | usar a entrada de índice `índice[2] = 31` |

Essa tabela é a comparação essencial:

- contígua responde por aritmética;
- encadeada responde seguindo dados no disco;
- FAT responde seguindo tabela centralizada;
- indexada responde consultando índice do próprio arquivo.

---

## 9. Comparação geral das técnicas

| Técnica | Como localiza blocos | Vantagem | Desvantagem | Acesso aleatório |
|---|---|---|---|---|
| Alocação contígua | início + deslocamento lógico | excelente localidade e metadados mínimos | fragmentação externa e crescimento difícil | excelente, `O(1)` |
| Lista encadeada | ponteiro no bloco atual | crescimento fácil; qualquer bloco livre serve | ponteiro ocupa espaço, cadeia pode corromper e blocos ficam espalhados | ruim, `O(k)` e pode exigir leituras |
| FAT | sucessores em tabela global | ponteiros podem ficar em memória; melhora a lista encadeada | FAT grande em volumes grandes; ainda percorre cadeia | moderado, `O(k)` na tabela |
| Indexada/i-node | ponteiros diretos e blocos de índice por arquivo | bom acesso direto e escalabilidade para tamanhos variados | índices ocupam espaço e indireções custam leituras extras | bom; depende do nível de indireção |

Não responda apenas “i-node é melhor” ou “FAT é mais rápido”. A resposta correta depende da carga:

- arquivo pequeno e acesso frequente: ponteiros diretos de i-node são eficientes;
- arquivo sequencial grande: contiguidade ou extents ajudam muito;
- arquivo que cresce sem tamanho previsto: encadeada, FAT ou indexada são mais flexíveis;
- volume grande com muitos blocos: FAT global pode ser cara em memória;
- acesso aleatório: lista encadeada pura é a pior das quatro.

---

<a id="dia-04-espaco-livre"></a>

## 10. Gerenciamento de espaço livre

Além de mapear blocos já pertencentes a arquivos, o sistema precisa saber quais blocos estão disponíveis para novas alocações.

### Mapa de bits

Um bitmap usa um bit por bloco. A convenção precisa ser conhecida; neste exemplo, `1` significa livre.

```text
Bloco físico:  0 1 2 3 4 5 6 7 8 9
Bitmap:        0 1 1 0 0 1 0 1 1 1

Livres: 1, 2, 5, 7, 8 e 9
```

Vantagens:

- estrutura compacta: um bit por bloco;
- boa para procurar sequências contíguas de blocos livres;
- operações sobre palavras de bits podem acelerar a busca.

Desvantagens:

- o bitmap cresce com o número de blocos;
- em volumes muito grandes, mantê-lo em memória pode ser caro;
- encontrar uma sequência ainda exige estratégia de busca.

### Outras formas

| Técnica | Ideia | Vantagem | Limitação |
|---|---|---|---|
| Lista de blocos livres | cada bloco livre aponta para o próximo | simples de alocar ou liberar um bloco | ruim para encontrar região contínua |
| Agrupamento | um bloco guarda vários endereços livres e ponteiro para próximo grupo | reduz leituras para percorrer a lista | ainda não descreve bem grandes intervalos |
| Contagem | registra `(início, quantidade)` de uma sequência livre | compacto quando há extents livres | perde vantagem se espaço estiver muito fragmentado |
| Bitmap | um bit por bloco | busca e verificação diretas | tamanho proporcional ao volume |

```mermaid
flowchart LR
    FREE[Espaço livre] --> BIT[Bitmap: um bit por bloco]
    FREE --> LIST[Lista: próximo bloco livre]
    FREE --> COUNT[Contagem: início + tamanho]
    BIT --> ALLOC[Escolher blocos para arquivo]
    LIST --> ALLOC
    COUNT --> ALLOC
```

> O mapa de bits não guarda o conteúdo do arquivo nem seus ponteiros. Ele responde apenas quais blocos do volume estão livres ou ocupados.

---

## 11. Desempenho, cache e confiabilidade

Uma técnica de alocação não atua isoladamente. Cache, padrão de acesso e confiabilidade alteram o resultado percebido.

### Acesso sequencial e aleatório

| Padrão | O que o sistema pode otimizar |
|---|---|
| Sequencial | leitura antecipada (*read-ahead*), extents e blocos próximos |
| Aleatório | índices e metadados em cache para encontrar rapidamente posições específicas |
| Repetido | cache de blocos e de metadados |
| Arquivo que cresce | reserva de espaço, extents adicionais ou estrutura sem necessidade de contiguidade |

Em HDDs, blocos próximos reduzem movimentos mecânicos. Em SSDs, não há busca mecânica, mas menos operações, menos metadados e melhor agrupamento de E/S continuam relevantes.

### Buffer não é necessariamente cache

| Estrutura | Ideia |
|---|---|
| Buffer | área temporária usada para acomodar transferência, tamanho ou velocidade diferentes; pode ser a única cópia momentânea |
| Cache | cópia de dado já existente em armazenamento mais lento, mantida para reutilização rápida |

### Erros de consistência

Uma falha durante atualização pode produzir incoerências graves:

- bloco marcado livre e, ao mesmo tempo, referenciado por arquivo;
- mesmo bloco atribuído a dois arquivos;
- bloco nem livre nem referenciado, tornando-se inacessível;
- tamanho do arquivo incompatível com quantidade de blocos mapeados.

Por isso sistemas usam ordenação cuidadosa de escritas, journaling ou mecanismos equivalentes. Ferramentas de verificação podem comparar diretórios, metadados e mapas de espaço livre após desligamento incorreto.

---

<a id="dia-04-revisao"></a>

## 12. Raciocínio em cadeia para uma leitura de arquivo

Considere uma aplicação que lê o bloco lógico `k` de um arquivo aberto:

1. O descritor aberto identifica o arquivo e seu estado de uso.
2. Os metadados do arquivo informam tamanho e técnica de mapeamento.
3. A técnica encontra o bloco físico correspondente a `k`.
4. O subsistema de E/S pede esse bloco ao driver do dispositivo.
5. O controlador transfere o bloco para a RAM, geralmente com DMA.
6. O cache pode evitar que a leitura alcance o dispositivo.
7. O SO entrega os bytes à aplicação e atualiza a posição corrente, se aplicável.

```mermaid
flowchart TD
    A[Aplicação lê bloco lógico k] --> B[Descritor e tabela de arquivos abertos]
    B --> C[FCB ou i-node]
    C --> D{Técnica de alocação}
    D --> E[Calcula ou percorre até bloco físico]
    E --> F{Está no cache?}
    F -->|Sim| G[Entrega dados da RAM]
    F -->|Não| H[Driver solicita E/S ao dispositivo]
    H --> I[Bloco chega à RAM]
    I --> G
```

Esse fluxo conecta os três dias:

- Dia 2: RAM, páginas e cache participam da entrega de dados;
- Dia 3: caminho e descritor identificam o arquivo lógico;
- Dia 4: metadados mapeiam bloco lógico para bloco físico;
- Dia 5: driver, DMA e interrupção realizam a transferência física.

---

## 13. Erros comuns em prova

1. Confundir bloco lógico do arquivo com bloco físico do dispositivo.
2. Dizer que o diretório guarda todos os dados do arquivo, em vez de nome e referência aos metadados.
3. Confundir i-node com o conteúdo do arquivo.
4. Dizer que alocação contígua não tem fragmentação; ela pode ter fragmentação externa.
5. Dizer que lista encadeada oferece acesso aleatório rápido.
6. Dizer que FAT elimina a necessidade de seguir a cadeia; ela evita leituras dos blocos de dados para seguir ponteiros, mas a cadeia ainda é percorrida.
7. Dizer que FAT é uma tabela por arquivo; ela é uma tabela global do volume.
8. Dizer que todo i-node fica permanentemente na RAM; ele fica no disco e somente o conjunto ativo tende a ser mantido em cache.
9. Confundir bitmap de espaço livre com mapa dos blocos de cada arquivo.
10. Afirmar que blocos grandes são sempre melhores porque reduzem metadados.
11. Esquecer que ponteiros indiretos existem para permitir arquivos grandes sem inflar o i-node de arquivos pequenos.
12. Ignorar que corrupção de metadados pode alocar um mesmo bloco para dois arquivos.

---

## 14. Perguntas de pensamento crítico

1. Por que um caminho não basta para localizar os bytes de um arquivo no disco?
2. Por que um arquivo de 10 KiB pode desperdiçar espaço com blocos de 4 KiB?
3. Qual estrutura precisa crescer quando aumenta o número de blocos do volume: FAT ou conjunto de ponteiros de um i-node específico?
4. Por que alocação contígua é excelente para acesso aleatório?
5. Por que prever o tamanho final de um arquivo é um problema para alocação contígua?
6. Por que lista encadeada evita fragmentação externa, mas pode ter desempenho ruim?
7. Qual leitura de disco a FAT evita em comparação com lista encadeada tradicional?
8. Por que FAT ainda não possui acesso direto `O(1)` ao bloco lógico `k`?
9. Como ponteiros indiretos permitem arquivos grandes sem prejudicar arquivos pequenos?
10. Por que i-nodes podem ser mais econômicos em memória ativa que FAT em volumes grandes?
11. Quando uma estrutura por contagem é melhor que uma lista de blocos livres individuais?
12. Por que cache não elimina a necessidade de uma técnica correta de alocação?
13. Qual inconsistência ocorre se um bloco está simultaneamente no bitmap livre e no i-node de um arquivo?

---

<a id="dia-04-referencias"></a>

## 15. Referências usadas e recomendadas

- Tanenbaum, Andrew S.; Bos, Herbert. *Sistemas Operacionais Modernos*, capítulo 4, seções 4.3 e 4.4.
- Maziero/UFPR - [Sistemas de arquivos](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-24.pdf).
- UIC - [File-System Implementation](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/12_FileSystemImplementation.html).
- MIT OCW - [File Systems](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec9_notes/).
- MIT OCW - [File System Performance](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec11_notes/).
- Berkeley CS162 - [File Systems 2](https://cs162.org/static/lectures/19-1up.pdf).
- OSTEP - [File System Implementation](https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf).
