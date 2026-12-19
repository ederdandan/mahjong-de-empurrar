# Mahjong de Empurrar 🀄

Jogo de tabuleiro para celular e computador: complete as **36 peças** do seu
tabuleiro (9 colunas de 1 a 9, 4 peças de cada número do seu naipe) empurrando
a peça da mão na coluna destacada e expulsando a peça da ponta oposta.

- Se sair peça do seu naipe ou o **Dragão Branco**, você continua jogando.
- Se sair peça do oponente, a vez passa para ele.
- Quem completar as 36 peças primeiro vence. No limite de 500 empurrões,
  vence quem tiver mais peças no lugar.

## Modos

- **Contra o Bot** — fácil, normal ou difícil (o nível muda as decisões do bot).
- **Local** — duas pessoas no mesmo aparelho, frente a frente (o tabuleiro de
  cima fica virado para quem está do outro lado).
- **Online** — crie uma sala, compartilhe o código de 4 dígitos ou o link e jogue com um
  amigo em outro aparelho. Só o anfitrião inicia e pede revanche; se o
  oponente cair, o bot assume o lugar dele e ele reassume ao voltar com o código.

## Como jogar

Toque nas setas ↑ ↓ da coluna dourada, deslize o dedo na coluna ou use as
teclas **1–9** e as **setas** do teclado. Tem temas de mesa (inclusive
Pergaminho e Mármore), figurinhas, colinha de caracteres, sons e partida
salva para continuar depois.

## Técnica

PWA instalável e jogável offline (solo/local) depois da primeira visita.
Sem CDN: HTML, CSS e JavaScript próprios em um único `index.html`, com a
biblioteca [PeerJS](https://peerjs.com) embutida para o modo online.
Integrado ao Game Center (perfil único via ponte SSO, sem quebrar o acesso direto).

Versão atual: **v1.0.2** — jogue em https://ederdandan.github.io/mahjong-de-empurrar/
