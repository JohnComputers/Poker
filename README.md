# The Velvet Spade — Texas Hold'em

A self-contained, hyper-realistic No-Limit Texas Hold'em poker game playable in any modern browser. Single HTML file. Zero dependencies. Drops straight onto GitHub Pages.

## Features

- **Full Texas Hold'em rules**: blinds, preflop / flop / turn / river / showdown, side pots for all-ins, proper betting round resolution with min-raise tracking.
- **7-card hand evaluator** scoring every category from high card through royal flush, with correct kicker comparison and the A-2-3-4-5 wheel straight.
- **Four AI opponents**, each with a different personality (aggression, tightness, bluff frequency). They evaluate their actual hand strength postflop, weigh pot odds, and occasionally bluff.
- **Realistic clay-style chips**: 6 denominations ($1 / $5 / $25 / $100 / $500 / $1000), with edge-spot detailing rendered in pure CSS, and chip stacks that grow visibly as bets and pots build.
- **Hand-painted felt and wood-grain rail** rendered with layered gradients and SVG noise — no images required.
- **Saved progress**: bankroll, hands played, biggest pot won, and best hand ever achieved persist in `localStorage`.
- **Three buy-in tiers** ($2k / $10k / $50k).

## Deploy to GitHub Pages

1. Create a new GitHub repository (public).
2. Drop `index.html` (and optionally this `README.md`) into the repo root.
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)`**.
4. Wait ~30 seconds. Your site is live at `https://<your-username>.github.io/<repo-name>/`.

That's it — no build step, no framework, no package.json.

## Run locally

Just open `index.html` directly in your browser, or serve it with anything:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Controls

- **Fold / Check / Call** — standard.
- **Raise slider** — drag to size, or click `½ Pot` / `Pot` for quick presets.
- **All In** — shoves your full stack.
- The action panel only appears when it's your turn; AI moves play out automatically.

## Tech

- Vanilla HTML / CSS / JS in one file (~67 KB).
- Two Google Fonts loaded for the table aesthetic (Cormorant Garamond + Outfit + JetBrains Mono).
- No external libraries, no API keys, no build tools.

## License

Do whatever you want with it. Have fun.
