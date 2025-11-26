# Game Engine (`game.js`)

**Pfad:** `Code/javaScriptFiles/game.js`

Die `game`-Klasse ist der zentrale Controller. Sie initialisiert das Spiel, verarbeitet Inputs und steuert die Render-Schleife.

## Eigenschaften
*   `difficulty`: Schwierigkeitsgrad (Standard: 1).
*   `enemies`: Array, das alle aktiven Gegner-Instanzen speichert.
*   `MapOne` / `PlayerOne`: Referenzen auf die aktive Karte und den Spieler.
*   Input-Flags: `upPressed`, `downPressed`, `leftPressed`, `rightPressed`.

## Wichtige Methoden

### `start()`
Initialisiert das Spiel:
1.  Registriert Event-Listener für Tastatur (`keydown`, `keyup`).
2.  Lädt die Kartendaten (`loadMap`).
3.  Startet den Render-Loop (`setInterval` alle 5ms).
4.  Startet den Gegner-Spawner (`setInterval` alle 2 Sekunden).

### `render()`
Der **Game Loop**. Führt folgende Schritte in jedem Frame aus:
1.  `handleInput()`: Berechnet Spielerbewegung.
2.  `ctx.clearRect()`: Löscht das Canvas.
3.  Zeichnet Map und Player.
4.  Verwaltet Gegner (Bewegung, Kollisionsprüfung, Zeichnen).

### `handleInput()`
Prüft die gedrückten Tasten und fragt bei der Map-Klasse an (`rightFree`, `topFree` etc.), ob eine Bewegung möglich ist, bevor die Spielerkoordinaten aktualisiert werden.