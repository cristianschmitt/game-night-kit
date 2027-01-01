# Componentes do design system

Uma seção por componente: como usar e um exemplo pronto. No exemplo, `G` é `window.GameNight`.

`ActionMenu`, `AlertDialog`, `AnswerAvatar`, `AvatarEditor`, `BlockedButton`, `Button`, `Category`, `ChoiceGroup`, `CodeField`, `Coin`, `CoinCount`, `CoinRanking`, `CountIn`, `Countdown`, `Cover`, `FieldList`, `FieldSheet`, `FloatingReactions`, `GameCard`, `GlassButton`, `HandheldMessage`, `Icons`, `Input`, `LanguageFlag`, `LanguageToggle`, `LeaderIcon`, `LeaderMenu`, `MatchCard`, `MatchList`, `MatchListScreen`, `MatchListStage`, `MatchTitle`, `MatchTop`, `NavBar`, `NumberField`, `PageDots`, `PauseVeil`, `PersonName`, `PersonPortrait`, `PersonRow`, `PlayerAvatar`, `Podium`, `Points`, `QrCode`, `Question`, `RangeSlider`, `RankingUpdate`, `ReactionRow`, `ReadyAvatar`, `ReadyPeople`, `SearchField`, `Slider`, `SocialLoginButton`, `StagePodium`, `StageRanking`, `StageTitle`, `StatusBar`, `StillInput`, `SwipeRow`, `SwitchField`, `TabBar`, `TeamLabel`, `TeamPicker`, `TvIcon`, `VoteRow`, `Wordmark`, `Writing`

## ActionMenu

Poucas ações atrás de um botão redondo do canto, como o + de Salas. Toque no botão para abrir.

- O dedo pode descer no botão, ou em uma opção, e deslizar: o destaque vai junto, e soltar escolhe. Soltar fora não escolhe nada.
- `primary` deixa em roxo o que faz a partida seguir; `danger` deixa em vermelho o que não tem volta.
- O que não tem volta ainda pergunta antes, com `Question`.

```html
<!-- @dsCard group="Ações" height=260 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", justifyContent: "flex-end", width: 300 } }, h(G.ActionMenu, {
      trigger: h(G.GlassButton, { label: "Op\xE7\xF5es" }, h(G.icons.SlidersHorizontal)),
      actions: [
        { label: "Come\xE7ar", icon: G.icons.Play, primary: !0, onSelect() {} },
        { label: "Ver o ranking", icon: G.icons.Trophy, onSelect() {} },
        { label: "Sair", icon: G.icons.LogOut, danger: !0, onSelect() {} }
      ]
    })))(React.createElement, window.GameNight, React));</script>
</html>
```

## AlertDialog

Pergunta antes do que não tem volta ou tira a pessoa de onde está. O título é a pergunta, a frase diz o que acontece, e o botão repete a ação: "Encerrar jogo", nunca "OK". Cancelar vem embaixo.

```html
<!-- @dsCard group="Ações" height=340 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [open, onOpenChange] = React.useState(!1), close = () => onOpenChange(!1);
        return h("div", null, [
          h(G.Button, { key: 1, variant: "secondary", size: "xl", onClick: () => onOpenChange(!0) }, "Abrir a pergunta"),
          h(G.AlertDialog, { key: 2, open, onOpenChange }, h(G.AlertDialogContent, null, [
            h(G.AlertDialogTitle, { key: 1 }, "Encerrar o jogo?"),
            h(G.AlertDialogDescription, { key: 2 }, "A partida acaba para todo mundo, sem vencedor."),
            h(G.Button, { key: 3, variant: "destructive", size: "xl", onClick: close }, "Encerrar jogo"),
            h(G.Button, { key: 4, variant: "secondary", size: "xl", onClick: close }, "Cancelar")
          ]))
        ]);
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## AnswerAvatar

Quem acertou e quem errou: a foto com o nome embaixo. Quem acerta salta, com um anel e faíscas, e ganha o check verde; quem erra treme e ganha o X vermelho. Serve de uma pessoa grande a um grupo inteiro de pequenas. Para esperar alguém, use `ReadyAvatar`.

- `right` é `null` enquanto ninguém pode saber. Depois, o resultado só aparece em `startsAt`: até lá, só a foto e o nome.
- `startsAt`, `now` e `still` são do relógio da partida, como em `RankingUpdate`. Com o mesmo `startsAt`, todos ganham o resultado juntos; com um maior para cada pessoa, uma após a outra.
- O efeito leva `ANSWER_MS`, contados de `startsAt`. O motor de um jogo importa o número de `@/design-system/answer-time`.
- O tamanho da foto vem em `--photo`, na peça ou em volta dela; o do nome é o da letra. Selo, anel, faíscas e espaços acompanham a foto.
- Com movimento reduzido, a foto fica parada, e só o selo aparece, em `startsAt`.
- O anel e as faíscas passam da foto, até metade do tamanho dela para cada lado: não corte o que fica em volta.
- O nome fica em uma linha, na largura que recebe. `away` é quem está ausente: só a foto apaga.
- `over`, opcional, é quem já acabou: a foto e o nome quase somem, e o selo continua aceso.
- `worn`, opcional, é algo do jogo sobre a foto, como uma carta na testa. Anda com ela no salto e no tremor.

```html
<!-- @dsCard group="Pessoas" height=170 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [startsAt, setStartsAt] = React.useState(() => Date.now() + 1000);
        React.useEffect(() => {
          const timer = setInterval(() => setStartsAt(Date.now() + 1000), 5000);
          return () => clearInterval(timer);
        }, []);
        return h("div", { style: { display: "flex", width: 330, paddingTop: 24, "--photo": "72px" } }, people.map(({ leader: _, ...person }, index) => h(G.AnswerAvatar, {
          key: person.name,
          ...person,
          right: index !== 1,
          startsAt,
          now: Date.now,
          still: !1
        })));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## AvatarEditor

Escolher o avatar: um emoji e uma cor, nada mais. O que muda já fica salvo, sem botão de salvar.

```html
<!-- @dsCard group="Pessoas" height=440 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [avatar, onChange] = React.useState({ emoji: "\uD83E\uDD8A", color: 0 }), emojis = ["\uD83E\uDD8A", "\uD83D\uDC3C", "\uD83E\uDD84", "\uD83D\uDC38", "\uD83D\uDC19", "\uD83E\uDD96", "\uD83D\uDC2F", "\uD83D\uDC28", "\uD83D\uDC35", "\uD83D\uDC27", "\uD83E\uDD81", "\uD83D\uDC1D"];
        return h("div", { style: { width: 346 } }, h(G.AvatarEditor, { emojis, ...avatar, onChange }));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## BlockedButton

O botão roxo redondo quando ainda não dá para seguir. Fica apagado, mas responde: ao toque, balança e um balão diz o motivo. Toque nos dois para ver.

- `reason` diz só o fato, direto: "A sala está fechada", "1 jogador não deu pronto".
- `action` põe no balão o botão da tela que resolve, como "Conectar uma TV". Com ele, o balão espera o toque; sem ele, some em 3 segundos.
- Nunca use `disabled` no lugar dele: o toque não teria resposta.

```html
<!-- @dsCard group="Ações" height=360 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "grid", gap: 130, width: 280, paddingTop: 70, justifyItems: "end" } }, [
      h(G.BlockedButton, { key: 1, label: "Entrar", reason: "A sala est\xE1 fechada", className: "size-14" }, h(G.EnterIcon)),
      h(G.BlockedButton, {
        key: 2,
        label: "Come\xE7ar",
        reason: "Falta conectar uma TV",
        action: { label: "Conectar uma TV", icon: h(G.TvIcon), onClick() {} },
        className: "size-14"
      }, h(G.icons.Play))
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## Button

Botão em cápsula. `tinted` (roxo) só no que leva a noite adiante: entrar, estar pronto, começar, escolher outro jogo. `glass` para todo o resto que flutua sobre o conteúdo. `secondary` dentro de cartões e listas. `destructive` só no que apaga de vez, sempre depois de uma pergunta.

- Embaixo da tela: 48 px (`xl`). Em cima: 44 px.
- O texto diz só a ação: "Começar", nunca "Começar com 4".
- Nenhum botão de ação solto no meio da tela.

```html
<!-- @dsCard group="Ações" height=150 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", flexWrap: "wrap", gap: 12 } }, [
      h(G.Button, { key: 1, variant: "tinted", size: "xl" }, "Come\xE7ar"),
      h(G.Button, { key: 2, variant: "glass", size: "xl" }, "Compartilhar sala"),
      h(G.Button, { key: 3, variant: "secondary", size: "xl" }, "Cancelar"),
      h(G.Button, { key: 4, variant: "destructive", size: "xl" }, "Encerrar jogo"),
      h(G.Button, { key: 5, variant: "tinted", size: "xl", disabled: !0 }, "Bloqueado")
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## Category

O assunto de uma palavra, com a etiqueta. Segue o tamanho do texto em volta.

```html
<!-- @dsCard group="Partida" height=80 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex" } }, h(G.Category, { name: "Animal", className: "text-xl" })))(React.createElement, window.GameNight, React));</script>
</html>
```

## ChoiceGroup

Uma escolha entre poucas opções curtas, todas visíveis em uma faixa de uma linha só, como o jeito de montar as equipes. Com `quiet`, o rótulo só é lido em voz alta.

```html
<!-- @dsCard group="Campos" height=130 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [value, onChange] = React.useState(0);
        return h("div", { style: { width: 346 } }, h(G.ChoiceGroup, {
          label: "Como montar as equipes",
          options: [
            { label: "Aleat\xF3rio", value: 0 },
            { label: "Manual", value: 1 }
          ],
          value,
          onChange
        }));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## CodeField

O código de uma sala. O # é desenhado, não digitado, e as letras saem maiúsculas.

```html
<!-- @dsCard group="Campos" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346 } }, h(G.CodeField, {
      "aria-label": "C\xF3digo da sala",
      defaultValue: "RMWDT",
      className: "h-12 px-5 font-display text-xl font-bold tracking-widest"
    })))(React.createElement, window.GameNight, React));</script>
</html>
```

## Coin

As moedas de uma partida: ouro para o 1º lugar, prata para o 2º e bronze para o 3º (`kind`), iguais em qualquer jogo e em qualquer nível. Quem empata ganha a mesma; quem não pontuou não ganha.

- A marca I, II e III é o lugar: dá para distinguir sem depender da cor.
- A moeda é só desenho. Para dizer quantas, use `CoinCount`.

```html
<!-- @dsCard group="Pessoas" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("span", { style: { display: "flex", gap: 12 } }, ["gold", "silver", "bronze"].map((kind) => h(G.Coin, { key: kind, kind, className: "size-12" }))))(React.createElement, window.GameNight, React));</script>
</html>
```

## CoinCount

Quantas moedas de cada tipo a pessoa tem, sempre as três e na mesma ordem. A que falta fica apagada, no mesmo lugar. O tamanho da letra define o de tudo. É o que vai no fim da linha de cada um na Sala e no Ranking.

- Em uma lista, passe em `digits` o resultado de `coinDigits`: as moedas ficam em colunas em todas as linhas.

```html
<!-- @dsCard group="Pessoas" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const coins = (gold, silver, bronze) => ({ gold, silver, bronze });
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "grid", gap: 12 } }, [
      h(G.CoinCount, { key: 1, coins: coins(3, 1, 0) }),
      h(G.CoinCount, { key: 2, coins: coins(7, 14, 11), className: "text-xl" })
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## CoinRanking

A Classificação, o ranking da sala no celular: só uma lista, sem limite, com lugar, pessoa e as três moedas em colunas. Um ouro vale mais que qualquer número de pratas, e uma prata, mais que qualquer número de bronzes. Em TV, use `StageRanking`.

- Quem tem as mesmas moedas divide o lugar (`place`), e o próximo vem logo em seguida.
- Só entra quem já jogou uma partida na sala. Sem ninguém, `empty` (título e subtexto) aparece no meio da tela, e nem a lista nem as moedas.
- Se jogaram, mas ninguém pontuou, `place` é `null`: um traço no lugar da posição.
- Em roxo, só a linha de quem está com o celular (`me`). À direita do título, as moedas de todos juntos.

```html
<!-- @dsCard group="Pessoas" height=340 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const coins = (gold, silver, bronze) => ({ gold, silver, bronze });const ranked = [{"id":"Bia","place":1,"name":"Bia","emoji":"🦊","color":0,"coins":{"gold":3,"silver":1,"bronze":2}},{"id":"Caio","place":2,"name":"Caio","emoji":"🐼","color":1,"coins":{"gold":2,"silver":4,"bronze":1}},{"id":"Duda","place":3,"name":"Duda","emoji":"🦄","color":2,"coins":{"gold":1,"silver":6,"bronze":0}},{"id":"Edu","place":4,"name":"Edu","emoji":"🐸","color":3,"coins":{"gold":0,"silver":0,"bronze":0}}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346 } }, h(G.CoinRanking, {
      title: "Classifica\xE7\xE3o",
      empty: {
        title: "Nenhuma partida jogada",
        detail: "A classifica\xE7\xE3o aparece depois da primeira partida."
      },
      subtitle: "Turma de sexta",
      coins: coins(6, 11, 3),
      people: ranked,
      me: "Caio"
    })))(React.createElement, window.GameNight, React));</script>
</html>
```

## CountIn

3, 2, 1 na tela inteira, ao mesmo tempo em todos os aparelhos. A última tinta encolhe até o que vem depois (`into`). Nunca conta um segredo. É o modelo de peça de partida: de um jogo para outro só mudam dados. Toque em Contar para ver.

```html
<!-- @dsCard group="Partida" height=300 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [endsAt, setEndsAt] = React.useState(0);
        return h("div", null, [
          h(G.Button, {
            key: 1,
            id: "contar",
            variant: "glass",
            size: "xl",
            onClick: () => setEndsAt(Date.now() + 2400)
          }, "Contar"),
          endsAt > 0 && h(G.CountIn, {
            key: endsAt,
            endsAt,
            now: Date.now,
            lasts: 2400,
            leaves: 420,
            into: "#contar",
            label: "A partida vai come\xE7ar",
            verb: "Desenhe"
          })
        ]);
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## Countdown

O tempo que falta, em segundos inteiros. Fica amarelo nos últimos 10. O relógio é o do líder (`now`), igual em todos os aparelhos.

```html
<!-- @dsCard group="Partida" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h(G.Countdown, { endsAt: Date.now() + 47000, now: Date.now, className: "text-4xl" }))(React.createElement, window.GameNight, React));</script>
</html>
```

## Cover

```html
<!-- @dsCard height=300 -->
<!doctype html>
<html lang="pt-BR">
  <meta charset="utf-8" />
  <link
    rel="stylesheet"
    href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500&family=Space+Grotesk:wght@700&display=swap"
  />
  <!--
blocos: primary 224x176, paper 104x176, player-2 104x104, player-3 224x104, ink-pink 104x104
arranjo: prateleira de cartas de jogo, de larguras diferentes, saindo pela direita e por cima
padrão: discos do tamanho de avatares (44) sobre os blocos, porque as pessoas são o centro da noite
medidas: size-11 para os discos, radius-4xl nos cartões, 16 entre eles
-->
  <style>
    body {
      margin: 0;
      min-height: 0;
      background: var(--background);
    }
    .cover {
      position: relative;
      width: 960px;
      height: 300px;
      overflow: hidden;
      background: var(--background);
    }
    .cover svg {
      position: absolute;
      left: 480px;
      top: 0;
    }
    .cover rect {
      rx: var(--radius-4xl, 30px);
    }
    .words {
      position: absolute;
      left: 36px;
      bottom: 32px;
      width: 420px;
    }
    .words b {
      display: block;
      font:
        700 92px/0.92 "Space Grotesk",
        sans-serif;
      letter-spacing: -0.04em;
      color: var(--foreground);
    }
    .words span {
      display: block;
      margin-top: 18px;
      font:
        400 14px/1.4 "DM Sans",
        sans-serif;
      color: var(--muted-foreground);
    }
  </style>
  <div class="cover">
    <svg width="480" height="300" viewBox="0 0 480 300" aria-hidden="true">
      <rect x="0" y="-24" width="224" height="176" fill="var(--primary)"></rect>
      <rect x="240" y="-24" width="104" height="176" fill="var(--paper)"></rect>
      <rect x="360" y="-24" width="160" height="176" fill="var(--player-2)"></rect>
      <rect x="0" y="168" width="104" height="104" fill="var(--ink-pink)"></rect>
      <rect x="120" y="168" width="224" height="104" fill="var(--player-3)"></rect>
      <rect x="360" y="168" width="160" height="104" fill="var(--card)"></rect>
      <g fill="var(--background)">
        <circle cx="46" cy="106" r="22"></circle>
        <circle cx="102" cy="106" r="22"></circle>
        <circle cx="158" cy="106" r="22"></circle>
        <circle cx="292" cy="106" r="22"></circle>
        <circle cx="406" cy="106" r="22"></circle>
        <circle cx="52" cy="220" r="22"></circle>
        <circle cx="166" cy="220" r="22"></circle>
        <circle cx="222" cy="220" r="22"></circle>
      </g>
      <circle cx="406" cy="220" r="22" fill="var(--primary)"></circle>
    </svg>
    <div class="words">
      <b>Game Night</b
      ><span>Poucas telas, iguais para todos os jogos. O resto é de cada jogo.</span>
    </div>
  </div>
</html>
```

## FieldList

Campos do mesmo assunto, um por linha, com o valor no fim. É a tela de Ajustes de qualquer jogo. Toque em uma linha para abrir.

- `ChoiceLine`: uma opção entre poucas; escolher fecha.
- `PicksLine`: várias ao mesmo tempo; a primeira, separada, é nenhuma delas.
- `AmountLine`: um número dentro dos limites, com deslizador. Com `nudge`, muda na própria linha, com mais e menos.
- `RangeLine`: o mínimo e o máximo juntos, com `RangeSlider`. Iguais, a linha mostra um valor só.
- O que abre é sempre um `FieldSheet`.

```html
<!-- @dsCard group="Campos" height=310 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [level, setLevel] = React.useState(1), [picked, setPicked] = React.useState([]), [rounds, setRounds] = React.useState(3), [time, setTime] = React.useState({ min: 5, max: 15 }), topics = ["Animal", "Comida", "Lugar"];
        return h("div", { style: { width: 346 } }, h(G.FieldList, { title: "Partida" }, [
          h(G.ChoiceLine, {
            key: 1,
            label: "Dificuldade",
            options: ["F\xE1cil", "M\xE9dia", "Dif\xEDcil"].map((label, value) => ({ label, value })),
            value: level,
            onChange: setLevel
          }),
          h(G.PicksLine, {
            key: 2,
            label: "Categorias",
            none: "Todas",
            summary: picked.length === 0 ? "Todas" : String(picked.length),
            options: topics.map((label, value) => ({ label, value })),
            picked,
            onChange: setPicked
          }),
          h(G.AmountLine, {
            key: 3,
            label: "Rodadas",
            min: 1,
            max: 5,
            step: 1,
            stops: [1, 2, 3, 4, 5],
            nudge: !0,
            value: rounds,
            onChange: setRounds
          }),
          h(G.RangeLine, {
            key: 4,
            label: "Tempo",
            stops: Array.from({ length: 30 }, (_, index) => index + 1),
            format: G.timeText,
            value: time,
            onChange: setTime
          })
        ]));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## FieldSheet

Gaveta que abre por cima da tela: embaixo no celular, no meio em tela larga. É a dos Ajustes e também a de escolher a sala na página do jogo.

- Escolher fecha. Com `stays`, fica aberta enquanto o valor muda e termina em Pronto.
- `footer` fica sempre à vista, embaixo do que rola, como o botão de criar ou entrar em uma sala.
- Sem `trigger`, quem a mostra decide quando, com `open`.

```html
<!-- @dsCard group="Campos" height=340 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h(G.FieldSheet, {
      title: "Escolha uma sala",
      trigger: h(G.Button, { variant: "glass", size: "xl" }, "Abrir a gaveta"),
      footer: h(G.Button, { variant: "glass", size: "xl", style: { width: "100%" } }, "Adicionar sala")
    }, h("p", { className: "px-2.5 text-muted-foreground" }, "O conte\xFAdo rola aqui.")))(React.createElement, window.GameNight, React));</script>
</html>
```

## FloatingReactions

Os emojis que cada um manda, subindo pela direita com o nome de quem reagiu. Ficam por cima de tudo e não bloqueiam toques. `large` é o tamanho da TV. Toque em Reagir para ver.

```html
<!-- @dsCard group="Ações" height=260 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [count, setCount] = React.useState(0);
        return h("div", null, [
          h(G.Button, { key: 1, variant: "glass", size: "xl", onClick: () => setCount(count + 1) }, "Reagir"),
          count > 0 && h(G.FloatingReactions, {
            key: 2,
            items: [{ key: String(count), emoji: "\uD83D\uDD25", name: "Caio", lane: count % 3 }]
          })
        ]);
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## GameCard

A capa de um jogo, em Jogos: o desenho dele, o nome, quantas pessoas e o tempo médio. O ícone de TV só aparece no jogo que precisa de uma.

- Ocupa a largura que recebe, em proporção 2 por 3.
- Fora de Jogos vai só o logo (`GameLogo`), um quadrado pequeno, com o nome ao lado.
- Cada jogo traz a própria capa e diz se o texto sobre ela é claro ou escuro.
- No código fica em `src/platform/ui/game-card.tsx`, porque precisa conhecer o jogo.

```html
<!-- @dsCard group="Jogos e telas" height=320 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div class="flex items-end gap-5">
<div style="width:184px"><span class="@container relative isolate flex aspect-2/3 flex-col justify-end overflow-hidden rounded-2xl text-paper-foreground"><span aria-hidden="true" class="relative block overflow-hidden bg-paper absolute! inset-0 -z-10 size-full"><svg viewBox="60 34 202 172" fill="none" stroke="var(--ink-purple)" stroke-width="8" stroke-linecap="round" stroke-linejoin="round" class="cover-art"><path d="M96 118 C92 84 98 58 104 44 C118 54 130 66 138 78 C152 74 170 74 184 78 C192 66 204 54 218 44 C224 58 230 84 226 118 C230 168 200 196 161 196 C122 196 92 168 96 118 Z" pathLength="1" stroke-dasharray="1" style="animation:ink-draw 800ms var(--ease-premium) both;animation-delay:150ms"></path><path d="M132 116 C132 108 140 108 140 116 C140 124 132 124 132 116 M182 116 C182 108 190 108 190 116 C190 124 182 124 182 116" pathLength="1" stroke-dasharray="1" style="animation:ink-draw 800ms var(--ease-premium) both;animation-delay:410ms"></path><path d="M154 140 L168 140 L161 148 Z M161 148 C160 162 142 164 138 154 M161 148 C162 162 180 164 184 154" pathLength="1" stroke-dasharray="1" style="animation:ink-draw 800ms var(--ease-premium) both;animation-delay:670ms"></path><path d="M112 136 L70 128 M112 148 L68 154 M210 136 L252 128 M210 148 L254 154" pathLength="1" stroke-dasharray="1" style="animation:ink-draw 800ms var(--ease-premium) both;animation-delay:930ms"></path></svg></span><span class="flex flex-col gap-[3.5cqw] p-[8cqw]"><span class="font-display text-card-title leading-none font-bold tracking-tight whitespace-nowrap">Rabisca</span><span class="flex flex-col *:h-[1.3em] [&amp;_svg]:size-[1.3em] [&amp;_svg]:shrink-0 [&amp;_svg]:not-first:ml-[0.45em] gap-[0.3em] text-card-meta leading-[1.2] font-semibold"><span class="flex items-center gap-[0.35em] whitespace-nowrap"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-users" aria-hidden="true"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"></path><path d="M16 3.128a4 4 0 0 1 0 7.744"></path><path d="M22 21v-2a4 4 0 0 0-3-3.87"></path><circle cx="9" cy="7" r="4"></circle></svg><span aria-hidden="true">2-12</span><span class="sr-only">2 a 12 jogadores.</span></span><span class="flex items-center gap-[0.35em] whitespace-nowrap"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-clock" aria-hidden="true"><circle cx="12" cy="12" r="10"></circle><path d="M12 6v6l4 2"></path></svg><span aria-hidden="true">10-20 min</span><span class="sr-only">Tempo médio: 10 a 20 minutos.</span></span></span></span></span></div>
<span class="relative block size-12 shrink-0 overflow-hidden rounded-lg"><span aria-hidden="true" class="relative block overflow-hidden bg-paper absolute! inset-0 size-full"><svg viewBox="60 34 202 172" fill="none" stroke="var(--ink-purple)" stroke-width="8" stroke-linecap="round" stroke-linejoin="round" class="absolute inset-0 m-auto size-[76%]"><path d="M96 118 C92 84 98 58 104 44 C118 54 130 66 138 78 C152 74 170 74 184 78 C192 66 204 54 218 44 C224 58 230 84 226 118 C230 168 200 196 161 196 C122 196 92 168 96 118 Z" pathLength="1" stroke-dasharray="1" style="animation:ink-draw 800ms var(--ease-premium) both;animation-delay:150ms"></path><path d="M132 116 C132 108 140 108 140 116 C140 124 132 124 132 116 M182 116 C182 108 190 108 190 116 C190 124 182 124 182 116" pathLength="1" stroke-dasharray="1" style="animation:ink-draw 800ms var(--ease-premium) both;animation-delay:410ms"></path><path d="M154 140 L168 140 L161 148 Z M161 148 C160 162 142 164 138 154 M161 148 C162 162 180 164 184 154" pathLength="1" stroke-dasharray="1" style="animation:ink-draw 800ms var(--ease-premium) both;animation-delay:670ms"></path><path d="M112 136 L70 128 M112 148 L68 154 M210 136 L252 128 M210 148 L254 154" pathLength="1" stroke-dasharray="1" style="animation:ink-draw 800ms var(--ease-premium) both;animation-delay:930ms"></path></svg></span></span>
</div>
</html>
```

## GlassButton

Uma ação só com ícone, em um círculo de vidro de 44 px. Fica nos cantos do topo: voltar à esquerda; ferramentas da tela e saída à direita, no máximo duas ferramentas.

- `label` é obrigatório: é o que o leitor de tela diz.
- Sair usa sempre o mesmo ícone, `ExitIcon`, no mesmo canto.

```html
<!-- @dsCard group="Ações" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", gap: 12 } }, [
      h(G.GlassButton, { key: 1, label: "Voltar" }, h(G.icons.ChevronLeft)),
      h(G.GlassButton, { key: 2, label: "Ajustes" }, h(G.icons.SlidersHorizontal)),
      h(G.GlassButton, { key: 3, label: "Op\xE7\xF5es do l\xEDder" }, h(G.LeaderIcon)),
      h(G.GlassButton, { key: 4, label: "Sair" }, h(G.ExitIcon))
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## HandheldMessage

Uma situação no meio do celular: esperar, resultado, erro. Um título curto e, se preciso, uma frase.

```html
<!-- @dsCard group="Partida" height=160 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346, display: "flex" } }, h(G.HandheldMessage, { title: "Aguardando" }, "A partida continua quando o l\xEDder voltar.")))(React.createElement, window.GameNight, React));</script>
</html>
```

## Icons

Os ícones próprios, na mesma linha dos outros: `GamesIcon` (controle) e `RoomsIcon` (pessoas) são as abas; `EnterIcon` é entrar em uma sala, com a seta indo para a porta; `ExitIcon` é sair, com a seta indo para fora. Todo o resto vem do Lucide.

```html
<!-- @dsCard group="Identidade" height=110 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", gap: 28 } }, [
      ["Jogos", G.GamesIcon],
      ["Salas", G.RoomsIcon],
      ["Entrar", G.EnterIcon],
      ["Sair", G.ExitIcon]
    ].map(([name, Icon]) => h("span", { key: name, style: { display: "grid", justifyItems: "center", gap: 8 } }, [
      h(Icon, { key: 1, "aria-hidden": !0, className: "size-7" }),
      h("small", { key: 2, className: "text-sm text-muted-foreground" }, name)
    ]))))(React.createElement, window.GameNight, React));</script>
</html>
```

## Input

Texto curto em uma linha, como o nome da pessoa ou o código da sala. Em 48 px de altura, com 16 px de letra ou mais, para o iPhone não aproximar a tela.

```html
<!-- @dsCard group="Campos" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346 } }, h(G.Input, {
      "aria-label": "Seu nome",
      defaultValue: "Caio",
      className: "h-12 rounded-full px-5 text-lg md:text-lg"
    })))(React.createElement, window.GameNight, React));</script>
</html>
```

## LanguageFlag

Um idioma, sempre como a bandeira em um círculo. O tamanho vem de `className`; ao lado do nome do idioma, `label` vazio.

```html
<!-- @dsCard group="Identidade" height=60 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", gap: 12 } }, [
      h(G.LanguageFlag, { key: "pt", language: "pt" }),
      h(G.LanguageFlag, { key: "en", language: "en" })
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## LanguageToggle

A escolha entre os dois idiomas. A peça cinza desliza até o escolhido; o roxo fica para o botão da tela. Só ao criar uma sala, porque o idioma dela não muda depois.

```html
<!-- @dsCard group="Campos" height=120 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [value, onChange] = React.useState("pt");
        return h("div", { style: { width: 298 } }, h(G.LanguageToggle, { label: "Idioma das palavras", value, onChange }));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## LeaderIcon

Marca quem lidera a sala: ao lado do nome em listas, nas salas que a pessoa lidera e no botão do líder na partida. Não vai no botão da sala.

```html
<!-- @dsCard group="Pessoas" height=70 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h(G.LeaderIcon))(React.createElement, window.GameNight, React));</script>
</html>
```

## LeaderMenu

A coroa do líder na partida, com o menu dela. Pausar é sempre a primeira e Encerrar, a última: são do app, iguais em todos os jogos. O meio é do jogo.

- `actions`: o que o jogo dá ao líder agora, como "Pular a vez" ou "Recomeçar rodada". Pode vir vazio.
- `paused` troca Pausar por Continuar, em roxo. Sem `onPause`, não há o que pausar.
- Encerrar, e o que o jogo marcar, pergunta antes com `Question`.
- Toque na coroa para abrir, e em Pausar para ver a troca.

```html
<!-- @dsCard group="Ações" height=260 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h("div", { style: { display: "flex", justifyContent: "flex-end", width: 300 } }, h(() => {
        const [paused, pause] = React.useState(!1);
        return h(G.LeaderMenu, {
          paused,
          onPause: () => pause(!paused),
          actions: [{ label: "A\xE7\xE3o do jogo", icon: G.icons.SkipForward, onSelect() {} }],
          onStop() {}
        });
      }));
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## MatchCard

O cartão branco do topo, logo abaixo do topo da partida, no lugar do `MatchTitle`: o assunto da tela, como um tópico, um tema ou uma dica.

- A altura é sempre a mesma, 88 px. Um texto comprido quebra em linhas, e a letra só diminui, de 26 até 16 px, se ainda não couber.
- `corner`, opcional: preenche o canto esquerdo inteiro, como uma cor.
- `side`, opcional: algo do jogo, à esquerda, com a forma e o tamanho dele, sem corte, como a letra da rodada.
- `detail`, opcional: uma segunda linha pequena. Sem ela por padrão.
- `largest`: a letra começa menor, em rem.
- Em uma tela com lista, vai em `card`, na `MatchListScreen`.

```html
<!-- @dsCard group="Partida" height=320 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { className: "flex flex-col gap-3", style: { width: 374 } }, h(G.MatchCard, { text: "Comidas que voc\xEA comeria todos os dias" }), h(G.MatchCard, {
      text: "Animal",
      side: h("span", {
        className: "grid size-14 place-items-center rounded-2xl bg-paper-foreground font-display text-4xl leading-none font-bold text-paper"
      }, "M")
    }), h(G.MatchCard, {
      text: "Azulejo antigo",
      corner: h("span", { style: { background: "var(--player-2)" } })
    })))(React.createElement, window.GameNight, React));</script>
</html>
```

## MatchList

Uma lista de até 12, em qualquer jogo, de pessoas ou de palavras. O jogo diz o tipo e as partes de cada linha; o desenho e a medida são da peça.

- `kind`: `one` (círculo), `many` (quadrado; `limit` é o máximo), `order` (número e barrinhas), `write` (um campo por linha) e `read`.
- Cada item tem `text` e, se quiser, `number`, `person`, `note` (frase embaixo) e `end`, o que vai no fim, sempre à direita: `votes`, `done` e `of` (pontinhos), `correct` (bolinhas de certo e errado), `swatch` (uma cor), `sign` (uma resposta), `gain` (pontos ganhos), `value` ou `text`. Tudo se combina, menos em `write`.
- `onEdit`, opcional em `order`: tocar no texto, sem arrastar, avisa qual linha corrigir, e o jogo abre a escrita nela.
- Mais de 6 pontinhos ou bolinhas ficam em duas fileiras, metade em cada.
- `correct` tem uma bolinha por lugar, na ordem, até 12: verde e cheia se está certa, vermelha e vazada se está errada. Pode mudar com a tela aberta, e o leitor de tela diz "4 de 10 certas". Em `mine`, fica em uma cápsula escura.
- `swatch`, com `label`, é uma cor; `null` guarda o lugar dela, tracejado. `gain` são os pontos ganhos, em verde. Os dois têm largura fixa, e cada parte fica em uma coluna.
- `sign`, com `label`, é uma resposta em um círculo: `right`, check verde; `wrong`, X vermelho; `neutral`, traço cinza; `tie`, traço amarelo.
- `mine` é a linha da pessoa deste celular, em roxo, e não pode ser escolhida.
- `locked`, depois de confirmar: nada responde ao toque, e só o escolhido fica aceso.
- Todas as linhas têm a mesma altura, a da maior. Sem espaço, encolhem; se não basta, a lista rola, com 1/3 da próxima à vista.
- Ela ocupa o espaço que sobra, então o que está em volta precisa ter altura definida.

```html
<!-- @dsCard group="Partida" height=1444 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const group = [{"id":"1","name":"Jogador 1","emoji":"🦊","color":0,"connected":true},{"id":"2","name":"Jogador 2","emoji":"🐼","color":1,"connected":true},{"id":"3","name":"Jogador 3","emoji":"🦄","color":2,"connected":true},{"id":"4","name":"Jogador 4","emoji":"🐸","color":3,"connected":true},{"id":"5","name":"Jogador 5","emoji":"🐯","color":4,"connected":true},{"id":"6","name":"Jogador 6","emoji":"🐙","color":5,"connected":true},{"id":"7","name":"Jogador 7","emoji":"🐨","color":6,"connected":true},{"id":"8","name":"Jogador 8","emoji":"🐰","color":7,"connected":true},{"id":"9","name":"Jogador 9","emoji":"🐵","color":8,"connected":true},{"id":"10","name":"Jogador 10","emoji":"🐝","color":9,"connected":true},{"id":"11","name":"Jogador 11","emoji":"🐧","color":10,"connected":true},{"id":"12","name":"Jogador 12","emoji":"🦁","color":11,"connected":true}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => {
      const votes = (...who) => ({ votes: who.map((index) => group[index]) }), rows = group.slice(0, 3).map((person) => ({ id: person.id, person, text: person.name })), words = ["Macaco", "Miau", "Mosquito"].map((text) => ({ id: text, text })), nothing = () => {}, list = (props) => h("div", { key: props.label, className: "flex flex-col", style: { height: 216 } }, h(G.MatchList, { onChoose: nothing, onOrder: nothing, ...props }));
      return h("div", { className: "grid w-full gap-4" }, [
        list({ label: "Escolher uma", kind: "one", items: rows, chosen: ["2"] }),
        list({ label: "Marcar v\xE1rias", kind: "many", items: words, chosen: ["Miau", "Mosquito"] }),
        list({ label: "Ordenar", kind: "order", items: words, onEdit: nothing }),
        list({
          label: "S\xF3 ler",
          kind: "read",
          items: [
            { ...rows[0], note: "sol, mar, brisa", end: [votes(3, 4, 5)] },
            { ...rows[1], mine: !0, end: [{ done: 8, of: 12 }, { value: "+3" }] },
            { ...rows[2], note: "onda", end: [{ text: "a seguir" }] }
          ]
        }),
        list({
          label: "Certas e erradas",
          kind: "read",
          items: rows.map((row, index) => ({
            ...row,
            mine: index === 1,
            end: [
              {
                correct: ["1101001110", "0100101000", "1111011101"][index].split("").map((one) => one === "1")
              }
            ]
          }))
        }),
        list({
          label: "Cor e pontos ganhos",
          kind: "read",
          items: rows.map((row, index) => ({
            ...row,
            mine: index === 1,
            end: [
              { value: ["0", "1", "\u2013"][index] },
              { swatch: ["#FE6BB7", "#FE92BF", null][index], label: "A cor que escolheu" },
              { gain: [100, 75, 0][index] }
            ]
          }))
        })
      ]);
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## MatchListScreen

A tela inteira de uma partida com uma lista de até 12: título com instrução, a `MatchList`, quem está pronto e os botões. Use sempre que a tela for só isso.

- `title` e `text` seguem a regra do `MatchTitle`. No lugar dos dois, `card` recebe o que o `MatchCard` aceita.
- `list` recebe tudo que a `MatchList` aceita.
- `ready`, opcional, recebe tudo que o `ReadyPeople` aceita.
- Dentro vão os botões, ou a `StatusBar` no lugar deles. Sem nada, como ao escrever, a lista fica com o lugar.
- O tipo da lista pode mudar com a tela aberta, como de ordenar para escrever em uma linha e voltar: o texto e a ordem são do jogo.

```html
<!-- @dsCard group="Partida" height=700 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const group = [{"id":"1","name":"Jogador 1","emoji":"🦊","color":0,"connected":true},{"id":"2","name":"Jogador 2","emoji":"🐼","color":1,"connected":true},{"id":"3","name":"Jogador 3","emoji":"🦄","color":2,"connected":true},{"id":"4","name":"Jogador 4","emoji":"🐸","color":3,"connected":true},{"id":"5","name":"Jogador 5","emoji":"🐯","color":4,"connected":true},{"id":"6","name":"Jogador 6","emoji":"🐙","color":5,"connected":true},{"id":"7","name":"Jogador 7","emoji":"🐨","color":6,"connected":true},{"id":"8","name":"Jogador 8","emoji":"🐰","color":7,"connected":true},{"id":"9","name":"Jogador 9","emoji":"🐵","color":8,"connected":true},{"id":"10","name":"Jogador 10","emoji":"🐝","color":9,"connected":true},{"id":"11","name":"Jogador 11","emoji":"🐧","color":10,"connected":true},{"id":"12","name":"Jogador 12","emoji":"🦁","color":11,"connected":true}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { className: "flex w-full flex-col", style: { height: 660 } }, h(G.MatchListScreen, {
      title: "Quem \xE9 o impostor?",
      text: "Conversem em voz alta sobre as dicas",
      list: {
        kind: "read",
        label: "As dicas de cada um",
        items: group.map((person, index) => ({
          id: person.id,
          person,
          text: person.name,
          note: "sol, mar",
          mine: index === 2
        }))
      },
      ready: { people: group, ready: ["2", "5", "6"] }
    }, h(G.Button, { className: "h-13 flex-1 text-base" }, "Pronto para votar"))))(React.createElement, window.GameNight, React));</script>
</html>
```

## MatchListStage

A `MatchList` da TV e do celular deitado: até 12 linhas, só para ler. Todos ficam sempre à vista, sem rolar.

- Cada item tem `text` e, se quiser, `number`, `person` e `end`, o que vai no fim: `done` e `of` (pontinhos), `swatch` (uma cor), `gain` (pontos ganhos), `value` ou `text`. São as mesmas partes da `MatchList`, sem `note`, sem `correct` e sem `votes`, que no suporte são da `VoteRow`.
- As linhas dividem a altura e são todas iguais. No celular deitado, com mais de 6, ficam em duas colunas.
- Só no suporte: `words`, tudo o que a pessoa escreveu, com a letra de todos menor até caber; `writing`, de quem está escrevendo; `offline`, de quem perdeu a conexão. `ready` põe o sinal verde na foto, e `next` marca quem vem a seguir.
- `beside` são duas colunas lado a lado, para uma lista que cresce: ninguém muda de lugar quando entra mais um.
- Quando divide a tela com outra coisa, `tv` e `flat` dizem a altura que ela tem (`space`) e a da linha mais alta (`row`).
- Ninguém é roxo: a tela é de todos.
- A medida é da tela inteira, e a largura é a do espaço que recebe.

```html
<!-- @dsCard group="Partida" height=560 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const group = [{"id":"1","name":"Jogador 1","emoji":"🦊","color":0,"connected":true},{"id":"2","name":"Jogador 2","emoji":"🐼","color":1,"connected":true},{"id":"3","name":"Jogador 3","emoji":"🦄","color":2,"connected":true},{"id":"4","name":"Jogador 4","emoji":"🐸","color":3,"connected":true},{"id":"5","name":"Jogador 5","emoji":"🐯","color":4,"connected":true},{"id":"6","name":"Jogador 6","emoji":"🐙","color":5,"connected":true},{"id":"7","name":"Jogador 7","emoji":"🐨","color":6,"connected":true},{"id":"8","name":"Jogador 8","emoji":"🐰","color":7,"connected":true},{"id":"9","name":"Jogador 9","emoji":"🐵","color":8,"connected":true},{"id":"10","name":"Jogador 10","emoji":"🐝","color":9,"connected":true},{"id":"11","name":"Jogador 11","emoji":"🐧","color":10,"connected":true},{"id":"12","name":"Jogador 12","emoji":"🦁","color":11,"connected":true}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h(G.MatchListStage, {
      label: "Pessoas",
      items: group.slice(0, 5).map((person, index) => ({
        id: person.id,
        text: person.name,
        person,
        end: [{ done: [4, 3, 5, 3, 2][index], of: 6 }]
      }))
    }))(React.createElement, window.GameNight, React));</script>
</html>
```

## MatchTitle

O título da tela, em azul, com a instrução embaixo: o que fazer agora. Fica logo abaixo do topo da partida, sempre no mesmo lugar.

- `title` tem poucas palavras: "Vote no impostor", ou o assunto da vez, como "Animal".
- O título e o texto cabem em uma linha ou, se precisarem, em duas cada um. O que vem abaixo se adapta: a lista encolhe ou rola.
- O texto de dentro é uma frase curta, sem ponto final: "Escolha uma pessoa e confirme".
- Só com os dois. Um título sem instrução, ou sobre um cartão, é do jogo.

```html
<!-- @dsCard group="Partida" height=110 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346 } }, h(G.MatchTitle, { title: "Vote no impostor" }, "Escolha uma pessoa e confirme")))(React.createElement, window.GameNight, React));</script>
</html>
```

## MatchTop

O topo de toda partida: onde ela está e o relógio, no mesmo lugar em todo celular. O canto é do app.

- `title` é um texto fixo, que encolhe para caber, ou de quem é a vez (`turnOf`), em que só o nome pode ser cortado.
- `subtitle` é só para uma parte da rodada, como "Categoria 1 de 2" ou "Dica 1 de 2". Nunca para um estado, como "Fim da rodada".
- `icon` é opcional e vai antes do título, como a letra da rodada. O jogo dá só o desenho, que preenche o lugar; o tamanho (48 px), os cantos (14 px) e a distância (12 px) são daqui.
- Sem `endsAt`, não há relógio.

```html
<!-- @dsCard group="Partida" height=180 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => {
      const time = { endsAt: Date.now() + 47000, now: Date.now }, letter = h("span", {
        className: "bg-paper text-paper-foreground font-display text-3xl font-bold",
        style: { display: "grid", placeItems: "center" }
      }, "M");
      return h("div", { style: { width: 346, display: "grid", gap: 16 } }, [
        h("div", { key: 1, style: { display: "flex" } }, [
          h(G.MatchTop, { key: 1, title: "Rodada 1 de 2", subtitle: "Dica 1 de 2", ...time })
        ]),
        h("div", { key: 2, style: { display: "flex" } }, [
          h(G.MatchTop, {
            key: 1,
            icon: letter,
            title: "Rodada 2 de 5",
            subtitle: "Categoria 3 de 6",
            ...time
          })
        ])
      ]);
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## NavBar

Os lugares principais do app, em uma cápsula de vidro de 56 px, embaixo da tela. Só ícones; o nome é lido em voz alta.

```html
<!-- @dsCard group="Ações" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [current, setCurrent] = React.useState("Jogos"), icons = {
          Jogos: h(G.GamesIcon),
          Salas: h(G.RoomsIcon),
          Perfil: h(G.PlayerAvatar, { ...people[0], className: "size-8 text-lg" })
        };
        return h("div", { style: { width: 280, display: "flex" } }, h(G.NavBar, {
          tabs: Object.entries(icons).map(([label, icon]) => ({
            key: label,
            label,
            icon,
            current: label === current,
            onSelect: () => setCurrent(label)
          }))
        }));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## NumberField

Um número para digitar ou ajustar com mais e menos. O texto embaixo (`limits`) diz os limites em palavras, e o valor se corrige sozinho se passar deles.

```html
<!-- @dsCard group="Campos" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [value, onChange] = React.useState(2);
        return h("div", { style: { width: 346 } }, h(G.NumberField, {
          label: "Quantidade",
          limits: "De 2 a 4",
          min: 2,
          max: 4,
          step: 1,
          value,
          onChange
        }));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## PageDots

Em qual de quantas, sem texto: a marca comprida, roxa, é a de agora; as claras já passaram; as escuras ainda vêm. Para uma fila que passa de um em um, até 12.

- `page` começa em 1, e `of` é quantas são. A mudança desliza.
- O leitor de tela diz "2 de 4".

```html
<!-- @dsCard group="Partida" height=60 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h(G.PageDots, { page: 2, of: 4 }))(React.createElement, window.GameNight, React));</script>
</html>
```

## PauseVeil

O jogo parado, igual em todos os jogos, no celular e no suporte: a partida fica desfocada e escura, com o símbolo por cima. Quem mostra é a plataforma, nunca um jogo.

- Sem `away`, o líder pausou: "Aguardando líder continuar".
- Com `away`, alguém caiu, e a frase diz os nomes, em roxo: "Aguardando Leo reconectar", "Aguardando Leo e Duda reconectarem". Do quarto em diante, "Aguardando Leo, Duda e mais 2 reconectarem".
- Só o canto da direita responde: Sair, ou a coroa do líder e o menu dela.
- `stage` é para o suporte, maior.

```html
<!-- @dsCard group="Partida" height=640 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", gap: 16 } }, [[], ["Leo"]].map((away) => h("div", {
      key: away.length,
      style: { position: "relative", width: 280, height: 600, transform: "translate(0)" }
    }, h(G.PauseVeil, { away })))))(React.createElement, window.GameNight, React));</script>
</html>
```

## PersonName

O nome de alguém dentro de uma frase, sempre em roxo: "Bia venceu!", "Vez de Caio". Em listas, o nome fica na cor normal.

```html
<!-- @dsCard group="Pessoas" height=80 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("p", { className: "font-display text-3xl font-bold tracking-tight" }, [
      h(G.PersonName, { key: 1 }, "Bia"),
      " venceu!"
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## PersonPortrait

Uma pessoa em destaque: o avatar, logo embaixo o nome e, se for o caso, as moedas. Use quando a tela fala de uma pessoa, como quem está escolhendo a palavra no Rabisca, e não é uma lista. Em listas, use `PersonRow`.

- O tamanho da letra define o de tudo: o avatar e o espaço acompanham. No celular, 26 px; na TV, conforme o espaço.
- `tint` é a cor do nome: `white` (padrão) ou `purple`, para quem a tela destaca. Sobre `paper`, use sempre `purple`, que ali vira `ink-purple` sozinho.
- `coins` mostra as três moedas embaixo do nome, também quando são 0. Sem ele, não há moeda.
- O nome fica em uma linha; o que não cabe some aos poucos no fim.
- `dimmed` é quem está ausente ou com o jogo pausado: só o avatar apaga.

```html
<!-- @dsCard group="Pessoas" height=220 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const coins = (gold, silver, bronze) => ({ gold, silver, bronze });const ranked = [{"id":"Bia","place":1,"name":"Bia","emoji":"🦊","color":0,"coins":{"gold":3,"silver":1,"bronze":2}},{"id":"Caio","place":2,"name":"Caio","emoji":"🐼","color":1,"coins":{"gold":2,"silver":4,"bronze":1}},{"id":"Duda","place":3,"name":"Duda","emoji":"🦄","color":2,"coins":{"gold":1,"silver":6,"bronze":0}},{"id":"Edu","place":4,"name":"Edu","emoji":"🐸","color":3,"coins":{"gold":0,"silver":0,"bronze":0}}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", gap: 8 } }, [
      h("div", { key: 1, className: "rounded-2xl bg-paper p-3" }, h(G.PersonPortrait, {
        ...people[1],
        tint: "purple",
        className: "text-xl"
      })),
      h("div", { key: 2, className: "p-3" }, h(G.PersonPortrait, { ...people[0], coins: ranked[0].coins, className: "text-xl" })),
      h("div", { key: 3, className: "p-3" }, h(G.PersonPortrait, {
        ...people[2],
        tint: "purple",
        coins: ranked[1].coins,
        className: "text-xl"
      }))
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## PersonRow

Uma pessoa em qualquer lista: sala, ranking, quem está pronto. A linha é sempre a mesma; muda só o que vai no fim (`children`).

- Quem está pronto tem só o check verde, o mesmo do botão Estou pronto. Quem não está, "Ainda não".
- A coroa roxa marca o líder. `dimmed` é quem está ausente; `highlighted`, quem acabou de vencer.
- `status`: um ponto no avatar, só na lista da Sala. Verde, online; amarelo, ausente; vazado em cinza, offline.
- `action`: o que dá para fazer com a pessoa, ao arrastar a linha para a esquerda. Na sala, o líder promove ou remove, e o nome continua à vista.

```html
<!-- @dsCard group="Pessoas" height=260 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const coins = (gold, silver, bronze) => ({ gold, silver, bronze });const ranked = [{"id":"Bia","place":1,"name":"Bia","emoji":"🦊","color":0,"coins":{"gold":3,"silver":1,"bronze":2}},{"id":"Caio","place":2,"name":"Caio","emoji":"🐼","color":1,"coins":{"gold":2,"silver":4,"bronze":1}},{"id":"Duda","place":3,"name":"Duda","emoji":"🦄","color":2,"coins":{"gold":1,"silver":6,"bronze":0}},{"id":"Edu","place":4,"name":"Edu","emoji":"🐸","color":3,"coins":{"gold":0,"silver":0,"bronze":0}}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("ul", {
      style: { width: 346, display: "flex", flexDirection: "column", gap: 10 }
    }, people.map((person, index) => h(G.PersonRow, { key: person.name, ...person, highlighted: index === 0 }, index === 0 ? h(G.CoinCount, { coins: ranked[0].coins }) : index === 1 ? h(G.icons.Check, {
      role: "img",
      "aria-label": "Pronto",
      className: "size-6 text-success"
    }) : h("span", { className: "text-[0.9375rem] font-semibold text-warning" }, "Ainda n\xE3o")))))(React.createElement, window.GameNight, React));</script>
</html>
```

## PlayerAvatar

Quem a pessoa é, em todo lugar: um emoji sobre uma cor. Quatro tamanhos no celular e um para a TV (`stage`). `dimmed` é quem está ausente.

```html
<!-- @dsCard group="Pessoas" height=130 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", alignItems: "center", gap: 14 } }, [
      h(G.PlayerAvatar, { key: 1, emoji: "\uD83E\uDD8A", color: 0, size: "lg" }),
      h(G.PlayerAvatar, { key: 2, emoji: "\uD83D\uDC3C", color: 1 }),
      h(G.PlayerAvatar, { key: 3, emoji: "\uD83E\uDD84", color: 2, size: "sm" }),
      h(G.PlayerAvatar, { key: 4, emoji: "\uD83D\uDC38", color: 3, dimmed: !0 })
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## Podium

O resultado de uma partida no celular: o pódio, com os pontos feitos no jogo e a moeda de cada lugar, e embaixo quem ficou fora. Em TV, use `StagePodium`. Para as moedas da sala, use `CoinRanking`.

- Cada degrau tem lugar para quantas pessoas empatarem. Com três ou mais, só os avatares, sem os nomes. Só sobe quem ganhou moeda (`coin`).
- Em roxo, só a pessoa que está com o celular (`me`): o seu degrau e o seu nome, ou a sua linha.

```html
<!-- @dsCard group="Pessoas" height=480 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const played = [{"id":"Bia","place":1,"name":"Bia","emoji":"🦊","color":0,"points":90,"coin":"gold"},{"id":"Duda","place":1,"name":"Duda","emoji":"🦄","color":2,"points":90,"coin":"gold"},{"id":"Caio","place":2,"name":"Caio","emoji":"🐼","color":1,"points":60,"coin":"silver"},{"id":"Edu","place":3,"name":"Edu","emoji":"🐸","color":3,"points":35,"coin":"bronze"},{"id":"Fabi","place":4,"name":"Fabi","emoji":"🐙","color":4,"points":10,"coin":null}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346 } }, h(G.Podium, { people: played, me: "Caio" })))(React.createElement, window.GameNight, React));</script>
</html>
```

## Points

Pontos ao lado de alguém ou de alguma coisa, em todo jogo: verde para o que se ganha, branco para o que só abate, vermelho só para o que tira pontos de alguém e cinza para zero. Um texto já escrito, como "+4 a +10", também serve.

```html
<!-- @dsCard group="Partida" height=80 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { className: "font-display text-xl font-bold", style: { display: "flex", gap: 24 } }, [6, "+4 a +10", "\u221212", -2, 0].map((value) => h(G.Points, { key: value, value }))))(React.createElement, window.GameNight, React));</script>
</html>
```

## QrCode

O caminho para entrar na sala. Ler o código já coloca a pessoa dentro, sem outra tela. Sempre sobre papel claro, com folga em volta.

```html
<!-- @dsCard group="Identidade" height=220 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 180 } }, h(G.QrCode, { value: "https://games.itsxiris.com", title: "Endere\xE7o do jogo" })))(React.createElement, window.GameNight, React));</script>
</html>
```

## Question

A pergunta de confirmação pronta, montada com `AlertDialog`: título, frase e dois botões. É a que o app usa em todo lugar.

- `action` repete a pergunta: "Encerrar jogo", nunca "OK".
- `danger` deixa o botão vermelho, só no que não tem volta.
- Com um campo dentro, use `Popup`: o mesmo cartão, com o que você puser nele.

```html
<!-- @dsCard group="Ações" height=340 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [open, ask] = React.useState(!1);
        return h("div", null, [
          h(G.Button, { key: 1, variant: "secondary", size: "xl", onClick: () => ask(!0) }, "Abrir a pergunta"),
          open && h(G.Question, {
            key: 2,
            title: "Encerrar o jogo?",
            detail: "A partida acaba para todo mundo, sem vencedor.",
            action: "Encerrar jogo",
            danger: !0,
            onAnswer: () => ask(!1)
          })
        ]);
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## RangeSlider

O mínimo e o máximo em uma linha só, com duas alças. Podem ficar iguais, e a que passa por cima da outra assume o lugar dela: a que estava parada vira o mínimo ou o máximo. Nos Ajustes, vem pronto em `RangeLine`.

```html
<!-- @dsCard group="Campos" height=80 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [value, onChange] = React.useState([5, 15]);
        return h("div", { style: { width: 346 } }, h(G.RangeSlider, { label: "Tempo", min: 1, max: 30, value, onChange }));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## RankingUpdate

O ranking no fim de uma rodada, em qualquer jogo. Todos aparecem já com o total novo, na ordem de antes, e depois um por vez, de baixo para cima, vai para o lugar de agora. Quem já está no lugar não gasta tempo.

- `rows` vem na ordem de agora (`rankingRows`), e `before` são os ids na ordem de antes (`rankingBefore`). Na primeira rodada, a de antes é a alfabética.
- `startsAt` e `now` são do relógio da partida: tudo muda no mesmo instante em todos os aparelhos, e quem chega no meio vê o meio. `still` é a pausa.
- `me` é a pessoa deste celular, em roxo, com o ganho em uma pílula escura. No suporte, ninguém.
- `stage` é o suporte: com mais de 6 pessoas, duas colunas.
- O número é a posição na lista e troca na metade de cada mudança. No final, quem empata tem o mesmo número e o próximo fica no lugar seguinte, como no pódio: 1, 2, 3, 3, 4.
- `enters` diz quem ainda entra na tela: todos, só os outros ou ninguém. Com `others`, a linha da pessoa já está lá, sozinha no topo e sem número, e desce para o lugar de antes.
- Pode ser montado antes de `startsAt`: até lá, só aparece quem não entra, na ordem de antes.
- `shown`, em cada linha, põe outra coisa no lugar do total ou do ganho, como uma soma em andamento; `null` esconde. A ordem continua vindo de `score`.
- Ocupa o espaço que recebe, e todos cabem, até 12. O relógio da tela só aparece com todos no lugar: `rankingUpdateMs` diz quando.
- Com movimento reduzido, aparece pronto em `startsAt`.

```html
<!-- @dsCard group="Partida" height=330 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const group = [{"id":"1","name":"Jogador 1","emoji":"🦊","color":0,"connected":true},{"id":"2","name":"Jogador 2","emoji":"🐼","color":1,"connected":true},{"id":"3","name":"Jogador 3","emoji":"🦄","color":2,"connected":true},{"id":"4","name":"Jogador 4","emoji":"🐸","color":3,"connected":true},{"id":"5","name":"Jogador 5","emoji":"🐯","color":4,"connected":true},{"id":"6","name":"Jogador 6","emoji":"🐙","color":5,"connected":true},{"id":"7","name":"Jogador 7","emoji":"🐨","color":6,"connected":true},{"id":"8","name":"Jogador 8","emoji":"🐰","color":7,"connected":true},{"id":"9","name":"Jogador 9","emoji":"🐵","color":8,"connected":true},{"id":"10","name":"Jogador 10","emoji":"🐝","color":9,"connected":true},{"id":"11","name":"Jogador 11","emoji":"🐧","color":10,"connected":true},{"id":"12","name":"Jogador 12","emoji":"🦁","color":11,"connected":true}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      const rows = [
        [3, 45, 95],
        [2, 50, 90],
        [0, 40, 85],
        [1, 35, 65],
        [4, 20, 55]
      ].map(([who, gain, score]) => ({ ...group[who], gain, score }));
      return h(() => {
        const [startsAt, setStartsAt] = React.useState(Date.now);
        React.useEffect(() => {
          const timer = setInterval(() => setStartsAt(Date.now()), 9000);
          return () => clearInterval(timer);
        }, []);
        return h("div", { style: { display: "flex", width: "100%", maxWidth: 374, height: 290 } }, h(G.RankingUpdate, {
          rows,
          before: ["1", "5", "3", "4", "2"],
          me: "3",
          startsAt,
          now: Date.now,
          still: !1
        }));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## ReactionRow

Reagir com um emoji. A fileira toma o lugar das abas, só para quem está em uma sala e nunca durante a partida. O último emoji aparece cortado, para mostrar que há mais.

```html
<!-- @dsCard group="Ações" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346, display: "flex" } }, h(G.ReactionRow, {
      emojis: ["\uD83D\uDE02", "\uD83D\uDC4F", "\uD83D\uDD25", "\u2764\uFE0F", "\uD83D\uDE31", "\uD83D\uDE2D"].map((emoji) => ({ emoji, name: emoji })),
      onPick() {}
    })))(React.createElement, window.GameNight, React));</script>
</html>
```

## ReadyAvatar

Um boneco de `ReadyPeople`, sozinho. Use quando cada pessoa mostra mais coisas na tela, como as dicas dela, e o check vai no avatar.

- `done` é o que o check quer dizer, para o leitor de tela.
- O tamanho vem de `className`. Sobre um cartão, diga a cor de baixo em `--under`.

```html
<!-- @dsCard group="Pessoas" height=130 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", gap: 16 } }, [
      h(G.ReadyAvatar, { key: 1, ...people[0], ready: !0, className: "size-16" }),
      h(G.ReadyAvatar, { key: 2, ...people[1], ready: !1, className: "size-16" }),
      h(G.ReadyAvatar, { key: 3, ...people[2], ready: !1, away: !0, className: "size-16" })
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## ReadyPeople

Quem o grupo está esperando: a conta e, embaixo, todos em cinza. Quem fica pronto recebe o check verde, dá um pulinho e ganha cor, uma vez só. Use quando todos precisam fazer a mesma coisa e a tela ainda não lista as pessoas. Não use onde saber quem já respondeu pode influenciar os outros.

- `people` traz todos, até 12, sempre na mesma ordem; `ready`, os códigos de quem já fez.
- `done` é o texto depois da conta, no singular e no plural: "já votou" e "já votaram". Sem ele, "pronto" e "prontos".
- Quem está ausente (`connected` falso) fica apagado, com um aro, e sai da conta.
- No celular, sempre uma fila, sem nomes. `stage` é o suporte: maior e com nomes, em duas filas a partir de 7 pessoas.
- A altura não muda quando alguém fica pronto.

```html
<!-- @dsCard group="Pessoas" height=480 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const group = [{"id":"1","name":"Jogador 1","emoji":"🦊","color":0,"connected":true},{"id":"2","name":"Jogador 2","emoji":"🐼","color":1,"connected":true},{"id":"3","name":"Jogador 3","emoji":"🦄","color":2,"connected":true},{"id":"4","name":"Jogador 4","emoji":"🐸","color":3,"connected":true},{"id":"5","name":"Jogador 5","emoji":"🐯","color":4,"connected":true},{"id":"6","name":"Jogador 6","emoji":"🐙","color":5,"connected":true},{"id":"7","name":"Jogador 7","emoji":"🐨","color":6,"connected":true},{"id":"8","name":"Jogador 8","emoji":"🐰","color":7,"connected":true},{"id":"9","name":"Jogador 9","emoji":"🐵","color":8,"connected":true},{"id":"10","name":"Jogador 10","emoji":"🐝","color":9,"connected":true},{"id":"11","name":"Jogador 11","emoji":"🐧","color":10,"connected":true},{"id":"12","name":"Jogador 12","emoji":"🦁","color":11,"connected":true}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { className: "grid w-full gap-8" }, [
      h(G.ReadyPeople, { key: 1, people: group.slice(0, 5), ready: [] }),
      h(G.ReadyPeople, {
        key: 2,
        people: group.slice(0, 5).map((one, i) => ({ ...one, connected: i !== 3 })),
        ready: ["1", "3"],
        done: { one: "j\xE1 votou", many: "j\xE1 votaram" }
      }),
      h(G.ReadyPeople, { key: 3, people: group, ready: ["1", "2", "4", "5", "7", "8", "11"] })
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## SearchField

Busca em uma cápsula de vidro de 44 px, no alto da tela. Ao tocar, encolhe e mostra um X, que limpa e fecha. O resultado aparece enquanto a pessoa digita.

```html
<!-- @dsCard group="Campos" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [value, onChange] = React.useState(""), [open, setOpen] = React.useState(!1);
        return h("div", { style: { width: 346 } }, h(G.SearchField, {
          label: "Buscar jogo",
          value,
          open,
          onChange,
          onOpen: () => setOpen(!0),
          onClose: () => {
            onChange("");
            setOpen(!1);
          }
        }));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## Slider

Um valor escolhido deslizando, com um botão do tamanho do dedo. Mostre dentro dele o que o valor significa, como a grossura do traço.

```html
<!-- @dsCard group="Campos" height=80 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [value, onChange] = React.useState(18);
        return h("div", { style: { width: 346 } }, h(G.Slider, { label: "Grossura", min: 6, max: 34, value, onChange }, h("span", {
          style: {
            width: value,
            height: value,
            borderRadius: "50%",
            background: "var(--ink-orange)"
          }
        })));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## SocialLoginButton

Entrar com a conta do Google, com as cores que o Google pede. O login é opcional e nunca impede alguém de jogar.

```html
<!-- @dsCard group="Ações" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346 } }, h(G.SocialLoginButton, { provider: "google" })))(React.createElement, window.GameNight, React));</script>
</html>
```

## StagePodium

O resultado de uma partida em uma tela ligada, na horizontal, ocupando a tela toda: o pódio e, ao lado, quem ficou fora. Ninguém fica em roxo, porque a TV não é de ninguém. No celular, use `Podium`.

```html
<!-- @dsCard group="Pessoas" height=340 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const played = [{"id":"Bia","place":1,"name":"Bia","emoji":"🦊","color":0,"points":90,"coin":"gold"},{"id":"Duda","place":1,"name":"Duda","emoji":"🦄","color":2,"points":90,"coin":"gold"},{"id":"Caio","place":2,"name":"Caio","emoji":"🐼","color":1,"points":60,"coin":"silver"},{"id":"Edu","place":3,"name":"Edu","emoji":"🐸","color":3,"points":35,"coin":"bronze"},{"id":"Fabi","place":4,"name":"Fabi","emoji":"🐙","color":4,"points":10,"coin":null}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { className: "palco", style: { width: 540, height: 300, display: "flex" } }, [
      h("style", { key: 1 }, ".palco>div{--unit:.42px;--type:.42px}"),
      h(G.StagePodium, { key: 2, title: "Bia e Duda venceram!", people: played })
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## StageRanking

A Classificação, o ranking da sala em uma tela ligada, na horizontal, ocupando a tela toda: a lista em duas colunas, onde cabe a sala cheia. Ninguém fica em roxo, porque a TV não é de ninguém. No celular, use `CoinRanking`.

```html
<!-- @dsCard group="Pessoas" height=340 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const ranked = [{"id":"Bia","place":1,"name":"Bia","emoji":"🦊","color":0,"coins":{"gold":3,"silver":1,"bronze":2}},{"id":"Caio","place":2,"name":"Caio","emoji":"🐼","color":1,"coins":{"gold":2,"silver":4,"bronze":1}},{"id":"Duda","place":3,"name":"Duda","emoji":"🦄","color":2,"coins":{"gold":1,"silver":6,"bronze":0}},{"id":"Edu","place":4,"name":"Edu","emoji":"🐸","color":3,"coins":{"gold":0,"silver":0,"bronze":0}}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { className: "palco", style: { width: 540, height: 300, display: "flex" } }, [
      h("style", { key: 1 }, ".palco>div{--unit:.42px;--type:.42px}"),
      h(G.StageRanking, {
        key: 2,
        title: "Classifica\xE7\xE3o",
        empty: {
          title: "Nenhuma partida jogada",
          detail: "A classifica\xE7\xE3o aparece depois da primeira partida."
        },
        subtitle: "Turma de sexta",
        people: ranked
      })
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## StageTitle

Onde a partida está, no canto de cima do suporte, na TV e no celular deitado. `subtitle` segue a regra do `MatchTop`: só uma parte da rodada. O espaço é o mesmo com ou sem ele. O relógio e o que mais houver em cima são de cada jogo.

```html
<!-- @dsCard group="Partida" height=110 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h(G.StageTitle, { title: "Rodada 1 de 2", subtitle: "Rabisco 3 de 4" }))(React.createElement, window.GameNight, React));</script>
</html>
```

## StatusBar

No lugar do botão principal da partida, quando só há algo a dizer: "Voto confirmado", "Aguardando os outros".

```html
<!-- @dsCard group="Partida" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346, display: "flex" } }, h(G.StatusBar, null, "Aguardando os outros")))(React.createElement, window.GameNight, React));</script>
</html>
```

## StillInput

O mesmo campo de `Input`, para quando o teclado não pode empurrar a tela: no iPhone, tocar nele não move a página. O campo precisa estar onde o teclado não chega, ou subir junto com ele.

```html
<!-- @dsCard group="Campos" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346 } }, h(G.StillInput, {
      "aria-label": "Nome da sala",
      placeholder: "Nome da sala",
      className: "h-12 rounded-full px-5 text-lg md:text-lg"
    })))(React.createElement, window.GameNight, React));</script>
</html>
```

## SwipeRow

Linha que se arrasta para a esquerda e mostra mais uma ação, como remover uma sala. Use só onde a ação é rara; a principal continua visível na linha.

- `pinned`: a linha fica parada e a ação entra por cima do fim dela, então o começo continua à vista. Para linhas em pílula sobre o fundo da página, como a de uma pessoa.

```html
<!-- @dsCard group="Ações" height=110 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { width: 346 } }, h(G.SwipeRow, {
      action: h(G.Button, { variant: "destructive", style: { height: 64 } }, "Remover"),
      children: h("div", { className: "bg-card", style: { borderRadius: 22, padding: "18px 20px" } }, "Arraste para a esquerda")
    })))(React.createElement, window.GameNight, React));</script>
</html>
```

## SwitchField

Algo que está ligado ou desligado, como jogar em equipes. `hint` diz, por exemplo, por que não dá para ligar agora.

```html
<!-- @dsCard group="Campos" height=100 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [checked, onChange] = React.useState(!0);
        return h("div", { style: { width: 346 } }, h(G.SwitchField, { label: "Jogar em equipes", checked, onChange }));
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## TabBar

Troca entre partes do mesmo conteúdo, como Resumo, Regras e Pontuação no Tutorial. Vai dentro de `Tabs`, com um `TabsContent` para cada aba. Cinza, porque só escolhe o que ler.

```html
<!-- @dsCard group="Campos" height=130 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => {
      const tabs = ["Resumo", "Regras", "Pontua\xE7\xE3o"];
      return h("div", { style: { width: 346 } }, [
        h(G.Tabs, { key: 1, defaultValue: "Resumo" }, [
          h(G.TabBar, { key: 0, label: "Tutorial", tabs }),
          ...tabs.map((tab) => h(G.TabsContent, { key: tab, value: tab, className: "px-1 pt-3" }, tab))
        ])
      ]);
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## TeamLabel

Uma equipe, pelo nome e pela cor, igual em qualquer jogo: Azul, Laranja, Rosa e Verde, sempre nessa ordem. `short` tira a palavra Equipe. O que vem depois do nome, como quantas pessoas, vai em `children`.

```html
<!-- @dsCard group="Pessoas" height=160 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "grid", gap: 10 } }, [0, 1, 2, 3].map((team) => h(G.TeamLabel, { key: team, team, short: team > 1 }))))(React.createElement, window.GameNight, React));</script>
</html>
```

## TeamPicker

Escolher a equipe de uma pessoa, no fim da linha dela: uma letra por equipe, na cor de `TeamLabel`.

```html
<!-- @dsCard group="Campos" height=90 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G, React) => {
      return h(() => {
        const [value, onChange] = React.useState(0);
        return h(G.TeamPicker, { label: "Equipe de Bia", count: 3, value, onChange });
      });
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## TvIcon

O papel da TV em um jogo: lisa quando só mostra a partida, quadriculada quando é o tabuleiro e o jogo não começa sem ela.

```html
<!-- @dsCard group="Identidade" height=70 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h("div", { style: { display: "flex", gap: 18 } }, [
      h(G.TvIcon, { key: 1 }),
      h(G.TvIcon, { key: 2, board: !0 })
    ]))(React.createElement, window.GameNight, React));</script>
</html>
```

## VoteRow

Uma linha de votação, em qualquer jogo: quem ou o quê, os votos empilhados e a conta, com até 12 votos. A linha preenche o espaço que recebe.

- `text` nunca é cortado: diminui ou quebra em duas linhas. `people` são os donos; sem ele, quem escreveu ainda é segredo.
- `votes`, na ordem de chegada. O primeiro fica à direita, por cima.
- `list` é da lista inteira: todos os textos e o maior número de votos. Com ele, os votos têm o mesmo tamanho em todas as linhas e só se apertam quando a palavra maior precisa.
- `mine` é a linha da pessoa deste celular. `stage` é o suporte.
- `won`, quando a votação acaba, destaca quem venceu: a linha cresce um pouco, uma vez, e fica com uma borda por fora, no tom que o jogo escolher (`success`, `destructive`, `muted` ou `foreground`). As outras recebem `lost` e apagam. No empate, todas as empatadas recebem `won`. Sem os dois, nada muda. A borda fica fora da linha: deixe 8 px livres em volta.
- `play`, em cada voto, dá nome a ele e ao número dele, para o jogo trazer um por um.

```html
<!-- @dsCard group="Partida" height=540 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];const group = [{"id":"1","name":"Jogador 1","emoji":"🦊","color":0,"connected":true},{"id":"2","name":"Jogador 2","emoji":"🐼","color":1,"connected":true},{"id":"3","name":"Jogador 3","emoji":"🦄","color":2,"connected":true},{"id":"4","name":"Jogador 4","emoji":"🐸","color":3,"connected":true},{"id":"5","name":"Jogador 5","emoji":"🐯","color":4,"connected":true},{"id":"6","name":"Jogador 6","emoji":"🐙","color":5,"connected":true},{"id":"7","name":"Jogador 7","emoji":"🐨","color":6,"connected":true},{"id":"8","name":"Jogador 8","emoji":"🐰","color":7,"connected":true},{"id":"9","name":"Jogador 9","emoji":"🐵","color":8,"connected":true},{"id":"10","name":"Jogador 10","emoji":"🐝","color":9,"connected":true},{"id":"11","name":"Jogador 11","emoji":"🐧","color":10,"connected":true},{"id":"12","name":"Jogador 12","emoji":"🦁","color":11,"connected":true}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => {
      const rows = [
        { text: "Miau", people: [group[4]], votes: group.slice(5, 8) },
        { text: "Mico-le\xE3o-dourado", people: [group[1]], votes: group.filter((_, i) => i !== 1) },
        { text: "Mula", people: [group[2], group[3]], votes: [], mine: !0 }
      ], over = [
        { text: "Sim", votes: group.slice(0, 1), lost: !0 },
        { text: "N\xE3o", votes: [], lost: !0 },
        { text: "Indiferente", votes: group.slice(1, 4), won: "muted" }
      ], all = (some, most) => h("div", { style: { display: "grid", width: "100%", maxWidth: 374, gridAutoRows: 64, gap: 8 } }, some.map((row) => h(G.VoteRow, {
        key: row.text,
        ...row,
        list: { texts: some.map(({ text }) => text), most }
      })));
      return h("div", { style: { display: "grid", width: "100%", gap: 24 } }, [
        all(rows, 11),
        all(over, 3)
      ]);
    })(React.createElement, window.GameNight, React));</script>
</html>
```

## Wordmark

O nome GameNight, em uma palavra só, com Night em roxo. Fica em cima à esquerda quando não há para onde voltar.

```html
<!-- @dsCard group="Identidade" height=70 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h(G.Wordmark))(React.createElement, window.GameNight, React));</script>
</html>
```

## Writing

Alguém está escrevendo agora, com o tempo correndo. Acompanha o tamanho do texto em volta. Na `MatchListStage`, já vem com `writing`.

```html
<!-- @dsCard group="Partida" height=60 -->
<!doctype html>
<html lang="pt-BR" class="dark">
<meta charset="utf-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap">
<style>body{min-height:0;margin:0;padding:20px;background:var(--background)}</style>
<div id="root"></div>
<script>const people = [{"emoji":"🦊","color":0,"name":"Bia","leader":true},{"emoji":"🐼","color":1,"name":"Caio"},{"emoji":"🦄","color":2,"name":"Duda"}];
ReactDOM.createRoot(document.getElementById("root")).render(((h, G) => h(G.Writing, null))(React.createElement, window.GameNight, React));</script>
</html>
```
