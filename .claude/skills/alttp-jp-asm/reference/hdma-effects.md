# HDMA Effects, Polyhedral IRQ & Special Modes

## Load when
- Adding, modifying, or debugging HDMA effects (channels, modes, indirect tables, `HDMAENQ`).
- Working with iris/spotlight transitions, desert prayer, water/dam windowing, or mirror warp warping.
- Touching the polyhedral 3D background IRQ thread, `POLYDRAW`, or the `$7E1F00` direct page.
- Tracing `Module00_Intro`, `Module14_Attract`, `Module0E_07_OverworldMap` (Mode 7), or `Module1A_Credits`.

## Skip when
- Debugging general VBlank DMA, lag frames, or `NMI` shadow-register order (also read `frame.md`).
- Checking general WRAM scratch holes or VRAM sheet compression (also read `memory.md` and `graphics.md`).
- Editing dialogue, item menu, or HUD text layout (also read `interface-text.md`).

## HDMA Channel Allocation & NMI Contract
- **Queue register**: `HDMAENQ` (`$7E009B`, `symbols_wram.asm`) holds the active HDMA channel bitmask. `CACHE_HDMAENQ` (`$7EC229`) saves/restores `$9B` across fullscreen maps (`bank_0A.asm` `$0AB9CD`/`$0ABC95`/`$0AB99C`, `bank_18.asm` `$18BC16`/`$18BD55`).
- **NMI isolation** (`bank_00.asm`): `NMI` forces `INIDISP = #$80` (`$008130`) and `STZ.w HDMAEN` (`$008135`) before any VBlank DMA, then restores `INIDISP` from `INIDISPQ` (`$7E0013`) and `HDMAEN` from `HDMAENQ` (`$9B`) at the end of both `NoIRQThread.IRQ_inactive` (`$008220`–`$008222`) and `SwitchThread` (`$0082C2`–`$0082C4`).
- **Manual disables**: `EnableForceBlank` (`bank_00.asm`, `$00893D`) sets `INIDISP`/`$13 = #$80` and clears both `HDMAEN` (`$008944`) and `$9B` (`$008947`). `Reset` (`$008004`) clears `HDMAEN` (comment: `[USELESS]`). Direct `STZ.w HDMAEN` guards also appear around SPC transfers and transitions (e.g., `LoadUnderworldSongBankIfNeeded`, `bank_02.asm`, `$029AF2`; `IrisSpotlight_close`, `bank_00.asm`, `$00F29E`; `bank_02.asm` `$028453`, `$02C2EE`; `bank_09.asm` `$09F622`; `bank_0A.asm` `$0AE0F7`, `$0AEF2C`; `bank_0C.asm` `$0CEEAC`; `bank_00.asm` `$00EF72`).
- **Channel 0–4 conflict hazard**: `DoNMIUpdates` (`bank_00.asm`, `$0089E0`) uses DMA channels 0–4 (`$0089F2`–`$0089FE`), and `UpdateIRQGFX` (`$009347`) uses channel 0. Channel 5 (`DMA5*`) is unused. **Every vanilla HDMA effect uses only channels 6 and 7** (masks `$40` and `$80`) to avoid clobbering NMI general DMA channels 0–4.

| Effect | Ch | `DMAxMODE` / Target | Addressing & Table | Setup Label & Address | `HDMAENQ` |
|---|---|---|---|---|---|
| Iris / spotlight (close & open) | 6, 7 (enables 7) | `$2641` (`WH0`/`WH1`, 2 regs write once) | Indirect, bank `$00`, `.hdma_table` (`$00F2F6`: two `$F8` 120-line entries → `$1B00`, `$1BF0`) | `bank_00.asm` `IrisSpotlight_close` (`$00F286`) / `IrisSpotlight_open` (`$00F290`) | `$80` (`$00F2EF`) |
| Desert prayer iris | 7 | `$41` → `WH0` (2 regs write once) | Indirect, bank `$00`, `.indirect_table` (`$02C570`: two `$F8` entries → `$1B00`, `$1BF0`) | `bank_02.asm` `CleanUpAndPrepDesertPrayerHDMA` (`$02C51C`) | `$80` (`$02C545`) |
| Mirror warp wave | 6, 7 | Ch 6: `$0D42` (`BG1HOFS`); Ch 7: `$0F42` (`BG2HOFS`) | Indirect, 1 reg write twice; reuses existing table pointers (`$1B00` buffer filled with `$E2`) | `bank_00.asm` `InitializeMirrorHDMA` (`$00FDEE`) | `$C0` (`$00FE5B`) |
| Overworld Mode 7 map | 6, 7 | Ch 6: `$1B42` (`M7A`); Ch 7: `$1E42` (`M7D`) | Indirect, 1 reg write twice; `WorldMapHDMA_ZoomedIn` (`$0ABDE8`), `_ZoomedOut` (`$0ABDE1`), or `_AttractMode` (`$0ABDEF`) | `bank_0A.asm` `WorldMap_SetUpHDMA` (`$0ABCA8`) | `$C0` (`$0ABDB4`) |
| Attract plaque windowing | 6, 7 | Ch 6: `$01` → `WH0`; Ch 7: `$01` → `WH2` | Direct, 2 regs write once; `Attract_WindowingHDMA.table_a` (`$0CF9D2`) / `.table_b` (`$0CF9DF`) | `bank_0C.asm` `Attract_SetUpWindowingHDMA` (`$0CF9EE`) | `$C0` (`$0CEDFA`) |
| Attract conclusion | 7 | Reuses ch 7 mode/port | Indirect, bank `$00`, `WorldMapHDMA_AttractMode` (`$0ABDEF` → `$1B00`, `$1BE0`) | `bank_0A.asm` `Attract_SetUpConclusionHDMA` (`$0ABC52`) | `$80` (`$0ABC66`) |
| Credits parallax scroll | 7 | `$42` → `BG2HOFS` (1 reg write twice) | Indirect, bank `$00`, `.indirect_table` (`$0EE72B` → `$0600`/`$00E2`/`$0602`/`$0604`/`$0606`) | `bank_0E.asm` `Credits_InitializeTheActualCredits` (`$0EE645`, setup `$0EE710`) | `$80` (`$0EE721`) |

- **Note on `CleanUpAndPrepDesertPrayerHDMA`**: contains dead `.unused_hdma_data` (`$02C556`) and `.unused_hdma_props` (`$02C566`) labeled as unused in source comments.
- **Note on `MirrorWarp_FinalizeAndLoadDestination`** (`bank_02.asm`, `$02B186`) and **`Module15_05_PrepTelepathy`** (`bank_02.asm`, `$029C58`): restore `DMA7MODE = #$2641`, fill `$1B00`–`$1CBF` with `#$FF00`, and write `#$80` to `$9B`.
- **BG3 scroll split (IRQ, not HDMA)**: the horizontal scroll split on BG3 is handled by `IRQ` (`bank_00.asm`, `$0082D8`) using `IRQSET` (`$7E0128`), not an HDMA channel (see below).

## Iris / Spotlight & Special HDMA Buffers
- **Shared WRAM table**: `IRIS` (`$7E1B00`, `symbols_wram.asm`) stores per-scanline windowing/scroll words (typically `$01C0` bytes, 224 scanlines × 2 bytes, ending at `$7E1CBF`). `IrisSpotlight_ResetTable` (`bank_00.asm`, `$00F428`) clears `$1B00`–`$1CBF` to `#$FF00` (closed window).
- **Double buffer**: `IRISBUFFER` (`$7F7000`, `$7F7000`–`$7F71BF`, `symbols_wram.asm`) is a staging buffer for iris calculations so updates do not tear mid-frame.
- **`IrisSpotlight_ConfigureTable`** (`bank_00.asm`, `$00F30D`): builds `$01C0` bytes into `IRISBUFFER` (`$7F7000`), centered on Link (`$20`/`$22` minus scroll `$E8`/`$E2`), polls `SLVH`/`STAT78`/`OPVCT` until scanline `>= #$00C0` (`$00F39E`–`$00F3AD`), then copies `$7F7000`–`$7F71BF` to `$1B00`–`$1CBF` (`$00F3B2`–`$00F3BE`) and advances radius `$067C` using `.delta` (`$00F2FD`).
- **`Module0F_SpotlightClose`** (`bank_02.asm`, `$02987D`): updates sprites, dispatches `SUBMODE` (`$11`) via `.submodules` (`$029879`: `PrepExitWithSpotlight`, `Spotlight_ExitToOverworld`), and animates Link.
- **`Module10_SpotlightOpen`** (`bank_02.asm`, `$0299D2`): updates sprites, dispatches `$11` via `.submodules` (`$0299CE`: `Module10_00_OpenIris` `$0299E1` calling `IrisSpotlight_open`, `Spotlight_ExitToOverworld`), then `JML DrawLink`.
- **`AdjustWaterHDMAWindow`** (`bank_00.asm`, `$00F64A`) & **`AdjustWaterHDMAWindow_Horizontal`** (`$00F661`): computes screen-relative rectangular window bounds from `$0680`/`$0682`/`$0684`/`$0686` into `$0670`/`$0674`/`$0676` and populates the `$01C0`-byte table. Source comment at `$00F683` warns `LDY.w #$0000` is `[USELESS] and harmful with the below TAY; the branch will always fail`.
- **`PrepDamFloodHDMA`** (`bank_00.asm`, `$00F735`): fills `$1B00` with `#$FF00` above `$0676` and builds the flood window from `$0680`/`$0682`/`$0686` and `$0670`/`$0674`.
- **`InitializePrayerIris`** (`bank_07.asm`, `$07E9EF`) & **`BuildPrayerHDMATable`** (`bank_07.asm`, `$07EA10`): initializes via `CleanUpAndPrepDesertPrayerHDMA` (`$02C51C`), sets tightness `$067C = #$0026` (per source comment), and builds the vertical/horizontal iris around Link's screen position (`$0674`/`$0676`).
- **Mirror warp helpers** (`bank_00.asm`): `InitializeHDMATable` (`$00FE3E`) seeds `$1B00`–`$1CBF`; `MirrorWarp_BuildAndEnableHDMATable` (`$00FE5E`), `MirrorWarp_BuildWavingHDMATable` (`$00FE64`), and `MirrorWarp_BuildDewavingHDMATable` (ends with `STZ.b $9B` at `$00FF8E`) animate the wave.
- **`OrientLampLightCone`** (`bank_00.asm`, `$00F568`) & **`OrientHorizontalLampCone`** (`$00F601`): **does not use HDMA**. Gated by `$0458` (lamp BG flag, per comment) and skipped during pit recovery (`$11 == #$14`). Computes and clamps BG2 scroll coordinates `$E0`/`$E6` from Link's coordinates/direction (`$20`/`$22`/`$2F`) and doorway flag (`$6C`).

## Polyhedral 3D IRQ Renderer
Used for spinning 3D crystals and Triforce triangles (intro, Triforce room, credits).
- **Cooperative thread model**:
  - `NMI` checks `IRQTHREAD` (`$7E012A`). When nonzero (`$008149`), it jumps to `SwitchThread` (`bank_00.asm`, `$00822D`), which calls `UpdateIRQGFX` (`$009347`), sets `VTIMEL = NMIVTIME` (`$7E00FF`), writes PPU shadows/scroll/`INIDISPQ`/`HDMAENQ` (skipping `MOSAIC`, `BGMODE`, and Mode 7 writes), enters `REP #$30`, exchanges `S` with `POLYSTACKL` (`$7E1F0A`, `$0082C7`–`$0082D1`), pops `B`/`D`/`Y`/`X`/`A`, and `RTI`s into the background thread.
  - When the V-IRQ fires, `IRQ` (`bank_00.asm`, `$0082D8`) pushes `A`/`X`/`Y`/`D`/`B`, checks `IRQTHREAD` (`$012A`), branches to `.polyhedral` (`$00831F`), acknowledges `TIMEUP`, swaps `S` back with `$1F0A`, pops `B`/`D`/`Y`/`X`/`A`, and `RTI`s to the main thread.
  - When `IRQTHREAD == 0`, `IRQ` (`$0082E9`–`$008316`) instead checks `IRQSET` (`$7E0128`, armed by `NoIRQThread` at `VTIMEL = #$38`, `NMITIMEN = #$A1`, `$008216`–`$008218`), waits for HBlank (`HVBJOY` bit 6), writes `$0630`/`$0631` to `BG3HOFS` and zeroes `BG3VOFS`. If `IRQSET` bit 7 is set, it clears `IRQSET` and writes `NMITIMEN = #$81`.
- **Initialization & `$7E1F00` page-zeroing hazard**:
  - `Polyhedral_InitializeThread` (`bank_09.asm`, `$09F7DE`; called from `bank_02.asm` `$0297E5` and `bank_0C.asm` `$0CC335`) writes `#$0000` to `$001F00` and runs `MVN $00, $00` with `X = $1F00`, `Y = $1F02`, `A = #$00FD` (`$09F7E5`–`$09F7F5`). **This zeroes the entire 256-byte `$7E1F00`–`$7E1FFF` page**—never store persistent data there across thread init.
  - Sets `POLYSTACKL` (`$1F0A`) = `#$1F31` (`$09F7F8`–`$09F7FB`) and copies the 13-byte `.registers` frame (`$09F810`–`$09F81C`: `DBR = ^Polyhedral_RunThread`, `D = $1F00`, `Y = 0`, `X = 0`, `A = 0`, `P = $30`, 24-bit `PC = Polyhedral_RunThread`) into `$001F32`–`$001F3E`. This is the only place in the game where `D` is changed from `$0000`.
- **Thread loop**: `Polyhedral_RunThread` (`bank_09.asm`, `$09F81D`) busy-waits while `POLYWAIT` (`$001F00`) is zero or `POLYSPRUP` (`$001F0C`) is nonzero, then calls `Polyhedral_EmptyBitMapBuffer` (`$09FD04`), `Polyhedral_SetShapePointer` (`$09F83D`), `Polyhedral_SetRotationMatrix`, `Polyhedral_OperateRotation`, and `Polyhedral_DrawPolyhedron`, clears `$001F00`, sets `$001F0C = #$FF`, and loops.
- **WRAM map (`$7E1E00`–`$7E1FFF`, `symbols_wram.asm`)**:
  - `$7E1E00`–`$7E1EFF`: cutscene state (`SCENESTEP` `$1E00`, `SCENETIME` `$1E01`, `SCENESTOP` `$1E02`, `SCENEOAMXL`/`H` `$1E08`–`$1E09`). Source comment warns free RAM here is cleared together with neighboring values.
  - `$7E1F00`–`$7E1F0C`: `POLYWAIT` (`$1F00`), `POLYOPAC` (`$1F01`), `POLYZOOM` (`$1F02`), `POLYSHAPE` (`$1F03`: `0` crystal, `1` Triforce triangle), `POLYROTX`/`Y` (`$1F04`–`$1F05`), `POLYOFFH`/`V` (`$1F06`–`$1F07`), `POLYSIZEL`/`H` (`$1F08`–`$1F09`), `POLYSTACKL`/`H` (`$1F0A`–`$1F0B`), `POLYSPRUP` (`$1F0C`).
  - `$7E1F0D`–`$7E1F3E`: `POLYSTACKBOT`–`POLYSTACKTOP` (`$32` bytes total; `$1F32`–`$1F3E` hold the initial RTI frame).
  - `$7E1F3F`–`$7E1FFF`: `POLYVERTS` (`$1F3F`), `POLYFACES` (`$1F40`), `POLYPTRVERTL`/`H` (`$1F41`–`$1F42`), `POLYPTRFACEL`/`H` (`$1F43`–`$1F44`), `POLYSCRAP45`–`POLYSCRAP5F` (`$1F45`–`$1F5F`), and renderer scratch (`$1F60`–`$1FFF`).
- **Framebuffer `POLYDRAW` (`$7EE800`–`$7EEFFF`, `$0800` bytes)**:
  - Cleared via `Polyhedral_EmptyBitMapBuffer` (`bank_09.asm`, `$09FD04`: `MVN $7E, $7E`, `A = #$07FD`).
  - `Polyhedral_FillBigLine` (`bank_09.asm`, `$09FE65`–`$09FE93`) writes `$7E0000,Y` (bitplanes 0–1) and `$7E0010,Y` (bitplanes 2–3), stepping `Y` by `#$0020` (32 bytes = one 8×8 SNES 4bpp tile; `$0800` bytes = 64 tiles).
  - `UpdateIRQGFX` (`bank_00.asm`, `$009347`): when `POLYSPRUP` (`$1F0C`) is nonzero, runs DMA channel 0 (mode `$1801`) to upload all `$0800` bytes from `$7EE800` to VRAM word `$5800` (comment: `VRAM $B000`), then clears `$1F0C`.

## Mode 7, Intro, Attract & Credits
- **Mode 7 World Map GFX**: `WorldMap_Mode7TileGFX` (`bank_18.asm`, `$18C000`) holds `$4000` bytes of raw 8bpp Mode 7 pixel data. `TransferMode7Characters` (`bank_00.asm`, `$00E3D9`) sets `VMAIN = #$80`, `VMADDR = $0000`, and copies all `$4000` bytes into `VMDATAH` (interleaved Mode 7 high bytes).
- **`Module0E_07_OverworldMap`** (`bank_0A.asm`, `$0AB9AF`): dispatches `INTSUB` (`$0200`) across 8 local states (`$0AB9B6`–`$0AB9C4`: `WorldMap_FadeOut`, `_LoadLightWorldMap`, `_LoadDarkWorldMap`, `_LoadSpriteGFX`, `_Brighten`, `_PlayerControl`, `_RestoreGraphics`, `_ExitMap`). `WorldMap_FadeOut` (`$0AB9C7`) caches `$9B` into `CACHE_HDMAENQ` (`$7EC229`); `WorldMap_ExitMap` (`$0ABC73`) restores it. `WorldMap_PlayerControl` (`$0ABB05`) switches zoom tables via `WorldMapHDMA_ZoomPointers` (`$0ABB01`).
- **`Module00_Intro`** (`bank_0C.asm`, `$0CC100`): dispatches `SUBMODE` (`$11`) via `JumpTableLong` (`$0CC119`–`$0CC134`, states `0x00`–`0x09`). Runs `Intro_InitialInitialization`, `Intro_InitializeMemory`, `Intro_InitializeTriforcePolyThread` (twice: `0x02` and `0x08`), `Intro_HandleAllTriforceAnimations`, `Intro_FadeLogoIn`, `Intro_PopSubtitleCard`, and `Intro_TrianglesBeforeAttract`.
- **`Module14_Attract`** (`bank_0C.asm`, `$0CED21`): dispatches on `$22` (not `$11`) across 10 vectors (`$0CED46`–`$0CED58`, `0x00`–`0x09`), ending at `Attract_SkipToFileSelect`. `Attract_Initialize` (`$0CED73`) sets up dual-window HDMA via `Attract_SetUpWindowingHDMA` (`$0CF9EE`).
- **`Module1A_Credits`** (`bank_0E.asm`, `$0EC29E`): dispatches `SUBMODE` (`$11`) across `pool Module1A_Credits.vectors` (`$0EC250`–`$0EC29C`, states `0x00`–`0x26`). States `0x00`–`0x1F` alternate overworld/underworld epilogue load and scroll; `0x20` (`Credits_InitializeTheActualCredits`, `$0EE645`) initializes the polyhedral thread and ch 7 `BG2HOFS` parallax HDMA; `0x26` is `Credits_HangForever`.
