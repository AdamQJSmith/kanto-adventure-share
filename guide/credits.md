# Credits, acknowledgements and component terms

Kanto Adventure is a fan-made mod for Pokemon Yellow. It contains no ROM. The code, artwork, fonts and data have separate terms. The [license inventory](LICENSES-REVIEW.md) lists the source records.

## Pokemon Yellow Legacy acknowledgement

Kanto Adventure uses a pinned catalog of selected species stat targets and a CUT+ move-table reference from [Pokemon Yellow Legacy](https://github.com/cRz-Shadows/Pokemon_Yellow_Legacy), revision `15169d137e2ef778e8765f7f3381acc4093dc169`. It also takes inspiration from Yellow Legacy's goal of improving Pokemon Yellow with hindsight while retaining the original game's identity.

Credit for Yellow Legacy's project direction and development goes to:

- Patrick Smith, [TheSmithPlays](https://www.youtube.com/@TheSmithPlays), developer and project creator
- [cRz Shadows](https://github.com/cRz-Shadows), developer and repository maintainer
- Weebra, video editor

The upstream project credits its playtesting team: Aerogod, Disq, Karlos, ZuperZACH, Regi, Isona, Obelisk, JanitorOPplznerf, Sable, Alakadoof, ReaderDragon, Rwne, Talos, Tiberius, SoulXCross and Mogul. It also lists artists, code sources, tutorial authors and advisers. Consult the [full pinned Yellow Legacy README and credits](https://github.com/cRz-Shadows/Pokemon_Yellow_Legacy/blob/15169d137e2ef778e8765f7f3381acc4093dc169/README.md) for the complete authoritative list.

Kanto Adventure does not apply Yellow Legacy's complete global balance patch, learnsets, encounters or trainer changes. The specific uses are cited beside [specialists and CUT+](progression.md).

**Kanto Adventure is a separate personal project. It was not made by and is not endorsed by the Yellow Legacy team.** Attribution does not replace a license or grant public redistribution rights.

## Dramaless and voxel lineage

The project began from the DRAMALESS_SHAPE personal adventure and voxel line. The historical upstream README is preserved as [UPSTREAM-README.md](UPSTREAM-README.md). It credits DramaticShape, Stahltier (artyrambles), BrenoBertucci, Terrarium, Battle Art and the other contributors named there. Its statements describe the upstream Dramaless project at the time it was copied, not current Kanto Adventure verification.

## Integrated components

| Component | Starting version | Source | Terms found locally |
| --- | --- | --- | --- |
| DRAMALESS_SHAPE | 2.5.56 local adventure | https://github.com/artyrambles/DRAMALESS_SHAPE | Root MIT for covered code; historical README preserved |
| better_battle_ui | 0.2.2 | https://github.com/eduardocalafell/gen1recomp-better-battle-ui | Included MIT LICENSE |
| GameShark | 0.8.0 local integration | https://github.com/goofwear/gameshark | No explicit code license found |
| exp_share | 0.1.10 local integration | https://github.com/ShaneMcGovernIE/exp_share | No explicit code license found |
| gen1_font_replacer | 1.1.8 | https://github.com/ShaneMcGovernIE/PixelGen1_Font | Font OFL and modification notices; code license not established |
| gen1_modern_ui | 0.9.7 local integration | https://github.com/ArmstrongThomas/gen1-modern-ui | No explicit code license found |
| gen3_box | 1.15.0 | Included component metadata | MIT code license plus separate art terms |
| modern_dialog | 0.4.2 | https://github.com/eduardocalafell/gen1recomp-modern-dialog | Included MIT LICENSE |
| quality_of_life | 1.3.0 | https://github.com/unxpected-uxp/pokemon-gen1-recomp-mod-qol | No explicit code license found |
| running_shoes | 1.7.1 | Included component metadata | Included MIT LICENSE, MadeinTaly |
| useful_bag | 2.6.3 local integration | https://github.com/ShaneMcGovernIE/useful-bag | No explicit code license found |
| SHINY_POKEMON | 1.0.1 | Included component metadata | Included MIT LICENSE, masterwebx |
| smooth_menu_repeat | 1.0.2 | Local project utility | Local provenance; no separate license file |

Source URLs establish attribution and starting points. They are not update instructions. Several components have local changes.

The gen3_box original artwork uses CC BY-NC-SA 4.0. Its third-party wallpaper notice records CC0 and CC BY works individually. Pixelify Sans Gen1 retains the SIL Open Font License and its modification notice. Preserve every component license and notice.

## Asset and data sources

- Nursery form sheets and hatch art: pokeemerald-expansion at commit `cafe0221cefb2a991cc0ece429174ade877d037d`, with upstream contributor credits linked in `assets/nursery/ASSET_SOURCES.md`.
- Ice Slide Piplup and Spheal cast sheets and palettes: byte-identical files from that same pinned pokeemerald-expansion revision, with per-file SHA-256 receipts in `assets/nursery/ASSET_SOURCES.md`.
- Egg-cycle data: PokeAPI `pokemon_species.csv`, retrieved 2026-09-07.
- Specialist trainer sprites: Team Aqua's Asset Repo at commit `d1b3b396175548f93128ca2e88f32e3188c8e453`, with per-character artists in `assets/specialists/ASSET_SOURCES.md`.
- Tournament portraits: documented in `assets/tournament/ASSET_SOURCES.md` and `assets/tournament/portraits/README.md`.
- Forest Ball, partner activity props, Gyarados art and deterministic generated outputs: documented in the repository root `ASSET_SOURCES.md` and the follower prop README.
- The Cerulean Cave secret's characters, outfit and effects are original pixel art made for this mod, documented in `assets/valen/ASSET_SOURCES.md`.
- Victory Trials art pack for the Thunder Trials survival run: generated by `tools/victory_trials_atlas.py` from project-authored geometry plus the Nursery overworld sheets, the Rocket grunt NPC sheet and the Onix and Machoke battle fronts. Inputs, outputs, hashes and rights status are in `assets/victory-trials/ASSET_SOURCES.md`. Its text uses the credited Pixelify Sans Gen1 font.

The [license inventory](LICENSES-REVIEW.md) records which terms are documented for the Nursery, specialist and tournament artwork. Art based on these sources uses the same credits.

## Rights and distribution boundary

Pokemon and Nintendo names, characters and game-derived assets belong to their respective rights holders. A personal ROM is not a blanket license to redistribute extracted or derivative material. No ROM, engine, decoded cache, personal save, options file or account data belongs in a package.

See the [download page](https://github.com/AdamQJSmith/kanto-adventure-share/releases) for packaged versions.
