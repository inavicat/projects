# AGENTS

A minimal static-web demo collection using HTML, CSS, and vanilla JavaScript.

## What this project is

- Self-contained static pages; no build step, no package manager, no backend.
- Pages can be opened directly or served locally for ES module support.
- Key demos:
  - `index.html` — learning hub
  - `treejs.html` — Three.js GitHub visualization
  - `chart.html` — Three.js Bitcoin price chart
  - `mood-diary.html` — mood tracking diary with localStorage
  - `mental-health-landing.html`, `register.html`, `padding-margin-comparison.html`, `ui-com.html` — Bootstrap UI demos

## How to run

- Prefer serving locally.
- Example commands:
  - `python3 -m http.server 8080`
  - `npx serve .`
- Open `http://localhost:8080/index.html`.
- `treejs.html` and `chart.html` need HTTP serving for ES modules.

## Key conventions

- Vanilla JS, Bootstrap 5.3, and Three.js 0.170.
- Dependencies loaded from CDNs.
- Keep pages lightweight and self-contained.
- Preserve Thai UI copy unless a translation request is explicit.
- For UI updates, favor a neutral minimal palette and avoid purple tones.

## Design system (from `register.html`)

### Color palette

- **Brand (Cyan/Teal)**: #06b6d4 (primary), #0891b2 (darker)
- **Neutral (Slate)**: #64748b, #94a3b8 (accents, secondary)
- **Semantic**: #10b981 (success), #ef4444 (danger)
- **Surface**: #ffffff (surface), #f1f5f9 (background)
- Gradients: 2–3 brand colors blended; no purple tones

### Visual effects

- **Glassmorphism**: `backdrop-filter: blur()` + `rgba(255, 255, 255, 0.16–0.18)`
- **Shadows**: Subtle (0 1px 2px) → medium (0 8px 30px) → large (0 30px 60px)
- **Transitions**: 0.2–0.3s ease; smooth scroll behavior
- **Animations**: Keyframe pop effect for success messages

### Spacing & dimensions

- **Padding**: 14–48px (forms: 12–14px; sections: 28–48px)
- **Gaps**: 10–18px (grids, flex layouts)
- **Border-radius**: 12px (inputs), 18px (cards), 28px (containers)
- **Typography**: Bold (700–800) for headings; 14–24px sizes

## What agents should do first

- Use `README.md` for context.
- Treat each HTML page as an independent demo.
- For new UI: match `register.html` color/shadow/spacing patterns.
- Verify browser compatibility and local server behavior for module scripts.

## Notes for fixes

- Test `treejs.html` and `chart.html` over HTTP with Three.js.
- Follow existing Bootstrap layouts and utility classes.
- Ensure new pages use cyan/teal + slate palette; avoid purple.
- Do not introduce a build system unless asked.
