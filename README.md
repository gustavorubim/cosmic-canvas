<p align="center"><img src="public/app-icon-space-192.png" alt="Cosmic Canvas app icon" width="96" height="96"></p>

# Cosmic Canvas

Cosmic Canvas is a free WYSIWYG HTML editor for visually polishing HTML without rewriting it by hand. Open or paste HTML, edit the rendered page, and export ordinary HTML or PowerPoint. No account or backend required.

[Download the VS Code release](https://github.com/gustavorubim/cosmic-canvas/releases/latest) · [User guide](docs/USER_GUIDE.md) · [CI runs](https://github.com/gustavorubim/cosmic-canvas/actions/workflows/ci.yml)

## Get started

### In VS Code

1. Download `cosmic-canvas-<version>.vsix` from [Releases](https://github.com/gustavorubim/cosmic-canvas/releases).
2. In the Extensions view, select **Install from VSIX…**, then choose the file.
3. Open an HTML file with **Open With… > Cosmic Canvas**, or select **Cosmic Canvas: Open Current HTML File** in the command palette.

### In a browser (local development)

Requires Node.js 22 (the version tested in CI).

```bash
git clone https://github.com/gustavorubim/cosmic-canvas.git
cd cosmic-canvas
npm ci
npm run dev
```

Open the local Vite URL printed in the terminal.

## Editing workflow

1. Paste HTML or open a local `.html` file.
2. Apply source, then click an element in the rendered preview.
3. Edit text, colors, spacing, classes or images with the inspector. Move, duplicate or delete elements, with undo and redo.
4. Preview at different screen widths, manage slide pages, or insert a styled CSV/TSV table.
5. Copy or save clean HTML, or export a detected slide deck as PowerPoint.

See the [illustrated workflow and technical details](docs/USER_GUIDE.md#editing-workflow), [keyboard shortcuts](docs/USER_GUIDE.md#keyboard-shortcuts) and [PowerPoint export modes](docs/USER_GUIDE.md#powerpoint-export).

## Features

- Source editing with syntax highlighting and live visual editing in a sandboxed preview.
- Autosaved recovery drafts, open/save support where the browser permits, and a download fallback.
- Responsive viewport previews, document outline, page navigation and a data panel.
- Hybrid, editable-first or exact-image PowerPoint export.
- Optional trusted-script mode for your own JavaScript-driven documents.

## Security and limits

Scripts and inline event handlers are inert by default while editing. Only enable trusted scripts on documents you trust. Runtime DOM changes can affect export, relative assets can require a local directory, and arbitrary HTML cannot always be both pixel-perfect and editable in PowerPoint.

Read the [known limits](docs/USER_GUIDE.md#known-limits), [trusted-script behavior](docs/USER_GUIDE.md#trusted-scripts), [threat model](docs/threat-model.md) and [SECURITY.md](SECURITY.md).

## Development and contributing

```bash
npm test
npm run build
npm run verify:all
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for focused checks, browser setup, extension packaging and platform-specific verification.

- [Architecture and app flow](docs/USER_GUIDE.md#app-flow)
- [Full local release gate](docs/USER_GUIDE.md#tests) and [release checklist](docs/release-checklist.md)
- [PowerPoint fidelity work](docs/pptx-export-fidelity-plan.md) and [large HTML stress fixtures](docs/USER_GUIDE.md#large-html-stress-fixtures)

## License

[MIT](LICENSE).
