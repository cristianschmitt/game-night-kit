# Telas do app, fora dos jogos

As telas estão juntas em `assets/mapa-do-app.txt`. Cada linha abaixo é o nome de uma e o título dela.
Para ler uma: `python3 scripts/telas_do_app.py PagSala`. Para gravar o mapa inteiro em uma pasta: `--para PASTA`.
Nada disto se desenha em um jogo novo: o app já tem.

## Telas

### 1 Jogos

- `PagJogos`: 1 Jogos
- `PagJogosBuscando`: 1 Jogos, buscando
- `PagJogosReagindo`: 1 Jogos, reagindo
- `PagPreSemSala`: 1.1 Um jogo, sem sala
- `PagEscolherSala`: 1.2 Escolher a sala: toque no botão roxo
- `PagEscolherSalaLista`: 1.2 Escolher a sala, com salas
- `PagEscolherSalaVazia`: 1.2 Escolher a sala, sem nenhuma
- `PagEscolherSalaNome`: 1.2 Criar uma sala, sem sair do jogo
- `PagEscolherSalaCodigo`: 1.2 Usar código, sem sair do jogo
- `PagEscolherSalaNova`: 1.2 Sala criada: já no Pré-jogo

### 2 Salas

- `PagSalas`: 2 Salas
- `PagSalasNaSala`: 2 Salas, com a sua marcada
- `PagSalasBuscando`: 2 Salas, buscando
- `PagSalasNenhuma`: 2 Salas, sem nenhuma
- `PagSalasLimite`: 2 Salas, no limite de 100
- `PagSalasMenu`: 2.1 O + aberto
- `PagSalasJanela`: 2.1 Criar uma sala
- `PagSalasCodigo`: 2.1 Entrar pelo código
- `PagEntrar`: 2.1 Entrar: quem ainda não tem nome
- `PagSalasTirar`: 2.2 Cartão arrastado
- `PagSalasTirarPergunta`: 2.2 Pergunta antes
- `PagVerSala`: 2.3 Toque no cartão ou em Entrar
- `PagVerSalaFora`: 2.3 Sala, antes de entrar
- `PagStatusFora`: 2.3 Com alguém ausente
- `PagVerSalaVazia`: 2.3 Sala vazia
- `PagVerSalaFechada`: 2.3 Sala fechada
- `PagApagado`: 2.3 Toque no botão roxo apagado
- `PagApagadoFechada`: 2.3 Fechada, depois do toque
- `PagApagadoCheia`: 2.3 Cheia, depois do toque

### 3 Sala

- `PagSala`: 3 Sala, líder
- `PagStatusSala`: 3 Sala, com ausente e offline
- `PagSalaJogador`: 3 Sala, jogador
- `PagSalaSair`: 3 Sair pergunta antes
- `CelTvEspera`: 3 Em espera: celular
- `CelTvEsperaZero`: 3.1 No suporte, ninguém jogou: celular
- `Sala`: 3 Em espera: tablet ou TV
- `SalaZero`: 3.1 No suporte, ninguém jogou: tablet ou TV
- `PagRanking`: 3.1 Classificação, você em 1º
- `PagRankingLista`: 3.1 Classificação, você em 5º
- `PagRankingEmpate`: 3.1 Classificação, com empates
- `PagRankingZero`: 3.1 Classificação, jogaram, mas ninguém pontuou
- `PagRankingVazia`: 3.1 Classificação, ninguém jogou
- `PagSalaMenu`: 3.2 Menu aberto
- `PagSalaFechada`: 3.2 Sala fechada
- `PagSalaFechadaMenu`: 3.2 Menu com a sala fechada
- `PagLiderar`: 3.3 Promover
- `PagLiderarSair`: 3.3 Sair, com alguém escolhido
- `PagLiderarPergunta`: 3.3 A pessoa não respondeu
- `PagSalaNovoLider`: 3.3 Quem acabou de virar líder
- `PagConectar`: 3.4 Conectar uma tela
- `PagConectarErro`: 3.4 Número não encontrado
- `PagConectada`: 3.4 Tela conectada
- `PagAvisoSemSala`: 3.4 Pela câmera, sem estar em uma sala
- `PagAvisoTvMuda`: 3.4 Pela câmera, a TV não respondeu
- `CelConectar`: 3.4 Conectar: celular
- `Conectar`: 3.4 Conectar: tablet ou TV
- `CelVire`: 3.4 Vire o celular
- `TvVire`: 3.4 Vire o tablet
- `PagSalaRemover`: 3.5 Pessoa arrastada
- `PagSalaRemoverPergunta`: 3.5 Pergunta antes
- `PagSalaSairSemLogin`: 3 Sair, sem login e com moedas

### 4 Pré-jogo

- `PagPreJogo`: 4 Pré-jogo, líder
- `PagPreEquipes`: 4 Pré-jogo, com equipes
- `PagApagadoPre`: 4 Falta gente
- `PagApagadoPronto`: 4 Alguém não deu pronto
- `PagApagadoLeva`: 4 Falta a TV
- `PagApagadoEquipe`: 4 Equipe vazia
- `PagPreJogador`: 4 Pré-jogo, jogador
- `PagPrePronto`: 4 Pré-jogo, jogador pronto
- `PagPreMenu`: 4.1 Menu aberto
- `PagTutorial`: 4.2 Tutorial, Resumo
- `PagTutorialRegras`: 4.2 Tutorial, Regras
- `PagTutorialPontos`: 4.2 Tutorial, Pontuação
- `PagAjustes`: 4.3 Ajustes
- `PagAjustesNivel`: 4.3 Ajustes, escolha de uma
- `PagAjustesVarias`: 4.3 Ajustes, escolha de várias
- `PagAjustesNumero`: 4.3 Ajustes, número ou tempo
- `PagAjustesMudado`: 4.3 Ajustes, com algo mudado
- `PagEquipesOff`: 4.4 Equipes, desligadas
- `PagEquipes`: 4.4 Equipes, aleatório
- `PagEquipesManual`: 4.4 Equipes, manual
- `PagVoltarJogos`: 4.5 Em Jogos
- `PagVoltarSalas`: 4.5 Em Salas
- `PagVoltarSala`: 4.5 Na Sala
- `PagVoltarPerfil`: 4.5 No Perfil

### 5 Partida

- `PagPartida`: 5 Partida, líder
- `PagPartidaSemTopo`: 5 Partida, sem o quadro do topo
- `PagPartidaMenu`: 5 Menu do líder
- `PagPartidaMenuParado`: 5 Menu do líder, com o jogo pausado
- `PagPartidaEncerrar`: 5 Encerrar pergunta antes
- `PagPartidaJogador`: 5 Partida, jogador
- `CelTvPartida`: 5 Partida: celular
- `Partida`: 5 Partida: tablet ou TV
- `PagPausaLider`: 5.1 Pausado, líder
- `PagPausaMenu`: 5.1 Menu do líder
- `PagPausaEncerrar`: 5.1 Encerrar pergunta antes
- `PagPausa`: 5.1 Pausado, jogador
- `PagPausaSair`: 5.1 Sair pergunta antes
- `CelTvPausa`: 5.1 Pausado: celular
- `TvPausa`: 5.1 Pausado: tablet ou TV
- `PagReconectandoMenu`: 5.2 Menu do líder
- `PagReconectando`: 5.2 Reconectando, jogador
- `PagReconectandoVarios`: 5.2 Duas pessoas caíram
- `PagReconectandoMuitos`: 5.2 Quatro ou mais caíram
- `CelTvReconectando`: 5.2 Reconectando: celular
- `TvReconectando`: 5.2 Reconectando: tablet ou TV
- `PagPontuacao`: 5.3 Pontuação da rodada
- `PagPontuacaoDoze`: 5.3 Pontuação da rodada, com 12
- `CelTvPontuacao`: 5.3 Pontuação da rodada: celular
- `TvPontuacao`: 5.3 Pontuação da rodada: tablet ou TV
- `PagEspera`: 5 Espera: entra na próxima rodada
- `PagEsperaPartida`: 5 Espera: era a última rodada
- `PagEsperaCheia`: 5 Espera: partida cheia

### 6 Resultado

- `PagResultado`: 6 Resultado, líder
- `PagResultadoEmpate`: 6 Vários vencedores
- `PagResultadoMuitos`: 6 Três ou mais em 1º
- `PagResultadoNinguem`: 6 Ninguém venceu
- `PagResultadoJogador`: 6 Resultado, jogador
- `CelTvResultado`: 6 Resultado: celular
- `CelTvResultadoVarios`: 6 Vários vencedores: celular
- `Resultado`: 6 Resultado: tablet ou TV
- `ResultadoVarios`: 6 Vários vencedores: tablet ou TV

### 7 Perfil

- `PagPerfil`: 7 Perfil, com conta
- `PagPerfilSemConta`: 7 Perfil, sem login
- `PagPerfilFim`: 7 Perfil, com conta, no fim da página
- `PagEditar`: 7.1 Editar perfil
- `PagEditarFim`: 7.1 Editar perfil, no fim da página
- `PagEditarPergunta`: 7.1 Voltar sem salvar pergunta antes
- `PagHistorico`: 7.2 Histórico
- `PagTodosJogos`: 7.3 Todos os jogos

### 8 Avisos

- `PagAvisoEntrando`: 8.1 Entrando
- `PagAviso`: 8.1 Sala não encontrada
- `PagAvisoCheia`: 8.1 Sala cheia
- `PagAvisoFechada`: 8.1 Sala fechada
- `PagAvisoRemovido`: 8.1 Quem foi removido
- `PagAvisoLista`: 8.1 Lista cheia
- `PagAvisoOutro`: 8.1 Aberta em outro aparelho ou aba
- `PagAvisoSemPagina`: 8.1 Página não encontrada
- `PagAvisoErro`: 8.1 A página não carregou
- `CelTvAviso`: 8.1 Sala não encontrada: celular
- `TvAviso`: 8.1 Sala não encontrada: tablet ou TV
- `QuadroPerguntas`: 8.2 Todas as perguntas
- `PagSalaFaixa`: 8.2 Esperando o líder voltar

### Outros quadros

- `PagPrototipo`: Protótipo: toque e navegue
- `IdiomaMapa`: Idioma do mapa inteiro

## Componentes

### 1 Botões e barras

- `NavIcone`: Ícone
- `NavBotao`: Botão redondo
- `NavBotaoTexto`: Botão com texto
- `NavApagado`: Botão roxo apagado, com o motivo
- `NavAbas`: Abas
- `NavBusca`: Busca
- `NavReacoes`: Reações
- `NavBotoes`: Os botões em cada situação
- `NavBotaoJogo`: Voltar ao jogo

### 2 Por cima da tela

- `NavMenu`: Menu do alto
- `PecaMenuPartida`: Menu do líder na partida
- `PecaPergunta`: Pergunta
- `NavJanela`: Janela com um campo
- `NavFaixa`: Faixa
- `QuadroFaixas`: As cinco faixas
- `PecaPausa`: Pausado e reconectando

### 3 Camadas

- `NavAlto`: Alto
- `NavBaixo`: Baixo
- `NavConteudo`: Conteúdo

### 4 Molduras

- `NavMolduraPrincipal`: Moldura principal
- `NavGuiaPrincipal`: Como é a moldura principal
- `NavMolduraDetalhe`: Moldura de detalhe
- `NavGuiaDetalhe`: Como é a moldura de detalhe
- `NavMolduraAcoes`: Moldura de passo
- `NavGuiaAcoes`: Como é a moldura de passo
- `NavMolduraJogo`: Moldura do jogo
- `NavGuiaJogo`: Como é a moldura do jogo
- `NavMolduraSuporte`: Moldura do suporte: celular
- `NavMolduraSuporteTv`: Moldura do suporte: tablet ou TV
- `NavGuiaSuporte`: Como é a moldura do suporte

### 5 Telas vazias: a navegação de cada tela, sem conteúdo

- `NavJogos`: Jogos
- `NavJogosBuscando`: Jogos, buscando
- `NavJogosReagindo`: Jogos, reagindo
- `NavPreSemSala`: Um jogo, sem sala
- `NavSalas`: Salas
- `NavSalasMenu`: Salas, com o + aberto
- `NavSalasLimite`: Salas, no limite de 100
- `NavSala`: Sala, líder
- `NavSalaJogador`: Sala, jogador
- `NavPreJogo`: Pré-jogo, líder
- `NavPreMenu`: Pré-jogo, menu aberto
- `NavPreJogador`: Pré-jogo, jogador
- `NavPrePronto`: Pré-jogo, jogador pronto
- `NavPreTutorial`: Tutorial
- `NavPreAjustes`: Ajustes
- `NavPreEquipes`: Equipes
- `NavPartida`: Partida, líder
- `NavPartidaJogador`: Partida, jogador
- `NavPartidaSemTopo`: Partida, sem o quadro do topo
- `NavPerfil`: Perfil
- `NavEditar`: Editar perfil
- `NavEditarPergunta`: Editar perfil, ao voltar sem salvar
- `NavHistorico`: Histórico

### 6 Pessoas e salas

- `PecaPessoa`: Pessoa em uma lista
- `PessoaRetrato`: Pessoa em destaque
- `QuadroStatus`: Os três status
- `PecaSala`: Cartão de uma sala
- `PecaSalaAlto`: QR code, nome e código
- `PecaQr`: QR code
- `PecaBandeira`: Bandeira
- `PecaToggleIdioma`: Toggle do idioma
- `QuadroBandeiras`: O idioma: círculo com a bandeira

### 7 Moedas, Classificação e pódio

- `PecaMoeda`: Moeda
- `PecaMoedas`: As moedas de alguém
- `QuadroMoedas`: As três moedas
- `PecaRanking`: Classificação da sala
- `PecaPodio`: Pódio do Resultado
- `PecaPartida`: Linha de uma partida
- `PecaResultadoTv`: Resultado no suporte

### 8 O jogo antes da partida

- `PagNomeJogo`: Miniatura e nome do jogo
- `PagTutorialTexto`: As três abas do tutorial
- `TutorialJogos`: O tutorial em qualquer jogo

### 9 Dentro da partida, para os jogos usarem

- `PecaProntos`: Quem está pronto
- `QuadroProntos`: Os estados, no celular
- `ProntosCelular`: No celular
- `ProntosDeitado`: No celular deitado
- `ProntosDeitadoDoze`: No celular deitado, com 12
- `ProntosTv`: Na TV
- `ProntosTvDoze`: Na TV, com 12

### 10 Peças que os jogos repetem

- `PecaTopo`: Topo da partida
- `PecaPedido`: Título com instrução
- `PecaPlacar`: Linha do placar
- `PecaTituloSuporte`: Rodada, na tela de suporte
- `PecaAvatar`: Avatar
- `PecaTeclado`: Teclado do telefone
- `PecaMenu`: Menu do líder, com os caminhos do mapa
- `PecaConfirmar`: Pergunta, com os caminhos do mapa
- `PecaTutorial`: Tutorial: moldura das três abas
- `PecaPasso`: Tutorial: um passo das regras
- `PecaPontos`: Tutorial: um grupo da pontuação
- `PecaCapaTexto`: Texto da capa
- `PecaAjustes`: Ajustes do jogo
- `PecaLogo`: Logo do jogo
- `PecaDoApp`: Lugar do app
- `PecaMolduraJogo`: Moldura do app, nas telas de um jogo
- `PecaLinhaVotos`: Linha de voto
- `QuadroLinhaVotos`: Linha de voto: do comum ao caso cheio
- `PecaPopupJogo`: Popup de uma opção do jogo
- `PecaRankingMuda`: Ranking que se atualiza
- `RankingMudaCelular`: No celular
- `RankingMudaPrimeira`: Na primeira rodada
- `RankingMudaDoze`: Com 12 pessoas
- `RankingMudaDeitado`: No celular deitado
- `RankingMudaDeitadoDoze`: No celular deitado, com 12
- `RankingMudaTv`: Na TV
- `RankingMudaTvDoze`: Na TV, com 12
- `PecaEscolha`: Linha da lista
- `PecaLista`: Lista de até 12
- `QuadroEscolha`: Linha da lista: os estados
- `PecaTelaLista`: Tela com lista
- `TelaListaCinco`: Escolher uma, com 5
- `TelaListaDoze`: Escolher uma, com 12
- `TelaListaVotou`: Depois de confirmar, com 12
- `TelaListaConversa`: Só ler, com 12
- `TelaListaRespostas`: Marcar várias, com 12
- `TelaListaDuasLinhas`: Título em duas linhas
- `TelaListaPequena`: Telefone pequeno, com 12
- `QuadroTiposLista`: Os tipos de lista e o que cabe na linha
- `TelaListaOrdenar`: Ordenar, com 10
- `TelaListaOrdenarDoze`: Ordenar, com 12, no meio de um arraste
- `TelaListaEscrever`: Escrever, com o teclado aberto
- `TelaListaDicas`: Só ler: 12 pessoas, 5 dicas cada
- `TelaListaVotos`: Só ler: 12 pessoas e os votos
- `TelaListaAndamento`: Só ler: 12 pessoas, 12 pontinhos cada
- `TelaListaDicasVotos`: Só ler: 12 pessoas, 5 dicas cada e 12 votos
- `TelaListaDozeVotos`: Só ler: 5 dicas cada e os 12 votos em uma pessoa
- `QuadroMontaLinha`: Monte a linha: teste qualquer combinação
- `PecaListaSuporte`: Lista de até 12, no suporte
- `ListaSuporteTv`: Na TV
- `ListaSuporteTvDoze`: Na TV, com 12
- `ListaSuporteDeitado`: No celular deitado
- `ListaSuporteDeitadoDoze`: No celular deitado, com 12
- `TelaListaCertas`: Só ler: certas e erradas
- `PecaCartao`: Cartão do topo
- `QuadroDestaque`: Destaque de quem venceu: celular e suporte
- `PecaPaginas`: Páginas
- `PecaAcerto`: Foto com certo ou errado
- `QuadroAcerto`: Foto com certo ou errado: as opções
- `QuadroResposta`: Só ler: a resposta de cada linha

### Outros quadros

- `IdiomaMapaPecas`: Idioma do mapa inteiro
