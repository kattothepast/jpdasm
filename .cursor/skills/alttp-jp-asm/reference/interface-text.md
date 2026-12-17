# Interface & Text

## Load when
- Working on `Module0E_Interface` (`$00F800`) or any of its submodes: item menu, text/dialogue boxes, dungeon map, overworld map, flute warp menu, potions, desert prayer, or save menu.
- Tracing how dialogue is queued, parsed, rendered, or stored (`PrepAndDisplayMessage`, `ShowSolicitedMessage`, `ShowMessageUnconditional`, `RenderText`, `Message_Data`, `CreateMessagePointers`).
- Locating or modifying Japanese font graphics, decompression masks, or VRAM font upload (`TextGFX`, `TextCharMasks`, `DecompressFontGFX`, `TransferFontToVRAM`).
- Checking the entry point for `Module1A_Credits` or how `Module01_FileSelect`–`Module04_NameFile` interact with font/text setup.

## Skip when
- Editing overworld/underworld gameplay logic, room loading, or general module dispatch unrelated to `Module0E_Interface` (also read `modules.md` if needed).
- Working on general 3bpp/4bpp sprite, BG, or HUD tile decompression/DMA outside the dialogue font (also read `graphics.md` if needed).
- Editing audio, SPC700 code, or song/SFX queues (also read `audio.md` if needed).

---

## `Module0E_Interface` Overview & Ownership Split

`Module0E_Interface` lives in `bank_00.asm` at `$00F800` (a source comment notes MoN called it `Module_Messaging`). It runs every frame while the main module (`$10`) is `$0E`, dispatching on submodule `$11` across five banks (`00`, `0A`, `0D`, `0E`, plus dungeon-map helpers in `18`).

### Core-frame gating (`bank_00.asm`, `$00F800`–`$00F874`)
Before calling `RunInterface` (`$00F89A`), `Module0E_Interface` optionally updates sprites, Link, rain, refills, and the lamp cone:
- **Indoors (`$1B != 0`)**:
  - If `$11 == #$03` (dungeon map) and `$0200` is neither `#$00` nor `#$07`, skips directly to `RunInterface`.
  - Otherwise, if `$11 != #$03`, calls `PushBlock_Handler` before running core updates.
- **Outdoors (`$1B == 0`)**:
  - If `$11 == #$07` (overworld map) or `#$0A` (flute/duck) and `$0200 != 0`, skips directly to `RunInterface`.
- **Core updates** (when not skipped): calls `HandleAllSprites`, `DrawLink`, `OverworldOverlay_HandleRain` (outdoors only), `HandleItemRefills`, and `OrientLampLightCone` (skipped when `$11 == #$02`, text rendering).
- **Post-dispatch**: restores 16-bit math to update camera offset mirrors `$011E`, `$0122`, `$0120`, and `$0124` from `$E2`, `$E8`, `$E0`, and `$E6` plus `$011A`/`$011C`.

### Submode dispatch (`bank_00.asm`, `RunInterface`, `$00F89A`)
`RunInterface` indexes three split byte tables in `pool RunInterface` by `$11`—`.low` (`$00F876`), `.high` (`$00F882`), and `.bank` (`$00F88E`)—stores the 24-bit target in `$00`–`$02`, and executes `JML.w [$0000]`.

| `$11` | Label | Bank / File | Address | Role / Notes |
|---:|---|---|---|---|
| `$00` | `Module0E_00_Nothing` | `bank_00.asm` | `$00F875` | Immediate `RTL` (shared exit of `Module0E_Interface`). |
| `$01` | `Module0E_01_ItemMenu` | `bank_0D.asm` | `$0DDD2A` | Pause/item menu and bottle submenu. |
| `$02` | `Module0E_02_RenderText` | `bank_0E.asm` | `$0EEE10` | Alias (`#Module0E_02_RenderText:`) for `RenderText`. |
| `$03` | `Module0E_03_UnderworldMap` | `bank_0A.asm` | `$0AE0C0` | Dungeon map (delegates 4 steps to `bank_18.asm`). |
| `$04` | `Module0E_04_RedPotion` | `bank_00.asm` | `$00F8FB` | Refills health, then restores previous module. |
| `$05` | `Module0E_05_DesertPrayer` | `bank_00.asm` | `$00F8B1` | Desert Palace prayer cutscene (`$B0` jump table). |
| `$06` | `Module0E_06_Unused` | `bank_00.asm` | `$00F8E9` | Unused palette-filter/recovery sequence (`$B0`). |
| `$07` | `Module0E_07_OverworldMap` | `bank_0A.asm` | `$0AB9AF` | Light/Dark World map (`$0200` jump table). |
| `$08` | `Module0E_08_GreenPotion` | `bank_00.asm` | `$00F911` | Refills magic, then restores previous module. |
| `$09` | `Module0E_09_BluePotion` | `bank_00.asm` | `$00F918` | Refills health and magic; delegates remainder. |
| `$0A` | `Module0E_0A_FluteMenu` | `bank_0A.asm` | `$0AB750` | Flute/duck warp map (`$0200` jump table). |
| `$0B` | `Module0E_0B_SaveMenu` | `bank_00.asm` | `$00F9FA` | In-game save/continue menu; delegates to `RenderText`. |

---

## Item Menu (`bank_0D.asm`)

- **Entry**: `Module0E_01_ItemMenu` (`bank_0D.asm`, `$0DDD2A`) sets data bank to `$0D`, calls `HandleItemMenu` (`$0DDD36`), restores DBR, and returns.
- **Sub-dispatch**: `HandleItemMenu` increments `$0206` and dispatches on `$0200` via `JumpTableLocal` (`$0DDD40`–`$0DDD58`) across 13 states (`$00`–`$0C`):
  - `$00`–`$06`: `ItemMenu_ClearTilemap`, `ItemMenu_Initialize`, `ItemMenu_Open`, `ItemMenu_NextMode`, `ItemMenu_YItemSelection`, `UpdateHUD`, `ItemMenu_Close`.
  - `$07`–`$0C`: `BottleMenu_Go`, `BottleMenu_Initialize`, `BottleMenu_Open`, `BottleMenu`, `BottleMenu_Close`, `BottleMenu_RestoreMenu`.
- `ItemMenu_ClearTilemap` (`$0DDD5A`) fills the tilemap buffer at `$1000`+ with `$207F`.
- Nearby helper: `UpdateEquippedItem_long` (`bank_0D.asm`, `$0DDD32`) wraps `UpdateEquippedItem`.

---

## Maps & Flute Menu (`bank_0A.asm` + `bank_18.asm`)

All three map interfaces dispatch on `$0200` (commented in `bank_00.asm` line 16064 as "subsubmodule for maps").

### Underworld (Dungeon) Map
- **Entry**: `Module0E_03_UnderworldMap` (`bank_0A.asm`, `$0AE0C0`) dispatches on `$0200` via `JumpTableLong` (`$0AE0C7`–`$0AE0DF`):
  - `$00`: `Module0E_03_00_DarkenAndPrep` — `bank_18.asm` (`$18BC0C`). Decrements `INIDISP` mirror `$13` to `0`, caches HDMA `$9B` to `$7EC229`, enables force blank, increments `$0200`, clears sub-sub-submodule `$020D`, sets fixed color RGB (`$9C`–`$9E` to `$20`/`$40`/`$80`; source comment notes "not cached though, odd"), sets Link's map graphics (`$0100 = #$0250`), and backs up main palette `$7EC500`+ to `$7FDD80`+.
  - `$01`: `Module0E_03_01_DrawMap` — `bank_0A.asm` (`$0AE0EC`). Dispatches on `$020D` via `pool Module0E_03_01_DrawMap.vectors` (`$0AE0E2`–`$0AE0EA`):
    - `$00`: `Module0E_03_01_00_PrepMapGraphics` (`$0AE0F4`)
    - `$01`: `Module0E_03_01_01_DrawLEVEL` (`bank_0A.asm`, line 9843)
    - `$02`: `Module0E_03_01_02_DrawFloorsBackdrop` (`bank_0A.asm`, line 9917)
    - `$03`: `Module0E_03_01_03_DrawRooms` (`bank_0A.asm`, line 10246)
    - `$04`: `DungeonMap_DrawRoomMarkers`
  - `$02`: `Module0E_03_02_BrightenMap` — `bank_18.asm` (`$18BC00`). Increments `$13` until `#$0F`, then increments `$0200`.
  - `$03`: `DungeonMap_HandleInputAndSprites` — `bank_0A.asm` (`$0AE964`). Calls `DungeonMap_HandleInput`, then jumps to `DungeonMap_DrawSprites`.
  - `$04`: `Module0E_03_04_UnusedCrazyScroll` — `bank_0A.asm` (`$0AEF06`). Source comment: "Appears completely unused." Adds `$0213` to `$E8`, subtracts `$0213` from `$0217`, decrements `$0205`, and decrements `$0200` when `$0205` hits `0`.
  - `$05`: `UnderworldMap_RecoverRegisters` — `bank_18.asm` (`$18BCF7`).
  - `$06`: `UnderworldMap_RecoverGFX` — `bank_0A.asm` (`$0AEF29`).
  - `$07`: `ToggleStarTilesAndAdvance` — `bank_0A.asm` (`$0AEFD9`). Calls `ToggleStarTileGraphics`, increments `$0200`.
  - `$08`: `UnderworldMap_RecoverLightCone` — `bank_18.asm` (`$18BD39`). Calls `OrientLampLightCone`, increments `$13`.

### Overworld Map
- **Entry**: `Module0E_07_OverworldMap` (`bank_0A.asm`, `$0AB9AF`) dispatches on `$0200` via `JumpTableLocal` (`$0AB9B6`–`$0AB9C4`):
  - `WorldMap_FadeOut` (`$0AB9C7`), `WorldMap_LoadLightWorldMap`, `WorldMap_LoadDarkWorldMap`, `WorldMap_LoadSpriteGFX`, `WorldMap_Brighten`, `WorldMap_PlayerControl`, `WorldMap_RestoreGraphics`, `WorldMap_ExitMap`.
- `WorldMap_FadeOut` saves `$9B` to `$7EC229`, enables force blank, sets `$95 = #$03`, caches `$1C` and scroll registers `$E0`/`$E2`/`$E6`/`$E8` into `$7EC211` and `$7EC200`–`$7EC206`, then zeroes `$E0`–`$E6`.

### Flute Menu
- **Entry**: `Module0E_0A_FluteMenu` (`bank_0A.asm`, `$0AB750`) dispatches on `$0200` via `JumpTableLocal` (`$0AB757`–`$0AB769`), reusing several overworld-map steps:
  - `WorldMap_FadeOut`, `FluteMenu_LoadMap` (`$0AB76B`, clears `$1AF0` and calls `WorldMap_LoadLightWorldMap`), `WorldMap_LoadSpriteGFX`, `WorldMap_Brighten`, `FluteMenu_AdvanceMode` (`$0AB773`, sets `$C8 = #$10` and increments `$0200`), `FluteMenu_HandleSelection`, `WorldMap_RestoreGraphics`, `FluteMenu_LoadSelectedScreen`, `Overworld_LoadOverlayAndMap`, `FluteMenu_FadeInAndQuack`.
- Warp number tile/position data is at `FluteMenuNumbers` (`bank_0A.asm`, `.char` at `$0AB77B`, `.pos_x_low` at `$0AB783`).

---

## Potions, Desert Prayer, Unused & Save Menu (`bank_00.asm`)

- **Potions (`$04`, `$08`, `$09`)**:
  - `Module0E_04_RedPotion` (`$00F8FB`): calls `FullyRefillHealth`; if carry clear, exits. Otherwise falls through to `#Module0E_Interface_RestoreModeFromPotion` (`$00F901`), which clears bit 6 of `$3A` (source comment: `clear Y button`), increments `$16`, zeroes `$11` (source comment: `bad assumption to always use submodule 0`), and restores `$10` from `$010C`.
  - `Module0E_08_GreenPotion` (`$00F911`): calls `FullyRefillMagic`; if carry set, branches to `Module0E_Interface_RestoreModeFromPotion`.
  - `Module0E_09_BluePotion` (`$00F918`): calls `FullyRefillHealth`; if carry set, switches `$11` to `#$08` (green potion). Then calls `FullyRefillMagic`; if carry set, switches `$11` to `#$04` (red potion). (Note: the branch labels are named `.health_full` and `.magic_full` even though `BCC` skips the switch when not yet done.)
- **Desert Prayer (`$05`)**: `Module0E_05_DesertPrayer` (`$00F8B1`) dispatches on `$B0` via `JumpTableLong` (`$00F8B7`–`$00F8C3`): `ResetTransitionPropsAndAdvance_ResetInterface_long`, `ApplyPaletteFilter`, `DesertPrayer_InitializeCutscene` (`$00F8C6`, calls `InitializePrayerIris` and updates `$7EC007`/`$7EC009`/`$7EC00B`), `DesertPrayer_FadeScene` (`$00F8E0`), `DesertPrayer_WaitForInput` (`$00F8E4`, calls `BuildPrayerHDMATable`).
- **Unused (`$06`)**: `Module0E_06_Unused` (`$00F8E9`) dispatches on `$B0` via `JumpTableLong` (`$00F8EF`–`$00F8F8`): `ResetTransitionPropsAndAdvance_ResetInterface_long`, `ApplyPaletteFilter`, `HandleRoomTranslucencyAndPalettes_long`, `UnusedInterfacePaletteRecovery_long`.
- **Save Menu (`$0B`)**: `Module0E_0B_SaveMenu` (`$00F9FA`) calls `FlashGanonTowerPalette` if outdoors (`$1B == 0`), then calls `RenderText` (`$0EEE10`). Clears `$16` and `$0710`, advances `$B0` while `< #$03` (clearing `$14` once `>= #$03`). When `RenderText` finishes and clears `$11` to `0`, resets `$B0`, sets `$14 = #$01`, and checks `$1CE8`:
  - Nonzero (save/quit): writes `#$0F` (`SFX1.0F`) to `$012D`, sets `$10 = #$17`, `$11 = #$01`, clears `$05FC`/`$05FD`.
  - Zero (don't save): restores `$1CE8` from `$1CF4`.

---

## Dialogue Pipeline

### 1. Triggers
- **`PrepAndDisplayMessage`** (`bank_1C.asm`, `$1CFD69`–`$1CFD82`): returns immediately if `$10 == #$0E`. Otherwise clears `$0223` and `$1CD8`, sets `$11 = #$02`, saves `$10` to `$010C`, and sets `$10 = #$0E`. Does **not** write `$1CF0`/`$1CF1` (the caller must populate the 16-bit message ID first) and does not cancel Link's movement.
- **Sprite helpers (`bank_05.asm`)**:
  - `ShowSolicitedMessage` (`$05E1A7`): takes message ID in `A` (`$1CF0`) and `Y` (`$1CF1`). Checks same-layer contact (`CheckDamageToLink_same_layer_long`), `CheckIfLinkIsBusy`, button press (`$F6` bit 7), cooldown (`$0F10,X`), Link state (`$4D != #$02`), and facing direction (`GetDirectionTowardsLink_bank05` vs `$2F`). On success, calls `ShowMessageUnconditional`, sets `$0F10,X = #$40`, returns facing direction `EOR #$03` in `A` with carry set; on failure, reloads `$0DE0,X` and returns carry clear.
  - `ShowMessageOnContact` (`$05E1F0`): checks same-layer contact and `$4D != #$02`, then calls `ShowMessageUnconditional` without requiring a button press or facing check.
  - `ShowMessageUnconditional` (`$05E219`): stores `A`/`Y` to `$1CF0`/`$1CF1`, clears `$0223`/`$1CD8`, sets `$11 = #$02`, saves `$10` to `$010C`, sets `$10 = #$0E`, then calls `AbortMovement` and `CancelDash_long`, clears `$5E`/`$4D`/`$46`, and resets `LINKDO` (`$7E005D`) from `#$02` to `#$00`.

### 2. Renderer (`bank_0E.asm`)
- **Entry**: `RenderText` / `#Module0E_02_RenderText` (`$0EEE10`) sets DBR to `$0E` and dispatches on `$1CD8` via `JumpTableLocal` (`$0EEE1F`–`$0EEE23`):
  1. `RenderText_Initialize` (`$0EEE53`): resets HUD palettes 4 and 5 if `$10 == #$14` (attract mode), then parses the message.
  2. `RenderText_Draw` (`$0EF0F8`): dispatches on `$1CD4` via `JumpTableLocal` (`$0EF0FF`–`$0EF107`): `RenderText_InitializeWindow` (`$0EF109`), `RenderText_DrawBorderEdges`, `RenderText_DrawCharacterTilemap`, `RenderText_DrawMessageCharacters`, `RenderText_FinalizeWindow`.
  3. `RenderText_PostDeathSaveOptions` (`$0EEE25`): hardcodes `$1CF0/$1CF1 = $0003` (`MESSAGE 0003`), calls `RenderText_Initialize_IgnoreAttract`, sets `$1CD2 = #$E8`, `$1CD3 = #$61`, `$1CD4 = #$02`, and runs `RenderText_Draw` five times.
- **Parser**: `RenderText_ParseMessage` (`$0EEE86`) reads the 16-bit ROM offset of message `$1CF0` from `$7F71C0,X` (with bank hardcoded to `#^Message_Data`, i.e. `$1C`). Initializes `$7F1200` with failsafe terminator `$7F7F`, then expands characters into 2-byte entries in `$7F1200` (tracking indices in `$1CD9` and `$1CDD`):
  - Bytes `< #$F6` (and `#$FF`, space) are stored in the high byte.
  - Control bytes `#$F6`–`#$FE`: `#$F6` scroll, `#$F7` row 1, `#$F8` row 2, `#$F9` row 3, `#$FA` wait for key, `#$FB` end of message, `#$FC` change speed, `#$FD` kanji prefix (2-byte glyph), `#$FE` extended command (calls `ParseText_ExtendedCommand`).
- **Choice / command handlers** in `bank_0E.asm` include `RenderText_Choose2LowOr3`, `RenderText_Choose2HighOr3`, `RenderText_Choose3`, `RenderText_Choose1or2`, `RenderText_ChooseItem`, `RenderText_ScrollText`, `RenderText_SetLine`, `RenderText_SetColor`, `RenderText_Wait`, `RenderText_PlaySFX`, `RenderText_SetSpeed`, `RenderText_PauseForInput`, `RenderText_Terminate`, plus `RenderText_Command7B` and `RenderText_Command7C`.

### 3. Font Data & Upload (Separate from Script Text)
- **`TextGFX`** (`bank_0E.asm`, `$0E8000`–`$0EB843`): compressed glyph pixel data starting at `.char00`.
- **`TextCharMasks`** (`bank_0E.asm`, `$0EB844`–`$0EC243`): 5-byte-per-glyph bitmasks through `.kanjiFF` (`$0EC23F`–`$0EC243`). Source comment: `0 = advance without copying`, `1 = copy byte` when decompressing into the WRAM buffer. Followed by `NULL_0EC244` (`; FREE ROM: 0x0C`).
- **`DecompressFontGFX`** (`bank_0E.asm`, `$0EF572`–`$0EF5BB`): decompresses `$0200` (512) characters (`Y = $0000`..`$01FF`) via `RenderText_DecompressAndDrawSingle` and `CopyDecompressedCharToTransferBuffer` (with a special case clearing `$7F0000`–`$7F003F` at `Y == $00CC`, labeled `.skip_ellipsis`), then copies to the full buffer. Called from `bank_02.asm` (`$028579`), `bank_09.asm` (`$09F430`), `bank_0C.asm` (`$0CF046` in `InitializeTriforceIntro`, `$0CF675`), and `bank_0E.asm` (`$0EE64D`).
- **`TransferFontToVRAM`** (`bank_00.asm`, `$00E596`–`$00E5C2`): sets `OBSEL = #$02`, `VMAIN = #$80`, `VMADDR = #$7000` (source comment: `VRAM $E000`), and copies `$1000` words (`$2000` bytes) from `$7E2000` to `VMDATA`. Called from `bank_02.asm` (`$02857D`) and `bank_0E.asm` (`$0EE651`).

### 4. Script Bytes & Pointer Table (`bank_1C.asm`)
- **Script range**: `Message_Data` / `Message_0000` (`$1C8000`, `db $FB`) through `Message_018A` (`$1CF325`–`$1CF355`), ending at `MessageDataEnd` (`$1CF356`).
- **Pointer builder**: messages are **not** stored with a static ROM pointer table. `CreateMessagePointers` (`bank_1C.asm`, `$1CF37A`–`$1CF3D4`, called from `bank_02.asm` `$028026`) walks `Message_Data` up to `#MessageDataEnd` (source comment: `[HARDCODED] terminator`), stepping by `TextCommandLengths` (`$1CF356`) and `ExtendedTextCommandLengths` (`$1CF361`, where `$00` = no parameter, `$FF` = extra parameter), and records each message's 16-bit bank-`$1C` offset into `$7F71C0` whenever it passes `#$FB`.
- **Bank `$1C` `FREE ROM` markers** (source comments):
  - `NULL_1CF3D5` (`$1CF3D5`–`$1CF4FF`): `; FREE ROM: 0x12B` (between `CreateMessagePointers` and `AbortMovement` at `$1CF500`).
  - `NULL_1CFD8E` (`$1CFD8E`–`$1CFFFF`): `; FREE ROM: 0x272` (after `AncillaAdd_SwordChargeSparkle_preserveX` at `$1CFD83`).
- **Comment notation warning**: `[LINK]` in `bank_1C.asm` comments is rendered Japanese dialogue placeholder text (for example `Message_000B` at `$1C80A0` uses `db $FE, $6A ; write player name`), **not** a `[WORD]` disassembly code tag. The `bank_1C.asm` header also notes `␣` (U+2423) represents a space in comments and `[]` denotes dynamically written text from commands.

### 5. Encoding Key
- See `resources/character_encode.txt` for the full JP1.0 byte-to-glyph mapping (single-byte kana/symbols `$00`–`$FF` and two-byte `$FD XX` kanji through `$FD FF`). Do not rely on US/ASCII encodings.

---

## Credits & File Select Notes

- **Credits**: `Module1A_Credits` (`bank_0E.asm`, `$0EC29E`) sets OAM-related values at `$0FE0`/`$0FE2`/`$0FE4` and dispatches on `$11` via `pool Module1A_Credits.vectors` (`$0EC250`–`$0EC29C`, states `0x00`–`0x26`, ending at `Credits_HangForever`).
- **File Select & Naming (`bank_0C.asm`)**: `Module01_FileSelect` (`$0CCC6C`), `Module02_CopyFile` (`$0CCF4A`), `Module03_KILLFile` (`$0CD35F`), and `Module04_NameFile` (`$0CD755`, states: `NameFile_EraseSave`, `NameFile_MakeScreenVisible`, `NameFile_DoTheNaming`) handle save-slot UI and player-name entry. `bank_0C.asm` also invokes `DecompressFontGFX` during intro/attract setup (`$0CF046`, `$0CF675`) and references it in a pointer table (`$0CC1A6`); it does not run `Module0E_Interface`.

---

## Key State Addresses (Verified)

| Address | Role in interface / dialogue code |
|---|---|
| `$10` / `$11` | Main module (`#$0E` for `Module0E_Interface`) and submodule index. |
| `$1B` | Indoors/outdoors flag (`0` = outdoors, nonzero = indoors). |
| `$B0` | Sub-state index for `Module0E_05_DesertPrayer`, `Module0E_06_Unused`, and `Module0E_0B_SaveMenu`. |
| `$010C` | Saved previous module `$10` restored on potion/message exit. |
| `$0200` / `$020D` | Map/menu sub-submodule index; `$020D` is sub-sub-submodule for `Module0E_03_01_DrawMap`. |
| `$1CD8` / `$1CD4` | `RenderText` top-level state (`$1CD8`) and `RenderText_Draw` stage (`$1CD4`). |
| `$1CF0`–`$1CF1` | 16-bit message ID (`$0000`–`$018A`). |
| `$1CE8` / `$1CF4` | Selected save-menu option / saved previous value in `Module0E_0B_SaveMenu`. |
| `$7F1200` | Expanded 2-byte-per-entry parsed message buffer populated by `RenderText_ParseMessage`. |
| `$7F71C0` | Runtime table of 16-bit bank-`$1C` message offsets built by `CreateMessagePointers`. |
