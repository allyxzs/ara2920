# Contributing to ARA 2920 · Host · Furniture

Thanks for helping improve this local-first, trilingual (EN/PT/ES) hosting agent for furniture-centred gatherings.

## Ground rules
- **Local-first, always.** No accounts, tracking, analytics, remote fonts or network calls. The page must work offline from a plain `index.html` file.
- **i18n parity.** Every user-facing string exists in English, Português (pt-BR) and Español, with the same meaning and the same placeholders. If you add a hosting tip in one language, add it in all three, and keep `README.md`, `README.pt-BR.md` and `README.es.md` in step.
- **Real furniture, real homes.** Prefer advice that works with sofas, chairs and tables people already own over shopping lists. Flag safety issues (wobbly chairs, blocked exits, hot dishes near upholstery) explicitly.
- **Accessibility.** Keep keyboard navigation, visible focus, sufficient contrast and readable type sizes in every change.

## Before you commit
Run the test suite with Node 20 or newer:

```sh
node tests/run.mjs
```

All checks must pass. The same command runs in CI (`.github/workflows/ci.yml`) on every push and pull request.

## Making changes
1. Keep commits small and descriptive (for example, `Add folding-chair layout tip in EN/PT/ES`).
2. Update `docs/guide.md` and `examples/scenarios.md` when behaviour changes, in all three languages.
3. Add an entry to `CHANGELOG.md` under an Unreleased heading.
4. Do not commit personal data: no real guest names, addresses or photos of private homes.

## Reporting issues
Describe the room, the furniture involved, the language selected and what you expected versus what happened. A small sketch of the layout (seat counts and door positions) helps more than a photo.
