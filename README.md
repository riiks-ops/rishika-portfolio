# Rishika — Founder's Office Portfolio

Personal portfolio positioned for **Founder's Office / Chief of Staff / Strategy & Business Operations** roles.

## Structure

- `index.html` — the entire site: content, styles and scripts in one file. No build step, no dependencies beyond Google Fonts.
- `assets/resume.pdf` — the resume the "Download resume" links serve. Replace this file to publish a new version.
- `portfolio.json` — the structured source of truth the site content was built from. Keep it in sync when you change `index.html`, so future edits stay grounded in the resume.

## Update it

1. Edit `index.html` (or `portfolio.json`, then reflect the change in `index.html`).
2. Replace `assets/resume.pdf` when the resume changes.
3. Commit and push to `main` — GitHub Pages rebuilds automatically.

## Rules this site follows

- Only facts from the resume: no invented numbers, employers, projects or testimonials.
- Every number on the page can be traced to `assets/resume.pdf`.
