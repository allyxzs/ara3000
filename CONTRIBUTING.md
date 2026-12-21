# Contributing to ARA 3000 — Dreamer

Thanks for helping the Dreamer grow. This is a small, local-first, trilingual (EN/PT/ES) dreams & fantasy agent: one static `index.html`, no build step, no backend, no accounts.

## Ground rules
- **Local-first, always.** Dream entries, tags and symbol notes must stay in the browser (local storage). Never add analytics, trackers, remote fonts that phone home, or any network call that carries user content.
- **i18n parity.** Every user-visible string exists in English, Português (Brasil) and Español. If you add or change a label, placeholder, prompt or message in one language, update the other two in the same commit, and keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **No diagnosis.** The Dreamer is a creative journaling companion. Do not add medical or psychological claims; keep the gentle disclaimer intact in all three languages.
- **Accessibility.** Keep keyboard navigation, visible focus, sufficient contrast and `aria-label`s working in every language.

## Making a change
1. Fork and branch from `main` with a descriptive name, e.g. `feat/symbol-search` or `fix/pt-placeholder`.
2. Edit `index.html` directly; open it in a browser to try your change. There is nothing to install.
3. Run the test suite before committing:

   ```sh
   node tests/run.mjs
   ```

   The tests check the page structure, the three language dictionaries, the READMEs, the banner and the workflows. CI runs the same command on every push and pull request.
4. Keep commits small and specific ("Add symbol search to journal", "Fix Spanish export label"), and update `CHANGELOG.md` under Unreleased.
5. Open a pull request describing what changed, why, and how you tested it — screenshots in EN/PT/ES are very welcome for UI changes.

## Good first contributions
- New dream-symbol prompts or fantasy seeds, translated into all three languages.
- Better empty-state copy for a first-time dreamer.
- Export/import polish that keeps data on the device.

## Reporting issues
Say what you expected, what happened, your browser, and the language selected. Never paste a real private dream entry into an issue — invent a harmless example instead.
