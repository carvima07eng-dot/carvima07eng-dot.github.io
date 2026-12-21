# carvima07eng-dot.github.io

Source of my personal site, published with GitHub Pages at <https://carvima07eng-dot.github.io/>.

Plain HTML and CSS — no frameworks, no build step, no external fonts, no analytics or cookies. The design tokens
(colours, typography, contrast ratios) come from the portfolio identity defined in the workspace's `docs/fase-2/IDENTIDAD.md`.

## Pages

| File | URL | Content |
|---|---|---|
| `index.html` | `/` | Portfolio landing: intro, Carvis, other public projects, stack, about, contact |
| `carvis/index.html` | `/carvis/` | Carvis case study: what it does, safety model, 1.1.0 changes, install, project facts |
| `404.html` | `/404.html` | Not-found page |
| `assets/styles.css` | `/assets/styles.css` | All styles, dark theme, responsive, respects `prefers-reduced-motion` |
| `assets/banner.svg` | `/assets/banner.svg` | Banner shared with the GitHub profile README |
| `assets/favicon.svg` | `/assets/favicon.svg` | Terminal-style favicon |

## Local preview

Open `index.html` directly, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Accessibility notes

- Semantic landmarks (`header`, `nav`, `main`, `footer`), skip link, one `h1` per page.
- Every image has descriptive `alt`; decorative artwork is labelled.
- Text contrast: `#E6EDF3` on `#060A12` is 16.77:1; `#C9D1D9` on `#060A12` is 12.84:1; `#22D3EE` on `#060A12` is 10.96:1; `#8B949E` on `#0B1220` is 6.09:1 (AA); button label `#FFFFFF` on `#1F6FEB` is 4.63:1 (AA).
- Buttons and navigation targets are at least 44 px tall.
- Animations are disabled under `prefers-reduced-motion: reduce`.

## Licence

[MIT](https://github.com/carvima07eng-dot/Carvis/blob/main/LICENSE) © 2026 Carlos Vidal Marín.
