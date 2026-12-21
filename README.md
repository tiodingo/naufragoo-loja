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
3. Na **página local do CYD** (a página com cara de ilha servida pelo próprio
   aparelho), cole o código no campo de resgate: o item entra no jogo na hora
   — acessório já sai vestido — e o código fica marcado como usado no
   aparelho, valendo uma vez só.
4. Sem enrolação sobre o que isso é: a compra aqui na página continua
   **simulada no seu navegador** (saldo de exemplo, sem login, sem pagamento,
   nenhum dado coletado) e o resgate no CYD é **validação local de formato**,
   sem servidor conferindo a compra. O aparelho garante item conhecido,
   formato certo e código usado uma vez só.
5. A **lojinha dentro do próprio jogo** também funciona com o
   GooCoin de verdade do aparelho.

A página local do jogo (servida pelo próprio CYD, com cara de ilha, para
configurar nome do náufrago, cor do capuz, acessórios e clima) já tem o link
para esta loja e o campo de resgate do código.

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
| Bandeira pirata | 1 GooCoin | Visual: bandeira fincada no chão, atrás da casinha |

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
- Página local servida pelo CYD para configurar nome, capuz e acessórios —
  a escolha fica guardada. Wi-Fi de casa salvo por ela, aparelho na rede de
  casa com hora real (NTP) e estado de verdade na página.
- Esta loja no GitHub, com vitrine, preços e compra simulada gerando código
  de resgate, com a mesma capa da página local.
- Link da loja na página local do CYD e **resgate do código nela**: item
  liberado no jogo (acessório já vestido), código marcado como usado na
  memória do aparelho. Validação local de formato, sem servidor.
- **Instalador web** em `instalar/`: grava o firmware atual do CYD pelo
  navegador (Web Serial, Chrome/Edge), recusando placa que não seja o
  ESP32 clássico e preservando o progresso salvo sem a instalação limpa.

### 🔧 Em andamento

- Conferir o clima real chegando na ilha (chuva na cidade = chuva no jogo).
- Mais cenas da ilha: o mapa tem 63 cenas planejadas, 20 já na primeira
  versão do jogo.
- Conferir a virada de dia e o GooCoin a cada 5 dias com o jogo ligado por
  vários dias seguidos.

### 🚧 Ainda não existe

- Compra de verdade com servidor conferindo o código: hoje a compra é
  simulada no navegador e o resgate valida só o formato, no aparelho.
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
- **88%** — loja no ar com a mesma capa da página local do CYD.
- **92%** — link da loja na página local do CYD e resgate do código
  funcionando nela (item liberado, código usado uma vez só).
- **95%** — NaufraGoo também no celular: app web instalável em
  https://tiodingo.github.io/naufragoo-loja/app/ , com cadastro com nome,
  5 GooCoin grátis de boas-vindas e compra de itens com as moedas do jogo.
- **98%** — app **v2/v2.1, Tamagotchi moderno** no navegador e no APK:
  fome/sede/cansaço/atenção, conversa, cabana por dentro, navio com sinal
  de fumaça, pescaria variada, falinhas na voz clonada do Rodrigo, dia
  salvo ao voltar e pet caranguejo.
- **99%** — **status atual:** **instalador web (Web Flasher)** do NaufraGoo
  para o ESP32 CYD em https://tiodingo.github.io/naufragoo-loja/instalar/ :
  grava pelo Chrome/Edge sem instalar programa, confere se o chip é o
  ESP32 clássico antes de gravar, mantém o progresso salvo (instalação
  limpa opcional apaga tudo) e avisa para fazer backup antes. Falta o
  teste em família de vários dias para conferir a virada de dia e a
  moeda dos 5 dias.

## Links

- Loja (esta página): https://tiodingo.github.io/naufragoo-loja/
- Jogar no celular (app): https://tiodingo.github.io/naufragoo-loja/app/
- Instalar no ESP32 CYD: https://tiodingo.github.io/naufragoo-loja/instalar/
- Repositório: https://github.com/tiodingo/naufragoo-loja
- Blog: www.dingoblog.com
