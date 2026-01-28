# HTML — Modul-Dokumentation

Diese Seite dokumentiert den HTML-/DOM‑Teil des Projekts: Aufbau der Seite, wichtige DOM‑Elemente (HUD, Buttons, Canvas), wie das Spiel mit dem DOM interagiert, typische IDs/Elemente die der JS-Code nutzt, Tipps für Erweiterung und Debugging sowie Beispiele zum Anbinden neuer UI‑Elemente.

Zweck:
- Zentrale HTML-Elemente (Canvas, HUD, Buttons) liefern die Oberfläche und Interaktionspunkte für das Spiel‑Frontend.
- JavaScript (Game, Player, LvlUpFactory, ...) greift direkt per `document.getElementById()` auf diese Elemente zu — deshalb müssen IDs und Struktur stabil bleiben.

---

## Seitenstruktur (high-level)

Typische Struktur der Seite:

- Kopfbereich / Menü (optional): Einstellungen, Sound‑Toggle, Start/Reset‑Buttons
- Haupt-Canvas: Renderfläche für Map, Player, Gegner, Projektile, Minimap
- HUD / Overlay: Health/XP‑Bars, Waffen/Equipment Icons, Level‑Up Buttons, Statusanzeigen
- Debug / Dev-UI (optional): kleine Controlls zum Testen (z. B. spawn, Godmode)
- Scripts: Einbindung der Game‑Scripts (game.js, map.js, player.js, weapons/…, projectiles/…)
- Assets: Pfade zu Graphics/, Sounds/, maps/

Die exakte HTML-Datei enthält die Canvas-Elemente, HUD-Elemente (z. B. `<img>`, `<progress>`, `<button>`) und Buttons, die per ID von der Game-Logik referenziert werden.

---

## Wichtige DOM‑Elemente / IDs (vom Code genutzt)

Der JavaScript‑Code referenziert mehrere IDs direkt. Beim Refactoring oder Ersetzen der HTML‑Elemente muss sichergestellt werden, dass diese IDs weiterhin vorhanden sind oder der JS‑Code angepasst wird.

Häufig verwendete IDs (nicht vollständig, aber aus dem Code sichtbar):

- HUD / Status
  - `hudHealthProgress` — Health‑Progress (z. B. `<progress>` oder `<div>` für HP)
  - `hudXpProgress` — XP‑Progress / Füllstand
- Level‑Up UI (LvlUpFactory)
  - `lvl1Button`, `lvl2Button`, `lvl3Button` — Buttons für die drei Level‑Auswahloptionen
  - `lvl1Img`, `lvl2Img`, `lvl3Img` — Icons neben den Level‑Buttons
- Ausgerüstete Items / Equipment Anzeige
  - `appliedEquipment4`, `applied3`, `applied4` — Textfelder / Elemente für Equipment‑Namen / Level
- Waffen‑HUD
  - `PsWeapon1`, `PsWeapon2`, ... — `<img>`-Icons für Waffen
  - `PsWeapon1N`, `PsWeapon2N`, ... — Namens-/Label‑Elemente für Waffen
- Sonstiges
  - Buttons/Controls für Start / Pause / Reset (können projektabhängig benannt sein)
  - Elemente zum Anzeigen von Kills / Score / Highscore (wenn vorhanden)

Hinweis: Suche im Repository nach `document.getElementById(` um alle vom JS referenzierten IDs zu finden und mit dem HTML abzugleichen.

---

## Canvas & Rendering

- Das Spiel rendert auf einem Canvas-Element (Haupt-Viewport). In den JS‑Klassen wird der 2D‑Context (`ctx = canvas.getContext('2d')`) an Map/Player übergeben.
- Canvas-Größe wird typischerweise auf `window.innerWidth` / `innerHeight` oder auf feste Werte gesetzt; Game übergibt `canvas.width/height` an Map und Player (FOV).
- Minimap: häufig als Overlay gezeichnet — in diesem Projekt wird eine Minimap‑PNG verwendet und mit `ctx.drawImage(...)` in einer Ecke des Canvas gezeichnet.

Praktische Hinweise:
- Canvas sollte über CSS responsiv oder per Resize‑Handler an Fenstergröße angepasst werden; danach müssen FOV/Player‑Mittelpunkt neu berechnet werden.
- Setze im Canvas `imageSmoothingEnabled` ggf. auf `false`, wenn Pixel‑Art gewünscht ist.

---

## How the JS binds to the DOM (Beispiele)

- Level‑Up Buttons:
  - `LvlUpFactory` bindet Event-Listener an `lvl1Button`, `lvl2Button`, `lvl3Button` beim Erstellen (siehe LvlUpFactory-Konstruktor).
- HUD‑Updates:
  - Game/Player setzen DOM‑Inhalte direkt z. B.
    - `document.getElementById("applied3").innerHTML = "– Level: " + level`
    - `document.getElementById("PsWeapon1").src = weapon.icon`
- Sound / Settings:
  - Häufig existiert ein Toggle‑Element, dessen Zustand vor dem Abspielen von Sounds geprüft wird (z. B. `if (window.Game.soundEffects) window.Sounds.hpUpSound.play()`).

Empfehlung: Bei größeren Änderungen an der UI besser eine kleine "DOM API" im Game einführen (z. B. `Game.ui.setWeaponIcon(slot, icon)`) statt überall `getElementById` zu verwenden.

---

## HTML‑Elemente erweitern / neue HUD‑Elemente anlegen

Wenn du neue Werte (z. B. neue Ressource oder Buff‑Timer) im HUD anzeigen willst:

1. HTML: Füge ein geeignetes Element hinzu (z. B. `<div id="buffTimer">` oder `<progress id="armorProgress">`).
2. CSS: Platziere / style das Element so, dass es zur bestehenden HUD passt.
3. JS: Ergänze Game/Player an den Stellen, wo der Wert aktualisiert wird, z. B. in Game.render oder Player.render:
   - `const el = document.getElementById('buffTimer'); if (el) el.textContent = formatTime(msLeft);`
4. Test: Starten und prüfen, ob das Element korrekt aktualisiert wird und keine Performance‑Problem entsteht.

Beispiel‑Snippet (JS):
```javascript
// safe update: only update DOM if element exists
const armorEl = document.getElementById('armorProgress');
if (armorEl) {
  armorEl.value = player.armor || 0;
}
```

---

## Accessibility & Progressive Enhancement

- Verwende semantische Elemente für HUD‑Infos (z. B. `<progress>` für Bars, `<button>` für interaktive Controls).
- Stelle sicher, dass Buttons Tastatur‑zugänglich sind (`tabindex`, `aria-label`).
- Falls Canvas nicht verfügbar wird, zeige eine Fallback‑Meldung (progressive enhancement).

---

## Struktur & Asset‑Pfade

- Grafiken: `Graphics/...` (Icons, projectiles, sprites)
- Maps: `maps/level1.json`, Minimap‑PNGs neben Map‑JSONs
- Scripts: `Code/javaScriptFiles/*.js` und Subordner (weapons/, projectiles/, enemies/…)

Wenn du die HTML einrichtest, achte auf relative Pfade und lade Assets vor unbedingter Nutzung (z. B. setze `img.onload` oder warte auf `map` / tileset images).

---

## Debugging HTML‑bezogener Probleme

- Element nicht gefunden:
  - Prüfe ID im HTML, Tippfehler, oder dass das Script läuft, bevor das Element im DOM vorhanden ist. Lösung: Script ans Ende von `<body>` setzen oder `DOMContentLoaded` / `defer` verwenden.
- HUD‑Werte updaten nicht:
  - Prüfe, ob der JS‑Pfad tatsächlich die richtigen IDs verwendet; verwende `console.log(document.getElementById('id'))` beim Debug.
- Canvas zu klein / unscharf:
  - Prüfe devicePixelRatio; für scharfe Darstellung auf HiDPI-Screens kann Canvas-Scaling nötig sein.

---

## Vorschläge / Best Practices

- Erzeuge eine kleine UI‑Layer / Adapter (z. B. `ui.js`), die alle DOM‑Zugriffe kapselt. Vorteile:
  - Isolation: Wenn sich HTML-IDs ändern, muss nur `ui.js` angepasst werden.
  - Testbarkeit: Logik bleibt klarer getrennt.
- Lade Assets asynchron mit klaren Ready‑Flags (Bilder, Sounds, Maps) und blockiere Rendern bis die wichtigsten Resourcen geladen sind.
- Vermeide teure DOM‑Updates im Hauptloop; aktualisiere nur when-changed oder außerhalb des `requestAnimationFrame` für nicht‑kritische Anzeigen.