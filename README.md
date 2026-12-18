# saithulsolocraft
A collection of addons for the SoloCraft server (Classic 1.14), by Saithul.

**Install:** download an addon's zip and extract it into `_classic_era_\Interface\AddOns`.

**VarimathrasSizeScale installs differently:**
1. Extract it into your game folder (the one with `Play SoloCraft.bat`), **not** into `AddOns`.
2. Close WoW, open the new `VarimathrasSizeScale` folder and double-click `Install.bat`. If Windows asks whether to run it, click **Run** (or **More info** > **Run anyway**). If it offers to close HermesProxy, press **Y**.
3. Start "Play SoloCraft" as usual. "VarimathrasSizeScale" now shows in the AddOns list; hover over it to see whether it's installed.

| Addon | What it does |
|---|---|
| AutoBuffGlow | Makes action bar buttons glow when a class buff is missing, with an optional alert sound. |
| AutoGraySell | Adds a "Sell Grays" button to the vendor window that sells all gray items. |
| FlightPathFilter | Fades the flight paths you haven't discovered on the flight map. A green "!" marks undiscovered flight masters on the minimap, on zone maps, and over the head of the one you target; talk to one to discover it. |
| IgnoreAccountWide | Shares your ignore list across every character on your account. |
| JunkMaster | Lets you mark items in your bags as junk and sell them all with one click at a vendor. |
| NPCGossipFix | Replaces a known broken NPC gossip line with dialogue that fits the NPC, and fills a blank quest greeting with "Greetings, *your name*." |
| QuestLevels | Shows each quest's level in the quest log. |
| RingMenuFix | Makes the [RingMenu](https://www.curseforge.com/wow/addons/ringmenu) addon remember the key binding you give it (you need RingMenu too). If you set a key before installing this, set it once more. |
| ShiftActionBar2 | Hold Shift to show action bar page 2 on your main bar; Shift + a main-bar key uses that page-2 button. |
| VarimathrasSizeScale | Fixes 31 NPCs that SoloCraft draws at the wrong size, such as Varimathras, Maexxna and Drek'Thar. Visual only: reach and abilities don't change. |
| VendorValue | Shows an item's vendor sell price in its tooltip. |
| XPxDisplay | Shows your SoloCraft XP rate on the XP bar; click the bar to toggle `.blizzlike`. |

**NPCs saying the wrong thing?** (like the fisherman greeting on a guard) HermesProxy gives some NPC texts new ID numbers each time it starts, but WoW reuses the text it saved under each number last time, so NPCs can show each other's lines. NPCGossipFix covers the most common one. To fix them all, clear WoW's saved NPC texts before you play:
- **Every launch, automatically:** right-click `SoloCraft\SoloCraft.bat` in your game folder and choose **Edit in Notepad** (or **Open with** > **Notepad**). Paste these lines just above the line `cd %mainfolder%`, then save.
  ```bat
  rem Clear WoW's saved NPC texts before each launch (skipped while WoW is running), so NPCs don't show each other's lines.
  tasklist /FI "IMAGENAME eq WowClassic.exe" 2>NUL | find /I "WowClassic.exe">NUL
  if not "%ERRORLEVEL%"=="0" (
  del /Q "%gamefolder%\_classic_era_\Cache\ADB\enUS\DBCache.bin" 2>NUL
  del /Q "%gamefolder%\_classic_era_\Cache\WDB\enUS\npccache.wdb" 2>NUL
  )
  ```
- **By hand:** close WoW, then delete these two files in your game folder before you play. WoW rebuilds them.
  - `_classic_era_\Cache\ADB\enUS\DBCache.bin`
  - `_classic_era_\Cache\WDB\enUS\npccache.wdb`
