# ⚽ Match Day - FIFA World Cup 2026 Predictor

A browser-based prediction game built on **real FIFA World Cup 2026 results**. A completed match is loaded with its result hidden — pick the winner before the score is revealed. Get it right and your streak grows. Get it wrong and your run is over.

Built for the **HackerEarth VibeCode Arena: FIFA 2026 Showdown** challenge.                                                               
🎮 **Play it live:** https://md-tausif-hussain.github.io/worldcup-2026-predictor/

![Match Day gameplay](screenshot-gameplay.png)

---

## 📸 Screenshots

| Start screen | Making a pick |
| :---: | :---: |
| ![Start screen](screenshot-start.png) | ![Gameplay](screenshot-gameplay.png) |

| Correct prediction | Wrong call (shootout result) |
| :---: | :---: |
| ![Correct prediction](screenshot-correct.png) | ![Wrong prediction](screenshot-wrong.png) |

| Game over |
| :---: |
| ![Game over](screenshot-gameover.png) |

---

## ✨ Features

- **Real match data** — 28 actual results from the 2026 tournament (Group Stage through the Quarterfinals), including extra-time wins and penalty shootouts
- **One wrong call ends the game** — a pure sudden-death streak format
- **Hidden results** — the score and winner are only revealed after you commit to a pick
- **Three screens** — Start, Match Prediction, and Game Over, with smooth transitions
- **Persistent state with `localStorage`**
  - High score
  - Top-10 leaderboard (player name, score, date)
  - Active game restored automatically on page refresh
- **Matchday ticket UI** — ticket-stub match cards with a barcode footer, a jumbotron-style scoreboard, and a coin-flip animation on each pick
- **Shuffled every run** — matches are randomized each game for replayability
- **Zero dependencies** — a single self-contained HTML file; no build step, no framework, no backend

---

## 🎮 How to Play

1. Click **Kick Off** on the start screen.
2. A match appears with both teams, the tournament stage, date and venue.
3. Click the team you think won.
4. The result is revealed:
   - ✅ **Correct** — your streak increases and you can load the next match.
   - ❌ **Wrong** — the correct winner is shown and the game ends.
5. On the game-over screen, save your score to the leaderboard and play again.

---

## 🚀 Getting Started

No installation needed.

```bash
git clone https://github.com/Md-Tausif-Hussain/worldcup-2026-predictor.git
cd worldcup-2026-predictor
```

Then simply open `index.html` in any modern browser.

Or serve it locally:

```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

Visit `http://localhost:8000`.

### Deploy with GitHub Pages

This project is hosted with GitHub Pages and is already live at the link above. To host your own copy:

1. Fork or clone this repo.
2. Go to **Settings → Pages**.
3. Under **Source**, choose the `main` branch and the `/ (root)` folder, then save.
4. Your game will be live at `https://<your-username>.github.io/worldcup-2026-predictor/`.
   
---

## 🗂️ Project Structure

```
.
├── index.html                # Entire app: markup, styles and game logic
├── screenshot-start.png      # README screenshots
├── screenshot-gameplay.png
├── screenshot-correct.png
├── screenshot-wrong.png
├── screenshot-gameover.png
└── README.md
```

Inside the HTML file the code is organized into clearly separated sections:

| Section | Responsibility |
| --- | --- |
| **Match dataset** (`FLAGS`, `MATCHES`) | Match data kept separate from game logic |
| **State** | Run order, current index, streak, lock flag |
| **Start / resume** | Starting a run and restoring a saved one |
| **Ticket rendering** | Loading a match and updating the UI |
| **Game over** | End-of-run handling and score saving |
| **Leaderboard** | Rendering and storing top scores |

---

## 📊 Match Data

Each match record contains:

| Field | Description |
| --- | --- |
| `a`, `b` | Team A and Team B |
| `sa`, `sb` | Final score for each team |
| `stage` | Tournament stage (Group Stage, Round of 32, Round of 16, Quarterfinal) |
| `date` | Match date |
| `venue` | Stadium or host location |
| `w` *(optional)* | Winner (`"A"` or `"B"`) when the score is level, i.e. decided on penalties |
| `note` *(optional)* | Extra-time or penalty-shootout detail |

Team flags come from the `FLAGS` lookup. The winner is derived from the score, except for matches still level after extra time, which carry an explicit `w` field (`"A"` or `"B"`) for the team that won on penalties.

**Data notes**

- Results were compiled from public match reports during the tournament (through the July 11 quarterfinals). Verify against [FIFA's official match pages](https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026) before presenting the data as authoritative.
- A few venues are listed by country or city only where a specific stadium was not confirmed.

### Adding more matches

Append a new object to the `MATCHES` array (and add any new team to `FLAGS`):

```js
{ a: "France", b: "Spain", sa: 2, sb: 1, stage: "Semifinal", date: "July 14", venue: "AT&T Stadium, Dallas" }
```

---

## 💾 Local Storage Keys

| Key | Purpose |
| --- | --- |
| `wc26_highscore` | Best streak achieved |
| `wc26_leaderboard` | Top-10 saved runs |
| `wc26_active` | In-progress game (match order, position, streak) |

To reset everything, run `localStorage.clear()` in the browser console.

---

## 🛠️ Tech Stack

- **HTML5**, **CSS3** (custom properties, grid, keyframe animations)
- **Vanilla JavaScript** (no frameworks or libraries)
- **Google Fonts** — Anton, Barlow, Barlow Condensed, Chakra Petch

---

## ⚠️ Known Limitations

- Flag emojis rely on system font support. On some Windows setups, the England flag (a subdivision flag) may render as a plain black flag.
- The leaderboard is stored per browser — it is local, not global.
- Google Fonts load from a CDN, so typography falls back to system fonts when offline.

---

## 🔭 Roadmap

- [ ] Add Semifinal and Final results as they are played
- [ ] Difficulty modes (e.g. hide stage or venue hints)
- [ ] Share-your-streak card
- [ ] Optional backend for a global leaderboard
- [ ] Sound effects and keyboard controls

---

## 📄 Disclaimer

This is an independent fan project created for a coding challenge. It is not affiliated with, endorsed by, or sponsored by FIFA. Team names and match results are factual information; all other code and design are original.

---

## 👤 Author

**Md Tausif Hussain**
GitHub: [@Md-Tausif-Hussain](https://github.com/Md-Tausif-Hussain)

---

## 📜 License

This project is shared for portfolio and demonstration purposes. All rights reserved.
