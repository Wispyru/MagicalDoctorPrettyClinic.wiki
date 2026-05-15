Fill in with documentation about how your code works and how to use it in unity


- [Audio manager](#audio-manager) - Ruben
- [Game data](#game-data) - Eliza
- [Grid cascade](#grid-cascade) - Kees
- [Level menu](#level-menu) - Sepp
- [Combo System](#combo-system) - Kees
- [Grid Tile Swapping](#grid-tile-swapping) - Eliza & Kees



# Audio manager

> Written by Ruben <!-- test -->

Description of what this script does. For example Looks for Audio source and plays music in the background according to the Audio mixer used. Also this is a random gif 

<!-- drag in your gif to use it -->

<img width="800" height="403" alt="MainMenu" src="https://github.com/user-attachments/assets/a07b1170-46cc-4bef-84d0-50c54f148523" />



## Usage

<!-- put all your functions of the script in here -->
| Methods | Return | Description | 
|---|---|---|
| `Name of Method()` | `Return value` | Description | <!-- return value can be void or IEnumerator for example -->
| `Name of Method()` | `Return value` | Description |

## Source

More info about [Audio manager](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Audio/AudioManager.cs). 
<!-- Add the full link here -->



# Game Data

> Written by Eliza 

Description of what this script does. For example Looks for Audio source and plays music in the background according to the Audio mixer used. 


<!-- drag in your gif to use it -->


## Usage

<!-- put all your functions of the script in here -->
| Methods | Return | Description | 
|---|---|---|
| `Name of Method()` | `Return value` | Description | <!-- return value can be void or IEnumerator for example -->
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |

## Source

More info about [Audio manager](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/GameplayScripts/GameData.cs). 
<!-- Add the full link here -->





# Grid Cascade
> Written by Kees

When a match is made and tiles are destroyed, the Grid Cascade handles everything that happens next. It shifts existing tiles down to fill the gaps, spawns new tiles at the top of each column to replace the missing ones, animates all falling tiles simultaneously, and then checks if the newly placed tiles created any new matches. If they did, the whole process repeats until no more matches are found. Player input is blocked during the entire cascade to prevent interactions while tiles are still moving.

<!-- drag in your gif to use it -->
<img width="800" height="403" alt="PauseMenu" src="https://github.com/user-attachments/assets/f94f904b-a45b-49e1-988c-ab1f4a767702" />

## Usage

| Methods | Return | Description |
|---|---|---|
| + `TriggerCascade()` | `void` | Starts the full cascade sequence as a coroutine. Called after a match is destroyed. |
| - `CascadeRoutine()` | `IEnumerator` | Handles the full cascade sequence in order: compacts columns, fills empty slots, animates the fall, then checks for new matches. Blocks player input during execution. |
| - `CompactColumns()` | `List<(GameObject, Vector3, Vector3)>` | Shifts all existing tiles downward to fill gaps in each column. Returns a list of tiles that need to be animated along with their start and end positions. |
| - `FillEmptySlots()` | `void` | Spawns new tiles above the grid to fill any remaining empty slots at the top of each column and adds them to the falling tiles list. |
| - `AnimateFall()` | `IEnumerator` | Animates all falling tiles simultaneously. Each tile moves at a speed proportional to the distance it needs to travel. |
| - `CheckCascadeMatches()` | `void` | After tiles have landed, checks every tile for new matches. If any are found, triggers another cascade. |

## Source
More info about [Grid Cascade](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Grid/GridCascade.cs).


# Level Menu

> Written by Sepp

Description of what this script does. For example Looks for Audio source and plays music in the background according to the Audio mixer used.
MORE TEXT just yappin about 


## Usage

<!-- put all your functions of the script in here -->
| Methods | Return | Description | 
|---|---|---|
| `Name of Method()` | `Return value` | Description | <!-- return value can be void or IEnumerator for example -->
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |

# Combo System
> Written by Kees

When the player makes a successful match of 3 or more tiles, they earn points. If they make a second match within the combo time window, a multiplier kicks in and increases the points earned. Each additional match within the window increases the multiplier further, capped at x5. Cascading matches (chain reactions caused by tiles falling) do not increase the combo counter but do inherit the current multiplier. When the timer expires without a new player match, the multiplier resets to x1.

## Usage

### MedicineMatch

| Methods | Return | Description |
| --- | --- | --- |
| + `CheckForMatches(GameObject, bool)` | `bool` | Checks if the given tile is part of a match of 3 or more. The bool indicates whether the match was made by the player or a cascade. Returns true if a match was found. |
| - `HandleCombo()` | `void` | Tracks player matches to build the combo multiplier. First match starts the timer. Each subsequent match within the window increments the multiplier up to x5. |
| - `ComboTimerRoutine()` | `IEnumerator` | Counts down the combo window. Pauses while cascades are animating. Calls ResetCombo when it expires. |
| - `ResetCombo()` | `void` | Resets the combo multiplier back to x1 and clears all combo state. |
| - `CalculatePoints(HashSet\<MedicineData\>, MedicineData)` | `int` | Returns the points for a match multiplied by the current combo multiplier. Cascades inherit whatever multiplier is active when they trigger. |
| - `DecreaseMoves()` | `void` | Decrements the player's remaining moves by one, floored at zero. |
| - `UpdateScoreForType(MedicineType, int)` | `void` | Adds the scored points to the correct medicine type score bucket in GameData. |
| - `MatchDestroy(HashSet\<MedicineData\>)` | `void` | Destroys all matched tiles and triggers the cascade. |
| - `GetLineMatches(MedicineData, MedicineType, bool)` | `HashSet\<MedicineData\>` | Collects all tiles in a horizontal or vertical line that match the target type. |
| - `IsValid(int, int)` | `bool` | Checks whether the given grid coordinates are within bounds. |

### GameUI (Combo Display)

| Methods | Return | Description |
| --- | --- | --- |
| + `UpdateUI()` | `void` | Updates all UI elements to reflect the current GameData state, including the combo display. |
| - `UpdateComboDisplay()` | `void` | Shows the combo multiplier text and starts the DOTween fade out sequence when a combo is active. Hides the text when no combo is active. |
| - `ResetComboText()` | `void` | Hides the combo text immediately and kills any active fade tween. |

## Source

- [MedicineMatch.cs](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Medicine/MedicineMatch.cs)
- [GameUI.cs](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/GameUI.cs)


# Grid Tile Swapping
> Written by Eliza & Hotfixed by Kees

When the player selects two adjacent tiles, Grid Tile Swapping handles the swap between them. It moves both tiles to each other's positions in both world space and the grid array, then checks if either tile is now part of a valid match. If neither tile creates a match, the swap is immediately reverted, making it as if nothing happened.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `SwapTiles(Vector2Int, Vector2Int)` | `void` | Takes the grid positions of two tiles, performs the swap, checks both tiles for matches, and reverts the swap if neither tile matched. |
| - `PerformSwap(GameObject, GameObject, Vector2Int, Vector2Int)` | `void` | Moves both tiles to each other's world position, updates their positions in the grid array, and updates their stored grid coordinates. |

## Source
More info about [Grid Tile Swapping](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Grid/GridTileSwapping.cs).


## Source

More info about [Level menu](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/LevelMenu.cs). 
<!-- Add the full link here -->

