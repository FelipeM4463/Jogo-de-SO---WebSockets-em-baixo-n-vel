# Documento de Design de Projeto (PDD) — Jogo Concorrente Multiplayer com Threads e Semáforos

Esse Documento de Design de Projeto (PDD - Program Design Document) estabelece a arquitetura técnica, o modelo de concorrência e o plano de desenvolvimento para o jogo multiplayer projetado no âmbito da disciplina SSC0140 — Sistemas Operacionais I da Universidade de São Paulo (ICMC-USP), ministrada pela Profa. Kalinka Castelo Branco. O objetivo central deste documento é servir como guia de engenharia de software para o grupo de desenvolvimento, combinando o rigor exigido nos conceitos de sistemas operacionais — especificamente threads POSIX, sincronização por semáforos e comunicação via chamadas de sistema de rede — com seções estruturadas para a especificação do tema visual, mecânicas do jogo e interface gráfica.

---

## 1. Visão Geral e Objetivos do Projeto

Conforme determinado pela especificação do trabalho prático da disciplina, a meta fundamental da aplicação é demonstrar o uso correto e eficiente de concorrência através do gerenciamento de múltiplas linhas de controle (threads) e o controle de acesso a regiões críticas e filas de eventos por meio de semáforos. O trabalho prioriza a correção da engenharia de concorrência e a prevenção de condições de corrida em relação à complexidade visual ou gráfica.

```
                    +---------------------------------------+
                    |           SERVIDOR DO JOGO            |
                    |                                       |
                    |  +---------------------------------+  |
                    |  |   Thread de Aceitação (Accept)  |  |
                    |  +---------------------------------+  |
                    |                   |                   |
                    |                   v                   |
                    |  +---------------------------------+  |
                    |  | Threads de Leitura (Receivers)  |  |
                    |  +---------------------------------+  |
                    |                   |                   |
                    |                   v (Fila Comandos)   |
                    |            Semáforo Contador          |
                    |                   |                   |
                    |                   v                   |
                    |  +---------------------------------+  |
                    |  |   Thread Principal (Game Loop)  |  |
                    |  +---------------------------------+  |
                    |                   |                   |
                    |        Semáforo Mutex (Mapa)          |
                    +---------------------------------------+
                                        ^
                                        |  Sockets TCP POSIX
                                        v
                 +-------------------------------+-------------------------------+
                 |                               |                               |
                 v                               v                               v
        +-----------------+             +-----------------+             +-----------------+
        |  Cliente 1 (P1) |             |  Cliente 2 (P2) |             |  Cliente N (PN) |
        +-----------------+             +-----------------+             +-----------------+
```

### 1.1 Metas de Projeto e Pesos de Avaliação
O projeto foi estruturado para atender diretamente aos critérios de pontuação definidos na ementa de avaliação da disciplina SSC0140:

| Componente de Avaliação | Peso na Nota Final | Foco Técnico e Entregáveis Associados |
| :--- | :--- | :--- |
| **Sincronização por Semáforos** | **35%** | Utilização correta da biblioteca POSIX (`<semaphore.h>`) com semáforos binários para exclusão mútua na região crítica do mapa e semáforos contadores para sincronização do padrão Produtor-Consumidor na fila de comandos. |
| **Gerenciamento de Threads** | **35%** | Arquitetura multithreaded utilizando `pthread_create` e `pthread_join`/`pthread_exit`, dividindo responsabilidades entre thread principal de simulação, thread escutadora de conexões e threads trabalhadoras para E/S de cada cliente. |
| **Documentação e Apresentação** | **30%** | Manual de instalação e execução, explicação conceitual e prática no código-fonte, e gravação do vídeo demonstrativo com participação ativa de todos os integrantes do grupo. |

---

## 2. Arquitetura de Concorrência e Threads

O modelo de concorrência adota a biblioteca POSIX Threads (`pthreads`), nativa de sistemas operacionais baseados em Unix/Linux, aproveitando o compartilhamento do espaço de endereçamento do processo principal entre as threads do servidor. Isso reduz drasticamente o overhead de criação e chaveamento de contexto se comparado ao modelo tradicional de múltiplos processos independentes.

### 2.1 Mapeamento das Threads do Servidor

O servidor do jogo é composto por três categorias distintas de fluxos de execução concorrentes:

1. **Thread Principal (Game Loop / Simulação):**
   - **Responsabilidade:** Inicializa as estruturas globais de dados, cria as pilhas de semáforos, instancia a thread de rede e executa o ciclo contínuo do jogo.
   - **Comportamento:** Processa os comandos pendentes na fila compartilhada, recalcula as posições dos jogadores, detecta colisões, atualiza a pontuação e dispara o estado atualizado do mundo para todos os clientes conectados.
2. **Thread Escutadora de Conexões (`Accept Thread`):**
   - **Responsabilidade:** Aguarda a chegada de novos clientes no socket mestre da aplicação.
   - **Comportamento:** Executa a chamada de sistema bloqueante `accept()`. Ao receber uma nova solicitação de conexão de um cliente, aloca uma nova estrutura de dados para o jogador e dispara imediatamente uma thread dedicada para atender aquele socket individual.
3. **Threads de Leitura/Atendimento por Cliente (`Worker Receiver Threads`):**
   - **Responsabilidade:** Gerenciar a comunicação dedicada de Entrada/Saída com um cliente específico.
   - **Comportamento:** Fica bloqueada na chamada de sistema `recv()` ou `read()` aguardando mensagens enviadas pela rede pelo respectivo cliente. Como a operação de E/S na rede possui latência imprevisível, a alocação de threads separadas evita o travamento do servidor inteiro caso um jogador sofra oscilação de rede ou se desconecte.

---

## 3. Mecanismos de Sincronização e Semáforos

A execução concorrente de múltiplas threads dentro do mesmo espaço de endereçamento exige um mecanismo de sincronização rigoroso. Sem o controle adequado, interrupções imprevisíveis do escalonador do sistema operacional resultam em condições de corrida (*race conditions*) e incerteza no estado do jogo. O projeto adota a API POSIX Semaphores (`<semaphore.h>`) para tratar duas situações críticas:

### 3.1 Exclusão Mútua na Região Crítica (Semáforo Binário)
- **Problema:** O mapa do jogo e a lista de posições dos jogadores constituem uma variável global compartilhada. Se a thread do Game Loop tentar ler as coordenadas para renderizar o estado no exato momento em que uma thread de cliente está alterando a coordenada de um jogador, a integridade dos dados será corrompida.
- **Solução:** Utiliza-se um semáforo binário (`sem_mutex_mapa`), inicializado com o valor `1`. Toda thread que necessita ler ou escrever na estrutura do mapa deve executar `sem_wait(&sem_mutex_mapa)` para decrementar o semáforo. Ao término da manipulação, a thread executa `sem_post(&sem_mutex_mapa)` para liberar o recurso.

### 3.2 Sincronização Produtor-Consumidor (Semáforo Contador)
- **Problema:** O Game Loop não deve consumir 100% de tempo de CPU em chamadas repetitivas de verificação (*busy waiting*) quando não houver novos comandos enviados pelos jogadores.
- **Solução:** Implementa-se uma fila circular de comandos associada a um semáforo contador (`sem_contador_fila`), inicializado em `0`.
  - **Produtores (Threads dos Clientes):** Ao receberem um pacote da rede via `recv()`, garantem acesso à fila via semáforo de exclusão mútua, inserem o comando na fila e chamam `sem_post(&sem_contador_fila)` para incrementar o contador de eventos disponíveis.
  - **Consumidor (Thread do Game Loop):** Invoca `sem_wait(&sem_contador_fila)`. Se o valor do semáforo for zero, o sistema operacional transiciona a thread do Game Loop para o estado **Bloqueado (Waiting)**. Assim que um cliente insere um comando e aciona `sem_post`, o SO acorda a thread consumidora para processar o evento.

---

## 4. Comunicação em Rede e Protocolo Socket

A camada de rede foi projetada utilizando a API padrão de Sockets POSIX (família `AF_INET`, tipo `SOCK_STREAM` para protocolo TCP), eliminando a complexidade de implementação do protocolo WebSocket completo (como o handshake HTTP e enquadramento de frames binários) e focando em chamadas de sistema nativas de C/C++.

### 4.1 Estrutura dos Pacotes de Dados
Para garantir eficiência e simplicidade na serialização, as mensagens trocadas entre Cliente e Servidor utilizam estruturas de dados binárias fixas em C/C++ (`structs` C):

```c
// Estrutura de Pacote do Cliente para o Servidor (Comando de Entrada)
typedef struct {
    int id_jogador;         // Identificador único do cliente
    char tipo_comando;      // 'W' (Cima), 'S' (Baixo), 'A' (Esquerda), 'D' (Direita), 'J' (Ação)
    unsigned int sequencia; // Número de sequência do pacote
} PacoteEntradaCliente;

// Estrutura de Pacote do Servidor para o Cliente (Atualização de Estado)
typedef struct {
    int id_jogador;
    int pos_x;
    int pos_y;
    int pontuacao;
    int estado_jogo;        // 0: Em Andamento, 1: Vitória, 2: Derrota
} EstadoJogador;

typedef struct {
    int qtd_jogadores;
    EstadoJogador jogadores[4]; // Suporte para até 4 jogadores simultâneos
} PacoteEstadoMundo;
```

### 4.2 Sequência de Sockets e Chamadas de Sistema (Syscalls)
1. **Lado Servidor:** Chamadas `socket()` $\rightarrow$ `bind()` (associação à porta TCP) $\rightarrow$ `listen()` (abertura da fila de escuta) $\rightarrow$ `accept()` (bloqueante para cada novo cliente) $\rightarrow$ `recv()`/`send()` dentro das threads trabalhadoras.
2. **Lado Cliente:** Chamadas `socket()` $\rightarrow$ `connect()` (conexão ao IP e Porta do servidor) $\rightarrow$ `send()` (envio de comandos) e `recv()` (recebimento do estado do mundo).

---

## 5. Especificação do Tema e Mecânicas do Jogo [Seção a Preencher pelo Grupo]

*Esta seção do PDD é reservada para a especificação do tema narrativo e das regras de jogabilidade que o grupo escolher implementar.*

### 5.1 Proposta Narrativa e Estética
- **Nome Proposto para o Jogo:** *[Inserir Nome do Jogo]*
- **Tema / Ambientação:** *[Exemplos: Labirinto Competitivo de Sobrevivência, Batalha de Tanques em Arena, Coleta Espacial de Recursos, Pac-Man Multiplayer]*
- **Descrição do Objetivo do Jogador:** *[Descrever a meta dos jogadores, ex: coletar mais itens que o oponente em 120 segundos evitando obstáculos no mapa]*

### 5.2 Regras do Mundo e Loop de Jogabilidade
- **Número de Jogadores:** Suporte para 2 a 4 jogadores simultâneos por partida.
- **Condições de Vitória:** *[Ex: Atingir pontuação máxima X, ser o último sobrevivente na arena, ou obter o maior score antes do tempo esgotar]*
- **Condições de Derrota:** *[Ex: Colidir com obstáculos letais, perder todos os pontos de vida, ou ficar preso no mapa]*
- **Mapeamento de Entidades Concorrentes:**
  - **Jogadores Humanos:** Cada jogador possui seu estado controlado no servidor e renderizado no cliente.
  - **Inimigos/NPCs/Ambiente (Opcional):** Threads secundárias no servidor podem controlar perigos ambientais ou NPCs com movimentação autônoma acionados por temporizadores.

---

## 6. Interface Gráfica / Front-End e Tecnologias Visuais [Seção a Preencher pelo Grupo]

Conforme salientado nas diretrizes da disciplina, a interface gráfica não deve consumir a maior parte do tempo de desenvolvimento. Recomenda-se selecionar uma tecnologia de front-end compatível com C/C++ que seja simples de integrar ao modelo multithreading.

### 6.1 Opções Sugeridas de Stack Front-End

| Tecnologia Front-End | Linguagem / Lib | Complexidade de Integração | Vantagens para o Trabalho de SO |
| :--- | :--- | :--- | :--- |
| **Terminal / CLI (`ncurses`)** | C / C++ (`<ncurses.h>`) | Muito Baixa | Não exige configuração de ambiente gráfico complexo; foca 100% nas syscalls de SO e roda em qualquer terminal Linux. |
| **Raylib** | C / C++ (`raylib.h`) | Baixa / Média | Biblioteca gráfica moderna extremamente leve em C puro; possui funções simples para janelas, sprites e desenho de matrizes. |
| **SFML / SDL2** | C++ (`SFML/Graphics.hpp`) | Média | Excelente suporte a jogos 2D simples e tratamento de eventos de teclado/janela. |

### 6.2 Decisão Técnica de Front-End do Grupo
- **Tecnologia Selecionada:** *[Preencher com a escolha do grupo, ex: Raylib em C++ ou Ncurses em C]*
- **Linguagem Utilizada no Cliente:** *[C ou C++]*
- **Estilo Visual:** *[Grid 2D baseado em Matriz / Visão Top-Down 2D / Interface baseada em Caracteres ASCII]*

---

## 7. Matriz de Requisitos e Critérios de Avaliação (USP ICMC)

A tabela a seguir correlaciona os requisitos formais expressos na especificação do Trabalho Prático 2026 da disciplina SSC0140 com os componentes técnicos projetados nesta arquitetura:

| Requisito do Trabalho Prático | Componente de Arquitetura Projetado | Indicador de Cumprimento no Código |
| :--- | :--- | :--- |
| **Linguagem Obrigatória (C ou C++)** | Código escrito estritamente em C/C++ usando bibliotecas padrão POSIX. | Arquivos `.c`/`.cpp` compiláveis via `gcc`/`g++` com flag `-pthread`. |
| **Uso Obrigatório de Threads** | Servidor Multithreaded com separação de responsabilidades (Game Loop, Accept e Receivers). | Chamadas explícitas de `pthread_create()` e `pthread_join()`. |
| **Uso Obrigatório de Semáforos** | Semáforo Binário para exclusão mútua e Semáforo Contador para fila Produtor-Consumidor. | Chamadas `sem_init()`, `sem_wait()` e `sem_post()` da `<semaphore.h>`. |
| **Manual de Instalação e Execução** | Documento explicativo contendo instruções de compilação, execução e análise de concorrência. | Arquivo de documentação entregue no repositório final. |
| **Vídeo de Apresentação** | Gravação com demonstração da jogabilidade e explicação dos trechos concorrentes no código. | Arquivo de vídeo contendo a fala de todos os integrantes do grupo. |

---

## 8. Plano de Entregáveis, Manual e Apresentação em Vídeo

Para garantir a entrega pontual até a data limite estabelecida no edital do trabalho, o grupo deve seguir o checklist de artefatos finais:

1. **Código-Fonte Completo:**
   - Diretórios organizados contendo o código do **Servidor** (`server.c` / `server.cpp`), do **Cliente** (`client.c` / `client.cpp`) e arquivos de cabeçalho (`protocol.h`).
   - Script de compilação automatizada (`Makefile` ou `CMakeLists.txt`) incluindo todas as bibliotecas necessárias (`-pthread`, `-lrt`).
2. **Manual do Usuário e Guia de Concorrência:**
   - **Guia de Instalação:** Instruções passo a passo para compilar e executar o servidor e múltiplos clientes na mesma máquina ou em rede local.
   - **Relatório Técnico de Concorrência:** Seção detalhando exatamente as linhas de código onde foram criadas as threads e onde os semáforos são acionados (`sem_wait`/`sem_post`), justificando a escolha dos pontos de exclusão mútua e bloqueio.
3. **Vídeo Demonstrativo de Apresentação:**
   - **Presença do Grupo:** Participação ativa de todos os membros do grupo (até 4 alunos), com gravação de áudio e fala dividida igualmente.
   - **Demonstração Prática:** Execução real do jogo em funcionamento (*gameplay* multiplayer).
   - **Exibição do Código-Fonte:** Apresentação em tela dos trechos de código do servidor onde `pthreads` e `semáforos` são declarados e gerenciados.
