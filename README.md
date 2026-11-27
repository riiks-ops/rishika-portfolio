# Rishika — Founder's Office Quest

Portfolio positioned for **Founder's Office / Chief of Staff / Strategy & Business Operations** roles, built as a level-based game experience: **map → level → mission → evidence → unlock → next level**.

## How the site works

- `index.html` — the entire experience: entry screen, career map with 7 levels, level-intro and case-study modals, skill collection drawers, booster modals, animated scoreboard, and the contact quest panel. Single file, no build step, no dependencies beyond Google Fonts.
- `assets/resume.pdf` — the resume every "Resume" button serves. Replace this file to publish a new version.
- `portfolio.json` — the structured source of truth the content was built from. Keep it in sync when changing `index.html`, so future edits stay grounded in the resume.

## Update it

1. Edit `index.html` (and `portfolio.json` if the facts change).
2. Replace `assets/resume.pdf` when the resume changes.
3. Commit and push to `main` — GitHub Pages rebuilds automatically.

## Rules this site follows

- Only facts from the resume: no invented numbers, employers, projects or testimonials.
- Every number on the map, modals and scoreboard traces to `assets/resume.pdf`.
- Stars on the map reflect how much evidence exists per chapter — not a performance grade.
