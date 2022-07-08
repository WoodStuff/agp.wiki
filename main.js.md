The [main.js](https://github.com/WoodStuff/agp/blob/main/js/main.js) page mainly controls the general aspects of the game.
# Variables
* Player **player:** The player's stats.
* string[] **decimalstats:** All the properties here become converted into decimals on game load.
* any[] **objdecimals:** The paths to some properties that should be converted into decimals on game load. 
* string[] **allobjdec:** Assuming a string in this array is an object in the player, all properties of that object become converted into decimals on game load.

# Functions
## start()
Starts the `startUpdateStats()` function. Activated by `firstStart()`, which gets activated when the page loads.

## tick()
Controls various variables of the game.

## startUpdateStats()
Starts the `updateStats` interval, which changes elements of the page. A more HTML oriented version of `tick()`.

## fixStuff()
Fixes outdated player variables.