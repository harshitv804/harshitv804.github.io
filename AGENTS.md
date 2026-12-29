# Repository Guide (`harshitv804.github.io`)

Personal portfolio and static site for Harshit V, hosted on GitHub Pages (`https://harshitv804.github.io/`). Plain HTML, CSS, and minimal vanilla JavaScript with no build step or bundler.

## Directory Structure

```text
.
├── index.html                  # Main single-page portfolio (Hero, Skills, Experience, Projects, Links)
├── styles.css                  # Stylesheet for index.html
├── resume/
│   ├── index.html              # Embedded Google Docs resume viewer (/resume/)
│   └── styles.css              # Stylesheet for resume/index.html
├── story2ai/
│   ├── index.html              # Full-viewport PDF viewer for Story2AI example (/story2ai/)
│   └── styles.css              # Stylesheet for story2ai/index.html
├── assets/
│   └── story2ai_example/
│       └── metamorphosis.pdf   # Sample PDF embedded by story2ai/index.html
└── AGENTS.md                   # This file
```

## Architecture & Conventions

- **Zero build system**: Every page is plain static HTML + an accompanying `styles.css` in the same directory. Keep all CSS in separate `.css` files rather than inline `<style>` blocks.
- **Single-page portfolio**: `index.html` is intentionally a single page with anchor navigation (`#about`, `#skills`, `#experience`, `#projects`, `#links`, plus `resume/`) in a sticky right-hand sidebar (`.side-nav`) that collapses to the top on viewports `<= 640px`.
- **External project links**: Project cards and the "View all" / "More projects" links point directly to GitHub (`https://github.com/harshitv804`) rather than separate local project pages.
- **Live GitHub stars**: A small inline script in `index.html` refreshes `.star-count` values from the public GitHub API (`https://api.github.com/users/harshitv804/repos?per_page=100`), falling back cleanly to the static numbers baked into the HTML.
- **Resume route**: Resume links on `index.html` point to `resume/`, which embeds the published Google Doc via an `<iframe>` alongside the shared `.side-nav` menu.
- **Copy style**: Avoid em dashes (`—`) in page copy.

## Design Tokens (`styles.css`)

- Background: `#fafaf9` (`--bg`)
- Primary text: `#1c1917` (`--text`)
- Secondary text: `#78716c` (`--text-muted`)
- Light metadata text: `#a8a29e` (`--text-light`)
- Borders / hairlines: `#cfcbc5` (`--border`), hover border `#a8a29e`
- Fonts: `Inter` (`--font-sans`) for body/headings and `JetBrains Mono` (`--font-mono`) for section labels, dates, tags, pills, nav links, and project metadata (loaded via Google Fonts).
- Icons: Monochrome inline SVGs (`15x15`, `opacity: 0.7`, `1` on hover) used consistently across `.hero-links`, `#skills .skills-row`, and `#links .links-row`.

## Local Preview & Deployment

- **Preview locally**: Open `index.html` directly or serve the repo root with any static server (e.g. `python -m http.server 8000`).
- **Deploy**: Pushing to the default branch publishes directly to GitHub Pages.
