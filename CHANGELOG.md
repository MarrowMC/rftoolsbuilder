# Changelog

## 2026-12-28 v0.0.3

### Highlights

- The Builder moves the right amount of fluid into and out of tanks of other mods. Before, it was off by a factor of 81. ([#7](https://github.com/MarrowMC/rftoolsbuilder/pull/7))
- Pipes of other mods can fill and empty Composers. ([#7](https://github.com/MarrowMC/rftoolsbuilder/pull/7))
- The Builder accepts energy from mods that use the common energy type of Marrow. ([#7](https://github.com/MarrowMC/rftoolsbuilder/pull/7))

**Full Changelog**: https://github.com/MarrowMC/rftoolsbuilder/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- Upgraded Mover rider carry to server-authoritative `WorldWrite.entity_set_carrier` (Marrow `v0.3.10+`, `SDK_SCHEMA_HASH` `0x1E714BF64720FB9E`) for smooth sub-tick `partial_tick` riding with zero gravity bob or rubber-banding, and adopted the `MarrowMC/marrow` `#842` and `#848` shield lighting and tint fixes.

### Mover Vehicles

#### Improvements

- Replaced per-tick `entity_set_pose` / `entity_set_velocity` mid-flight rider stepping with `WorldWrite.entity_set_carrier` (`start_tick = 0`, immediate `Level.getGameTime()` start, zero `InputWrite` capability required), resolving `MarrowMC/marrow#833` (`#878`).
- Cleared active entity carriers immediately on `\` unmount (`C2S_UNMOUNT`), player disconnect (`on_player_leave`), rider despawn, Mover break/dismantle, hop arrival, and mid-flight destination rollback, with exact landing placement and seamless multi-hop handoff (plus automatic host cleanup on unload/reload/stop).

### Shield Projectors

#### Improvements

- Re-enabled `MBLX_PROPAGATES_SKYLIGHT` alongside `MBLX_LIGHT_DAMPEN_WHEN_ACTIVE` on `shielding_{solid,translucent,cutout}` so `Dark:OFF` (`opaque=false`) propagates full skylight with zero loss while `Dark:ON` (`opaque=true`) blocks both sky and block light (dampening `15`), resolving `MarrowMC/marrow#832` (`#842`).
- Removed the conditional skip around `Gpu.clear_block_mimics()` in `render.blood` now that clearing block mimics preserves active `Gpu.set_block_tint_batch` tints, resolving `MarrowMC/marrow#839` (`#848`).

## 2026-12-26 v0.0.1

### Highlights

- Initial unofficial, clean-room Marrow port of `McJtyMods/RFToolsBuilder` `26.3-10.0.4` (`82f1eea3`, MIT) for standalone vanilla Minecraft `26.4.1`, written from scratch in Blood `0.0.22` (requires Marrow `v0.3.9+` / `40b25370+`, `SDK_SCHEMA_HASH` `0x4300B5E946B6B30F`).
- Full functional parity (`90/90` rows in `PARITY.md`): all 27 blocks, 43 items (22 block-items, 16 upstream items, and 5 standalone MIT `RFToolsBase` companion items), 16 shapes, 47 recipes (including 17 component-preserving custom crafting recipes), 47 advancements, 27 loot tables, 16 tags (`include_c_tags: true`), 14 native Minecraft screens, `mover_loop` audio, `unmount_vehicle` keybind (`\`), and `en_us` / `ko_kr` locales.

### Builder, Quarry, Fluids & Space Chambers

#### Improvements

- Added the Builder, `support_block` (ok/warn/error, seamless same-neighbor culling, full shade brightness, 26-connected right-click removal), Space Chamber blocks, `space_chamber_card`, and all 11 Shape Cards covering all 16 shapes with zero-allocation evaluation and 2-corner sneak-right-click selection.
- Added all 6 Quarry cards (normal, Fortune III, Silk Touch I, and clearing variants) using exact `Block.getDrops` loot rolls via `WorldWrite.roll_block_loot` and `superharvestingtool` (`minecraft:mineable/pickaxe`, netherite tier), 7-material void toggles with tag matching, chunk force-loading, and a reload-safe overflow buffer.
- Added `Pump`, `Clearing Pump`, and `Liquid` cards supporting vanilla and modded fluids, waterlogged blocks (`BucketPickup` and `LiquidBlockContainer`), and Nether/custom-dimension `WATER_EVAPORATES` with zero-void simulate-then-commit transfers.
- Added Space Chamber `Copy`, `Move`, `Swap`, `Back`, and `Collect` (items plus XP to Bottles o' Enchanting at 7 XP/bottle), including full `BlockEntity` NBT and component relocation with zero item spill on `Move`/`Swap`/`Back`, rollback on error, `te_mode` filtering, operator-only refusal, anti-dupe empty-BE `Copy`, authoritative `BlockState` rotation (`WorldRead.block_state_transform`), `block_can_survive` and `block_update_shape` checks, and same-dimension plus cross-dimension entity teleportation (`WorldWrite.entity_teleport`).
- Added floating progress HUD and wireframe bounding-box highlight, plus `PortBus` item, fluid, and energy support (verified live with `storagedrawers` for both building and quarrying).

#### Bug fixes

- Fixed Space Chamber `Swap` entity mode to snapshot both source and destination entity lists before teleporting so moved entities are not bounced back.

### Shield Projectors

#### Improvements

- Added Shield Projector Tiers 1 to 4 (`256` / `1,024` / `4,096` / `32,768` blocks), 4 colored Shield Template blocks, Shape Card shields, and disjoint Smart Wrench section linking.
- Added ordered per-entity selective collision (`set_collision_policy` and batched `set_block_collision_policy`, synced to remote clients and rebound on world reload) covering all, hostile, passive, player, named player, and non-living/item entities, with `0.002`-inset contact boxes when damage rules are active.
- Added `MIMIC` camouflage (`Gpu.set_block_mimic` plus `IMITATE_SHAPE` and `IMITATE_COLLISION_SHAPE`), `Invisible` mode (`IMITATE_EMPTY_OUTLINE`), chunked 24-bit RGB `shieldColor` tinting (`Gpu.set_block_tint_batch`, up to 32,768 blocks), same-neighbor face culling, and `Dark` (`opaque=true`) light dampening.
- Added `Generic` and `Player`-attributed contact damage via `WorldWrite.apply_damage_ex` (`DMG_EX_AS_PLAYER`), producing XP orbs and player-kill drops even when the owner is offline, and applying configurable Looting (default III) while consuming Dimensional Shards (default 2) only on confirmed hits.

### Scanner, Composer, Projector & Mover Vehicles

#### Improvements

- Added incremental RLE world scanning, 9-slot boolean shape composition (`+`, `-`, `^`, flip Y, rotate X/Y/Z, ghost materials), and interactive depth-buffered 3D `Ui.block_scene` previews in the Shape Card, Scanner, Composer, and Projector screens.
- Added full baked `BlockStateModel` (`3D`) rendering for the Projector via retained `Gpu.block_scene_*` with center rotation, grayscale mode, and an animated scanline ring, alongside classic translucent voxel hologram mode and 4-side redstone opcodes.
- Added `vehicle_builder` (up to `16x16x16` with authoritative `BlockState` rotation), `vehicle_card`, `mover`, `mover_controller` (6-axis scan up to 128 blocks and BFS multi-hop routing), `mover_control` pages 1 to 4, `mover_status`, and standalone handheld `vehicle_control_module` / `vehicle_status_module` screens.
- Added full baked `BlockStateModel` rendering for parked and `partial_tick`-interpolated moving Mover vehicles (with `Gpu.world_block_draw` overflow beyond 32 active movers), per-block imitated `invisible_mover` shapes (rebound on reload), rider carry with platform-matched velocity, `\` unmount keybind, and looping `mover_loop` audio.

### Standalone Companions, UI & Persistence

#### Improvements

- Added 5 standalone MIT `RFToolsBase` companion items (`machine_frame`, `dimensionalshard`, `infused_diamond`, `filter_module`, `smartwrench`) with optional compatibility tags for `rftoolsbase:*`, `xnet:machine_frame`, and `#c:tools/wrench`.
- Added 14 clean-room native Minecraft dark-slate 9-slice screens, localized item tooltips, `/rftoolsbuilder config` and `OPEN_CONFIG` (including `rftoolsbuilder.general.freeEnergy` for standalone 0 FE play), unwrapped `MCP1` machine-drop preservation (`marrow:energy` and `marrow:bar`), and checksummed `RFTW` v1 world persistence.
- Added fault-safe item conservation: cancellable machine breaks and Smart Wrench dismantles cancel cleanly if the host rejects the primary drop, committed removals and secondary drops persist in a checksummed `RFPD` v1 pending-drops queue for FIFO retry on `on_server_tick`, and container clicks roll back on rejected slot writes or drops.
