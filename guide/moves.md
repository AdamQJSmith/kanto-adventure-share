# Move information

Kanto Adventure shows one move-information model everywhere a player reviews,
learns or replaces a move. The model is produced by `lib/MoveInfo.lua` from the
live move definition and the audited summaries in `lib/MoveInfoData.lua`.
Classic menus and Modern UI do not maintain separate descriptions.

Each view shows the move's type, base power, accuracy, PP, Gen 1 damage
category and a short effect summary. A dash is shown when a move has no listed
power or accuracy. Fixed-damage, OHKO, Super Fang and Counter records also show
`POW -` instead of exposing the ROM's semantic marker value of 1. Current PP and
PP Up bonuses are included when a saved move slot is being viewed.

## Gen 1 damage categories

Damage category is type-based in Pokemon Yellow. Normal, Fighting, Flying,
Poison, Ground, Rock, Bug and Ghost attacks are **Physical**. Fire, Water,
Grass, Electric, Psychic, Ice and Dragon attacks are **Special**. A move with
no base power is shown as **Status** so the menu does not imply that it deals
damage.

This rule uses a move's resolved type. For example, CUT+ is Physical because
its registered type is Bug. A partner's resolved FROST BOLT is Special because
`PartnerTechniques.view` resolves it to Ice.

## Behavior audit

The descriptions below follow the executable Gen1Recomp v0.3.60 battle and
field handlers used by this mod. They intentionally document Gen 1 behavior,
including quirks that differ from later games.

| Behavior class | Moves or feature | Player-facing rule used by MoveInfo | Implementation audited |
|---|---|---|---|
| Fixed damage | SONICBOOM, DRAGON RAGE | Deal exactly 20 or 40 HP. The fixed-damage path skips the type chart. | `MoveEffects.FIXED_DAMAGE`, `SPECIAL_DAMAGE_EFFECT` |
| Level damage | SEISMIC TOSS, NIGHT SHADE | Deal damage equal to the user's level. The fixed-damage path skips the type chart, so the usual immunities do not apply. | `MoveEffects.FIXED_DAMAGE`, `SPECIAL_DAMAGE_EFFECT` |
| Variable fixed damage | PSYWAVE | Deals a random amount from 1 through `floor(level * 1.5) - 1`, with a minimum upper bound of 1. | local `fixedDamageFor` in `MoveEffects.lua`, through `SPECIAL_DAMAGE_EFFECT` |
| Current-HP damage | SUPER FANG | Removes half of current HP, rounded down with a minimum of 1. It can hit Ghost types in Gen 1. | `SUPER_FANG_EFFECT` |
| Counter | COUNTER | Moves after ordinary attacks. If the target's last move was a damaging Normal or Fighting move, it returns twice the last shared damage value. | local `PRIORITY` in `TurnOrder.lua`, `EffectRegistry` Counter branch |
| Multi-hit | FURY ATTACK, PIN MISSILE, BARRAGE, FURY SWIPES, COMET PUNCH, DOUBLESLAP and SPIKE CANNON | The 2-to-5-hit family uses the Gen 1 weighted distribution: 2 hits 3/8, 3 hits 3/8, 4 hits 1/8 and 5 hits 1/8. Fixed two-hit moves strike twice. | `TWO_TO_FIVE_ATTACKS_EFFECT`, `ATTACK_TWICE_EFFECT` |
| Twineedle | TWINEEDLE | Hits twice, then has a 52/256, about 20%, poison chance. | `TWINEEDLE_EFFECT` |
| Trapping | BIND, WRAP, FIRE SPIN, CLAMP | The first hit starts 1 to 4 continuation attacks, for 2 to 5 total. The target cannot act during continuations. Starting the attempt also clears Hyper Beam recharge before accuracy is checked. | `TRAPPING_EFFECT`, battle locked-action path |
| Recoil | TAKE DOWN, DOUBLE-EDGE | Recoil is one quarter of damage dealt, with a minimum of 1. It is skipped when the hit breaks a substitute. | `RECOIL_EFFECT` |
| Struggle recoil | STRUGGLE | Its battle slot marks Struggle separately, so recoil is one half of damage dealt rather than one quarter. | `RECOIL_EFFECT`, `moveInst.struggle` |
| Crash damage | JUMP KICK, HI JUMP KICK | An accuracy miss costs the user exactly 1 HP under this Gen 1 implementation. Type immunity does not trigger that accuracy-miss penalty. | `JUMP_KICK_EFFECT` |
| Charge turns | RAZOR WIND, SOLARBEAM, SKULL BASH | Charge on the first turn and attack on the second. No later-generation Skull Bash Defense boost is added. | `CHARGE_EFFECT` |
| Semi-invulnerable charge | FLY, DIG | The user becomes semi-invulnerable for the charge turn and attacks on the next turn. | `FLY_EFFECT` for FLY; `CHARGE_EFFECT` plus the DIG case in `BattleState.lua` for DIG |
| Priority | QUICK ATTACK | Priority +1, so it acts before ordinary moves. | local `PRIORITY` in `TurnOrder.lua` |
| Negative priority | COUNTER | Priority -1, so it acts after ordinary moves before its damage conditions are checked. | local `PRIORITY` in `TurnOrder.lua` |
| One-hit knockout | GUILLOTINE, HORN DRILL, FISSURE | Fails if the user is slower. Unlike other fixed-damage moves, its type must also affect the target. | `OHKO_EFFECT` |
| Self-destruction | SELFDESTRUCT, EXPLOSION | Halves the target's Defense for damage and makes the user faint even after a miss. | `EXPLODE_EFFECT` |
| Hyper Beam | HYPER BEAM | Under original Gen 1 rules, recharges after a successful hit unless the target faints or its substitute breaks. With the repaired rule enabled, every successful hit requires recharge. The menu follows the active ruleset. | `HYPER_BEAM_EFFECT`, active ruleset |
| Swift | SWIFT | Never misses and bypasses Accuracy/Evasion. Under original Gen 1 rules its text also names the bypassed 1-in-256 miss; repaired rules omit that disabled quirk. | `SWIFT_EFFECT`, active ruleset |
| Status odds | burn, freeze, paralysis, poison, flinch and confusion side effects | The menu reports the handler's actual byte chances, rounded for display: 26/256 as 10%, 52/256 as 20%, 77/256 as 30%, 103/256 as 40%, and stat drops at 85/256 as 33%. | `MoveEffects.secondary`, built by the local `statusSide`, `statDownSide` and `flinchSide`, and `CONFUSION_SIDE_EFFECT` |
| Fire thaw | EMBER, FLAMETHROWER, FIRE BLAST and other burn-side-effect Fire attacks | A landed Fire attack thaws a frozen target even when the burn roll fails. | `MoveEffects.secondary` (local `statusSide`) |
| Focus Energy | FOCUS ENERGY | Under original Gen 1 rules, the famous bit-shift bug lowers critical-hit odds to one quarter of normal. With the repaired rule enabled, it raises the odds to four times normal. The menu follows the active ruleset. | `Damage.critRoll`, active ruleset |
| Leech Seed | LEECH SEED | Seeds the target for 1/16 maximum HP drain each turn and returns that amount to the user. Grass types are immune. | `LEECH_SEED_EFFECT` |
| Disable | DISABLE | Disables one random move that still has PP for 1 to 8 turns. | `DISABLE_EFFECT` |
| Metronome | METRONOME | Calls a random move. | `METRONOME_EFFECT` |
| Splash | SPLASH | Does nothing. | `SPLASH_EFFECT` |
| Mist | MIST | Blocks opposing stat-lowering moves until the user switches, but not stat drops that are added effects of damaging moves. | `MIST_EFFECT` |
| Field Cut | CUT | Owning HM01 licenses cutting small trees. No badge or taught move is required. | `HMField`, overworld Cut handler |
| Field Fly | FLY | Owning HM02 licenses travel to visited towns from supported outdoor maps. No badge or taught move is required. | `HMField`, overworld Fly handler |
| Field Surf | SURF | Owning HM03 licenses mounting or dismounting Surf when terrain permits. No badge or taught move is required. | `HMField`, overworld Surf handler |
| Field Strength | STRENGTH | Owning HM04 licenses boulder pushing. No badge or taught move is required. | `HMField`, overworld Strength handler |
| Field Flash | FLASH | Owning HM05 licenses lighting dark caves. No badge or taught move is required. In battle it lowers Accuracy one stage. | `HMField`, overworld Flash handler |
| Field escape | DIG, TELEPORT | DIG escapes supported dungeon tilesets. TELEPORT returns to the last Pokemon Center from an outdoor map. | `PartyMenu`, overworld teleport handler |
| Field healing | SOFTBOILED | In battle it restores half of the user's maximum HP. Outside battle it transfers one fifth of the user's maximum HP to a teammate. | `HEAL_EFFECT`, `PartyMenu` |
| CUT+ lesson | DRAMALESS_CUT_PLUS | An individual trained Pokemon's CUT becomes Bug type, 55 power, 100 accuracy and 30 PP. It keeps ordinary Cut field eligibility. The lesson is remembered and HM01 relearns CUT+. | `HMLessons`, `HMLessonWorld` |
| Permanent fifth move | partner THUNDER WAVE | This bonus has its own PP record and appears above the four normal battle slots. It cannot be forgotten, reordered or replaced. Healing restores its PP. | `PartnerTechniques.extra`, `eligible`, `navigate`, `use` |
| Piercing Thunder Wave | earned partner upgrade | Every Thunder Wave the partner Pikachu uses outside link battles may bypass type immunity, including one in an ordinary move slot. Accuracy and existing-status rules still apply. The extra fifth slot itself is never offered in link, Safari, ghost, tutorial or demo battles. | `PartnerTechniques` status registry wrapper |
| Custom secondary typing | CUT+ | The distinct registered move record supplies Bug type to damage, AI and every display without swapping the global CUT definition. | `HMLessons.install` |
| Adaptive partner typing | THUNDERBOLT to FROST BOLT | For an eligible direct partner selection in an ordinary wild or trainer battle, combined Electric resistance resolves the move to Ice type, 70 power and the name FROST BOLT. Neutral or favorable combined matchups keep THUNDERBOLT. Called and Mimic-copied moves stay native. | `PartnerTechniques.resolve` and `PartnerTechniques.view` |

## Shared display behavior

- Move-learning prompts preview the incoming move before the decision.
- Replacement lists update the detail card as the highlighted old move changes.
  The card states that A replaces the highlighted slot and B keeps the old
  moves, so cancellation never mutates the move set.
- The party Summary move page supports Up and Down selection. It shows live PP
  and PP Up totals without modifying the Pokemon. Classic Summary page two
  draws the move list with details under one line showing total EXP and the
  EXP needed for the next level (`EXP<n> NEXT<n>`).
- The classic and Modern battle panels resolve move identity, type, power and
  effect through `PartnerTechniques.resolve`. Modern UI and `MoveInfo` reach it
  through `PartnerTechniques.view`. The classic battle overlay and the
  `BattleAPI.snapshot` wrapper call `resolve` directly.
- Long names and effect text wrap within the available panel. On classic
  screens, Select pages through every wrapped line instead of clipping it.
  Missing or semantic-marker power and missing accuracy appear as `-`, not as a
  misleading zero or one.
