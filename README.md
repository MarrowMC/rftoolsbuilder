# RFTools Builder (Unofficial Marrow Port)

An **unofficial Marrow port** of [McJtyMods/RFToolsBuilder](https://github.com/McJtyMods/RFToolsBuilder) (`26.3_neo`, `26.3-10.0.4`, commit `82f1eea36f546caf557a98153c8e539a19270393`, MIT), written from scratch in Blood `0.0.22` for standalone **Marrow** on unmodified vanilla **Minecraft `26.4.1`**.

This port is not made by, endorsed by, or affiliated with McJty or McJtyMods. Full credit for the original mod design, textures, sound, and translations goes to **McJty** and upstream contributors. See [LICENSE-UPSTREAM](LICENSE-UPSTREAM) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Current Status

**Working slice (`BLOCKED_ON_CORE`, untagged).** All 27 blocks, 43 items, 16 shapes, 47 recipes, 14 native Minecraft GUIs, and `PortBus` (item, fluid, energy) integration are built in clean-room Blood. A `v0.0.1` release is held until the remaining Marrow core primitives listed in [PARITY.md](PARITY.md) land:

- **In-flight Pillar L (`GAP-BG2-01/03/04/05`):** block-entity NBT transfer for Space Chamber moves, `roll_block_loot` for exact Quarry / Fortune / Silk drops, `block_state_transform` and `WATER_EVAPORATES`, `MBLX_FULL_SHADE_BRIGHTNESS`, and retained `BlockState` 3D rendering (`world_block_draw`, `block_scene_*`, `Ui.block_scene`).
- **New core gaps (`GAP-RFTB-01..05`):** per-entity selective block collision and per-position imitated `VoxelShape` (Shield & `invisible_mover`), per-position 24-bit RGB block tint + `skipRendering` + `getLightDampening`, offline player-attributed damage with synthetic Looting weapon, cross-dimension non-player `entity_teleport`, and `fluid_to_block` for modded fluids (plus optional `partialTicks` client-side Mover rider interpolation).

## Included Modules

- **Builder & Space Chambers:** `builder`, `support_block` (ok/warn/error + 26-connected right-click removal), `space_chamber`, `space_chamber_controller`, `space_chamber_card`, and all 11 `shape_card_*` items across all 16 shapes (`Box`, `Top Dome`, `Bottom Dome`, `Sphere`, `Cylinder`, `Capped Cylinder`, `Prism`, `Torus`, `Heart`, `Cone`, `Composition`, `Scan`, `Arch`, `Gable Roof`, `Hexagonal Prism`, `Wedge`). Supports `Build`, `Void`, `Pump`, `Clearing Pump`, `Liquid` (water/lava), `Quarry` (void-mask materials; non-voided loot fails closed pending `GAP-BG2-04`), `Copy`, `Move`, `Swap`, `Back`, and `Collect` (items + XP to Bottles o' Enchanting).
- **Shield Projectors:** Tiers 1 to 4 (`256` / `1,024` / `4,096` / `32,768` blocks), 4 colored Shield Template blocks, `shielding_{solid,translucent,cutout}`, Shape Card shields, disjoint Smart Wrench sections, `MIMIC` camouflage, and ordered entity filters with contact damage.
- **Scanner, Composer & Projector:** Incremental RLE world scanning, 9-slot boolean shape composition (`+`, `-`, `^`, flip Y, rotate X/Y/Z, ghost materials), and rotating/scaled 3D holographic projection with 4-side redstone opcodes.
- **Mover Vehicles:** `vehicle_builder` (up to `16x16x16`), `vehicle_card`, `mover`, `mover_controller` (6-axis scan up to 128 blocks + BFS multi-hop routing), `mover_control` (pages 1 to 4), `mover_status`, `vehicle_control_module`, `vehicle_status_module`, looping `mover_loop` audio, and `\` unmount keybind.

## Standalone `RFToolsBase` Companion Items

Upstream `RFToolsBuilder` depends on `McJtyMods/RFToolsBase` (MIT). To keep every block and card craftable and usable standalone in Survival without colliding with other ports (such as `xnet` or a future `rftoolsbase`), this port registers 5 MIT companion items under `rftoolsbuilder:` using their exact upstream recipes and textures:

- `rftoolsbuilder:machine_frame` (tag `#rftoolsbuilder:machine_frames`, also accepts optional `rftoolsbase:machine_frame` and `xnet:machine_frame`)
- `rftoolsbuilder:dimensionalshard` (tag `#rftoolsbuilder:dimensional_shards`, also accepts optional `rftoolsbase:dimensionalshard`)
- `rftoolsbuilder:infused_diamond` (tag `#rftoolsbuilder:infused_diamonds`, also accepts optional `rftoolsbase:infused_diamond`)
- `rftoolsbuilder:filter_module` (30-slot ghost filter with Whitelist/Blacklist, Damage, Components, and Mod matching)
- `rftoolsbuilder:smartwrench` (Wrench and Select modes; also in `#c:tools/wrench`)

## Energy & Configuration

All powered machines accept FE over Marrow `PortBus` (`PORT_DOMAIN_ENERGY`). For standalone play without an external FE generator, enable **Free Energy (0 FE)** (`rftoolsbuilder.general.freeEnergy = true`) in the in-game config screen via `/rftoolsbuilder config` or Mod Menu (`OPEN_CONFIG`), or set individual `rfPer*` values to `0`.

## License

MIT. See [LICENSE](LICENSE), [LICENSE-UPSTREAM](LICENSE-UPSTREAM), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
