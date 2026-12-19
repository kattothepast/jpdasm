# Auxiliary Entities: Followers, Garnishes, and Overlords

## Load when
- Working on followers (Zelda, old man, Blind maiden, Frogsmith/Smithy, Locksmith, Kiki, purple chest, super bomb, telepathy), their 20-step trail, timed messages, mirroring, or dashing.
- Adding, debugging, or allocating garnishes (trails, sparkles, flames, falling tiles, debris) or inspecting `$7FF800+` `GRN*` arrays.
- Working on overlords (spawners, falling tiles, traps, moving floor, Armos coordinator, overworld boulder flag) or `$0B00`–`$0B57` `OL*` arrays.

## Skip when
- Working on regular 16-slot enemies/NPCs (see `sprites.md` instead).
- Working on 10-slot projectiles, bombs, item receipts, or medallions (see `ancilla.md` instead).

*Optional sibling references:* also read `sprites.md` for `HandleAllSprites` context, `palettes-oam.md` for OAM regions A–F, or `graphics.md` for follower VRAM DMA into `$8000`–`$87FF`.

---

## Frame Execution Order

All three systems are driven from `HandleAllSprites` (`bank_06.asm`, `$068328`) in this order:
1. `ResetOAMRegionBases` (`$06835E`)
2. `HandleUpperGarnishSlots_long` (`bank_09.asm`, `$09B06E`) — called at `$068361`
3. `HandleFollower` (`bank_09.asm`, `$099F7D`) — called at `$068365`
4. `Ancilla_Main` (`bank_08.asm`, `$088242`) — called at `$068394`
5. `HandleAllOverlords` (`bank_09.asm`, `$09B773`) — called at `$068398`
6. `HandleSingleSprite` loop for slots `X = $0F..$00` (`$06839F`–`$0683A8`)
7. `HandleLowerGarnishSlots_long` (`bank_09.asm`, `$09B07F`) — called at `$0683AA`

`DisableAllEntities` (`bank_09.asm`, `$09C22F`) clears sprites (preserving mirror portal `SPRITE 6C` outdoors), `GARNISH` (`$0FB4`), `GARNFIND` (`$0FF8`), `AVALANCHE` (`$0FFD`), all 8 overlord IDs (`$0B00,X`), and all 30 garnish IDs (`$7FF800,X`). `ResetAllSprites` (`bank_09.asm`, `$09C44E`) calls `DisableAllEntities` and falls into `ResetSpriteBuffers` (`$09C452`), which resets `HUDTIMER` (`$04B4`) to `$FE` unless `FOLLOWER` is `$0D` (super bomb).

---

## 1. Followers

### State & Trail Layout

| Symbol | Address | Size | Role (per `symbols_sram.asm` / `symbols_wram.asm`) |
|---|---|---|---|
| `FOLLOWER` | `$7EF3CC` | 1 | Active follower ID (`$00` = none, `$01`–`$0E`). Persisted in SRAM mirror. |
| `FOLLOWCYL`/`H`, `FOLLOWCXL`/`H` | `$7EF3CD`–`$7EF3D0` | 4 | Cached follower Y/X coordinates (low/high). |
| `FOLLOWERINOUT` | `$7EF3D1` | 1 | Cached `INDOORS` (`$1B`). |
| `FOLLOWERCLAYER` | `$7EF3D2` | 1 | Cached `LAYER` (`$EE`). |
| `FOLLOWERING` | `$7EF3D3` | 1 | `$00` = following, `$80` = not following (dropped/waiting). |
| `YELL` / `YELLH` | `$7E02CD`–`$7E02CE` | 2 | Countdown timer for periodic timed follower messages. |
| `FLWANIMIR` / `FLWANIMIW` | `$7E02CF` / `$7E02D3` | 1+1 | Read and write indices (`$00`–`$13`, wrapping at `$14`) into the 20-step trail. |
| `FLWHOOK` / `FLWHOOKI` | `$7E02D0` / `$7E02D1` | 1+1 | Hookshot-with-follower flag (forces game mode check) and cached `FLWANIMIW`. |
| `FLWGRABTIME` | `$7E02D2` | 1 | Cooldown timer blocking immediate re-grab after dropping a follower. |
| `FLWRTUFT` | `$7E02D7` | 1 | Animation step for follower tall-grass/shallow-water puddle. |
| `FLWTALKED` | `$7E02F2` | 1 | Dynamic bitfield of already-received follower messages. |
| `FLWNODRAW` | `$7E02F9` | 1 | When nonzero, suppresses drawing and forces a game mode check. |
| `FLWHO`–`FLWBGFXBH` | `$7E0AE8`–`$7E0AF3` | 12 | Head/body GFX offsets (`$0AE8`–`$0AEB`) and top/bottom GFX pointers (`$0AEC`–`$0AF3`). |
| `FOLLOWERYL`/`YH`/`XL`/`XH` | `$7E1A00`–`$7E1A4F` | 4×20 | 20-step position ring buffer (`+$14` stride: YL `$1A00`, YH `$1A14`, XL `$1A28`, XH `$1A3C`). |
| `FOLLOWERZ` | `$7E1A50` | 20 | 20-step altitude ring buffer. |
| `FOLLOWERLAYER` | `$7E1A64` | 20 | 20-step packed direction + layer priority ring buffer. |
| `GFX_FOLLOWER` | `$7EB940` | — | Decompressed follower graphics buffer (loaded by `LoadFollowerGraphics`, `bank_00.asm`, `$00D463`). |

### Dispatch & Entry Points

- `HandleFollower` (`bank_09.asm`, `$099F7D`, `RTL`): Sets `DB = $09`, exits if `FOLLOWER` (`$7EF3CC`) is `$00`.
  - **Master Sword telepathy (`$0E`):** Branches directly to `HandleFollowerMessageTrigger` (`$09A58A`) via `$099FBB`.
  - **Timed nagging messages (`.has_message`, `$099FA1`):** Checks `$05` (Zelda telepathy, timer `$0DF3`, `MESSAGE 001E`), `$09` (Locksmith, timer `$06F9`, `MESSAGE 0106`), and `$0A` (Kiki, timer `$0DF3`, `MESSAGE 011B`). On timer underflow, calls `ValidateAbilityToNag` (`bank_07.asm`, `$07F449`) and `PrepAndDisplayMessage` (`bank_1C.asm`). *Source comment bug at `$099FD7`:* Kiki's timer skips if `$8A & $40 != 0` (Dark World bit), with comment `"[BUG] ? Fails if in dark world"`.
  - `Follower_NoTimedMessage` (`$09A017`): Checks `FOLLOWERING` (`$7EF3D3`). If following, handles A-button drop/recoil for purple chest (`$0C`) and super bomb (`$0D`), then calls `FollowerGameModeTest` (`$09A0CD`).
  - `FollowerGameModeTest` (`$09A0CD`): Advances the 20-step trail at `FLWANIMIW` (`$02D3`, wrapping `$14 -> $00`) when Link moves (`$30 | $31 != 0`) and not blocked by cutscene (`$02E4`), submode `$0A`, overworld submode `$23`, or module `$0E` submodes `$01`/`$02`.
  - `RunFollower` (`$09A178`): Indexes `#FollowerVectors` (`$099F85`) by `FOLLOWER - 1`:

| ID | Name (`values.asm` `FOLLOWER XX`) | Handler in `#FollowerVectors` (`bank_09.asm`) |
|---|---|---|
| `$01` | Zelda | `Follower_BasicMover` (`$09A183`) |
| `$02` | Old man (stops on dash) | `Follower_OldMan` (`$09A304`) |
| `$03`, `$0B` | Unused old man | `Follower_OldManUnused` (`$09A40B`) |
| `$04` | Normal old man | `Follower_OldMan` (`$09A304`) |
| `$05`, `$0E` | Zelda rescue / Master Sword telepathy | `#Follower_Telepathy` (`$09A010`) |
| `$06` | Blind maiden | `Follower_BasicMover` (`$09A183`) |
| `$07`, `$08` | Frogsmith / Smithy | `Follower_BasicMover` (`$09A183`) |
| `$09` | Locksmith | `Follower_BasicMover` (`$09A183`) |
| `$0A` | Kiki | `Follower_BasicMover` (`$09A183`) |
| `$0C` | Purple chest | `Follower_BasicMover` (`$09A183`) |
| `$0D` | Super bomb | `Follower_BasicMover` (`$09A183`) |

### Init, OAM & Special Behaviors

- **Init / spawn:** `InitializeFollower` (`bank_09.asm`, `$099EE8`) seeds index 0 of `$1A00`–`$1A64` from Link's position, facing (`$2F >> 1`), and `FollowerPriority,Y` (`$EE`). `BecomeFollower` (`$099F25`) transitions an NPC into a follower. Cross-bank helpers include `Zelda_BecomeFollower` (`bank_05.asm`, line 19815), `Uncle_GrantNaggingFollower` (`bank_05.asm`, line 17072), and `OldMan_BecomeFollower` (`bank_1E.asm`, line 18431).
- **Layers & OAM:** `DoFollowerLayers` (`$09A43C`) reads `FOLLOWERCLAYER` (`$7EF3D2`). `AnimateAndDrawFollower` (`$09A8F3`) calls `ActuallyDrawFollower` (`$09A9EC`), which writes `$90`/`$92` (low/high OAM pointers into `$0800`/`$0A20`) directly from `.oam_region_offsets_a` or `.oam_region_offsets_b` (not via `AllocateOAMInRegion*`), selecting A vs B by comparing Link's Y (`$20`) against the follower's Y (`$00`) indexed by `LAYERING` (`$0FB3`). `CalculateFollowerOAMCoords` (`$09ABE5`) computes screen-relative coords.
- **Kiki (`$0A`):** In `Follower_BasicMover` (`$09A1AA`–`$09A1CF`), if Link is recoiling (`$4D != 0`) and blinking (`IFRAMES` `$031F != 0`), calls `Kiki_SpawnHandler_B` (`bank_1E.asm`, `$1EE6CA`) and clears `FOLLOWER`.
- **Blind maiden (`$06`):** In `Follower_BasicMover` (`$09A1D0`–`$09A207`), in room `$00AC` with the ceiling hole opened (`$7EF0CA & $0100 != 0`), calls `CheckBlindMaidenTrigger` (`bank_09.asm`, `$099E7C`); if carry set, begins transforming Blind using the trail coordinates at `FLWANIMIR`.
- **Purple chest (`$0C`) & Super bomb (`$0D`):** Can be dropped by pressing A (`$F6 & $80`) when grounded; super bomb also drops on recoil/fall (`$4D == $02` or `$5B == $02`), skips drop outdoors while in jumping `LINKDO` (`$5D`) `$08`–`$0A`, and re-grab is gated by `CheckFollowerProximityToLink` (`$09A47A`) and `FLWGRABTIME` (`$02D2`).
- **Dashing:** `FollowerReactionToDashing` (`bank_07.asm`, `$078F62`) and `FollowerDashReplacement` (`$078F71`) only flag follower `$02` (`$02` -> replaced by unused `$03`).
- **Mirroring:** `HandleFollowersAfterMirroring` (`bank_07.asm`, `$07AA8B`, called from `bank_00.asm`, `$00DB92`) drops purple chest (`$0C`) and super bomb (`$0D`, resetting `$04B4 = $FE`, `$04B5 = $00`) with `FOLLOWERING = $80` and clears `FOLLOWER`; also clears Locksmith (`$09`) and Kiki (`$0A`); swaps Frogsmith (`$07`) ↔ Smithy (`$08`) and calls `LoadFollowerGraphics` (`$00D463`).

---

## 2. Garnishes

### Slot Count & Upper/Lower Priority Split

Garnishes are lightweight visual/damage effects with **30 total slots** (`$00`–`$1D`, `$1E` bytes per array). Both runners short-circuit immediately if `GARNISH` (`$7E0FB4`) is `$00`.

- `HandleUpperGarnishSlots_long` (`bank_09.asm`, `$09B06E`, `RTL`): Calls `HandleScreenFlash` (`bank_1D.asm`, `$1DE9B6`) **first** (even when `GARNISH == $00`), then `HandleUpperGarnishSlots` (`$09B08C`) processes slots **`X = $1D` down to `$0F`** (15 slots; stops when `X == $0E`). Because it runs *before* regular sprites in `HandleAllSprites`, these slots receive earlier OAM priority.
- `HandleLowerGarnishSlots_long` (`bank_09.asm`, `$09B07F`, `RTL`): Runs `HandleLowerGarnishSlots` (`$09B097`) for slots **`X = $0E` down to `$00`** (15 slots) *after* all regular sprites.
- `GARNFIND` (`$7E0FF8`) is used as a rolling fallback index (`$1D` down to `$00`) by some spawners (e.g. `LaserBeam_BuildUpGarnish`, `BlindLaser_SpawnTrailGarnish`) when all 30 slots are full.

### WRAM Layout (`$7FF800`–`$7FFA1B`)

Each array is **30 bytes** (`$1E`, `GRN00_*`–`GRN1D_*` per `symbols_wram.asm`). Note the non-garnish gap between `GRN1D_9A4` and `GRN00_9FE`:

| Base | Range | Symbol | Role |
|---|---|---|---|
| `$7FF800` | `$7FF800`–`$7FF81D` | `GRN00_ID` | Garnish ID (`$00` = empty, `$01`–`$16`). |
| `$7FF81E` | `$7FF81E`–`$7FF83B` | `GRN00_YL` | Y position low. |
| `$7FF83C` | `$7FF83C`–`$7FF859` | `GRN00_XL` | X position low. |
| `$7FF85A` | `$7FF85A`–`$7FF877` | `GRN00_YH` | Y position high. |
| `$7FF878` | `$7FF878`–`$7FF895` | `GRN00_XH` | X position high. |
| `$7FF896` | `$7FF896`–`$7FF8B3` | `GRN00_VY` | Y velocity. |
| `$7FF8B4` | `$7FF8B4`–`$7FF8D1` | `GRN00_VX` | X velocity. |
| `$7FF8D2` | `$7FF8D2`–`$7FF8EF` | `GRN00SUBVY` | Y sub-velocity. |
| `$7FF8F0` | `$7FF8F0`–`$7FF90D` | `GRN00SUBVX` | X sub-velocity. |
| `$7FF90E` | `$7FF90E`–`$7FF92B` | `GRN00_TIMER` | Auto-decremented lifetime timer; clears `GRN00_ID` on reaching `$00` (paused when `$11 | STOPSPR != 0`, except ID `$05`). |
| `$7FF92C` | `$7FF92C`–`$7FF949` | `GRN00_MOM` | Spawning parent sprite slot (or subtype for garnish `$16`). |
| `$7FF94A` | `$7FF94A`–`$7FF967` | `GRN00_94A` | Unused (zero references in `bank_00.asm`–`bank_1F.asm`; reserved 30-byte array). |
| `$7FF968` | `$7FF968`–`$7FF985` | `GRN00_LAYER` | Layer (`$00` = upper, nonzero = lower). |
| `$7FF986` | `$7FF986`–`$7FF9A3` | `GRN00_986` | Unused (zero references in `bank_00.asm`–`bank_1F.asm`; reserved 30-byte array). |
| `$7FF9A4` | `$7FF9A4`–`$7FF9C1` | `GRN00_9A4` | Unused (zero references in `bank_00.asm`–`bank_1F.asm`; reserved 30-byte array). |
| `$7FF9C2` | `$7FF9C2`–`$7FF9D1` | `SPR0TILE` | *Not garnish:* 16-byte sprite current tile type array (`UNUSED_7FF9D2` follows for `$2C` bytes). |
| `$7FF9FE` | `$7FF9FE`–`$7FFA1B` | `GRN00_9FE` | Per-garnish tile/OAM attribute parameter (see below). |

### `GRN00_9FE` (`$7FF9FE`) — All 6 Verified Sites

Marked `TODO` in `symbols_wram.asm`, `$7FF9FE,X` is a visual frame/attribute byte used by exactly three garnish types (3 writers, 3 readers):
- **Write 1:** `bank_1E.asm` `LaserBeam_BuildUpGarnish` (`$1EA488`, write at `$1EA4D5`) — copies `SPR0ANIM,Y` (`$0DC0,Y`) for garnish `$04`.
- **Write 2:** `bank_1D.asm` `BlindLaser_SpawnTrailGarnish` (`$1DA0B1`, write at `$1DA0DE`) — copies `SPR0ANIM,Y` (`$0DC0,Y`) for garnish `$0F`.
- **Write 3:** `bank_06.asm` `ThrowableScenery_ScatterIntoSmallerDebris` (`$06ACA9`, write at `$06ACF1`) — stores `$05` for garnish `$16`.
- **Read 1:** `bank_09.asm` `Garnish0F_BlindLaserTrail` (`$09B591`, read at `$09B59E`) — indexes `.char-7,Y` for OAM tile character.
- **Read 2:** `bank_09.asm` `Garnish04_LaserTrail` (`$09B5BB`, read at `$09B5C8`) — indexes `.char,Y` for OAM tile character.
- **Read 3:** `bank_09.asm` `Garnish16_ThrownItemDebris` (`$09F0CB`, read at `$09F0CE`) — stores into `$05`, ORed into `.prop,X` at `$09F147` for OAM property/palette bits.

### Dispatch, OAM & IDs

`HandleSingleGarnish` (`bank_09.asm`, `$09B0B6`) stores `X` into `$0FA0`, allocates OAM bytes using `.object_allocation-1,Y` (`$09B0A0`, mostly `$04`; `$08` for `$11`/`$15`; `$10` for `$16`):
- If `LAYERING` (`$0FB3`) is `$00`: calls `AllocateOAMInRegionA` (`$09B10C`).
- Else if `GRN00_LAYER,X` (`$7FF968,X`) is `$00`: `AllocateOAMInRegionD` (`$09B0FE`); if nonzero: `AllocateOAMInRegionF` (`$09B0F0`).

Dispatches via `.vectors` (`$09B124`) using `ID - 1` (`values.asm` `GARNISH XX`):
- `$01` `Garnish01_FireSnakeTail` (`$09B6C0`) · `$02` `Garnish02_MothulaBeamTrail` · `$03` `Garnish03_FallingTile` · `$04` `Garnish04_LaserTrail` · `$05` `Garnish05_SimpleSparkle` · `$06` `Garnish06_ZoroTrail` · `$07` `Garnish07_BabasuFlash` · `$08` `Garnish08_KholdstareTrail` · `$09` `Garnish09_LightningTrail` · `$0A` `Garnish0A_CannonSmoke` · `$0B` `Garnish0B_WaterTrail` · `$0C` `Garnish0C_TrinexxIceBreath` · **`$0D` `$0000` (NULL POINTER — fatal if spawned)** · `$0E` `Garnish0E_TrinexxFireBreath` · `$0F` `Garnish0F_BlindLaserTrail` · `$10` `Garnish10_GanonBatFlame` · `$11` `Garnish11_WitheringGanonBatFlame` · `$12` `Garnish12_Sparkle` · `$13` `Garnish13_PyramidDebris` · `$14` `Garnish14_KakKidDashDust` · `$15` `Garnish15_ArrghusSplash` · `$16` `Garnish16_ThrownItemDebris` (`$09F0CB`).

Shared helpers in `bank_09.asm`: `Garnish_PrepOAMCoord` (`$09B5DE`), `Garnish_FinalizeSmallOAMObject` (`$09B5D6`), `Garnish_FinalizeBigOAMObject` (`$09B70C`), `Garnish_CheckDamageToLink` (`$09B459`, used by `$09`/`$0C`/`$10`). Key spawners: `GarnishSpawn_PyramidDebris` (`bank_09.asm`, `$09B1BD`), `SpawnPoofGarnish` (`bank_05.asm`, `$05AB9C`), `RunningMan_SpawnDustGarnish` (`bank_1A.asm`, `$1AFB2C`), `#GarnishSpawn_Sparkle` (`bank_1E.asm`, `$1EA007`, starts at `X = $1D`), and `GarnishSpawn_Sparkle_limited` (`bank_1E.asm`, `$1EA001`, starts at `X = $0E` so it only claims lower-priority slots).

---

## 3. Overlords

### Overview & Slot Count

Overlords are invisible controller/hazard actors (spawners, falling floors, traps, cannon coordinators, position markers) that do not consume regular sprite slots, run without automatic OAM allocation, and have **8 total slots** (`$00`–`$07`, `X = $07` down to `$00`).

### WRAM Layout (`$7E0B00`–`$7E0B57`)

| Range | Symbol | Size | Role (`symbols_wram.asm`) |
|---|---|---|---|
| `$7E0B00`–`$7E0B07` | `OL0ID`–`OL7ID` | 8 | Overlord ID (`$00` = empty, `$01`–`$1A`). |
| `$7E0B08`–`$7E0B0F` | `OL0XL`–`OL7XL` | 8 | X position low. |
| `$7E0B10`–`$7E0B17` | `OL0XH`–`OL7XH` | 8 | X position high. |
| `$7E0B18`–`$7E0B1F` | `OL0YL`–`OL7YL` | 8 | Y position low. |
| `$7E0B20`–`$7E0B27` | `OL0YH`–`OL7YH` | 8 | Y position high. |
| `$7E0B28`–`$7E0B2F` | `OL0TA`–`OL7TA` | 8 | General timer A (not auto-decremented). |
| `$7E0B30`–`$7E0B37` | `OL0TB`–`OL7TB` | 8 | General timer B (not auto-decremented; zeroed in `InitSpawnedOverlord` `$09C877`, preloaded in `LoadSingleUnderworldOverlord` to `$FF` for `$03` at `$09C43B` and `$A0` for `$0A`/`$0B` at `$09C44A`). Used by overlords `$03` (`$09BF6D`), `$04` (`$09BD9D`), `$07` (`$09BD50`), `$08` (`$09BCC3`), `$09` (`$09BC7B`), `$0A`–`$0F` (`$09BBB2`; also cleared by `Ganon_SpawnFallingTilesOverlord` `$1D9108`), `$10`–`$13` (`$09BAB5`), `$14` (`$09BA00`), `$15` (`$09B986`), `$16` (`$09B8D1`), and `$19` (`$1DEBF3` phase timer; slots `0`–`5` also hold Armos target Y-low at `$1DEC5A`/`$1DEC70`/`$1DED9F`, read at `$05A17D`/`$05A199`). Repurposed as boss scratchpad by Helmasaur King (`$0B30`–`$0B33`, `$1E800D`), Ganon fire bats (`$1D8C04`/`$1D8E5B`), and Arrghus puffs (`$1EB7F6`). |
| `$7E0B38`–`$7E0B3F` | `OL0TC`–`OL7TC` | 8 | Activation latch (not a timer; zeroed in `InitSpawnedOverlord` `$09C87D`). Used only by falling-tile overlords `$0A`–`$0F` (`Overlord0A_FallingSquare`–`Overlord0F_FallingTiles_SouthToNorth`, read `$09BBB7` / `INC` `$09BBD8`: `0` = waiting for camera alignment, nonzero = active). Overlapped by Arrghus puff orbit Y-low coords (`ControlArrghi` `$1EB7F6` writing `$0B30,Y` for `Y = 0..$0C`; read via `$0B2F,X` at `$069229` and `$1EB937`). |
| `$7E0B40`–`$7E0B47` | `OL0LAYER`–`OL7LAYER` | 8 | Layer (`$00` = upper, `$01` = lower). |
| `$7E0B48`–`$7E0B57` | `OL0SCRL`/`H`–`OL7SCRL`/`H` | 16 | 16-bit per-slot screen/tile coordinate cache (2 bytes/slot). |

Related scalars: `HOMESLOT` (`$7E0FDE`, set by `Overlord01_PositionTarget` `$09C01E` to its own slot index `X`), `AVALANCHE` (`$7E0FFD`, nonzero enables overworld boulders), `BOULDER` (`$7E0FFE`, boulder frame counter).

### Execution & Dispatch

- `HandleAllOverlords` (`bank_09.asm`, `$09B773`, `RTL`): Calls `.main` (`$09B77E`), then `SpawnBoulder` (`$09B714`).
- `.main` exits immediately when `SUBMODE | STOPSPR` (`$11 | $0FC1`) is nonzero; otherwise loops `X = $07..$00` and calls `Overlord_ExecuteSingle` (`$09B793`) for nonzero `OL0ID,X`.
- `Overlord_ExecuteSingle` calls `Overlord_CheckIfActive` (`$09C08D`, exits early indoors), then dispatches via `.vectors` (`$09B7A8`) on `ID - 1` (`values.asm` `OVERLORD XX`):
  - `$01` `Overlord01_PositionTarget` (`$09C01E`) · `$02` `Overlord02_FullRoomCannons` · `$03` `Overlord03_VerticalCannon` · `$04` `Overlord04_Unused` (`$09BD9D`, unused Stalfos spawner) · `$05` `Overlord05_FallingStalfos` · `$06` `Overlord06_BadSwitchSnake` · `$07` `Overlord07_MovingFloor` (`$09BD3F`, note hardcoded slot 0 check on `$0DD0` per comment) · `$08` `Overlord08_BlobSpawner` · `$09` `Overlord09_WallmasterSpawner` · `$0A` `Overlord0A_FallingSquare` · `$0B` `Overlord0B_FallingBridge` · `$0C` `Overlord0C_FallingTiles_WestToEast` · `$0D` `Overlord0D_FallingTiles_NorthToSouth` · `$0E` `Overlord0E_FallingTiles_EastToWest` · `$0F` `Overlord0F_FallingTiles_SouthToNorth` · `$10`–`$13` `Overlord10`–`13_PirogusuSpawner` (`left`/`right`/`top`/`bottom`) · `$14` `Overlord14_TileRoom` · `$15` `Overlord15_WizzrobeSpawner` · `$16` `Overlord16_ZoroSpawner` · `$17` `Overlord17_PotTrap` · `$18` `Overlord18_InvisibleStalfos` · `$19` `Overlord19_ArmosCoordinator_bounce` (`$09B7DC` → `JSL Overlord19_ArmosCoordinator`, `bank_1D.asm`, `$1DEBEB`) · `$1A` `Overlord1A_BadSwitchBomb`.

### Loading & Outdoor `$F3`/`$F4` Interaction

- **Underworld:** `LoadUnderworldSprites` (`bank_09.asm`, `$09C290`) detects an overlord at `$09C353` when the entry's X/type byte is `>= $E0`, calls `LoadSingleUnderworldOverlord` (`$09C3E8`), and decrements the sprite slot counter `$02` so it consumes no sprite slot.
- **Overworld `$F4` (boulder spawner):** In `LoadOverworldSprites` (`bank_09.asm`, `$09C4AC`), raw ROM sprite ID `$F4` is intercepted at `$09C51C` (`CMP.b #$F4`), increments `AVALANCHE` (`$0FFD`), and skips insertion into the overworld sprite table (matching `values.asm` line 433).
- **Overworld `$F3` (becomes overlord `$01`):** Cached overworld sprite IDs in `[$05]` are stored as `raw_id + 1` (per comment at `$09C77A`). `LoadSingleOverworldSprite` (`$09C770`) branches to `LoadSingleOverworldOverlord` (`$09C80B`) when `[$05] >= $F4` (raw `$F3`). `LoadSingleOverworldOverlord` sets the aliveness mask bit, saves `$00` to `OL0SCRL,X`, and computes `SBC.b #$F3` (`$09C82E`), turning raw `$F3` into overlord ID **`$01`** (`Overlord01_PositionTarget`, matching `values.asm` line 432). For ID `$01`, it also adds `+$08` to `OL0XL,X` (`$09C83F`).
- **Boulder spawning:** `SpawnBoulder` (`$09B714`) runs outdoors when `AVALANCHE` (`$0FFD`) is nonzero and `$11 | $0FC1 == 0`. It increments `BOULDER` (`$0FFE`) and spawns `SPRITE C2` (boulder) when **`BOULDER & $3F == 0`** (every 64 frames, `$09B72A`). *Note:* the `symbols_wram.asm` comment on `BOULDER` says "bottom 4 bits", which disagrees with the actual `AND.b #$3F` mask (bottom 6 bits) in code.
