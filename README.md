# GRAND SMASH • Piano Demolition Parody Website

A darkly elegant, fully functional single-page parody website for **Grand Smash** — America's premier (fictional) professional piano demolition service.

## Features

- **Strong parody tone**: Straight-faced luxury service copy applied to the ridiculous act of piano smashing.
- **Interactive Virtual Piano Smasher**: Click or use keyboard (A–K + black keys) to smash keys with real audio destruction sounds, flying splinters, and particle effects.
- **Instant Quote Calculator**: Live-updating price estimator with realistic add-ons.
- **Complete booking flow**: Modal form → beautiful Certificate of Demolition with confetti celebration.
- **Gallery lightbox** with client stories and absurd quotes.
- **Smooth interactions**: FAQ accordion, package quick-select, "Smash Everything" button, hidden easter eggs.
- **Fully responsive** and mobile-friendly.
- **Zero dependencies** beyond CDN (Tailwind + Font Awesome). Works by double-clicking the HTML file.

## How to View

1. Open the folder `grand-smash`
2. Double-click `index.html`
3. Or run a local server for the best experience:

```powershell
# From inside the grand-smash folder
npx serve .
# or
python -m http.server 8000
```

Then visit http://localhost:8000

## Easter Eggs

- Type the word `smash` anywhere on the page → triggers a full piano destruction.
- Press `?` → jumps to the quote calculator.
- Keyboard piano support: A S D F G H J K (white) + W E T Y U (black).
- "R" resets the virtual piano.

## Tech

- Single-file architecture (`index.html`)
- Tailwind CSS (Play CDN)
- Font Awesome 6
- Vanilla JS + Web Audio API (no external audio files)
- Custom CSS animations for splinters, modals, and confetti

## Disclaimer

This is 100% parody. Do not smash real pianos. Grand Smash is not a real company (yet).

---

Built with Grok • 2026
