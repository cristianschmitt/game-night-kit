# Visual das telas

Telas escuras, com poucas palavras e um caminho claro. O guia completo está em `assets/design-system/README.md`; cada peça do app tem
uma seção em `assets/design-system/componentes.md`, com uso e exemplo.

## Cores

| Uso                                   | Cor       |
| ------------------------------------- | --------- |
| Fundo                                 | `#0A0912` |
| Cartão, linha de pessoa               | `#15131E` |
| Botão ou campo sobre o fundo          | `#1E1B2A` |
| Linha que separa                      | `#34303F` |
| Texto                                 | `#F4F2FA` |
| Explicação, zero ponto                | `#A9A5B8` |
| O mais importante da tela, só isso    | `#A47CFF` |
| Acerto, pronto, ponto ganho           | `#7BDDB0` |
| Atenção, tempo no fim                 | `#F2BF4B` |
| Apagar de vez, ponto tirado de alguém | `#F4514F` |
| Papel, claro mesmo na tela escura     | `#FCFBF6` |
| Texto no papel                        | `#17151F` |
| Roxo no papel                         | `#8133D6` |

O roxo marca uma coisa por tela. Se tudo está roxo, nada está. Os valores exatos de tudo estão em `assets/ds/gamenight/tokens.css`.
Duas coisas não entram nessa conta:

- **O nome de uma pessoa dentro de uma frase é sempre roxo**, `#A47CFF`, ou `#8133D6` no papel: em "Leo chegou mais perto!", só "Leo".
  Em listas, no placar e ao lado do avatar, o nome fica na cor do texto. "Você" não muda de cor.
- **O tracejado roxo do app**, que só existe no mapa e não aparece no jogo.

## Letras e formas

- Títulos, números e palavras do jogo: `'Space Grotesk', sans-serif`, 700. Todo o resto: `'DM Sans', sans-serif`.
- No celular, título de 24 a 30 px, texto de 16 a 18, nunca menos de 15. Na TV, para ler do sofá: nunca menos de 20.
- Botões e campos são cápsulas ou círculos, com 44 px ou mais para tocar. Cartões grandes têm 24 px de canto.
- Ícones em traço, estilo Lucide. Emoji é só das pessoas.

## Texto

- Português do Brasil, direto, com "você". Frases curtas. O botão diz só a ação: "Enviar", "Pular a vez".
- **Antes da partida (tutorial, regras, pontos), as pessoas são "Jogador 1", "Jogador 2".** Nomes só dentro da partida.
- Na partida, sempre as mesmas pessoas. O celular desenhado é o de Duda: numa lista, a linha dela é a roxa, `GameNight.PersonRow` com
  `tone="mine"`, com o nome; ao lado do que ela escreveu ou escolheu, "Você". No suporte ninguém é roxo.

| Pessoa | Emoji | Cor       |
| ------ | ----- | --------- |
| Duda   | 🦄    | `#7BDDB0` |
| Bia    | 🦊    | `#BFA8FF` |
| Caio   | 🐼    | `#F2BF4B` |
| Leo    | 🐸    | `#FF9C8C` |
| Nina   | 🐙    | `#8FD0FF` |

Sala com mais de 5, nesta ordem: Rafa 🐯 `#FFB86B`, Téo 🐨 `#A9C4FF`, Lia 🐰 `#FFA9D0`, Gil 🐵 `#D9C27A`, Mel 🐝 `#9BE3E8`,
Ivo 🐧 `#C7B8F0`, Ana 🦁 `#F5A98B`.

- Durante a rodada, o placar mostra os totais de antes dela. O que cada um ganhou só aparece na Pontuação da rodada.
- Os dados contam a mesma história em todas as telas: a mesma rodada, os mesmos pontos, a mesma resposta. Os totais batem com a tabela
  de pontos do jogo, e o suporte mostra o mesmo momento do celular.

## Disposição

- **Celular:** `PecaTopo` em cima, com a rodada, o tempo e o canto do app; o conteúdo, 8 px das bordas; o que se toca, mais perto do
  polegar. Se há teclado, tudo o que importa cabe acima dele.
- **Suporte, celular deitado:** duas colunas, 202 px para rodada e placar, e o resto. Tempo e Sair no canto direito.
- **Suporte, TV:** três colunas, 268, livre e 268. O centro é o que o grupo olha junto. Só o tempo à direita, bem grande.
- **Sala cheia:** desenhe com o máximo de pessoas, como outro `estado`, toda tela que lista pessoas ou respostas. No celular deitado
  cabem cerca de 6 linhas de placar: com mais, use duas colunas, ou tire o placar dessa fase e mostre depois.
- **Lista que não cabe:** nunca corte rente. 1/3 da próxima linha aparece, para mostrar que há mais. No celular em pé, `PecaLista` já faz isso.
  Todas as linhas da mesma lista têm a mesma altura, a da maior, e votos, pontinhos e valores ficam à direita, nunca embaixo do nome.
- **Texto que alguém escreve:** teste com o mais longo permitido. Limite as letras na regra; se ainda não couber, diminua a letra pelo
  número de letras, sem passar do mínimo.

## Movimento

Curto, de 160 a 240 ms. Efeito de tela inteira só em grandes momentos. Na capa, a animação se repete a cada 6 s, com a entrada no
primeiro segundo e meio, e para com `@media (prefers-reduced-motion: reduce)`.
