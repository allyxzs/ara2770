# Contributing to ARA 2770 — Tracker · Horses

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for tracking horses.

## Ground rules
- **Local-first:** the page must work offline from `index.html` with no account, tracking, external fonts or network calls. Observations belong on the user's device.
- **i18n parity:** every user-facing string must exist in English, Portuguese (pt-BR) and Spanish with the same meaning. When you add or change text, update all three languages and the three READMEs together.
- **Wildlife ethics:** never add features that encourage approaching, feeding, chasing or publishing precise sensitive locations of horses, especially mares with foals.
- **Accessibility:** keep keyboard navigation, visible focus, sufficient contrast and meaningful labels.

## Development
1. Open `index.html` directly in a browser, or serve the folder with any static file server.
2. Make focused changes; keep the single-page structure and avoid build steps or dependencies.
3. Run the test suite before committing:

```bash
node tests/run.mjs
```

4. Confirm the tests pass and manually check EN, PT and ES text, the guide in `docs/guide.md` and the scenarios in `examples/scenarios.md`.

## Commits and pull requests
- Use clear, imperative commit messages (for example, "Add foal observation fields").
- One logical change per commit; update `CHANGELOG.md` for user-visible changes.
- Describe what changed, why, and how you tested it, including the `node tests/run.mjs` result.

## Português
Mantenha o projeto local-first e offline, com paridade EN/PT/ES em todos os textos. Rode `node tests/run.mjs` antes de enviar e nunca incentive aproximação, alimentação ou divulgação de locais sensíveis de cavalos.

## Español
Mantén el proyecto local-first y sin conexión, con paridad EN/PT/ES en todos los textos. Ejecuta `node tests/run.mjs` antes de enviar y nunca fomentes acercarse, alimentar ni divulgar lugares sensibles de caballos.
