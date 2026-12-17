# Binary Data Formats

## Load when
- Decoding or editing dungeon room object/door streams, room headers, overworld per-screen property tables, or Japanese dialogue byte streams and control codes in `jpdasm-kat`.
- Checking exact ROM pointer tables, bitmasks, terminators, or parser quirks (such as JP1.0 header tail leakage or two-stage text encoding).

## Skip when
- Tracing dungeon gameplay, room transitions, or room-tag behavior (also read `underworld.md` if needed).
- Tracing overworld loop/camera submodes, Map32 compression internals, or Map16 mutations (also read `overworld.md` if needed).
- Tracing dialogue window rendering, VWF/kanji tile building, or menu/HUD flows (also read `interface-text.md` if needed).

---

## 1. Dungeon Room Object Stream

### Pointer Tables (`bank_1F.asm`)
- `RoomData_ObjectDataPointers` (`$1F8000`–`$1F83BF`): 320 entries (`$0140`, rooms `$0000`–`$013F`), 3-byte `dl` pointers indexed by `roomID * 3` (stored in `$0110` by `LoadRoomHeader` at `$01B6BB`).
- `RoomData_DoorDataPointers` (`$1F83C0`–`$1F877F`): 320 entries (`$0140`), 3-byte `dl` pointers pointing directly to each room's `$FFFF`-terminated door list. Loaded into `$19A0,X` by `LoadRoomHeader` (`bank_01.asm` `$01B6C5`–`$01B712`).
- `RoomLayoutPointers` (`bank_04.asm` `$04EC0F`): 8 entries (`0`–`7`), 3-byte `dl` pointers to shared wall/ceiling template streams (`RoomLayout_00`–`RoomLayout_07`), decoded with the same object stream format.

### Tilemap Layer Buffers (`bank_01.asm`)
`RoomData_TilemapPointers` holds 11-entry `dl` pointer banks (copied into `$BF`–`$DF`):
- `.upper_layer` (`$0186F8`): targets `TMAPA` (`$7E2000`, BG1/upper).
- `.lower_layer` (`$018719`): targets `TMAPB` (`$7E4000`, BG2/lower).

### Stream Leading Bytes & Pass Order
`LoadAndBuildRoom` (`bank_01.asm` `$01873A`) sets 24-bit pointer `$B7`–`$B9` from `RoomData_ObjectDataPointers` and byte offset `$BA = $0000`:
- **Byte 0 (floors)** — read by `RoomDraw_DrawFloors` (`$0189DC`):
  - High nibble (`&$00F0`, already `× 16`) -> `FLOOR2` (`$0490`), draws lower-layer (`$7E4000`) floor chunks via `RoomDraw_FloorChunks` (`$018A1F`).
  - Low nibble (`&$000F`, `ASL × 4`) -> `FLOOR1` (`$046A`), draws upper-layer (`$7E2000`) floor chunks.
- **Byte 1 (layout)** — read in `LoadAndBuildRoom` (`$018815`):
  - Full byte (`&$00FF`) stored to `LAYOUT` (`$040E`).
  - Template index is `(byte1 >> 2) * 3` (bits 1..0 shifted out; valid values `0`–`7` live in bits 4..2, i.e. `$00`–`$1C` step `$04`).
- **Four `RoomDraw_DrawAllObjects` (`$0188E4`) passes** (each stops on 16-bit `$FFFF`):
  1. **Template layout**: reads `RoomLayoutPointers[index]` onto upper layer (`$7E2000`, left active by `RoomDraw_DrawFloors`). Restores room stream pointer and `$BA = $0002`.
  2. **Layer 1**: reads room stream onto **upper layer** (`$7E2000`), stops at `$FFFF`, advances `$BA += 2`.
  3. **Layer 2**: reloads `.lower_layer` into `$C0,X`, reads onto **lower layer** (`$7E4000`), stops at `$FFFF`, advances `$BA += 2`.
  4. **Layer 3**: reloads `.upper_layer` into `$C0,X`, reads onto **upper layer** (`$7E2000`, overlay), stops at `$FFFF` (or `$FFF0` door list then `$FFFF`).
- **Layer terminators & door marker** (`RoomDraw_DrawAllObjects` `$0188EA`–`$018914`):
  - `$FFFF`: ends the current layer.
  - `$FFF0` (ROM bytes `$F0, $FF`): advances `$BA += 2` and switches to 2-byte door entries until `$FFFF`. The parser accepts `$FFF0` on any pass; in ROM (e.g., `RoomDataTiles_Empty` at `bank_1F.asm` `$1F8780`) it appears at the end of Layer 3.

### 3-Byte Object Encoding (`RoomDraw_RoomObject`, `bank_01.asm` `$01893C`)
Every object consumes 3 bytes (`byte0`, `byte1`, `byte2`) and computes tilemap byte offset `$08` = `(Y << 7) | (X << 1)` (64×64 grid, 2 bytes/tile).

| Subtype | Trigger condition | Bit layout (`byte0` `byte1` `byte2`) | ID & size extraction | Dispatch tables (`bank_01.asm`) |
| --- | --- | --- | --- | --- |
| **Subtype 2** | `byte0 & $FC == $FC` (`byte0` `$FC`–`$FF`) | `111111xx` `xxxxyyyy` `yyiiiiii` | 6-bit ID = `byte2 & $3F` (`$00`–`$3F`, 64 objects; comments label `100`–`13F`). No size bits. | `DrawObjects.type2_routine` (`$018470`), `.type2_data_offset` (`$0183F0`) |
| **Subtype 1** | `byte0 < $FC` and `byte2 < $F8` | `xxxxxxaa` `yyyyyybb` `iiiiiiii` | 8-bit ID = `byte2` (`$00`–`$F7`, 248 objects; comments label `000`–`0F7`). `$B2 = aa` (`byte0 & $03`), `$B4 = bb` (`byte1 & $03`). | `DrawObjects.type1_routine` (`$018200`), `.type1_data_offset` (`$018000`) |
| **Subtype 3** | `byte0 < $FC` and `byte2 >= $F8` (`$F8`–`$FF`) | `xxxxxxaa` `yyyyyybb` `11111iii` | 7-bit ID = `((byte2 & $07) << 4) + (bb << 2) + aa` (`$00`–`$7F`, 128 objects; comments label `200`–`27F`). | `DrawObjects.type3_routine` (`$0185F0`), `.type3_data_offset` (`$0184F0`) |

- Note on Subtype 2 vs 3: Subtype 2 is selected by `byte0` (`$FC`–`$FF`), not `byte2`. Subtype 3 triggers on all `byte2` `$F8`–`$FF` (`ASL A; CMP #$01F0; BCS .subtype_3` at `$01896C`–`$018970`).

### 2-Byte Door Object Encoding (`RoomDraw_DoorObject`, `bank_01.asm` `$018916`)
After `$FFF0`, each door is 2 bytes (`byte0`, `byte1`) until `$FFFF`:
- `byte0 & $F0`, shifted right 3 -> `$02` (word index `(pos << 1)` into wall position tables in `bank_00.asm`, e.g. `DoorTilemapPositions_NorthWall` at `$00997E`, 6 entries `0`–`5` per wall segment).
- `byte0 & $0C`: unused by `RoomDraw_DoorObject`.
- `byte0 & $03`: wall direction, dispatching via `DoorDrawRoutines` (`bank_01.asm` `$0186F0`): `0` = `RoomDraw_Door_North`, `1` = `RoomDraw_Door_South`, `2` = `RoomDraw_Door_West`, `3` = `RoomDraw_Door_East`.
- `byte1`: door type (stored to `$0A` and `$04`, e.g. `$30` exploding wall, `$16` layer-toggle door in `RoomDraw_Door_North` at `$01A81C`).

---

## 2. Dungeon Room Header Layout

- **Pointer table**: `RoomHeaderPointers` (`bank_04.asm` `$04F1E2`–`$04F461`), 320 entries (`$0140`), **16-bit `dw` offsets** within bank `$04` (bank hardcoded via `#^RoomHeaderPointers` at `bank_01.asm` `$01B5E6`). Several rooms share a single header.
- **Size & tail-leak quirk**: `LoadRoomHeader` (`bank_01.asm` `$01B564`, loop starts at `$01B5D8`) always reads **14 bytes (`$0E`, offsets `0`–`13`)**. However, ROM headers without stairs are truncated (e.g. `RoomHeader_Room0000` at `$04F462` is 10 bytes), so bytes 10–13 read into the next header (noted as `leaked value` in `bank_04.asm` source comments). `RoomHeader_Room0001` (`$04F46C`) is a full 14 bytes.

| Offset | Comment tag | Mask / transform | Destination WRAM | Notes |
| --- | --- | --- | --- | --- |
| `0` | `BG2PROP` | `&$E0`, rot right 5 | `UWBGSUB` (`$0414`) | Prior `$0414` saved to `$7EC208`. |
| `0` | `BG2PROP` | `&$1C`, `>> 2` | `LAYCPL` (`$046C`) | Layer coupling/collision mode. |
| `0` | `BG2PROP` | `&$01` | `RMFADE` (`$7EC005`) | Prior `$7EC005` saved to `$7EC006`. Bit 1 (`$02`) unused. |
| `1` | `PALETTE` | `× 4` lookup | `PALBG` (`$0AB6`), `PALSPR0`–`2` (`$0AAC`–`$0AAE`) | Indexes 4-byte `UnderworldPaletteSets` (`bank_0C.asm` `$0CFDD0`). |
| `2` | `BLKSET` | raw byte | `BGSET2` (`$0AA2`) | Blockset index. |
| `3` | `SPRSET` | `+$40` | `SPRSET1` (`$0AA3`) | Sprite GFX set (`byte3 + $40`). |
| `4` | `BGMOVE` | raw byte | `BGFX` (`$00AD`) | Layer effect (per source comment). |
| `5` | `EFFECT1` | raw byte | `TAG1` (`$00AE`) | Room tag 1. |
| `6` | `EFFECT2` | raw byte | `TAG2` (`$00AF`) | Room tag 2. |
| `7` | `PLANES1` | `&$03` / `&$0C>>2` / `&$30>>4` / `&$C0>>6` | `TGTLAYERWP` (`$063C`), `TGTLAYERS1`–`3` (`$063D`–`$063F`) | Target layer for warp and stairs 0–2. |
| `8` | `PLANES2` | `&$03` | `TGTLAYERS4` (`$0640`) | Target layer for stairs 3. Bits 7..2 unused. |
| `9` | `WARP` | raw byte | `WARPTO` (`$7EC000`) | Hole/warp target room (low byte). |
| `10`–`13` | `STAIRS0`–`3` | raw bytes | `$7EC001`–`$7EC004` | Target rooms for stairs 0–3. |

---

## 3. Overworld Area / Property Header Tables

Overworld properties are **not** stored as a single packed struct; they live in parallel per-screen arrays indexed by screen ID `OWSCR` (`$8A`, mirrored in `OWSCR2` `$040A`), or `$8A & $3F` for world-shared tables.

| Property | File | Label | Address | Index / Entry format |
| --- | --- | --- | --- | --- |
| Canonical screen ID | `bank_02.asm` | `ActualOverworldScreenID` | `$02A4E3` | Quadrant/screen index -> `db` top-left ID; `ORA $7EF3CA` -> `$8A`, `$040A` (`$02A999`). |
| Screen size (build) | `bank_02.asm` | `OverworldScreenSize` | `$02F5F1` | `$8A` -> `db` (`$00` big, `$01` small; read at `$02EACA` in `LoadAndBuildOverworldScreen`). |
| Screen size flag | `bank_02.asm` | `OverworldScreenSizeFlag` | `$02A73B` | `$8A & $3F` (64 B) -> `db` (`$20` big, `$00` small) -> `$0712` (`$02AA24`). |
| Screen size high byte | `bank_02.asm` | `OverworldScreenSizeHighByte` | `$02A77B` | `$8A & $3F` (64 B) -> `db` (`$03` big, `$01` small) -> `$0717` (`$02AA2B`). |
| Screen size (sprites) | `bank_09.asm` | `OverworldScreenSizeForLoading` | `$09C635` | Screen index -> `db` (`$04` big, `$02` small). |
| BG aux GFX set | `bank_00.asm` | `GFXAA2ValsOW` | `$00FC9C` | `$8A` (128 B, `$00`–`$7F`) -> `db` -> `BGSET2` (`$0AA2`) in `LoadGraphicsAndScreenSize` (`$02AA13`). |
| Sprite GFX set (ROM) | `bank_00.asm` | `pool ConfigureSpriteSet` `.sprite_set` | `$00FA41` | 4 × 64 B (`$00` LW rain, `$40` LW normal, `$80` LW post-Aga, `$C0` DW); cached by `ConfigureSpriteSet` (`$00FC41`) into `SHEETLISTA` (`$7EFCC0`) / `$7EFD00`, then read into `SPRSET1` (`$0AA3`). |
| Sprite palette set (ROM) | `bank_00.asm` | `pool ConfigureSpriteSet` `.palette` | `$00FB41` | Same 4 × 64 B layout; cached into `SHEETLISTB` (`$7EFD40`) / `$7EFD80`, passed in `$00` to `OverworldPalettesLoader`. |
| Main palette set index | `bank_00.asm` | `OverworldPalettesScreenToSet` | `$00FD1C` | `$8A` (136 B, `$00`–`$87`) -> `db` passed to `OverworldPalettesLoader` (`$02839F`). |
| Palette set records | `bank_0C.asm` | `OverworldPaletteSet` / `OverworldSpritesPaletteSet` | `$0CFE74` / `$0CFEF0` | Palette set definition bytes consumed by `OverworldPalettesLoader`. |
| Signpost message ID | `bank_07.asm` | `SignTextOverworld` | `$07F4F7` | `$8A * 2` -> `dw` message ID -> `$1CF0` (`$07B502`, post-rain; rain forces `#$0038`). |
| Sprite list pointers | `bank_09.asm` | `Overworld_SpritePointers` | `$09C881` | `dw` bank-`$09` offsets: `.state_0` (`$09C881`, 64 entries), `.state_1` (`$09C901`, 144 entries), `.state_2` (`$09CA21`, 144 entries). |
| Hidden/secret items | `bank_1B.asm` | `OverworldData_HiddenItems` | `$1BC2F9` | `$8A * 2` (128 `dw`, `$00`–`$7F`) -> bank-`$1B` lists. |
| Overlay routine vectors | `bank_07.asm` | `ApplyOverworldOverlay.vectors` | `$07FAF4` | `$8A * 2` (128 `dw`, `$00`–`$7F`) -> bank-`$07` overlay routines (`ApplyOverworldOverlay` `$07FAE2`). |
| Bombable door offsets | `bank_02.asm` | `Overworld_HandleOverlaysAndBombDoors.bombable_door_location` | `$02EB29` | `$8A * 2` (128 `dw`, `$00`–`$7F`). |
| Map32 stream pointers | `bank_02.asm` | `OverworldLoad_Map32HPointers` / `Map32LPointers` | `$02F6B1` / `$02F891` | 3-byte `dl` pointers to compressed `OverworldMap32_Screen*` streams. |

- **Music note**: Overworld music has **no** per-screen lookup table in `Module08_00_LoadProperties` (`bank_02.asm` `$0282D1`), `Overworld_FinalizeEntryOntoScreen` (`$02C17A`), or `OverworldMosaicTransition_HandleSong` (`$02AD6C`). Songs are selected by hardcoded `$8A`, `$A0`, and progression (`$7EF3C5`, `$7EF3CA`, `$7EF357`, `$7EF300`) checks writing `$012C` / `$0132`.

---

## 4. Japanese Dialogue Control Codes & Text Format

### Storage & Runtime Pointer Table (`bank_1C.asm`)
- All dialogue is packed sequentially at `Message_Data` (`$1C8000`, starting with `Message_0000: db $FB`) through `MessageDataEnd` (after `Message_018A`, ending at `$1CF355`).
- **No static ROM pointer table and no dictionary/word-bank compression** (unlike English ALTTP). `CreateMessagePointers` (`bank_1C.asm` `$1CF37A`–`$1CF3D4`) scans `Message_Data` once at boot, stepping by `TextCommandLengths` (`$1CF356`) and `ExtendedTextCommandLengths` (`$1CF361`), and stores each message's 16-bit bank-`$1C` offset into `$7F71C0,X` (`MSG0000`) whenever it passes `$FB`.
- **16-bit indexing quirk**: At `$1CF3B4`, `LDA.w ExtendedTextCommandLengths-$68,Y` runs in 16-bit `A` (`REP #$30`), so `BPL` tests bit 15 (the byte at `-$68 + Y + 1`, effectively `-$67 + Y`). That adds 1 extra byte for `$6B`–`$6E` and `$77`–`$7A`, matching `ParseText_ExtendedCommand`.
- For the Japanese hiragana, katakana, punctuation, and kanji glyph mapping, see `resources/character_encode.txt` in `jpdasm-kat`.

### Stage 1: ROM Byte Stream (`RenderText_ParseMessage`, `bank_0E.asm` `$0EEE86`)
Reads message `$1CF0` via `$7F71C0,X` (bank hardcoded to `#^Message_Data`, `$1C`), pre-writes failsafe terminator `$7F7F` to `$7F1200`, and expands bytes into `$7F1200,X` (`$1CD9` = write offset, `$1CDD` = read offset):

| ROM byte(s) | Params | Emitted to `$7F1200` (low, high) | Meaning |
| --- | --- | --- | --- |
| `$00`–`$F5` | 0 | `($00, byte)` (2 B) | Single-byte glyph (kana/punctuation/digits). |
| `$F6` | 0 | `$73` (1 B) | Scroll text. |
| `$F7` | 0 | `$74` (1 B) | Move to row 1. |
| `$F8` | 0 | `$75` (1 B) | Move to row 2. |
| `$F9` | 0 | `$76` (1 B) | Move to row 3. |
| `$FA` | 0 | `$7E` (1 B) | Wait for key / pause for input. |
| `$FB` | 0 | `($7F, $7F)` (2 B) | End of message (terminates parser). |
| `$FC <spd>` | 1 | `($7A, spd)` (2 B) | Set text speed. |
| `$FD <id>` | 1 | `($01, id)` (2 B) | Kanji glyph (`$FD & $01 = $01`). |
| `$FE <cmd> [p]` | 1–2 | via `ParseText_ExtendedCommand` | Extended command (`cmd` in `$67`–`$7F`). |
| `$FF` | 0 | `($00, $FF)` (2 B) | Space (branches to `.character`). |

### Extended Commands (`ParseText_ExtendedCommand`, `bank_0E.asm` `$0EEF7D`)
Subtracts `$67` and jumps via `JumpTableLocal` (`$0EEF81`):

| `cmd` | Params | Parser handler (`bank_0E.asm`) | Behavior during parsing |
| --- | --- | --- | --- |
| `$6A` | 0 | `ParseText_WritePlayerName` (`$0EEFE9`) | Reads 4×2-byte `NAME1`–`NAME4` from SRAM (`$7003D9,X` + `SaveFileOffsets`), remaps `$CC00` to `$FF00`, strips trailing spaces. |
| `$6B` | 1 | `ParseText_SetWindowType` (`$0EF09D`) | Writes param to `$1CD4` (`RenderText_Draw` state). |
| `$6C` | 1 | `ParseText_WriteBCD` (`$0EF0AF`) | Reads nibble `param` from `$1CF2` (high nibble if odd), emits `($00, $A0 + nibble)`. |
| `$6D` | 1 | `ParseText_SetWindowPosition` (`$0EF0E0`) | Writes `RenderText_TextPosition[param]` (`$0EFD3E`: `$6125` = VRAM `$C24A`, `$6244` = VRAM `$C488`) to `$1CD2`. |
| `$6E`, `$77`–`$7A` | 1 | `ParseText_IgnoreParameter` (`$0EEFD0`) | Copies 2 bytes `(cmd, param)` verbatim into `$7F1200`. |
| `$67`–`$69`, `$6F`–`$76`, `$7B`–`$7F` | 0 | `ParseText_IgnoreCommand` (`$0EEFB7`) | Copies 1 byte `(cmd)` verbatim into `$7F1200`. |

### Stage 2: Parsed Buffer Dispatch (`RenderText_HandleNextDraw`, `bank_0E.asm` `$0EF21C`)
`RenderText_Draw` (`$0EF0F8`) calls `RenderText_DrawMessageCharacters` (`$0EF1A3`, state `$03`), which masks `[$7F1200,X] & $007F` and clamps `<= $66` to index `0`:
- **`$00`–`$66`** (including `$00` kana/space and `$01` kanji): `RenderText_DrawCharacter` (`$0EF28B`).
- **`$67`**: `RenderText_NextImage` | **`$68`**: `RenderText_Choose2LowOr3` | **`$69`**: `RenderText_ChooseItem`.
- **`$6A`–`$6E`**: `RenderText_IgnoreThis` (already handled at parse time; `$6E` param is skipped).
- **`$6F`**: `RenderText_Choose2HighOr3` | **`$70`**: `Choose3_ArrowMessageID` (source comment: `bad pointer, but correct`) | **`$71`**: `RenderText_Choose3` | **`$72`**: `RenderText_Choose1or2`.
- **`$73`**: `RenderText_ScrollText` | **`$74`–`$76`**: `RenderText_SetLine` (`$0EFA21`, rows 1–3).
- **`$77`**: `RenderText_SetColor` (`$0EFA3E`, 1 param -> `$1CDC`) | **`$78`**: `RenderText_Wait` (`$0EFA61`, 1 param) | **`$79`**: `RenderText_PlaySFX` (`$0EFAAE`, 1 param -> `$012F`) | **`$7A`**: `RenderText_SetSpeed` (`$0EFAC2`, 1 param -> `$1CD5`/`$1CD6`).
- **`$7B`**: `RenderText_Command7B` (`$0EFAD9`) | **`$7C`**: `RenderText_Command7C` (`$0EFB09`) | **`$7D`**: `RenderText_EmptyBuffer` (`$0EFB45`).
- **`$7E`**: `RenderText_PauseForInput` | **`$7F`**: `RenderText_Terminate` (`$0EFBA7`).
