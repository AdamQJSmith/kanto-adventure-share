# Move or back up Kanto Adventure progress

Kanto Adventure uses Gen1Recomp's normal save slots. There is no separate
Kanto Adventure account, cloud save or recovery code. Progress moves in one of
three ways:

| Way | What moves | Use it for |
| --- | --- | --- |
| [The in-game SAVE menu](#move-one-save-in-game) | One save as a `.lua` file | Playing the same adventure on another install |
| [The Gen1Recomp launcher](#move-one-save-with-the-launcher) | The same `.lua` file | Phones and moves made outside the game |
| [A whole-profile copy](#back-up-the-whole-profile) | Every slot, slot name, setting and backup | Backups, updates and moving everything |

## Important warning

**Do not choose `Cartridge save (.sav)` when you need Kanto Adventure
progress. A cartridge `.sav` contains only data representable by Pokemon
Yellow and drops all mod data, including partner identity, activity records,
rewards, costumes, outfits, nursery state, tournament state and prestige
history.**

The lossless single-save file is the one the Gen1Recomp v0.3.60 launcher calls
`Original save (.lua)`. The in-game EXPORT SAVE writes the same file with the
same engine code. It holds one complete slot. It does not hold `options.lua`,
other slots, slot names or prestige backup slots. Copy the whole profile when
you need those too.

In base Pokemon Yellow, Kanto Adventure's slots live in `saves\yellow`. A
custom cart keeps its own slots in `saves\cart_<id>`.

## Move one save in game

### Export

1. Open the Start menu and choose SAVE. A small SAVE menu offers SAVE GAME,
   EXPORT SAVE, IMPORT SAVE and BACK. SAVE GAME is the usual save.
2. Choose EXPORT SAVE. The game shows SAVING..., saves the current slot and
   writes that slot to one `.lua` file.
3. The pages that follow show SAVE EXPORTED!, the folder, the filename and
   COPY THE .lua FILE TO THE OTHER GAME.

The file is named like `gen1recomp-yellow-slot1.lua` and sits in the
`exports\yellow` folder inside the Gen1Recomp data folder. On the shipped fused
Windows build the folder shown is `%APPDATA%\pokemon-love2d\exports\yellow\`.
A portable install shows `GAME FOLDER\exports\yellow\`. Other systems show
`exports\yellow\`. Exporting the same slot again replaces that file.

### Import

1. Copy the `.lua` file to the computer you want to play on.
2. Start Gen1Recomp there with Kanto Adventure enabled in base Pokemon Yellow.
3. Choose IMPORT SAVE from the Start menu's SAVE menu or from the title screen,
   where it sits just above OPTION. From the Start menu the game first checks
   that you are in base Yellow, then saves your current game and checks its
   slot. The title screen saves nothing first.
4. When the screen reads DROP .lua TO LOAD. and B CANCELS., drag the `.lua`
   file onto the game window. Press B to stop waiting.
5. Gen1Recomp imports the file into a new slot and the game loads it at once.
   The pages read SAVE IMPORTED!, then the trainer and badges, then the play
   time and Pokemon caught, then LET'S GO!

Dropping the file is your go-ahead, so there is no YES/NO question. Only a
file ending in `.lua` starts the import. Each wait takes one file. Other
dropped files go to Gen1Recomp as usual.

The import never changes or deletes an existing slot. The new slot becomes the
selected one and your older slots stay in the launcher's save list. The other
install's `options.lua` doesn't come along, so this install keeps its own
settings, slot names and other slots.

Dropping works on Windows, macOS and Linux. On other systems, such as phones,
IMPORT SAVE shows the launcher steps below. EXPORT SAVE still works there. On
a Gen1Recomp build without the
engine's `.lua` save export, EXPORT SAVE and IMPORT SAVE explain the
whole-profile copy instead.

### When the game refuses

| Message | What happened | What to do |
| --- | --- | --- |
| IMPORT ONLY WORKS WITH BASE YELLOW. | A custom cart is running. EXPORT SAVE still works in a cart. | Import in base Pokemon Yellow. |
| SAVE FAILED. NOTHING EXPORTED. or SAVE FAILED. NOTHING IMPORTED. | The save before the export or import failed. | Check that the data folder can be written, then try again. |
| SAVE SLOT FAILED. NOTHING IMPORTED. | The Start-menu save finished. Its slot then failed the check. | Restart Gen1Recomp and try again. |
| SLOT CHECK FAILED. RESTART THE GAME. | The selected slot changed or no longer matched the slot list. After a failed import it can also mean the game couldn't return to your previous slot and went back to the title. | Restart Gen1Recomp and try again. |
| EXPORT FAILED. THE FILE COULDN'T BE WRITTEN. | Gen1Recomp couldn't write the `.lua` file. | Check free space and folder permissions. |
| EXPORT FAILED. EXPORT COULDN'T BE FINISHED. | Any other export error. | Try again. If it repeats, use the launcher's Export. |
| IMPORT FAILED. THAT SAVE IS FOR A DIFFERENT GAME. | The file belongs to Red, Blue or another game. | Export the save from Yellow. |
| IMPORT FAILED. THAT FILE ISN'T A VALID .lua SAVE. | The file is damaged or isn't a Gen1Recomp save. | Export it again and copy it whole. |
| IMPORT FAILED. NO NEW SAVE SLOT WAS AVAILABLE. or THE NEW SAVE SLOT COULDN'T BE MADE. | Gen1Recomp couldn't create, write or read back the new slot. If it made one, it removed it again. | Check that the data folder can be written, then try again. |
| IMPORT FAILED. THAT FILE COULDN'T BE IMPORTED. | Any other import error. If the new slot fails to load, the game selects and reloads your previous slot first. | Try again. If it repeats, use the launcher. |
| IMPORT FAILED. AN OLD SAVE FILE NEEDS A CHECK. BACK UP ALL SAVE FILES FIRST. | An old pre-slot save is still in the data folder. | Follow the steps below. |

### If an old save file needs a check

This page means the data folder still holds a root `save_yellow.lua`,
`save_yellow.lua.tmp` or `save_yellow.lua.bak` beside `options.lua`. There is
also no readable Yellow slot. The import stops so a new slot can't hide that
old save.

1. Close Gen1Recomp completely.
2. Before anything else, back up the whole profile: `options.lua`, the entire
   `saves` folder and every root `save_yellow.lua`, `save_yellow.lua.tmp` and
   `save_yellow.lua.bak`. Those three root files sit outside `saves`.
3. Keep that backup. This guide makes no promise that CONTINUE or F2 can load
   the old file.
4. To import anyway, move the root `save_yellow.lua` files into your backup
   folder. IMPORT SAVE then works. The backup still holds the old save.

## Move one save with the launcher

The Gen1Recomp v0.3.60 launcher writes and reads the same `.lua` file.

1. To export, select Pokemon Yellow, choose the slot, then choose `Export` >
   `Original save (.lua)`. Never choose `Cartridge save (.sav)` for this.
2. To import, select Pokemon Yellow on the other install and use `Import` in
   its SAVE card, then pick the `.lua` file. You can also drop the file on the
   launcher while the Yellow tab is open.

The launcher also makes a new slot and selects it. Slot names, other slots and
settings stay in each install's own `options.lua`.

## Back up the whole profile

Do this before updating Kanto Adventure or Gen1Recomp.

1. Save normally in game.
2. Close Gen1Recomp completely. Do not copy live files while the game is open.
3. Find the Gen1Recomp data folder:
   - In a portable Windows install, it is the folder beside
     `gen1recomp.exe` that contains `portable.txt`.
   - In the shipped fused Windows build, it is `%APPDATA%\pokemon-love2d`
     (paste that path into the File Explorer address bar). Developer `love .`
     runs instead use `%APPDATA%\LOVE\pokemon-love2d`.
4. Copy `options.lua` and the entire `saves` folder into a dated backup folder.
   Copy any root `save_yellow.lua`, `save_yellow.lua.tmp` and
   `save_yellow.lua.bak` with them.
5. Keep that backup until the updated game has loaded, saved and reloaded the
   slot successfully.

An ordinary mod or engine update does not require converting the save. Install
the update without replacing `options.lua` or `saves`, launch the game, choose
the same slot, save once and reload once.

## Move the complete profile to another compatible Windows install

1. Save and close both installations.
2. Back up the destination installation's profile files listed above.
3. Copy the source `options.lua`, complete `saves` folder and any root
   `save_yellow.lua` files into the destination Gen1Recomp data folder.
4. Install the same or a newer compatible Kanto Adventure release.
5. Launch Gen1Recomp, select Pokemon Yellow with Kanto Adventure enabled and
   confirm every expected slot is listed before choosing Continue.
6. Check the partner, storage, items, costumes, outfits, activity records and
   prestige rank. Save and reload once before deleting either backup.

Copying `options.lua` preserves the active-slot registry, slot labels,
playthrough identity mappings, settings and the profile-wide selected-style
request. That request is not ownership evidence. Costume migration reads
per-save evidence from settled mode records or final tiers in each copied slot.
Raw scores settle through the ordinary activity rules rather than acting as
direct evidence. An opaque newer or unresolved partner record is left untouched
for a compatible reader. Copy all of `saves` to preserve every active and backup
slot, including PRE-PRESTIGE and PRE-COLLECTION slots.

If the destination must keep its own profile, don't overwrite it with a
whole-profile copy. Move single saves with EXPORT SAVE and IMPORT SAVE or the
launcher instead.

## Restore or recover

- To restore a backup, close Gen1Recomp, move the current `options.lua`,
  `saves` and any root `save_yellow.lua` files aside, copy the dated backup
  back, then launch and inspect the slot.
- Gen1Recomp writes each slot through `.tmp` and keeps the previous write as
  `.bak`. If the main slot is missing or unreadable, it tries `.tmp` and then
  `.bak` automatically. Keep those files with the `saves` folder.
- If all copies of one slot are unreadable, leave them untouched and restore
  your dated backup. Other slots are independent.
- Do not save a newer-version slot with an older Kanto Adventure build. If a
  rollback behaves incorrectly, close the game and restore the backup made
  before the update.

## Known engine limits

These come from Gen1Recomp v0.3.60 itself, not from Kanto Adventure.

- Pressing F1 on the title screen crashes v0.3.60 with or without the mod.
- When Gen1Recomp moves a root `save_yellow.lua` into its first slot, a disk
  write that fails partway can leave the slot holding the older `.bak` copy.
  Back up first.
- F10 opens Gen1Recomp's Manager even during the import summary pages.
  Choosing another saved profile there behaves as it does without the mod.

## What not to copy or share

The progress backup is `options.lua`, `saves` and any root `save_yellow.lua`
files. A single save is one exported `.lua` file. Do not copy or share
ROM-derived game folders such as `yellow`, `red` or `blue`, or the `imports`,
`mods` and `kanto-mod-backups` folders. Those are program, cache or source-ROM
material rather than progress. From `exports`, take only the `.lua` file you
mean to move.

Save files and exported `.lua` files can contain trainer names and other
personal choices. Treat them as private even though they contain no account
credential or deliberate secret.
