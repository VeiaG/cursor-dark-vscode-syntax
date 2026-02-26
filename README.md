# Cursor Dark × VS Code Dark Modern Syntax

A Frankenstein theme that combines the best of both worlds:

- **UI colors** — from [Cursor Dark](https://github.com/ryokun6/cursor-themes) (deep blacks, muted grays, Nord-inspired accents)
- **Syntax highlighting** — from [VS Code Dark Modern](https://github.com/microsoft/vscode) (familiar, battle-tested token colors)

If you love Cursor's dark aesthetic but don't want to relearn a new syntax color scheme — this is for you.

## Preview

| Element | Color |
|---|---|
| Keywords | `#569cd6` (blue) |
| Strings | `#ce9178` (orange-brown) |
| Functions | `#dcdcaa` (yellow) |
| Types | `#4ec9b0` (teal) |
| Variables | `#9cdcfe` (light blue) |
| Comments | `#6a9955` (green) |
| Numbers | `#b5cea8` (sage) |

## Installation

### Option A — Copy to extensions folder (quickest)

```bash
cp -r cursor-dark-vscode-syntax ~/.cursor/extensions/cursor-dark-vscode-syntax-0.0.1
```

Then reload Cursor (`Cmd+Shift+P` → `Developer: Reload Window`) and pick the theme via `Cmd+Shift+P` → `Color Theme`.

### Option B — Install as VSIX

1. Install `vsce`: `npm install -g @vscode/vsce`
2. Pack: `vsce package`
3. `Cmd+Shift+P` → `Extensions: Install from VSIX...` → select the generated `.vsix`

## Credits

- UI colors: [Cursor Dark](https://github.com/ryokun6/cursor-themes) by Anysphere
- Syntax highlighting: [VS Code Dark Modern](https://github.com/microsoft/vscode) by Microsoft (MIT)

This is an unofficial community merge. Not affiliated with Anysphere or Microsoft.
