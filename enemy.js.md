# Enemy (`enemy.js`)

**Pfad:** `Code/javaScriptFiles/enemy.js`

Repräsentiert Gegner. Erbt von der Klasse `Entity`.

## Attribute
*   `xpDrop`: Erfahrungspunkte, die der Gegner beim Tod gibt.
*   `ranged`: Boolean, ob der Gegner ein Fernkämpfer ist.
*   `elite`: Boolean für stärkere Gegnervarianten.

## Statische Methoden
*   **`spawnEnemyAtEdge(...)`**: Erstellt einen neuen Gegner an einer zufälligen Seite des Kartenrandes (oben, unten, links oder rechts) und fügt ihn dem Spiel hinzu.

## Methoden
*   **`chasePlayer(player)`**: Bewegt den Gegner in Richtung des Spielers. Fernkämpfer stoppen bei einer Distanz von 200 Pixeln.
*   **`draw(...)`**: Zeichnet den Gegner (Rot für Nahkampf, Gelb für Fernkampf).

## Helper
*   **`checkPlayerEnemyCollision(player, enemy)`**: Überprüft Kollision spezifisch zwischen Spieler und Gegner.