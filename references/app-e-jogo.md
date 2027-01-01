# O que é do app e o que é do jogo

Game Night é um app de jogos para grupos no mesmo lugar: cada pessoa joga no próprio celular, e uma TV, tablet ou celular deitado pode
servir de suporte. Fora da partida, tudo é igual em todos os jogos. O jogo novo só desenha o que é dele.

## Já existe no app: não desenhe

Jogos (a tela inicial, com as capas), salas, entrar com código, QR code, Pré-jogo (quem está pronto), equipes, conectar uma TV, TV em espera, contagem de moedas,
**a pontuação no fim de cada rodada**, Resultado com pódio, Ranking, Perfil, reações, falta de internet, **pausa** e **reconexão**. Pausa e reconexão cobrem qualquer jogo por
cima, com tudo parado: não entram no mapa nem no tutorial. O que a proposta diz é como a partida volta, mais abaixo. As telas estão em `assets/mapa-do-app.txt`, com a lista em
`telas-do-app.md`; consulte para saber de onde a pessoa vem e para onde vai.

## Os três perfis

- **Jogador:** celular em pé, 390 × 844.
- **Líder:** também joga, e vê as mesmas telas. Só o canto muda, de Sair para a coroa, e ele é do app: cada tela é desenhada uma vez.
  O líder abre os Ajustes antes. Na partida, a coroa pausa, encerra e faz o que for próprio do jogo, como pular a vez. O mapa
  mostra esse menu aberto, na seção Menu do líder. Cada opção do jogo abre um popup de
  confirmação, abre outra tela ou vale na hora, como o jogo quiser. Popup e tela de opção do jogo entram no mapa; o popup de
  Encerrar, que é do app, não.
- **Suporte:** só mostra, ninguém toca nele para jogar. Sempre deitado: celular 844 × 390, com 48 px livres de cada lado, e tablet ou
  TV 1280 × 800. Nunca mostra um segredo, nem por pista: uma lista de "quem falta" pode entregar quem tem o papel secreto.

As opções do jogo no menu usam os nomes que o app já tem: **Recomeçar rodada** (`RefreshCw`) e **Pular a vez** (`SkipForward`). Só dê outro
nome se a ação for mesmo outra, e nunca desenhe um menu próprio: o montador faz o do app.

A liderança pode mudar no meio da partida, e alguém pode sair ou chegar. As regras dizem o que acontece com a vez, o papel e a
resposta de quem saiu.

## Quando a partida volta de uma pausa

O líder pausa, ou alguém cai, em qualquer segundo. O app para o tempo e depois continua de onde estava, o que serve para a maioria dos
jogos. Pense no que a pausa estraga no seu: uma contagem que as pessoas fazem de cabeça, um tempo escondido, algo que só aparece por
um instante, uma resposta que dá para combinar enquanto está tudo parado. A proposta responde, em `partida`, com um item "Se a partida
pausar": continua, ou o que recomeça. Se algo precisa recomeçar, como uma
contagem 3, 2, 1, o jogo pode refazer ao continuar: diga o quê. Se houver mais de uma saída boa, desenhe com a que você recomenda e ponha em `decisoes`.

## O fim da rodada

São duas telas, nesta ordem, em todo jogo com rodadas e pontos:

1. **O resultado**, do jogo: a palavra, quem era, quem acertou. Uma tela só, igual para todos e **sem pontos**. Para mostrar quem acertou, use
   `GameNight.AnswerAvatar`, a foto que termina com o check verde ou o X vermelho.
2. **A pontuação da rodada**, do app: só o ranking. Todos aparecem com os pontos de antes, o que cada um ganhou entra no total, e só então
   cada um vai para o lugar novo. Conte de 6 a 13 s por rodada na duração da partida: com mais gente mudando de lugar, demora mais.

Nas duas, **só 3 s com tudo parado**, depois do último movimento, e sem relógio: mais do que isso parece que o jogo congelou. Quem precisa de
mais tempo para ler ganha enquanto as coisas se mexem. No resultado, o que entra um a um cabe em 8 s, mesmo com 12 pessoas; o ritmo, mais
rápido ou com suspense, é do jogo.

O jogo não desenha a segunda. Entrega o cabeçalho, com a rodada, os pontos e, se quiser, um ícone depois de um nome, como uma máscara em
quem era o impostor. No mapa ela aparece como as outras telas, e o montador a faz a partir de `pontos_rodada`: o ranking e o botão do
canto ficam em tracejado roxo. Pontos ganhos não aparecem em nenhuma outra tela.

## O conteúdo vem do acervo

Palavras, tópicos, temas e pares são de todos os jogos do Game Night e ficam em um acervo só. **Nenhum jogo tem lista própria.** A proposta diz o
que o jogo precisa, no quadro O conteúdo:

| Tipo    | O que é                                                               | Usos que já existem | Letras  |
| ------- | --------------------------------------------------------------------- | ------------------- | ------- |
| Palavra | "Girafa", "Pão de queijo". Pessoas e filmes também                    | desenhar, falar     | 40      |
| Tópico  | Algo para listar e pôr em ordem, como "Coisas que irritam no futebol" | ordenar             | 40      |
| Tema    | Algo para completar, como "Fruta"                                     | preencher           | 40      |
| Par     | Dois extremos da mesma régua, "Cabe no bolso ↔ Não passa na porta"    | posicionar          | 22 + 22 |

- **Uso:** para que o jogo quer aquilo. Se nenhum serve, proponha um novo, descrito em uma frase.
- **Dificuldade:** diga se o jogo usa. Tópico e par não têm. São três, Fácil, Média e Difícil, e cada uso tem a sua: "sal" é fácil de falar e difícil de desenhar.
- **Categorias:** Comida, Objeto, Lugar, Profissão, Esporte, Natureza, Entretenimento e Pessoa. Par não tem categoria. Uma nova é só sugestão:
  ponha nas decisões da proposta, para a pessoa responder. Poucas e largas funcionam melhor. Para palavras, ela precisa de 40 ou mais em cada uso e dificuldade,
  na prática umas 120, que podem ser palavras que já existem com uma categoria a mais. Só para tópicos, não há mínimo.
- **Pessoa** é quem tem nome próprio, de verdade ou inventado: famosos, figuras da história e personagens. Gente de verdade fica só nela;
  personagem fica também em Entretenimento. Profissão, filme e grupo não são Pessoa.
- **Complementos:** só dois. A dica, de até 40 letras, não diz a palavra. A outra grafia é outro jeito certo de escrever. Um tipo novo também
  é sugestão.
- **Quanto uma partida gasta:** quantos itens, com pouca e com muita gente. O que saiu descansa 24 h naquela sala, em todos os jogos, e se
  faltar volta primeiro o que saiu há mais de 12 h. Então conte também uma noite com várias partidas.
- **O que conta como acerto de um item:** quantos tentaram e quantos conseguiram, sem o nome de ninguém. Em um jogo de desenho, quem tentava
  adivinhar e quem acertou. É o que mostra depois se a dificuldade está certa.
- **O que fica de fora:** se o jogo dá opções, diga quantas e o que conta como recusa. O app guarda, além do acerto, o que foi oferecido e
  recusado, o que ninguém escolheu e o que o líder pulou. Um relatório mensal usa isso para sugerir revisões, e nunca muda nada sozinho.

**Perguntas ainda não têm lugar no acervo.** Se o jogo é de perguntas, faça a proposta e registre isso como pendência.

### Um bom tópico

Qualquer pessoa, criança ou avó, completa com dez itens curtos em 3 minutos. A ordem é gosto dela, que os amigos podem adivinhar.

- **Funcionam:** os pessoais, como "Profissões que eu nunca teria", e os absurdos, como "Coisas para ter em um apocalipse zumbi".
- **Não servem:** fato com resposta certa, como "Animais mais rápidos"; o que dá as mesmas respostas de outro tópico; o que não chega a dez.
- É só o assunto: sem instrução e sem dizer a ordem.

### Um bom par

São opostos de verdade, na mesma régua, com muita coisa no meio. A posição de cada coisa é opinião, e os amigos discutem onde ela fica.

- **Funcionam:** situações do dia a dia e termos que todo mundo conhece, que servem para muitas dicas diferentes.
- **Não servem:** sim ou não, como "Está vivo ↔ Está morto"; o que se mede ou se confere, como ano e preço; duas réguas diferentes.

As telas precisam caber o texto mais comprido do tipo, também no celular deitado e com a sala cheia.

### Exemplos novos

Vão em `conteudo.txt`, um por linha. De 10 a 30 bastam:

```
[palavra]
Girafa | Natureza | desenhar: Fácil; falar: Fácil | pescoço comprido
Sal | Comida | desenhar: Difícil; falar: Fácil
[tópico]
Coisas que irritam no futebol | Esporte
Coisas que irritam no trânsito
[tema]
Fruta | Comida
```

- Palavra: `texto | categorias | uso: dificuldade | dica (opcional)`. Tópico e tema: `texto | categorias (opcional)`.
  Tópico sem categoria só sai no Aleatório.
- Várias categorias se separam com vírgula, e vários usos, com ponto e vírgula. Sem dificuldade, só o uso.
- Par ainda não tem seção em `conteudo.txt`: escreva cada exemplo em uma linha que começa com `#`, como `# par: Cabe no bolso ↔ Não passa na porta`.
- Se o conferidor da skill recusar o tipo "par" ou avisar que Pessoa é sugestão, ele é de antes dos dois. Não troque o tipo nem a
  categoria: deixe como está e conte à pessoa.
- Outra grafia não tem lugar na linha: anote logo abaixo, em uma linha que começa com `#`, e avise a pessoa.
- Repetida não entra. Parecida, que só muda no acento, volta para a pessoa decidir.
- Tudo entra como **rascunho** e só vai para as partidas depois que uma pessoa revisa. Não diga quantos itens o acervo já tem: você não sabe.

## Equipes

São do app. O líder monta as equipes no menu da coroa, no Pré-jogo, antes de começar. O jogo só diz se aceita, quantas equipes e quantas
pessoas em cada uma.

- Equipes desiguais **não** impedem de começar: quem decide é o líder. Só uma equipe sem ninguém impede. A regra e os pontos precisam
  funcionar com 3 contra 2, então simule assim também.
- Não crie "Equipes", "Jogar em equipes" ou parecido nos Ajustes: seria a mesma escolha em dois lugares.
- Quem entra no meio vai para a menor equipe.

## Os dois idiomas

O app está ficando pronto para português e inglês, e **todo jogo novo nasce nos dois**.

- **Segue o celular de cada pessoa:** o nome, a capa, o tutorial, os Ajustes e as telas da partida. Na mesma sala pode haver celulares nos dois
  idiomas, então nenhuma regra depende de todos lerem a mesma frase.
- **Segue a sala:** o conteúdo. Cada sala tem um idioma, escolhido ao criar, e recebe palavras, tópicos, temas e pares só dele. O inglês é uma
  lista própria, não uma tradução: o que uma criança brasileira conhece, uma americana pode não conhecer. A proposta não a escreve.
- **O jogo depende da língua?** Letras, rimas, sílabas, artigos, ordem alfabética: diga na proposta o que muda em inglês. Se só funciona em um
  idioma, isso é uma decisão da pessoa.
- **O nome em inglês** é outro nome, não uma tradução: curto, até cerca de 12 letras, e sem um jogo conhecido com ele. Vai nas decisões da proposta, com uma ou
  duas opções, porque quem decide é a pessoa. Pode ser o mesmo nos dois.
- **As figuras não têm palavras.** O inglês costuma ter outro tamanho: deixe folga nos botões e nos títulos.
- **Escreva o inglês como quem fala, não palavra por palavra.** O app já diz: líder é "host", partida é "match", rodada é "round", equipe é "team".

O mapa abre em português, e um botão no alto troca todas as telas. **Os exemplos das telas também mudam:** a palavra, o tópico, a pergunta e o que
alguém escreveu têm o inglês em `ingles.json`, mesmo que `formato.md` diga que ficam em português. É só um exemplo do que um americano veria, não a lista do
jogo. Ficam em português os nomes de gente, as notas, a proposta e `conteudo.txt`.

## O tracejado roxo

A navegação é do app e fica por cima das telas. O jogo não a desenha, só marca o lugar com um tracejado roxo: o canto da partida, o
voltar, o desfazer e a barra de baixo no tutorial e nos Ajustes, Pausar e Encerrar na coroa, a janela e os botões do popup de uma opção do jogo, e a Pausa, o Resultado e a Em espera no
quadro geral. As peças prontas já fazem isso. No mapa do app, o tracejado cinza é o contrário: o que o jogo entrega. As telas de suporte são desenhadas inteiras, com o Sair, porque
lá o jogo arruma a tela toda em volta dele.

Dentro do tracejado, a cor do texto diz de quem ele é. Roxo claro é do app: Cancelar, Pausar jogo, Encerrar jogo. Branco ou claro é do
jogo, mesmo num botão tracejado, como o nome da ação no popup. Não ponha outra marca em volta da palavra: a cor basta.

## O que o jogo entrega

| Parte       | O que é                                                                                                         |
| ----------- | --------------------------------------------------------------------------------------------------------------- |
| Nome        | Até cerca de 12 letras, que caiba na capa. Confira se já existe um jogo conhecido com ele.                      |
| Inglês      | O nome e tudo o que as pessoas leem no jogo, também em inglês. Veja Os dois idiomas.                            |
| Capa e logo | Um desenho simples em SVG, traço grosso, cor de fundo viva, com um efeito de entrada que conta a ideia do jogo. |
| Pessoas     | Mínimo e máximo, `5-8`. Uma sala tem até 12.                                                                    |
| Tempo       | De uma partida com o padrão dos ajustes, `10-20 min`. Some as fases: não chute.                                 |
| Tutorial    | Resumo, Regras e Pontuação: o mesmo jogo, do mais curto ao mais completo.                                       |
| Ajustes     | Só o que muda a partida de verdade: escolhas, números com mínimo e máximo, e tempos.                            |
| Partida     | As telas do jogador, do começo ao fim de uma rodada, e a tela de suporte de cada fase.                          |
| Pontos      | O que cada um ganhou na rodada e o total. A página é do app.                                                    |
| Conteúdo    | O que pede ao acervo e o que conta como acerto, ou nada, se não usa.                                            |
| Líder       | Zero a duas ações próprias: com popup, com outra tela ou na hora.                                               |
| TV          | Opcional, que é o comum, ou obrigatória, quando ela é o tabuleiro.                                              |

Limites do tutorial, para caber e para alguém ler: Resumo com uma figura, a ideia em até 2 linhas e 1 ou 2 cartões. Regras com 2 a 6
passos, até 4 detalhes em cada, e até 2 opcionais no fim. Pontuação com uma frase, 1 a 3 grupos de até 6 linhas (ou tabela de até 4
colunas), um exemplo de até 5 linhas e até 4 casos especiais.

Palavras, tópicos, temas, pares e perguntas: veja "O conteúdo vem do acervo", acima.

## O que costuma dar certo na partida

- Ninguém parado. Se só um age por vez, conte quantos segundos os outros esperam, com a sala cheia, e dê algo para eles fazerem.
- Toda fase tem um fim: alguém termina, ou o tempo acaba. Diga o que vale quando o tempo acaba.
- A tela muda pouco. O que continua valendo fica no mesmo lugar de uma fase para a outra.
- O alto da partida é um só, `PecaTopo`: a rodada, o tempo e, se ajudar, uma letra antes do título. A linha de baixo só diz uma parte da
  rodada, como "Resposta 3 de 5", nunca um estado, como "Fim da rodada".
- Se há segredo, o celular não pode entregar quem tem o papel: mesma forma, mesmo brilho, mesmo tempo olhando para ele.
- Conte com alguém vendo a tela de longe e alguém distraído: a pergunta da vez sempre à vista.
