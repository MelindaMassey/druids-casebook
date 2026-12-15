# Druid’s Casebook v4 preview

This is a self-contained static website. No build step, API key, package installation, or backend is required.

## Review locally
Unzip the archive and open `casebook-v4-preview/index.html` in a normal browser. Keep the entire folder together; do not move index.html alone. A separate standalone HTML version is also provided in chat. If you use a local HTTP server, serve this directory.

## Deploy to GitHub Pages
1. Export the previous version's progress from Journal before switching.
2. Create a development branch from your existing repository (e.g. `casebook-v4-review`).
3. Upload the entire `casebook-v4-preview` folder at the repository root. Do not overwrite the existing root index or clinical case bank.
4. Commit and inspect the changes. Once reviewed, merge into the branch that GitHub Pages actually serves, or configure an independent preview deployment. Visit `<your-existing-pages-url>/casebook-v4-preview/`.
5. Import your progress backup if the browser's origin/storage differs. The v3 preview storage key is retained, with additive v4 fields; a same-origin v3/v4 preview shares progress. Existing non-preview live site storage has not been merged or tested.

## Clinical and publication limitations
- Draft educational simulation. Veterinary review is necessary before publication. Not a clinical decision support product.
- The book-derived index is a draft automated factual index of breed and disease headings, selected inheritance labels and abbreviated research citations. It covers both breed sections and indexes disease-description headings; it does not reproduce the book, full descriptions, every numeric finding, or its PDF. Check each extracted association and source page before publishing. Some aliases and cross-references require manual normalization. The quizzes ask about source-listed topics, not proof of increased risk or diagnoses. The 2018 book may be superseded by newer evidence.
- eClinPath pages are linked rather than copied. Cornell University eClinPath's license is CC BY-NC-SA 4.0 (https://eclinpath.com/terms-of-service/); commercial reuse needs permission. Two selected externally hosted CC BY 4.0 teaching photographs are displayed when the browser can load them; their provenance, source and license are shown. Other image references open the original atlas, and schematics are labeled as illustrations, not microscopy or actual patient results. No copyrighted textbook PDF or user screenshots are included.
- Breed-specific portraits, verified full clinical summaries/risk estimates, direct image assets for each pattern, and the separate live case bank are not included. The breed cards currently use the approved fox/cat species sprites. XP is credited once per successful prompt; the new breed/pattern quizzes do not yet add their own branch-level mastery or scheduled review entries.
- Griffin and unicorn can represent explicitly flagged hard/rare cases using `hard: true`, `rare: true`, or `challenge: 'hard'/'rare'`. Existing ordinary cases keep the species-specific artwork; do not infer rarity from an unsupported diagnosis. Species categories without an assigned companion use existing art when available.

## Validation
JavaScript syntax checked with Node. Chromium document tests with simulated browser storage passed home, companion switch, starter/locked states, rabbit XP threshold, feline sad portrait, leukogram grid/walkthrough, pattern drill, breed search, easy and hard quizzes, and clinical-context screen. External images were not fetched during the isolated test. Live GitHub Pages deployment, real browser storage across origins, medical content, and all source entries still require verification.
