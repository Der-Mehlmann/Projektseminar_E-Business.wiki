# Style — CSS / Visual Design Dokumentation

Diese Seite beschreibt den Stil-/CSS‑Teil des Projekts: empfohlene Dateistruktur, CSS‑Variablen/Theming, Layout‑Patterns für HUD und Canvas, Performance‑Tipps (Animation & Rendering), Accessibility‑Hinweise und Beispiel‑Styles für die wichtigsten HUD‑Elemente (Health/XP, Waffen‑Icons, Level‑Up Buttons).

Ziel: ein konsistentes, wartbares Styling, das mit der vorhandenen HTML‑Struktur (Canvas + HUD) zusammenarbeitet und leicht erweiterbar ist.

---

## 1. Wo Styles liegen (Empfehlung)

Wenn das Projekt noch keine klare Struktur hat, empfehle ich:

- css/
  - css/main.css            — Core Styles (Reset, Layout, Variablen)
  - css/hud.css             — HUD / overlay styles (Health, XP, icons)
  - css/controls.css        — Buttons, forms, modal (LevelUp UI)
  - css/animations.css      — Übergänge, Animationen (optional)
  - css/debug.css           — Dev-only styles (Grid overlays, debug info)

Wenn ein Preprocessor benutzt wird: scss/ mit partials (_variables.scss, _hud.scss, ...).

---

## 2. CSS‑Architektur / Namensgebung

- Benutze BEM‑ähnliche Klassennamen für HUD/UI (z. B. `.hud`, `.hud__health`, `.weapon-slot--active`).
- Trenne Layout (Grid/Flex) von Visuals (Farben, Schatten).
- Isoliere Canvas‑Container vom HUD (z. B. `.game-canvas-wrapper` vs `.hud-overlay`), damit Canvas‑Resizing keine HUD‑Positionen beeinflusst.

Beispiel-Konventionen:
- Komponenten: `.hud`, `.hud__bar`, `.lvl-up`, `.weapon-slot`
- Modifier: `.weapon-slot--equipped`, `.btn--primary`, `.hud__bar--low`

---

## 3. CSS‑Variablen / Theme

Definiere zentrale Variablen (Farben, Sizes, Schatten) am Anfang:

```css
:root{
  --bg: #0f1720;
  --panel-bg: rgba(0,0,0,0.6);
  --accent: #00d1ff;
  --danger: #ff4d4f;
  --success: #5cd65c;
  --hud-padding: 8px;
  --hud-gap: 10px;
  --font-ui: "Inter", system-ui, sans-serif;
  --shadow-strong: 0 6px 18px rgba(0,0,0,0.6);
}
```

Vorteile:
- Einfaches Theming (Dark/Light), Farbanpassung zentral.
- Responsive Größen via `clamp()` möglich.

---

## 4. Layout: Canvas + HUD

Grundstruktur (HTML‑Skizze):

- `.game-root`
  - `.game-canvas-wrapper` (Canvas)
  - `.hud-overlay` (position: absolute; pointer-events: none für non-interactives)
    - `.hud` (Health/XP)
    - `.weapons` (Icons, Buttons)
    - `.lvl-up-panel` (Modal mit Buttons — pointer-events: auto)

Wichtig:
- Setze `.game-root` position: relative; `.hud-overlay` position: absolute; top/left 0; width/height 100% — so bleibt HUD über Canvas.
- Interactive Elemente (Buttons) benötigen `pointer-events: auto` und müssen sichtbar über dem Canvas liegen.

Beispiel (minimal):
```css
.game-root { position: relative; width: 100%; height: 100%; overflow: hidden; }
.game-canvas-wrapper { width: 100%; height: 100%; }
.hud-overlay { position: absolute; inset: 0; pointer-events: none; font-family: var(--font-ui); }
.hud { position: absolute; left: 12px; top: 12px; pointer-events: auto; }
.weapon-bar { position: absolute; right: 12px; bottom: 12px; display:flex; gap:8px; pointer-events: auto; }
.lvl-up-panel { position: absolute; left:50%; top:50%; transform: translate(-50%,-50%); pointer-events:auto; }
```

---

## 5. HUD Komponenten (Beispiele)

Health / XP Bars (nutze `<progress>` oder custom divs):

Beispiel CSS:
```css
.hud__bar {
  width: 220px;
  height: 18px;
  background: rgba(255,255,255,0.08);
  border-radius: 10px;
  box-shadow: var(--shadow-strong);
  overflow: hidden;
}
.hud__bar-inner {
  height:100%;
  background: linear-gradient(90deg,var(--accent),#7be0ff);
  width: 50%; /* via inline style oder JS gesetzt */
  transition: width 200ms linear;
}
.hud__label { font-size: 12px; color: #e6eef1; margin-bottom:4px; }
```

Waffen‑Icons:
```css
.weapon-slot { width:56px; height:56px; border-radius:8px; background:var(--panel-bg); display:flex; align-items:center; justify-content:center; }
.weapon-slot img { width:40px; height:40px; object-fit:contain; }
.weapon-slot--active { box-shadow: 0 0 12px var(--accent); transform: translateY(-2px); transition: all 150ms ease; }
```

Level‑Up Buttons (Modal):
```css
.lvl-up { display:flex; gap:16px; background: rgba(0,0,0,0.8); padding:20px; border-radius:12px; }
.lvl-up button { pointer-events:auto; background:var(--panel-bg); color:#fff; border: none; padding:12px; border-radius:8px; cursor:pointer; }
.lvl-up button:hover { box-shadow: 0 6px 18px rgba(0,0,0,0.6); transform: translateY(-2px); }
```

---

## 6. Retina / HiDPI & Canvas

Canvas sollte auf HiDPI skaliert werden, sonst wirken Sprites unscharf:

JS‑Pattern (pseudo):
```javascript
const ratio = window.devicePixelRatio || 1;
canvas.width = cssWidth * ratio;
canvas.height = cssHeight * ratio;
ctx.scale(ratio, ratio);
```

Stelle sicher, dass HUD‑CSS auf CSS‑Pixel operiert (nicht auf BackingStore-Pixel).

---

## 7. Performance‑Tipps (Rendering & Animation)

- Animations: nutze transform + opacity statt top/left für GPU‑Beschleunigung.
- Keine heavy CSS-Layout-Changes im Spiel‑Loop: aktualisiere nur die CSS‑Eigenschaften, die kein Layout erzwingen.
- Box‑Shadows sparsam verwenden — intensives Blurring kostet.
- Für HUD‑Animationen kurze transitions (<=200ms) verwenden; für wiederholte Effekte `will-change: transform` setzen (sparsam).

Beispiel: Smooth position change
```css
.weapon-slot { transition: transform 160ms cubic-bezier(.2,.9,.2,1), box-shadow 120ms; will-change: transform; }
```

---

## 8. Animationen & Visual Effects (Canvas vs CSS)

- Dynamische Trail‑Effekte, Partikel, große Flächen‑Effekte → Canvas (da performant und direkt von Game gerendert).
- UI‑hover, kleine icon‑glows, modal‑transitions → CSS (einfach und zugänglich).
- Wenn Equipment/Weapon Visuelle Effekte im Canvas rendern (z. B. projectile glow), vermeide redundante CSS Overlays.

---

## 9. Accessibility (A11y)

- Buttons sollten semantische `<button>`-Elemente sein und `aria-label` / `title` besitzen (LvlUp Buttons, Pause, Sound Toggle).
- Progress bars: nutze `<progress>` wenn möglich; ansonsten `role="progressbar"` + `aria-valuenow/aria-valuemax`.
- Farbkombinationen auf ausreichenden Kontrast prüfen (WCAG).

Beispiel für HP Progress:
```html
<progress id="hudHealthProgress" max="100" value="75" aria-label="Health"></progress>
```

---

## 10. Tipps zum Erweitern & Wartung

- Kapsle DOM‑Zugriffe (z. B. `ui.js`) und exportiere Funktionen wie `ui.setWeaponIcon(slot, src)`, `ui.showLevelUp(options)`.
- Halte Styles thematisch getrennt (HUD vs Controls vs Modals).
- Dokumentiere Klassen/IDs in `wiki/HTML.md` (siehe vorheriges Wiki), damit JS/HTML/CSS synchron bleiben.
- Vermeide Inline‑Styles im JS wenn möglich — setze Klassen (z. B. `.weapon-slot--active`) und lasse CSS die Visuals regeln.

---

## 11. Beispiel-Komplette Regeln (small CSS)

Ein kurzes, komplettes Beispiel (kann als `css/hud.css` dienen):

```css
:root{
  --bg: #08121a; --accent: #00d1ff; --panel-bg: rgba(0,0,0,0.6);
}

.game-root { position: relative; width:100%; height:100vh; font-family: Inter, system-ui, sans-serif; }
.hud-overlay { position: absolute; inset: 0; pointer-events: none; }
.hud { position: absolute; left: 12px; top: 12px; pointer-events: auto; display:flex; flex-direction:column; gap:8px; }
.hud__bar { width: 220px; height:18px; background: rgba(255,255,255,0.06); border-radius:10px; overflow:hidden; }
.hud__bar-inner { height:100%; background: linear-gradient(90deg,var(--accent),#7be0ff); width:50%; transition: width 180ms linear;}
.weapon-bar { position: absolute; right: 12px; bottom: 12px; display:flex; gap:10px; pointer-events: auto; }
.weapon-slot { width:56px; height:56px; border-radius:8px; background:var(--panel-bg); display:flex; align-items:center; justify-content:center; transition: transform 150ms, box-shadow 120ms;}
.weapon-slot--active { transform: translateY(-2px); box-shadow: 0 8px 18px rgba(0,0,0,0.6), 0 0 12px var(--accent); }
.lvl-up { position:absolute; left:50%; top:50%; transform:translate(-50%,-50%); display:flex; gap:16px; background: rgba(0,0,0,0.85); padding:18px; border-radius:12px; pointer-events:auto; }
.lvl-up button { background:var(--panel-bg); color:#fff; border:none; padding:12px 16px; border-radius:8px; cursor:pointer; }