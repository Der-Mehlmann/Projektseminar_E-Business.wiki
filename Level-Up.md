# Level‑Up & Stats — Dokumentation

Diese Seite beschreibt das Level‑Up‑System, wie XP berechnet wird, wie Level‑Up‑Auswahl (Cards) erzeugt wird, wie Items/Equipment/Waffen gelevelt werden und welche Hooks im Code relevant sind. Außerdem gibt es Hinweise zum Balancing, zur Erweiterung (neue Items/Waffen) und zur UI‑Integration.

---

## Wo im Code

- Player: `Code/javaScriptFiles/player.js` — XP, lvlUp(), getXpForNextLevel(), collectXp(), acquireEquipment()  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/player.js
- Level‑Up Factory: `Code/javaScriptFiles/lvlUpFactory.js` — Auswahl/Verteilung von Items/Waffen beim Level‑Up  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/lvlUpFactory.js
- Item / Equipment Basis: `Code/javaScriptFiles/item.js` & `Code/javaScriptFiles/equipment.js` — lvlUp(), update(), apply()  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/item.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/equipment.js
- Weapons: `Code/javaScriptFiles/weapons/Weapon.js` & `Code/javaScriptFiles/weapons/weaponConfig.js` — weapon.lvlUp(), updateStats(), createWeapon()  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/Weapon.js  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/weapons/weaponConfig.js

---

## Ablauf beim Level‑Up (High‑Level)

1. Spieler sammelt XP → `player.collectXp(xpAmount)` erhöht `player.xp` und `Game.totalXP`.
2. Wenn `player.xp >= player.xpForNextLevel`, wird:
   - `player.xp -= player.xpForNextLevel` (Rest‑XP bleiben erhalten)
   - `player.lvlUp()` aufgerufen.
3. `player.lvlUp()` erhöht `player.level`, ruft die Level‑Up‑UI auf und delegiert an `LvlUpFactory.lvlUpRoll(...)`, die drei Upgrade‑Karten auswählt.
4. Spieler klickt ein Card/Knopf → `LvlUpFactory.lvlUpButton(...)` ruft `PlayerOne.acquireEquipment(value)` (value ist entweder ein Equipment‑Objekt oder eine Weapon‑Instanz).
5. `acquireEquipment(...)` legt das Item in einen freien Slot oder erhöht das Level einer bereits vorhandenen gleichen Itemklasse/Waffe.

Wichtige Player‑Methoden (Auszug):
```javascript name=Code/javaScriptFiles/player.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/player.js
collectXp(xpAmount) {
    this.xp += xpAmount;
    Game.totalXP += xpAmount;
    this.xp = Math.floor(this.xp)
    if (this.xp >= this.xpForNextLevel) {
        this.xp -= this.xpForNextLevel;
        this.lvlUp();
    }
    localStorage.setItem("gameXP", (parseInt(localStorage.getItem("gameXP") || "0") + xpAmount).toString());
    Game.hudXpProgress.value = this.xp;
}
```

---

## XP‑Kurve / Formel

Die Funktion, die XP‑Anforderungen berechnet, ist in `player.getXpForNextLevel()` implementiert. Sie verwendet eine stückweise Funktion, die frühe Level schnell erreichbar macht und später langsamer werden lässt:

```javascript name=Code/javaScriptFiles/player.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/player.js
getXpForNextLevel() {
    const l = this.level;
    if (l === 1) return 5;
    if (l === 2) return 8;
    if (l === 3) return 12;
    if (l <= 6) return 14 + (l - 3) * 6;   // L4=20, L5=26, L6=32
    if (l <= 10) return 40 + (l - 6) * 10; // L7=50 ... L10=80
    if (l <= 14) return 170 + (l - 10) * 30;// L11=200 ... L14=290
    return 320 + (l - 14) * 45;             // Super‑late growth
}
```

Hinweis:
- Frühe Level: sehr niedrig (1..3) → schnelle Progression
- Mittlere Level: moderates Wachstum
- Späte Level: deutlich langsamer, um Grinding zu begrenzen

Empfehlung fürs Balancing: Passe Werte in dieser Funktion an, falls du anderes Tempo möchtest (z. B. flacher für Casual, steiler für Hardcore).

---

## Level‑Up‑Auswahl (LvlUpFactory)

`LvlUpFactory` baut zwei Pools: Equipment‑Objekte und Weapons‑Objekte. Beim Level‑Up werden drei zufällige Eintr��ge aus der kombinierten Liste gezogen und als Auswahl angezeigt.

Wesentliche Punkte aus dem Konstruktor / Auswahl:

```javascript name=Code/javaScriptFiles/lvlUpFactory.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/lvlUpFactory.js
this.equipmentObjekte = [ new EquipmentArmor(...), new EquipmentDamage(...), new EquipmentDash(...), ... ]
this.weaponObjekte = [ WeaponConfig.createWeapon("Bow", PlayerOne, ...), WeaponConfig.createWeapon("Knife", ...), ... ]

lvlUpRoll(equipmentSlots, weaponSlots) {
    this.lvlRolled.clear()
    let equipmentSlotsFull = this.checkSlotsFull(equipmentSlots)
    let weaponSlotsFull = this.checkSlotsFull(weaponSlots)
    if (equipmentSlotsFull) {
        this.equipmentObjekte = []
        for (let j = 0; j < equipmentSlots.length; j++) {
            this.equipmentObjekte[j] = equipmentSlots[j]
        }
    }
    if (weaponSlotsFull) {
        this.weaponObjekte = []
        for (let i = 0; i < weaponSlots.length; i++) {
            this.weaponObjekte[i] = weaponSlots[i]
        }
    }
    let allObj = this.equipmentObjekte.concat(this.weaponObjekte)

    while (this.lvlRolled.size < 3) {
        const lvlZufall = Math.floor(Math.random() * allObj.length)
        this.lvlRolled.add(allObj[lvlZufall]);
    }
    // UI: populates lvl1Button/Img/Text with chosen items
}
```

Wesentliche Regeln:
- Wenn alle Equipment‑Slots voll sind, werden nur vorhandene Equipment‑Objekte als Optionen (für Upgrades) verwendet.
- Wenn alle Weapon‑Slots voll sind, analog für Waffen.
- Die Auswahl ist zufällig; `lvlRolled` ist ein Set, damit keine Duplikate in den drei Optionen erscheinen.

UI Binding:
- `LvlUpFactory` setzt `lvl1Button`, `lvl2Button`, `lvl3Button` und deren `img`/`title`/`innerHTML`.
- Buttons rufen `LvlUpFactory.lvlUpButton(...)`, welches `PlayerOne.acquireEquipment(value)` ausführt.

---

## Was passiert beim Erwerb / Leveln eines Items oder einer Waffe

- Items (Equipment) erben von `Item` und `Equipment`. Standardverhalten für Level‑Up bei Items/Waffen:

Item.lvlUp:
```javascript name=Code/javaScriptFiles/item.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/item.js
lvlUp() {
    this.level++;
    if (typeof this.updateStats === 'function') {
        this.updateStats()
    }
}
```

Equipment.update / apply:
- Equipment führt `update(player, map, inputState)` im Player.render jeden Frame aus; `update()` berechnet `targetValue = level * valuePerLevel` und ruft `apply(player, targetValue)` wenn nötig.
- `apply()` entfernt alten Bonus und addiert neuen Wert (siehe equipment.js).

Weapon.lvlUp:
- `Weapon.lvlUp()` ruft `Item.lvlUp()` und `updateStats()` der Waffe, die Schaden, Cooldown, Range oder Projectile‑Config anpasst (siehe z. B. `FireballWeapon.updateStats()`).

Konsequenzen:
- Wenn `acquireEquipment()` ein Objekt vom Typ Equipment erhält und bereits ein Inventory‑Slot mit gleicher Klasse existiert, wird nicht ein neuer Slot gefüllt — stattdessen wird `lvlUp()` aufgerufen (d. h. Upgrade).
- Für Waffen gilt dasselbe: wenn gleiche Waffe bereits ausgerüstet → lvlUp(), sonst in freien Slot legen.

---

## UI & HUD Integration

- Nach Level‑Up muss HUD aktualisiert werden (Weapon icons/levels per `Game`).
- `player.lvlUp()` ruft `Game.lvlUPshow()` (UI‑Fading/modal) und `LvlUpFactory.lvlUpRoll(...)`.
- Game aktualisiert HUD‑Elemente z. B.:
  - `document.getElementById("PsWeapon1").src = this.PlayerOne.weaponSlots[0].icon;`
  - `document.getElementById("applied3").innerHTML = "– Level: " + this.PlayerOne.equipmentSlots[2].level`

Tipp: Kapsle diese DOM‑Updates in `Game.ui`-Funktionen, damit Templates und Tests einfacher sind.

---

## Balancing‑Tipps & Patterns

- Waffen- & Equipment‑Scaling:
  - Definiere für jede Waffe/Equipment klare `updateStats()` Regeln (z. B. +dmg, -cooldown, +range).
  - Achte auf exponentielles Wachstum: vermeide, dass damage und cooldown beide linear steigen/sinken ohne Abwägung.
- Drop‑/Level‑Geschwindigkeit:
  - Wenn Level‑Ups zu häufig oder zu selten kommen: passe `getXpForNextLevel()` an oder erhöhe/vermindere XP pro Gegner/Drop.
- Rares vs Common:
  - Implementiere Seltenheitsgewichtung in `LvlUpFactory` (z. B. öfter EquipmentDamage als Invincibility).
- Max Level:
  - Waffen haben `maxLevel` (z. B. 20). Stelle sicher, dass `acquireEquipment()` nicht `lvlUp()` über das Limit hinaus erlaubt (prüfen/ignorieren).

---

## Erweiterungen & Custom Cards

Wenn du neue Level‑Up Karten (z. B. Skills, Perks) hinzufügen willst:

1. Implementiere Klasse:
   - Für passive Boni: erstelle `class NewEquipment extends Equipment` und überschreibe `update()`/`apply()` oder `updateStats()`.
   - Für Waffen: erstelle neue Weapon‑Klasse (oder konfiguriere via `WeaponConfig`) und implementiere `updateStats()` für Level‑Scaling.
2. Registriere in `LvlUpFactory`:
   - Füge dein Equipment/Waffe zur `this.equipmentObjekte` / `this.weaponObjekte` Liste.
3. Optional: füge Gewichtung / Bedingungen:
   - Bei Bedarf filtere aus der Pool‑Liste Items nach Level, Spielphase, oder gewichte die Zufallsauswahl.
4. UI: Füge Icon und Beschreibung (icon path, description) damit `lvl1Button` die richtige Anzeige nutzt.