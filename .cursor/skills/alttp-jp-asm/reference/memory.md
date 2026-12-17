# WRAM & Memory Map (`memory.md`)

## Load when
- Looking up WRAM addresses, direct-page registers, scratch space, buffers, or free RAM in banks `$7E` and `$7F`.
- Checking `SCRAP00`–`SCRAP0F` volatility, polyhedral IRQ direct-page hazards, or `symbols_wram.asm` naming rules.
- Locating ID-list sections in `values.asm` or memory/data tables in `resources/`.

## Skip when
- Working purely with SRAM save persistence (see `sram.md` instead).
- Working with CPU/PPU hardware registers, NMI timing, or APU-side RAM (check `symbols_apu.asm`; optionally also read `cpu.md` or `palettes-oam.md` if needed).

---

## Reading `symbols_wram.asm`
- **Do not read `symbols_wram.asm` whole** (~7,262 lines). Grep by symbol name, address (e.g. `\$7E0D`), or comment tag (`FREE RAM`, `BIG FREE RAM`, `MASSIVE FREE RAM`).
- **Naming conventions** (`symbols_wram.asm` lines 1–24, source comments):
  - `L` suffix: low byte (optional).
  - `H` suffix: high byte.
  - `U` suffix: unused high byte.
  - Bitfields: each property gets a unique letter; repeated letters form a multi-bit field; `.` marks unused bits.
  - Unused addresses: named `UNUSED_AAAAAA`, grouped with `; FREE RAM: <size>`, `; BIG FREE RAM: <size>`, or `; MASSIVE FREE RAM: <size>`.
- **Addressing** (`symbols_wram.asm` lines 30–34, 740–744, 5396–5399):
  - Direct page (`D`) is always in bank `$00`. Normally `D = $0000` (mirroring `$7E0000`–`$7E00FF`); polyhedral IRQ code sets `D = $1F00` (mirroring `$7E1F00`–`$7E1FFF`).
  - Pages `$00`–`$1F` (`$7E0000`–`$7E1FFF`) are mirrored into every program bank ALTTP uses and can be accessed with 16-bit absolute addressing whenever `DB` is not `$70` or `$7F`.
  - `$7E2000`–`$7EFFFF` and all of bank `$7F` are unmirrored: use 24-bit long addressing or set `DB`.
- Also see `symbols_sram.asm` (save mirror) and `symbols_apu.asm` (APU RAM).

---

## High-Level WRAM Map

### Direct Page: `$7E0000`–`$7E00FF` (mirrored at `$00:0000`)
| Range / Address | Symbol(s) | Purpose (`symbols_wram.asm`) |
|---|---|---|
| `$7E0000`–`$7E000F` | `SCRAP00`–`SCRAP0F` | Extremely volatile scratchpad (`$10` bytes). See volatility warning below. |
| `$7E000A` | `SCRAP0A` | Tile-act 4-bit direction bitfield `abcd` relative to Link (`a`=NW, `b`=NE, `c`=SW, `d`=SE). |
| `$7E0010`–`$7E0011` | `MODE`, `SUBMODE` | Game mode and submode (comment cites `$00:80B5`). |
| `$7E0012` | `LAG` | Cleared (`STZ`) before main loop waits for NMI; `0` allows bulk NMI updates, nonzero skips them. NMI sets nonzero to exit wait loop. |
| `$7E0013` | `INIDISPQ` | `INIDISP` queue applied during NMI. |
| `$7E0014`–`$7E0018` | `DOSTRIPES`, `DOCGRAM`, `DOHUD`, `DOTMAP`, `DOARBDMA` | Nonzero triggers corresponding NMI graphics update. |
| `$7E0019` | `UPINCVH` | Incremental upload VRAM high byte. |
| `$7E001A` | `FRAME` | Incremented every non-lag main-loop frame. |
| `$7E001B` | `INDOORS` | `$00` = outdoors, `$01` = indoors. |
| `$7E001C`–`$7E001F` | `TMQ`, `TSQ`, `TMWQ`, `TSWQ` | PPU screen/window designation queues written during NMI. |
| `$7E0020`–`$7E0025` | `POSY`/`POSYH`, `POSX`/`POSXH`, `POSZ`/`POSZH` | Link Y, X, and Z coordinates (16-bit). |
| `$7E0090`–`$7E0093` | `OAMLP`/`OAMLPH`, `OAMHP`/`OAMHPH` | OAM low/high table pointers. |
| `$7E009B` | `HDMAENQ` | `HDMAEN` queue. |
| `$7E00EA`–`$7E00EF` | `BG3VOFSQL`/`H`, `COLTYPE`/`H`, `LAYER`, `TRANTOG` | BG3 vertical scroll, tilemap calc mask (`$01F8` UW / `$FFF8` OW), Link layer (`0`–`3`), UW transition toggles. |
| `$7E00F0`–`$7E00FB` | `JOY1AALL`–`JOY2BOLD` | Joypad mirrors (`ALL`, `NEW`, `OLD`; `A`=`BYsSudlr`, `B`=`AXLR....`). Joypad 2 code is unreachable. |
| `$7E00FF` | `NMIVTIME` | Vertical scanline trigger for IRQ. |

### Stack & Page `$01`: `$7E0100`–`$7E01FF`
| Range / Address | Symbol(s) | Purpose (`symbols_wram.asm`) |
|---|---|---|
| `$7E0100`–`$7E0109` | `POSECHR`–`ITEMCHR` | Link/sword/shield/item animation tile values (`UNUSED_7E0106` between). |
| `$7E010C`–`$7E0111` | `MODECACHE`, `SUBCACHE`, `ENTRANCE`/`H`, `ROOMX3`/`H` | Cached mode/submode, underworld entrance ID, `room ID * 3`. |
| `$7E0116`–`$7E0125` | `ARBTMAP`–`BG1VOFSQH` | VRAM upload indices, `UPINCBL`/`H`, BG1 shake, BG1/BG2 scroll queues. |
| `$7E0128`, `$7E012A` | `IRQSET`, `IRQTHREAD` | IRQ enable flag (`$00` no BG3 scroll, `$01`–`$7F` enable, `$80`–`$FF` disable); polyhedral/credits thread flag. |
| `$7E012C`–`$7E0133` | `SONG`, `SFX1`–`SFX3`, `LASTSONG`, `LASTSFX1`, `SONGQ`, `LASTAPU0` | APU I/O queues handled during NMI (comment points to `resources/sfx.txt`, `resources/music.txt`). |
| `$7E0134`–`$7E0135` | `ANIMVRAML`, `ANIMVRAMH` | Target VRAM address for animated tiles. |
| `$7E0136` | `SONGBANK` | Last loaded APU song bank (`$00` overworld, `$01` underworld). |
| `$7E0137`–`$7E01FF` | `RESETRET` (`$7E01FE`), `STACK` (`$7E01FF`) | Reserved for hardware stack (source comment). `RESETRET` holds return address across reset clear. |

### Low WRAM Mirror: `$7E0200`–`$7E1FFF`
| Range / Address | Symbol(s) | Purpose (`symbols_wram.asm`) |
|---|---|---|
| `$7E0200`–`$7E0223` | `INTSUB`/`H`, `YSEL`, `HUDLOC`/`H`, … | Interface submodule/state, selected Y-item, HUD/menu variables. |
| `$7E0280`–`$7E02B1`, `$7E0380`–`$7E03EE`, `$7E0BF0`–`$7E0C99` | `ANC0*`–`ANC9*` | Ancilla property arrays (10 slots, `0`–`9`; some arrays use front 5 slots only). See `resources/memory_usage_ancilla.txt`. |
| `$7E0800`–`$7E0A1F` | `OAMQL`, `OAMQH` | Main OAM staging buffer (low table `$0800`, high table `$0A00`). Optionally also read `palettes-oam.md`. |
| `$7E0A20`–`$7E0A9F` | `OAMQSX` | Auxiliary 2-bit OAM data, ORA'd in every frame. |
| `$7E0AA0`–`$7E0AA4` | `MAINGFX`, `BGSET1`–`2`, `SPRSET1`–`2` | Active GFX sheet indices. |
| `$7E0B58`–`$7E0F9F` | `SPR0*`–`SPRF*` | Sprite property arrays (16 slots, `0`–`F`, starting at `SPR0STUN` `$7E0B58` through `SPRFSUBZ` `$7E0F9F`). See `resources/sprites.txt`. |
| `$7E1000`–`$7E10FF` | `GFXSTRIPES` | Stripe buffer for arbitrary VRAM transfers. |
| `$7E1100`+ | `ROOMSTRIPES` | Room/door stripe buffer. |
| `$7E1E00`–`$7E1E6F` | `SCENESTEP`, `SCENETIME`, `SCENESTOP`, … | Polyhedral cutscene variables (cleared as a block; see hazard note below). |
| `$7E1F00`–`$7E1FFF` | `POLYWAIT` (`$7E1F00`), `POLYSTACKL`/`H` (`$7E1F0A`–`$0B`), `POLYSTACKBOT`–`POLYSTACKTOP` (`$7E1F0D`–`$3E`), … | IRQ direct page for polyhedral thread (`D = $1F00`). `POLYSTACKL` initializes to `$1F31`; `$1F32`–`$1F3E` hold RTI-pulled registers. |

### Upper Bank `$7E` (Unmirrored): `$7E2000`–`$7EFFFF`
| Range / Address | Symbol(s) | Purpose (`symbols_wram.asm`) |
|---|---|---|
| `$7E2000`–`$7E5FFF` | `TMAPA` (`$7E2000`), `TMAPB` (`$7E4000`) | UW: Layer 1 (BG2) and Layer 2 (BG1) BG tilemaps. OW: single combined map16 array. |
| `$7E6000`–`$7E8FFF` | `DECOMP` | Decompression scratch space. (Not `DMGTABLE`—see bank `$7F` below.) |
| `$7E9000`–`$7EBDFF` | `GFX_SWORD` (`$7E9000`) … `GFX_STARS` (`$7EBDC0`) | Fully decompressed 4bpp cache for common graphics (sword, shield, rod, items, follower, etc.). |
| `$7EC000`+ | `WARPTO`, `STAIR0TO`, … | Pit/warp/stair targets, special overworld caches, overworld map caches. |
| `$7EC300`–`$7EC4FF` | `PALB_HUD0`–`PALB_SPR7B` | Secondary palette buffer ("Palette buffer 2"). |
| `$7EC500`–`$7EC6FF` | `PAL_HUD0`–`PAL_SPR7B` | Main palette buffer written to CGRAM. Optionally also read `palettes-oam.md`. |
| `$7EC700`–`$7EC849` | `HUD` | BG3 HUD tilemap buffer (`$014A` = 330 bytes; 5 full 32-tile rows + 5 trailing words). `RebuildHUD` (`bank_0D.asm`, `$0DFA90`) copies `HUDTemplate` (`$0DFE97`) via `MVN #$0149`, runs `UpdateHUDBuffer` (`$0DFBB1`, also called via `UpdateHUD` `$0DDFA9` / `RebuildHUD_update` `$0DFAA5`), and increments `DOHUD` (`$16`). `DoNMIUpdates` (`bank_00.asm`, `$008B67`–`$008B84`) DMAs `$014A` bytes to VRAM word address `$0219` (initialized to `$6040` / VRAM `$C080` in `bank_0C.asm`, `$0CCF1E`). |
| `$7EC880`–`$7EC8FF` | `WALLDRAW` | Tilemap buffer for moving wall animation. |
| `$7EE800`–`$7EEFFF` | `POLYDRAW` | Polyhedral bitmap draw buffer (`$0800` bytes). Cleared by `Polyhedral_EmptyBitMapBuffer` (`bank_09.asm`, `$09FD04`, `MVN #$07FD`) and drawn into by the polyhedral renderer (`Polyhedral_DrawFace` `$09FD1E`+); DMA'd to VRAM word `$5800` (VRAM `$B000`) by `UpdateIRQGFX` (`bank_00.asm`, `$009347`, called from `SwitchThread` `$00822D`) when `$1F0C` is nonzero. |
| `$7EF000`–`$7EF4FF` | `WRAMSAVE` | Live SRAM mirror for active save file. See `sram.md` / `symbols_sram.asm`. |
| `$7EF580`+ | `POTLIFT`, `M16CHOFF` (`$7EF800`), `PUSHBLOCKS` (`$7EF940`), `M16CHOBJ` (`$7EFA00`), `TORCHES` (`$7EFB40`) | Lifted pot secrets, OW map16 change caches, UW push blocks and torches. |
| `$7EFCC0`, `$7EFD40` | `SHEETLISTA`, `SHEETLISTB` | Cached GFX sheet lists. |
| `$7EFE00`–`$7EFFFF` | `TILEATTR` | Tile interaction property table. |

### Bank `$7F` (Unmirrored): `$7F0000`–`$7FFFFF`
| Range / Address | Symbol(s) | Purpose (`symbols_wram.asm`) |
|---|---|---|
| `$7F0000`–`$7F11FF` | `DECOMPA` | Decompression buffer. |
| `$7F1200`–`$7F1FFF` | `MSGBFR` | Parsed message data buffer. |
| `$7F2000`–`$7F3FFF` | `COLMAPA` (`$7F2000`), `COLMAPB` (`$7F3000`) | UW: Layer 1/2 tile collision types (1 byte/tile; see `TILETYPE` in `values.asm`). OW: decompiled map16 buffer before stripe upload. |
| `$7F4000`–`$7F4FFF` | `DECOMPB` | Decompression buffer. |
| `$7F5800`–`$7F5AFF` | `ANC_7F5800`…, `BOMBOS_7F5924`… | `$7F5800`–`$7F58FF`: shared scratch for medallions, sword beams, GT crystals, and rupee pond rupees (`bank_08.asm`, `bank_09.asm`, `bank_1C.asm`). `$7F5924`–`$7F5A57`: Bombos spell state (`bank_08.asm`) — see breakdown below. |
| `$7F5B00`–`$7F5F01` | `CHRDATAOFF` | Offsets locating each character. |
| `$7F6000`–`$7F6FFF` | `DMGTABLE` | Enemy damage class-to-subclass table (16 bytes/enemy). Note: `resources/damagetable.asm` header erroneously writes `site $7E6000`, while its actual listing address is `$7F6000`. |
| `$7F7000`–`$7F71BF` | `IRISBUFFER` | Buffer for writing to IRIS HDMA. |
| `$7F71C0`–`$7F74D7` | `MSG0000`–`MSG018B` | Procedurally built text pointers into bank `$1C`. |
| `$7FDD80`–`$7FDF7F` | `PALSAVE`, `AUXPALSAVE` (`$7FDE00`) | Contiguous `$0200`-byte palette save scratch (`$80` + `$80` + `$80` + `$80`). Used by 3 save/restore pairs: dungeon map (`bank_18.asm` `$18BC0C` ↔ `bank_0A.asm` `$0AEF29`, live `$7EC500`–`$7EC6FF`), game over (`bank_09.asm` `$09F2A4` ↔ `$09F6B6`, backup `$7EC300`–`$7EC3FF` only), and white/tower flash (`bank_07.asm` `$07F894` ↔ `$07F91C`, backup `$7EC300`–`$7EC4FF`). Optionally also read `palettes-oam.md`. |
| `$7FDF80`–`$7FEF7F` | `UWDEATH` | UW: sprite death flags (`2 * room ID`). OW: sprite `ID + 1` per slot (`$00` = none). |
| `$7FEF80`–`$7FF17F` | `OWBENCH` | Overworld sprites waiting to spawn in. |
| `$7FF800`+ | `GRN00_ID`… | Garnish property arrays (and sprite-lifting/swamola/digging-game state past `$7FFA00`). `GRN00_9FE` (`$7FF9FE`+, 1 byte/slot) stores per-garnish sprite/tile selector data: written by `ThrowableScenery_ScatterIntoSmallerDebris` (`bank_06.asm` `$06ACF1`, saves `$05`), `BlindLaser_SpawnTrailGarnish` (`bank_1D.asm` `$1DA0DE`, saves sprite `$0DC0,Y`), and `LaserBeam_BuildUpGarnish` (`bank_1E.asm` `$1EA4D5`, saves sprite `$0DC0,Y`); read by `Garnish0F_BlindLaserTrail` (`bank_09.asm` `$09B59E`), `Garnish04_LaserTrail` (`bank_09.asm` `$09B5C8`), and `Garnish16_ThrownItemDebris` (`bank_09.asm` `$09F0CE`, copied into `$05`/`$0FB5`). |

**`BOMBOS_7F5924`+ breakdown (`bank_08.asm`):**
- `$7F5924`–`$7F5925` (`BOMBOS_7F5924`/`25`) & `$7F592C`–`$7F592D` (`BOMBOS_7F592C`/`2D`): 16-bit Y and X radial-projection origins (`POSY`/`POSX + .offset_y`/`_x[0]`; `AncillaAdd_BombosSpell` `$08B07E`/`$08B088`, read at `$08B0AF`/`$08B0C0` and `BombosSpell_ControlFireColumns` `$08B1D8`/`$08B1E9`). Because `$08B072` initializes `X = 0` and loops `DEX; DEX; BPL`, the loop runs once and leaves `UNUSED_7F5926` (`$06`) and `UNUSED_7F592E` (`$06`) unused.
- `$7F5934` (`BOMBOS_7F5934`): spell phase (`0` = spawn/control fire columns, `1` = finish columns, `2` = blasting; `Ancilla19_BombosSpell` `$08B0F2`/`$08B10A`, updated at `$08B250`/`$08B29C`).
- `$7F5935` (`BOMBOS_7F5935`, 16 bytes, 8 init to `0` at `$08B009`) & `$7F5945` (`BOMBOS_7F5945`, 16 bytes, 8 init to `3` at `$08AFBF`): per-blast animation step (`$08` = inactive) and frame timer (`BombosSpell_ControlBlasting` `$08B43A`–`$08B493`).
- `$7F5955` (`BOMBOS_7F5955`) & `$7F59D5` (`BOMBOS_7F59D5`): per-blast 16-bit world Y and X coordinates (`$08B4B8`/`$08B4C1`, read by `AncillaDraw_BombosBlast` `$08B60E`–`$08B620`).
- `$7F5A55`–`$7F5A57`: blasting phase timer (init `#$80` at `$08B033`, decremented at `$08B52F`), stop-spawning flag (init `#$00`, set `#$01` when timer hits `0` at `$08B53C`), and fire-column radial distance (incremented by `#$03` up to `#$CF` at `$08B1A4`–`$08B1B1`).
- Remaining gaps inside `$7F5900`–`$7F5AFF` are marked unused (`UNUSED_7F5900` `$24`, `UNUSED_7F5926` `$06`, `UNUSED_7F592E` `$06`, `UNUSED_7F5975` `$60`, `UNUSED_7F59F5` `$60`, `UNUSED_7F5A58` `$A8`).

---

## `SCRAP00`–`SCRAP0F` Volatility Warning
- Treat `$7E0000`–`$7E000F` (`SCRAP00`–`SCRAP0F`) as clobbered across almost any subroutine call, NMI, or tile-act routine (`symbols_wram.asm` line 38, 54).
- Verified clobber sites:
  - `NMI` (`bank_00.asm`, `$0080C9`) pushes `D` (`PHD`) and immediately sets `D = $0000` (`TCD` at `$0080D4`), then calls `ReadJoypad` (`$008141` -> `$0083D1`, writes `$00`–`$01`) and stripe routines (`HandleStripes14` at `$0092A1`, reads `[$00]` and writes `$03`–`$07`, etc.).
  - **Polyhedral `D = $1F00` does not protect `$7E0000`–`$7E000F` from NMI**, because `NMI` resets `D` to `$0000` on entry.
  - Even `SaveGameFile` (`bank_00.asm`, `$0089A8`) stores its checksum sum to `$00`–`$01`.

---

## Named Free RAM Holes
All entries tagged `MASSIVE FREE RAM`, `BIG FREE RAM`, or notable `FREE RAM` in `symbols_wram.asm`:

| Address | Symbol | Size | Tag / Notes (`symbols_wram.asm`) |
|---|---|---|---|
| `$7E0224` | `UNUSED_7E0224` | `$5C` | `BIG FREE RAM` (line 979) |
| `$7E04CB` | `UNUSED_7E04CB` | `$25` | `FREE RAM` (line 2453) |
| `$7E0648` | `UNUSED_7E0648` | `$28` | `FREE RAM` (line 2686) |
| `$7E0718` | `MAP16OVERFLOW` | `$E8` | `BIG FREE RAM` (line 2922); no `.asm` code directly reads or writes `$0718`–`$07FF`. Per source comment, may be read on erroneous OW scroll map16 reads (written offscreen only) and is safe as free RAM. |
| `$7E1A78` | `UNUSED_7E1A78` | `$38` | `BIG FREE RAM` (line 4931) |
| `$7E1E70` | `UNUSED_7E1E70` | `$90` | `BIG FREE RAM` (line 5211); comment notes: "actually 100% safe" (unlike `$7E1E00`–`$7E1E6F`). |
| `$7EBE00` | `UNUSED_7EBE00` | `$0200` | `BIG FREE RAM` (line 5446) |
| `$7EC025` | `UNUSED_7EC025` | `$DB` | `BIG FREE RAM` (line 5504) |
| `$7EC1AB` | `UNUSED_7EC1AB` | `$55` | `FREE RAM` (line 5707) |
| `$7EC22A` | `UNUSED_7EC22A` | `$CE` | `BIG FREE RAM` (line 5776) |
| `$7EC84A` | `UNUSED_7EC84A` | `$36` | `FREE RAM` (line 5890) |
| `$7EC900` | `UNUSED_7EC900` | `$1F00` | `BIG FREE RAM` (line 5896) |
| `$7EF500` | `UNUSED_7EF500` | `$80` | `FREE RAM` (line 5912) |
| `$7EFDC0` | `UNUSED_7EFDC0` | `$40` | `FREE RAM` (line 5938) |
| `$7F5000` | `UNUSED_7F5000` | `$0800` | `BIG FREE RAM` (line 5977) |
| `$7F5975` | `UNUSED_7F5975` | `$60` | `BIG FREE RAM` (line 6070) |
| `$7F59F5` | `UNUSED_7F59F5` | `$60` | `BIG FREE RAM` (line 6076) |
| `$7F5A58` | `UNUSED_7F5A58` | `$A8` | `BIG FREE RAM` (line 6084) |
| `$7F5F02` | `UNUSED_7F5F02` | `$FE` | `BIG FREE RAM` (line 6094) |
| `$7F74D8` | `UNUSED_7F74D8` | `$68A8` | `MASSIVE FREE RAM` (line 6512) |
| `$7FF180` | `UNUSED_7FF180` | `$680` | `BIG FREE RAM` (line 6534) |
| `$7FF9D2` | `UNUSED_7FF9D2` | `$2C` | `FREE RAM` (line 7039) |
| `$7FFAEC` | `UNUSED_7FFAEC` | `$30` | `FREE RAM` (line 7187) |

**Hazards for `FREE RAM` near polyhedral code:**
- **IRQ direct page `$7E1F00`–`$7E1FFF`** (`symbols_wram.asm` line 5224, source comment): *"Be wary of FREE RAM listed here, as it will be zeroed whenever the polyhedral thread initializes."* (Do not store persistent state in the small free holes at lines 5324–5388.)
- **Polyhedral cutscene block `$7E1E00`–`$7E1E6F`** (`symbols_wram.asm` line 5141, source comment): *"Be wary of FREE RAM listed here, as it will be cleared with other values here."* Use `UNUSED_7E1E70` (`$90` bytes) right after it instead.
- For smaller 1–16 byte holes (including direct-page holes like `UNUSED_FE` at `$7E00FE`), grep `; FREE RAM:` in `symbols_wram.asm`.

---

## `values.asm` Section Index
Grep `values.asm` (~1,423 lines) by prefix instead of copying ID lists:

| Line | Section Banner / Prefix | Contents |
|---|---|---|
| 2 | `FOLLOWER XX` | Followers (`00`–`0E`) |
| 21 | `DUNGEON XX` | Dungeon IDs (`00`–`1A`, `FF` = Cave) |
| 40 | `OW XX` | Overworld screens and overlays |
| 187 | `SPRITE XX` | Sprites (`00`–`FF`) |
| 447 | `OVERLORD XX` | Overlords (`01`–`1A`) |
| 477 | `ANCILLA XX` | Ancillae (`01`–…) |
| 548 | `GARNISH XX` | Garnishes (`01`–…) |
| 574 | `ITEMGET` | Item receipts (`00`–…) |
| 654 | Generalized tile interaction types | High-level tile interaction IDs |
| 663 | `TILETYPE XX` | Tile types (`00`–…) |
| 923 | `OBJ XXX` | Room objects (`000`–…) |
| 1367 | `DOORTYPE XX` | Doors (`00`–`56`+) |

---

## `resources/` Memory & Data Pointers
- `resources/sprites.txt` — Common and per-sprite WRAM variable usage (`$0B58,X` etc.).
- `resources/memory_usage_ancilla.txt` — Common and per-ancilla WRAM variable usage (`$0280,X`, `$0C86,X`, etc.).
- `resources/damagetable.asm` — Decompressed/reformatted enemy damage table (`DMGTABLE` at `$7F6000`; note `site $7E6000` typo on line 5).
- `resources/unused.txt` — Unused room objects and related unused data lists.
