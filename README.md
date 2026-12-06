# CCCS 101 Personal Portfolio — Glaze Khirsten Lavapie

A professional **single-page scrolling portfolio** built with semantic HTML5 and a single design-token stylesheet (`css/style.css`), combining an editorial notebook aesthetic with smooth scroll-reveal motion and a live ambient botanical background.

## Student Information

- **Name:** Glaze Khirsten Lavapie
- **Program:** BS Computer Science — Camarines Sur Polytechnic Colleges (CSPC)
- **Section:** *(Update with your CCCS 101 section, e.g., BSCS 1A)*
- **Repository URL:** [https://github.com/cerisedev/cccs101-portfolio](https://github.com/cerisedev/cccs101-portfolio)
- **Live Site URL (GitHub Pages):** [https://cerisedev.github.io/cccs101-portfolio/](https://cerisedev.github.io/cccs101-portfolio/)

---

## Repository Structure

```text
cccs101-portfolio/
├── index.html          # Unified single-page scrolling portfolio (all sections + smooth anchor nav)
├── css/
│   └── style.css       # The ONE external stylesheet, with CSS design tokens at the top
├── assets/
│   └── images/         # Web-ready images (.webp, .jpg, .png, or .svg)
├── .gitignore
└── README.md
```

### Sections in `index.html`

1. **Hero (`#top`)** — Counter-tilted double-framed poster card, floating badges, medallions, and primary CTAs.
2. **About (`#about`)** — Tilted polaroids, biography, and focus area pills.
3. **Work & Roles (`#work`)** — JPCS – CSPC Creatives, Software & AI Builds, and PAMANA Editorial roles.
4. **Featured Projects (`#projects`)** — Curated artifact gallery across Web, Python/AI, PubMat, and Editorial work.
5. **Skills Toolkit (`#skills`)** — Engineering, Python, AI, graphic design, PubMat, and writing skills.
6. **Certifications & Affiliations (`#credentials`)** — SFA Volunteer, WIP Python/AI tracks, JPCS, and PAMANA.
7. **Domains & Local Need (`#domains`)** — Applied fields, emerging technologies, and Camarines Sur / Bicol local impact.
8. **Reflections (`#reflections`)** — Computing ethics, digital citizenship, personal growth, and editorial pull-quote.
9. **Contact (`#contact`)** — Direct contact details and accessible message form.

---

## Design System & Animations

All visual styling lives in **[css/style.css](css/style.css)** with `:root` design tokens at the top:

- **Palette:** Warm notebook paper (`#FFF8F7`), ink (`#27171A`), lotus blossom (`#FF4D81`), butter yellow (`#FACC15`), deep indigo (`#463CDD`), and primary crimson (`#B0004A`).
- **Live Ambient Botanical Background:** Non-interactive (`pointer-events: none`) inline SVG lotus blossoms, daisies, drifting petals, and editorial sparkles animated with GPU-friendly CSS keyframes.
- **Panoramic Scroll Animations:**
  - Counter-scrolling butter-yellow and ink editorial ribbons driven by vertical scroll via `requestAnimationFrame` (`translate3d`).
  - A 3-layer parallax SVG **Camarines Sur / Bicol Botanical Horizon** panorama gliding at independent depths between Credentials and Domains.
  - A panoramic watermark track behind Featured Projects paired with directional left/right card reveals (`reveal-left` / `reveal-right`).
- **Scroll Experience:** Top reading-progress bar, IntersectionObserver scroll-reveal transitions, sticky header with live active-section highlighting, and `scroll-margin-top` offset for clean anchor jumps.
- **Accessibility:** Skip link, semantic landmarks, WCAG AA contrast, responsive down to `320px`, and full `@media (prefers-reduced-motion: reduce)` support.

---

## Replacing Placeholder Images Later

Web-ready SVG placeholders are included in `assets/images/`. Drop your real `.webp`, `.jpg`, or `.png` images into `assets/images/` and update the matching `<img>` tags in `index.html`:

| Placeholder File | Section | Suggested Replacement |
| :--- | :--- | :--- |
| `assets/images/placeholder-workspace.svg` | `#about` (left polaroid) | Portrait or coding workspace photo (`1:1`) |
| `assets/images/placeholder-creatives.svg` | `#about` (right polaroid) | Creative / campus / JPCS photo (`1:1`) |
| `assets/images/placeholder-ai-project.svg` | `#projects` | Software, web, or Python/AI project screenshot (`16:9`) |
| `assets/images/placeholder-editorial.svg` | `#projects` | JPCS PubMat or PAMANA publication visual (`16:9`) |

---

## Local Preview

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
