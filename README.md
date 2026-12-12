# CatChess — Noir Edition

Link: [CatChess](https://catchess-p0g3.onrender.com/)

CatChess is a chess-inspired tactical board game featuring unique cat characters, alternative movement mechanics, strategic resource collection, and a built-in computer opponent.

The project is part of the Pyon educational prototype and aims to provide a comfortable and engaging experience while encouraging logical and strategic thinking.

## Features

- 6 × 6 tactical board.
- Two teams with six cats each.
- Four unique piece types: Vanguard, Guard, King, and Queen (Hybrid).
- Custom movement and attack mechanics.
- Zones of control and movement obstruction.
- Cumulative hits and temporary stun mechanics.
- King–Guard swapping.
- Fish collection and score-based victory conditions.
- Maximum of 20 rounds per game.
- Local two-player mode.
- Three AI difficulty levels.
- White and Black team selection.
- English and Russian interfaces.
- Interactive movement diagrams and bilingual game rules.
- Responsive Noir-style interface.
- Programmatically rendered SVG characters and game assets.

## AI Engine

The built-in computer opponent uses:

- Minimax / Negamax search.
- Alpha-beta pruning.
- Iterative deepening.
- Move ordering.
- Heuristic position evaluation.
- Time-limited search.

The AI engine runs entirely in the browser and does not rely on external chess engines, machine learning services, or APIs.

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- SVG
- CSS Grid
- DOM API
- Performance API

## Dependencies

The project is self-contained and has no external runtime dependencies.

- No third-party JavaScript libraries or frameworks.
- No external chess engines.
- No external APIs or CDN resources.
- No external image assets.
- No bundled font files.
- No backend server required.

All character graphics and game assets are rendered using embedded SVG and CSS.

Georgia and generic system font families are referenced as locally available fonts. No font files are distributed with the project.

## Getting Started

Open `index.html` in a modern web browser.

No installation, additional packages, build tools, or API keys are required.

## Development

**Project Creator & Developer:** Niko

## License

This project is licensed under the MIT License.

Commercial and non-commercial use, modification, and redistribution are permitted under the terms described in the [LICENSE](LICENSE) file.

Copyright (c) 2026 Niko.
