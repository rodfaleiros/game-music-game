# 🎮 GAME MUSIC GAME 🎮

Jogo de adivinhação de músicas de videogame para 1 a 4 jogadores.
Ouça um trecho de 10 segundos (até 3 vezes) e responda: nome da música, jogo, console e ano de lançamento.

**Jogar:** https://rodfaleiros.github.io/game-music-game/

## Como funciona
- No começo, escolha a quantidade de rodadas por jogador (1 a 9, padrão 3), a de jogadores (1 a 4, padrão 2), o período de lançamento das músicas e o modo: **EASY** ou **HARD**.
- Se a música não carregar, o botão **I AM ERROR!** troca por outra, na vez do mesmo jogador.
- **HARD** (digitar): nome 10, jogo 7, console 3, ano 8, compositor 10 (máx. 38 por rodada).
  Erros de digitação, maiúsculas, acentos, numerais romanos e "&/and" são tolerados.
- **EASY** (escolher nas listas, com autocompletar): console → jogo → música → ano → compositor.
  Cada acerto vale 5; jogo errado mas da mesma franquia vale 2; ano até 8 (máx. 28 por rodada).
  Antes de começar, os jogadores escolhem quais categorias responder; só elas aparecem e valem pontos.
- Ano: vale o lançamento nos EUA; outra região só quando não há data dos EUA.
- Compositor: se o jogo tem vários, acertar qualquer um vale. Sobrenome + nome vale igual. No banco, `;` separa pessoas e `=` separa nomes da mesma pessoa (`Bobby Prince = Robert Prince`).
- No celular (Android), a tela de bloqueio mostra "Música misteriosa" em vez do título do vídeo.

## Banco de músicas
As músicas ficam em `musicas.json`. Para atualizar: edite no modo admin do jogo,
exporte o `musicas.json` e substitua o arquivo neste repositório.
