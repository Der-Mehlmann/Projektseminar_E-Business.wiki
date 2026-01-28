# Game Engine (`game.js`)

**Pfad:** `Code/javaScriptFiles/game.js`

Die `game`-Klasse ist der zentrale Controller. Sie initialisiert das Spiel, verarbeitet Inputs, verwaltet den Spielzustand (Pause, Sieg, Niederlage) und steuert die Render-Schleife.

## Eigenschaften
*   `difficulty`: Schwierigkeitsgrad (Standard: 1).
*   `enemies`: Array (Grid-basiert), das alle aktiven Gegner-Instanzen speichert.
*   `projectiles`: Array, das alle aktiven Projektile (Spieler und Gegner) speichert.
*   `MapOne` / `PlayerOne`: Referenzen auf die aktive Karte und den Spieler.
*   `gameTimer`: Zählt die vergangene Spielzeit in Sekunden (Siegbedingung bei 600s).
*   `gamePaused`: Flag, das den Render-Loop pausiert.
*   Input-Flags: `upPressed`, `downPressed`, `leftPressed`, `rightPressed`, `spacePressed`.

## Wichtige Methoden

### `start()`
Initialisiert eine neue Spielrunde:
1.  Registriert Event-Listener für Tastatur (`keydown`, `keyup`).
2.  Lädt die Kartendaten (`loadMap`) und erstellt die `Map`- und `Player`-Instanzen.
3.  Startet den Render-Loop (`setInterval` alle 5ms).
4.  Startet den `startEnemySpawning()` Zyklus.
5.  Startet den Spiel-Timer (`startGameTimer`).

### `render()`
Der **Game Loop**. Führt folgende Schritte in jedem Frame aus:
1.  Prüft Status: Bricht ab, wenn `gamePaused` aktiv ist; ruft `endWin()` auf, wenn Timer >= 10 Min.
2.  `ctx.clearRect()`: Löscht das Canvas.
3.  `MapOne.render()`: Zeichnet den Hintergrund.
4.  **Enemies**: Iteriert durch das Grid, aktualisiert und zeichnet alle Gegner.
5.  **Player**: Ruft `PlayerOne.render()` auf und übergibt die aktuellen Input-Flags zur Bewegungsberechnung.
6.  **Projectiles**: Aktualisiert und zeichnet alle fliegenden Projektile.
7.  **UI**: Aktualisiert Health- und XP-Bars im HUD.

### `startEnemySpawning()`
Verwaltet das Erscheinen neuer Gegner. Anstelle eines festen Intervalls nutzt diese Methode einen rekursiven `setTimeout`, der `getCurrentSpawnInterval()` aufruft. Dies sorgt dafür, dass die Spawn-Rate mit fortschreitender Spielzeit (basierend auf `getSpawnIntensity`) steigt.

### `keyDownHandler(e)` / `keyUpHandler(e)`
Event-Handler, die die Tastatureingaben (WASD, Pfeiltasten, Leertaste) überwachen und die entsprechenden Boolean-Flags (`upPressed`, etc.) setzen. Die `Escape`-Taste triggert hier die `pauseGame()` oder `resumeGame()` Methoden.

### `end()` / `endWin()`
Beendet das Spiel bei Tod (HP <= 0) oder Sieg (Zeit abgelaufen). Diese Methoden stoppen alle Timer und Intervalle, speichern Statistiken (Kills, XP, Zeit) im `localStorage` und blenden den entsprechenden End-Screen ein.