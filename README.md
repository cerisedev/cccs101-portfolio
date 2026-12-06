# CCCS 101 Personal Portfolio — Glaze Khirsten Lavapie

A six-page static portfolio built with semantic HTML5 and a single design-token stylesheet (`css/style.css`), combining an editorial notebook aesthetic with subtle, GPU-accelerated ambient botanical animations.

## Student Information

- **Name:** Glaze Khirsten Lavapie
- **Program:** BS Computer Science — Camarines Sur Polytechnic Colleges (CSPC)
- **Section:** *(Update with your CCCS 101 section, e.g., BSCS 1A)*
- **Repository URL:** [https://github.com/cerisedev/cccs101-portfolio](https://github.com/cerisedev/cccs101-portfolio)
- **Live Site URL (GitHub Pages):** [https://cerisedev.github.io/cccs101-portfolio/](https://cerisedev.github.io/cccs101-portfolio/)

---

## Site Structure & Page List

```text
cccs101-portfolio/
├── index.html          # Home — Hero poster card, bio snapshot, work highlights, chapter links
├── about.html          # About — Tilted polaroids, full bio, skills toolkit, certs & affiliations
├── projects.html       # Projects — Curated artifact gallery (Web, Python/AI, JPCS PubMat, PAMANA)
├── domains.html        # Domains — Applied fields, emerging technologies, and local Bicol/CSPC need
├── reflections.html    # Reflections — Computing ethics, digital citizenship, and personal growth
├── contact.html        # Contact — Direct details, collaboration areas, and accessible contact form
├── css/
│   └── style.css       # The ONE external stylesheet, with CSS design tokens at the top
├── assets/
│   └── images/         # Web-ready images (.webp, .jpg, .png, or .svg)
├── .gitignore
└── README.md
```

---

## Design System & Animations

All visual styling lives in **[css/style.css](css/style.css)** with `:root` design tokens defined at the top of the file:

- **Palette:** Warm notebook paper (`#FFF8F7`), ink (`#27171A`), lotus blossom (`#FF4D81`), butter yellow (`#FACC15`), deep indigo (`#463CDD`), and primary crimson (`#B0004A`).
- **Typography:** `Archivo Black` (poster display), `Red Hat Text` (headings & body), `Spline Sans Mono` (labels & badges), and `Pacifico` (handwritten accents).
- **Live Ambient Botanical Background:** Non-interactive (`pointer-events: none`) inline SVG lotus blossoms, daisies, drifting petals, and editorial sparkles animated purely with CSS `transform` and `opacity` keyframes.
- **Micro-Interactions:** Staggered hero entrances, tactile neo-brutalist card lift shadows, hovering polaroids that straighten on focus/hover, and floating hero medallions.
- **Accessibility & Performance:**
  - Skip-to-content link, semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), and `aria-current="page"` navigation states.
  - Visible `:focus-visible` outlines and WCAG AA contrast ratios.
  - Mobile-first responsive layout tested down to `320px`, `375px`, and `1280px`.
  - Full `@media (prefers-reduced-motion: reduce)` support that disables ambient motion for sensitive users.

---

## Replacing Placeholder Images Later

Web-ready SVG placeholders are currently included in `assets/images/` so every page validates cleanly out of the box. When you are ready to add your own photos or project screenshots (`.webp`, `.jpg`, or `.png`), place them in `assets/images/` and update the matching `<img>` tags:

| Placeholder File | Used On | Suggested Replacement |
| :--- | :--- | :--- |
| `assets/images/placeholder-workspace.svg` | `index.html`, `about.html` | Portrait or coding workspace photo (square `1:1`) |
| `assets/images/placeholder-creatives.svg` | `index.html`, `about.html` | Creative / campus / JPCS photo (square `1:1`) |
| `assets/images/placeholder-ai-project.svg` | `projects.html` | Software, web, or Python/AI project screenshot (`16:9`) |
| `assets/images/placeholder-editorial.svg` | `projects.html` | JPCS PubMat or PAMANA publication visual (`16:9`) |

---

## Local Preview

Open `index.html` directly in your browser, or run a lightweight local server from the repository root:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
