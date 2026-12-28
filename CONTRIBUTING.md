# Contributing

Thanks for helping improve Cosmic Canvas. Please keep pull requests focused: a small reproducible bug, accessibility improvement, documentation update or tested feature is easier to review.

## Local setup

Use Node.js 22 and npm:

```bash
npm ci
npm run dev
```

Open the Vite URL printed in the terminal. Prefer synthetic HTML/CSV fixtures; do not commit private documents or credentials.

## Checks

```bash
npm test
npm run build
npx playwright install chromium
npm run test:browser
npm run vscode:compile
npm run verify:package
```

For changes affecting the VS Code extension, run `npm run test:extension`. For browser compatibility, install Firefox and WebKit as well, then run `npm run test:browser:release`. On Linux, Playwright may need OS dependencies (`npx playwright install --with-deps chromium firefox webkit`).

Use the [user and developer guide](docs/USER_GUIDE.md#tests) for performance/PPTX tests and the full release gate. The [release checklist](docs/release-checklist.md) covers packages and rollback.

## Pull requests

Describe the user-visible behavior, steps to reproduce before the change, checks you ran and any remaining limitations. Include screenshots for visual changes when practical. Preserve the export and sandbox boundaries; see the [threat model](docs/threat-model.md).

Please follow the [community guidelines](CODE_OF_CONDUCT.md). For a suspected vulnerability, use [SECURITY.md](SECURITY.md) rather than posting exploit details in an issue.
