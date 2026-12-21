# NaufraGoo Android — a ilha do caveirinha

> **Projeto em fase de testes e adaptações. Pode sofrer modificações. Use por sua conta e risco.**

Versão Android do NaufraGoo (o mesmo jogo do ESP32 CYD), no clima das
primeiras imagens: pôr do sol roxo/laranja, navio no horizonte, casinha de
madeira, noite de lua cheia com rede. Cena viva em camadas animadas —
mar/ondas, nuvens andando, coqueiro balançando, gaivotas, navio passando,
fogueira tremulando, bandeira pirata tremulando atrás da casinha e o
caveirinha gesticulando, pescando, dormindo e emburrado. Nada estático
colado numa imagem só.

## Como jogar (link, sem baixar arquivo estranho)

1. Abra o link do jogo no Chrome do Android.
2. Toque nos **três pontinhos ⋮** do navegador.
3. Toque em **“Adicionar à tela inicial”** ou **“Instalar aplicativo”**.

Pronto: o caveirinha fica na tela inicial, abre em tela cheia e funciona
sem internet depois da primeira abertura. Sem login, sem e-mail, sem senha.

## Como instalar o APK de teste (família)

Arquivo: `naufragoo-teste.apk` (98 KB, assinado com chave de teste/debug —
**não é versão de Play Store**).

1. Mande o arquivo pro celular (WhatsApp, cabo, como quiser) e toque nele.
2. O Android vai avisar que é de **fonte desconhecida** e pedir permissão
   pra instalar — é normal em APK de teste fora da loja. Permita e instale.
3. Abra o **NaufraGoo** na tela inicial.

Funciona em Android 7 ou mais novo. O jogo dentro do APK é o mesmo do link;
o progresso fica salvo só no aparelho.

## O jogo

- **Cadastro com nome** na primeira abertura (nome do náufrago obrigatório;
  nome da ilha e cor do capuz opcionais). Cadastro local, sem servidor e
  sem dado pessoal. Ao começar, caem **5 GooCoin grátis** de boas-vindas.
- **Intro**: barquinho → pedra → água → acorda na praia → HUD e ícones sobem.
- **Dia/noite pela hora de verdade**, pôr do sol no fim da tarde, chuva na
  ilha quando chove em Matinhos-PR (opcional nas configurações).
- **Ele não morre** (já é caveirinha): fica fraco/emburrado e se vira
  sozinho — pesca, bebe coco, acende fogueira. Dias bons e maus por sorte,
  sem controle do jogador.
- **GooCoin**: +1 a cada 5 dias reais sobrevividos. Progresso salvo no
  aparelho (dia, moedas, itens, nome, cor do capuz).
- **Lojinha interna comprando de verdade**: rede de pesca melhor (2),
  machado (2), barraca (3), fogueira maior (3), chapéu de palha (1),
  óculos de sol (1) e **bandeira pirata (1) fincada no chão atrás da
  casinha**. Item comprado aparece na ilha/personagem na hora.
- **Loja do GitHub + resgate**: link pra https://tiodingo.github.io/naufragoo-loja/
  e campo de resgate `NG-<ITEM>-<4 caracteres>` (validação local, uma vez
  só; item já possuído não gasta o código).
- **Pacotes de GooCoin “em breve”** na lojinha, sem preço definitivo e sem
  cobrança nesta versão.

## ✅ Já funciona

Cadastro com nome + 5 GooCoin, intro, cena animada dia/tarde/noite/chuva,
HUD, fala em cima, ações (pescar/coco/fogueira), vida própria, lojinha
comprando e debitando, itens visíveis na ilha, resgate de código,
configurações (nome/ilha/capuz/clima/som), instalar pela tela inicial,
compartilhar, offline depois da primeira abertura e APK de teste.

## 🔧 Em andamento

Publicar no GitHub Pages (pasta `app/` do repo `naufragoo-loja`) depois da
aprovação da prova; mais cenas do mapa de 63; itens “em breve”
(rede de descanso, lanterna de coco, amigo caranguejo).

## 🚧 Ainda não existe

Pagamento de verdade (nenhum Pix, nenhuma cobrança), login/conta, nuvem,
sincronizar progresso entre celular e CYD, versão de Play Store.

## Monetização futura (estrutura adiantada, sem cobrar agora)

A lojinha já mostra os pacotes “em breve” e o código tem o gancho
`creditarMoedas(qtd, origem)` pra creditar quando um pagamento for
confirmado. Caminhos a decidir depois, com calma:

- **Pix direto fora da Play Store** (link/APK próprio): sem taxa da loja,
  mas precisa de chave Pix, confirmação do pagamento e cuidado com
  imposto/nota conforme o volume.
- **Compra dentro do app na Play Store**: pagamento fácil e confiável pro
  jogador, mas exige conta de desenvolvedor (taxa única), taxa da loja
  sobre cada venda e seguir as regras dela — nesse caminho, moeda virtual
  tem que ser vendida pelo sistema da própria Play Store.

Nada disso está ativo: nesta versão de teste em família é tudo grátis.

## Publicar (quando aprovar a prova)

Copiar `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png` e
`icon-512.png` para a pasta `app/` do repo `tiodingo/naufragoo-loja`.
O endereço fica `https://tiodingo.github.io/naufragoo-loja/app/` — fácil de
mandar no WhatsApp da família. O APK pode ir junto como arquivo no repo ou
em Release, se quiser.

## Arquivos

- `index.html` — o jogo inteiro (cena, cadastro, loja, resgate, config).
- `manifest.webmanifest` + `sw.js` + ícones — instalável e offline.
- `naufragoo-teste.apk` — instalador de teste assinado (chave debug).
- `prints/` — prints da prova no celular e no PC.
