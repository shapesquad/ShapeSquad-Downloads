# Artlets downloads

Public downloads for Artlets. The files are attached to this repository's [Releases](https://github.com/shapesquad/ShapeSquad-Downloads/releases); no GitHub account is needed to download them.

## Artlets for Godot

An editor addon for Godot 4.7: browse an Artlets library and place its assets, build live Shapes with their parameters in the Inspector, and receive Shapes sent from Artlets pages (Send to Godot).

**Latest: [Artlets for Godot 0.2.0](https://github.com/shapesquad/ShapeSquad-Downloads/releases/tag/godot-v0.2.0)**, [download artlets-godot-0.2.0.zip](https://github.com/shapesquad/ShapeSquad-Downloads/releases/download/godot-v0.2.0/artlets-godot-0.2.0.zip) (132 KB)

1. Unzip it into your Godot project's folder, so that `addons/artlets/` sits next to `project.godot`.
2. In Godot, open Project → Project Settings → Plugins and turn on **Artlets**.

Placing library assets works straight away. Live Shapes, variations and layouts use the Artlets Shape Runtime (below): the first time one is needed, the editor asks before downloading it and checks its SHA-256. The addon is MIT licensed (Shapesquad OÜ); `INSTALL.md` and `CHANGELOG.md` are in the zip.

[All Godot addon versions](https://github.com/shapesquad/ShapeSquad-Downloads/releases?q=godot)

## Artlets Shape Runtime

The local engine the Godot addon uses to build live Shapes, for Windows (x86-64). The addon downloads it for you; you only need it by hand for an offline setup (then choose it in Godot's Editor Settings → `artlets/shape_engine_path`).

**Latest: [Artlets Shape Runtime 0.46.1](https://github.com/shapesquad/ShapeSquad-Downloads/releases/tag/shape-runtime-v0.46.1)** under the [Artlets Shape Runtime Licence (preliminary)](https://github.com/shapesquad/ShapeSquad-Downloads/releases/download/shape-runtime-v0.46.1/LICENSE.md), which is separate from the addon's MIT licence.

## Checking a download

Each file has a `.sha256` next to it in its release. In PowerShell:

```powershell
Get-FileHash .\artlets-godot-0.2.0.zip -Algorithm SHA256
```
