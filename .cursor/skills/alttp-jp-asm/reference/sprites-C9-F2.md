# Sprite AI: $C9–$F2

## Load when
- Tracing active AI states, transitions, sub-sprites, timers, messages, or item/flag side effects for sprite IDs `$C9`–`$F2`.
- Checking pickup absorption (`$D8`–`$E6`), late-game bosses (Trinexx `$CB`–`$CD`, Blind `$CE`, Ganon `$D6`–`$D7`), or undefined IDs `$F3`–`$FF`.

## Skip when
- Inspecting the outer sprite engine loop, OAM region resets, or cross-bank motion helpers (also read `sprites.md` if needed).
- Looking up raw per-sprite scratch WRAM field layouts (also read `resources/sprites.txt` directly; this file omits line-by-line scratch tables).

*Dispatch:* `bank_06.asm` `SpriteModule_Active.vectors` (`$06928A`–`$06946E`) routes `$C9`–`$D7` through `SpriteModule_Active_bank1D` (`$1DC21A`, index `ID - $BD`), `$D8`–`$E6` and `$EC` directly in `bank_06.asm`, `$E7`–`$EB` and `$F2` via `_bounce` stubs to `bank_05.asm`, `$ED`/`$EF`–`$F1` via `Sprite_ED_SomariaPlatform_bounce` to `bank_1E.asm`, and `$EE` via `Sprite_EE_CastleMantle_bounce` to `bank_1A.asm`. *Optional sibling references:* also read `sprites.md` for shared engine APIs and `resources/sprites.txt` for scratch WRAM usage.

---

### Bank `$1D` (`$C9`–`$D7`)

**`$C9` Tektite / Ganon Entities** — `bank_1D.asm` `Sprite_C9_Tektite` (`$1DC275`)
- **States:** Outer `$0EC0,X`: `0` → `Tektite` (`$0D80,X`: `Tektite_Idle`, `Tektite_Midjump`, `Tektite_Bouncy`); nonzero dispatches `(A - 1)` to `PhantomGanon` (`$1D88BC`), `GanonTrident` (`$1D8AB6`), `FireBat_Spiral` (`$1D8B52`), `FireBat_Launched` (`$1D8BD7`), `FireBat_Trailer` (`$1D8B49`).
- **Behavior:** `Tektite` idles, jumps toward Link or in a random direction (dodging/leaping when Link attacks nearby), bounces off walls (`Sprite_BounceFromTileCollision`), and performs small hops in `Tektite_Bouncy` until `$0DF0,X == 0`.
- **Sub-sprites (Ganon):** All nonzero `$0EC0,X` values set `$0B89,X = $30` and `$0BA0,X` nonzero. `PhantomGanon` drifts vertically and splits into `GanonBat` when `$0D80,X != 0`; `GanonTrident` spins (`SwishEvery16Frames`) and flies toward Link; the three `FireBat_*` modes run Ganon's orbiting, launched, and trailing fire bats.

**`$CA` Chain Chomp** — `bank_1D.asm` `Sprite_CA_ChainChomp` (`$1DBE7D`)
- **States** (`$0D80,X`): `ChainChomp_Idle`, `ChainChomp_Meander`, `ChainChomp_Lunge`, `ChainChomp_HoldLunge`.
- **Behavior:** Tethered by `ChainChomp_HandleLeash` / `ChainChomp_MoveChain`, meanders randomly around its anchor, lunges along a direction table, holds briefly at full extension, and returns to `Idle`.
- **Quirks:** In `ChainChomp_Idle`, `AND #$00` prevents the `ApplySpeedTowardsLink_long` (`SFX3.04`) branch from ever firing (source comment: "This always fails"), so it always uses the random location path.

**`$CB` Trinexx Rock Head** — `bank_1D.asm` `Sprite_CB_TrinexxRockHead` (`$1DB0CA`)
- **States:** Phase 1 (`Trinexx_RockHead_Phase1`, `$0D80,X`): `Trinexx_ChooseNextAction`, `Trinexx_MoveBody`, `Trinexx_PrepareLunge`, `Trinexx_LungeHead`. Phase 2 (`Trinexx_FinalPhase` `$1DADB5`, `$0D80,X`): `Trinexx_Phase2_SnekAlongWall`, `Trinexx_Phase2_SnekAfterLink`.
- **Behavior:** In Phase 1, shifts the BG shell (`MoveSpriteXY_bank1D` + `Trinexx_AnimateFeet`), pauses while either side head (hardcoded slots `$01`/`$02`) is breathing, and lunges its rock head when picking the same target slot. Once `$0DD1 | $0DD2 == 0`, runs `Trinexx_RetreatIntoShell` (`SFX3.22`, explosions via `Trinexx_AddExplosion`), removes shell scroll, and calls `SpritePrep_Moldorm` to enter Phase 2 serpentine form, which patrols walls and chases Link.
- **Quirks:** `Trinexx_CircleLink` sits adjacent to Phase 2 but is unused (per source comment); `Trinexx_Phase2_SnekAlongWall` also contains a commented-as-always-failing check.

**`$CC` Trinexx Fire Head / `$CD` Trinexx Ice Head** — `bank_1D.asm` `Sprite_CC_TrinexxFireHead` (`$1DB897`) / `Sprite_CD_TrinexxIceHead` (`$1DB89F`)
- **States** (`$0D80,X` in `Sidenexx`): `Sidenexx_Dormant`, `Sidenexx_Think`, `Sidenexx_Move`, `Sidenexx_Breathe`, `Sidenexx_Stunned`.
- **Behavior:** Anchors its neck to hardcoded slot 0 (`$0D90`/`$0DB0`), moves between valid head positions, and breathes fire/ice (`Sidenexx_ExhaleDanger`) when in position and the main body is idle. When stunned by the opposing rod, flashes shell palette (`FlashTrinexxShellRed` / `FlashTrinexxShellBlue`) and becomes vulnerable; on death runs `Sidenexx_Explode`.
- **Sub-sprites:** Breath projectiles share `$CC`/`$CD` and jump immediately to `TrinexxBreath_fire` / `TrinexxBreath_ice`.

**`$CE` Blind** — `bank_1D.asm` `Sprite_CE_Blind` (`$1DA263`)
- **States:** Outer `$0D90,X`: negative → `Blind_Laser`, `$02` → `Blind_Head` (`$1DA118`), else main body (`$0DB0,X` via `Blind_HandleAI`): `Blind_THELIGHT`, `Blind_EscapeLight`, `Blind_Shimmy`, `Blind_SwapSides`, `Blind_Spin`, `Blind_FireballFlurry`, `Blind_Undress`, `Blind_Rerobe`.
- **Behavior:** Opens with `Blind_THELIGHT` (`MESSAGE $0121`, `SpawnBossPoof`), escapes the light, then cycles between `Shimmy` (with `FireProbe_long`), `SwapSides`, `Spin`, and `FireballFlurry` (`ShootFireball`, `SFX3.19`). At HP phase thresholds, spawns a detached `$CE` `Blind_Head` (`Blind_SpawnHead`), runs `Undress`/`Rerobe` (`SFX1.13`), and also fires `$CE` `Blind_Laser` shots (`BlindLaser_SpawnTrailGarnish`). On final defeat calls `KillFellowSprites` and `PrepareToDieLikeABoss` (`SFX3.22`).
- **Quirks:** `Blind_HandleAI` reads `$23` directly, forcing Blind into Link's quadrant (marked `[WTF]` in source).

**`$CF` Swamola** — `bank_1D.asm` `Sprite_CF_Swamola` (`$1D9CB0`)
- **States** (`$0D80,X`, negative → `Swamola_Ripples`): `Swamola_Emerge`, `Swamola_Ascend`, `Swamola_Wiggle`, `Swamola_Descend`, `Swamola_Submerge`.
- **Behavior:** Emerges from sand/water spawning `$CF` ripples (`Swamola_SpawnRipples`), rises while steering toward a target (`Swamola_ProjectVelocityTowardsTarget`), wiggles in midair, descends back into the ground with ripples, and submerges to pick a new offset.
- **Quirks:** `Swamola_Wiggle` includes a commented-as-useless `AND #$00`.

**`$D0` Lynel** — `bank_1D.asm` `Sprite_D0_Lynel` (`$1D866A`)
- **States** (`$0D80,X`): `Lynel_TargetLink`, `Lynel_ChaseLink`, `Lynel_Fire`.
- **Behavior:** Tracks Link (`GetDirectionTowardsLink_bank1D`), picks a target offset around Link, chases with `ProjectSpriteSpeedTowardsLocation_long` until in firing range, and breathes fire via `Sprite_SpawnFirePhlegm` (same `$A5`/`$A6` `ZazakPhlegm` projectile).
- **Quirks:** Source comment flags a dead Mirror Shield (`$7EF35A == $03`) check after `JSL Sprite_SpawnFirePhlegm` (the callee ends with `PLB`, clearing/clobbering the `N` flag, and already handles the check internally).

**`$D1` Bunny Beam / Chimney / Smoke** — `bank_1D.asm` `Sprite_D1_BunnyBeam` (`$1D858B`)
- **States:** Three subtypes: indoors (`$1B != 0`) → `BunnyBeam`; outdoors (`$1B == 0`) with `$0D80,X == 0` → `Chimney`; outdoors with `$0D80,X != 0` → `ChimneySmoke` (`$1D8550`).
- **Behavior:** `BunnyBeam` waits invisible until tile collision clears (e.g., pot lifted), then activates (drawn via `SpriteDraw_Antifairy`), chases Link (`ApplySpeedTowardsLink_long`), transforms Link on contact (`CheckDamageToLink_long`), and vanishes on wall collision (`SpawnPoofGarnish`, `SFX2.15`). `Chimney` periodically spawns rising `$D1` `ChimneySmoke` puffs (`$0E60,X = $0BA0,X = $40`).

**`$D2` Flopping Fish** — `bank_1D.asm` `Sprite_D2_FloppingFish` (`$1D8235`)
- **States** (`$0D80,X`): `FloppingFish_CheckForWaterInit`, `FloppingFish_Flop`, `FloppingFish_PrepareLeap`, `FloppingFish_Leap`, `FloppingFish_WriggleInHands`.
- **Behavior:** Checks if spawned on deep water (`TILETYPE 08`, despawning). Flops around on land (`Sprite_CheckIfLifted_permissive_long`, `Sprite_BounceFromTileCollision`), splashing in shallow water (`TILETYPE 09`). Can be picked up (`SPR0STATE == $0A` forces `WriggleInHands`) and thrown via `ThrownSprite_TileAndSpriteInteraction_long`; when thrown into water, leaps out, shows `MESSAGE $0174`, spawns a red rupee (`$DB`) toward Link, and despawns.

**`$D3` Stal** — `bank_1D.asm` `Sprite_D3_Stal` (`$1D8129`)
- **States** (`$0D80,X`): `Stal_Dormant`, `Stal_Active`.
- **Behavior:** `Dormant` draws in OAM region B, blocks Link (`AbortMovement` / `RepelDash_long`), and awakens on contact (`SFX2.22`). `Active` repeatedly hops toward Link (`ApplySpeedTowardsLink_long`, `MoveSpriteXYZ_bank1D`) and exchanges damage.

**`$D4` Landmine** — `bank_1D.asm` `Sprite_D4_Landmine` (`$1D8099`)
- **States:** Single-state (transitions internally into `Landmine_Detonating` / `Landmine_Explode` / `Landmine_Flash`).
- **Behavior:** Draws in OAM region B, can be triggered/interacted with via `HammerLandmine`, and arms on Link contact (`CheckDamageToLink_long`). When the fuse timer expires, deletes itself and calls `SpawnSpriteBomb` in `SPR0STATE == $06` (`SFX2.0C`) to explode.

**`$D5` Digging Game Guy** — `bank_1D.asm` `Sprite_D5_DiggingGameGuy` (`$1DFC38`)
- **States** (`$0D80,X`): `DiggingGameGuy_Idle`, `DiggingGameGuy_OfferGame`, `DiggingGameGuy_UnblockEntrance`, `DiggingGameGuy_SetTimer`, `DiggingGameGuy_Proctor`, `DiggingGameGuy_ThankYouComeAgain`.
- **Behavior:** Must be spoken to from below (`MESSAGE $0185`, or `$018A` if Link has a follower in `$7EF3CC`). Charges 80 rupees (`$7EF360`), forces the shovel onto Y (`PrepAndSetForcedYItem`), plays `SONG 0E`, steps aside, and starts the timer. When time expires, restores `SONG 09`, shows `MESSAGE $0188`, and thereafter `$0189`.
- **Sub-helper:** `SpawnDiggingGamePrize` rolls `CompensationPrize` (`$DB` red, `$DA` blue, `$D9` green rupee, `$DF` small magic), `GrandPrize` (after 25 digs, 1/4 chance if not yet obtained), or `Nothing`.

**`$D6` / `$D7` Ganon** — `bank_1D.asm` `Sprite_D6_Ganon` / `Sprite_D7_Ganon` (`$1D8EB4`)
- **States** (`$0D80,X`, 20 entries): `Ganon_Phase1_IntroduceSelf`, `Ganon_Phase1_ThrowTrident`, `Ganon_Phase1_WaitForTrident`, `Ganon_Phase1_MakePhaseDecision`, `Ganon_Phase1_Warp`, `Ganon_LookAround`, `Ganon_Phase2_HoldTrident`, `Ganon_Phase2_CircleOfBats`, `Ganon_Phase2_LaunchSpiralBats`, `Ganon_Phase2_Warp`, `Ganon_LookAround`, `Ganon_Phase2_MakePhaseDecision`, `Ganon_Phase3_FireBats`, `Ganon_Phase3_Warp`, `Ganon_Phase3_SabotagePB`, `Ganon_Phase3_SmashFloor`, `Ganon_Phase3_DropTiles`, `Ganon_Phase4_Attack`, `Ganon_LookAround`, `Ganon_Phase4_Stunned`.
- **Behavior:** **Phase 1** (HP > 208): `MESSAGE $016D`, `SONG 1F`, throws `$C9` trident (`GanonTrident`), warps (`SFX3.28`). **Phase 2** (HP ≤ 208 down to 160): spins trident and summons/launches a ring of `$C9` spiral fire bats. **Phase 3** (HP ≤ 160): throws fire bats, optionally warps away (`SabotagePB`), and smashes the floor (`SFX1.05`/`SFX1.07`/`SFX2.0C`) to spawn falling-tile overlords (`OVERLORD $0C`–`$0F`); after 4 hits shows `MESSAGE $016E` and enters Phase 4. **Phase 4** (darkness via `ExtinguishGanonTorch`): sends trailing `$C9` fire bats (`Ganon_SpawnFireBat_trailing`) and turns blue/stunned when hit while lit (`Ganon_Phase4_Stunned`).
- **Quirks (`$D6` vs `$D7`):** Both IDs share the exact same entry point. `Ganon_EnableInvincibility` rewrites `$0E20,X = $D7` (changing damage-table entry so he is only vulnerable to Silver Arrows while stunned); `Ganon_Phase4_Stunned` restores `$0E20,X = $D6` when recovering.

---

### Bank `$06` Pickups & Thrown Scenery (`$D8`–`$E6`, `$EC`)

**`$D8` Heart** — `bank_06.asm` `Sprite_D8_Heart` (`$06CEC8`)
- **States** (`$0D80,X`): `HeartRefill_InitializeAscent`, `HeartRefill_BeginDescending`, `HeartRefill_GlideGroundward`, `ZeroVelocityXYZ_bank06`.
- **Behavior:** Pops upward, glides down in a gentle sway, and stops on the ground. Supports `HandleDraggingByAncilla` (boomerang/hookshot pull) and `TestAbsorption` → `Absorb_Heart` (+1 heart / `$08` to `$7EF372`, `SFX3.0B`).

**`$D9`–`$E2`, `$E6` Absorbable Pickups** — `bank_06.asm` (`$06D052`, stacked labels → `Absorbable`)
- **IDs:** `$D9` Green Rupee (1), `$DA` Blue Rupee (5), `$DB` Red Rupee (20), `$DC` Bomb Refill 1, `$DD` Bomb Refill 4, `$DE` Bomb Refill 8, `$DF` Small Magic Decanter (`+$10`), `$E0` Large Magic Decanter (`$80` full), `$E1` Arrow Refill 5 (reads `$0EB0,X`, defaults to 5), `$E2` Arrow Refill 10, `$E6` Stolen Shield (restores `$7EF35A` saved by Pikit).
- **States:** Single-state (`Absorbable`); absorption dispatches by ID in `GetAbsorbedAsItem` (`$06D144`).
- **Behavior:** Draws with `DrawRippleIfInWater` and `SpriteDraw_AbsorbableTransient` (blinks out via `Absorbable_HandleBlink`), bounces off walls/ground (`Sprite_SpawnSmallSplash` on `TILETYPE 08`/`09`), supports `HandleDraggingByAncilla`, and grants its reward via `GetAbsorbedAsItem` (`SFX3.0A` rupees, `SFX3.0B` others).

**`$E3` Fairy** — `bank_06.asm` `Sprite_E3_Fairy` (`$06CF9C`)
- **States** (`$0D80,X`): `Fairy_Prancing`, `Fairy_HandleCapture`.
- **Behavior:** Moves via `HandleFairyMovement`, can be dragged by ancillae, and on contact restores 7 hearts (`$38` to `$7EF372`, `SFX2.31` / `SFX3.0B`). Caught by the bug net (`CheckDamageFromLink`), shows `MESSAGE $00C7` and stores into the first empty bottle (`FindEmptyBottle`, `$7EF35C`–`$7EF35F`), or shows `MESSAGE $00C8` and releases if full.

**`$E4` Small Key / `$E5` Big Key** — `bank_06.asm` `Sprite_E4_SmallKey` / `Sprite_E5_BigKey` (`$06D03A`)
- **States:** Shared with `Absorbable` (non-transient draw: `SpriteDraw_Absorbable`).
- **Behavior:** Despawns immediately if its room key flag is already set; otherwise falls through into `Absorbable` (playing `SFX2.05` on landing for `$E4`). `Absorb_SmallKey` increments `$7EF36F` (`SFX3.2F`) and `Absorb_BigKey` calls `GrantItemReceipt` (`ITEMGET 32`, `SFX3.2F`); both call `ManuallySetDeathFlagUW` (`Absorb_FlagKey`).

**`$EC` Thrown Item** — `bank_06.asm` `Sprite_EC_ThrownItem` (`$06AAE8`)
- **States:** Single-state.
- **Behavior:** Transient sprite for lifted/thrown pots, bushes, rocks, and skulls. Draws via `SpriteDraw_SingleLarge` or `SpriteDraw_GiganticThrownItem` (for large rocks), and while `SPR0STATE == $09` delegates flight, shattering, and enemy hits to `ThrowableScenery_InteractWithSpritesAndTiles`.

---

### Bank `$05`, Bank `$1E`, & Bank `$1A` (`$E7`–`$EB`, `$ED`–`$F2`)

**`$E7` Mushroom** — `bank_05.asm` `Sprite_E7_Mushroom` (`$05EE70`)
- **States:** Single-state.
- **Behavior:** Stationary pickup in Lost Woods; on same-layer contact while Link is not busy, despawns and grants `ITEMGET 29` (Mushroom) via `GrantItemReceipt`.

**`$E8` Fake Master Sword** — `bank_05.asm` `Sprite_E8_FakeMasterSword` (`$05EEA7`)
- **States:** Single-state.
- **Behavior:** Draws with `SpriteDraw_FakeMasterSword` (player-deferred). When picked up/pulled, shows `MESSAGE $006D`; once held/thrown, delegates to `MoveSpriteXY_bank05` and `ThrownSprite_TileAndSpriteInteraction_long`.

**`$E9` Magic Shop Assistant** — `bank_05.asm` `Sprite_E9_MagicShopAssistant` (`$05F62B`)
- **States** (`$0E80,X` subtype): `MagicShopAssistant`, `BagOfPowder`, `GreenCauldron`, `BlueCauldron`, `RedCauldron`.
- **Behavior:** `MagicShopAssistant` (`$05F893`) acts as a barrier, shows `MESSAGE $004B` (free sample heal when no bottle & `$0ABF != 0`) or `$004C`, and refills health (`$7EF372 = $A0`). `BagOfPowder` grants `ITEMGET 0D` on contact and despawns. Cauldrons require a bottle (`MESSAGE $004D` if none, `$004E` if all full) and sell Green Potion (60r, `ITEMGET 2F`), Red Potion (120r, `ITEMGET 2E`), and Blue Potion (160r, `ITEMGET 30`) on A-press (`SFX3.1D`).

**`$EA` Heart Container** — `bank_05.asm` `Sprite_EA_HeartContainer` (`$05EF3F`)
- **States:** Single-state.
- **Behavior:** Despawns in `DUNGEON 1A` (Ganon's Tower) or if already collected (`SpritePrep_HeartContainer`). Loads 4bpp item GFX (`WriteTo4BPPBuffer_item_gfx`), draws a water ripple and splash in `ROOM $0006` (Arrghus), drops via `MoveSpriteZ_bank05`, and grants `ITEMGET 3E` (boss drop) or `ITEMGET 26` on contact, setting the overworld/underworld room flag.

**`$EB` Heart Piece** — `bank_05.asm` `Sprite_EB_HeartPiece` (`$05F018`)
- **States:** Single-state.
- **Behavior:** Runs `SpritePrep_HeartContainer.main` once on first active frame (despawns if already collected; checks `$7EF2BB` on `OW $3B` Dam). Technically supports 3D motion/bouncing (unused in practice per source comment). On contact increments `$7EF36B`, cancels dash, and grants `ITEMGET 26` (`MESSAGE $0153`–`$0156`).

**`$ED`, `$EF`, `$F0`, `$F1` Somaria Platform** — `bank_1E.asm` `Sprite_ED_SomariaPlatform` (`$1EF695`, stacked with `Sprite_EF_UnusedSomariaPlatform`–`Sprite_F1_UnusedSomariaPlatform`)
- **States** (uses **`$0DC0,X`**): `SomariaPlatform_Spawn`, `SomariaPlatformAndPipe_Main`. Tile dispatch (`SomariaPlatform_HandleTile`): 15 entries covering slopes, T-junctions (DLR/ULR/UDR/UDL), 4-way junction, crossover, station, unknown, and no-op.
- **Behavior:** `$EF`–`$F1` are **unused** exact aliases pointing to `Sprite_ED_SomariaPlatform_bounce`. `Spawn` locates the track (`SomariaPlatform_LocatePath`) with `SpawnSuperficialExplosion`. `Main` draws in OAM region B, rides Somaria track tiles (`$B0`–`$BF`), and drags Link when standing on it (`SomariaPlatform_DragLink`, cancelling dash).
- **Quirks:** Source notes a hardcoded check skipping drag in `ROOM $0024` (the lone `?` tile).

**`$EE` Castle Mantle** — `bank_1A.asm` `Sprite_EE_CastleMantle` (`$1AFC31`)
- **States:** Single-state.
- **Behavior:** Sanctuary throne/mantle blocking the secret passage. Acts as a barrier (`AbortMovement` / `RepelDash_long`). When Link pushes it while carrying Zelda (`FOLLOWER 01` in `$7EF3CC`), owning the Lamp (`$7EF34A`), not dashing, and without recoil, updates spawn point (`$7EF3C8`) and slides it every other frame (`MoveSpriteXY_bank1D_long`, `SFX2.22`) until max push distance.

**`$F2` Medallion Tablet** — `bank_05.asm` `Sprite_F2_MedallionTablet` (`$05F296`)
- **States:** Outer `$0E80,X`: `MedallionTablet` (`0`) (`$0D80,X`: `WaitingToBeRead`, `WasteTime`, `Crumble`, `AmCrumbled`) vs `DustCloud` (`1`).
- **Behavior:** Branches on overworld screen (`OW $03` → `EtherTablet`, `MESSAGE $010B`/`$010C`, `StartEtherTabletCutscene`; else `BombosTablet`, `MESSAGE $010B`/`$010D`, `StartBombosTabletCutscene`). Reading with Book of Mudora and Master Sword or better (`$7EF359 >= $02`) starts the cutscene, waits (`WasteTime`), crumbles while spawning `$F2` `DustCloud` sprites every 8 frames (`Crumble`), and stays crumbled (`$0DC0,X = $04`).
- **Quirks:** Source notes a quirk preventing reading the tablet on the same frame Link slashes the Master Sword.

---

### Undefined IDs (`$F3`–`$FF`)

`SpriteModule_Active.vectors` (`bank_06.asm`, `$06928A`–`$06946E`) ends at **`$F2`**. IDs `$F3`–`$FF` are **undefined** as active sprites (per `values.asm`):
- **`$F3`:** Becomes `OVERLORD 01` (`POSITION TARGET`) in the overworld.
- **`$F4`:** Flags boulders in the overworld.
- **`$F5`–`$FF`:** Undefined (no handler vector).
