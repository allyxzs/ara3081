# Contributing to ARA 3081 — Storyteller · Floating Castles

Help the Storyteller tell better floating-castle tales. The project is deliberately small: one local-first page (`index.html`), trilingual docs, and a dependency-free test script.

## Ground rules
- **Local-first, always.** No accounts, tracking or network calls for story content; drafts live only in the browser until the author exports them.
- **Trilingual parity (EN/PT/ES).** Every prompt, label and doc section ships in English, Portuguese and Spanish with equal meaning in the same change.
- **No build step.** Opening `index.html` directly or via GitHub Pages must always work.

## Making a change
1. Branch from `main`, e.g. `storyteller-three-towers`.
2. Edit `index.html` plus matching README/guide text in EN, PT and ES.
3. Run the tests:

   ```bash
   node tests/run.mjs
   ```

   Node 20+, no dependencies; checks required files, i18n parity and local-first guarantees.
4. Test locally in all three languages: start a tale, save, reload, confirm the draft persists only on-device.
5. Open a pull request describing the storytelling change; one language is fine, reviewers help with parity.

## Style
Concrete sky-fantasy imagery, short prompts that work for bedtime and classrooms, accessible labels/focus/contrast.

## Issues
Browser, language, a sample (invented) castle tale, expected vs. actual behaviour.
