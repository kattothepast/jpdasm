# Palettes (CGRAM), Filtering, and OAM

## Load when
- Modifying palette buffers, CGRAM uploads, palette filters/fades, or Link's sprite palette.
- Writing OAM entries, debugging sprite visibility/flicker, or calling `AllocateOAMInRegion*`.
- Checking how `ClearOAMBuffer`, `PrepareOAMForTransfer`, or NMI handles OAM and `SKIPOAM`.

## Skip when
- Editing VRAM tilemaps, compressed graphics sheets, or stripe/arbitrary DMA formats (also read `graphics.md` if modifying graphics transfers).
- Editing gameplay logic or audio that does not touch palettes or OAM.

---

## CGRAM Buffers & Upload

From `symbols_wram.asm`:
- **Live buffer**: `$7EC500`–`$7EC6FF` (`PAL_HUD0`–`PAL_SPR7B`, `$200` bytes).
- **Secondary/backup buffer**: `$7EC300`–`$7EC4FF` (`PALB_HUD0`–`PALB_SPR7B`, `$200` bytes).
- **Buffer selector**: `PALBUFNL`/`H` (`$7E0AA8`–`$7E0AA9`) — 16-bit offset added to `$7EC300` by `PaletteLoadSingle` (`$1BEF32`) and `PaletteLoadMultiple` (`$1BEF56`). Callers write `$00` to `$0AA9` (`$0000` → backup `$7EC300`) or `$02` (`$0200` → live `$7EC500`); `PaletteLoadMultiple_Arbitrary` ignores it and writes both buffers.
- **Upload trigger**: `DOCGRAM` (`$7E0015`). In `DoNMIUpdates` (`bank_00.asm`, `$008B87`–`$008BA7`), when nonzero, sets `CGADD = $00` and DMAs the **entire** `$0200` bytes from `$7EC500` via DMA channel 1 (mode 0, `$2200`). There is **no** partial dirty flag.
- **Flag clearing**: At `$008BAA`–`$008BAE`, a 16-bit `STZ.b $15` clears both `DOCGRAM` (`$7E0015`) and `DOHUD` (`$7E0016`).

---

## Palette Layout

SNES CGRAM holds 256 BGR555 colors (`$200` bytes). Both `$7EC300` (`PALB_*`) and `$7EC500` (`PAL_*`) share the same layout (`symbols_wram.asm`):

| Group | Live (`$7EC500`+) | Backup (`$7EC300`+) | Size / Pairing |
|---|---|---|---|
| HUD 0–7 (2bpp BG3) | `PAL_HUD0` (`$7EC500`)–`PAL_HUD7` (`$7EC538`) | `PALB_HUD0` (`$7EC300`)–`PALB_HUD7` (`$7EC338`) | 8 bytes (4 colors) each; `$40` bytes total |
| BG 2 | `PAL_BG2A` (`$7EC540`) / `PAL_BG2B` (`$7EC550`) | `PALB_BG2A` (`$7EC340`) / `PALB_BG2B` (`$7EC350`) | 16 bytes (8 colors) per half, paired A/B |
| BG 3 | `PAL_BG3A` (`$7EC560`) / `PAL_BG3B` (`$7EC570`) | `PALB_BG3A` (`$7EC360`) / `PALB_BG3B` (`$7EC370`) | 16 bytes per half, paired A/B |
| BG 4 | `PAL_BG4A` (`$7EC580`) / `PAL_BG4B` (`$7EC590`) | `PALB_BG4A` (`$7EC380`) / `PALB_BG4B` (`$7EC390`) | 16 bytes per half, paired A/B |
| BG 5 | `PAL_BG5A` (`$7EC5A0`) / `PAL_BG5B` (`$7EC5B0`) | `PALB_BG5A` (`$7EC3A0`) / `PALB_BG5B` (`$7EC3B0`) | 16 bytes per half, paired A/B |
| BG 6 | `PAL_BG6A` (`$7EC5C0`) / `PAL_BG6B` (`$7EC5D0`) | `PALB_BG6A` (`$7EC3C0`) / `PALB_BG6B` (`$7EC3D0`) | 16 bytes per half, paired A/B |
| BG 7 | `PAL_BG7A` (`$7EC5E0`) / `PAL_BG7B` (`$7EC5F0`) | `PALB_BG7A` (`$7EC3E0`) / `PALB_BG7B` (`$7EC3F0`) | 16 bytes per half, paired A/B |
| Sprite 0 | `PAL_SPRA` (`$7EC600`) / `PAL_SPRB` (`$7EC610`) | `PALB_SPRA` (`$7EC400`) / `PALB_SPRB` (`$7EC410`) | 16 bytes per half (OBJ pal 0) |
| Sprite 1 | `PAL_SPR1A` (`$7EC620`) / `PAL_SPR1B` (`$7EC630`) | `PALB_SPR1A` (`$7EC420`) / `PALB_SPR1B` (`$7EC430`) | 16 bytes per half (OBJ pal 1) |
| Sprite 2 | `PAL_SPR2A` (`$7EC640`) / `PAL_SPR2B` (`$7EC650`) | `PALB_SPR2A` (`$7EC440`) / `PALB_SPR2B` (`$7EC450`) | 16 bytes per half (OBJ pal 2) |
| Sprite 3 | `PAL_SPR3A` (`$7EC660`) / `PAL_SPR3B` (`$7EC670`) | `PALB_SPR3A` (`$7EC460`) / `PALB_SPR3B` (`$7EC470`) | 16 bytes per half (OBJ pal 3) |
| Sprite 4 | `PAL_SPR4A` (`$7EC680`) / `PAL_SPR4B` (`$7EC690`) | `PALB_SPR4A` (`$7EC480`) / `PALB_SPR4B` (`$7EC490`) | 16 bytes per half (OBJ pal 4) |
| Sprite 5 | `PAL_SPR5A` (`$7EC6A0`) / `PAL_SPR5B` (`$7EC6B0`) | `PALB_SPR5A` (`$7EC4A0`) / `PALB_SPR5B` (`$7EC4B0`) | 16 bytes per half (OBJ pal 5) |
| Sprite 6 | `PAL_SPR6A` (`$7EC6C0`) / `PAL_SPR6B` (`$7EC6D0`) | `PALB_SPR6A` (`$7EC4C0`) / `PALB_SPR6B` (`$7EC4D0`) | 16 bytes per half (OBJ pal 6) |
| Sprite 7 | `PAL_SPR7A` (`$7EC6E0`) / `PAL_SPR7B` (`$7EC6F0`) | `PALB_SPR7A` (`$7EC4E0`) / `PALB_SPR7B` (`$7EC4F0`) | 16 bytes per half (OBJ pal 7) |

### Link Palette 0 vs 7 (`LINKPALIL` / `COLROOM`)
- `LINKPALIL`/`H` (`$7E0346`–`$7E0347`) holds `$0E00` (OBJ palette 7) or `$0000` (OBJ palette 0).
- `COLROOM`/`H` (`$7E0ABD`–`$7E0ABE`) is set in rooms using color math for sprites (per `symbols_wram.asm` comment; high byte unused).
- In `bank_0D.asm` (`$0DA478`–`$0DA483`), `LINKPALIL` defaults to **`$0E00` (palette 7)**, and when `COLROOM` is **nonzero**, it is zeroed to **`$0000` (palette 0)** (so Link avoids SNES OBJ color math, which applies to OBJ palettes 4–7).

---

## Palette Filtering

Core tables and routines live in `bank_00.asm`:
- `PaletteFilterColorAdd` (`$00E8B0`): per-channel step deltas (`$FFFF`/`$0001` R, `$FFE0`/`$0020` G, `$FC00`/`$0400` B).
- `PaletteFilterColorMasks` (`$00E8BC`): bitmask table governing which color levels step on each fade tick.
- `PaletteFilter` (`$00E93C`): calls `ApplyPaletteFilter` on even frames (`FRAME` bit 0 clear).
- `ApplyPaletteFilter` (`$00E944`): reads `FADETIME` (`$7EC007`), `RMFADEDIR` (`$7EC009`), and `FADETGT` (`$7EC00B`), calls `PaletteFilter_FilterColors` starting at `X = #$0040`, separately steps backdrop color `$7EC500` against `$7EC300`, updates fade timer/direction, and increments `DOCGRAM` (`$00E9F9` / `$00EA11`).
- `PaletteFilter_FilterColors` (`$00EA14`): steps `$7EC500,X` toward/from `$7EC300,X` up to `$01E0`, **skipping** `$01B0`–`$01BF` (`PAL_SPR5B`, `$00EA66`–`$00EA72`). Thus `ApplyPaletteFilter` modifies BG palettes 2–7 and sprite palettes 0–6 (except `PAL_SPR5B`), leaving HUD (`$7EC508`–`$7EC53F`) and sprite palette 7 (`$7EC6E0`–`$7EC6FF`) untouched.
- **Filter state variables** (`symbols_wram.asm`):
  - `DARKNESS`/`H` (`$7EC017`–`$7EC018`): torch-room darkness level (per comment; high byte unused).
  - `AGAFADETIME` (`$7EC019`) & `AGAFADEDIR` (`$7EC01F`): Agahnim shadow fade state; `AgahnimWarpShadowFilter` (`$00ECFA`) copies them into `$7EC007`/`$7EC009`.
- **Specialized `PaletteFilter_*` routines** (`bank_00.asm`):
  - `PaletteFilter_AttractPlaque` (`$00EB8E`), `PaletteFilter_WishPonds` (`$00EBF5`).
  - `PaletteFilter_RestoreSprite5Left` (`$00EC22`, restores `$7EC4A0`–`$7EC4AF` -> `$7EC6A0`–`$7EC6AF`), `PaletteFilter_Sprite5Left` (`$00EC3D`).
  - `PaletteFilter_KholdstareShell_init` (`$00EC84`), `PaletteFilter_KholdstareShell_disable_subscreen` (`$00ECA6`), `PaletteFilter_KholdstareShell` (`$00ECA9`).
  - `PaletteFilter_RestoreTRock` (`$00EDAC`), `PaletteFilter_RestoreAdditive` (`$00EDC5`), `PaletteFilter_RestoreSubtractive` (`$00EE1C`).
  - `PaletteFilter_InitializeWhiteFilter` (`$00EE73`), `PaletteFilter_BlindingWhite` (`$00EEEC`), `PaletteFilter_StartBlindingWhite` (`$00EF22`), `PaletteFilter_BlindingWhiteTriforce` (`$00EF85`).
  - `PaletteFilter_WhirlpoolBlue` (`$00EF92`), `PaletteFilter_IsolateWhirlpoolBlue` (`$00F007`), `PaletteFilter_WhirlpoolRestoreBlue` (`$00F045`), `PaletteFilter_WhirlpoolRestoreRedGreen` (`$00F0C2`).
  - `PaletteFilter_RestoreBGSubstractiveStrict` (`$00F130`), `PaletteFilter_RestoreBGAdditiveStrict` (`$00F164`).
  - `UNREACHABLE_00EA79` (`$00EA79`): unused palette filter variant (per comment).
- **Overwrite warning**: filters overwrite shared live rows directly from `$7EC300`, and some routines (e.g., `PaletteFilter_InitializeWhiteFilter` at `$00EE73`) overwrite the entire `$7EC300`–`$7EC4FF` backup buffer with `$7FFF`. Wait until transitions/filters finish or update both buffers when appropriate.

---

## Palette Loaders & Selectors (`bank_1B.asm`)

All standard palette-loading routines live in `bank_1B.asm` (`$1BEC77`–`$1BF0C2+`) and read from `PaletteData` via three copy helpers:
- `PaletteLoadSingle` (`$1BEF30`): copies `X + 1` BGR555 words to `$7EC300 + A + $0AA8`.
- `PaletteLoadMultiple` (`$1BEF4B`): copies `Y + 1` rows of `X + 1` words, stepping destination by `#$0020` per row, to `$7EC300 + A + $0AA8`.
- `PaletteLoadMultiple_Arbitrary` (`$1BEF7B`): copies `X + 1` words to **both** `$7EC300 + A` and `$7EC500 + A` (ignores `$0AA8`).

### Selector Registers (`$7E0AAC`–`$7E0AB8`)

| Symbol | Addr | Loader (`bank_1B.asm`) | Destination (offset into `$7EC300` / `$7EC500`) | Primary Callers / Notes |
|---|---|---|---|---|
| `PALSPR0` | `$7E0AAC` | `PaletteLoad_SpritePal0Left` (`$1BEC77`) | `+$0102` (`PAL*_SPRA` c1–7), or `+$01E2` (`PAL*_SPR7A` c1–7) if `COLROOM != 0` | 7 colors from `PaletteData.spritepal0_00`. Set from `UnderworldPaletteSets+1` (`bank_01.asm` `$01B630`), `bank_0C.asm` (`$0CEEE3`, `$0CEF65`, `$0CEFD3`), and `$01`/`$03` (LW/DW) in `OverworldLoadScreensPaletteSet_Preloaded` (`bank_02.asm` `$02C43F`). |
| `PALSPR1` | `$7E0AAD` | `PaletteLoad_SpriteAux1` (`$1BECC5`) | `+$01A2` (`PAL*_SPR5A` c1–7) | 7 colors from `PaletteData.spriteaux_00`. Set from `UnderworldPaletteSets+2` (`$01B637`), `OverworldSpritesPaletteSet+0` (`bank_0C.asm` `$0CFF43`), and `bank_02.asm` (`$028642`). |
| `PALSPR2` | `$7E0AAE` | `PaletteLoad_SpriteAux2` (`$1BECE4`) | `+$01C2` (`PAL*_SPR6A` c1–7) | 7 colors from `PaletteData.spriteaux_00`. Set from `UnderworldPaletteSets+3` (`$01B63E`), `OverworldSpritesPaletteSet+1` (`bank_0C.asm` `$0CFF4C`), and `bank_02.asm` (`$028649`). |
| `PALUNU` | `$7E0AB0` | `UNREACHABLE_1BED4F` (`$1BED4F`) | `+$01C2` (`PAL*_SPR6A` c1–7) | **Unused** — only read at `$1BED51` in an unreachable routine (would copy 7 colors from `PaletteData.environment_00`). |
| `PALAB1` | `$7E0AB1` | `PaletteLoad_SpriteEnvironment` (`$1BED6E`) / `_Underworld` (`$1BED72`) | Indoors: `+$01D2` (`PAL*_SPR6B` c1–7). Outdoors: `+$0112`/`+$01F2` + `+$01D2` | Indoors (or via `_Underworld`), loads 7 colors from `PaletteData.environment_00` selected by `$0AB1`. Outdoors (`$1BED91`), **ignores `$0AB1`** and loads fixed `environment_00` halves (`X = $07` LW / `$09` DW → `+$0112` `PAL*_SPRB` or `+$01F2` `PAL*_SPR7B` if `COLROOM != 0`; `X - 1` → `+$01D2` `PAL*_SPR6B`). Written in `bank_00.asm` (`$00E447`/`$00E450`), `bank_02.asm`, `bank_08.asm`, `bank_09.asm`. |
| `PALHUD` | `$7E0AB2` | `PaletteLoad_HUD` (`$1BEE52`) | `+$0000` (`PAL*_HUD0`–`HUD7`, 2×16 colors) | BG3 2bpp palettes from `PaletteData.hud_00`. |
| `PALAB3` | `$7E0AB3` | `PaletteLoad_OWBGMain` (`$1BEEC7`) | `+$0042` (BG2–BG6 left halves A, c1–7; 5×7 colors) | From `PaletteData.owmain_00`. Set in `OverworldLoadScreensPaletteSet` (`bank_02.asm` `$02C411`: `0`/`1` LW/DW, `2`/`3` Death Mountain LW/DW) and `$02C347` (`$04`). |
| `PALAB4` | `$7E0AB4` | `PaletteLoad_OWBG1` (`$1BEEE8`) | `+$0052` (BG2–BG4 right halves B, c1–7; 3×7 colors) | From `PaletteData.owaux_00`. Set from `OverworldPaletteSet+0` in `OverworldPalettesLoader` (`bank_0C.asm` `$0CFF24`) and `bank_02.asm` (`$02C34C`). |
| `PALAB5` | `$7E0AB5` | `PaletteLoad_OWBG2` (`$1BEF0C`) | `+$00B2` (BG5–BG7 right halves B, c1–7; 3×7 colors) | From `PaletteData.owaux_00`. Set from `OverworldPaletteSet+1` in `OverworldPalettesLoader` (`bank_0C.asm` `$0CFF2D`) and `bank_02.asm` (`$0285E7`, `$02C34F`). |
| `PALBG` | `$7E0AB6` | `PaletteLoad_UnderworldSet` (`$1BEE74`) | `+$0042` (BG2–BG7 c1–15; 6×15 colors) + `+$0112` (`PAL*_SPRB`) or `+$01F2` (`PAL*_SPR7B`) if `COLROOM != 0` | From `PaletteData.dungeon_00`; also mirrors first 7 colors to the OBJ 0B/7B half. Set from `UnderworldPaletteSets+0` (`bank_01.asm` `$01B629`) and `bank_0C.asm`. |
| `PALAB7` | `$7E0AB7` | *(none)* | *(none)* | **Unused** — never written; read once in `Overworld_CopyPalettesToCache_WithPrep` (`bank_02.asm` `$02C3D1`) and copied to `$7EC20C`. |
| `PALAB8` | `$7E0AB8` | `PaletteLoad_OWBG3` (`$1BEEA8`) | `+$00E2` (`PAL*_BG7A` c1–7; 7 colors) | Animated overworld BG palette from `PaletteData.owanim_00`. Set from `OverworldPaletteSet+2` in `OverworldPalettesLoader` (`bank_0C.asm` `$0CFF36`), `bank_02.asm` (`$02C354`), and `bank_0C.asm` (`$0CC248`). |

### Other Key `bank_1B.asm` Loaders & Coordinators
- **Equipment (write both buffers via `PaletteLoadMultiple_Arbitrary` & increment `DOCGRAM`)**: `PaletteLoad_Sword` (`$1BED03`, `+$01B2`, 3 colors from `$7EF359`), `PaletteLoad_Shield` (`$1BED29`, `+$01B8`, 4 colors from `$7EF35A`), `PaletteLoad_LinkArmorAndGloves` (`$1BEDF9`, `+$01E2`, 15 colors from `$7EF35B`), `PaletteLoad_LinkGloves` (`$1BEE1B`, writes `$7EC4FA` & `$7EC6FA` from `$7EF354`).
- **Fixed / specialized loaders**: `PaletteLoad_SpriteMain` (`$1BEC9E`, `+$0122`, 4×15 colors for SPR1–SPR4, LW/DW via `OWSCR` bit `$40`), `PaletteLoad_DungeonMapSprite` (`$1BEDDD`, `+$0182`, 3×7 colors), `PaletteLoad_DungeonMapBG` (`$1BEE3A`, `+$0040`, 6×16 colors), `PaletteLoadForFileSelect` (`$1BEF96`, plus `_Armor`/`_Sword`/`_Shield`), `PaletteLoadAgahnim` (`$1BF0C2`).
- **High-level coordinators**: `LoadUnderworldPalettes` (`bank_02.asm`, `$02C394`), `OverworldLoadScreensPaletteSet` (`bank_02.asm`, `$02C3F6`), and `OverworldPalettesLoader` (`bank_0C.asm`, `$0CFF18`).
- **Visual reference**: `resources/palettes.png` exists in the repo but has no accompanying text key.

### Palette Save/Restore (`PALSAVE` `$7FDD80` & `AUXPALSAVE` `$7FDE00`)
Together `$7FDD80`–`$7FDF7F` form a contiguous `$0200`-byte scratch buffer (`PALSAVE` is the first `$80` bytes; `AUXPALSAVE` starts at `+$80`, copied in `$80`- or `$40`-byte chunks):
1. **Dungeon map** (`bank_18.asm` ↔ `bank_0A.asm`): `Module0E_03_00_DarkenAndPrep` (`$18BC0C`; saves at `$18BC3E`–`$18BC56`) copies all `$0200` bytes of **live** `$7EC500`–`$7EC6FF` → `$7FDD80`–`$7FDF7F`; `UnderworldMap_RecoverGFX` (`$0AEF29`; restores at `$0AEF8E`–`$0AEFAA`) copies it back to `$7EC500`–`$7EC6FF`.
2. **Game over** (`bank_09.asm`): `GameOver_InitializeAndFadeMusic` (`$09F2A4`; `$09F2DF`–`$09F2F7`) saves the first `$0100` bytes of **backup** `$7EC300`–`$7EC3FF` (HUD + BG) → `$7FDD80`–`$7FDE7F` (and zeroes `$7EC340`–`$7EC3FF`); `GameOver_RiseALittle` (`$09F6B6`; `$09F6C0`–`$09F6DC`, when no fairy refill remains) restores `$7EC300`–`$7EC3FF` and zeroes live `$7EC540`–`$7EC5FF`.
3. **White flash / tower flash** (`bank_07.asm`): `PaletteBlackAndWhiteSomething` (`$07F894`; `$07F89C`–`$07F8B4`, called by `FlashTowerAfterCrystals` `bank_04.asm` `$04E845` and `bank_02.asm` `$02A063`/`$02B354`) saves all `$0200` bytes of **backup** `$7EC300`–`$7EC4FF` → `$7FDD80`–`$7FDF7F` and fills `$7EC300`–`$7EC4FF` with `$7FFF`; `RestorePalette` (`$07F91C`; `$07F92D`–`$07F969`) restores `$7EC300`–`$7EC4FF`.

---

## OAM Buffers & Pipeline

### WRAM Layout (`symbols_wram.asm`)
- `OAMQL` (`$7E0800`): 512-byte low OAM table (128 sprites × 4 bytes: X, Y, tile, attr).
- `OAMQH` (`$7E0A00`): 32-byte packed high OAM table (2 bits per sprite: X-MSB and size).
- `OAMQSX` (`$7E0A20`): 128-byte unpacked auxiliary table (1 byte per sprite holding the 2 bits packed into `OAMQH` each frame).
- `OAMLP`/`H` (`$7E0090`–`$7E0091`): indirect pointer into `OAMQL` used by draw routines.
- `OAMHP`/`H` (`$7E0092`–`$7E0093`): indirect pointer into `OAMQSX` used by draw routines.

### Per-Frame Sequence (`bank_00.asm`)
1. `ClearOAMBuffer` (`$00841E`): sets every sprite's Y-coordinate in `OAMQL` (`$0801`, `$0805`, …, `$09FD`) to `$F0` (off-screen). Does **not** clear `OAMQH` or `OAMQSX`.
2. Draw routines write into `($90)` (`OAMQL`) and `($92)` (`OAMQSX`).
3. `PrepareOAMForTransfer` (`$0085FC`):
   - Packs every 4 bytes of `OAMQSX` (`$0A20`–`$0A9F`) into 1 byte of `OAMQH` (`$0A00`–`$0A1F`) via shifts and `ORA` (`$0085FC`–`$00865A`).
   - Populates dynamic graphics DMA pointers for NMI: Link head/body/aux (`HEADGFXT`..`AUXGFX2` `$7E0ACC`–`$7E0AD7` from `LinkOAM_*Addresses`), sword (`SWDGFXT`/`B` `$7E0AC0`–`$7E0AC3`), shield (`SHDGFXT`/`B` `$7E0AC4`–`$7E0AC7`), Y-item (`ITEMGFXT`/`B` `$7E0AC8`–`$7E0ACB`), pushblocks (`BLKGFXT`/`B` `$7E0AD8`–`$7E0ADB`), animated BG tiles, rupees (`RUPGFXT`/`B` `$7E0AE0`–`$7E0AE3`), and followers (`FLWHGFXT`..`FLWBGFXB` `$7E0AEC`–`$7E0AF3`).
4. NMI upload (`DoNMIUpdates`, `$008BB0`–`$008BCA`): on **non-lag** frames only (`LAG` `$7E0012 == $00`), writes `OAMADDR = $0000` and DMAs `$0220` bytes from `$000800` (bank `$00` mirror of `$7E0800`–`$7E0A1F`) via DMA channel 0 (mode 0, `$0400`).
- **`SKIPOAM` (`$7E0710`) caveat**: despite its name, `SKIPOAM` only skips `.do_sprite_updates` (the dynamic VRAM tile DMA block, `$0089EA` -> `$008B67`). It does **not** skip the `$0220`-byte OAM DMA at `$008BB0`.

---

## OAM Allocation & Flicker

Sprites are partitioned into 6 allocation regions (A–F), with base offsets reset by `ResetOAMRegionBases` (`bank_06.asm`, `$0683D3`) and allocated by `AllocateOAMInRegionA`–`F` (`bank_0D.asm`, `$0DBA80`–`$0DBA94`) -> `AllocateOAMInRegion` (`$0DBA96`).

| Region | Entry (`bank_0D.asm`) | Base (`$0683C7`) | End (`.region_end`, `$0DBA9E`) | Cursor (`$7E0FE0`+) | Flicker Counter (`$7E0FEC`+) |
|---|---|---|---|---|---|
| A | `AllocateOAMInRegionA` (`$0DBA80`) | `$0030` | `$0171` * | `OAMAH`/`L` (`$7E0FE0`) | `OAMFLKAH`/`L` (`$7E0FEC`) |
| B | `AllocateOAMInRegionB` (`$0DBA84`) | `$01D0` | `$0201` | `OAMBH`/`L` (`$7E0FE2`) | `OAMFLKBH`/`L` (`$7E0FEE`) |
| C | `AllocateOAMInRegionC` (`$0DBA88`) | `$0000` | `$0031` | `OAMCH`/`L` (`$7E0FE4`) | `OAMFLKCH`/`L` (`$7E0FF0`) |
| D | `AllocateOAMInRegionD` (`$0DBA8C`) | `$0030` | `$00C1` | `OAMDH`/`L` (`$7E0FE6`) | `OAMFLKDH`/`L` (`$7E0FF2`) |
| E | `AllocateOAMInRegionE` (`$0DBA90`) | `$0120` | `$0141` | `OAMEH`/`L` (`$7E0FE8`) | `OAMFLKEH`/`L` (`$7E0FF4`) |
| F | `AllocateOAMInRegionF` (`$0DBA94`) | `$0140` | `$01D1` | `OAMFH`/`L` (`$7E0FEA`) | `OAMFLKFH`/`L` (`$7E0FF6`) |

*\* Source comment at `$0DBA9E`: `[BUG] ? this doesn't give any room for the last flicker slot?` (Region A's 8th flicker slot is `$0170`).*

- **Allocation mechanics** (`bank_0D.asm`, `.execute` `$0DBB0A`–`$0DBB5A`): caller passes requested byte count (in `A`, 4 bytes per OAM entry). If `cursor + size < region_end`, it advances the cursor (`$0FE0,Y`). Otherwise it increments `OAMFLK*` (`$0FEC,Y`; high byte unused, always written `0` per `symbols_wram.asm` comment), masks `& 7`, and picks a fallback offset from `.flicker_slot` (`$0DBAAA`, 8 slots per region). It then sets `OAMLP` (`$90`) = `$0800 + offset` and `OAMHP` (`$92`) = `$0A20 + (offset >> 2)`.
- **Region overlap & edge notes**: Regions A and D both start at `$0030` (D ends at `$00C1`, A at `$0171`), and Region D's 8th `.flicker_slot` entry (`$00C8`) sits past its `.region_end` (`$00C1`).
- **Related controls** (`symbols_wram.asm`):
  - `LAYERING` (`$7E0FB3`): forces OAM allocation to consider entity layer (also required for sprites to drop between layers on mask `1C`, per comment).
  - `SPR0OAMHARM`–`SPRFOAMHARM` (`$7E0E40`–`$7E0E4F`): per-slot byte for the 16 sprite slots (`SPR0`–`SPRF`) controlling OAM allocation and other properties (per comment).
- **Warning**: writing directly to raw `OAMQL`/`OAMQSX` addresses bypasses region cursors and flicker fallback, risking sprite corruption or overwriting other entities.

---

## Hard Constraints & Gotchas

- **Full-buffer CGRAM DMA only**: setting `DOCGRAM` (`$7E0015`) always uploads all `$0200` bytes from `$7EC500` starting at `CGADD` `$00`. There is no partial dirty flag (`bank_00.asm`, `$008B87`–`$008BA7`).
- **16-bit flag clear**: `DoNMIUpdates` executes a 16-bit `STZ.b $15` (`$008BAE`), clearing both `DOCGRAM` (`$7E0015`) and `DOHUD` (`$7E0016`) together.
- **Link palette polarity**: `LINKPALIL` (`$7E0346`) is `$0E00` (palette 7) normally and switches to **`$0000` (palette 0)** when `COLROOM` (`$7E0ABD`) is nonzero (`bank_0D.asm`, `$0DA478`–`$0DA483`)—not the reverse.
- **Filter exclusions & clobbering**: `ApplyPaletteFilter` (`$00E944`) skips HUD (`$7EC508`–`$7EC53F`), `PAL_SPR5B` (`$7EC6B0`–`$7EC6BF`), and sprite palette 7 (`$7EC6E0`–`$7EC6FF`), while `PaletteFilter_InitializeWhiteFilter` (`$00EE73`) overwrites the entire `$7EC300`–`$7EC4FF` backup buffer with `$7FFF`.
- **Non-lag gating**: both CGRAM and OAM DMAs run inside `DoNMIUpdates`, which NMI skips whenever `LAG` (`$7E0012`) is nonzero (`bank_00.asm`, `$008138`–`$00813A`).
- **`ClearOAMBuffer` leaves high/aux tables intact**: it only sets Y-bytes in `OAMQL` (`$7E0800`) to `$F0`; draw routines must still write valid `OAMQSX` (`$7E0A20`) bits before `PrepareOAMForTransfer` packs them into `OAMQH` (`$7E0A00`).
- **`SKIPOAM` does not skip OAM DMA**: `SKIPOAM` (`$7E0710`) skips dynamic VRAM sprite/animated-tile DMA only; the `$0220`-byte OAM DMA (`$008BB0`) still executes.
- **Raw OAM writes break flicker**: always allocate through `AllocateOAMInRegionA`–`F` rather than hardcoding `OAMQL` indices unless an entity owns a reserved range.

---

## Further Reading (Repository Notes)
- `resources/sprites.txt` — sprite slot/ID documentation (not duplicated here).
- `resources/memory_usage_ancilla.txt` — ancilla RAM usage documentation.
