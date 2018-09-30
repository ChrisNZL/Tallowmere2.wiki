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