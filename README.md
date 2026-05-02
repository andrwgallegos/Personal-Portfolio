# Personal Portfolio · Andrew Gallegos Garcia

Live site: **https://andrwgallegos.github.io/Personal-Portfolio/**

A static portfolio built with vanilla HTML, CSS, and JavaScript. No build step, no framework.

## Structure

```
.
├── index.html          # Homepage: hero, featured case study, work grid, about, contact
├── case-study.html     # TravelWebsite redesign case study (full narrative)
├── style.css           # Editorial-minimal design system, light + dark mode
├── script.js           # Sticky header, mobile menu, scroll-triggered reveals
├── images/
│   └── case-study/     # All case study visuals (sketches → wireframes → prototype)
└── README.md
```

## Local preview

Any static server will do. Easiest options:

```bash
# Python
python3 -m http.server 8080

# Node (one-liner)
npx serve .
```

Then open `http://localhost:8080`.

## Deployment to GitHub Pages

This repo is configured to publish from the `main` branch root.

1. Push to `main` on `andrwgallegos/Personal-Portfolio`.
2. In repo **Settings → Pages**, set **Source** to "Deploy from a branch," **Branch** to `main`, **Folder** to `/ (root)`.
3. Wait ~30s for the green check on the Pages build.
4. Live at: `https://andrwgallegos.github.io/Personal-Portfolio/`

## Design notes

- **Type**: Fraunces (display, serif) + Inter Tight (body, sans) + JetBrains Mono (labels). Loaded from Google Fonts with `preconnect`.
- **Color**: Warm off-white over near-black, single burnt-sienna accent. Native dark mode via `prefers-color-scheme`.
- **Motion**: Restrained. One staggered hero reveal on load + a single scroll-triggered fade for sections, figures, and cards. All motion respects `prefers-reduced-motion`.
- **Accessibility**: Skip link, semantic landmarks, visible focus, reduced-motion respect, color-contrast ≥ AA.

## Images

Case-study visuals live in `images/case-study/`. They were extracted from the assignment documents I produced for ITIS 4180 (sketches, wireframes, prototype screenshots). Filenames are prefixed by phase (`03-sketch-*`, `05-wireframe-*`, `06-revision-*`, `07-prototype-*`).

## License

© 2026 Andrew Gallegos Garcia. Code is MIT; content (case study text, screenshots) is mine.
