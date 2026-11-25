# Third-party licenses and asset provenance review

Review date: 2026-10-07

## Distribution decision

**Not cleared for public distribution.** This private development repository combines code and art under different terms, includes several components with no explicit code license found and contains game-derived or externally sourced art whose redistribution permission has not been established. A personal ROM and attribution do not cure those gaps.

The root `mods/DRAMALESS_SHAPE/LICENSE` is an MIT notice for the Dramaless code line. It is not a blanket license for bundled components, fonts, generated images, Pokemon assets, upstream data or artwork.

Before discussing a public repository or downloadable build, resolve every `BLOCKED` row below, preserve all notices in the package and have a human perform a final rights review. This file is an inventory, not legal advice.

## Code and component inventory

| Component | Local evidence | Review status | Required release action |
| --- | --- | --- | --- |
| Kanto Adventure / DRAMALESS_SHAPE | Root MIT license names Stahltier and contributors and notes DramaticShape/Terrarium derivation. Historical upstream README is retained. | PARTIAL | Confirm contributor coverage and separate all non-code assets from the code grant. |
| better_battle_ui | Included MIT `components/better_battle_ui/LICENSE`, Eduardo Calafell. | RECORDED | Include license. |
| modern_dialog | Included MIT `components/modern_dialog/LICENSE`, Eduardo Calafell. | RECORDED | Include license. |
| gen3_box code | Included MIT `components/gen3_box/LICENSE`, MadeinTaly. | RECORDED | Include license. Art is separate below. |
| running_shoes | Included MIT `components/running_shoes/LICENSE`, MadeinTaly. | RECORDED | Include license. |
| SHINY_POKEMON | Included MIT `components/SHINY_POKEMON/LICENSE`, masterwebx. | RECORDED | Include license. |
| GameShark | Source URL and component metadata exist but no explicit code license was found locally. | BLOCKED | Obtain and preserve an explicit license or remove/reimplement before distribution. |
| exp_share | Source URL and component metadata exist but no explicit code license was found locally. | BLOCKED | Obtain and preserve an explicit license or remove/reimplement. |
| gen1_modern_ui | Source URL and component metadata exist but no explicit code license was found locally. | BLOCKED | Obtain and preserve an explicit license or remove/reimplement. |
| quality_of_life | Source URL and component metadata exist but no explicit code license was found locally. | BLOCKED | Obtain and preserve an explicit license or remove/reimplement. |
| useful_bag | Source URL and component metadata exist but no explicit code license was found locally. | BLOCKED | Obtain and preserve an explicit license or remove/reimplement. |
| gen1_font_replacer code | Font license is recorded, but a separate code license is not established locally. | BLOCKED | Establish code terms. |
| smooth_menu_repeat | Recorded as a local project utility with no separate license file. | BLOCKED | Add an explicit license/provenance statement if distributed separately or confirm root coverage. |
| Yellow Legacy specialist/CUT+ data references | Pinned source revision and attribution are recorded. No license grant is established by attribution alone. | BLOCKED | Verify the upstream repository license covers the copied/derived data and preserve its notice. |

Source URLs identify provenance, not automatic update or redistribution permission. Local integrations differ from upstream versions.

## Fonts

`PixelifySansGen1.ttf` derives from Pixelify Sans, copyright 2021 The Pixelify Sans Project Authors. The original and modified font software use SIL Open Font License 1.1. `components/gen1_font_replacer/assets/fonts/MODIFICATIONS.md` records the family rename, glyph edits, metrics and kerning changes. Preserve the OFL file, reserved-name requirements if any and the modification notice.

Status: **RECORDED for the font**, separate from the unresolved component code license.

## gen3_box artwork and wallpapers

- Procedural `GEN3 BOX` wallpaper art is covered by `components/gen3_box/LICENSE-ART.md` under CC BY-NC-SA 4.0. The drawing code remains MIT.
- Third-party wallpapers in `components/gen3_box/THIRD_PARTY_NOTICES.md` retain their own terms. Most listed works are CC0 1.0. Admurin's Snowy Mountains and Caves are CC BY 4.0 and require attribution.
- The third-party notice lists the source and artist for every wallpaper: ansimuz, MatiasVME, DustDFG, FabinhoSC, Scribe, leyren, Emcee Flesher, Tio Aimar, TheClicketyBoom, Jetrel, GrumpyDiamond, LLGD, PWL, JonathanPalmerGD, fridaruiz, tigitalart, rubberduck, Cethiel, bevouliin.com, Rawdanitsu, Bonsaiheldin, Screaming Brain Studios, Reactorcore and Admurin.

Status: **TERMS RECORDED**, but any public package must preserve per-work attribution, CC BY-NC-SA noncommercial/share-alike obligations and the full notices.

## Audit of every ASSET_SOURCES inventory

### Root `ASSET_SOURCES.md`

| Asset group | Recorded source/method | Rights review |
| --- | --- | --- |
| Forest Ball Pikachu meshes, courses and material pass | Project-authored analytic/code-native geometry in Forest modules. | Code falls under the root code license if contributor coverage is confirmed. No external image/model input is recorded for the Pikachu/course path. PARTIAL. |
| Partner Surf Rush sheets | Deterministically compose credited Nursery form bodies with project-authored schema-3 surfboard props. 26 normal/shiny sheets. | Derivative output inherits the unresolved Nursery sprite redistribution status. BLOCKED. |
| Partner Balloon Flight strips | Deterministically compose credited Nursery form bodies with project-authored balloon props. 26 normal/shiny strips. | Derivative output inherits the unresolved Nursery sprite redistribution status. BLOCKED. |
| Partner Cycling Coast relief | Runtime standing/curled meshes relief-extrude credited Nursery side frames for 13 forms in normal/shiny palettes. | Derivative runtime output inherits the unresolved Nursery sprite redistribution status. BLOCKED. |
| Partner Forest Ball relief | Ten runtime pose meshes per form/palette relief-extrude credited Nursery frames, then add project-authored ball scales and typed fields. | Derivative runtime output inherits the unresolved Nursery sprite redistribution status. BLOCKED. |
| Fishing Gyarados targets and shed frames | Project-authored analytic broad blue/red bodies, cream segmented bellies and fierce head/fin/whisker details; escape frames are pale dithered versions of the same silhouette. | Add explicit art terms and confirm contributor ownership before public distribution. PARTIAL. |
| Red pond Gyarados | Uses the credited Nursery Gyarados overworld alpha mask and a project-authored palette. | Derivative of Nursery art. BLOCKED. |
| Pikachu Gyarados hoods | Project-authored direction-specific full-cowl geometry over the existing project Pikachu follower body, with face/ear openings, top/back panels, crests, eyes, teeth and whiskers. | Confirm the underlying Pikachu body provenance and explicit art terms. BLOCKED. |
| Non-Pikachu Gyarados hoods | Body-free direction-specific full-cowl sheets; anchors derived from Nursery masks for 13 forms. | Body-free sheets are project-authored, but anchor derivation and composed runtime output still rely on unresolved Nursery sources. BLOCKED. |
| Generated anchors, masks and manifests | Deterministic metadata produced by project tools. | Metadata itself is project-generated. Its linked assets keep their original obligations. |

The root file contains a per-form, per-file ledger for all 52 Surf Rush/Balloon outputs and generation/check commands. It is incorporated by reference rather than copied here.

### Nursery `assets/nursery/ASSET_SOURCES.md`

- Directional overworld sheets, normal/shiny palettes and egg hatch graphic come from `rh-hideout/pokeemerald-expansion`, commit `cafe0221cefb2a991cc0ece429174ade877d037d`, under `graphics/pokemon`.
- Credit belongs to the original Pokemon artists and the overworld sprite contributors named in that project's pinned `CREDITS.md`.
- Species egg-cycle values use PokeAPI `pokemon_species.csv`, retrieved 2026-09-07.
- Nursery room meshes, counter, railings, supplies, clock, flowers and stump are recorded as code-native. Existing Route 5 geometry remains native game material.

Status: **BLOCKED**. The local source record does not establish a redistribution license for the Pokemon sprite sheets, hatch graphic or derived outputs. Preserve the exact revision and upstream contributor link, then establish permission/terms. Confirm the PokeAPI dataset license and attribution separately.

### Ice Slide cast additions

| Asset | Source evidence | Review status | Required release action |
| --- | --- | --- | --- |
| Piplup overworld sheet and normal/shiny palettes | Byte-identical files from pokeemerald-expansion revision `cafe0221cefb2a991cc0ece429174ade877d037d`; exact SHA-256 values are pinned in the generator and `assets/nursery/ASSET_SOURCES.md`. | BLOCKED | Establish redistribution permission and preserve the pinned upstream contributor credits. |
| Spheal overworld sheet and normal/shiny palettes | Byte-identical files from the same pinned pokeemerald-expansion revision; exact SHA-256 values are pinned in the generator and `assets/nursery/ASSET_SOURCES.md`. | BLOCKED | Establish redistribution permission and preserve the pinned upstream contributor credits. |
| Authored Ice Slide glide sheets | Indexed pose keys recolor through each source form's normal/shiny Nursery palette. Piplup uses its pinned cast palette. | BLOCKED | These derivative outputs inherit the unresolved Nursery and Ice Slide cast art status. |

Piplup and Spheal are not Gen 1 Nursery coverage. Their addition does not change
the distribution decision: the private project remains **not cleared for public
distribution**.

### Specialists `assets/specialists/ASSET_SOURCES.md`

Trainer sprites come from Team Aqua's Asset Repo at revision `d1b3b396175548f93128ca2e88f32e3188c8e453`. Credits recorded locally are:

- Leaf: Delta231 and Collaborative HGSS Resource
- Roark, Gardenia, Maylene and Dawn: PurrfectDoodle (Eva)
- Whitney, Falkner, Janine, Morty, Chuck and Bugsy: Black Fragrant and Pokemon FireGold
- Lucy, Roxanne, Flannery and Norman: hyo
- Lance: yoshord
- Cheryl and Barry: spilledpizza, TheWiggliestJiggliest, RichardPT, robloxmaster376, The Spriters Resource and Radiant Quartz / Prismatic Platinum contributors
- Colress: kwenio asset collection
- Koga and Blaine: Horo, commissioned by Paccy

Pokemon companions reuse the Nursery sheets. Optional stat targets reference Yellow Legacy revision `15169d137e2ef778e8765f7f3381acc4093dc169`.

Status: **BLOCKED**. The inventory records artists and revisions but no umbrella redistribution license. Resolve each source's terms, commissions and derivative permission. Attribution alone is insufficient.

### Tournament `assets/tournament/ASSET_SOURCES.md`

- `abra-guide.png` is a nearest-neighbour 2x placement of the existing Cooltrainer pose from `assets/npcs/teleport_trainer_color.png`. Input/output hashes and transformation are recorded.
- Existing bracket portraits are unchanged copies from a user-supplied `BATTLE_ART_VOXEL_FORK` Gen 3 collection. Player strip and game trainer identities are game-derived. Runtime arena/fixture textures are code-native.

Status: **BLOCKED** for portraits and the Abra derivative. `assets/tournament/portraits/README.md` explicitly says they are not covered by the code license and must not enter a public source distribution without suitable rights. Code-native arena geometry is PARTIAL pending contributor coverage.

## Other generated and project-authored art

| Group | Provenance | Review |
| --- | --- | --- |
| Surfboard and balloon neutral props | `tools/partner-props.py`, analytic masks and literal palettes, with no Pikachu activity pixels as input. | Add explicit art license/ownership statement. Composed results still inherit Nursery obligations. |
| Gyarados art | `tools/gyarados-art.py`, deterministic analytic targets/cowls plus documented Nursery masks. | Split wholly original outputs from derivative outputs and license each explicitly. |
| Partner activity art | `tools/partner_activity_art.py`, fixed seed 54142, Nursery bodies plus project props and generated metadata for Surf, Balloon, Cycling relief and Forest relief. | Derivative. BLOCKED until Nursery rights are established. |
| Forest Ball | Pikachu/course art uses runtime analytic geometry and project palettes. Non-Pikachu pose reliefs derive from Nursery frames and add project-authored Grass, Fire, Water, Normal or Electric fields. | Pikachu/course path is PARTIAL pending contributor/art terms; partner relief is BLOCKED on Nursery rights. |
| Tournament arena and fixtures | Runtime code-native geometry. | PARTIAL pending contributor and art-term confirmation. |
| Design-reference previews | Marked NOT NATIVE and excluded from acceptance. | Do not market as game screenshots. They retain the source assets' terms. |

Generated does not mean rights-free. A generator's license and every input asset's terms both matter.

## Pokemon, Nintendo and ROM-derived material

Pokemon names, characters, sprites and other game-derived art remain the property of their respective rights holders. This unofficial fan project includes no ROM and a player's lawful ROM ownership is not permission to redistribute extracted or derivative assets. Tournament fallbacks, native-inspired characters, Nursery forms and any cache-derived material require separate review.

Never distribute ROMs, decoded ROM caches, engine binaries, personal saves, options files or account data with the mod.

## Required public-release checklist

- [ ] Resolve or remove every component with no explicit code license.
- [ ] Establish Yellow Legacy data reuse terms for the pinned specialist and CUT+ references.
- [ ] Establish Nursery, specialist and tournament art redistribution rights.
- [ ] Confirm PokeAPI dataset terms.
- [ ] Add explicit terms for project-authored generated art and identify covered contributors.
- [ ] Preserve MIT, OFL, CC0, CC BY and CC BY-NC-SA notices and required attributions.
- [ ] Separate code-license claims from art/data claims in release materials.
- [ ] Run the source/package inventory and confirm no ROM/cache/save/options/private files are included.
- [ ] Obtain a final human legal/rights review.

Until every item is resolved, keep the repository and builds private for personal use.
