# Graphics, Compression, DMA, and VRAM

## Load when
- Modifying tile sheets, `GFXSheetPointers`, compressed graphics, or 3bpp-to-4bpp conversion.
- Scheduling VRAM uploads via `DoNMIUpdates`, `DOSTRIPES`, `DOHUD`, `DOTMAP`, `DOARBDMA`, or `UPINCVH`.
- Checking VRAM word vs byte addresses, WRAM 4bpp graphics caches, or NMI DMA channel usage.

## Skip when
- Editing only palettes/CGRAM or OAM sprite slots (also read `palettes-oam.md` if mixing graphics with OAM/palette hooks).
- Editing gameplay logic, physics, or audio without touching VRAM/DMA transfers.

---

## ROM Graphics Storage (Banks 10–18)

Binary `.3bpp` and `.4bpp` files under `bin/gfx/` are extracted locally and gitignored (`.gitignore` excludes `bin/gfx/*.3bpp`, `bin/gfx/*.4bpp`). Compressed sheets are stored inline as `db`/`dw` streams in assembly. Note: source comments in `bank_00.asm` and `bank_11.asm` use raw WRAM addresses (e.g., `$14`, `$0710`) rather than `symbols_wram.asm` names.

| Bank | File | Contents & Address Notes |
|---|---|---|
| `$10` | `bank_10.asm` | Raw 4bpp `LinkGraphics` (`$108000`, `bin/gfx/link.4bpp`); raw 3bpp `GFX_73` (`$10F000`), `GFX_74` (`$10F600`), `GFX_75` (`$10FC00`). |
| `$11` | `bank_11.asm` | `org $118200` (`$200` bytes bleed from `GFX_75` in bank `$10`, per header comment). Raw 3bpp `GFX_76` (`$118200`)–`GFX_7E` (`$11B200`), `$600` bytes each. Compressed sheets begin at `GFX_00` (`$11B800`) through `GFX_10`. |
| `$12` | `bank_12.asm` | Compressed sheets `GFX_11`–`GFX_2B` (plus trailing bytes of `GFX_10` at bank start). |
| `$13` | `bank_13.asm` | Compressed sheets `GFX_2C`–`GFX_47`. |
| `$14` | `bank_14.asm` | Compressed sheets `GFX_48`–`GFX_70` (`GFX_61`–`GFX_70` are tiny zero-filled `EXT Repeat byte` sheets), `GFX_7F`–`GFX_80`. |
| `$15` | `bank_15.asm` | Compressed sheets `GFX_81`–`GFX_99`. |
| `$16` | `bank_16.asm` | Compressed sheets `GFX_9A`–`GFX_B5`. |
| `$17` | `bank_17.asm` | Compressed sheets `GFX_B6`–`GFX_D0`. |
| `$18` | `bank_18.asm` | Compressed sheets `GFX_D1`–`GFX_DE` ending at `$18BAE0` (`GFX_71` aliases `GFX_DD` at `$18AE3E`; `GFX_72` aliases `GFX_DE` at `$18B47F`). Followed by `NULL_18BAE1` (`$11F` bytes free ROM, per comment), underworld map code/`DungeonMap_BG3Tilemap`, and `WorldMap_Mode7TileGFX` (`$18C000`). |

---

## Sheet Pointer Table & Decompressor

### `GFXSheetPointers` (`bank_00.asm`, `$00CFC0`)
Split into six parallel byte tables indexed by sheet ID (background sheets `GFX_00`–`GFX_72`, sprite sheets `GFX_73`–`GFX_DE` indexed `$00`–`$6B`):
- `.background_bank` (`$00CFC0`), `.sprite_bank` (`$00D033`)
- `.background_high` (`$00D09F`), `.sprite_high` (`$00D112`)
- `.background_low` (`$00D17E`), `.sprite_low` (`$00D1F1`)

### Entry Points (`bank_00.asm`)
All write the 24-bit source pointer into `$C8`–`$CA` and output pointer into `$00`–`$02` (also copying bank to `$05`), taking sheet index in `Y`:
- `Decompress_sprite_high` (`$00E79C`): decompresses sprite sheet to `$7F4600`.
- `#Decompress_sprite_low` (`$00E7A6`): decompresses sprite sheet to `$7F4000` (`DECOMPB`).
- `Decompress_sprite_arbitrary` (`$00E7B2`): caller supplies destination `$00`–`$02`.
- `Decompress_background_low` (`$00E7C3`): decompresses background sheet to `$7F4000` (`DECOMPB`).
- `Decompress_background_arbitrary_bank` (`$00E7CB`) / `Decompress_background_arbitrary` (`$00E7CF`): caller supplies destination bank (in `A`) or full `$00`–`$02`.

### `Decompress` (`bank_00.asm`, `$00E7DE`)
Reads from `[$C8]` via `GetNextByte` (`$00E883`), which handles LoROM bank wrap (`$FFFF` -> `$8000` in bank `$CA + 1`).
- **Terminator**: command byte `$FF` stops decompression (`$00E7E6`).
- **Normal header** (`$00`–`$DF`): `cccL LLLL` — `ccc` is the 3-bit command, `count = LLLLL + 1` (1–32 bytes).
- **Extended header** (`$E0`–`$FE`): `111c ccll` followed by `llll llll` — `ccc` is the 3-bit command, `count = ((ll << 8) | llllllll) + 1` (1–1024 bytes).

| `ccc` | Command Prefix | Label (`bank_00.asm`) | Behavior (verified from code & `bank_11.asm`/`bank_18.asm` comments) |
|---|---|---|---|
| `000` | `$00` | `.raw_copy` (`$00E82F`) | Copy `count` literal bytes ("Raw block"). |
| `001` | `$20` | `.repeating_byte` (`$00E83E`) | Read 1 byte; write it `count` times ("Repeat byte"). |
| `010` | `$40` | `.repeating_word` (`$00E84B`) | Read 2 bytes; write them alternating until `count` total bytes ("Repeat word"). |
| `011` | `$60` | `.incremental` (`$00E821`) | Read 1 byte; write `count` bytes, incrementing by 1 each byte ("Increment fill"). |
| `1xx` | `$80`–`$C0` | `.copy_past` (`$00E865`) | Read 16-bit little-endian offset; copy `count` bytes from that offset relative to output base `[$00]` ("Copy past"). `BMI` at `$00E819` routes all `ccc >= 4` here. |

---

## 3bpp-to-4bpp Conversion

Both routines in `bank_00.asm` convert 24-byte 3bpp tiles (16 bytes planes 0/1 via `[$00]`, 8 bytes plane 2 via `[$03]`) into 32-byte 4bpp tiles written to `$7E9000,X` (planes 0/1) and `$7E9010,X` (planes 2/3). Caller passes `A` = source low 16-bit address, `X` = offset from `$7E9000`, `Y` = tile count. Per source comments, the top labels are unused; callers enter at `.arbitrary`.

- `Do3bppToWRAM4bpp_LeftPal` (`$00D60B`, default `Y=8`) / `.arbitrary` (`$00D60E`): sets plane 3 to `$00` (maps 3bpp colors `0`–`7` to palette indices `0`–`7`, left half). Advances source linearly by `$18` bytes per tile.
- `Do3bppToWRAM4bpp_RightPal` (`$00D659`, default `Y=6`) / `.arbitrary` (`$00D65C`): sets plane 3 to `plane0 | plane1 | plane2` (keeps index `0` transparent; maps `1`–`7` to `9`–`15`, right half). When `($03 & #$0078) == 0` after a tile, adds `$0180` to skip a tile row.

---

## Sheet IDs & WRAM Graphics Caches

From `symbols_wram.asm`:
- **Requested sheets**: `MAINGFX` (`$7E0AA0`), `BGSET1` (`$7E0AA1`), `BGSET2` (`$7E0AA2`), `SPRSET1` (`$7E0AA3`), `SPRSET2` (`$7E0AA4`).
- **Temporary override**: `GFXSTEAL` (`$7E0AAA`) — temporarily selects different graphics (e.g., medallion spells, per comment).
- **Loaded sheet cache** (compared against to detect sheet changes): `LASTBGSET0`–`LASTBGSET3` (`$7EC2F8`–`$7EC2FB`), `LASTSPRSET0`–`LASTSPRSET3` (`$7EC2FC`–`$7EC2FF`).
- **Decompression scratch buffers**: `DECOMP` (`$7E6000`), `DECOMPB` (`$7F4000`, followed by `UNUSED_7F5000` free RAM comment).
- **Decompressed 4bpp caches** (`$7E9000`–`$7EBFFF`, `symbols_wram.asm`):
  - `GFX_SWORD` (`$7E9000`), `GFX_SHIELD` (`$7E9300`), `GFX_ROD` (`$7E9480`), `GFX_HAMMER` (`$7E9640`), `GFX_BOW` (`$7E9800`), `GFX_SHOVEL` (`$7E98C0`), `GFX_ZZZ` (`$7E99C0`), `GFX_QUAVER` (`$7E9A20`), `GFX_POWDER` (`$7E9A80`), `GFX_HOOK` (`$7E9AC0`), `GFX_NET` (`$7E9BC0`), `GFX_CANE` (`$7E9F40`), `GFX_BOOK` (`$7EA100`), `GFX_NULL` (`$7EA180`), `GFX_BLOCK` (`$7EA480`), `GFX_TILEF1` (`$7EA680`), `GFX_TILEF2` (`$7EAA80`), `GFX_TILEF3` (`$7EAE80`), `GFX_RUPEES` (`$7EB280`), `GFX_PEGS` (`$7EB340`), `GFX_DUCK` (`$7EB540`), `GFX_CHEST` (`$7EB600`), `GFX_FOLLOWER` (`$7EB940`), `GFX_ITEMGET` (`$7EBD40`), `GFX_STARS` (`$7EBDC0`).

---

## Stripe Transfer Format (`DOSTRIPES` / `HandleStripes14`)

Documented in the `ALTTP STRIPES FORMAT` comment (`bank_00.asm`, above `HandleStripes14` at `$0092A1`). Uses DMA channel 1.
- Each stripe begins with a **big-endian** 16-bit VRAM word address (`VMADDR`). If the first byte has bit 7 set (`BMI`, e.g., `$FF`), the stream terminates.
- Next is a **big-endian** 16-bit header word `DRLLLLLL LLLLLLLL`:
  - `D` (bit 15): `0` = horizontal (`VMAIN` inc 1), `1` = vertical (`VMAIN` inc 32).
  - `R` (bit 14): `0` = raw data (`L = byte_count - 1`), transferred in one DMA1 mode 1 write; `1` = RLE/fixed 2-byte word (`L = byte_count - 2`), transferred via two DMA1 mode 0 fixed-source writes of `(L + 2) / 2` bytes each (first byte to `VMDATAL`, second to `VMDATAH`).
- Buffers (`symbols_wram.asm`): `GFXSTRIPES` (`$7E1000`, often stores a 2-byte write index at `$1000`–`$1001` so stripes begin at `$1002`), `ROOMSTRIPES` (`$7E1100`, room drawing).
- `DOSTRIPES` (`$7E0014`) is 1-based into `StripesSource` (`bank_00.asm`, `$00937B`–`$009395`):
  - `$01`: `$001002` (`DoNMIUpdates` also clears `$1000`–`$1001` at `$008BEB`–`$008BEE` after transfer).
  - `$02`: `$001000`
  - `$03`: `IntroLogoTilemap`
  - `$04`: `$00021B`
  - `$05`: `NamePlayerTilemap`
  - `$06`: `FileSelectTilemap`
  - `$07`: `FileSelectCopyFileTilemap`
  - `$08`: `FileSelectKILLFileTilemap`
  - `$09`: `DungeonMap_BG3Tilemap`
  - `DOSTRIPES` is cleared to `$00` after `HandleStripes14` returns (`$008BF1`).

---

## Arbitrary DMA Format (`DOARBDMA`)

Handled in `DoNMIUpdates` (`bank_00.asm`, `$008C22`–`$008C72`) when `DOARBDMA` (`$7E0018`) is nonzero. Reads a chunk list starting at `$001100` (WRAM mirror of `ROOMSTRIPES` `$7E1100`) and transfers via DMA channel 1 (mode 1, `$1801`):
- `+$00` (2 bytes, LE): `VMADDR` word address. `$FFFF` terminates the list.
- `+$02` (1 byte): `VMAIN` register value.
- `+$03` (1 byte): byte length (`0`–`255`; `$00` would invoke a 65536-byte SNES DMA).
- `+$04` (`length` bytes): raw payload. Next chunk starts at `offset + length + 4`.
- Clears both `DOARBDMA` (`$7E0018`) and `SKIPOAM` (`$7E0710`) on completion.

---

## VRAM Layout & `DOTMAP` Transfers

**Formula**: `VMADDR` (word address) = byte address `/ 2` (e.g., `VMADDR` `$4000` = byte `$8000`).

| `VMADDR` (Word) | Byte Address | Size (Bytes) | Purpose & Evidence (`bank_00.asm` unless noted) |
|---|---|---|---|
| `$0000`–`$1C00` | `$0000`–`$3800` | `$0800`/slot | BG tilemap slots indexed by `TilemapUpload_HighBytes` (`$009888`) via `NMI_UploadTilemap` (`$008CB0`, from `$1000`). `NMI_UpdateBG2Left` (`$008EA9`) writes `$0800` each to `$0000` and `$0800`. |
| `$0810` | `$1020` | 32×`$20` | `NMI_UploadDarkWorldMap` (`$008FF3`), stride `+$0080` word (`+$0100` byte) from `$1000`. |
| `$2000` / `$2800` / `$3000` / `$3800` | `$4000` / `$5000` / `$6000` / `$7000` | `$1000` each | BG char blocks 0–3: `NMI_UpdateBGChar0`–`3` (`$008F72`–`$008F8C`), from `$7F0000`. |
| `$2C00` / `$3400` | `$5800` / `$6800` | `$1000` each | `NMI_UpdateBGChar3and4` (`$008EE7`, from `$7F0000`) and `NMI_UpdateBGChar5and6` (`$008F16`, from `$7F1000`). |
| `$3B00` / `$3C00` | `$7600` / `$7800` | `$0400` | Animated BG tiles via `ANIMVRAML`/`H` (`$7E0134`, `DoNMIUpdates` `$008B56`, from `BGANIMGFX` `$7E0ADC`). Set to `$3B00` in `DecompressAnimatedUnderworldTiles` (`$00D3CA`) and `$3C00` in `DecompressAnimatedOverworldTiles` (`$00D3FC`). |
| `$3D00` | `$7A00` | `$0100` | Switch peg tiles: `NMI_UpdatePegTiles` (`$00908B`, from `$7F0000`). |
| `$3ED0` | `$7DA0` | `$0040` | Star tiles: `NMI_UpdateStarTiles` (`$0090B7`, from `$7F0000`). |
| `$4000` / `$4100` | `$8000` / `$8200` | `$40`+`$40`+`$20` | Link head/body/aux top & bottom (`DoNMIUpdates` `$008A0C`–`$008A59`, from bank `$10` `LinkGraphics` via `HEADGFXT`..`AUXGFX2` `$7E0ACC`–`$7E0AD7`). |
| `$4050` / `$4150` | `$80A0` / `$82A0` | `$40`×3+`$20`+`$40` | Sword, shield, volatile item, rupee, push block top (immediately follows `$4000` DMA) & bottom (`$008A5C`–`$008AD8`, bank `$7E` via `$7E0AC0`–`$7E0ACB`, `$7E0AE0`–`$7E0AE3`, `$7E0AD8`–`$7E0ADB`). |
| `$40E0` / `$41E0` | `$81C0` / `$83C0` | `$0040` each | Duck top/bottom when `DUCKPOSE` (`$7E0AF4`) nonzero (`$008B25`–`$008B4D`, via `DUCKGFXT`/`B` `$7E0AF6`–`$7E0AF9`). |
| `$4200` / `$4300` | `$8400` / `$8600` | `$0040`×3 | Follower head/body (`$7E0AEC`–`$7E0AF3`) + item-get (`$7EBD40` / `$7EBD80`) top & bottom (`$008ADB`–`$008B22`). |
| `$4400` | `$8800` | `$0800` | OBJ char block 0: `NMI_UpdateObjChar0` (`$008F8E`, from `$7F0000`). |
| `$5000` / `$5800` | `$A000` / `$B000` | `$1000` each | OBJ char blocks 2–3: `NMI_UpdateObjChar2` (`$008FBD`), `NMI_UpdateObjChar3` (`$008FC4`), from `$7F0000`. |
| `$6040` | `$C080` | `$014A` | HUD tilemap (`DOHUD` `$7E0016`, `DoNMIUpdates` `$008B67`, from `$7EC700`). `HUDLOC` (`$7E0219`) initialized to `$6040` in `bank_0C.asm` `CopySaveToWRAM` (`$0CCF1B`–`$0CCF1E`). |
| `$7800` & `$7D00` | `$F000` & `$FA00` | `$0800` & `$0600` | Game over text: `NMI_UploadGameOverText` (`$009038`, from `$7E2000` and `$7E3400`). |
| `$7C00` | `$F800` | `$0780` | BG3 text: `NMI_UploadBG3Text` (`$008CE4`, from `$7F0000`). |

### Incremental Upload (`UPINCVH`, `$7E0019`)
In `DoNMIUpdates` (`$008BF3`–`$008C20`): when nonzero, writes `UPINCVH` to `VMADDH` (word address `UPINCVH << 8`), DMAs `$0200` bytes from bank `$7F` at 16-bit offset `$0118` via DMA0, and clears `UPINCVH`.

### `DOTMAP` (`$7E0017`) Vector Table (`bank_00.asm`, `$008C7E`)
Dispatched and cleared at the end of `DoNMIUpdates` (`$008C75`–`$008C7B`):
- `$00` `NMI_NoTileUpdates` | `$01` `NMI_UploadTilemap` | `$02` `NMI_UploadBG3Text` | `$03` `NMI_UpdateOWScroll` | `$04` `NMI_UpdateSubscreenOverlay` | `$05` `NMI_UpdateBG1Wall` | `$06` `NMI_TilemapNothing` | `$07` `NMI_UpdateLoadLightWorldMap` | `$08` `NMI_UpdateBG2Left` | `$09` `NMI_UpdateBGChar3and4` | `$0A` `NMI_UpdateBGChar5and6` | `$0B` `NMI_UpdateBGCharHalf` | `$0C` `NMI_UploadSubscreenOverlayLatter` | `$0D` `NMI_UploadSubscreenOverlayFormer` | `$0E` `NMI_UpdateBGChar0` | `$0F` `NMI_UpdateBGChar1` | `$10` `NMI_UpdateBGChar2` | `$11` `NMI_UpdateBGChar3` | `$12` `NMI_UpdateObjChar0` | `$13` `NMI_UpdateObjChar2` | `$14` `NMI_UpdateObjChar3` | `$15` `NMI_UploadDarkWorldMap` | `$16` `NMI_UploadGameOverText` | `$17` `NMI_UpdatePegTiles` | `$18` `NMI_UpdateStarTiles`.

---

## Hard Constraints & Gotchas

- **Non-lag gating**: NMI only calls `DoNMIUpdates` (`bank_00.asm`, `$00813E`) when `LAG` (`$7E0012`) is `$00` (`$008138`–`$00813A`).
- **Dynamic OBJ VRAM is overwritten every non-lag frame**: byte VRAM `$8000`–`$87FF` (word `$4000`–`$43FF`) holds Link, sword, shield, item, rupee, pushblock, duck, follower, and item-get tiles DMA'd each frame from WRAM pointers. A one-shot DMA into those slots will not stick.
- **`SKIPOAM` (`$7E0710`) behavior**: when nonzero, `DoNMIUpdates` jumps to `.skip_sprite_updates` (`$0089EA` -> `$008B67`), skipping the dynamic sprite + animated BG tile DMA block. It does **not** skip `DOHUD`, `DOCGRAM`, or the `$0220`-byte OAM DMA. `DOARBDMA` (`$008C72`) and several `DOTMAP` handlers (e.g., `NMI_UploadTilemap`, `NMI_UploadBG3Text`, `NMI_HandleArbitraryTilemap`, `NMI_RunTilemapUpdateDMA`, `NMI_UpdateObjChar0`, `NMI_UpdateBGChar3and4`, `NMI_UpdateBGChar5and6`) clear `$0710` automatically.
- **Note on `DOHUD` + `SKIPOAM`**: `DoNMIUpdates` initializes `DMA0MODE` to `$1801` inside `.do_sprite_updates` (`$0089EF`), not inside the `DOHUD` block (`$008B67`–`$008B84`). Avoid assuming `DMA0MODE` is reset when `SKIPOAM` and `DOHUD` are both set.
- **DMA channels used in `DoNMIUpdates`**: channels `0`–`4` only (channels `0`–`4` for dynamic sprite block; channel `0` for `DOHUD`, OAM, `UPINCVH`, and most `DOTMAP` handlers; channel `1` for `DOCGRAM`, `HandleStripes14`, `DOARBDMA`, and `NMI_UpdateBG2Left`).
