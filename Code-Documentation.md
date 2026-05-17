# Code Documentation

- [Grid Generation](#grid-generation) - Eliza
- [Grid Tile Swapping](#grid-tile-swapping) - Eliza & Kees
- [Grid Cascade](#grid-cascade) - Kees
- [Medicine Match](#medicine-match) - [author name]
- [Medicine Data](#medicine-data) - [author name]
- [Medicine Select](#medicine-select) - [author name]
- [Medicine Type](#medicine-type) - [author name]
- [Level Button Animation](#level-button-animation) - [author name]
- [Delete Player Prefs](#delete-player-prefs) - [author name]
- [Game UI](#game-ui) - [author name]
- [Level Menu](#level-menu) - Sepp
- [Main Menu](#main-menu) - [Ruben]
- [Main Menu Animation](#main-menu-animation) - [Ruben]
- [New Level UI](#new-level-ui) - [author name]
- [Pause Menu](#pause-menu) - [Ruben]
- [Pause Menu Animation](#pause-menu-animation) - [Ruben]
- [Star Rating](#star-rating) - [author name]
- [Audio Manager](#audio-manager) - Ruben
- [Volume Settings](#volume-settings) - [Ruben]
- [UI Sound](#ui-sound) - Ruben
- [Game Data](#game-data) - Eliza
- [Swap Scene](#swap-scene) - [author name]
- [Yokai Data](#yokai-data) - [author name]
- [Combo System](#combo-system) - Kees
- [Illenss Dex](#illness-dex) - Ruben
- [Illness Detail](#illness-detail) - Ruben
- [Illness Data](#illness-data) - Ruben
- [Illness Panel Animation](#illness-panel-animation) - Ruben
- [Illness Dex Navigation](#illness-dex-navigation) - Ruben

---

# Grid

# Grid Generation
> Written by Eliza

Grid Generation is responsible for building the entire game board at the start of a level. It creates a 2D grid of medicine tiles at the correct world positions, making sure no matches exist on the board when the game begins. It also handles spawning individual tiles during gameplay, which is used by the cascade system when new tiles need to fill empty slots after a match.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `GetWorldPosition(int, int)` | `Vector3` | Converts a grid column and row index into a world position using the cell size and grid origin. |
| + `SpawnTile(int, int, Vector3?)` | `void` | Spawns a single tile at the given column and row. If a buffer position is provided the tile starts there and is hidden until it animates into place. |
| + `CheckTileMatch(int, int)` | `void` | Checks the tiles to the left and below the given position and removes any type that would create an immediate match from the pool of available types. |
| + `GetMedicineAt(int, int)` | `GameObject` | Returns the tile at the given grid coordinates, or null if the position is out of bounds. |
| - `SetUpGrid()` | `void` | Loops through every column and row, checks for potential matches, and spawns a tile at each position to build the full starting grid. |

## Source
More info about [Grid Generation](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Grid/GridGeneration.cs).

---

# Grid Tile Swapping
> Written by Eliza & Kees

When the player selects two adjacent tiles, Grid Tile Swapping handles the swap between them. It moves both tiles to each other's positions in both world space and the grid array, then checks if either tile is now part of a valid match. If neither tile creates a match, the swap is immediately reverted, making it as if nothing happened.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `SwapTiles(Vector2Int, Vector2Int)` | `void` | Takes the grid positions of two tiles, performs the swap, checks both tiles for matches, and reverts the swap if neither tile matched. |
| - `PerformSwap(GameObject, GameObject, Vector2Int, Vector2Int)` | `void` | Moves both tiles to each other's world position, updates their positions in the grid array, and updates their stored grid coordinates. |

## Source
More info about [Grid Tile Swapping](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Grid/GridTileSwapping.cs).

---

# Grid Cascade
> Written by Kees

When a match is made and tiles are destroyed, the Grid Cascade handles everything that happens next. It shifts existing tiles down to fill the gaps, spawns new tiles at the top of each column to replace the missing ones, animates all falling tiles simultaneously, and then checks if the newly placed tiles created any new matches. If they did, the whole process repeats until no more matches are found. Player input is blocked during the entire cascade to prevent interactions while tiles are still moving.

<img width="800" height="403" alt="GridCascade" src="https://github.com/user-attachments/assets/f94f904b-a45b-49e1-988c-ab1f4a767702" />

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

---

# Medicine

# Medicine Match
> Written by [author name]

Medicine Match is the core gameplay script that handles everything related to matching tiles. When a player swaps two tiles or a cascade lands new tiles, Medicine Match checks whether a valid match of 3 or more exists. If a match is found it calculates the points earned, updates the score, destroys the matched tiles and triggers a cascade. It also manages the combo system, tracking how quickly the player makes consecutive matches and applying a multiplier to the points accordingly.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `CheckForMatches(GameObject, bool)` | `bool` | Checks if the given tile is part of a match of 3 or more. The bool indicates whether the match was made by the player or a cascade. Returns true if a match was found. |
| - `HandleCombo()` | `void` | Tracks player matches to build the combo multiplier. The first match starts the timer. Each subsequent match within the window increments the multiplier up to x5. |
| - `ComboTimerRoutine()` | `IEnumerator` | Counts down the combo window. Pauses while cascades are animating. Calls ResetCombo when it expires. |
| - `ResetCombo()` | `void` | Resets the combo multiplier back to x1 and clears all combo state. |
| - `CalculatePoints(HashSet\<MedicineData\>, MedicineData)` | `int` | Returns the points for a match multiplied by the current combo multiplier. Cascades inherit whatever multiplier is active when they trigger. |
| - `DecreaseMoves()` | `void` | Decrements the player's remaining moves by one, floored at zero. |
| - `UpdateScoreForType(MedicineType, int)` | `void` | Adds the scored points to the correct medicine type score bucket in GameData. |
| - `MatchDestroy(HashSet\<MedicineData\>)` | `void` | Destroys all matched tiles and triggers the cascade. |
| - `GetLineMatches(MedicineData, MedicineType, bool)` | `HashSet\<MedicineData\>` | Collects all tiles in a horizontal or vertical line that match the target type. |
| - `GetNeighbours(Transform)` | `List\<MedicineData\>` | Returns all valid neighbouring tiles of the given tile. |
| - `TryAddNeighbour(int, int, List\<MedicineData\>)` | `void` | Attempts to add the tile at the given grid coordinates to the neighbours list. |
| - `IsValid(int, int)` | `bool` | Checks whether the given grid coordinates are within bounds. |

## Source
More info about [Medicine Match](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Medicine/MedicineMatch.cs).

---

# Medicine Data
> Written by [author name]

Medicine Data is a component attached to every tile in the game. It stores the tile's medicine type, its point value, and the sprites used to visually represent each type. When a tile is spawned its type is assigned and Medicine Data sets the correct sprite accordingly.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `SetMedicineColor()` | `void` | Sets the tile's sprite based on its assigned medicine type using a switch statement across all five medicine types. |

## Source
More info about [Medicine Data](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Medicine/MedicineData.cs).

---

# Medicine Select
> Written by [author name]

Medicine Select handles player input for individual tiles. When a player taps a tile it becomes selected and scales up slightly to give visual feedback. If the player then taps an adjacent tile the two are swapped. If the player taps the same tile again it deselects. If the player taps a non-adjacent tile the selection moves to the new tile instead. Input is blocked entirely while tiles are animating.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `Select()` | `void` | Marks this tile as the currently selected tile in GameData and scales it up to give visual feedback. |
| + `Unselect()` | `void` | Clears the selected tile from GameData and restores the tile to its original scale. |
| - `OnMouseDown()` | `void` | Handles all tap logic: blocks input during animation, selects or deselects the tile, and triggers a swap when an adjacent tile is tapped. |

## Source
More info about [Medicine Select](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Medicine/MedicineSelect.cs).

---

# Medicine Type
> Written by [author name]

Description to be added.

## Source
More info about [Medicine Type](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Medicine/MedicineType.cs).

---

# UI

# Level Button Animation
> Written by [Ruben]

Description to be added to everything and gif

## Usage

| Methods | Return | Description |
|---|---|---|
| - `OnDestroy()` | `void` | Description |
| - `RegisterHoverListeners()` | `void` | Description |
| - `GetOrAddEventTrigger(Button button)` | `EventTrigger` | Description |
| - `AddHoverEntry(EventTrigger trigger, Button button)` | `void` | Description |
| - `OnButtonHovered(Button button)()` | `void` | Description |
| - `PlayUnlockedAnimation(RectTransform rectTransform)` | `void` | Description |
| - `PlayLockedAnimation(RectTransform rectTransform)` | `void` | Description |


## Source
More info about [Level Button Animation](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/LevelButtonAnimation.cs).

---

# Game UI
> Written by [author name]

Description to be added.

## Usage

| Methods | Return | Description |
|---|---|---|
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |

## Source
More info about [Game UI](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/GameUI.cs).

---

# Level Menu
> Written by Sepp

Description to be added.

## Usage

| Methods | Return | Description |
|---|---|---|
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |

## Source
More info about [Level Menu](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/LevelMenu.cs).

---

# Main Menu
> Written by [Ruben]

Description to be added to everything and gif (rename script)

## Usage

| Methods | Return | Description |
|---|---|---|
| `QuitGame()` | `void` | Description |

## Source
More info about [Main Menu](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/MainMenu.cs).

---

# Main Menu Animation
> Written by [Ruben]

Description to be added to everything plus gif

## Usage

| Methods | Return | Description |
|---|---|---|
| - `AnimateButtonsIn()` | `async void` | Description |
| - ` SetButtonsOffScreen()` | `void` | Description |
| - ` DropButtonsIn()` | `async Task` | Description |

## Source
More info about [Main Menu Animation](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/MainMenuAnimation.cs).

---

# New Level UI
> Written by [author name]

Description to be added.

## Usage

| Methods | Return | Description |
|---|---|---|
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |

## Source
More info about [New Level UI](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/NewLevelUI.cs).

---

# Pause Menu
> Written by [Ruben]

Description to be added to everything and gif

## Usage

| Methods | Return | Description |
|---|---|---|
| + `Pause()` | `void` | Description |
| + `Resume()` | `async void` | Description |
| + `Home()` | `void` | Description |
| + `Restart()` | `void` | Description |

## Source
More info about [Pause Menu](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/PauseMenu.cs).

---

# Pause Menu Animation
> Written by [Ruben]

Description to be added to everything and gif (Needs to be added to main can't link it now)

## Usage

| Methods | Return | Description |
|---|---|---|
| + `PlayIntro()` | `void` | Description |
| + `PlayOutro()` | `async task` | Description |
| - `FadeOverlay(float targetAlpha)` | `void` | Description |
| - `SlidePanel(float targetY)` | `void` | Description |

## Source
More info about [Pause Menu Animation](). <!-- Add later to main -->
 
---

# Star Rating
> Written by [author name]

Description to be added.

## Usage

| Methods | Return | Description |
|---|---|---|
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |

## Source
More info about [Star Rating](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/StarRating.cs).

---

# Audio

# Audio Manager
> Written by Ruben

Description to be added to everything and gif

## Usage

| Methods | Return | Description |
|---|---|---|
| - `SetupSingleton()` | `void` | Description |
| - `PlayMusic()` | `void` | Description |
| + `PlaySFX(AudioClip clip)` | `void` | Description |
| + `PlayLockedSFX()` | `void` | Description |

## Source
More info about [Audio Manager](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Audio/AudioManager.cs).

---

# Volume Settings
> Written by [author name]

Description to be added to everything and gif

## Usage

| Methods | Return | Description |
|---|---|---|
| - `LoadVolumeNextFrame()` | `IEnumerator` | Description |
| - `LoadVolume()` | `void` | Description |
| + `SetMusicVolume()` | `void` | Description |
| + `SetSFXVolume()` | `void` | Description |
| - `ApplyVolume(string mixerParam, float volume)` | `void` | Description |
| - `SaveVolume(string key, float volume)` | `void` | Description |


## Source
More info about [Volume Settings](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Audio/VolumeSettings.cs).

---

# UI Sound
> Written by [Ruben]

Description to be added to everything and gif

## Usage

| Methods | Return | Description |
|---|---|---|
| + `PlayButtonSound()` | `void` | Description |
| + `SetLocked(bool isLocked)` | `void` | Description |

## Source
More info about [UI Sound](). <!-- isn't pushed to main yet -->

---

# Game Data
> Written by Eliza

Description to be added.

## Usage

| Methods | Return | Description |
|---|---|---|
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |

## Source
More info about [Game Data](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/GameplayScripts/GameData.cs).

---

# Swap Scene
> Written by [author name]

Description to be added.

## Usage

| Methods | Return | Description |
|---|---|---|
| `Name of Method()` | `Return value` | Description |
| `Name of Method()` | `Return value` | Description |

## Source
More info about [Swap Scene](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/SwapScene.cs).

---

# Yokai Data
> Written by [author name]

Description to be added.

## Source
More info about [Yokai Data](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/YokaiData.cs).

---

# Combo System
> Written by Kees

When the player makes a successful match of 3 or more tiles, they earn points. If they make a second match within the combo time window, a multiplier kicks in and increases the points earned. Each additional match within the window increases the multiplier further, capped at x5. Cascading matches (chain reactions caused by tiles falling) do not increase the combo counter but do inherit the current multiplier. When the timer expires without a new player match, the multiplier resets to x1.

## Usage

### MedicineMatch

| Methods | Return | Description |
|---|---|---|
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
|---|---|---|
| + `UpdateUI()` | `void` | Updates all UI elements to reflect the current GameData state, including the combo display. |
| - `UpdateComboDisplay()` | `void` | Shows the combo multiplier text and starts the DOTween fade out sequence when a combo is active. Hides the text when no combo is active. |
| - `ResetComboText()` | `void` | Hides the combo text immediately and kills any active fade tween. |

## Source

- [MedicineMatch.cs](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Medicine/MedicineMatch.cs)
- [GameUI.cs](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/GameUI.cs)

---

# Illness Dex
> Written by Ruben

Description to be added.

## Usage

| Methods | Return | Description |
|---|---|---|
| - `SetupIllnessButtons()` | `void` | Description |
| - `SetupButton(Button button, IllnessData data, int index)` | `void` | Description |
| - `SetButtonUnlocked(Button button, int index)` | `void` | Description |
| - `SetButtonLocked(Button button)` | `void` | Description |
| - `OnIllnessButtonClicked(int index)` | `void` | Description |


## Source
More info about [Illness Dex](). <!-- needs to be pushed to main -->

---

# Illness Detail
> Written by Ruben

Description to be added to everything and gif

## Usage

| Methods | Return | Description |
|---|---|---|
| + `ShowDetail(IllnessData data)` | `void` | Description |
| - `PopulatePanel(IllnessData data)` | `void` | Description |


## Source
More info about [Illness Detail](). <!-- needs to be pushed to main -->

---

# Illness Data
> Written by Ruben

Description to be added to explain how DetailPanel and IllnessDexPanel use this

## Usage

<details>
<summary>Illness Detail</summary>

Illness Detail usage

![Schermafbeelding](https://github.com/user-attachments/assets/96502039-5970-47c7-96a2-f3e568983170)

</details>


## Source
[Illness Detail]() <!-- needs to be pushed to main -->

---

# Panel Slide Animation
> Written by Ruben

Description to be added to everything and gif

## Usage

| Methods | Return | Description |
|---|---|---|
| - `HidePanelInstant()` | `void` | Description |
| + `ShowPanel()` | `void` | Description |
| + `HidePanel()` | ` async void` | Description |


## Source
More info about [Panel Slide Animation](). <!-- needs to be pushed to main -->

---

# Illness Dex Navigation
> Written by Ruben

Description to be added to everything and gif

## Usage

| Methods | Return | Description |
|---|---|---|
| - `HideContainer()` | `void` | Description |
| - `ShowContainer()` | `void` | Description |
| + `OpenDex()` | `void` | Description |
| + `OpenDetail()` | `void` | Description |
| + `OnBackButtonClicked()` | `void` | Description |
| - `ReturnToDex()` | `void` | Description |
| - `CloseDex()` | `void` | Description |

## Panel State

<details>
<summary>Illness Detail</summary>

Illness Detail usage

![Schermafbeelding]("https://github.com/user-attachments/assets/b36d22ce-ed8f-443e-8190-40f37ee8d70e")

</details>

## Source
More info about [Illness Dex Navigation](). <!-- needs to be pushed to main -->

