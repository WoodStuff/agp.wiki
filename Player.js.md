The [Player.js](https://github.com/WoodStuff/agp/blob/dev/js/class/Player.js) file is the Player class. Everything related to the player's data is here.

# Variables
* **currency:** The amount of basic currencies.
* **xp:**
  * **level:** The player's XP level.
  * **current:** The player's current XP, reset on level up.
  * **max:** The XP limit. Hitting this amount of current XP causes a level up, and resets the current XP level.
  * **total:** The total amount of XP gained. This is not reset on level up. This behaves like `xp.current`, but if it was never reset.
* **attack:** The damage the player deals in battles, assuming the enemy has no block. This, `maxhp`, `accy` and `block` are calculated by [calcstats.js](calcstats.js).
* **maxhp:** The amount of HP the player starts with. The player can never go above this amount of HP.
* **hp:** This is never used and always set to `maxhp`, since there is already an HP variable used in battles.
* **accy:** The accuracy stat. The player has an (accy / enemy accyfactor) chance of hitting the enemy. This value can go above 100, and if it does, the player always hits the enemy.
* **block:** The flat amount of damage the player blocks when an enemy attacks. Damage received cannot be 0, and if block is equal or higher to 
the enemy's attack, they just get 1 damage dealt to them.
* **rbu:**
  * **current:** The current balance of RBU.
  * **collect:** The amount of RBU gained when collecting them from the main RBU screen.
  * **gained:** The total amount of RBU gained. This is `rbu.current` but without the RBU spent.
  * **disabled:** Determines if the collect RBU button is disabled. Controlled by `rbu.cooldown`.
  * **cooldown:** The cooldown for gaining RBU again. RBU has a cooldown of winning 2 battles. This keeps track of how many enemies need to be killed for RBU to recharge. 2 means 2 enemies need to be killed, 1 means 1 more enemy needs to be killed, and 0 means RBU can be collected.
* **rocks:** A variable for Rocks, a not yet implemented currency. They do not scale in availability, unlike Currencies and RBU.
* **sword:** The numeric ID of the equipped sword. [A list can be found here.](swords.js)
* **shield:** The numeric ID of the equipped shield. 0 means no shield is currently equipped. [A list can be found here.](shields.js)
* **inBattle:** If the player is currently in any kind of battle.
* **inArea:** If the player is currently exploring an area. Includes if the player is battling enemies.
* **TBA:** Time between attack turns in battles.
* **TBM:** Time between moving squares while in an area.
* **areaReward:** By how much currency and XP gains are divided from enemies in areas. The lower, the better and the more rewards. Starts at 5.
* **tilesUnlocked:** The tiles (features) the player can go into from the main menu.
* **items:** Contains how many of each item the player has. If they have none, the value may either be 0 (if the player had the item before) or undefined (if the player never had the item before).
* **battles:**
  * **total:** Total number of battles against enemies. Does not include forfeits.
  * **won:** Amount of battles the player has won.
  * **tied:** Amount of battles that have resulted in a tie.
  * **lost:** Amount of battles the enemy has won.
* **areas:**
  * **total:** Total number of times the player has entered an area. Includes forfeits.
  * **won:** Amount of times the player has reached the end of an area, winning it.
  * **lost:** Amount of times the player has been killed before reaching the end of an area, losing it.
  * **progress:** An array of 2 numbers representing the area the player has yet to beat, not the last area beaten. Zone first, then area.
* **spawner:**
  * **on:** Determines if the spawner is turned on. If the spawner is on, it can spawn enemies.
  * **level:** The level of the spawner. A higher spawner level means harder and different enemies.
  * **limit:** The maximum amount of enemies that can be at once in the spawner. If there are more enemies than this, the last ones in the array are deleted until the spawner is not overcrowded.
  * **content:** An array that contains the IDs of the enemies inside in order of spawning first (the first one in the list is the oldest).
* **buffs:** This array contains all the IDs of the buffs the player has.
* **bars:**
  * **any bar id:** Any bar ID can go here. The `bars` variable supports multiple bars, with each property being an object with these same properties:
    * **progress:** The amount of Progress put into the bar. This value resets on bar activation.
    * **max:** The amount of Progress needed to activate the bar and reset the `progress` variable.
    * **total:** The total amount of Progress invested into the bar. Does not reset on bar activation.
    * **activated:** The amount of times the bar has been activated and a reward has been given.
* **tab:** The tab, or section the player is in.
* **subtab:** The subtab, or subsection the player is in.