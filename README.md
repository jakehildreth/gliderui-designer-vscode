# GliderUI Designer for VS Code

<p align="center"><img src="icon.png" alt="GliderUI logo" width="128"></p>

Visual designer for cross-platform PowerShell GUIs, inside VS Code. Wraps the
[GUI Creator](https://github.com/Mynster9361/guiCreatorPowerShell) designer by
[Mynster9361](https://github.com/Mynster9361) and generates scripts for
[GliderUI](https://github.com/mdgrs-mei/GliderUI) by mdgrs-mei (Avalonia UI for
PowerShell 7.4+).

All design, codegen, and UI credit goes to
[Mynster9361/guiCreatorPowerShell](https://github.com/Mynster9361/guiCreatorPowerShell) —
this extension only hosts that designer inside VS Code. Not affiliated with
GUI Creator or GliderUI.

[![Watch the GUI Creator demo (1:53)](https://raw.githubusercontent.com/Mynster9361/guiCreatorPowerShell/main/docs/GUI-Creator-demo.jpg)](https://github.com/Mynster9361/guiCreatorPowerShell/blob/main/docs/GUI-Creator-demo.mp4)

*The demo shows GUI Creator in the browser. In VS Code the designer is the same, and
you don't need to clone anything or start a launcher.*

## Installation

### From the VS Code Marketplace (recommended)

Install [GliderUI Designer for VS Code](https://marketplace.visualstudio.com/items?itemName=gilmourltd.gliderui-designer-vscode) from the Marketplace, or in VS Code: Extensions view → search **GliderUI Designer** → **Install**.

### From a .vsix file

1. Download the `.vsix` from [Releases](https://github.com/jakehildreth/gliderui-designer-vscode/releases):
   - **Stable:** the release marked **Latest** (tagged `vYYYY.M.DHHMM`).
   - **Bleeding edge:** the release marked **Pre-release** — rebuilt on every push to `main` (tagged `vYYYY.M.DHHMM-pre`).
2. Install it:
   ```
   code --install-extension gliderui-designer-vscode-<version>.vsix
   ```
   or in VS Code: Extensions view → `...` menu → **Install from VSIX...**

### From source

```
git clone --recurse-submodules https://github.com/jakehildreth/gliderui-designer-vscode
cd gliderui-designer-vscode
npm install
npm run package
code --install-extension gliderui-designer-vscode-*.vsix
```

## Quick start

1. Open the command palette and run **GliderUI Designer: Open GUI Designer**.
2. Drag controls onto the form, set properties, wire events.
3. **File → Save Project** stores a `.guiproj.json` through VS Code's save dialog;
   **Export .ps1** writes the runnable script.
4. Press **F5** to run the design with `pwsh`. Output streams into the designer's
   Output panel; error lines link back to the script line.

For detailed usage instructions — the toolbox, property grid, anchors, dialogs,
wizards, the guided tour, and more — see the
[GUI Creator README](https://github.com/Mynster9361/guiCreatorPowerShell#readme).
The designer inside VS Code is the same tool; only saving, opening, and running
go through VS Code instead of the browser.

## Requirements

- [PowerShell 7.4+](https://learn.microsoft.com/powershell/scripting/install/installing-powershell) (`pwsh` on PATH). This is the only hard requirement — the extension tells you if it's missing.
- The [GliderUI](https://github.com/mdgrs-mei/GliderUI) module and its server package, needed to run designs. Generated scripts install both for the current user on first run (default `InstallIfMissing` behavior), so you don't need to install anything up front. To install manually instead: `Install-PSResource -Name GliderUI; Install-GLIServer`.

## Layout of this repository

- `designer/` — the upstream GUI Creator, included as a git submodule and used
  byte-identical. Upstream changes arrive with `git submodule update --remote designer`.
- `media/host-shim.js` — injected into the webview after upstream's scripts; reroutes
  the browser seams (runner HTTP API, localStorage, file downloads, `window.open`,
  confirmation prompts)
  to the extension host.
- `src/extension.ts` — webview host, pwsh process management, GliderUI readiness checks.

## License

MIT License w/Commons Clause - see [LICENSE](LICENSE) file for details.

---

Made with 💜 by [Jake Hildreth](https://jakehildreth.com)
