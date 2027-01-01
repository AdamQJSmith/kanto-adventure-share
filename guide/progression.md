# Progression, specialists, rematches and prestige

## How it fits together

[Kanto Adventure] Activities raise your partner's stats and teach it techniques. Clearing the League unlocks expert Bottle Caps. Bottle Caps raise individual DVs. Specialists offer optional base-stat lessons. Kanto Masters and rematches give you strong battles after the League. When you are ready, Adventure Prestige restarts the story and Pokedex Prestige restarts only your collection.

[Yellow] Badges, HMs, story flags and the original Champion gate still run the main adventure unless a feature below says otherwise.

## Move information and battle options

[Kanto Adventure] Every learn, replace, TM, Summary and battle move panel reads one move-information source. Type, power, accuracy, PP, Gen 1 category and effect text match in Classic and Modern menus.

- Fixed-damage moves, one-hit KOs, Super Fang and Counter show `POW -`.
- Leech Seed, Disable, Metronome, Splash and Mist describe what they actually do.
- Hyper Beam, Swift and Focus Energy follow the active original or repaired ruleset.
- Classic details page with Select. The Summary move page keeps your EXP and the EXP to the next level on screen.
- Highlighting a move never replaces anything. B or the cancel choice keeps your current moves.

The full reference is [MOVES.md](moves.md).

![The Learn screen with SolarBeam selected, showing 120 power, 100% accuracy and 10/10 PP. Classic and Modern menus draw it the same way.](screenshots/move-details-classic.png)

## Battle Rules

Open **Options > Battle > Battle Rules** or ask a Gym or League guide. Your choices stay with the save. Finish an active battle, League run or tournament before changing them.

| Difficulty | What changes |
| --- | --- |
| Easy | Original teams and tactics. This is the default for new and existing saves. |
| Medium | Same teams. Opponents consider type matchups and avoid wasting turns on status moves. |
| Hard | Eligible trainers get better move coverage. Bosses can bring one more Pokémon. |
| Expert | Bosses can bring up to two more Pokémon. Some route trainers get backup too. Opponents look for knockouts and chances to heal. |

Each team still has at most six Pokémon. Wild encounters and the Pokémon you can catch stay the same.

**Level Lock** starts off and works with every difficulty. The menu shows the next story opponent and the level of their strongest Pokémon. Battle experience, Rare Candies and Day Care training stop at that level. A blocked candy stays in the Bag. Already stronger Pokémon battle at the limit and keep their earned levels outside battle. An optional boss or a Gym you take out of order uses its own team's highest level. Winning the League lifts the cap. Prestige starts the progression again.

**Opponent HMs** starts off. You can allow advanced HM lessons separately for Gym battles, rematches, the League and Kanto Masters. Your own Pokémon keep their lessons.

## Bottle Caps and independent DVs

[Kanto Adventure] A Bottle Cap raises one chosen DV by 1, up to 15. Use it from the Bag outside battle on a party, PC or Day Care Pokemon and review the old and new value first. Cancelling or picking a maxed DV spends nothing. Stats are recalculated, though one DV point does not always add a visible stat point.

| Source | Caps |
| --- | --- |
| Each Gym Leader win, in the story, a rematch or Kanto Masters | 1 |
| Full League and Hall of Fame clear | 5 |
| Expert activity result, after your first League clear | 1 each time |
| Rocket quota, 25 submissions, after your first League clear | 1 |
| Repeat Code Disc in a later adventure | 1 per disc, once per adventure |
| Pokedex Prestige rank | 100 |

Caps that do not fit in the Bag wait as a pending claim and enter it when there is room. Each reward event pays once.

The Summary's INHERITED DVs page shows HP, Attack, Defense, Speed and Special. These are DVs, separate from base stats. Parents pass DVs on through breeding.

## Species specialists

[Kanto Adventure with [Legacy-inspired] stat targets] Twenty-one specialists cover 27 species. Talk to one to add the trainer to your SPECIALISTS journal. Bring an eligible Pokemon, the badge shown and the vitamins shown. The review starts on cancel. Paying records the lesson on that one Pokemon.

| Specialist | Species | Location | Badge and cost |
| --- | --- | --- | --- |
| Leaf | Pikachu, plus a free Double Kick lesson | Pewter City | Boulder Badge, 1 Carbos |
| Roark | Onix | Pewter City | Cascade Badge, 2 Iron |
| Whitney | Clefable | Pewter City | Cascade Badge, 1 Calcium |
| Cheryl | Wigglytuff | Cerulean City | Cascade Badge, 1 Calcium |
| Lucy | Arbok | Cerulean City | Cascade Badge, 1 Protein |
| Lance | Charmander, Charmeleon, Charizard | Vermilion City | Thunder Badge, 1 Calcium |
| Roxanne | Diglett, Dugtrio | Route 11 | Thunder Badge, 1 Protein |
| Falkner | Farfetch'd | Vermilion City | Thunder Badge, 1 Protein |
| Gardenia | Oddish, Gloom, Vileplume | Celadon City | Rainbow Badge, 1 HP Up |
| Flannery | Vulpix | Celadon City | Rainbow Badge, 1 Carbos |
| Dawn | Eevee | Route 7 | Rainbow Badge, 1 HP Up |
| Colress | Porygon | Celadon City | Rainbow Badge, 1 Calcium |
| Janine | Golbat | Route 10 | Rainbow Badge, 1 Carbos |
| Morty | Marowak | Lavender Town | Soul Badge, 1 Calcium |
| Chuck | Hitmonlee | Route 8 | Marsh Badge, 1 Protein |
| Maylene | Hitmonchan | Route 8 | Marsh Badge, 2 Calcium |
| Norman | Lickitung | Fuchsia City | Soul Badge, 1 HP Up |
| Bugsy | Venomoth | Route 15 | Soul Badge, 1 Carbos |
| Barry | Ponyta, Rapidash | Fuchsia City | Soul Badge, 1 Carbos |
| Koga | Muk | Cinnabar Island | Volcano Badge, 1 Calcium |
| Blaine | Magmar | Cinnabar Island | Volcano Badge, 1 Calcium |

A lesson never lowers a base stat that is already higher. It changes only that Pokemon, never the species, opponents or another Pokemon of the same kind. Your designated partner is refused because its growth comes from activity tiers. Any other Pikachu can take Leaf's paid lesson after the Boulder Badge. Any Pikachu, partner included, can learn her free Double Kick before Brock. With four moves known, choose one to forget or cancel. HM moves stay protected.

Lessons survive save and load and stay with a Pokemon you carry through Adventure Prestige. Offspring do not inherit them.

**[Legacy-inspired] Source:** the specialist targets come from the [Pokemon Yellow Legacy](https://github.com/cRz-Shadows/Pokemon_Yellow_Legacy) species stat table at revision `15169d137e2ef778e8765f7f3381acc4093dc169`, credited to TheSmithPlays, cRz Shadows and the Yellow Legacy team. Kanto Adventure does not import Yellow Legacy's global stat table, learnsets, encounters or trainer balance. Full credit is in [CREDITS.md](credits.md).

## CUT+ lesson

[Kanto Adventure with a [Legacy-inspired] move target] After the S.S. Anne captain gives you HM01, bring him a Pokemon that knows Cut, the Thunder Badge and one X Attack. He teaches in the Captain's Room while the ship is in port. After it sails, find him at the Pokemon Fan Club in Vermilion.

CUT+ is Bug type with 55 power, 100 accuracy and 30 PP. The lesson is per Pokemon and keeps current PP and PP Ups. It still works as field Cut and counts as an HM move. If you forget it, teaching HM01 again restores CUT+ for free. The confirmation starts on cancel and a failed save spends nothing.

![Classic move details for CUT+: Bug, Physical, 55 power, 100% accuracy and 30 PP](screenshots/cut-plus-details.png)

**[Legacy-inspired] Source:** the values follow the [Pokemon Yellow Legacy](https://github.com/cRz-Shadows/Pokemon_Yellow_Legacy) move table at revision `15169d137e2ef778e8765f7f3381acc4093dc169`. This one move is the only part taken from that table.

## Trainer rematches

[Kanto Adventure] **Ordinary trainers.** 201 trainers on 29 maps can battle again. Beat one normally, leave the map and come back, then talk and choose BATTLE. Their original line-of-sight challenge never returns.

- A win uses that trainer's rematch for this visit. Leave and return to reopen it.
- Declining keeps it open.
- A loss uses normal blackout and money rules and you can try again after a return trip.
- Teams, levels, AI, experience and prize money are the trainer's own. Badges, TMs and story rewards never repeat.
- Ordinary rematches do not pay Bottle Caps.
- Reloading in place does not count as leaving. Adventure Prestige clears rematch state with the original trainer flags.

**Gym Leaders and named characters.** These characters offer friendly rematches once you reach the story point shown. Their teams match your party's levels, using up to your five strongest Pokemon. Every Gym Leader win pays one Bottle Cap.

| Who | Where | Opens after |
| --- | --- | --- |
| Brock, Misty, Lt. Surge, Erika, Koga, Sabrina and Blaine | Their Gyms | Beating them in the story |
| Giovanni | Viridian Gym | Beating him in the story |
| Professor Oak | Oak's Lab | Becoming Champion. After three League clears, choose FRIENDLY REMATCH from his menu. |
| Officer Jenny | Vermilion City | Her Squirtle event. She also runs the [Rocket patrol](activities.md#officer-jennys-patrol). |
| Bill | Bill's house | Receiving the S.S. Ticket. After his PC rescue, choose FRIENDLY BATTLE from his Code Disc menu. |
| Mr. Fuji | Mr. Fuji's house, Lavender Town | Receiving the Poke Flute |
| Safari Zone Warden | Warden's house, Fuchsia City | Receiving HM04 |
| Copycat | Copycat's house 2F, Saffron City | Receiving TM31 |
| Teacher | Viridian school house | Meeting her |

**Professor Oak.** After becoming Champion, talking to Oak offers the level-matched friendly rematch above. After three full League clears in the current run, his **PROFESSOR OAK** menu keeps that fight under **FRIENDLY REMATCH** and adds **BATTLE OAK** with one of his three fixed level 66 to 70 teams. A BATTLE OAK loss keeps the same team. A win moves to his next team and unlocks Adventure Prestige for that run. The offer waits while you organize your party.

## Kanto Masters tournament

[Kanto Adventure] Become Champion, then visit the guard in the side corridor of the Saffron Fighting Dojo. He steps aside to reveal the stairs. Register at the left desk or talk to the clerk on the right to trade points for prizes.

![Kanto Masters signup listing both cups, rules, upgrades, prize counter, records and Leave](screenshots/masters-signup.png)

**Entering.** Choose three different party Pokemon and a cup. STANDARD leaves out Mew, Mewtwo and the legendary birds. OPEN allows them. Entry is free.

**The bracket.** You and fifteen opponents drawn from post-League guests make sixteen entrants. Red is a separate opponent even if your name is Red. TESS from the Abra Network can appear too. Your entry shows your name. It shows YOU instead if your name is Red or blank. Your portrait wears your current outfit. Gold marks your path and blue marks the next opponent. The entry desk shows how many points you can win in that round.

**Battles.** Every Pokemon battles at level 50. HP, PP and status reset each round. There are no Bag items, experience or blackouts. Your real party never changes. Four wins take the title.

| Result | Tournament Points |
| --- | --- |
| Round 1 win | 2 |
| Round 2 win | 2 |
| Round 3 win | 4 |
| Final win | 10 |
| First title ever | 10 more |

A loss ends the entry. Withdrawing is always an explicit choice. SAVE AND SUSPEND keeps the bracket for later. Closing the game during a pending battle replays that round. A failed save before a round means the battle does not start. If saving the result fails, choose Yes to try again. Choosing No leaves the round available to replay.

| Prize counter | Cost |
| --- | --- |
| Rare Candy | 5 TP |
| Max Revive | 6 TP |
| PP Up | 8 TP |
| TM26 Earthquake | 24 TP |
| TM24 Thunderbolt | 24 TP |
| TM13 Ice Beam | 24 TP |
| TM29 Psychic | 24 TP |

A full Bag or failed save keeps your points and gives no item. Cups are repeatable. Adventure Prestige does not carry active brackets or unspent points.

![The opening Kanto Masters board with all 16 entrants across four rounds and the YOU marker](screenshots/masters-bracket.png)

## Kanto Arcade


Open your **Trainer Card** and press **Left** or **Right**. Press **Select** to see the five activity targets. After you prestige, use **Up** and **Down** to compare past runs. Press **A** or **B** to close the card. These are game buttons, so your usual key bindings apply.

The first adventure is run 1. The live total can reach 100,000 points. Each completed Adventure Prestige archives the run and starts the next score at zero, whichever partner option you choose. Your best completed score appears beside the live score. Pokédex Prestige leaves this score alone. At the Adventure rank limit, run 11 stays live.

| Rules 01 | Points | Maximum |
| --- | ---: | ---: |
| Each of 8 Gym badges | 3,500 | 28,000 |
| Each distinct map trainer, up to 250 | 100 | 25,000 |
| Each activity star, up to 10 | 1,500 | 15,000 |
| First 3 League clears | 7,000 | 21,000 |
| Defeat Oak in BATTLE OAK | 11,000 | 11,000 |

Grades start at D. The thresholds are 30,000 for C, 55,000 for B, 75,000 for A, 90,000 for S and 100,000 for S+.

Each activity awards up to two stars per adventure. A better result can add the missing star. Repeating a result never stacks points.

| Activity | First star | Both stars |
| --- | ---: | ---: |
| Cycling Coast | 210 seconds or less | 166 seconds or less |
| Classic Surf or Surf Rush | 2,500 or 4,000 | 5,800 or 12,000 |
| Balloon Flight | 10 gates | 40 gates |
| Forest Ball | 2,800 | 4,800 in round 2 |
| Thunder Trials | 2,500 | 18,000 |

Both surf modes share two stars. Badges, trainer victories, League clears and Oak's challenge use current adventure progress. Activity stars start with new results in this build, since lifetime records can belong to an earlier adventure. Your old personal records and rewards stay intact.

For a community comparison, share a screenshot of a **FINAL** card showing the same rules number. The card includes your trainer name. Scores are local and unverified. The mod sends no scores or saves to a server.

## Adventure Prestige

[Kanto Adventure] Start a new Kanto adventure and take your chosen team with you.

**Where:** after three League clears in the current run, talk to Professor Oak in his lab and choose ADVENTURE PRESTIGE. Your Trainer Card shows both prestige ranks.

**Requirements:** a win over Oak in the current run, Adventure rank below 10, no eggs in the party and your designated partner in the party. In the review menu, open **Partner** to choose **Keep Partner** or **Pick New Partner**. Read **Pokemon** for the reset details and check the Box 12 count when it unlocks. The final menu starts on NO - CANCEL.

| Kept | Reset |
| --- | --- |
| Your party, plus Box 12 when entering Adventure rank 2 or higher. Each keeps its identity, nickname, original trainer, shininess and DVs | Other stored Pokemon and all Day Care jobs |
| Lifetime Pokedex knowledge | Money, badges, story and trainer flags |
| Each returning partner's own tiers, plus techniques, earned looks and uniforms | Routine items, ordinary balls, fossils, vitamins, HMs and story items |
| Activity discovery and records | Travel unlocks and active challenges |
| First-Champion access and Oak's team rotation | Current-run League clears and Oak eligibility |
| Adventure and Pokedex rank history | Rocket quota attempts and records |
| Bottle Caps, Rare Candies, PP Ups, Master Balls, TMs and evolution stones, including pending claims | Kanto Masters brackets and points |
| Shiny odds, the SHINY CHARM, decoded Code Discs and Bill's rescue | Loose Code Discs, which return to their spots |

**Keep Partner** is the default. Your partner returns at level 5 in the party. The rest return to Box 1 in party order. All returning Pokemon start in their first forms with new moves and PP, full health, no status and no stat training.

### Prestige Box

Before starting your **second Adventure Prestige**, put up to 20 Pokemon in **Box 12**. It reads **PRESTIGE 2 PREP** during Adventure rank 1. Hatch or move eggs out of that box and keep your current partner in the party. Review the count with Oak before confirming. Your first Prestige still clears all boxes.

When you enter rank 2, Box 12 becomes your **Prestige Box**. Its occupants return to that box in their first forms at level 5 on this and every later Adventure Prestige. They follow the same reset rules as your party. Boxes 1 through 11 still clear, so move any former partners you want to keep into the party or Box 12 before each reset. After rank 2 unlocks, Pokedex Prestige leaves Box 12 and its held items untouched.

### Building a team of partners

A **solid gold heart** marks your current partner. A **hollow teal heart** marks a former partner. Check the party, stats screen or PC, even when two Pokemon share a species and nickname.

Choose **Pick New Partner** to send your team to Box 1 and pick a new level 5 partner at Oak's lab. Withdraw your former partner to fight alongside the new one. Each keeps its own earned stat tiers as it evolves. Only the current partner follows you and earns new tiers. High scores, earned looks and equivalent technique milestones carry over, and each new partner earns its stat boosts through its own attempts.

Older saves keep the current partner's tiers. Pokemon retired before 2.9.4 lost their partner identity in those versions, so the game cannot reliably give them back a heart or stat boosts.

Before switching, the game saves and checks the old slot. It then writes and checks a separate PRESTIGE slot. Only after both checks pass does it rename the old slot `PRE-PRESTIGE N BACKUP` and select the new one. N is your previous rank. If any step fails, the old run stays selected. Use the engine's slot selector to go back to a backup.

![Adventure Prestige review listing Summary, Requirements, Pokemon, Progress, Items and Save Safety](screenshots/prestige-adventure-review.png)

## Pokedex Prestige

[Kanto Adventure] Restart only your collection and keep the adventure.

**Where:** talk to the game designer on the third floor of Celadon Mansion and choose POKEDEX PRESTIGE.

**Requirements:** register all 150 species in the current collection (Mew is optional) and have your designated partner in the party. Settle Day Care Pokemon, eggs, pending Pokemon deliveries and any active Rocket or tournament challenge first. Review its own six pages. The final menu starts on NO - CANCEL.

| Rank | What happens |
| --- | --- |
| 1 to 9 | 100 Bottle Caps. Boxed Pokemon are donated except for Box 12 at Adventure rank 2 or higher. A new current collection begins. |
| 10 | 100 Bottle Caps. Nothing is donated and the completed Pokedex stays at 150. |

Your party never changes. Each species in your party or unlocked Prestige Box counts toward the new collection right away, unless that Pokemon came from a generated or forced-species code encounter. Story, badges, money, items, travel, activity records and permanent upgrades all stay. Lifetime Pokedex knowledge is never erased. After the first reset, Select switches the Pokedex between current and lifetime views.

Pokedex Prestige also writes a checked backup and a separate continuation slot. The two prestige ranks are independent. Adventure Prestige keeps your Pokedex rank. At Pokedex rank 1 to 9 it restarts your current collection from the Pokemon you carry forward. Before your first Pokedex Prestige the collection carries over unchanged. At rank 10 it stays complete.

![Pokedex Prestige review showing the party kept, boxes and Pokedex reset and all adventure progress kept](screenshots/prestige-pokedex-review.png)
