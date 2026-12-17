# Hardware Registers & Free ROM Index (Futaba)

## Load when
- Looking up the exact Futaba built-in SNES hardware register name used in `bank_*.asm` (and its `$21xx`/`$40xx`/`$42xx`/`$43xx` address, access mode, or 16-bit/write-twice behavior).
- Finding free ROM space (`FREE ROM:` / `NULL_*` holes) in `bank_00.asm`–`bank_1F.asm` for patches or injected code/data.
- Checking `bank_10`→`11` and `bank_19`→`1A` bank-bleed boundaries before assuming `$118000` or `$1A8000` is unused.

## Skip when
- Checking 65816 instruction semantics, width pitfalls, or multiply/divide wait cycles (also read `65816.md`).
- Checking Futaba build settings, label conventions, or ROM header/stack setup (also read `cpu.md`).
- Checking WRAM/SRAM free holes (also read `memory.md` and `sram.md`).

## Futaba Built-In SNES Registers
`alttp.futaba` sets `addsymbols = standard`, supplying SNES hardware register names automatically. **Do not re-equate them** in `.asm` files.

Across `bank_00.asm`–`bank_1F.asm`, **110** distinct built-in symbols are referenced (109 in instruction operands plus `WH0` in `db` data lines). Every address below is verified directly against `futaba.exe`.

### Futaba Naming Quirks & Combined 16-Bit Writes
- **Non-standard names** compared to common SNES docs (e.g., Fullsnes/Snesdev):
  - `JOYPAD` = `$4016` (commonly `JOYSER0` / `JOYWR`); used once at `bank_00.asm` `ReadJoypad` (`$0083D1`, `STZ.w JOYPAD`).
  - `SLVH` = `$2137` (commonly `SLHV` — **transposed letters**); latches H/V counters on read (e.g., `bank_00.asm` `$00F39E`).
  - `PPUMULT16` = `$211B` (alias of `M7A`, which is not referenced in `bank_*.asm`).
  - `PPUMULT8` = `$211C` (alias of `M7B`; both `M7B` and `PPUMULT8` appear in `bank_*.asm`).
  - `DMAxMODE` / `DMAxPORT` / `DMAxADDRL` / `DMAxADDRB` / `DMAxSIZE` / `HDMAxITBLB` replace `DMAPx` / `BBADx` / `A1TxL` / `A1Bx` / `DASxL` / `DASBx`.
- **16-bit pair aliases** (Futaba maps the alias to the low byte so a single 16-bit `STA.w`/`STZ.w`/`STX.w`/`STY.w` or `LDA.w` hits both `addr` and `addr+1`):
  - `OAMADDR` (`$2102` → `OAMADDL`/`OAMADDH`), `VMADDR` (`$2116` → `VMADDL`/`VMADDH`), `VMDATA` (`$2118` → `VMDATAL`/`VMDATAH`), `RDDIV` (`$4214` → `RDDIVL`/`RDDIVH`), `RDMPY` (`$4216` → `RDMPYL`/`RDMPYH`).
  - `DMAxMODE` is routinely written 16-bit to set both `DMAPx` (low byte) and `BBADx` (high byte) at once—e.g., `bank_00.asm` `$0089EF`–`$0089F2` (`LDX.w #$1801` / `STX.w DMA0MODE` targets `VMDATAL` `$2118` in mode 1) and `$008BB3`–`$008BB6` (`LDA.w #$0400` / `STA.w DMA0MODE` targets OAM `$2104` in mode 0). That is why `OAMDATA`, `CGDATA`, and `DMA0PORT`/`DMA2PORT`–`DMA6PORT` never appear by name.
  - `DMAxADDRL` and `DMAxSIZE` are also written 16-bit (covering `addr` and `addr+1`).
- **Write-twice (2× 8-bit) vs. 16-bit**: Scroll (`BGxHOFS`/`BGxVOFS`) and Mode 7 (`PPUMULT16`, `M7B`, `M7C`, `M7X`, `M7Y`) are **single-byte** latched ports—you **must** write them twice in 8-bit mode (low, then high). Do **not** use a 16-bit write on them (that would spill into the adjacent register!).

Access key: **W** = write-only, **R** = read-only, **RW** = read/write, **W2** = write-twice (8-bit low then high), **W16** / **R16** = 16-bit pair (low byte shown; 16-bit access hits `addr` and `addr+1`), **R2** = read-twice (8-bit low then high).

### PPU & APU Registers (`$2100`–`$2143`)
| Addr | Futaba Symbol | Mode | Notes / Example in repo |
|---|---|---|---|
| `$2100` | `INIDISP` | W | Bit 7 = force blank, bits 0–3 = brightness (`bank_00.asm` `$008018`) |
| `$2101` | `OBSEL` | W | Object size & tile base (`bank_00.asm` `$00E52B`) |
| `$2102` | `OAMADDR` | W16 | OAM word addr (`$2102`–`$2103`); `STZ.w OAMADDR` under `M=0` (`$008BB0`) |
| `$2105` | `BGMODE` | W | BG mode & tile size (`bank_00.asm` `$0081D3`) |
| `$2106` | `MOSAIC` | W | Mosaic size & BG enable (`bank_00.asm` `$0081CE`) |
| `$2107`–`$2109` | `BG1SC`, `BG2SC`, `BG3SC` | W | BG1–3 tilemap addr & size (`bank_02.asm` `$02C27B`–`$02C285`) |
| `$210B`–`$210C` | `BG12NBA`, `BG34NBA` | W | BG1–4 CHR base (`bank_02.asm` `$02C28A`–`$02C28F`) |
| `$210D`–`$2112` | `BG1HOFS`–`BG3VOFS` | W2 | BG1–3 H/V scroll; **write twice 8-bit** (`bank_00.asm` `$00818B`–`$0081C4`) |
| `$2115` | `VMAIN` | W | VRAM increment mode/step (`bank_00.asm` `$008357`) |
| `$2116` | `VMADDR`, `VMADDL` | W16/W | VRAM word addr (`VMADDL` 8-bit, `VMADDR` 16-bit pair; `$008A0F`) |
| `$2117` | `VMADDH` | W | VRAM word addr high byte (`bank_00.asm` `$008BF7`) |
| `$2118` | `VMDATA`, `VMDATAL` | W16/W | VRAM data write (`VMDATAL` also used as `#VMDATAL` B-bus byte, `$0092D0`) |
| `$2119` | `VMDATAH` | W | VRAM data write high byte (also `#VMDATAH`, `$00930F`) |
| `$211A` | `M7SEL` | W | Mode 7 settings (`bank_0A.asm` `$0ABA4B`) |
| `$211B` | `PPUMULT16` | W2 | Mode 7 `M7A` / signed 16-bit multiplicand (`bank_09.asm` `$09F8A3`) |
| `$211C` | `M7B`, `PPUMULT8` | W2/W | Mode 7 `M7B` / signed 8-bit multiplier (`$0081DC`, `$09F8AD`) |
| `$211D` | `M7C` | W2 | Mode 7 matrix C (`bank_00.asm` `$0081E2`) |
| `$211F`–`$2120` | `M7X`, `M7Y` | W2 | Mode 7 center X/Y (`bank_00.asm` `$0081EB`, `$0081F7`) |
| `$2121` | `CGADD` | W | CGRAM color index (`bank_00.asm` `$008B8B`) |
| `$2123`–`$2125` | `W12SEL`, `W34SEL`, `WOBJSEL` | W | Window mask settings (`bank_00.asm` `$00814E`–`$008158`) |
| `$2126`, `$2128` | `WH0`, `WH2` | W | Window 1/2 left pos (`WH0` in `db` HDMA tables; `#WH2` `$0CFA07`) |
| `$212A`–`$212B` | `WBGLOG`, `WOBJLOG` | W | Window mask logic (`bank_0C.asm` `$0CEDF2`–`$0CEDF5`) |
| `$212C`–`$212D` | `TM`, `TS` | W | Main / sub screen designation (`bank_00.asm` `$008176`, `$00817B`) |
| `$212E`–`$212F` | `TMW`, `TSW` | W | Window area main / sub disable (`bank_00.asm` `$008180`, `$008185`) |
| `$2130`–`$2131` | `CGWSEL`, `CGADSUB` | W | Color math control & enable (`bank_00.asm` `$00815D`, `$008162`) |
| `$2132` | `COLDATA` | W | Fixed color data (`bank_00.asm` `$008167`) |
| `$2133` | `SETINI` | W | Screen mode/video select (`bank_02.asm` `$02C270`) |
| `$2134`–`$2135` | `MPYL`, `MPYM` | R | PPU multiply result low / mid (`bank_09.asm` `$09F941`, `$09F8B0`) |
| `$2137` | `SLVH` | R | Latch H/V counter (`SLHV` in standard docs; `bank_00.asm` `$00F39E`) |
| `$213C`–`$213D` | `OPHCT`, `OPVCT` | R2 | Latched H / V scanline counter (`$0DBA74`, `$00F3A4`) |
| `$213F` | `STAT78` | R | PPU2 status; reading resets `OPHCT`/`OPVCT` latch (`$00F3A1`) |
| `$2140`–`$2143` | `APUIO0`–`APUIO3` | RW | SPC700 I/O ports 0–3 (`bank_00.asm` `$00800A`–`$008013`) |

### CPU & Joypad Registers (`$4016`, `$4200`–`$421B`)
| Addr | Futaba Symbol | Mode | Notes / Example in repo |
|---|---|---|---|
| `$4016` | `JOYPAD` | RW | Standard `JOYSER0`; strobe write at `bank_00.asm` `ReadJoypad` (`$0083D1`) |
| `$4200` | `NMITIMEN` | W | Bit 7 NMI, bits 5–4 V/H IRQ, bit 0 auto-joypad (`$008001`, `$008031`) |
| `$4202`–`$4203` | `WRMPYA`, `WRMPYB` | W | Unsigned 8×8 multiply (write `WRMPYB` to start; 8-cycle wait) |
| `$4204`–`$4206` | `WRDIVL`, `WRDIVH`, `WRDIVB` | W | Unsigned 16÷8 divide (write `WRDIVB` to start; 16-cycle wait) |
| `$4207`–`$4208` | `HTIMEL`, `HTIMEH` | W | H-IRQ target (`bank_00.asm` `$008210`, `$008213`) |
| `$4209`–`$420A` | `VTIMEL`, `VTIMEH` | W | V-IRQ target (`bank_00.asm` `$00820A`, `$00820D`) |
| `$420B` | `MDMAEN` | W | Start general-purpose DMA channels 0–7 (`bank_00.asm` `$008007`) |
| `$420C` | `HDMAEN` | W | Enable HDMA channels 0–7 (`bank_00.asm` `$008004`) |
| `$4210` | `RDNMI` | R | Bit 7 = NMI flag (cleared on read; `bank_00.asm` `NMI` `$0080D9`) |
| `$4211` | `TIMEUP` | R | Bit 7 = IRQ flag (cleared on read; `bank_00.asm` `$008205`) |
| `$4212` | `HVBJOY` | R | Bit 7 VBlank, bit 6 HBlank, bit 0 auto-joypad busy (`$0082F3`) |
| `$4214` | `RDDIV` | R16 | Divide quotient (`$4214`–`$4215`; `bank_00.asm` `$00F4E3`) |
| `$4216` | `RDMPY`, `RDMPYL` | R16/R | Multiply product / divide remainder (`$0AFE07`, `$05B4E4`) |
| `$4217` | `RDMPYH` | R | Multiply product / divide remainder high byte (`$00F4FE`) |
| `$4218`–`$421B` | `JOY1L`, `JOY1H`, `JOY2L`, `JOY2H` | R | Auto-read joypad 1 & 2 (`bank_00.asm` `$0083D4`–`$0083FE`) |

### DMA / HDMA Registers (`$4300`–`$4377`)
ALTTP uses channels **0–4** (general DMA) and **6–7** (HDMA); channel 5 is unreferenced in `bank_*.asm`. All are RW in hardware (written only in repo).

| Offset (`$43x_`) | Futaba Symbol (`x` used) | Standard | Typical write width |
|---|---|---|---|
| `+$0` | `DMA0MODE`, `DMA1MODE`, `DMA2MODE`, `DMA3MODE`, `DMA4MODE`, `DMA6MODE`, `DMA7MODE` | `DMAPx` | 16-bit (sets `DMAPx` + `BBADx`) or 8-bit |
| `+$1` | `DMA1PORT`, `DMA7PORT` | `BBADx` | 8-bit (only ch. 1 & 7 written separately) |
| `+$2` | `DMA0ADDRL`, `DMA1ADDRL`, `DMA2ADDRL`, `DMA3ADDRL`, `DMA4ADDRL`, `DMA6ADDRL`, `DMA7ADDRL` | `A1TxL` | 16-bit (sets `A1TxL` + `A1TxH`) |
| `+$4` | `DMA0ADDRB`, `DMA1ADDRB`, `DMA2ADDRB`, `DMA3ADDRB`, `DMA4ADDRB`, `DMA6ADDRB`, `DMA7ADDRB` | `A1Bx` | 8-bit (source bank) |
| `+$5` | `DMA0SIZE`, `DMA1SIZE`, `DMA2SIZE`, `DMA3SIZE`, `DMA4SIZE` | `DASxL` | 16-bit (sets `DASxL` + `DASxH`; `0` = 64 KB) |
| `+$7` | `HDMA6ITBLB`, `HDMA7ITBLB` | `DASBx` | 8-bit (indirect HDMA table bank; `$00F2BD`, `$00F2C0`) |

## Cross-Bank `FREE ROM` Master Index
- **`NULL_` vs. `UNREACHABLE_`**: `NULL_AAAAAA` labels unreachable runs of `$FF` filler bytes safe to reuse (paired with a `; FREE ROM:` comment); `UNREACHABLE_AAAAAA` labels dead/unreferenced original code or data (88 labels in `bank_00.asm`–`bank_1F.asm`, plus 2 in `spc.asm`: `UNREACHABLE_11DB` and `UNREACHABLE_1A86B5`)—do **not** assume `UNREACHABLE_` is free without verifying nothing references it.
- **Bank-bleed caveats (`bankguard off` in `main.asm`)**:
  - **`bank_10` → `bank_11`**: `GFX_75` (`bank_10.asm`, `$10FC00`, `bin/gfx/GFX75.3bpp`) bleeds **`0x200` bytes** across the bank boundary into `$118000`–`$1181FF`. `bank_11.asm` begins at `org $118200` (`$118000`–`$1181FF` is **not** free!).
  - **`bank_19` → `bank_1A`**: `SPCEngine` (`bank_19.asm`, `$19FBCA`, 4-byte header + `0x0F9E` bytes from `spc.asm`) bleeds **`0xB6C` bytes** across the bank boundary into `$1A8000`–`$1A8B6B`. `bank_1A.asm` begins at `org $1A8B6C` (`$1A8000`–`$1A8B6B` is **not** free!).
- **Total annotated `FREE ROM`**: **60 holes = `0x1848` (6,216 bytes)** across `bank_00.asm`–`bank_1F.asm` (includes 3 `GARBAGE_*` prefixes noted below, 1 colon-less comment `; FREE ROM 0x1D` at `bank_09.asm` `NULL_09F253` `$09F253`, and `0x0E` conditional bytes at `bank_04.asm` `$04FCCF` `RoomHeader_Room013B`–`RoomHeader_Room013F` marked "Unless you plan to use these rooms").

### Per-Bank Summary
| Bank | Holes | Free (hex) | Free (dec) | `UNREACHABLE_` | Bank | Holes | Free (hex) | Free (dec) | `UNREACHABLE_` |
|---|---:|---:|---:|---:|---|---:|---:|---:|---:|
| `$00` | 6 | `0xF3` | 243 | 4 | `$10` | 0 | `0x0` | 0 | 0 |
| `$01` | 3 | `0x2D` | 45 | 10 | `$11` | 0 | `0x0` | 0 | 0 |
| `$02` | 3 | `0x9D` | 157 | 6 | `$12` | 0 | `0x0` | 0 | 0 |
| `$03` | 2 | `0x1C` | 28 | 0 | `$13` | 0 | `0x0` | 0 | 0 |
| `$04` | 4 | `0x56` | 86 | 0 | `$14` | 0 | `0x0` | 0 | 0 |
| `$05` | 1 | `0x1` | 1 | 13 | `$15` | 0 | `0x0` | 0 | 0 |
| `$06` | 1 | `0x2` | 2 | 11 | `$16` | 0 | `0x0` | 0 | 0 |
| `$07` | 2 | `0x25` | 37 | 13 | `$17` | 0 | `0x0` | 0 | 0 |
| `$08` | 1 | `0x14` | 20 | 4 | `$18` | 2 | `0x12E` | 302 | 0 |
| `$09` | 4 | `0x55` | 85 | 8 | `$19` | 0 | `0x0` | 0 | 0 |
| `$0A` | 5 | `0x9F` | 159 | 1 | `$1A` | 3 | `0x127` | 295 | 1 |
| `$0B` | 2 | `0x31` | 49 | 0 | `$1B` | 4 | `0x6C1` | 1,729 | 1 |
| `$0C` | 3 | `0xC8` | 200 | 2 | `$1C` | 2 | `0x39D` | 925 | 0 |
| `$0D` | 3 | `0xFB` | 251 | 2 | `$1D` | 1 | `0x8` | 8 | 5 |
| `$0E` | 4 | `0x25E` | 606 | 1 | `$1E` | 1 | `0x2E` | 46 | 6 |
| `$0F` | 2 | `0x2FC` | 764 | 0 | `$1F` | 1 | `0xB2` | 178 | 0 |

### Notable Free Holes (`>= 0x40` bytes)
| File | Label / Start | Size (hex) | Size (dec) | Notes |
|---|---|---:|---:|---|
| `bank_00.asm` | `NULL_00CF46` (`$00CF46`) | `0x7A` | 122 | Largest hole in bank `$00` |
| `bank_0C.asm` | `NULL_0CC0AB` (`$0CC0AB`) | `0x55` | 85 | |
| `bank_0C.asm` | `NULL_0CFD67` (`$0CFD67`) | `0x69` | 105 | |
| `bank_0D.asm` | `NULL_0DAFDD` (`$0DAFDD`) | `0xA3` | 163 | |
| `bank_0E.asm` | `NULL_0EFD7E` (`$0EFD7E`) | `0x222` | 546 | |
| `bank_0F.asm` | `NULL_0FF4F0` (`$0FF4F0`) | `0x290` | 656 | 2nd largest hole in ROM |
| `bank_0F.asm` | `NULL_0FFF94` (`$0FFF94`) | `0x6C` | 108 | |
| `bank_18.asm` | `NULL_18BAE1` (`$18BAE1`) | `0x11F` | 287 | |
| `bank_1A.asm` | `GARBAGE_1AD337` / `NULL_1AD340` | `0x49` | 73 | Includes `0x09` garbage bytes before `$FF` |
| `bank_1A.asm` | `GARBAGE_1AF424` / `NULL_1AF430` | `0xDC` | 220 | Includes `0x0C` garbage bytes before `$FF` |
| `bank_1B.asm` | `GARBAGE_1BB1D7` / `NULL_1BB1E0` | `0x629` | 1,577 | Largest hole in ROM; includes `0x09` garbage bytes |
| `bank_1B.asm` | `NULL_1BD1D8` (`$1BD1D8`) | `0x40` | 64 | |
| `bank_1B.asm` | `NULL_1BFFB0` (`$1BFFB0`) | `0x50` | 80 | |
| `bank_1C.asm` | `NULL_1CF3D5` (`$1CF3D5`) | `0x12B` | 299 | |
| `bank_1C.asm` | `NULL_1CFD8E` (`$1CFD8E`) | `0x272` | 626 | 3rd largest hole in ROM |
| `bank_1F.asm` | `NULL_1FFF4E` (`$1FFF4E`) | `0xB2` | 178 | |
