# RFTools Builder Parity Manifest

- **Upstream:** `McJtyMods/RFToolsBuilder` (MIT, `https://github.com/McJtyMods/RFToolsBuilder`)
- **Pinned branch / version:** `26.3_neo` (`26.3-10.0.4`)
- **Pinned commit SHA:** `82f1eea36f546caf557a98153c8e539a19270393`
- **Companion upstream (standalone MIT items/textures):** `McJtyMods/RFToolsBase` `26.3_neo` (`575ae9383c8311caaa3240eecbdc8b26858bf522`, MIT)
- **Target:** Standalone Marrow (`sdk: "^0.3.10"`, `v0.3.10+`), Blood `0.0.25`, unmodified vanilla Minecraft `26.4.1`
- **Verified snapshot:** `snap-b5925135` (`v0.3.10`, `SDK_SCHEMA_HASH = 0x1E714BF64720FB9E`)
- **Resource namespace:** `rftoolsbuilder`
- **Overall status:** `SHIPPED` (`v0.0.3`, **90/90** rows `done`, `0` `todo`, `0` `blocked`; follow-ups `MarrowMC/marrow#832`, `#833`, and `#839` all resolved via `#842`, `#878`, and `#848`)

## 1. Blocks (27 / 27 registered)

| ID (`rftoolsbuilder:*`) | Properties / Layer | BlockItem | Status | Notes |
| --- | --- | --- | --- | --- |
| `builder` | `facing` (4-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item + energy, `MCP1` drop preservation |
| `support_block` | `status=ok\|warn\|error`, translucent, replaceable | No | `done` | 3 status colors, 26-connected RMB flood-fill, `MBLX_SKIP_SAME_NEIGHBOR`, `MBLX_FULL_SHADE_BRIGHTNESS`, `MBLX_EMPTY_OCCLUSION`, `MBLX_PROPAGATES_SKYLIGHT` |
| `space_chamber` | none, cutout/noOcclusion, metal, 2.0, iron pick | Yes | `done` | 7 of 8 chamber corners |
| `space_chamber_controller` | none, cutout/noOcclusion, metal, 2.0, iron pick | Yes | `done` | 8-corner validation, auto-channel, wrench RMB + bell chime + GUI |
| `shield_block1` | none, solid, metal, 2.0, `BLK_ATTACK_INTERACT` | Yes | `done` | 256 blocks, 200k FE, 5k FE/t, 1x dmg, 1x cost |
| `shield_block2` | none, solid, metal, 2.0, `BLK_ATTACK_INTERACT` | Yes | `done` | 1,024 blocks, 200k FE, 5k FE/t, 1x dmg, 1x cost |
| `shield_block3` | none, solid, metal, 2.0, `BLK_ATTACK_INTERACT` | Yes | `done` | 4,096 blocks, 600k FE, 10k FE/t, 4x dmg, 2x cost |
| `shield_block4` | none, solid, metal, 2.0, `BLK_ATTACK_INTERACT` | Yes | `done` | 32,768 blocks, 1.2M FE, 30k FE/t, 4x dmg, 2x cost |
| `blue_shield_template_block` | none, translucent, glass, 0.3 | Yes | `done` | `force_translucent` model, `MBLX_SKIP_SAME_NEIGHBOR`, `MBLX_FULL_SHADE_BRIGHTNESS` |
| `red_shield_template_block` | none, translucent, glass, 0.3 | Yes | `done` | `force_translucent` model, `MBLX_SKIP_SAME_NEIGHBOR`, `MBLX_FULL_SHADE_BRIGHTNESS` |
| `green_shield_template_block` | none, translucent, glass, 0.3 | Yes | `done` | `force_translucent` model, `MBLX_SKIP_SAME_NEIGHBOR`, `MBLX_FULL_SHADE_BRIGHTNESS` |
| `yellow_shield_template_block` | none, translucent, glass, 0.3 | Yes | `done` | `force_translucent` model, `MBLX_SKIP_SAME_NEIGHBOR`, `MBLX_FULL_SHADE_BRIGHTNESS` |
| `shielding_solid` | `render,tex,tile,opaque` (80 states), -1.0 / 3.6M, immoveable | No | `done` | Unbreakable, wither/dragon immune, `MIMIC` (`Gpu.set_block_mimic` + `IMITATE_SHAPE\|IMITATE_COLLISION_SHAPE`), selective collision, 24-bit RGB tint, `MBLX_{PROPAGATES_SKYLIGHT,SKIP_SAME_NEIGHBOR,EMPTY_OCCLUSION,LIGHT_DAMPEN_WHEN_ACTIVE,FULL_SHADE_BRIGHTNESS,FORCE_SOLID_ON}` (`#832`/`#842`) |
| `shielding_translucent` | `render,tex,tile,opaque`, translucent, -1.0 / 3.6M | No | `done` | Animated `shield0..3`, `shieldstripes/shield0..3`, and `shieldtransparent`; batched 24-bit RGB tint, selective collision, `skipRendering`, `opaque=true` light dampening |
| `shielding_cutout` | `render,tex,tile,opaque`, cutout, -1.0 / 3.6M | No | `done` | Used for `invisible` render mode (empty model + `IMITATE_EMPTY_OUTLINE` + selective collision) |
| `scanner` | `facing` (4-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item + energy |
| `composer` | `facing` (4-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item |
| `projector` | `facing` (4-way), solid, metal, 2.0, iron pick | Yes | `done` | Animated top texture, `PortBus` item + energy |
| `mover` | none, solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item |
| `mover_controller` | `facing` (6-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` energy |
| `vehicle_builder` | `facing` (6-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item |
| `invisible_mover` | none, cutout empty model, -1.0 / 3.6M, random ticks | No | `done` | Parked collision, orphan cleanup, panel click, and per-position `IMITATE_SHAPE\|IMITATE_COLLISION_SHAPE` matching each vehicle block (rebound on reload) |
| `mover_control` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | Page 1, 24-variant blockstate |
| `mover_control2` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | Page 2, 24-variant blockstate |
| `mover_control3` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | Page 3, 24-variant blockstate |
| `mover_control4` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | Page 4, 24-variant blockstate |
| `mover_status` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | 24-variant blockstate |

## 2. Items (16 upstream + 22 block-items + 5 standalone RFToolsBase companions = 43 / 43)

| ID (`rftoolsbuilder:*`) | Max Stack | Tab | Status | Notes |
| --- | --- | --- | --- | --- |
| `space_chamber_card` | 1 | Yes | `done` | RMB controller binds channel; RMB air opens Chamber Details |
| `superharvestingtool` | 1 | No | `done` | Internal netherite-tier pickaxe (2031 dur, 9.0 speed, tier 4, `mineable_tag = "minecraft:mineable/pickaxe"`, 0 tool damage) |
| `shape_card_def` | 1 | Yes | `done` | Build + Shield + Scanner + Composer + Projector + corner marking |
| `shape_card_void` | 1 | Yes | `done` | Voids blocks with filter, 3x3x3 guard, hardness FE |
| `shape_card_quarry` | 1 | Yes | `done` | Exact `Block.getDrops` via `WorldWrite.roll_block_loot` with `superharvestingtool`, void-mask, overflow buffer, replaces with `quarryReplace` |
| `shape_card_quarry_clear` | 1 | Yes | `done` | Same as `shape_card_quarry`, leaves air |
| `shape_card_quarry_fortune` | 1 | Yes | `done` | Fortune III via `component_intern_snbt` (`minecraft:enchantments`) + `roll_block_loot`, replaces with `quarryReplace` |
| `shape_card_quarry_clear_fortune` | 1 | Yes | `done` | Clearing Fortune III via `roll_block_loot`, leaves air |
| `shape_card_quarry_silk` | 1 | Yes | `done` | Silk Touch I via `ROLL_LOOT_FORCE_SILK_TOUCH` + `roll_block_loot`, replaces with `quarryReplace` |
| `shape_card_quarry_clear_silk` | 1 | Yes | `done` | Clearing Silk Touch I via `roll_block_loot`, leaves air |
| `shape_card_pump` | 1 | Yes | `done` | Pumps vanilla, modded, and waterlogged source fluids via `WorldWrite.fluid_pickup_block` (`BucketPickup`) into `PortBus` tank, replaces drained air with `quarryReplace` |
| `shape_card_pump_clear` | 1 | Yes | `done` | Same as `shape_card_pump`, leaves air (preserves dried waterlogged host) |
| `shape_card_liquid` | 1 | Yes | `done` | Places vanilla and modded fluids via `WorldRead.fluid_to_block` + `WorldWrite.fluid_place_block` (simulate-then-commit, `LiquidBlockContainer` waterlogging, `EnvironmentAttributes.WATER_EVAPORATES`, zero-void refund) |
| `vehicle_card` | 1 | Yes | `done` | Stores palette + up to 4,096 relative blocks + name in `MCP1` |
| `vehicle_control_module` | 1 | Yes | `done` | Binds to Mover/Controller; standalone handheld dispatch GUI (RFToolsUtility screen API is external/optional) |
| `vehicle_status_module` | 1 | Yes | `done` | Binds to Mover/Controller; standalone handheld status GUI |
| `machine_frame` (companion) | 64 | Yes | `done` | MIT `RFToolsBase` recipe/model; `#rftoolsbuilder:machine_frames` also accepts optional `rftoolsbase:` and `xnet:` |
| `dimensionalshard` (companion) | 64 | Yes | `done` | MIT `RFToolsBase` recipe/texture; `#rftoolsbuilder:dimensional_shards` |
| `infused_diamond` (companion) | 64 | Yes | `done` | MIT `RFToolsBase` recipe/texture; `#rftoolsbuilder:infused_diamonds` |
| `filter_module` (companion) | 1 | Yes | `done` | 30-slot ghost filter GUI (Whitelist/Blacklist, Damage, Comp, Mod) + sneak-RMB block/container |
| `smartwrench` (companion) | 1 | Yes | `done` | Wrench/Select modes, create chamber, compose shield, disjoint link, rotate, atomic `MCP1` dismantle; `#c:tools/wrench` |

## 3. Shapes (16 / 16)

All 16 upstream `Formulas.java` shapes are implemented in `shapes.blood` with `@budget(max_heap_allocs: 0)` (solid and hollow):
`Box`, `Top Dome`, `Bottom Dome`, `Sphere`, `Cylinder` (open-ended), `Capped Cylinder`, `Prism`, `Torus`, `Heart`, `Cone`, `Composition` (`Union`/`Subtract`/`Intersect`, `flipY`, `Rotate None/X/Y/Z`, ghost materials), `Scan` (RLE, 254-entry palette), `Arch`, `Gable Roof`, `Hexagonal Prism`, `Wedge`. Status: **`done` (16/16)**.

## 4. Mechanics & Subsystems

| Subsystem / Feature | Status | Notes |
| --- | --- | --- |
| Builder `Build` (Shape/Composition/Scan) | `done` | Pulls from vanilla chest or `PortBus` (e.g. `storagedrawers`) above/below |
| Builder `Void` | `done` | 3x3x3 guard, `dontremoveme`, bedrock/operator deny, `world_border`, `player_may_interact`, filter, skips BEs |
| Builder `Quarry` / `Fortune` / `Silk` (+ clearing) | `done` | All 6 cards via `WorldWrite.roll_block_loot` + `superharvestingtool` (normal, Fortune III, Silk Touch I), 7-material void-mask + tags, filter, `chunk_force`, `quarryReplace`, overflow buffer, vanilla + `PortBus` output |
| Builder `Pump` / `Clearing Pump` | `done` | `WorldWrite.fluid_pickup_block` (`BucketPickup`) simulate-then-commit into `PortBus` fluid tank above/below |
| Builder `Liquid` | `done` | `WorldRead.fluid_to_block` + `WorldWrite.fluid_place_block` for vanilla/modded fluids, waterlogging, and Nether/custom-dim `WATER_EVAPORATES` |
| Builder Space Chamber `Copy` / `Move` / `Swap` / `Back` (non-BE) | `done` | Overlap refusal, self-move guard, `AnchorMode` (4), `RotateMode` (4), `block_can_survive`, `block_update_shape`, `dimensionCostFactor` |
| Builder Space Chamber BE NBT transfer | `done` | `Move`/`Back`/`Swap` relocate full `BlockEntity` NBT + components (`block_entity_nbt`, `set_block_entity_nbt`, `SET_BLOCK_SKIP_BE_SIDEEFFECTS`, zero spill, rollback on failure, `te_mode` blacklist/whitelist/forbidden/allowed, operator-only refusal); `Copy` places empty BEs (anti-dupe, matching upstream default `minecraft:chest=false`) |
| Builder / VehicleBuilder arbitrary `BlockState.rotate` | `done` | Authoritative `WorldRead.block_state_transform` (`BLOCK_ROT_*`) plus custom `horizfacing=` rotation for Mover panels |
| Builder Space Chamber `Entities` (same-dim + cross-dim player) | `done` | `player_teleport` (cross-dim) and `entity_set_pose` (same-dim); `Swap` snapshots both sides first |
| Builder Space Chamber `Entities` (cross-dim non-player) | `done` | `WorldWrite.entity_teleport` (`TeleportTransition`, world-border & `canTeleport` checked, FE charged only on success) |
| Builder `Collect` (items + XP -> `experience_bottle`) | `done` | Filter, simulate-then-take, overflow buffer, exact 7 XP/bottle remainder conservation |
| Builder toggles (`Silent`, `Support`, `Entity`, `Loop`, `Wait/Skip`, `Hilight`, `Restart`, `RS`, `Infusion`) | `done` | All wired in GUI, C2S, simulation, and `RFTW` save |
| Builder `chunk_force`, `world_border`, `player_may_interact` | `done` | Released on disable/finish/break |
| Builder floating progress HUD & wireframe highlight | `done` | `Gpu.world_text_draw` + `Gpu.line_draw` (`BEAM_NO_DEPTH`) |
| Shape Card 2-corner sneak-RMB selection | `done` | Exact integer `ceil_mid` (no float drift at large coords) |
| Shield compose/decompose (template BFS + Shape Card + disjoint) | `done` | Restores exact template blocks (drops if occupied); left-click + wrench + GUI |
| Shield `MIMIC` camouflage | `done` | Chunk-baked via `Gpu.set_block_mimic` + `IMITATE_SHAPE\|IMITATE_COLLISION_SHAPE` |
| Shield per-entity selective collision & `INVISIBLE`/mimic shape | `done` | Pure-Java `set_collision_policy` + batched `set_block_collision_policy` (auto-synced to remote clients, `COLL_MATCH_{ALL,HOSTILE,PASSIVE,PLAYER,PLAYER_NAME_HASH,NON_LIVING}`, `COLL_POLICY_INSET_CONTACT`, explicit `ALL -> pass` when empty, rebound on reload) + `IMITATE_EMPTY_OUTLINE` / `IMITATE_SHAPE` |
| Shield 24-bit RGB `shieldColor`, `skipRendering`, `blockLight` | `done` | Chunked S2C sync (up to 32,768 T4 blocks) + batched `Gpu.set_block_tint_batch` (`0xRRGGBBFF`), `MBLX_SKIP_SAME_NEIGHBOR`, `MBLX_EMPTY_OCCLUSION`, `MBLX_PROPAGATES_SKYLIGHT` + `MBLX_LIGHT_DAMPEN_WHEN_ACTIVE` (`opaque=false` -> full skylight, `opaque=true` -> 15, `#832`/`#842`); tints preserved across `Gpu.clear_block_mimics` (`#839`/`#848`) |
| Shield contact damage (`Generic` & online `Player`) | `done` | Every 10 ticks via `BEV_ENTITY_INSIDE` + `apply_damage_ex`, tier `damageFactor` + infusion |
| Shield offline `Player` damage + Looting III shards | `done` | `WorldWrite.apply_damage_ex` with `DMG_EX_AS_PLAYER` (synthetic player, XP orbs + player-kill drops) and `looting_level` (`lootingKillBonus`, default 3), consuming `shardsPerLootingKill` (default 2) only on confirmed hits |
| Scanner incremental RLE scan + filter + output card | `done` | Bounded `surfaceAreaPerTick`, `ScanData` persisted in `RFTW` v1 |
| Composer 9 child slots + 9 ghost slots + op/flip/rot | `done` | Writes `SHAPE_COMPOSITION` to output card |
| Projector settings + 4-side N/S/W/E `ProjectorOpcode`s | `done` | `None,On,Off,Scan,Offset,Rot,Scale,GrayOn,GrayOff` |
| Projector 3D hologram (colored voxel / grayscale / scanline) | `done` | `Gpu.vfx_draw` rotating scaled cubes when `3D` (`renderBlockModels`) is off |
| Projector `renderBlockModels` + GUI 3D textured preview | `done` | Retained `Gpu.block_scene_{upsert,draw,free}` (`SCENE_DRAW_ROTATE_CENTER`, `SCENE_DRAW_GRAYSCALE`, animated scanline ring) + `Ui.block_scene` depth-buffered drag-to-orbit/scroll-to-zoom preview in Shape Card, Scanner, Composer, and Projector GUIs |
| Vehicle Builder (`<= 16x16x16`, name, rotate) | `done` | Writes `VehicleData` into `vehicle_card` with `block_state_transform` rotation |
| Mover Controller 6-axis scan (128) + BFS + offset + dispatch | `done` | Multi-hop routing, occupied/broken-dest rollback |
| Mover passenger carry + `\` unmount + `mover_loop` sound | `done` | Server-authoritative `WorldWrite.entity_set_carrier` (`#833`/`#878`, cleared on unmount/leave/break/arrival/rollback/unload) + `SOUND_LOOP/UPDATE/STOP` |
| Mover smooth client-side `partialTicks` rider & textured blocks | `done` | Retained `Gpu.block_scene_*` (up to 4,096 blocks/vehicle, `Gpu.world_block_draw` overflow beyond 32 movers) interpolated with `partial_tick`, plus smooth sub-tick `LocalPlayer` rider carry via `WorldWrite.entity_set_carrier` (`#833`/`#878`) |
| `PortBus` (item + fluid + energy) | `done` | Dynamic `.PortIo` on all machines; cross-mod `storagedrawers` build + quarry verified live |
| Config (all 4 upstream categories + `freeEnergy` 0 FE) | `done` | `.bcfg` + `OPEN_CONFIG` + `/rftoolsbuilder config` (op-gated in MP) |

## 5. Recipes, Data, Audio, Keybinds, Locales, GUIs

| Surface | Count | Status | Notes |
| --- | --- | --- | --- |
| Recipes | 47 (25 vanilla + 17 `marrow:custom_crafting` + 5 companion) | `done` | All 17 `mcjtylib:copy_components` preserve `MCP1` + bucket remainders |
| Recipe advancements | 47 | `done` | Migrated to `26.4.1` format |
| Block loot tables | 27 (22 self-drop + 5 empty) | `done` | Stateful machines override via `suppress_vanilla_drops()` to preserve `MCP1` |
| Tags | 16 (`minecraft`, `rftoolsbuilder`, `c`) | `done` | `mineable/pickaxe`, `needs_iron_tool`, `wither_immune`, `dragon_immune`, `dontremoveme`, companion tags, `#c:*` (`include_c_tags: true`) |
| Creative tab | 1 (`rftoolsbuilder:rftoolsbuilder`) | `done` | Icon `rftoolsbuilder:builder`, linked by `id_hash` |
| Sound events | 1 (`rftoolsbuilder:mover_loop`) | `done` | Vorbis `.ogg` + subtitle key |
| Keybinds | 1 (`unmount_vehicle`, `\`) | `done` | Category `rftoolsbuilder:keys` |
| Locales | 2 (`en_us`, `ko_kr`) | `done` | All upstream keys + companion/subtitle keys |
| GUIs | 14 screens + `on_item_tooltip` | `done` | Clean-room native Minecraft 9-slice dark-slate UI (`kit_vanilla`) with `Ui.block_scene` 3D previews |
| External optional compat (`Patchouli`, `RFToolsUtility` screens) | N/A | `done` | Standalone/excluded; documented in `THIRD_PARTY_NOTICES.md` and `README.md` |
