# CPU, Futaba & Conventions

## Load when
- Setting up, building, or verifying `alttp_reasm.sfc` with Futaba or `Makefile`.
- Checking CPU mode, M/X width, direct page (`D`), stack (`S`), interrupt vectors, or the polyhedral thread stack.
- Naming labels, sublabels, hardware registers, or interpreting repo-specific disassembly annotations.

## Skip when
- Tracing per-frame NMI/IRQ execution, DMA flags, or joypad polling (also read `frame.md`).
- Looking up WRAM regions, free RAM holes, or `values.asm` constants (also read `memory.md`).
- Editing unrelated game logic where only standard 8-bit 65816 conventions apply.

*Optional sibling references:* also read `65816.md` for WDC 65816 instruction/flag/addressing-mode details, or `hardware-futaba.md` if you need SNES hardware register or Futaba assembler syntax specifics.

## Futaba Config & ROM Image
- Assembler: Futaba, invoked via `make` (removes `alttp_reasm.sfc` and runs `futaba build alttp.futaba -1` in `Makefile`).
- Entry point (`alttp.futaba`): `main.asm`, `type = disassembly`, `output = alttp_reasm.sfc`, `addsymbols = standard`.
- `main.asm` sets `lang wdc65816` and `bankguard off`, then `incsrc`s `bank_00.asm` through `bank_1F.asm` (32 LoROM banks = 1 MB).
  - `symbols_wram.asm` is not `incsrc`'d anywhere; instructions reference raw WRAM addresses, while `symbols_*.asm` and `values.asm` act as reference maps.
- Header & mapping (`alttp.futaba`): `mapmode = lorom`, `fastrom = false` (slow ROM), `romsize = 1MB`, `ramsize = 8KB`, `region = Japan`, `version = 0`, `extended = false`, `autofill = false`, `checksum = false`.
- Debug settings (`alttp.futaba`): `overflow = error`, `tokens = aggressive`.
- Disassembly verification (`alttp.futaba` and `README.md`):
  - Internal checksum (complement): `CDC8` (`3237`)
  - CRC32: `3322EFFC`
  - MD5: `03A63945398191337E896E5771F77173`
  - SHA1 (`README.md` only): `E7E852F0159CE612E3911164878A9B08B3CB9060`
  - Diff target: `alttp.sfc`
- **Header title discrepancy**: `alttp.futaba` specifies `title = ZELDA NO DENSETSU` (with spaces), but because `autofill = false` and `checksum = false`, the ROM header is emitted manually at `bank_00.asm` `InternalROMHeader` (`$00FFC0`) as `"ZELDANODENSETSU      "` (no spaces, padded to 21 bytes). The remaining header bytes at `$00FFD5`–`$00FFDF` emit `$20` (LoROM), `$02` (ROM+RAM+battery), `$0A` (1 MB), `$03` (8 KB), `$00` (Japan), `$01` (header type v2 per comment), `$00` (v1.0), complement `$3237` (`$00FFDC`), checksum `$CDC8` (`$00FFDE`).
- **Binary extraction**: Raw binary assets are omitted from the repo (`README.md`). Place a JP1.0 ROM named `alttp.sfc` in the repository root and extract via either `make` / `make binfiles` (recurses into `bin/brr` and `bin/gfx` per `Makefile`) or `binextract.py` (which checks `JAP10HASH = '03a63945398191337e896e5771f77173'`).

## CPU Mode & M/X Register Width
- **Native mode**: Entered once in `bank_00.asm` `Reset` (`$00801B`–`$00801C`) via `CLC` / `XCE`. No other `XCE` exists anywhere in `*.asm`.
- **Reset sequence** (`bank_00.asm`, `Reset`, `$008000`–`$008031`):
  1. `SEI` (`$008000`), clears `NMITIMEN`, `HDMAEN` (comment: `[USELESS]`), `MDMAEN` (`[USELESS]`), and `APUIO0`–`APUIO3` (comment: `[USELESS]`).
  2. Enables force blank (`INIDISP = #$80`, `$008016`–`$008018`).
  3. `CLC` / `XCE` (`$00801B`–`$00801C`).
  4. `REP #$28` (`$00801D` — 16-bit `A`, clears decimal mode).
  5. `LDA.w #$0000` / `TCD` (`$00801F`–`$008022`), `LDA.w #$01FF` / `TCS` (`$008023`–`$008026`).
  6. `SEP #$30` (`$008027` — 8-bit `A` and 8-bit `X`/`Y`).
  7. Calls `LoadIntroSongBank` (`$008901`) and `InitializeMemoryAndSRAM` (`$0087C0`), then sets `NMITIMEN = #$81` (`$00802F`–`$008031`).
- **Global baseline**: 8-bit `A` and 8-bit `X`/`Y` (`SEP #$30`). No global 16-bit mode is ever set permanently; routines widen `M` or `X` locally and restore before returning.
- **Interrupt prologues/epilogues**: `NMI` (`$0080C9`) and `IRQ` (`$0082D8`) both execute `SEI`, switch to `REP #$30`, push `A`, `X`, `Y`, `D`, and `B`, run their body under `SEP #$30`, then switch back to `REP #$30` to pop `B`, `D`, `Y`, `X`, `A` before `RTI` (`$008225`–`$00822C`, `SwitchThread` `$0082C7`–`$0082D7`, `IRQ.exit` `$008317`–`$00831E`, `IRQ.polyhedral` `$008322`–`$008332`).
- **Balancing rule**: Always balance `REP`/`SEP` and `PHP`/`PLP` (as well as `PHA`/`PLA`, `PHB`/`PLB`, `PHD`/`PLD`) along every exit path. `RTI` restores `P`, whereas shared helpers like `JumpTableLocal` (`$008781`) and `JumpTableLong` (`$00879C`) assume 8-bit `M`/`X` on entry, widen to `REP #$30` internally, and restore `SEP #$30` before `JML.w [$0000]`.
- **Interrupt vectors** (`bank_00.asm`, `$00FFE0`–`$00FFFF`):
  - Native: COP (`$00FFE4`) and Abort (`$00FFE8`) -> `Interrupt_Unused` (`$00822C`, single `RTI`); NMI (`$00FFEA`) -> `NMI` (`$0080C9`); Reset (`$00FFEC`) -> `Reset` (`$008000`); IRQ (`$00FFEE`) -> `IRQ` (`$0082D8`); unused and BRK (`$00FFE6`) -> `$FFFF`.
  - Emulation: COP/unused/Abort/NMI -> `Interrupt_Unused`; Reset (`$00FFFC`) -> `Reset`; IRQ/BRK (`$00FFFE`) -> `IRQ`.
  - Per the comment at `$00FFFF`, because the high byte of the IRQ vector is `$82`, the `$FFFF` vectors jump to `$00FFFF` (`BRL ????`), reading into the `$7E:0000` mirror.

## Direct Page (`D`) & Data Bank (`DBR`)
- Per the `DIRECT PAGE` header comment in `symbols_wram.asm`, `D` always points into bank `$00` and mirrors bank `$7E` page `$00` or page `$1F`.
- **Normal value**: `D = $0000`. Set at `Reset` (`$008022`) and forced back to `$0000` at the top of `NMI` (`$0080D1`–`$0080D4`). Those are the only two `TCD` instructions in `*.asm`.
- **Sole exception — polyhedral IRQ thread**: `bank_09.asm` `Polyhedral_InitializeThread` (`$09F7DE`, comment: "This is the only place anywhere in the code that Direct Page is changed") copies a 13-byte register frame (`.registers` at `$09F810`–`$09F81C`) into `$001F32`–`$001F3E` with `D = $1F00` (`$09F811`). `SwitchThread` (`$0082D3`) and `IRQ.polyhedral` (`$00832E`) load it via `PLD`.
- `IRQ` (`$0082D8`) does **not** reset `D` to `$0000`; it sets `DBR = $00` (`PHK`/`PLB`) and accesses WRAM strictly with 16-bit absolute addressing (`LDA.w`, `STA.w`, `STZ.w`).
- **WRAM mirror** (`symbols_wram.asm` `WRAM MIRROR` header comment): pages `$00`–`$1F` of bank `$7E` mirror into every program bank ALTTP uses and are reachable with absolute addressing whenever `DBR` is not `$70` or `$7F`.
- **Full-address convention** (`README.md` and `bank_09.asm` `$09F7DE` comment): whenever `D` or `DBR` is changed, write out the full address for clarity (e.g., `LDA.b $001F00` in `Polyhedral_RunThread` at `$09F81D`).

## Stack (`S`) & Hazards
- **Main stack**: Initialized to `$01FF` (`STACK = $7E01FF`) at `Reset` (`$008023`–`$008026`).
- **Reserved range**: Per `symbols_wram.asm`, `$00:0137`–`$00:01FF` are essentially reserved for the stack (`$C9` / 201 bytes).
- **Interrupt frame cost**: Native `NMI` / `IRQ` pushes 4 bytes (`PBR`, `PC`, `P`) in hardware plus 9 bytes (`A`/`X`/`Y`/`D`/`B`) in software = 13 bytes.
- **Overflow hazards** immediately below `$0137` (`symbols_wram.asm`):
  - `SONGBANK` (`$7E0136`): last song bank loaded to APU (`$00` overworld, `$01` underworld).
  - `ANIMVRAML` / `ANIMVRAMH` (`$7E0134`–`$7E0135`): target VRAM address for animated tiles.
  - `LASTAPU0` (`$7E0133`), `SONGQ` (`$7E0132`), `LASTSFX1` (`$7E0131`), `LASTSONG` (`$7E0130`), and APU I/O queues `SONG`–`SFX3` (`$7E012C`–`$7E012F`).
  - `IRQTHREAD` (`$7E012A`), `IRQSET` (`$7E0128`), and BG1/BG2 scroll queues (`$7E011E`–`$7E0125`).
- **Reset return-address slot**: `RESETRET` (`$7E01FE`) is read directly by `InitializeMemoryAndSRAM` (`bank_00.asm`, `$0087C2`) to save its `JSR` return address before zeroing `$0000`–`$1FFF` (note source comment at `$0087E5`: `BNE .clear_wram ; oops! should be BPL`).
- **Polyhedral thread stack** (`symbols_wram.asm`, `bank_09.asm` `Polyhedral_InitializeThread`):
  - `POLYSTACKL` / `POLYSTACKH` (`$7E1F0A`–`$7E1F0B`): holds the saved 16-bit `S` of whichever thread is currently suspended.
  - `POLYSTACKBOT` (`$7E1F0D`)–`POLYSTACKTOP` (`$7E1F3E`): `$32` (50) bytes total.
  - `$1F32`–`$1F3E` (13 bytes) are initialized from `.registers` (`$09F810`): `DBR` (`^Polyhedral_RunThread`), `D` (`$1F00`), `Y` (`$0000`), `X` (`$0000`), `A` (`$0000`), `P` (`$30`), and 24-bit PC (`Polyhedral_RunThread`, `$09F81D`). `POLYSTACKL` is initialized to `$1F31` (`$09F7F8`–`$09F7FB`).
  - Context swap: `SwitchThread` (`bank_00.asm`, `$0082C7`–`$0082D1`) and `IRQ.polyhedral` (`$008322`–`$00832C`) enter `REP #$30`, exchange `S` with `$1F0A` (`TSC`/`TAX`/`LDA.w $1F0A`/`TCS`/`STX.w $1F0A`), pop the incoming thread's frame, and `RTI`.

## Hardware Register Names
- Futaba supplies standard SNES register names via `addsymbols = standard` (`alttp.futaba`), including:
  - PPU/display/DMA: `INIDISP`, `HDMAEN`, `MDMAEN`, `DMA0MODE`, `VMADDR`, `VMAIN`, `CGADD`, `OAMADDR` (plus `DMA0ADDRL`/`B`, `DMA0SIZE`, `DMA1PORT`, `VMDATAH`, `VTIMEL`/`H`, etc.).
  - Interrupt/CPU/joypad: `NMITIMEN`, `RDNMI`, `TIMEUP`, `HVBJOY`, `JOYPAD`, `JOY1L`, `JOY1H`.
  - Audio: `APUIO0`–`APUIO3`.
- None of these registers are equated in the repository (verified across all files). Do **not** re-equate them.

## Disassembly Conventions
From `README.md` and repository source:
- **ROM address markers**: Every line starts with `|AAAAAA|`, the 24-bit hex ROM address.
- **APU address markers**: SPC700 source appends `:SSSS` (16-bit hex SPC RAM address after transfer), e.g., `|19FBCE:0800|` in `spc.asm`.
- **Top-level labels**: `PascalCase_snake_case`, where underscores separate hierarchies (e.g., `Sprite_MoveFunction`, `Polyhedral_InitializeThread`).
- **Sublabels**: `.snake_case` (e.g., `.do_frame`, `.lag_frame`, `.polyhedral`).
- **Secondary/inline `#Label:` syntax**: Appears in source (e.g., `#Player2JoypadReturn:` at `bank_00.asm` `$0083F8`, noted as not used as an entry point but read and checked by other code; `#EXIT_00E411:` at `bank_00.asm` line 12216). Exact Futaba scoping rules for `#` are not documented in `README.md`.
- **Pools**: `pool <Label>` … `endpool` associates preceding data sublabels with a routine, e.g., `pool RunModule` … `endpool` at `bank_00.asm` `$008061`–`$0080B4` before `RunModule` (`$0080B5`).
- **Unreachable code/data**: Labelled `UNREACHABLE_AAAAAA` (e.g., `UNREACHABLE_0090EB` at `bank_00.asm` `$0090EB`).
- **Free ROM filler**: Unreachable runs of `$FF` are labelled `NULL_AAAAAA` with a `; FREE ROM: <size>` comment (e.g., `NULL_0089C2` with `FREE ROM: 0x1E` at `$0089C2`; `NULL_00FFB7` with `FREE ROM: 0x09` at `$00FFB7`).
- **Formatting**: One instruction per line; data tables grouped logically or in sets of 4 or 8; standardized entity class names live in `values.asm`.
- **Comment tags**: `[WORD]` tags categorize notes, including `[BUG]`, `[HARDCODED]`, `[DUMB]`, `[UNUSED]`, `[USELESS]`, and `[WTF]` (e.g., `bank_00.asm` `$008004` `[USELESS]`, `spc.asm` line 2354 `[DUMB]`, `bank_1E.asm` `[BUG]`/`[HARDCODED]`/`[UNUSED]`/`[WTF]`).

## Portability: Futaba ↔ Asar & JP1.0 ↔ US1.0
When porting snippets between `jpdasm-kat` (Futaba, JP1.0) and Asar-based patches or `usdasm` (US1.0):

### Futaba (`jpdasm-kat`) vs Asar
- **Width suffixes (`.b` / `.w` / `.l`)**: Supported by both, but `jpdasm-kat` writes them explicitly on every instruction; Asar infers width from operand size and assembler tracking unless specified.
- **Scoping & relocation (`pool`/`endpool`, `site`)**: Futaba-specific. `pool <Label>` … `endpool` attaches preceding sublabels to a routine; `site <NAME>` / `site *` changes assembly origin (e.g., `site SPC_ENGINE` in `spc.asm`, `site SONG_POINTERS` in `bank_1B.asm`). In Asar, use `namespace` and `base` + `pushpc`/`pullpc`.
- **Alternate labels (`#Label:`)**: Futaba-specific inline/alias label syntax used in `jpdasm-kat` (e.g., `#Player2JoypadReturn:` at `bank_00.asm` `$0083F8`). Convert to standard labels when porting to Asar.
- **Built-in hardware register names**: Futaba exposes names via `addsymbols = standard` (`INIDISP`, `NMITIMEN`, `DMA0MODE`, `JOYPAD`, `SLVH`, etc. — note `JOYPAD` = `$4016` and transposed `SLVH` = `$2137`). Never redefine them in Futaba; in Asar, write raw addresses (`$2100`) or `!` defines (`!INIDISP = $2100`). See `hardware-futaba.md` for the full mapping.
- **Header & mapping directives**: `alttp.futaba` configures `mapmode = lorom`, `fastrom = false`, `autofill = false`, and `checksum = false`, and `main.asm` sets `bankguard off`. In Asar, use `lorom`, `org $008000`, and `check bankcross off`. Remember `symbols_wram.asm` is not `incsrc`'d by `main.asm` (and neither is `symbols_sram.asm`).
- **FastROM `$80:8000+` mirror**: JP1.0 runs SlowROM in banks `$00`–`$1F` with `MEMSEL` (`$420D`) never set. Expanded or FastROM hacks mirror LoROM banks into `$80`–`$BF` and set `MEMSEL` bit 0 (`$420D`).

### JP1.0 vs US1.0 (`usdasm`)
- **ROM addresses differ**: All ROM addresses `$008000`–`$1FFFFF` in `jpdasm-kat` are **JP1.0** (CRC32 `3322EFFC`). US1.0 shifts code/data addresses and changes text, font, encoding, and some bugfixes—never blindly patch JP1.0 ROM addresses onto a US1.0 ROM.
- **WRAM & SRAM layouts**: WRAM (`$7E`/`$7F`) and SRAM (`$7EF000`–`$7EF4FF`) layouts are largely shared between JP1.0 and US1.0, though minor differences should still be verified against `usdasm` when targeting US1.0.
- **See also**: `audio.md` for SPC700 `lang SPC700` / `site` details and `65816.md` for FastROM/SlowROM cycle timing.
