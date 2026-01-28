# Entities — Module documentation

This page documents the core entity classes used by the game: responsibilities, public API, lifecycle (spawn → move → damage → die), collision helpers, spatial-grid integration, and how projectiles and drops fit into the entity hierarchy.

## Overview

- Primary locations:
  - Code/javaScriptFiles/entity.js — base Entity (drawing, collision test)
  - Code/javaScriptFiles/staticEntity.js — StaticEntity (non-moving items/drops)
  - Code/javaScriptFiles/movingEntity.js — MovingEntity (movement, collision resolution, grid placement, health)
  - Code/javaScriptFiles/projectiles/Projectile.js — Projectile (projectile behaviour, collision)
  - Code/javaScriptFiles/dropSingleUse.js — Drops built on StaticEntity (XP, single-use items)
- Responsibility:
  - Provide a small class hierarchy so player, enemies, projectiles and map items share common rendering and collision behaviour.
  - Centralize physics-like helpers (AABB collision, axis-movement resolution, push-chaining).
  - Maintain spatial-grid membership for efficient per-frame updates and lookups.

---

## Class hierarchy (summary)

- Entity (base)
  - StaticEntity (for non-moving objects and drops)
    - DropSingleUse (xp, powerups, special effects)
  - MovingEntity (for anything that moves & has HP)
    - Player
    - Enemy
    - Projectile

---

## Entity — base features

Location: Code/javaScriptFiles/entity.js

Responsibilities:
- Store global coordinates, hitbox and optional sprite.
- Draw itself relative to the camera (player-centered FOV).
- Provide a simple AABB collision test with other entities.

Constructor & draw:
```javascript name=Code/javaScriptFiles/entity.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/entity.js
export class Entity {
    constructor(globalEntityX, globalEntityY, hitbox, png) {
        this.globalEntityX = globalEntityX
        this.globalEntityY = globalEntityY
        this.hitbox = hitbox

        if (typeof png === 'string') {
            this.png = new Image()
            this.png.src = png
        } else {
            this.png = png
        }
    }

    checkCollisionWithEntity(otherEntity) {
        return !(this.globalEntityX + this.hitbox.width < otherEntity.globalEntityX || this.globalEntityX > otherEntity.globalEntityX + otherEntity.hitbox.width || this.globalEntityY + this.hitbox.height < otherEntity.globalEntityY || this.globalEntityY > otherEntity.globalEntityY + otherEntity.hitbox.height);
    }

    draw(ctx, player, overrideColor = null) {
        let color = overrideColor || this.getColor()
        let leftBorder = player.globalEntityX + (player.hitbox.width / 2) - Entity.FOVwidthMiddle
        let topBorder = player.globalEntityY + (player.hitbox.height / 2) - Entity.FOVheightMiddle

        if (this.png && this.png.complete && this.png.naturalWidth !== 0) {
            ctx.drawImage(this.png, this.globalEntityX - leftBorder, this.globalEntityY - topBorder, this.hitbox.width, this.hitbox.height);
        } else {
            ctx.beginPath();
            ctx.rect(this.globalEntityX - leftBorder, this.globalEntityY - topBorder, this.hitbox.width, this.hitbox.height);
            ctx.fillStyle = color;
            ctx.fill();
            ctx.strokeStyle = color;
            ctx.stroke();
        }
    }
}
```

Notes:
- draw() computes camera offset using the player and Entity.FOVwidthMiddle / FOVheightMiddle static fields.
- getColor() can be overridden by subclasses for debug drawing.

---

## StaticEntity — for non-moving/world items

Location: Code/javaScriptFiles/staticEntity.js

- Thin subclass of Entity for static things (drops, visual effects).
- Typically used as base for DropSingleUse and other items that sit on the map.
- StaticEntity doesn't add behavioral complexity; it centralizes type semantics.

Snippet:
```javascript name=Code/javaScriptFiles/staticEntity.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/staticEntity.js
import {Entity} from "./entity.js";

export class StaticEntity extends Entity {
    constructor(globalEntityX, globalEntityY, hitbox, png) {
        super(globalEntityX, globalEntityY, hitbox, png)
        this.globalEntityX = globalEntityX
        this.globalEntityY = globalEntityY
        this.hitbox = hitbox
    }
}
```

Drops (in dropSingleUse.js) inherit StaticEntity and implement pickup logic and special effects.

---

## MovingEntity — movement, collisions, HP

Location: Code/javaScriptFiles/movingEntity.js

Responsibilities:
- Add HP, speed and hitbox behavior.
- Provide spawnCheck (tile walkability) for safe spawns.
- Provide collision resolution helpers: checkCollision, checkCollisionHorizontal/Vertical.
- attemptMoveAxis: attempt to move along a single axis while pushing other movable entities when necessary (recursive chain resolution).
- updateGridPlace: maintain membership in the spatial grid (`objectArray[row][col].within`) and return updated position index.
- takeDmg: apply damage (consider armor & invincibility), play sounds, and call die() when hp <= 0.

Key excerpts:
- Constructor & spawnCheck:
```javascript name=Code/javaScriptFiles/movingEntity.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/movingEntity.js
export class MovingEntity extends Entity {
    constructor(globalEntityX, globalEntityY, hp, png, speed, hitbox) {
        super(globalEntityX, globalEntityY, hitbox, png);
        this.globalEntityX = globalEntityX;
        this.globalEntityY = globalEntityY;
        this.hp = hp;
        this.maxHp = hp;
        this.speed = speed;
        this.hitbox = hitbox;
    }

    spawnCheck(map, hitboxWidth, hitboxHeight) {
        return (map.findTile(this.globalEntityX, this.globalEntityY).walkable && map.findTile(this.globalEntityX, this.globalEntityY + hitboxHeight - 1).walkable && map.findTile(this.globalEntityX + hitboxWidth - 1, this.globalEntityY).walkable && map.findTile(this.globalEntityX + hitboxWidth - 1, this.globalEntityY + hitboxHeight - 1).walkable)
    }
}
```

- attemptMoveAxis (axis move with push-chaining + map collision):
```javascript name=Code/javaScriptFiles/movingEntity.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/movingEntity.js
attemptMoveAxis(self, axis, move, enemyArray, map, visited = new Set) {
    if (visited.has(self)) { return {success: false} }
    visited.add(self)
    if (move === 0) return {success: true}
    const colliding = []
    // find nearby entities in adjacent grid cells
    for (let row = self.gridMapTile.row - 1; row <= self.gridMapTile.row + 1; row++) {
        if (!enemyArray[row]) continue
        for (let column = self.gridMapTile.column - 1; column <= self.gridMapTile.column + 1; column++) {
            if (!enemyArray[row][column]) continue
            for (const other of enemyArray[row][column].within) {
                if (other === self) continue
                // if other collides after proposed move, add to colliding
                /* ... recursion to attempt moving other entities ... */
            }
        }
    }
    // If axis === 'x' use map.rightFree/leftFree; if 'y' use map.downFree/topFree
    // Update self.globalEntityX / globalEntityY accordingly and return {success:true/false}
}
```

- updateGridPlace (keeps grid up-to-date):
```javascript name=Code/javaScriptFiles/movingEntity.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/movingEntity.js
updateGridPlace(tilelength, objectArray, positionWithin, gridWidth) {
    let newGridMapTile = {
        column: Math.floor(this.globalEntityX / (gridWidth * tilelength)),
        row: Math.floor(this.globalEntityY / (gridWidth * tilelength))
    }
    if (this.gridMapTile == null || this.gridMapTile.row !== newGridMapTile.row || this.gridMapTile.column !== newGridMapTile.column) {
        if (this.gridMapTile != null) {
            objectArray[this.gridMapTile.row][this.gridMapTile.column].within.splice(positionWithin, 1)
        }
        objectArray[newGridMapTile.row][newGridMapTile.column].within.push(this)
        this.gridMapTile = newGridMapTile
        positionWithin = objectArray[this.gridMapTile.row][this.gridMapTile.column].within.length - 1
    }
    return {gridMapTile: this.gridMapTile, positionWithin: positionWithin}
}
```

- takeDmg (damage handling and death trigger):
```javascript name=Code/javaScriptFiles/movingEntity.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/movingEntity.js
takeDmg(amount, enemies, positionWithin, enemyItemDrops) {
    if (this.isInvincible) return;
    let reducedAmount = amount - (this.armor || 0)
    if (reducedAmount < 0) reducedAmount = 0;
    this.hp -= reducedAmount;
    document.getElementById("hudHealthProgress").style.value = this.hp

    const isPlayer = (typeof window.Game !== 'undefined') && window.Game.PlayerOne === this;

    if (isPlayer && reducedAmount > 0) {
        /* play damage sound and hit feedback */
    }

    const testDieEnabled = (typeof window.Game !== 'undefined') && window.Game.testDie;
    if (this.hp <= 0) {
        this.hp = 0;
        if (!isPlayer || !testDieEnabled) {
            this.die(enemies, positionWithin, enemyItemDrops);
        }
    }
}
```

Notes:
- attemptMoveAxis implements push-chaining: if an entity collides with others, it will attempt to recursively move them; if any move fails, the whole attempt fails. This allows rudimentary "pushing" behaviour.
- updateGridPlace must be called after movement to keep the spatial partition consistent.

---

## Projectile — moving entity for shots

Location: Code/javaScriptFiles/projectiles/Projectile.js

- Inherits from MovingEntity. Implements template handleProjectile(...) that:
  1. Updates position/state (update)
  2. Draws itself if alive
  3. Checks collisions and applies damage
  4. Cleans up when dead

Snippet:
```javascript name=Code/javaScriptFiles/projectiles/Projectile.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
export class Projectile extends MovingEntity {
    constructor(globalEntityX, globalEntityY, direction, dmg, config = {}, gridMapTile = {}, creationTime, isEnemy = false) {
        super(globalEntityX, globalEntityY, 1, config.image || null, config.speed || 6, { width: config.width || config.size || 6, height: config.height || config.size || 6 });
        this.direction = direction;
        this.dmg = dmg;
        this.config = config;
        this.gridMapTile = gridMapTile;
        this.creationTime = creationTime;
        this.isAlive = true;
        this.isEnemy = isEnemy;
        /* ... */
    }

    handleProjectile(ctx, projectiles, projectileIndex, enemies, player, map, gridWidth, enemyItemDrops, currentTime) {
        this.update(map, projectiles, projectileIndex, gridWidth, player, currentTime);
        if (this.isAlive) this.draw(ctx, player);
        if (this.isAlive) this.checkCollision(enemies, player, projectiles, projectileIndex, enemyItemDrops, currentTime);
        if (!this.isAlive) this.cleanup(projectiles, projectileIndex);
    }
}
```

Notes:
- Projectiles share collision, movement and grid helpers with other MovingEntity subclasses.
- Weapons create projectiles and either put them into player-grid storage or into a simple array (for enemy projectiles).

---

## Drops & special StaticEntity effects

Location: Code/javaScriptFiles/dropSingleUse.js

- Drop classes extend StaticEntity and implement pickup logic (tryPickup) and effects (Heal, XP magnet, Nuke shockwave, etc.).
- Drops render themselves each frame and remove themselves from the enemyItemDrops array when picked up.

Example render behavior:
```javascript name=Code/javaScriptFiles/dropSingleUse.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/dropSingleUse.js
render(ctx, player, enemyItemDrops, position) {
    if (this.tryPickup(player)) enemyItemDrops.splice(position, 1)
    this.draw(ctx, player, this.getColor())
}
```

Notes:
- Some drops implement area-of-effect visual behaviours (e.g., nuke shockwave) but still derive from StaticEntity for placement and drawing.

---

## Integration points

- Game keeps a grid `enemies[row][col].within` (or other arrays) for spatial partitioning; MovingEntity.updateGridPlace keeps entities in the right cell.
- Weapons, effects and area checks iterate the grid to find nearby entities efficiently (see Weapon.forEachEnemy and Weapon._renderGrid helpers).
- Map methods (map.rightFree/topFree/leftFree/downFree) are used by attemptMoveAxis and by player/enemy movement to ensure tile-level walkability/height rules.

Where engines call these:
- Game.render loops: update player, enemies and projectiles each frame, calling MovingEntity / Projectile handle methods and draw routines.
- EnemyFactory spawns enemy instances and places them into the grid using spawn checks and updateGridPlace.

---

## Extending & maintenance notes

- Adding a new Movable entity:
  - Subclass MovingEntity and override behavior (render, updateStats, die, special movement).
  - Use updateGridPlace after movement so the entity stays in the proper cell.
  - If the entity can be pushed, ensure its attemptMoveAxis logic is compatible (usually inherited).

- Adding a new Drop or Static effect:
  - Subclass StaticEntity or DropSingleUse and implement tryPickup and render behavior.
  - Drops are appended to `enemyItemDrops` and the game loop calls their render method.

- When changing hitbox / sprite sizes:
  - Confirm placement math (draw uses hitbox.width/height).
  - If sprite visual size differs from hitbox, keep hitbox accurate for collision detection.

- Pathfinding and movement:
  - attemptMoveAxis provides a cheap push-and-resolve approach. For more robust navigation replace chase logic with pathfinding (A*, storing path nodes) and use Map for walkability — but keep updateGridPlace to maintain spatial partition.

---

## Where to look in the repository

- Entity: Code/javaScriptFiles/entity.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/entity.js
- StaticEntity: Code/javaScriptFiles/staticEntity.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/staticEntity.js
- MovingEntity (movement, collisions, grid): Code/javaScriptFiles/movingEntity.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/movingEntity.js
- Projectiles: Code/javaScriptFiles/projectiles/Projectile.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/projectiles/Projectile.js
- Drops: Code/javaScriptFiles/dropSingleUse.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/dropSingleUse.js