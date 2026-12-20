# Overworld

## Load when
- Tracing overworld loading, gameplay loops, scrolling, mosaic transitions, mirror warps, whirlpools, drowning recovery, bird, big doors, or special overworld (`SPOW`) transitions (`Module08`–`Module0B`).
- Locating Map32 quadrant tables (`bank_03.asm`, `bank_04.asm`), compressed overworld screen streams (`bank_0B.asm`, `bank_0C.asm`), Map16 definitions (`bank_0F.asm`), or overworld tile types (`bank_0F.asm`).
- Editing runtime Map16 mutations, liftables, peg puzzles, stake garden, or special overworld triggers (`bank_04.asm`, `bank_1B.asm`).

## Skip when
- Working on top-level `MODE` dispatch or interface submodes (`modules.md`).
- Working on dungeon/cave gameplay, room drawing, or room data (`underworld.md`).
- Debugging graphics decompression/VRAM DMA formats (also read `graphics.md` if needed).

---

## Bank Ownership Map

| File | Responsibility |
| --- | --- |
| `bank_02.asm` | `Module08_OverworldLoad` / `Module0A_OverworldSpecialLoad`, `Module09_Overworld` / `Module0B_OverworldSpecial` (submodes `$00`–`$2F`), `LoadAndBuildOverworldScreen` (and `_long`), `HandleOverworldTransitions`, `OverworldLoad_Map32HPointers` / `Map32LPointers`. |
| `bank_03.asm` | `Map32_TopLeft`, `Map32_TopRight`, plus stray tail items (`TrigTable`, `SpriteDraw_Hobo`, `HammerLandmine`, and underworld `ROOM DATA`). |
| `bank_04.asm` | `Map32_BottomLeft`, `Map32_BottomRight`, plus runtime Map16 mutation memory, peg puzzles, stake garden, Ganon's Tower flash, and special/return triggers. |
| `bank_0B.asm` | Compressed `OverworldMap32_Screen*` `_High`/`_Low` streams (first block, `$0B8000`–`$0BFE48`), free gap `NULL_0BFE49`, and four small tail helper routines (`$0BFE70`–`$0BFFF5`). |
| `bank_0C.asm` | Compressed `OverworldMap32_Screen*` `_High`/`_Low` streams (second block + special overworld screens, `$0C8000`–`$0CC0AA`), free gap `NULL_0CC0AB`, stopping before `Module00_Intro` (`$0CC100`). |
| `bank_0F.asm` | `Map16Definitions` (`$0F8000`–`$0FF4EF`) and `OverworldTileTypes` (`$0FFD94`–`$0FFF93`). |
| `bank_1B.asm` | Overworld liftables and Map16 drawing/stripe-update routines (`HandleOverworldLiftables`, `DrawPersistentMap16`, `DrawMap16Anywhere`, `UpdateMapWithStripes`). |
| `values.asm` | Canonical overworld screen ID list (`OW XX - Overworld screens`, starting at line 40; e.g. `00` Lost Woods, `07` Turtle Rock Portalway, `0F` Waterfall of Wishing). |

---

## Key Overworld WRAM / SRAM Symbols

Defined in `symbols_wram.asm` and `symbols_sram.asm`:

| Symbol | Address | Role (per source comments / usage) |
| --- | --- | --- |
| `INDOORS` | `$7E001B` | Zero outdoors; nonzero indoors. |
| `OWSCR` / `OWSCRH` | `$7E008A`–`$7E008B` | Current overworld screen ID. |
| `OWSCR2` / `OWSCR2H` | `$7E040A`–`$7E040B` | Copy of `OWSCR` (per comment). |
| `OWSCRSIZE` / `OWSCRSIZEH` | `$7E0712`–`$7E0713` | Overworld screen size. |
| `OWSCROLL` / `OWSCROLLH` | `$7E0716`–`$7E0717` | Overworld scroll state. |
| `MAP16OVERFLOW` | `$7E0718` | `$E8`-byte `BIG FREE RAM` block (`$7E0718`–`$7E07FF`); no `.asm` code directly reads or writes it. Per `symbols_wram.asm` comment, may be read on erroneous OW scroll map16 reads (written offscreen only) and is otherwise unused/safe as free RAM. |
| `OWTRAN` | `$7E0ABF` | Nonzero when Link completes an OW scroll transition (`#$01` in `OverworldScrollTransition`, `bank_02.asm` `$02BFE2`) or mirror warp (`#$08` in `MirrorWarp_Initialize`, `bank_02.asm` `$02B150`). Cleared (`STZ`) and checked as a nonzero gate by: **race game** (cleared by `RaceGameLady_Idle` `bank_0D.asm` `$0DCB9D`; disqualifies cheater in `Sprite_30_RaceGameGuy` `$0DCBFE`), **smithy** (cleared in `Smithy_ItAintFreeKid` `bank_06.asm` `$06B502`; checked in `Smithy_TemperInProgress` `$06B52F` to finish tempering), and **witch/magic shop** (cleared in `Witch_YouHaveShroom` `bank_05.asm` `$05E505`; checked by `SpawnPowder` `$05F539` and `MagicShopAssistant` `$05F8DE`). |
| `MIRRORXL` / `MIRRORXH` | `$7E1ABF` / `$7E1ACF` | Mirror portal X coordinates (arrays). |
| `MIRRORYL` / `MIRRORYH` | `$7E1ADF` / `$7E1AEF` | Mirror portal Y coordinates (arrays). |
| `MIRRORCOUNT` | `$7E1AFF` | Mirror portal count. |
| `SPO_OWSCRL` / `SPO_OWSCR2L` | `$7EC10C` / `$7EC100` | Cached overworld screen IDs for special overworld (`SPO_*`). |
| `EN_OWSCR` / `EN_OWSCR2L` | `$7EC14C` / `$7EC140` | Cached overworld screen IDs for entrance (`EN_*`). |
| `OWC_OWSCRL` | `$7EC213` | Cached overworld screen ID (`OWC_*`). |
| `OWFLG00`–`OWFLG9F` | `$7EF280`–`$7EF31F` | Persistent 1-byte overworld flags in WRAM save block. |

**`OWFLG*` bitfield** (per `symbols_sram.asm` comment): `.io. ..b.` — `i` (bit 6, `$40`) = item collected / lightning barrier destroyed, `o` (bit 5, `$20`) = overlay active, `b` (bit 1, `$02`) = bomb wall opened.

---

## Overworld Loop & Camera (`bank_02.asm`)

### Loading: `Module08_OverworldLoad` / `Module0A_OverworldSpecialLoad` (`$0282C9`)
Both labels share `$0282C9` and dispatch `SUBMODE` (`$11`) via `OverworldLoadSubmodules` (`$0282C3`):
- `$00`: `Module08_00_LoadProperties` (`$0282D1`) — sets `$99 = $82`, clears `$03F4`, calls `AdjustLinkBunnyStatus`, and branches on `MODE == $08` vs special overworld.
- `$01`: `Overworld_LoadSubscreenAndSilenceSFX1` (`$02AE3B`).
- `$02`: `Module08_02_LoadAndAdvance` (`$02EB1D`) — calls `JSR LoadAndBuildOverworldScreen`, sets `MODE = $10` (`Module10_SpotlightOpen`), and clears `$B0` and `$11`.

### Active Loop: `Module09_Overworld` / `Module0B_OverworldSpecial` (`$02A36C`)
Both labels share `$02A36C` (`#Module0B_OverworldSpecial:`) and dispatch `SUBMODE` (`$11`, `$00`–`$2F`) via `pool Module09_Overworld` `.submodules` (`$02A304`–`$02A362`). Key submodes and helpers:

| `$11` | Label | ROM Address | Notes |
| --- | --- | --- | --- |
| `$00` | `Module09_00_PlayerControl` | `$02A433` | Normal overworld gameplay. |
| `$01`, `$0F`, `$1A`, `$26` | `Module09_LoadAuxGFX` | `$02AA87` | Shared loader for auxiliary graphics (disables dam drain check on `$7EF2BB`). |
| `$03`, `$11` | `Module09_LoadNewMapAndGFX` | `$02AAC5` | Shared loader for new map and graphics (clears `$04C8`, `$04C9`). |
| `$04`, `$12` | `Module09_LoadNewSprites` | `$02AAEC` | Shared loader for new screen sprites. |
| `$09` | `Module09_09_OpenBigDoorFromExiting` | `$02AC49` | Big door animation when exiting. |
| `$0A` | `Module09_0A_WalkFromExiting_FacingDown` | `$02AB8E` | Exit walk-out facing down. |
| `$0B` | `Module09_0B_WalkFromExiting_FacingUp` | `$02ABC1` | Exit walk-out facing up. |
| `$0C` | `Module09_0C_OpenBigDoor` | `$02AC6B` | Big door opening animation. |
| `$1D` | `Module09_1D_MosaicEnterModule0A` | `$02ADF0` | Mosaic transition into `Module0A` (contains `Module09_1D_02_FBlankAndEnterModule0A` at `$02ADFF`). |
| `$1E` | `Module09_1E_MosaicLoadSpecialOverworld` | `$02AE0C` | Mosaic transition into `SPOW` (contains `Module09_1E_02_FBlankAndLoadSPOW` at `$02AE1B`). |
| `$23`, `$2C` | `Module09_MirrorWarp` | `$02B120` | Mirror warp transition (used in both `$23` and `$2C`). |
| `$28` | `LoadAndBuildOverworldScreen` | `$02EABD` | Rebuilds overworld screen (also called via `JSR` inside `bank_02.asm`; external callers use `LoadAndBuildOverworldScreen_long` at `$02B116`). |
| `$2A` | `Module09_2A_RecoverFromDrowning` | `$02B460` | Scrolls back to land after drowning. |
| `$2D` | `Module09_2D_WaitForBird` | `$02B358` | Immediate `RTS` while waiting for the flute bird. |
| `$2E` | `Module09_2E_Whirlpool` | `$02B359` | Whirlpool warp sequence. |
| `$2F` | `Module09_2F_CreateTurtleRockPortal` | `$02B459` | Calls `CreateTurtleRockPortal`. |

Other core `bank_02.asm` transition routines:
- `HandleOverworldTransitions` (`$02A8BB`): dispatches overworld edge/screen transitions.
- `StartOverworldScrollTransition` (`$05`, `$13`), `RunScrollOverworldTransition` (`$06`, `$14`), `Overworld_EaseOffScrollTransition` (`$07`, `$15`), `Overworld_FinalizeEntryOntoScreen` (`$08`), `StartOverworldMosaicTransition` (`$0D`, `$17`, `$24`), `Module09_FadeBackInFromMosaic` (`$16`, `$29`, at `$02AFEE`).

---

## Map32 Tables & `bank_03.asm` Tail

Each 32×32 metatile entry references four 12-bit Map16 IDs (packed 6 bytes per 4 entries: 4 low bytes + 2 high-nibble bytes, spanning `0x0000`–`0x227F` per source comments):
- `bank_03.asm`:
  - `Map32_TopLeft`: `$038000`–`$03B3BF`
  - `Map32_TopRight`: `$03B3C0`–`$03E77F`
- `bank_04.asm`:
  - `Map32_BottomLeft`: `$048000`–`$04B3BF`
  - `Map32_BottomRight`: `$04B3C0`–`$04E77F`

### Stray Items in `bank_03.asm` Tail
Do not assume `bank_03.asm` ends at `Map32_TopRight`:
- `TrigTable` (`$03E780`): 16-bit sine/trig lookup table (note entry `$03E79C` is `40`, a duplicate of the prior value).
- `SpriteDraw_Hobo` (`$03E9E0`): Hobo sprite draw routine (with `pool SpriteDraw_Hobo` above it).
- `HammerLandmine` (`$03EA01`): hammer landmine interaction check.
- `NULL_03EB8F` (`$03EB8F`): **`FREE ROM: 0x01`** per source comment.
- `; ROOM DATA` banner: underworld room data `RoomDataTiles_0100` (`$03EB90`) through `$03FFE4` (see `underworld.md`).
- `NULL_03FFE5` (`$03FFE5`–`$03FFFF`): **`FREE ROM: 0x1B`** per source comment.

---

## Compressed Overworld Screen Streams (`bank_0B.asm` & `bank_0C.asm`)

Each screen is stored as a pair of compressed streams (`OverworldMap32_ScreenXX_High` and `OverworldMap32_ScreenXX_Low`), terminated by `$FF`. Their 24-bit pointer tables live in `bank_02.asm`:
- `OverworldLoad_Map32HPointers`: `$02F6B1`
- `OverworldLoad_Map32LPointers`: `$02F891`

### `bank_0B.asm` (`$0B8000`–`$0BFFFF`)
- **Stream block**: `$0B8000` (`OverworldMap32_Screen00_High`; `_Low` at `$0B8004`) through `$0BFE48` (end of `OverworldMap32_Screen61_Low`).
  - **Order is not strictly sequential**: Light World screens `00`–`3E` (with several omitted where shared with Dark World) are followed by `40`–`61` interleaved with `0A`, `11`, `12`, and `17`.
- **`NULL_0BFE49`** (`$0BFE49`–`$0BFE6F`): **`FREE ROM: 0x27`** per source comment (**precedes** the tail code).
- **Tail helper code** (`$0BFE70`–`$0BFFF5`):
  - `Overworld_SetFixedColAndScroll` (`$0BFE70`): sets fixed color (e.g. `#307030` for `OW 80` Master Sword grove) and scroll.
  - `DragToLastEntrance` (`$0BFFA8`): starts with `JSL SaveDungeonKeys`.
  - `ResetSomeThingsAfterDeath` (`$0BFFBF`): clears post-death state (starts with `STZ.w $0345`).
  - `ResetAncillaAndLink` (`$0BFFEE`): calls `TerminateSelectInteractives`, tail-jumps to `ResetLinkProperties_A`.
- **`NULL_0BFFF6`** (`$0BFFF6`–`$0BFFFF`): **`FREE ROM: 0x0A`** per source comment.

### `bank_0C.asm` (`$0C8000`–`$0CC0FF`)
- **Stream block**: `$0C8000` (`OverworldMap32_Screen62_High`) through `$0CC0AA` (end of `OverworldMap32_Screen88_Low`).
  - Contains `62`–`7E` interleaved with `25`, `2A`–`2C`, `2E`–`2F`, `33`–`34`, `37`, `3B`–`3C`, `3F`, followed by special overworld screens `9E`, `97`, `9F`, `80`, `81`, `82`, `89`, `8A`, `96`, `95`, `9C`, `88`.
- **`NULL_0CC0AB`** (`$0CC0AB`–`$0CC0FF`): **`FREE ROM: 0x55`** per source comment.
- **Boundary**: Immediately followed by `Module00_Intro` at `$0CC100`.

---

## Map16 Mutation & Special Triggers (`bank_04.asm`)

| Label | ROM Address | Role |
| --- | --- | --- |
| `MemorizeMap16Change` | `$04E780` | Records a modified Map16 tile (ignores `MAP16.0DBF` cut grass and `MAP16.0DC3` dirt patch). |
| `HandlePegPuzzles` | `$04E7A7` | Checks `OW 07` (LW Turtle Rock portal screen) and `$7EF287` bit `$20`; otherwise branches to `HandleStakeGarden`. |
| `HandleStakeGarden` | `$04E804` | Checks `OW 62` (hammer peg field screen), increments `$04C8`, checks against `$0016` (22 pegs). |
| `FlashTowerAfterCrystals` | `$04E83C` | Dispatches via `SUBSUB` (`$B0`) for the post-crystal Ganon's Tower flash sequence. |
| `CheckForSpecialOverworldTrigger` | `$04E889` | Checks triggers for entering special overworld screens. |
| `GetMap16Object` | `$04E8DA` | Looks up the Map16 object at Link's coordinates (`$20`, etc.). |
| `CheckForReturnTrigger` | `$04E923` | Checks triggers for returning from special overworld screens. |

---

## Liftables & Map16 Updates (`bank_1B.asm`)

| Label | ROM Address | Role |
| --- | --- | --- |
| `HandleOverworldLiftables` | `$1BBF9D` | Handles spawning/updating liftable objects on the overworld. |
| `DrawPersistentMap16` | `$1BC97C` | Writes a persistent Map16 value into `$7E2000,X` and continues into `DrawMap16Anywhere`. |
| `DrawMap16Anywhere` | `$1BC983` | Draws a Map16 tile into the overworld tilemap. |
| `UpdateMapWithStripes` | `$1BC9DE` | Queues stripe updates for a modified overworld Map16 tile. |

---

## Map16 Definitions & Tile Types (`bank_0F.asm`)

- `Map16Definitions` (`$0F8000`–`$0FF4EF`): Overworld Map16 definitions. Each entry is four 16-bit VRAM tile words ordered top-left, top-right, bottom-left, bottom-right (per source comment). Covers `MAP16 0000`–`MAP16 0E9D`, followed by `NULL_0FF4F0` (**`FREE ROM: 0x290`**).
- `OverworldTileTypes` (`$0FFD94`–`$0FFF93`): `0x200` (512) bytes of overworld tile type definitions, followed by `NULL_0FFF94` (`$0FFF94`–`$0FFFFF`, **`FREE ROM: 0x6C`** per source comment).

## Related References (Optional)
- Also read `modules.md` for `Module08`–`Module0B` dispatch and `Module0E_07_OverworldMap` / `Module0E_0A_FluteMenu`.
- Also read `underworld.md` for the `bank_03.asm` room data tail and `UnderworldTileTypes` in `bank_0F.asm`.
