⚠ **WARNING:** Potential spoilers below.

## [Version 0.3.3](https://github.com/ChrisNZL/Tallowmere2/milestone/65) – 5 February, 2022

**ONLINE CO-OP:**
* Fixed an issue with saved games from previous sessions where enemies and objects could fail to spawn.
* Improved data syncing when server vacuums an old room.

**LIGHTNING BOLTS:**
* Fixed an error where damage could be 0 if its casting creature had died.

---

## [Version 0.3.2a](https://github.com/ChrisNZL/Tallowmere2/milestone/64) – 31 January, 2022

### FIXES & IMPROVEMENTS

**LEADERBOARDS & HIGH SCORES:**
- Times for entries longer than 24 hours are now formatted correctly.

**CREATURES:**
- Added measures to ensure unique creature states can only exist on the state stack once.
- Improved clean-up methods after drinking potions.

**ONLINE CO-OP:**
- Added measures to ensure multiple potions can't be consumed in quick succession.
- Added measures to prevent creatures getting stuck in a soft-lock state with potions and keys.

**GRAPHICS:**
- Updated Unity Post Processing package from 3.1.1 to 3.2.0.

---

## [Version 0.3.2](https://github.com/ChrisNZL/Tallowmere2/milestone/63) – 28 January, 2022

### FIXES & IMPROVEMENTS

**BOOMERANG:**
- Fixed and improved many collision and positional checks.

**BOOMERANG + MULTISHOT:**
- Added a max distance check of 3.25 blocks when seeking an additional enemy. This prevents the boomerang from traversing across the screen too far undesirably.

![Tallowmere 2 – Boomerang + Multishot](https://www.tallowmere2.com/Images/2022-01/t2_boomerang_multishot.gif)

**ONLINE CO-OP:**
- Increased debug logging, especially for room transitions – still investigating a rare error that can occur.
- Added checks to ensure master NetIDs can't be created client-side when playing online.

**ZAERIES:**
- Improved collision detection with shields and walls.
- Added minimum bounceback velocities when the buzzsaw collides with a creature, shield, or wall. Zaeries should bounce back more reliably now.

![Tallowmere 2 – Zaerie shield-bouncing](https://www.tallowmere2.com/Images/2022-01/t2_zaerie_shield_bounce.gif)

- Fixed an issue where saving a game with a death-spiralling Zaerie would have the Zaerie be alive when the saved game was loaded.

**OTHER FIXES:**
- Improved hit detection for projectiles and Flail balls.
- Fixed an error in the menus when a category became empty.
- Fixed an error when a Stun Bomb collided with an enemy on first frame.
- Fixed an error with creature states.
- Fixed sprite ordering issues with giblet body parts.

---

## [Version 0.3.1a](https://github.com/ChrisNZL/Tallowmere2/milestone/62) – 18 January, 2022

_Thank you for continuing to submit bug reports and suggestions!_

### FIXES & IMPROVEMENTS

**BLOOD:**
* Improved layer ordering for blood splats, chest items, and doors.

![](https://www.tallowmere2.com/Images/2022-01/t2_blood_door_parenting2.gif)

![](https://www.tallowmere2.com/Images/2022-01/t2_chests_blood.gif)

**DAMAGE:**
- Fixed issues with Elemental Spinner Traps, Flails, and Leaf Shield where position checks were not reset between room transitions. This caused improper collision sweeps during the first frame after a room became ready, causing creatures to receive damage incorrectly.

**KEYS:**
* White keys no longer warp inappropriately when dropped against a wall or door.
* Improved interaction priorities when multiple keys are near each other while also near a door.
* Fixed an issue where a key could respawn after loading a saved game with key being held then unlocking a door.

**ONLINE CO-OP:**
* Improved handling if a room transition occurs while using the Demon Statue, Magic Mirror, or Weapon Rack.
* Fixed a sync issue where the "Auto-equip Loot" option would apply to non-local players.
* Added checks to resync if a player reconnects just as a chest is being looted or a door is being opened.
* Added sound effect when resyncing.

**STEAM LEADERBOARDS:**
- Removed pagination buttons for Nearby and Friends entries.

**WEAPONS:**
* Improved hit detection for Leaf Shield and Stun Bombs.
* Fixed an issue where Bow rotation would not reset after drinking a potion or if their owner became incapacitated.
* Fixed an issue where weapons could be held at a weird angle after resuming a saved game.
* Fixed issues where weapons remained visible while shield was raised or while holding a key.

**OTHER FIXES:**
* Handled an error if an audio clip fails to load.
* Handled an error when attacking.
* Improved handling if the Discord module fails to initialise.
* Fixed an error when equipping a melee weapon.
* Fixed an error with game states.
* Fixed an error with the Demon Statue.
* Fixed an error with the menus.
* Fixed errors with damage-dealing methods.

---

## [Version 0.3.1](https://github.com/ChrisNZL/Tallowmere2/milestone/61) – 11 January, 2022

### RULESET 0.3.1
_Due to the following change, a new Ruleset 0.3.1 has been created, along with a new Steam Leaderboard for 0.3.1._

**PEDESTALS:**
* Pedestals no longer spawn if all unique curses have been acquired.

Previously, once all curses had been acquired, pedestals would effectively grant free rewards without any curses attached, which was not intended.

Lady Tallowmere wishes you good luck on the new leaderboard.

### GAMEPLAY IMPROVEMENTS

**MULTISHOT:**
* Multishot now affects Lightning Orb and Storm Cloud.

![](https://www.tallowmere2.com/Images/2022-01/t2_lightning_orb_multishot.gif)

* Fixed an issue where Multishot was not affecting Boomerangs consistently if Multishot Chance was not 100%.

### ONLINE CO-OP

**MERCHANT:**
* Items in the Buy tab now show `[Purchased]` or `[Sold Out]` after a transaction happens.
* If an item is purchased or sold, the item stays in the Buy tab, but becomes faded.
* Items sold from players that the Merchant did not previously have are added elegantly without disrupting the current cursor position.

![](https://www.tallowmere2.com/Images/2022-01/t2_online_merchant_buy_soldout_english.jpg)

**KEYS:**
* Identified and hopefully fixed an issue where extra keys could spawn client-side that were not able to be picked up.
* Refactored how keys are managed internally.
* Fixed an error that could occur when loading a room if a bad key had been spawned.

**GAME OVER:**
* Scores for leaderboard submissions are now synced for all players in the party.
* The randomly-chosen "You Have Died" message is now synced for all players.

**RETURN TO TALLOWMERE'S KEEP:**

Any player can now initiate the <kbd>Return to Tallowmere's Keep</kbd> button action.

Upon one player initiating the action, all clients will start a 10-second countdown timer, with their buttons showing the countdown.

All clients will restart the game:
- if all players press the button before the countdown ends, or
- once the countdown reaches 0.

**OTHER:**
* TCP is now used as a fallback connection type if UDP connections fail.
* Servers now prevent new players from joining a game if the party died in the home room without starting the dungeon.
* When reconnecting to a game, the reconnecting player now becomes the captain if the previous captain is offline.
* Improved handling if a client disconnected during the game-over sequence, then reconnected.
* Improved handling to ensure creatures die in their proper rooms.
* Added checks to handle errors during corridor transitions.
* Fixed an issue where Hold-to-attack would send too many attack commands after throwing a key.

### OTHER FIXES & IMPROVEMENTS

**MENUS:**
* Categories are now better at remembering what item you had selected previously, especially when browsing the Merchant or viewing your Inventory.
* Added various sound effects.
* Performance improvements.

**QUICK SWAP:**
* Fixed an issue where you could not swap weapons if your equipped weapon was marked as junk.

**SAVED GAMES:**
* Improved compatibility for loading older save file versions.
* Fixed an error when reading saved games if a file had been copied in the saved game directory – duplicate files are now skipped.

**STEAM LEADERBOARDS:**
* Fixed an issue where the leaderboard category was not being refreshed after the game submitted a score.
* Fixed an issue where player avatars were not updated after being downloaded.

**LiteNetLib:**
* Updated to version 0.9.5.2.
* Improved string serialization.
* Fixed an error where deserialization could fail (when loading saved games or receiving netcode messages) if a string contained too many non-ASCII characters.

**MISCELLANEOUS:**
* Added a system message when a kitten has been slain.
* Added checks to handle errors when rescuing kittens.
* Added checks to handle errors when reviving a player.
* Fixed an error with the boomerang if its parent creature died while the boomerang was flying.
* Fixed an issue where creature necks could remain angled incorrectly after a cutscene had ended.
* Fixed an issue where ranged indicators were being sporadic if Multishot Chance was not 100%.
* Handled an error with the Unity graphics engine.
* Refactored modifier UI lists to be handled better internally.
* Suppressed a controller-related error as a warning.