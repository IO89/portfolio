# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static HTML/CSS portfolio website for Ivan Osipov showcasing work experience and projects. No build system or package manager is required.

## Development

**Preview the site:**
Simply open `index.html` or `about.html` in a web browser. For live reloading during development, use any static file server:
```bash
python -m http.server 8000
# or
npx serve
```

## Architecture

**Structure:**
- `index.html` - Main page with intro, skills, experience and contact sections
- `about.html` - About page with profile photo and bio
- `styles.css` - All styling with CSS custom properties for theming

**Layout System:**
- Mobile-first responsive design
- Flexbox for navigation and list layouts
- CSS Grid for about page article layout (desktop view)
- Media queries at 800px and 850px breakpoints

**Color Scheme:**
Defined in CSS custom properties at `:root`:
- `--dkblue` (#042940) - primary background
- `--dkgreen` (#005C53) - section backgrounds
- `--green` (#9FC131) - links and accents
- `--ltgreen` (#DBF227) - hover states and highlights
- `--sand` (#D6D58E) - primary text color
- `--black` (#171321) - content boxes

**Typography:**
- Uses Google Fonts (Roboto and Roboto Mono) loaded from CDN
- Local Roboto Mono fonts available in `assets/fonts/`
- CSS variables: `--sans` for body text, `--mono` for code-style elements

**External Dependencies:**
- FontAwesome kit for icons (loaded via CDN)
- Google Fonts API
- No npm packages or build tools required

## Common Updates

**Adding a new role or project:**
Add a new `<h3>`, a `<p class="role-meta">` (title and dates), a `<div class="blackbox">` with a `<ul class="bullets">`, and a `<ul class="tech">` chip list inside `#experience article` in `index.html` (Mamagayo, co-founded, lives there too). Keep it in sync with the resume in `resume/resume.html`.

**Regenerating the resume PDF:**
```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --no-pdf-header-footer --print-to-pdf=resume/ivan-osipov-resume.pdf resume/resume.html
```

**Updating contact info:**
- Email (`ivan.osx@proton.me`) appears in the `#contact` section and footer of both `index.html` and `about.html`. Search for `mailto:`.
- The Resume button in both navigation bars links to `resume/ivan-osipov-resume.pdf`. Regenerate the PDF after editing `resume/resume.html`.
- Page title, meta description, Open Graph tags and JSON-LD `Person` markup live in the `<head>` of `index.html` (about.html has title/meta/OG only). Update them with job title or location changes.

**Years of experience:**
`#years-experience` in `index.html` is computed in the inline script as the current year minus 2018 (first role: Futurice internship, August 2018). The "+" is static text.

**Modifying colors:**
Update CSS custom properties in `styles.css` at `:root` (lines 1-11).
