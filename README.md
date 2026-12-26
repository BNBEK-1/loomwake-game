# Loomwake — One-Tap Timing Game

> **Play Live Game (No Install Needed):** **[Play Loomwake Now → https://bnbek-1.github.io/loomwake-game/](https://bnbek-1.github.io/loomwake-game/)**

You've got 60 seconds to weave as many threads as you can. Tap as the swinging thread crosses the glowing eye—the moving end pins down, the other end swings free, and you've already set up your next shot.

![Loomwake Gameplay](screenshots/loomwake-play.png)

---

## 1. Project Title & Overview

**Loomwake** (`loomwake-game`) is a standalone 60-second one-tap browser timing game contained in a single `index.html` file. Personal best scores and audio/reduced-motion preferences are saved locally in your browser's `localStorage`.

- **Repository:** https://github.com/BNBEK-1/loomwake-game
- **Playable Live Game:** https://bnbek-1.github.io/loomwake-game/
- **Offline Download:** [Download ZIP](https://github.com/BNBEK-1/loomwake-game/archive/refs/heads/main.zip)
- **License:** [MIT License](LICENSE)

### Screenshots

| Ready Screen | Results Screen | Mobile View |
| :---: | :---: | :---: |
| ![Loomwake Ready](screenshots/loomwake-ready.png) | ![Loomwake Results](screenshots/loomwake-results.png) | ![Loomwake Mobile](screenshots/loomwake-mobile.png) |

---

## 2. Key Features

- **60-Second Streak Gameplay:** Earn `100` points per hit, `150` for a **Perfect** center weave, `+50` bonus on double-eye weaves, and `2×` / `3×` streak multipliers (4 and 7 hits in a row).
- **Clear Timing Feedback:** Shows `Early` / `Late` cues on misses and includes a guided practice shot before the timer begins.
- **Single-File Offline Play:** Runs completely inside `index.html` with zero external assets or dependencies.
- **Responsive Desktop & Mobile Controls:** Tap, click, or press `Space` / `Enter` to weave; `P` / `Esc` to pause.
- **Accessibility & Comfort:** Sound toggle, reduced-motion mode, and zero WCAG 2.0/2.1 A/AA axe violations documented in [`TESTING.md`](TESTING.md).

---

## 3. Tech Stack & Dependencies

Based on the actual repository contents (`index.html`, `TESTING.md`):

- **HTML5 & Canvas 2D API:** Game arena rendering and timing indicator (`index.html`).
- **CSS3:** Dark-mode theme, responsive shell, and accessible focus rings (`index.html`).
- **Vanilla JavaScript (ES6+):** Angle/intersection timing math, streak multipliers, and state machine (`index.html`).
- **Web Audio API:** Procedural chimes and audio feedback (`index.html`).
- **Web Storage API (`localStorage`):** Persistent personal bests and user settings (`index.html`).
- **External Packages / Build Tools:** None (`package.json`, `requirements.txt`, and `Dockerfile` are not used).

---

## 4. Prerequisites

- Any modern web browser (Chrome, Edge, Firefox, or Safari).
- Optional (for local static serving): Python 3 (`python -m http.server`) or any static web server.
- Optional (for cloning): Git.

---

## 5. Project Structure

```text
loomwake-game/
├── .github/workflows/
│   └── deploy-pages.yml         # Automated GitHub Pages deployment workflow
├── screenshots/                 # Gameplay, ready, results, and mobile screenshots
│   ├── loomwake-play.png
│   ├── loomwake-ready.png
│   ├── loomwake-results.png
│   └── loomwake-mobile.png
├── index.html                   # Complete standalone game (HTML, CSS, Canvas 2D & Web Audio)
├── TESTING.md                   # Automated browser, timing boundary, and accessibility test report
├── LICENSE                      # MIT License
└── README.md                    # Game guide & project documentation
```

---

## 6. Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/BNBEK-1/loomwake-game.git
   cd loomwake-game
   ```
2. **Dependencies & Environment Variables:**
   - No build step or `npm install` is required.
   - No `.env` file, environment variables, or API keys are used.

---

## 7. Usage

- **Play Online Immediately:** Open **[https://bnbek-1.github.io/loomwake-game/](https://bnbek-1.github.io/loomwake-game/)**.
- **Run Locally (Direct):** Open `index.html` in your browser.
- **Run Locally (Static Server):**
  ```bash
  python -m http.server 8080
  ```
- **Controls:** Hit **Play** and complete the opening shot, then **Tap / Click / `Space` / `Enter`** when the thread crosses the glowing eye(s). Press **`P`** or **`Esc`** to pause.
