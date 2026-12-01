# French flashcards (A1–B2+)

A tool for practicing French words and phrases with flashcards, to help them stick. The project explores ways to study another language: French is shown with a Portuguese or English gloss, recorded audio, and, for part of the deck, a drawing.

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
