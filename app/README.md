# NaufraGoo v2 — Tamagotchi moderno da ilha (navegador + Android)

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

## Novidades v2.1
- Ao voltar, mostra nome do personagem e "Dia X na ilha" (dia e progresso salvos; intro completa só na primeira vez).
- Amigo caranguejo vira pet de verdade: segue o náufrago de ladinho pela ilha e nas atividades, aparece na cabana, reage ao toque pulando e com falinhas. (21/12/2026)

Navio raro (6 a 15 min), falinhas sem spam nem repetição, 89 falas novas
na voz clonada, seção para
crianças neurodivergentes (rotina, calma, respirar fundo, cada um do seu
jeitinho — sem promessa médica), acordar alegre/de mau humor variando,
ronco e sem sono na cabana, personagem deitado melhorado (o mesmo
caveirinha). Gerado dentro do gratuito do ElevenLabs (cerca de 2.948
créditos estimados). Lista completa em `voz/frases-propostas-v21.md`.

**Vozes completas (24/12/2026, só no web por enquanto):** as 32 frases
que faltavam foram geradas e integradas — lojinha (comprar item agora
fala), horários do dia (manhã, meio-dia, tarde, pôr do sol, noite e
madrugada, no sorteio espaçado sem spam), carinho ao tocar nele e
caminhar tocando na areia. Total: **149 arquivos de voz embutidos,
150 textos mapeados com voz exata**; nenhuma frase da lista ficou só
em texto. O APK `naufragoo-v21.apk` ainda é o anterior, sem essas 32
vozes — rebuild do APK fica para depois.

**Casamento fala↔áudio↔ação (24/12/2026, depois do teste do Rodrigo):**
o áudio só toca se for a voz exata do texto do balão — acabou a voz
genérica ("feliz", "tristeza"...) tocando por cima de outro texto, que
era o defeito ("as escritas passam mas os áudios não batem"). Clique/
comando (pescar, coco, fogueira, carinho, andar, pet, lojinha, cabana,
sinal do navio) fala na hora a fala daquela ação, cortando a anterior;
a fala ociosa por conta continua, espaçada e só com frases que condizem
com o momento (horário, fome, sede, chuva, sorte do dia). Balão sem voz
exata é só texto, sem áudio trocado vazando. Teste automático das 149
vozes em `voz/teste-casamento-voz.py`; cache offline v23.

**Vozes de atividade (24/12/2026, só no web por enquanto):** as 49 falas
de atividade que estavam só em texto ganharam áudio na voz clonada
(cavar, construir, castelo, conchas, lenha, cabana, banho, secar,
S.O.S., garrafa, estrelas, dançar, cantar, careta, plantar, gaivotas,
acenar, cipó, desenhar, meditar, horizonte, futebol de coco, borboleta,
sol, tesouro, rede, dançar na chuva, apatia e tristeza), geradas uma a
uma e conferidas por transcrição. Total: **198 arquivos de voz
embutidos, 199 textos mapeados com voz exata**; nenhuma fala de
atividade ficou só em texto. Teste automático das 198 vozes em
`voz/teste-casamento-voz.py`; cache offline v24. O APK continua o
anterior — rebuild fica para depois.

## Como instalar o APK de teste (família)

Arquivo: `naufragoo-v21.apk` (1.918.122 bytes, versão 2.1/versionCode 3, assinado
com a chave estável do projeto guardada fora do repo — **não é versão de
Play Store**). O antigo `naufragoo-teste.apk` não tinha versionCode e o
celular reaproveitava o download antigo com o mesmo nome; por isso o nome novo.

1. Mande o arquivo pro celular (WhatsApp, cabo, como quiser) e toque nele.
2. O Android vai avisar que é de **fonte desconhecida** e pedir permissão
   pra instalar — é normal em APK de teste fora da loja. Permita e instale.
3. Abra o **NaufraGoo** na tela inicial.

Funciona em Android 7 ou mais novo. O jogo dentro do APK é o mesmo do link;
o progresso fica salvo só no aparelho.

## O jogo (v2)

- **Tamagotchi moderno**: você alimenta, dá água, manda descansar e
  conversa com ele. Ele pede ajuda quando está com fome, sede ou cansaço,
  pede atenção (“ei, me dá atenção?”) e, sem atenção, emburra, fica de
  costas ou vai sozinho pra cabana. **Tocar na areia faz ele caminhar**
  até o ponto tocado; tocar na cabana mostra o interior, onde ele deita
  no tapete de folhas secas — e a cama melhora comprando travesseiro,
  cobertor, colchão e cama de madeira na lojinha.
- **Tempo acelerado**: um dia inteiro da ilha em ~48 minutos reais,
  começando na hora de verdade em que você abriu o jogo.
- **Campo de conversa**: escreva pra ele e ele responde conforme a fome,
  a sede, o medo do escuro e o humor do dia.
- **Expressões**: feliz, emburrado, medo do escuro, susto, apatia,
  tristeza, cansado e de costas — com **28 falinhas na voz clonada do
  Rodrigo** (volume e liga/desliga nas configurações; nada toca antes da
  primeira interação).
- **Navio**: quando passa, o botão Fogueira vira **Sinal!** — clique para
  o sinal de fumaça; às vezes ninguém vê e ele emburra, às vezes jogam
  uma caixa com +1 GooCoin.
- **Pescaria variada e animada**: peixe, bota (“uma bota, haaa!”), lula
  que pula nele, arraia, peixe esqueleto, estrela-do-mar e tubarão.
- **Nunca sem fazer nada**: dezenas de atividades se revezam sem repetir
  em sequência — cavar pra fugir, construir, castelo de areia, conchas,
  lenha, consertar a cabana, conversar com o caranguejo, banho de mar,
  SOS na areia, garrafa com mensagem, estrelas, dança, canto, plantar
  coco, gaivota roubando peixe, bola de coco, borboleta, meditar e mais.
  Enquanto você descansa, ele segue vivendo e conta o que fez.
- **Clima**: chuva quando chove em Matinhos-PR, **tempestade com raios,
  clarão, trovão e susto** quando Matinhos está com raio, e **neblina de
  manhã em dia ruim**.
- **Avisos (notificações)**: nas configurações dá pra ligar os avisos de
  fome/sede/cansaço/atenção/navio. Limite honesto: sem servidor de push,
  o navegador entrega o aviso com o jogo aberto ou recém-usado (melhor
  com o jogo instalado na tela inicial); algum aparelho pode segurar o
  aviso até abrir o jogo. No APK vale o mesmo limite nesta versão — a
  notificação local nativa com o app totalmente fechado ainda não existe.
- **Cadastro com nome** na primeira abertura (nome do náufrago obrigatório;
  nome da ilha e cor do capuz opcionais). Cadastro local, sem servidor e
  sem dado pessoal. Ao começar, caem **5 GooCoin grátis** de boas-vindas.
- **Intro**: barquinho → pedra → água → acorda na praia → HUD e ícones sobem.
- **Dia/noite acelerado a partir da hora de verdade**, pôr do sol no fim
  da tarde do jogo, chuva/tempestade/neblina (opcional nas configurações).
- **Ele não morre** (já é caveirinha): fica fraco/emburrado e se vira
  sozinho — pesca, bebe coco, acende fogueira. Dias bons e maus por sorte,
  sem controle do jogador.
- **GooCoin**: +1 a cada 5 dias reais sobrevividos. Progresso salvo no
  aparelho (dia, moedas, itens, nome, cor do capuz).
- **Lojinha interna comprando de verdade**: rede de pesca melhor (2),
  machado (2), barraca (3), fogueira maior (3), chapéu de palha (1),
  óculos de sol (1), **bandeira pirata (1) fincada no chão atrás da
  casinha**, melhoras da cama (travesseiro 1, cobertor 2, colchão 3,
  cama de madeira 4), lanterna de coco (2, espanta o medo do escuro),
  amigo caranguejo (2) e rede de descanso (3). Item comprado aparece na
  ilha/personagem/cabana na hora. Em breve: jangada, luneta e violão.
- **Loja do GitHub + resgate**: link pra https://tiodingo.github.io/naufragoo-loja/
  e campo de resgate `NG-<ITEM>-<4 caracteres>` (validação local, uma vez
  só; item já possuído não gasta o código).
- **Pacotes de GooCoin “em breve”** na lojinha, sem preço definitivo e sem
  cobrança nesta versão.

## ✅ Já funciona

Cadastro com nome + 5 GooCoin, intro, Tamagotchi completo (necessidades,
atenção, conversa, cabana por dentro com cama que melhora, tocar na areia
pra ele caminhar), tempo acelerado, navio com sinal de fumaça, pescaria
variada, dezenas de atividades, expressões com 28 falinhas de voz clonada,
chuva/tempestade com raios/neblina, lojinha comprando e debitando, resgate
de código, configurações (nome/ilha/capuz/clima/som/voz/volume/avisos),
instalar pela tela inicial, compartilhar, offline e APK de teste assinado
(v2/v3). Progresso da v1 é preservado na atualização.

## 🔧 Em andamento

Teste em família da v2 no celular e no APK; conferir a virada de dia e a
moeda dos 5 dias deixando ele viver vários dias; itens “em breve”
(jangada, luneta, violão); notificação nativa no APK.

## 🚧 Ainda não existe

Pagamento de verdade (nenhum Pix, nenhuma cobrança), login/conta, nuvem,
sincronizar progresso entre navegador, APK e CYD (cada um guarda o seu no
aparelho), notificação garantida com o app totalmente fechado, versão de
Play Store.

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
- `naufragoo-v21.apk` — instalador v2.1 assinado (chave estável fora do repo, instala por cima da v2).
- `prints-v2/` — prints da v2 no celular e no PC.
- `voz/` — as 28 falinhas geradas (embutidas no `index.html`).
