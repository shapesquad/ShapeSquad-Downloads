# Artlets downloads

Public downloads for Artlets. The files are attached to this repository's [Releases](https://github.com/shapesquad/ShapeSquad-Downloads/releases); no GitHub account is needed to download them.

## Artlets for Godot

An editor addon for Godot 4.7: receive Shapes sent from Artlets pages (Send to Godot), try variations, change their parameters and materials, move their doors, lids, drawers and wheels, and save them in your project as .glb files or live Shapes.

**Latest: [Artlets for Godot 0.7.0](https://github.com/shapesquad/ShapeSquad-Downloads/releases/tag/godot-v0.7.0)**, [download artlets-godot-0.7.0.zip](https://github.com/shapesquad/ShapeSquad-Downloads/releases/download/godot-v0.7.0/artlets-godot-0.7.0.zip) (247 KB)

1. Unzip it into your Godot project's folder, so that `addons/artlets/` sits next to `project.godot`.
2. In Godot, open Project → Project Settings → Plugins and turn on **Artlets**.

From 0.3.0 on, the addon checks for new versions and updates itself after asking. Coming from 0.2.1 or older: close Godot, delete `addons/artlets/` and unzip the new version.

Live Shapes and variations need the Artlets Shape engine: the first time one is needed, the editor asks, then downloads it and checks its SHA-256. The addon is MIT licensed (Shapesquad OÜ); `INSTALL.md` and `CHANGELOG.md` are in the zip.

[All Godot addon versions](https://github.com/shapesquad/ShapeSquad-Downloads/releases?q=godot)

## Artlets for Unity

An editor package for Unity 6 and 2022.3 on Windows: drag 3D assets from Artlets in your browser straight into the Scene view, or send them
to your project with Send to… → Unity. Each asset becomes a prefab with its meshes, materials and textures in `Assets/Artlets`.

**Latest: [Artlets for Unity 0.1.0](https://github.com/shapesquad/ShapeSquad-Downloads/releases/tag/unity-v0.1.0)**, [download artlets-unity-0.1.0.zip](https://github.com/shapesquad/ShapeSquad-Downloads/releases/download/unity-v0.1.0/artlets-unity-0.1.0.zip) (35 KB)

1. Unzip it into your Unity project's `Packages` folder, so that `Packages/co.artlets.link/package.json` is there.
2. Open the project. In Artlets, open **Send to…** on My assets and choose Unity: the browser asks once whether the page may reach apps on
   this computer.

To update: close Unity, delete `Packages/co.artlets.link` and unzip the new version the same way. The package is MIT licensed
(Shapesquad OÜ); `README.md` and `CHANGELOG.md` are in the zip.

[All Unity package versions](https://github.com/shapesquad/ShapeSquad-Downloads/releases?q=unity)

## Artlets for Unreal Engine

The Artlets Link plugin for the Unreal editor (tried in Unreal Engine 5.9 on Windows): drag 3D assets from Artlets in your browser straight
into the level, or send them to your project with Send to… → Unreal Engine. Each asset becomes a static mesh with its materials and
textures in `Content/Artlets`. It is Python only: there is nothing to compile, also in projects without C++.

**Latest: [Artlets for Unreal Engine 0.1.0](https://github.com/shapesquad/ShapeSquad-Downloads/releases/tag/unreal-v0.1.0)**, [download artlets-unreal-0.1.0.zip](https://github.com/shapesquad/ShapeSquad-Downloads/releases/download/unreal-v0.1.0/artlets-unreal-0.1.0.zip) (23 KB)

1. Unzip it into your Unreal project's `Plugins` folder (make that folder if there is none), so that
   `Plugins/ArtletsLink/ArtletsLink.uplugin` is there.
2. Open the project. Unreal turns on the two plugins it needs, both its own: Python Editor Script Plugin and Interchange. In Artlets, open
   **Send to…** on My assets and choose Unreal Engine: the browser asks once whether the page may reach apps on this computer.

To update: close Unreal, delete `Plugins/ArtletsLink` and unzip the new version the same way. The plugin is MIT licensed
(Shapesquad OÜ); `README.md` and `CHANGELOG.md` are in the zip.

[All Unreal plugin versions](https://github.com/shapesquad/ShapeSquad-Downloads/releases?q=unreal)

## Artlets AI Bridge

Use your own ChatGPT or Claude with the Artlets Assistant. The bridge is a small program on your computer that lets the Artlets site in your browser use **Codex** (your ChatGPT account) or **Claude Code** (your Claude account). Requests run on your own plan; Artlets never sees your AI account.

**Latest: [Artlets AI Bridge 0.1.0](https://github.com/shapesquad/ShapeSquad-Downloads/releases/tag/ai-bridge-v0.1.0)**, [download artlets-ai-bridge-0.1.0.tgz](https://github.com/shapesquad/ShapeSquad-Downloads/releases/download/ai-bridge-v0.1.0/artlets-ai-bridge-0.1.0.tgz) (23 KB)

You need [Node.js](https://nodejs.org/) 20 or newer, and [Codex](https://openai.com/codex/) or [Claude Code](https://claude.com/claude-code) installed and signed in.

1. Start the bridge in a terminal (npx downloads it the first time):

   ```powershell
   npx https://github.com/shapesquad/ShapeSquad-Downloads/releases/download/ai-bridge-v0.1.0/artlets-ai-bridge-0.1.0.tgz
   ```

   Or download the file above and run `npx .\artlets-ai-bridge-0.1.0.tgz` in its folder.

2. In Artlets, open the Assistant, press Ctrl+M and choose **My ChatGPT** or **My Claude**, then click **Connect**.
3. Click **Allow** in the page the bridge opens. Keep the terminal window open while you work; Ctrl+C stops the bridge.

The bridge can do only what the Artlets page offers as tools: it cannot read your files or run commands, and it answers only artlets.co pages you have connected. To disconnect every page, run the same command with `unpair --all` at the end. The bridge is MIT licensed (Shapesquad OÜ); its source, `README.md` and `CHANGELOG.md` are in the package.

[All AI Bridge versions](https://github.com/shapesquad/ShapeSquad-Downloads/releases?q=ai-bridge)

## Checking a download

Each file has a `.sha256` next to it in its release. In PowerShell:

```powershell
Get-FileHash .\artlets-godot-0.7.0.zip -Algorithm SHA256
```
