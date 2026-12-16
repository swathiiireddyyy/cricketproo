# CricketPro - Tournament Management System

> **Manage Every Ball. Track Every Run.**

A fully client-side cricket tournament management web application powered by **SQL.js** (SQLite compiled to WebAssembly). No backend, no server — everything runs in the browser and persists via `localStorage`.

---

## Live Demo

Open `index.html` directly in any modern browser — no installation required.

---

## Features

| Module | Description |
|---|---|
| **Tournaments** | Create and manage T20 / T10 / ODI tournaments (College, Corporate, School, Community) |
| **Schedule** | View full match schedule with status badges (Upcoming / Live / Completed) |
| **Venues** | Track venue details — location, capacity, and pitch type |
| **Teams** | Register teams with captain, coach, theme colour, and tournament assignment |
| **Players** | Add players with jersey number, role, batting/bowling style, and age |
| **Live Scoring** | Ball-by-ball scoring panel (runs, fours, sixes, wides, no-balls, wickets) |
| **Standings** | Points table with NRR, qualifying / elimination highlights |
| **Notifications** | In-app notification feed for results, reminders, and alerts |
| **Settings** | Factory-reset the database back to seed data |

---

## Database Schema

The app uses an in-browser **SQLite** database (via SQL.js) with the following tables:

```
tournaments      -- Tournament metadata, format, dates, prize pool
venues           -- Ground information
teams            -- Registered teams per tournament
players          -- Player profiles linked to teams
matches          -- Match fixtures and results
innings          -- Innings-level totals
batting_scores   -- Individual batting scorecards
bowling_figures  -- Individual bowling figures
points_table     -- Live standings with NRR
notifications    -- App-wide notification feed
```

---

## Tech Stack

| Technology | Role |
|---|---|
| **HTML5** | Single-file SPA structure |
| **Vanilla CSS** | Pistachio-green theme, CSS custom properties, responsive grid |
| **Vanilla JavaScript** | Routing (hash-based), DOM rendering, modal and toast system |
| **SQL.js 1.10.2** | SQLite compiled to WebAssembly — runs 100% in-browser |
| **Google Fonts — Inter** | UI typography |
| **localStorage** | Persistent database storage (base64-encoded SQLite binary) |

---

## Project Structure

```
sqlproject/
├── index.html        # Entire application (HTML + CSS + JS in one file)
├── README.md         # Project documentation
├── .gitignore        # Git ignore rules
└── LICENSE           # MIT License
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/cricketpro.git
cd cricketpro
```

### 2. Open in a browser

Simply double-click `index.html`, or serve it with any static server:

```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

Then visit http://localhost:8080.

> **Note:** SQL.js loads a `.wasm` file from the Cloudflare CDN, so an internet connection is required on first load.

---

## Seed Data (Included by Default)

On first launch, the app auto-seeds:

- **4 Venues** — Mumbai, Bangalore, Delhi, Chennai
- **4 Tournaments** — IPL Campus Cup (active), Corporate Shield (active), School Trophy (upcoming), Community League (completed)
- **8 Teams** in IPL Campus Cup with squad rosters
- **16 Players** across all teams
- **10 Matches** (6 completed, 1 live, 3 upcoming)
- **Points table** with NRR values

---

## Data Persistence

All data is stored in the browser's `localStorage` key `cricketdb` as a base64-encoded SQLite binary. This means:

- Data persists across page refreshes and browser restarts
- No network calls after initial CDN load
- Data is browser-local (not shared across devices)
- Clearing browser storage will reset the app to seed data

Use **Settings → Factory Reset Database** to manually reset to seed data.

---

## Navigation (Hash Router)

| URL Hash | Page |
|---|---|
| `#/` | Landing / Hero page |
| `#/dashboard` | Dashboard with stats |
| `#/tournaments` | Tournament list |
| `#/schedule` | Match schedule |
| `#/venues` | Venue directory |
| `#/teams` | Team cards |
| `#/players` | Player table |
| `#/match/m7` | Live match scoring |
| `#/standings` | Points table |
| `#/notifications` | Notification feed |
| `#/settings` | DB settings |

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## License

This project is licensed under the **MIT License** — see LICENSE for details.

---

Made with love | Built for cricket lovers everywhere...
