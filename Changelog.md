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