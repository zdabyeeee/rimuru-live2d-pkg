# Rimuru Live2D Character Pack (?pkg=)

A 40-layer Rimuru Tempest Live2D rig for LangCore Live2D Studio, distributed with the
official decentralized `?pkg=owner/repo` protocol (no fork / no deploy needed).

## Live share URL

    https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=<owner>/<repo>

Pin a release tag for immutable caching:

    https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=<owner>/<repo>@v1.0.0

## Layout

- `langcore.json` - schema 1 package manifest (`characters[]`)
- `characters/rimuru/pack.json` - character pack (`assetBase: "."`, `rig: "rig.json"`)
- `characters/rimuru/rig.json` - 40-part rig (`parts/<id>.png`)
- `characters/rimuru/parts/*.png` - native RGBA layers
- `characters/rimuru/avatar.png`, `LICENSE.md`

## Terms

Fan-work for personal, educational and non-commercial demonstration only.
See `characters/rimuru/LICENSE.md`.
