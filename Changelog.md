⚠ **WARNING:** Potential spoilers below.

## [Version 0.1.3](https://github.com/ChrisNZL/Tallowmere2/milestone/26) – 20 April, 2020

### ONLINE CO-OP

Online Co-op is now available. Use the **Join** and **Host** tabs in the Play category.

**Game Flow:**
- Each game supports up to 4 players.
- When starting a new game, the initial player chooses a server, specifies the game name, and optionally can add a password.
- Once the game is created, the initial player acts as the captain, and other players can join.
- Once the party transitions from Tallowmere's Keep to Room 1, the game becomes "closed", preventing new players from joining.
- If the party dies and returns to Tallowmere's Keep, the game re-opens (if there are enough player slots).

**Chatting:**
- The default key for chatting is <kbd>Y</kbd>.
- Custom emotes can be used by starting a message with `/me` or `/e`.

**Party:**
- Chests are reserved per player.
- Gold, hearts, and souls are instanced separately for each player.
- Corridors and waypoints require all players to be together to activate.
- Cutscenes have a "vote to skip" feature – mash your keys or buttons to vote.

**Merchants:**
- Items offered are available to the entire party.
- Selling an item to the Merchant puts the item in the Merchant's Buy tab, allowing any player to buy the item.

**Enemies:**
- AI is controlled by the captain client.

**Disconnections:**
- If the captain disconnects, someone else becomes the captain.
- If you disconnect, you can rejoin the same game as long as someone else is still in the game.
- Idling for 12 minutes will result in being disconnected.
- If all players leave the game, the game instance is destroyed.

### SERVERS

Servers are currently hosted and maintained by the developer.

Each server can host up to 50 games (200 players), though these limits need to be tested further.

- **Discord chat:** [tallowmere2.com/discord](https://tallowmere2.com/discord)
- **Server status:** [tallowmere2.com/servers](https://tallowmere2.com/servers)

### OTHER CHANGES

- **Couch Co-op:** Added chat messages when a player becomes fallen or revived.
- **Dungeons:** A dungeon is now considered "started" once Room 1 has been entered, rather than once the home room cutscene has played.
- **Kitten Chambers:** The type of key required is now specified when trying to open a door.
- **NPCs:** Added new dialogue sentences.
- **Title Screen:** Added ability to display dynamic news.

### FIXES & IMPROVEMENTS

- **Steam:**
  - If the game starts outside of Steam, the game now exits and restarts via Steam.
  - Fixed Steam leaderboards not refreshing post-run.
- Fixed couch co-op cutscene camera and particle issues.
- Improved creature-revival triggers.
- Addressed error when picking up collectables.
- Addressed errors during game over screen.
- Addressed further weapon-related errors.

---

## [Version 0.1.2](https://github.com/ChrisNZL/Tallowmere2/milestone/25) – 17 March, 2020

### FIXES

- Addressed null issue during home room cutscene.

---

## [Version 0.1.1](https://github.com/ChrisNZL/Tallowmere2/milestone/24) – 16 March, 2020

### FIXES & IMPROVEMENTS

**Controllers:**
- Windows & macOS:
  - Added option to choose Controller Input Module.
  - "InControl Native" and "InControl Legacy" are the available modules for now.

- iOS:
  - Fixed pause button not working.

**Room Transitions:**
- Fixed gib pooling errors.

**iOS:**
- Fixed incorrect screen resolution defaults on iPads.
- Fixed movement arrows not updating position on screen resolution change.

**Title Screen:**
- Pressing Esc now prompts to exit.

**Weapons:**
- Boomerang: No longer hits kittens.
- Quick Restart: Fixed elemental variations not being granted.
- Fixed null errors.

### INTERNAL

- Updated InControl to 1.8.0.

---

## [Version 0.1.0](https://github.com/ChrisNZL/Tallowmere2/milestone/16) – 4 March, 2020

**Due to gameplay changes:**
- A new Steam leaderboard for 0.1.x has been created.
- Saved games from older versions will be incompatible.

### NEW

**Weapon variations added:**
- Arcane Axe
- Ember Axe
- Lightning Axe
- Toxic Axe
- Lightning Grenade
- Toxic Grenade

**Enemy variations added:**
- Arcane Warrior
- Ember Warrior
- Lightning Warrior
- Toxic Warrior
- Lightning Grenadier
- Toxic Grenadier

**Gameplay changes:**
- **Pedestals:** Curseless-offering rolls now have a 10% Luck cap.
- **Storm Cloud:** Now only casts lightning if your shield is lowered.
- **Enemies:** Extra enemies from curses and room modifiers no longer drop gold nor souls.

**Options added:**
- **Screen Bounds:** Adjusts the UI margin around the screen.


### FIXES & IMPROVEMENTS

**Controllers:**
- Game now pauses if a controller disconnects mid-game.
- **macOS:** Added additional Xbox 360 controller support.

**Couch Co-op:**
- Added grace period after reviving that prevents damage.
- Added player names and colours when using the Demon Statue, Magic Mirror, and Weapon Rack.
- Souls now match player colours.
- Demon Statue arrows now match player colours.
- Game now soft pauses when using a Demon Statue outside the home room.
- Reviving now requires the Interact action remain held, rather than pressed once.
- Fixed being able to trigger room transitions if a player was fallen.
- Fixed being able to use waypoints if a player was fallen.
- Fixed chest UI issues.
- Fixed fallen player heads being angled incorrectly.
- Fixed fallen players performing potion animations.
- Fixed fallen players receiving heals.
- Fixed fallen players standing up upon game load.
- Fixed HUD souls overlapping certain UI elements.
- Fixed incorrect amount of HUDs sometimes appearing with subsequent loads.
- Fixed incorrect particle positions on fallen players.
- Fixed non-current player input modifying UI button states.
- Fixed player HUDs being positioned incorrectly upon subsequent loads.
- Fixed poisoned and stunned UIs looking like all players were affected.

**Demon Statues:**
- Enhanced selected icons.
- Fixed attributes not recalculating after receiving rewards.
- Fixed certain rewards consuming two soul groups.
- Fixed unique Mystery Rewards being rolled multiple times per run.
- Fixed Pain Limit number parsing issue.

**Error Handling:**
- Added alert if a repeating error is detected.
- Feedback Submitter now gracefully handles an impending repeating-error crash.

**Inventory:**
- Added Health Regen to the Attributes tab.
- Fixed Potions tab not resetting with Quick Restart.
- Fixed errors regarding null item references.
- Fixed right panel not scrolling.

**Loading Screen:**
- Enhanced progress indicators.
- Fixed kitten sizing.

**Menus:**
- Added button glows when using mouse.
- Improved About panel.
- Improved Feedback Window.
- Fixed Input categories displaying incorrect button text.
- Fixed color tags appearing on truncated menu items.
- Fixed mouse cursor hiding abnormally.
- Fixed title text not updating.

**Merchant:**
- Moved "Your Gold" to the top of the UI.
- Gold count is now animated upon change.
- Added messages for insufficient gold.

**Mobile:**
- Game now pauses when app becomes minimised if possible.
- Menus: Vertical up/down arrows are now brighter.
- Movement Arrows: Default horizontal position is now 20% instead of 10%.
- Pause Menu: Tapping an empty area no longer unpauses the game. Please tap the "Resume" button instead.
- Resolution: 540p is now the smallest, down from 720p.
- Screen Bounds: Improved curved screen detection.
- UI Scaling: 100% is now the default, down from 120%.
- Weapon Info: Now hides during conversations.
- Android: Fixed supported controller info not being scrollable.
- iOS: Home screen indicator now requires two swipes to activate.
- iOS: Fixed bottom buttons overlapping the home screen indicator.

**Physics:**
- Addressed creatures and small objects clinging to walls.
- Fixed keys sticking between spikes and walls.
- Fixed gravity issues.

**Potions:**
- Added missing descriptions.
- Added message when unable to consume via Inventory menu.
- Fixed being unable to consume via Inventory menu.

**Rooms:**
- Fixed gib-related room transition errors.
- Fixed late-game rooms not always rolling room modifiers.
- Fixed shields not staying raised between transitions.

**Saving:**
- Auto-save now occurs before revealing a new room.
- Fixed a projectile-related error that could occur when saving.

**Other:**
- **Achievements:** Added filters for categories and earned statuses.
- **Boomerangs:** Fixed an error.
- **Feedback Window:** Added sound effects.
- **Health Regen:** Fixed inconsistent tick recalcuations.
- **Intermissions:** Fixed text not using UI Scale.
- **Kittens:** Fixed slain kitten blessing types being rerollable in a single run.
- **Poison:** Added new tick sound.
- **Projectiles:** Addressed a collision error.
- **Speech Bubbles:** Fixed sprite issues.
- **Title Screen:** Fixed particles scaling incorrectly at different resolutions.
- **Wall Torches:** Fixed volume being too loud.
- **Weapon Selector:** Fixed an out-of-range error.
- **Weapon Unlocking:** Fixed kills not counting for certain elemental weapons.
- Fixed an error that could occur when collecting a coin or soul.
- Fixed an element-related error that could occur when slaying an enemy.

### SETTINGS

**The following settings are now saved locally per device and no longer sync to the cloud:**
- Anti-aliasing
- Cosmetic Effects
- Debris & Decal Limits
- Fullscreen
- Screen Resolution
- Target Frame Rate
- Touchscreen Button Positions
- UI Scale
- Vertical Sync
- Volume
- XInput

### INTERNAL

- Updated Unity to 2019.2.21f1.
- Updated Post Processing to 2.3.0.
- Updated InControl to 1.7.4.


---

## [Version 0.0.18](https://github.com/ChrisNZL/Tallowmere2/milestone/22) – 5 January, 2020

### FIXES & IMPROVEMENTS

**Couch Co-op:**
- Fixed allowing any player to navigate inventory and merchant menus.
- Fixed errors when refreshing merchant stock.
- Fixed errors when selling items.
- Fixed menus not showing correct LB/RB glyphs.
- Fixed merchant buyback tab not showing weapons and shields. (potions are still missing)
- Fixed merchant menu displaying incorrect player names.

**Logging:**
- Increased auto bug report rate limit from 10 seconds to 5 minutes.
- Optimised feedback and bug submissions to only send necessary savefiles.
- Steam: Tidied up initialisation logging.

---

## [Version 0.0.17a](https://github.com/ChrisNZL/Tallowmere2/milestone/23) – 13 December, 2019

### FIXES

- **Looting:** Fixed an error that could occur when acquiring an item.
- **Bug Reports:** Fixed logs not sending current-frame debug info.

---

## [Version 0.0.17](https://github.com/ChrisNZL/Tallowmere2/milestone/21) – 8 December, 2019

### NEW

- **Feedback Window:**
  - Added a Feedback Window, available from the title screen and pause menu.
  - Allows you to submit anonymised general feedback, ideas, suggestions, and bug reports from inside the game.
  - Upon successful submission, you will be given a unique Feedback ID, which you can optionally then tell the developer manually (via email, Discord, Twitter, etc) if you'd like your report to be investigated further.

- **Automatic Error Reporting:**
  - A new option has been added: "Share Errors". Enabled by default. Listed under Options > Advanced.
  - If enabled, when the game encounters a critical error, the game will attempt to automatically submit an anonymised error report to the developer.
  - Info about the submission's success (including Feedback ID) will be logged in the Debug Log (default key: <kbd>F2</kbd>).

### FIXES 

- **Katanas:** Fixed being unable to hit Zaeries.
- **Secret Dev Area:** Fixed being encounterable late-game.

---

## [Version 0.0.16](https://github.com/ChrisNZL/Tallowmere2/milestone/20) – 26 November, 2019

### MOBILE

- **iPhones & iPads:** Targeting iOS 13 for TestFlight.

- **General:**
  - Added a Heal button, which shows when your health is below a certain percentage (default: 75%).
  - Added visible movement arrows.
  - Added touch scrolling for many menus.
  - Added touch detection for Magic Mirror and Weapon Rack.
  - Added many options for configuring button positions, styling, and layout orders.
  - Enhanced the bottom buttons for Pause, Inventory, and Weapon Selector.

- **Treasure Chests:**
  - Interaction flow now starts with "Inspect", followed by "Take".
  - Camera now shifts appropriately when inspecting to cater for items containing many stats.

- **Saving:** Game now saves automatically when the app is minimised (when possible).

- **Debug Log:**
  - If an error message is shown, tapping the message now shows the Debug Log.
  - Debug Log can also be shown via Options > Advanced.

### FIXES & IMPROVEMENTS

- **Cutscenes:** Improved alert box skipping.

- **Item Management:**
  - Removed the context menu when attempting to manage a Weapon or Shield.
  - Defaults to "Equip" for now.
  - Will re-instate context menu with further management actions later.

- **Loading Screen:** Enhanced particles and diamonds.

- **Menus:**
  - Room Name and Player HUD are now hidden in some cases to prevent UI clutter.
  - Improved input prompt handling for Couch Co-op player name editing.
  - Improved message handling if no Internet connection is present.
  - Improved UI scaling handling.
  - Enhanced pause menu when using a controller.
  - Slimmed down the Notes > Info category.

- **Network Requests:** Added a 5-second timeout.

- **Options:** Default values for most options are now displayed.

- **Saved Games:** Added a button to delete individual saved games.

- **Weapon Rack:** Updated left/right button styles.

- **Errors Be Gone:**
  - Errors now log further details, such as room number, room modifiers, game state stack, and more.
  - Fixed a crash that could occur after viewing your inventory and returning to title.
  - Fixed an error that could occur during initial cutscene.
  - Fixed an error that could occur when retrieving list of online games.
  - Fixed back buttons showing incorrect text sometimes.
  - Fixed confirm buttons having incorrect widths sometimes.
  - Fixed controller button glyphs showing behind padlock for locked weapons on Weapon Rack.
  - Fixed default player names in Couch Co-op being incorrect.
  - Fixed getting stuck between spikes and blocks if frame rate was low.
  - Fixed projectiles rotating too fast sometimes.
  - Fixed showing the "Dead Again" message upon first death.
  - Fixed speech bubble positions being incorrect on mobile.
  - Fixed title logo showing blood if blood option was disabled.

---

## [Version 0.0.15d](https://github.com/ChrisNZL/Tallowmere2/milestone/19) – 14 October, 2019

### FIXES & IMPROVEMENTS

- **Boomerangs:**
    - Fixed inconsistent speeds occurring at different frame rates.
    - Fixed being able to fly out of bounds without returning.

- **Magic Mirror:** Fixed a positioning issue.

- **Projectiles:**
    - Owner-hit-prevention duration changed from `0.15 secs` to `0.50 secs`.
    - Owner-hit-prevention now ends early when colliding with blocks.
    - Improved hit detection; collisions are now processed within `FixedUpdate` rather than `Update`.
    - Fixed being able to block your own projectiles when raising shield immediately after attacking.

- **Pedestals:** Fixed a crash that could occur during cutscenes.

- **Output Log:**
    - Upon startup, if a previous log file exists, a copy will be made named `Tallowmere2_OutputLog_PreviousSession.txt`.
    - Added local date to log upon startup.

### INTERNAL

To help resolve physics issues:

- **Maximum Allowed Timestep:** Changed from `0.333 secs` to `0.10 secs`.

- **Maximum Particle Timestep:** Changed from `0.03 secs` to `0.10 secs`.

---

## [Version 0.0.15c](https://github.com/ChrisNZL/Tallowmere2/milestone/18) – 11 October, 2019

### FIXES & IMPROVEMENTS

- **Cutscene Skipping:**
  - Added confirmation notifications for offerings and curses when skipping pedestal cutscenes.
  - Fixed camera sometimes stalling.
  - Fixed pedestal offering objects not disappearing.
  - Stone of Diashan: Fixed enemies dying slowly post-cutscene.

- **Demon Statues:** Fixed a "+0 Gold Find" bonus reward issue.

- **Pedestals:**
  - Added a special sentence if no curse is present.
  - Fixed an error if no curse had been rolled.

- **Projectiles:**
  - Fixed many collision errors, mainly involving Boomerangs.
  - If collision errors still occur, please submit further bug reports.

- **Debugging:**
  - Added version info to bottom-left corner of most screens.
  - Debug Log (macOS): Fixed log path not behaving correctly.

---

## [Version 0.0.15b](https://github.com/ChrisNZL/Tallowmere2/milestone/17) – 7 October, 2019

### FIXES
- **Demon Statues:** Fixed rewards not parsing strings correctly.
- **Inventory:** Hopefully fixed an error when attempting to equip an item.
- **Potions:** Hopefully fixed an error when consuming a potion via the Inventory menu.

- **Projectiles:**
  - Hopefully fixed collision errors.
  - If errors involving `Projectile.ProcessCollisionAndOrCollider` still occur, please submit further reports. 

- **Saved Games:**
  - Fixed an issue where certain Steam Cloud savefiles were not being loaded at startup.
  - Hopefully fixed an issue where certain Blessings were causing savefiles to fail to load.

- **Stone of Diashan:** Fixed an error that could occur if an enemy died prematurely.

- **INI:** Fixed a boolean import issue.

### IMPROVEMENTS

- **Debug Log:** Improved output for easier-to-read error logging.

---

## [Version 0.0.15a](https://github.com/ChrisNZL/Tallowmere2/milestone/15) – 4 October, 2019

### STEAM
- Fixed an issue where loading could stall if Steam Cloud tried to find a deleted file.

---

## [Version 0.0.15](https://github.com/ChrisNZL/Tallowmere2/milestone/14) – 2 October, 2019

### NEW
- **Lady Tallowmere** has a wand now…?
- **Magic Mirror:**
    - Allows you to change your character.
    - Certain characters start locked. Unlock by playing the game.
- **Pedestals:**
    - Pedestals contain Offerings and Curses.
    - Will you accept what’s on offer?
- **Demon Statues:** Added 50+ new rewards.
- **Inventory tabs:**
    - Blessings: Did someone say “meow”?
    - Attributes: Shows info for the modifiers you acquire.
    - Journal: Shows gameplay stats.
- **Potions:** Added new potion types.
- **Weapon Selector:** Replaces the old Weapon Wheel.
- **Achievements:** Added 80+ achievements.
- **Leaderboards:**
    - Scores are submitted automatically.
    - Scores are filtered between version numbers and number of players per run.
- **Music:** Added new music tracks.
- **Art:** Implemented new loading screen and title artwork. Illustrated by Eric Grimoire.

### STEAM
- **Added:**
    - Steam Achievements.
    - Steam Cloud Saves.
    - Steam Leaderboards.
- **File Management:**
    - Account.t2, Options.t2, and SavedGame.XXX.t2 files are now handled by Steam Cloud. As such, options, high scores, and saved games will not be automatically carried over from v0.0.14.
    - LocalSettings.ini has been moved to a unique folder for each Steam account.

### WEAPONS
- **Added:** Poison Boomerang.

### ROOM MODIFIERS
- **Added:** Bouncy, Bullet Hell, Flail Party, From the Grave, Heartless, Hearty, Penniless, and Tilted.

### ITEM MODIFIERS
- **Added:** All Resist, Physical Resist, Arcane Resist, Poison Resist, Lightning Resist, Fire Resist, Chest Find, Gold Find, Health on Kill, Heart Find, Heart Healing, Lifesteal, Lifesteal Chance, Luck, Magnetism, Stun Immunity, Poison Immunity, and Bouncy.
- **Deathstrike:** Added visual effects upon proc.
- **Lifesteal:**
    - Lifesteal has been split into +Lifesteal and +Lifesteal Chance.
    - If your creature is only altered by one +Lifesteal or one +Lifesteal Chance modifier, the other modifier will have a default value of +1 or +5% respectively.

### GAMEPLAY CHANGES
- **Co-op:**
    - Enemies now have increased health when playing co-op.
    - Reduced health-on-revival percentage from 50% to 25%.
- **Combat:** Keys can now hurt enemies.
- **Enemies:**
    - Adjusted enemy AI behaviour when hiding behind UI elements.
    - Adjusted enemy health to be tankier as the dungeon progresses.
    - Reduced default heart drop chance from 33.3% to 25%.
    - Reduced number of attacks per attack sequence in Rooms 1-10.
- **Flail:** Slightly increased chain length.
- **Healing:** Receiving a heal from Lady Tallowmere now clears poison debuffs.
- **Health Regen:** Changed tick intervals from 1.2 secs to 0.8 secs.
- **Items:**
    - Chests and Merchants now roll loot rarities more generously, but not _too_ overpowered in the first 10 rooms.
    - Increased gold values for item rarities and item tiers.
    - Items sold to the Merchant are now worth 50% of their purchase price.
    - Tweaked rarity rolling to expect a range of 150 rooms rather than 200 rooms.
- **Lightning:** Now makes grenades explode.
- **Lightning Orb:** Now hits its owner when attacking too close to a target.
- **Melee Weapons:** Added attack animations. Improved hit detection.
- **Ranged Weapons:** Bows and Zaerie buzzsaws now have a slight rotation delay when aiming.
- **Room Transitions:** Transitions are now faster.
- **Shields:** Increased base +Max Health from 5 to 10.
- **Stuns:** Shortened default stun duration from 2 seconds to 1.8 seconds.
- **Traps:**
    - Increased line-of-sight trap spawn chance from 17% to 18%.
    - Line-of-sight traps now have glowing eyes when they are ready to fire.
    - Pinwheel trap back-and-forth durations are now randomised.
    - Prevented certain traps from appearing in Room 1.
- **Weapon Rack:** Most weapons now start locked. Unlock by playing the game.
- **Weapons:**
    - Added base knockback to most weapons.
    - Slightly decreased extra damage that each item tier gives.
- **Zaeries:**
    - Added a cap of how many Zaeries can spawn in each room.
    - Reduced buzzsaw hit radius.
    - Zaeries are now pushed back when receiving melee damage.
    - Zaeries no longer drop hearts.
    - Disabled Golden Zaeries for now.

### COSMETIC CHANGES
- **Couch Co-op:**
   - Added player names to each HUD.
   - Enhanced HUD colour styling.
   - Input devices can now be reassigned mid-game.
   - Inventory and Merchant menus now display the player’s name.
   - Player names can now be edited mid-game by going Esc > Options > Input.
   - The “Assign Devices” window now uses player names, colours, and character portraits when possible.
- **Creatures:**
   - Certain characters have been given a new look.
   - Creature eyes now blink.
   - Enhanced walking animations.
   - Stunned creatures now tilt their necks.
- **Cutscenes:** Added a cutscene system. Yes, they are skippable.
- **Debug Log:**
   - Now bound to F2 by default.
   - Enhanced formatting.
   - Pressing Esc now closes the log.
   - Log's file path is now shown and clickable.
- **Explosions:** Improved juiciness.
- **Flail Knights:** Flails now break apart upon death.
- **Grenades:** Improved juiciness.
- **High Scores & Achievements:** Now grouped under Triumphs.
- **Input:**
   - Keyboard key rebinding now supports Alt, Ctrl, and Shift modifiers.
   - Keyboard keys 1-9 now change weapons and menu tabs.
   - Keyboard and button bindings can now be reset.
   - Pressing the key or button for opening the Inventory menu now also closes the Inventory menu.
- **Options:** Added options for auto-saving, controller vibration, decal limits, floating combat text, mouse cursor, particle densities, post-processing effects, and soot.
- **Notes:** Added license and version acknowledgements.
- **Pause Menu:** Added button glyphs when using a controller.
- **Physics:** Doors now shake when objects collide.
- **Rich Presence:**
   - Added a “Lamenting death” status.
   - Added privacy options to use rich presence or not. Enabled by default.
   - Enhanced various menu-related statuses.
- **Stunned Overlay:** Added a timer line.
- **Stuns:** Improved particle juiciness.
- **Treasure Chests:** Enhanced sparkles.
- **UI:**
   - Added new notification system.
   - Added a slight glow when selecting a menu item.
   - Added LB/RB icons beside tabs when using a controller.
   - Added sound effects to many UI events.
   - Character portraits now flash red when receiving damage.
   - Improved comparison indicators for showing if an item is new, better, or worse.
   - Improved how “Critical Error” messages are displayed.
   - Notes are now scrollable.
   - Revamped the “Play” category.
- **Weapons:** Added mechanic descriptions.

### FIXES
- **Archers:** Fixed bow rotations not resetting when resuming patrolling.
- **Blood:**
   - Disabling blood in the options now works correctly. Purple smoke puffs and extra sparks now appear when blood is disabled.
   - Fixed decals not persisting correctly.
- **Controller:** Fixed Start button being able to be assigned to actions.
- **Controller:** Fixed certain PlayStation controller glyphs missing.
- **Couch Co-op:**
   - Fixed being able to attack while reviving a teammate.
   - Fixed being able to use Weapon Selector while reviving a teammate.
   - Fixed camera not working properly after using the Weapon Rack.
   - Fixed enemies not spawning enough souls.
   - Fixed fallen player bodies being animated.
   - Fixed HUDs being positioned incorrectly in 4-player games.
   - Fixed some controller issues.
   - Fixed treasure chest UI not showing.
   - Players can now use their Weapon Selector at the same time.
- **Deathstrike:**
   - Fixed proc rolling on every hit rather than first hit.
   - Fixed being able to proc on player creatures.
- **Elemental Staff:**
   - Fixed an issue that could prevent creature movement.
   - Fixed being able to pickup items while attacking.
   - Fixed projectiles not colliding with walls and spikes.
   - Fixed projectiles not hitting target if target was too close.
   - Fixed staff position looking dorky while being stunned.
   - Fixed staffs not resetting their attack state properly.
- **Enemies:** Fixed eye glows not fading sometimes.
- **Flail:**
    - Fixed Flails applying first-frame-swing damage erroneously.
    - Fixed Flails not consistently applying damage.
- **Giblets:**
   - Fixed blood sometimes not spurting.
   - Fixed decapitated Elite heads being small.
   - Fixed dismembered body parts not applying their correct east or west scaling when loading a saved game.
- **Grenades:** Fixed dust particles emitting incorrectly upon collision.
- **High Scores:** Fixed character levels not being saved to high scores.
- **Input:**
   - Fixed “Previous Item” and “Next Item” actions not always working.
   - Fixed being able to attack while drinking a potion.
   - Fixed being able to pickup items while drinking a potion.
   - Fixed being able to switch weapons while swinging a weapon or drinking a potion.
   - Fixed Flails always swinging after throwing a key.
   - Fixed issues when transitioning from menus back to gameplay.
   - Fixed issues with using Weapon Selector in front of interactable objects.
- **Katana:**
   - Fixed being able to teleport behind locked doors.
   - Fixed certain creatures not using correct teleportation sprites.
   - Fixed positioning issues.
- **Melee Weapons:** Fixed swoosh sprites persisting while stunned.
- **Merchant:** Fixed Purchase buttons being enabled if player had insufficient gold.
- **Modifiers:** Fixed projectile size modifiers not affecting lightning bolts.
- **Movement:**
   - Fixed being able to hump a wall and not fall down.
   - Fixed getting stuck if your back was against a wall with your shield raised.
- **Physics:**
   - Fixed being able to throw keys through walls.
   - Fixed creature grounded checks triggering when resuming the game.
   - Fixed keys and players getting stuck under waypoints.
- **Projectiles:** Fixed hit detection issues.
- **Poison:** Fixed poison ticks not dealing enough damage.
- **Poison Boomerang:** Fixed incorrect particles being used.
- **Poison Bow:** Fixed poison particles not dripping from arrows.
- **Saving:** Fixed a savefile issue.
- **Title Screen:** Fixed button sequence logic.
- **Treasure Chests:** Fixed Elemental Staffs showing wrong element styles.
- **UI:**
   - Fixed “Critical Health” text overlapping treasure chest UI.
   - Fixed alert box sounds not always playing.
   - Fixed button appearance in certain menus.
   - Fixed button glyphs not updating when switching between keyboard and controller input.
   - Fixed certain menu sounds not playing if game was paused.
   - Fixed Debug Log showing incorrect frame numbers.
   - Fixed Demon Statue UI not hiding upon player death.
   - Fixed debuff timers showing incorrect durations after loading a saved game.
   - Fixed flavour text not showing on items with Item Tier 2 or higher.
   - Fixed floating combat texts not clearing when returning to title screen.
   - Fixed font sizes sometimes being too small on chest UI pop-ups.
   - Fixed menu item text not being truncated if text was too long.
   - Fixed menus not remembering which tabs were selected.
   - Fixed Pause Menu not remembering which button you had chosen previously.
   - Fixed ranged markers overlapping stunned indicators.
   - Fixed red hit overlay persisting when returning to title.
   - Fixed treasure chest UI being positioned incorrectly at times.
   - Fixed various menu styles being outdated in places.
   - Fixed various UI elements not hiding in certain cases.
- **Weapon Selector:** Fixed weapons being angled incorrectly after being selected.
- **Zaeries:**
   - Fixed buzzsaws pointing south when spawning.
   - Fixed stunned indicators being positioned incorrectly.

### KNOWN ISSUES
- **Online Co-op:**
   - Disabled for this version.
   - Will be re-enabled in a future version once bugs are fixed.
- **Windows:** If Windows’ DPI scaling is greater than the default setting, certain buttons and tabs might not be clickable.
- **Sound Effects:** Many sounds have not been added yet.
- **Potions:**
   - Descriptions are missing on many potions.
   - Unique icons have not been added yet.
- **Blood:** Splats on doors are not gelling properly.
- **Couch Co-op:**
   - Camera moves too much when entire party dies.
   - Players are unable to walk through each other.
   - Player HUDs are not resetting properly when playing subsequent couch co-op games with a smaller number of players. Please restart the game if it’s an issue.
   - Player HUDs do not fit if screen resolution is too low.
- **Doors:** “Find the key” messages do not specify which type of key to find.
- **Enemy AI:** Creatures sometimes jump upwards without moving forward.
- **Intermissions:** Unable to hurry the “The dungeon grows stronger…” message.
- **Inventory:** Potion “Consume” button is not very helpful. Best to use the Quick Heal action without the inventory menu for now (default bindings: Q or Left Trigger).
- **Items:** Names do not have rarity-based variations yet.
- **Journal:** More work is needed, like being able to see which rewards you’ve received.
- **Pedestal Offerings & Curses:**
   - Certain curses might throw an error - please submit an issue if this occurs.
   - Offerings are not being applied to all players during Couch Co-op.
   - Many curses have not been implemented yet.
- **Shields:** Need more.
- **UI:** Scrollbar clicking-and-dragging can be wonky at times.
- **Weapons:** Certain weapons don’t have all element variations implemented yet.

### MISC
- **Unity:** Updated to 2019.2.1f1.
- **Unity Post Processing Effects:** Updated to 2.1.7.
- **InControl:** Updated to 1.73.
- **Steamworks:** Updated to 1.43.
- **Relay Server:** Enabled runtime INI checking to allow server to enter a pending shutdown mode, prohibiting new client connections.
- **Dev Bar:** Disabled for now.
- **Performance:** Improved.

---

## [Version 0.0.14](https://github.com/ChrisNZL/Tallowmere2/milestone/13) – 5 February, 2019

Gameplay changes:
- The dungeon now grows stronger every 5 rooms.
- Potions now have different names and different healing amounts.
- Saved games from versions before v0.0.14 are no longer compatible.

UI:
- Enhanced the initial loading screen.
- Improved the UI for loading a saved game.
- Added a "Refresh Games" button to the Play > Join tab.

Fixes:
- Toggling XInput now works.
- Fixed Zaerie deaths not being juicy enough.
- Fixed arrow projectile decals not sticking onto doors.
- Fixed Bloats not triggering their explosive sequence fast enough.
- Fixed PlayStation button glyphs appearing as Xbox glyphs.
- Fixed inventory categories not being reset when using Quick Load.
- Fixed title screen flames not fading out.
- Fixed an error that could occur when drinking a potion while holding a key.
- Sewers: Fixed grates and candles spawning behind objects.
- Linux: Fixed app icon being incorrect.
- Online Co-op: Improved Zaerie movement and position syncing.
- Online Co-op: Fixed an issue where room sequences were not being applied properly.
- Online Co-op: Fixed Flail retractions not syncing.
- Online Co-op: Fixed decals and giblets persisting erroneously between runs.
- Online Co-op: Fixed certain world items not spawning.

Internal:
- Updated engine to Unity 2018.3.2f1.
- Switched Unity's scripting runtime version from .NET 3.5 to .NET 4.x.
- Updated InControl to v1.7.2.

Relay Server:
- Output logs now use dated filenames for persistency.
- Fixed a CPU hang.

---

## [Version 0.0.13a](https://github.com/ChrisNZL/Tallowmere2/milestone/12) – 16 January, 2019
- Fixed various issues with weapons failing to interact with the Hydra properly.

---

## [Version 0.0.13](https://github.com/ChrisNZL/Tallowmere2/milestone/11) – 15 January, 2019

New:
- Added enemies: Zaeries and Golden Zaeries. 
  - Golden Zaeries spawn in Room 10 and further, and drop Skull Tokens which might be implemented later to unlock things.
- Added a rough pass of a Hydra Lair room skin and boss placeholder.
- Added buttons to the title screen.
- Added a mini pause menu.
- Added tabs to menus and inventory.
- Added a rough pass of a Weapon Rack to the home room.

Fixes & Improvements:
- Updated creature skins and giblets for Leapers, Flail Knights, Warriors, Spitters, and Ghouls.
- Improved melee AI.
- Using the Scythe now places a hunter's mark over its target enemy.
- Fixed Scythe not dealing damage to allied creatures.
- Fixed an issue where new saved games would not appear in the menus.
- Fixed an issue where deleting saved games would not clear them from the menus.
- Fixed Lightning Orbs granting its wielder damage immunity during casting.
- Fixed Pinwheel traps not dealing appropriate damage numbers.
- Fixed an issue where giblets and blood splats were not persisting between saves.
- Fixed title screen looking too grainy.
- Hopefully fixed an issue where a creature's Boomerang would sometimes disappear.
- Decreased the stutter issue that would happen during game-saving.
- Online Co-op: Improved player-revival syncing.
- Linux: Fixed an issue where controllers could cause a crash.

Relay Server:
- Added an optional command-line argument `-ServerConfigIniPath` to specify where to read its INI config file from.

Internal:
- Updated engine to Unity 2018.3.0f2.
- Builds now use compression, resulting in smaller harddrive footprint.
- Improved sprites to use Unity's SpriteAtlases more.

---

## [Version 0.0.12](https://github.com/ChrisNZL/Tallowmere2/milestone/10) – 13 December, 2018

- Demon Statue rewards are now persistently seeded, and now sync properly with Online Co-op.
- Online Co-op: The last 8 chat messages are now visible when you open the chat input box.
- Online Co-op: Improved position syncing of fallen players.
- Online Co-op: Improved soul-collection handling.
- Online Co-op: Fixed creature revivals failing if the fallen player was offline.
- Online Co-op: Fixed Katana attacks not syncing properly.
- Co-op: Fixed big red text messages displaying incorrect messages.
- Disabled weapon on-equip speech tracks for now.
- Disabled Unity's "Graphics Jobs (Experimental)" option to try and rule out issue #184 (Online Co-op: Client Crashes).
- Fixed Elemental Staff projectiles not hitting friendly creatures.
- Fixed an error that could occur if a player disconnected.
- Fixed an issue where subsequent critical error alerts were not being shown correctly.
- Improved performance with weapons used by enemy creatures.

---

## [Version 0.0.11](https://github.com/ChrisNZL/Tallowmere2/milestone/9) – 8 December, 2018

Key debugging:
- To help track down missing key issues, a "Show Key Info" debug option has been added under Main Menu > Options > Advanced. If a room does not seem to have a key, please enable this debug option, and send any log files and savefiles to chris@tallowmere.com.

Co-op:
- When creating an online game, game clients now only request relay servers that match the client's version number.
- Big red messages now say who has fallen.
- Fixed an issue where a fallen player's shield would remain raised.
- Fixed not being able to send chat messages during the game over sequence.
- Fixed an issue where damage info would sometimes not be sent to the server.
- Fixed a soft-lock that could occur if a client failed to connect to a relay server.
- Fixed certain UI panels not resetting when restarting a new game.

General:
- Added confirmation prompts before deleting savefiles and high scores.
- Fixed an issue where two keys could spawn with the Double Trouble room modifier.
- Fixed an issue with certain room modifiers where only one element type was being chosen for enemies.
- Fixed an issue with the Ghoul creature body.
- Fixed an issue with the Flail Knight creature body.
- Fixed an issue where multiple "weapon party" room modifiers could be rolled together in the same room.

Internal:
- Removed the SQLite plugin.
- Updated engine to Unity 2017.4.16f1.

---

## [Version 0.0.10](https://github.com/ChrisNZL/Tallowmere2/milestone/2) – 29 November, 2018

### Online Co-op and Room Modifiers are now available.

For online co-op for this release, there needs to be one or more Tallowmere 2 Relay Servers online in the world somewhere. When a Relay Server boots up, it keeps in touch with Tallowmere 2's web server, which tracks which relay servers and games are online.

To create a game, you select which Relay Server to use, and your game is created.
To join a game, you request a list of all games, and then you choose which game to join, which connects you to the game's Relay Server.

When creating a game, you can optionally require a password.

Captains:
- The player that creates the game is deemed the "captain", represented by a crown over their player icon.
- The captain's computer controls the enemy AI.
- The captain is the only player that can initiate using a waypoint.

Further online notes:
- When a player joins, a mini HUD will appear for them, representing the player's name and health.
- Current game design requires at least 2 players to be in a game before you can leave the home room.
- Once you journey past the home room, no new players can join until the run ends and resets back to the home room.
- Treasure chests are reserved for certain players.
- Merchant loot is seen as the same for all players.
- Individual "buyback" is not present in online co-op - an item you sell to the merchant will appear in the merchant's inventory for anyone to purchase.
- Friendly fire is enabled for now.
- If a party member falls, you can revive them.
- If all party members die, the run comes to an end.

Disconnecting:
- If you disconnect from the server before anyone else has joined, the game is destroyed.
- If someone disconnects from a game that was in progress, they can rejoin the game.
- If a player disconnects (and the party has entered Room 1 or further), the player will be "offline" but their creature will persist. It is expected that the player can reconnect to the game and resume as they were. But in the event that they don't come back... going to have to wait for kicking in a future update.

Room Modifiers:
- 39 Room Modifiers have been added.
- When the dungeon grows stronger, one or more Room Modifiers can be selected for subsequent rooms, affecting how (or what) creatures, traps, projectiles, and/or loot is rolled or how they perform.

General changes:
- The home room merchant now refreshes his stock when you reach a new room.
- Lightning Orb: Increased cooldown from .05 seconds to .25 seconds.
- Quick Restart now starts you in Room 1 rather than the home room.
- Slightly reduced the amount of gold enemies drop.
- Added mini warning messages.
- Added options to display framerate, battery level, and ping.
- Improved the Alert Box.

Fixes:
- Fixed an issue where modifiers on shields were not being tracked properly.
- Fixed some NPC sprite ordering issues.
- Fixed issues regarding holding a key and using the Flail.
- Fixed an issue where a run's high score could be calculated incorrectly.
- Fixed an issue where your chosen screen resolution was not being remembered between game launches.
- Fixed an internal issue where enemy items were not being removed from the world database when the enemy died.
- Fixed an internal performance issue where creature alterants were being rebuilt too often.

Known issues:
- When launching Tallowmere 2, the game might ask you to reconnect to a previous game a bit too much.
- Kicking players is not implemented yet.
- Item trading is not implemented yet.
- Manually assigning someone as a new captain is not implemented yet.
- Player creatures collide with each other - they should possibly not collide (something to look into for a future version).
- Demon Statue level-up rewards are not properly synced, so there may be some health and damage issues for now (eg you might die too quickly or feel like you're not dealing enough damage).
- Character and class selection is absent from this version for now.
- LAN or private network play is not supported for this release at this time.
- Disconnection messages are not yet localised into sentences.

---

## [Version 0.0.9](https://github.com/ChrisNZL/Tallowmere2/milestone/8) – 8 November, 2018

**New:**
- Added trap type: Elemental Spinners.
- Added Arcane Bow and Poison Bow variations.
- Added Arcane Archers and Poison Archers.

**Gameplay changes:**
- Saved games are now deleted upon death.
- Enemy eyes now glow white and red before and during attack sequences. (not implemented for all enemies yet)
- The Katana is more zig-zaggy again, and now shows indicators on enemies it might choose to teleport to.
- Grenades now have a glow around them.
- Bloats no longer stand still when performing their explosion sequence.
- Bloat giblets no longer stun the player.
- Reduced flinch duration from 0.2 seconds to 0.15 seconds.
- Improved hunter mark indicator visibility.
- When using a dev command, the game now enters a "cheat mode", in which game-saving and high scores submissions will be disabled.

**Fixes:**
- Fixed Lightning Orb not showing a ranged indicator.
- Fixed traps not growing stronger.
- Fixed melee enemies standing idle too much.
- Fixed not being able to walk backwards if shield was raised against a wall.
- Fixed quick weapon switching not working after looting certain weapons.
- Fixed Scythe letting creatures slide backwards.
- Fixed Bloat heads not pulsing.
- Fixed chests not showing the right element representation on certain weapons.

**Housekeeping:**
- Added option to delete all saved games.
- Improved saved game file sizes.
- Internal: Updated LiteNetLib to v0.7.7.2.

---

## [Version 0.0.8](https://github.com/ChrisNZL/Tallowmere2/milestone/7) – 1 November, 2018

- Added weapon: Boomerang.
- Added enemy: Outlander. Outlanders throw Boomerangs.
- Added enemy: Bloat. Bloats explode.
- Improved Stun Bomb hit detection.
- Elite Conductors now attack a maximum of 3 times per burst.
- Increased chance of weapons spawning in chests.
- Chests now use slightly higher item rolling.
- Merchants now stock slightly more generous loot.

---

## [Version 0.0.7](https://github.com/ChrisNZL/Tallowmere2/milestone/6) – 28 October, 2018

- Added a Buyback category to the Merchant.
- When buying items, added a Compare button to view a glimpse of your most powerful weapon or shield.
- Added a gold counter to the bottom of UI when shopping with the Merchant.
- Improved better/worse comparisons.
- Fixed UI elements not positioning properly if UI scale was greater than 100%.

---

## [Version 0.0.6](https://github.com/ChrisNZL/Tallowmere2/milestone/5) – 23 October, 2018

- Added iOS and Android to the build pipeline.
- Enemies now grow stronger two rooms after you do.
- Demon Statues have been reworked to now let you choose between +Attack Power, +Health, or +Gold. Different rewards will come later. Skill point rewards are MIA for now.
- The Wandering Merchant has been added to the home room. You can buy things, but can't sell nor buyback yet. Stock is refreshed based on how many rooms you've reached for your current run. Expect changes in the future.
- Removed the pre-game setup screen. In the future, you'll be able to choose your character body and class from within the home room.
- Item Tiers have been added, dropping in Room 50 and higher.
- Shields can now be found in chests.
- Shields now have better/worse indictors. Indicators will be added to Weapons in the future.
- Runes are not appearing in chests for this version, but will return again soon.
- Camera is zoomed in more closely now.
- Improved Lady Tallowmere's dialogue.

---

## [Version 0.0.5](https://github.com/ChrisNZL/Tallowmere2/milestone/4) – 5 October, 2018

Gameplay:
* Waypoints now work. Use waypoints throughout the dungeon to return to Tallowmere's Keep.
* Lady Tallowmere now heals you if you're injured.
* Enemies no longer spot you immediately if they are facing away from you. Additionally, if an enemy does spot you, nearby enemies will be alerted.
* Increased creature base movement speed from `4f` to `4.12f`.
* Flash of Light: Reduced radius from `10` to `5`.
* Flail: Removed movement speed reduction.
* Lifesteal now only has a 10% chance to restore health on hit.

Management:
* Reduced poison screen effect particle emission rate from `700` to `400`.
* Added options to reset audio and video options to their defaults.
* Added different anti-aliasing defaults depending on platform.
* Savefiles are now versioned internally.
* Limited default starting resolution to `1080p` or `720p` depending on platform.
* Added dev command: Reset Skills.

Fixes:
* Fixed certain enemies being more likely to spawn than others.
* Fixed buffs and debuffs sometimes not showing their status labels.
* Fixed buffs and debuffs from sometimes stacking over and over.
* Fixed the healthbar's yellow damage portion extending too far.
* Fixed keys and coins being able to spawn outside of the room.
* Fixed context menus being layered incorrectly.
* Fixed drinking potion animation sometimes being janky.

---

## [Version 0.0.4](https://github.com/ChrisNZL/Tallowmere2/milestone/3) – 30 September, 2018

Gameplay changes:
* Holding a key now prevents horizontal line-of-sight traps from spotting you.
* Tweaked knockback forces for certain weapons and explosions.
* Drinking a health potion now drops any key you were holding.

Fixes and improvements:

* Updated engine to Unity 2017.4.12f1.
* Keys and coins that get pushed too far into corridors now get pushed back out.
* Bow & Arrow: Arrow on the bow is now animated as you attack.
* Improved dungeon block collider geometry and memory footprint.
* Improved performance by loading fonts during splash screen.
* Linux: Fixed keyboard input issues.
* High Scores: Fixed the Close button not being clickable.
* Fixed performance issues regarding too many blood puddles being spawned.
* Fixed an issue where you could pick up items with your shield raised.
* Fixed being able to hurt yourself with projectile weapons when jumping and spinning.
* Fixed Giant's Toe triggering while a room is loading.
* Fixed home room key spawning in mid-air.
* Fixed a null error from drinking health potions too quickly.
* Fixed straight-flying projectiles moving erratically.
* Fixed being able to continuously attempt to walk into a wall.
* Fixed a weapon-related null error.

---

## [Version 0.0.3](https://github.com/ChrisNZL/Tallowmere2/milestone/1) – 26 September, 2018

* Fixed Stun Bombs being able to be thrown if player didn't have line of sight to an enemy.
* Added checks to ensure creatures, keys, and coins don't get stuck between blocks.
* Reduced enemy walking speed.
* Adjusted corridor entrances to give you more breathing room.

---

## Version 0.0.2 – 23 September, 2018

* The game now saves automatically when you enter a room.
* Fixed empty menu categories throwing errors.
* Fixed an error if game failed to initialise with Steam.
* Fixed "Save & Exit to Desktop" not actually saving.
* To prevent data overflows, the game now hard quits if the same error happens 30+ times in a row.