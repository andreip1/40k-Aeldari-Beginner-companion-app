# 40K Aeldari Beginner Companion App

A single-page companion app for Warhammer 40,000 10th Edition, built for the **Aeldari Aspect Host Strike Force (2,000 pts)**.

Designed to reduce cognitive load for new players by tracking game state, guiding you through each phase, and keeping your army's rules at your fingertips.

## Features

- **Phase Tracker** — Step-by-step checklists for all 5 phases (Command, Movement, Shooting, Charge, Fight) with Aeldari-specific reminders highlighted
- **Strands of Fate Dice** — Roll, select which to keep, and tap to use them during the round
- **Full Army Roster** — All 20 units with expandable stat blocks, weapon profiles, and ability descriptions
- **Wound Tracking** — Visual health bars with quick -1/+1/Kill Model/Full Heal buttons per unit
- **Battle-shock Tracking** — Toggle battle-shocked status on any unit
- **CP & VP Counters** — Track Command Points and Victory Points for both players
- **Turn & Round Management** — Your Turn / Opponent Turn toggle with automatic round advancement
- **Quick Reference** — Wound roll table, core stratagems, and Aeldari-specific reminders
- **Auto-save** — Game state persists in localStorage across browser refreshes

## Army List

Aeldari Aspect Host Strike Force — 2,000 Points

| Unit | Points | Role |
|------|--------|------|
| Farseer | 70 | Character / Psyker |
| Fuegan (Warlord) | 120 | Phoenix Lord |
| Jain Zar | 120 | Phoenix Lord |
| Lhykhis | 135 | Phoenix Lord |
| Maugan Ra | 100 | Phoenix Lord |
| Spiritseer | 65 | Character / Psyker |
| Guardian Defenders (10+1) | 100 | Battleline |
| Wave Serpent | 125 | Transport |
| Dark Reapers (5) | 90 | Aspect Warriors |
| Fire Dragons A (5) | 120 | Aspect Warriors |
| Fire Dragons B (5) | 120 | Aspect Warriors |
| Howling Banshees (5) | 95 | Aspect Warriors |
| Rangers (5) | 55 | Infantry |
| Striking Scorpions A (5) | 85 | Aspect Warriors |
| Striking Scorpions B (5) | 85 | Aspect Warriors |
| Warp Spiders A (5) | 105 | Aspect Warriors |
| Warp Spiders B (5) | 105 | Aspect Warriors |
| Windriders A (3) | 80 | Mounted |
| Windriders B (3) | 80 | Mounted |
| Wraithlord | 140 | Monster |

## Usage

Open `index.html` in any modern browser. No build step, no dependencies to install — everything loads from CDN on first open.

**Recommended:** Use on a tablet (iPad) at the game table for the best experience.

### At the start of a game
1. Hit **Reset** to clear any previous game state
2. Roll **Strands of Fate** at the start of each battle round
3. Follow the phase checklists — they'll remind you what to do and in what order
4. Tap unit cards to expand stats and track wounds as the game progresses

## Tech Stack

- **Alpine.js** — Lightweight reactivity (loaded via CDN)
- **Tailwind CSS** — Utility-first styling (loaded via CDN)
- **localStorage** — Game state persistence
- Zero build tools, zero dependencies to install

## Note on Stats

Unit stats are approximate for 10th Edition. Always verify against your official datasheet cards, especially for newer releases like Lhykhis.

## License

MIT
