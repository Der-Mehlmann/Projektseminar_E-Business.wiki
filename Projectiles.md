# Projektilsystem

Diese Seite dokumentiert das Projektil-System des Spiels vollständig: Basisklasse, Lebenszyklus, Bewegung, Kollision, Speicherung (Grid vs Array), Konfigurationsfelder, konkrete Projektiltypen, alle relevanten Methoden der Basisklasse, typische `projectileConfig`-Felder, Debugging-Tipps und Anleitung zum Erweitern.

Zentrale Dateien:
- Code/javaScriptFiles/projectiles/Projectile.js — Basisklasse  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
- Konkrete Implementierungen: Code/javaScriptFiles/projectiles/*.js (BasicProjectile, FireballProjectile, MolotovProjectile, BoomerangProjectile, OrbitingProjectile, ...)
- Weapon → erstellt Projektile: Code/javaScriptFiles/weapons/Weapon.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/Weapon.js
- WeaponConfig → Zuordnung Waffe → Projektil: Code/javaScriptFiles/weapons/weaponConfig.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/weaponConfig.js

---

## Zusammenfassung

- Projektile sind `MovingEntity`-Subklassen mit eigenem Update/Draw/Collision/Cleanup-Flow.
- Waffen erzeugen Projektile anhand von `projectileConfig` und `projectile`-Klasse.
- Speicherung:
  - Player-Projektile → Grid (projectiles[row][column].within) für effiziente Kollisionssuche.
  - Enemy-Projektile → flaches Array.
- Typische Spezialeffekte: Explosion (AoE), DoT-Flächen, Rückkehr (Boomerang), Orbit (Shuriken), Bounces.

---

## Basisklasse: Konstruktor & Felder

Wesentliche Felder der Basisklasse:

```javascript name=Code/javaScriptFiles/projectiles/Projectile.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
constructor(globalEntityX, globalEntityY, direction, dmg, config = {}, gridMapTile = {}, creationTime, isEnemy = false) {
    super(globalEntityX, globalEntityY, 1, config.image || null, config.speed || 6, {
        width: config.width || config.size || 6, height: config.height || config.size || 6
    });

    this.direction = direction;        // Normalisierte Richtung {x,y}
    this.dmg = dmg;                    // Schaden (bereits vom Weapon ggf. modifiziert)
    this.config = config;              // projectileConfig (type-spezifische Felder)
    this.gridMapTile = gridMapTile;    // Grid-Zuweisung (für Player-Projektile)
    this.creationTime = creationTime;
    this.isAlive = true;
    this.isEnemy = isEnemy;            // true => trifft Spieler, false => trifft Gegner

    this.size = config.size || 6;
    this.piercing = config.piercing || 0;
    this.drawWidth = config.width || this.size;
    this.drawHeight = config.height || this.size;
    this.rotationAngle = 0;
    this.spinSpeed = config.spinSpeed || 0;
    this.glow = config.glow || null;
    this.rotationOffset = config.rotationOffset || 0;
}
```

---

## Template-Method: handleProjectile

Jedes Frame führt das Projektil dieselbe Pipeline aus:

```javascript name=Code/javaScriptFiles/projectiles/Projectile.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
handleProjectile(ctx, projectiles, projectileIndex, enemies, player, map, gridWidth, enemyItemDrops, currentTime) {
    // 1) Update Position / Verhalten
    this.update(map, projectiles, projectileIndex, gridWidth, player, currentTime);

    // 2) Zeichnen (falls noch alive)
    if (this.isAlive) this.draw(ctx, player);

    // 3) Kollisionsprüfung (falls noch alive)
    if (this.isAlive) this.checkCollision(enemies, player, projectiles, projectileIndex, enemyItemDrops, currentTime);

    // 4) Aufräumen falls tot
    if (!this.isAlive) this.cleanup(projectiles, projectileIndex);
}
```

- `update(...)` ruft standardmäßig `move(...)`, Subklassen überschreiben `update` für Spezialverhalten.
- `checkCollision(...)` unterscheidet enemy-/player-Projectile-Logik.
- `cleanup(...)` entfernt das Projektil aus der Storage (Grid oder Array).

---

## Bewegung & Wandkollision

Standardbewegung (move) verwendet Map-Helfer, damit Tile-Kollisionsregeln eingehalten werden:

```javascript name=Code/javaScriptFiles/projectiles/Projectile.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
move(map, projectiles, projectileIndex, gridWidth, currentTime) {
    let oldGlobalEntityX = this.globalEntityX;
    let oldGlobalEntityY = this.globalEntityY;

    if (this.direction.x > 0) {
        this.globalEntityX = map.rightFree(this.globalEntityX, this.globalEntityY, this.direction.x * this.speed, this.hitbox);
    } else if (this.direction.x < 0) {
        this.globalEntityX = map.leftFree(this.globalEntityX, this.globalEntityY, Math.abs(this.direction.x * this.speed), this.hitbox);
    }

    if (this.direction.y < 0) {
        this.globalEntityY = map.topFree(this.globalEntityX, this.globalEntityY, Math.abs(this.direction.y * this.speed), this.hitbox);
    } else if (this.direction.y > 0) {
        this.globalEntityY = map.downFree(this.globalEntityX, this.globalEntityY, this.direction.y * this.speed, this.hitbox);
    }

    // Wenn Bewegung verhindert wurde -> Wandkollision
    if ((oldGlobalEntityX === this.globalEntityX && this.direction.x !== 0) || (oldGlobalEntityY === this.globalEntityY && this.direction.y !== 0)) {
        this.onWallCollision();
    }
}
```

Default-Response bei Wandkontakt:

```javascript name=Code/javaScriptFiles/projectiles/Projectile.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
onWallCollision() {
    this.isAlive = false;
}
```

Subklassen können `onWallCollision()` überschreiben (z.B. Explodieren beim Aufprall, Abprallen, etc.).

---

## Zeichnen (Draw)

Projektil zeichnet entweder das geladene Sprite oder ein farbiges Rechteck als Fallback; Rotation und Glow werden unterstützt:

```javascript name=Code/javaScriptFiles/projectiles/Projectile.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
draw(ctx, player) {
    const screenX = this.globalEntityX - player.globalEntityX + player.canvasWidthMiddle;
    const screenY = this.globalEntityY - player.globalEntityY + player.canvasWidthHeight;

    if (this.png) {
        ctx.save();
        ctx.translate(screenX, screenY);

        if (this.glow) {
            ctx.shadowBlur = this.glow.blur || 15;
            ctx.shadowColor = this.glow.color || 'white';
        }

        let angle;
        if (this.spinSpeed !== 0) {
            angle = this.rotationAngle;
        } else {
            angle = Math.atan2(this.direction.y, this.direction.x);
        }

        ctx.rotate(angle + this.rotationOffset);
        ctx.drawImage(this.png, -this.drawWidth / 2, -this.drawHeight / 2, this.drawWidth, this.drawHeight);
        ctx.restore();
    } else {
        ctx.fillStyle = this.isEnemy ? '#FF0000' : '#FFFF00';
        ctx.fillRect(screenX - this.size / 2, screenY - this.size / 2, this.size, this.size);
    }
}
```

---

## Kollision & Trefferlogik

`checkCollision(...)` unterscheidet Enemy- vs Player-Projektil:

- Enemy-Projektil (isEnemy === true)
  - Prüft collision mit Player → `player.takeDmg(this.dmg, ...)` → `this.isAlive = false`
- Player-Projektil (isEnemy === false)
  - Iteriert über Gegner (grid-basiert) und prüft `checkCollisionWithEntity(enemy)` → `enemy.takeDmg(this.dmg, enemies, j, enemyItemDrops)`; falls `piercing === 0` dann `this.isAlive = false`.

Helper aus Basis:

```javascript name=Code/javaScriptFiles/projectiles/Projectile.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
checkCollision(enemies, player, projectiles, projectileIndex, enemyItemDrops, currentTime) {
    if (this.isEnemy) {
        if (this.checkCollisionWithEntity(player)) {
            player.takeDmg(this.dmg, [], null, enemyItemDrops);
            this.isAlive = false;
        }
    } else {
        this.checkCollisionWithEnemies(enemies, enemyItemDrops);
    }
}

forEachEnemy(enemies, callback) {
    for (let i = enemies.length - 1; i >= 0; i--) {
        for (let n = enemies[i].length - 1; n >= 0; n--) {
            for (let j = enemies[i][n].within.length - 1; j >= 0; j--) {
                if (callback(enemies[i][n].within[j], enemies, j) === false) return;
            }
        }
    }
}

checkCollisionWithEnemies(enemies, enemyItemDrops) {
    this.forEachEnemy(enemies, (enemy, enemies, j) => {
        if (this.checkCollisionWithEntity(enemy)) {
            enemy.takeDmg(this.dmg, enemies, j, enemyItemDrops);
            if (!this.piercing) this.isAlive = false;
            return false; // break
        }
    });
}
```

Hinweis: `forEachEnemy` und Grid-Iterationen sind so implementiert, dass frühe Abbrüche möglich sind (return false → stop).

---

## Speicher & Cleanup

- `addTo(weaponProjectiles)` — fügt das Projektil in Grid-Zelle oder Array ein (je nach `isEnemy` und `gridMapTile`).
- `removeFrom(weaponProjectiles, index)` — entfernt es wieder.

Ausschnitt:

```javascript name=Code/javaScriptFiles/projectiles/Projectile.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
addTo(weaponProjectiles) {
    if (this.isEnemy) {
        weaponProjectiles.push(this);
    } else if (Object.keys(this.gridMapTile).length > 0) {
        const {row, column} = this.gridMapTile;
        if (!Array.isArray(weaponProjectiles[row]?.[column]?.within)) {
            weaponProjectiles[row][column].within = [];
        }
        weaponProjectiles[row][column].within.push(this);
    } else {
        weaponProjectiles.push(this);
    }
}

removeFrom(weaponProjectiles, index) {
    if (this.isEnemy || !Object.keys(this.gridMapTile).length) {
        weaponProjectiles.splice(index, 1);
    } else {
        const {row, column} = this.gridMapTile;
        if (weaponProjectiles[row]?.[column]?.within) {
            weaponProjectiles[row][column].within.splice(index, 1);
        }
    }
}
```

`cleanup(...)` ruft intern `removeFrom(...)` auf. Achte beim Implementieren eigener Projektile auf korrekte Indizes beim Entfernen (loop von hinten ist üblich).

---

## Typische `projectileConfig`-Felder

`projectileConfig` ist weapon- bzw. projectile-typ-spezifisch. Häufige Felder:

- speed: Zahl — Bewegungsgeschwindigkeit
- size / width / height: Zeichnungs-/Hitboxgrößen
- image: string — Pfad zur Sprite-Datei
- duration: ms — maximale Lebensdauer / Timeout
- spinSpeed: Zahl — Rotationsgeschwindigkeit
- glow: { color, blur } — visuelles Leuchten
- piercing: number — Anzahl Durchschüsse (0 = stop on hit)
- explosionRadius, explosionColor — Fireball / AoE
- dotRadius, dotDmg, dotInterval — Molotov / DoT
- maxRange, returnSpeed — Boomerang-Parameter
- orbitRadius, orbitSpeed, amount — Orbiting projectiles (Shuriken)

Beispiele in WeaponConfig zeigen, welche Felder für welche Waffen gesetzt werden:
```javascript name=Code/javaScriptFiles/weapons/weaponConfig.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/weaponConfig.js
// Bow -> BasicProjectile config example
{ speed: 6, width: 40, height: 10, size: 10, image: "./Graphics/projectiles/pfleil.png", duration: 3000, amount: 1 }

// Fireball -> FireballProjectile config example
{ speed: 5, size: 90, image: "./Graphics/projectiles/feuerwal2.png", duration: 3000, explosionRadius: 150, explosionColor: 'rgba(255, 50, 0, 0.9)', glow: {color:"#FF4500", blur:30}, amount:1 }
```

---

## Konkrete Projektiltypen — kurze Referenz

- BasicProjectile
  - Gerade Flugbahn, Standard-Treffer, kein AoE.
- FireballProjectile
  - Aufprall → Explosion (AoE Schaden). Nutzt explosionRadius / explosionColor.
- MolotovProjectile
  - Landet → spawnt brennende Fläche (DoT) mit dotRadius/dotDmg/dotInterval.
- BoomerangProjectile
  - Flug + Rückkehr-Logik, kann besonderen Hit/Return-Handling haben.
- OrbitingProjectile (für Shuriken/Aura)
  - Orbitiert um Schützen; oft vom Weapon einmal initialisiert und in einem Waffeigenen Array gehalten.

Siehe konkrete Implementierungen unter `Code/javaScriptFiles/projectiles/` für die Details und den Quelltext.

---

## Erweitern: Neue Projektilklasse anlegen

Schritte:
1. Neue Datei in `Code/javaScriptFiles/projectiles/` anlegen und Klasse von `Projectile` ableiten.
2. Implementiere:
   - `constructor(...)` und setze eigene config-Felder,
   - `update(...)` (z.B. Lebenszeit-Countdown, homing, Gravitation),
   - ggf. `checkCollision(...)` oder `onWallCollision()` für Spezialverhalten,
   - `cleanup(...)` falls spezielle Aufräumarbeiten nötig sind.
3. In `weaponConfig.js` die Waffe registrieren bzw. bestehende Waffe so konfigurieren, dass `projectile` auf die neue Klasse zeigt und `projectileConfig` die benötigten Felder enthält.
4. Testen: Waffe ausrüsten, Schüsse im Spiel prüfen (Kollision, Visuals, Performance).

Performance-Tipp: Reuse / Pooling für häufige kleine Projektile, AoE-Checks nur in Grid-Umgebung, nicht global jedes Frame.

---

## Debugging & typische Fehlerquellen

- Projektil verschwindet sofort
  - Ursache: `onWallCollision()` ausgelöst (prüfe move/map.*Free-Aufrufe), `duration` abgelaufen oder `isAlive` fälschlich gesetzt.
- Projektil trifft keine Gegner
  - Ursache: Grid-Zuweisung (`gridMapTile`) stimmt nicht oder Gegner sind in anderer Grid-Struktur; prüfe, ob `addTo(...)` korrekt aufgerufen wurde.
- Projektil "phased" durch Wände
  - Ursache: Map-Kollision (tile walkability) oder Hitbox-Größen; verifiziere `hitbox` und Tilemap-Auflösung.
- Explosion/DoT trifft nicht
  - Ursache: Explosion iteriert nicht korrekt über Grid-Felder; stelle sicher, dass Distanzberechnung und Grid-Iteration korrekt sind.
- Visuals fehlen oder drehen falsch
  - Ursache: `this.png` nicht geladen (Pfad), `spinSpeed` / `rotationOffset` falsch.

Debugging-Hilfen:
- Temporär Konsolenlogs in `handleProjectile`, `checkCollision`, `move` einfügen.
- Visual debug rectangles/circles zeichnen (z. B. Explosion-Radius).
- Prüfe Grid-Indizes und ob `objectArray[row]` existiert (Randfälle an Map-Kanten).

---

## Wo nachschauen (Schnellzugriff)

- Projectile-Basis: Code/javaScriptFiles/projectiles/Projectile.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
- Konkrete Projekte: Code/javaScriptFiles/projectiles/*.js
- Weapon → Erzeugung: Code/javaScriptFiles/weapons/Weapon.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/Weapon.js
- Weapon-Konfiguration: Code/javaScriptFiles/weapons/weaponConfig.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/weaponConfig.js