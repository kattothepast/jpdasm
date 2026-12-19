# Frame Loop, NMI & IRQ

## Load when
- Tracing boot flow, `MainGameLoop`, lag-frame behavior, or `NMI`/`IRQ` timing.
- Triggering or debugging VRAM/CGRAM/OAM/HUD/stripe DMAs during VBlank.
- Reading joypad mirrors, calling `JumpTableLocal`/`JumpTableLong`, or interacting with the polyhedral/BG3-scroll IRQ.

## Skip when
- Looking up Futaba config, ROM checksums, CPU M/X/D/S rules, or disassembly syntax (also read `cpu.md`).
- Looking up WRAM layout, scratch RAM, or free RAM holes (also read `memory.md`).
- Inspecting OAM buffer packing details or palette filter internals (also read `palettes-oam.md`).

## Boot & Main Loop Flow
All routines below are in `bank_00.asm`:
1. **`Reset` (`$008000`)**: Disables interrupts, clears `NMITIMEN`/`HDMAEN`/`MDMAEN`/`APUIO0`–`APUIO3`, enables force blank (`INIDISP = #$80`), enters native mode (`$00801B`), sets `D = $0000`, `S = $01FF`, `SEP #$30`, calls `LoadIntroSongBank` (`$008901`) and `InitializeMemoryAndSRAM` (`$0087C0`), then writes `NMITIMEN = #$81` (`$00802F`–`$008031`, enabling NMI and auto-joypad read). Falls into `MainGameLoop`.
2. **`MainGameLoop` (`$008034`)**:
   - Waits while `LAG` (`$7E0012`) is zero (`$008034`–`$008036`).
   - Executes `CLI` (`$008038`) to enable IRQs.
   - Branches unconditionally over `.frame_step` to `.do_frame` (`$008039`).
3. **Skipped debug frame-step (`.frame_step`, `$00803B`–`$00804F`)**: Unreachable behind the `BRA`. Would check `JOY1BNEW` (`$7E00F6`) bit `$20` (L) to increment `SKIPFRAME` (`$7E0FD7`), bit `$10` (R) to run `.do_frame`, and bit `$01` of `SKIPFRAME` to jump to `.skip_frame` (per `symbols_wram.asm` comment).
4. **`.do_frame` (`$008051`)**:
   - Increments `FRAME` (`$7E001A` — counts non-lag frames only, per `symbols_wram.asm`).
   - Calls `ClearOAMBuffer` (`$00841E`, sets all OAM Y coordinates to `#$F0`).
   - Calls `JSL RunModule` (`$0080B5`), which indexes `MODE` (`$7E0010`) into `RunModule.low`/`.high`/`.bank` (`$008061`–`$0080B4`), writes the 24-bit target to `$03`–`$05`, and executes `JML.w [$0003]`.
5. **`.skip_frame` (`$00805A`)**:
   - Calls `PrepareOAMForTransfer` (`$0085FC`).
   - Clears `LAG` (`$7E0012`) via `STZ.b $12` (`$00805D`), signaling `NMI` that the main frame finished and bulk updates are allowed.
   - Branches back to `MainGameLoop` (`$00805F`).

## `NMI` Contract (`bank_00.asm`, `$0080C9`)
- **Prologue**: `SEI`, `REP #$30`, pushes `A`/`X`/`Y`/`D`/`B`, forces `D = $0000` (`$0080D1`–`$0080D4`), sets `DBR = PBR = $00` (`PHK`/`PLB`), switches to `SEP #$30`.
- **Mandatory `RDNMI` read** (`$0080D9`): Reads `RDNMI` to acknowledge the interrupt (source comment: "This must be read during NMI, or else you will be arrested.").

### Always Runs (Normal & Lag Frames)
1. **APU I/O queues** (`$0080DC`–`$00812F`):
   - `SONG` (`$7E012C`) -> `APUIO0`: if nonzero and `!= LASTAPU0` (`$7E0133`), writes `APUIO0` and `LASTAPU0`, stores to `LASTSONG` (`$7E0130`) when `< #$F2` (`#$F2` = half volume per comment), and clears `SONG`. If `SONG == 0` and `APUIO0 == LASTAPU0`, clears `APUIO0`.
   - `SFX1` (`$7E012D`) -> `APUIO1`: if nonzero, writes `LASTSFX1` (`$7E0131`) and `APUIO1`, then clears `SFX1`. If zero and `APUIO1 == LASTSFX1`, clears `APUIO1`.
   - `SFX2` (`$7E012E`) -> `APUIO2` and `SFX3` (`$7E012F`) -> `APUIO3`: unconditionally written, then cleared.
2. **Force-blank & HDMA disable** (`$008130`–`$008135`): Writes `INIDISP = #$80` and `HDMAEN = #$00`.
3. **Thread branch** (`.lag_frame`, `$008144`): If `IRQTHREAD` (`$7E012A`) is nonzero, jumps to `SwitchThread` (`$00822D`); otherwise falls into `NoIRQThread` (`$00814C`).
4. **PPU shadow registers** (written in both `NoIRQThread` and `SwitchThread`):
   - Windows & color math: `W12SELQ`–`CGADSUBQ` (`$7E0096`–`$7E009A`) -> `W12SEL`–`CGADSUB`; `COLDATAR`/`COLDATAG`/`COLDATAB` (`$7E009C`–`$7E009E`) -> three successive writes to `COLDATA` (channel-select top bits are **not** OR'd in, per `symbols_wram.asm`).
   - Layer masks: `TMQ`/`TSQ`/`TMWQ`/`TSWQ` (`$7E001C`–`$7E001F`) -> `TM`/`TS`/`TMW`/`TSW`.
   - Scroll registers (16-bit write-twice): `BG1HOFSQL`/`H` (`$7E0120`–`$7E0121`), `BG1VOFSQL`/`H` (`$7E0124`–`$7E0125`), `BG2HOFSQL`/`H` (`$7E011E`–`$7E011F`), `BG2VOFSQL`/`H` (`$7E0122`–`$7E0123`), `BG3HOFSQL`/`H` (`$7E00E4`–`$7E00E5`), `BG3VOFSQL`/`H` (`$7E00EA`–`$7E00EB`).
5. **Path-specific tail**:
   - `NoIRQThread` only (`$0081CC`–`$00821A`): Writes `MOSAICQ` (`$7E0095`) -> `MOSAIC` and `BGMODEQ` (`$7E0094`) -> `BGMODE`; if `(BGMODEQ & #$07) == 7`, clears `M7B`/`M7C` and writes `M7XQL`/`H` (`$7E0638`–`$7E0639`) and `M7YQL`/`H` (`$7E063A`–`$7E063B`). Then, if `IRQSET` (`$7E0128`) is nonzero, reads `TIMEUP`, sets `VTIMEL = #$38`, `VTIMEH = $00`, `HTIMEL`/`H = $00`, and writes `NMITIMEN = #$A1`.
   - `SwitchThread` only (`$00822D`–`$00823C`): Calls `UpdateIRQGFX` (`$009347`), sets `VTIMEL = NMIVTIME` (`$7E00FF`), `VTIMEH = $00`, and writes `NMITIMEN = #$A1`. **Does not** write `MOSAIC`, `BGMODE`, or Mode 7 registers.
6. **Restore display & HDMA**: Writes `INIDISP = INIDISPQ` (`$7E0013`) and `HDMAEN = HDMAENQ` (`$7E009B`) (`$00821B`–`$008224` in `NoIRQThread`, `$0082BD`–`$0082C6` in `SwitchThread`), then restores registers (`REP #$30`, `PLB`/`PLD`/`PLY`/`PLX`/`PLA`) and `RTI` (`SwitchThread` swaps `S` with `$1F0A` first).

### Non-Lag Frame Only (Skipped on Lag)
When `LAG` (`$7E0012`) is zero (`$008138`–`$008143`), `NMI`:
1. Increments `LAG` (`$00813C`) so `MainGameLoop` can resume.
2. Calls `DoNMIUpdates` (`$0089E0`): dynamic sprite/animated-tile VRAM DMAs, HUD DMA, CGRAM DMA, OAM DMA, stripe transfers, incremental VRAM upload, arbitrary DMA chunks, and tilemap/CHR vector dispatch.
3. Calls `ReadJoypad` (`$0083D1`).

When `LAG` is nonzero, `NMI` skips all three steps and jumps directly to `.lag_frame` (`$008144`).

## Force-Blank, HDMA Window & DMA Channels
- Force blank (`INIDISP = #$80`) and HDMA disable (`HDMAEN = #$00`) stay active from `$008130` until `$00821B` (`NoIRQThread`) or `$0082BD` (`SwitchThread`), keeping all NMI general DMA transfers safely isolated from HDMA and active scan.
- DMA channels used during `DoNMIUpdates` (`$0089E0`) and `UpdateIRQGFX` (`$009347`):
  - **Dynamic sprite & animated-tile DMAs** (`.do_sprite_updates`, `$0089EF`, gated by `SKIPOAM == 0`): channels 0–4, mode `$1801` (word to `VMDATA`). Transfers Link/aux (ch 0–2), sword/shield/item/rupee/push-block (ch 0–4), follower/item-get (ch 0–2), "swagduck" if `$0AF4 != 0` (ch 0), and `$0400` bytes of animated tiles to `ANIMVRAML`/`H` (`$7E0134`, ch 0).
  - **HUD** (`DOHUD`, `$008B67`): channel 0, `$014A` bytes from `HUD` (`$7EC700`) to `HUDLOC` (`$7E0219`). Note: does **not** rewrite `DMA0MODE`; relies on `$1801` set by `.do_sprite_updates` (or prior state if `SKIPOAM != 0`).
  - **CGRAM** (`DOCGRAM`, `$008B87`): channel 1, mode `$2200`, `$0200` bytes from `PAL_HUD0` (`$7EC500`) to `CGADD = $00`.
  - **OAM attribute table** (`$008BB0`): channel 0, mode `$0400`, `$0220` bytes from `OAMQL` (`$7E0800`) to `OAMADDR = $0000`. Runs **unconditionally** on every non-lag frame, even when `SKIPOAM != 0`.
  - **Stripes** (`DOSTRIPES`, `HandleStripes14` `$0092A1`): channel 1 (`MDMAEN = #$02`).
  - **Incremental VRAM upload** (`UPINCVH`, `$008BF3`): channel 0, mode `$1801`, `$0200` bytes from bank `$7F` + `UPINCBL`/`H` (`$7E0118`) to `VMADDH = UPINCVH`. Note: does not write `VMADDL`.
  - **Arbitrary DMA chunks** (`DOARBDMA`, `$008C22`): channel 1, mode `$1801`, reads from `ROOMSTRIPES` (`$7E1100`).
  - **Tilemap/CHR vectors** (`DOTMAP`, `$008C75`): e.g., `NMI_UploadTilemap` (`$008CB0`) and `NMI_RunTilemapUpdateDMA` (`$008FC9`) use channel 0 (`$1801`).
  - **Polyhedral bitmap** (`UpdateIRQGFX`, `$009347`): channel 0, mode `$1801`, `$0800` bytes from `$7EE800` to VRAM word address `$5800` (comment: `VRAM $B000`) when `POLYSPRUP` (`$7E1F0C`) is nonzero; clears `$1F0C`.

## NMI Update Flags & Control Symbols
| Symbol | Address | Purpose | Clearing behavior |
| --- | --- | --- | --- |
| `DOSTRIPES` | `$7E0014` | 1-based index into `StripesSource` (`$00937B`, 9 entries) run by `HandleStripes14` (`$0092A1`). If `== #$01`, also clears `$1000`–`$1001` (`GFXSTRIPES`). | Cleared at `$008BF1`. |
| `DOCGRAM` | `$7E0015` | Nonzero uploads `$0200` bytes from `PAL_HUD0` (`$7EC500`) to CGRAM. | Cleared at `$008BAE` by a **16-bit** `STZ.b $15` (under `REP #$20`), unconditionally clearing both `$15` and `$16`. |
| `DOHUD` | `$7E0016` | Nonzero uploads `$014A` bytes from `HUD` (`$7EC700`) to `HUDLOC` (`$7E0219`). | Cleared alongside `DOCGRAM` by the 16-bit `STZ.b $15` at `$008BAE`. |
| `DOTMAP` | `$7E0017` | Index `$00`–`$18` into `DoNMIUpdates.vectors` (`$008C7E`–`$008CAE`; `$00` = `NMI_NoTileUpdates`, `$06` = `NMI_TilemapNothing`). | Cleared at `$008C79` **before** `JMP.w (.vectors,X)`. |
| `DOARBDMA` | `$7E0018` | Nonzero streams VRAM chunks from `ROOMSTRIPES` (`$7E1100`) until `$FFFF` (per chunk: 2-byte VRAM addr, 1-byte `VMAIN`, 1-byte size, data). | Cleared at `$008C70`; also clears `SKIPOAM` at `$008C72`. |
| `UPINCVH` | `$7E0019` | Nonzero sets `VMADDH` and uploads `$0200` bytes from `$7F:<UPINCBL>`. | Cleared at `$008C1E`. |
| `SKIPOAM` | `$7E0710` | Nonzero skips dynamic sprite/animated-tile VRAM DMAs (`.do_sprite_updates`), **not** the `$0220`-byte OAM DMA. `SKIPOAMH` (`$7E0711`) is unused. | Not cleared unconditionally; cleared by `DOARBDMA` (`$008C72`) and multiple `DOTMAP` handlers (e.g., `NMI_UploadTilemap` `$008CE0`, `NMI_RunTilemapUpdateDMA` `$008FEF`). |

## `IRQ` Handler & Polyhedral / BG3-Scroll Thread
- **`IRQ` (`bank_00.asm`, `$0082D8`)**: `SEI`, `REP #$30`, pushes `A`/`X`/`Y`/`D`/`B`, sets `DBR = $00` (`PHK`/`PLB`), switches to `SEP #$30`. Does **not** reset `D` to `$0000`.
- **Polyhedral / credits thread (`IRQTHREAD` `$7E012A` != 0 -> `.polyhedral`, `$00831F`)**:
  - Reads `TIMEUP` to acknowledge the IRQ, switches to `REP #$30`, swaps `S` with `POLYSTACKL` (`$7E1F0A`), pops the main thread's `B`/`D`/`Y`/`X`/`A`, and `RTI`s.
  - Paired with `SwitchThread` (`$00822D`): at the end of `NMI`, when `IRQTHREAD != 0`, `SwitchThread` updates polyhedral VRAM (`UpdateIRQGFX`), arms a V-IRQ at `VTIMEL = NMIVTIME` (`$7E00FF`) via `NMITIMEN = #$A1`, writes PPU shadows/scroll/`INIDISPQ`/`HDMAENQ`, swaps `S` with `$1F0A`, and `RTI`s into the background thread (`bank_09.asm` `Polyhedral_RunThread`, `$09F81D`, running with `D = $1F00`). When the V-IRQ fires, `IRQ.polyhedral` switches back.
- **BG3 horizontal-scroll IRQ (`IRQTHREAD == 0`, `$0082E9`–`$008316`)**:
  - Reads `TIMEUP` (branches to `.exit` `$008317` if bit 7 is clear), checks `IRQSET` (`$7E0128`, exits if zero).
  - Waits for HBlank via `BIT.w HVBJOY` / `BVC .wait_for_hblank` (`$0082F3`).
  - Writes `CREDITBG3`/`H` (`$7E0630`–`$7E0631`) to `BG3HOFS` and clears `BG3VOFS` (both bytes).
  - If `IRQSET` bit 7 is set (`$80`–`$FF`), clears `IRQSET` and writes `NMITIMEN = #$81` (disables IRQ). Per `symbols_wram.asm`: `$00` = don't update, `$01`–`$7F` = enable IRQ, `$80`–`$FF` = disable IRQ. Armed each frame by `NoIRQThread` (`$008200`–`$00821A`) at `VTIMEL = #$38`, `HTIME = $0000`.

## Shared Jump-Table Helpers (`bank_00.asm`)
- Both helpers are invoked with `JSL`, with the vector table placed immediately after the `JSL` instruction (they pull the 3-byte return address and increment by 1 because `JSL` pushes `PC - 1`).
- **Entry/exit contract**: Caller must enter with 8-bit `M`/`X` (both store/pull a 1-byte `Y`, widen via `REP #$30`, mask `A` with `#$00FF`, and restore `SEP #$30` before `JML.w [$0000]`). `Y` is preserved; `A` and scratch bytes are clobbered.
- **`JumpTableLocal` (`$008781`)**: 16-bit vectors (`2 * A` offset) in the caller's bank. Saves `Y` in `$03`, places return pointer in `$00`–`$02`, overwrites `$00`–`$01` with the 16-bit target while keeping the caller's bank byte in `$02`.
- **`JumpTableLong` (`$00879C`)**: 24-bit vectors (`3 * A` offset). Saves `Y` in `$05`, places return pointer in `$02`–`$04`, loads the full 24-bit target into `$00`–`$02`. Uses `ASL A` + `ADC.b $03` (`$0087A8`–`$0087A9`) without `CLC` (carry is always 0 after `AND.w #$00FF` and `ASL A`).

## Joypad Polling (`ReadJoypad`, `bank_00.asm`, `$0083D1`)
- Called once per non-lag frame from `NMI` (`$008141`) after `DoNMIUpdates`. Does not poll `HVBJOY` bit 0 for auto-read completion.
- Clears `JOYPAD` (`$0083D1`), reads `JOY1L` and `JOY1H` into `$00`–`$01`, and updates WRAM mirrors (bit layout per `symbols_wram.asm`: `JOY#A = BYsSudlr`, `JOY#B = AXLR....`):
  - `JOY1AALL` (`$7E00F0`, from `JOY1H`) / `JOY1BALL` (`$7E00F2`, from `JOY1L`): currently held buttons.
  - `JOY1ANEW` (`$7E00F4`) / `JOY1BNEW` (`$7E00F6`): newly pressed this frame (`(ALL ^ OLD) & ALL`).
  - `JOY1AOLD` (`$7E00F8`) / `JOY1BOLD` (`$7E00FA`): previous frame's held buttons.
- Returns at `#Player2JoypadReturn:` (`$0083F8`). Player 2 polling (`$0083F9`–`$00841D`, targeting `JOY2AALL` `$F1`, `JOY2BALL` `$F3`, `JOY2ANEW` `$F5`, `JOY2BNEW` `$F7`, `JOY2AOLD` `$F9`, `JOY2BOLD` `$FB`) is unreachable after that `RTS`.
- Because `ReadJoypad` is skipped on lag frames, `JOY1*` mirrors remain unchanged until `MainGameLoop` clears `LAG`.
