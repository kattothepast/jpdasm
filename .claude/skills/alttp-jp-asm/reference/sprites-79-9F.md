# Sprite AI: $79–$9F

## Load when
- Tracing active AI states, transitions, spawns, messages, or quirks for sprite IDs `$79`–`$9F` (39 IDs; none are unused/`NULL`).
- Checking routines dispatched through `bank_1E.asm` `SpriteModule_Active_bank1E` (`$1E8B11`, `.main` `$1E8B19` with `SBC.b #$79`, entered via `bank_06.asm` `SpriteModule_Active_bank1E_bounce` `$06BFF7`).

## Skip when
- Inspecting raw per-sprite scratch WRAM field lists (read `resources/sprites.txt` directly).
- Working on the generic sprite engine, slot arrays, OAM allocation, or cross-bank motion helpers (also read `sprites.md` if needed).
- Tracing sprite IDs outside `$79`–`$9F`.

*Optional references:* also read `sprites.md` for engine dispatch/helpers and `resources/sprites.txt` for per-sprite WRAM slot layouts.

---

### `$79` Bee — `bank_1E.asm` `Sprite_79_Bee` (`$1EDC55`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Bee_DormantHive`, `Bee_Main` (`$1EDD3F`), `Bee_Captured` (`$1EDDEB`).
- **Behavior & transitions:** `DormantHive` waits while `$0E90,X != 0`, then deletes itself and spawns up to 12 (`$0C`) `$79` bees in state `1` via `SpawnBeeFromHive` (`$1EDC89`, with `InitializeSpawnedBee` setting random `BeeSpeedSlow`, lifetime `64`/`255`, and `$0F10,Y = $60`). `Bee_Main` and `Bee_Captured` handle buzzing/net capture; also includes helper spawning `$B2` (Good Bee / player bee).

### `$7A` Agahnim — `bank_1E.asm` `Sprite_7A_Agahnim` (`$1ED32A`)
- **States:** `JumpTableLocal` on `$0D80,X` (11 states): `Agahnim_ChooseFirstMove` (`$1ED4E6`), `Agahnim_HelloLightWorld`, `Agahnim_EmergeFromShadow`, `Agahnim_Attack` (`$1ED560`), `Agahnim_ChooseWarpSpot`, `Agahnim_MoveTowardsWarp`, `Agahnim_HelloDarkWorld`, `Agahnim_CreateClones` (`$1ED476`), `Agahnim_ExorciseGanon` (`$1ED3D4`), `Agahnim_UncloneSelf` (`$1ED402`), `Agahnim_SpinToPyramid` (`$1ED370`).
- **Behavior & transitions:** Resets `$0DF0,X = $20`, frame `0`, and direction `3` while off-screen (`$0F00,X != 0`); sets `$0BA0,X = 1` each frame (contact-harmless/untargetable directly unless opened by state). Handles both Agahnim 1 (ending with `SpinToPyramid` -> `PrepareDungeonExitFromBossFight` and `PaletteFilter_Sprite5Left`) and Agahnim 2 (clones via `CreateClones`, remerging in `UncloneSelf`, and `ExorciseGanon`).
- **Quirks:** `Agahnim_SpinToPyramid` has `AND.b #$00` before `BNE` (`$1ED39A`, tagged `; [DUMB] and [WEIRD]`), so rotation speed `$0F80,X` always increments until `$FF`.

### `$7B` Agahnim's Balls — `bank_1E.asm` `Sprite_7B_AgahnimBalls` (`$1EDA3C`)
- **States:** `$0DA0,X != 0` `BlueBall` (`$1EDA41`), `0` `YellowBall` (`$1EDA50`); `$0D80,X != 0` jumps to `AgahnimBalls_DrawTrail`.
- **Behavior & transitions:** `BlueBall` homes toward Link at speed `$20` while `$0DF0,X != 0` and explodes on tile collision; `YellowBall` flashes palette and can be reflected (`$0D90,X != 0`).
- **Quirks:** Reflected collision hardcodes Agahnim in **sprite slot `0`** (`LDA.w $0BA0`, `LDX.b #$00`, `JSL DamageAgahnimWithBalls`).

### `$7C` Green Stalfos (Skulls / Floating) — `bank_1E.asm` `Sprite_7C_GreenStalfos` (`$1ED293`)
- **States:** Single-state (also used with orange palette in Turtle Rock per source comment).
- **Behavior & transitions:** Checks if Link faces it (`$002F == .direction,Y`). When Link looks away, accelerates `$0DA0,X` up to `4` every 8 frames and moves toward Link via `ApplySpeedTowardsLink_long`; when Link faces it, sets `$0D90,X = 1` and decelerates `$0DA0,X` down to `0` every 16 frames.

### `$7D` Big Spike — `bank_1E.asm` `Sprite_7D_BigSpike` (`$1ECF41`)
- **States:** Manual `$0D80,X`: `0` idle, `1` lunging (`.in_motion`), `2` retracting (`.retracting`).
- **Behavior & transitions:** Triggers when Link aligns within `±$10` on X or Y, launching toward Link at speed `±32` for `64` frames (horizontal) or `56` frames (vertical). Stops on tile collision or timer expiry, sets `$0DF0,X = $60`, and retracts at `±16` to its origin.

### `$7E`–`$7F` Firebar (Clockwise / Counterclockwise) — `bank_1E.asm` `Sprite_7E_Firebar_Clockwise` / `Sprite_7F_Firebar_Counterclockwise` (`$1ED014`)
- **States:** Single-state.
- **Behavior & transitions:** Stacked aliases. `Firebar_Main` (`$1ED043`) computes radial offsets from 9-bit angle (`$0D90,X`/`$0DA0,X`) via `TrigTable` (spacing `$40`). Rotation index is `ID - $7E`, with `+2` hardcoded in Ice Palace (`$040C == $12`).
- **Quirks:** `resources/sprites.txt:1196` has a typo listing `$7F` as `SPRITE 7E @ $1ED014 - FIREBAR COUNTERCLOCKWISE`.

### `$80` Firesnake — `bank_1E.asm` `Sprite_80_Firesnake` (`$1ED1CB`)
- **States:** Single-state.
- **Behavior & transitions:** Cycles HV flip every 4 frames, spawns trail segments via `SpawnFiresnakeSegment` (`$1ED233`) every 8 frames, and moves cardinally at `±24`, randomly picking a new direction from `SharedDirections` on tile collision.
- **Quirks:** Checks `$0D90,X != 0` to wait on `$0DF0,X` and delete self—an unused/unimplemented kill flag (per source comment).

### `$81` Hover — `bank_1E.asm` `Sprite_81_Hover` (`$1ECBFC`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Hover_Idle`, `Hover_Move`.
- **Behavior & transitions:** Forces OAM priority `$30`; resets to `Idle` on recoil (`$0EA0,X != 0`). In `Idle`, waits for `$0DF0,X`, picks the diagonal quadrant toward Link, sets H-flip, zeroes velocity, and darts for `$0C`–`$1B` frames with `±1` acceleration.

### `$82` Antifairy Circle — `bank_1E.asm` `Sprite_82_AntifairyCircle` (`$1ECB91`)
- **States:** Single-state.
- **Behavior & transitions:** Draws via `SpriteDraw_Antifairy` and orbits by bouncing X/Y velocities between `±.speed_max` via `$0D90,X`/`$0DA0,X`. When both velocities are nonzero and `CheckIfRoomIsClear` returns carry, transforms in-place into `$15` (`Antifairy`) at diagonal speed `±$10`.

### `$83`–`$84` Green / Red Eyegore (and Mimic / Goriya) — `bank_1E.asm` `Sprite_83_GreenEyegore` / `Sprite_84_RedEyegore` (`$1EC795`)
- **States:** Stacked aliases. `$0DA0,X != 0` runs `Mimic` (`$1EC79D`, single-state). Otherwise `Eyegore` (`$1EC833`) runs `JumpTableLocal` on `$0D80,X`: `Eyegore_Dormant`, `Eyegore_WakingUp`, `Eyegore_Chase`, `Eyegore_GoToSleep`.
- **Behavior & transitions:** `Mimic` mirrors D-pad input (`$F0 & $0F`; `$84` offsets table by `+$10` and fires `Sprite_SpawnFirePhlegm` when aligned `±$08` and facing Link). `Eyegore` keeps deflect bits set (`$0E60,X |= $40`, `$0CAA,X |= $04`) while dormant, wakes when Link enters `±$30`, chases, and returns to sleep.

### `$85` Yellow Stalfos — `bank_1E.asm` `Sprite_85_YellowStalfos` (`$1EC379`)
- **States:** `JumpTableLocal` on `$0D80,X`: `YellowStalfos_Descend`, `YellowStalfos_TrackLink`, `YellowStalfos_DecapitateSelf`, `YellowStalfos_RegretDecapitatingSelf`, `YellowStalfos_Ascend`, `YellowStalfos_Collapsed`.
- **Behavior & transitions:** On first frame (`$0D90,X == 0`), deletes itself if spawning on a solid tile; otherwise plays `SFX2.20` and drops in. If sword level `$7EF359 >= 3`, takes normal recoil; below level 3, damage (`$0EF0,X != 0`) collapses it into state `5` (`$0DF0,X = $FF`).

### `$86` Kodongo — `bank_1E.asm` `Sprite_86_Kodongo` (`$1EC0FD`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Kodongo_MakeDecision`, `Kodongo_Move`, `Kodongo_ShootFire` (`$1EC1D0`).
- **Behavior & transitions:** Picks a random cardinal direction, walks at `±16` (`Sixteen_X`/Y) reversing on tile collision, and periodically enters `ShootFire` to spawn `$87` via `Kodongo_SpawnFire` when `$0DF0,X == $30`.
- **Quirks:** `Kodongo_MakeDecision` loops on `.try_new_direction` until finding a non-solid direction; spawning enclosed in solid tiles hardlocks (source comment).

### `$87` Kodongo Fire — `bank_1E.asm` `Sprite_87_KodongoFire` (`$1EC26E`)
- **States:** `$0DF0,X != 0` runs `LingeringFlame` (`$1EC2CE`); `0` flies as a projectile.
- **Behavior & transitions:** Flies while cycling HV flip every 4 frames; on Link contact or tile collision, plays `SFX2.2A` and becomes `LingeringFlame` for `$7F` frames before deleting itself.
- **Quirks:** Attacking `LingeringFlame` (`CheckDamageFromLink_long`) decrements `$0DF0,X` an extra time per frame, extinguishing it faster.

### `$88` Mothula — `bank_1E.asm` `Sprite_88_Mothula` (`$1EBE78`)
- **States:** Calls `Mothula` (`$1EBE82`) + `Mothula_HandleSpikes` (`$1EC082`). `JumpTableLocal` on `$0D80,X`: `Mothula_Dormant`, `Mothula_WakeUp`, `Mothula_ActLikeAMoth`, `Mothula_FireBeams` (`$1EBFB3`).
- **Behavior & transitions:** Resets to state `0` if stunned (`$0DD0,X == $0B`). Rises to `Z = $18` flapping (`SFX3.02`), drifts toward Link, fires `$89` beams in `FireBeams`, and receives `$20` frames of invulnerability (`$0EE0,X`, `$0E60,X = $40`) after recoil hits `6`. `Mothula_HandleSpikes` periodically animates/spawns moving `$8A` spike blocks.

### `$89` Mothula Beam — `bank_1E.asm` `Sprite_89_MothulaBeam` (`$1EBB3C`)
- **States:** Single-state.
- **Behavior & transitions:** Flips V-flip every 2 frames, damages Link, deletes itself on tile collision once `$0DF0,X == 0`, and spawns `GARNISH 02` trail entries (`$7FF800,X`, scanning `$0E..$00`, timer `$10`) every 4 frames.

### `$8A` Spike Block — `bank_1E.asm` `Sprite_8A_SpikeBlock` (`$1EBCE2`)
- **States:** `$0E90,X != 0` runs `SpikeBlock_ByMothula` (`$1EBD1D`); `0` is a standard horizontal slider.
- **Behavior & transitions:** Standard block moves horizontally, reversing `$0D50,X` (`SFX2.05`, `$0DF0,X = 4` cooldown) on wall or statue collision (`SpikeBlock_CheckStatueCollision`). Mothula's variant allocates Region B OAM, updates tilemap on spawn, jiggles for `$40` frames, then slides across the room.

### `$8B` Gibdo — `bank_1E.asm` `Sprite_8B_Gibdo` (`$1EB9A3`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Gibdo_Turn`, `Gibdo_Walk`.
- **Behavior & transitions:** Smoothly rotates 8-step facing `$0DE0,X` every 8 frames toward cardinal target `.target_direction`, then walks at speed `±16` for `$30`–`$4F` frames before turning again.

### `$8C` Arrghus — `bank_1E.asm` `Sprite_8C_Arrghus` (`$1EB42D`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Arrghus_Move`, `Arrghus_MakeDecision`, `Arrghus_PuffAttack`, `Arrghus_JumpUp`, `Arrghus_SmashDown`, `Arrghus_PingPong`.
- **Behavior & transitions:** Forces OAM priority `$30`, sets `$0B0C = 1`, and coordinates `$8D` Arrghi via `ControlArrghi`. Taking damage (`$0EF0,X & $7F == 2`) triggers `Arrghus_BOING` and sets `$0E60,X = $40`. In phase 2, jumps to `Z = $E0`, snaps over Link (`$22`/`$20`), smashes down, and ping-pongs off walls (`$0D80,X == 5`).
- **Quirks:** Skips `CheckIfActive_bank1E` when `$0DD0,X == $09` and `$0F70,X >= $60` (source comment: "This is why Josh's 17 frame save works.").

### `$8D` Arrghi — `bank_1E.asm` `Sprite_8D_Arrghi` (`$1EB8BE`)
- **States:** Single-state (hookshot drag index `$0DA0,X`; attached vs detached `$0D80,X`).
- **Behavior & transitions:** While attached (`$0D80,X == 0`), copies orbit coordinates from `$0B0F`–`$0B3F,X`. While dragged (`$0DA0,X != 0`), locks to ancilla `Y = $0DA0,X - 1` (`$0C04`/`$0C18`/`$0BFA`/`$0C0E,Y`), sets palette `$05`, and clears `$0E60,X` bit 6 so it becomes vulnerable; releasing enters `$0D80,X = 1` with `$20` frames of harmlessness.

### `$8E` Terrorpin — `bank_1E.asm` `Sprite_8E_Terrorpin` (`$1EB269`)
- **States:** `JumpTableLocal` on `$0DA0,X`: `Terrorpin_RightsideUp`, `Terrorpin_UpsideDown` (`$1EB308`).
- **Behavior & transitions:** Invulnerable to Link attacks while `$0E10,X != 0`; `Terrorpin_CheckForHammer` (`$1EB39D`) flips it. Right-side up, deflects attacks (`$0E60,X |= $40`, `$0CAA,X = 4`) and walks at `±8` (or `±12` when `$0ED0,X != 0`).
- **Quirks:** Contains `UNREACHABLE_1EB290`. In `RightsideUp` (`$1EB2B1–$1EB2B6`), `AND.b #$03` is followed by `AND.b #$30` (always zero), so it always turns toward Link instead of only sometimes.

### `$8F` Blob — `bank_1E.asm` `Sprite_8F_Blob` (`$1EAFFC`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Blob_Hidden`, `Blob_Peeking`, `Blob_Falling`, `Blob_Active`.
- **Behavior & transitions:** In `Hidden`, uses a wider harmless hitbox (`$0F60,X |= $09`, `$0E40,X |= $80`); on overlap with Link, snaps above Link's position (`Y + 8`) and peeks for `$7F` frames before falling and becoming active (vulnerable from state `2` onward).
- **Quirks:** `$0E90,X != 0` block (`$1EB003`, marked `; [UNUSED] ?`) tests tile collision and deletes self on hit or plays `SFX2.20`.

### `$90` Wallmaster — `bank_1E.asm` `Sprite_90_Wallmaster` (`$1EAEA4`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Wallmaster_Descend`, `Wallmaster_Grab`, `Wallmaster_Ascend`.
- **Behavior & transitions:** Forces OAM priority `$30`; clears `$02E4`/`$037B` if no longer in state `$09`. Descends with gravity (`-3`, cap `$C0`), grabs Link (`$0D90,X != 0`), locks Link's coordinates to itself (`$02E4 = $037B = 1`), and once carried off the top of the screen calls `DragToLastEntrance` + `InitializeLink`.

### `$91` Stalfos Knight — `bank_1E.asm` `Sprite_91_StalfosKnight` (`$1EAAA7`)
- **States:** `JumpTableLocal` on `$0D80,X`: `StalfosKnight_Hidden`, `StalfosKnight_EnterBattle`, `StalfosKnight_Idle`, `StalfosKnight_ScanForOpponents`, `StalfosKnight_Squat`, `StalfosKnight_HopAround`, `StalfosKnight_Crumble` (`$1EAC77`), `StalfosKnight_CelebrateStandingUp`.
- **Behavior & transitions:** Drops from `Z = $90` (`SFX2.20`) when Link touches its hidden trigger box (`$0F60,X = $09`). Taking a hit (`$0EF0,X & $7F == 1`) collapses it into `Crumble` for `$FF` frames.
- **Quirks:** Directly patches `DMGTABLE` at `$7F6918 = $02` (bomb damage) when collapsing so bombs can finish it off.

### `$92` Helmasaur King — `bank_1E.asm` `Sprite_92_HelmasaurKing` (`$1E8039`)
- **States:** `$0DB0,X < 0` runs `HelmasaurKing_MaskDebris` (`$1E803E`, bouncing shards). Otherwise `HelmasaurKing_Main` (`$1E8082`) handles state `$06` -> `$04` death explosion (`$0DF0,X = $E0`) or `HelmasaurKing_Alive` `JumpTableLocal` on `$0D80,X`: `HelmasaurKing_DecisionHome`, `HelmasaurKing_WalkToLocation`, `HelmasaurKing_DecisionAway`, `HelmasaurKing_WalkBackHome`.
- **Behavior & transitions:** Uses mask/damage counter `$0DB0,X` (`>= 3` doubles walk speed and halves move timer from `$40` to `$20`, switching hitbox `$0F60,X = $1F`). Calls `HelmasaurKing_MaybeAttack` (`$1E8253`) on each decision to whip tail or spit `$70` fireballs.

### `$93` Bumper — `bank_1E.asm` `Sprite_93_Bumper` (`$1EA982`)
- **States:** Single-state.
- **Behavior & transitions:** When Link touches it (unless `$55 != 0`, Cape), cancels dash, plays `SFX3.32`, halts acceleration, and projects recoil (`$30` plus slight `$F0` directional nudge) into `$27`/`$28` with `$46 = $14`. Also loops over all 16 sprite slots (staggered by `Y ^ $1A & 3`) to bounce grounded sprites in states `$09`–`$0B`.
- **Quirks:** Doesn't exclude itself in the sprite loop—only its stasis bit prevents self-bounce (source comment notes this contributes to Moldorm bumper frenzy).

### `$94` Pirogusu / Tile — `bank_1E.asm` `Sprite_94_Pirogusu` (`$1EA742`) & `Sprite_94_Tile` (`$1EBBB3`)
- **States:** Dual sprite dispatched on `$0E90,X`:
  - `0` `Sprite_94_Pirogusu`: `JumpTableLocal` on `$0D80,X`: `Pirogusu_InHole`, `Pirogusu_Crowning`, `Pirogusu_Plop`, `Pirogusu_Active`.
  - nonzero -> `Sprite_94_Tile_bounce` (`$1EA73F`) -> `Sprite_94_Tile` (`$1EBBB3`): `JumpTableLocal` on `$0D80,X`: `Tile_DeleteFloor`, `Tile_Ascend`, `Tile_Launched`.
- **Behavior & transitions:** `Pirogusu` waits harmlessly in its wall hole, crowns over `$1F` frames, plops out, and becomes active. `Tile` forces priority `$30`, replaces its floor via `UpdateTilemapWithCommonObject` (`Y = $06`), rises (`$0DF0,X = $80`), homes briefly toward Link while launched, and shatters (`Tile_Shatter` `$1EBC29`, `SFX2.1F`) on damage (`$0EF0,X`), Link contact, or wall collision.

### `$95`–`$98` (`$96`, `$97`) Laser Eye (Left / Right / Top / Bottom) — `bank_1E.asm` `Sprite_95_LaserEyeLeft`–`Sprite_98_LaserEyeBottom` (`$1EA541`)
- **States:** Stacked aliases. `$0D90,X != 0` runs `LaserBeam` (`$1EA462`). Otherwise `LaserEye` (`$1EA549`) runs `JumpTableLocal` on `$0D80,X`: `LaserEye_Reconnaissance`, `LaserEye_TangoLocked` (`$1EA5C2`).
- **Behavior & transitions:** Locks on when Link faces the eye (or always if `$0EB0,X >= 1`) and aligns within `±$10` on the perpendicular axis, sets `$0DF0,X = $20`, then fires via `LaserEye_FireBeam` and returns to `Reconnaissance`.
- **Quirks:** `LaserEye_Reconnaissance` (`$1EA59C–$1EA5A3`) loads `$20` regardless of whether `$0EB0,X` is zero or nonzero.

### `$99` Pengator — `bank_1E.asm` `Sprite_99_Pengator` (`$1EA196`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Pengator_FaceLink`, `Pengator_Accelerate`, `Pengator_Hop`, `Pengator_Slide`.
- **Behavior & transitions:** Resets to state `0` with zeroed XY velocity on recoil or tile collision. Applies gravity (`-2`), faces Link, accelerates `±1` every 4 frames up to `Sixteen_X`/Y, hops, and slides.

### `$9A` Kyameron — `bank_1E.asm` `Sprite_9A_Kyameron` (`$1E9E7B`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Kyameron_Reset`, `Kyameron_Puddle`, `Kyameron_BuildUp`, `Kyameron_Moving`, `Kyameron_Dissipate`.
- **Behavior & transitions:** Hidden in `Reset`, then restores saved spawn coordinates (`$0D90`/`$0DA0`/`$0DB0`/`$0EB0,X`), bubbles as a puddle for `$60`–`$9F` frames, builds up over `$1F` frames, charges, and dissipates back to `Reset`.

### `$9B` Wizzrobe / Wizzrobe Beam — `bank_1E.asm` `Sprite_9B_Wizzrobe` (`$1E9D1B`)
- **States:** `$0DB0,X != 0` runs `WizzrobeBeam` (`$1E9D20`). Otherwise `Wizzrobe` (`$1E9D46`) runs `JumpTableLocal` on `$0D80,X`: `Wizzrobe_Invisible`, `Wizzrobe_Appear`, `Wizzrobe_Attack` (`$1E9DC4`), `Wizzrobe_Disappear`.
- **Behavior & transitions:** Flickers while appearing/disappearing; in `Invisible`, self-deletes if overlapping a solid tile, otherwise faces Link and appears over `$3F` frames. In `Attack`, checks `CheckDamageToAndFromLink_bank1E` and fires `WizzrobeBeam` at `$0DF0,X == $20`. Beam flashes palette (`EOR #$06`) and deletes itself on tile collision.
- **Quirks:** `WizzrobeBeam` increments `$0E80,X` and checks `$0D80,X` (both marked `; [UNUSED] ?`).

### `$9C`–`$9D` Zoro / Babasu — `bank_1E.asm` `Sprite_9C_Zoro` / `Sprite_9D_Babasu` (`$1E9BC8`)
- **States:** Stacked aliases dispatched on `$0E90,X`: nonzero `Zoro` (`$1E9BD0`, single-state), `0` `Babasu` (`$1E9C6B`, `JumpTableLocal` on `$0D80,X`: `Babasu_Reset`, `Babasu_Hidden`, `Babasu_Telegraph`, `Babasu_Dart`). Per source comment, `$9D` is always initialized as `Babasu`.
- **Behavior & transitions:** `Zoro` deletes itself on spawn if Link is above it, wiggles downward (`Sixteen_X` toggled every 4 frames), spawns `GARNISH 06` (`$1D..$00`, timer `$0A`) every 4 frames, and dies on tile collision after `$0DF0,X == 0`. `Babasu` hides for `$80` frames (`$0DC0,X = $FF`), telegraphs, and darts.
- **Quirks:** `resources/sprites.txt:1494–1495` lists both `SPRITE 9C` and `SPRITE 9D` at `@ $1E9C6B - BABASU` (accurate for the shared code entry when `$0E90,X == 0`).

### `$9E` Haunted Grove Ostrich — `bank_1E.asm` `Sprite_9E_HauntedGroveOstrich` (`$1E995B`)
- **States:** `JumpTableLocal` on `$0D80,X`: `HauntedGroveOstrich_Idle`, `HauntedGroveOstrich_Flee`.
- **Behavior & transitions:** Idles blinking (`$1A & $18`) until `$0FDD != 0` (Link approaches grove), then flees up-left (`VX = $F0`, `VY = $F8`) while hopping (`$0F80,X = $20`, gravity `-2`).
- **Quirks:** `resources/sprites.txt:1504` misspells the name as `OSTRITCH`.

### `$9F` Haunted Grove Rabbit — `bank_1E.asm` `Sprite_9F_HauntedGroveRabbit` (`$1E9A6D`)
- **States:** `JumpTableLocal` on `$0D80,X`: `HauntedGroveRabbit_Idle`, `HauntedGroveRabbit_Flee`.
- **Behavior & transitions:** Idles on frame `3` until `$0FDD != 0`, flips direction (`$0DE0,X ^= 1`), and flees up-left/up-right (`Sixteen_X`, `VY = $F8`) while hopping (`$0F80,X = $18`, gravity `-3`).
- **Quirks:** Does **not** call `CheckIfActive_bank1E` before `JumpTableLocal` (unlike `$9E`), so it continues updating during inactive/paused submodule frames.
