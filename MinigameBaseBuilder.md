## Description

The `MinigameBaseBuilder<>` component creates an empty prefab for the minigame.
The prefab contains the given class that derives from `Minigame`.

### SetName(string)
As the name suggests, `SetName()` will set the name of the minigame prefab.

### SetTitle(string, string)
Will set the Title and description localization keys that the minigame will use for the intro, Unnecessary if the [SkipsTitle()](https://github.com/Angry-Jhonny/ThumblysFieldTripsAPI/wiki/MinigameBaseBuilder--#skipstitle) is set.

### SetEnum(string/MinigameName)
The Enum is used for when the minigame will store his high score data.

### SetMusic(string/LoopingSoundObject)
Used for the music that will play in the background when the minigame starts.

### SetEndText(string, string)
Will set the localization keys when you win or lose the minigame (not visible through scoringMode)

### SetWinBonus(int)
By default this value is set to 250, if winning the minigame with no mistakes it will give the bonus.

### SetAudios(SoundObject, SoundObject, SoundObject, SoundObject)
Not necessary, only if you want the start, lose, win or high score baldi lines to be replaced.

### NeedsCursor()
When the minigame will start, the cursor controller will stay.

### SkipsTitle()
Will make that when starting the minigame, the title with the description and high scores is skipped entirely, making the minigame start immediatly.

### SetScoringType(ScoringType)
Sets what type of high score system the game will use, useful if your game is lowest scores or timed.