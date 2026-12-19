# Sprite AI: $00–$27

## Load when
- Tracing active-state (`SPR0STATE` = `$09`) AI, state machines, timers, spawns, messages, or flags for sprite IDs `$00`–`$27`.
- Checking shared aliases (`$04`–`$07`, `$08`/`$0A`, `$15`/`$77`, `$17`/`$3E`, `$23`/`$24`) or sub-sprites (e.g., `$0D` `Cukeman`, `$1A` `Froggy`).

## Skip when
- Working on the generic sprite engine, OAM allocation, or cross-bank motion helpers (see `sprites.md` instead).
- Looking up raw per-sprite scratch WRAM slot assignments (see `resources/sprites.txt` directly; not duplicated here).

*Optional:* also read `sprites.md` for `SpriteModule_Active.vectors` (`$06928A`) and shared helpers, or `resources/sprites.txt` for per-sprite WRAM notes and `values.asm` for ID enums.

---

### `$00` Raven — `bank_1D.asm` `Sprite_00_Raven` (`$1DDD7B`, via `_bounce`)
- **States (`$0D80,X`):** `Raven_Perched`, `Raven_Rise`, `Raven_Attack`, `Raven_Flee`.
- **Behavior & transitions:** Sets `$0B89,X |= $30` and draws via `SpriteDraw_SingleLarge_long` with recoil/damage/XY motion. When perched and Link enters the `±$50` X / `-$58..+$48` Y box, transitions to `Raven_Rise` (`$0DF0,X = $18`, `SFX3.1E`), ascends (`$0F70,X++`), then accelerates toward Link at speed `$20` in `Raven_Attack` and transitions to `Raven_Flee` (accelerating away at `$30`) once `$0DF0,X` expires.
- **Quirks:** Always flees in the Light World (`$0FFF == 0`); in the Dark World, keeps attacking if `$0D90,X != 0`.

### `$01` Vulture — `bank_1D.asm` `Sprite_01_Vulture` (`$1DDC72`, via `_bounce`)
- **States (`$0D80,X`):** `Vulture_Perched`, `Vulture_Circling`.
- **Behavior & transitions:** Increments `$0E80,X` until `$A0`, then plays `SFX3.1E`, sets `$0DF0,X = $10`, and ascends to circle. Every other frame (slot-parity), computes a speed perpendicular to Link (negating X/Y from `ProjectSpriteSpeedTowardsLink_long`) and pulls inward when `|dx|` or `|dy| >= $28`.
- **Quirks:** Target speed is `(X & $0F) + $18`, so it depends on the sprite slot index (noted in source comment).

### `$02` Stalfos Head — `bank_06.asm` `Sprite_02_StalfosHead` (`$06DDBF`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Syncs layer `$0F20,X` to Link's layer `$EE` every frame, calls `AllocateOAMInRegionC` while `$0E00,X != 0`, and zeros XY velocity during recoil (`$0EA0,X != 0`). While `$0DF0,X != 0`, steers velocity toward Link at speed `$10` on even frames; when `$0DF0,X == 0`, steers away at `$10` every 4th frame (slot-parity).

### `$03` NULL — *(none)* `dw $0000`
- **States:** None (`$0000` entry in `SpriteModule_Active.vectors`).
- **Quirks:** Unimplemented slot; dispatching it crashes the game (per `resources/sprites.txt`).

### `$04`–`$07` Pull Switch — `bank_05.asm` `PullSwitch` (`$05D6BC`, via `PullSwitch_bounce`)
- **IDs:** `$04` correct pull switch, `$05` unused correct, `$06` wrong, `$07` unused wrong.
- **States:** No `JumpTableLocal`; splits by ID into `PullSwitch_FacingUp` (`$05`/`$07`, `$05D6D4`) and `PullSwitch_FacingDown` (`$04`/`$06`, `$05D8B5`).
- **Behavior & transitions:** Snaps Link against the switch on contact, repels dashes, and advances `$0DC0,X` when pulled (`$F2` bit 7 held, `SFX2.22`). Facing-up finishes at `$0DC0,X == $0B` and sets `$0642 = 1` (`SFX3.1B`) even for `$07` (only draw differs); facing-down finishes at `$0DC0,X == $0D`, setting `$0642 = 1` (`SFX3.1B`) for `$04` or `$0CF4 = 1` (`SFX2.3C`) for `$06`.

### `$08`, `$0A` Octorok / Octorok 4-Way — `bank_06.asm` `Sprite_08_Octorok` / `#Sprite_0A_Octorok4way` (`$06D37F`)
- **States:** Toggles `$0D80,X` bit 0 between walking and shooting (`Octorock_ShootEmUp` `$06D43E` dispatches `$08` -> `Octorok_ShootSingle`, `$0A` -> `Octorok_Shoot4Ways`, with `$09` slot `dw $0000`).
- **Behavior & transitions:** Walks cardinally at speed `±24`, reversing on tile collision (`$0E70,X`), until `$0DF0,X` hits `0`, then stops and shoots for `.timer-8,Y` (`60` for `$08`, `160` for `$0A`). `$08` fires one `Octorok_FireLoogie` at `$0DF0,X == $1C`; `$0A` spins through `.next_direction` every 16 frames while `$0DF0,X < $80`, firing at `(timer & $0F) == $08`.
- **Quirks:** After `$08` finishes shooting, `$0E00,X` is set to `$08` only when `old_dir != new_dir` and `(old_dir ^ new_dir) == 0` (impossible), making that branch unreachable.

### `$09` Moldorm — `bank_1D.asm` `Sprite_09_Moldorm` (`$1DD6F6`, via `_bounce`)
- **States (`$0D80,X`):** `Moldorm_Move`, `Moldorm_Turn`, `Moldorm_Charge` (plus early branch at `$0D80,X == $03` -> `Moldorm_Explode` `$1DDC11`).
- **Behavior & transitions:** Moves along 16-angle `.speed_x`/`.speed_y` (switches to faster frenzy table when HP `$0E50,X < 3`), bouncing off walls (`SFX2.21`). Every 4th move (`$0ED0,X == 3`) charges by turning toward `ConvertVelocityToAngle` of Link; on contact, cancels dash and launches Link with speed `$28` (`$46 = $18`).
- **Quirks:** Records head history in `$7FFC00`–`$7FFDFF` for 4 trailing segments; at `$1DD7B6`, stores `CalculateSpriteSFXPan` return value directly into `$012F` (source comment flags `[BUG]`, plays no SFX).

### `$0B` Cucco — `bank_06.asm` `Sprite_0B_Cucco` (`$06A5C9`)
- **States (`$0D80,X`):** Manual dispatch: `0` `Cucco_Calm`, `1` `Cucco_Bouncing`, `2` `Cucco_Flee`, `3` `Cucco_Carried` (when carried, `$0DD0,X == $0A` forces `$0D80,X = 3` and draws panic).
- **Behavior & transitions:** Locks HP `$0E50,X = $FF`. Counts hits in `$0DA0,X` (clucking and fleeing away at speed `$10`); once `$0DA0,X >= $23`, calls `SummonAvengerChicken`.
- **Quirks / sub-sprites:** If `$0EB0,X != 0` (Magic Powder easter egg), mutates itself into `$3D` (`Sprite_3D_OldSnitch`) with `$0E30,X++` (becoming `ChickenLady`). Swarm cuccos (`$0DB0,X != 0`) run `Cucco_Swarming` instead of `Cucco_Main`, checking damage to Link every 8th frame.

### `$0C` Octorok Stone — `bank_06.asm` `Sprite_0C_OctorokStone` (`$06D5C1`)
- **States:** Splits on `$0DD0,X`: `$06` -> `OctorokStone_Crumbling`, else `OctorokStone_Active`.
- **Behavior & transitions:** Moves in XY, checks damage to Link, and tests tile collision every 4th frame (calling `PrepareSpriteToDie` on hit). In `Crumbling`, plays `SFX2.1F` at `$0DF0,X == $1E` while animating debris.

### `$0D` Buzzblob — `bank_06.asm` `Sprite_0D_Buzzblob` (`$06D8A2`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Calls `JSL Cukeman` first, then draws and drifts in 1 of 8 slow vectors (`±3`, `±2`, `0`) via `Buzzblob_SelectNewDirection`, bouncing off walls. While electrified (`$0E00,X != 0`), freezes XY movement, cycles palette bits in `$0B89,X`, and offsets animation frame by `+3`.
- **Quirks / sub-sprites:** `Cukeman` (`bank_1A.asm`, `$1AFA0C`) activates when `$0EB0,X != 0` (Magic Powder); checks a hardcoded hitbox around Link and A-press (`$F6` bit 7) to alternate `MESSAGE 0178` / `0179` via `ShowMessageMinimal`.

### `$0E` Snapdragon — `bank_06.asm` `Sprite_0E_Snapdragon` (`$069C2B`)
- **States (`$0D80,X`):** `Snapdragon_Halted`, `Snapdragon_MoveAround`.
- **Behavior & transitions:** Pauses (`$0DF0,X`), then picks a diagonal direction and hops (`MoveSpriteZ`, gravity `-4`) at slow speed (`±8`), flipping direction (`EOR #$03`) on tile collision. Every 4th cycle (`$0D90,X < 0`), sets `$0DB0,X++` and lunges toward Link's quadrant at fast speed (`±16`) for `$60` frames.

### `$0F` Octoballoon — `bank_06.asm` `Sprite_0F_Octoballoon` (`$06D6B2`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Bobs in Z, slowly accelerates toward Link (speed `4`, updated every 16th frame), bounces off walls, and on Link contact recoils Link (`$46 = 4`, speed `$10`) while inverting its own XY speed.
- **Quirks:** When `$0DF0,X == 0`, checks whether any active `$10` (`OctoballoonBaby`) exists; if none, enters `$0DD0,X = $06` and jumps to `OctoballoonEXPLOSIONTIME` (`$06F02B`).

### `$10` Octoballoon Baby — `bank_06.asm` `Sprite_10_OctoballoonBaby` (`$06D85B`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Decrements lifetime `$0E80,X` each frame, blinking below `$40` and despawning (`$0DD0,X = 0`) at `0`. Repeatedly bounces in Z (resetting `$0F80,X = $10` on landing), bounces off walls, and runs `CheckDamageToAndFromLink_bank06`.

### `$11` Hinox — `bank_06.asm` `Sprite_11_Hinox` (`$069F0C`)
- **States (`$0D80,X`):** `Hinox_Halted`, `Hinox_Walk`, `Hinox_ThrowBomb`.
- **Behavior & transitions:** Walks cardinally at speed `±8`, picking a 1-in-4 chance when halted to throw a bomb, or every 4th walk facing Link at double speed (`ASL`). In `Hinox_ThrowBomb`, at `$0DF0,X == $20` spawns `$4A` transformed via `TransmuteSpriteToBomb` (`$0E00,Y = $40`, speed `±24`, `$0F80,Y = $28`).
- **Quirks:** Taking recoil (`$0EA0,X != 0`) immediately forces it to face Link and switch to `Hinox_ThrowBomb` (`$0DF0,X = $30`).

### `$12` Moblin — `bank_06.asm` `Sprite_12_Moblin` (`$0698EB`)
- **States (`$0D80,X`):** `Moblin_Halted`, `Moblin_Walk`, `Moblin_ThrowSpear`.
- **Behavior & transitions:** Walks cardinally at `±16` (sharing `SluggulaMoblinSpeed_X/Y`) for 16/32/48/64 frames; when stopping, if facing Link enters `Moblin_ThrowSpear` (`$0DF0,X = $20`), otherwise picks a random perpendicular direction (or faces Link every 4th turn). At `$0DF0,X == $0F` spawns `$1B` (`Sprite_1B_Arrow`) with `$0D90,Y = 3` (spear) at speed `±32`.

### `$13` Mini Helmasaur — `bank_06.asm` `Sprite_13_MiniHelmasaur` (`$06A410`)
- **States:** Single-state; shares `MiniHelmaAndBeetleMain` (`$06A474`) with `$26` Hardhat Beetle.
- **Behavior & transitions:** Updates facing `$0DE0,X` every 16 frames from its dominant velocity axis, then jumps to `MiniHelmaAndBeetleMain`, which recalculates target velocity toward Link every 32 frames (speed `$0D90,X`) and accelerates toward it masked by `$0D80,X`, zeroing velocity on tile collision.

### `$14` Thieves' Town Grate — `bank_05.asm` `Sprite_14_ThievesTownGrate` (`$05E28C`, via `_bounce`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Invisible interaction sprite. While Link touches it (and is not busy), sets `$03F8 = 1` and `$0D90,X = 1`. When Link pulls/breaks contact with `$0308` bit 0 set, plays `SFX2.1F`, calls `OpenGargoylesDomain`, spawns a dust cloud, and despawns (`$0DD0,X = 0`).

### `$15` Antifairy — `bank_06.asm` `Sprite_15_Antifairy` (`$06A513`)
- **Aliases:** Stacked with `$77` `Sprite_77_Antifairy` (`$06A513`).
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Moves in XY and bounces off tiles via `Sprite_BounceFromTileCollision_long`. On Link contact (when `$0DF0,X == 0`), sets `$0DF0,X = $10` and subtracts `8` from magic `$7EF36E` (clamping to `0`; plays `SFX3.1D` if enough magic to drain).

### `$16` Sahasrahla / Aginah — `bank_05.asm` `Sprite_16_Elder` (`$05F0CD`, via `_bounce`)
- **States:** Dispatches `$0E80,X` -> `Sahasrahla` (`0`), `Aginah` (`1`). `Sahasrahla` dispatches `$0D80,X` -> `Sasha_Idle`, `Sasha_GiveQuest`, `Sasha_GiveBoots`, `Sasha_PromoteIceRod`.
- **Behavior & transitions:** `BehaveAsBarrier` NPC. `Aginah` selects `MESSAGE 0123`–`0127` from `$7EF3C6` bit 5, sword `$7EF359`, pendants `$7EF374`, and Book `$7EF34E` (setting `$7EF3C6 |= $20`). `Sahasrahla` starts quest (`MESSAGE 0030` -> `0031`, `$7EF3C7 = 3`), checks green pendant (`$7EF374` bit 2) and boots (`$7EF355`), grants `ITEMGET 4B` (Boots) -> `MESSAGE 0035`, then cycles `0032`/`002E`/`002F` by Ice Rod/pendants/Master Sword.

### `$17` Bush Hoarder — `bank_06.asm` `Sprite_17_Hoarder` (`$06A874`)
- **Aliases:** Stacked with `$3E` `Sprite_3E_Hoarder` (`$06A874`; see `sprites-28-4F.md` for rock variant).
- **States (`$0D80,X`):** `0` `Hoarder_Covered`, nonzero `Hoarder_Frantic`.
- **Behavior & transitions:** Flees away from Link when Link enters `±$30` X / `±$20` Y; when lifted (`Sprite_CheckIfLifted_permissive_long`, `$0DD0,X != $09`), transforms itself into `$EC` (`ThrownItem`, `$0DB0,X = 2` for bush, `1` for rock) and spawns a `$3E` in `Hoarder_Frantic` (`$0D80,Y = $09`, `$0E10,Y = $80` invulnerable-to-Link-contact window) that darts randomly.

### `$18` Mini Moldorm — `bank_06.asm` `Sprite_18_MiniMoldorm` (`$06980F`)
- **States (`$0D80,X`):** `MiniMoldorm_Readjust`, `MiniMoldorm_Meander`, `MiniMoldorm_TargetLink`.
- **Behavior & transitions:** Moves along 16-angle velocity tables; on tile collision flips turn direction `$0EB0,X` with 50% chance and bounces angle. Every 6th turn (`$0ED0,X == 6`) steers toward Link (`ConvertVelocityToAngle`); calls `SpritePrep_MiniMoldorm_bounce` when recoiling (`$0EA0,X != 0`).

### `$19` Poe — `bank_06.asm` `Sprite_19_Poe` (`$06968F`)
- **States (`$0D80,X`):** `Poe_Pondering`, `Poe_SpookAround`.
- **Behavior & transitions:** While `$0E90,X != 0`, rises from ground until `$0F70,X == $0C`. Otherwise bobs in Z (`±8`), alternates waiting and drifting in X/Y (Dark World `$0FFF` uses faster acceleration `±2` / max `±28` vs `±1` / `±16`), biasing Y toward Link 25% of the time.

### `$1A` Smithy — `bank_06.asm` `Sprite_1A_Smithy` (`$06B1F6`)
- **States:** Dispatches `$0E80,X` -> `Smithy`, `AnvilSpawk`, `Froggy`, `Smithy_Homecoming` (`Smithy_Walk`, `Smithy_TYVM`). `Smithy` dispatches `$0D80,X` (12 entries): `Smithy_Smithing`, `Smithy_WannaTemper`, `Smithy_ForRealsies`, `Smithy_ItAintFreeKid`, `Smithy_TemperInProgress` (x2), `Smithy_GiveTemperedSword`, `Smithy_Nothing` (x3), `Smithy_SpawnFriend`, `Smithy_Thanks`.
- **Behavior & transitions:** `Froggy` hops, shows `MESSAGE 00DF`, and joins as `FOLLOWER 07` (`$7EF3CC`). `Smithy_Homecoming` walks in, shows `MESSAGE 00E1`, and sets `$7EF3C9 |= $20`. `Smithy` detects hammer/follower (`FOLLOWER 08`), charges 10 rupees (`$7EF360`) to take sword (`$7EF359 = $FF`, `$7EF3C9 |= $80`), and later grants `ITEMGET 02` (Tempered Sword, clears bit 7 of `$7EF3C9`).

### `$1B` Arrow — `bank_06.asm` `Sprite_1B_Arrow` (`$06B75C`)
- **States:** Manual dispatch: `$0DD0,X != $09` -> `SpriteArrow_KnockedAway`; else `$0DF0,X == 0` -> `SpriteArrow_InFlight`, or stuck/quivering countdown (despawns at `1`).
- **Behavior & transitions:** Flies straight, damaging Link; on tile hit (if `$0E90,X == 0`), calls `SpriteArrow_StickToWall` when `$0D90,X != 0`, else sets `$0DF0,X = $30`, `$0D90,X = 2`, `SFX2.08`. `KnockedAway` calls `ApplyRicochet`, spins through directions, arcs with gravity `-2`, and despawns on landing. (Note dead `UNREACHABLE_06B7C1` and `UNREACHABLE_06B80E`.)

### `$1C` Statue — `bank_06.asm` `Sprite_1C_Statue` (`$06C0F0`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Pushable/pullable block. Blocks other sprites, clears `$0642` and sets it to `1` if `Statue_CheckForSwitch` succeeds. On Link contact, repels dash and slides after push delay `$0E00,X` (`SFX2.22`); when Link faces it and grabs (`$0376` bit 1 + D-pad `$F0`), pulls in the opposite direction.

### `$1D` Flute Quest — `bank_06.asm` `Sprite_1D_FluteQuest` (`$06C2ED`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Invisible tracker sprite. On `OW 18` (Kakariko), despawns when `$7EF34C == 3` (activated flute); elsewhere, despawns when `$7EF34C` bit 1 is set.

### `$1E` Crystal Switch — `bank_06.asm` `Sprite_1E_CrystalSwitch` (`$06B8D8`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Sets palette from `$7EC172` bit 0, blocks Link/repels dashes, and spawns `GarnishSpawn_Sparkle` every `$20` frames. Ignores sword poke (`$3C - 1 >= 8`); when hit, counts down `$0EA0,X` and at `$0B` toggles `$7EC172` bit 0, sets submodule `$11 = $16`, and plays `SFX3.25`.

### `$1F` Sick Kid — `bank_06.asm` `Sprite_1F_SickKid` (`$06B954`)
- **States (`$0D80,X`):** `SickKid_ISleep`, `SickKid_RealShit`, `SickKid_NothingButNet`, `SickKid_OutOfShaqMemes`.
- **Behavior & transitions:** If Link touches him and any bottle slot (`$7EF35C`–`$7EF35F` OR'd) is `>= 2`, freezes Link (`$02E4++`), plays wake animation, displays `MESSAGE 0103`, and grants `ITEMGET 21` (Bug Net) before showing `MESSAGE 0104`; otherwise solicits `MESSAGE 0102`.

### `$20` Sluggula — `bank_06.asm` `Sprite_20_Sluggula` (`$0695E0`)
- **States (`$0D80,X`):** `Sluggula_Normal`, `Sluggula_BreakFromBombing`.
- **Behavior & transitions:** In `Normal`, pauses and at `$0DF0,X == $10` has a 50% chance to spawn a `$4A` bomb (`SpawnSpriteDynamically.slot_limited` `Y = $0B` + `TransmuteSpriteToBomb`). Then picks a random cardinal direction at speed `±16` for `32..63` frames, reversing on tile collision, before resetting to `Normal` (`$0DF0,X = $20`).

### `$21` Water Switch — `bank_06.asm` `Sprite_21_WaterSwitch` (`$06BA02`)
- **States (`$0D80,X`):** `WaterSwitch_Untoggled`, `WaterSwitch_ReleaseGate` (exits when `$0D80,X == 2`).
- **Behavior & transitions:** Calls `WaterSwitch_Main`. While pulled (`$0DB0,X != 0`), decrements `$0DA0,X` from `$30` (playing `SFX2.22` every 4 frames); at `0`, steps through `WaterSwitch_Position` (`$0D90,X = 0..9`), then sets `$0D80,X = 2`, increments `$0642`, and plays `SFX3.25`.

### `$22` Ropa — `bank_06.asm` `Sprite_22_Ropa` (`$069E26`)
- **States (`$0D80,X`):** `Ropa_Halted`, `Ropa_Pounce`.
- **Behavior & transitions:** Waits until `$0DF0,X == 0`, then leaps toward Link (`ApplySpeedTowardsLink` `$10`, `$0F80,X = $14 + (rand & $0F)`). In `Pounce`, zeroes XY velocity on tile collision and falls with gravity `-2`; on landing, returns to `Halted` with `$0DF0,X = $30`.

### `$23`, `$24` Red Bari / Blue Bari — `bank_06.asm` `Sprite_23_RedBari` / `Sprite_24_BlueBari` (`$06A244`)
- **States:** `$0DB0,X < 0` -> `Bari_UnderRock`; `$0DB0,X > 0` -> `RedBiri`; `0` -> `Bari_Main`. Inside `BariAndBiri_Main`, `$0D80,X`: `0` normal, `1` electrified (`$0DF0,X = $80`), `2` splitting (wiggles then calls `RedBari_Split` to spawn two `$23` Biris).
- **Behavior & transitions:** Drifts along 16-angle `BariSpeed` tables (stopping every 4th frame unless electrified). Every `128..191` frames (`$0E00,X`), has a 50% chance to electrify for `$80` frames. `Bari_UnderRock` waits `$10` frames then checks tile collision (`$0FA5`) to emerge when uncovered.

### `$25` Talking Tree — `bank_1D.asm` `Sprite_25_TalkingTree` (`$1DF943`, via `_bounce`)
- **States:** Dispatches `$0E80,X` -> `TalkingTree_Mouth` (`0`), `TalkingTree_Eye` (`1`). `Mouth` dispatches `$0D80,X`: `TalkingTree_IdleWithBomb`, `TalkingTree_DelayBomb`, `TalkingTree_SpitBomb`, `TalkingTree_IdleWithoutBomb`.
- **Behavior & transitions:** On contact while holding bomb, cancels dash, knocks Link back (`$46 = $10`, speed `$30`, `SFX3.32`), pulses `$30` frames, and at `$0DF0,X == 7` spits a `$4A` bomb (`TransmuteSpriteToBomb`, `$0E00,Y = $40`). Afterward solicits generic messages or screen-based hints (`$8A`). `TalkingTree_Eye` draws a pupil tracking Link.

### `$26` Hardhat Beetle — `bank_06.asm` `Sprite_26_HardhatBeetle` (`$06A467`)
- **States:** Single-state; shares `MiniHelmaAndBeetleMain` (`$06A474`) with `$13` Mini Helmasaur.
- **Behavior & transitions:** Toggles 2-frame animation, draws via `SpriteDraw_HardhatBeetle`, and executes the shared homing acceleration/wall-stop loop (`MiniHelmaAndBeetleMain`).

### `$27` Deadrock — `bank_06.asm` `Sprite_27_Deadrock` (`$069491`)
- **States (`$0D80,X`):** `Deadrock_Halted`, `Deadrock_Walk`, `Deadrock_Stunned`.
- **Behavior & transitions:** Walks cardinally at `±32` for `32..63` frames (reversing on wall hit), facing Link every 4th turn. On Link contact, aborts movement and repels dash. When hit (`$0EA0,X == $0E`), petrifies into `Deadrock_Stunned` (`$0E00,X = $FF`, `$0E10,X = $40`, sets barrier/deflect bits), incrementing `$0E00,X` on odd frames to double stun duration before resuming.
