# Sprites

## Load when
- Tracing the sprite update loop, sprite states, OAM region resets, or hitbox checks.
- Finding which ROM bank owns a given sprite ID (`$00`–`$F2`).
- Calling shared cross-bank sprite helpers (movement, tile collision, conveyors, spawning, damage to Link, message boxes, tabulated drawing).
- Inspecting per-sprite slot arrays, `DMGTABLE`, or sprite OAM/palette/scratch-RAM hazards.

## Skip when
- Looking up a single sprite's internal AI scratch variables (use the bank map below plus `resources/sprites.txt` directly).
- Editing Link's state machine or animation (see `link.md` instead).
- Editing ancilla projectiles/effects (see `ancilla.md` instead).

*Optional sibling references:* also read `palettes-oam.md` for OAM buffer/palette layout details, `ancilla.md` for ancilla-to-sprite collision callers, or `link.md` for player damage handling.

---

## Sprite Engine (`bank_06.asm`)

There are **16 sprite slots** (`SPR0`–`SPRF`, indexed `X = $0F` down to `$00`, current slot cached in `$0FA0`).

- `HandleAllSprites` (`$068328`, `RTL`): Main per-frame sprite loop. Outdoors (`$1B == 0`), clears `$0C7C`–`$0C80` and calls `ProximalSpriteActivation`. Sets `$0FFF` from `$7EF3CA` (Light/Dark World), clears drag `$0B7C`–`$0B7F` when submodule `$11 == 0`, then runs in order:
  1. `ResetOAMRegionBases` (`$0683D3`)
  2. `HandleUpperGarnishSlots_long`
  3. `HandleFollower`
  4. `Ancilla_Main` (`bank_08.asm`, `$088242`)
  5. `HandleAllOverlords`
  6. Loop `X = $0F..$00`: stores `X` to `$0FA0`, calls `HandleSingleSprite` (`$0684E2`)
  7. `HandleLowerGarnishSlots_long`
  8. `ExecuteCachedSprites`
- `HandleSingleSprite` (`$0684E2`; long wrapper `HandleSingleSprite_long` at `$0684DA`): Dispatches on `SPR0STATE` (`$0DD0,X`):
  - `$00` `SpriteModule_Inactive`, `$01` `SpriteModule_Fall1`, `$02` `SpriteModule_Shatter`, `$03` `SpriteModule_Drown`, `$04` `SpriteModule_Explode_bounce`, `$05` `SpriteModule_Fall2`, `$06` `SpriteModule_Die`, `$07` `SpriteModule_Burn_bounce`, `$08` `SpriteModule_Initialize`, `$09` `SpriteModule_Active`, `$0A` `SpriteModule_Carried`, `$0B` `SpriteModule_Stunned`.
  - Runs `DoSpriteOAMandTimers` for all nonzero states before dispatching.
- `SpriteModule_Active` (`$069278`): Reads `SPR0ID` (`$0E20,X`) and dispatches via `RTS` through `SpriteModule_Active.vectors` (`$06928A`–`$06946E`, 243 slots for IDs `$00`–`$F2`). Slot `$03` is `NULL` (`dw $0000`), leaving **242 active IDs** that resolve to **198 distinct dispatch-target ROM addresses** across the main table and three secondary bank tables (`SpriteModule_Active_bank05` `$41`–`$70` [48 entries, `$05B5C3`], `SpriteModule_Active_bank1E` `$79`–`$BC` [68 entries, `$1E8B11`], `SpriteModule_Active_bank1D` `$BD`–`$D7` [27 entries, `$1DC21A`]).
- `ResetOAMRegionBases` (`$0683D3`): Copies 6 word base offsets from `.addresses` (`$0683C7`) to `$0FE0`–`$0FEB`:
  - Region A: `$0030`, Region B: `$01D0`, Region C: `$0000`, Region D: `$0030`, Region E: `$0120`, Region F: `$0140`.
- `CheckIfHitboxesOverlap_long` (`$0683E6`, `RTL`): Long wrapper around `CheckIfHitboxesOverlap`.
- `SpawnSecret` (`$068264`; fail label `SpawnSecretFail` `$068262`): Always succeeds indoors (`$1B != 0`, pots); outdoors (`$1B == 0`) has a 1/2 chance of failing via `GetRandomNumber` (per source comment). Reads prize pack from `$0B9C`; value `$04` picks a secondary random bush prize pack (`$13`–`$16`).

---

## Sprite ID-to-Bank Map (`$00`–`$F2`)

`values.asm` (starting at line 187, `; SPRITE XX - Sprites`) holds the full ID name list, and `resources/sprites.txt` documents per-sprite WRAM usage (note: line 1196 has a copy-paste typo labeling `$7F` `FIREBAR COUNTERCLOCKWISE` as `SPRITE 7E @ $1ED014`). Every entry in `bank_06.asm` `SpriteModule_Active.vectors` (`$06928A`) routes to one of six banks:

| ID Range | Owning Bank | Notes / Dispatch |
|---|---|---|
| `$00`–`$01` | `bank_1D.asm` | `Raven`, `Vulture` via `_bounce` in `bank_06.asm` |
| `$02` | `bank_06.asm` | `StalfosHead` |
| `$03` | *(none)* | `dw $0000` (`NULL`); crashes the game per `resources/sprites.txt` |
| `$04`–`$07` | `bank_05.asm` | `PullSwitch` via `PullSwitch_bounce` (`$06C00B`) -> `PullSwitch` (`$05D6BC`) |
| `$08`, `$0A`–`$13` | `bank_06.asm` | Early enemies/NPCs |
| `$09` | `bank_1D.asm` | `Moldorm` via `_bounce` |
| `$14` | `bank_05.asm` | `ThievesTownGrate` via `_bounce` |
| `$15` | `bank_06.asm` | `Antifairy` |
| `$16` | `bank_05.asm` | `Elder` (Sahasrahla / Aginah) via `_bounce` |
| `$17`–`$24` | `bank_06.asm` | Overworld/dungeon sprites & NPCs |
| `$25` | `bank_1D.asm` | `TalkingTree` via `_bounce` |
| `$26`–`$28` | `bank_06.asm` | `HardhatBeetle`, `Deadrock`, `Storyteller` |
| `$29`–`$2A` | `bank_0D.asm` | `Adult`, `SweepingLady` via `_bounce` |
| `$2B` | `bank_06.asm` | `Hobo` |
| `$2C`–`$2D` | `bank_0D.asm` | `Lumberjacks`, `NecklessMan` via `_bounce` |
| `$2E` | `bank_06.asm` | `FluteKid` |
| `$2F`–`$31` | `bank_0D.asm` | `RaceGameLady`, `RaceGameGuy`, `FortuneTeller` via `_bounce` |
| `$32`–`$36` | `bank_05.asm` | Village NPCs / `Witch` via `_bounce` |
| `$37` | `bank_1A.asm` | `Sprite_37_Waterfall` (`$1AF5A5`, also Ganon Tower/Pyramid opening cutscenes per comment) |
| `$38` | `bank_05.asm` | `EyeStatue` via `_bounce` |
| `$39` | `bank_06.asm` | `Locksmith` |
| `$3A`–`$3D` | `bank_05.asm` | `MagicBat`, `BonkItem`, `KidInKak`, `OldSnitch` via `_bounce` |
| `$3E` | `bank_06.asm` | `Hoarder` (rock) |
| `$3F` | `bank_05.asm` | `TutorialGuard` via `TutorialGuardOrBarrier_bounce` (`$06C006`) -> `$05D53B` |
| `$40` | `bank_1D.asm` | `LightningGate` via `TutorialGuardOrBarrier_bounce` (`$06C006`) -> `$05D53B` |
| `$41`–`$6F` | `bank_05.asm` | Bulk guards, Zoras, Armos, Lanmolas, Master Sword, rollers, etc. via `SpriteModule_Active_bank05_bounce` (`$06BFF2`) -> `SpriteModule_Active_bank05` (`$05B5C3`) |
| `$70` | `bank_1D.asm` | `HelmasaurKingFireball` — double-bounces via `bank_05` `Sprite_70_HelmasaurKingFireball_bounce` (`$05807F`) |
| `$71`–`$72` | `bank_06.asm` | `Leever`, `FairyPond` |
| `$73`–`$76` | `bank_05.asm` | `UncleAndPriest`, `RunningMan`, `BottleMerchant`, `Zelda` via `_bounce` |
| `$77` | `bank_06.asm` | `Antifairy` |
| `$78` | `bank_05.asm` | `MrsSahasrahla` via `_bounce` |
| `$79`–`$BC` | `bank_1E.asm` | Dungeon enemies, NPCs & bosses (starts with `HelmasaurKing_Initialize` `$1E8000` / `Sprite_92_HelmasaurKing` `$1E8039`; Agahnim, Mothula, Arrghus, Kholdstare, etc.) via `SpriteModule_Active_bank1E_bounce` (`$06BFF7`) -> `SpriteModule_Active_bank1E` (`$1E8B11`) |
| `$BD`–`$D7` | `bank_1D.asm` | High IDs & bosses (Vitreous, Trinexx, Blind, Ganon, Lynel, etc.) via `SpriteModule_Active_bank1D_bounce` (`$06BFFC`) -> `SpriteModule_Active_bank1D` (`$1DC21A`). *Header comment notes 70 of the game's 133 `NOP`s are in `bank_1D.asm`.* |
| `$D8`–`$E6` | `bank_06.asm` | Drops/pickups (hearts, rupees, bombs, magic, arrows, fairy, keys, stolen shield) |
| `$E7`–`$EB` | `bank_05.asm` | `Mushroom`, `FakeMasterSword`, `MagicShopAssistant`, `HeartContainer`, `HeartPiece` via `_bounce` |
| `$EC` | `bank_06.asm` | `ThrownItem` |
| `$ED`, `$EF`–`$F1` | `bank_1E.asm` | `SomariaPlatform` and unused `EF`–`F1` via `Sprite_ED_SomariaPlatform_bounce` |
| `$EE` | `bank_1A.asm` | `Sprite_EE_CastleMantle` (`$1AFC31`) |
| `$F2` | `bank_05.asm` | `MedallionTablet` via `_bounce` |

### Per-Sprite AI Shards *(optional — also read if you need per-sprite state-machine AI notes)*

| File | ID Range | File | ID Range |
|---|---|---|---|
| `sprites-00-27.md` | `$00`–`$27` | `sprites-79-9F.md` | `$79`–`$9F` |
| `sprites-28-4F.md` | `$28`–`$4F` | `sprites-A0-C8.md` | `$A0`–`$C8` |
| `sprites-50-78.md` | `$50`–`$78` | `sprites-C9-F2.md` | `$C9`–`$F2` |

---

## Shared Cross-Bank Helpers & Motion API

| Label | File | Address | Return | Role |
|---|---|---|---|---|
| `ApplyConveyorToSprites` | `bank_1D.asm` | `$1D8010` | `RTL` | Shifts sprite X/Y on alternating frames (`$1A` bit 0) for conveyor tile `Y` (`$68`–`$6B`). |
| `MoveSpriteXY_bank1D_long` | `bank_1D.asm` | `$1D808C` | `RTL` | Wraps `MoveSpriteXY_bank1D` (`$1DE94B`; `MoveSpriteXYZ_bank1D` at `$1DE948`). |
| `CheckSpriteTileCollision_bank1D` | `bank_1D.asm` | `$1D8094` | `RTS` | Local stub calling `JSL CheckSpriteTileCollision_long` (`bank_06.asm`, `$06E49C`). |
| `SpawnSpriteDynamically` | `bank_1D.asm` | `$1DF65D` | `RTL` | Allocates a free sprite slot (scans from `Y = $0F`). |
| `LoadSpriteProperties` | `bank_0D.asm` | `$0DB818` | `RTL` | Calls `ResetSpriteProperties` and loads default per-ID stats/flags. |
| `CheckDamageToLink_long` | `bank_06.asm` | `$06F127` | `RTL` | Wraps `CheckDamageToLink` (`$06F14B`; respects `NOPAIN` `$037B`). |
| `CheckDamageToLink_same_layer_long` | `bank_06.asm` | `$06F12F` | `RTL` | Same-layer hitbox/damage check against Link. |
| `CheckDamageToLink_ignore_layer_long` | `bank_06.asm` | `$06F137` | `RTL` | Layer-ignoring hitbox/damage check against Link. |
| `TabulatedSpriteDraw` | `bank_05.asm` | `$05DF6C` | `RTL` | Draws `A` OAM entries from `($08)` (`TabulatedSpriteDraw_bank05` wrapper at `$058AB1`). |
| `ShowSolicitedMessage` | `bank_05.asm` | `$05E1A7` | `RTL` | Sets `$1CF0`/`$1CF1` (from `A`/`Y`) if Link is touching, idle, presses A (`$F6` bit 7), and `$0F10,X == 0`. |
| `ShowMessageUnconditional` | `bank_05.asm` | `$05E219` | `RTL` | Opens message `$1CF0`/`$1CF1` (module `$10` = `$0E`, submodule `$11` = `$02`) and calls `AbortMovement`. |
| `GrantItemReceipt` | `bank_07.asm` | `$07999D` | `RTL` | Grants item receipt ID `Y` (`$02D8`), clearing recoil/iframes. |

---

## Core Slot Arrays & Damage Table

See `resources/sprites.txt` (lines 1–55) for the full common-variable list and `symbols_wram.asm` for all 16-byte `SPR0*`–`SPRF*` symbols. Key arrays:

- Identity & state: `SPR0ID` (`$7E0E20`), `SPR0STATE` (`$7E0DD0`), `SPR0AI` (`$7E0D80`), `SPR0ANIM` (`$7E0DC0`), `SPR0HP` (`$7E0E50`), `SPR0LAYER` (`$7E0F20`), `SPR0HALT` (`$7E0F00`).
- Position & motion: `SPR0YL` (`$7E0D00`), `SPR0XL` (`$7E0D10`), `SPR0YH` (`$7E0D20`), `SPR0XH` (`$7E0D30`), `SPR0VY` (`$7E0D40`), `SPR0VX` (`$7E0D50`), `SPR0SUBVY` (`$7E0D60`), `SPR0SUBVX` (`$7E0D70`), `SPR0Z` (`$7E0F70`), `SPR0VZ` (`$7E0F80`), `SPR0SUBZ` (`$7E0F90`).
- Combat & OAM: `SPR0OAMHARM` (`$7E0E40`, OAM allocation / properties), `SPR0PROPS` (`$7E0E60`), `SPR0COL` (`$7E0E70`), `SPR0OAMPROP` (`$7E0F50`), `SPR0COLPROP` (`$7E0F60`), `SPR0BUMP` (`$7E0CD2`), `SPR0DMG` (`$7E0CE2`), `SPR0DMGTM` (`$7E0EF0`), `SPR0DEFL` (`$7E0CAA`), `SPR0DROP` (`$7E0CBA`), `SPR0PRIZE` (`$7E0BE0`), `SPR0KNBTM` (`$7E0EA0`), `SPR0KNBY` (`$7E0F30`), `SPR0KNBX` (`$7E0F40`).
- Extended WRAM (`$7F`): `SPR0TILE` (`$7FF9C2`), `SPR0LIFT` (`$7FFA1C`), `SPR0PRELIFT` (`$7FFA2C`), `SPR0ICED` (`$7FFA3C`), `SPR0DASHED` (`$7FFA4C`), `SPR0TILE2` (`$7FFABC`).
- **Damage table:** `resources/damagetable.asm` documents the decompressed, reformatted damage table (16 bytes per sprite ID). `symbols_wram.asm` defines `DMGTABLE = $7F6000` and `resources/damagetable.asm` line comments say `|7F6000|`, **note:** line 5 of `resources/damagetable.asm` says `site $7E6000` (discrepancy in header vs actual bank `$7F`).

---

## Hazards

- **OAM region allocation:** `bank_0D.asm` `AllocateOAMInRegionA`–`F` (`$0DBA80`, `$0DBA84`, `$0DBA88`, `$0DBA8C`, `$0DBA90`, `$0DBA94`) -> `AllocateOAMInRegion` (`$0DBA96`, `RTL`) allocate from regions reset by `ResetOAMRegionBases` using `SPR0OAMHARM` (`$0E40,X`). Source comment at `AllocateOAMInRegion.region_end` (`$0DBA9E`) flags a possible bug: Region A ends at `$0171`, leaving no room for the last flicker slot (`$0170`).
- **Hardcoded OAM slots:** Several sprites/effects bypass the allocator with hardcoded OAM offsets (tagged `; [HARDCODED] oam slots` in source), including `bank_06.asm` `Sprite_EC_ThrownItem` (line 8228), `bank_05.asm` (lines 6472, 7205), `bank_1A.asm` (lines 23363, 24203), `bank_1D.asm` (7 sites), and `bank_1E.asm` (line 954). Avoid colliding with those offsets when adding custom OAM writes.
- **Palette sharing:** Sprites share the loaded sprite palettes (see `PALSPR0` `$7E0AAC` and room color-math handling in `palettes-oam.md`). Per-sprite palette bits live in `SPR0OAMPROP` (`$0F50,X`) and `SPR0OX` (`$0B89,X` XOR mask).
- **Scratch RAM volatility:** `SCRAP00`–`SCRAP0F` (`$7E0000`–`$7E000F`) are freely clobbered across helper calls (e.g. `TabulatedSpriteDraw` uses `$00`, `$06`–`$09`, `$0C`–`$0D`). Never assume `$00`–`$0F` survive a `JSR`/`JSL`.
- **Bank-06 dispatch vs cross-bank long calls:** `SpriteModule_Active` expects DB = `$06` and returns via `RTS` for in-bank sprites; cross-bank banks (`bank_05`, `bank_0D`, `bank_1A`, `bank_1D`, `bank_1E`) are entered via `_bounce` stubs that call `JSL` (and push/restore `DB`). Do not call a `bank_06` `RTS` routine from `bank_1D`/`bank_1E` without a `_long` wrapper.
