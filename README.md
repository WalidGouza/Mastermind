# Mastermind

A phone-friendly Mastermind game. Tap a peg slot to select it, then tap a
color to place it there. Get black/white feedback, crack the code in
10 tries. Toggle allows/disallows duplicate colors in the secret code
before you start guessing. A colorblind mode swaps in a colorblind-safe
palette and labels every peg with a letter (R/Y/G/B/P/O).

Pure HTML/CSS/JS — no build step, no dependencies.

## Play locally

Just open `index.html` in any browser (double-click it, or `open index.html`
on Mac / `start index.html` on Windows).

## Deploy with GitHub Pages (so you can play on your phone)

1. Create a new repo on GitHub, e.g. `mastermind`.
2. Push this folder to it:
   ```bash
   git init
   git add .
   git commit -m "Mastermind game"
   git branch -M main
   git remote add origin https://github.com/<your-username>/mastermind.git
   git push -u origin main
   ```
3. On GitHub: go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`,
   branch `main`, folder `/ (root)`. Save.
5. Wait a minute, then your game is live at:
   ```
   https://<your-username>.github.io/mastermind/
   ```
6. Open that link on your phone. Optionally use your browser's
   "Add to Home Screen" option so it opens like an app.

## Files

- `index.html` — the entire game (markup, styles, game logic).