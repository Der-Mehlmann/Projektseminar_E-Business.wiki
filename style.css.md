# Frontend Documentation

## 1. Index.html Documentation

The `index.html` file serves as the entry point for the **Vampirio.io** browser game. It structures the game's interface, including the main menu, settings, game HUD (Heads-Up Display), and overlay screens for pausing, winning, or losing the game.

### File Structure Overview

The file uses standard HTML5 structure and imports:
- **CSS**: `./Code/cssFiles/style.css`
- **JavaScript**: `./Code/javaScriptFiles/game.js` (loaded as a module with `defer`)

### Screens

The application is a single-page interface divided into several `<section>` elements, each representing a different screen state. These screens are toggled via JavaScript.

#### 1. Game Screen (`#gameScreen`)
This is the main gameplay area.
- **Canvas**: A `<canvas>` element (`id="game"`) sized 800x800 rendering the game world.
- **HUD**: A top panel displaying:
  - **Time**: Current survival time.
  - **Title**: "VAMPIRIO.IO".
  - **XP**: Current experience points.

#### 2. Start Screen (`#startScreen`)
The initial landing page.
- **Title**: Displays the game title.
- **Controls**:
  - `Start Game`: Triggers `Game.start()`.
  - `Settings`: Triggers `Game.settings()`.

#### 3. Settings Screen (`#settingsScreen`)
Allows configuration of game parameters.
- **Sound Settings**: Volume slider and sound effects toggle.
- **Game Settings**: Game speed slider.
- **Key Settings**: Remap keys for movement (Up, Left, Down, Right). Defaults are WASD.
- **Navigation**: Back button returning to the home screen.

#### 4. Pause Screen (`#pauseScreen`)
An overlay appearing when the game is paused.
- Options to Resume, Open Settings, Return to Main Menu.
- Debug/Dev buttons to manually trigger "Defeat" or "Win" states.

#### 5. End Screens
- **Defeat Screen (`#defeatScreen`)**: Shown when the player dies.
- **Win Screen (`#winScreen`)**: Shown when the player survives the required duration.
- **Stats**: Both screens display a summary of Time Survived, XP Gained, and Kill Count.

### Key Dependencies
- **Style**: Relying on `overlay-dark`, `screen`, `hud-item`, and `btn` classes for theming.
- **Logic**: Heavily relies on a global `Game` object exposed by `game.js` to handle navigation (`Game.start()`, `Game.home()`, etc.).

---

## 2. Style.css Documentation

The `style.css` file defines the visual appearance of **Vampirio.io**, implementing an 8-bit, pixel-art aesthetic. It uses a custom font, a strict color palette, and CSS flexbox for layout management.

### Theme & Variables

The stylesheet relies on CSS variables for consistent theming:

```css
:root {
    --red: #ff0000;
    --yellow: #ffff00;
    --brown: #8b4513;
    --dark-brown: #5c3317;
    --black: #000000;
    --white: #ffffff;
}