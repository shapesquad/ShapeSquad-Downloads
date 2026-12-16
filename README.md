# Artlets downloads

Public downloads for Artlets. The files are attached to this repository's [Releases](https://github.com/shapesquad/ShapeSquad-Downloads/releases); no GitHub account is needed to download them.

## Artlets for Godot

An editor addon for Godot 4.7: receive Shapes sent from Artlets pages (Send to Godot), try variations, change their parameters and materials, and keep them in your project as .glb files or live Shapes.

**Latest: [Artlets for Godot 0.3.0](https://github.com/shapesquad/ShapeSquad-Downloads/releases/tag/godot-v0.3.0)**, [download artlets-godot-0.3.0.zip](https://github.com/shapesquad/ShapeSquad-Downloads/releases/download/godot-v0.3.0/artlets-godot-0.3.0.zip) (148 KB)

1. Unzip it into your Godot project's folder, so that `addons/artlets/` sits next to `project.godot`.
2. In Godot, open Project → Project Settings → Plugins and turn on **Artlets**.

From 0.3.0 on, the addon checks for new versions and updates itself after asking. Coming from 0.2.1 or older: close Godot, delete `addons/artlets/` and unzip the new version.

Live Shapes and variations need the Artlets Shape engine: the first time one is needed, the editor asks, then downloads it and checks its SHA-256. The addon is MIT licensed (Shapesquad OÜ); `INSTALL.md` and `CHANGELOG.md` are in the zip.

[All Godot addon versions](https://github.com/shapesquad/ShapeSquad-Downloads/releases?q=godot)

## Artlets AI Bridge

Use your own ChatGPT or Claude with the Artlets Assistant. The bridge is a small program on your computer that lets the Artlets site in your browser use **Codex** (your ChatGPT account) or **Claude Code** (your Claude account). Requests run on your own plan; Artlets never sees your AI account.

**Not released yet:** version 0.1.0 will be published on npm as `@artlets/ai-bridge` and attached to this repository's Releases.

You need [Node.js](https://nodejs.org/) 20 or newer, and [Codex](https://openai.com/codex/) or [Claude Code](https://claude.com/claude-code) installed and signed in.

1. Start the bridge in a terminal:

   ```powershell
   npx @artlets/ai-bridge
   ```

2. In Artlets, open the Assistant, press Ctrl+M and choose **My ChatGPT** or **My Claude**, then click **Connect**.
3. Click **Allow** in the page the bridge opens. Keep the terminal window open while you work; Ctrl+C stops the bridge.

The bridge can do only what the Artlets page offers as tools: it cannot read your files or run commands, and it answers only artlets.co pages you have connected. To disconnect every page: `npx @artlets/ai-bridge unpair --all`. The bridge is MIT licensed (Shapesquad OÜ); its source, `README.md` and `CHANGELOG.md` are in the package.

## Checking a download

Each file has a `.sha256` next to it in its release. In PowerShell:

```powershell
Get-FileHash .\artlets-godot-0.3.0.zip -Algorithm SHA256
```
