# Cronograma de 5 dias - Sistemas Operacionais

Plano para estudar cerca de 2h30 por dia, combinando leitura dos slides,
trechos do Tanenbaum, resumo ativo, tabelas comparativas, perguntas provaveis
de prova e resolucao das listas.

## Como usar

- Marque os itens concluidos a cada dia.
- A ordem e obrigatoria: primeiro teoria, depois resumo ativo, depois lista.
- Nao resolva listas antes de estudar os slides e o trecho correspondente no
  Tanenbaum.
- Se o slide ou o livro estiver extenso demais, use primeiro as alternativas
  rapidas do dia para destravar o conceito; depois volte ao material principal.
- Em cada dia, escolha pelo menos 1 material alternativo antes da lista: resumo,
  video ou slide externo.
- Ao responder listas, nao consulte o material. Consulte apenas na correcao.
- Ao fim de cada dia, escreva um resumo curto de memoria, sem olhar os slides.
- No dia seguinte, comece revisando esse resumo por 10 minutos.
- No Dia 5, depois da Lista 05, faca o simulado final sem consultar nada.

## Sobre os PDFs com titulo `single.dvi`

Os PDFs externos do OSTEP linkados neste plano sao capitulos do livro gratuito
**Operating Systems: Three Easy Pieces**. Alguns leitores de PDF mostram
`single.dvi` como titulo interno porque esses PDFs foram gerados a partir de
arquivos DVI/LaTeX. Isso e apenas metadado do arquivo, nao o titulo real do
conteudo.

Para identificar o PDF, use o nome do link ou o titulo da primeira pagina:

- `vm-intro.pdf` -> Address Spaces.
- `vm-mechanism.pdf` -> Address Translation.
- `vm-freespace.pdf` -> Free-Space Management.
- `vm-paging.pdf` -> Introduction to Paging.
- `vm-beyondphys.pdf` -> Swapping: Mechanisms.
- `vm-beyondphys-policy.pdf` -> Swapping: Policies.
- `file-intro.pdf` -> Files and Directories.
- `file-implementation.pdf` -> File System Implementation.
- `file-devices.pdf` -> I/O Devices.

## Materiais locais

- `docs/Sistemas Operacionais Modernos (Andrew S. Tanenbaum, Herbert Bos).pdf`
- Aula 05 - Gerenciamento de Memoria.
- Lista 03 - Gerenciamento de Memoria.
- Aula 05 - Sistema de Arquivos.
- Lista 04 - Sistema de Arquivos.
- Aula 07 - Dispositivos de Entrada e Saida.
- Lista 05 - Dispositivos de Entrada e Saida.

Observacao: a Lista 05 tem uma questao sobre organizacao de diretorios. Essa
questao pertence conceitualmente a Sistema de Arquivos e deve ser tratada como
revisao dos Dias 3 e 4.

## Referencias validas

As referencias externas abaixo sao livros, cursos universitarios, notas de aula,
slides de disciplinas ou materiais tecnicos. Nao use enciclopedias abertas como
referencia principal para este plano.

### Livro principal

- Tanenbaum, Andrew S.; Bos, Herbert. **Sistemas Operacionais Modernos**, 4a ed.

Trechos mais importantes da copia local:

| Tema | Secoes do Tanenbaum |
| --- | --- |
| Gerenciamento de memoria | Cap. 3, pp. 125-180 |
| Sem abstracao de memoria | Sec. 3.1, p. 125 |
| Espacos de enderecamento, swapping e memoria livre | Sec. 3.2, pp. 128-134 |
| Memoria virtual e paginacao | Sec. 3.3, pp. 134-144 |
| Algoritmos de substituicao de paginas | Sec. 3.4, pp. 144-153 |
| Sistemas de arquivos | Cap. 4, pp. 181-232 |
| Arquivos e diretorios | Sec. 4.1 e 4.2, pp. 182-193 |
| Implementacao de sistemas de arquivos | Sec. 4.3, pp. 193-205 |
| Gerenciamento e otimizacao de sistemas de arquivos | Sec. 4.4, pp. 205-221 |
| Entrada/saida | Cap. 5, pp. 233-300 |
| Hardware de E/S | Sec. 5.1, pp. 233-243 |
| Software de E/S | Sec. 5.2, pp. 243-246 |
| Camadas do software de E/S | Sec. 5.3, pp. 246-255 |

### Livro complementar gratuito

- [OSTEP - Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
  - [Address Spaces](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf)
  - [Address Translation](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-mechanism.pdf)
  - [Free-Space Management](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf)
  - [Introduction to Paging](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf)
  - [Swapping: Mechanisms](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys.pdf)
  - [Swapping: Policies](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf)
  - [Files and Directories](https://pages.cs.wisc.edu/~remzi/OSTEP/file-intro.pdf)
  - [File System Implementation](https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf)
  - [I/O Devices](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf)

### Material em portugues

- [Maziero/UFPR - Sistemas Operacionais: Conceitos e Mecanismos](https://wiki.inf.ufpr.br/maziero/doku.php?id=socm:start)
  - Pagina com textos, slides e videos por capitulo.
  - Use como alternativa em portugues quando Tanenbaum ou OSTEP estiverem longos
    demais para a revisao do dia.

### Resumos e notas de curso

- [UIC - Operating Systems Course Notes](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/)
  - [Main Memory](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/8_MainMemory.html)
  - [Virtual Memory](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/9_VirtualMemory.html)
  - [File-System Interface](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/11_FileSystemInterface.html)
  - [File-System Implementation](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/12_FileSystemImplementation.html)
  - [I/O Systems](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/13_IOSystems.html)

### Slides alternativos

- [MIT OCW 6.828 - Lecture Notes and Readings](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/pages/lecture-notes-and-readings/)
  - [Virtual Memory](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec4_notes/)
  - [Page Table Translation](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec4_handout/)
  - [Interrupts and Exceptions](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec5_notes/)
  - [File Systems](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec9_notes/)
  - [File System Performance](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec11_notes/)
- [Berkeley CS162 - Operating Systems and Systems Programming](https://cs162.org/)
  - [Virtual Memory 1](https://cs162.org/static/lectures/14-1up.pdf)
  - [Virtual Memory 2](https://cs162.org/static/lectures/15-1up.pdf)
  - [Virtual Memory 3](https://cs162.org/static/lectures/16-1up.pdf)
  - [General I/O](https://cs162.org/static/lectures/17-1up.pdf)
  - [File Systems 1](https://cs162.org/static/lectures/18-1up.pdf)
  - [File Systems 2](https://cs162.org/static/lectures/19-1up.pdf)

### Videos

- [MIT 6.1810 - Operating System Engineering](https://pdos.csail.mit.edu/6.828/2024/schedule.html)
- [MIT 6.S081 - Schedule com aulas em video](https://pdos.csail.mit.edu/6.S081/2020/schedule.html)
- [MIT 6.S081 Lecture 4: Page Tables](https://youtu.be/f1Hpjty3TT8)
- [MIT 6.S081 Lecture 9: Interrupts](https://youtu.be/zRnGNndcVEA)
- [MIT 6.S081 Lecture 14: File Systems](https://youtu.be/ADzLv1nRtR8)

### Livro tecnico complementar para E/S

- [Linux Device Drivers, 3rd Edition](https://lwn.net/Kernel/LDD3/)
  - [Chapter 9: Communicating with Hardware](https://lwn.net/images/pdf/LDD3/ch09.pdf)
  - [Chapter 10: Interrupt Handling](https://lwn.net/images/pdf/LDD3/ch10.pdf)
  - [Chapter 15: Memory Mapping and DMA](https://lwn.net/images/pdf/LDD3/ch15.pdf)

## Dia 1 - Gerenciamento de memoria: base, protecao e alocacao

**Material:** Aula 05 - Gerenciamento de Memoria; Tanenbaum cap. 3, secoes 3.1
e 3.2.

**Objetivo:** entender por que a memoria precisa ser gerenciada pelo sistema
operacional e como o SO protege, aloca, libera e reorganiza memoria antes de
entrar em paginacao.

**Alternativas rapidas**

- Portugues: Maziero/UFPR - [Hardware de memoria](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-14.pdf),
  [Uso da memoria](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-15.pdf)
  e [Alocacao de memoria](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-16.pdf).
- Resumo curto: [UIC Main Memory](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/8_MainMemory.html).
- Leitura objetiva: [OSTEP Address Spaces](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf)
  e [Free-Space Management](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf).
- Slides externos: [Berkeley CS162 - Virtual Memory 1](https://cs162.org/static/lectures/14-1up.pdf).

**Roteiro de 2h30**

- [ ] 35 min - Ler os slides da introducao ate a parte de memoria sem
      abstracao.
- [ ] 20 min - Escolher 1 alternativa rapida acima para reforcar o conceito.
- [ ] 25 min - Ler Tanenbaum 3.1 e 3.2, focando em espacos de enderecamento,
      swapping e gerenciamento de memoria livre.
- [ ] 15 min - Fazer uma tabela comparando mapa de bits e lista encadeada.
- [ ] 15 min - Fazer uma tabela comparando First Fit, Best Fit e Worst Fit.
- [ ] 30 min - Resolver a Lista 03, questoes 1 a 7, somente apos a teoria.
- [ ] 10 min - Corrigir e anotar erros.

**Pontos que precisam ficar claros**

- RAM e recurso limitado e compartilhado.
- O gerenciador de memoria controla regioes livres, regioes ocupadas,
  protecao, alocacao e liberacao.
- Programas nao devem acessar diretamente qualquer endereco fisico.
- Espaco de enderecamento cria uma visao privada de memoria para cada processo.
- Registrador base soma um deslocamento ao endereco logico.
- Registrador limite impede acesso fora da area permitida.
- Swapping move processos entre RAM e disco.
- Fragmentacao externa ocorre quando ha memoria livre total, mas espalhada.
- Compactacao move processos para juntar buracos.
- Coalescencia junta buracos vizinhos quando eles ja estao adjacentes.

**Tabela minima para preencher**

| Tecnica | Ideia central | Vantagem | Desvantagem |
| --- | --- | --- | --- |
| Mapa de bits | mapear quais unidades de alocações estão livres ou ocupadas | número de bits x tamanho da unidade de alocação é inversamente proporcional | busca linear para encontrar um bloco de memoria livre compatível com determinado processo é uma operação custosa |
| Lista encadeada | organizar blocos de memória em uma lista encadeada, onde cada nó tem 3 palavras (inicio, comprimento e próximo nó) e 1 bit (Processo ou Livre) | a busca linear é facilitada por meio de algoritmos de ordenação (crescente, decrescente) | fusão de blocos livres adjacentes é uma operação custosa |
| First Fit | encontrar o primeiro bloco de memória livre que cabe o processo | simplicidade | caso estatítico improvável de encaixe exato |
| Best Fit | encontrar o bloco de memória livre com o menor tamanho que cabe o processo | encaixa quase perfeito, menor fragmentação | maior tempo de busca, pois é preciso percorrer a lista inteira para encontrar o bloco adequado, outro ponto negativo são os blocos fragmentados gerados, minúsculos e inúteis |
| Worst Fit | encontrar o bloco de memória livre com o maior tamanho que cabe o processo | são gerados blocos fragmentados de tamanho útil | maior fragmentação de memória, não tem tanta vantagem em relação a outros algoritmos |
| Quick Fit | fragmentar a lista encadeada em uma lista de processos e outras listas de blocos livres, onde cada lista de blocos livres é categorizada por um tamanho solicitado frequentemente| é a operação de busca mais rápida | manutenção da ordenação e categorização, fusão de blocos livres adjacentes são operações custosas |

**Perguntas de treino**

1. Por que a memoria RAM e considerada um recurso compartilhado e limitado?
>Dentro da hierarquia de memória, a RAM é definida em gigabytes, volátil, velocidadem, tamanho e custo médios. Essas características determinam seus vantagens, desvantagem e onde deve ser usada. No caso, a Random Access Memory é utilizada para armazenar programas instanciados, dados e variáveis de execução. Nesse contexto, a RAM é limitada pelo seu custo e características técnicas de hardware (limitação de barramento, processador, etc.), além de ser compartilhada por vários processos, necessitando de um gerenciamento específico por parte do sistema operacional que define comportamentos de alocação, liberação, proteção, realocação e fragmentação, etc.

2. O que o registrador base faz?
> O registrador base é utilizado para armazenar o endereço de início de um processo na memória durante o tempo de execução.

3. O que o registrador limite impede?
> O registrador limite impede que um processo acesse endereços fora do intervalo definido pelo registrador base.

4. Por que dois programas assumindo endereco fisico 0 causam problema?
> Se dois programas assumirem o mesmo endereço físico 0, eles podem sobrepor dados e causar problemas de execução.

5. O que e swapping?
> Swapping é uma das abordagens para se lidar com sobrecarga de memória, consiste em um "rodízio" entre processos, seguindo esses passos: trazer cada processo em sua totalidade para a RAM, executa-lo por um tempo, coloca-lo de volta no disco. O seu uso está muito atrelado a estratégias de escalonamento, portante o "rodízio", citado anteriormente, possuí critério e lógica por trás.

6. Qual a relacao entre swapping e escalonamento?
> O swapping e escalonamento são complementares, pois o escalonamento determina qual processo deve ser executado, enquanto o swapping lida com a operação de troca de processos entre a memória principal e a secundária.

7. Qual a diferenca entre fragmentacao externa e interna?
> A fragmentação externa ocorre quando há espaços livres (fragmentos, a depender de seu tamanho pode ser inútil) entre processos, enquanto a fragmentação interna ocorre quando há espaços livres (memória subutilizada) dentro de um processo.

8. Como compactacao resolve fragmentacao externa?
> Ela resolve a fragmentação externa movendo todos os processos para baixo (início da memória), liberando espaço contínuo, que anteriormente estava fragmentado entre esses processos, e pronto para receber novos processos. Essa operações pode ser custosa para o processador.

9. Como coalescencia difere de compactacao?
> A coalescência é uma operação que une blocos de memória livres e adjacentes em um único bloco, tornando o espaço válido para alocação de novos processos. 
- [Processo A][Livre 100 KB][Livre 200 KB][Processo B] -> [Processo A][Livre 300 KB][Processo B]
> A compactação, por outro lado, move todos os processos para baixo (início da memória), liberando espaço contínuo, mas pode ser custosa para o processador.
- [Processo A][Livre 100 KB][Processo B][Livre 200 KB][Processo C] -> [Livre 300 KB][Processo A][Processo B][Processo C]

10. Compare First Fit, Best Fit e Worst Fit.
> Esses algoritmos são usados para alocar memória para processos, e cada um tem uma estratégia diferente para encontrar um bloco de memória adequado. 
- First Fit: encontra o primeiro bloco de memória que cabe o processo. Se destaca pela sua simplicidade e eficiência em encontrar um bloco disponível.
- Best Fit: encontra o bloco de memória mais adequado para o processo, ou seja, o de menor tamanho. Se destaca pela sua capacidade de encontrar um bloco de memória adequado, mas pode ser menos eficiente que o First Fit e gerar fragmentos (externos) minúsculos e inúteis.
- Worst Fit: encontra o bloco de memória mais adequado para o processo, ou seja, o de maior tamanho. Se destaca pela sua capacidade de gerar um fragmento que pode ser grande o suficiente para alocar outro processo, mas pode ser menos eficiente que o First Fit.

## Dia 2 - Memoria virtual, paginacao e substituicao de paginas

**Material:** Aula 05 - Gerenciamento de Memoria; Tanenbaum cap. 3, secoes 3.3
e 3.4.

**Objetivo:** dominar paginacao, traducao de enderecos e simulacao de
algoritmos de substituicao de paginas.

**Alternativas rapidas**

- Portugues: Maziero/UFPR - [Paginacao em disco](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-17.pdf)
  e [Topicos em gestao de memoria](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-18.pdf).
- Resumo curto: [UIC Virtual Memory](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/9_VirtualMemory.html).
- Video: [MIT 6.S081 Lecture 4: Page Tables](https://youtu.be/f1Hpjty3TT8).
- Slides externos: [MIT OCW - Virtual Memory](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec4_notes/),
  [MIT OCW - Page Table Translation](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec4_handout/),
  [Berkeley CS162 - Virtual Memory 2](https://cs162.org/static/lectures/15-1up.pdf)
  e [Berkeley CS162 - Virtual Memory 3](https://cs162.org/static/lectures/16-1up.pdf).
- Leitura objetiva: [OSTEP Introduction to Paging](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf),
  [Swapping: Mechanisms](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys.pdf)
  e [Swapping: Policies](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf).

**Roteiro de 2h30**

- [ ] 30 min - Ler nos slides a parte de memoria virtual e paginacao.
- [ ] 20 min - Escolher 1 alternativa rapida acima para reforcar paginacao ou
      page fault.
- [ ] 25 min - Ler Tanenbaum 3.3 e 3.4, focando em tabelas de paginas, page
      fault, bits de controle e algoritmos de substituicao.
- [ ] 15 min - Montar a folha de formulas de paginacao.
- [ ] 15 min - Resolver dois exemplos proprios de traducao de endereco.
- [ ] 35 min - Resolver a Lista 03, questoes 8 a 15, somente apos a teoria.
- [ ] 10 min - Corrigir a simulacao de FIFO, LRU e algoritmo otimo.

**Formulas que precisam ser memorizadas**

```text
numero da pagina = endereco virtual // tamanho da pagina
deslocamento = endereco virtual % tamanho da pagina
endereco fisico = moldura * tamanho da pagina + deslocamento
```

**Pontos que precisam ficar claros**

- Pagina virtual pertence ao espaco virtual do processo.
- Moldura fisica e um bloco da memoria RAM.
- Tabela de paginas mapeia paginas virtuais para molduras fisicas.
- O deslocamento nao muda durante a traducao.
- Bit de presenca indica se a pagina esta na RAM.
- Bits de protecao indicam permissoes de acesso.
- Bit R indica uso recente.
- Bit M indica modificacao.
- Pagina com M = 1 precisa ser escrita no disco antes de ser removida.
- FIFO remove a pagina mais antiga.
- LRU remove a pagina usada ha mais tempo.
- Algoritmo otimo remove a pagina que demorara mais para ser usada novamente.
- Segunda Chance e Relogio usam o bit R para evitar remover paginas usadas
  recentemente.
- NRU usa combinacoes dos bits R e M.

**Perguntas de treino**

1. O que e uma pagina virtual?
> Uma páguina virtual consiste um uma unidade resultande da divisão do espeço de enderelamento de um processo.

2. O que e uma moldura fisica?
> Uma moldura física é a correspondência direta de uma páguina virutal em uma posição física na RAM.

3. O que a tabela de paginas armazena?
> A tabela de páginas consiste em uma estrutura de dados que guarda a correspondência entre páginas virtuais e páginas físicas. 

4. Por que uma pagina pode ser colocada em qualquer moldura livre?
> Por que a tabela de páginas armazena a correspondência entre páginas virtuais e molduras físicas. Assim, o processo apresenta dois estados diferentes em diferentes níveis de abstração: contínuo na memória virtual e fragmentado na memória física.

5. Como calcular pagina e deslocamento?
6. Que parte do endereco permanece inalterada na traducao?
7. O que acontece quando a pagina esta ausente, mas e valida?
8. O que acontece quando a pagina e invalida?
9. Por que pagina com M = 1 da mais trabalho para remover?
10. Por que o algoritmo otimo nao pode ser usado diretamente em um sistema real?
11. Qual a diferenca entre FIFO e LRU?
12. Como Segunda Chance e Relogio usam o bit R?
13. Como NRU usa os bits R e M?

## Dia 3 - Sistema de arquivos: arquivos, diretorios e caminhos

**Material:** Aula 05 - Sistema de Arquivos; Tanenbaum cap. 4, secoes 4.1 e
4.2.

**Objetivo:** entender o sistema de arquivos como abstracao visivel ao usuario:
arquivos, tipos de arquivos, diretorios, caminhos e organizacao de diretorios.

**Alternativas rapidas**

- Portugues: Maziero/UFPR - [O conceito de arquivo](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-22.pdf),
  [Uso de arquivos](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-23.pdf)
  e [Diretorios e atalhos](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-25.pdf).
- Resumo curto: [UIC File-System Interface](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/11_FileSystemInterface.html).
- Video: [MIT 6.S081 Lecture 14: File Systems](https://youtu.be/ADzLv1nRtR8).
- Slides externos: [Berkeley CS162 - File Systems 1](https://cs162.org/static/lectures/18-1up.pdf).
- Leitura objetiva: [OSTEP Files and Directories](https://pages.cs.wisc.edu/~remzi/OSTEP/file-intro.pdf).

**Roteiro de 2h30**

- [ ] 35 min - Ler nos slides as partes "Arquivos" e "Diretorios".
- [ ] 20 min - Escolher 1 alternativa rapida acima para reforcar arquivos,
      diretorios e caminhos.
- [ ] 25 min - Ler Tanenbaum 4.1 e 4.2, focando em arquivos, diretorios,
      operacoes sobre arquivos, nomes e caminhos.
- [ ] 15 min - Fazer uma tabela com tipos de arquivos e exemplos.
- [ ] 15 min - Fazer uma tabela comparando diretorios de nivel unico, dois
      niveis e hierarquico.
- [ ] 30 min - Resolver a Lista 04, questoes 1 a 8, somente apos a teoria.
- [ ] 10 min - Corrigir e escrever um resumo de memoria.

**Pontos que precisam ficar claros**

- Arquivos sao a parte do SO mais visivel ao usuario.
- Arquivos sao manipulados por chamadas ao sistema operacional.
- Arquivo regular contem dados do usuario.
- Diretorio organiza nomes e localizacao de arquivos.
- Arquivo especial de caractere modela dispositivos de fluxo, como teclado.
- Arquivo especial de bloco modela dispositivos acessados por blocos, como
  discos.
- Arquivo ASCII e legivel como texto.
- Arquivo binario depende de formato especifico para interpretacao.
- Sistema case sensitive diferencia maiusculas e minusculas.
- Caminho absoluto parte da raiz.
- Caminho relativo parte do diretorio corrente.
- Diretorio hierarquico e o modelo mais flexivel.

**Tabela minima para preencher**

| Conceito | Definicao curta | Exemplo |
| --- | --- | --- |
| Arquivo regular | | |
| Diretorio | | |
| Arquivo especial de caractere | | |
| Arquivo especial de bloco | | |
| Arquivo ASCII | | |
| Arquivo binario | | |
| Caminho absoluto | | |
| Caminho relativo | | |

**Exercicio obrigatorio**

Considere o diretorio corrente:

```text
/usr/ast
```

Explique a que arquivo se refere:

```text
../lib/dictionary
```

**Perguntas de treino**

1. Por que arquivos sao uma parte visivel do sistema operacional?
2. Quais requisitos justificam armazenar informacoes em arquivos?
3. Qual a diferenca entre arquivo regular e diretorio?
4. Qual a diferenca entre arquivo especial de caractere e de bloco?
5. Qual a diferenca entre arquivo ASCII e binario?
6. O que significa case sensitive?
7. Qual a diferenca entre caminho absoluto e relativo?
8. Compare diretorio de nivel unico, dois niveis e hierarquico.
9. Qual a principal vantagem da organizacao hierarquica?

## Dia 4 - Sistema de arquivos: implementacao, alocacao e espaco livre

**Material:** Aula 05 - Sistema de Arquivos; Tanenbaum cap. 4, secoes 4.3 e
4.4.

**Objetivo:** entender como arquivos sao armazenados no disco e comparar as
principais estrategias de alocacao e gerenciamento de espaco livre.

**Alternativas rapidas**

- Portugues: Maziero/UFPR - [Sistemas de arquivos](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-24.pdf).
- Resumo curto: [UIC File-System Implementation](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/12_FileSystemImplementation.html).
- Slides externos: [MIT OCW - File Systems](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec9_notes/),
  [MIT OCW - File System Performance](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec11_notes/)
  e [Berkeley CS162 - File Systems 2](https://cs162.org/static/lectures/19-1up.pdf).
- Leitura objetiva: [OSTEP File System Implementation](https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf).

**Roteiro de 2h30**

- [ ] 35 min - Ler nos slides a parte de implementacao de sistema de arquivos.
- [ ] 20 min - Escolher 1 alternativa rapida acima para reforcar alocacao,
      FAT, i-node ou desempenho.
- [ ] 25 min - Ler Tanenbaum 4.3 e 4.4, focando em alocacao contigua, lista
      encadeada, FAT, i-nodes e gerenciamento de espaco em disco.
- [ ] 20 min - Fazer a tabela comparativa de tecnicas de alocacao.
- [ ] 15 min - Resumir mapa de bits de blocos livres e tamanho de bloco.
- [ ] 25 min - Resolver a Lista 04, questoes 9 a 13, somente apos a teoria.
- [ ] 10 min - Corrigir e revisar os erros da Lista 04 inteira.

**Pontos que precisam ficar claros**

- Arquivos sao armazenados em blocos de disco.
- Alocacao contigua guarda o arquivo em blocos consecutivos.
- Alocacao contigua facilita acesso sequencial e aleatorio, mas sofre com
  fragmentacao externa e crescimento do arquivo.
- Lista encadeada elimina fragmentacao externa, mas prejudica acesso aleatorio.
- FAT mantem a cadeia de blocos em uma tabela na memoria.
- FAT melhora a lista encadeada tradicional, mas pode consumir muita memoria em
  discos grandes.
- i-node guarda metadados e ponteiros para blocos do arquivo.
- i-node e carregado quando o arquivo esta aberto.
- Mapa de bits marca blocos livres e ocupados.
- Blocos muito grandes desperdicam espaco.
- Blocos muito pequenos aumentam a quantidade de metadados e acessos.

**Tabela minima para preencher**

| Tecnica | Como localiza blocos | Vantagem | Desvantagem | Acesso aleatorio |
| --- | --- | --- | --- | --- |
| Alocacao contigua | | | | |
| Lista encadeada | | | | |
| FAT | | | | |
| i-node | | | | |

**Perguntas de treino**

1. Qual a vantagem da alocacao contigua?
2. Qual a desvantagem da alocacao contigua?
3. Por que lista encadeada nao sofre fragmentacao externa?
4. Por que lista encadeada dificulta acesso aleatorio?
5. O que e FAT?
6. Em que a FAT melhora a lista encadeada tradicional?
7. O que e um i-node?
8. Por que i-nodes podem ser mais eficientes em memoria do que FAT?
9. Para que serve o mapa de bits de blocos livres?
10. Qual o problema de blocos muito grandes?
11. Qual o problema de blocos muito pequenos?

## Dia 5 - Dispositivos de E/S, revisao e simulado final

**Material:** Aula 07 - Dispositivos de Entrada e Saida; Tanenbaum cap. 5,
secoes 5.1, 5.2 e 5.3.

**Objetivo:** entender como o SO gerencia dispositivos, interrupcoes, DMA e
camadas de software de E/S; depois consolidar os tres temas da prova.

**Alternativas rapidas**

- Portugues: Maziero/UFPR - [Hardware de entrada/saida](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-19.pdf),
  [Software de entrada/saida](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-20.pdf)
  e [Dispositivos de armazenamento](https://wiki.inf.ufpr.br/maziero/lib/exe/fetch.php?media=socm:socm-slides-21.pdf).
- Resumo curto: [UIC I/O Systems](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/13_IOSystems.html).
- Video: [MIT 6.S081 Lecture 9: Interrupts](https://youtu.be/zRnGNndcVEA).
- Slides externos: [MIT OCW - Interrupts and Exceptions](https://ocw.mit.edu/courses/6-828-operating-system-engineering-fall-2012/resources/mit6_828f12_lec5_notes/)
  e [Berkeley CS162 - General I/O](https://cs162.org/static/lectures/17-1up.pdf).
- Leitura objetiva: [OSTEP I/O Devices](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf).
- Tecnico opcional: [Linux Device Drivers - Interrupt Handling](https://lwn.net/images/pdf/LDD3/ch10.pdf)
  e [Memory Mapping and DMA](https://lwn.net/images/pdf/LDD3/ch15.pdf).

**Roteiro de 2h30**

- [ ] 30 min - Ler os slides de E/S.
- [ ] 20 min - Escolher 1 alternativa rapida acima para reforcar interrupcoes,
      registradores, drivers ou DMA.
- [ ] 25 min - Ler Tanenbaum 5.1, 5.2 e 5.3, focando em hardware de E/S,
      software de E/S, interrupcoes, DMA, drivers e camadas.
- [ ] 20 min - Fazer tabela comparando E/S programada, E/S por interrupcao e
      DMA.
- [ ] 30 min - Resolver a Lista 05 inteira, somente apos a teoria.
- [ ] 25 min - Fazer o simulado final sem consultar.

**Pontos que precisam ficar claros**

- O SO pode ser visto como maquina estendida e como gerenciador de recursos.
- Dispositivos de bloco transferem dados em blocos enderecaveis.
- Dispositivos de caractere transferem fluxo de caracteres.
- Dispositivo tem parte mecanica e parte eletronica.
- Controlador/adaptador expoe registradores e buffers.
- Drivers fazem a ponte entre SO e hardware especifico.
- E/S programada pode desperdicar CPU com espera ocupada.
- E/S por interrupcao libera a CPU enquanto o dispositivo trabalha.
- DMA transfere blocos entre dispositivo e memoria com menor participacao da
  CPU.
- Interrupcao exige salvar contexto, identificar fonte, executar tratador e
  retornar.
- Camadas de software de E/S escondem detalhes do hardware das camadas mais
  altas.

**Tabela minima para preencher**

| Tecnica | Como funciona | Vantagem | Desvantagem |
| --- | --- | --- | --- |
| E/S programada | | | |
| E/S por interrupcao | | | |
| DMA | | | |

**Perguntas de treino**

1. O que significa ver o SO como maquina estendida?
2. O que significa ver o SO como gerenciador de recursos?
3. Qual a diferenca entre dispositivo de bloco e de caractere?
4. Qual a diferenca entre componente mecanico e eletronico de um dispositivo?
5. O que sao registradores de controle, estado e dados?
6. Qual a diferenca entre E/S isolada e E/S mapeada na memoria?
7. O que e espera ocupada?
8. Por que E/S programada pode desperdicar CPU?
9. O que acontece quando um dispositivo gera uma interrupcao?
10. O que e DMA?
11. Por que DMA reduz o numero de interrupcoes?
12. Qual o papel do driver?
13. Qual o papel do manipulador de interrupcao?

## Simulado final

Responda sem consultar o material. Depois, corrija usando os slides, o
Tanenbaum e seus resumos.

1. Quais sao as responsabilidades do gerenciador de memoria?
2. Explique registrador base e registrador limite usando um exemplo numerico.
3. Diferencie fragmentacao externa, compactacao e coalescencia.
4. Aplique First Fit, Best Fit e Worst Fit para um processo de 40 MB nos
   buracos: 20 MB, 60 MB, 35 MB, 100 MB, 50 MB.
5. Em paginas de 4 KB, traduza o endereco virtual 20500 sabendo que a pagina
   esta na moldura 3.
6. Explique o que acontece quando uma pagina esta ausente, mas e valida.
7. Compare FIFO, LRU e algoritmo otimo.
8. Por que o algoritmo otimo nao e usado diretamente?
9. Diferencie arquivo regular, diretorio, arquivo especial de caractere e
   arquivo especial de bloco.
10. Explique caminho absoluto e relativo usando `/usr/ast` e
    `../lib/dictionary`.
11. Compare diretorio de nivel unico, dois niveis e hierarquico.
12. Compare alocacao contigua, lista encadeada, FAT e i-node.
13. Por que i-node pode usar menos memoria que FAT?
14. Explique o impacto de blocos muito grandes e muito pequenos.
15. Diferencie dispositivo de bloco e dispositivo de caractere.
16. Compare E/S programada, E/S por interrupcao e DMA.
17. Explique espera ocupada.
18. Descreva o ciclo de atendimento de uma interrupcao de E/S.

## Checklist final de dominio

Antes da prova, voce deve conseguir explicar sem consultar:

- [ ] Responsabilidades do gerenciador de memoria.
- [ ] Endereco fisico, endereco logico e espaco de enderecamento.
- [ ] Registrador base e registrador limite.
- [ ] Swapping e sua relacao com escalonamento.
- [ ] Fragmentacao externa, compactacao e coalescencia.
- [ ] Mapa de bits e lista encadeada para memoria livre.
- [ ] First Fit, Best Fit, Worst Fit e Next Fit.
- [ ] Pagina virtual, moldura fisica e tabela de paginas.
- [ ] Calculo de pagina, deslocamento e endereco fisico.
- [ ] Fragmentacao interna em paginacao.
- [ ] Bits de presenca, protecao, R e M.
- [ ] FIFO, LRU, otimo, Segunda Chance, Relogio e NRU.
- [ ] Arquivos regulares, diretorios e arquivos especiais.
- [ ] Arquivos ASCII e binarios.
- [ ] Case sensitive.
- [ ] Caminho absoluto e relativo.
- [ ] Diretorio de nivel unico, dois niveis e hierarquico.
- [ ] Alocacao contigua, lista encadeada, FAT e i-node.
- [ ] Mapa de bits de blocos livres.
- [ ] Efeito do tamanho de bloco.
- [ ] SO como maquina estendida e gerenciador de recursos.
- [ ] Dispositivos de bloco e de caractere.
- [ ] Registradores, controladores e buffers.
- [ ] E/S programada, interrupcao e DMA.
- [ ] Espera ocupada.
- [ ] Ciclo de atendimento de interrupcao.
- [ ] Driver e manipulador de interrupcao.
