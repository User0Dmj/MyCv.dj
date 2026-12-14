# Djelti Ilyes — Personal Portfolio

A clean, responsive portfolio website presenting my academic background, technical interests, and selected software projects.

**Live website:** https://user0dmj.github.io/MyCv.dj/

## Design

- Editorial, minimal visual style with a neutral palette.
- Responsive layout for desktop, tablet, and mobile.
- English, Russian, French, and Arabic language options.
- No external JavaScript frameworks, animation libraries, icon packs, or paid APIs.
- Accessible navigation, semantic page sections, and reduced-motion support.

## Content

- Professional introduction and academic background.
- Three featured projects with direct repository links.
- Technologies grouped by practical use.
- GitHub contact link.

## Project structure

```text
.
├── index.html    # Semantic page structure and content
├── style.css     # Responsive visual design
├── script.js     # Language switcher and mobile navigation
├── favicon.svg   # Site icon
└── README.md     # Project documentation
```

## Local preview

No build step is required.

```bash
git clone https://github.com/User0Dmj/MyCv.dj.git
cd MyCv.dj
python3 -m http.server 8000
```

Open http://localhost:8000.

## Deployment

Published with GitHub Pages from the repository's `main` branch.

Live URL: https://user0dmj.github.io/MyCv.dj/

## Customization

- Update project cards and links in `index.html`.
- Adjust visual tokens and breakpoints in `style.css`.
- Add or edit translations in the `translations` object in `script.js`.

---

Maintained by [Djelti Ilyes](https://github.com/User0Dmj).
