# SRAM & Save Data (`sram.md`)

## Load when
- Reading, writing, verifying, or relocating save-file data in SRAM (`$70:0000`–`$70:1FFF`) or its live WRAM mirror (`WRAMSAVE`, `$7EF000`–`$7EF4FF`).
- Checking how `SaveGameFile`, boot validation (`$55AA`), or file-select checksum verification (`$5A5A`) work.
- Looking for unused/free bytes inside SRAM or save slots.

## Skip when
- Working with general volatile WRAM outside `$7EF000`–`$7EF4FF` (see `memory.md` instead).
- Working with unrelated ROM/CPU/PPU topics.

---

## SRAM Layout (`$70:0000`–`$70:1FFF`, 8 KB)
Defined in `symbols_sram.asm` (lines 1–47). Each save file is `$0500` bytes and stored twice: a main copy and a backup mirror at **`+$0F00`**.

| Slot | Main Symbol / Address | Mirror Symbol / Address (`+$0F00`) | Size |
|---|---|---|---|
| File 1 | `FILE1MAIN` (`$700000`) | `FILE1COPY` (`$700F00`) | `$0500` |
| File 2 | `FILE2MAIN` (`$700500`) | `FILE2COPY` (`$701400`) | `$0500` |
| File 3 | `FILE3MAIN` (`$700A00`) | `FILE3COPY` (`$701900`) | `$0500` |
| Free | `FREESRAM` (`$701E00`) | — | `$01FE` |
| Active index | `SRAMOFF` (`$701FFE`) | — | `$0002` |

---

## Live WRAM Mirror: `WRAMSAVE` (`$7EF000`–`$7EF4FF`)
SRAM is not accessed directly during gameplay—only when verifying, loading, or saving (`symbols_sram.asm` lines 49–54). During play, the active file lives at `WRAMSAVE` (`$7EF000`–`$7EF4FF`).

- **Offset rule**: the offset into a file's SRAM block is the **low 12 bits (bottom 3 nibbles)** of the WRAM address (e.g. `$7EF340` = `+$0340` into the slot).
- Grep `symbols_sram.asm` (~971 lines) for exact flag/item symbols. Major regions:

| WRAM Range | Slot Offset | Symbol(s) | Contents (`symbols_sram.asm`) |
|---|---|---|---|
| `$7EF000`–`$7EF27F` | `+$000`–`+$27F` | `RMFLG000`–`RMFLG13F` | Underworld room flags (2 bytes/room: doors, boss, key/chests, quadrants). |
| `$7EF280`–`$7EF301` | `+$280`–`+$301` | `OWFLG00`–`OWFLG81` | Overworld flags (`.io. ..b.`; `80`–`81` are special screens). |
| `$7EF302`–`$7EF31F` | `+$302`–`+$31F` | `OWFLG82`–`OWFLG9F` | Unused per comment, **but written when splashing in special overworld** due to shared code. |
| `$7EF320`–`$7EF33F` | `+$320`–`+$33F` | *(unlabeled gap)* | Confirmed unused/unreferenced in `bank_*.asm` except `$7EF33F`, used solely as a 1-based indexed base (`$7EF33F,X` with `X = YSEL` `$0202`) into `$7EF340+` (`BOW`/inventory): `CheckForHavingItem` (`bank_0D.asm` `$0DDEB3`, line 14110), `ItemMenu_YItemSelection` (`bank_0D.asm` `$0DDF43`, line 14246, `STA.l`), `UpdateHUDBuffer_update_item` (`bank_0D.asm` `$0DFB63`, line 18096), and `ReleaseBeeFromBottle` (`bank_1E.asm` `$1EDCFB`, line 16126). |
| `$7EF340`–`$7EF389` | `+$340`–`+$389` | `BOW`–`KEYSGANON` | Inventory, equipment, bottles, `RUPEES`/`RUPEEDISP`, compass/big-key/map bitfields, `MAXHP`/`CURHP` (die at `$00` or `>= $A8`), `MAGPOW`, `ABILITY`, `PENDANTS`, `CRYSTALS`, `MAGCON`, per-dungeon keys. |
| `$7EF3C5`–`$7EF3D3` | `+$3C5`–`+$3D3` | `GAMESTATE`–`FOLLOWERING` | Progression (`GAMESTATE` `$00` cannot save), `PROGLITE`/`PROGLITE2`, `MAPICON`, `SPAWNPT`, `SAVEWORLD`/`SAVEWORLDU` (keep high byte `$00`), follower state/cache. |
| `$7EF3D9`–`$7EF3E0` | `+$3D9`–`+$3E0` | `NAME1L`–`NAME4H` | Player name (4 characters, 2 bytes each). |
| `$7EF3E1`–`$7EF3E2` | `+$3E1`–`+$3E2` | `SCHKSML`, `SCHKSMH` | Magic signature `$55AA` (see integrity fields below). |
| `$7EF3E3`–`$7EF402` | `+$3E3`–`+$402` | `GPSEWER`–`GAMESPLAYED` | Per-dungeon/segment/total games played (`$FFFF` hides total on file select). |
| `$7EF4FE`–`$7EF4FF` | `+$4FE`–`+$4FF` | `SAVECKSML`, `SAVECKSMH` | Additive 16-bit checksum complement (see integrity fields below). |

---

## Core Inventory, Stats & Progress (`$7EF340`–`$7EF3DF`)
SRAM slot offset is the low 12 bits (`+$340`–`+$3DF`). See `symbols_sram.asm` for the full per-room (`$7EF000`–`$7EF27F`) and per-screen (`$7EF280`–`$7EF31F`) flag definitions.

### Equipment & Inventory (`$7EF340`–`$7EF35F`)
| WRAM | Symbol | Values / Notes (`$00` = nothing unless noted) |
|---|---|---|
| `$7EF340` | `BOW` | `01` bow, `02` bow+arrows, `03` silver bow, `04` silver bow+arrows (HUD draw picks arrow/non-arrow) |
| `$7EF341` | `BOOMER` | `01` blue, `02` red boomerang |
| `$7EF342` | `HOOKSHOT` | `01` hookshot |
| `$7EF343` | `BOMBS` | Bomb count |
| `$7EF344` | `SHROOM` | `01` mushroom, `02` powder |
| `$7EF345` | `FIREROD` | `01` fire rod |
| `$7EF346` | `ICEROD` | `01` ice rod |
| `$7EF347`–`$7EF349` | `BOMBOS`, `ETHER`, `QUAKE` | `01` each medallion |
| `$7EF34A`–`$7EF34B` | `LAMP`, `HAMMER` | `01` lamp, `01` magic hammer |
| `$7EF34C` | `FLUTE` | `01` shovel, `02` inactive flute, `03` active flute |
| `$7EF34D`–`$7EF34E` | `BUGNET`, `BOOK` | `01` bug catching net, `01` Book of Mudora |
| `$7EF34F` | `BOTSEL` | `00` nothing; nonzero = index of selected bottle |
| `$7EF350`–`$7EF352` | `SOMARIA`, `BYRNA`, `CAPE` | `01` Cane of Somaria, `01` Cane of Byrna, `01` magic cape |
| `$7EF353` | `MIRROR` | `01` letter (works like mirror), `02` mirror, `03` Triforce (scrapped) |
| `$7EF354` | `GLOVES` | `00` lift 1 (none), `01` lift 2 (Power Glove), `02` lift 3 (Titan's Mitt) |
| `$7EF355` | `BOOTS` | `01` Pegasus Boots (**also requires `ABILITY` bit 2 to dash**) |
| `$7EF356`–`$7EF357` | `FLIPPERS`, `PEARL` | `01` Zora's Flippers, `01` Moon Pearl |
| `$7EF358` | `UNUSED_7EF358` | Unused (appears to be for nothing) |
| `$7EF359` | `SWORD` | `01` fighter, `02` master, `03` tempered, `04` golden, `$FF` handed in to smithy |
| `$7EF35A` | `SHIELD` | `01` fighter, `02` fire, `03` mirror |
| `$7EF35B` | `ARMOR` | `00` green jerkin, `01` blue mail, `02` red mail |
| `$7EF35C`–`$7EF35F` | `BOTTLE1`–`BOTTLE4` | `01` mushroom (unused), `02` empty, `03` red, `04` green, `05` blue potion, `06` fairy, `07` bee, `08` good bee |

### Resources & Dungeon Items (`$7EF360`–`$7EF37B`)
- **Shared dungeon bitmask** for `COMPASS1`/`2`, `BIGKEY1`/`2`, and `DNGMAP1`/`2` (`*2` = `SET 2` high byte, `*1` = `SET 1` low byte):
  - `SET 2` (`xced aspm`): `x` (b7) Sewers, `c` (b6) Hyrule Castle, `e` (b5) Eastern, `d` (b4) Desert, `a` (b3) Agahnim's Tower, `s` (b2) Swamp, `p` (b1) Palace of Darkness, `m` (b0) Misery Mire.
  - `SET 1` (`wihb tg..`): `w` (b7) Skull Woods, `i` (b6) Ice, `h` (b5) Tower of Hera, `b` (b4) Thieves' Town, `t` (b3) Turtle Rock, `g` (b2) Ganon's Tower; b1–b0 unused.

| WRAM | Symbol | Size / Meaning |
|---|---|---|
| `$7EF360` | `RUPEES` | 2B actual rupees (`RUPEEDISP` ticks toward this value) |
| `$7EF362` | `RUPEEDISP` | 2B HUD-displayed rupees |
| `$7EF364`–`$7EF365` | `COMPASS1`, `COMPASS2` | 2B compass bitfield (shared mask above) |
| `$7EF366`–`$7EF367` | `BIGKEY1`, `BIGKEY2` | 2B big key bitfield (shared mask above) |
| `$7EF368`–`$7EF369` | `DNGMAP1`, `DNGMAP2` | 2B dungeon map bitfield (shared mask above) |
| `$7EF36A` | `WISHRUP` | 1B rupees donated to fairies |
| `$7EF36B` | `HEARTPC` | 1B heart pieces toward next container (intended `0`–`3`) |
| `$7EF36C` | `MAXHP` | 1B max health (`$08` = 1 heart container) |
| `$7EF36D` | `CURHP` | 1B current health (die at `$00` or `>= $A8`) |
| `$7EF36E` | `MAGPOW` | 1B magic power, capped at `128` (`$80`) |
| `$7EF36F` | `KEYS` | 1B key count for the currently loaded dungeon |
| `$7EF370`–`$7EF371` | `BOMBCAP`, `ARROWCAP` | 1B each; capacity upgrades received |
| `$7EF372`–`$7EF373` | `HEALME`, `ZAPME` | 1B refill queues: health (expects multiples of 8) and magic |
| `$7EF374` | `PENDANTS` | `.... .gbr`: `g` (b2) Courage/green, `b` (b1) Power/blue, `r` (b0) Wisdom/red |
| `$7EF375`–`$7EF376` | `BOMBME`, `SHOOTME` | 1B refill queues: bombs and arrows |
| `$7EF377` | `ARROWS` | 1B arrow count |
| `$7EF378` | `UNUSED_7EF378` | 1B unused |
| `$7EF379` | `ABILITY` | `lrtu pbsh`: `l` (b7) Lift (only `"LIFT.1"` display), `r` (b6) Read, `t` (b5) Talk, `u` (b4) unused/set by default, `p` (b3) Pull, `b` (b2) Run, `s` (b1) Swim, `h` (b0) Pray (unused, mostly cut off by HUD) |
| `$7EF37A` | `CRYSTALS` | `.wbs tipm`: `w` (b6) Skull Woods, `b` (b5) Thieves' Town, `s` (b4) Swamp, `t` (b3) Turtle Rock, `i` (b2) Ice, `p` (b1) PoD, `m` (b0) Misery Mire |
| `$7EF37B` | `MAGCON` | `00` normal, `01` half, `02` quarter magic (no special HUD graphic; not all costs are quartered) |

### Per-Dungeon Keys & Unused Block (`$7EF37C`–`$7EF3C4`)
- **Keys (`$7EF37C`–`$7EF389`, 14 bytes)** — `$7EF37C` `KEYSSEWER`, `$7EF37D` `KEYSHYRULE` (kept in sync with Sewers), `$7EF37E` `KEYSEAST`, `$7EF37F` `KEYSDESERT`, `$7EF380` `KEYSAGA`, `$7EF381` `KEYSSWAMP`, `$7EF382` `KEYSPOD`, `$7EF383` `KEYSMIRE`, `$7EF384` `KEYSWOODS`, `$7EF385` `KEYSICE`, `$7EF386` `KEYSHERA`, `$7EF387` `KEYSTHIEF`, `$7EF388` `KEYSTROCK`, `$7EF389` `KEYSGANON`.
- **Unused block (`$7EF38A`–`$7EF3C4`, `$3B` bytes)** — `UNUSED_7EF38A` starts a single contiguous unused block through `$7EF3C4` (no misc/name fields live here; see Free SRAM section below).

### Progress, World & Follower (`$7EF3C5`–`$7EF3DF`)
| WRAM | Symbol | Meaning / Values |
|---|---|---|
| `$7EF3C5` | `GAMESTATE` | `00` very start (**cannot save**), `01` Uncle reached, `02` Zelda rescued, `03` Agahnim defeated |
| `$7EF3C6` | `PROGLITE` | `.fbh .zsu`: `f` (b6) fortune teller set toggle, `b` (b5) Book obtained/mentioned (Aginah), `h` (b4) Uncle left house (`0` spawn/`1` gone), `z` (b2) Zelda to Sanctuary, `s` (b1) Priest visited after re-kidnap, `u` (b0) Uncle visited in passage (`0` spawn/`1` gone) |
| `$7EF3C7` | `MAPICON` | `00` X castle, `01` X Kakariko, `02` X Eastern, `03` pendants+MS, `04` MS on LW, `05` skull castle, `06` crystal PoD, `07` 7 crystals, `08` skull GT |
| `$7EF3C8` | `SPAWNPT` | `00` Link's house, `01` Sanctuary, `02` Prison, `03` Uncle, `04` Throne, `05` Old man cave, `06` Old man home |
| `$7EF3C9` | `PROGLITE2` | `t.dp s.bh`: `t` (b7) tempering sword, `d` (b5) swordsmith rescued, `p` (b4) purple chest opened, `s` (b3) Stumpy stumped, `b` (b1) vendor bottle bought, `h` (b0) hobo bottle received |
| `$7EF3CA`–`$7EF3CB` | `SAVEWORLD`, `SAVEWORLDU` | `.d.. ....`: `d` (b6) `0` Light World / `1` Dark World. Keep high byte `SAVEWORLDU` = `$00` (pots read 16-bit) |
| `$7EF3CC` | `FOLLOWER` | Current follower ID |
| `$7EF3CD`–`$7EF3D0` | `FOLLOWCYL`, `FOLLOWCYH`, `FOLLOWCXL`, `FOLLOWCXH` | Cached follower Y/X coordinates (note `FOLLOWCXH` is at `$7EF3D0`) |
| `$7EF3D1`–`$7EF3D2` | `FOLLOWERINOUT`, `FOLLOWERCLAYER` | Copies of `INDOORS` and `LAYER` |
| `$7EF3D3` | `FOLLOWERING` | `00` following, `$80` not following |
| `$7EF3D4`–`$7EF3D8` | `UNUSED_7EF3D4`–`UNUSED_7EF3D8` | 5 unused bytes |
| `$7EF3D9`–`$7EF3E0` | `NAME1L`/`H`–`NAME4L`/`H` | Player name (4 chars, 2B each; `NAME4H` sits at `$7EF3E0`) |

---

## `SRAMOFF` and `SaveGameFile`
- `SRAMOFF` (`$701FFE`) stores a 1-based word index into `SaveFileOffsets` (`bank_00.asm`, `$00848A`):
  - `SaveFileOffsets` (`$00848A`) is `dw $700000`, immediately followed by `SaveFileCopyOffsets` (`$00848C`) `dw $700000, $700500, $700A00, $700F00` (low 16 bits used as slot offsets).
  - Thus `SRAMOFF = $0000` means no file selected (cleared at boot in `InitializeMemoryAndSRAM`, `$0087EB`); `$0002` / `$0004` / `$0006` select Files 1 / 2 / 3.
- `SaveGameFile` (`bank_00.asm`, `$00894A`):
  1. Sets `DB = $70`, loads `SRAMOFF`, and looks up the slot base via `SaveFileOffsets,X`.
  2. Copies all `$0500` bytes from `$7EF000`–`$7EF4FF` to **both** `$700000,Y` (main) and `$700F00,Y` (mirror).
  3. Sums `$027F` words (`$04FE` bytes, `$7EF000`–`$7EF4FD`), stores the sum in `$00`–`$01` (clobbering `SCRAP00`–`SCRAP01`), computes `#$5A5A - sum` (`$0089AB`), and writes it to `SAVECKSML` (`$7EF4FE`), `$7004FE,X` (main), and `$7013FE,X` (mirror).
- `CopySaveToWRAM` (`bank_0C.asm`, `$0CCEB2`) copies the chosen main slot into `$7EF000`–`$7EF4FF`.

---

## Two Distinct Integrity Fields
Do not confuse `SCHKSML` with `SAVECKSML`:

1. **`SCHKSML` / `SCHKSMH` (`$7EF3E1`–`$7EF3E2`, slot `+$03E1`) — magic signature, NOT a computed checksum**
   - `symbols_sram.asm` line 937 comments it as *"Save file checksum; expected to be $55AA"*, but it is a fixed `$55AA` validity/presence signature.
   - **Boot check**: `InitializeMemoryAndSRAM` (`bank_00.asm`, `$0087C0`) checks `$7003E1` (`$0087F3`), `$7008E1` (`$008803`), and `$700DE1` (`$008813`) against `#$55AA` (main copies only, not mirrors). If unequal, it writes `#$0000` to that word.
   - **File-select presence check**: `FileSelect_SetUpNamesStripes` (`bank_0C.asm`, `$0CCDD0`) compares `$7003E1,X` to `#$55AA` at `$0CCDFE` to decide whether a slot has an active file/name.

2. **`SAVECKSML` / `SAVECKSMH` (`$7EF4FE`–`$7EF4FF`, slot `+$04FE`) — additive 16-bit checksum complement**
   - **Written by `SaveGameFile`** (`bank_00.asm`, `$008998`–`$0089BA`): sums `$027F` words (`$04FE` bytes, `+$000`–`+$4FD`) with `CLC; ADC` (16-bit wrap) and writes `#$5A5A - sum` to `$7EF4FE`, main `+$04FE`, and mirror `+$13FE`.
   - **Written on new file**: `InitializeSaveFile` (`bank_0C.asm`, `$0CDB3E`) writes `#$55AA` to `$7003E1,X` (`$0CDB58`), opens the two default bomb walls (`$70020C,X`, `$70020E,X`), sets `GAMESPLAYED` (`$700401,X`) to `#$FFFF`, copies default items to `$700340,X`, sums `$027F` words, and writes `#$5A5A - sum` to `$7004FE,X` (`$0CDBD1`) — main slot only (no mirror write).
   - **Verified at file select**: `FileSelect_InitializeGFX` (`bank_0C.asm`, `$0CCC89`) loops at `.next_file_check` (`$0CCCD0`) over `X = 0, 2, 4` using `SaveFileCopyOffsets`:
     - Sums `$0280` words (`$0500` bytes, including `SAVECKSML`) of the **main** slot and checks `CMP.w #$5A5A` (`$0CCCEA`).
     - If main fails, sums `$0280` words of the **mirror** (`+$0F00`) and checks `CMP.w #$5A5A` (`$0CCD02`). If the mirror passes, `.copy_from_backup` (`$0CCD0A`) restores all `$0500` bytes over main.
     - If **both** fail, `.delete_file` (`$0CCD5B`) zeros all `$0500` bytes of both main and mirror.

---

## Free SRAM & Unused Save-Slot Bytes
- **`FREESRAM` (`$701E00`–`$701FFD`, `$01FE` bytes)**: outside all save slots and outside the `$0500`-byte checksum. **Do not use as general-purpose scratchpad**—it persists across resets and game sessions (`symbols_sram.asm` lines 10–11, source comment).
- **Marked `UNUSED` bytes inside `$7EF000`–`$7EF4FF`** (`symbols_sram.asm`):
  - `UNUSED_7EF358` (`$7EF358`, 1 byte) — *"Appears to be for nothing"*.
  - `UNUSED_7EF378` (`$7EF378`, 1 byte) — *"Unused"*.
  - `UNUSED_7EF38A` (`$7EF38A`–`$7EF3C4`, `$3B` bytes) — *"Unused block of SRAM"*.
  - `UNUSED_7EF3D4`–`UNUSED_7EF3D8` (`$7EF3D4`–`$7EF3D8`, 5 bytes) — *"Unused"*.
  - `UNUSED_7EF403` (`$7EF403`–`$7EF4FD`, `$FB` bytes) — *"Big unused block"*.
- Any byte inside `$7EF000`–`$7EF4FD` **is included in the `SAVECKSML` checksum and persists per save file** once `SaveGameFile` runs. Direct edits to SRAM (e.g. in hacks or hex editors) must update `SAVECKSML` (and the `+$0F00` mirror) or file select will revert/delete the slot.
