
# 🗡️ Rogue-like C

Um jogo de aventura no estilo **Roguelike**, desenvolvido em linguagem C, no qual o jogador precisa explorar um mapa, coletar itens, enfrentar monstros e encontrar a saída para vencer.

O projeto utiliza interface em terminal, com movimentação por comandos de teclado e um mapa representado por caracteres ASCII.

## 🎮 Sobre o jogo

O jogador controla um personagem que precisa percorrer diferentes áreas de um labirinto, superar obstáculos e coletar os itens necessários para desbloquear o caminho até a saída.

Durante a jornada, será necessário encontrar chaves para abrir portas, coletar orbes mágicos e utilizar uma espada para derrotar os monstros que bloqueiam o caminho.

## ✨ Funcionalidades

- **Exploração:** movimentação por um mapa de 20 linhas e 50 colunas.
- **Movimentação dos inimigos:** monstros que se movimentam conforme as ações do jogador.
- **Sistema de coleta:** obtenção de chaves, orbes e espada.
- **Sistema de combate:** possibilidade de derrotar monstros utilizando a espada.
- **Sistema de portas:** portas que exigem chaves para serem abertas.
- **Condição de vitória:** coleta dos três orbes necessários para liberar o acesso à saída.
- **Sistema de derrota:** o contato com um monstro sem possuir a espada resulta na morte do personagem.
- **Reinício:** possibilidade de iniciar uma nova partida após vencer ou perder.

## 🕹️ Como jogar

### Controles

A movimentação do personagem é realizada pelas seguintes teclas:

| Tecla | Ação |
|---|---|
| `W` | Mover para cima |
| `A` | Mover para a esquerda |
| `S` | Mover para baixo |
| `D` | Mover para a direita |
| `ESC` | Sair do jogo |

Os comandos não diferenciam letras maiúsculas de minúsculas.

### Objetivo

Para concluir o jogo, você deverá:

1. Explorar o mapa e encontrar as chaves.
2. Utilizar as chaves para abrir as portas que bloqueiam o caminho.
3. Encontrar os três orbes espalhados pelo cenário.
4. Coletar a espada para conseguir derrotar os monstros.
5. Alcançar a saída após liberar seu acesso com os três orbes.

**Atenção:** os monstros se movimentam conforme o jogador realiza seus movimentos. Evite entrar em contato com eles sem possuir a espada.

## 🗺️ Legenda do mapa

O cenário é representado por caracteres no terminal:

| Símbolo | Significado |
|---|---|
| `P` | Personagem do jogador |
| `#` | Paredes e obstáculos |
| `M` | Monstros |
| `C` | Chaves |
| `O` | Portas |
| `0` | Orbes |
| `E` | Espada |
| `_` | Bloqueio da passagem que exige três orbes |
| `@` | Saída |
| `.` | Espaço livre |

## 🛠️ Tecnologias utilizadas

- **Linguagem:** C
- **Interface:** Terminal / Console
- **Bibliotecas:**
  - `stdio.h`
  - `stdlib.h`
  - `conio.h`
  - `locale.h`
  - `time.h`
  - `stdbool.h`
  - `windows.h`
  - `dos.h`

O projeto utiliza recursos específicos do ambiente Windows, como leitura de teclado sem necessidade de pressionar Enter, controle do terminal e pausas na execução.

## ⚙️ Como executar

### Pré-requisitos

- Sistema operacional Windows.
- Compilador C compatível com as bibliotecas utilizadas pelo projeto.
- Terminal ou prompt de comando.

### 1. Clonar o repositório

```bash
git clone https://github.com/TeamJDFatec/Rogue-like-c.git
```

### 2. Acessar a pasta

```bash
cd Rogue-like-c
```

### 3. Compilar

Com um compilador GCC que disponibilize todas as bibliotecas utilizadas pelo código:

```bash
gcc jogo.c -o rogue-like.exe
```

**Observação:** o código depende de `conio.h`, `windows.h` e `dos.h`. Dependendo da distribuição e da versão do compilador, pode ser necessário adaptar essas dependências para realizar a compilação.

### 4. Executar

```bash
rogue-like.exe
```

## 📁 Estrutura do projeto

```text
Rogue-like-c/
│
├── jogo.c       # Código-fonte principal do jogo
└── README.md    # Documentação do projeto
```

## 🎯 Objetivo acadêmico

Projeto desenvolvido como exercício prático de programação em linguagem C, envolvendo conceitos fundamentais de desenvolvimento de software, como:

- Estruturas de decisão e repetição.
- Manipulação de matrizes.
- Variáveis e controle de estado.
- Funções e modularização.
- Manipulação de caracteres.
- Entrada e saída de dados.
- Lógica de movimentação e colisão.
- Desenvolvimento de mecânicas de jogos.

## 👥 Equipe

**TeamJDFatec**

Desenvolvido como projeto acadêmico utilizando a linguagem C.

## 📌 Repositório

[GitHub – TeamJDFatec/Rogue-like-c](https://github.com/TeamJDFatec/Rogue-like-c)