# Collision Maps, Room Tags, and Tile Behaviors

## Load when
- Working on dungeon room tags (`TAG1`/`TAG2`), kill rooms, shutter triggers, push-block chests, torch puzzles, water gates, or moving walls.
- Indexing `COLMAPA`/`COLMAPB`, `Map16Definitions`, `UnderworldTileTypes`, `CustomUnderworldTileTypes`, or `OverworldTileTypes`.
- Tracing Link's tile collision (`ExecuteTileDetection`, `TileBehavior_*`, `SCRAP0A`, `TACT*` bitfields).
- Calling or debugging sprite/ancilla tile collision, hitbox overlap, or bombable wall/floor detection.

## Skip when
- Working on room object drawing/headers (see `underworld.md` instead).
- Working on overworld Map32 decompression or screen streaming (see `overworld.md` instead).

*Optional sibling references:* also read `underworld.md` for `Module07_Underworld` and `ProcessTorchesAndDoors`, `link.md` for `LINKDO` (`$7E005D`) handlers that consume `TACT*` flags, `sprites.md` for sprite motion/hitboxes, or `ancilla.md` for bomb/boomerang/hookshot callers.

---

## 1. Room Tags (`bank_01.asm`)

Room tags are dungeon-only room scripts. *Note:* `values.asm` has no `ROOMTAG` section; the canonical enum is the vector table `pool HandleRoomTags` `.vectors` (`bank_01.asm`, `$01C27D`–`$01C2FB`).

### Variables (`symbols_wram.asm`)

| Symbol | Address | Role |
|---|---|---|
| `TAG1` / `TAG2` | `$7E00AE` / `$7E00AF` | Active room tag 1 and room tag 2 IDs (`$00`–`$3F`). |
| `NOTAG` | `$7E04C7` | When nonzero, `HandleRoomTags` skips running both tags (and clears `NOTAG` on exit). |
| `SHUTTER` | `$7E0468` | Flags shutter doors being down (cleared/toggled to open/close; sets `SUBMODE` `$11 = $05`). |
| `PUSHFLIP` | `$7E0641` | Push-block switch state used by `RoomTag_OperateBlockDoor`. |
| `SPRTAG` | `$7E0642` | Set nonzero by sprites/pull switches to trigger room tags. |
| `SOMBTN` | `$7E0646` | Set by Cane of Somaria block when resting on a switch. |

### Execution Flow

Called from `Module07_Underworld` (`bank_02.asm`, `$0286C7`) when `SUBMODE` (`$11`) is `$00`:
- `HandleRoomTags` (`bank_01.asm`, `$01C2FD`, `RTL`): Exits (clearing `NOTAG`) if `$04C7 != 0`. Otherwise runs `SEP #$30`, calls `DetectStaircase` (`$01C329`), runs `TAG1` (`$AE`) with **`$0E = $00`**, then runs `TAG2` (`$AF`) with **`$0E = $01`**, then clears `NOTAG` (`$04C7`).
- Shared exit helpers: `RoomTag_DirtyExit` (`$01C325`, `PLA` then fall through), `RoomTag_FastExit` (`$01C326`, `SEP #$30`), `RoomTag_Nothing` (`$01C328`, `RTS`).
- Handlers read `LDX.b $0E` / `LDA.b $AE,X` to inspect whichever tag slot is currently executing.

### Tag Families (`HandleRoomTags.vectors`, `$01C27D`)

Three repeating 9/10-entry spatial trigger blocks share `RoomTag_NorthWestTrigger` (`$01C432`) through `RoomTag_QuadrantTrigger` (`$01C461`) and `RoomTag_RoomTrigger` (`$01C4BF`). `RoomTag_QuadrantTrigger` branches on the tag ID in `$AE,X`:

| ID Range | Action | Helper (`bank_01.asm`) |
|---|---|---|
| `$01`–`$09` | Kill all enemies on quadrant/half/side → open shutters | `RoomTag_OperateKillDoor` (`$01C498`, `CheckIfScreenIsClear` `$09AF32` → `#RoomTag_OperateShutters` `$01C49E`) |
| `$0A` | Kill all enemies in full room → open shutters | `RoomTag_RoomTrigger` (`$01C4BF`) → `RoomTag_FullRoomKillCheck` (`$01C4D3`, `CheckIfRoomIsClear` `$09AF61`) |
| `$0B`–`$13` | Push-block state toggles shutters (same 9 spatial slots as `$01`–`$09`) | `RoomTag_OperateBlockDoor` (`$01C477`, compares `PUSHFLIP ^ 1` to `SHUTTER`) |
| `$29`–`$31` | Kill all enemies on quadrant/half/side → reveal chest | `RoomTag_OperateKillChest` (`$01C46D`, `CheckIfScreenIsClear` → `RoomTag_OperateChestReveal`) |
| `$32` | Kill all enemies in full room → reveal chest | `RoomTag_RoomTrigger` (`$01C4BF`, `CheckIfRoomIsClear` → `RoomTag_OperateChestReveal`) |

Other notable tags (all in `bank_01.asm`):
- **Doors / switches:** `$14` `RoomTag_PullSwitchDoor` (`$01C4E7`), `$15` `RoomTag_PrizeTriggerDoor` (`$01C508`), `$16` `RoomTag_SwitchTrigger_HoldDoor` (`$01C541`), `$17` `RoomTag_SwitchTrigger_ToggleDoor` (`$01C599`), `$33` `RoomTag_TorchPuzzleDoor` (`$01C629`), `$3D` `RoomTag_GanonDoor` (`$01C767`).
- **Water / dam:** `$18` `RoomTag_WaterOff` (`$01CA94`), `$19` `RoomTag_WaterOn` (`$01CB1A`), `$1A` `RoomTag_WaterGate` (`$01CB49`), `$1B` `RoomTag_DamGate` (`$01CBFF`, stub `RTS`).
- **Moving / exploding walls:** `$1C` `RoomTag_MovingWall_East` (`$01C8D4`), `$1D` `RoomTag_MovingWall_West` (`$01C98B`), `$1E`/`$1F` `RoomTag_MovingWallTorchesCheck` (`$01CA17`), `$20` `RoomTag_Switch_ExplodingWall` (`$01C67A`), `$28` `RoomTag_PullSwitchExplodingWall` (`$01C685`).
- **Holes / traps:** `$21` `RoomTag_Holes0` (`$01CC00`), `$22` `RoomTag_ChestHoles0`, `$23` `RoomTag_Holes1`, `$24` `RoomTag_Holes2`, `$34`–`$37` `RoomTag_Holes3`–`6`, `$39`–`$3A` `RoomTag_Holes7`–`8`, `$3B` `RoomTag_ChestHoles8`.
- **Chests / blocks / bosses:** `$25` `RoomTag_GetHeartForPrize` (`$01C709`), `$26` `RoomTag_KillRoomBlock` (`$01C7A2`), `$27` `RoomTag_TriggerChest` (`$01C7CC`), `$38` `RoomTag_Agahnim` (`$01C74E`), `$3C` `RoomTag_PushBlockForChest` (`$01C7C2`), `$3E` `RoomTag_TorchPuzzleChest` (`$01C8AE`), `$3F` `RoomTag_RekillableBoss` (`$01C4DB`).

---

## 2. Collision Maps & Tile Type Tables

### `COLMAPA` / `COLMAPB` (`symbols_wram.asm`)

| Symbol | Address | Size | Underworld meaning | Overworld meaning (per comment) |
|---|---|---|---|---|
| `COLMAPA` | `$7F2000` | `$1000` (4 KB) | Upper layer (`LAYER == $00`, BG2) tile types, 1 byte per 8×8 tile. | Decompiled Map16 transfer buffer (not used for collision lookup). |
| `COLMAPB` | `$7F3000` | `$1000` (4 KB) | Lower layer (`LAYER == $01`, BG1) tile types, 1 byte per 8×8 tile. | Continuation of Map16 stripe buffer for BG1/BG2. |

- **Underworld geometry & stride:** Each room is 512×512 px = **64×64** 8×8 tiles (`$40 × $40 = $1000` bytes). Row stride is **`$40`** bytes (e.g. `DetectStaircase` `$01C33B`–`$01C351` computes `(Y & $01F8) << 3 | (X & $01F8) >> 3`, then ORs `$1000` when `LAYER` `$EE != $00` to switch from `COLMAPA` to `COLMAPB`).
- **Overworld lookup:** `GetOverworldTileType` (`bank_00.asm`, `$00882E`) does *not* read `COLMAPA`/`COLMAPB`. It indexes the active overworld Map16 tilemap in **`$7E2000`** using `$0708`–`$070E` scroll/mask offsets, selects the 8×8 quadrant inside `Map16Definitions` (`bank_0F.asm`, `$0F8000`), masks `AND.w #$01FF`, and reads `OverworldTileTypes,X` (`bank_0F.asm`, `$0FFD94`). Tile types `$10`–`$1B` (slopes) have additional flip-bit adjustment after `$008874`.
- **Layer convention note:** `symbols_wram.asm` comments describe `COLMAPA` as "Layer 1" and `COLMAPB` as "Layer 2", while `LAYER` (`$7E00EE`) comments specify `$00` = upper layer (BG2, maps to `COLMAPA` `$7F2000`), `$01` = lower layer (BG1, maps to `COLMAPB` `$7F3000`), `$02` = jumping, `$03` = lower-layer spiral stairs. Underworld `LAYCPL` (`$7E046C`) controls dual-layer coupling (e.g. `CheckSpriteTileCollision` checks both layers when `$046C != $00`, stopping after layer 1 if `$046C == $04`).

### Tile Type ROM Tables (`bank_0F.asm`)

| Label | Address | Role |
|---|---|---|
| `Map16Definitions` | `$0F8000` | 8-byte entries (four 16-bit 8×8 tile words) per Map16 tile ID. |
| `CustomTileTypesOffset` | `$0FF780` | 16-bit offsets into `CustomUnderworldTileTypes`, indexed by `$7E0AA2`. |
| `UnderworldTileTypes` | `$0FF7AA` | Base underworld tile type table (`$180` bytes). |
| `CustomUnderworldTileTypes` | `$0FF92A` | `$400` bytes (8 sets × `$80` bytes, `set 00`–`set 07`). |
| `LoadDefaultTileTypes` | `$0FFD2A` | Copies `UnderworldTileTypes +$000..+$13F` → `$7EFE00..$7EFF3F` and `+$140..+$17F` → `$7EFFC0..$7EFFFF` (leaving `$7EFF40..$7EFFBF` open). |
| `LoadUnderworldTileTypes` | `$0FFD65` | Copies `$80` bytes from `CustomUnderworldTileTypes` (via `$0AA2` → `CustomTileTypesOffset`) into `$7EFF40..$7EFFBF`. |
| `OverworldTileTypes` | `$0FFD94` | Overworld 8×8 tile type table (indexed by tile number `& $01FF`). |

Generalized tile interaction types in `values.asm` (lines 656–660): `$00` Nothing, `$01` Collision, `$02` Short collision, `$03` Stairs, `$04` Ledge. Full per-ID `TILETYPE XX` table starts at `values.asm` line 663 (`$00`–`$FF`, including `$B0`–`$BD` Somaria tracks, `$C0`–`$CF` torches, `$F0`–`$FF` door tiles).

---

## 3. Link Tile Collision & Tile-Act System (`bank_07.asm`)

### `SCRAP0A` 4-Bit Quadrant Convention (`symbols_wram.asm`, lines 53–71)

During tile-act detection, `SCRAP0A` (`$7E000A`) holds the single-bit mask (`abcd`) for the corner currently being sampled relative to Link (`L`):
- `a` (bit 3, `$08`) = north-west · `b` (bit 2, `$04`) = north-east · `c` (bit 1, `$02`) = south-west · `d` (bit 0, `$01`) = south-east.
- Many `TACT*` bytes pack two 4-bit quadrant fields (high nibble + low nibble).

### Dispatchers

- `ExecuteTileDetection` (`bank_07.asm`, `$07D9C1`): Enters with `$0A` = bit to set; uses `$06` = tile ID; typically outputs flags into `$0C` / `$0E`. Branches on `INDOORS` (`$1B`):
  - **Underworld:** `ExecuteTileDetection_underworld` (`$07D9CA`) computes `(($00 & $FFF8) << 3) + ($02 & $003F)`, adds `$1000` if `LAYER` (`$EE`) != `$00`, reads `$7F2000,X`, and dispatches via `pool ExecuteTileDetection_underworld` `.vectors` (`$07D7C1`). *Source comment bug at `$07D9E5`:* checking `$EE` directly means tiles won't be detected on the proper layer during dungeon/layer swaps.
  - **Overworld:** `ExecuteTileDetection_overworld` (`$07DC13`) calls `GetOverworldTileType` (`$00882E`), forces tile `$00` if `CHEAT` (`$7E037F`) is nonzero, and dispatches via `pool ExecuteTileDetection_overworld` `.vectors` (`$07DA13`).
  - **Item hook:** `#TileBehavior_HandleItemAndExecute` (`$07DC33`) calls `HandleItemTileAction`.

### Key `TACT*` Symbols (`symbols_wram.asm`)

| Symbol | Address | Property |
|---|---|---|
| `TACTSLOPEO` / `TACTSLOPEU` | `$7E0038` / `$7E0039` | Outer / inner slope. |
| `TACTSTAIR` / `TACTPIT` | `$7E0058` / `$7E0059` | Manual stairs / pits (skipped if `SOMPLAT` `$02F5 != 0`). |
| `TACTSLOPI` / `H` | `$7E006E`–`$7E006F` | Slope index. |
| `TACTAUTOST` / `H`, `TACTMCACHE` | `$7E02C0`–`$7E02C2` | Auto-stairs / mask cache. |
| `TACTCHEST` / `H`, `TACTCHEST2` | `$7E02E5`–`$7E02E7` | Chests. |
| `TACTSPIKE`, `TACTSPLQ`, `TACTBRK` | `$7E02E8`, `$7E02EE`, `$7E02EF` | Spikes / plaques / breakables. |
| `TACTHOOK` / `TACTRUP` | `$7E02F6` / `$7E02F7` | `dddd hhhh` flaggable doors + hookshottables / `bbbb rrrr` rupee tiles (low/high). |
| `TACTMASK0C` / `H`, `MASK0CON` | `$7E0320`–`$7E0322` | Overlay mask `$0C` (high byte written, unused); `MASK0CON` = `.... ..vh`. |
| `TACTDEEPW` / `H`, `TACTJW` / `H` | `$7E0341`–`$7E0344` | Deep water / jump-into-water. |
| `TACTICE` / `H` | `$7E0348`–`$7E0349` | Slippery ice. |
| `TACTMASK1C` / `H` | `$7E034C`–`$7E034D` | Overlay mask `$1C` (`.... mmmm`; high byte written, unused). |
| `TACTTHICK` / `TACTSHALLOW` / `TACTDIG` | `$7E0357`–`$7E035C` | Thick grass, shallow water, diggable ground (2 bytes each). |
| `TACTLIFTC` / `H` | `$7E0366`–`$7E0367` | Liftable tile check. |
| `TACTHOPNS` / `TACTHOPHD`, `TACTSD`, `TACTEP` | `$7E036D`–`$7E0370` | Ledge hop N/S, ledge hop H/diag, shutter door, entrance/plaque. |
| `TACTBELTUD` / `TACTBELTLR` | `$7E03F1` / `$7E03F2` | Conveyor belts (up/down, left/right). |

### Key `TileBehavior_*` Hooks (`bank_07.asm`)

- **Core / masks:** `TileBehavior_StandardCollision` (`$07DC39`), `TileBehavior_Nothing` (`$07DC3D`), `TileBehavior_NothingOW` (`$07DE44`), `TileBehavior_OverlayMask_0C` (`$07DC81`), `TileBehavior_OverlayMask_1C` (`$07DCAB`).
- **Hazards:** `TileBehavior_Pit` (`$07DC74`, sets `TACTPIT` `$59` unless `SOMPLAT` `$02F5 != 0`), `TileBehavior_Spike` (`$07DD9A`), `TileBehavior_SpikeFloor` (`$07DDB3`). *Source comment bug at `TileBehavior_Spike` (`$07DD9A`):* runs in 16-bit M, so `LDA.w $0FFC` reads both `NOMENU` (`$0FFC`) and `AVALANCHE` (`$0FFD`), making spike damage impossible while boulders are active on Death Mountain.
- **Water / ice / conveyors:** `TileBehavior_DeepWater` (`$07DC9F`), `TileBehavior_ShallowWater` (`$07DD04`), `TileBehavior_ShortWaterLadder` (`$07DCA5`), `TileBehavior_UnusedDeepWater` (`$07DD45`), `TileBehavior_GanonIce` (`$07DC87`), `TileBehavior_PalaceIce` (`$07DC8D`), `TileBehavior_Conveyor_Upwards` (`$07DE12`), `_Downwards` (`$07DE16`), `_Leftwards` (`$07DE1E`), `_Rightwards` (`$07DE23`), `TileBehavior_Conveyor` (`$07DE2A`).
- **Stairs / ledges / warps / doors:** `TileBehavior_NorthSingleLayerStairs` (`$07DC5B`), `TileBehavior_NorthSwapLayerStairs` (`$07DC66`), `TileBehavior_ManualStairs` (`$07DC6F`), `TileBehavior_SouthSingleLayerStairs` (`$07DD86`), `TileBehavior_SouthSwapLayerStairs` (`$07DD8A`), `TileBehavior_Ledge_South` (`$07DE96`), `_North` (`$07DEA4`), `_EastWest` (`$07DEAE`), `_NorthDiagonal` (`$07DEB8`), `_SouthDiagonal` (`$07DEC6`), `TileBehavior_Warp` (`$07DEE8`), `TileBehavior_ShutterDoor` (`$07DCD3`), `TileBehavior_Door` (`$07DCF3`), `TileBehavior_Entrance` (`$07DE38`).
- **Interactables / dash:** `TileBehavior_CrystalPeg_Up` (`$07DE00`), `TileBehavior_Hookshottables` (`$07DDCA`), `TileBehavior_Liftable` (`$07DE67`), `TileBehavior_ThickGrass` (`$07DE4A`), `TileBehavior_DiggableGround` (`$07DE50`), `TileBehavior_BonkRocks` (`$07DF02`), `TileBehavior_GraveStone` (`$07DEF2`), `TileBehavior_HylianPlaque` (`$07DEFA`), `TileBehavior_Chest` (`$07DD53`), `TileBehavior_MinigameChest` (`$07DE2E`), `TileBehavior_LightableTorch` (`$07DC97`), `TileBehavior_RupeeTile` (`$07DDE0`).

---

## 4. Sprite & Ancilla Tile Collision

### Sprites (`bank_06.asm` / `bank_1D.asm`)

- `CheckSpriteTileCollision_long` (`bank_06.asm`, `$06E49C`, `RTL`): Switches `DB = $06`, calls `CheckSpriteTileCollision` (`$06E4B1`), restores `DB`, and returns **`SPR0COL,X` (`$0E70,X`) in `A`**.
- `CheckSpriteTileCollision_bank1D` (`bank_1D.asm`, `$1D8094`, `RTS`): Local wrapper calling `JSL CheckSpriteTileCollision_long`.
- **Single vs dual layer (`$06E4B1`):** Clears `$0E70,X`. If `SPR0COLPROP,X` (`$0F60,X`) bit 7 is set, or `LAYCPL` (`$046C`) is `$00`, calls `CheckSpriteTileCollisionSingleLayer` (`$06E4E1`) once. Otherwise saves `$0F20,X` in `$0FB6`, checks layer 1 (`$0F20,X = $01`), restores if `$046C == $04`, else also checks layer 0 (`$0F20,X = $00`) and restores via `CheckSpriteTileCollision_set_layer` (`$06E4A7`).
- **`SPR0COL` (`$7E0E70,X`) result bitfield** (`CheckTileInDirection.direction_flag`, `$06E729`–`$06E72C`, and `$06E588`–`$06E59F`):
  - Bit 0 (`$01`): right · Bit 1 (`$02`): left · Bit 2 (`$04`): down · Bit 3 (`$08`): up.
  - Bit 5 (`$20`): overlay mask `$0C` transition when previous tile `$7FFABC,X` was `$1C` (after `SpriteFall_AdjustPosition`).
  - Also applies conveyor motion via `ApplyConveyorToSprites` (`$06E5A9`) for tile types `$68`–`$6B` (and for `TILETYPE 08` deep water when `$046C == $04`, using `$6A`).
  - If `SPR0OAMHARM,X` (`$0E40,X`) bit 5 (`$20`) is set, takes a simplified check path that increments `$0E70,X` on hit (`$06E4EF`).
- **Hitbox overlap:** `CheckIfHitboxesOverlap_long` (`bank_06.asm`, `$0683E6`, `RTL`) wraps `CheckIfHitboxesOverlap` (`$06F83C`). Compares two 2D AABBs (X at `+$00`, Y at `+$01`) using `$00/$08` (pos A low/high), `$02` (size A), `$04/$0A` (pos B low/high), `$06` (size B). Returns **carry set (`SEC`) on overlap, carry clear (`CLC`) on no overlap** (exiting via `BCC .no_overlap` at `$06F863`, or `BNE .no_overlap` at `$06F85A` when high byte differs beyond signed range).

### Ancillae (`bank_08.asm`)

- `Ancilla_CheckTileCollision_long` (`bank_08.asm`, `$08923B`, `RTL`): Wraps `#Ancilla_CheckTileCollision` (`$088981`). Also has `Ancilla_CheckTileCollision_staggered` (`$08897B`, skips every other frame via `(X ^ FRAME) & 1`), `Ancilla_CheckTileCollision_targeted` (`$088A26`), and `Ancilla_CheckTileCollision_Class2_long` (`$089243` → `Ancilla_CheckTileCollision_Class2`, `$088BCF`).
- Outdoors when `$0280,X != 0`, clears `ANC0TILE,X` (`$03E4,X`, 5-byte array for front slots `0..4` only) and returns `CLC`. Indoors checks `LAYCPL` (`$046C`) and adjusts by BG1−BG2 scroll delta (`$E0 - $E2`, `$E6 - $E8`) when `$046C < $03`.

### Bombable Detection (`bank_01.asm` / `bank_1B.asm`)

- `FindBombableThings` (`bank_01.asm`, `$01D1F2`): Dispatches on `MODE` (`$10`). If `$07` (underworld), falls into `FindBombableUnderworldThings` (`$01D1FC`), which indexes `COLMAPA` (`$7F2000,X`) around `(Y=$00, X=$02)` offset by `-$0082`, checking for `TILETYPE 62` (bombable floor) and `$F0`–`$FF` (door tiles). Otherwise executes `JML FindBombableOverworldThings` (`bank_1B.asm`, `$1BC0F8`).
