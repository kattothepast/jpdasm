# Sprite AI: $50–$78

## Load when
- Tracing active AI states, transitions, spawns, messages, item receipts, or quirks for sprite IDs `$50`–`$78` (41 IDs; none are unused/`NULL`).
- Checking cross-bank dispatch for `$50`–`$70` (`bank_05.asm` `SpriteModule_Active_bank05` `$05B5C3`, `.main` `$05B5D3` with `SBC.b #$41`) or `$71`–`$78` (`bank_06.asm` `SpriteModule_Active.vectors` `$06928A` direct/bounce stubs).

## Skip when
- Inspecting raw per-sprite scratch WRAM field lists (read `resources/sprites.txt` directly).
- Working on the generic sprite engine, slot arrays, OAM allocation, or cross-bank motion helpers (also read `sprites.md` if needed).
- Tracing sprite IDs outside `$50`–`$78`.

*Optional references:* also read `sprites.md` for engine dispatch/helpers and `resources/sprites.txt` for per-sprite WRAM slot layouts.

---

### `$50` Cannonball — `bank_05.asm` `Sprite_50_Cannonball` (`$05B648`)
- **States:** Single-state (size flag `$0D80,X`: `0` small via `SpriteDraw_SingleLarge_long`, nonzero 4-tile big via `SpriteDraw_BigCannonball` `$05B6A4`).
- **Behavior & transitions:** Moves via `MoveSpriteXY_bank05` and toggles `$0DC0,X` every 4 frames. While `$0DF0,X == 0`, checks `CheckDamageToAndFromLink_bank05`; once `$0E10,X == 0`, hitting a tile sets `$0DF0,X = $10` and despawns (`$0DD0,X = 0`) when the timer hits `1`.

### `$51` Armos Statue — `bank_05.asm` `Sprite_51_ArmosStatue` (`$05B703`)
- **States:** Manual `$0D80,X` branch: `0` `ArmosStatue_Inactive` (`$05B733`), nonzero `ArmosStatue_Active` (`$05B7BA`).
- **Behavior & transitions:** Applies gravity (`$0F80,X -= 2`), zeroing XY velocity on landing or recoil (`$0EA0,X != 0`). While inactive (deflect bit `$0E60,X` bit 6 set), polls Link proximity every 4 frames; when `$0DF0,X == 1`, clears deflect/harmless bits, sets palette `$0F50,X = $0B`, and switches to active hopping/chasing.

### `$52` King Zora — `bank_05.asm` `Sprite_52_KingZora` (`$05995B`)
- **States:** `JumpTableLocal` on `$0D80,X`: `KingZora_Idle`, `KingZora_TheRumbling`, `KingZora_Surface`, `KingZora_Talking`, `KingZora_Submerge`.
- **Behavior & transitions:** In `Idle`, triggers when Link enters a `$20×$60` box around the sprite, cancelling dash, playing `SFX2.35`, and calling `KillThisSprite` on all other non-persistent sprites (clearing `$0308`/`$0309` if carried). Shakes BG (`$011A`/`$011B`), locks Link (`$02E4 = 1`), surfaces with `SpawnBigSplash`, then in `Talking` steps through `MESSAGE 0140` (welcome), `0141` (offer), payment of 500 rupees (`$01F4` from `$7EF360`; `0142` success, `0143` declined/broke, `0144` rejected), and `RegurgitateFlippers` before submerging.
- **Quirks:** Contains unused data block `UNREACHABLE_059972` between the jump table and `KingZora_Idle`.

### `$53` Armos Knight / Red Armos Knight — `bank_05.asm` `Sprite_53_ArmosKnight` (`$05A036`) & `bank_1D.asm` `RedArmosCrusher` (`$1DEF76`)
- **States:** `ArmosKnight_Alive` (`$05A098`) vs `ArmosKnight_Dying` (`$05A08D`) / `ArmosKnight_Dead` (`$05A050`). When awake and `$0FF8 == 1`, calls `ArmosKnight_BeRed` (`$05A18A`) -> `JSL RedArmosCrusher` (`$1DEF76`), which runs `JumpTableLocal` on `$0ED0,X`: `RedArmosCrusher_TargetLink`, `RedArmosCrusher_Jump`, `RedArmosCrusher_Hover`, `RedArmosCrusher_Slam`.
- **Behavior & transitions:** Six knights hop continuously (`$0F80,X = $30`, `SFX3.16`) while `$0FF8 > 1`, starting dormant (shaking and solid/clinking until `$0DF0,X == 0`, with `SFX2.35` at `$40`), then projecting toward or copying overlord slot coords (`$0B10`–`$0B40,X`). On death, decrements `$0FF8`; when 1 remains, resets slots `0`–`5` HP to `$30` and zeroes velocity so the last knight turns red (palette `$0F50,X = $07`), leaping at Link's coordinates (`SFX2.20`) and slamming with screen shake (`$011C`/`$011D`). Clearing the room spawns `$EA` (Heart Container, `$0D90,Y = 1`).

### `$54` Lanmolas — `bank_05.asm` `Sprite_54_Lanmolas` (`$05A3A2`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Lanmolas_Hiding`, `Lanmolas_BurrowingUp`, `Lanmolas_LeapFromSand`, `Lanmolas_WiggleInAir`, `Lanmolas_BurrowDown`, `Lanmolas_Exploding` (`$05A529`).
- **Behavior & transitions:** Waits in `Hiding` until `$0DF0,X` and `$0F00,X` clear, plays `SFX2.35`, then in `BurrowingUp` calls `Lanmola_SpawnShrapnel` (`SFX1.13`), picks random target X/Y from `Lanmolas_Targets`, caches entry location, and leaps (`$0F80,X = $18`). In `Exploding`, spawns sequential state-`$04` explosion dummies (`$00`) along cached segment history (`$7FFC00`–`$7FFE00`), and spawns `$EA` (Heart Container, `$0D90,Y = 3`) when `CheckIfScreenIsClear` succeeds.

### `$55` Zora / Fireball — `bank_05.asm` `Sprite_55_Zora` (`$05967B`)
- **States:** `$0E90,X != 0` runs `Fireball` (`$059683`). Otherwise `Zora_Main` (`$059725`) branches on `$0D80,X`: `0` `Zora_Submerged` (`$05975A`), `1` `Zora_Surface` (`$0597C5`), `2` `Zora_Attack` (`$0597F1`), `3` `Zora_Submerge` (`$059824`).
- **Behavior & transitions:** Zora probes offsets until landing on `TILETYPE 08` (water), surfaces (`$0DF0,X = $7F`, harmless `$0BA0,X` set), turns vulnerable, fires, and submerges. `Fireball` spawns `SpawnFireballTail`, checks damage to Link, dies on indoor tile collision (every 4 frames after `$0E00,X == 0`), and can be blocked (`SFX2.06`, `PlaceWeaponTinkAtSprite_forced`) by shield level `>= $02` (`$7EF35A`, Red/Mirror Shield) on the same layer.

### `$56` Walking Zora — `bank_05.asm` `Sprite_56_WalkingZora` (`$059D4A`)
- **States:** `JumpTableLocal` on `$0DA0,X` (not `$0D80,X`): `WalkingZora_Wait`, `WalkingZora_Surface`, `WalkingZora_Walking`, `WalkingZora_Stunned`.
- **Behavior & transitions:** Recoil (`$0EA0,X != 0`) forces state `3` (`Stunned`, `$0ED0,X = $C0`) with halved recoil velocity. Waits submerged, surfaces over `$7F` frames (deflect bit `$0E60,X` bit 6 set), leaps out (`SFX2.28`, `$0F80,X = $30`), then walks with gravity and updates target direction toward Link every 16 frames.

### `$57` Desert Statue — `bank_05.asm` `Sprite_57_DesertStatue` (`$05956D`)
- **States:** Manual `$0D80,X`: `0` idle, `1..$7F` `DesertStatue_Moving` (`$0595A2`), `$80` done (negative).
- **Behavior & transitions:** Acts solid (`AbortMovement`, `RepelDash_long`). When `$02F0 != 0` (Book of Mudora/prayer trigger), `DesertStatue_Activate` (`$059595`) plays `SFX1.07` and delays `$0DF0,X = $80`. While moving, locks Link (`$02E4 = 1`), knocks Link back on contact, turns via `.next_direction` on tile collision, and stops after `$82` alternating-frame ticks (`$0D80,X = $80`, clears `$02E4`).

### `$58` Crab — `bank_05.asm` `Sprite_58_Crab` (`$0594B5`)
- **States:** Single-state.
- **Behavior & transitions:** Draws 2 mirrored 16×16 halves via `SpriteDraw_Crab`. Moves via `MoveSpriteXY_bank05` (faster horizontally at `±28` than vertically at `±12`, animating 4× faster horizontally) and picks a new random cardinal direction and timer (`$20`–`$5F`) on tile collision or timer expiry.

### `$59` Lost Woods Bird — `bank_05.asm` `Sprite_59_LostWoodsBird` (`$05940E`)
- **States:** `JumpTableLocal` on `$0D80,X`: `LostWoodsBird_Descend`, `LostWoodsBird_Ascend`.
- **Behavior & transitions:** Hidden/skipped while `$0E00,X != 0`; flips H-flip by X velocity sign. Oscillates vertically via `MoveSpriteZ_bank05`: `Descend` decrements `$0F80,X` until `< $F1` (frame `0`); `Ascend` adds `2` until `>= $10` while flapping (`$0DC0,X` 0/1).

### `$5A` Lost Woods Squirrel — `bank_05.asm` `Sprite_5A_LostWoodsSquirrel` (`$059468`)
- **States:** Single-state.
- **Behavior & transitions:** Skipped while `$0E00,X != 0`; flips H-flip by X velocity sign. Continuously hops with `MoveSpriteXY_bank05` / `MoveSpriteZ_bank05` (`$0F80,X -= 2`), bouncing with `$0F80,X = $10` and setting landing-frame timer `$0DF0,X = $0C` whenever `$0F70,X < 0`.

### `$5B`–`$5C` Spark (Clockwise / Counterclockwise) — `bank_05.asm` `Sprite_5B_Spark_Clockwise` / `Sprite_5C_Spark_Counterclockwise` (`$05933F`)
- **States:** Manual `$0D80,X`: `0` `Spark_Init` (`$059359`), nonzero `Spark_Main` (`$05939C`).
- **Behavior & transitions:** Stacked aliases. `Spark_Init` probes `(+1,+1)` and `(-1,-1)` tile collisions to pick the initial wall-hugging direction from `SparkDirection` (offset `+4` for `$5B` vs `$5C`). `Spark_Main` flashes palette (`EOR #$06` every 2 frames), cycles HV flip every 4 frames, damages Link, and follows walls using `ProbeAndSparkCheckDirXSpeed`/Y.

### `$5D`–`$60` (`$5E`, `$5F`) Roller (Vertical Down/Up, Horizontal Right/Left) — `bank_05.asm` `Sprite_5D_Roller_VerticalDownFirst`–`Sprite_60_Roller_HorizontalLeftFirst` (`$058DDE`)
- **States:** Single-state.
- **Behavior & transitions:** Four stacked aliases differentiated by initial `$0DE0,X`. Draws 4 or 8 tiled segments via `SpriteDraw_Roller` (`$058EE3`), moves at `RollerSpeed.x`/`.y`, reverses direction (`$0DE0,X ^= 1`) every `$70` frames, and checks `CheckDamageToAndFromLink_bank05`.

### `$61` Beamos — `bank_05.asm` `Sprite_61_Beamos` (`$058F54`)
- **States:** Subtype `$0DB0,X`: `0` `Beamos_Turret` (`$058F63`, manual `$0D80,X`: `0` `Beamos_OnPatrol`, `3` `.firing`, else `Beamos_OnCoolDown`), `1` `BeamosLaser` (`$0591B5`), other `BeamosLaserHit` (`$0592DA`).
- **Behavior & transitions:** In `OnPatrol`, calls `FireProbe` and increments 64-step angle `$0DE0,X` every 4 frames. While firing, flashes palette, spawns a `$61` `BeamosLaser` (`$0DB0,Y = 1`, `SFX3.19`, speed `$20` toward Link, capped at `$0B6A < 4`) at `$0DF0,X == $0F`, then cools down for `$50` frames and restores palette.

### `$62` Master Sword — `bank_05.asm` `Sprite_62_MasterSword` (`$0588C5`)
- **States:** Subtype `$0E80,X`: `MasterSword_Main`, `MasterSword_LightFountain`, `MasterSword_LightBeam`, `MasterSword_Prop` (sub-states `Floating`, `Flashing`, `FlyAwayNow`), `MasterSword_LightWell`. `MasterSword_Main` `JumpTableLocal` on `$0D80,X`: `MasterSword_InPedestal`, `MasterSword_PendantsCircling`, `MasterSword_TurnUpLights`, `MasterSword_MaxBrightness`, `MasterSword_HandleReceipt`, `MasterSword_SelfTerminate`.
- **Behavior & transitions:** Self-terminates if `$7EF280,X` bit `$40` is set (except during epilogue `$10 == $1A`). When Link is idle, touching, facing up (`$2F == $02`), presses A, and holds all 3 pendants (`$7EF374 & $07 == $07`), plays `SONG 0A`, sets `$037B = 1`, spawns 3 pendant props + light well, locks Link (`$02E4 = 1`, `$0377 = $0A`/`$0B`), spawns fountain and beams, then sets `$7EF280,X |= $40`, grants `ITEMGET 01` via `GrantItemReceipt`, and sets `$7EF3C7 = $05`.

### `$63` Debirando Pit — `bank_05.asm` `Sprite_63_DebirandoPit` (`$058531`)
- **States:** `JumpTableLocal` on `$0D80,X`: `DebirandoPit_Closed`, `DebirandoPit_Opening`, `DebirandoPit_Open`, `DebirandoPit_Closing`.
- **Behavior & transitions:** Switches OAM to Region B when Link is within `±$20`. If its linked parent `$0EB0,X` enters state `$06` (dying), mirrors state `$06` and timer. While open (`$0DC0,X < 3`), drags overlapping Link toward its center via `$0B7C`–`$0B7F` and cancels dash.
- **Quirks:** Only sets `$0B7B = 1` when R (`$F6 & $10`) is **not** pressed (source comment: "Why does this mechanic even exist?").

### `$64` Debirando — `bank_05.asm` `Sprite_64_Debirando` (`$05874D`)
- **States:** `JumpTableLocal` on `$0D80,X`: `Debirando_Underground`, `Debirando_Emerge`, `Debirando_Shoot`, `Debirando_Submerge`.
- **Behavior & transitions:** Harmless (`$0BA0,X`) while underground. Emerges over `$1F` frames, stays up `$80` frames calling `ShootFireball` every 32 frames (when `$0ED0,X`, `$11`, `$0F00,X`, `$0FC1` are zero), submerges over `$1F` frames, then resets underground for `$DF` frames.

### `$65` Archery Game — `bank_05.asm` `Sprite_65_ArcheryGame` (`$0581FF`)
- **States:** Subtype `$0D90,X`: `ArcheryGameHost` (`$058217`), `OctorokTarget` (`$0583D9`), `HandTarget` (`$05844E`). `ArcheryGameHost` manually branches on `$0D80,X`: `0` `ArcheryGameHost_Idle`, `1` `ArcheryGameHost_VerifyPlay`, `2` `ArcheryGameHost_ProctorGame`, `3` replay prompt (`$1CE8`).
- **Behavior & transitions:** Mirrors `$0E30,X` to `$7EF377` (arrows) each frame. Host acts solid, drums (`SFX2.11`) while `$0DF0,X != 0`, prompts with `MESSAGE 0083` on A-press, checks 20 rupees (`$0014` in `$7EF360`), and shows `0084` (start) or `0085` (rejected).

### `$66`–`$69` (`$67`, `$68`) Wall Cannon (Left / Right / Top / Bottom) — `bank_05.asm` `Sprite_66_WallCannonVerticalLeft`–`Sprite_69_WallCannonHorizontalBottom` (`$058090`)
- **States:** Single-state.
- **Behavior & transitions:** Four stacked aliases using `$0DE0,X` for orientation/flip and `$0D90,X` toggled every `$80` frames for slide direction. Every 32 frames (staggered by `X * 4 + $1A`), sets `$0E10,X = $10` and fires a `$6B` `Cannonball` (`$0DB0,Y = 1`, `SFX3.07`, slot-limited to `Y <= $0D`) when `$0E10,X == 1` and on-screen.

### `$6A` Ball'N'Chain Trooper — `bank_05.asm` `Sprite_6A_BallNChain` (`$05B01B`)
- **States:** Manual `RTS` jump table (`.vectors` `$05B075`) on `$0D80,X`: `BallNChain_Approach`, `BallNChain_Steady`, `BallNChain_SpinFlail`, `BallNChain_SlowFlail`.
- **Behavior & transitions:** Draws body/flail via `SpriteDraw_BallNChain`, advances 9-bit spin angle (`$0D90,X`/`$0DA0,X`), calls `ParrySwordAttacks`, and updates Link-facing direction every 16 frames. Approaches at speed `$08` until within a `$68×$60` box, then cycles through steady, spin, and slow-flail states.

### `$6B` Cannonball / Cannon Trooper — `bank_05.asm` `Sprite_6B_Cannonball` (`$05ABE4`)
- **States:** `$0DB0,X != 0` runs `Cannonball` (`$05AB54`). Otherwise `CannonGuard` (`$05ABEC`) uses an `RTS` jump table (`.vectors` `$05AC1A`) on `$0D80,X`: `CannonGuard_Idle`, `CannonGuard_Charge`, `CannonGuard_Fire`, `CannonGuard_Recoil`, `CannonGuard_Recover`.
- **Behavior & transitions:** Guard faces Link (`CannonGuard_FaceLink` `$05AC34`, with `$0E00,X = $0C` intermediate turn), charges for `$60` frames, spawns a `$6B` projectile (`$0DB0,Y = 1`, `SFX3.07`, speed `±24`), recoils, and recovers back into position before waiting `$80` frames.

### `$6C` Mirror Portal — `bank_05.asm` `Sprite_6C_MirrorPortal` (`$05AF75`)
- **States:** Single-state (re-entry latch `$0D90,X`).
- **Behavior & transitions:** Exits early on Light World special screens (`$7EF3CA == 0` and `$8A >= $80`). Skips drawing during submodule `$23` or `$0FC6 >= 3`; cycles HV flip every 4 frames. When Link is idle, overlaps the portal with `$0D90,X != 0`, and `$037B`/`$031F`/`$02E4` are clear, triggers submodule `$23`, sets `$02DB = 1`, `LINKDO = $14` (`$5D`), and `$7B = $8A & $40`.

### `$6D` Rat / Cricket — `bank_05.asm` `Sprite_6D_Rat` (`$05A8B0`)
- **States:** Manual `$0D80,X`: `0` idle, nonzero `Rat_Moving` (`$05A917`).
- **Behavior & transitions:** Standard recoil/damage/tile collision. When idle, zeroes velocity and waits for `$0DF0,X`, then picks a random cardinal direction and timer (`$40`–`$BF`) and scurries at speed `±24`.

### `$6E` Rope — `bank_05.asm` `Sprite_6E_Rope` (`$05A973`)
- **States:** `$0E90,X != 0` runs `RopeFalling` (`$05A993`). Otherwise `Rope_Slither` (`$05A9CC`) branches on `$0D80,X`: `0` `Rope_ChooseNextMove`, nonzero `Rope_Moving`.
- **Behavior & transitions:** When falling from ceiling, forces OAM priority `$30` and accelerates downward (`$0F80,X -= 2`, cap `$C0`), clearing `$0E90,X` on landing. On the ground, picks random directions (`$40`–`$BF` frames) and checks whether Link is aligned horizontally (`±$10`) or vertically (`+$18 < $20`) to charge.

### `$6F` Keese — `bank_05.asm` `Sprite_6F_Keese` (`$05AA8B`)
- **States:** Manual `$0D80,X`: `0` perched, nonzero `Keese_Agitated` (`$05AB04`).
- **Behavior & transitions:** Forces OAM priority `$30`. While perched, polls Link every 4 frames (when `$0DF0,X == 0`); if within `±$28`, plays `SFX3.1E`, sets `$0DF0,X = $40`, and flies in circles using `TinySineTable` / `TinyCosineTable` (`$05AAE4` / `$05AAF4`, stepping index every 8 frames) before perching again (`$0DF0,X = $40`).
- **Quirks:** `TinyCosineTable` has `-9` instead of `-8` at `$05AB01` (noted in source comment).

### `$70` Helmasaur King Fireball — `bank_1D.asm` `Sprite_70_HelmasaurKingFireball` (`$1DEDD6`)
- **States:** Double-bounced via `bank_05.asm` `Sprite_70_HelmasaurKingFireball_bounce` (`$05807F`). Manual `$0D80,X`: `0` `HelmasaurFireball_UselessJump`, `1` `HelmasaurFireball_MoveDown`, `2` `HelmasaurFireball_SplitInto3`, `3` `HelmasaurFireball_SplitInto4`, `4` `HelmasaurFireball_Move`.
- **Behavior & transitions:** Writes OAM manually and self-deletes near screen edges; performs manual `16×16` Link hitbox checks every 4 frames (`AttemptDamageToLinkPlusRecoil_long`). Drops downward decelerating, splits into 3 `$70` fireballs (state `3`, staggered timers `32`/`80`/`128`), and each splits into 4 diagonal state-`4` fireballs (`±32`, `SFX3.36`).

### `$71` Leever — `bank_06.asm` `Sprite_71_Leever` (`$06CBAA`)
- **States:** Pre-decremented `RTS` jump table (`.vectors` `$06CBD8`, `rtn(...)`) on `$0D80,X`: `Leever_Underground`, `Leever_Emerge`, `Leever_Attack`, `Leever_Dig`.
- **Behavior & transitions:** Re-initializes (`$0DD0,X = $08`) whenever off-screen (`$0F00,X != 0`). Tracks Link underground at speed `$10` while harmless (`$0BA0,X`), emerges over `$7F` frames (still harmless), attacks for `$A0`–`$DF` frames, then digs back down.
- **Quirks:** Only 6502 jump table in the repo using pre-decremented `rtn(...)` entries; contains `UNREACHABLE_06CBFD`.

### `$72` Fairy Pond — `bank_06.asm` `Sprite_72_FairyPond` (`$06C321`)
- **States:** Subtypes: `$0D90,X != 0` `FairyPond_Dust` (`$06C398`, Region C small sparkles); `$0DA0,X != 0` visible Fairy Queen (draws `SpriteDraw_FairyQueen`, spawns `$72` dust every 16 frames); else `FairyPond_Main` (`$06C425`), routing by room `$A0`: `$15` -> `FairyPond_LakeHylia` (`$06C454`, 15 states: `FairyPond_WaitForLink`, `LakeHyliaFairy_WaitForLink`, `BegForDonation`, `AcceptDonation`, `WaitForDonation`, `SpawnFairy`, `Greetings`, `OfferUpgrade`, `UpgradeBombs`, `RevertTranslucency`, `DeleteFairy`, `RestoreAndReset`, `UpgradeArrows`, `GiveDonationStatus`, `GrantLuck`); all other rooms -> `FairyPond_Waterfall` (`$06C431`, 14 states: `UpgradeFairy_WaitForLink`, `OfferItemToss`, `HandleItemToss`, `SpawnFairy`, `AskWhoDidThis`, `HandleAnswer`, `HandleUpgrade`, `Retreat`, `FixPalettes`, `HandleItemReceipt`, `FinalGoodbye`, `YouLiar`, `SecondChance`, `DebaseLink`).
- **Behavior & transitions:** Handles item-toss upgrades (Waterfall of Wishing / Pyramid) and rupee-donation bomb/arrow capacity upgrades (Lake Hylia, room `$0115`).

### `$73` Uncle / Priest / Sanctuary Mantle — `bank_05.asm` `Sprite_73_UncleAndPriest` (`$05DB86`)
- **States:** Via `bank_06.asm` `Sprite_73_UncleAndPriest_bounce` (`$06BFE8`). Dispatches `$0E90,X` across 3 top-level subtypes (4 functional variants including both Uncle locations, matching the 4 section headers in `resources/sprites.txt:1058–1096`):
  - `0` `Uncle` (`$05DE2C`), split on `$0E80,X`: `Uncle_AtHouse` (`TriggerTelepathy` [`MESSAGE 001D`], `AwakenLink`, `DeclareCurfew`, `Embark`, `GrantNaggingFollower`) and `Uncle_InPassage` (`LyingInDefeat` [`MESSAGE 000C`, clears `$7EF3CC`], `GrantEquipment` [`ITEMGET 00`, `$7EF3C8 = 3`, `$7EF3C6 |= 1`, `$7EF3C5 = 1`], `Dead`).
  - `1` `Priest` (`$05DCE6`), split on `$0E80,X`: `Priest_Dying` (`LyingOnGround` [`MESSAGE 0019`, `$7EF3C6 |= 2`], `FinalWords` [`SFX2.33`], `Die`), `Priest_RunRescueCutscene` (`WelcomeToSanctuary`, `WaitForZelda`, `MoreTalking`, `OfferKisses`), `Priest_Chillin`.
  - `2` `SanctuaryMantle` (`$05DB9B`), with `SanctuaryMantle_RecentContact` / `SlidingOpen` (`AttemptCutscene`, `InitializeSlide`, `SlideToTheRight`) and `NoContact` (`ResetGrabAndSpeed`, `Nothing`).
- **Quirks:** `resources/sprites.txt:1060` mistakenly says subtype is in `$0D90,X` (actual code reads `$0E90,X`), and `resources/sprites.txt:1063, 1074, 1087` all cite `@ $05DB9B` (which is only `SanctuaryMantle`; `Priest` is `$05DCE6` and `Uncle` is `$05DE2C`).

### `$74` Running Man — `bank_05.asm` `Sprite_74_RunningMan` (`$05E8A2`)
- **States:** Via `bank_06.asm` `Sprite_74_RunningMan_bounce` (`$06C060`). `JumpTableLocal` on `$0D80,X`: `RunningMan_Idle`, `RunningMan_RunLeft`, `RunningMan_RunRight`, `RunningMan_Caught`.
- **Behavior & transitions:** Acts as a barrier (`BehaveAsBarrier`) and tracks body to head. If Link touches his tight hitbox (`$0F60,X = $07`), saves `$0D80,X` to `$0DB0,X` and switches to `Caught`. In `Idle`, triggers running away on wider overlap, cancelling dash and fleeing at `±24` (then `±54` via `RunningManSpeedX`/Y).

### `$75` Bottle Merchant — `bank_05.asm` `Sprite_75_BottleMerchant` (`$05EA71`)
- **States:** Via `bank_06.asm` `Sprite_75_BottleMerchant_bounce` (`$06C06A`). `JumpTableLocal` on `$0D80,X`: `BottleVendor_Idle`, `BottleVendor_OfferSale`, `BottleVendor_GrantBottle`, `BottleVendor_BuyingItem`, `BottleVendor_PayOut`.
- **Behavior & transitions:** Calls `SearchForFishToBuy` and `BehaveAsBarrier`, randomly blinking (`$0DC0,X = 1`). Sells a bottle once (`$7EF3C9` bit `$02`; `MESSAGE 00CF` offer, `00D0` confirm, `00D1` reject, `00D2` sold out) for 100 rupees (`$0064`), granting `ITEMGET 16`. When `$0E90,X != 0` on-screen, buys a golden bee (`MESSAGE 00D3`, `PurchaseGoldenBee`) or fish (`$0E90,X` bit 7 set, `MESSAGE 00D4`).

### `$76` Zelda — `bank_05.asm` `Sprite_76_Zelda` (`$05EC96`)
- **States:** Via `bank_06.asm` `Sprite_76_Zelda_bounce` (`$06C06F`). `JumpTableLocal` on `$0E80,X`: `Zelda_InCell` (`WaitingInCell`, `ApproachHero`, `DebaseAgahnim`, `VerifyAttentionSpan`, `BecomeFollower`), `Zelda_EnteringSanctuary` (`EnterSanctuary`, `TalkHeadOff`, `WellWishes`), `Zelda_AtSanctuary`.
- **Behavior & transitions:** In cell, walks to Link on overlap, plays `SONG 19`, shows `MESSAGE 001A`/`0023` (repeating `0023` if Link picks "No" in `$1CE8`)/`0022`, then sets `$7EF3C8 = 2`, calls `SaveDeathCount`, sets `FOLLOWER 01` (`$7EF3CC`), updates room flags, calls `BecomeFollower`, plays `SONG 10`, and deletes self.

### `$77` Antifairy — `bank_06.asm` `Sprite_77_Antifairy` (`$06A513`)
- **States:** Single-state; stacked alias with `Sprite_15_Antifairy` (`$06A513`).
- **Behavior & transitions:** Draws via `SpriteDraw_Antifairy`, bounces off walls via `Sprite_BounceFromTileCollision_long`, and on Link contact (with `$0DF0,X = $10` cooldown) drains `8` magic from `$7EF36E` (clamping to `0`, playing `SFX3.1D` if enough magic remained).
- **Quirks:** Followed by unused table `UNREACHABLE_06A547`.

### `$78` Sahasrahla's Wife — `bank_05.asm` `Sprite_78_MrsSahasrahla` (`$05F469`)
- **States:** Via `bank_06.asm` `Sprite_78_MrsSahasrahla_bounce` (`$06C079`). `JumpTableLocal` on `$0D80,X`: `MrsSahasrahla_Idle`, `MrsSahasrahla_BabbleOn`, `MrsSahasrahla_QuestionSanity`, `MrsSahasrahla_FindMyHubby`.
- **Behavior & transitions:** Acts as a barrier and toggles 2-frame animation every 16 frames. If sword `$7EF359 >= 2`, stays on `MESSAGE 002C`; otherwise cycles `0029` -> `002A` (loops `002A` if `$1CE8 != 0`) -> `002B` permanently.
