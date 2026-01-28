# Enemies — Module documentation

This page documents the enemy system used by the game: responsibilities, public API, enemy lifecycle (spawn → AI → combat → death), how AI/chasing/shooting works, item drops, projectiles interaction, and where to extend or troubleshoot.

## Overview

- Primary locations:
  - Code/javaScriptFiles/enemy.js — base Enemy class (core AI, movement, death & drops, rendering)
  - Code/javaScriptFiles/enemies/* — concrete enemy subclasses (types and per-type logic)
  - Code/javaScriptFiles/EnemyFactory.js — factory that instantiates enemy subclasses
  - Code/javaScriptFiles/weapons/* & Code/javaScriptFiles/projectiles/* — enemy weapons and their projectiles
  - Code/javaScriptFiles/dropSingleUse.js — item drop classes and single-use effects
- Responsibility:
  - Represent enemies as MovingEntity instances with HP, speed, weapon, grid placement, and behaviors
  - Provide chase and attack behavior, contact damage, freeze/status handling
  - Produce item/Xp drops on death
  - Integrate with the weapon/projectile system for ranged attacks

---

## Base Enemy class (core behavior)

The base Enemy class implements shared behavior: construction, pursuit of the player, shooting, freezing, rendering and death/drop logic.

Key file (Enemy class):
```javascript name=Code/javaScriptFiles/enemy.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/enemy.js
/* File: Code/javaScriptFiles/enemy.js */
import {
    AttackBoostDrop,
    FreezeDrop,
    HealDrop,
    InstantLevelDrop,
    NukeDrop,
    XpDrop,
    XpMagnetDrop
} from "./dropSingleUse.js"
import {MovingEntity} from "./movingEntity.js"

export class Enemy extends MovingEntity {
    constructor(globalEntityX, globalEntityY, hp, png, speed, hitbox, gridMapTile, level) {
        /* ... initialize stats, weapon, xpDrop, gridMapTile, contact damage cooldowns ... */
    }

    // Gegner bewegt sich in Richtung Player
    chasePlayer(map, playerX, playerY, enemyArray) {
        /* ... pathing: moves along x/y using map collision helpers, avoids blocked tiles ... */
    }

    shouldShoot(player) {
        /* ... per-enemy logic whether it should perform a ranged attack ... */
    }

    freeze(now, duration) {
        /* ... set frozenUntil so the enemy stops acting for duration ... */
    }

    render(ctx, MapOne, PlayerOne, enemies, projectiles, performanceNow, positionWithin, gridWidth, enemyItemDrops = []) {
        const frozen = this.frozenUntil && performanceNow < this.frozenUntil
        if (!frozen) {
            let position = this.updateGridPlace(MapOne.tilelength, enemies, positionWithin, gridWidth)
            this.chasePlayer(MapOne, PlayerOne.globalEntityX, PlayerOne.globalEntityY, enemies)                   // Gegner läuft auf den Spieler zu
            if (this.weapon) {
                // Render ruft auch shoot auf, wir übergeben projectiles für globale Speicherung
                this.weapon.render(ctx, PlayerOne, performanceNow, enemies, MapOne, gridWidth, enemyItemDrops, null, projectiles);
            }
        }
        // Zeichnen passiert IMMER, auch wenn gefreezt (damit Enemies nicht "verschwinden").
        /* ... drawing / contact damage handling ... */
    }

    die(enemies, positionWithin, enemyItemDrops, dropSettings = {}) {
        const {dropItems = true} = dropSettings
        enemies[this.gridMapTile.row][this.gridMapTile.column].within.splice(positionWithin, 1)
        Game.killCount++
        localStorage.setItem("gameKills", (parseInt(localStorage.getItem("gameKills") || "0") + 1).toString());

        if (dropItems) {
            const dropChance = 0.05
            if (Math.random() < dropChance) {
                let roll = Math.random()
                if (roll < 0.3) {
                    enemyItemDrops.push(new HealDrop(this.globalEntityX, this.globalEntityY, { width: 32, height: 32 }, "./Graphics/singleUsePng/3.png"))
                } else if (roll < 0.55) {
                    enemyItemDrops.push(new AttackBoostDrop(this.globalEntityX, this.globalEntityY, { width: 32, height: 32 }, "./Graphics/singleUsePng/2.png"))
                } else if (roll < 0.65) {
                    enemyItemDrops.push(new XpMagnetDrop(this.globalEntityX, this.globalEntityY, { width: 16, height: 16 }, "./Graphics/singleUsePng/1.png"))
                } else if (roll < 0.67) {
                    enemyItemDrops.push(new InstantLevelDrop(this.globalEntityX, this.globalEntityY, { width: 16, height: 16 }, "./Graphics/singleUsePng/6.png"))
                } else if (roll < 0.70) {
                    enemyItemDrops.push(new NukeDrop(this.globalEntityX, this.globalEntityY, { width: 32, height: 32 }, "./Graphics/singleUsePng/4.png"))
                } else if (roll < 0.82) {
                    enemyItemDrops.push(new FreezeDrop(this.globalEntityX, this.globalEntityY, { width: 32, height: 32 }, "./Graphics/singleUsePng/5.png"))
                } else {
                    enemyItemDrops.push(new InstantLevelDrop(this.globalEntityX, this.globalEntityY, { width: 32, height: 32 }, "./Graphics/singleUsePng/6.png"))
                }
            }
        }

        enemyItemDrops.push(new XpDrop(this.globalEntityX, this.globalEntityY, { width: 32, height: 32 }, "./Graphics/singleUsePng/xp.png"))
    }
}
```

Notes:
- chasePlayer moves the enemy towards player coordinates while using Map collision helpers to avoid non-walkable or mismatched-height tiles.
- render(...) separates update (movement/weapon shooting) from drawing; when frozen, the enemy still gets drawn but doesn't act.
- die(...) removes enemy from the spatial grid, increases global kill counters, and may create various drops. Drop probabilities are implemented here — adjust to change balance.

---

## Enemy subclasses (types)

Enemy subclasses define per-type stats, appearance, weapons and special behavior (e.g. melee vs ranged, special movement). Examples are in Code/javaScriptFiles/enemies/:

- EnemyHexe — witch type (ranged caster)
- EnemySlime — basic melee slime
- EnemyReiter — mounted enemy
- EnemySensenmann — reaper
- EnemySchatzgoblin — treasure goblin (drops more items)
- EnemyGepanzerterRitter, EnemySkellet, etc.

Example subclass file header:
```javascript name=Code/javaScriptFiles/enemies/EnemyHexe.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/enemies/EnemyHexe.js
/* File: Code/javaScriptFiles/enemies/EnemyHexe.js */
import {Enemy} from "../enemy.js"

export class EnemyHexe extends Enemy {
    constructor(globalEntityX, globalEntityY, hp, png, speed, hitbox, gridMapTile, oldMoveX, oldMoveY, blockedX, blockedY, weapon, level) {
        /* ... specialized initialization ... */
    }

    getColor() { /* ... override color for debug-draw ... */ }

    render(ctx, MapOne, PlayerOne, enemies, projectiles, performanceNow, positionWithin, gridWidth, enemyItemDrops = []) {
        /* ... optionally adjust behavior, call super.render(...) ... */
    }

    updateStats() { /* ... per-level stat upgrades ... */ }
}
```

When adding a new enemy:
- Create a subclass in Code/javaScriptFiles/enemies/ with the desired behavior.
- Ensure it calls super(...) appropriately and sets weapon and stats.
- Register it in EnemyFactory (see below) to allow spawning by name/type.

---

## Enemy factory & spawning

EnemyFactory centralizes creation of enemy instances and maps enemy names/types to constructors and starting stats.

Key file:
```javascript name=Code/javaScriptFiles/EnemyFactory.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/EnemyFactory.js
import {EnemySlime} from "./enemies/EnemySlime.js"
import {EnemyReiter} from "./enemies/EnemyReiter.js"
import {EnemySensenmann} from "./enemies/EnemySensenmann.js"
import {EnemyHexe} from "./enemies/EnemyHexe.js"
import {EnemySchatzgoblin} from "./enemies/EnemySchatzgoblin.js"
import {EnemyGepanzerterRitter} from "./enemies/EnemyGepanzerterRitter.js"
import {EnemySkellet} from "./enemies/EnemySkellet.js"
import {WeaponConfig} from "./weapons/weaponConfig.js"

export class EnemyFactory {
    /* ... methods to create enemies by type/level and give them weapons/stats ... */
}
```

Spawning is typically orchestrated by the Game class which uses the grid-based `enemies` array (spatial partitioning) and EnemyFactory to create enemies at positions on the map. See game spawn/spawn loop code in Code/javaScriptFiles/game.js for exact behavior.

---

## Spatial grid & performance

Enemies are stored in a 2D grid (array of grid cells) to optimize per-frame processing. Each cell contains a `.within` array of enemies that occupy that grid tile. Weapons and projectiles iterate enemies via helpers to check collisions.

Weapon helper to iterate enemies:
```javascript name=Code/javaScriptFiles/weapons/Weapon.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/Weapon.js
forEachEnemy(enemies, callback) {
    for (let i = enemies.length - 1; i >= 0; i--) {
        for (let n = enemies[i].length - 1; n >= 0; n--) {
            for (let j = enemies[i][n].within.length - 1; j >= 0; j--) {
                if (callback(enemies[i][n].within[j], enemies, j) === false) return;
            }
        }
    }
}
```

This structure allows weapons and area effects to efficiently scan only the grid cells required.

---

## Weapons, projectiles & enemy attacks

- Enemies can have `this.weapon` set (same weapon system shared with player). In Enemy.render, if not frozen, the weapon's render is called — this may spawn projectiles or other attack effects.
- Projectiles are implemented as subclasses of MovingEntity (Code/javaScriptFiles/projectiles/Projectile.js) and expose handleProjectile(...) to update, draw, and detect collisions with enemies/player/map.
- Global projectile arrays are processed each frame by weapon or game loops; Weapons provide helpers to render their projectiles.

Projectile base class excerpt:
```javascript name=Code/javaScriptFiles/projectiles/Projectile.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
export class Projectile extends MovingEntity {
    constructor(globalEntityX, globalEntityY, direction, dmg, config = {}, gridMapTile = {}, creationTime, isEnemy = false) { /* ... */ }

    handleProjectile(ctx, projectiles, projectileIndex, enemies, player, map, gridWidth, enemyItemDrops, currentTime) {
        /* ... movement, collision, damage application, removal ... */
    }
}
```

Notes:
- Enemy weapons use the exact same weapon classes as the player (or variants), so many weapon effects work against both sides.
- Contact damage (melee hits from colliding with the player) is handled inside Enemy.render/draw logic and is rate-limited by a per-enemy cooldown (nextAllowedContactDamageAt & contactDamageCooldownMs).

---

## Drops & single-use effects

When an enemy dies it uses the drop classes in Code/javaScriptFiles/dropSingleUse.js. These include XpDrop and various single-use items (HealDrop, AttackBoostDrop, XpMagnetDrop, FreezeDrop, NukeDrop, InstantLevelDrop, etc.). Drops render themselves and implement tryPickup(player) to be collected.

Drop class excerpt:
```javascript name=Code/javaScriptFiles/dropSingleUse.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/dropSingleUse.js
export class DropSingleUse extends StaticEntity {
    /* ... */
    render(ctx, player, enemyItemDrops, position) {
        if (this.tryPickup(player)) enemyItemDrops.splice(position, 1)
        this.draw(ctx, player, this.getColor())
    }
}
```

Important:
- The Enemy.die implementation pushes specific drop classes into the `enemyItemDrops` array that the game/player renders and which perform pickup checks each frame.

---

## Where to look in the repository

- Enemy base & drops:
  - Code/javaScriptFiles/enemy.js — core Enemy class (AI, render, die, drops)
    https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/enemy.js
  - Code/javaScriptFiles/dropSingleUse.js — drop items & single-use effects
    https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/dropSingleUse.js
- Enemy types:
  - Code/javaScriptFiles/enemies/EnemyHexe.js
  - Code/javaScriptFiles/enemies/EnemySlime.js
  - Code/javaScriptFiles/enemies/EnemyReiter.js
  - Code/javaScriptFiles/enemies/EnemySensenmann.js
  - Code/javaScriptFiles/enemies/EnemySchatzgoblin.js
  - Code/javaScriptFiles/enemies/EnemyGepanzerterRitter.js
  - Code/javaScriptFiles/enemies/EnemySkellet.js
  (See Code/javaScriptFiles/enemies/ for full list)
- Factory & spawning:
  - Code/javaScriptFiles/EnemyFactory.js — enemy construction helper
    https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/EnemyFactory.js
- Weapons & projectiles:
  - Code/javaScriptFiles/weapons/Weapon.js — weapon base and helpers
    https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/Weapon.js
  - Code/javaScriptFiles/projectiles/Projectile.js — projectile base
    https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
- Game integration:
  - Code/javaScriptFiles/game.js — where enemies are spawned, stored in the grid and updated each frame

---

## Extending & maintenance notes

- Add new enemy type:
  1. Create subclass under Code/javaScriptFiles/enemies/ with constructor, updateStats and render overrides.
  2. Decide whether it has a weapon (ranged) or relies on contact damage (melee).
  3. Register it in EnemyFactory so the spawn logic can use it.
  4. Tune XP and drop probabilities in Enemy.die or override die() in subclass for special drop behavior.

- Adjust drop probabilities:
  - Edit the random roll logic inside Enemy.die(...). For advanced control, move probabilities into per-enemy stats or a central drop table.

- AI improvements:
  - chasePlayer is a simple greedy approach based on x/y movement; to add pathfinding (A*), replace or extend chasePlayer with a path planner and store path/movement state per enemy.

- Performance:
  - The grid-based partitioning is important. Keep enemies assigned to the correct grid cell and update their grid placement after movement via updateGridPlace.
  - If adding many enemies, consider limiting expensive per-frame operations (pathfinding, heavy collision checks) and use tick-scheduling / LOD.