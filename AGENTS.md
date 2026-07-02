# AGENTS.md

## Project Overview

Claude Page Enhancer is a Manifest V3 Chrome extension for claude.ai pages. It improves the claude.ai web UI by widening conversation content, applying optional page background colors, rendering sent user prompts as Markdown, rendering LaTeX in those prompts, and copying rendered formulas back as complete LaTeX.

The extension is intentionally small and dependency-light. There is no build step, package manager config, linter config, or test runner in this repository. Source files are loaded directly by Chrome.

## Supported Surfaces

The extension only targets:

- `https://claude.ai/*`

Keep host permissions, content script matches, and README descriptions in sync when changing supported pages.

## Important Files

- `manifest.json`: Manifest V3 extension metadata, permissions, content script registration, popup registration, and web-accessible KaTeX fonts.
- `content.js`: Main isolated-world content script. Handles width/background settings, claude.ai DOM observation, user-message Markdown rendering, LaTeX fallback rendering, formula copy behavior, selection copy serialization, and popup messages.
- `content.css`: Styles injected into claude.ai pages for width overrides, background overrides, Markdown output, math output, copy hover states, and toast feedback.
- `mainWorld.js`: MAIN-world bridge used to access page/global renderers. It listens for custom render/probe events and renders LaTeX with bundled KaTeX first, then page MathJax when available.
- `popup.html`, `popup.css`, `popup.js`: Browser action popup for width and background controls.
- `vendor/katex/`: Vendored KaTeX runtime, stylesheet, license, and fonts. These are loaded directly by the manifest and should stay self-contained.
- `README.md`: User-facing installation, usage, feature, and limitation documentation.

## Architecture Notes

Chrome isolates content scripts from page JavaScript. This project uses two content scripts to work with that boundary:

- `vendor/katex/katex.min.js` and `mainWorld.js` run at `document_start` in `"world": "MAIN"`.
- `content.js` runs at `document_idle` in the default isolated world.

`content.js` and `mainWorld.js` communicate with `CustomEvent`s on `window`. The event names are duplicated constants in both files:

- `CLAUDE_PAGE_RENDER_LATEX_REQUEST`
- `CLAUDE_PAGE_RENDER_LATEX_RESPONSE`
- `CLAUDE_PAGE_RENDER_LATEX_CAPABILITY_REQUEST`
- `CLAUDE_PAGE_RENDER_LATEX_CAPABILITY_RESPONSE`

If any event name or payload shape changes, update both files together.

`content.js` has a fallback MathML renderer for a limited LaTeX subset. Do not assume it is a full TeX parser. Prefer keeping the MAIN-world KaTeX path working and treat fallback rendering as graceful degradation.

### claude.ai DOM specifics

The claude.ai DOM is not stable, and it differs from ChatGPT in ways this extension depends on:

- **There is no `<main>` element.** The conversation lives inside a `[role="main"]` region. `CHAT_SURFACE_SELECTOR` and `isChatSurfaceElement()` rely on this; scope all changes inside it so navigation/sidebar/composer UI is not modified.
- **Sent user prompts** are marked with `[data-testid="user-message"]` and contain one `<p class="whitespace-pre-wrap break-words">` per paragraph. `getUserMessageSource()` rejoins those blocks to reconstruct the Markdown source; the whole `[data-testid="user-message"]` container is the render target.
- **Width** is capped by Tailwind `max-w-*` utilities (typically `max-w-3xl` = 768px). The width override relaxes these within the chat surface only.
- **Background** is painted on `<body>` and the `[role="main"]` region; the background feature recolors both.

When adjusting selectors, verify against current claude.ai markup.

## Storage and Messages

User settings are stored through `chrome.storage.sync` when available, otherwise `chrome.storage.local`.

Current storage keys:

- `claudeContentWidthPercent`
- `claudePageBackground`

Popup-to-content message types:

- `CLAUDE_SET_WIDTH`
- `CLAUDE_SET_BACKGROUND`

Keep these names stable unless you also migrate old stored settings and update both popup/content logic.

## Development Workflow

There is no install/build command. To run locally:

1. Open `chrome://extensions/`.
2. Enable Developer mode.
3. Click "Load unpacked".
4. Select this repository root.
5. Open or refresh claude.ai.

After changing extension files, reload the extension in `chrome://extensions/` and refresh the claude.ai tab. Changes to popup files may require closing and reopening the popup.

Useful local inspection commands:

```sh
git status --short
rg "CLAUDE_" .
rg "claudeContentWidthPercent|claudePageBackground" .
```

## Manual Verification Checklist

Because this repo has no automated test suite, manually verify behavior in Chrome after meaningful changes:

- Load the unpacked extension without manifest errors.
- Open `https://claude.ai/` and confirm no console errors from the extension.
- Move the popup width slider and confirm conversation content width updates immediately and persists after refresh.
- Select each popup background swatch and confirm the page background updates and persists.
- Send a prompt containing Markdown headings, lists, blockquotes, links, inline code, and fenced code; confirm the sent user message renders cleanly.
- Send inline math such as `$a^2 + b^2 = c^2$` and display math such as `$$\frac{1}{2}$$`; confirm rendering works.
- Send a multi-paragraph prompt and confirm every paragraph is preserved (source reconstruction from multiple `<p>` blocks).
- Click rendered formulas and confirm the clipboard receives wrapped LaTeX with `$...$` or `$$...$$`.
- Select text containing formulas and copy it; confirm formulas are copied as LaTeX rather than visual math text.
- Resize the browser window and confirm the width calculation remains usable.
- Check that claude.ai navigation, sidebars, composer, buttons, tables, images, and code blocks are not rewritten as user Markdown.

## Coding Guidelines

- Keep the extension buildless unless there is a strong reason to introduce tooling.
- Prefer plain JavaScript, HTML, and CSS consistent with the existing files.
- Use ASCII in source edits unless the file already needs user-facing Chinese text or mathematical symbols.
- Keep permissions narrow. Do not add new host permissions or extension permissions without a clear feature need.
- Avoid network-loaded runtime dependencies. Vendored assets should include their license.
- In `content.js`, keep refresh work scoped and throttled. The mutation observer batches dirty roots with a short timeout to avoid reprocessing the whole page on every DOM change.
- Preserve user-entered source text when rendering Markdown. The code stores the original source in `WeakMap`/dataset before replacing `innerHTML`.
- Escape untrusted text before writing HTML. `renderMarkdown` intentionally routes text through escaping helpers; keep that safety property when extending Markdown support.
- Do not rewrite interactive controls, inputs, media, tables, pre/code blocks, navigation, or sidebars as Markdown.
- When editing styles for claude.ai pages, scope selectors under the extension classes or `html[data-claude-*]` attributes where possible.
- Update `README.md` and `manifest.json` version/description when changing user-visible behavior.
