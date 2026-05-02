# Derby Draw

A small static web app for randomly drawing Kentucky Derby horses among a group of friends. Built for the 2026 (152nd) Kentucky Derby.

## Run it

Open `index.html` in a browser. There is no build step.

## Deploy it

Push this repo to GitHub and turn on Pages (Settings → Pages → "Deploy from a branch" → `main` / root). Or drop the folder onto Netlify. There are no dependencies to install.

## Stack

Vanilla HTML, CSS, and JavaScript. Google Fonts (Cinzel, Cormorant Garamond, Lora). All other assets — images, scene illustration, fence pattern — are inlined into the single HTML file.

## How a draw works

You add player names. When you click "Draw the Field," the app shuffles the 19 horses and deals them round-robin to the (also shuffled) player list. With 4 players, each gets 4–5 horses. With 19 players, each gets exactly one. The cap is 19 players (one per horse).
