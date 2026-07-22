# Omid Mahdizadeh — Portfolio

A small, static personal portfolio site. No frameworks, no build step — just
plain HTML and one shared CSS file. It can be published with GitHub Pages
directly from the repository root.

## Pages

| File             | Purpose                                                        |
| ---------------- | -------------------------------------------------------------- |
| `index.html`     | **Home** — introduction (based on the resume).                 |
| `projects.html`  | **Projects** — showcases the standalone project(s).            |
| `resume.html`    | **Resume** — the full resume, with a "Print / Save PDF" button.|
| `open-sign.html` | Standalone project artifact ("Open Sign"). Keeps its own style.|
| `styles.css`     | Shared styling for the portfolio pages (design-bible based).   |

The three portfolio pages (Home, Projects, Resume) share `styles.css` so they
feel like one cohesive site. `open-sign.html` is intentionally **not** styled
with `styles.css` — it is a standalone artifact and keeps its own design.

## Design

Styling follows the BMZ Design Bible: a strict monochrome-plus-metallic
palette (obsidian, graphite, steel, alabaster, fog, and a single champagne
accent), Bodoni Moda / Archivo / JetBrains Mono type, an 8px spacing grid,
sharp geometry (zero border-radius), and 1px hairlines instead of shadows.

## Publishing with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the branch and the `/ (root)` folder, then **Save**.

GitHub Pages serves `index.html` as the home page automatically. No build
tools or dependencies are required.

## Editing

Everything is plain HTML/CSS you can open in any browser by double-clicking
`index.html`. To change colors or spacing, edit the variables at the top of
`styles.css`.
