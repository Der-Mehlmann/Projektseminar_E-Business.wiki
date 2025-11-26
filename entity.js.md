# Entity (`entity.js`)

**Pfad:** `Code/javaScriptFiles/entity.js`

Basisklasse für alle lebenden Objekte im Spiel (Spieler, Gegner).

## Attribute
*   `globalEntityX`, `globalEntityY`: Position in der Spielwelt.
*   `hp`, `maxHp`: Lebenspunkte.
*   `speed`: Bewegungsgeschwindigkeit.
*   `hitbox`: Objekt mit `width` und `height` für Kollisionen.

## Methoden

### `checkCollision(other)`
Führt eine **AABB-Kollisionsprüfung** (Axis-Aligned Bounding Box) durch. Gibt `true` zurück, wenn sich die Hitbox dieser Entity mit der einer anderen überschneidet.

### `takeDmg(amount)`
Zieht Lebenspunkte ab. Gibt ein Statusobjekt zurück:
```javascript
{ dead: boolean, hp: number }