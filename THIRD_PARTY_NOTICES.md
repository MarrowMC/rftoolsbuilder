# Third-Party Notices

This repository is an **unofficial Marrow port** of **RFToolsBuilder** written from scratch in Blood for standalone Marrow on unmodified vanilla Minecraft 26.4.1. It is not made by, endorsed by, or affiliated with McJty or McJtyMods.

## 1. McJtyMods/RFToolsBuilder (MIT)

- **Repository:** https://github.com/McJtyMods/RFToolsBuilder
- **Branch / Version:** `26.3_neo` (`26.3-10.0.4`)
- **Pinned Commit SHA:** `82f1eea36f546caf557a98153c8e539a19270393`
- **License:** MIT (verbatim copy in `LICENSE-UPSTREAM`, blob SHA `404d7dbd7e2c709d9d7a165a3bfac0d022f49b23`)
- **Copyright:** Copyright (c) 2019 McJtyMods (author: McJty and upstream contributors)
- **Imported assets:** Block and item textures (`assets/rftoolsbuilder/textures/block/**`, `assets/rftoolsbuilder/textures/item/**`) and `.mcmeta` animation files, `sounds/mover_loop.ogg`, blockstates, block/item models, client item definitions, `en_us.json` and `ko_kr.json` translations, and recipe/tag/advancement definitions (migrated to standalone Minecraft 26.4.1 format). `assets/rftoolsbuilder/icon.png` is an 8x nearest-neighbor upscale of `textures/block/machinebuilder.png`.
- **Exclusions:**
  - `textures/gui/*.png` and `gui/*.gui` are excluded. All in-game screens are built clean-room with Marrow's native Minecraft 9-slice pixel-art UI (`kit_vanilla` and `marrow.Ui`).
  - `assets/rftoolsbase/patchouli_books/**` is excluded because Patchouli is not part of standalone Marrow.
  - All upstream Java source files, Gradle scripts, and NeoForge metadata are excluded; all `.blood` code is clean-room.

## 2. McJtyMods/RFToolsBase (MIT)

- **Repository:** https://github.com/McJtyMods/RFToolsBase
- **Branch:** `26.3_neo`
- **Pinned Commit SHA:** `575ae9383c8311caaa3240eecbdc8b26858bf522`
- **License:** MIT (identical text to `LICENSE-UPSTREAM`, blob SHA `404d7dbd7e2c709d9d7a165a3bfac0d022f49b23`)
- **Copyright:** Copyright (c) 2019 McJtyMods (author: McJty and upstream contributors)
- **Imported assets (for standalone play without a separate RFToolsBase mod):**
  - `textures/block/base/{machinebottom,machineside,machinetop}.png` (placed under `assets/rftoolsbuilder/textures/block/base/`)
  - `textures/item/{dimensionalsharditem,infuseddiamond,filtermodule,smartwrenchitem,smartwrenchselectitem}.png` (placed under `assets/rftoolsbuilder/textures/item/`)
  - Standalone crafting recipe patterns for `machine_frame`, `dimensionalshard`, `infused_diamond`, `filter_module`, and `smartwrench`, registered under the `rftoolsbuilder:` namespace to avoid registry ID collisions with other ports or a future `rftoolsbase` port. Item tags (`#rftoolsbuilder:machine_frames`, `#rftoolsbuilder:dimensional_shards`, `#rftoolsbuilder:infused_diamonds`, `#c:tools/wrench`) also list optional `rftoolsbase:*` IDs.

## License Audit Notes

Both repositories were recursively scanned for nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, `README*`, and non-permissive license markers (`All Rights Reserved`, `CC-BY`, `GPL`, `LGPL`, `proprietary`, `freesound`, `soundbible`, `opengameart`). Only the root MIT `LICENSE` and `README.md` were present in each repository, with zero non-permissive nested assets.
