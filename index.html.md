# Index.html Documentation

The `index.html` file serves as the entry point for the **Vampirio.io** browser game. It acts as the container for the single-page application (SPA), structuring the game's interface including menus, HUDs, overlays, and the game canvas itself.

## File Structure Overview

The file uses a standard HTML5 structure and imports the following resources:
- **CSS**: `./Code/cssFiles/style.css` (Main stylesheet)
- **JavaScript**: `./Code/javaScriptFiles/game.js` (Loaded as a module with `defer`)

## Screens

The application is divided into several `<section>` elements, each representing a specific screen state. These are shown or hidden dynamically via JavaScript interactions.

### 1. Game Screen (`#gameScreen`)
The core gameplay interface.
- **HUD (Heads-Up Display)**:
  - **Time**: Displays current survival time (`#hudTime`).
  - **Health**: A progress bar (`#hudHealthProgress`).
  - **XP**: A progress bar (`#hudXpProgress`) and numeric counter (`#hudXP`).
  - **Title**: Displays "VAMPIRIO.IO".
- **Canvas**: A `<canvas id="game">` element where the game logic renders graphics.

### 2. Start Screen (`#startScreen`)
The initial landing page.
- **Main Menu**:
  - **Start Game**: Triggers `Game.chooseMap()`.
  - **Settings**: Opens the configuration menu (`Game.settings()`).
  - **Select Player**: Opens the character selection screen (`Game.selectPlayerScreen()`).
- **Additional Controls**:
  - **Stats Button**: Top-left icon to view global statistics.
  - **External Links**: Bottom-left icons linking to the GitHub repository and Wiki.

### 3. Map Selection Screen (`#mapScreen`)
Allows the player to choose the environment before starting.
- **Jungle**: Starts the game in the Jungle map.
- **Coming Soon**: Placeholder for future maps.
- **Back**: Returns to the Start Screen.

### 4. Settings Screen (`#settingsScreen`)
Global configuration menu accessible from the start screen.
- **Sound Settings**: Sliders for Sound Effects and Music volume.
- **Test Settings** (Hidden by default): Developer controls for Health, XP, Shooting toggles, and Invincibility (`#testCaseSettings1`, `#testCaseSettings2`).
- **Navigation**: Save and Back buttons.

### 5. In-Game Settings Screen (`#inGameSettingsScreen`)
A modified settings menu accessible while the game is paused.
- Allows adjustment of Music and Sound Effects volume without leaving the game session.

### 6. Player Select Screen (`#playerSelectScreen`)
A carousel interface for choosing a character.
- **Navigation**: Left/Right arrows to cycle through characters.
- **Characters**: Displays character images and names (Player 1 through Player 6).
- **Unlock Logic**: Player 6 is locked by default, requiring a "Game Win" to unlock.

### 7. Pause Screen (`#pauseScreen`)
An overlay appearing when the game is paused.
- **Resume**: Continues gameplay.
- **Settings**: Opens the In-Game Settings overlay.
- **Main Menu**: Aborts the current run and returns home.

### 8. Level Up Screen (`#lvlScreen`)
Appears when the player gains enough XP.
- **Selection**: Displays 3 random upgrade options with images.
- **Show Applied**: Button to view currently equipped items.

### 9. Player Stats Screen (`#playerStatsScreen`)
Displays details about the current run's build.
- **Equipments**: Shows currently equipped passive items.
- **Weapons**: Shows currently equipped weapons and their levels.

### 10. Global Statistics Screen (`#statsScreen`)
Tracks persistent player data stored in local storage.
- **Metrics**: Total Time, Total XP, Total Kills, Wins, and Defeats.
- **Controls**: Option to "Reset Stats".

### 11. End Screens
- **Defeat Screen (`#defeatScreen`)**: Shown when health reaches zero.
- **Win Screen (`#winScreen`)**: Shown when survival conditions are met.
- **Summary**: Both screens display Time Survived, Total XP, and Kill Count for that specific run, along with "Retry" and "Start Menu" buttons.

## Key Dependencies
- **Style Classes**: The UI relies heavily on classes like `screen`, `btn`, `overlay-dark`, `hud-item`, and `stats-card` defined in `style.css`.
- **Game Logic**: The HTML elements trigger functions on a global `Game` object (e.g., `Game.start()`, `Game.home()`, `Game.playButtonSound()`).