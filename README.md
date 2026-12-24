# sds

strong determination sittting

![CI](https://github.com/zbirali52-art/sds/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/badge/License-MIT-yellow.svg) ![Stack](https://img.shields.io/badge/Stack-JavaScript-blue)

## Problem & Use Case

strong determination sittting Built and maintained by `zbirali52-art` as a focused, production-oriented tool — see the architecture and original notes below for the exact workflow it serves.

## Architecture & Features

- `.env.example`
- `.github`
- `.gitignore`
- `LICENSE`
- `README.md`
- `app.js`
- `assets`

```mermaid
flowchart LR
    User[User / Operator]
    envexample[.env.example]
    github[.github]
    gitignore[.gitignore]
    LICENSE[LICENSE]
    READMEmd[README.md]
    appjs[app.js]
    assets[assets]
    User --> envexample
    envexample --> github
    github --> gitignore
    gitignore --> LICENSE
    LICENSE --> READMEmd
    READMEmd --> appjs
    appjs --> assets
```

## Tech Stack & Project Structure

- **Primary stack:** JavaScript
- **License:** MIT

```
.github/
  workflows/
    ci.yml
assets/
  aware_clean_loop.mp4
  aware_clean_loop.webm
  bg_cosmos_water.jpg
  bg_deep_turtle.jpg
  bg_ocean_night.jpg
audio/
  aware_theme_music.mp3
data/
  sits.json
tests/
  structure.test.mjs
.env.example
.gitignore
app.js
audio-synth.js
bell.wav
canvas-bg.js
charts.js
index.html
LICENSE
README.md
sds-website.zip
server.py
sits.db
styles.css
sync.js
timeout.wav
```

## Quick Start

```bash
cp .env.example .env   # fill in your values; never commit .env
python3 -m http.server 8000   # then open http://localhost:8000
open index.html directly in a browser
node --test tests/   # run the test suite
```

## Configuration

All configuration is via environment variables. Copy `.env.example` to `.env` and fill in values — real secrets are never committed.

## Roadmap / Security Notes

- Keep dependencies pinned and environment-variable driven; rotate any credential that was ever committed.
- Run the test suite and CI on every change; keep entrypoints (`index.html`, `manifest.json`, deployment configs) intact.


## Original Project Documentation

# sds

strong determination sittting

![CI](https://github.com/zbirali52-art/sds/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/badge/License-MIT-yellow.svg) ![Stack](https://img.shields.io/badge/Stack-JavaScript-blue)

## Problem & Use Case

strong determination sittting Built and maintained by `zbirali52-art` as a focused, production-oriented tool — see the architecture and original notes below for the exact workflow it serves.

## Architecture & Features

- `.env.example`
- `.github`
- `.gitignore`
- `LICENSE`
- `README.md`
- `app.js`
- `assets`

```mermaid
flowchart LR
    User[User / Operator]
    envexample[.env.example]
    github[.github]
    gitignore[.gitignore]
    LICENSE[LICENSE]
    READMEmd[README.md]
    appjs[app.js]
    assets[assets]
    User --> envexample
    envexample --> github
    github --> gitignore
    gitignore --> LICENSE
    LICENSE --> READMEmd
    READMEmd --> appjs
    appjs --> assets
```

## Tech Stack & Project Structure

- **Primary stack:** JavaScript
- **License:** MIT

```
.github/
  workflows/
    ci.yml
assets/
  aware_clean_loop.mp4
  aware_clean_loop.webm
  bg_cosmos_water.jpg
  bg_deep_turtle.jpg
  bg_ocean_night.jpg
audio/
  aware_theme_music.mp3
data/
  sits.json
.env.example
.gitignore
app.js
audio-synth.js
bell.wav
canvas-bg.js
charts.js
index.html
LICENSE
README.md
sds-website.zip
server.py
sits.db
styles.css
sync.js
timeout.wav
```

## Quick Start

```bash
cp .env.example .env   # fill in your values; never commit .env
python3 -m http.server 8000   # then open http://localhost:8000
open index.html directly in a browser
node --test tests/   # run the test suite
```

## Configuration

All configuration is via environment variables. Copy `.env.example` to `.env` and fill in values — real secrets are never committed.

## Roadmap / Security Notes

- Keep dependencies pinned and environment-variable driven; rotate any credential that was ever committed.
- Run the test suite and CI on every change; keep entrypoints (`index.html`, `manifest.json`, deployment configs) intact.


## Original Project Documentation

# 🧘 ADHIṬṬHĀNA — Strong Determination Sitting Tracker
### A Dedicated Meditation Practice Platform for **Zabir** & **Soham**

Welcome to **Adhiṭṭhāna**, a platform built for Zabir and Soham to cultivate unbroken willpower and equanimity through the ancient practice of Strong Determination Sitting (sitting completely still without shifting posture, scratching itches, or opening eyes).

---

## ✨ Features

- **Rich Moving Graphics & Aesthetic**:
  - Interactive HTML5 Canvas cosmic particle constellation and sacred geometry (Flower of Life, Star Tetrahedron) slowly rotating in 60fps.
  - Concentric animated timer aura and breathing pacer orb with gentle organic transitions.
  - Deep space dark theme with glowing cyan (`#00F5D4`), sacred violet (`#A855F7`), and solar gold (`#FFB703`).
- **Authentic Tibetan Singing Bowl Soundscape**:
  - Multi-harmonic bronze bowl chime synthesized directly using the Web Audio API with natural decay and resonant beating frequencies.
  - Toggleable 432Hz Om ambient drone.
  - 100% self-contained—zero external audio files needed.
- **The "I Moved / Call Time Out" Protocol**:
  - Whenever someone moves or breaks their posture, they hit the prominent **"I Moved (Call Time Out)"** button.
  - Records the exact minutes and seconds survived.
  - Categorizes the movement trigger (burning knee pain, itch, restlessness storm, numbness) and captures a mindfulness reflection.
- **Dual Head-to-Head Progress Tracking**:
  - Instant profile toggling between **Zabir** and **Soham**.
  - Comparative 14-day meditation volume graph (Chart.js glowing area curves).
  - Clean Sits vs. Time Out ratio doughnut chart.
  - Comparative Bar Chart (Average sit duration, Best clean sit record, Total hours).
  - 28-day stillness calendar heatmap with gold stars for 60m+ clean sits.
  - Collaborative chronological feed with filters and notes.
- **Adhiṭṭhāna Masterclass Guide**:
  - The Three Sacred Vows: Eyes closed, hands motionless, legs locked.
  - The "Urge Surfing" mindfulness protocol for surviving intense sensations.
  - Posture alignment tips (Burmese, Lotus, Seiza).

---

## 🚀 How to Run Locally

You can run the app locally using Python's built-in standard library (no dependencies needed):

```bash
cd [redacted]Desktop/stargate/adhitthana
python3 server.py
```

Then open your browser to:
👉 **`http://localhost:8000`**

The server will automatically create `sits.db` (SQLite) and persist all sessions.

---

## ☁️ How to Host 100% Free Forever

Both Zabir and Soham can access the app from any phone, tablet, or laptop worldwide at zero cost.

### Option 1: GitHub Pages (Recommended)
1. Go to [GitHub.com](https://github.com) and create a free account.
2. Create a new repository named `adhitthana`.
3. Push or upload the files from this directory:
   - `index.html`
   - `styles.css`
   - `app.js`
   - `charts.js`
   - `canvas-bg.js`
   

<!-- truncated in generated header pass -->
