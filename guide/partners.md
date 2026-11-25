# Partner-family parity matrix

This is the player-facing surface matrix for the 2.7.0 release. It describes implemented and accepted behavior. All five families have complete supported partner-activity capability coverage. The accepted v0.3.60 run covers the partner minigame overhaul and Ice Slide scenarios and every required capture received individual review.

## Families and forms

| Family | Supported forms |
| --- | --- |
| Pikachu | Pikachu |
| Bulbasaur | Bulbasaur, Ivysaur, Venusaur |
| Charmander | Charmander, Charmeleon, Charizard |
| Squirtle | Squirtle, Wartortle, Blastoise |
| Eevee | Eevee, Jolteon, Vaporeon, Flareon |

`selectable` is the family chooser contract. The registry field `available` remains true only for Pikachu as a legacy fully-served marker. It is intentionally false for the other four families and must not be read as player availability. Feature code uses explicit capability keys and exact saved identity.

## Surface matrix

Legend: **Yes** means implemented in the current tree. **Analogue** means equal progression with a family-specific move rather than Pikachu's move. **No, by design** means intentionally Pikachu-only. An implemented row is not a native-acceptance claim.

| Surface | Pikachu | Bulbasaur | Charmander | Squirtle | Eevee | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Saved identity and release/trade protection | Yes | Yes | Yes | Yes | Yes | Uses the individual `dramalessPartnerKey`, not nickname or species alone. |
| Follower | Native plus styles | Yes | Yes | Yes | Yes | Selected forms use their normal/shiny Nursery art. |
| Mood | Yes | Yes | Yes | Yes | Yes | Complete support needs engine v0.3.1 or newer. |
| Activity stat tiers | Yes | Yes | Yes | Yes | Yes | Tiers are permanent floors derived from current form. A family only earns a stat through an activity it can enter. |
| Thunder Trials | Yes | Yes | Yes | Yes | Yes | Attack tiers. |
| Surf Rush | Yes | Yes | Yes | Yes | Yes | HP tiers and Surfboard unlock. |
| Balloon Flight | Yes | Yes | Yes | Yes | Yes | Defense tiers and Balloons unlock. |
| Cycling Coast | Yes | Yes | Yes | Yes | Yes | Every profile grants `activityRolling`. Non-Pikachu forms use exact normal/shiny standing and curled relief meshes. |
| Forest Ball | Yes | Yes | Yes | Yes | Yes | Every profile grants `activityForest`. Non-Pikachu forms use ten relief poses, per-form ball scale and family-themed fields in both rounds. |
| Net Hunt | Yes | Yes | Yes | Yes | Yes | Partner assist lesson. |
| Ice Slide | Yes | Yes | Yes | Yes | Yes | Rookie sharpens the assist. Champion unlocks the adaptive primary. |
| Seafoam boat/kart cups | Yes | Yes | Yes | Yes | Yes | Uses selected form as the player racer. |
| Classic Surf | Yes | No, by design | No, by design | No, by design | No, by design | Any otherwise eligible Pikachu may still play in another-family save. It does not become selected-family progress. |
| Bill flight | Yes | No, by design | No, by design | No, by design | No, by design | Requires any Pikachu in the party and is not a partner-stat activity. |
| Regular, Surfboard and Balloons looks | Yes | Yes | Yes | Yes | Yes | Locked looks fail closed. |
| Blue/red Gyarados hoods | Yes | Yes | Yes | Yes | Yes | Direction-specific full cowls cover every form; non-Pikachu sheets are body-free generated props. |
| Fixed fifth Thunder Wave | Yes | Analogue | Analogue | Analogue | Analogue | Other families use normal move slots for their assist. |
| Piercing Thunder Wave | Yes | Analogue | Analogue | Analogue | Analogue | Other families sharpen the assist to 100 accuracy. |
| Adaptive Thunderbolt/Frost Bolt | Yes | Analogue | Analogue | Analogue | Analogue | Other families receive their own adaptive primary/fallback pair. |
| Family assist | Thunder Wave | Sleep Powder | Flash Flame | Bubble Snare | Soft Gaze | Native status effects use the normal catch path. |
| Family adaptive primary | Thunderbolt | Verdant Lash | Flame Burst | Tidal Surge | Heart Charge | Other families switch to the fallback only when it is strictly better against combined typing. Pikachu's Frost Bolt replaces Thunderbolt whenever the combined Electric matchup is below neutral. |
| Adventure Prestige | Yes | Yes | Yes | Yes | Yes | Trusted partner must be in the retained party. Family resets to base form and keeps tiers. |
| Pokedex Prestige | Yes | Yes | Yes | Yes | Yes | Trusted partner must be in the party. Boxed, duplicate, opaque and pending identities fail closed. |
| Paid specialist stat training | Refused | Refused | Refused | Refused | Refused | Partner growth comes from activities. Leaf's free Double Kick remains available to Pikachu. |
| Ordinary evolution | Stone refused | Yes | Yes | Yes | Yes | Eevee branches normally. Pikachu keeps Yellow's stone refusal. |
| Native Yellow Pikachu follower/emotion surfaces | Yes | No, by design | No, by design | No, by design | No, by design | Family follower/mood surfaces are Kanto Adventure implementations. |

## Family themes, effects and labels

Every renderer reads one family presentation record. Evolution changes the exact form and size while the family theme stays stable. Eevee uses Normal, Jolteon Electric, Vaporeon Water and Flareon Fire.

| Theme | Families/forms | Surf board and contact mark | Balloon flap | Cycling labels | Forest field | Thunder Trials |
| --- | --- | --- | --- | --- | --- | --- |
| Grass | Bulbasaur, Ivysaur, Venusaur | Green deck, pale stripe and leaf mark | Joined vines and leaf puff | LEAF RUSH / LEAF SHIELD | Leaf-green shell around an upright rider | VINE CHAIN, THORN TRAIL, PETAL BURST and SUN STEP |
| Fire | Charmander, Charmeleon, Charizard and Flareon | Orange or red deck with ember mark | Joined strings and ember puff | FLAME RUSH / FLAME SHIELD | Broken fire helices leave a clear body window | EMBER CHAIN, FIRE TRAIL, FLARE BURST and HEAT STEP |
| Water | Squirtle, Wartortle, Blastoise and Vaporeon | Blue or cyan deck with water mark | Water puff from the body, including both Blastoise cannons | AQUA JET / BUBBLE SHIELD | Broken currents and contour drops leave a clear body window | WAVE CHAIN, WAKE TRAIL, TIDAL BURST and RIPPLE STEP |
| Normal | Eevee | Ivory/cocoa deck with star mark | Star puff | QUICK ATTACK / SWIFT SHIELD | Interrupted ivory rim with cocoa shadow edge | STAR CHAIN, SWIFT TRAIL, STAR BURST and CHARGE STEP |
| Electric | Pikachu and Jolteon | Yellow deck and spark mark where the selected-family renderer applies | Spark puff | QUICK ATTACK / ELECTRIC SHIELD for Jolteon | Electric field around an upright rider | CHAIN LIGHTNING, LIVE WIRE, THUNDERCLAP and STATIC STEP |

Pikachu keeps each legacy activity renderer where one exists. Its Ice Slide rider is a narrow Nursery-derived exception because the new scene has no legacy skating renderer.

## How each minigame looks

| Activity | Partner presentation and behavior |
| --- | --- |
| Surf Rush | The rider-only sheet sits on a runtime 3D board scaled by form. Feet meet the board at the real simulator base. A grounded V wake and one small family landing or carve mark disappear in the air. |
| Balloon Flight | A full-scale 96-frame joined rig uses a quiet bank and a near-limb tap bank. The balloon cluster bobs while the body stays calm. A real flap adds the authored body lag and a four-frame family puff. |
| Cycling Coast | Six directional relief frames handle standing motion. Each of the 13 non-Pikachu forms has an authored indexed tuck silhouette in both palettes. A short family-colored spin trail appears on tuck entry or boost. |
| Forest Ball | The actor stays upright across run, jump, celebrate, tired and fall poses. The family shell rotates independently. Per-form scaling keeps flowers, wings, shells, ears, fins, ruffs and tails readable. |
| Thunder Trials | Every Nursery actor draws at integer 3x with a form-sized shadow. The cream strike shape keeps attack range consistent. Family tip, trail, hit and upgrade copy carry the theme without changing combat mechanics. |
| Net Hunt | Reach stays exactly shared. The Bulbasaur line holds the net with a vine, Eevee forms use a mouth grip and the fire/water families use a paw. Upward tools draw behind the actor. |
| Ice Slide | Every rider uses an authored low belly glide for slide, tuck and boost. Broadside crash art recovers to the glide. The family accent in the boost-ignition spray and the boost copy change. Physics do not. Snow powder stays neutral for every rider. Piplup has its own belly glide and Spheal is the only rotating body. |
| Seafoam cups | The exact selected form and shiny palette replace racer slot one. Duplicate roster species are replaced so the partner remains distinct. |

## Technique analogues

| Family | Assist from Net Hunt | Sharpen at Ice Slide/Seafoam | Primary from Ice Slide/Seafoam | Fallback |
| --- | --- | --- | --- | --- |
| Pikachu | Fixed fifth Thunder Wave | Piercing Thunder Wave | Thunderbolt | Frost Bolt, Ice, whenever Electric is resisted or blocked |
| Bulbasaur | Sleep Powder | 100 accuracy | Verdant Lash | Venom Whip, Poison, only when strictly better |
| Charmander | Flash Flame | 100 accuracy | Flame Burst | Dragon Breath, Dragon |
| Squirtle | Bubble Snare | 100 accuracy | Tidal Surge | Frost Tide, Ice |
| Eevee | Soft Gaze | 100 accuracy | Heart Charge | Quick Kick, Spark Pulse, Tide Pulse or Ember Pulse by current form |

Pikachu's fifth move has separate PP and does not consume a normal slot. Other families learn ordinary-slot moves through teach, replace, cancel and relearn flows. HM slots are protected. Custom family moves are unavailable in link battles. Called moves keep native definitions.

## Failure, save and prestige rules

- An opaque or unsupported record starts no partner activity and receives no discovery, tier, costume or reward write. The Summer Beach House refuses the same opaque records before opening its activity menu.
- A supported activity records only when the exact starting partner and save are still authoritative at settlement.
- Missing or malformed selected-partner art refuses play. It never substitutes Pikachu pixels.
- Evolution changes the current form row but keeps identity and tiers. Existing HP deficit remains and fainted stays fainted.
- Boxing and Day Care retain identity. Features that require the partner present say so and refuse safely.
- Adventure Prestige resets a family to Pikachu, Bulbasaur, Charmander, Squirtle or Eevee at level 5 while retaining permanent tiers and looks.
- Pokedex Prestige keeps the current partner, story and adventure unchanged.
- No separate `partnerStats` record exists. The activity tier ledger is the authority.

## Native evidence boundary

The 2.7.0 partner minigame overhaul and Ice Slide code, capability flags, generated metadata and actor art are present. Static QA covers all forms, palettes, exact-participant settlement, missing/corrupt art refusal, unchanged legacy Pikachu paths and Ice Slide migration. The accepted exact v0.3.60 Windows run and individual capture review provide native acceptance. Mac render boards remain preview evidence only.
