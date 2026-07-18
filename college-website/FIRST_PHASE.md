# First Phase – Foundation & Core Pages (Current Sprint)

## Goal
Deliver a fully functional, responsive website skeleton containing the core pages:
- Home
- About
- Academics
- Admissions
- Contact (basic form placeholder)
All pages share a common header and footer, use CSS variables for theming, and are mobile‑first.

## Tasks & Sub‑tasks

### 1. Project Setup
- [ ] Initialize Git repository (`git init`).
- [ ] Create `.gitignore` (ignore OS files, IDE folders).
- [ ] Add `README.md`, `RULES.md`, `PHASES.md`.
- [ ] Create folder structure:
```
/css
   style.css
/assets
   /images
   /icons
/css
index.html
about.html
academics.html
admissions.html
contact.html
```

### 2. Base Styles & Variables
- [ ] Create `css/style.css` with:
  - CSS custom properties (--primary, --secondary, --bg-light, --text-dark, --font-base, --font-heading, --gap, --radius, --transition).
  - Reset/normalize (optional: use a minimal reset).
  - Base typography for `body`, headings (`h1--h6`), paragraphs, links.
  - Layout helpers: `.container`, `.row`, `.col-*` (simple flex or grid).
  - Component styles: button, card, navbar, footer.
  - Media queries for breakpoints: 600px, 900px.
- [ ] Verify CSS variables are used throughout.

### 3. Header & Footer (Partial Includes – we will duplicate for now)
- [ ] Header (`<header>`):
    - Logo area (placeholder image or text).
    - Navigation menu (`<nav>`) with unordered list linking to all pages.
    - Mobile hamburger (checkbox hack) – pure CSS toggle.
- [ ] Footer (`<footer>`):
    - College address, phone, email.
    - Social media icons (placeholder).
    - Copyright line.

### 4. Home Page (`index.html`)
- [ ] Hero section:
    - Background image (use placeholder from assets).
    - Overlay text: college name, tagline, primary CTA button (e.g., "Apply Now").
- [ ] Highlights section (3‑column):
    - Icon + heading + short text for Academics, Admissions, Campus Life.
- [ ] About / Welcome snippet:
    - Brief paragraph about the college.
- [ ] Testimonials area:
    - Two quote blocks with avatar images (static).
- [ ] Call‑to‑action banner at bottom (optional).

### 5. About Page (`about.html`)
- [ ] Page header with title "About Us".
- [ ] History timeline (simple definition list or cards).
- [ ] Mission & Vision statements (styled as callout boxes).
- [ ] Leadership/Administration section (photos + names/titles in a grid).
- [ ] Facilities overview (icons + text).

### 6. Academics Page (`academics.html`)
- [ ] Page header "Academic Programs".
- [ ] Filter tabs (optional) for Faculties – for now static list.
- [ ] Faculty cards:
    - Faculty name, icon, list of programs offered.
- [ ] Clicking a card could link to a placeholder program detail page (later).

### 7. Admissions Page (`admissions.html`)
- [ ] Page header "Admissions".
- [ ] Step‑by‑step process (numbered list with icons).
- [ ] Requirements checklist.
- [ ] Downloadable forms (links to PDF placeholders).
- [ ] Contact Admissions office info.

### 8. Contact Page (`contact.html`)
- [ ] Page header "Contact Us".
- [ ] Simple form:
    - Name, Email, Subject, Message (textarea).
    - Submit button (action="#").
    - No backend – just client‑side validation via HTML5 attributes.
- [ ] Map embed (iframe placeholder) and contact details (phone, email, address).
- [ ] Office hours.

### 9. Responsiveness & Testing
- [ ] Test each page at widths: 320px, 480px, 600px, 768px, 900px, 1200px.
- [ ] Adjust layout with media queries; ensure nav hamburger works.
- [ ] Verify all links navigate to correct pages.
- [ ] Run HTML validator (W3C) on each file.
- [ ] Run CSS validator (W3C) on stylesheet.
- [ ] Check color contrast using WebAIM contrast checker (minimum AA for normal text).

### 10. Documentation & Review
- [ ] Update `README.md` with summary of completed phase and how to run locally.
- [ ] Ensure `RULES.md` and `PHASES.md` reflect current status.
- [ ] Conduct a short internal review (self‑review) and note any issues for Phase 2.

## Definition of Done (DoD)
- All five core pages are present and linked via the navigation bar.
- Shared header/footer are consistent across pages.
- Layout is responsive and passes visual inspection on mobile/tablet/desktop.
- HTML & CSS are valid (no errors reported by validators).
- No console errors in browser dev tools.
- Code is committed to Git with meaningful commit messages.
- `README.md` explains how to view the site locally (open any .html file or use a simple server).

## Optional Enhancements (to consider in Phase 2)
- CSS animation for fade‑in on scroll using `@keyframes` and `scroll-behavior`.
- Create a reusable modal for form confirmation.
- Add a news/blog listing page.
- Implement a simple lightbox for the gallery.

--- 

*When the above checklist is complete, mark this phase as done and proceed to Phase 2 (Enhancement & Extras).*