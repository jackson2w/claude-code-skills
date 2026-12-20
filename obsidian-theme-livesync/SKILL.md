---
name: obsidian-theme-livesync
description: This skill should be used when building, testing or distributing a custom Obsidian theme or CSS snippet (golden-ratio typography, a site's fonts and palette in Obsidian), when screenshotting real Obsidian headlessly, or when getting a theme, snippet or other `.obsidian` file onto a phone through Self-hosted LiveSync and the LiveSync Bridge. Built for Will's Darkroom theme 2026-12-20. Trigger phrases include "obsidian theme", "custom obsidian css", "obsidian typography", "obsidian golden ratio", "obsidian fonts on iphone", "theme not on iphone", "obsidian snippets", "--font-text-size", "--file-line-width", "--h1-size", "obsidian screenshot", "playwright obsidian", "_electron.launch obsidian timeout", "emulateMobile", "livesync hidden file sync", "includeInternal", "i: documents", "customisation sync", "livesync bridge ignored .obsidian".
version: 0.1.0
---

# Obsidian themes: build, test, ship to every device

Worked example: homelab-ansible `files/obsidian-darkroom/` (source CSS, `build.py`, `test/`) and homelab-docs
`runbooks/obsidian-theme.md`.

## Build

- A theme is `.obsidian/themes/<Name>/theme.css` + `manifest.json`; the folder name must equal `manifest.name`. No
  need to publish it to the community list.
- **Set only Obsidian's documented CSS variables** (docs.obsidian.md → Reference → CSS variables). The mobile app's
  native interface reads variables, not DOM styling, and variables survive app updates. Useful set:
  `--font-text-theme`, `--font-interface-theme`, `--font-monospace-theme`, `--line-height-normal`,
  `--file-line-width` (only with Readable line length on), `--p-spacing`, `--heading-spacing`,
  `--h1-size`…`--h6-size`, `--h1-line-height`…, `--h1-font`…, `--h1-weight`…, `--inline-title-*`, plus colour
  variables under `.theme-dark` / `.theme-light` (`--background-primary`, `--text-normal`, `--link-color`,
  `--callout-default` as `r, g, b`, `--code-keyword` etc.).
- **`--font-text-size` belongs to the user** (Appearance slider, applied inline). Express everything else relative to
  it: heading sizes in em, line heights unitless, widths as `calc(var(--font-text-size) * N)`. GRT values from
  `grt.py` convert directly (size/base em, lh/size ratio, column/base).
- `body.is-phone` (and `.is-mobile`) carries the phone overrides; use the fluid minimum from the GRT run.
- **Colours in hex/rgba, not oklch**, in case the mobile native layer does not parse it.
- **Fonts must be embedded** as base64 `@font-face` data URLs: themes should not fetch remote assets, and the iPhone
  cannot use fonts installed on the Mac. ~150 KB of WOFF2 makes a ~210 KB theme.css, which is fine.
- Override Obsidian's blue defaults or they clash: `--callout-default`, the `--code-*` syntax colours.

## Test in real Obsidian, headless (dev box)

- Linux tarball from github.com/obsidianmd/obsidian-releases, run under `Xvfb :99` (xvfb-run needs xauth).
- Vault registered in `~/.config/obsidian/obsidian.json` (`{"vaults":{"<id>":{"path":…,"open":true}}}`), theme
  selected in the vault's `.obsidian/appearance.json` (`cssTheme`, `baseFontSize`).
- **Playwright `_electron.launch` times out on Obsidian.** Start it yourself with
  `--no-sandbox --disable-gpu --remote-debugging-port=9333` and `chromium.connectOverCDP`; the window is the page
  whose URL starts `app://`.
- In the page: `app.workspace.getLeaf(false).openFile(app.vault.getAbstractFileByPath(p), {state:{mode:'preview'|'source'}})`;
  flip theme by toggling `theme-dark`/`theme-light` on body; `app.emulateMobile(true)` + a 390×844 viewport gives the
  phone layout with `is-phone`. Measure computed `fontSize`/`lineHeight` and `document.fonts.check()` for each face.
- Write the launcher as a script file: `pkill -f obsidian…` over ssh matches its own command line and kills the
  session.

## Ship to devices

- Copying into the Mac vault over SSH works; Obsidian picks it up on the next load.
- **The phone needs LiveSync Hidden File Sync** (`i:` documents). Customisation Sync is the other route; never let
  both manage the same files.
- **Through the LiveSync Bridge:** CouchDB peer `includeInternal: [".obsidian/themes/**"]`; storage peer
  `ignore: [".obsidian/!(themes)", …]`. **The bridge tests `ignore` against every parent folder**, so
  `.obsidian/*` also matches the folder `.obsidian/themes` and silently blocks the theme (log: `… ignored`). Prove
  patterns with the bridge's own minimatch and the parent-folder loop before deploying. Files skipped before a config
  change are not replayed: `touch` them, or restart with `--reset`.
- Keep the theme in the vault's git repo; vault-git-sync places it, the bridge sends it (`PUT: DONE: i:.obsidian/…`).
- On the device: LiveSync → General Settings → Advanced features on; Selector → Hidden Files → Target patterns
  `^\.obsidian(?:$|/themes(?:/|$))` (a target must admit each parent directory); Sync Settings → Hidden Files →
  Enable → **Fetch**; restart; Appearance → Themes → pick it.
