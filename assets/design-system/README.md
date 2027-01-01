As telas do Game Night são escuras, com poucas palavras e um caminho claro. Fora das partidas, tudo é igual para todos os jogos. Dentro da partida, cada jogo desenha a própria tela, com estas cores, letras e peças.

## O que entra no design system

Uma peça de partida só entra se for genérica: igual em qualquer jogo, de hoje ou do futuro. O modelo é a contagem 3, 2, 1 (`CountIn`): de um jogo para outro só mudam dados, como tempo, texto e destino, nunca o desenho.

- Fica no jogo o que um jogo novo provavelmente desenharia de outro jeito, ou o que precisaria de variante, de propriedades de estilo ou de condições por jogo, mesmo que hoje dois jogos o tenham parecido. É o caso de cartões de resposta, campos de escrita, disposição da tela, fim da rodada e figuras do tutorial.
- O topo da partida é um só (`MatchTop`), com um ícone opcional antes do título. O subtítulo dele diz só uma parte da rodada, como "Tema 1 de 2", nunca um estado, como "Fim da rodada".
- Uma peça daqui não ganha variante para atender um jogo.
- Antes de criar algo em um jogo, procure aqui.

Peças de partida sem desenho próprio, todas em `@/design-system`:

- Tinta na tela inteira: `clipTo` abre de um lugar ou encolhe até ele; `EASE`, `FADE_MS`, `wantsCalm` e `useLatest` completam a animação.
- Texto que encolhe para caber em uma linha: `fitLine`.
- O que fazer agora: `MatchTitle`, um título em azul e uma frase, com até duas linhas cada um. O que vem abaixo se adapta à altura dele.
- Área de escrita que para acima do teclado: `useTypingArea`.
- O assunto da tela, como um tópico, um tema ou uma dica: `MatchCard`, o cartão branco, no lugar do `MatchTitle`. A altura é fixa: o texto quebra em linhas, e a letra só diminui se ainda não couber.
- Lista de uma partida, de até 12: `MatchListScreen` para a tela inteira, `MatchList` só para a lista. Escolher, marcar, ordenar, escrever ou ler, com linhas sempre da mesma altura. Ao ordenar, `onEdit` deixa tocar no texto para corrigir: o jogo troca a lista para escrever, na mesma tela, e volta. Certo e errado, lugar por lugar, é a parte `correct` no fim da linha: verde cheia e vermelha vazada, nunca só a cor.
- Resultado de uma lista, contado aos poucos: só para ler, a linha inteira em verde ou vermelho (`right`), o número antigo riscado (`was`), as linhas no lugar que o jogo diz (`placed`) ou trocando de lugar (`moves`), e bolinhas ainda sem resultado (`null` em `correct`).
- Outra lista que rola dentro da tela: classe `scroll-list`.

## Como falar

- Português do Brasil, direto, falando com "você". Frases curtas: "Você venceu!", "Mostre para quem vai jogar".
- O botão diz a ação e nada mais: "Começar", "Estou pronto", "Escolher outro jogo".
- Nomes de pessoas dentro de uma frase vão em `primary`: "Bia venceu!". Em listas, na cor normal.
- Uma pessoa em destaque é o avatar com o nome logo embaixo (`PersonPortrait`), sempre com o mesmo espaço entre os dois. O nome é branco ou roxo (`tint`): roxo para quem a tela destaca, como quem está com a vez ou você no Resultado. Sobre `paper`, sempre roxo, que ali vira `ink-purple` sozinho. As moedas embaixo do nome são opcionais (`coins`).
- Nada de frases sobre o que o líder está fazendo, como "Lia escolhe o próximo jogo".
- Só o nome de alguém pode ser cortado. Ele fica em uma linha e some aos poucos no fim, sem reticências.

## Cor

- `background` é o fundo de tudo; `card` agrupa; `secondary` é botão ou campo dentro de um cartão.
- `foreground` para o que se lê; `muted-foreground` para explicação.
- `primary`, o roxo, é só o que mais importa na tela: o que leva a noite adiante (entrar, estar pronto, começar, continuar). Também marca nomes em frases e a coroa do líder.
- `destructive`, o vermelho, é o que apaga de vez ou tira alguém da sala, e sempre pergunta antes. Também marca pontos perdidos.
- Pontos, em todo jogo: `success` para o que se ganha; `foreground` para o que só abate, como "−12" por dica; `destructive` só para o que tira pontos de alguém; zero em `muted-foreground`.
- `success` é acerto e pronto. Pronto é sempre o check verde, o mesmo do botão Estou pronto, nunca a palavra. Para esperar um grupo, o check vem com a conta: "2 de 5 prontos" (`ReadyPeople`). `warning` é "ainda não", tempo no fim e falta de conexão.
- `player-1` a `player-12` são as pessoas, 12 cores escolhidas para ficarem distantes umas das outras: mudar uma pede conferir todas. Texto em cima delas usa `player-foreground`.
- `paper` e as tintas `ink-…` são de desenho. O papel é claro mesmo na tela escura.

## Letras

- Space Grotesk (`display`) em títulos, números e no código da sala. DM Sans (`sans`) em todo o resto.
- O título de uma tela usa `text-title`. Abaixo dele, `text-2xl` ou `text-xl` para seções e `text-base` para texto.
- Na TV, use só os estilos `text-stage-…`, feitos para ler do sofá.

## Forma e espaço

- Botões e campos são cápsulas ou círculos: 44 px em cima (`size-11`), 48 px embaixo (`size-12`). A barra das abas e os botões ao lado dela têm 56 px (`size-14`). Botão com texto no conteúdo é de vidro, com 48 px. Linhas de pessoas têm 60 px.
- Cartões usam `radius-2xl` no celular e `radius-4xl` no tablet e na TV.
- O que flutua sobre o conteúdo é de vidro: `glass`, com a borda `glass-line`.

## Onde fica cada coisa

- Em cima à esquerda: o nome da página, nas principais, ou voltar, nas outras. Em cima à direita: até duas ferramentas da tela e a saída.
- Uma linha abaixo, só nas páginas principais: a busca, quando existe.
- Embaixo, em uma linha só: reagir, as abas (só ícones) e, à direita, em roxo, o que leva a noite adiante. Sem nada assim na tela, o lugar fica vazio.
- Quando ainda não dá para seguir, o botão roxo fica apagado, mas responde ao toque: balança e um balão diz só o fato, como "A sala está cheia" (`BlockedButton`). Se outra tela resolve, o balão traz o botão que leva a ela.
- Ao reagir, os emojis tomam o lugar das abas. Durante a partida, nada disso aparece.

## Ícones

Lucide, em traço, com 22 px dentro dos botões. São próprios do Game Night a coroa, as três moedas, a TV, as abas Jogos (um controle) e Salas (pessoas) e as duas portas: entrar em uma sala, com a seta para dentro, e sair, com a seta para fora. Emojis são só das pessoas: avatar e reações.

## Movimento

Curto, de 160 a 240 ms, saindo rápido e parando devagar. Efeitos de tela inteira são da partida, como a contagem 3, 2, 1. Quem pede menos movimento no aparelho vê as telas sem animação.
