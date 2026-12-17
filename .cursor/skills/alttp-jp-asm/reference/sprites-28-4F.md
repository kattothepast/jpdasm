# Sprite AI: $28–$4F

## Load when
- Tracing active-state (`SPR0STATE` = `$09`) AI, state machines, timers, spawns, messages, or flags for sprite IDs `$28`–`$4F`.
- Checking shared routines (`$34`/`$3D` `Snitch_Main`, `$3E`/`$17` `Hoarder`, `$3F`/`$40` `TutorialGuardOrBarrier`, `$41`–`$43` `Guard_Main`, `$46`/`$48` archers, `$47`/`$49` bush guards, `$4E`/`$4F` `Popo`).

## Skip when
- Working on the generic sprite engine, OAM allocation, or cross-bank motion helpers (see `sprites.md` instead).
- Looking up raw per-sprite scratch WRAM slot assignments (see `resources/sprites.txt` directly; not duplicated here).

*Optional:* also read `sprites.md` for `SpriteModule_Active.vectors` (`$06928A`) and `SpriteModule_Active_bank05` (`$05B5C3`), or `resources/sprites.txt` for per-sprite WRAM notes and `values.asm` for ID enums. IDs `$41`–`$4F` dispatch via `SpriteModule_Active_bank05_bounce` (`$06BFF2`).

---

### `$28` Storyteller — `bank_06.asm` `Sprite_28_Storyteller` (`$06AD77`)
- **States:** Dispatches `$0E80,X` -> `Storyteller_Bird`, `HamburgerHelper`, `Octopus`, `Broccoli`, `Watto`. All except `Broccoli` dispatch `$0D80,X`: `Storyteller_Idle`, `*_TellStory`, `Storyteller_RestoreHealth`.
- **Behavior & transitions:** `BehaveAsBarrier` NPCs. Paid variants solicit `MESSAGE 00FC`; accepting (`$1CE8 == 0`) charges 20 rupees (`$7EF360`), shows `00FD`/`00FF`/`0100`/`0101`, and refills health (`$7EF372 = $A0`); refusing/too poor shows `00FE`. `Broccoli` flips periodically and solicits `MESSAGE 0147` for free; `Watto` bobs in Z.

### `$29` Adult — `bank_0D.asm` `Sprite_29_Adult` (`$0DC2D1`, via `_bounce`)
- **States:** Dispatches `$0E80,X` -> `FluteDad`, `ThiefHideoutGuy`, `BlindsHutGuy`.
- **Behavior & transitions:** All call `BehaveAsBarrier`. `BlindsHutGuy` solicits `MESSAGE 0170`; `ThiefHideoutGuy` faces Link (clamping up->down) and solicits `MESSAGE 016F`. `FluteDad` solicits `009F` (no flute) or `00A2` (`$7EF34C >= 2`); playing the flute (`$0202 == $0D`, `$F0` bit 6) while touching triggers `00A0` and sets `$0D80,X = 1` (`00A1`).

### `$2A` Sweeping Lady — `bank_0D.asm` `Sprite_2A_SweepingLady` (`$0DC4A5`, via `_bounce`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Animates on a 16-frame toggle, calls `BehaveAsBarrier`, and solicits `MESSAGE 00A3`.

### `$2B` Hobo — `bank_06.asm` `Sprite_2B_Hobo` (`$06BDC9`)
- **States:** Dispatches `$0E80,X` -> `Hobo`, `SnotBubble`, `Campfire`, `AirPollution`. `Hobo` dispatches `$0D80,X`: `Hobo_Sleep`, `Hobo_Awoken`, `Hobo_GiveBottle`, `Hobo_BackToSleep`.
- **Behavior & transitions:** Blocks Link/cancels dash and spawns `SnotBubble` every `$A0` frames while sleeping. Pressing A while touching freezes Link (`$02E4 = 1`), wakes up, shows `MESSAGE 00D5`, sets `$7EF280,X |= $20` and `$7EF3C9 |= $01`, grants `ITEMGET 16` (Bottle), then returns to sleep (`$02E4 = 0`).

### `$2C` Lumberjacks — `bank_0D.asm` `Sprite_2C_Lumberjacks` (`$0DC50B`, via `_bounce`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Uses `CheckProximityToBumpkin` for inner barrier and outer talk box (A-press, `$F6` bit 7). Selects `MESSAGE 012A`/`012B` (sword `$7EF359 < 2`) or `012C`/`012B` (`>= 2`) based on whether Link is left or right of the sprite, and animates every 32 frames.

### `$2D` Neckless Man — `bank_0D.asm` `Sprite_2D_NecklessMan` (`$0DC6DE`, via `_bounce`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Calls `BehaveAsBarrier`, solicits `MESSAGE 00B3`, and toggles 2-frame animation from `$1A`.

### `$2E` Flute Kid — `bank_06.asm` `Sprite_2E_FluteKid` (`$06AF43`)
- **States:** Dispatches `$0EB0,X` -> `FluteKid`, `Quaver`. `FluteKid` dispatches `$0E80,X` -> `FluteKid_Human` (`$0D80,X`: `FluteKid_Chillin`, `FluteKid_AboutToDisappear`, `FluteKid_PhaseOut`, `FluteKid_HeDisappeared`), `Stumpy` (`$0D80,X`: `Stumpy_Initialize`, `Stumpy_WaitForConvo`, `Stumpy_GiveShovel`, `Stumpy_WaitForMusic`, `Stumpy_BecomeTree`, `Stumpy_AmTree`).
- **Behavior & transitions:** `FluteKid_Human` spawns `Quaver` notes and plays `SFX1.0B`; when Link approaches (or `$7EF34C >= 2`), freezes Link (`$02E4 = 1`), fades out via `PaletteFilter_Sprite5Left` / `AssertTranslucencySwap` (`SFX1.80`, `SFX2.33`), restores palettes, and despawns. `Stumpy` branches on `$7EF34C & 3` (`Stumpy_Supplicate` `00E3`, `Stumpy_GetMeMyDamnFlute` `00E6`, `Stumpy_ThanksButYouKeepIt` `00E7`, `Stumpy_SorryButAmTree`), grants `ITEMGET 13` (Shovel), and turns into a tree when the flute is played.

### `$2F` Race Game Lady — `bank_0D.asm` `Sprite_2F_RaceGameLady` (`$0DCB44`, via `_bounce`)
- **States (`$0D80,X`):** `RaceGameLady_Idle`, `RaceGameLady_FireStarterPistol`, `RaceGameLady_TimeRun`.
- **Behavior & transitions:** Tracks Link with head/body. Contacting from the left (`$0D10,X >= $22`) shows `MESSAGE 00CE` (cheater); otherwise shows `00CA`, clears 32-bit timer `$7FFE00`–`$7FFE03` and `$0ABF`, fires `SFX3.07`, and increments `$7FFE00` every `$3F` (63) frames (source comment flags `[WEIRD]`).

### `$30` Race Game Guy — `bank_0D.asm` `Sprite_30_RaceGameGuy` (`$0DCBDA`, via `_bounce`)
- **States (`$0D80,X`):** `RaceGameGuy_VerifyRun`, `RaceGameGuy_MakeModDecision`, `RaceGameGuy_RejectRun`, `RaceGameGuy_AcceptRun`, `RaceGameGuy_IdleInDiscord`.
- **Behavior & transitions:** If `$0ABF != 0`, disqualifies with `MESSAGE 00CE` on contact. Copies `$7FFE00`–`$7FFE03` to `$7FFE04`–`$7FFE07` and converts to decimal digits; checks `$7EF280,X` bit 6 (`00CD` if already won) and passes the run if `$7FFE05 == 0` and `$7FFE04 < $10` (16, `MESSAGE 00CB`).

### `$31` Fortune Teller — `bank_0D.asm` `Sprite_31_FortuneTeller` (`$0DC75A`, via `_bounce`)
- **States:** Dispatches `$0E80,X` -> `FortuneTeller`, `SmithyBlockade`. `FortuneTeller` splits on `$7EF3CA` bit 6 into `FortuneTeller_LightWorld` and `FortuneTeller_DarkWorld`, each with 8 `$0D80,X` states: `*_PrecognizantResponse`, `*_Reject`, `*_OfferReading`, `*_HandleResponse`, `FortuneTeller_PerformPseudoScience`, `*_DemandPayment`, `*_TakeMoney`, `*_DoNothing`.
- **Behavior & transitions:** Picks a random price from `FortunePrices` (`10, 15, 20, 30` rupees); rejects with `MESSAGE 00F0` if `$7EF360` is below it, otherwise offers `00F1`, freezes Link for `$FF` frames while animating, displays one of `MESSAGE 00E8`–`00FB`, and charges the fee.
- **Quirks / sub-sprites:** `SmithyBlockade` (`$0DC76D`) is an invisible barrier that aborts movement and cancels dashes on contact.

### `$32` Arguing Brothers — `bank_05.asm` `Sprite_32_ArguingBrothers` (`$05E00B`, via `_bounce`)
- **States:** Single-state (no reachable `JumpTableLocal`).
- **Behavior & transitions:** `BehaveAsBarrier` NPC tracking Link. Uses room ID `$A0` bit 0 (`$00F4` west -> `MESSAGE 012F`; `$00F5` east -> `012D` if `$0401 == 0`, else `012E`).
- **Quirks:** Immediately followed by dead wandering state machine `UNREACHABLE_05E052` (`UNREACHABLE_05E06B`, `UNREACHABLE_05E0B6`).

### `$33` Rupee Pull — `bank_05.asm` `Sprite_33_RupeePull` (`$05E24D`, via `_bounce`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Invisible interaction sprite (same pull pattern as `$14`). Sets `$03F8 = 1` / `$0D90,X = 1` while touching; on release with `$0308` bit 0 set, despawns and calls `RupeePull_SpawnPrize` and `SpawnPoofGarnish`.

### `$34` Young Snitch — `bank_05.asm` `Sprite_34_YoungSnitch` (`$05E2EA`, via `_bounce`)
- **States (`$0D80,X`):** Shares `Snitch_Main` (`$05E6BF`): `Snitch_Meander`, `Snitch_FreakOut`, `Snitch_OpenDoor`, `Snitch_SlamDoor`.
- **Behavior & transitions:** Draws `SpriteDraw_YoungSnitch` while `$0D80,X < 2`, then runs `Snitch_Main` (see `$3D` Old Snitch).

### `$35` Innkeeper — `bank_05.asm` `Sprite_35_Innkeeper` (`$05E3A7`, via `_bounce`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** `BehaveAsBarrier` NPC; indexes `.messages_low`/`.messages_high` (`MESSAGE 0180` / `0181`) by `$7EF356` (Flippers).

### `$36` Witch — `bank_05.asm` `Sprite_36_Witch` (`$05E3F3`, via `_bounce`)
- **States (`$0D80,X`):** `Witch_DiscussThings`, `Witch_GrantByrna`. `DiscussThings` dispatches `$00` (5-entry table: `Witch_DiscussMushroom`, `Witch_YouHaveShroom` x4).
- **Behavior & transitions:** Randomizes stirring speed (`$0D90,X = 2..3`) and blocks Link. If `$7EF344 == 2`, solicits `MESSAGE 0048`; if `== 1` (mushroom), solicits `004A` or accepts it on Y-press (`$F0` bit 6) with `$0202 == 5` (clears `$7EF344`, sets `$7EF212 |= $80`, shows `0049`, `SFX1.0D`).
- **Quirks:** `Witch_GrantByrna` (`$05E453`, `ITEMGET 18` Byrna) is never triggered inside `Sprite_36_Witch` (nothing writes `$0D80,X = 1`); `$00` in `DiscussThings` only ever holds `0` or `1`.

### `$37` Waterfall — `bank_1A.asm` `Sprite_37_Waterfall` (`$1AF5A5`, via `_bounce`)
- **States:** Dispatches `$0E80,X` -> `Waterfall`, `BatCrash`. `BatCrash` dispatches `$0D80,X`: `BatCrash_Approach`, `BatCrash_Ascend`, `BatCrash_DiveBomb`, `BatCrash_StallTheInevitable`.
- **Behavior & transitions:** `Waterfall` is an invisible trigger: on Link contact spawns `AncillaAdd_WaterfallSplash`, except on `OW 43` (Ganon's Tower) where it spawns `AncillaAdd_GTCutscene`. `BatCrash` drives the Pyramid-opening bat cutscene, shaking `$011C`/`$011D`, playing `SFX2.03` / `SFX1.05`, and calling `BatCrash_DrawHardcodedGarbageMask`.

### `$38` Eye Statue — `bank_05.asm` `Sprite_38_EyeStatue` (`$05E62B`, via `_bounce`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Invisible trigger; exits once `$0DA0,X != 0`. When Link is in direction `2` (down) and `$0BB0,X == $09`, increments `$0642` and sets `$0DA0,X = 1`.

### `$39` Locksmith — `bank_06.asm` `Sprite_39_Locksmith` (`$06BCB4`)
- **States (`$0D80,X`):** `Locksmith_Chillin`, `Locksmith_FollowLink`, `Locksmith_OfferService`, `Locksmith_RespondToAnswer`, `Locksmith_JustPromiseOkay`, `Locksmith_SilentDismay`.
- **Behavior & transitions:** `BehaveAsBarrier` NPC. In `Chillin`, solicits `MESSAGE 0105` and probes `$10` px left; when clear, transitions to `FollowLink` (or `SilentDismay` if `$7EF3CC != 0`). `FollowLink` sets `FOLLOWER 09` (`$7EF3CC`) and despawns. `OfferService` shows `0107`; accepting without chest (`$7EF3D3 == 0`) grants `ITEMGET 16` (Bottle), sets `$7EF3C9 |= $10`, and clears `$7EF3CC` (with chest shows `010A`; refusing shows `0108`). `JustPromiseOkay` shows `0109`.

### `$3A` Magic Bat — `bank_05.asm` `Sprite_3A_MagicBat` (`$05FACA`, via `_bounce`)
- **States:** `$0EB0,X != 0` -> `MagicBatLightning`; else `MagicBat` dispatches `$0D80,X`: `MagicBat_Dormant`, `MagicBat_Ascend`, `MagicBat_Attack`, `MagicBat_EnhanceMagic`, `MagicBat_Retreat`.
- **Behavior & transitions:** Dormant while `$7EF37B >= 1` or Link is not touching; if any ancilla slot `0..4` holds `ANCILLA 1A` (Magic Powder), spawns explosion, `SFX1.0D`, freezes Link (`$02E4 = 1`), ascends zigzagging, shows `MESSAGE 010E`, attacks, then in `EnhanceMagic` shows `010F`, restores BG palettes, and sets `$7EF37B = 1` (1/2 magic).
- **Quirks:** Only checks that powder *exists* while Link touches the altar, not that it hits it (source comment).

### `$3B` Bonk Item — `bank_05.asm` `Sprite_3B_BonkItem` (`$05FBEF`, via `_bounce`)
- **States:** Dispatches `$0DC0,X` -> `BookOfMudora` (`BookOfMudora_WaitForBonk`, `BonkItem_KnockedDown`, `BonkItem_Land`, `BookOfMudora_GrantLiterature`), `BonkKey` (`BonkKey_Undisturbed`, `BonkItem_KnockedDown`, `BonkItem_Land`, `BonkKey_GrantKey`), `LumberjackTree` (`LumberjackTree_WaitForBonk`, `LumberjackTree_ExplodeViolently`, `LumberjackTree_DispersionOfLeaves`).
- **Behavior & transitions:** `BonkKey` and `BookOfMudora` wait for proximity + screen shake (`$011A | $011C != 0`), then bounce to the ground (`SFX3.14`); `BonkKey` increments `$7EF36F` (small keys) and despawns, `BookOfMudora` grants `ITEMGET 1D` (Book) and despawns. `LumberjackTree` acts as a barrier/dash-repeller until bonked.

### `$3C` Kid in Kakariko — `bank_05.asm` `Sprite_3C_KidInKak` (`$05FF5E`, via `_bounce`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** `BehaveAsBarrier` NPC tracking Link. If `$7EF3C7 < 3`, solicits `MESSAGE 0145` and sets `$7EF3C7 = 2`; otherwise solicits `0146`.

### `$3D` Old Snitch — `bank_05.asm` `Sprite_3D_OldSnitch` (`$05E69A`, via `_bounce`)
- **States (`$0D80,X`):** `Snitch_Meander`, `Snitch_FreakOut`, `Snitch_OpenDoor`, `Snitch_SlamDoor` (shared `Snitch_Main` `$05E6BF` with `$34`).
- **Behavior & transitions:** Indoors (`$1B != 0`), tracks Link and solicits `MESSAGE 00AB`. Outdoors, meanders until spotted/contacted, then freaks out, opens a door, and slams it (`$0DD0,X = 0`, `$02E4 = 0`). Draws via `SpriteDraw_RaceGameLady` while `$0D80,X < 3`.
- **Quirks / sub-sprites:** If `$0E30,X != 0` (transformed from `$0B` Cucco via Magic Powder), delegates to `ChickenLady` (`bank_1A.asm`, `$1AFECF`), which displays `MESSAGE 017B` at `$0DF0,X == 1` and animates every 16 frames.

### `$3E` Rock Hoarder — `bank_06.asm` `Sprite_3E_Hoarder` (`$06A874`)
- **Aliases:** Stacked with `$17` `Sprite_17_Hoarder` (`$06A874`; see `sprites-00-27.md`).
- **States (`$0D80,X`):** `0` `Hoarder_Covered`, nonzero `Hoarder_Frantic`.
- **Behavior & transitions:** Same AI as `$17`, except lifting requires `$7EF354 >= 1` (Power Glove) and the resulting `$EC` thrown sprite gets `$0DB0,X = 1` (rock).

### `$3F` Tutorial Guard — `bank_05.asm` `Sprite_3F_TutorialGuard` (`$05D553`, via `TutorialGuardOrBarrier` `$05D53B`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** `TutorialGuardOrBarrier` routes `$3F` here (and `$40` to `BarrierBounce`). On `OW 1B` uses hardcoded Y checks (`$0D00,X == $50` -> `MESSAGE 00B0`, `$90` -> `00B1`); otherwise cycles `MESSAGE 000D`–`0013` via `$0B69` on contact (`TutorialGuard_ShowMessageOnContact`).

### `$40` Lightning Gate — `bank_1D.asm` `Sprite_40_LightningGate` (`$1DF063`, via `TutorialGuardOrBarrier` `$05D53B`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Double-bounced from `bank_06` -> `bank_05` `TutorialGuardOrBarrier` -> `BarrierBounce` (`$05D543`) -> `bank_1D`. Exits if `$0DC0,X == 4`. Otherwise, attacking without Master Sword (`$7EF359 < 2`) calls `AttemptDamageToLinkPlusRecoil_long` and sets shock timer `$0360 = $40` (if `$031F == 0`); touching the hardcoded box also zaps Link (`$0360 = $40`, `$46 = $0C`, `$4D = 1`, `$0373 = 2`, `$27 = $30`).

### `$41`, `$42`, `$43` Blue / Green / Red Guard — `bank_05.asm` `Sprite_41_BlueGuard` / `Sprite_42_GreenGuard` / `Sprite_43_RedGuard` (`$05C155`)
- **States (`$0D80,X`):** `Guard_Main` (`$05C227`) `.vectors`: `Guard_Idle`, `Guard_OnPatrol`, `Guard_Surveying`, `Guard_NoticeKouhai`, `Guard_InPursuit`.
- **Behavior & transitions:** Standard patrolling/pursuing soldiers. While falling (`$0DD0,X == $05`), calls `Guard_TickTwiceAndUpdateBody` twice.
- **Quirks / sub-sprites:** If `$0DB0,X != 0`, runs `Probe` (`$05C15D`), a line-of-sight/detection raycast spawned by guards (also contains a special-case hitbox check when its parent `$0E20-1,Y` is `$CE` Blind).

### `$44` Bluesain Bolt — `bank_05.asm` `Sprite_44_BluesainBolt` (`$05CC65`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Draws `SpriteDraw_BluesainBolt`, calls `BoltGuard_TriggerChaseTheme` (plays `SFX3.04` at `$0ED0,X == $0F`, and `SONG 0C` if `$7EF3C5 == 2` on `OW 18`), `ParrySwordAttacks`, and chases Link relentlessly every 16 frames (`AppliedSpeed18`).

### `$45` Usain Bolt — `bank_05.asm` `Sprite_45_UsainBolt` (`$05CBE0`)
- **States:** Single-state (no `JumpTableLocal`).
- **Behavior & transitions:** Same chase loop, `BoltGuard_TriggerChaseTheme`, and `ParrySwordAttacks` as `$44`, but draws via `Guard_HandleAllAnimation` and slides along walls using `GuardAppliedSpeeds_X/Y` on tile collision.

### `$46` Blue Archer — `bank_05.asm` `Sprite_46_BlueArcher` (`$05CDFF`)
- **States (`$0D80,X`):** Shares `ArcherAndJavelinGuardMain` (`$05CE1B`): `Archer_Hiding`, `Archer_Walking`, `Archer_Scanning`, `Archer_NoticeKouhai`, `Archer_Agitated`, `Archer_Attack`.
- **Behavior & transitions:** Draws `SpriteDraw_ArcherGuard`, handles turning via `$0E00,X`, then enters `ArcherAndJavelinGuardMain`; taking damage/recoil (`$0EA0,X >= 4`) or Link alert (`$0FDC != 0`) alerts it immediately (`NoticeKouhaiWithoutHesitation`).

### `$47` Green Bush Guard — `bank_05.asm` `Sprite_47_GreenBushGuard` (`$05D1BF`)
- **States (`$0D80,X`):** Shares `BushGuard_Main` (`$05D1D3`): `BushGuard_Hiding`, `BushGuard_Emerging`, `BushGuard_Shoot`, `BushGuard_Retreating`.
- **Behavior & transitions:** Hidden while `$0D80,X == 0`; draws `SpriteDraw_BushGuardBush` until `$0DC0,X >= $0E`, then switches to `SpriteDraw_ArcherGuard`. Sets `$0BA0,X = 1` (invulnerable while hidden/in-bush logic handled in states).

### `$48` Red Javelin Guard — `bank_05.asm` `Sprite_48_RedJavelinGuard` (`$05CDE1`)
- **States (`$0D80,X`):** Shares `ArcherAndJavelinGuardMain` (`$05CE1B`) with `$46` (`Archer_Hiding`..`Archer_Attack`).
- **Behavior & transitions:** Identical dispatch to `$46` except drawing via `SpriteDraw_RedJavelinGuard` and its own `.anim_step` table.

### `$49` Red Bush Guard — `bank_05.asm` `Sprite_49_RedBushGuard` (`$05D1AC`)
- **States (`$0D80,X`):** Shares `BushGuard_Main` (`$05D1D3`) with `$47` (`BushGuard_Hiding`..`BushGuard_Retreating`).
- **Behavior & transitions:** Same state machine as `$47`; draws `RedJavelinGuard_Animate` when `$0D80,X == 2`, else `SpriteDraw_BushGuardBush`.

### `$4A` Bomb Guard — `bank_05.asm` `Sprite_4A_BombGuard` (`$05BE0A`)
- **States (`$0D80,X`):** `BombGuard` (`$05BF51`): `0` `BombGuard_Idle`, nonzero `BombGuard_TossingBomb` (`$0DF0,X = $70`).
- **Behavior & transitions:** Faces Link continuously and alternates idling and tossing bombs.
- **Quirks / sub-sprites:** If `$0DB0,X != 0`, runs `SpriteBomb` (`$05BE12`, also used by bombs spawned via `TransmuteSpriteToBomb` from `$11`, `$20`, `$25`): `1` -> `SpriteBomb_ExplosionIncoming`, `2` -> damages nearby sprites (`$0DD0,Y >= $09`) and Link, `>= 3` -> `SpriteBomb_Exploding` (despawns when `$0E00,X == 0`).

### `$4B` Green Knife Guard — `bank_05.asm` `Sprite_4B_GreenKnifeGuard` (`$05BCA2`)
- **States (`$0D80,X`):** `0` `GreenKnifeGuard_Idle`, nonzero `GreenKnifeGuard_Moving`.
- **Behavior & transitions:** Moves cardinally for `48..111` frames; if facing Link and aligned within `±$10` X or Y, shifts to the fast speed row (`INY` x4) and charges for `$80` frames.

### `$4C` Geldman — `bank_05.asm` `Sprite_4C_Geldman` (`$05B8B3`)
- **States (`$0D80,X`):** `Geldman_Hiding`, `Geldman_WaitForLink`, `Geldman_Ambush`, `Geldman_Chase`, `Geldman_Retreat`.
- **Behavior & transitions:** Hidden and untargetable (`$0BA0,X = 1`) in states `0`–`1`; restores spawn coords in `Hiding` when `$0DF0,X == 0`, then checks every 8th frame for Link inside `±$30` X/Y to ambush. `Chase` clears `$0BA0,X` and pursues until `$0DF0,X == 0`, then retreats.

### `$4D` Toppo — `bank_05.asm` `Sprite_4D_Toppo` (`$05BA85`)
- **States (`$0D80,X`):** `Toppo_Hiding`, `Toppo_RustleGrass`, `Toppo_PokingOut`, `Toppo_Leaping`, `Toppo_Retreat`, `Toppo_Flustered_bounce` (`bank_1D.asm` `Toppo_Flustered`, `$1DF3D4`).
- **Behavior & transitions:** Hidden in state `0`; when `$0DF0,X == 0`, jumps `±32` px from home coords (`$0D90`/`$0DA0`, `$0DB0`/`$0EB0`), rustles grass (`Toppo_VerifyTile`), pokes out (`$0F80,X = $40`), and leaps.

### `$4E`, `$4F` Popo — `bank_05.asm` `Sprite_4E_Popo` / `Sprite_4F_Popo` (`$05B80A`)
- **States (`$0D80,X`):** Manual dispatch: `0` `Popo_Idling`, `1` `Popo_Wiggling`, `2` `Popo_Moving`.
- **Behavior & transitions:** Idles, then wiggles for `$69` frames (`$0E80,X` incremented twice per frame), then picks a random 16-angle velocity (`TinySineTable`/`TinyCosineTable` x4) for `128..191` frames, moving on frames masked by `$0DA0,X` and returning to `Idling` (`$0DF0,X = $50`) on timer expiry or tile collision.
