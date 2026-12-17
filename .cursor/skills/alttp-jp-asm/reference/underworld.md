# Underworld

## Load when
- Tracing dungeon/cave loading, gameplay loops, transitions, stairs, pits, or spotlight wipes (`Module06`, `Module07`, `Module0F`, `Module10`, `Module11`).
- Editing or decoding underworld room objects, doors, floors, or tilemap buffers in `bank_01.asm`.
- Locating room object/door streams, pointer tables, or free ROM boundaries across `bank_1F.asm`, `bank_0A.asm`, and `bank_03.asm`.
- Checking underworld tile-type collision/behavior tables in `bank_0F.asm` or room flags (`RMFLG*`) in `$7EF000`.

## Skip when
- Working on top-level `MODE` dispatch or interface submodes (`modules.md`).
- Working on overworld screens, Map32/Map16 data, or overworld triggers (`overworld.md`).
- Debugging graphics decompression/VRAM DMA formats (also read `graphics.md` if needed).

---

## Bank Ownership Map

| Concern | File(s) | Primary Contents |
| --- | --- | --- |
| **Gameplay loop & transitions** | `bank_02.asm` | `Module06_UnderworldLoad`, `Module07_Underworld` (submodes `$00`–`$1A`), `Module0F_SpotlightClose`, `Module10_SpotlightOpen`, `Module11_UnderworldFallingEntrance`. |
| **Room drawing & room helpers** | `bank_01.asm` | `DrawObjects` tables, `LoadAndBuildRoom`, `LoadRoomHeader`, `RoomDraw_*`, `DoorDrawRoutines`, `RoomData_TilemapPointers`, plus room-tag/door/push-block/water-overlay routines. |
| **Room pointer tables & data** | `bank_1F.asm` | `RoomData_ObjectDataPointers` (`$1F8000`), `RoomData_DoorDataPointers` (`$1F83C0`), and bulk `RoomDataTiles_*` / `RoomDataDoors_*` streams through `$1FFF4D`. |
| **Room data (continued)** | `bank_0A.asm` | `RoomDataTiles_*` / `RoomDataDoors_*` from `$0A8000` through `$0AB729` (`END OF ROOM DATA`), plus dungeon-map data (`DungeonMapRoomData_*` later in bank). |
| **Room data (caves/interiors)** | `bank_03.asm` | `ROOM DATA` tail (`RoomDataTiles_0100` at `$03EB90` through `$03FFE4`), tucked after Map32 tables and stray sprite code. |
| **Tile types** | `bank_0F.asm` | `CustomTileTypesOffset`, `UnderworldTileTypes`, `CustomUnderworldTileTypes`, `LoadDefaultTileTypes`, `LoadUnderworldTileTypes`. |
| **Quadrant upload builders** | `bank_00.asm` | `BuildBG2QuadrantForUpload` (`$00913F`), `BuildBG1QuadrantForUpload` (`$0091C4`). |

---

## Key Underworld WRAM / SRAM Symbols

Defined in `symbols_wram.asm` and `symbols_sram.asm`:

| Symbol | Address | Role (per source comments / usage) |
| --- | --- | --- |
| `INDOORS` | `$7E001B` | Nonzero when indoors (underworld/caves); zero outdoors. |
| `ROOM` / `ROOMH` | `$7E00A0`–`$7E00A1` | Current underworld room ID (`$0000`–`$013F`). |
| `PREVROOM` / `PREVROOMH` | `$7E00A2`–`$7E00A3` | Previous room ID. |
| `FLOOR` / `FLOORH` | `$7E00A4`–`$7E00A5` | Current floor (`FLOORH` never used/rewritten, only read with `FLOOR` sometimes, per comment). |
| `ROOMPROP` | `$7E00A8` | Room properties byte (contains `QUADV`/`QUADH` bits per comment). |
| `QUADH` / `QUADV` | `$7E00A9` / `$7E00AA` | Horizontal and vertical quadrant indicators. |
| `SUBSUB` | `$7E00B0` | Secondary submode index used inside stairs, falling, warp pads, pegs, etc. |
| `LAYER` | `$7E00EE` | Link's current layer. |
| `ROOMX3` / `ROOMX3H` | `$7E0110`–`$7E0111` | Room ID multiplied by 3 (for 24-bit pointer tables). |
| `RMFLGCUR` | `$7E0402` | Active room's working flags word. |
| `QUADOFF` / `QUADOFFH` | `$7E045C`–`$7E045D` | Quadrant offset. |
| `DLAYER` | `$7E0476` | Secondary layer variable ("similar to `LAYER`, but different", per comment). |
| `ROOMCOPY` / `ROOMCOPYH` | `$7E048E`–`$7E048F` | Mirrors `ROOM`. |
| `COLROOM` / `COLROOMH` | `$7E0ABD`–`$7E0ABE` | Set in rooms using color math for sprites; high byte unused (per comment). |
| `LAYERING` | `$7E0FB3` | Forces OAM allocation to consider entity layer to avoid ghosting in multi-layer rooms; also required for sprites to drop layers on mask `$1C` (per comment). |
| `ROOMSTRIPES` | `$7E1100` | Room stripe update buffer. |
| `RMFLG000`–`RMFLG13F` | `$7EF000`–`$7EF27E` | Persistent 16-bit room flags (`0x140` = 320 rooms, 2 bytes each) in WRAM save block. |

---

## Gameplay Modules (`bank_02.asm`)

### `Module06_UnderworldLoad` (`$02812E`)
- Clears `ROOM`, `PREVROOM`, `RMFLGCUR`, and `$7EC019`–`$7EC024`, then calls `LoadUnderworldEntrance` (`$028154`).
- Reads dungeon ID `$040C` (maps `DUNGEON 02` Hyrule Castle to `DUNGEON 00` Sewers; uses `-1` keys for `DUNGEON FF` caves), loads key count from `$7EF37C,X`, and calls `JSL RebuildHUD_Keys` (`$02816A`).
- Calls `JSR LoadAndDrawRoom` (`$028174`), `JSL LoadUnderworldTileTypes` (`$028177`), `JSL DecompressAnimatedUnderworldTiles` (`$028183`), `JSL LoadEveryObjectAttributeSet` (`$028187`), and `JSL InitializeTilesets` (`$028190`).

### `Module07_Underworld` (`$0286A4`)
Each frame calls `JSL HandleRoomLayerEffect` (`$0286A6`), indexes `pool Module07_Underworld` `.submodules` (`$02866E`) by `SUBMODE` (`$11`), calls `JSL PushBlock_Handler` (`$0286B4`), and when `$11 == $00` runs `SwapSpriteSheet1`, `HandleUnderworldCamera`, `HandleRoomTags`, `ProcessTorchesAndDoors`, optional `ClearAwayExplodingWall` (when `$0454 != 0`), and `Underworld_TryScreenEdgeTransition` (when `$6C == 0`). Finally calls `JSL OrientLampLightCone` (`$0286E3`) and applies camera offset adjustments.

| `$11` | Label | ROM Address | Notes |
| --- | --- | --- | --- |
| `$00` | `Module07_00_PlayerControl` | `$0287E0` | Normal play (checks freeze flags `$0112`, `$02E4`, `$0FFC`). |
| `$01` | `Module07_01_IntraroomTransition` | `$02887E` | Scrolling between quadrants within a room. |
| `$02` | `Module07_02_InterroomTransition` | `$028928` | Transitioning between rooms (calls `LoadAndBuildRoom`). |
| `$03` | `Module07_03_OverlayChange` | `$028B07` | Calls `ApplyRoomHolesOverlay`. |
| `$04` | `Module07_04_UnlockDoor` | `$028B0C` | Calls `UnlockKeyDoor`. |
| `$05` | `Module07_05_ControlShutters` | `$028B11` | Calls `OperateShutterDoors`. |
| `$06` | `Module07_06_FatInterRoomStairs` | `$028B16` | Wide inter-room stairs; steps via `$B0`. |
| `$07` | `Module07_07_FallingTransition` | `$028D29` | Pit fall to another room; steps via `$B0`. |
| `$08` | `Module07_08_NorthIntraRoomStairs` | `$028E0E` | Northward stairs within a room. |
| `$09` | `Module07_09_OpenCrackedDoor` | `$028F11` | Calls `OpenCrackedDoor`. |
| `$0A` | `Module07_0A_ChangeBrightness` | `$028F16` | Calls `OrientLampLightCone`. |
| `$0B` | `Module07_0B_DrainSwampPool` | `$028F2F` | Swamp Palace pool draining. |
| `$0C` | `Module07_0C_FloodSwampWater` | `$028F4C` | Calls `FloodSwampWater`. |
| `$0D` | `Module07_0D_FloodDam` | `$028F51` | Calls `FloodDam`. |
| `$0E` | `Module07_0E_SpiralStairs` | `$028F56` | Spiral staircase transition; steps via `$B0`. |
| `$0F` | `Module07_0F_LandingWipe` | `$02921F` | Spotlight landing wipe; steps via `$B0`. |
| `$10` | `Module07_10_SouthIntraRoomStairs` | `$028E8A` | Southward stairs within a room. |
| `$11`–`$13` | `Module07_11_StraightInterroomStairs` | `$029259` | **All three slots** (`$11`, `$12`, `$13`) point here; steps via `$B0`. |
| `$14` | `Module07_14_RecoverFromFall` | `$029422` | Respawn/scroll recovery from non-transition fall; steps via `$B0`. |
| `$15` | `Module07_15_WarpPad` | `$029575` | Dungeon warp tile; steps via `$B0`. |
| `$16` | `Module07_16_UpdatePegs` | `$029625` | Crystal switch peg toggle; steps via `$B0`. |
| `$17` | `Module07_17_PressurePlate` | `$0296C3` | Floor switch / pressure plate; steps via `$B0`. |
| `$18` | `Module07_18_RescuedMaiden` | `$029705` | Maiden rescue sequence; steps via `$B0`. |
| `$19` | `Module07_19_MirrorFade` | `$0297F2` | Mirror exit mosaic fade. |
| `$1A` | `Module07_1A_OpenTriforceDoor` | `$029811` | Calls `OpenTriforceDoor`. |

### Related Transition Modules (`bank_02.asm`)
- `Module0F_SpotlightClose` (`$02987D`): iris close transition (starts with `JSL HandleAllSprites`).
- `Module10_SpotlightOpen` (`$0299D2`): iris open transition (starts with `JSL HandleAllSprites`).
- `Module11_UnderworldFallingEntrance` (`$0299F4`): indexes `.vectors` by `SUBSUB` (`$B0`), including `Module_11_00_SetSongAndInit` (`$0299FC`), `Module11_02_LoadEntrance`, `Module11_04_FadeAndLoadQuadrants`, and `Module11_05_LoadQuadrants`.

---

## Room Drawing (`bank_01.asm`)

| Label | ROM Address | Role |
| --- | --- | --- |
| `DrawObjects` | `$018000` | Starts the object offset/routine tables (`.type1_data_offset`, `.type1_routine`, `.type2_data_offset`, `.type2_routine`, `.type3_data_offset`, `.type3_routine`). |
| `DoorDrawRoutines` | `$0186F0` | 4-entry `dw` table: `RoomDraw_Door_North`, `RoomDraw_Door_South`, `RoomDraw_Door_West`, `RoomDraw_Door_East`. |
| `RoomData_TilemapPointers` | `$0186F8` | 24-bit base pointers for tilemap rows/columns: `.upper_layer` (`$0186F8`, based at `$7E2000`) and `.lower_layer` (`$018719`, based at `$7E4000`). |
| `LoadAndBuildRoom` | `$01873A` | Main room builder (`JSL` target from `bank_02.asm`); calls `LoadRoomHeader`, reads `RoomData_ObjectDataPointers`, and builds tilemaps. |
| `RoomDraw_DrawAllObjects` | `$0188E4` | Walks the room object stream via `[$B7],Y` until `$FFFF` (layer terminator) or `$FFF0` (door marker). |
| `RoomDraw_DoorObject` | `$018916` | Decodes and draws a door object entry. |
| `RoomDraw_RoomObject` | `$01893C` | Decodes and dispatches a room object (types 1–3). |
| `RoomDraw_DrawFloors` | `$0189DC` | Draws the room's base floor tiles. |
| `LoadRoomHeader` | `$01B564` | Loads room header properties (also reads `RoomData_DoorDataPointers` at `$01B6C5`/`$01B7F7` later in `bank_01.asm`). |

### Key Outbound `JSL`s from `bank_01.asm`
- **State / flags**: `FullyUpdateRoomFlags` (`$02B861` in `bank_02.asm`), `FlipCrystalPegAttributes`, `ToggleStarTileGraphics`.
- **Quadrant / tilemap uploads**: `BuildBG1QuadrantForUpload` (`$0091C4` in `bank_00.asm`), `UpdateTilemapWithCommonObject`, `DrawLightenedThievesAtticHole`.
- **Effects / HDMA / dialog**: `PrepAndDisplayMessage` (`$1CFD69`), `AdjustWaterHDMAWindow` (and `_Horizontal`), `AdjustWaterVomit`, `PrepDamFloodHDMA`, `IrisSpotlight_ResetTable`, `AssertTranslucencySwap`, `RevertTranslucencySwap`.
- **Gameplay / entities**: `PushBlock_Slide`, `PushBlock_HandleFalling`, `CheckIfScreenIsClear`, `CheckIfRoomIsClear`, `AncillaAdd_BlastWall`, `AncillaAdd_DoorDebris`, `SpawnFallingDungeonPrize`, `SpawnImmediatelySmashedTerrain`, `ExtinguishTorch`, `PrepareDungeonExitFromBossFight`.

---

## Room Data Boundaries & Free ROM

1. **`bank_1F.asm` (pointer tables + main data)**:
   - `RoomData_ObjectDataPointers`: `$1F8000`–`$1F83BF` (`0x3C0` bytes = `0x140` / 320 `dl` entries; unused slots point to `RoomDataTiles_Empty` or `RoomDataTiles_LanmolasClone`).
   - `RoomData_DoorDataPointers`: `$1F83C0`–`$1F877F` (`0x3C0` bytes = 320 `dl` entries).
   - `RoomDataTiles_*` / `RoomDataDoors_*`: starts with `RoomDataTiles_Empty` at `$1F8780` (`RoomDataDoors_Empty` at `$1F8788`), runs through `RoomDataDoors_00A6` ending at `$1FFF4D`.
   - `NULL_1FFF4E`: `$1FFF4E`–`$1FFFFF` (**`FREE ROM: 0xB2`** per source comment).
2. **`bank_0A.asm` (continued room data)**:
   - Starts with `RoomDataTiles_0104` at `$0A8000`, runs through `RoomDataDoors_0123` ending at `$0AB729`.
   - Marked with `; END OF ROOM DATA` comment right after `$0AB729`.
   - `NULL_0AB72A`: `$0AB72A`–`$0AB74F` (**`FREE ROM: 0x26`** per source comment), immediately followed by `Module0E_0A_FluteMenu` (`$0AB750`).
3. **`bank_03.asm` (cave/interior room data tail)**:
   - Marked with `; ROOM DATA` comment; runs from `RoomDataTiles_0100` (`$03EB90`) through `$03FFE4`.
   - `NULL_03FFE5`: `$03FFE5`–`$03FFFF` (**`FREE ROM: 0x1B`** per source comment).
4. **Unused room object IDs**: Listed in `resources/unused.txt` (starts with `; Unused room objects`, covering IDs like `011`–`018`, `035`, `047`–`04A`, `054`, `095`–`096`, `0BC`–`0BD`, `0D3`–`0D6`, `0E9`–`0F5`, etc.).

---

## Tile-Type Tables (`bank_0F.asm`)

| Label | ROM Address | Size / Notes |
| --- | --- | --- |
| `Map16Definitions` | `$0F8000`–`$0FF4EF` | Overworld Map16 definitions (four 16-bit words per entry, per source comment; included here for bank-boundary clarity). |
| `NULL_0FF4F0` | `$0FF4F0`–`$0FF77F` | **`FREE ROM: 0x290`** per source comment. |
| `CustomTileTypesOffset` | `$0FF780`–`$0FF7A9` | 16-bit offset table into `CustomUnderworldTileTypes` indexed by `$7E0AA2`. |
| `UnderworldTileTypes` | `$0FF7AA`–`$0FF929` | `0x180` bytes of default underworld tile types. |
| `CustomUnderworldTileTypes` | `$0FF92A`–`$0FFD29` | `0x400` bytes (8 sets of `0x80` bytes each, `set 00`–`set 07`). |
| `LoadDefaultTileTypes` | `$0FFD2A` | Copies `UnderworldTileTypes` `+$000`–`+$13F` to `$7EFE00`–`$7EFF3F`, and `+$140`–`+$17F` to `$7EFFC0`–`$7EFFFF` (leaving `$7EFF40`–`$7EFFBF` open). |
| `LoadUnderworldTileTypes` | `$0FFD65` | Uses `$7E0AA2` → `CustomTileTypesOffset` to copy `0x80` bytes from `CustomUnderworldTileTypes` into `$7EFF40`–`$7EFFBF`. |

---

## Key Shared Constraints

- **Tilemap buffers & quadrant uploads**: Room drawing writes upper-layer tilemaps to `$7E2000` and lower-layer tilemaps to `$7E4000` (`RoomData_TilemapPointers`). `bank_00.asm` builds BG2/BG1 quadrants for VRAM upload via `BuildBG2QuadrantForUpload` (`$00913F`) and `BuildBG1QuadrantForUpload` (`$0091C4`). Note a source comment at `BuildBG1QuadrantForUpload` warns its `ROOMTAG 19` check never triggers as effect 1 and reads `$0405`, which is always `$00`.
- **Room flags bitfield (`RMFLG000`–`RMFLG13F`, `$7EF000`–`$7EF27E`)**: 16-bit word formatted `dddd bkut sehc qqqq` (per `symbols_sram.asm` comment): `d` = doors opened (descending 0–3), `b` = boss kill / heart container, `k` = key / heart piece / crystal (unused for crystals, prevents dropping), `u` = chest 5 / 2nd key / heart piece, `t` = chest 4 / rupee floor / swamp drains / bombable floor / mire wall, `s` = chest 3 / PoD or Desert wall, `e` = chest 2, `h` = chest 1, `c` = chest 0, `q` = quadrant visits (`nw, ne, sw, se`). Updated persistently via `FullyUpdateRoomFlags` (`$02B861`).
- **Multi-layering (`LAYERING`, `$7E0FB3`)**: Must be set in multi-layer rooms so OAM allocation respects entity layers and sprites can drop to the other layer on mask `$1C` (per `symbols_wram.asm` comment).
- **Sprite color math (`COLROOM`, `$7E0ABD`)**: Set in rooms using color math for sprites; `symbols_wram.asm` also notes a downstream variable takes `$0E00` or `$0000` depending on `COLROOM`.

## Related References (Optional)
- Also read `modules.md` for `MODE`/`SUBMODE` dispatch and `Module0E_03_UnderworldMap`.
- Also read `overworld.md` for `OverworldTileTypes` and the rest of `bank_03.asm`.
