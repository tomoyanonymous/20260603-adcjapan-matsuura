# ADC Japan 2026 — mimium presentation

Marp slide deck for the mimium talk at ADC Japan, June 3, 2026.

## Setup

```bash
pnpm install
pnpm add -D @marp-team/marp-cli
```

## Commands

| Command | Output | Use case |
|---|---|---|
| `pnpm build` | `slides.html` | Preview / share as HTML |
| `pnpm watch` | `slides.html` | Live reload while editing |
| `pnpm pdf` | `slides.pdf` | Submission / printing |
| `pnpm pptx` | `slides.pptx` | Backup export |

## VS Code

Install the [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) extension and add the following to `.vscode/settings.json` to enable the custom theme:

```json
{
  "markdown.marp.themes": ["./themes/mimium.css"]
}
```

## Structure

```
.
├── slides.md          # Slide content (edit this)
├── themes/
│   └── mimium.css     # Custom Marp theme
├── assets/            # Images (photos, diagrams, screenshots)
└── engine.js          # markdown-it-ruby plugin (for ruby annotation)
```

## Slide classes

Use `<!-- _class: <name> -->` before a slide to apply a layout:

| Class | Layout |
|---|---|
| `title` | Title slide — content anchored to bottom-left |
| `divider` | Section break — large centered heading |
| `quote` | Full-slide blockquote with citation |
| `two-col` | Two-column grid (wrap content in `.columns > div`) |
| `code-full` | Dark background, full-width code block |

### Utility classes (inline HTML)

- `<span class="hl">text</span>` — orange highlight
- `<div class="callout">...</div>` — dark teal overlay box
- `<div class="caption">...</div>` — small centered caption (below images)
