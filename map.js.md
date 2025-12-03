# Map Dokumentation

Die **Map**-Klasse (`Code/javaScriptFiles/map.js`) verwaltet die Darstellung der Spielwelt, das Laden der Kacheln (Tiles), die Minimap und die Kollisionserkennung. Die Kartendaten selbst werden mit dem **Tiled Map Editor** erstellt und als JSON exportiert. Die MiniMap wird als png gespeichert und immer komplett gezeichnet.

## 1. Map Klasse (`map.js`)

Diese Klasse ist das Herzstück der Welt-Logik.

### Konstruktor
Der Konstruktor initialisiert die Karte basierend auf den übergebenen `mapData` (aus der JSON-Datei).

*   **Parameter:**
    *   `mapData`: Das JSON-Objekt mit Breiten, Höhen und Layer-Daten.
    *   `FOV`: Field of View (Sichtfeld).
    *   `ctx`: Der Canvas Rendering Context zum Zeichnen.
*   **Funktionalität:**
    *   Lädt das Tileset-Bild: `Graphics/terrain_tiles_v2.png`.
    *   Lädt das Map-image: `Graphics/map1.png`.
    *   Berechnet Kacheln pro Zeile (`tilesPerRow`).
    *   Startet das Laden der Tile-Daten (`loadTileData`).

### Wichtige Methoden

#### `checkIfFree(mainEntityKoord, entityX, entityY, ...)`
Dies ist das zentrale Kollisionssystem. Es überprüft, ob sich eine Entität (z.B. Spieler) an eine bestimmte Position bewegen darf. Diese Überpüfung bezieht sich nur auf Map-Interne Hindernisse, nicht auf andere Entitys.

**Logik:**
1.  **Grenzen prüfen:** Stellt sicher, dass die Bewegung nicht aus der Karte hinausführt (`< 0` oder `> MapLong`).
2.  **Kachel-Ermittlung:** Berechnet, auf welcher Kachel die Entität aktuell steht (`mapTile1`) und auf welcher sie landen würde (`newMapTile1`).
3.  **Hitbox-Check:** Da eine Entität auf zwei Kacheln gleichzeitig stehen kann, wird oft auch eine zweite Zielkachel (`newMapTile2`) geprüft.
4.  **Entscheidung:** Wenn die Ziel-Kacheln als `walkable` markiert sind, wird die neue Koordinate zurückgegeben. Andernfalls wird die alte Koordinate zurückgegeben (Bewegung blockiert).

#### `findTile(x, y)`
Konvertiert Pixel-Koordinaten (x, y) in das entsprechende Kachel-Objekt im Grid.
*   `column = Math.floor(x / this.tilelength)`
*   `row = Math.floor(y / this.tilelength)`

#### `rightFree` / `topFree`  /  `leftFree` / `topdownFree`
Wrapper-Methoden für `checkIfFree`, um spezifische Richtungen (rechts, oben, links, rechts) einfacher abzufragen.

### `drawMiniMap`
Zeichnet oben links die MiniMap laut dem map1.png
Zeichnet den Spieler verhältnismäßig klein ein.
Die Enemys werden extern gezeichnet in der game.js, rufen jedoch trotzdem die Methode drawMiniEnemy aus map.js auf.

## 2. Kartenerstellung (Tiled)

Die Karten werden extern mit dem **Tiled Map Editor** erstellt. Die Projektdateien befinden sich im Ordner `Code/Tiled/`.

*   **Projektdatei:** `VampirioTestMap.tiled-project`
*   **Exportierte Daten:** `Map1.json`
    *   Enthält die Layer-Struktur (`layers`-Array) und die IDs der Kacheln (`data`-Array).
    *   Wird zur Laufzeit vom Spiel geladen, um zu wissen, wo Wände, Boden oder Objekte sind.

## 3. Assets

*   **Tileset:** `Graphics/terrain_tiles_v2.png`
    *   Dieses Bild enthält alle grafischen Bausteine für die Karte. Die `Map`-Klasse zerschneidet dieses Bild basierend auf der `tilelength` (Kachelgröße), um die Welt zu zeichnen.