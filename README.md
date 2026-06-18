# Modern Web Projects

A collection of standalone HTML pages for learning modern front-end development — Bootstrap layout and components, CSS fundamentals, and interactive 3D visualizations with Three.js.

No build step or package manager is required. Each page is self-contained and loads dependencies from CDNs.

## Getting started

Open any `.html` file directly in a browser, or serve the folder locally for the best experience (especially for ES module imports used by the Three.js pages):

```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx, no install)
npx serve .
```

Then visit `http://localhost:8080/index.html`.

**Requirements:** A modern browser and an internet connection (Bootstrap, Three.js, fonts, and images are loaded from CDNs).

## Pages

| File | Description |
|------|-------------|
| [`index.html`](index.html) | **Bootstrap Learning Hub** — interactive reference for typography, display classes, flexbox, buttons, and best practices. Links to featured demo pages. |
| [`mental-health-landing.html`](mental-health-landing.html) | Landing page for a regional mental health center (Thai), with glassmorphism-style layout and Bootstrap 5. |
| [`padding-margin-comparison.html`](padding-margin-comparison.html) | Visual side-by-side comparison of CSS `padding` vs `margin` (Thai labels). |
| [`register.html`](register.html) | Multi-step patient registration form for a healthcare system (Thai UI, Bootstrap + Font Awesome). |
| [`ui-com.html`](ui-com.html) | Bootstrap UI component practice — alerts, cards, badges, buttons, and list groups. |
| [`treejs.html`](treejs.html) | **Learn GitHub Fundamentals** — interactive 3D guide with animated Git branch visualization (Three.js + OrbitControls + bloom post-processing). |
| [`chart.html`](chart.html) | **Bitcoin Today** — live BTC price chart rendered in 3D with animated markers, particles, and a HUD overlay (Three.js + CoinGecko API). |

## Tech stack

- **HTML / CSS / JavaScript** — no frameworks; vanilla JS throughout
- **[Bootstrap 5.3](https://getbootstrap.com/)** — layout, components, and utilities (via jsDelivr CDN)
- **[Three.js 0.170](https://threejs.org/)** — 3D scenes in `treejs.html` and `chart.html` (ES modules via import map)
- **[Bootstrap Icons](https://icons.getbootstrap.com/)** / **[Font Awesome](https://fontawesome.com/)** — icon sets on select pages
- **[Google Fonts](https://fonts.google.com/)** — Sarabun, Noto Sans Thai, and system font stacks

## Project structure

```
projects/
├── index.html                    # Main learning hub (start here)
├── mental-health-landing.html    # Bootstrap landing page demo
├── padding-margin-comparison.html
├── register.html
├── ui-com.html
├── treejs.html                   # Three.js GitHub guide
├── chart.html                    # Three.js Bitcoin chart
└── README.md
```

## Notes

- **`chart.html`** fetches Bitcoin price data from the [CoinGecko API](https://www.coingecko.com/en/api). If the request fails, an error banner is shown in the UI.
- **`treejs.html`** and **`chart.html`** use `type="module"` scripts; serving over `file://` may block module loading in some browsers — use a local HTTP server instead.
- Content on several pages is in **Thai**; code comments and structure are accessible regardless of language.

## License

See the repository owner for licensing terms.
