# Game Modules

## Load when
- Tracing the main game-mode state machine (`MODE` `$7E0010`, `SUBMODE` `$7E0011`, `SUBSUB` `$7E00B0`, `INTSUB` `$7E0200`).
- Finding which ROM bank owns a top-level module (`00`–`1B`), an interface submode (`Module0E_Interface`), or a cross-bank `JSL` boundary.
- Inspecting shared/unused module slots (`08`/`0A`, `09`/`0B`, `0C`, `0D`, `0E` submode `06`) or story/ending module entry points.

## Skip when
- Working strictly inside dungeon room drawing/data (`underworld.md`) or overworld Map32/Map16 data (`overworld.md`).
- Debugging NMI/OAM/VRAM timing or sprite internals beyond their entry labels (also read `frame.md` if tracing the NMI loop in detail).

---

## Core State Variables

Defined in `symbols_wram.asm` (direct page maps to bank `$7E` page `$00` while `D = $0000`, except during IRQ polyhedral drawing per source comment):

| Symbol | Address | Role (per `symbols_wram.asm` / usage) |
| --- | --- | --- |
| `SCRAP00`–`SCRAP05` | `$7E0000`–`$7E0005` | Volatile scratch bytes; `$03`–`$05` hold the 24-bit jump target for `RunModule`, and `$00`–`$02` hold the 24-bit jump target for `RunInterface`. |
| `MODE` | `$7E0010` | Top-level game module index (`$00`–`$1B`). |
| `SUBMODE` | `$7E0011` | Active submodule index within `MODE`. |
| `LAG` | `$7E0012` | Frame-sync flag cleared at the end of `MainGameLoop` and set by NMI (per source comment). |
| `INIDISPQ` | `$7E0013` | Queued `INIDISP` value handled during NMI (per source comment). |
| `SUBSUB` | `$7E00B0` | Secondary sub-submodule index used by several modules and transitions (no `SUBSUBMODULE` symbol exists in `symbols_wram.asm`). |
| `MODECACHE` | `$7E010C` | Cached `MODE` saved during interface modules (per source comment). |
| `SUBCACHE` | `$7E010D` | Cached `SUBMODE` paired with `MODECACHE`. |
| `INTSUB` | `$7E0200` | Interface sub-submodule index (used by map/interface modules; source comment in `bank_00.asm` at `Module0E_Interface` calls it "subsubmodule for maps"). |

---

## Top-Level Dispatch (`RunModule`)

1. `MainGameLoop` (`bank_00.asm`, `$008034`) waits on `LAG` (`$7E0012`), increments `$1A`, clears the OAM buffer, and invokes `JSL RunModule` at `$008056`.
2. After `RunModule` returns (via `RTL` from the selected module), `MainGameLoop` calls `PrepareOAMForTransfer` (`$00805A`), clears `LAG` (`$00805D`), and loops back to `MainGameLoop` (`$00805F`).
3. `RunModule` (`bank_00.asm`, `$0080B5`) reads `MODE` (`$10`) into `Y`, loads a split 24-bit pointer from `pool RunModule` into the direct-page scrap pointer `$03`–`$05`, and executes `JML.w [$0003]` at `$0080C6`:
   - `pool RunModule` `.low`: `$008061`–`$00807C` (28 bytes, indices `$00`–`$1B`).
   - `pool RunModule` `.high`: `$00807D`–`$008098` (28 bytes).
   - `pool RunModule` `.bank`: `$008099`–`$0080B4` (28 bytes).
4. Because `MainGameLoop` entered with `JSL` and `RunModule` tail-jumps with `JML`, every top-level module returns directly to `MainGameLoop` with `RTL`.
5. Two shared jump-table helpers live in `bank_00.asm` for module-internal submode dispatch:
   - `JumpTableLocal` (`$008781`): indexes an inline 16-bit (`dw`) table in the caller's bank.
   - `JumpTableLong` (`$00879C`): indexes an inline 24-bit (`dl`) table across banks.

---

## Complete `MODE` (`$10`) Module Table (`$00`–`$1B`)

| `$10` | Label | File | ROM Address | Notes |
| --- | --- | --- | --- | --- |
| `$00` | `Module00_Intro` | `bank_0C.asm` | `$0CC100` | Title/intro sequence. |
| `$01` | `Module01_FileSelect` | `bank_0C.asm` | `$0CCC6C` | File select screen. |
| `$02` | `Module02_CopyFile` | `bank_0C.asm` | `$0CCF4A` | Copy save file screen. |
| `$03` | `Module03_KILLFile` | `bank_0C.asm` | `$0CD35F` | Erase save file screen. |
| `$04` | `Module04_NameFile` | `bank_0C.asm` | `$0CD755` | Name entry screen. |
| `$05` | `Module05_LoadFile` | `bank_02.asm` | `$028046` | Loads selected save file. |
| `$06` | `Module06_UnderworldLoad` | `bank_02.asm` | `$02812E` | Loads underworld entrance/room. |
| `$07` | `Module07_Underworld` | `bank_02.asm` | `$0286A4` | Active underworld gameplay loop. |
| `$08` | `Module08_OverworldLoad` | `bank_02.asm` | `$0282C9` | **Shared entry** with `$0A`. |
| `$09` | `Module09_Overworld` | `bank_02.asm` | `$02A36C` | **Shared entry** with `$0B`. |
| `$0A` | `Module0A_OverworldSpecialLoad` | `bank_02.asm` | `$0282C9` | **Shared entry** with `$08` (`Module08_00_LoadProperties` checks `$10` for `$08`). |
| `$0B` | `Module0B_OverworldSpecial` | `bank_02.asm` | `$02A36C` | **Shared entry** with `$09` (defined as `#Module0B_OverworldSpecial:`). |
| `$0C` | `Module0C_Unused` | `bank_02.asm` | `$029816` | **Unused**; runs `SUBSUB` (`$B0`) mosaic/palette helper, then restores `$10` from `MODECACHE` (`$010C`). |
| `$0D` | `Module0D_Unused` | `bank_02.asm` | `$029833` | **Unused**; adjusts mosaic using `$7EC007`/`$7EC011` and dispatches `SUBSUB` (`$B0`), ending in `Module0D_RestoreModule`. |
| `$0E` | `Module0E_Interface` | `bank_00.asm` | `$00F800` | Interface/menu/dialog/map wrapper; dispatches `$11` via `RunInterface`. |
| `$0F` | `Module0F_SpotlightClose` | `bank_02.asm` | `$02987D` | Iris/spotlight close transition. |
| `$10` | `Module10_SpotlightOpen` | `bank_02.asm` | `$0299D2` | Iris/spotlight open transition. |
| `$11` | `Module11_UnderworldFallingEntrance` | `bank_02.asm` | `$0299F4` | Falling entrance into underworld; dispatches `SUBSUB` (`$B0`). |
| `$12` | `Module12_GameOver` | `bank_09.asm` | `$09F290` | Game over sequence. |
| `$13` | `Module13_PendantBossVictory` | `bank_02.asm` | `$029B45` | Pendant boss victory sequence. |
| `$14` | `Module14_Attract` | `bank_0C.asm` | `$0CED21` | Attract mode sequence. |
| `$15` | `Module15_MirrorWarpFromAga` | `bank_02.asm` | `$029BF7` | Post-Agahnim mirror warp to Dark World. |
| `$16` | `Module16_CrystalBossVictory` | `bank_02.asm` | `$029D81` | Crystal boss victory sequence. |
| `$17` | `Module17_SaveAndQuit` | `bank_09.asm` | `$09F79C` | Save and quit sequence. |
| `$18` | `Module18_GanonEmerges` | `bank_02.asm` | `$029DD3` | Ganon/bat emergence cutscene at Pyramid. |
| `$19` | `Module19_TriforceRoom` | `bank_02.asm` | `$029EE3` | Triforce room ending sequence; dispatches `SUBSUB` (`$B0`). |
| `$1A` | `Module1A_Credits` | `bank_0E.asm` | `$0EC29E` | End credits sequence. |
| `$1B` | `Module1B_SpawnSelect` | `bank_02.asm` | `$028484` | Spawn location select menu. |

### Shared and Unused Slot Notes
- **`$08` / `$0A`**: Both labels sit at `$0282C9` in `bank_02.asm`. Both index `OverworldLoadSubmodules` (`$0282C3`); internal routines (e.g. `Module08_00_LoadProperties` at `$0282D1`) branch on whether `MODE` (`$10`) equals `$08`.
- **`$09` / `$0B`**: Both labels sit at `$02A36C` in `bank_02.asm`. Both index `pool Module09_Overworld` `.submodules` (`$02A304`).
- **`$0C` / `$0D`**: Both are named `*_Unused` in `bank_02.asm` (`$029816` and `$029833`). `Module0C_RunSubmodule` (`$02981D`) and `Module0D_RunSubmodule` (`$02984C`) both step via `SUBSUB` (`$B0`) and restore state (`Module0C_RestoreModule` at `$029829` reloads `MODE` from `$010C`; `Module0D_RestoreModule` at `$029856` clears `$11` and `$B0`).

---

## `Module0E_Interface` Submode (`$11`) Ownership

`Module0E_Interface` (`bank_00.asm`, `$00F800`) conditionally keeps core visuals running before calling `JSL RunInterface` (`$00F84A`):
- Indoors (`$1B != 0`): skips core updates only when `SUBMODE == $03` (dungeon map) and `INTSUB` (`$0200`) is neither `$00` nor `$07`. Otherwise calls `PushBlock_Handler` (when `$11 != $03`), `HandleAllSprites`, `DrawLink`, `HandleItemRefills`, and (when `$11 != $02`) `OrientLampLightCone`.
- Outdoors (`$1B == 0`): skips core updates when `SUBMODE` is `$07` (overworld map) or `$0A` (flute/duck) and `INTSUB` (`$0200`) is nonzero. Otherwise runs `HandleAllSprites`, `DrawLink`, `OverworldOverlay_HandleRain`, `HandleItemRefills`, and (when `$11 != $02`) `OrientLampLightCone`.
- After `RunInterface` returns, it updates camera offset registers (`$011E`, `$0120`, `$0122`, `$0124`) from `$E0`/`$E2`/`$E6`/`$E8` plus `$011A`/`$011C`, then returns via `RTL` at `$00F875` (shared with `Module0E_00_Nothing`).

`RunInterface` (`bank_00.asm`, `$00F89A`) indexes `pool RunInterface` by `SUBMODE` (`$11` in `X`), writes the 24-bit pointer into `$00`–`$02`, and jumps via `JML.w [$0000]` (`$00F8AE`):
- `.low`: `$00F876`–`$00F881`
- `.high`: `$00F882`–`$00F88D`
- `.bank`: `$00F88E`–`$00F899`

| `$11` | Label | Bank / File | ROM Address | Notes |
| --- | --- | --- | --- | --- |
| `$00` | `Module0E_00_Nothing` | `bank_00.asm` | `$00F875` | Immediate `RTL`. |
| `$01` | `Module0E_01_ItemMenu` | `bank_0D.asm` | `$0DDD2A` | Item/pause menu. |
| `$02` | `Module0E_02_RenderText` | `bank_0E.asm` | `$0EEE10` | Alias (`#Module0E_02_RenderText:`) of `RenderText`. |
| `$03` | `Module0E_03_UnderworldMap` | `bank_0A.asm` (+ `bank_18.asm`) | `$0AE0C0` | Dispatches `INTSUB` (`$0200`) via `JumpTableLong` (see split below). |
| `$04` | `Module0E_04_RedPotion` | `bank_00.asm` | `$00F8FB` | Calls `FullyRefillHealth`; restores mode on finish. |
| `$05` | `Module0E_05_DesertPrayer` | `bank_00.asm` | `$00F8B1` | Dispatches `SUBSUB` (`$B0`) via `JumpTableLong`. |
| `$06` | `Module0E_06_Unused` | `bank_00.asm` | `$00F8E9` | **Unused**; dispatches `SUBSUB` (`$B0`) via `JumpTableLong` (palette filter / `UnusedInterfacePaletteRecovery_long`). |
| `$07` | `Module0E_07_OverworldMap` | `bank_0A.asm` | `$0AB9AF` | Dispatches `INTSUB` (`$0200`) via `JumpTableLocal`. |
| `$08` | `Module0E_08_GreenPotion` | `bank_00.asm` | `$00F911` | Calls `FullyRefillMagic`. |
| `$09` | `Module0E_09_BluePotion` | `bank_00.asm` | `$00F918` | Calls `FullyRefillHealth` (then magic). |
| `$0A` | `Module0E_0A_FluteMenu` | `bank_0A.asm` | `$0AB750` | Dispatches `INTSUB` (`$0200`) via `JumpTableLocal`. |
| `$0B` | `Module0E_0B_SaveMenu` | `bank_00.asm` | `$00F9FA` | Save-and-quit / continue menu; calls `RenderText`. |

### `Module0E_03_UnderworldMap` Bank 0A / Bank 18 Split
`Module0E_03_UnderworldMap` (`bank_0A.asm`, `$0AE0C0`) reads `INTSUB` (`$0200`) and jumps through a 9-entry `dl` table (`$0AE0C7`–`$0AE0DF`):
- **Bank 0A**: `$01` `Module0E_03_01_DrawMap` (`$0AE0EC`), `$03` `DungeonMap_HandleInputAndSprites` (`$0AE964`), `$04` `Module0E_03_04_UnusedCrazyScroll` (`$0AEF06`), `$06` `UnderworldMap_RecoverGFX` (`$0AEF29`), `$07` `ToggleStarTilesAndAdvance` (`$0AEFD9`).
- **Bank 18**: `$00` `Module0E_03_00_DarkenAndPrep` (`$18BC0C`), `$02` `Module0E_03_02_BrightenMap` (`$18BC00`), `$05` `UnderworldMap_RecoverRegisters` (`$18BCF7`), `$08` `UnderworldMap_RecoverLightCone` (`$18BD39`).

---

## Key Cross-Bank `JSL` Boundaries

| Label | File | ROM Address | Return / Calling Convention Note |
| --- | --- | --- | --- |
| `HandleAllSprites` | `bank_06.asm` | `$068328` | Cross-bank sprite update/draw entry (`JSL`). |
| `Ancilla_Main` | `bank_08.asm` | `$088242` | Cross-bank ancilla update/draw entry (`JSL`). |
| `RenderText` | `bank_0E.asm` | `$0EEE10` | Shared with `#Module0E_02_RenderText:`; called via `JSL` (e.g. `Module0E_0B_SaveMenu`, `Module1B_SpawnSelect`). |
| `PrepAndDisplayMessage` | `bank_1C.asm` | `$1CFD69` | Queues a dialog message (`JSL`). |
| `MoveSpriteXY_bank1D_long` | `bank_1D.asm` | `$1D808C` | Long wrapper for sprite movement (`JSL`). |
| `LoadAndBuildRoom` | `bank_01.asm` | `$01873A` | Builds current underworld room (`JSL` from `bank_02.asm`). |
| `LoadAndBuildOverworldScreen_long` | `bank_02.asm` | `$02B116` | Long wrapper (`JSL`, e.g. from `bank_0A.asm` at `$0AB977`) around `JSR LoadAndBuildOverworldScreen` (`$02EABD`, which is bank-local in `bank_02.asm`). |
| `Decompress` | `bank_00.asm` | `$00E7DE` | **Bank-local (`RTS` at `$00E7EC`)** — do not `JSL` directly. Cross-bank callers invoke long wrappers instead (see below). |

### Long Decompression Wrappers (Verified `JSL` Callers)
- `bank_00.asm`: `DecompressSwordGraphics` (`$00D308`), `DecompressShieldGraphics` (`$00D348`), `DecompressAnimatedUnderworldTiles` (`$00D377`), `DecompressAnimatedOverworldTiles` (`$00D3D4`), `DecompressAttractPlaques` (`$00D84E`).
- `bank_0E.asm`: `DecompressFontGFX` (`$0EF572`).

### Song-Bank Loaders (`bank_00.asm`)
- `LoadSongBank` (`$008888`): core APU transfer routine; **bank-local (`RTS` at `$008900`)**.
- `LoadIntroSongBank` (`$008901`): loads `SamplePointers` (comment: "always-loaded material which is followed by the Overworld bank"); **bank-local (`RTS` at `$008912`)**, called via `JSR` at `$008029`.
- `LoadOverworldSongs` (`$008913`): loads `SongBank_Overworld_Main`; falls into `PrepareAPUTransfer` (`$00891D`), which returns via **`RTL` (`$008924`)**.
- `LoadUnderworldSongs` (`$008925`): loads `SongBank_Underworld_Main`; branches to `PrepareAPUTransfer` (`RTL`).
- `LoadCreditsSongs` (`$008931`): loads `SongBank_Credits_Main`; branches to `PrepareAPUTransfer` (`RTL`).

---

## Story, Menu, and Ending Module Ownership Summary

- **`bank_0C.asm` (front-end / attract)**: `Module00_Intro` (`$0CC100`), `Module01_FileSelect` (`$0CCC6C`), `Module02_CopyFile` (`$0CCF4A`), `Module03_KILLFile` (`$0CD35F`), `Module04_NameFile` (`$0CD755`), `Module14_Attract` (`$0CED21`).
- **`bank_02.asm` (progression / cutscenes)**: `Module13_PendantBossVictory` (`$029B45`), `Module15_MirrorWarpFromAga` (`$029BF7`), `Module16_CrystalBossVictory` (`$029D81`), `Module18_GanonEmerges` (`$029DD3`), `Module19_TriforceRoom` (`$029EE3`; uses `SUBSUB` `$B0`, advances to credits via `Module19_0E_AdvanceToCredits`).
- **`bank_09.asm` (exit / death)**: `Module12_GameOver` (`$09F290`), `Module17_SaveAndQuit` (`$09F79C`).
- **`bank_0E.asm` (credits)**: `Module1A_Credits` (`$0EC29E`).

## Related References (Optional)
- Also read `underworld.md` for `Module06`/`Module07`/`Module0F`/`Module10`/`Module11` details.
- Also read `overworld.md` for `Module08`/`Module09`/`Module0A`/`Module0B` details.
