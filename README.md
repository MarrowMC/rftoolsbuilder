# RFTools Builder (Unofficial Marrow Port)

![RFTools Builder on standalone Marrow](docs/cover.webp)

An **unofficial Marrow port** of [McJtyMods/RFToolsBuilder](https://github.com/McJtyMods/RFToolsBuilder) (`26.3_neo`, `26.3-10.0.4`, commit `82f1eea36f546caf557a98153c8e539a19270393`, MIT), written from scratch in Blood `0.0.23` for standalone **Marrow** on unmodified vanilla **Minecraft `26.4.1`**.

This port is not made by, endorsed by, or affiliated with McJty or McJtyMods. Full credit for the original mod design, textures, sound, and translations goes to **McJty** and upstream contributors. See [LICENSE-UPSTREAM](LICENSE-UPSTREAM) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Status & Compatibility

- **Release:** `v0.0.2` (pre-release), **90/90** rows `done` in [PARITY.md](PARITY.md).
- **Minecraft:** `26.4.1` (unmodified vanilla, standalone Marrow, no Forge/NeoForge/Fabric/Quilt).
- **Marrow SDK:** `v0.3.10+` (`SDK_SCHEMA_HASH = 0x1E714BF64720FB9E`, `sdk: "^0.3.9"` in `marrow.blood`, `include_c_tags: true`).
- **Changelog:** See [CHANGELOG.md](CHANGELOG.md).

## Included Modules

- **Builder & Space Chambers:** `builder`, `support_block` (ok/warn/error, seamless same-neighbor culling, full shade brightness, 26-connected right-click removal), `space_chamber`, `space_chamber_controller`, `space_chamber_card`, and all 11 `shape_card_*` items across all 16 shapes (`Box`, `Top Dome`, `Bottom Dome`, `Sphere`, `Cylinder`, `Capped Cylinder`, `Prism`, `Torus`, `Heart`, `Cone`, `Composition`, `Scan`, `Arch`, `Gable Roof`, `Hexagonal Prism`, `Wedge`). Supports:
  - `Build` and `Void` (3x3x3 Builder guard, filter, `dontremoveme`, world border, and permission checks).
  - All 6 `Quarry` cards (normal, Fortune III, Silk Touch I, plus clearing variants) using exact `Block.getDrops` loot tables, 7-material void toggles with tag matching, chunk force-loading, and a zero-void overflow buffer.
  - `Pump`, `Clearing Pump`, and `Liquid` for vanilla and modded fluids, waterlogged blocks (`BucketPickup` / `LiquidBlockContainer`), and Nether/custom-dimension `WATER_EVAPORATES`.
  - Space Chamber `Copy`, `Move`, `Swap`, and `Back` with authoritative `BlockState` rotation, `BlockEntity` NBT + component relocation (zero spill on `Move`/`Swap`/`Back`, rollback on error, `te_mode` filtering, operator-only refusal, and empty-BE `Copy` to prevent item duplication), and same-dimension plus cross-dimension player and non-player entity teleportation.
  - `Collect` (items plus XP converted into Bottles o' Enchanting at 7 XP per bottle with exact remainder tracking).
- **Shield Projectors:** Tiers 1 to 4 (`256` / `1,024` / `4,096` / `32,768` blocks), 4 colored Shield Template blocks, `shielding_{solid,translucent,cutout}`, Shape Card shields, disjoint Smart Wrench sections, `MIMIC` camouflage (with imitated outline/collision shapes), `Invisible` mode (empty outline), batched 24-bit RGB `shieldColor` tinting, seamless same-neighbor face culling, `Dark` (`blockLight`) light dampening, ordered per-entity selective collision (all, hostile, passive, player, named player, items/non-living), and `Generic` or `Player`-attributed contact damage (including offline synthetic-player XP/drops and Dimensional Shard Looting III hits).
- **Scanner, Composer & Projector:** Incremental RLE world scanning, 9-slot boolean shape composition (`+`, `-`, `^`, flip Y, rotate X/Y/Z, ghost materials), interactive depth-buffered 3D `Ui.block_scene` previews in GUIs, and rotating/scaled 3D projection in both classic translucent hologram mode and full baked `BlockStateModel` (`3D`) mode with grayscale and animated scanline, plus 4-side redstone opcodes.
- **Mover Vehicles:** `vehicle_builder` (up to `16x16x16` with authoritative `BlockState` rotation), `vehicle_card`, `mover`, `mover_controller` (6-axis scan up to 128 blocks + BFS multi-hop routing), `mover_control` (pages 1 to 4), `mover_status`, `vehicle_control_module`, `vehicle_status_module`, full baked `BlockStateModel` parked and `partial_tick`-interpolated moving vehicles, per-block imitated `invisible_mover` shapes, smooth sub-tick server-authoritative rider carry (`WorldWrite.entity_set_carrier`), looping `mover_loop` audio, and `\` unmount keybind.

## Standalone `RFToolsBase` Companion Items

Upstream `RFToolsBuilder` depends on `McJtyMods/RFToolsBase` (MIT). To keep every block and card craftable and usable standalone in Survival without colliding with other ports (such as `xnet` or a future `rftoolsbase`), this port registers 5 MIT companion items under `rftoolsbuilder:` using their exact upstream recipes and textures:

- `rftoolsbuilder:machine_frame` (tag `#rftoolsbuilder:machine_frames`, also accepts optional `rftoolsbase:machine_frame` and `xnet:machine_frame`)
- `rftoolsbuilder:dimensionalshard` (tag `#rftoolsbuilder:dimensional_shards`, also accepts optional `rftoolsbase:dimensionalshard`)
- `rftoolsbuilder:infused_diamond` (tag `#rftoolsbuilder:infused_diamonds`, also accepts optional `rftoolsbase:infused_diamond`)
- `rftoolsbuilder:filter_module` (30-slot ghost filter with Whitelist/Blacklist, Damage, Components, and Mod matching)
- `rftoolsbuilder:smartwrench` (Wrench and Select modes; also in `#c:tools/wrench`)

## Energy, Interop & Configuration

All powered machines accept FE over Marrow `PortBus` (`PORT_DOMAIN_ENERGY`), and the Builder reads and writes items and fluids through both vanilla containers and `PortBus` neighbors (verified live with `storagedrawers` for both building and quarrying). For standalone play without an external FE generator, enable **Free Energy (0 FE)** (`rftoolsbuilder.general.freeEnergy = true`) in the in-game config screen via `/rftoolsbuilder config` or Mod Menu (`OPEN_CONFIG`), or set individual `rfPer*` values to `0`.

## Notes & Scope

- Optional external integrations (`Patchouli` guidebook and `RFToolsUtility` screen blocks) are excluded; `vehicle_control_module` and `vehicle_status_module` provide standalone handheld GUIs instead.
- All 14 in-game screens are clean-room native Minecraft dark-slate 9-slice UIs built with `kit_vanilla`.
- `shielding_*` combines `MBLX_PROPAGATES_SKYLIGHT` and `MBLX_LIGHT_DAMPEN_WHEN_ACTIVE` so `Dark:OFF` (`opaque=false`) passes full skylight and `Dark:ON` (`opaque=true`) blocks both sky and block light (dampening `15`).

## License

MIT. See [LICENSE](LICENSE), [LICENSE-UPSTREAM](LICENSE-UPSTREAM), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
