# Weapons — Module documentation

This page documents the weapon system: the Weapon base class, weapon configuration, concrete weapon types, how weapons create/manage projectiles, cooldowns, targeting, piercing, and leveling.

## Overview

- Primary locations:
  - Code/javaScriptFiles/weapons/Weapon.js — Weapon base class and common logic
  - Code/javaScriptFiles/weapons/* — concrete weapon classes (BowWeapon, KnifeWeapon, FireballWeapon, MolotovWeapon, ShurikenWeapon, ThunderstrikeWeapon, BoomerangWeapon, AuraWeapon, etc.)
  - Code/javaScriptFiles/weapons/weaponConfig.js — factory that constructs configured weapons
  - Code/javaScriptFiles/projectiles/* — projectile classes used by weapons (BasicProjectile, FireballProjectile, MolotovProjectile, BoomerangProjectile, OrbitingProjectile, etc.)
  - Player integration: Player.render calls weapon.render for each equipped weapon
- Responsibility:
  - Weapon encapsulates firing logic (cooldowns, burst/barrage), target selection, projectile instantiation, projectile storage and rendering, and leveling behavior.

---

## Weapon base class

Location: Code/javaScriptFiles/weapons/Weapon.js

Key responsibilities:
- Hold weapon stats: dmg, cooldown, range, piercing, projectile class/config, level and maxLevel.
- Manage cooldowns and burst firing (supporting Equipment "Barrage" that adds extraProjectiles).
- Determine target: either nearest enemy (player weapon) or player (enemy weapon), or use facing direction.
- Instantiate projectiles using configuration and add them to the correct storage (grid for player, array for enemy).
- Render and update projectiles.

Important methods:
- constructor(...) — sets up stats, initializes projectile storage and calls updateStats()
- render(ctx, playerOne, performanceNow, enemies, map, gridWidth, enemyItemDrops, inputState, globalProjectiles)
  - Template method that calls update(), shoot(...), renderProjectiles(...), renderEffects(...)
- shoot(player, currentTime, enemies, tilelength, gridWidth, inputState, enemyItemDrops, globalProjectiles)
  - Handles cooldowns, burst handling, and triggers _fireProjectile(...)
- _fireProjectile(...) → determineTarget(), calculateDirection(), createProjectiles(...)
- createProjectiles(...) and _instantiateProjectiles(...) → produce Projectile instances and add them to storage
- renderProjectiles(...) → dispatch rendering to grid or array renderers (_renderGrid/_renderArray)

Relevant excerpts:
- shoot (cooldown + barrage)
```javascript name=Code/javaScriptFiles/weapons/Weapon.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/Weapon.js
shoot(player, currentTime, enemies, tilelength, gridWidth, inputState = null, enemyItemDrops = [], globalProjectiles = null) {
    const isPlayer = !(this.shooter instanceof Enemy);
    const effectiveCooldown = isPlayer && player.cooldownMultiplier ? this.cooldown * player.cooldownMultiplier : this.cooldown;

    if (this.burstRemaining > 0) {
        if (currentTime - this.burstTimer >= this.burstDelay) {
            this.burstTimer = currentTime;
            this.burstRemaining--;
            this._fireProjectile(player, currentTime, enemies, tilelength, gridWidth, globalProjectiles);
        }
        return;
    }

    if (currentTime - this.lastShotTime < effectiveCooldown) {
        return;
    }
    this.lastShotTime = currentTime;

    if (isPlayer && player.extraProjectiles && player.extraProjectiles > 0) {
        this.burstRemaining = player.extraProjectiles;
        this.burstTimer = currentTime;
    }

    this._fireProjectile(player, currentTime, enemies, tilelength, gridWidth, globalProjectiles);
}
```

- createProjectiles / _instantiateProjectiles (config-driven projectile creation)
```javascript name=Code/javaScriptFiles/weapons/Weapon.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/Weapon.js
createProjectiles(target, direction, currentTime, tilelength, gridWidth, player, globalProjectiles) {
    const ProjectileClass = this.projectile;
    const isPlayer = !(this.shooter instanceof Enemy);
    const cellSize = gridWidth * tilelength;
    const gridMapTile = isPlayer ? {
        column: Math.max(0, Math.floor(this.shooter.globalEntityX / cellSize)),
        row: Math.max(0, Math.floor(this.shooter.globalEntityY / cellSize))
    } : {};

    const projectiles = this._instantiateProjectiles(ProjectileClass, direction, gridMapTile, currentTime, isPlayer);

    for (let projectile of projectiles) {
        if (this.shooter instanceof Enemy && globalProjectiles) {
            projectile.addTo(globalProjectiles);
        } else {
            projectile.addTo(this.projectiles);
        }
    }
}

_instantiateProjectiles(ProjectileClass, direction, gridMapTile, currentTime, isPlayer) {
    const extendedConfig = { ...this.projectileConfig, shooter: this.shooter };
    const effectiveDamage = isPlayer && this.shooter.damageMultiplier ? this.dmg * this.shooter.damageMultiplier : this.dmg;
    const projectile = new ProjectileClass(this.shooter.globalEntityX, this.shooter.globalEntityY, direction, effectiveDamage, extendedConfig, gridMapTile, currentTime, !isPlayer );
    return [projectile];
}
```

- Targeting helpers:
  - determineTarget(player, enemies): returns nearest enemy (player weapon), 'facing' marker if useFacingDirection, or player for enemy weapons.
  - findClosestEnemy(enemies): scans grid for closest enemy within range.
  - calculateDirection(target): returns normalized direction vector to target or uses shooter.facingDirection for 'facing'.

---

## Weapon storage & projectile rendering

- Player weapons use a grid storage for projectiles: this.projectiles[row][column].within arrays. This keeps projectile-enemy collision checks localized.
- Enemy weapons use a simple array for projectiles (this.projectiles) since they are fewer and global.

- renderProjectiles delegates to:
  - _renderGrid — iterates grid and calls handleProjectile on each projectile
  - _renderArray — iterates array for enemy projectiles

Projectile base handles movement, drawing and collision in Code/javaScriptFiles/projectiles/Projectile.js.

---

## WeaponConfig — factory & presets

Location: Code/javaScriptFiles/weapons/weaponConfig.js

- Central factory that maps weapon names to configured classes, stats and projectile types.
- Example: "Bow" → BowWeapon configured with BasicProjectile, damage 40, cooldown 875 ms, range 1000, piercing 0, etc.
- Use WeaponConfig.createWeapon(name, shooter, mapWidth, mapHeight, gridWidth, level) to instantiate weapons consistently.

WeaponConfig excerpt:
```javascript name=Code/javaScriptFiles/weapons/weaponConfig.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/weaponConfig.js
case "Bow":
    return new BowWeapon("./Graphics/equipmentIcons/PNG/2.png", "Fast piercing arrows", level, "Bow", shooter, mapWidth, mapHeight, gridWidth, 40, 875, 1000, 0, 20, 1, false, BasicProjectile, { /* projectileConfig */ });
```

---

## Concrete weapons

- BowWeapon: fast, piercing arrows (uses BasicProjectile)
- KnifeWeapon: melee-style short-range high-fire-rate (uses BasicProjectile or specialized projectile)
- FireballWeapon: ranged AoE projectile (FireballProjectile explodes on impact)
- MolotovWeapon: throws MolotovProjectile that spawns area effects
- ShurikenWeapon: orbiting projectiles (maintains own array and initialization)
- BoomerangWeapon, ThunderstrikeWeapon, AuraWeapon: specialized behaviours implemented in their classes

Each concrete weapon may override updateStats(), renderEffects(), _instantiateProjectiles(), or other methods to provide unique behavior (e.g., shuriken pre-spawned orbiters, molotov spawning burning area instances, boomerang returning, thunderstrike area strike logic).

---

## Leveling & stats

- Weapons extend Item and inherit lvlUp() which increments level and calls an updateStats() method if defined.
- Each weapon has updateStats() to recompute stats when level changes (damage, cooldown, projectile config).
- LvlUpFactory contains available weapon instances when rolling level-up options; acquiring the same weapon will call lvlUp on the existing slot instead of adding duplicate.

---

## Integration with Player and Enemies

- Player owns weaponSlots; Player.render() calls weapon.render(...) for each equipped weapon every frame.
- Enemies may also own weapons (this.weapon) and call weapon.render(...) inside Enemy.render. Enemy weapons have the shooter set to the enemy instance and their projectiles are handled appropriately (isEnemy flag).
- Weapons respect player equipment multipliers: effective cooldown uses player.cooldownMultiplier and damage multipliers multiply base damage when instantiating projectiles.

---

## Where to look in the repository

- Weapon base & helpers: Code/javaScriptFiles/weapons/Weapon.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/Weapon.js
- Weapon factory: Code/javaScriptFiles/weapons/weaponConfig.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/weaponConfig.js
- Concrete weapons: Code/javaScriptFiles/weapons/*.js
- Projectiles: Code/javaScriptFiles/projectiles/*.js