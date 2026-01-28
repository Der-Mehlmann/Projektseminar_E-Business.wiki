# Items & Equipment — Module documentation

This page documents items, equipment and weapons: where they live, how they are represented, how they are applied/leveled, and how they integrate with the player and the level-up system.

## Overview

- Primary locations:
  - Code/javaScriptFiles/item.js — base Item (icon, description, level)
  - Code/javaScriptFiles/equipment.js — Equipment (passive, per-frame update/apply)
  - Code/javaScriptFiles/equipments/* — concrete equipment implementations (dash, armor, haste, etc.)
  - Code/javaScriptFiles/weapons/* — weapons and weapon configs
  - Code/javaScriptFiles/lvlUpFactory.js — level-up / loot table that grants items/weapons
  - Player integration: Code/javaScriptFiles/player.js — equip, weaponSlots, equipmentSlots, effects application
- Responsibility:
  - Items are data objects (icon, description, level) and may be Weapons or Equipment.
  - Equipment modify player stats over time (update) or on apply (e.g., dash behavior, invincibility).
  - Weapons are Items with firing logic, projectiles and upgradeable stats.

---

## Item base class

Location: Code/javaScriptFiles/item.js

- Minimal base with icon, description and level.
- Provides lvlUp() which increments level and calls updateStats() if implemented.

Snippet:
```javascript name=Code/javaScriptFiles/item.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/item.js
export class Item {
    constructor(icon, description) {
        this.icon = icon
        this.description = description
        this.level = 1
    }

    lvlUp() {
        this.level++;
        if (typeof this.updateStats === 'function') {
            this.updateStats()
        }
    }
}
```

---

## Equipment

Location: Code/javaScriptFiles/equipment.js and Code/javaScriptFiles/equipments/*

- Equipment extends Item and is used for passive or active player modifiers (e.g., armor, damage, rapid fire, dash).
- Constructor standardizes: playerStatKey (the player property it modifies), valuePerLevel and currentAppliedValue.
- update(player, map, inputState) is called each frame by Player.render to keep effects in sync.
- apply(player, targetValue) applies the new value: it removes previous applied value from player[playerStatKey], adds new targetValue, and stores currentAppliedValue.

Key behavior:
```javascript name=Code/javaScriptFiles/equipment.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/equipment.js
export class Equipment extends Item {
    constructor(icon, description, level, name, playerStatKey, valuePerLevel) {
        super(icon, description);
        this.name = name;
        this.level = level;
        this.playerStatKey = playerStatKey;   // e.g. "speed" or "armor"
        this.valuePerLevel = valuePerLevel;   // Bonus per level
        this.currentAppliedValue = 0;
    }

    update(player, map, inputState) {
        if (!this.playerStatKey) return;
        let targetValue = this.level * this.valuePerLevel;
        if (this.currentAppliedValue !== targetValue) {
            this.apply(player, targetValue);
        }
    }

    apply(player, targetValue) {
        if (this.playerStatKey && player[this.playerStatKey] !== undefined) {
            // Remove old bonus
            player[this.playerStatKey] -= this.currentAppliedValue;
            // Add new bonus
            player[this.playerStatKey] += targetValue;
            this.currentAppliedValue = targetValue;
        }
    }
}
```

- Specialized equipment (Code/javaScriptFiles/equipments/*) override update/apply to implement bespoke logic (dash, invincibility, radius, etc.). Example: EquipmentDash implements performDash(player, map, inputState) and maintains static dashTrails for visualization.

Notes:
- Player.resetEquipmentEffects() exists to clear all equipment-based multipliers on reset.
- Equipment objects are stored in Player.equipmentSlots; acquiring equipment via Player.acquireEquipment will equip or level up existing equipment if same type.

---

## Weapons

Location: Code/javaScriptFiles/weapons/*

- Weapons extend Item and encapsulate shooting logic, cooldowns, projectile creation and rendering.
- Weapon.render(ctx, playerOne, performanceNow, enemies, map, gridWidth, enemyItemDrops, inputState, globalProjectiles) is the template method called every frame by Player.render for equipped weapons.
- Weapons manage their own projectile storage (grid or array) and provide helpers to render them.

Key responsibilities:
- update() — update weapon state (cooldown, burst timers); often a no-op except on lvlUp.
- shoot(...) — template that handles cooldown and calls _fireProjectile to instantiate projectiles.
- createProjectiles(...) / _instantiateProjectiles(...) — create projectile instances configured by weapon.
- renderProjectiles(...) — render and update projectiles (grid vs array storage handled).

Example header:
```javascript name=Code/javaScriptFiles/weapons/Weapon.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/Weapon.js
export class Weapon extends Item {
    constructor(icon, description, level, name, shooter, mapWidth, mapHeight, gridWidth, dmg, cooldown, range, piercing, maxLevel, startlevel, isSpecial, projectile, projectileConfig) {
        super(icon, description);
        this.name = name;
        this.shooter = shooter; // Player or Enemy
        this.dmg = dmg;
        this.cooldown = cooldown;
        this.range = range;
        this.projectile = projectile;
        this.projectileConfig = projectileConfig;
        this.projectiles = [];
        this.lastShotTime = 0;
        // ...
    }

    render(ctx, playerOne, performanceNow, enemies, map, gridWidth, enemyItemDrops, inputState = null, globalProjectiles = null) {
        this.update(performanceNow);
        this.shoot(playerOne, performanceNow, enemies, map.tilelength, gridWidth, inputState, enemyItemDrops, globalProjectiles);
        this.renderProjectiles(ctx, playerOne, performanceNow, enemies, map, gridWidth, enemyItemDrops);
        this.renderEffects(ctx, playerOne, performanceNow);
    }
}
```

- Weapons can be created via WeaponConfig.createWeapon(name, owner, ...). Player starts with a Bow weapon in slot 0 at spawn.

---

## Level-up factory & acquiring items/weapons

Location: Code/javaScriptFiles/lvlUpFactory.js

- LvlUpFactory handles rolling available items/weapons when the player levels up and provides a method to grant the selected item.
- When a new item is granted:
  - For Equipment: Player.acquireEquipment places it in the first empty equipment slot or levels an existing same-type equipment.
  - For Weapon: If weapon exists it levels up, else it's placed in an empty weapon slot.

Key points:
- lvlUpRoll(equipmentSlots, weaponSlots) chooses three candidate items/weapons for the player to pick from.
- Player.lvlUp() calls LvlUpFactory.lvlUpRoll(...) and increments player.level.

---

## UI integration

- Game.playerStats() updates HUD elements from Player.weaponSlots and Player.equipmentSlots (icons, names, levels).
- When a weapon or equipment is applied/leveled, its state is reflected in HUD via Game's methods.

---

## Where to look in the repository

- Item base: Code/javaScriptFiles/item.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/item.js
- Equipment base: Code/javaScriptFiles/equipment.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/equipment.js
- Equipments (concrete): Code/javaScriptFiles/equipments/  
  e.g. equipmentDash.js, equipmentInvincibility.js, equipmentArmor.js, equipmentHaste.js, etc.
- Weapons: Code/javaScriptFiles/weapons/  
  Weapon base and all weapon configs/implementations.
- Level-up & loot: Code/javaScriptFiles/lvlUpFactory.js
- Player integration: Code/javaScriptFiles/player.js — equip & weapon slot handling, per-frame equipment.update calls.