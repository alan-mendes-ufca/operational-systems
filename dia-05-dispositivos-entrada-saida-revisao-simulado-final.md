# Dia 5 - Dispositivos de E/S, revisão e simulado final

## Sumário

- [Papel do SO e componentes de hardware de E/S](#dia-05-fundamentos) (seções 1 e 2)
- [Dispositivos de bloco e caractere; acesso a controladores](#dia-05-dispositivos) (seções 3 e 4)
- [E/S programada, polling e espera ocupada](#dia-05-polling) (seção 5)
- [Interrupções e seu ciclo de atendimento](#dia-05-interrupcoes) (seção 6)
- [DMA e comparação entre as estratégias de E/S](#dia-05-dma) (seções 7 e 8)

## Objetivo da revisão

Ao final deste estudo, o aluno deve conseguir:

1. Explicar o SO como máquina estendida e gerenciador de recursos.
2. Diferenciar dispositivo, controlador, registradores, driver e manipulador de interrupção.
3. Diferenciar dispositivos de bloco e de caractere.
4. Explicar E/S programada, E/S por interrupção e DMA como fluxos de controle e dados.
5. Descrever o ciclo de atendimento de uma interrupção de E/S.
6. Distinguir E/S isolada de E/S mapeada em memória.
7. Explicar por que camadas de software de E/S existem e quais compromissos fazem.
8. Integrar E/S aos temas de memória virtual, arquivos, processos e escalonamento.

O modelo mental central é este:

> O programa pede uma operação abstrata, como ler um arquivo. O SO traduz o pedido em comandos para um driver; o driver configura um controlador; o controlador coordena o dispositivo; e a conclusão volta ao SO por consulta, interrupção ou DMA. A aplicação não precisa conhecer registradores nem protocolos elétricos.

---

<a id="dia-05-fundamentos"></a>

## 1. Por que E/S é responsabilidade do sistema operacional?

Dispositivos de entrada e saída são muito diferentes entre si: teclado, disco, SSD, placa de rede, impressora, tela, câmera e temporizador variam em velocidade, protocolo, unidade de transferência, erros e modo de operação. Se cada aplicação precisasse controlar cada dispositivo diretamente, programas seriam inseguros, pouco portáveis e difíceis de escrever.

O SO resolve esse problema de duas maneiras complementares:

| Visão | Papel do SO | Exemplo em E/S |
|---|---|---|
| Máquina estendida | Oferece abstrações simples sobre hardware complexo | `read()`, `write()`, arquivo, socket, terminal |
| Gerenciador de recursos | Arbitra acesso, protege dispositivos e busca eficiência | decide quem usa a impressora, mantém filas e limita acesso ao disco |

```mermaid
flowchart TB
    APP[Aplicação] -->|read, write, open| API[API e chamadas de sistema]
    API --> KERNEL[Subsistema de E/S do SO]
    KERNEL --> DRIVER[Driver específico]
    DRIVER --> CTRL[Controlador ou adaptador]
    CTRL --> DEV[Dispositivo físico]
    DEV --> CTRL
    CTRL -->|status ou interrupção| DRIVER
    DRIVER --> KERNEL
    KERNEL --> APP
```

Gatilho de prova:

> A aplicação pede “leia estes dados”; o driver sabe “quais registradores, comandos e protocolos” são necessários para um dispositivo específico.

---

## 2. As peças de hardware: dispositivo, controlador e barramento

É útil separar o recurso físico da lógica que conversa com a CPU.

| Elemento | Função | Exemplo |
|---|---|---|
| Dispositivo | Executa a função de E/S no mundo físico ou na rede | disco, teclado, NIC, impressora |
| Parte mecânica ou física | Produz, captura, move ou apresenta informação | cabeças e motor de um HDD, teclas, sensor de câmera |
| Controlador ou adaptador | Implementa protocolo do dispositivo e expõe interface à CPU | controlador NVMe, placa de rede, controlador USB |
| Barramento ou interconexão | Caminho compartilhado entre CPU, memória e controladores | PCIe, USB, interconexão do SoC |
| Driver | Software do kernel que controla uma classe ou modelo de dispositivo | driver de rede, teclado ou armazenamento |

Nem todo dispositivo moderno possui parte mecânica. Um SSD, por exemplo, é eletrônico; um HDD combina componentes mecânicos e eletrônicos. A separação importante é: o **controlador** oferece uma interface programável, enquanto o **dispositivo** realiza a função de E/S.

```mermaid
flowchart LR
    CPU[CPU] <--> BUS[Barramento ou interconexão]
    RAM[Memória RAM] <--> BUS
    BUS <--> C1[Controlador de disco]
    BUS <--> C2[Controlador de rede]
    BUS <--> C3[Controlador USB]
    C1 <--> DISK[SSD ou HDD]
    C2 <--> NET[Rede]
    C3 <--> KEY[Teclado]
```

### Registradores e buffers do controlador

O controlador expõe pequenas áreas de estado que o driver lê ou escreve.

| Estrutura | Quem acessa | Uso típico |
|---|---|---|
| Registrador de dados de entrada | CPU/driver lê | recebe dado ou evento do dispositivo |
| Registrador de dados de saída | CPU/driver escreve | envia dado ou comando simples ao controlador |
| Registrador de estado | CPU/driver lê | verifica `pronto`, `ocupado`, `erro` ou `concluído` |
| Registrador de controle | CPU/driver escreve | inicia operação, define modo, reconhece evento, habilita interrupção |
| Buffer ou fila do controlador | controlador e, conforme o caso, CPU/DMA | acumula dados e reduz diferença de velocidade |

Uma operação de leitura pode seguir este padrão simplificado:

1. O driver grava endereço, tamanho e comando em registradores ou em uma fila do controlador.
2. O controlador marca-se como ocupado e aciona o dispositivo.
3. O dispositivo produz os dados.
4. O controlador os mantém em buffer ou os transfere à RAM.
5. O controlador atualiza estado e notifica a CPU, se necessário.

> Registradores não são memória RAM comum: ler ou escrever um registrador pode acionar uma operação de hardware e ter efeitos observáveis.

---

<a id="dia-05-dispositivos"></a>

## 3. Dispositivos de bloco e de caractere

Essa classificação descreve a interface de acesso, não o valor ou a modernidade do dispositivo.

| Tipo | Unidade lógica | Acesso típico | Exemplos | Consequência |
|---|---|---|---|---|
| Dispositivo de bloco | blocos endereçáveis de tamanho fixo | leitura e escrita em posições específicas | discos, SSDs, cartões de armazenamento | favorece acesso aleatório e sistemas de arquivos |
| Dispositivo de caractere | fluxo ordenado de caracteres ou bytes | leitura/escrita sequencial | teclado, terminal, porta serial | não possui, em geral, uma posição aleatória útil |

Um dispositivo de bloco permite pedir, conceitualmente, “leia o bloco 420”. Um dispositivo de caractere entrega ou recebe uma sequência conforme ela é produzida, como teclas digitadas. Em sistemas reais, as fronteiras não são absolutas: placas de rede, temporizadores e GPUs possuem interfaces próprias; a classificação ainda é útil para modelar operações básicas.

Gatilho de prova:

> Bloco: posição endereçável e acesso aleatório. Caractere: fluxo sequencial.

---

## 4. Como a CPU acessa controladores

Controladores podem ser acessados de duas formas principais.

| Técnica | Ideia | Vantagem | Risco ou custo |
|---|---|---|
| E/S isolada, por portas | Há espaço de endereços próprio para portas de E/S e instruções específicas | separa claramente memória e dispositivo | exige instruções e mecanismos próprios da arquitetura |
| E/S mapeada em memória (MMIO) | Registradores do dispositivo aparecem em uma faixa do espaço de endereços da CPU | usa instruções normais de carga e armazenamento | consome endereços e requer proteção, ordenação e cuidado com cache |

```mermaid
flowchart LR
    CPU[CPU] -->|in/out ou instruções específicas| PORT[Porta de E/S]
    PORT --> CTRL1[Controlador]
    CPU -->|load/store em endereço reservado| MMIO[Região MMIO]
    MMIO --> CTRL2[Controlador]
```

**E/S mapeada em memória não é DMA.**

- Em MMIO, a CPU executa uma leitura ou escrita para acessar registradores do dispositivo.
- Em DMA, o controlador transfere dados entre dispositivo e RAM sem que a CPU copie cada unidade pelos registradores.

Em ambos os casos, o acesso a registradores deve ser protegido: permitir que qualquer processo de usuário controle um disco ou uma placa de rede comprometeria isolamento e segurança.

---

<a id="dia-05-polling"></a>

## 5. E/S programada: polling e espera ocupada

Na E/S programada, também chamada de *programmed I/O* ou PIO em muitos contextos, a CPU executa explicitamente as operações de transferência e consulta o estado do dispositivo.

```mermaid
sequenceDiagram
    participant CPU
    participant D as Driver
    participant C as Controlador
    participant Dev as Dispositivo

    CPU->>D: solicita operação
    D->>C: escreve comando e dados
    loop polling
        D->>C: lê registrador de estado
        C-->>D: ocupado ou pronto
    end
    C->>Dev: executa operação física
    Dev-->>C: dados ou conclusão
    D->>C: lê dados ou estado final
    D-->>CPU: operação concluída
```

**Espera ocupada** (*busy waiting*) ocorre quando a CPU executa repetidamente um teste, como “o bit `ocupado` já foi limpo?”, sem realizar outro trabalho útil nesse intervalo.

```text
enquanto status == OCUPADO:
    consultar status novamente
```

Vantagens possíveis:

- implementação simples;
- baixa latência quando a espera é muito curta;
- pode ser melhor que interrupções para dispositivos rápidos ou em trechos críticos pequenos, pois interrupções também têm custo.

Desvantagens:

- se a operação demora, a CPU fica indisponível para outros processos;
- o custo cresce com a duração da espera;
- em transferências grandes, a CPU pode gastar muito tempo copiando dados por registradores.

> Espera ocupada não é sempre um erro. Ela é ruim quando o tempo de espera é grande em comparação ao custo de realizar outro trabalho ou atender uma interrupção.

---

<a id="dia-05-interrupcoes"></a>

## 6. E/S por interrupção

Na E/S por interrupção, a CPU inicia a operação e pode executar outro processo enquanto o dispositivo trabalha. Quando precisa de atenção ou conclui o pedido, o controlador gera uma interrupção de hardware.

```mermaid
sequenceDiagram
    participant P as Processo
    participant CPU
    participant D as Driver
    participant C as Controlador
    participant Dev as Dispositivo

    P->>CPU: pede E/S
    CPU->>D: inicia pedido
    D->>C: configura comando
    C->>Dev: inicia operação
    CPU->>CPU: executa outro trabalho
    Dev-->>C: conclui ou produz dado
    C-->>CPU: interrupção
    CPU->>D: executa manipulador
    D->>C: lê estado, dados e reconhece evento
    D-->>P: acorda processo ou entrega resultado
```

### Ciclo de atendimento de uma interrupção

Os detalhes exatos dependem da arquitetura, mas o modelo geral é:

1. O dispositivo ou controlador sinaliza uma requisição de interrupção.
2. O controlador de interrupções identifica, prioriza e encaminha a fonte à CPU.
3. A CPU interrompe o fluxo normal em ponto seguro e salva o estado mínimo necessário.
4. A CPU entra em modo privilegiado e consulta o vetor/tabela de interrupções.
5. O manipulador identifica a causa, lê o estado e reconhece ou limpa a condição de interrupção.
6. O driver registra a conclusão, transfere dados que ainda dependam da CPU e acorda processos que esperavam pelo evento.
7. Trabalho demorado pode ser adiado para contexto posterior; o manipulador deve devolver o controle rapidamente.
8. A CPU restaura o contexto e retorna. O escalonador pode escolher processo diferente do interrompido.

```mermaid
flowchart TD
    A[Controlador conclui ou precisa de serviço] --> B[Solicita interrupção]
    B --> C[Controlador de interrupções prioriza e roteia]
    C --> D[CPU salva contexto e entra no kernel]
    D --> E[Consulta vetor de interrupções]
    E --> F[Manipulador confirma fonte e lê estado]
    F --> G[Driver reconhece evento e atualiza pedido]
    G --> H[Desbloqueia processo ou agenda trabalho adiado]
    H --> I[Retorno de interrupção]
    I --> J[Retoma ou escalona outro processo]
```

### Interrupção, exceção e chamada de sistema

| Evento | Origem | Relação com a instrução atual | Exemplo |
|---|---|---|---|
| Interrupção de hardware | evento externo à CPU | assíncrona para o fluxo do processo | conclusão de disco, chegada de pacote, timer |
| Exceção | execução de uma instrução | síncrona | divisão por zero, instrução inválida, page fault |
| Trap ou chamada de sistema | instrução intencional do processo | síncrona | `read()`, `write()`, criação de processo |

As arquiteturas podem usar mecanismos semelhantes de transferência para o kernel, mas causas e tratamentos são diferentes. Não chame todo evento de “interrupção” sem distinguir a origem.

### Vantagens e custos

| Vantagem | Custo |
|---|---|
| Libera a CPU durante a maior parte da espera | salvar/restaurar contexto e executar manipulador custa tempo |
| Reage quando o dispositivo realmente precisa de serviço | muitos eventos pequenos podem causar excesso de interrupções |
| Combina com processos bloqueados e escalonamento | a CPU ainda pode copiar dados se DMA não for usado |

> Interrupção elimina a espera ocupada longa, mas não elimina automaticamente o custo de transferir dados.

---

<a id="dia-05-dma"></a>

## 7. DMA: transferência direta entre dispositivo e memória

DMA (*Direct Memory Access*) é usado quando copiar dados unidade por unidade pela CPU seria caro. A CPU configura uma transferência e o controlador DMA, muitas vezes integrado ao próprio dispositivo, movimenta o bloco entre o dispositivo e a RAM.

```mermaid
flowchart LR
    CPU[CPU] -->|configura endereço, tamanho e direção| DMA[Controlador DMA]
    DMA -->|comando| CTRL[Controlador do dispositivo]
    DEV[Dispositivo] <--> CTRL
    CTRL <==>|bloco de dados| RAM[Memória RAM]
    DMA -->|interrupção de conclusão| CPU
```

Fluxo conceitual:

1. O processo solicita ler ou escrever um bloco.
2. O SO e o driver validam a operação e preparam uma área de memória apropriada.
3. A CPU programa o DMA com endereço de memória, tamanho, direção e, em controladores modernos, uma lista de segmentos.
4. O controlador transfere os dados entre dispositivo e RAM.
5. Ao terminar ou falhar, o controlador gera uma interrupção.
6. O driver verifica resultado, libera recursos e acorda o processo ou encaminha os dados.

### O que DMA reduz e o que DMA não elimina

| DMA reduz | DMA não elimina |
|---|---|
| cópia de cada byte ou palavra pela CPU | configuração inicial pelo driver |
| número de interrupções em relação a uma por unidade | interrupção de conclusão e tratamento de erros |
| ocupação da CPU em transferências grandes | competição por barramento e memória |
| participação direta da CPU durante a transferência | validação, proteção, cache/coerência e escalonamento |

DMA não permite que qualquer processo entregue um endereço arbitrário ao dispositivo. O kernel precisa garantir que o controlador só acesse memória autorizada. Sistemas modernos podem usar IOMMU para limitar os endereços que um dispositivo alcança; drivers também precisam impedir que buffers sejam reutilizados antes do término da transferência.

Gatilho de prova:

> Em DMA, a CPU configura e recebe a conclusão; o controlador move o bloco. Em E/S programada, a CPU move os dados explicitamente.

---

## 8. Comparação: E/S programada, interrupção e DMA

| Técnica | Quem verifica conclusão? | Quem transfere os dados principais? | Melhor cenário típico | Principal custo |
|---|---|---|---|---|
| E/S programada / polling | CPU consulta repetidamente | CPU | operação muito curta ou dispositivo muito rápido | espera ocupada e uso de CPU |
| E/S por interrupção | dispositivo notifica CPU | CPU ou controlador com buffer | eventos esparsos e transferências pequenas ou moderadas | custo por interrupção |
| DMA | dispositivo notifica no fim ou por blocos | controlador DMA entre dispositivo e RAM | transferências grandes e alta taxa de dados | preparação, proteção e competição no barramento |

Não há técnica universalmente “mais rápida”. A decisão depende de volume de dados, frequência de eventos, latência, custo de interrupção, capacidade do controlador e necessidade de concorrência.

```mermaid
mindmap
  root((Estratégias de E/S))
    Programada
      "CPU consulta status"
      "CPU move dados"
      "Risco de espera ocupada"
    Interrupção
      "Dispositivo avisa CPU"
      "CPU trabalha enquanto espera"
      "Custo por evento"
    DMA
      "CPU configura transferência"
      "Controlador move bloco"
      "Interrupção ao concluir"
```
