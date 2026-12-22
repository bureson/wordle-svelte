<div align="center">

# 🔤 Wordle in Svelte

**Guess the Czech name: five letters, six tries.**<br>
A small word-guessing game built to try out Svelte, playable at [wordle-svelte.web.app](https://wordle-svelte.web.app).

![Svelte 4](https://img.shields.io/badge/Svelte-4-FF3E00)
![SvelteKit 1](https://img.shields.io/badge/SvelteKit-1-FF3E00)
![Vite 4](https://img.shields.io/badge/Vite-4-646CFF)
![Hosting: Firebase](https://img.shields.io/badge/hosting-Firebase-FFCA28)
![Backend: none](https://img.shields.io/badge/backend-none-3fbf7f)

[How to play](#-how-to-play) · [How it fits together](#-how-it-fits-together) · [Theme](#-theme) · [Scripts](#-scripts) · [Setup](#-setup) · [Behind the scenes](#-behind-the-scenes) · [Deploy](#-deploy)

<br>

<a href="https://wordle-svelte.web.app"><img src="docs/screenshot-dark.png" width="290" alt="The game in dark mode after three guesses, with a fourth being typed and the keyboard coloured by what is known so far"></a>&nbsp;&nbsp;
<a href="https://wordle-svelte.web.app"><img src="docs/screenshot-light.png" width="290" alt="The same board in light mode"></a>&nbsp;&nbsp;
<a href="https://wordle-svelte.web.app"><img src="docs/screenshot-win.png" width="290" alt="The win screen: the name ONDRA on five tilted green tiles, found in 4 guesses, with a Play again button"></a>

</div>

---

## 🎮 How to play

The answer is a five-letter Czech first name, picked at random from a list of 57. Type a guess on your keyboard or tap the one on screen, then press **Enter**.

| Tile | Meaning |
|---|---|
| 🟩 **Green** | The letter is in the name and in the right place |
| 🟨 **Yellow** | The letter is in the name, but somewhere else |
| ⬛ **Grey** | The letter is not in the name, or not as many times as you typed it |

- **Six tries.** The dots under the title count them: green for used, yellow for the current one.
- **The keyboard remembers.** Each key takes the best colour its letter has earned so far.
- **Win or lose, play again.** A win shows the name and the number of guesses. After six misses the last row shakes and the name is revealed. Either way the next round draws a new name.

> [!NOTE]
> Names are written without diacritics, so Šárka is `SARKA` and Evžen is `EVZEN`. Guesses are not checked against a dictionary: any five letters count as a try.

## 🧭 How it fits together

```text
┌──────────────────────────────┐
│  Browser · Svelte app        │
│  board, keyboard, theme      │
│  the whole game runs here    │
└──────────────┬───────────────┘
               │  static files
               ▼
┌──────────────────────────────┐
│  Firebase Hosting            │
│  public/, built by SvelteKit │
└──────────────────────────────┘
```

There is no server and no database. The name list is part of the bundle, and the only thing kept between visits is the theme, in `localStorage`.

| Path | What it is |
|---|---|
| [`src/routes/+page.svelte`](src/routes/+page.svelte) | The page and the game: name list, rounds, scoring, the reveal and the result overlay |
| [`src/component/letter.svelte`](src/component/letter.svelte) | One tile of the board |
| [`src/component/keyboard.svelte`](src/component/keyboard.svelte) | The on-screen keyboard |
| [`src/component/theme-toggle.svelte`](src/component/theme-toggle.svelte) | The sun and moon button in the corner of the card |
| [`src/app.html`](src/app.html) | The HTML shell: the font, and the script that sets the theme before first paint |
| [`static/style.css`](static/style.css) | Colours of both themes, sizes and the shared animations |
| [`svelte.config.js`](svelte.config.js) | Builds a static site into `public/` |
| [`firebase.json`](firebase.json) | Hosting: serves `public/`, sends every path to `index.html` |

## 🎨 Theme

Chunky rounded tiles with a coral accent, set in Nunito. The game opens in dark mode; the button in the corner switches to light and the choice is remembered.

**Dark**: a deep plum card on near-black.

![#191b1f](https://img.shields.io/badge/-%23191b1f-191b1f?style=flat-square)
![#251f30](https://img.shields.io/badge/-%23251f30-251f30?style=flat-square)
![#3a3350](https://img.shields.io/badge/-%233a3350-3a3350?style=flat-square)
![#f5efe4](https://img.shields.io/badge/-%23f5efe4-f5efe4?style=flat-square)
![#ff6b5e](https://img.shields.io/badge/-%23ff6b5e-ff6b5e?style=flat-square)

**Light**: a cream card on warm sand.

![#f1e7d8](https://img.shields.io/badge/-%23f1e7d8-f1e7d8?style=flat-square)
![#fdf6ec](https://img.shields.io/badge/-%23fdf6ec-fdf6ec?style=flat-square)
![#ffffff](https://img.shields.io/badge/-%23ffffff-ffffff?style=flat-square)
![#2f2a3d](https://img.shields.io/badge/-%232f2a3d-2f2a3d?style=flat-square)
![#ff6b5e](https://img.shields.io/badge/-%23ff6b5e-ff6b5e?style=flat-square)

### 🟩 Tiles

Green and yellow are the same in both themes; the grey of a wrong letter follows the theme.

![#3fbf7f](https://img.shields.io/badge/-%233fbf7f-3fbf7f?style=flat-square)
![#ffc53d](https://img.shields.io/badge/-%23ffc53d-ffc53d?style=flat-square)
![#453d59](https://img.shields.io/badge/-%23453d59-453d59?style=flat-square)
![#cfc4b2](https://img.shields.io/badge/-%23cfc4b2-cfc4b2?style=flat-square)

## 📜 Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Dev server with hot reload at `http://localhost:5173` |
| `npm run build` | Static production build into `public/`, which `firebase.json` deploys |
| `npm run preview` | Serves the production build at `http://localhost:4173` |

There are no automated tests and no linter.

## 🚀 Setup

Requires [Node.js](https://nodejs.org) 18 or newer.

```bash
npm install
npm run dev
```

Open `http://localhost:5173`. No accounts, keys or environment variables are needed.

<details>
<summary><b>Change the names</b></summary>

<br>

The list is the `rightWordList` array at the top of [`src/routes/+page.svelte`](src/routes/+page.svelte). Every entry has to be exactly five lowercase letters from `a` to `z`, the only ones the keyboard can type. Any five-letter words work, not just names; the tagline in the same file says what to guess.

</details>

## ⚙️ Behind the scenes

### 🧮 Scoring a guess

A guess is scored in two passes, so repeated letters come out right:

1. Letters in the right place turn green and use up that letter of the answer.
2. Each remaining letter turns yellow if the answer still has an unused one, and grey otherwise.

Guessing `ALENA` against `ALOIS` gives green, green, grey, grey, grey. The second `A` stays grey because the only `A` in the name is already taken by the first.

### 🎬 The reveal

- A submitted row turns over one tile every 200 ms. Typing is locked until the row has finished.
- A win fades the result in over the finished board. A loss shakes the last row first.
- With **reduced motion** switched on in the system, the tiles do not pop and the row does not shake. The result still fades in.

### 🌗 Theme switching

- The theme is set by a small inline script in [`src/app.html`](src/app.html) before anything is drawn, so the page never flashes the wrong one.
- Switching cross-fades every colour over 300 ms. This is a change of colour, not movement, so it is kept under reduced motion as well.
- If `localStorage` is blocked, the switch still works for the current visit.

### 📱 Small screens

Tiles and keys scale with the width of the screen, so the board fits on a narrow phone without scrolling sideways.

### 🔥 Firebase

Firebase is used for hosting only. [`src/firebase.js`](src/firebase.js) holds the web config of the project, but nothing imports it, so the Firebase SDK is not part of the bundle.

## 📦 Deploy

GitHub Actions deploys to the Firebase project `wordle-svelte`:

| Workflow | When | Where |
|---|---|---|
| [`firebase-hosting-merge.yml`](.github/workflows/firebase-hosting-merge.yml) | Push to `main` | The live site |
| [`firebase-hosting-pull-request.yml`](.github/workflows/firebase-hosting-pull-request.yml) | Pull request from a branch of this repo | A temporary preview address, posted on the pull request |

Both run `npm run build` and upload `public/`. They need the repository secret `FIREBASE_SERVICE_ACCOUNT_WORDLE_SVELTE`.

To deploy by hand:

```bash
npm run build
npx firebase-tools deploy --only hosting
```

To host it under your own project, change the project id in [`.firebaserc`](.firebaserc) and in both workflows. The build is a plain static site, so any other static host works too.

---

<div align="center">

Inspired by [Wordle](https://www.nytimes.com/games/wordle/index.html). This project is not affiliated with The New York Times.

</div>
