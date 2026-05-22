# What was the idea?

The idea was to make a match 3 game where you play as a nurse who cures the patients from evil yokai that are terrorizing your patients. You will have to cure the with your trusty giant syringe and along the hospitals best boy Stoffel! 

All the yokai have unique strengths and weaknesses depending on their typing, where red pills will be effective against one yokai they might not be so effective against the next. To beat a yokai you will have to think ahead and plan your moves carefully and keep that combo counter going to deal more damage and be fast enough to beat the evil yokai! Because you do in fact have limited turns and a timer to give you a sense of urgency to show how long the patient has left to be cured before something bad happens to them.

When you manage to beat the yokai you will be able to continue to the next level and if you manage to get 3 stars you will be able to catch the yokai and make use of them against other evil yokai where you can activate your yokai to get a temporay buff against them. The buff will vary to a longer combo counter or to a increase rate of a certain element.


# What we made

We were able to make a nifty 3 match game where you need to plan ahead and keep that combo score high to get the max amount of starts. With a set amount of turns you will be reccomended to think fast and carefully at the same time to get the best out of the game.

Due to how long it took for us to make the match 3 system work, we decided to cut  some features like using the yokai in battle and the type chart system. However we now made a game for moible where you can go through multiple levels and build up your score with the combo counter and keep improving it with how fast you beat the yokai and with the amount of terms left to give it some replayability.

You cannot use the yokai in battle however we you can still get some type of reward for getting 3 stars on a level and see the yokai's you have beaten with a description of what they represent and their name.

# Core Gameplay




# Game Loop

<img width="1998" height="500" alt="image" src="https://github.com/user-attachments/assets/aba8ff44-5d8b-4a75-a921-49df3b7e8ee1" />

--- 

- [Grid Generation](#grid-generation) - Eliza, Sepp & Kees 
- [Grid Tile Swapping](#grid-tile-swapping) - Eliza & Kees
- [Grid Cascade](#grid-cascade) - Kees
- [Medicine Match](#medicine-match) - Eliza, Sepp & Kees
- [Medicine Data](#medicine-data) - Eliza
- [Medicine Select](#medicine-select) - Eliza & Kees
- [Medicine Type](#medicine-type) - Eliza
- [Level Button Animation](#level-button-animation) - Ruben
- [Game UI](#game-ui) - Kees
- [Level Menu](#level-menu) - Sepp
- [Main Menu Animation](#main-menu-animation) - Ruben
- [Pause Menu](#pause-menu) - Ruben & Kees
- [Pause Menu Animation](#pause-menu-animation) - Ruben
- [Star Rating](#star-rating) - Sepp
- [Audio Manager](#audio-manager) - Ruben
- [Volume Settings](#volume-settings) - Ruben & Kees
- [UI Sound](#ui-sound) - Ruben 
- [Game Data](#game-data) - Eliza & Kees
- [Swap Scene](#swap-scene) - Eliza
- [Yokai Data](#yokai-data) - Sepp
- [Combo System](#combo-system) - Kees
- [Illness Dex](#illness-dex) - Ruben
- [Illness Detail](#illness-detail) - Ruben
- [Illness Data](#illness-data) - Ruben
- [Panel Slide Animation](#panel-slide-animation) - Ruben
- [Illness Dex Navigation](#illness-dex-navigation) - Ruben

---

# Grid

# Grid Generation
> Written by Eliza, Sepp and Kees

Grid Generation is responsible for building the entire game board at the start of a level. It creates a 2D grid of medicine tiles at the correct world positions, making sure no matches exist on the board when the game begins. It also handles spawning individual tiles during gameplay, which is used by the cascade system when new tiles need to fill empty slots after a match.

<img height="600" alt="Grid Generation" src="https://github.com/user-attachments/assets/82324fe2-4326-4ea3-9676-4f35ea10069a" />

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

<img height="650" alt="Grid Cascading" src="https://github.com/user-attachments/assets/2124bd9a-9afc-405c-82e6-906c4e9b7c14" />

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
> Written by Eliza, Sepp and Kees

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
> Written by Eliza (with a small add from Kees)

Medicine Data is a component attached to every tile in the game. It stores the tile's medicine type, its point value, and the sprites used to visually represent each type. When a tile is spawned its type is assigned and Medicine Data sets the correct sprite accordingly.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `SetMedicineColor()` | `void` | Sets the tile's sprite based on its assigned medicine type using a switch statement across all five medicine types. |

## Source
More info about [Medicine Data](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Medicine/MedicineData.cs).

---

# Medicine Select
> Written by Eliza and Kees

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
> Written by Eliza

Description to be added.

## Source
More info about [Medicine Type](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Medicine/MedicineType.cs).

---

# UI

# Level Button Animation
> Written by Ruben

Level Button Animation handles the hover animation of the Level Buttons. It makes use of DOTween and plays a punch animation on unlocked buttons,
it adds a shake rotation animation on locked Level Buttons. It waits until the animation is fully played out before starting the next one.

<img src="https://github.com/user-attachments/assets/a7276942-a902-4078-9036-54632eb07a02" width="250" />

>

| Methods | Return | Description |
|---|---|---|
| - `OnDestroy()` | `void` | Kills all active tweens when the GameObject is destroyed, to prevent OnComplete callbacks firing on destroyed objects. |
| - `RegisterHoverListeners()` | `void` | Loops through all level buttons and adds a PointEnter EvenTrigger to each one |
| - `GetOrAddEventTrigger(Button button)` | `EventTrigger` | Returns the EventTrigger on a button, adding one if it doesn't exist |
| - `AddHoverEntry(EventTrigger trigger, Button button)` | `void` | Adds a PointEnter entry to the EventTrigger that fires OnButtonHovered |
| - `OnButtonHovered(Button button)()` | `void` | Plays when the player hovers over a button. Checks if it the button is locked and plays the correct animation. Ignores the animation if it is already animating |
| - `PlayUnlockedAnimation(RectTransform rectTransform)` | `void` | Gives the button a punch animation |
| - `PlayLockedAnimation(RectTransform rectTransform)` | `void` | Gives the button a shake rotation animation |


## Source
More info about [Level Button Animation](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/feature/level-progression/Assets/Scripts/UI/LevelButtonAnimation.cs).

---

# Game UI
> Written by Kees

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

# Main Menu Animation
> Written by Ruben

Makes the buttons for Main Menu move off screen and then makes them fall one by one with a delay for each button dropped 



## Usage

| Methods | Return | Description |
|---|---|---|
| - `AnimateButtonsIn()` | `async void` | Moves all buttons off screen instantly, then drops them in one by one  |
| - ` SetButtonsOffScreen()` | `void` | Move all the buttons to the start screen before animating |
| - ` DropButtonsIn()` | `async Task` | Drops each buttons down with a stagger to let the animation play out |

## Source
[Main Menu Animation](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/MainMenuAnimation.cs).
[Quit Game](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/MainMenu.cs).

>
Written by Eliza [Swap Scene](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/develop/Assets/Scripts/GameplayScripts/SwapScene.cs)

---

# Pause Menu
> Written by Ruben and Kees

Pauses the game when you click on it. You can either resume time, go to the Main Menu or restart the level.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `Pause()` | `void` | Activates the pause menu, stops time and plays the intro animation |
| + `Resume()` | `async void` | Plays the outro animation and resumes time |
| + `Home()` | `void` | restores time and loads in the main menu scene |
| + `Restart()` | `void` | restores time and reloads the current scene |

## Source
More info about [Pause Menu](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/UI/PauseMenu.cs).

---

# Pause Menu Animation
> Written by Ruben

Handles the fade overlay opacity and handles the Slide in animation of Pause Menu when you click on it while awaiting the animations completion.  
(Needs to be added to main can't link it now)

## Usage

| Methods | Return | Description |
|---|---|---|
| + `PlayIntro()` | `void` | Fades the overlay in and slides the pause panel into view. |
| + `PlayOutro()` | `async task` | Fades the overlay out and slides the Pause Menu away, Awaits Resume() so that the animation can finish. |
| - `FadeOverlay(float targetAlpha)` | `void` | Fades the overlay to dark with the right alpha. |
| - `SlidePanel(float targetY)` | `` | Slides the Pause Menu to the target position and returns a task so it awaits the animation to finish. |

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

Assigns and plays all the Music and SFX sources across all scenes and ensures there is only one Audio Manager at a time.

## Usage

| Methods | Return | Description |
|---|---|---|
| - `SetupSingleton()` | `void` | Ensures only one Audio Manager exists across all scenes. DontDestroyOnLoad keeps it alive in all scenes and if there is a duplicate it will get destroyed.  |
| - `PlayMusic()` | `void` | Assigns and plays the background music clip. |
| + `PlaySFX(AudioClip clip)` | `void` | Plays any given SFX clip once through the SFX audio source. |
| + `PlayLockedSFX()` | `void` | Plays a universal sound effect for locked buttons |

## Source
More info about [Audio Manager](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Audio/AudioManager.cs).

---

# Volume Settings
> Written by Ruben and Kees

Checks for PlayerPrefs and applies them to the Music and SFX sliders along with the Audio Mixer, it will default to base volume if there aren't any PlayerPrefs. 

## Usage

| Methods | Return | Description |
|---|---|---|
| - `LoadVolumeNextFrame()` | `IEnumerator` | Wait one frame before applying volume to the Audio Mixer so it can be initialized correctly. |
| - `LoadVolume()` | `void` | Loads saved volume values from PlayerPrefs and applies them to both sliders and the mixer. Defaults to 1 if not saved yet. |
| + `SetMusicVolume()` | `void` | Called by the music slider OnValueChanged event in the Inspector. |
| + `SetSFXVolume()` | `void` | Called by the SFX slider OnValueChanged event in the Inspector. |
| - `ApplyVolume(string mixerParam, float volume)` | `void` | Converts a linear slider value to logarithmic decibels and applies it to the given Audio Mixer parameter. |
| - `SaveVolume(string key, float volume)` | `void` | Saves a volume value to PlayerPrefs under the given key. |


## Source
More info about [Volume Settings](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/Audio/VolumeSettings.cs).

---

# UI Sound
> Written by Ruben

Plays the given SFX sound effect for locked and unlocked buttons. Can be attached to any button.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `PlayButtonSound()` | `void` | Plays the locked or the unlocked SFX based on its availability. Can be accessed to OnClick in Inspector  |
| + `SetLocked(bool isLocked)` | `void` | Updates the locked state from other scripts |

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

# Yokai Data
> Written by Sepp

Description to be added.

## Source
More info about [Yokai Data](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/main/Assets/Scripts/YokaiData.cs).

---

# Combo System
> Written by Kees

When the player makes a successful match of 3 or more tiles, they earn points. If they make a second match within the combo time window, a multiplier kicks in and increases the points earned. Each additional match within the window increases the multiplier further, capped at x5. Cascading matches (chain reactions caused by tiles falling) do not increase the combo counter but do inherit the current multiplier. When the timer expires without a new player match, the multiplier resets to x1.

<img width="1223" height="936" alt="Combo System" src="https://github.com/user-attachments/assets/85e25a55-5a2f-4b9b-8f34-20c70d1631ab" />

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

Loops through all the buttons inside the Illness Dex and assigns the either the locked or unlocked sprites to each button based on their availability 

<img width="200" src="https://github.com/user-attachments/assets/8a7ea864-5716-476f-b747-70a5e95415c5" />


## Usage

| Methods | Return | Description |
|---|---|---|
| - `SetupIllnessButtons()` | `void` | Loops through all illness buttons and sets up their sprite and click behaviour based on whether they are unlocked. |
| - `SetupButton(Button button, IllnessData data, int index)` | `void` | Assigns the correct sprites to the button image and registers the click listener. Locked buttons are greyed out to show that they are not available |
| - `SetButtonUnlocked(Button button, int index)` | `void` | Enables the button and restores color tint transition and adds the click listener. |
| - `SetButtonLocked(Button button)` | `void` | Disables the button interaction and removes the color tint transition |
| - `OnIllnessButtonClicked(int index)` | `void` | Called when an unlocked illness button is clicked. Passes the illness data to the detail panel and tells navigation to switch panels. |


## Source
More info about [Illness Dex](). <!-- needs to be pushed to main -->

---

# Illness Detail
> Written by Ruben

Fills in the Detail Panel with the given Illness Data and assigns the correct UI elements.

## Usage

| Methods | Return | Description |
|---|---|---|
| + `ShowDetail(IllnessData data)` | `void` | Populates the Detail Panel with the given Illness Data. |
| - `PopulatePanel(IllnessData data)` | `void` | Fills the panel UI elements with the illness name, description and colored sprite. |


## Source
More info about [Illness Detail](). <!-- needs to be pushed to main -->

---

# Illness Data
> Written by Ruben

Stores all the data for the Illness Dex and gives and makes it accessible for other scripts to use 

## Usage

<details>
<summary>Illness Data</summary>

Illness Data holds all the information that the Detail Panel uses

![Schermafbeelding](https://github.com/user-attachments/assets/96502039-5970-47c7-96a2-f3e568983170)

</details>


## Source
[Illness Data](https://github.com/Wispyru/MagicalDoctorPrettyClinic/blob/develop/Assets/Scripts/UI/IllnessData.cs) 

---

# Panel Slide Animation
> Written by Ruben

Handels the slide in animation for the Detail Panel and Dex Panel, makes it so you can alternate between panels easily

## Usage

| Methods | Return | Description |
|---|---|---|
| - `HidePanelInstant()` | `void` | Snaps the panel off screen instantly on startup without animation. |
| + `ShowPanel()` | `void` | Activates the panel and slides it into view. |
| + `HidePanel()` | ` async void` |  Slides the panel off screen and deactivates it once finished. |


## Source
More info about [Panel Slide Animation](). <!-- needs to be pushed to main -->

---

# Illness Dex Navigation
> Written by Ruben

Illness Dex Navigation manages the order in which the Panel Slide Animations occur and interact with each other. At the start of the game makes the panels invisible but keeps them initialized for easier use.

## Usage

| Methods | Return | Description |
|---|---|---|
| - `HideContainer()` | `void` | Makes the entire Illness Dex invisible and unclickable without deactivating the GameObject so all scripts stay initialized. |
| - `ShowContainer()` | `void` | Makes the entire Illness Dex visible and interactable. |
| + `OpenDex()` | `void` | Opens the illness dex and is called by the Illness Dex Button via Unity Events. |
| + `OpenDetail()` | `void` | Opens the Detail Panel and hides the Dex Panel simultaneously. Called by IllnessDex when one of the yokai's buttons is clicked. |
| + `OnBackButtonClicked()` | `void` | Single back button handler that checks the current state and navigates to the correct previous screen. |
| - `ReturnToDex()` | `void` | Hides the Detail Panel and shows the Dex Panel simultaneously. |
| - `CloseDex()` | `void` | Hides the dex panel and makes the entire container invisible again. |

## Panel State

<details>
<summary>Panel State</summary>

Panel State usage

![Schermafbeelding](https://github.com/user-attachments/assets/4df3e7e8-825c-424e-87e4-961944f0f04b)
</details>

## Source
More info about [Illness Dex Navigation](). <!-- needs to be pushed to main -->

