# Agent Guide — jpdasm-kat

Full disassembly of *The Legend of Zelda: A Link to the Past* **JP1.0** (**SlowROM LoROM**, `$008000`–`$1FFFFF`, 1 MB, CRC32 `3322EFFC`, MD5 `03A63945398191337E896E5771F77173`).

- Upstream fork: `kattothepast/jpdasm` (disassembly by kan/spannerisms).
- Line prefix convention: `|AAAAAA|` marks the 24-bit SlowROM address (APU lines include `:SSSS` for the 16-bit SPC address).

## Build & Binaries

Raw binary assets (`bin/gfx/`, `bin/brr/`) are omitted from git. Place a JP1.0 ROM named `alttp.sfc` in the repository root and extract them first:

```sh
python binextract.py
# or: make binfiles
```

Assemble with **Futaba** (see [alttp.futaba](alttp.futaba) and [Makefile](Makefile)):

```sh
futaba build alttp.futaba
# or: make   (runs `futaba build alttp.futaba -1` after `binfiles`)
```

- Entry: [main.asm](main.asm) (`incsrc`s `bank_00.asm`–`bank_1F.asm`).
- Output: `alttp_reasm.sfc` (diffed against `alttp.sfc`, checked against CRC32 `3322EFFC`).
- `alttp.futaba` uses `autofill = false`, `checksum = false`, `overflow = error`, `tokens = aggressive`.

## Load Protocol

- Use the `alttp-jp-asm` skill: open [.claude/skills/alttp-jp-asm/SKILL.md](.claude/skills/alttp-jp-asm/SKILL.md) first, then read only the **1–2** `reference/` files needed for your task.
- **Grep, don't read whole** the canonical lookup files (they are reference maps, not `incsrc`'d during assembly):
  - [symbols_wram.asm](symbols_wram.asm) — WRAM symbols and free RAM holes
  - [symbols_sram.asm](symbols_sram.asm) — SRAM save block and `$7EF000` mirror offsets
  - [symbols_apu.asm](symbols_apu.asm) — ARAM symbols and SPC700 ports/stack
  - [values.asm](values.asm) — entity, dungeon, overworld, and sprite ID enums
- Do not redefine Futaba's built-in PPU/APU register names (`INIDISP`, `NMITIMEN`, `VMADDR`, etc.).

## Hard Traps

Details live in `.claude/skills/alttp-jp-asm/reference/`.

1. **8-bit default:** Reset ends in `SEP #$30`; match `REP`/`SEP` or `PHP`/`PLP` around width changes.
2. **Direct page:** `D` stays `$0000` except the polyhedral IRQ thread (`$1F00`).
3. **Stack:** `$7E0137`–`$7E01FF` (`STACK`); overflow corrupts `SONGBANK` and `ANIMVRAM`.
4. **Scrap:** `SCRAP00`–`SCRAP0F` (`$7E0000`–`$7E000F`) are volatile across calls and NMI.
5. **NMI lag:** Nonzero `LAG` (`$7E0012`) skips bulk DMA updates (stripes, CGRAM, HUD, OAM, sprites, tilemaps) and joypad read.
6. **Volatile VRAM:** Byte range `$8000`–`$87FF` is overwritten every non-lag frame by Link/item/follower DMA.
7. **Shared palettes & CGRAM:** `DOCGRAM` uploads all `$200` bytes from `$7EC500`; `COLROOM` swaps Link between sprite palettes 0 and 7; filters rewrite shared rows.
8. **Persistent SRAM:** `FREESRAM` (`$701E00`) survives sessions; saves require both `SCHKSML` (`$55AA`) and `SAVECKSML` (`$5A5A` sum).

## Sibling Repositories

- `../alttpr-baserom` — Futaba randomizer baserom; FastROM `$80`–`$9F` hooks map to SlowROM `$00`–`$1F` here (e.g. `$808056` → `$008056`).
- `../alttpr-python` — Python randomizer / seed generator.
- `../bizhawk-mcp/mcp` — BizHawk MCP server for emulator verification.
