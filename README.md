# Flashcards de francês (A1–B2+)

Ferramenta para fixar palavras e frases de francês com flashcards. O projeto explora formas de estudar outro idioma: o francês vem com glosa em português ou em inglês, com áudio gravado e, numa parte dos cartões, com desenho.

## Como foi feito

É um site estático. A aplicação inteira está num único [`index.html`](index.html) — HTML, CSS e JavaScript no mesmo arquivo — e não há etapa de build.

O baralho tem **1376 cartões**, do A1 ao B2+ (1175 palavras e 201 expressões). Cada cartão traz o francês e a glosa em português e em inglês.

O áudio em francês está gravado em `audio/denise/` e `audio/henri/`: 1376 clipes em cada pasta, um por cartão. As vozes são as vozes neurais Microsoft **Denise** e **Henri**. O modo imagens usa **82 desenhos em aquarela** em `images/`.

A interface imita papel e aquarela, com decorações inspiradas na França: Torre Eiffel, bicicleta, croissants, xícaras e flores (pasta `decor/`).

## O que fica salvo

Tudo o que a pessoa salva fica neste navegador, no `localStorage`. O site não envia histórico, recordes nem preferências a um servidor.

| Chave | Conteúdo |
| --- | --- |
| `fcfr_hist` | Histórico das sessões |
| `fcfr_recs` | Recordes do desafio com timer |
| `fcfr_lang` | Preferência **PT** ou **EN** |
| `fcfr_voice` | Voz: Denise, Henri ou a voz do aparelho |
| `fcfr_auto` | Tocar o áudio automaticamente ou não |

Nível, modo, direção e timer não são gravados; ao reabrir a página, voltam ao padrão. Limpar os dados do site, usar uma janela anônima ou abrir em outro navegador começa do zero. O botão **Apagar histórico e recordes** remove só `fcfr_hist` e `fcfr_recs`.

## Como usar

1. **PT | EN**, no canto superior esquerdo, troca a página inteira e o par de estudo: português–francês ou inglês–francês. O áudio continua em francês. A escolha fica neste navegador.
2. **Nível:** A1, A1+, A2, B1, B1+, B2, B2+ ou todos (A1 a B2+).
3. **Modo:** 100 palavras, 200 palavras ou expressões. Nos modos 100 e 200, a sessão sorteia até essa quantidade de palavras do nível; se o nível tiver menos, completa com outros níveis. Em **Todos**, sorteia essa quantidade entre todas as palavras. **Expressões** usa as frases do nível (ou todas, em **Todos**).
4. **Modo imagens:** o desenho é a pergunta (a direção não se aplica). Escolhe-se pelo cartão ilustrado da casa, **la maison**, ao lado do menu. No celular, esse cartão fica logo abaixo de Modo.
5. **Direção:** francês → português ou inglês, o inverso, ou **Misturado** (as duas).
6. **Desafio**, opcional: sem timer, ou 1, 2 ou 3 minutos. Cada **Bom** ou **Fácil** vale 1 ponto. O recorde fica neste navegador.
7. **Voz:** Denise ou Henri. **Aparelho** usa a voz do próprio navegador, como reserva. Dá para ligar o áudio automático quando o francês aparece.
8. **Começar** abre a sessão. Leia a frente, toque no cartão para ver a resposta e marque Errei, Difícil, Bom ou Fácil. Errei e Difícil voltam mais tarde na mesma sessão.
9. **Histórico e recordes** lista as sessões e os recordes deste navegador.

Para abrir no computador, use `index.html` com as pastas `audio/`, `images/` e `decor/` ao lado. Com esses arquivos carregados, o estudo segue sem rede. O [`LEIA-ME.txt`](LEIA-ME.txt) resume o mesmo uso.

## Publicação

O site está no Azure Static Web Apps:

<https://lemon-smoke-017e5f00f.3.azurestaticapps.net>

Um push na branch `main` executa [`.github/workflows/azure-static-web-apps-lemon-smoke-017e5f00f.yml`](.github/workflows/azure-static-web-apps-lemon-smoke-017e5f00f.yml) e publica o site. O workflow envia a raiz do repositório (`app_location: /`), com `skip_app_build: true` e sem API (`api_location` vazio).

## Arquivos

| Caminho | Conteúdo |
| --- | --- |
| `index.html` | A aplicação (HTML, CSS e JavaScript) |
| `audio/denise/`, `audio/henri/` | Áudio gravado em francês |
| `images/` | 82 desenhos do modo imagens |
| `decor/` | Ilustrações da interface |
| `LEIA-ME.txt` | Nota curta de uso |
| `.github/workflows/azure-static-web-apps-lemon-smoke-017e5f00f.yml` | Publicação no Azure Static Web Apps |

---

# French flashcards (A1–B2+)

A tool for fixing French words and phrases in memory with flashcards. The project explores ways to study another language: French is shown with a Portuguese or English gloss, recorded audio, and, for part of the deck, a drawing.

## How it was made

It is a static site. The whole app is a single [`index.html`](index.html) — HTML, CSS, and JavaScript in one file — and there is no build step.

The deck has **1376 cards**, from A1 to B2+ (1175 words and 201 expressions). Each card has the French and a gloss in Portuguese and in English.

Recorded French audio lives in `audio/denise/` and `audio/henri/`: 1376 clips in each folder, one per card. The voices are the Microsoft neural voices **Denise** and **Henri**. Picture mode uses **82 watercolor drawings** in `images/`.

The interface looks like watercolor on paper, with decorations inspired by France: the Eiffel Tower, a bicycle, croissants, cups, and flowers (`decor/`).

## What stays saved

Everything a visitor saves stays in that browser, in `localStorage`. The site does not send history, records, or preferences to a server.

| Key | Contents |
| --- | --- |
| `fcfr_hist` | Session history |
| `fcfr_recs` | Timed-challenge records |
| `fcfr_lang` | **PT** or **EN** preference |
| `fcfr_voice` | Voice: Denise, Henri, or the device voice |
| `fcfr_auto` | Whether audio plays automatically |

Level, mode, direction, and timer are not stored; reopening the page restores the defaults. Clearing site data, using a private window, or opening another browser starts from scratch. **Delete history and records** removes only `fcfr_hist` and `fcfr_recs`.

## How to use

1. **PT | EN**, at the top left, switches the whole page and the study pair: Portuguese–French or English–French. Speech stays in French. The choice is kept in this browser.
2. **Level:** A1, A1+, A2, B1, B1+, B2, B2+, or all (A1 to B2+).
3. **Mode:** 100 words, 200 words, or expressions (the **Phrases** button). In the 100 and 200 modes, a session draws up to that many words from the chosen level; if the level has fewer, it fills in from other levels. **All** draws that many from the full word list. **Phrases** uses the expressions for the level (or every expression, on **All**).
4. **Picture mode:** the drawing is the question, and the direction setting does not apply. Choose it with the illustrated cottage card labeled **la maison**, beside the menu. On a phone, that card sits just below Mode.
5. **Direction:** French → Portuguese or English, the reverse, or **Mixed** (both ways).
6. **Challenge**, optional: no timer, or 1, 2, or 3 minutes. Each **Good** or **Easy** is worth 1 point. The record stays in this browser.
7. **Voice:** Denise or Henri. **Device** uses the browser’s own voice as a fallback. Automatic playback can be turned on for when the French appears.
8. **Start** opens the session. Read the front, tap the card to see the answer, then mark Wrong, Hard, Good, or Easy. Wrong and Hard come back later in the same session.
9. **History and records** lists sessions and records for this browser.

To open it on a computer, use `index.html` with the `audio/`, `images/`, and `decor/` folders beside it. Once those files have loaded, study works without a network. [`LEIA-ME.txt`](LEIA-ME.txt) is a short version of the same notes.

## Hosting

The site is on Azure Static Web Apps:

<https://lemon-smoke-017e5f00f.3.azurestaticapps.net>

A push to `main` runs [`.github/workflows/azure-static-web-apps-lemon-smoke-017e5f00f.yml`](.github/workflows/azure-static-web-apps-lemon-smoke-017e5f00f.yml) and publishes the site. The workflow uploads the repository root (`app_location: /`), with `skip_app_build: true` and no API (`api_location` empty).

## Files

| Path | Contents |
| --- | --- |
| `index.html` | The app (HTML, CSS, and JavaScript) |
| `audio/denise/`, `audio/henri/` | Recorded French audio |
| `images/` | 82 picture-mode drawings |
| `decor/` | Interface artwork |
| `LEIA-ME.txt` | Short usage note |
| `.github/workflows/azure-static-web-apps-lemon-smoke-017e5f00f.yml` | Azure Static Web Apps deploy |
