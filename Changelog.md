### [Version 0.0.9](https://github.com/ChrisNZL/Tallowmere2/milestone/8) – 8 November, 2018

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

### [Version 0.0.8](https://github.com/ChrisNZL/Tallowmere2/milestone/7) – 1 November, 2018

- Added weapon: Boomerang.
- Added enemy: Outlander. Outlanders throw Boomerangs.
- Added enemy: Bloat. Bloats explode.
- Improved Stun Bomb hit detection.
- Elite Conductors now attack a maximum of 3 times per burst.
- Increased chance of weapons spawning in chests.
- Chests now use slightly higher item rolling.
- Merchants now stock slightly more generous loot.

---

### [Version 0.0.7](https://github.com/ChrisNZL/Tallowmere2/milestone/6) – 28 October, 2018

- Added a Buyback category to the Merchant.
- When buying items, added a Compare button to view a glimpse of your most powerful weapon or shield.
- Added a gold counter to the bottom of UI when shopping with the Merchant.
- Improved better/worse comparisons.
- Fixed UI elements not positioning properly if UI scale was greater than 100%.

---

### [Version 0.0.6](https://github.com/ChrisNZL/Tallowmere2/milestone/5) – 23 October, 2018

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

### [Version 0.0.5](https://github.com/ChrisNZL/Tallowmere2/milestone/4) – 5 October, 2018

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

### [Version 0.0.4](https://github.com/ChrisNZL/Tallowmere2/milestone/3) – 30 September, 2018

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

### [Version 0.0.3](https://github.com/ChrisNZL/Tallowmere2/milestone/1) – 26 September, 2018

* Fixed Stun Bombs being able to be thrown if player didn't have line of sight to an enemy.
* Added checks to ensure creatures, keys, and coins don't get stuck between blocks.
* Reduced enemy walking speed.
* Adjusted corridor entrances to give you more breathing room.

---

### Version 0.0.2 – 23 September, 2018

* The game now saves automatically when you enter a room.
* Fixed empty menu categories throwing errors.
* Fixed an error if game failed to initialise with Steam.
* Fixed "Save & Exit to Desktop" not actually saving.
* To prevent data overflows, the game now hard quits if the same error happens 30+ times in a row.