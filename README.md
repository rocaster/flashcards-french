# French flashcards (A1–B2+)

Offline-capable static site for studying French from A1 through B2+. Open `index.html` with the `audio/`, `images/`, and `decor/` folders beside it. The same layout works as an Azure Static Web Apps app with the app location set to `/`.

## What it does

- **PT | EN** (top left) switches the whole page and the study pair: Portuguese–French or English–French. Speech is always French, with Denise or Henri.
- Modes: 100 words, 200 words, and expressions, plus **picture mode** (the drawing is the prompt).
- Optional **timer** of 1, 2, or 3 minutes. Each Good or Easy answer is worth 1 point.
- **History and records** are stored only in the visitor’s browser (`localStorage`). Clearing site data, using a private window, or opening the site in another browser starts from scratch. Nothing is uploaded.

## Files

| Path | Contents |
| --- | --- |
| `index.html` | The app (HTML, CSS, and JavaScript in one file) |
| `audio/denise/`, `audio/henri/` | Recorded French audio |
| `images/` | Picture-mode drawings |
| `decor/` | Interface artwork |
| `LEIA-ME.txt` | Short usage note |

No build step. After the files are loaded, the app works without a network connection.

## Flashcards de francês (A1–B2+)

Site estático que funciona offline. Abra `index.html` com as pastas `audio/`, `images/` e `decor/` ao lado. O botão **PT | EN** troca a página e o par de idiomas (português–francês ou inglês–francês). Há modo imagens, timer e histórico. O histórico e os recordes ficam só no navegador de quem visita (`localStorage`).
