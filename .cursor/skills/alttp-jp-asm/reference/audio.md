# Audio

## Load when
- Queueing music or SFX from SNES CPU code (`SONG`, `SFX1`–`SFX3`, `SONGQ`, `LASTSONG`, `LASTSFX1`, `LASTAPU0`, `SONGBANK`).
- Uploading or switching SPC700 song banks (`LoadIntroSongBank`, `LoadOverworldSongs`, `LoadUnderworldSongs`, `LoadCreditsSongs`, `LoadSongBank`, `PrepareAPUTransfer`).
- Inspecting or editing BRR samples, instrument tables, SFX data, song banks, or SPC700 engine code (`bank_19.asm`, `spc.asm`, `bank_1A.asm`, `bank_1B.asm`).
- Looking up ARAM layout, free ARAM, or APU variables in `symbols_apu.asm`.

## Skip when
- Working purely on 65816 gameplay, physics, PPU/graphics, or dialogue rendering (also read `modules.md`, `graphics.md`, or `interface-text.md` if needed).
- Searching for non-audio sprites or overworld liftable logic outside their ROM boundary notes in banks `$1A`–`$1B`.

---

## CPU-to-APU Queue Contract

The SNES CPU communicates with the SPC700 during NMI via WRAM queues defined in `symbols_wram.asm` (lines 842–868). **Do not write `APUIO0`–`APUIO3` directly during normal gameplay** without accounting for the NMI queue; direct writes are normally only performed at reset (`bank_00.asm`, `$00800A`–`$008013`), in NMI (`$0080DC`–`$00812D`), and inside `LoadSongBank` (`$008888`–`$008900`).

### WRAM symbols (`symbols_wram.asm`)

| Symbol | Address | Purpose (per source comments & NMI code) |
|---|---|---|
| `SONG` | `$7E012C` | Queued song or command byte for `APUIO0`. |
| `SFX1` | `$7E012D` | Queued SFX set 1 byte for `APUIO1`. |
| `SFX2` | `$7E012E` | Queued SFX set 2 byte for `APUIO2`. |
| `SFX3` | `$7E012F` | Queued SFX set 3 byte for `APUIO3`. |
| `LASTSONG` | `$7E0130` | Last nonzero proper song given to SPC (`< #$F2`). |
| `LASTSFX1` | `$7E0131` | Last nonzero `SFX1` given to SPC. |
| `SONGQ` | `$7E0132` | Used to queue up writes to `SONG`. |
| `LASTAPU0` | `$7E0133` | Last anything (song or command) written to `SONG`/`APUIO0`. |
| `SONGBANK` | `$7E0136` | Flags which song bank was last loaded to APU: `0x00` = overworld, `0x01` = underworld (source comment). |

*(Related backup mirrors in `symbols_wram.asm`: `GOC_SONG = $7EC227`, `GOC_SFX1 = $7EC228`.)*

### NMI transfer sequence (`bank_00.asm`, `$0080DC`–`$00812D`)
Immediately after reading `RDNMI` (`$0080D9`):
1. **`SONG` (`$012C` → `APUIO0`)**:
   - If `$012C == 0`: reads `APUIO0`; if it equals `LASTAPU0` (`$0133`), clears `APUIO0` to `0` (acknowledging the SPC echo).
   - If `$012C != 0`: if it equals `LASTAPU0`, skips writing (leaves `$012C` intact until `LASTAPU0` differs—source comment: "Looks like you can queue a song twice in a way"). Otherwise writes `A` to `APUIO0` and `LASTAPU0`; if `< #$F2` (`SONG F2 - half volume`), also stores to `LASTSONG` (`$0130`); then clears `$012C`.
2. **`SFX1` (`$012D` → `APUIO1`)**:
   - If `$012D == 0`: reads `APUIO1`; if it equals `LASTSFX1` (`$0131`), clears `APUIO1` to `0`.
   - If `$012D != 0`: writes `A` to `LASTSFX1` and `APUIO1`, then clears `$012D`.
3. **`SFX2` / `SFX3` (`$012E`/`$012F` → `APUIO2`/`APUIO3`)**:
   - Written unconditionally every NMI, then both `$012E` and `$012F` are cleared to `0` (no echo-latch handshake).

---

## Song-Bank Loaders (`bank_00.asm`)

All transfers use the standard SPC700 IPL/bootloader packet stream: repeated `[size: u16, aram_addr: u16, payload[size]]` blocks terminated by `dw $0000, <entry_addr>` (which jumps to `SPC_ENGINE` = `$0800`).

| Label | Address | Calling conv. | Source pointer / behavior |
|---|---|---|---|
| `LoadSongBank` | `$008888` | `JSR`/`RTS` | Preserves `P`, waits for `APUIO0` == `$BBAA`, sends `$CC`, streams blocks from `[$00]` with LoROM bank wrap (`CPY #$8000` → `LDY #$0000`, `INC $02`), clears `APUIO0`–`APUIO3` on completion. |
| `LoadIntroSongBank` | `$008901` | `JSR`/`RTS` | Loads `$00`–`$02` with `SamplePointers` (`$198000`), runs `SEI`, `JSR LoadSongBank`, `CLI`. Streams all always-loaded data **plus** the Overworld bank (contiguous until the `$1AD333` terminator). |
| `LoadOverworldSongs` | `$008913` | `JSL`/`RTL` | Sets `$00`–`$01` to `SongBank_Overworld_Main` (`$1A9EF5`), loads bank byte, falls into `PrepareAPUTransfer`. |
| `PrepareAPUTransfer` | `$00891D` | `JSL`/`RTL` | Stores `A` to `$02`, runs `SEI`, `JSR LoadSongBank`, `CLI`, `RTL`. |
| `LoadUnderworldSongs` | `$008925` | `JSL`/`RTL` | Sets pointer to `SongBank_Underworld_Main` (`$1B8000`), branches to `PrepareAPUTransfer`. |
| `LoadCreditsSongs` | `$008931` | `JSL`/`RTL` | Sets pointer to `SongBank_Credits_Main` (`$1AD380`), branches to `PrepareAPUTransfer`. |

---

## `bank_19.asm` & `spc.asm`

`bank_19.asm` (`org $198000`) defines the ARAM destination constants used across the audio banks:
- `SPC_ENGINE = $0800`
- `SFX_DATA = $17C0`
- `CREDITS_AUX_POINTER = $2900`
- `SONG_POINTERS_AUX = $2B00`
- `SAMPLE_POINTERS = $3C00`
- `INSTRUMENT_DATA = $3D00`
- `INSTRUMENT_DATA_SFX = $3E00`
- `SAMPLE_DATA = $4000`
- `SONG_POINTERS = $D000`

### Transfer blocks in `bank_19.asm`

| Label | Header ROM | Size | ARAM `site` | Contents |
|---|---:|---:|---:|---|
| `SamplePointers` | `$198000` | `$0070` | `$3C00` | Start/loop ARAM pointers for samples `0x00`–`0x1B` (`0x19`–`0x1B` are `$FFFF, $FFFF` null). |
| `SampleData` | `$198074` | `$7AA0` | `$4000` | 23 `incbin "bin/brr/*.brr"` sample blobs (`$198078`–`$19FB17`). |
| `InstrumentData` | `$19FB18` | `$00AE` | `$3D00` | 25 instruments (`0x00`–`0x18`, 6 bytes each: `SRCN, ADSR1, ADSR2, GAIN, MULT` big-endian) plus `NoteStacc` (`$19FBB2:3D96`) and `NoteAttack` (`$19FBBA:3D9E`). |
| `SPCEngine` | `$19FBCA` | `$0F9E` | `$0800` | `incsrc "spc.asm"`. Payload starts at `$19FBCE` and **crosses the LoROM bank boundary** into bank `$1A` (ends at `$1A8B6B`). |

### `spc.asm`
- **Not its own ROM bank**: `spc.asm` is included inside `bank_19.asm` via `incsrc "spc.asm"`.
- **Assembler mode**: begins with `lang SPC700` and `site SPC_ENGINE`; closes with `site *` and `lang wdc65816`.
- **Address tags**: lines carry `|AAAAAA:SSSS|` (both LoROM address `AAAAAA` and ARAM address `SSSS`).
- **`Engine_Start`** (`$19FBCE:0800`): executes `clrp`, initializes `SP = #$CF` (`APUSTACK`), zeroes direct page `$00`–`$DF` and pages `$0200`–`$03FF`, configures echo and master volume (`MVOLL`/`MVOLR = #$60`), sets `DIR = #>SAMPLE_POINTERS` (`$3C`), writes `CONTROL = #$F0` (maps IPL ROM at `$FFC0`, clears ports, stops timer 0), and sets `T0DIV` and `TEMPO` (`$53`) to `#$10`.

---

## `bank_1A.asm`

`bank_1A.asm` begins with `org $1A8B6C` because `SPCEngine` (`incsrc "spc.asm"`, `$0F9E` bytes starting at `$19FBCE`) bleeds `$0B6C` bytes into bank `$1A` (not `SampleData`, which ends at `$19FB17`).

| Label | Header ROM | Size | ARAM `site` | Notes |
|---|---:|---:|---:|---|
| `SFX_Data` | `$1A8B6C` | `$1090` | `$17C0` (`SFX_DATA`) | SFX pointer tables (`SFX1_Pointers`, etc.) and command streams. |
| `SFXInstruments` | `$1A9C00` | `$00E1` | `$3E00` (`INSTRUMENT_DATA_SFX`) | SFX instrument table (`VOLL, VOLR, Pitch, SRCN, ADSR, GAIN, Mult`). |
| `Fairy_Theme` | `$1A9CE5` | `$020C` | `$2880` | Always-loaded fairy theme (`Song0B_FairyTheme` at `$1A9CE9:2880`). |
| `SongBank_Overworld_Main` | `$1A9EF5` | `$2DAE` | `$D000` (`SONG_POINTERS`) | Main overworld/intro song pointer table and data. |
| `SongBank_Overworld_Auxiliary` | `$1ACCA7` | `$0688` | `$2B00` (`SONG_POINTERS_AUX`) | Auxiliary overworld song data (starts with `Song0D_SkullWoodsMarch`). |
| *(end of transfer)* | `$1AD333` | `$0000` | `$0800` (`SPC_ENGINE`) | Terminates `LoadIntroSongBank` and `LoadOverworldSongs`. |
| `SongBank_Credits_Main` | `$1AD380` | `$1060` | `$D000` (`SONG_POINTERS`) | Main credits song bank. |
| `SongBank_Credits_Auxiliary` | `$1AE3E4` | `$1038` | `$2900` (`CREDITS_AUX_POINTER`) | Auxiliary credits song bank (`Song21_EndingTheme` at `$1AE3E8:2900`). |
| *(end of transfer)* | `$1AF420` | `$0000` | `$0800` (`SPC_ENGINE`) | Terminates `LoadCreditsSongs`. |

### Free ROM & Tail Boundary (`bank_1A.asm`)
- `$1AD337`–`$1AD37F`: `; FREE ROM: 0x49` (including garbage at `GARBAGE_1AD337` and `NULL_1AD340`).
- `$1AF424`–`$1AF4FF`: `; FREE ROM: 0xDC` (including garbage at `GARBAGE_1AF424` and `NULL_1AF430`).
- **Non-audio tail**: `pool SpriteDraw_BatCrash` begins at `$1AF500`, followed by `Sprite_37_Waterfall` (`$1AF5A5`) and `Sprite_EE_CastleMantle` (`$1AFC31`).
- `$1AFFFE`–`$1AFFFF`: `; FREE ROM: 0x02` (`NULL_1AFFFE`).

---

## `bank_1B.asm`

`bank_1B.asm` begins with `org $1B8000` and holds the underworld song bank followed by non-audio data/code:

| Label | Header ROM | Size | ARAM `site` | Notes |
|---|---:|---:|---:|---|
| `SongBank_Underworld_Main` | `$1B8000` | `$2CBF` | `$D000` (`SONG_POINTERS`) | Main underworld song pointer table and data. |
| `SongBank_Underworld_Auxiliary` | `$1BACC3` | `$050C` | `$2B00` (`SONG_POINTERS_AUX`) | Auxiliary underworld song data (starts with `Song1D_AgahnimEscapes`). |
| *(end of transfer)* | `$1BB1D3` | `$0000` | `$0800` (`SPC_ENGINE`) | Terminates `LoadUnderworldSongs`. |

### Free ROM & Tail Boundary (`bank_1B.asm`)
- `$1BB1D7`–`$1BB7FF`: `; FREE ROM: 0x629` (including garbage at `GARBAGE_1BB1D7` and `NULL_1BB1E0`).
- **Non-audio tail**: immediately at `$1BB800` starts `pool GetPitEntranceDestination` (`.map16` table); `HandleOverworldLiftables` begins further down at `$1BBF9D`. Additional `FREE ROM` blocks later in `bank_1B.asm`: `NULL_1BD1D8` (`$1BD1D8`–`$1BD217`, `0x40`), `NULL_1BF108` (`$1BF108`–`$1BF10F`, `0x08`), and `NULL_1BFFB0` (`$1BFFB0`–`$1BFFFF`, `0x50`).

---

## ARAM & `symbols_apu.asm`

> **Warning**: Every `FREE RAM` marker in `symbols_apu.asm` is **SPC700 ARAM**, **not** SNES CPU WRAM (`$7E`/`$7F`).

Key symbols in `symbols_apu.asm` (direct page `$0000`–`$00FF`, stack `$0100`–`$01FF`, channel state up to `T7U400 = $040E`):
- **Port inputs**: `ISONG` (`$0000`), `ISFX1` (`$0001`), `ISFX2` (`$0002`), `ISFX3` (`$0003`).
- **Currently playing (echoed back to SNES CPU)**: `CSONG` (`$0004`), `CSFX1` (`$0005`), `CSFX2` (`$0006`), `CSFX3` (`$0007`).
- **Redundancy checks**: `RSONG` (`$0008`), `RSFX1` (`$0009`), `RSFX2` (`$000A`), `RSFX3` (`$000B`).
- **Constant zero**: `ZEROL` (`$000E`), `ZEROH` (`$000F`) — **must remain `$0000`** (source comment: used to load `$0000` into `YA` and to un-key off every channel each loop).
- **Scrap space**: `SCRAP10`–`SCRAP12` (`$0010`–`$0012`), `SCRAP14`–`SCRAP17` (`$0014`–`$0017`).
- **SFX / mute flags**:
  - `SFXUSE` (`$001A`): bitfield of channels currently in use by sound effects.
  - `MUTED` (`$001B`): disables all music.
  - `SFXPAN` (`$0020`): pan of current SFX (`lr.. ....`; bit 7 = left, bit 6 = right; left takes priority).
- **Stack**: `APUSTACK = $01CF` (engine stack pointer set in `Engine_Start`), `IPLSTACK = $01FF`.
- **`FREE RAM` gaps in `symbols_apu.asm`** (ARAM bytes, per source comments): `0x01` (`$000D`), `0x04` (`$001C`–`$001F`), `0x0B` (`$0021`–`$002B`), `0x02` (`$002E`–`$002F`), `0x01` (`$004F`), `0x05` (`$006B`–`$006F`), `0x20` (`$00D0`–`$00EF`), `0x30` (`$0250`–`$027F`), `0x01` (`$03C6`), `0x19` (`$03E6`–`$03FE`). For larger contiguous free ARAM regions above `$040E`, see `resources/music.txt`.

---

## `resources/` Pointers

Do not duplicate these tables inline; consult them directly when editing audio:
- `resources/music.txt`: complete ROM-to-ARAM transfer table and contiguous free ARAM map (including `$040F`, `$2850`, `$2A8C`, `$3188`—noting credits extend to `$3938` leaving `$02C8`—and `$BAA0`), plus song listings.
- `resources/sfx.txt`: SFX instrument table (ARAM `$3E00`, ROM `$1A:9C04`), instrument usage, and SFX ID lists.
- `resources/tracker.txt`: note bytes (`$80`–`$C7`), tie (`$C8`), rest (`$C9`), percussion base offsets (`$CA`+), and tracker command reference.
- `resources/music/song0B.ly`, `song0B.mid`, `song0B.pdf`: LilyPond source, MIDI, and sheet-music render for `Song0B_FairyTheme`.
