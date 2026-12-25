# RFTools Builder Parity Manifest

- **Upstream:** `McJtyMods/RFToolsBuilder` (MIT, `https://github.com/McJtyMods/RFToolsBuilder`)
- **Pinned branch / version:** `26.3_neo` (`26.3-10.0.4`)
- **Pinned commit SHA:** `82f1eea36f546caf557a98153c8e539a19270393`
- **Companion upstream (standalone MIT items/textures):** `McJtyMods/RFToolsBase` `26.3_neo` (`575ae9383c8311caaa3240eecbdc8b26858bf522`, MIT)
- **Target:** Standalone Marrow (`snap-a9c13590`, `marrow 0.3.8`, `SDK_SCHEMA_HASH = 0x32DE21984CBE9946`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Resource namespace:** `rftoolsbuilder`
- **Overall status:** `BLOCKED_ON_CORE` (untagged working slice; awaiting in-flight Pillar L `GAP-BG2-01/03/04/05` and `GAP-RFTB-01..05`)

## 1. Blocks (27 / 27 registered)

| ID (`rftoolsbuilder:*`) | Properties / Layer | BlockItem | Status | Notes |
| --- | --- | --- | --- | --- |
| `builder` | `facing` (4-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item + energy, `MCP1` drop preservation |
| `support_block` | `status=ok\|warn\|error`, translucent, replaceable | No | `blocked:GAP-RFTB-02,GAP-BG2-05` | Placement, 3 status colors, 26-connected RMB flood-fill work; same-block `skipRendering` and `getShadeBrightness=1.0` await core |
| `space_chamber` | none, cutout/noOcclusion, metal, 2.0, iron pick | Yes | `done` | 7 of 8 chamber corners |
| `space_chamber_controller` | none, cutout/noOcclusion, metal, 2.0, iron pick | Yes | `done` | 8-corner validation, auto-channel, wrench RMB + bell chime + GUI |
| `shield_block1` | none, solid, metal, 2.0, `BLK_ATTACK_INTERACT` | Yes | `done` | 256 blocks, 200k FE, 5k FE/t, 1x dmg, 1x cost |
| `shield_block2` | none, solid, metal, 2.0, `BLK_ATTACK_INTERACT` | Yes | `done` | 1,024 blocks, 200k FE, 5k FE/t, 1x dmg, 1x cost |
| `shield_block3` | none, solid, metal, 2.0, `BLK_ATTACK_INTERACT` | Yes | `done` | 4,096 blocks, 600k FE, 10k FE/t, 4x dmg, 2x cost |
| `shield_block4` | none, solid, metal, 2.0, `BLK_ATTACK_INTERACT` | Yes | `done` | 32,768 blocks, 1.2M FE, 30k FE/t, 4x dmg, 2x cost |
| `blue_shield_template_block` | none, translucent, glass, 0.3 | Yes | `done` | `force_translucent` model |
| `red_shield_template_block` | none, translucent, glass, 0.3 | Yes | `done` | `force_translucent` model |
| `green_shield_template_block` | none, translucent, glass, 0.3 | Yes | `done` | `force_translucent` model |
| `yellow_shield_template_block` | none, translucent, glass, 0.3 | Yes | `done` | `force_translucent` model |
| `shielding_solid` | `render,tex,tile,opaque` (80 states), -1.0 / 3.6M, immoveable | No | `blocked:GAP-RFTB-01,GAP-RFTB-02` | Unbreakable, wither/dragon immune, `MIMIC` via `Gpu.set_block_mimic`, `BEV_ENTITY_INSIDE`; selective collision, 24-bit RGB tint, `skipRendering`, `getLightDampening` await core |
| `shielding_translucent` | `render,tex,tile,opaque`, translucent, -1.0 / 3.6M | No | `blocked:GAP-RFTB-01,GAP-RFTB-02` | Animated `shield0..3` and `shieldstripes/shield0..3` + `shieldtransparent` |
| `shielding_cutout` | `render,tex,tile,opaque`, cutout, -1.0 / 3.6M | No | `blocked:GAP-RFTB-01,GAP-RFTB-02` | Used for `invisible` render mode (empty model) |
| `scanner` | `facing` (4-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item + energy |
| `composer` | `facing` (4-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item |
| `projector` | `facing` (4-way), solid, metal, 2.0, iron pick | Yes | `done` | Animated top texture, `PortBus` item + energy |
| `mover` | none, solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item |
| `mover_controller` | `facing` (6-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` energy |
| `vehicle_builder` | `facing` (6-way), solid, metal, 2.0, iron pick | Yes | `done` | `PortBus` item |
| `invisible_mover` | none, cutout empty model, -1.0 / 3.6M, random ticks | No | `blocked:GAP-RFTB-01` | Parked collision + orphan cleanup + panel click work; per-pos `originalState.getShape` awaits `IMITATE_SHAPE` |
| `mover_control` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | Page 1, 24-variant blockstate |
| `mover_control2` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | Page 2, 24-variant blockstate |
| `mover_control3` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | Page 3, 24-variant blockstate |
| `mover_control4` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | Page 4, 24-variant blockstate |
| `mover_status` | `facing` (6-way) + `horizfacing` (4-way), solid | Yes | `done` | 24-variant blockstate |

## 2. Items (16 upstream + 22 block-items + 5 standalone RFToolsBase companions = 43 / 43)

| ID (`rftoolsbuilder:*`) | Max Stack | Tab | Status | Notes |
| --- | --- | --- | --- | --- |
| `space_chamber_card` | 1 | Yes | `done` | RMB controller binds channel; RMB air opens Chamber Details |
| `superharvestingtool` | 1 | No | `done` | Internal netherite-tier pickaxe (2031 dur, 9.0 speed, tier 4) |
| `shape_card_def` | 1 | Yes | `done` | Build + Shield + Scanner + Composer + Projector + corner marking |
| `shape_card_void` | 1 | Yes | `done` | Voids blocks with filter, 3x3x3 guard, hardness FE |
| `shape_card_quarry` | 1 | Yes | `blocked:GAP-BG2-04` | Void-mask materials + dirt replace work; exact `Block.getDrops` awaits `roll_block_loot` |
| `shape_card_quarry_clear` | 1 | Yes | `blocked:GAP-BG2-04` | Same, leaves air |
| `shape_card_quarry_fortune` | 1 | Yes | `blocked:GAP-BG2-04` | Fortune III via `roll_block_loot` |
| `shape_card_quarry_clear_fortune` | 1 | Yes | `blocked:GAP-BG2-04` | Clearing Fortune III via `roll_block_loot` |
| `shape_card_quarry_silk` | 1 | Yes | `blocked:GAP-BG2-04` | Silk Touch I via `roll_block_loot` |
| `shape_card_quarry_clear_silk` | 1 | Yes | `blocked:GAP-BG2-04` | Clearing Silk Touch I via `roll_block_loot` |
| `shape_card_pump` | 1 | Yes | `done` | Pumps vanilla & modded source fluids (`block_meta.fluid_hash`) to `PortBus` tank, replaces with `quarryReplace`, preserves waterlogged host |
| `shape_card_pump_clear` | 1 | Yes | `done` | Same, leaves air |
| `shape_card_liquid` | 1 | Yes | `blocked:GAP-RFTB-05,GAP-BG2-04` | Water/lava + Nether vaporization work; modded `fluid_to_block` and custom-dim `WATER_EVAPORATES` await core (modded fluids refunded cleanly) |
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
| Builder `Quarry` / `Fortune` / `Silk` (+ clearing) | `blocked:GAP-BG2-04` | Void-mask (7 materials + tags), filter, `chunk_force`, `quarryReplace` work; non-voided loot fails closed awaiting `roll_block_loot` |
| Builder `Pump` / `Clearing Pump` | `done` | `1000` mB simulate-then-commit into `PortBus` fluid tank above/below |
| Builder `Liquid` | `blocked:GAP-RFTB-05,GAP-BG2-04` | Water/lava + Nether fizz work; modded `fluid_to_block` & custom-dim `WATER_EVAPORATES` blocked |
| Builder Space Chamber `Copy` / `Move` / `Swap` / `Back` (non-BE) | `done` | Overlap refusal, self-move guard, `AnchorMode` (4), `RotateMode` (4, basic `facing`/`axis`), `dimensionCostFactor` |
| Builder Space Chamber BE NBT transfer | `blocked:GAP-BG2-01` | Refuses/skips BEs cleanly without spilling or duping until `block_entity_nbt` / `set_block_entity_nbt` / `SET_BLOCK_SKIP_BE_SIDEEFFECTS` land |
| Builder / VehicleBuilder arbitrary `BlockState.rotate` | `blocked:GAP-BG2-04` | `facing`/`axis` rotated today; modded/complex states await `block_state_transform` |
| Builder Space Chamber `Entities` (same-dim + cross-dim player) | `done` | `player_teleport` (cross-dim) and `entity_set_pose` (same-dim) |
| Builder Space Chamber `Entities` (cross-dim non-player) | `blocked:GAP-RFTB-04` | Fails closed without charging FE awaiting `WorldWrite.entity_teleport` |
| Builder `Collect` (items + XP -> `experience_bottle`) | `done` | Filter, simulate-then-take, overflow buffer, exact 7 XP/bottle remainder conservation |
| Builder toggles (`Silent`, `Support`, `Entity`, `Loop`, `Wait/Skip`, `Hilight`, `Restart`, `RS`, `Infusion`) | `done` | All wired in GUI, C2S, simulation, and `RFTW` save |
| Builder `chunk_force`, `world_border`, `player_may_interact` | `done` | Released on disable/finish/break |
| Builder floating progress HUD & wireframe highlight | `done` | `Gpu.world_text_draw` + `Gpu.line_draw` (`BEAM_NO_DEPTH`) |
| Shape Card 2-corner sneak-RMB selection | `done` | Exact integer `ceil_mid` (no float drift at large coords) |
| Shield compose/decompose (template BFS + Shape Card + disjoint) | `done` | Restores exact template blocks (drops if occupied); left-click + wrench + GUI |
| Shield `MIMIC` camouflage | `done` | Chunk-baked via `Gpu.set_block_mimic` |
| Shield per-entity selective collision & `INVISIBLE`/mimic shape | `blocked:GAP-RFTB-01` | Ordered filter evaluation works in Blood; `MarrowBlock.getCollisionShape` ignores `EntityCollisionContext` |
| Shield 24-bit RGB `shieldColor`, `skipRendering`, `blockLight` | `blocked:GAP-RFTB-02` | Stored/synced/editable in GUI; host tint/cull/light-dampening flags awaited |
| Shield contact damage (`Generic` & online `Player`) | `done` | Every 10 ticks via `BEV_ENTITY_INSIDE`, tier `damageFactor` + infusion |
| Shield offline `Player` damage + Looting III shards | `blocked:GAP-RFTB-03` | Shards intentionally NOT consumed until Looting bonus is applied by core |
| Scanner incremental RLE scan + filter + output card | `done` | Bounded `surfaceAreaPerTick`, `ScanData` persisted in `RFTW` v1 |
| Composer 9 child slots + 9 ghost slots + op/flip/rot | `done` | Writes `SHAPE_COMPOSITION` to output card |
| Projector settings + 4-side N/S/W/E `ProjectorOpcode`s | `done` | `None,On,Off,Scan,Offset,Rot,Scale,GrayOn,GrayOff` |
| Projector 3D hologram (colored voxel / grayscale / scanline) | `done` | `Gpu.vfx_draw` rotating scaled cubes |
| Projector `renderBlockModels` + GUI 3D textured preview | `blocked:GAP-BG2-03` | Interactive 2D-projected voxel preview in GUIs today; awaits `Ui.block_scene` + `Gpu.block_scene_draw` (with `yaw_deg`/grayscale) |
| Vehicle Builder (`<= 16x16x16`, name, rotate) | `done` | Writes `VehicleData` into `vehicle_card` |
| Mover Controller 6-axis scan (128) + BFS + offset + dispatch | `done` | Multi-hop routing, occupied/broken-dest rollback |
| Mover passenger carry + `\` unmount + `mover_loop` sound | `done` | Server-side 20 Hz `entity_set_pose` + `SOUND_LOOP/UPDATE/STOP` |
| Mover smooth client-side `partialTicks` rider & textured blocks | `blocked:GAP-BG2-03,GAP-RFTB-05` | Colored-voxel moving vehicle + 20 Hz carry today |
| `PortBus` (item + fluid + energy) | `done` | Dynamic `.PortIo` on all machines; cross-mod `storagedrawers` compatible |
| Config (all 4 upstream categories + `freeEnergy` 0 FE) | `done` | `.bcfg` + `OPEN_CONFIG` + `/rftoolsbuilder config` (op-gated in MP) |

## 5. Recipes, Data, Audio, Keybinds, Locales, GUIs

| Surface | Count | Status | Notes |
| --- | --- | --- | --- |
| Recipes | 47 (25 vanilla + 17 `marrow:custom_crafting` + 5 companion) | `done` | All 17 `mcjtylib:copy_components` preserve `MCP1` + bucket remainders |
| Recipe advancements | 47 | `done` | Migrated to `26.4.1` format |
| Block loot tables | 27 (22 self-drop + 5 empty) | `done` | Stateful machines override via `suppress_vanilla_drops()` to preserve `MCP1` |
| Tags | 16 (`minecraft`, `rftoolsbuilder`, `c`) | `done` | `mineable/pickaxe`, `needs_iron_tool`, `wither_immune`, `dragon_immune`, `dontremoveme`, companion tags, `#c:*` |
| Creative tab | 1 (`rftoolsbuilder:rftoolsbuilder`) | `done` | Icon `rftoolsbuilder:builder`, linked by `id_hash` |
| Sound events | 1 (`rftoolsbuilder:mover_loop`) | `done` | Vorbis `.ogg` + subtitle key |
| Keybinds | 1 (`unmount_vehicle`, `\`) | `done` | Category `rftoolsbuilder:keys` |
| Locales | 2 (`en_us`, `ko_kr`) | `done` | All upstream keys + companion/subtitle keys |
| GUIs | 14 screens + `on_item_tooltip` | `done` (3D preview: `GAP-BG2-03`) | Clean-room native Minecraft 9-slice dark-slate UI (`kit_vanilla`) |
| External optional compat (`Patchouli`, `RFToolsUtility` screens) | N/A | `done` (excluded/standalone) | Documented in `THIRD_PARTY_NOTICES.md` and `README.md` |
