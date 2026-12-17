# Ancilla

## Load when
- Adding, modifying, or debugging ancillae (projectiles, bombs, boomerang, hookshot, rods, sparkles, medallions, item receipt, debris, poofs, splashes).
- Tracing ancilla slot allocation, quotas, misslotting, or OAM region allocation.
- Checking how ancillae collide with sprites or trigger dynamic 4bpp VRAM updates on item receipt.

## Skip when
- Working on enemies, NPCs, or regular 16-slot sprites (see `sprites.md` instead).
- Working on Link's movement or Y-item button-press dispatch (see `link.md` instead).

*Optional sibling references:* also read `link.md` for `LinkItem_*` callers that spawn ancillae, `sprites.md` for `HandleAllSprites` / `CheckAncillaDamageToSprite` context, or `graphics.md` for 4bpp item/sword/shield VRAM decompression details.

---

## Overview & Slot Count

Ancillae (IDs `$00`–`$43`, where `$00` = `NOTHING` and `$43` = `GANONS TOWER CUTSCENE` per `bank_08.asm` `AncillaObjectAllocation` `$08806F`–`$0880B2`) are auxiliary player/effect objects: projectiles (arrows, fire/ice rod shots, sword beam, Somaria bullets), bombs, boomerang, hookshot, sparkles, medallions (Ether/Bombos/Quake), item receipts, splashes, poofs, debris, and cutscenes.

- **10 total slots** (`$0A` bytes, `ANC0`–`ANC9`, indexed `X = $09` down to `$00`).
- `HandleAllAncilla` (`bank_08.asm`, `$08832B`) loops `X = $09..$00`, stores `X` in `$0FA0`, and calls `HandleSingleAncilla` (`$08833C`) when `ANC0ID` (`$0C4A,X`) is nonzero.
- **Front vs back slots:** Normal spawning via `FindAncillaSlot` (`bank_1C.asm`, `$1CF537`) only targets the first 5 slots (`X = 0..4`), and `HandleSingleAncilla` skips automatic OAM region allocation for `X >= $06` (`$08833D` `CPX.b #$06`). Some scratch arrays in `symbols_wram.asm` (e.g. `ANC0MISCA` `$7E0380`) are only **5 bytes** long and intended strictly for front slots.

---

## Ownership Split Across Three Banks

### `bank_08.asm` — Main loop, execution, drawing & a few spawners
- `Ancilla_Main` (`$088242`, `RTL`): Called each frame by `HandleAllSprites` (`bank_06.asm`, `$068394`). Runs `WeaponTink` (`$088F89`) then `HandleAllAncilla` (`$08832B`).
- Panned SFX helpers:
  - Near Link: `Ancilla_SFX1_Near` (`$088000`), `Ancilla_SFX2_Near` (`$088007`), `Ancilla_SFX3_Near` (`$08800E`).
  - Relative pan: `Ancilla_SFX1_Pan` (`$088020`), `Ancilla_SFX2_Pan` (`$088027`), `Ancilla_SFX3_Pan` (`$08802E`).
- `AncillaObjectAllocation` (`$08806F`): Per-ID OAM allocation byte table (`$00`–`$43`).
- Spawners residing in `bank_08.asm`: `AncillaAdd_FireRodShot` (`$0880B3`), `AncillaAdd_IceRodSparkle` (`$0884C8`), `AncillaAdd_BombosSpell` (`$08AF8A`), `AncillaAdd_OccasionalSparkle` (`$08CCB7`), `AncillaAdd_SomariaBlock` (`$08E08A`).
- Lifecycle/motion helpers: `Ancilla_Killa` (`$088622`), `Ancilla_DeleteSelf` (`$08E5EA`), `Ancilla_ApplyConveyor` (`$0897B7`), plus almost all `AncillaXX_*` update and `AncillaDraw_*` routines (note: `Ancilla0C_SwordBeam_bounce` bounces to `bank_1C.asm`).

### `bank_09.asm` — Primary `AncillaAdd_*` spawners
- Core allocation entry:
  - `AddAncilla` (`$099CCE`, `RTS`): Calls `JSL FindAncillaSlot`, returns `SEC` on failure (`BMI`), or writes `ANC0ID` (`$0C4A,X`), `ANC0LAYER` (`$0C7C,X` from `$EE`), `ANC0MISCJ` (`$03CA,X` from `$0476`), clears velocities/flags (`$0C22`, `$0C2C`, `$0280`, `$028A`), copies `AncillaObjectAllocation,X` into `ANC0OAML` (`$0C90,X`), and returns `CLC`.
  - `AddAncilla_bank09` (`$099D04`, `RTL`): Long wrapper around `AddAncilla`.
- Key spawners (all `RTL` with `PHB`/`PHK`/`PLB`):
  - `Ancilla_AddHitStars` (`$098024`), `AncillaAdd_Bomb` (`$09811F`), `AncillaAdd_Boomerang` (`$098209`), `AncillaAdd_ItemReceipt` (`$0985E2`), `AncillaAdd_TossedPondItem` (`$098A1E`), `AncillaAdd_FallingPrize` (`$098BAD`), `AncillaAdd_SuperBombExplosion` (`$098DE5`), `AncillaAdd_CaneOfByrnaInitSpark` (`$098ECC`), `AncillaAdd_LampFlame` (`$098F08`), `AncillaAdd_DashDust` (`$098FA6`), `AncillaAdd_Arrow` (`$099090`), `AncillaAdd_BunnyPoof` (`$0990EE`), `AncillaAdd_CapePoof` (`$099118`), `AncillaAdd_EtherSpell` (`$0991E8`), `AncillaAdd_MagicPowder` (`$0992DC`), `AncillaAdd_QuakeSpell` (`$099575`), `AncillaAdd_IceRodShot` (`$09984F`), `AncillaAdd_Splash` (`$0998E8`), `AncillaAdd_Hookshot` (`$099AFC`), `AncillaAdd_DoorDebris` (`$099C24`), `Ancilla_AddRupees` (`$09AD58`).

### `bank_1C.asm` — Tail control & overflow routines
After `Message_Data` (`MessageDataEnd`), `bank_1C.asm` holds shared ancilla control/overflow code:
- `AbortMovement` (`$1CF500`, `RTL`): Cancels active hookshot (`$1F` in slots `0..4` when `$037E != 0`) and restores Link to start-of-frame position (per source comment).
- `FindAncillaSlot` (`$1CF537`, `RTL`): Enforces per-ID quota passed in `Y` (stored as `Y` in `$0F`, `Y+1` in `$0E`), tallying matching IDs across `X = 4..0` (see Hazards below).
- Sword beam / spin-charge overflow: `AncillaAdd_SwordBeam` (`$1CF63B`), `Ancilla0C_SwordBeam` (`$1CF724`), `Ancilla0D_SpinAttackFullChargeSpark_long` (`$1CF8BF`), `AncillaSpawn_SwordChargeSparkle` (`$1CF939`), `AncillaAdd_SwordChargeSparkle_preserveX` (`$1CFD83`).
- Misc helpers: `RushToTerminateReceiveItem` (`$1CFAAA`), `CheckIfBunny` (`$1CFCE2`), `DeleteWaterfallSplashes` (`$1CFCFB`), `Ancilla_TerminateOffScreen` (`$1CFD11`), `PrepAndSetForcedYItem` (`$1CFD45`, clears Byrna sparks `$30`/`$31` and boomerang `$05` in slots `0..4`), `PrepAndDisplayMessage` (`$1CFD69`, opens module `$10` = `$0E`, submodule `$11` = `$02` if not already in `$0E`).

---

## Shared Cross-Bank Helpers

| Label | File | Address | Role |
|---|---|---|---|
| `AllocateOAMInRegionA`–`F` / `AllocateOAMInRegion` | `bank_0D.asm` | `$0DBA80`–`$0DBA94` / `$0DBA96` | Primary OAM region allocator (`RTL`). |
| `AllocateOAMInRegionsBE` | `bank_08.asm` | `$08F91C` | Picks region B or E based on `$0FB3`. |
| `AllocateOAMInRegionsADF` | `bank_08.asm` | `$08FB3D` | Picks region A, D, or F based on `$0FB3`. |
| `CheckAncillaDamageToSprite` | `bank_06.asm` | `$06ECBD` | Applies ancilla hit/damage to sprite `X` (aggressive entry `$06ECC3`). |
| `FindBombableThings` | `bank_01.asm` | `$01D1F2` | Checks bombable walls/objects (called from bomb & big bomb explosion in `bank_08.asm`). |
| `Ancilla_CheckSpriteCollision_long` | `bank_08.asm` | `$088DA2` | Long sprite collision check. |
| `Ancilla_CheckTileCollision_long` | `bank_08.asm` | `$08923B` | Long tile collision check (Class 1). |
| `Ancilla_CheckTileCollision_Class2_long` | `bank_08.asm` | `$089243` | Long tile collision check (Class 2). |
| `Ancilla_PrepOAMCoord_long` | `bank_08.asm` | `$08F6EB` | Prepares screen-relative OAM coordinates. |
| `Ancilla_SetOAM_XY_long` | `bank_08.asm` | `$08F710` | Writes OAM X/Y (`Ancilla_SetOAM_XY` wrapper). |
| `Ancilla_GetRadialProjection_long` | `bank_08.asm` | `$08FB35` | Radial projection helper. |

---

## Slot Memory Layout

See `resources/memory_usage_ancilla.txt` for per-ID scratch assignments and `symbols_wram.asm` for exact bounds. Core 10-byte arrays (`$0A` entries unless noted):

- Identity & OAM: `ANC0ID` (`$7E0C4A`; also used as a vector index for GAME OVER letters per `symbols_wram.asm`), `ANC0MISCN` (`$7E0C54`, per-ancilla state/subtype/variant counter — e.g. `SomariaBullet` `$01` bullet type, growth phase; 123 refs in `bank_08.asm`, 27 in `bank_09.asm`; see `resources/memory_usage_ancilla.txt` for per-ID details), `ANC0GETL` (`$7E0C5E`, hookshot extension / item receipt ID), `ANC0TIMERA` (`$7E0C68`), `ANC0DIR` (`$7E0C72`), `ANC0LAYER` (`$7E0C7C`), `ANC0OAMR` (`$7E0C86`), `ANC0OAML` (`$7E0C90`, OAM allocation).
  - **`ANC0OAMR` (`$7E0C86`) resolution:** Written with `Y` returned by `AllocateOAMInRegion*` (low byte of OAM pointer `$90` at `bank_0D.asm` `$0DBB58`) in `HandleSingleAncilla` (`$08835F`, slots `0..5` only), `Ancilla3C_SpinAttackChargeSparkle` (`$08C231`), and `Ancilla0D_SpinAttackFullChargeSpark` (`$08DDF4`). Contrary to `symbols_wram.asm`'s "never read" comment, it **is** read once at `$088632` (`LDY.w $0C86,X` in `Ancilla_KillOffscreen`), though `Y` is overwritten or ignored by callers afterward (vestigial OAM-region offset cache; matches `resources/memory_usage_ancilla.txt`'s "OAM region offset").
- Coordinates & motion: `ANC0YL` (`$7E0BFA`), `ANC0XL` (`$7E0C04`), `ANC0YH` (`$7E0C0E`), `ANC0XH` (`$7E0C18`), `ANC0VY` (`$7E0C22`), `ANC0VX` (`$7E0C2C`), `ANC0SUBY` (`$7E0C36`), `ANC0SUBX` (`$7E0C40`), plus `ANC0FPRI` (`$7E0280`), `ANC0COLW` (`$7E028A`), `ANC0VZ` (`$7E0294`), `ANC0Z` (`$7E029E`), `ANC0SUBZ` (`$7E02A8`).
- General scratch: `ANC0MISCA` (`$7E0380`, **5 bytes**), `ANC0MISCB` (`$7E0385`, 10 bytes), through `ANC0MISCJ` (`$7E03CA`), plus `ANC0MISCM` (`$7E0BF0`). Check lengths in `symbols_wram.asm` before indexing with `X >= 5`.

---

## Hazards

- **Slot exhaustion, quota & misslotting:** In `FindAncillaSlot` (`$1CF537`), quota is checked with `BEQ` against `Y+1` (source comment warns surpassing the quota breaks the check). Bombs (`$07`) and door debris (`$08`) are hardcoded to scan only slots `0..1` (`$1CF54D`–`$1CF555`); all others scan `0..4`. When no empty slot exists, it decrements `$03C4` (reloading from the quota `$0F` on underflow) to replace "unimportant" ancillae (e.g. `$3C`, `$13`) — a source comment notes this is the root cause of ancilla misslotting glitches.
- **OAM region allocation:** Slots `0..5` allocate automatically in `HandleSingleAncilla` (`$08833C`) via `AllocateOAMInRegion*`; slots `6..9` skip it. Hardcoded OAM slots also exist in `bank_08.asm` (e.g. lines 6432 and 16707).
- **Dynamic 4bpp VRAM updates on item receipt:** `AncillaAdd_ItemReceipt` (`bank_09.asm`) and `AncillaAdd_TossedPondItem` (`bank_09.asm`) call `bank_00.asm` `DecompressShieldGraphics` (`$00D348`), `WriteTo4BPPBuffer_item_gfx` (`$00D52D`), and `DecompressSwordGraphics` (`$00D308`). `WriteTo4BPPBuffer_item_gfx` is also called from `AncillaAdd_FallingPrize`, `AncillaAdd_DugUpFlute`, `AncillaAdd_GTCutscene` (`bank_09.asm`), and `Ancilla29_MilestoneItemReceipt` (`bank_08.asm`, `$08CAE9`). See `graphics.md` before changing item/sword/shield tiles.
