# Link

## Load when
- Modifying Link's movement, damage handling, state machine, or Y-button item logic.
- Changing Link's pose/animation tables, OAM drawing, or palette/color-math behavior.
- Debugging cross-system interactions involving Link (ancilla spawns, cape, bunny transformations, conveyors, item receipt, HUD rebuilds).

## Skip when
- Working exclusively on enemy/NPC AI, sprite slot allocation, or damage tables (see `sprites.md` instead).
- Working exclusively on ancilla internals (see `ancilla.md` instead).
- Editing compressed graphics sheets, overworld/underworld tilemaps, or audio data.

*Optional sibling references:* also read `graphics.md` if changing Link's dynamic tile/DMA layout, `palettes-oam.md` if changing Link's OAM regions or palette math, or `ancilla.md` when tracing spawned player projectiles.

---

## Core Entry Points (`bank_07.asm`)

- `Link` (`$078000`): Main per-frame player entry point (`RTL`). Caches `POSX` (`$22`) -> `POSX2L` (`$0FC2`) and `POSY` (`$20`) -> `POSY2L` (`$0FC4`), clears `STOPSPR` (`$0FC1`) to unfreeze sprites, calls `LinkControlHandler` only when `CUTSCENE` (`$02E4`) is zero, and unconditionally calls `HandleSomariaAndGraves` (`$078683`) before returning.
- `LinkControlHandler` (`$07807F`): Processes queued damage in `HURTME` (`$0373`). If `CAPEON` (`$55`) is nonzero, clears `HURTME`, `JUMPING` (`$4D`), and `INPAIN` (`$46`). Otherwise respects `NOPAIN` (`$037B`), checks a hardcoded boomerang deletion for `ANC0ID` (`$0C4A`) == `$05`, sets `IFRAMES` (`$031F`) to `$3A` if zero, plays SFX2 `$26` via `PlayLinkSFX2Panned`, deducts HP from `$7EF36D`, and transitions module `$10` to `$12` (death mode, submodule `$11` = `$01`) on `0` or `>= $A8` (comment: "kill Link if he has 0 HP or >=21"). If `LINKDO` (`$5D`) is nonzero, runs `HandleCapePassive` (`$07AE78`), then jumps via `LinkControlHandler.vectors` (`$078041`).
- Panned SFX helpers:
  - `PlayLinkSFX1Panned` (`$078021`) -> `$012D`
  - `PlayLinkSFX2Panned` (`$078028`) -> `$012E`
  - `PlayLinkSFX3Panned` (`$07802F`) -> `$012F`
  - All three call `GetLinkSFXPan` -> `bank_0D.asm` `CalculateLinkSFXPan` (`$0DBB67`).
- `GrantItemReceipt` (`$07999D`): Long entry (`RTL`) for granting items to Link; clears recoil/iframes (`$4D`, `$46`, `$031F`, `$0308`) if active, stores item ID `Y` into `$02D8`, and spawns `AncillaAdd_ItemReceipt` (`bank_09.asm`).

---

## State Dispatch Table (`bank_07.asm`)

`LinkControlHandler.vectors` (`$078041`) is indexed by `LINKDO` (`$7E005D`, referred to as `LINKSTATE` in source comments) `<< 1`:

| ID | Label | Address | Notes |
|---|---|---|---|
| `$00` | `LinkState_Default` | `$078109` | Standard movement; polls P2 B (`$F5` bit 7) to toggle `CHEAT` (`$037F`) per source comment; calls `HandleBunnyTransformation`. |
| `$01` | `LinkState_Pits` | `$0792CD` | Falling into pits; calls `JSL DrawLink` at `$07951A`. |
| `$02` | `LinkState_Recoil` | `$0786AF` | Knockback/recoil; also used by `$06`. |
| `$03` | `LinkState_SpinAttack` | `$07A7F4` | Spin attack; also used by `$1E`. |
| `$04` | `LinkState_Swimming` | `$079632` | Swimming. |
| `$05` | `LinkState_OnIce` | `$07886C` | **Unused/unreachable in gameplay** (confirms `symbols_wram.asm` line 1516): no gameplay code writes `#$05` to `$5D` (only `CMP #$05` checks remain; `bank_0C.asm` `$0CF648` `INC.b $5D` is attract mode). Updates `SOMPRI` (`$034E`) via `TileDetect_UnusedIce` (indoors) or `TileDetect_MainHandler` (OW), maps D-pad directly to `$27`/`$28` (`±$10` cardinal, `±$0A` diagonal), animates, and branches to `LinkState_Recoil` (`HandleChangeInZVelocity` also halves gravity). |
| `$06` | `LinkState_Recoil` | `$0786AF` | Shared with `$02`. |
| `$07` | `LinkState_Zapped` | `$07995C` | Electrocuted state. |
| `$08` | `LinkState_UsingEther` | `$07A4FF` | Increments `STOPSPR` (`$0FC1`). |
| `$09` | `LinkState_UsingBombos` | `$07A5E7` | Increments `STOPSPR` (`$0FC1`). |
| `$0A` | `LinkState_UsingQuake` | `$07A6C6` | Increments `STOPSPR` (`$0FC1`). |
| `$0B` | `LinkState_HoppingSouthOW` | `$078948` | Overworld south ledge hop. |
| `$0C` | `LinkState_HoppingHorizontallyOW` | `$078B6E` | Overworld horizontal ledge hop. |
| `$0D` | `LinkState_HoppingDiagonallyUpOW` | `$078DC0` | Overworld diagonal-up hop. |
| `$0E` | `LinkState_HoppingDiagonallyDownOW` | `$078E0F` | Overworld diagonal-down hop. |
| `$0F` | `LinkState_0F` | `$078C63` | Horizontal special-ledge hop (set by `CheckForWeirdLedges_Horizontal` `$07CA41`); applies state-indexed X speed and Y/Z offsets (`$20` for `$0F`, `$50` for `$10`), then branches to `LinkState_HandlingJump`. Shared with `$10`. |
| `$10` | `LinkState_0F` | `$078C63` | Shared with `$0F`. |
| `$11` | `LinkState_Dashing` | `$078F80` | Pegasus Boots dash. |
| `$12` | `LinkState_ExitingDash` | `$079158` | Exiting dash. |
| `$13` | `LinkState_Hookshotting` | `$07AB65` | Active hookshot; clears `HURTME` (`$0373`). |
| `$14` | `LinkState_CrossingWorlds` | `$07A99A` | Mirror/portal world warp. |
| `$15` | `LinkState_ShowingOffItem` | `$07999C` | Single `RTS`. |
| `$16` | `LinkState_Sleeping` | `$079A4A` | Checks `SLEEPMODE` (`$037C`). |
| `$17` | `LinkState_Bunny` | `$07839B` | Permanent Dark World bunny state. |
| `$18` | `LinkState_HoldingBigRock` | `$07847B` | Lifting/holding heavy rock. |
| `$19` | `LinkState_ReceivingEther` | `$07856A` | Ether medallion pedestal sequence. |
| `$1A` | `LinkState_ReceivingBombos` | `$0785F5` | Bombos medallion pedestal sequence. |
| `$1B` | `LinkState_ReadingDesertTablet` | `$078675` | Desert Prayer / Mudora tablet. |
| `$1C` | `LinkState_TemporaryBunny` | `$07835F` | Timed bunny beam transformation (`TEMPBUNTM` `$03F5`). |
| `$1D` | `LinkState_TreePull` | `$07B3FF` | Pulling/bonking tree (preceded by `LinkStrain` at line 10540). |
| `$1E` | `LinkState_SpinAttack` | `$07A7F4` | Shared with `$03`. |

*(Auxiliary state helper `LinkState_HandlingJump` sits at `$0789FF` outside the vector table.)*

---

## Y-Item Handlers (`bank_07.asm`)

Top-level item routines in `bank_07.asm`:
- `LinkItem_Rod` (`$079EDF`), `LinkItem_Hammer` (`$079F6B`), `LinkItem_Bow` (`$079FF6`), `LinkItem_Boomerang` (`$07A0AB`), `LinkItem_Bombs` (`$07A128`)
- `LinkItem_Bottle` (`$07A14B`), `LinkItem_RedPotion` (`$07A17C`), `LinkItem_GreenPotion` (`$07A1A9`), `LinkItem_BluePotion` (`$07A1D5`), `LinkItem_FairyBottle` (`$07A20B`), `LinkItem_BeeBottle` (`$07A223`)
- `LinkItem_Lamp` (`$07A23D`), `LinkItem_Powder` (`$07A283`), `LinkItem_ShovelAndFlute` (`$07A303`), `LinkItem_Shovel` (`$07A31C`), `LinkItem_Flute` (`$07A3CB`), `LinkItem_Book` (`$07A461`)
- `LinkItem_Ether` (`$07A484`), `LinkItem_Bombos` (`$07A559`), `LinkItem_Quake` (`$07A63B`), `LinkItem_Mirror` (`$07A90A`), `LinkItem_Hookshot` (`$07AB0E`)
- `LinkItem_Cape` (`$07ADAA`), `LinkItem_CaneOfSomaria` (`$07AEA9`), `LinkItem_CaneOfByrna` (`$07AF27`), `LinkItem_Net` (`$07AFE1`)

---

## Pose, Animation & Drawing (`bank_07.asm` & `bank_0D.asm`)

- **Animation logic lives in `bank_07.asm`** (not `bank_0D.asm`):
  - `HandleLinkAnimation_SetFacingDown` (`$07E686`)
  - `HandleLinkAnimation_FullLongEntry` (`$07E68F`)
  - `HandleLinkAnimation_MainEntry` (`$07E692`)
  - `HandleLinkAnimation_SwordPrimed` (`$07E77A`)
  - `HandleLinkAnimation_Bunny` (`$07E7B7`)
  - `HandleLinkAnimation_Swimming` (`$07E7E3`)
  - `HandleLinkAnimation_Dash` (`$07E878`)
- **Pose tables and OAM drawing live in `bank_0D.asm`**:
  - `LinkPoseData` (`$0D8000`) and `LinkAnimationPose` (`$0D85FB`) plus companion offset/index tables (`LinkAnimationAux1`, `LinkAnimationAux2`, `LinkAnimationWeaponIndex`, `LinkAnimationShieldIndex`, `LinkAnimationSwordY`/`X`, `LinkAnimationShieldY`/`X`, `LinkAnimationAux1Y`/`X`, `LinkAnimationAux2Y`/`X`, `LinkAnimationDataOffsets`, `LinkOAMBufferOffset`, `LinkObjectPriority`).
  - `DrawLink` (`$0DA18E`): Main player draw entry point (`RTL`), delegating through `ContinueDrawingLink` (`$0DA435`), `DrawLinksWeapon` (`$0DA5CE`), `DrawLinksShield` (`$0DA780`), `DrawLinksShadow` (`$0DA857`), `DrawLinksBody` (`$0DA94B`), and `FinalizeLinkDraw` (`$0DAA18`).

---

## Key WRAM State (`symbols_wram.asm`)

Grep `symbols_wram.asm` for additional player timers and flags; exact names for the core variables:

| Symbol | Address | Role (per `symbols_wram.asm` / usage) |
|---|---|---|
| `POSY` / `POSYH` | `$7E0020` / `$7E0021` | Link Y position (16-bit) |
| `POSX` / `POSXH` | `$7E0022` / `$7E0023` | Link X position (16-bit) |
| `POSZ` / `POSZH` | `$7E0024` / `$7E0025` | Link Z altitude (`$00` / `$FF` treated as grounded on conveyors) |
| `MOVEDIR` | `$7E0026` | Movement direction |
| `KNBY` / `KNBX` / `KNBZ` | `$7E0027`–`$7E0029` | Knockback velocity |
| `ANIMSTEP` | `$7E002E` | Animation step |
| `LDIR` | `$7E002F` | Facing direction (repo uses `LDIR`, not `LINKDIR`) |
| `INPAIN` / `JUMPING` | `$7E0046` / `$7E004D` | Damage/recoil flags |
| `CAPETIME` / `CAPEON` | `$7E004C` / `$7E0055` | Cape drain timer / active flag |
| `RABBIT` / `BUNNY` | `$7E0056` / `$7E02E0` | Bunny flags (`symbols_wram.asm` notes `RABBIT` and `BUNNY` are kept in sync and one is redundant) |
| `LINKDO` | `$7E005D` | Current state index into `LinkControlHandler.vectors` (repo uses `LINKDO`, not `LINKSTATE`) |
| `POOFING` / `POOFTIME` | `$7E02E1` / `$7E02E2` | Poof transition flag / timer |
| `CUTSCENE` | `$7E02E4` | Nonzero skips `LinkControlHandler` |
| `ACTA` | `$7E0308` | Carrying/action state flags |
| `IFRAMES` | `$7E031F` | Invulnerability frame counter |
| `LINKPALIL` / `LINKPALIH` | `$7E0346` / `$7E0347` | Palette swap mask (`$0E00` or `$0000`) between palette 0 and 7 depending on `COLROOM` |
| `HURTME` / `NOPAIN` | `$7E0373` / `$7E037B` | Queued damage / no-damage flag |
| `SLEEPMODE` | `$7E037C` | Sleeping state flag |
| `CHEAT` | `$7E037F` | Debug cheat toggle |
| `TEMPBUNTM` / `TEMPBUN` | `$7E03F5`–`$7E03F6` / `$7E03F7` | Temporary bunny timer / active flag |
| `COLROOM` / `COLROOMH` | `$7E0ABD` / `$7E0ABE` | Nonzero in rooms using sprite color math (comment: high byte unused) |
| `SWDGFXT` / `SWDGFXB` | `$7E0AC0` / `$7E0AC2` | Sword DMA source pointers (top/bottom, 16-bit) |
| `SHDGFXT` / `SHDGFXB` | `$7E0AC4` / `$7E0AC6` | Shield DMA source pointers (top/bottom, 16-bit) |
| `ITEMGFXT` / `ITEMGFXB` | `$7E0AC8` / `$7E0ACA` | Y-item DMA source pointers (top/bottom, 16-bit) |
| `HEADGFXT` / `HEADGFXB` | `$7E0ACC` / `$7E0ACE` | Link head DMA source pointers (top/bottom, 16-bit) |
| `BODYGFXT` / `BODYGFXB` | `$7E0AD0` / `$7E0AD2` | Link body DMA source pointers (top/bottom, 16-bit) |
| `AUXGFX1` / `AUXGFX2` | `$7E0AD4` / `$7E0AD6` | Link auxiliary part DMA source pointers |
| `STOPSPR` | `$7E0FC1` | Nonzero freezes sprites; cleared each frame in `Link` |
| `POSX2L` / `POSY2L` | `$7E0FC2` / `$7E0FC4` | Cached start-of-frame Link coordinates |

---

## Hazards & Cross-System Interactions

- **Ancilla spawns:** `bank_07.asm` makes extensive `JSL` calls to `AncillaAdd_*` / `Ancilla_AddHitStars` across `bank_08.asm` (e.g. `AncillaAdd_FireRodShot`, `AncillaAdd_BombosSpell`, `AncillaAdd_SomariaBlock`), `bank_09.asm` (e.g. `AncillaAdd_Bomb`, `AncillaAdd_Boomerang`, `AncillaAdd_Arrow`, `AncillaAdd_Hookshot`, `AncillaAdd_ItemReceipt`, `AncillaAdd_CapePoof`, `AncillaAdd_BunnyPoof`, `AncillaAdd_Splash`, `AncillaAdd_DashDust`), and `bank_1C.asm` (`AncillaAdd_SwordBeam`, `AncillaSpawn_SwordChargeSparkle`).
- **Cape drain:** `LinkControlHandler` only calls `HandleCapePassive` (`$07AE78`) when `LINKDO` (`$5D`) != `$00`. Inside `HandleCapePassive`, it verifies `CAPEON` (`$55`), `$0304 == $13`, and `$0304 == $0303`; otherwise it calls `ForciblyUnequipCape`. On timer expiry (`CAPETIME` `$4C`), it reloads from `CapeSapTimers,Y` (indexed by `$7EF37B`) and decrements magic (`$7EF36E`).
- **Bunny transformation:** `HandleBunnyTransformation` (`$0782D4`) checks `TEMPBUNTM` (`$03F5`/`$03F6`) and `TEMPBUN` (`$03F7`), returns early if already in `LINKDO` `$17` or `$1C`, clears carry bit (`$0309` bit 1 -> `$0308`), calls `ResetLinkProperties_A`, and scans front ancilla slots (`$0C4A,X`, `X = 4..0`) for Byrna sparks (`$30`). `LinkState_TemporaryBunny` (`$07835F`) manages the timed reversion and spawns `AncillaAdd_CapePoof`.
- **Conveyors:** Tile behaviors `$68`–`$6B` (both UW and OW tables in `bank_07.asm`) map to `TileBehavior_Conveyor_Upwards`/`Downwards`/`Leftwards`/`Rightwards` -> `TileBehavior_Conveyor`. `ApplyConveyorToLink` (`$07E5D9`) only runs when `$03F3` is nonzero and `POSZ` (`$24`) is `$00` or `$FF`.
- **`LINKPALIL` / `COLROOM`:** In `bank_0D.asm` `ContinueDrawingLink`, `LINKPALIL` (`$0346`) is zeroed when `COLROOM` (`$0ABD`) is nonzero (`$0DA47E`–`$0DA483`), swapping Link between sprite palettes 0 and 7 for color-math rooms (per `symbols_wram.asm`).
- **Dynamic per-frame DMA:** `bank_00.asm` `DoNMIUpdates` (`$0089E0`) DMAs Link's head/body/aux (from bank `$10`) and sword/shield/item tiles (from bank `$7E` decompressed 4bpp caches, per `symbols_wram.asm` comments) using the `$7E0AC0`–`$7E0AD7` pointer words every frame. See `graphics.md` if modifying Link tiles.
- **HUD rebuilds:** Potion/bottle handlers (`LinkItem_RedPotion`, `GreenPotion`, `BluePotion`, `FairyBottle`, `BeeBottle`) call `JSL RebuildHUD_long` (`bank_0D.asm`, `$0DFA78`).
