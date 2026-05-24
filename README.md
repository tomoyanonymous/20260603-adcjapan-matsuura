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
| `pnpm dev` | localhost:8080 | **開発時のプレビュー（推奨）** |
| `pnpm build` | `slides.html` | HTMLとして書き出し |
| `pnpm watch` | `slides.html` | ファイル監視してHTML自動更新 |
| `pnpm pdf` | `slides.pdf` | 提出・印刷用PDF |
| `pnpm pptx` | `slides.pptx` | バックアップ用PPTX |

> VS Code の Marp プレビューではカスタムエンジン（markdown-it-ruby）が効かないため、
> `pnpm dev` で起動したサーバーをブラウザで確認することを推奨。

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
