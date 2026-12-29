# Freelancer Global Balancing Mod · Getting started on Windows

You need a working copy of **Freelancer HD Edition**. Launch it once without this mod, then close the game. If you already play v1.0.0, there is no need to reinstall. Game files are unchanged in v1.0.1, only the FLMM packages were repaired.

## 1. Which download do I need?

- **Story** – Play the campaign with Trent and Juni. Recommended for first-time players. The campaign sets your starting location.
- **OpenSP** – Play freely without the campaign. You start on Manhattan in Liberty by default. The manual package lets you choose another starting planet.
- **Manual.zip** – Install by copying two folders. No mod manager required.
- **FLMM.zip.flmod** – Install with Freelancer Mod Manager. OpenSP starts on Manhattan with this package.

Open the [GitHub downloads](https://github.com/flathack/Freelancer-Global-Balancing-Mod/releases/tag/v1.0.1). Download just one game package. For example, choose the file ending in Story-Manual.zip to install the campaign by hand. Skip both “Source code” archives.

## 2. Find your game and make a backup

1. Right-click the shortcut you use to launch HD Edition and select “Open file location”. If you land in EXE, go up one level.
2. Check that DATA and EXE are side by side and that EXE contains Freelancer.exe. If you have several installations, check that this is the HD copy.
3. Go up one more level. Select the entire game folder, press Ctrl+C and use Ctrl+V to paste it somewhere else. Name the copy “Freelancer HD backup” and leave it untouched.
4. In File Explorer, open Documents, then My Games. Back up the Freelancer and FreelancerHDE folders if present. Single-player saves are usually under Accts\SinglePlayer. If OneDrive manages your Documents folder, check there as well.

## 3A. Install by copying files

1. Right-click the downloaded Manual.zip, select “Extract All”, then “Extract”.
2. Open the extracted folder. Hold Ctrl and click both DATA and EXE. Press Ctrl+C.
3. Open the original HD game folder from section 2. You should see DATA and EXE there too. Press Ctrl+V. Allow Windows to merge the folders and replace files with matching names.
4. Check the result. A correct path looks like Freelancer HD\DATA\SHIPS\shiparch.ini. If you see DATA\DATA or EXE\EXE, you pasted one level too deep.
5. Launch HD Edition as usual and select “New Game”. To change your OpenSP starting planet, read section 4 first.

## 3B. Install with Freelancer Mod Manager

1. If needed, download and install [Freelancer Mod Manager 1.31 from ModDB](https://www.moddb.com/games/freelancer/downloads/freelancer-mod-manager-131). Menu labels may vary by version.
2. Open FLMM and check its Freelancer path against the HD folder from section 2. If it only detects classic Freelancer and you cannot change the path, use section 3A with a clean HD installation.
3. Deactivate any mods that change the same files. Double-click the downloaded .zip.flmod file. If prompted to choose an app, select Freelancer Mod Manager.
4. If that fails, close FLMM and make a copy of the download. Show file name extensions in Explorer. Remove only the final .flmod from the copy, leaving .zip. Extract it and copy the enclosed mod folder into the manager’s mods folder. Inside the mod folder, script.xml, DATA and EXE should be side by side. Reopen FLMM.
5. Select “FL Global Balancing Mod”. The entry with “Story” starts the campaign. The other entry is OpenSP. Click “Activate”. If you see a conflict warning, cancel and check which mods are active.
6. Launch HD Edition and select “New Game”. Use only one installation method per game folder.

## 4. Choose a starting planet · OpenSP Manual only

Skip this section to start on Manhattan. Choosing a planet sets your location without automatically joining the local faction.

1. Close the game. Open EXE\starts in the game folder. Show file name extensions in Explorer.
2. Copy one file from the list below into an empty temporary folder on your desktop. Rename the copy to newplayer.fl. Check that it does not end in .fl.fl.
3. Copy newplayer.fl into the game’s EXE folder and confirm replacement. Start a new game. Existing characters stay where they were.

- newplayer_liberty.fl – Manhattan, New York. Familiar territory for campaign players.
- newplayer_bretonia.fl – New London. The battleship Suffolk sells the Crusader.
- newplayer_kusari.fl – New Tokyo. Look for the Dragon aboard the Myoko in Shikoku.
- newplayer_rheinland.fl – New Berlin. The Westfalen in Hamburg sells the Valkyrie.

## 5. Your first flights

All four OpenSP profiles give you a Starflier and 2,500 credits. Pick a region you like or start near a ship you want. Every House has light fighters, heavy fighters and freighters.

1. Take a low-difficulty combat job at the bar. Stay in the capital system at first. The mission tables put typical payouts there at about 2,200 to 3,919 credits before expenses.
2. Sell spare loot and check your hold for illegal cargo before launching. Save some money for repairs, nanobots and shield batteries.
3. All four starting planets sell a Startracker at level 1, a local light fighter at level 4 and a freighter at level 6. The light fighter hull costs 32,000 credits. Check the total with equipment before buying.
4. Check your reputation before opening fire. Hostile police or navy forces near capitals can bring cruisers or battleships with fighter escorts. Break off early and head for a friendly base.

## 6. Finding Primus and Gammu · Spoilers

Equip your ship and save before travelling to Omicron Gamma. Look in the northeast for the jump hole to the Unknown System (Ew06). From your arrival point, Primus lies northwest and Gammu northeast. Watch for hostile contacts.

- **Primus** has a bar and an equipment room with Zoner weapons, molecular shields and mine droppers.
- **Gammu** has dealers on the landing pad. Only Gammu sells the Nomad Fighter, Gunboat and Battleship at levels 22, 25 and 36 respectively. Both planets offer supplies. Neither offers bar missions.

## 7. Uninstall or switch modes

- **FLMM** – Close the game, select the active mod and click “Deactivate”. Check that it is inactive before switching.
- **Manual** – Close the game. Rename the modified game folder to “Freelancer HD with mod”. Copy the clean backup back to the original location and restore the original folder name. This keeps extra mod files out of the clean installation.
- **Afterwards** – Install just the desired mode and start a new game. Keep old saves for their original setup. Back up your current saves before restoring an older copy.

## 8. Frequently asked questions

**How can I tell it worked?** OpenSP starts on your chosen planet without a campaign mission. Story begins with Mission 1. On Manhattan, look for the Startracker, Patriot and Rhino at the ship dealer.

**I chose Story but went straight to Manhattan.** Restore the clean HD installation. Check whether HD Edition has a separate free-play option enabled. Install Story alone and start a new game.

**FLMM cannot find the mod.** Check that script.xml is exactly one folder below mods. A second nested mod folder prevents detection. See section 3B. The FLMM packages from v1.0.0 do not work with FLMM 1.31. In that case, delete the FL-Global-Balancing-Mod-v1 folder under mods and install the v1.0.1 package.

**The game fails to start or crashes while loading.** Check the folder layout and installation path. Try a new game without other mods. If the problem persists, restore the backup and test HD Edition alone.

**Why can’t I buy a ship?** Check your level, the full price including equipment and access to the base. Hostile reputation can prevent docking.

**My capital ship gets stuck while docking.** Make a separate save before buying a large ship. Reload it if needed and use a smaller ship for tight stations or story missions.

The files have been checked statically. Activation and deactivation have been tested with FLMM 1.31. Full in-game testing is still pending.
