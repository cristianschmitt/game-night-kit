# As peças prontas

O que o app dá pronto para as telas de um jogo. Como montar a pasta do jogo está em `formato.md`.

## Peças prontas

| Peça                | Para quê                                                                  | Principais valores                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PecaTopo`          | Alto da partida, 374 × 50                                                 | `titulo`, `subtitulo`, `segundos` (sempre; `""` tira o tempo), `letra`, antes do título. `subtitulo` só diz uma parte da rodada. O canto já vem em tracejado roxo                                                                                                                                                                                                                                                                    |
| `PecaPedido`        | O que fazer agora, 374 × 64 ou mais                                       | `titulo`, curto, em azul, e `texto`, uma frase, com até duas linhas cada um. A altura acompanha. Logo abaixo do topo, só quando há os dois                                                                                                                                                                                                                                                                                           |
| `PecaCartao`        | O assunto da tela em um cartão branco, 374 × 88, no lugar do `PecaPedido` | `texto`, em quantas linhas couberem: a altura nunca muda, a letra é que diminui. Se quiser, `detalhe`, uma segunda linha pequena, e à esquerda `cor` (`vazia` guarda o lugar) ou `letra`                                                                                                                                                                                                                                             |
| `PecaLista`         | Lista de até 12 no celular em pé                                          | `tipo`, `itens`, `marcadas`, `travada`. Veja Listas, abaixo                                                                                                                                                                                                                                                                                                                                                                          |
| `PecaTelaLista`     | A tela inteira com uma lista                                              | `jogo`, com tudo. Veja Listas, abaixo                                                                                                                                                                                                                                                                                                                                                                                                |
| `PecaListaSuporte`  | Lista de até 12 na TV e no celular deitado                                | `itens`, `rotulo`, `medida` tv ou deitado. Veja Listas, abaixo                                                                                                                                                                                                                                                                                                                                                                       |
| `PecaPlacar`        | Uma pessoa e um total. Nunca durante a rodada no suporte                  | `nome`, `emoji`, `cor`, `ganho` (`+20` ou vazio), `total`, `medida` celular, deitado ou tv; `tom` cartao. Durante a rodada, sem `ganho`                                                                                                                                                                                                                                                                                              |
| `PecaTituloSuporte` | Rodada, na tela de suporte                                                | `titulo`, `subtitulo`, `medida` deitado (202 × 48) ou tv (268 × 76)                                                                                                                                                                                                                                                                                                                                                                  |
| `PecaAvatar`        | Rosto                                                                     | `nome`, `emoji`, `cor`, `tamanho`                                                                                                                                                                                                                                                                                                                                                                                                    |
| `PecaProntos`       | Quem já fez algo                                                          | `total`, `prontos="1 3"`, `entra`, `um`, `muitos`, `tamanho`. A ordem é Caio, Nina, Leo, Bia, Duda, Rafa, Téo, Lia, Gil, Mel, Ivo, Ana                                                                                                                                                                                                                                                                                               |
| `PecaLinhaVotos`    | Votação: quem, votos e a conta                                            | `texto`, `pessoas`, `votos="Caio,Nina"`, `medida` celular, deitado ou tv, `minha="1"`. Em todas as linhas da lista, o mesmo `maximo` (mais votos) e `maior-texto` (palavra mais comprida). Até 12 votos. Para destacar quem venceu: `destaque` `vence` ou `perde`, `cor-destaque` e, com `ciclo`, `destaca-em`, em ms. Leva a linha inteira, com a conta e sem pontos nessa tela. O montador só a leva para o mapa do jogo que a usa |
| `PecaAcerto`        | Uma pessoa com o selo de certo ou errado                                  | `nome`, `emoji`, `cor`, `resultado` `certo`, `errado` ou vazio, `foto`, o tamanho. Se quiser, `sobre`, um texto em um cartão sobre a foto, e `acabou="1"`, que apaga a foto e o nome e deixa o selo aceso                                                                                                                                                                                                                            |
| `PecaPaginas`       | Uma coisa por vez: em qual você está, 374 × 8                             | `total` e `atual`, que começa em 1. Sem letras nem números                                                                                                                                                                                                                                                                                                                                                                           |
| `PecaTeclado`       | Teclado do telefone, 390 × 270                                            | `tecla` enviar ou seguinte. Fica embaixo, com `position: absolute`                                                                                                                                                                                                                                                                                                                                                                   |
| `PecaLogo`          | Logo do jogo                                                              | `tamanho`                                                                                                                                                                                                                                                                                                                                                                                                                            |

### Listas

Lista de até 12 na partida, no celular em pé, é a do app: o jogo diz o que vai em cada linha e nunca desenha a linha nem escolhe a altura. Ela
ocupa o espaço que sobra. Se não couber, as linhas encolhem; se ainda não couber, a lista rola, com 1/3 da próxima à vista.

```html
<div style="flex: 1; min-height: 0; position: relative">
  <dc-import
    name="PecaLista"
    dentro="1"
    tipo="uma"
    rotulo="Quem disse"
    itens="{{itens}}"
    marcadas="{{marcadas}}"
    travada="{{travada}}"
    hint-size="374px,480px"
  ></dc-import>
</div>
```

- `tipo`: `uma` (círculo), `varias` (quadrado), `ordenar` (número e barrinhas), `escrever` (um campo por linha) ou `ler`.
- `itens`, em `valores`: `{ id, palavra }` e, se quiser, `emoji` e `cor` da pessoa, `nota` (frase embaixo), `numero`, `minha: true` (a linha
  roxa, que não se escolhe) e `fim`, o que vai à direita: `[{ votos: [{ nome, emoji, cor }] }, { feitos: 8, de: 12 }, { certas: [true, false, true] }, { amostra: '#FE6BB7', diz: 'A cor que escolheu' }, { ganho: 80 }, { valor: '+3' }, { texto: 'a seguir' }]`.
  As partes se combinam como o jogo quiser, menos em `escrever`. Em um campo, `aviso` diz em amarelo o que falta corrigir: `'Comece com M'`.
- `certas`, em `fim`: as bolinhas de certo e errado, uma por lugar, na ordem, até 12. Certa é verde e cheia, errada é vermelha e vazada. Só no celular.
- `resposta`, em `fim`: o sinal de uma resposta, `{ resposta: 'sim', diz: 'Sim' }`. Pode ser `sim`, `nao`, `indiferente` ou `empate`, cada uma com cor e desenho, e
  `diz` é o que o leitor de tela fala. Só no celular.
- `amostra` e `ganho`, em `fim`: uma cor, com `null` para guardar o lugar de quem não tem, e os pontos ganhos, em verde, como no ranking. Os dois têm largura
  fixa, e cada parte fica em uma coluna. Um `valor` curto pode ter `diz`, o que o leitor de tela fala. No celular e no suporte.
- `marcadas`: os `id` escolhidos, `[]` se nenhum. `travada="1"`, depois de confirmar: só o escolhido fica aceso. Em `escrever`, `valores` é
  `{ id: texto }`.
- **Ordenar e corrigir:** com `corrige`, uma função que recebe o `id`, tocar no texto de uma linha avisa o jogo, que abre a escrita nela. Até 10 px
  de movimento é toque; mais que isso, arrasto. Sem `corrige`, o texto não responde.
- **De ordenar para escrever e voltar:** é a mesma tela, e só o `tipo` muda. O texto e a ordem ficam com o jogo: `escreve(id, texto)`, com `valores`, e
  `ordena(ids)`, com `itens` na ordem nova. `foco`, o `id` da linha tocada, abre já com o cursor nela.
- **A tela é só isso?** `PecaTelaLista` traz o topo, o título com instrução, a lista, quem está pronto e o botão. Ela já tem as margens, então vai
  em `<div style="position: absolute; inset: 0">`. Em `jogo`: `rodada`, `parte`, `segundos` (sempre; `''` tira o tempo), `titulo`, `texto` (ou, no lugar dos dois, `cartao`, o texto do `PecaCartao`, e `cartaoLetra`), `rotulo`, `tipo`, `limite` (o máximo em `varias`, opcional), `itens`,
  `botao` (sem ele, a lista fica com o lugar) e, para depois de confirmar, `enviado`, `marcadas`, `enviou`, `tituloDepois`, `textoDepois`, `total`, `prontos`, `entra`, `um`, `muitos`.
- Também em `jogo`: `corrige`, `ordena`, `escreve`, `valores` e `foco`, como acima; `envia()`, com `enviado`, se quem guarda o envio é o jogo; `teclado`, para
  mostrar o do telefone, com `tecla` (`enviar`, `seguinte` ou `pronto`), a última tecla, e `teclou()`, o que ela faz.
- **Só esperar:** no tipo `ler`, `enviado` põe a barra com o texto de `enviou` no lugar do botão, embaixo de quem está pronto.
- **No suporte** é a `PecaListaSuporte`, só para ler, com `medida` tv ou deitado e os mesmos `itens`, sem `nota` nem `votos`. As linhas dividem a altura, nada
  rola e ninguém é roxo. No celular deitado, com mais de 6, ficam em duas colunas. `lado="1"` são sempre duas, preenchidas lado a lado, para uma lista que cresce
  ou com várias palavras por pessoa. No `fim`, também `textos` (tudo o que a pessoa escreveu) e `escrevendo`; na linha, `pronto` (sinal verde, dito por `feito`) e `aseguir`.
  `espaco` é a altura da lista em px, quando divide a tela, e `maior` a da linha mais alta (104 na TV e 64 deitado, com até 6 pessoas).
- **Ficam de fora:** cenas com tempo próprio, como votos que chegam um a um, a votação com `PecaLinhaVotos` e listas que seguem a mais nova.

A linha da própria pessoa, em qualquer lista no celular, é sempre o cartão roxo do app, nunca uma borda ou um desenho do jogo:
`<x-import component-from-global-scope="GameNight.PersonRow" name="Duda" emoji="🦄" color="{{dois}}" tone="mine"></x-import>`, dentro de uma lista. Na `PecaLista`, é `minha: true`. Números
e listas chegam por `valores`. Quem acertou é `GameNight.AnswerAvatar`: veja `PecaQuemAcertou`, no exemplo.

As outras (`PecaRankingMuda`, da Pontuação da rodada, `PecaTutorial`, `PecaAjustes`, `PecaMolduraJogo`, `PecaDoApp`, `PecaPopupJogo`) o montador já usa. Peças do app que servem na partida, como a
contagem 3, 2, 1, estão em `assets/design-system/componentes.md`: use com
`<x-import component-from-global-scope="GameNight.CountIn" …></x-import>`. O botão roxo, como "Pronto", é `GameNight.Button`.
Não mude uma peça pronta: ela é igual em todos os jogos, e o conferidor acusa. Se faltar algo, faça uma peça do jogo.
