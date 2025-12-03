# Player (`player.js`)

**Pfad:** `Code/javaScriptFiles/player.js`

Repräsentiert den Spieler. Erbt von der Klasse `Entity`.

## Erweiterte Attribute
*   `xp`: Aktuelle Erfahrungspunkte.
*   `level`: Aktuelles Level (Start: 1).
*   `ausrüstung`: Array für Rüstungsgegenstände.
*   `weapons`: Array für Waffen.
*   `regeneration`: Wert für passive Heilung.

## Methoden

*   **`lvlUp()`**: Erhöht Level, heilt den Spieler komplett und steigert Attribute (Speed, Regeneration).
*   **`drawPlayer(...)`**: Zeichnet den Spieler (aktuell als Rechteck) in den Context.
*   **`collectPickup(item)`**: Wendet Item-Effekte auf den Spieler an.
*   **`die()`**: Loggt den Tod und ruft `game.end()` auf.