# NaufraGoo — Loja da Ilha

Loja do jogo **NaufraGoo** para o ESP32 CYD (Cheap Yellow Display), feita pelo
Rodrigo Ribeiro (Dingo Blog) junto com o dingoo.

O NaufraGoo é um jogo de sobrevivência inspirado no antigo protetor de tela do
náufrago na ilha deserta: um caveirinha de capuz roxo vive na ilha, pesca, pega
coco, faz fogueira e se vira nos dias bons e nos dias maus — sem o jogador
controlar a sorte. Ele não morre, porque já é caveirinha: no máximo fica fraco
e emburrado esperando o próximo dia bom. O dia e a noite seguem a hora real, e
a ideia é a ilha acompanhar o clima real da sua cidade: se chover aí, chove na
ilha também.

Aqui na loja o náufrago gasta **GooCoin**, a moeda do jogo: **1 GooCoin a cada
5 dias reais sobrevividos** na ilha, lá no ESP32 CYD. **Sem dinheiro de verdade
por agora** — nada de Pix, cartão ou pagamento: só GooCoin ganho jogando.

> ⚠️ **Projeto em fase de testes.** Pode mudar, quebrar e ser refeito.
> Use por sua conta e risco.

## Como a loja se liga ao jogo

1. Você joga no CYD e ganha GooCoin sobrevivendo na ilha (1 a cada 5 dias reais).
2. Aqui na página você escolhe o item e a compra gera um **código de resgate**
   no formato `NG-<ITEM>-<4 caracteres>` (exemplo: `NG-MAC-7K2P`).
3. O próximo passo do projeto é digitar esse código no jogo, no CYD, para o
   item aparecer na ilha. **Essa ligação ainda não existe** — por enquanto a
   compra na página é **simulada no seu navegador**: o saldo mostrado é só um
   exemplo, não tem login, não tem pagamento e nenhum dado seu é coletado.
4. Enquanto isso, a **lojinha dentro do próprio jogo** já funciona com o
   GooCoin de verdade do aparelho.

A página local do jogo (servida pelo próprio CYD, com cara de ilha, para
configurar nome do náufrago, cor do capuz, acessórios e clima) vai ter o link
para esta loja.

## Itens e preços

Preços iguais aos da lojinha dentro do jogo. Catálogo completo em
[`itens.json`](itens.json).

| Item | Preço | O que faz |
| --- | ---: | --- |
| Rede de pesca melhor | 2 GooCoin | Pesca mais peixe, passa menos fome |
| Machado | 2 GooCoin | Corta lenha de verdade, sem catar graveto um por um |
| Barraca | 3 GooCoin | Teto de verdade para dormir seco na chuva |
| Fogueira maior | 3 GooCoin | Fogo alto a noite toda, espanta o frio |
| Chapéu de palha | 1 GooCoin | Visual: estilo praiano por cima do capuz |
| Óculos de sol | 1 GooCoin | Visual: pose de quem desistiu do resgate |
| Bandana de pirata | 1 GooCoin | Visual: todo náufrago uma hora vira pirata |

Em breve (propostos, ainda não estão no jogo): rede de descanso (4 GooCoin),
lanterna de coco (3 GooCoin) e amigo caranguejo (2 GooCoin).

## O que funciona / em andamento / ainda não existe

### ✅ Já funciona (testado na placa em 21/12/2026)

- Jogo gravado e rodando estável no ESP32 CYD, sem PSRAM.
- Intro ao ligar: barquinho navegando, bate na pedra, cai na água, acorda
  deitado na praia, título NAUFRAGOO e a barra superior e os ícones sobem.
- HUD com fome, sede, energia, dias sobrevividos e saldo de GooCoin.
- Ícones de toque: pescar, coco, fogueira, loja e configuração.
- Fala do náufrago em cima, logo abaixo da barra superior, para ler melhor.
- Som nos toques e nas ações pela caixinha do CYD.
- Lojinha dentro do jogo: compras testadas com GooCoin de teste.
- Página local servida pelo CYD (rede própria do aparelho) para configurar
  nome, capuz e acessórios — a escolha fica guardada.
- Esta loja no GitHub, com vitrine, preços e compra simulada gerando código
  de resgate.

### 🔧 Em andamento

- Salvar o Wi-Fi de casa pela página local e conferir hora certa e clima real
  chegando na ilha.
- Publicar esta loja no GitHub Pages e colocar o link dela na página local
  do jogo.
- Mais cenas da ilha: o mapa tem 63 cenas planejadas, 20 já na primeira
  versão do jogo.
- Conferir a virada de dia e o GooCoin a cada 5 dias com o jogo ligado por
  vários dias seguidos.

### 🚧 Ainda não existe

- Resgate de verdade: digitar o código da loja no CYD e o item aparecer.
- Itens "em breve" da tabela acima dentro do jogo.
- Dinheiro de verdade (Pix ou qualquer pagamento) — é só ideia para o futuro,
  se um dia fizer sentido.
- Conta/login de jogador: o progresso mora no aparelho.

## Evolução do projeto

No mesmo esquema da matéria do corpo do dingoo: a porcentagem vai avançando
conforme a ilha ganha vida.

- **5%** — 20/12/2026 à noite: a ideia nasce, um Johnny Castaway para o CYD.
- **15%** — nome e moeda escolhidos pelo Rodrigo: **NaufraGoo** e **GooCoin**,
  1 moeda a cada 5 dias reais.
- **28%** — prévias desenhadas por código aprovadas: ilha de dia, de noite,
  pescando e pegando bota, configuração e a intro do barquinho.
- **38%** — pacote montado: firmware do jogo, página local com cara de ilha e
  esta loja pronta para o GitHub.
- **48%** — 21/12/2026 de manhã: compilou limpo no notebook e gravou no CYD,
  com backup da flash antes.
- **56%** — primeiro teste na bancada: flicker, cores trocadas, sem som,
  congelamento e intro cortada. Tudo anotado, um defeito por vez.
- **65%** — correções aplicadas: cores certas, sem piscar, som nos toques e
  movimento aliviado para a memória do CYD sem PSRAM.
- **72%** — estável, sem reiniciar: 15 GooCoin de teste liberados e compras
  na lojinha do jogo conferidas.
- **78%** — fala do náufrago movida para cima, embaixo da barra superior, e
  página local aberta e inspecionada pelo Rodrigo.
- **85%** — loja subida para o GitHub com documentação e publicada no
  GitHub Pages.
- **88%** — **status atual:** loja no ar com a mesma capa da página local
  do CYD. Falta ligar o código de resgate ao jogo e deixar o náufrago
  vivendo vários dias seguidos para conferir a virada de dia e a moeda
  dos 5 dias.

## Links

- Loja (esta página): https://tiodingo.github.io/naufragoo-loja/
- Repositório: https://github.com/tiodingo/naufragoo-loja
- Blog: www.dingoblog.com
