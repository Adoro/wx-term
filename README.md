# WX-TERM

A weather app that looks like an old-school green-screen terminal.
Live data from [Open-Meteo](https://open-meteo.com/) (free, no API key).

**Live:** https://adoro.github.io/wx-term/

## Commands

| Command | What it does |
| --- | --- |
| `weather <city>` or just `<city>` | Current conditions, hourly rain for the next 12 hours, 5-day outlook |
| `weather here` | Use your device's GPS and show the nearest town (falls back to an approximate network location) |
| `again` | Refresh the last city |
| `units` | Toggle Celsius / Fahrenheit |
| `theme` | Cycle phosphor colour: green, amber, white |
| `history` | Previous commands (arrow keys also work) |
| `clear` | Clear the screen |

## Install on Android

Open the live link in Chrome, then menu → **Add to Home screen** / **Install app**.

## Develop

It's a single `index.html` with no build step. Pushing to `main` deploys via GitHub Actions.
