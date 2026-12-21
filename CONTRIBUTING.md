# Contributing to ARA 2842 — Archivist · Pyramids

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent. Better catalogue guidance, provenance corrections, translations and accessibility fixes are welcome.

## Ground rules

- **Local-first:** opening `index.html` must keep working with no account, server, build step or network call. No trackers or remote assets.
- **i18n parity:** every string, fact, date and caveat in English, Portuguese and Spanish in the same change. Translate descriptions, never reference codes or identifiers.
- **Provenance intact:** cite repository, collection and reference for records; never strip metadata or rename away an origin.
- **Ethics:** respect access restrictions, descendant-community rights and honest publication of colonial-era removals; support restitution dialogue.
- **Small, focused commits** with clear messages.

## Development

1. Open `index.html` in a browser.
2. Edit EN/PT/ES together.
3. Run tests before committing:

   ```bash
   node tests/run.mjs
   ```

   They check required files, banner path, trilingual README parity, role and theme, and enough sourced facts.
4. Keep `docs/guide.md` and `examples/scenarios.md` language sections in step.
5. CI runs `node tests/run.mjs`; GitHub Pages deploys `main`.

## Pull requests

Describe the change, its sources (repository and reference where archival), and confirm tests pass. Flag uncertain translations instead of guessing.

## Reporting problems

Open an issue with file, language, expected and actual behaviour, and the archival reference behind any factual dispute.
