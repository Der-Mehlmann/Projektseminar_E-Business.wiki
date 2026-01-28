## 2. Style.css Documentation

The `style.css` file defines the visual appearance of **Vampirio.io**, implementing an 8-bit, pixel-art aesthetic. It uses custom fonts, a strict color palette, and CSS flexbox for layout management.

### Theme & Variables

The stylesheet relies on CSS variables to maintain a consistent color scheme and typography throughout the game:

```css
:root {
    --black: #0D0000;
    --brown: #a52a2a;
    --red: #ff0000;
    --white: #F2F2F2;
    --yellow: #ffff00;
    --dark-brown: #5c3317;
    --font-primary: 'Jersey 10', sans-serif;
}
```

### Global Styles

- **Fonts**: Imports `Jersey 10` and `Pixelify Sans` from Google Fonts.
- **Body**: Uses flexbox to center content, applies a dark background (`#333`), and forces `image-rendering: pixelated` to preserve the retro look of sprites.
- **Headings**: `h1` elements are styled with a massive `128px` red font.

### UI Components

#### Buttons (`.btn`)
Interactive elements are designed to look like chunky, physical buttons.
- **Normal State**: Red background, yellow text, and a thick yellow border. Includes a box shadow to create depth.
- **Hover State**: Inverts colors (yellow background, red text) and slightly shifts the button to simulate being pressed (`transform: translate(-2px, -2px)`).

#### Screens (`.screen`)
The single-page application relies on absolute positioning for screens.
- **Default**: Hidden (`display: none`).
- **Active**: Visible (`display: flex`) when the `.active` class is added.
- **Overlays**: Classes like `.overlay-dark` provide a semi-transparent black background with a blur effect (`backdrop-filter: blur(5px)`), used for pause and end-game screens.

### HUD (Heads-Up Display)

The top bar (`.hud-top-panel-flex`) uses a flexbox layout to distribute information evenly across the screen.
- **Structure**: Divided into `left`, `center`, and `right` sections (`.hud-section`), ensuring the game title remains perfectly centered while health and XP bars flank it.
- **Progress Bars**: Custom styles for `#hudHealthProgress` (yellow accent) and `#hudXpProgress` (blue accent).

### Specific View Styles

#### Player Selection (`.slideSelect`)
A carousel-style layout.
- **Items**: `.slideSelect-item` contains the character image (`.slideImage`) and name.
- **Navigation Buttons**: `.slideBtn` allows cycling through available characters.

#### Stats Panel (`.playerStats`)
Used in the "Level Up" and "End Game" screens to show build details.
- **Grid Layout**: `.stats-grid` arranges statistics cards (`.stats-card`) in a 3-column grid.
- **Cards**: Each card features an icon, label, and large value text. Special borders distinguish specific stats (e.g., `.win-border` for wins, `.loss-border` for defeats).

#### Level Up Cards (`.level`)
Displays upgrade options.
- **Images**: Uses SVG backgrounds combined with item icons (`.lvlUpImg`) to create a "card" effect.
- **Layout**: vertically stacked containers with yellow borders and shadows consistent with the button theme.