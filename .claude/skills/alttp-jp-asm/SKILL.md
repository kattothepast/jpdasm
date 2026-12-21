---
name: alttp-jp-asm
description: >-
  Routes agents to concise, on-demand reference maps and hardware constraints for
  the ALTTP JP1.0 SNES disassembly (jpdasm-kat). Use when working on ALTTP JP1.0
  ASM, ROM hacking, patching, Asar or Futaba tooling, SNES 65816 or SPC700,
  WRAM, SRAM, VRAM, CGRAM, OAM, sprites, per-sprite AI, ancilla, followers,
  garnishes, overlords, modules, HDMA, collision, binary data formats, or NMI.
---

# ALTTP JP1.0 Disassembly Router

Concise, on-demand index of ownership, entry points, binary formats, per-sprite AI summaries, and shared-resource hazards sourced from `jpdasm-kat` (not a second copy of the disassembly).

## Scope & External Projects

- **ROM version:** All ROM addresses `$008000`–`$1FFFFF` are **JP1.0 LoROM (SlowROM)** (CRC32 `3322EFFC`). US1.0 (`usdasm`) shifts ROM addresses even though WRAM/SRAM largely match.
- **Assemblers:** In **Futaba** (`jpdasm-kat`), never redefine built-in SNES/SPC700 hardware register names (`INIDISP`, `NMITIMEN`, `VMADDR`, `CONTROL`, `KOFF`, etc.). In **Asar** or other assemblers, use `!` defines or raw addresses (`$21xx`/`$42xx`).
- **Optional raw lookup files:** `symbols_wram.asm`, `symbols_sram.asm`, `symbols_apu.asm`, `values.asm`, `resources/*`, `alttp.futaba`, and `binextract.py` live in a `jpdasm-kat` checkout and are **not** bundled here. Grep them only when present in the active workspace.

## Load Protocol

1. Pick only the **1–2 reference files** below that match your task. Each file stands alone.
2. When a `jpdasm-kat` checkout is present, **grep** its canonical lookup files for specific addresses, labels, or IDs instead of reading them whole (`symbols_*.asm` and `values.asm` are reference maps, not `incsrc`d during assembly—the disassembly uses raw addresses):
   - `symbols_wram.asm` (~7k lines) — WRAM symbols and `FREE RAM` / `BIG FREE RAM` holes
   - `symbols_sram.asm` — SRAM save block and `$7EF000` mirror offsets
   - `symbols_apu.asm` — ARAM symbols and SPC700 ports/stack
   - `values.asm` — `FOLLOWER`, `DUNGEON`, `OW`, `SPRITE`, `GARNISH`, `OBJ` ID enums
   - `resources/` — commentary (`sprites.txt`, `memory_usage_ancilla.txt`, `damagetable.asm`, `character_encode.txt`, `music.txt`, `sfx.txt`, `tracker.txt`, `unused.txt`, `palettes.png`)

## Hard Traps (JP1.0 LoROM)

1. **8-bit default:** Reset ends in `SEP #$30`; match `REP`/`SEP` or `PHP`/`PLP` around width changes.
2. **Direct page:** `D` stays `$0000` except the polyhedral IRQ thread (`$1F00`).
3. **Stack:** `$7E0137`–`$7E01FF` (`STACK`); overflow corrupts `SONGBANK` and `ANIMVRAM`.
4. **Scrap:** `SCRAP00`–`SCRAP0F` (`$7E0000`–`$7E000F`) are volatile across calls and NMI.
5. **NMI lag:** Nonzero `LAG` (`$7E0012`) skips bulk DMA updates (stripes, CGRAM, HUD, OAM, sprites, tilemaps) and joypad read.
6. **Volatile VRAM:** Byte range `$8000`–`$87FF` is overwritten every non-lag frame by Link/item/follower DMA.
7. **Shared palettes & CGRAM:** `DOCGRAM` uploads all `$200` bytes from `$7EC500`; `COLROOM` swaps Link between sprite palettes 0 and 7; filters rewrite shared rows.
8. **Persistent SRAM:** `FREESRAM` (`$701E00`) survives sessions; saves require both `SCHKSML` (`$55AA`) and `SAVECKSML` (`$5A5A` sum).

## Reference Index

### Core & Hardware

| Reference | Read when working on | Primary source files |
|---|---|---|
| [cpu.md](reference/cpu.md) | Futaba config, ROM header, 8/16-bit M/X conventions, DP, stack, label rules, Futaba ↔ Asar & JP1.0 ↔ US1.0 | `alttp.futaba`, `main.asm`, `bank_00.asm`, `README.md` |
| [65816.md](reference/65816.md) | Practical SNES 65816 pitfalls: `M`/`X`/hidden `B`, bank wrapping, addressing, frames, `MVN`, SlowROM & mul/div timing | `bank_00.asm`–`bank_1F.asm` |
| [spc700.md](reference/spc700.md) | SPC700 registers/flags, Futaba `lang SPC700` syntax, I/O `$F0`–`$FF`, S-DSP access, `spc.asm` conventions & `Data_Loader` | `spc.asm`, `bank_19.asm`, `symbols_apu.asm` |
| [hardware-futaba.md](reference/hardware-futaba.md) | All 110 Futaba built-in SNES register symbols & quirks, cross-bank `FREE ROM` master index, bank bleeds | `alttp.futaba`, `bank_00.asm`–`bank_1F.asm` |
| [frame.md](reference/frame.md) | Reset, main loop, NMI/IRQ, `LAG`, NMI update flags (`DOSTRIPES`, `DOCGRAM`, `DOHUD`, `DOTMAP`, `DOARBDMA`), joypad | `bank_00.asm` |
| [memory.md](reference/memory.md) | WRAM regions, `SCRAP00`–`SCRAP0F`, named free RAM holes, IRQ-page hazard, `values.asm` sections | `symbols_wram.asm`, `values.asm` |
| [sram.md](reference/sram.md) | Save files/mirrors, `WRAMSAVE`, `SRAMOFF`, `SCHKSML` vs `SAVECKSML`, core inventory/progress (`$7EF340`–`$7EF3DF`), `FREESRAM` | `symbols_sram.asm`, `bank_00.asm`, `bank_0C.asm` |

### World, Graphics & Systems

| Reference | Read when working on | Primary source files |
|---|---|---|
| [modules.md](reference/modules.md) | `$10` module table, shared entries, `Module0E` submodes, cross-bank `JSL` boundaries | `bank_00.asm`, `bank_02.asm`, all module banks |
| [underworld.md](reference/underworld.md) | Dungeon room pointers/bytes, room object drawing, tile types, `Module06`/`Module07` loop | `bank_01.asm`, `bank_02.asm`, `bank_03.asm`, `bank_0A.asm`, `bank_0F.asm`, `bank_1F.asm` |
| [overworld.md](reference/overworld.md) | `Module08`/`Module09` loop, Map32, screen streams, Map16 mutation/pegs, liftables, `OWTRAN` | `bank_02.asm`, `bank_03.asm`, `bank_04.asm`, `bank_0B.asm`, `bank_0C.asm`, `bank_1B.asm` |
| [data-formats.md](reference/data-formats.md) | Dungeon room object/door binary stream, 14-byte room headers, OW parallel property tables, JP1.0 dialogue control codes | `bank_01.asm`, `bank_02.asm`, `bank_04.asm`, `bank_0E.asm`, `bank_1C.asm`, `bank_1F.asm` |
| [graphics.md](reference/graphics.md) | GFX compression/decompression, 3bpp→4bpp, sheet IDs, stripes, `DOARBDMA`, VRAM layout | `bank_00.asm`, `bank_10.asm`–`bank_18.asm` |
| [palettes-oam.md](reference/palettes-oam.md) | CGRAM buffers, palette loaders (`$0AAC`–`$0AB8`, `bank_1B`), filters, `PALSAVE`, OAM regions A–F, flicker | `bank_00.asm`, `bank_0D.asm`, `bank_1B.asm`, `symbols_wram.asm` |
| [hdma-effects.md](reference/hdma-effects.md) | HDMA channel map (6–7), iris/water/prayer effects, polyhedral 3D IRQ renderer, Mode 7/intro/attract/credits | `bank_00.asm`, `bank_09.asm`, `bank_0C.asm`, `bank_0E.asm`, `bank_18.asm` |
| [collision-tags.md](reference/collision-tags.md) | Room tags (`$00`–`$3F`), `COLMAPA`/`B`, Link tile behaviors & tile-act bits, sprite/ancilla tile collision | `bank_01.asm`, `bank_06.asm`, `bank_07.asm`, `bank_08.asm`, `bank_0F.asm` |
| [math-tables.md](reference/math-tables.md) | RNG, `TrigTable`, angle/direction helpers, `DMGTABLE` decompression/lookup, prize packs, secret table | `bank_02.asm`, `bank_03.asm`, `bank_04.asm`, `bank_06.asm`, `bank_0D.asm` |
| [interface-text.md](reference/interface-text.md) | Item menu, dialogue renderer, message bytes, world/dungeon maps, flute, potions/save UI, text encoding | `bank_00.asm`, `bank_0A.asm`, `bank_0D.asm`, `bank_0E.asm`, `bank_18.asm`, `bank_1C.asm` |
| [audio.md](reference/audio.md) | CPU audio queues, `spc.asm` transfer/site, samples, SFX, song banks, ARAM | `bank_00.asm`, `bank_19.asm`, `spc.asm`, `bank_1A.asm`, `bank_1B.asm`, `symbols_apu.asm` |

### Actors & Per-Sprite AI

| Reference | Read when working on | Primary source files |
|---|---|---|
| [link.md](reference/link.md) | Link state machine, controls, items, cape/bunny/conveyors, pose & animation tables | `bank_07.asm`, `bank_0D.asm` |
| [sprites.md](reference/sprites.md) | Sprite engine, dispatch tables, ID-to-bank ranges, cross-bank motion API | `bank_05.asm`, `bank_06.asm`, `bank_0D.asm`, `bank_1A.asm`, `bank_1D.asm`, `bank_1E.asm` |
| [ancilla.md](reference/ancilla.md) | Projectiles, bombs, boomerang, item receipt, ancilla quota & hookshot cancel | `bank_08.asm`, `bank_09.asm`, `bank_1C.asm` |
| [entities-aux.md](reference/entities-aux.md) | Followers (`$01`–`$0E`), garnishes (30 slots `$00`–`$1D`), overlords & outdoor `$F3`/`$F4` | `bank_09.asm`, `symbols_wram.asm`, `values.asm` |
| [sprites-00-27.md](reference/sprites-00-27.md) | Per-sprite AI notes for sprite IDs `$00`–`$27` (incl. `$03` `NULL`) | `bank_05.asm`, `bank_06.asm`, `bank_1A.asm`, `bank_1D.asm` |
| [sprites-28-4F.md](reference/sprites-28-4F.md) | Per-sprite AI notes for sprite IDs `$28`–`$4F` | `bank_05.asm`, `bank_06.asm`, `bank_0D.asm`, `bank_1A.asm`, `bank_1D.asm` |
| [sprites-50-78.md](reference/sprites-50-78.md) | Per-sprite AI notes for sprite IDs `$50`–`$78` | `bank_05.asm`, `bank_06.asm`, `bank_1D.asm` |
| [sprites-79-9F.md](reference/sprites-79-9F.md) | Per-sprite AI notes for sprite IDs `$79`–`$9F` | `bank_1E.asm` |
| [sprites-A0-C8.md](reference/sprites-A0-C8.md) | Per-sprite AI notes for sprite IDs `$A0`–`$C8` | `bank_1D.asm`, `bank_1E.asm` |
| [sprites-C9-F2.md](reference/sprites-C9-F2.md) | Per-sprite AI notes for sprite IDs `$C9`–`$F2` (plus `$F3`–`$FF` note) | `bank_05.asm`, `bank_06.asm`, `bank_1A.asm`, `bank_1D.asm`, `bank_1E.asm` |

## Writing Contract (for maintaining `reference/`)

- Start every file with an H1 `# Title`, then `## Load when` / `## Skip when`.
- Keep references one level deep and independently usable (mention siblings only as optional "also read if…").
- Target ≤ 350 lines (dense, no padding).
- Use `jpdasm-kat`'s exact names.
- Cite `file` + label + `$AAAAAA`; if a source comment is the evidence, say so.
- Do not invent palette mappings, free space, or opcodes not present in the file you read.
- Do not paste instruction listings, data tables, message text, or song bytes.
- Leave a claim out if you cannot verify it in source; preserve existing `TODO` / uncertain markers.
