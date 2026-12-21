# Contributing to ARA 2685 · Mountaineer

Thanks for helping this local-first, trilingual (EN/PT/ES) Stones agent grow.

## Principles
- **Local-first:** `index.html` must work offline, with no account, tracking, build step or network dependency for core tools.
- **i18n parity:** every user-facing string exists in English, Portuguese and Spanish. Add all three in the same change; never ship a label in one language only.
- **Real, specific content:** stone facts should name minerals, Mohs values, tests and mountain consequences, not filler.
- **Safety:** mountaineering content is educational and must not present itself as a forecast, guidebook or rescue advice.

## Workflow
1. Edit `index.html`, the READMEs (`README.md`, `README.pt-BR.md`, `README.es.md`), `docs/guide.md` or `examples/scenarios.md` as needed.
2. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and descriptive, one logical change per commit.
4. Check the CI workflow passes and the Pages workflow still deploys `index.html`.

## Content checklist
- [ ] EN, PT and ES strings added together
- [ ] `node tests/run.mjs` passes
- [ ] No external fonts, trackers or required network calls
- [ ] Banner at `docs/banner.svg` still matches the role and theme
