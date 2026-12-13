---
name: vscode-markdown-preview-fonts
description: Configure VS Code's built-in Markdown preview fonts, including separate fonts for Chinese characters and Latin text within the same line. Use for preview typography requests such as pairing 凝書體 (creamfont-1.0) with Operator Mono Lig.
---

# VS Code Markdown preview fonts

Inspect the active workspace's settings and any existing preview styles. Use the user's requested settings scope, or use workspace settings when the request concerns the current workspace. Preserve unrelated settings and existing stylesheet entries. In a multi-root workspace, use the settings for the intended folder when the change applies to that folder.

For a single font or a simple fallback list, set `markdown.preview.fontFamily` directly. For a strict character split, define a CSS font alias with `@font-face`, `src: local(...)`, and `unicode-range`. Place the restricted alias first in the font stack, the Latin font next, and a generic fallback last. This keeps the Chinese font's Latin glyphs out of the stack while allowing the Chinese face to supply punctuation shared by both fonts.

Check the font names on the machine running the VS Code UI. Use the installed family name in the stack and the full face name or PostScript name in `local()`. On Linux, `fc-list` reports installed families and `fc-query` reports the full and PostScript names for a font file. For a remote workspace, verify client fonts when client access is available.

## Chinese and English example

For a folder opened in VS Code, merge these entries into `.vscode/settings.json`. The stylesheet path is relative to the workspace folder.

```json
{
  "markdown.preview.fontFamily": "'Cream Chinese', 'Operator Mono Lig', serif",
  "markdown.styles": [".vscode/markdown-preview.css"]
}
```

In `.vscode/markdown-preview.css`, define the alias. These ranges cover Han characters, radicals, Bopomofo, and common Chinese punctuation. Adapt the ranges if the user requests different coverage.

```css
@font-face {
  font-family: "Cream Chinese";
  src: local("creamfont-1.0 Regular"), local("creamfont-1.0-Regular"),
    local("凝書體 1.0 Regular");
  unicode-range: U+2E80-2FFF, U+3000-303F, U+3100-312F, U+31A0-31BF,
    U+31C0-31EF, U+3400-4DBF, U+4E00-9FFF, U+F900-FAFF,
    U+FE10-FE1F, U+FE30-FE4F, U+FF01-FF0F, U+FF1A-FF20,
    U+FF3B-FF40, U+FF5B-FF65, U+20000-2FA1F, U+30000-323AF;
}
```

VS Code styles preview code separately from prose. If the request includes inline code and fenced code blocks, add this rule to the stylesheet.

```css
code {
  font-family: "Cream Chinese", "Operator Mono Lig", monospace;
}
```

Confirm that the stylesheet path resolves and that the names match the installed fonts. When the UI is available, reopen the preview and check mixed text such as `中文標點，English 123` in prose and in any code contexts included in the request. Use the webview inspector's rendered fonts when available. Report which checks were possible.
