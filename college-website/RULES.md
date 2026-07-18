# Project Rules for College Website (HTML & CSS Only)

## 1. General Guidelines
- Use semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, etc.).
- Keep CSS external; avoid inline styles.
- Use a consistent naming convention (kebab-case for files and classes).
- All files must be UTF-8 encoded.
- Indentation: 2 spaces, no tabs.
- No CSS frameworks (e.g., Bootstrap) – write custom CSS only.
- Optimize images for web (use appropriate dimensions and compression).

## 2. File Organization
```
/college-website
│   index.html
│   README.md
│   RULES.md
│   PHASES.md
│   FIRST_PHASE.md
│
└───css
│       style.css
│       responsive.css   (optional for media queries)
│
└───images
│       logo.png
│       banner.jpg
│       ... (other assets)
│
└───assets
        icons/
        docs/
```

## 3. HTML Rules
- Every page must start with `<!DOCTYPE html>`.
- Include `<meta charset="UTF-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
- Use meaningful `alt` text for all images.
- Keep the `<title>` descriptive and unique per page.
- Avoid using `<div>` for structural purposes when a semantic element exists.
- Comments should be used sparingly to explain complex sections.

## 4. CSS Rules
- Use a mobile‑first approach; write base styles then add media queries for larger screens.
- Prefix custom classes with `c-` (e.g., `c-btn`, `c-header`) to avoid conflicts.
- Use CSS variables for colors, fonts, and spacing (defined in `:root`).
- Keep selectors simple; avoid over‑qualification.
- Use `rem`/`em` for font sizes and spacing; use `%` or `vw/vh` for layout where appropriate.
- No `!important` unless absolutely necessary (and document why).
- Organize CSS: reset/base, layout, components, utilities, media queries.

## 5. Color Palette & Typography (defined in CSS)
- Primary Color: #004080 (Dark Blue)
- Secondary Color: #0099CC (Sky Blue)
- Accent Color: #FFCC00 (Golden Yellow)
- Background Color: #F5F5F5 (Light Gray)
- Text Color: #333333 (Dark Gray)
- White: #FFFFFF
- Font Family: 'Helvetica Neue', Helvetica, Arial, sans-serif
- Heading Weights: bold; Body: normal.

## 6. Accessibility
- Ensure sufficient color contrast (WCAG AA minimum).
- Use logical heading order (`<h1>` → `<h2>` → ...).
- Provide skip‑to‑content link.
- Make interactive elements keyboard‑navigable.
- Use `aria-label` where needed.

## 7. Version Control
- Commit early, commit often.
- Write clear commit messages (imperative mood, max 50 chars).
- Do not commit compiled assets (none in this project) or IDE-specific files.

## 8. Testing
- Open the site in at least three modern browsers (Chrome, Firefox, Safari).
- Test responsive behavior on mobile, tablet, and desktop viewports.
- Validate HTML with W3C validator and CSS with CSS validator.

## 9. Deployment
- Export the `college-website` folder as a static site.
- Host on any static web server (GitHub Pages, Netlify, Vercel, or college server).

---
*These rules ensure a clean, maintainable, and accessible static website built solely with HTML and CSS.*