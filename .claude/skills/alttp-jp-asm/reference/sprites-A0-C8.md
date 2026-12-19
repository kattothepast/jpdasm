# Sprite AI: $A0–$C8

## Load when
- Tracing active AI states, transitions, sub-sprites, timers, messages, or item/flag side effects for sprite IDs `$A0`–`$C8`.
- Checking which label in `bank_1E.asm` (`$A0`–`$BC`) or `bank_1D.asm` (`$BD`–`$C8`) owns a sprite ID or shared alias.

## Skip when
- Inspecting the outer sprite engine loop, OAM region resets, or cross-bank motion helpers (also read `sprites.md` if needed).
- Looking up raw per-sprite scratch WRAM field layouts (also read `resources/sprites.txt` directly; this file omits line-by-line scratch tables).

*Dispatch:* `bank_06.asm` `SpriteModule_Active.vectors` (`$06928A`) routes `$A0`–`$BC` through `SpriteModule_Active_bank1E` (`$1E8B11`, index `ID - $79`) and `$BD`–`$C8` through `SpriteModule_Active_bank1D` (`$1DC21A`, index `ID - $BD`). *Optional sibling references:* also read `sprites.md` for shared engine APIs and `resources/sprites.txt` for scratch WRAM usage.

---

### Bank `$1E` (`$A0`–`$BC`)

**`$A0` Haunted Grove Bird** — `bank_1E.asm` `Sprite_A0_HauntedGroveBird` (`$1E9AEC`)
- **States** (`$0D80,X`): `HauntedGroveBird_Idle`, `HauntedGroveBird_Ascending`, `HauntedGroveBird_Descending`.
- **Behavior:** Draws with `SpriteDraw_SingleLarge_long` (blinking via `HauntedGroveBird_Blink` when `$0D80,X` hits the idle blink frame) and waits on `ANIMALRUN` (`$0FDD`). Once triggered, it flaps upward (`Ascending`) and glides/oscillates back down (`Descending`), updating `MoveSpriteXYZ_bank1E`.

**`$A1` Freezor** — `bank_1E.asm` `Sprite_A1_Freezor` (`$1E981D`)
- **States** (`$0D80,X`): `Freezor_Dormant`, `Freezor_Waking`, `Freezor_Flailing`, `ImMelllltiiiinnnnggggg`.
- **Behavior:** Sleeps until Link is within `$20` pixels horizontally, shakes (`Waking`), clears its wall/ice tile via `UpdateTilemapWithCommonObject`, then chases Link while emitting `GarnishSpawn_Sparkle` and running `CheckDamageToLink_bank1E` / `CheckDamageFromLink_long`. A non-`$09` `SPR0STATE` is manually overridden back to `$09` with `$0D80,X = $03` (`$0DF0,X = $1F`) to animate melting, then calls `ManuallySetDeathFlagUW` and deactivates (`$0DD0,X = 0`).
- **Quirks:** `Freezor_Dormant` runs `INC $0BA0,X`—source comment notes a bug leaving it vulnerable to ancillae every 256 frames.

**`$A2` Kholdstare** — `bank_1E.asm` `Sprite_A2_Kholdstare` (`$1E9518`)
- **States** (`$0D80,X`): `Kholdstare_Accelerate`, `Kholdstare_Decelerate`, `Kholdstare_Split`, `Kholdstare_DoAbsolutelyNothing`.
- **Behavior:** Draws with `SpriteDraw_Kholdstare`, tracks Link's angle, and spawns `GARNISH 07` puff clouds every 4 frames via `SpawnPuffCloudGarnish` (plus `SFX2.02`). Alternates accelerating and decelerating/choosing a Link-targeted or random direction while bouncing off walls (`Kholdstare_CheckTileCollision`) and exchanging damage with Link.
- **Quirks:** `Kholdstare_Split` deletes itself (`$0DD0,X = 0`) and spawns three `$A2` scoops via `SpawnSpriteDynamically.slot_limited`; `DoAbsolutelyNothing` is used while encased in `$A3`.

**`$A3` Kholdstare Shell** — `bank_1E.asm` `Sprite_A3_KholdstareShell` (`$1E9460`)
- **States:** Single-state (uses `$0D80,X` as a phase-out counter after lethal damage).
- **Behavior:** Acts as a solid barrier (`AbortMovement` / `RepelDash_long` within `$40` px of Link), calls `CheckDamageFromLink_long`, and shakes on hit. On reaching `SPR0STATE` `$06`, forces itself back to `$09` with `$0E60,X = $C0`, steps `PaletteFilter_KholdstareShell` until `$0D80,X == $12`, then deactivates and directly activates hardcoded slot 2 (`$0D82 = $02`, `$0DF2 = $80`) to trigger `Kholdstare_Split`.
- **Sub-sprites:** Shares `GenerateIceball` (`$1E94DD`) to spawn `$A4` falling ice (`$0DB0,Y = $E0`, `SFX2.20`).

**`$A4` Falling Ice** — `bank_1E.asm` `Sprite_A4_FallingIce` (`$1E9710`)
- **States:** Two-branch via `$0DB0,X`: `IceBallGenerator` (`0`) vs `IceBall` (nonzero).
- **Behavior:** `IceBallGenerator` stays alive only while at least one of hardcoded slots 2–4 (`$0DD2`–`$0DD4`) is active (`$09`), tail-calling `GenerateIceball`. `IceBall` falls via `MoveSpriteZ_bank1E`, checks damage/tile collision, splits on landing via `IceBall_Split`, and plays `SFX2.1E` before expiring when hitting a tile (`$0DF0,X = $0F`).

**`$A5` Blue Zazak / `$A6` Red Zazak** — `bank_1E.asm` `Sprite_A5_BlueZazak` / `Sprite_A6_RedZazak` (`$1E919F`, also `Zazak_Main`)
- **States** (`$0D80,X` in `TrueZazak` `$1E91C5`): `StalfosZazak_Walk`, `StalfosZazak_Wait`, `StalfosZazak_Shoot`.
- **Behavior:** Wanders in 4 directions (`SharedDirections`), pauses, and picks a new/Link-facing direction. Only Red Zazak (`$A6`) enters `StalfosZazak_Shoot`, firing via `Sprite_SpawnFirePhlegm`.
- **Quirks / sub-sprites:** Nonzero `$0DA0,X` runs `ZazakPhlegm` (projectile that flies with `MoveSpriteXY_bank1E` and deletes with `PlaceWeaponTinkAtSprite_forced` on wall collision). Shared with grounded `$A7` Stalfos; `TrueZazak` does not guard `Stalfos_ThrowBone` by sprite ID (the source-commented "zazak-throws-a-bone" bug).

**`$A7` Stalfos** — `bank_1E.asm` `Sprite_A7_Stalfos` (`$1E906C`)
- **States:** Sub-dispatched via `$0D90,X` (`StalfosBone` `$1E8FDF` if nonzero) and `$0E90,X` (`Stalfos_Invisible` vs `Stalfos_Skellington`); grounded walking branches to `Zazak_Main` (`$1E919F`).
- **Behavior:** `Stalfos_Invisible` waits hidden, checks tile collision (deleting if blocked), and reveals itself with `SFX2.15` and `SpawnPoofGarnish`. `Stalfos_Skellington` leaps back to dodge (`SFX3.13`, `MoveSpriteXYZ_bank1E`) when Link is close and swinging/active, landing with `SFX2.21` and delegating ground AI (including `Stalfos_ThrowBone`) to `Zazak_Main`.

**`$A8` Green Zirro / `$A9` Blue Zirro** — `bank_1E.asm` `Sprite_A8_GreenZirro` / `Sprite_A9_BlueZirro` (`$1E8DD2`)
- **States** (`$0D80,X` in `Zirro_Main`): `Zirro_Idle`, `Zirro_Move`, `Zirro_Dodge`.
- **Behavior:** Floats vertically (`MoveSpriteZ_bank1E`), alternates idle/move facing Link or random directions, and enters `Zirro_Dodge` when Link dashes nearby. Green Zirro (`$A8`) arms `$0E00,X` to spawn a bomb via `Zirro_DropBomb` (spawns `$A8` with `SFX2.20`).
- **Sub-sprites:** Nonzero `$0D90,X` runs `Zirro_Bomb` (`$0D80,X`: `ZirroBomb_Falling`, `ZirroBomb_Exploding`), falling to ground (`SFX2.0C`) then dealing damage via `CheckDamageToLink_long`.

**`$AA` Pikit** — `bank_1E.asm` `Sprite_AA_Pikit` (`$1E8BBF`)
- **States** (`$0D80,X`): `Pikit_PikNextMovement`, `Pikit_LandAndAttack`, `Pikit_Steal`.
- **Behavior:** Hops toward Link or in a random direction, lands, and if close extends its tongue (`Pikit_Steal`, `SFX2.26`). At `$0DF0,X == $2E` it randomly steals a bomb (`$7EF343`), arrow (`$7EF377`), rupee (`$7EF360`), or non-Mirror shield (`$7EF35A < $03`).
- **Quirks:** Source comment notes `STZ $07` in `Pikit_Steal` is useless (likely a typo). Stolen shield is dropped back as `$E6`.

**`$AB` Crystal Maiden** — `bank_1E.asm` `Sprite_AB_CrystalMaiden` (`$1ECDFD`)
- **States** (`$0D80,X` via `CrystalMaiden_RunCutscene`): `CrystalMaiden_DisableSubscreen`, `CrystalMaiden_EnableSubscreen`, `CrystalMaiden_WaitForCrystalGrowth`, `CrystalMaiden_Emerge`, `CrystalMaiden_DelaySpeech`, `CrystalMaiden_GiveSpeech`, `CrystalMaiden_DoYouUnderstand`, `CrystalMaiden_GoodLuckKid`, `CrystalMaiden_KickOutOfDungeon`.
- **Behavior:** Plays sparkles (`AncillaAdd_SwordChargeSparkle_preserveX`), fades palette (`PaletteFilter_Sprite5Left`), displays dungeon-specific `MESSAGE $0130`–`$0136` (or `$013A` in Turtle Rock with all crystals in `$7EF37A`), then `$0138` (loops back if declined) and `$0137`, updates map marker `$7EF3C7`, and exits via `PrepareDungeonExitFromBossFight`.

**`$AC` Apple** — `bank_1E.asm` `Sprite_AC_Apple` (`$1EF509`)
- **States:** Two-branch via `$0D80,X`: `ApplesInTree` (`0`) vs `Apple` (nonzero).
- **Behavior:** `ApplesInTree` waits until `$0E90,X == 0` (tree bonked), deletes itself, and spawns `$AC` apples with randomized trajectories (`SpawnApple`). `Apple` falls via `MoveSpriteXYZ_bank1E`, flickers before despawning, and on contact (`CheckDamageToLink_bank1E`) plays `SFX3.0B` and restores +1 heart (`$7EF372`).

**`$AD` Old Man** — `bank_1E.asm` `Sprite_AD_OldMan` (`$1EE98C`)
- **States:** Outer `$0E80,X`: `OldMan_Lost`, `OldMan_Returning`, `OldMan_Home`. Inner `$0D80,X`: `Lost` → `OldMan_Wait`, `OldMan_BecomeFollower`; `Returning` → `OldMan_GiveMirror`, `OldMan_Move`, `OldMan_EnterDoor`, `OldMan_FinishUp`.
- **Behavior:** In `Lost`, shows `MESSAGE $009A` on contact and converts into `FOLLOWER 04` (`$7EF3CC`), caching room entry and updating `$7EF3C8`. In `Returning`, grants `ITEMGET 1A` (Magic Mirror) via `GrantItemReceipt`, walks into the door, and despawns. In `Home` (`ROOM $00E4`), acts as a barrier, shows `MESSAGE $009C`–`$009E` (depending on `$7EF3C5` / Moon Pearl `$7EF357`), and heals Link to full (`$7EF372 = $A0`).
- **Quirks:** Source comment notes `OldMan_GiveMirror` writes `$7EF3C8`, which is why rescuing him during rain state spawns Link at Sanctuary.

**`$AE`, `$AF`, `$B0`, `$B1` Pipes (Down / Up / Right / Left)** — `bank_1E.asm` `Sprite_AE_Pipe_Down` / `Sprite_AF_Pipe_Up` / `Sprite_B0_Pipe_Right` / `Sprite_B1_Pipe_Left` (`$1EFB72`)
- **States** (uses **`$0DC0,X`**, not `$0D80,X`): `Pipe_LocatePath`, `Pipe_FindEndPoint`, `Pipe_Idle`, `Pipe_DragLink`, `Pipe_MoveLink`, `Pipe_Reset`.
- **Behavior:** Traces Somaria/pipe track tiles (`$B0`–`$BF`) to locate its endpoint (`TILETYPE BE`). When Link touches and passes `ValidatePipeEntry`, resets Link properties, drags him along the path using `SomariaPlatformAndPipe_HandleMovement` / `SomariaPlatform_HandleDrag` (playing `SFX2.0B` on corner tiles `$B2`/`$B6`), calls `HandleLinkAnimation_FullLongEntry` / `HandleIndoorCameraAndDoors_long` / `CancelDash_long`, then resets to `Pipe_Idle`.

**`$B2` Good Bee / Player Bee** — `bank_1E.asm` `Sprite_B2_PlayerBee` (`$1EDE5D`)
- **States** (`$0D80,X`): `GoodBee_Dormant`, `PlayerBee_Main`, `Bee_Captured` (`$1EDDEB`).
- **Behavior:** `GoodBee_Dormant` checks all 4 bottle slots (`$7EF35C`–`$7EF35F`) and spawns a wild `$79` bee (`GoodBee_SpawnSelf`). `PlayerBee_Main` hovers (`Bee_HandleZ`), scans for active enemy slots (`PlayerBee_FindTarget` → `PlayerBee_HoneInOnTarget`) up to `PlayerBee_AttackQuota` (10 normal, 20 good bee), emits `SpawnBeeSparkle` if good bee, and can be caught with the net (`MESSAGE $00C6` → `Bee_Captured`).

**`$B3` Pedestal Plaque** — `bank_1E.asm` `Sprite_B3_PedestalPlaque` (`$1EE03E`)
- **States:** Single-state; branches on overworld area (`OW $30` → `DesertTablet`, else `MasterSwordPedestal`).
- **Behavior:** Invisible interaction trigger. `MasterSwordPedestal` displays `MESSAGE $00B4` (or `$00B5` with Book of Mudora). `DesertTablet` displays `MESSAGE $00BA` (or `$00BB` with Book) and calls `InitiateDesertCutscene` when read with the Book.

**`$B4` Purple Chest** — `bank_1E.asm` `Sprite_B4_PurpleChest` (`$1EE0D7`)
- **States:** Single-state (`$0D80,X` toggled after contact message).
- **Behavior:** Draws with `SpriteDraw_SingleLarge_long`. On contact shows `MESSAGE $0114` and, if no follower is present (`$7EF3CC`), sets `FOLLOWER 0C`, calls `LoadFollowerGraphics` / `BecomeFollower`, and despawns.

**`$B5` Bomb Shop** — `bank_1E.asm` `Sprite_B5_BombShop` (`$1EE10B`)
- **States** (`$0E80,X` subtype): `BombShop_Clerk`, `BombShop_Bomb`, `BombShop_SuperBomb`, `BombShop_Huff`.
- **Behavior:** `Clerk` is a barrier that breathes (`SFX3.11`/`SFX3.12`), spawns `Huff` (`$B5`, `$0E80,Y = 3`), and shows `MESSAGE $0115` or `$0116` (checking crystals 5 & 6 in `$7EF37A` and dwarf rescue in `$7EF3C9`). `Bomb` sells 30 bombs (grants `ITEMGET 28` + 27 via `$7EF375`) for 100 rupees (`MESSAGE $0117`, or `$016C` if full). `SuperBomb` sells `FOLLOWER 0D` for 100 rupees (`MESSAGE $0118`).

**`$B6` Kiki** — `bank_1E.asm` `Sprite_B6_Kiki` (`$1EE2E9`)
- **States:** Outer `$0E80,X`: `Kiki_Dormant`, `Kiki_OfferEntranceService`, `Kiki_OfferInitialService`, `Kiki_Flee`. Inner `$0D80,X`: `InitialService` → `OfferToFollow`, `OfferToFollowTransaction`, `MoveTowardsLink`, `WaitABit`, `EndIntroductionCutscene`; `EntranceService` → `OfferToOpenPOD`, `VerifyPurchase`, `HopToSpot`, `DartHead`, `HopToSpot`, `DartHead`, `HopToSpot`, `WalkOnRoof`, `ReadyButtonPress`, `SlamButton`, `IdleOnRoof`.
- **Behavior:** `Dormant` triggers on contact if `FOLLOWER 0A` isn't already active and attaches Kiki as follower. `InitialService` charges 10 rupees (`MESSAGE $011C`/`$011D`/`$011E`). `EntranceService` charges 100 rupees (`MESSAGE $0119`/`$011A`/`$011B`), then hops onto Palace of Darkness's roof and slams the switch (`SFX3.25`); declining/too poor sends Kiki to `Kiki_Flee`.

**`$B7` Blind Maiden** — `bank_1E.asm` `Sprite_B7_BlindMaiden` (`$1EE8B0`)
- **States:** Single-state (`$0D80,X` switches to follower conversion after message).
- **Behavior:** Tracks Link (`TrackBodyToHead`), shows `MESSAGE $0120` on contact, then sets `FOLLOWER 06` (`$7EF3CC`), calls `LoadFollowerGraphics` / `BecomeFollower`, and despawns.

**`$B8` Dialogue Tester *(unused)*** — `bank_1E.asm` `Sprite_B8_DialogueTester` (`$1EEAE1`)
- **States** (`$0D80,X`): `DialogueTester_Initialize`, `DialogueTester_TestMessage`, `DialogueTester_NextMessage`.
- **Behavior:** Developer debug sprite drawn with `SpriteDraw_Priest`. Shows the message indexed by `$0D90,X`/`$0DA0,X` on contact and increments through every message ID in the game.

**`$B9` Bully and Pink Ball** — `bank_1E.asm` `Sprite_B9_BullyAndPinkBall` (`$1EEB2D`)
- **States:** Outer `$0E80,X`: `PinkBall`, `PinkBall_Distress`, `Bully`. Inner `$0D80,X` (`Bully`): `Bully_ChaseVictim`, `Bully_PuntVictim`, `Bully_Idle`.
- **Behavior:** `Bully` chases its paired `PinkBall` slot (`$0EB0,X`), punts it with `BOIoiOIoiOING`, and pauses. `PinkBall` bounces off walls/ground, flips upright/upside-down while showing `DrawSpriteDistress`, and hops toward Link's map block; both handle solicited/contact messages.

**`$BA` Whirlpool** — `bank_1E.asm` `Sprite_BA_Whirlpool` (`$1EEE54`)
- **States:** Single-state; branches on overworld area (`OW $1B` → `CastleWarp`, else `Whirlpool`).
- **Behavior:** On `OW $1B` (Hyrule Castle gate), checks a hardcoded hitbox and sets `LINKDO = $14` (`$5D`) to warp Link to the Dark World. Elsewhere, draws in OAM region B and checks `CheckDamageToLink_same_layer_long` to trigger water whirlpool warping.

**`$BB` Shopkeeper / Chest Game Guy / Nice Thief** — `bank_1E.asm` `Sprite_BB_Shopkeeper` (`$1EEEE3`)
- **States:** Outer `$0E80,X` (14 entries): `Shopkeeper_StandardClerk`, `ChestGameGuy`, `NiceThiefWithGift`, `MiniChestGameGuy`, `LostWoodsChestGameGuy`, `NiceThiefUnderRock` (×2), `ShopItem_RedPotion150`, `ShopItem_FighterShield`, `ShopItem_FireShield`, `ShopItem_Heart`, `ShopItem_Arrows`, `ShopItem_Bombs`, `ShopItem_Bee`.
- **Behavior:** Clerks act as barriers (`BehaveAsBarrier`) and show welcome/solicited dialogue (`StandardClerk`: `MESSAGE $0163`/`$015D`; `ChestGameGuy`: 30 rupees, `$015E`/`$015F`/`$0161`/`$0162`/`$017D`; `MiniChestGameGuy`: 20 rupees, `$017C`–`$017E`; `LostWoodsChestGameGuy`: 100 rupees, `$017F`/`$017D`/`$017E`). `NiceThiefWithGift` gives `ITEMGET 46` (`MESSAGE $0174`); `NiceThiefUnderRock` gives `$0175`/`$0176`.
- **Shop items:** Red Potion (150r, `ITEMGET 2E`), Fighter Shield (50r, `ITEMGET 04`), Fire Shield (500r, `ITEMGET 05`), Heart (10r, `ITEMGET 42`), Arrows (30r, `ITEMGET 44`), Bombs (50r, `ITEMGET 31`), Bee (10r, `ITEMGET 0E`). Shield items call `ShopItem_MakeShieldsDeflect` to deflect Link's attacks and reject purchase (`MESSAGE $0164`) if already owned (`$7EF35A`).

**`$BC` Drunkard** — `bank_1E.asm` `Sprite_BC_Drunkard` (`$1EF5F7`)
- **States:** Single-state.
- **Behavior:** Drawn with `SpriteDraw_Drunkard`, acts as a solid barrier (`BehaveAsBarrier`), cycles animation on a random timer, and shows `MESSAGE $0173` on solicited interaction.

---

### Bank `$1D` (`$BD`–`$C8`)

**`$BD` Vitreous** — `bank_1D.asm` `Sprite_BD_Vitreous` (`$1DE4C8`)
- **States** (`$0D80,X`): `Vitreous_DunkedInGoo`, `Vitreous_Lightningening`, `Vitreous_Bouncing`.
- **Behavior:** Calls `Vitreous_SetMinionsForth` each frame to activate small eyes (`$BE`) from `Vitreous_EyeballRoster` (`SFX2.15`). Alternates waiting in goo (`DunkedInGoo`, `SFX2.35` telegraph) and casting lightning (`Lightningening` → `Sprite_SpawnLightning`). Once eyes are depleted, shakes and transitions to `Vitreous_Bouncing`, leaping toward Link (`ApplySpeedTowardsLink_long`, `SFX2.21`).
- **Quirks:** Source comment notes `Vitreous_EyeballRoster` lists eyeballs `$0C` and `$0D` only once each (half the draft chance of other eyes).

**`$BE` Vitreous Small Eye** — `bank_1D.asm` `Sprite_BE_VitreousEye` (`$1DE773`)
- **States:** Simple `$0D80,X` check: dormant in goo vs `VitreousEye_TargetLink` / `VitreousEye_ApproachTarget` vs `VitreousEye_ReturnHome`.
- **Behavior:** Harmless while submerged in goo. When drafted by `$BD`, moves toward Link using `ProjectSpriteSpeedTowardsLocation_long` (exchanging damage with a shortened recoil timer), then returns to its home coordinate and resets `$0D80,X = 0`.

**`$BF` Lightning** — `bank_1D.asm` `Sprite_BF_Lightning` (`$1DE3ED`)
- **States:** Single-state.
- **Behavior:** Checks `ROOM $0020` for sprite graphic set selection, draws with `SpriteDraw_SingleLarge_long`, and spawns descending trail segments (`SpawnLightningTrail`) with randomized X offsets until expiring (`$0DD0,X = 0`).

**`$C0` Catfish** — `bank_1D.asm` `Sprite_C0_Catfish` (`$1DDF49`)
- **States:** Outer `$0D90,X`: negative → `SplashOfWater`, positive → `TossedFishItem`, `0` → `TheCatfishHimself` (`$0D80,X`: `Catfish_Sleep`, `Catfish_TheRumbling`, `Catfish_Surface`, `Catfish_LeaveMeAlone`).
- **Behavior:** `Sleep` scans sprite slots for a drowning sprite (`SPR0STATE == $03`) inside its ring, rumbles with splashes (`SFX1.05`/`SFX1.07`), surfaces, and shows `MESSAGE $0128` (no Quake in `$7EF349`) or `$0129` (has Quake). Without Quake it regurgitates the Quake Medallion (`RegurgitateQuakeMedallion`); with Quake it randomly spits a `$4A` bomb (`SpawnSpriteBomb`) or fireball (`ShootFireball`), then despawns.

**`$C1` Cutscene Agahnim** — `bank_1D.asm` `Sprite_C1_CutsceneAgahnim` (`$1DD234`)
- **States:** Outer `$0D90,X`: `CutsceneAgahnim_Agahnim`, `CutsceneAgahnim_Zelda` (`$1DD57D`). Inner `$0D80,X` (Agahnim): `HelloMyNameIs`, `LightAsAFeatherStiffAsABoard`, `BanishZelda`, `MadeHerGoPoof`, `Brag`, `HideBehindCurtain`, `ExistNoMore`.
- **Behavior:** Locks player input, shows `MESSAGE $013B`, levitates Zelda (hardcoded slot `$0F` via `$0F7F`) up to 16 px, casts the banishing spell (`SFX3.27`/`SFX3.2B`, flashes screen for `$78` frames, `SFX2.33`), shows `MESSAGE $013C`, glides through the curtain (`SFX3.28`) spawning transparent `$C1` afterimages (`Agahnim_ApplyMotionBlur`), then sets the death/room flag and despawns.

**`$C2` Boulder / Shrapnel** — `bank_1D.asm` `Sprite_C2_Boulder` (`$1DCFCB`)
- **States:** Two-branch via indoors flag `$1B`: `Boulder` (`0`, outdoors) vs `Shrapnel` (nonzero, indoors, from Lanmolas).
- **Behavior:** `Boulder` bounces down Death Mountain (`MoveSpriteXYZ_bank1D`), picking random left/right bounce velocity on landing (`SFX2.0B`) and checking damage. `Shrapnel` flies in 3D, uses a hardcoded hitbox check (`AttemptDamageToLinkPlusRecoil_long`), and deletes on tile collision.

**`$C3` Gibo** — `bank_1D.asm` `Sprite_C3_Gibo` (`$1DCCE1`)
- **States:** Outer `$0DA0,X`: `Gibo_Body` (`0`) vs `Gibo_Nucleus` (nonzero). Inner `$0D80,X` (Body): `Gibo_Mitosis`, `Gibo_Osmosis`, `Gibo_ConsumeDaughter`.
- **Behavior:** `Mitosis` spawns a vulnerable `$C3` `Gibo_Nucleus` (targeting Link every 3 splits, else random); `Osmosis` waits idly; `ConsumeDaughter` pulls the nucleus back and deletes it. `Gibo_Body` checks `CheckDamageToLink_long` only; `Gibo_Nucleus` takes damage from Link and bounces off walls.
- **Quirks:** If the nucleus enters `SPR0STATE == $06`, `Gibo_Body` also dies—source comment notes a bug where it never checks whether it actually owns that nucleus slot.

**`$C4` Thief** — `bank_1D.asm` `Sprite_C4_Thief` (`$1DC8D8`)
- **States** (`$0D80,X`): `Thief_Loitering`, `Thief_Watching`, `Thief_Chasing`, `Thief_Stealing`.
- **Behavior:** Watches Link when close, then chases (`ApplySpeedTowardsLink_long`). On bumping Link (`CheckDamageToLink_long`), plays `Thief_MakeBOMPNoise` and calls `Thief_SpillItems` (spawning bombs `$DC`, arrows `$E1`, and rupees `$D9`), then enters `Stealing` (`Thief_ScanForBooty` → `Thief_GrabBooty`) to scoop up spilled `$DC`/`$E1`/`$D9` pickups before returning to `Loitering`.

**`$C5` Medusa / Poe in Grave** — `bank_1D.asm` `Sprite_C5_Medusa` (`$1DC7EB`)
- **States:** Two-branch via `$1B`: `PoeInGrave` (`0`, outdoors) vs `Medusa` (nonzero, indoors).
- **Behavior:** `PoeInGrave` waits until its tile collision clears (grave pushed), then transforms itself in place into `$19` Poe (`LoadSpriteProperties`, `SFX3.19`). `Medusa` is a stationary dungeon statue that periodically fires fireballs via `ShootFireball` + `Fireball_Configure`.

**`$C6` Yomo Medusa** — `bank_1D.asm` `Sprite_C6_YomoMedusa` (`$1DC869`)
- **States:** Single-state.
- **Behavior:** Stationary four-way Medusa statue (invisible sprite placed over room tile). Checks Link's direction/sword swing (`.check_for_swing`) and periodically fires fireballs via `ShootFireball` + `Fireball_Configure`.

**`$C7` Pokey** — `bank_1D.asm` `Sprite_C7_Pokey` (`$1DC64F`)
- **States:** Outer `$0DB0,X`: `Pokey_FullStack` (`0`) vs `PokeyPart` (nonzero). Inner `$0D80,X` (FullStack): `Pokey_ResetBounce`, `Pokey_MoveFaster`.
- **Behavior:** Bounces diagonally (`MoveSpriteXYZ_bank1D`) and rebounds off walls via `Sprite_BounceFromTileCollision`. When hit, peels off a `$C7` `PokeyPart` segment that bounces (`SFX2.21`) and shatters (`SPR0STATE = $06`, `SFX2.1E`).

**`$C8` Big Fairy / Fairy Cloud** — `bank_1D.asm` `Sprite_C8_BigFairy` (`$1DC414`)
- **States:** Outer `$0EB0,X`: `BigFairy` (`0`) (`$0D80,X`: `BigFairy_WaitForLink`, `BigFairy_DoAbsolutelyNothing`) vs `FairyCloud` (nonzero) (`$0D80,X`: `FairyCloud_ApproachLink`, `FairyCloud_WaitForHeal`, `FairyCloud_Dissipate`).
- **Behavior:** `BigFairy` sparkles until Link approaches, cancels dash, shows `MESSAGE $0158`, sets the cutscene flag, and spawns a `$C8` `FairyCloud`. `FairyCloud` flies to Link (`SFX2.31`), refills health via `$7EF372`, waits until `$7EF36D` is full, sets hardcoded `$0E10` (slot 0) timer, and dissipates.
