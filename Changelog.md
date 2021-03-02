⚠ **WARNING:** Potential spoilers below.

## [Version 0.2.4](https://github.com/ChrisNZL/Tallowmere2/milestone/50) – 1 March, 2021

### LANGUAGES

- Added **Spanish / Español** – translated by Martín Martos.


### ONLINE CO-OP

**Online game-saving has been added:**

![](https://www.tallowmere2.com/Images/2021-03/online_load_game_english.jpg)

- Parties can now exit an online game and resume it later.

- Online games are saved on the selected server when a party enters Room 1.

- Games are saved to the server's disk when the party reaches a new room.

- Games are linked to players' Steam accounts.

- Games are retained for 90 days.

- Games are deleted from the server's disk when the party dies.


**To resume an online game from a previous session:**

- One player should load the game by going "Online Co-op", "Load game", select the server that was previously used, then select the game.

- Once loaded, the game will appear in the "Join game" category for the other player(s).



### MENUS

**Play:**

- Tabs are now separated into Single-player, Couch Co-op, and Online Co-op.


**Servers:**

- Servers are now listed in a category instead of a context menu.
- Servers are now sorted by ping.
- The best-ping server is now selected by default.



### GAME ENGINE

As part of an ongoing investigation into rare Unity engine errors:

- Unity's "Use incremental garbage collection" option has been disabled for now.

- Many checks around Unity's MonoBehaviour classes have been added.


Prior to 0.2.4, incremental garbage collection was enabled. It keeps performance smooth, but I suspect it was accidentally removing non-garbage pointers in memory, causing errors regarding lists, arrays, and null references. This patch will help see if incremental garbage collection was the underlying issue.

Frame rate performance should still be adequate, but if not, please send feedback.


### OTHER

**Couch Co-op:**

- Fixed error during game-over screen if a controller had disconnected.


**File System:**

- Improved handling of disk errors when writing LocalSettings.ini.


**Korean:**

- Fixed a pause menu issue.


**Menus:**

- Fixed certain buttons not updating when player changed input type between keyboard and controller.
- Fixed date and time formatting issues.


**Online Co-op:**

- Improved messages regarding timeout issues.
- Fixed player name text-wrapping issues on treasure chest items.
- Fixed errors with rewards and shields.


**Options:**

- Added option: Advanced > Delete Local Settings.


**Quick Restart:**

- Fixed player spawn point position being incorrect.


**Steam Leaderboards:**

- Fixed issue where only one entry would be submitted per session. Multiple entries are now submitted per session, rather than being stuck in a queue.
- Fixed a rare error after an entry finished submitting.


**Other:**

- Addressed rare errors with the weapon selector and item pop-ups.


---

## [Version 0.2.3](https://github.com/ChrisNZL/Tallowmere2/milestone/47) – 22 January, 2021

_This patch adds a couple language-related features, but is mainly focused on bug fixes._

_There are still many features to be added. The list is large. Thank you for all the bug reports and requests. Working through things one at a time. Lots to do still._

### KOREAN

- Added Korean – translated by THE BALANCE.

![](https://www.tallowmere2.com/Images/2021-01/t2_korean.jpg)

- Deployed an online co-op server in South Korea.

### IME SUPPORT

- **Windows:**
  - Added IME (Input Method Editor) support. You should now be able to type in Simplified Chinese, Korean, and Japanese.

![](https://www.tallowmere2.com/Images/2021-01/t2_ime.gif)

  - If Windows’ IME is enabled, a globe icon will appear beside the input field in-game.

  - This works for online chatting, editing text in the menus, and using the in-game feedback form.

- **macOS & Linux:**
  - Unfortunately, the current Unity engine has issues with IME support on macOS and Linux. I have submitted a bug report to Unity; let’s hope IME support is improved in a future Unity version.

### KEYS

- Entering a corridor or waypoint now causes players to drop any key they are holding. This should resolve issues of not knowing where keys are taken.

![](https://www.tallowmere2.com/Images/2021-01/t2_key_waypoint.gif)

- Keys are no longer affected by Magnetism for 0.6 seconds after being thrown. This allows keys to move away from the player.

### TILTED

- Corridors affected by the Tilted room modifier now have extra force to ensure keys and treasure are obtainable.

![](https://www.tallowmere2.com/Images/2021-01/t2_tilted.gif)

### ONLINE CO-OP

- Servers no longer process regular damage messages if a cutscene is playing.

- Fixed rooms failing to load if one client happened to disconnect mid-load. Clients now reveal the room ~4 seconds later regardless if other clients are ready.

- Fixed issue where player positions could be set incorrectly upon room load.

- Fixed issue where a client could not perform certain actions after reconnecting.

- Fixed error where kittens could receive fatal damage at the same time a cutscene could start.

- Fixed various errors regarding doors, holding and throwing keys, treasure chest interactions, pedestal interactions, and damage constructors.

- Improved handling of Demon Statue messages.

- Improved server debug logging.

### MENUS

- Fixed long right-panel titles overlapping text underneath. Text content is now wrapped and pushed appropriately.

- Navigating menu items with keyboard keys no longer scrolls right-panel content.

- Improved handling if maximum saved game limit is reached.

### LANGUAGES

- Finnish & German: Localised in-game title logos.

- Added fonts: Noto Sans KR and Noto Sans JP.

- Updated strings.

### OTHER FIXES

- Scythe & Temperament: Projectile spawn point has been corrected.

- Addressed issue with low-health warnings causing errors in rare cases.

- Fixed core attributes sometimes failing to recalculate, and improved the recalculation process.

- Fixed co-op revival triggers sometimes being activatable in single-player games.

- Fixed buff and debuff labels not updating when changing language.

- Fixed waypoint sounds emitting multiple times in the same frame in co-op.

- Fixed issue where command-line launch arguments would be written to `LocalSettings.ini`.

- Fixed error with creatures being slayed at the same time the game is paused.

- Fixed error with weapon modifier UIs sometimes failing to update.

- Fixed audio not fading out when exiting the game.

- Fixed various errors regarding projectile collisions, weapon visibility, shield positioning, creature states, elemental spinner traps, game states, ranged weapons, and alterant calculations.

- Improved null-reference checking against MonoBehaviours in many places.

### ENGINE

- Updated Unity to 2019.4.12f1.

---

## [Version 0.2.2a](https://github.com/ChrisNZL/Tallowmere2/milestone/48) – 1 January, 2021

_Happy new year! This patch addresses several issues to keep the dungeons running smoothly._

### ACHIEVEMENTS

- **Grenades**
   - Progress for unlocking Toxic Grenades and Lightning Grenades should be working now.


### MENUS

- **Finnish**
   - Fixed gold icon position issue on Merchant menus.

- **French**
   - Fixed capitalisation issues on menu titles.

### OTHER FIXES

- **Cutscenes**
   - Fixed error if a kitten died while player tried to interact with the kitten in the same frame.

- **Explosions**
   - Fixed bug where explosions were always treated as Fire damage.

- **Menus**
   - Fixed error when viewing the "Options > Input" tab after finishing a Couch Co-op game.

- **Online Co-op**
   - Fixed the Host tab sometimes being blank after joining a game, causing errors.

- **Physics**
   - Re-enabled Unity's "Physics 2D > Use Multithreading" option – recent bug reports show disabling this did not improve anything.

- **Single-player**
   - Fixed waypoints in Tilted rooms sometimes not working.

- **Translations**
   - Various improvements.

- **Other**
   - Fixed various errors with Boomerangs, Magic Mirror, creature deaths, info overlays, item comparisons, and projectile spawning.
