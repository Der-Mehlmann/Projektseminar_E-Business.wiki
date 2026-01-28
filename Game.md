# Game — Modul-Dokumentation

Diese Seite dokumentiert das Game-Modul: Spielstart / -ende, Haupt-Loop, Spielstatusverwaltung, Ressourcen-Laden, HUD-Integration, Spawning / Wave-Logik, Debug-Modi und die Schnittstellen zu Map, Player, Enemies, Waffen und Projektile.

## Übersicht / Verantwortlichkeiten

Die Game-Klasse ist das Orchestrierungs-Modul des Spiels. Ihre Hauptaufgaben:

- Initialisierung und Laden von Ressourcen (Map, Bilder, Sounds, Level-JSON).
- Erstellen und Konfigurieren von Subsystemen: Map, Player, Enemy-Grid, HUD, Input-Handler.
- Haupt-Spiel-Loop: Update-Logik (Bewegung, Kollision, KI, Projektile, Effekte) und Render-Logik (Map, Player, Enemies, UI).
- Spawning / Wave-Management von Gegnern (verwendet EnemyFactory).
- HUD- und Statistik-Updates (Health, XP, Items, Kills).
- Spielstart / -ende, Pausieren, Reset / Test-Modi.

---

## Public API / Wichtige Methoden

(Die konkrete Implementierung steht in `Code/javaScriptFiles/game.js` — Verweise weiter unten.)

- start() — Spielinitialisierung und Start des Loops; erstellt Map, Player, initiale Gegner, HUD-Verknüpfungen.
- end() — Beendet das Spiel (GameOver-Logik, ggf. Highscore / Screen).
- gameLoop(timestamp) — Standard-RequestAnimationFrame-Loop: berechnet delta, ruft update und render auf.
- update(delta) — Aktualisiert Spiel-Logik: Player, Enemies, Projectiles, Drops, Spawn-Checks.
- render() — Zeichnet Map, Player, Gegner, Projektile, HUD und Minimap in der richtigen Reihenfolge.
- reset() — Setzt Spielzustand zurück (zum Neustart / Testen).
- spawn logic (delegiert an EnemyFactory) — Spawnt Gegner außerhalb der Sicht des Spielers.

---

## Start / Player-Instanziierung (Beispiel)

Beim Start erzeugt Game den Player und setzt ihn in die Spielwelt. Beispiel aus dem Quellcode (Player-Instanziierung in `game.start`):

```javascript name=Code/javaScriptFiles/game.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/game.js#L306-L313
this.PlayerOne = new Player(
  this.mapData.width * this.mapData.tilewidth / 2,
  this.mapData.height * this.mapData.tilewidth / 2,
  this.Health, this.maxHealth, this.XP, this.playerPngPath,
  5, { width: 48, height: 48 }, 0, 0, 1, ctx, this.end.bind(this),
  canvas.width / 2, canvas.height / 2, this.mapData.width, this.mapData.height, this.gridWidth
)
```

Wichtige Punkte:
- Player erhält Callback `onDeath` (z. B. `this.end.bind(this)`).
- Game übergibt Map- und Grid-Informationen, Canvas-Mitte, Context etc.
- Nach Erzeugung werden HUD-Elemente mit Player-Referenzen verknüpft.

---

## HUD- & UI-Updates

Game aktualisiert regelmäßig HUD-Elemente (Waffen-Icons, Equipment, HP/XP etc.). Beispiel aus dem Quelltext:

```javascript name=Code/javaScriptFiles/game.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/game.js#L474-L481
if (this.PlayerOne.equipmentSlots[2]) document.getElementById("applied3").innerHTML = "– Level: " + this.PlayerOne.equipmentSlots[2].level

if (this.PlayerOne.equipmentSlots[3]) document.getElementById("appliedEquipment4").innerHTML = this.PlayerOne.equipmentSlots[3].name
if (this.PlayerOne.equipmentSlots[3]) document.getElementById("applied4").innerHTML = "– Level: " + this.PlayerOne.equipmentSlots[3].level

// Weapons
if (this.PlayerOne.weaponSlots[0]) document.getElementById("PsWeapon1").src = this.PlayerOne.weaponSlots[0].icon;
if (this.PlayerOne.weaponSlots[0]) document.getElementById("PsWeapon1N").innerHTML = this.PlayerOne.weaponSlots[0].name;
```

Tipps:
- HUD-Updates sind oft direkt DOM-Manipulationen; für Performance prüfen, dass sie nicht unnötig jeden Frame Änderungen erzwingen.
- Verwende Werte-Checks bevor DOM aktualisiert wird (wie oben).

---

## Main Loop — Update vs Render

Empfohlene Struktur (üblich auch in repo):

- gameLoop(timestamp):
  - Delta berechnen (zur zeitbasierten Bewegung)
  - update(delta): Physik, Input-Auswertung, KI, Spawning, State-Änderungen
  - render(): Map.draw, Player.render, Enemies.render, Projektile, HUD, Minimap
  - requestAnimationFrame(gameLoop)

Hinweis zur Deterministik:
- Viele Systeme im Spiel nutzen performance.now() oder timestamps; sicherstellen, dass Cooldowns / Timings konsistent mit delta gerechnet werden oder klar dokumentiert sind.

---

## Spawning & Enemy Management

- Enemies werden in einem 2D-Grid (`enemies[row][column].within`) verwaltet. Das ermöglicht effiziente Iteration / Kollisionssuche.
- EnemyFactory erstellt Gegner (weighted random) und platziert sie außerhalb der aktuellen Kamera des Spielers (siehe `spawnEnemyOutsideView`).
- Game ruft periodisch Spawn-Checks auf (z. B. um Waves zu füllen oder kontinuierlich Gegner einzunetzen).

Wichtig:
- `updateGridPlace` (in MovingEntity) hält die Grid-Zuordnung nach Bewegung aktuell.
- Beim Entfernen von Gegnern (die) muss Game / Enemy die Grid-Arrays korrekt aktualisieren (siehe `Enemy.die`).

---

## Input & Controls

- Input wird typischerweise global erfasst (Keyboard / Mouse) und an Player.handleInput bzw. Weapon-Shoot-Logik weitergereicht.
- Game sorgt für das Routing der Input-Flags (z. B. up/down/left/right/space/attack) in jeder Aktualisierung.

Empfehlung:
- Input-Zustand als Plain-Object (z. B. `{ upPressed: boolean, ... }`) in Game verwalten und an subsystems übergeben — genau wie im bestehenden Code.

---

## Audio & Ressourcen

- Game lädt Sound-Assets (z. B. `Sounds.dashSound`, `Sounds.hpUpSound`) und steuert Abspielbedingungen (z. B. Prüfung `if (window.Game.soundEffects)`).
- Karten / Tilesets / Minimap-Image werden beim Start geladen; Minimap-Ready-Flags (z. B. `miniMapLoaded`) werden geprüft bevor gerendert wird.

Fehlerquelle:
- Asynchrone Ladezustände (Images/Sounds) müssen geprüft werden bevor draw-Aufrufe ausgeführt werden — sonst Null/Undefined-Fehler.

---

## Debug / Test Modi

Der Code enthält Hooks/Flags, die beim Testen helfen:

- `Game.testDie` (Beispiel) kann das Verhalten beim Spieler-Tod beeinflussen.
- Logging an strategischen Stellen (z. B. in Waffen/Enemy-Spawn) ist bereits vorhanden (teilweise via console.log).
- HUD-Elemente / Dev-Buttons (z. B. LevelUp-Buttons) stehen bereit; LvlUpFactory bindet Event-Listener mit.

---

## Integration mit Subsystemen

- Map: Kollisions- und Rendering-Logik (Map.rightFree / Map.leftFree etc.) werden von Player, Enemies und Projectile.move genutzt.
- Player: Game erzeugt Player, übergibt Map-/Canvas-Informationen, verbindet HUD und input.
- Enemies: Game hält enemy grid, ruft Enemy.render / .update auf, delegiert spawn an EnemyFactory.
- Weapons/Projectiles: Game stellt die globale Umgebung bereit (map, enemies grid, gridWidth) — Waffen und Projektile verwalten eigene Speicherung / Rendering, werden aber über Game aktualisiert.

---

## Fehlerbehebung / häufige Probleme

- Game hängt / ruckelt:
  - Ursache: zu viele Draw-Operationen oder zu viele simultane Projektile/Gegner — Limitierung/LOD einführen.
- Gegner spawnen im Sichtfeld:
  - Ursache: Spawn-Position-Logik / Map-Kanten nicht korrekt einberechnet — prüfe `spawnEnemyOutsideView`.
- HUD falsch / asynchron:
  - Ursache: DOM-Updates außerhalb des richtigen Zeitpunkts; konsolidiere HUD-Updates in dedizierter Funktion.

---

## Wo nachsehen (Quelltext)

- Game-Implementierung: Code/javaScriptFiles/game.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/game.js
- EnemyFactory (Spawning): Code/javaScriptFiles/EnemyFactory.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/EnemyFactory.js
- Player: Code/javaScriptFiles/player.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/player.js
- Map: Code/javaScriptFiles/map.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js
- Weapons / Projectiles: Code/javaScriptFiles/weapons/* & Code/javaScriptFiles/projectiles/*