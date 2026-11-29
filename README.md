# The Cowboys Misery Index

A single-page, zero-dependency web app that tries to quantify how miserable it has been to be a Dallas Cowboys fan from 2000 through 2025.

- **Six custom metrics**: expectation gap, purgatory, cliff games, false hope, playoff crush, and a hand-scored heartbreak ledger (stakes, collapse, rivalry, agony; reweightable with sliders).
- **26-entry ledger** of games and events with sourced scores and dates.
- **Comparisons**: Super Bowl titles since 2000, NFC East conference-title games, and a cross-sport (NFL/MLB/NBA/NHL) title-drought chart.
- **Personal calculator**: pick the year you became a fan.

## Run it
Open `index.html` in a browser. No build step. Data lives at the top of the `<script>` block.

## Methodology and limits
See the "Methodology" section in the app. Ledger sub-scores are editorial judgments; facts are sourced in the app's "Data sources" section. Preseason expectation is a regression proxy (0.6 x last year's wins + 0.4 x 8), not betting lines. The 2026 season is in progress and excluded.

## License
MIT
