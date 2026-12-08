# Haris Abdul Jabbar — Portfolio

A fast, accessible, single-file personal portfolio. Almost everything (HTML, CSS, JS and icons) lives in **`index.html`**. The only regular external requests are Google Fonts (Space Grotesk, Inter and JetBrains Mono, with system-font fallbacks) and small skill-icon SVGs from jsDelivr.

The live site is [harismughal46.github.io](https://harismughal46.github.io/). GitHub Pages serves this repository from the `main` branch, at the repo root.

```
HarisMughal46.github.io/
├── index.html              # the whole site
├── 404.html
├── robots.txt
├── sitemap.xml
├── og-image.png            # 1200×630 Open Graph / Twitter preview
├── apple-touch-icon.png    # 180×180
├── assets/
│   ├── haris.webp / .jpg   # portrait (plus 400px srcset variants)
│   ├── Haris_Mughal_CV.pdf
│   ├── project-ui/         # project thumbnails
│   └── gallery/            # extra modal screenshots (Job Portal, Traino, StandalonePOS, Nebula)
└── README.md
```

## Features
- Mobile-first, responsive (checked at 390 / 768 / 1024 / 1440 / 1920 px); the project grid is 4 cards per row from 1280px, then 3, 2 and 1
- Light and dark themes follow `prefers-color-scheme` by default; the toggle's choice is saved in `localStorage` (`theme` key)
- Sticky navbar with mobile menu (Esc / outside-click closes it), smooth scrolling, active-section highlighting
- Command palette (Ctrl+K / ⌘K) and a project details modal (Esc, overlay click, and the close button all dismiss it)
- Shareable project links of the form `#project/projexa`
- Entrance animations via `IntersectionObserver`, turned off under `prefers-reduced-motion`
- Accessibility: semantic landmarks, skip link, visible focus rings, ARIA labels, keyboard navigation, WCAG AA contrast in both themes
- SEO: title, description, canonical, Open Graph and Twitter cards, JSON-LD `Person`, `robots.txt`, `sitemap.xml`, and `og-image.png`
- Contact form with client-side validation that opens a pre-filled `mailto:` link (no backend)

## Content
All content is real and lives in `index.html`: LinkedIn (`linkedin.com/in/harismughal-hm4646`), GitHub, email (`CONTACT_EMAIL` in the script too), About, quick facts, skills, certifications, **ten** project cards, and the experience/education timeline.

Current role: full-time **.NET Developer at Synavos Global** (since November 2026, after interning there). The About section and the experience timeline reflect this.

Featured projects: **StandalonePOS**, **Projexa**, **Nebula AI Ops**, and **Traino – Training Aide**. StandalonePOS and Projexa are private repositories, so their cards show a "Private repo" label with no GitHub link. StandalonePOS uses real screenshots of a demo shop (sample data). Traino (the final-year project) links to its public repo, [HarisMughal46/Traino_Training_Aide](https://github.com/HarisMughal46/Traino_Training_Aide), and uses real app screenshots of the home page, course catalog and trainers directory. Older links to `#project/traino-trainee-aide` still open the Traino card.

**Colors and fonts:** edit the CSS variables at the top of `<style>` (`--accent`, `--accent-2`, neutrals, `--font-head`, `--font-body`). The dark theme overrides appear twice (the `prefers-color-scheme` block and `[data-theme="dark"]`), so keep both in sync. Re-check contrast after you change colors.

**Swapping a project image:** replace the file the card points to (for example `assets/project-ui/lumen-chatbot.webp`, 1200×675, webp) and keep the same file name, or edit the `<img src>` and `alt` in the card. Extra modal images go in `assets/gallery/` and are listed in the card's `data-gallery` attribute (`path|caption`, comma separated, no commas inside captions). The code snippet shown in each project's details lives in the card's `<template class="project-snippet">`.

**Adding a project:** copy one `<article class="project-card">` block. Featured cards also use the `featured` class and a "Featured" badge.

## Preview locally
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
(You can also open `index.html` directly in a browser.)

## Deploy

The site is already deployed with **GitHub Pages**: Settings → Pages → Build and deployment, Source: *Deploy from a branch*, `main` / `(root)`. Pushing to `main` updates [https://harismughal46.github.io/](https://harismughal46.github.io/).

Optional hosts, if you ever move it:

### Netlify
- **Drag and drop:** at app.netlify.com go to *Add new site → Deploy manually* and drop this folder.
- **Git:** import the repo. Leave the build command empty and set the publish directory to `.`
- **CLI:** `npx netlify-cli deploy --dir . --prod`

### Vercel
- Import the repo at vercel.com/new. Choose Framework preset **Other**, no build command, output directory `.`
- **CLI:** `npx vercel --prod`

Custom domain: add it in the host's dashboard, then update `canonical`, `og:url` and `og:image`.

## Notes
- The contact form uses `mailto:`, so visitors need an email client configured. For a real inbox-backed form, point the form at a service such as Formspree or Netlify Forms.
- There is no build step. Edit `index.html` and the static assets, then commit.
