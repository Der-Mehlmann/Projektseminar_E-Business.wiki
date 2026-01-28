# Spielerhandbuch — Kurzanleitung & Spielmechaniken

Dieses Handbuch erklärt alles Wichtige für Spieler: Steuerung, HUD, Waffen, Projektilverhalten, Gegnertypen, Items/Drops, Level‑Up‑Mechanik und nützliche Tipps. Kein Entwickler‑Kram — nur, was du als Spieler wissen musst.

---

## Schnellstart / Ziel
- Du steuerst einen Helden in einer top‑down Welt, bekämpfst Gegner, sammelst XP und Items, verbesserst Waffen und Ausrüstung.
- Ziel: Überleben, leveln, stärkere Waffen/Equipment sammeln und länger in der Spielwelt bestehen.

---

## Steuerung (Standard)
- Bewegung: Pfeiltasten oder WASD  
- Dash / Ausweichrolle: Leertaste (wenn Dash‑Equipment ausgerüstet)  
- Angriff / Schießen: Automatisch 
- Level‑Up‑Auswahl: Klick auf eine der drei angebotenen Karten bei einem Level‑Aufstieg  
- UI/Interaktion: Maus klicken

---

## HUD — Was du siehst und was es bedeutet
- Lebensleiste (HP): aktuelle und maximale Lebenspunkte.  
- XP‑Leiste: Fortschritt zum nächsten Level.  
- Waffen‑Slots: Icons deiner aktuell ausgerüsteten Waffen (Slot 1–4).  
- Equipment‑Slots: aktive Ausrüstungs‑Effekte (z. B. Dash, Haste, Armor).  
- Minimap: kleine Karte mit deiner Position (rotes Quadrat).  
- Boden‑Drops: Items auf dem Boden werden automatisch eingesammelt, wenn du nah genug bist (abhängig von Pickup‑Radius).

---

## Bewegung & Kollisionshinweise
- Die Welt ist tile‑basiert: Manche Flächen sind nicht begehbar (Wände, Hindernisse).  
- Dash (falls vorhanden) hilft, schnell aus brenzligen Situationen zu entkommen.  
- Manche Umgebungen enthalten Höhen oder Barrieren — visuelle Hinweise beachten.

---

## Waffen — Überblick für Spieler

Du kannst mehrere Waffen tragen. Jede hat eigenes Verhalten: Schaden, Reichweite, Feuerrate, Spezialeffekt. Wähle und level sie je nach Spielstil.

Wichtige Waffen (Kurzbeschreibung):
- Bow (Bogen): schnelle, direkte Pfeile; gute Reichweite; zuverlässig.  
- Knife (Messer): Kurze Reichweite, sehr schnell; ideal im Nahkampf.  
- Fireball: langsame Kugel, explodiert bei Treffer — stark gegen Gruppen.  
- Molotov: Wurf, hinterlässt brennende Fläche (Schaden über Zeit).  
- Boomerang: Kommt zurück; trifft ggf. mehrfach.  
- Shuriken: Orbitierende Wurfsterne um dich herum — gut für Nahkampf/Selbstschutz.  
- Thunderstrike / Aura: Spezialfähigkeiten mit Flächenwirkung, kein klassisches Projektil.

---

## Statistiktabellen

Die folgenden Tabellen fassen die spielrelevanten Basis‑Stats zusammen — nützlich für Build‑Entscheidungen und Verständnis der Effekte.

### Waffen — Basis‑Stats

| Waffe         | Base Damage | Cooldown (ms) | Range (px) | Piercing | Projektil / Effekt | Kurzbeschreibung |
|---------------|-----------:|--------------:|----------:|:--------:|--------------------|------------------|
| Bow           | 40         | 875           | 1000      | 0        | BasicProjectile    | Schneller Pfeil, zuverlässig, gute Reichweite |
| Knife         | 20         | 420           | 550       | 0        | BasicProjectile    | Schnell, kurze Reichweite, gut für Nahkampf |
| Fireball      | 80         | 1800          | 1500      | 0        | FireballProjectile | Explodierender Kugel, AoE gegen Gruppen |
| Molotov       | 20         | 1800          | 600       | 0        | MolotovProjectile  | Wurf, erzeugt brennende Fläche (DoT) |
| Boomerang     | 35         | 1500          | 800       | 5        | BoomerangProjectile| Rückkehrendes Projektil, trifft mehrfach |
| Shuriken      | 30         | 120           | 700       | 999      | OrbitingProjectile | Orbitierende Projektile, sehr gut defensiv |
| Thunderstrike | 60         | 1300          | 300       | 0        | direkter Effekt    | Blitz‑/Flächenschlag (kein klass. Projektil) |
| Aura          | 16         | 1000          | 170       | 0        | Flächen‑Effekt     | Schaden in Nahbereich (aura), kontinuierlich |

> Hinweise: Waffen skalieren beim Level‑Up (Damage, Cooldown, Range, Projektileffekte). Konkrete Werte können per Waffe variieren.

---

### Projektile — Typische Config‑Werte (Beispiele)

| Projektiltyp                | Speed        | Size (px) | Duration (ms) | Piercing | Spezial |
|----------------------------:|:------------:|:---------:|:-------------:|:--------:|:--------|
| BasicProjectile (Bow)       | 6            | 10        | 3000          | 0        | Standardpfeil (Bild: pfleil.png) |
| BasicProjectile (Knife)     | 9            | 20        | 2000          | 0        | Schnell, kürzere Lebenszeit |
| FireballProjectile          | 5            | 90        | 3000          | 0        | Explodiert bei Treffer, explosionRadius ≈150 |
| MolotovProjectile           | ~400 (Wurf)  | 30        | 5000          | 0        | Landet und erzeugt DoT‑Fläche (dotRadius/dmg/interval) |
| BoomerangProjectile         | 7            | 24        | 3000          | (var)    | Fliegt hinaus und ggf. zurück; trifft mehrfach |
| OrbitingProjectile (Shuriken)| orbitSpeed ≈1.5 | 24    | n/a (orbital) | sehr hoch | Orbitiert um Spieler; guter Schutz gegen Nahkampf |

> Diese Werte stammen aus typischen Konfigurationen der Waffen; manche Waffen haben abgewandelte Projektile mit eigenen Parametern (z. B. Explosion‑Radius, DoT‑Werte).

---

### Gegner — Rollen & Spielrelevante Eigenschaften

Für Spieler sind folgende, nicht rein numerische, Infos hilfreich (HP/Speed/Damage variieren mit Level):

| Gegnertyp            | Rolle         | Verhalten / Gefährlichkeit | Typische Drops / Hinweise |
|---------------------:|:-------------:|:---------------------------:|:-------------------------|
| Slime                | Nahkämpfer    | Einfacher Gegner, läuft direkt auf dich zu | XP, gelegentl. kleine Drops |
| Hexe (Witch)         | Fernkampf     | Schießt Feuerbälle; hält Abstand | XP, evtl. Fireball‑Art als Drop |
| Reiter               | Mobil/Tank    | Schneller, kann hohen Kontakt‑Schaden verursachen | Mehr XP / bessere Drops |
| Sensenmann (Reaper)  | Spezial       | Stärkere Angriffe, evtl. Flächenschaden | Wertvolle Drops möglich |
| Schatzgoblin         | Flink / Dropper| Weicht aus, droppt oft bessere Einzelbelohnungen | Hohe Drop‑Chance auf InstantLevel |
| Gepanzerter Ritter   | Tank          | Langsam, hoher HP/Armor | Schwieriger zu töten, lohnt AoE/DPS |
| Skelett              | Standard      | mittelstark, kann variieren | Standard‑XP / Items |

> Hinweis: Exakte HP/Schaden/Speed skaliert mit Map‑Level und Gegnerlevel. Priorisiere Schützen und Spezialgegner; Schatzgoblins sind lohnenswert zu jagen.

---

## Projektil‑ und Waffen‑Tipps (Spieler‑Praxis)
- Feuerbälle / Molotovs sind ideal, um Gruppen zu kontrollieren.  
- Boomerang ist effektiv, wenn du Gegner in einer Linie stehen hast oder um ein Rückschlag‑Setup zu nutzen.  
- Shuriken/Aura sind gut, wenn du eher Nahkampfspiel spielst — sie bieten passiven Schutz.  
- Rapid Fire + Extra Projectile (Equipment) erzeugt starke Burst‑DPS‑Combos.

---

## Ausrüstung & Drops (Kurz)
- Heil‑Items: sofortige Heilung.  
- AttackBoost: temporär erhöhter Schaden (sichtbar durch rotes Leuchten).  
- XpMagnet: zieht XP an.  
- Freeze: friert Gegner in Radius ein.  
- Nuke: großflächige Zerstörung (selten).  
- InstantLevel: sofortiger Level‑Sprung (sehr wertvoll).

---

## Level‑Up & XP (Spielmechanik, kurz)
- XP sammeln → bei Erreichen der Schwelle Level‑Up.  
- Du bekommst 3 Karten (Waffe/Equipment) — wähle eine.  
- Gleiche Waffe/Equipment levelt stattdessen (wird stärker).  
- Wähle je nach Bedarf: Überleben (HP/Armor) vs DPS (Damage/Cooldown).

---

## Heilen & Überleben (Spielerhinweise)
- Sammle Heil‑Drops aktiv; MaxHealth erhöht Überlebenszeit dauerhaft.  
- Vorsicht in Gruppen: setze AoE oder Abstand ein.  
- Nutze Dash/Invincibility in kritischen Momenten.

---

## Nützliche Spieltipps
- Kombiniere Waffen und Equipment: viele Synergien möglich (z. B. Rapid Fire + Extra Projectile).  
- Finde und nutze seltene Drops (InstantLevel, Nuke) — können Run entscheidend verbessern.  
- Falls du oft stirbst: priorisiere HP/Armor oder defensive Equipment.

---

## FAQ (Kurz)
- Wie bekomme ich neue Waffen?  
  → Beim Level‑Up oder als Drop; gleiche Waffen werden gelevelt.  
- Was ist besser: mehr Schaden oder mehr HP?  
  → Anfänger: Überleben (HP/Armor). Fortgeschrittene: DPS + Cooldown‑Reduktion.  
- Kann ich mehrere gleiche Items haben?  
  → Du kannst sie nicht doppelt ausrüsten — bekommst stattdessen ein Upgrade (lvlUp) des vorhandenen Items.

---

## Abschließende Hinweise
- Experimentiere mit Builds — das Spiel belohnt Synergien.  
- Probiere verschiedene Waffen‑/Equipment‑ Kombinationen, um deinen Spielstil zu finden.  

# Viel Spaß beim Spielen!