# Math Helpers, Damage Tables & Prize Drops

## Load when
- Calling `GetRandomNumber`, trig lookup tables, velocity-projection, or direction-to-Link helpers.
- Inspecting enemy damage lookup (`DMGTABLE`, `DamageSubclassValue`, `ApplyDamageToSprite`) or how the damage table is decompressed.
- Working with pot/bush secrets (`SpawnSecret`, `POTLIFT`) or enemy prize-pack drops (`MeetYourDemise`, `PrizePackPrizes`).

## Skip when
- Looking up per-sprite AI, OAM drawing, or sprite bank ranges (also read `sprites.md`).
- Checking ancilla quotas, projectile collision, or item receipt logic (also read `ancilla.md`).
- Tracing overworld Map16/liftable storage or general WRAM holes (also read `overworld.md` and `memory.md`).

## RNG & Math Helpers
All routines below assume standard 8-bit `M`/`X` unless noted.

| Routine / Table | File | Address | Summary & Verified Inputs/Outputs |
|---|---|---|---|
| `GetRandomNumber` | `bank_0D.asm` | `$0DBA71` | Latches `SLVH`, reads `OPHCT` (low byte), adds `FRAME` (`$1A`) and `RNG` (`$7E0FA1`) with **unknown carry** (per source comment), stores back to `$0FA1`, returns in `A`. |
| `TrigTable` | `bank_03.asm` | `$03E780`–`$03E97F` | 256 unsigned 16-bit words (`$0200` bytes), half-wave sine (`0..π`) peaking at `256` (`$03E880`). **Vanilla duplicate**: index 13 (`$03E79A`) and index 14 (`$03E79C`) are both `40` (symmetric mirror at `$03E964` is `43`). |
| `Polyhedral_SineTable` | `bank_09.asm` | `$09FB6D` | 64 unsigned bytes (`$00`–`$40`), quarter-wave sine used by polyhedral 3D renderer. |
| `Polyhedral_CosineTable` | `bank_09.asm` | `$09FBAD` | Paired cosine table immediately following `Polyhedral_SineTable`. |
| `TinySineTable` | `bank_05.asm` | `$05AAE4` | 16 signed bytes (amplitude 16); used randomly by cuccos and popos (per source comment). |
| `TinyCosineTable` | `bank_05.asm` | `$05AAF4` | 16 signed bytes (amplitude 16). **Vanilla quirk**: `$05AB01` holds `-9` instead of `-8` (flagged in source comment). |
| `WorldMap_MultiplyAxB` | `bank_0A.asm` | `$0AC57F` | Hardware 8×8 unsigned multiply: `A` → `WRMPYA`, `B` → `WRMPYB`, 4 `NOP`s, returns `RDMPYH` in `B` and `RDMPYL` in `A` (16-bit product in `C`). |
| `ConvertVelocityToAngle` | `bank_1D.asm` | `$1DF614` | Converts signed velocity in `$00` (Y) and `$01` (X) to a 16-direction angle (`0`–`15`) in `A` via `.angle_x` (`$1DF5D4`) / `.angle_y` (`$1DF5F4`). |
| `ProjectSpriteSpeedTowardsLink` | `bank_06.asm` | `$06E997` | Input speed in `A` (`0` exits at `ProjectSpriteSpeedTowardsLink_InstantExit` `$06E994` with `$00 = 0`). Computes signed Y speed in `$00` and X speed in `$01` (verified via `ApplySpeedTowardsLink`). Preserves `X`/`Y`. |
| `ProjectSpriteSpeedTowardsLink_long` | `bank_06.asm` | `$06EA20` | `JSL`/`RTL` wrapper around `ProjectSpriteSpeedTowardsLink` (sets `DBR = PBR`). |
| `ApplySpeedTowardsLink` | `bank_06.asm` | `$06EA0A` | Calls `ProjectSpriteSpeedTowardsLink`, writes `$00` → `$0D40,X` (Y speed) and `$01` → `$0D50,X` (X speed). Long wrapper: `ApplySpeedTowardsLink_long` (`$06EA18`). |
| `ProjectSpriteSpeedTowardsLocation` | `bank_06.asm` | `$06EA33` | Same projection targeting a coordinate instead of Link (`_InstantExit` `$06EA30`, `_long` `$06EA28`). |
| `ProjectReflexiveSpeedOntoSprite_UsingLinkCoordinates` | `bank_03.asm` | `$03EB1D` | Bank-03 wrapper calling `ProjectSpriteSpeedTowardsLink_long`. |
| `ProjectAncillaSpeedTowardsLink` | `bank_08.asm` | `$088EED` | Ancilla counterpart to `ProjectSpriteSpeedTowardsLink` (uses `GetAncillaYDisplacement`, input speed in `A`). |
| `Ancilla_GetRadialProjection` | `bank_08.asm` | `$08FAEF` | Hardware multiply (`WRMPYA`/`WRMPYB`) projecting radius `$08` by `.multiplier_y`/`.multiplier_x` indexed by `A`; stores rounded Y/X results and signs. |
| `GetDirectionTowardsLink` | `bank_06.asm` | `$06EAAA` | Returns `Y`: `0` = right, `1` = left, `2` = down, `3` = up (per source comment). Long wrapper: `GetDirectionTowardsLink_long` (`$06EAA6`). |
| `GetDirectionTowardsPoint` | `bank_06.asm` | `$06EB36` | Same 4-way direction helper targeting a point instead of Link. |

- **Cross-bank `GetDirectionTowardsLink` stubs**: `GetDirectionTowardsLink_bank05` (`bank_05.asm`, `$05F93F`), `GetDirectionTowardsLink_bank1D` (`bank_1D.asm`, `$1DE893`), `GetDirectionTowardsLink_bank1E` (`bank_1E.asm`, `$1EFE5D`). There is no `Sprite_DirectionToFaceLink` label in `jpdasm-kat`.
- **Hardware multiply/divide**: No generic global `Multiply` or `Divide` routines exist; callers invoke `WRMPYA`/`WRMPYB` (`RDMPY`) or `WRDIVL`/`WRDIVH`/`WRDIVB` (`RDDIV`/`RDMPY`) inline (e.g., `bank_00.asm` `$00F4D2`, `bank_05.asm` `$05B4D5`, `bank_07.asm` `$07ECCD`, `bank_09.asm` `$09F9F4`, `bank_0A.asm` `$0AFDEE`, `bank_0C.asm` `$0CF6D3`, `bank_0D.asm` `$0DD7A4`, `bank_0E.asm` `$0ED141`, `bank_1D.asm` `$1D8DFA`, `bank_1E.asm` `$1E894C`).

## Damage System & `DMGTABLE`
- **WRAM table**: `DMGTABLE` (`$7F6000`–`$7F6FFF`, `symbols_wram.asm`) holds `$1000` bytes: **16 bytes per sprite ID** (256 × 16), including garbage for invalid sprite IDs (per source comment).
- **`resources/damagetable.asm` typo**: Line 5 reads `site $7E6000` (which is `DECOMP` scratch in bank `$7E`), while the actual listing addresses are `|7F6000|`+. Always use bank `$7F`.
- **Decompression & expansion**:
  - Compressed source: `EnemyDamageCompressed` (`bank_04.asm`, `$04FCE0`).
  - `DecompressEnemyDamageSubclasses` (`bank_02.asm`, `$02FBD5`) decompresses `EnemyDamageCompressed` into `$7F4000` via `Decompress_bank02` (`$02FC1F`), then unpacks each byte into two bytes in `$7F6000`–`$7F6FFF` (high nibble → `$7F6000+0,X`, low nibble → `$7F6000+1,X`, `$02FC02`–`$02FC1A`).
  - Called via `JML DecompressEnemyDamageSubclasses` from `FileSelect_InitializeGFX` (`bank_0C.asm`, `$0CCC89`, call at `$0CCD57`). Note that `Module00_Intro` zeroes `$7F6000` during boot WRAM clearing (`$0CC1DE`).
- **Lookup (`ApplyDamageToSprite`, `bank_06.asm`, `$06ED8F`)**:
  1. Exits if `$0E60,X` bit `$40` is set or `SPR0ID` (`$0E20,X`) `>= #$D8` (absorbable/high IDs take no damage).
  2. Computes `index = (SPR0ID << 4) | DMGCLASS` (`$7E0CF2`) and reads the 4-bit subclass byte from `$7F6000,X` (`$06EDB5`).
  3. Computes `((DMGCLASS << 3) | subclass)` and reads the damage value from `DamageSubclassValue` (`bank_0D.asm`, `$0DB8F1`–`$0DB970`, 8 bytes per class, 16 classes `0x00`–`0x0F`, `$06EDC6`).
  4. **Special values**: `$F9` transmutes the sprite to fairy (`SPRITE E3`, `$06EDCF`); `$FA` transmutes to blob (`SPRITE 8F`, `$06EDEC`); values `>= #$FE` skip sprites already frozen (`SPRITE STATE 0B`, `$06EE33`–`$06EE3C`). Otherwise `SPR0DMG` (`$0CE2,X`) keeps the maximum of its current queued value and the new damage (`$06EE13`–`$06EE18`).
- **Damage classes (`DamageSubclassValue`, `bank_0D.asm`, `$0DB8F1`, per source comments)**: `0x00` Boomerang, `0x01`–`0x05` Sword 1–5 (note: hammer also forces class `0x03` at `bank_06.asm` `$06ED7E`–`$06ED80`), `0x06` Arrow, `0x07` Hookshot, `0x08` Bomb, `0x09` Silver arrow, `0x0A` Powder, `0x0B` Fire rod, `0x0C` Ice rod, `0x0D` Bombos, `0x0E` Ether, `0x0F` Quake.
- **Related WRAM symbols (`symbols_wram.asm`)**: `SPR0DMG` (`$7E0CE2`, queued damage), `DMGCLASS` (`$7E0CF2`, active damage class), `SPR0OAMHARM` (`$7E0E40`, OAM allocation/properties), `SPR0HP` (`$7E0E50`, sprite HP), `SPR0DMGTM` (`$7E0EF0`, damage timer).

## Prize-Drop & Secret Tables
- **Pot/bush secrets (`SpawnSecret`, `bank_06.asm`, `$068264`; fail `SpawnSecretFail` `$068262`)**:
  - Indoors (`$1B != 0`): always succeeds (pots). Outdoors (`$1B == 0`): calls `GetRandomNumber`; fails if bit `$08` is set (1/2 chance, per source comment).
  - Reads `SECRETID` (`$7E0B9C`). `0` fails. Value `$04` picks a secondary random bush entry `#$13 + (GetRandomNumber & #$03)` (`$13`–`$16`, `$068275`–`$068282`).
  - Uses 1-based lookup into `pool SpawnSecret.ID` (`bank_06.asm`, `$0681F4`–`$068209`, 22 entries `0x01`–`0x16`), spawning the sprite via `SpawnSpriteDynamically` (`bank_1D.asm`, `$1DF65D`) and populating `.mode` (`$06820A`), `.ignore_ancillae`, `.jump_velocity`, and `.offset_x`.
  - Lifted pot persistence: `POTLIFT` (`$7EF580`, `symbols_wram.asm`) tracks lifted pot secrets.
  - **Where secret IDs are defined**: `values.asm` defines `FOLLOWER`, `DUNGEON`, `OW`, `SPRITE` (absorbables `$D8`–`$E6`), `OVERLORD`, `ANCILLA`, `GARNISH`, `TILETYPE`, `OBJ`, and `DOORTYPE`—it has **no** dedicated pot/bush secret-ID enum. The canonical secret-ID table (`0x01`–`0x16`) is `pool SpawnSecret.ID` (`bank_06.asm`, `$0681F4`).
- **Enemy prize drops (`MeetYourDemise`, `bank_06.asm`, `$06F929`)**:
  1. Checks forced override `SPR0DROP` (`$0CBA,X`, `$06F976`): `1` = small key (`SPRITE E4`), `3` = green rupee (`SPRITE D9`), any other nonzero (e.g. `2`) = big key (`SPRITE E5`), jumping to `PrepareEnemyDrop` (`$06F9D7`).
  2. Otherwise reads the low nibble of `SPR0PRIZE` (`$7E0BE0`, initialized from `SpriteData_PrizePack`, `bank_0D.asm`, `$0DB632`, whose upper bits store `i`, `b`, and `s` flags per comment). Zero drops nothing; nonzero is decremented to 0-based `Y`.
  3. **Luck override**: if `$0CF9 != 0`, increments kill counter `$0CFA` and resets `$0CF9` at `10` (`#$0A`); `$0CF9 == 1` forces a drop (`.good_drop_luck`), otherwise drops nothing.
  4. **Rarity roll**: calls `GetRandomNumber` and masks with `PrizePackRarities,Y` (`bank_06.asm`, `$06FA62`–`$06FA69`: `$01` = 50%, `$00` = 100%; pack 4 is 100%, packs 1–3/5–7 are 50%, pack 8 is marked "doesn't exist" in comment). Nonzero cancels the drop.
  5. **Prize selection (`ForcePrizeDrop`, `$06F9C2`)**: indexes `PrizePackPrizes` (`bank_06.asm`, `$06FA78`) via `(Y << 3) | PRIZEX1[Y]` (`$7E0FC7,Y`), advances `PRIZEX1[Y]` modulo 8 (`AND #$07`), and falls into `PrepareEnemyDrop` (`$06F9D7`).
- **Other drop helper**: `RupeePull_SpawnPrize` (`bank_1D.asm`, `$1DFBD7`, called via `JSL` from `bank_05.asm` `$05E283`).
