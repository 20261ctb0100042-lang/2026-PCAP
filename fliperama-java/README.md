# Fliperama em Java(MeuApp v5.0)

## O que e
E um fliperama em java que cadastra os jogadores e contabiliza as partidas que jogou dos jogos "Adivinhe o numero" e "Pedra, Papel e Tesoura".

## Como Compilar e rodar
javac Fliperama.java
java Fliperama

# Arquivos
- Fliperama.java: é onde está toda a estrutura do fliperama, desde o menu, até os jogos.
- jogadores.csv: é onde guarda os dados dos jogadores(apelidos) e o numero de vezes jogado

## C++ x Java: o que mudou
| o que | No fliperama.cpp (linha) | No Fliperama.java (linha) |
|---|---|---|
| guardar um jogador | apelidos.push_back(novo) (1. 96) | jogadores.add(novo) (1. 120)|
| comparar apelidos | == (1. 58) | .eqauls(procurado) (1. 68) |
| a funcao que cadastra | void cadastrar(... &apelidos, ...) (1. 86) | static void cadastrar(ArrayList<Jogador> jogadores) (1. 107)|

## O que o Java decidiu por mim
Enquanto no C++ era obrigatório usar o & na assinatura da função para conseguir alterar o cadastro original, o Java passa a referência da lista automaticamente. Assim, qualquer alteração feita dentro de um método reflete direto no cadastro principal, sem precisar de nenhum sinal extra.

## Autoavaliacao
| Criterio | Conceito que espero | Onde se prova (arquivo e linha) |
|---|---|---|
| 1. Estrutura, compilacao e Git | A (ou Excelente) | `Fliperama.java` (linhas 1 a 261) — estrutura modularizada em métodos estáticos (`linha`, `titulo`, `lerInteiro`, `lerNumero`, `lerTexto`), menu principal com validação e laço de repetição (linhas 224-256). |
| 2. Cadastro: fichas e lista | A (ou Excelente) | `Fliperama.java` — classe `Jogador` (linhas 16-19), lista dinâmica `ArrayList<Jogador>` (linha 237), busca (linhas 64-73), cadastro sem duplicidade de apelido (linhas 107-122) e listagem (linhas 123-135). |
| 3. Jogos e partidas | A (ou Excelente) | `Fliperama.java` — jogo *Adivinhe o Número* (linhas 137-168) e jogo *Pedra, Papel e Tesoura* com funções auxiliares `sortearJogada`, `vence` e `lerJogada` (linhas 170-222), incrementando `jogador.partidas` ao final de cada partida (linhas 167 e 221). |
| 4. Persistencia | A (ou Excelente) | `Fliperama.java` — constante `ARQUIVO = "jogadores.csv"` (linha 23), método `salvar` com `PrintWriter` (linhas 75-85) chamado ao encerrar (linha 258), e método `carregar` com `File` e `Scanner` (linhas 87-105) chamado ao iniciar (linha 240). |
| 5. Documentacao e comparacao | A (ou Excelente) | `Fliperama.java` (linhas 1 a 8) — cabeçalho com identificação do projeto/autor e resumo LIAC, além deste arquivo `README.md` (linhas 1 a 31). |