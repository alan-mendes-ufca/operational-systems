# Dia 3 - Sistema de arquivos: arquivos, diretórios e caminhos

## Sumário

- [Folha de memorização](#dia-03-folha-memorizacao)
- [Abstração de sistema de arquivos, arquivos e metadados](#dia-03-fundamentos) 
- [Operações e tipos de arquivo](#dia-03-operacoes) 
- [Diretórios, caminhos e nomes](#dia-03-caminhos) 
- [Links, permissões, montagem e concorrência](#dia-03-links-seguranca) 
- [Limite de escopo, revisão e perguntas](#dia-03-revisao) 
- [Referências](#dia-03-referencias)

<a id="dia-03-folha-memorizacao"></a>

## Folha de memorização

```text
Sistema de arquivos:
  abstração persistente para dados nomeados, organizados e protegidos.

Arquivo regular:
  objeto com conteúdo e metadados; normalmente uma sequência de bytes.

Diretório:
  associa nomes a arquivos e outros diretórios.
  não deve ser confundido com o conteúdo dos arquivos listados.

Caminho:
  sequência de componentes usada para atravessar diretórios e localizar um nome.

Caminho absoluto:
  começa na raiz, por exemplo /home/ana/notas.txt.

Caminho relativo:
  começa no diretório corrente, por exemplo ../notas.txt.

.:
  diretório corrente.

..:
  diretório pai.

Descritor de arquivo:
  número temporário retornado após open; usado em read, write e close.

Arquivo de caractere:
  representa fluxo, como terminal ou teclado.

Arquivo de bloco:
  representa dispositivo acessado por blocos, como disco ou partição.

Texto e binário:
  ambos são bytes; texto usa codificação legível, binário exige formato específico.

Case sensitive:
  a.txt e A.txt são nomes diferentes.

Remoção:
  remove um nome; os dados só podem ser liberados quando não há referências úteis.

Regra de resolução:
  absoluto começa em /; relativo começa no diretório corrente.
```

## Objetivo da revisão

Ao final deste estudo, o aluno deve conseguir:

1. Explicar por que o sistema de arquivos é uma abstração central do sistema operacional.
2. Separar mentalmente conteúdo, metadados, nome, caminho e arquivo aberto.
3. Diferenciar arquivo regular, diretório, arquivo especial de caractere e de bloco.
4. Explicar operações como criar, abrir, ler, escrever, fechar, renomear e remover.
5. Resolver caminhos absolutos e relativos, incluindo `.` e `..`.
6. Comparar diretórios de nível único, dois níveis e organização hierárquica.
7. Avaliar consequências de nomes, links, permissões e compartilhamento para segurança e consistência.

O modelo mental principal é este:

> Um arquivo é um objeto persistente com conteúdo e metadados. Um diretório é uma estrutura que associa **nomes** a objetos. Um caminho é uma instrução para atravessar diretórios e chegar a um nome; ele não é o próprio arquivo.

---

<a id="dia-03-fundamentos"></a>

## 1. Por que o sistema de arquivos existe?

Memória RAM é rápida, mas volátil: os dados desaparecem quando o processo termina ou a máquina é desligada. O sistema de arquivos fornece uma **abstração para armazenar dados de modo persistente**, nomeado, organizado, compartilhável e protegido.

Ele é uma das partes mais visíveis do sistema operacional porque programas, usuários e serviços interagem com arquivos o tempo todo: documentos, imagens, executáveis, configurações, bancos de dados e dispositivos aparecem por meio dessa interface.

Um sistema de arquivos precisa responder a perguntas que a RAM, sozinha, não resolve:

- Como os dados sobrevivem ao fim de um processo e ao desligamento?
- Como um programa encontra um dado pelo nome, sem conhecer sua posição física?
- Como dois usuários usam arquivos com o mesmo nome sem conflito?
- Quem pode ler, alterar, executar ou remover um objeto?
- O que ocorre quando vários processos abrem e alteram o mesmo arquivo?

```mermaid
flowchart LR
    U[Usuário ou programa] -->|nome e caminho| API[API e chamadas de sistema]
    API --> VFS[Interface do sistema de arquivos]
    VFS --> NS[Diretórios e espaço de nomes]
    VFS --> OBJ[Arquivos e metadados]
    OBJ --> PERSIST[Armazenamento persistente]
    VFS --> DEV[Arquivos especiais e dispositivos]
```

Gatilho de prova:

> O sistema de arquivos esconde detalhes físicos de armazenamento da mesma forma que a memória virtual esconde detalhes de endereços físicos: o programa usa uma abstração estável.

---

## 2. As cinco ideias que não devem ser confundidas

Uma mesma questão pode citar conteúdo, nome, diretório, caminho e descritor. Eles são relacionados, mas não são sinônimos.

| Ideia | O que é | Exemplo |
|---|---|---|
| Conteúdo | Bytes | texto de `relatorio.txt` |
| Arquivo | Objeto persistente com conteúdo e metadados | o objeto identificado por um i-node em sistemas Unix-like |
| Nome | Rótulo em uma entrada de diretório | `relatorio.txt` |
| Caminho | Sequência de nomes de diretórios até um alvo | `/home/ana/relatorio.txt` |
| Descritor de arquivo | Identificador temporário de um arquivo aberto em um processo | `3` retornado por `open()` |

Em sistemas Unix-like, **o nome pertence ao diretório, não diretamente ao arquivo**. Por isso, vários nomes podem apontar para o mesmo arquivo usando **links físicos (hard links)**. 

Interprete o nome como sendo um rótulo que aponta para um `index node` específico. O arquivo não tem acesso a esse identificador e tão pouco sabe de seu relacionamento com ele.

Uma **"entrada de diretório"** é uma estrutura de dados que relaciona uma lista de nomes com um i-node. Exemplo: `[relatório.txt, entregra01.txt, submission01.txt] -> inode 2680`. 


```mermaid
flowchart LR
    PATH["/home/ana/notas.txt"] --> HOME[Diretório home]
    HOME --> ANA[Entrada ana]
    ANA --> ADIR[Diretório de ana]
    ADIR --> NAME[Entrada notas.txt]
    NAME --> FILE[Objeto arquivo]
    FILE --> DATA[Conteúdo]
    FILE --> META[Metadados]
```

Consequências importantes:

- Alterar o conteúdo de um arquivo não altera necessariamente seu nome.
- Renomear um arquivo no mesmo sistema de arquivos geralmente altera uma entrada de diretório, não copia todos os seus bytes.
- Dois caminhos diferentes podem chegar ao mesmo arquivo.
- Um descritor aberto continua sendo uma referência válida mesmo se o nome usado para abri-lo for renomeado ou removido, conforme a semântica do sistema.

Gatilho de prova:

> Diretório organiza nomes. Arquivo guarda dados e metadados. Caminho localiza um nome dentro da hierarquia.

---

## 3. O que um arquivo representa

Um arquivo combina dois grupos de informações:

| Parte | Exemplos | Pergunta que responde |
|---|---|---|
| **Conteúdo** | bytes de um documento, registros de um banco, instruções de um programa | “Quais dados o arquivo contém?” |
| **Metadados** | tipo, tamanho, proprietário, permissões, datas, identificador interno | “Como o SO deve tratar e proteger esse arquivo?” |

O usuário costuma enxergar o nome como a identidade do arquivo. Tecnicamente, o nome pode mudar, pode haver nomes repetidos em diretórios distintos e pode haver vários nomes para o mesmo objeto. Por isso, sistemas usam identificadores internos para distinguir objetos de forma confiável.

### Nome, extensão e tipo não são a mesma coisa

> A extensão sugere uma interpretação, uma convenção de nome (`.pdf`, `.c` ou `.jpg`); 
> **ela ajuda os usuários e aplicações a entenderem o conteúdo, mas não transforma bytes em um tipo seguro ou verdadeiro.**

---

<a id="dia-03-operacoes"></a>

## 4. Operações sobre arquivos

**Programas não manipulam diretamente blocos de disco. Eles pedem operações ao sistema operacional por chamadas de sistema** ou bibliotecas que, internamente, usam essas chamadas.

| Operação | Efeito conceitual | Observação crítica |
|---|---|---|
| Criar | Cria um novo objeto e uma entrada de nome | Pode falhar se o nome já existir ou não houver permissão |
| Abrir | Resolve o caminho, verifica acesso e cria estado de uso | Não copia o arquivo inteiro para o processo |
| Ler | Copia dados da posição atual do arquivo para a memória do processo | Atualiza a posição de leitura |
| Escrever | Copia dados da memória do processo para o arquivo | Pode sobrescrever, estender ou falhar |
| Reposicionar (`seek`) | Muda a posição corrente de leitura/escrita | Útil para acesso aleatório; não altera o conteúdo sozinho |
| Acrescentar (`append`) | Escreve no fim do arquivo | Ajuda a evitar disputa pela posição final, mas não resolve toda concorrência |
| Truncar | Reduz o tamanho, normalmente descartando o final | Não é o mesmo que remover o nome |
| Fechar | Libera o estado associado ao arquivo aberto | Pode ser o momento em que erros de escrita pendente aparecem |
| Renomear | Troca ou move uma entrada de diretório | Dentro do mesmo sistema de arquivos tende a ser barato |
| Remover ou desvincular | Remove uma entrada de nome | O conteúdo pode persistir enquanto houver outras referências ou descritores abertos |

### `Abrir não é ler tudo!`

O fluxo conceitual de `open`, `read` e `close` é:

```mermaid
sequenceDiagram
    participant P as Processo
    participant K as SO
    participant D as Diretórios
    participant F as Arquivo

    P->>K: open("/home/ana/notas.txt")
    K->>D: resolve cada componente do caminho
    D-->>K: entrada final aponta para o arquivo
    K->>K: verifica permissões e cria estado aberto
    K-->>P: descritor, por exemplo 3
    P->>K: read(3, buffer, n)
    K->>F: lê a partir da posição corrente
    F-->>K: dados
    K-->>P: dados e quantidade lida
    P->>K: close(3)
    K-->>P: confirma liberação do descritor
```

> `open` transforma um caminho em um identificador de uso temporário (descritor de arquivo, file descriptor). `read` e `write` operam sobre o descritor, não sobre o texto do caminho.

---

## 5. Tipos de arquivo (diferentes objetos)

“Arquivo” é uma abstração geral. O tipo define como o sistema operacional e os programas devem interpretar ou acessar o objeto.

| Tipo | Papel | Exemplo conceitual | Como se comporta |
|---|---|---|---|
| **Arquivo regular** | Guarda dados de usuário ou programas | documento, imagem, executável | sequência de bytes; pode ser lido e escrito conforme permissões |
| **Diretório** | Associa nomes a objetos | `/home`, `/usr`, `projetos` | organiza o espaço de nomes; não é um documento comum |
| **Especial de caractere** | Representa fluxo de caracteres | terminal, teclado, porta serial | acesso sequencial; não costuma ter busca aleatória útil |
| **Especial de bloco** | Representa dispositivo acessado por blocos | disco ou partição, em sistemas que expõem esse tipo | permite operações em unidades de bloco e posições específicas |
| FIFO ou *named pipe* | Canal nomeado entre processos | fila de comunicação local | dados fluem entre escritor e leitor; não é armazenamento persistente comum |
| Socket | Extremidade de comunicação | socket Unix ou de rede | troca dados entre processos locais ou remotos |
| Link simbólico | Arquivo cujo conteúdo aponta para outro caminho | atalho para `/opt/app/config` | requer nova resolução do caminho alvo |

*Os quatro primeiros tipos são os mais importantes para o escopo da disciplina. FIFO, socket e links mostram que a interface de arquivos também unifica recursos que não são documentos armazenados.

### Arquivo regular versus diretório

| Arquivo regular                                                                           | Diretório                                                                                              |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Objeto que reúne metadados e referências aos blocos que armazenam uma sequência de bytes. | Objeto que reúne metadados e entradas de diretório.                                                    |
| Seus bytes são interpretados pelas aplicações como texto, imagem, executável etc.         | Cada entrada relaciona um nome a outro objeto do sistema de arquivos, como um arquivo ou subdiretório. |
| O nome não pertence ao arquivo: ele fica armazenado no diretório que aponta para ele.     | É usado pelo sistema operacional para organizar objetos e resolver caminhos.                           |

> Um diretório isolado não é, literalmente, uma estrutura de dados em árvore. A árvore surge quando diretórios apontam para outros diretórios. Uma pasta da interface gráfica é apenas a representação visual dessa estrutura.

---

<a id="dia-03-caminhos"></a>

## 6. Diretórios: o espaço de nomes do sistema

Um diretório é uma estrutura que associa um nome a um objeto. Em termos simplificados, pense nele como uma tabela:

| Nome visível | Referência ao objeto |
|---|---|
| `relatorio.txt` | arquivo regular A |
| `dados` | diretório B |
| `terminal` | arquivo especial de caractere C |

O diretório não precisa armazenar todos os dados dos arquivos listados. Ele armazena informação suficiente para o sistema localizar seus objetos. Como essa informação é implementada no disco pertence ao estudo de implementação de sistemas de arquivos.

Operações típicas sobre diretórios:

- procurar um nome;
- criar uma entrada;
- remover uma entrada;
- listar entradas;
- renomear uma entrada;
- criar ou remover subdiretórios;
- percorrer a hierarquia.

```mermaid
flowchart TB
    ROOT["/"] --> HOME[home]
    ROOT --> USR[usr]
    HOME --> ANA[ana]
    ANA --> DOCS[docs]
    ANA --> NOTE[notas.txt]
    USR --> BIN[bin]
    DOCS --> REPORT[relatorio.pdf]
```

Nesse desenho, `relatorio.pdf` pode ser alcançado pelo caminho `/home/ana/docs/relatorio.pdf`. Cada componente, exceto o último, precisa ser resolvido como diretório para que a travessia continue.

### Organização de diretórios

Um diretório é uma coleção de associações entre nomes e objetos. A conexão entre diretórios forma uma hierarquia que, sob certas simplificações, pode ser representada como uma árvore ou um grafo direcionado acíclico.

| Organização | Ideia | Vantagem | Limitação |
|---|---|---|---|
| Nível único | Todos os arquivos ficam no mesmo diretório | Muito simples | Nomes precisam ser globalmente únicos; não escala para vários usuários ou projetos |
| Dois níveis | Há um diretório mestre e um diretório por usuário | Evita colisão de nomes entre usuários | Dificulta agrupamentos internos e compartilhamento flexível |
| Hierárquica em árvore | Diretórios podem conter subdiretórios arbitrariamente | Organiza por usuário, projeto, tipo e contexto; suporta caminhos relativos | Exige resolver caminhos e administrar permissões em cada nível |
| Grafo acíclico | Permite compartilhamento por links sem ciclos | Um objeto pode aparecer em mais de um local | Remoção e contagem de referências ficam mais complexas |

O modelo hierárquico é o mais flexível porque permite combinar isolamento e organização. Por exemplo, dois usuários podem ter ambos um arquivo chamado `anotacoes.txt`, pois seus nomes vivem em diretórios diferentes.

Gatilho de prova:

> **Em uma hierarquia, unicidade de nome é exigida dentro do mesmo diretório, não no sistema inteiro.**

---

## 7. Caminhos e resolução de nomes

Um caminho é composto por componentes separados por `/` em sistemas Unix-like. A resolução percorre esses componentes, um por um.

```text
/home/ana/docs/relatorio.pdf
 ^    ^   ^        ^
 |    |   |        arquivo ou componente final
 |    |   diretório
 |    diretório
 raiz
```

### Caminho absoluto e caminho relativo

| Tipo | Ponto de partida | Exemplo | Significado |
|---|---|---|---|
| Absoluto | Raiz do espaço de arquivos, `/` | `/etc/hosts` | Mesmo ponto inicial, independentemente do diretório corrente |
| Relativo | Diretório corrente do processo | `docs/relatorio.pdf` | Depende de onde o processo está no momento |

Componentes especiais:

| Componente | Significado em uma hierarquia Unix-like |
|---|---|
| `/` | raiz do sistema de arquivos visível ao processo |
| `.` | diretório corrente |
| `..` | diretório pai (exceção: `..` na raiz permanece na raiz) |
| `~` | convenção do interpretador de comandos para diretório pessoal; não é componente especial do sistema de arquivos |

### Algoritmo mental de resolução

```mermaid
flowchart TD
    A[Recebe caminho] --> B{Começa com /?}
    B -->|Sim| C[Começa na raiz]
    B -->|Não| D[Começa no diretório corrente]
    C --> E[Obtém próximo componente]
    D --> E
    E --> F{É . ou ..?}
    F -->|.| E
    F -->|..| G[Vai ao diretório pai]
    G --> E
    F -->|Nome comum| H[Busca entrada no diretório atual]
    H --> I{Há mais componentes?}
    I -->|Sim| J[Entrada precisa permitir travessia]
    J --> E
    I -->|Não| K[Chegou ao objeto alvo]
```

---

<a id="dia-03-links-seguranca"></a>

## 8. Links e compartilhamento de nomes

Links permitem que um mesmo recurso apareça em mais de um ponto da hierarquia. Eles mostram por que nome e arquivo são conceitos separados.

### Link físico e link simbólico

| Tipo | O que a entrada guarda | Efeito ao remover um nome | Limites comuns |
|---|---|---|---|
| Link físico (*hard link*) | Referência direta ao mesmo objeto | Outros nomes continuam alcançando o objeto | Em geral, não cruza sistemas de arquivos e não é permitido para diretórios comuns |
| Link simbólico (*symbolic link*) | Um caminho textual para o alvo | O link pode ficar quebrado se o alvo mudar ou sumir | Pode cruzar sistemas de arquivos e apontar para diretórios |

```mermaid
flowchart LR
    D1["/projeto"] --> A[relatorio]
    D2["/arquivo"] --> B[versao-final]
    A --> F[Mesmo objeto arquivo]
    B --> F
    D3["/atalhos"] --> S[atual: link simbólico]
    S -. contém caminho .-> A
```

No link físico, não há um “nome original” tecnicamente privilegiado: há várias entradas para o mesmo objeto. No link simbólico, o próprio link é um objeto separado que precisa resolver seu texto de destino no momento do acesso.

Riscos e implicações:

- um link simbólico pode ficar pendente (*dangling*) se o alvo for removido;
- links simbólicos podem formar ciclos; sistemas impõem limites de resolução para evitar laços infinitos;
- remover um link físico não remove os dados enquanto outro link físico ou referência aberta existir;
- compartilhamento exige pensar em permissões e concorrência, não apenas em conveniência de nomes.

---

## 9. Permissões e segurança na travessia de diretórios

O nome correto não basta para acessar um arquivo. O SO verifica a identidade do processo e as permissões do objeto, normalmente em todos os diretórios atravessados pelo caminho.

Em sistemas Unix-like, as permissões `r`, `w` e `x` têm sentidos diferentes para arquivos regulares e diretórios:

| Permissão | Arquivo regular | Diretório |
|---|---|---|
| `r` | ler conteúdo | listar nomes das entradas |
| `w` | alterar conteúdo | criar, remover ou renomear entradas, sujeito a outras regras |
| `x` | executar como programa | atravessar/pesquisar o diretório e acessar uma entrada cujo nome se conhece |

Para abrir `/home/ana/privado/notas.txt`, o processo precisa conseguir atravessar os diretórios necessários e ter a permissão adequada no arquivo final. Portanto, conhecer um caminho não concede acesso por si só.

### Cuidado com caminhos fornecidos por usuários

Uma aplicação que recebe um nome de arquivo não deve assumir que o texto é seguro apenas porque parece estar dentro de um diretório. Por exemplo:

```text
uploads/../../segredo.txt
```

Pode escapar de `uploads` quando resolvido relativamente. Além disso, normalizar texto removendo `..` antes da resolução não resolve todo problema: links simbólicos podem fazer a resolução real divergir da forma textual aparente.

Princípio de segurança:

> Valide o caminho no contexto do diretório permitido e trate resolução de links, permissões e concorrência como parte do problema, não como detalhes de string.

---

## 10. Montagem: uma árvore pode reunir vários sistemas de arquivos

O espaço de nomes que o usuário enxerga pode unir diferentes volumes em uma única árvore. Um sistema de arquivos pode ser montado em um diretório, chamado ponto de montagem.

```mermaid
flowchart TB
    ROOT["/"] --> HOME[home]
    ROOT --> MNT[mnt]
    ROOT --> VAR[var]
    MNT --> USB[usb: ponto de montagem]
    USB --> EXT[Raiz de outro sistema de arquivos]
    EXT --> PHOTO[fotos]
```

Depois da montagem, acessar `/mnt/usb/fotos` atravessa para outro sistema de arquivos, mas o programa continua usando a mesma interface de nomes e operações. A forma como cada volume organiza blocos e metadados é assunto de implementação, estudado no Dia 4.

Consequência crítica: um caminho absoluto começa na raiz visível ao processo, mas seu destino pode cruzar diferentes sistemas de arquivos e permissões. Ele não significa necessariamente “um único disco”.

---

## 11. Compartilhamento e concorrência

Dois processos podem abrir o mesmo arquivo ao mesmo tempo. Isso cria questões que não aparecem quando há apenas um usuário:

- Se ambos escrevem, qual conteúdo prevalece?
- As escritas aparecem imediatamente para o outro processo?
- As posições correntes são independentes ou compartilhadas?
- Uma escrita parcial pode ser observada por outro leitor?
- O arquivo foi fechado ou sincronizado antes de uma falha?

O sistema de arquivos pode oferecer mecanismos de bloqueio, e aplicações precisam definir protocolos de concorrência. Um arquivo de configuração, por exemplo, pode exigir escrita em arquivo temporário seguida de renomeação para evitar que leitores observem uma versão incompleta.

Não conclua que “o SO sempre resolve concorrência automaticamente”. A interface pode fornecer primitivas, mas o significado correto das atualizações pertence também ao projeto da aplicação.

---

<a id="dia-03-revisao"></a>

## 12. Limite de escopo: interface versus implementação

Este resumo trata da **interface e organização lógica** do sistema de arquivos:

- nomes, caminhos e diretórios;
- tipos e atributos de arquivo;
- operações de uso;
- permissões, links e compartilhamento;
- visão única sobre volumes montados.

Ainda não é necessário explicar como os bytes de um arquivo são distribuídos em blocos físicos, como uma FAT localiza blocos, como um i-node aponta para dados ou como o espaço livre é controlado. Essas são perguntas de implementação do Dia 4.

Essa separação é importante: a interface pode permanecer semelhante enquanto a implementação interna muda. Um programa continua chamando `open`, `read` e `write` mesmo que o sistema use SSD, HDD, rede ou outra estratégia de alocação.

---

## 13. Comparação central para a prova

| Conceito | Não é | Ideia correta |
|---|---|---|
| Arquivo | apenas um nome ou uma extensão | objeto persistente com dados e metadados |
| Diretório | conjunto dos bytes de seus arquivos | mapeamento organizado de nomes para objetos |
| Caminho | identidade permanente do arquivo | roteiro de resolução dentro da hierarquia atual |
| Descritor | caminho ou localização em disco | referência temporária a um arquivo aberto por um processo |
| `close` | detalhe opcional sem efeito | operação que libera estado e pode concluir/relatar escrita pendente |
| Remover | sempre apagar bytes imediatamente | normalmente remover uma entrada; a liberação depende das referências |
| Extensão | prova de tipo ou segurança | convenção que sugere a interpretação |
| Absoluto | caminho em um único disco | caminho iniciado na raiz visível ao processo |

---

## 14. Erros comuns em prova

1. Dizer que um diretório “contém os arquivos” sem explicar que ele organiza nomes e referências.
2. Tratar caminho como se fosse o arquivo, em vez de uma forma de encontrá-lo.
3. Achar que `open()` lê o conteúdo inteiro automaticamente.
4. Confundir descritor de arquivo com nome, caminho ou identificador físico.
5. Concluir que todo arquivo com extensão `.txt` é texto válido ou que todo binário é executável.
6. Dizer que todo texto é ASCII; UTF-8 também representa texto e pode conter caracteres fora do ASCII.
7. Assumir que maiúsculas e minúsculas sempre são equivalentes.
8. Resolver caminho relativo a partir da raiz, em vez do diretório corrente.
9. Esquecer que `..` sobe um nível e que `.` mantém o nível atual.
10. Confundir remoção de um nome com destruição imediata do objeto ainda aberto ou com outros links.
11. Afirmar que todos os arquivos especiais são discos; dispositivos de caractere representam fluxos.
12. Usar apenas normalização textual de `..` como solução completa para segurança de caminhos, ignorando links simbólicos.

---

## 15. Perguntas de pensamento crítico

1. Por que a abstração de arquivos é mais útil para programas do que endereçar setores físicos diretamente?
2. Por que nome, caminho e identificador interno precisam ser conceitos distintos?
3. Como dois usuários podem possuir arquivos chamados `relatorio.pdf` sem conflito?
4. Por que um diretório é tratado de forma especial pelo sistema operacional, embora também seja um tipo de arquivo?
5. Por que a extensão não é uma forma suficiente de determinar o tipo real de um arquivo?
6. Qual é a diferença entre `open`, `read` e `close`?
7. Por que um descritor de arquivo não pode ser confundido com o caminho usado na abertura?
8. Por que remover um nome pode não liberar imediatamente os dados de um arquivo?
9. Qual é a diferença de comportamento entre um arquivo especial de caractere e um de bloco?
10. Por que o caminho `../lib/dictionary` depende do diretório corrente?
11. Por que uma estrutura hierárquica é mais flexível que uma estrutura de dois níveis?
12. Como links físicos demonstram que um nome não é necessariamente a identidade do arquivo?
13. Por que links simbólicos tornam validação de caminhos uma questão de segurança mais complexa?
14. Por que permissão de travessia em diretórios importa mesmo quando o arquivo final é legível?
15. Como múltiplos processos escrevendo no mesmo arquivo podem produzir erro mesmo que cada chamada de escrita individual pareça válida?

---

<a id="dia-03-referencias"></a>

## 16. Referências usadas e recomendadas

- Tanenbaum, Andrew S.; Bos, Herbert. *Sistemas Operacionais Modernos*, capítulo 4, seções 4.1 e 4.2.
- Maziero/UFPR - [O conceito de arquivo](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-22.pdf).
- Maziero/UFPR - [Uso de arquivos](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-23.pdf).
- Maziero/UFPR - [Diretórios e atalhos](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-25.pdf).
- UIC - [File-System Interface](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/11_FileSystemInterface.html).
- MIT 6.S081 - [Lecture 14: File Systems](https://youtu.be/ADzLv1nRtR8).
- Berkeley CS162 - [File Systems 1](https://cs162.org/static/lectures/18-1up.pdf).
- OSTEP - [Files and Directories](https://pages.cs.wisc.edu/~remzi/OSTEP/file-intro.pdf).
