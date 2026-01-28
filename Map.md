# Map — Module documentation

This page documents the Map module used by the game: responsibilities, public API, internal data layout, how to instantiate and render the map, and notes about tilesets, collisions and the minimap.

## Overview

- Location: Code/javaScriptFiles/map.js (Map class implementation)
- Responsibility:
  - Loading map data produced by the map editor (tiles + tilesets + layers),
  - Converting map JSON/layer arrays into an internal tile grid,
  - Rendering the visible area to the main canvas (tile rendering and partial-tile clipping),
  - Rendering the minimap image + player indicator,
  - Collision checks for entities using tile-based walkability/height.

Reference source (implementation): Code/javaScriptFiles/map.js  
(see code snippets below for the key methods and constructor).

---

## Map class — constructor & core fields

Constructor signature:
```javascript
export class Map {

    constructor(mapData, png, FOVwidth, FOVheight, ctx) {
        this.mapWidthTile = mapData.width
        this.mapHeightTile = mapData.height
        this.tilelength = mapData.tilewidth
        this.miniMapWidth = 200
        this.miniMapHeight = 150
        this.miniMapX = 10
        this.miniMapY = 60
        this.mapImage = new Image()
        this.miniMapLoaded = false
        ...
        this.mapDataTiles = mapData.layers
        this.mapDataTilesetsData = mapData.tilesets
        this.tilesetImage = []
        this.tilesSetsLoaded = []
        this.tileDataLoaded = false
        this.tileData = []
        this.tilesPerRow = []
        ...
        this.FOVwidth = FOVwidth
        this.FOVheight = FOVheight
        this.ctx = ctx
        ...
        this.mapImage.src = png
    }
}
```
(From repository: Code/javaScriptFiles/map.js — constructor lines)
```javascript name=Code/javaScriptFiles/map.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L4-L20
export class Map {

    constructor(mapData, png, FOVwidth, FOVheight, ctx) {
        this.mapWidthTile = mapData.width
        this.mapHeightTile = mapData.height
        this.tilelength = mapData.tilewidth
        this.miniMapWidth = 200
        this.miniMapHeight = 150
        this.miniMapX = 10
        this.miniMapY = 60
        this.mapImage = new Image()
        this.miniMapLoaded = false
        this.mapImage.onload = () => {
            this.miniMapTilePixelSizeX = this.mapImage.width / this.mapWidthTile
            this.miniMapTilePixelSizeY = this.mapImage.height / this.mapHeightTile
            this.mapCutHeight = this.miniMapTileView * this.miniMapTilePixelSizeY
            this.mapCutWidth = this.miniMapTileView * this.miniMapTilePixelSizeX
            this.miniMapLoaded = true
        }
        this.mapDataTilesets = mapData.tilesets.length
        /*...*/
    }
    /*...*/
}
```

Key constructor inputs:
- mapData: map JSON (Tiled-style) — must include width/height/tilewidth, layers named (e.g. "Hoehe0","Hoehe1","Hoehe2","Wall","Design"), and tilesets array.
- png: URL to the minimap image (full map image) used to draw the minimap.
- FOVwidth / FOVheight: viewport pixel size used for drawing main canvas.
- ctx: canvas 2D rendering context to draw into.

Important fields:
- tilelength — size of tiles in pixels.
- mapWidthTile / mapHeightTile — dimensions in tiles.
- tileData — internal 2D array of tiles with meta (walkable/height/tileset coords).
- tilesetImage[] — array of HTMLImageElements for tilesets.
- mapImage — image used to draw minimap.

---

## Tile data loading & decoding

The Map reads layers and tilesets, and builds an internal tileData grid that stores:
- walkable (boolean)
- height (tile height layers)
- linkToTileSet / tileSetX / tileSetY / etc (to draw the correct tile from the tileset image)

See loadTileData for logic that maps layer arrays into tileData entries (handles layers named Hoehe0/1/2, Wall, Design, etc):
```javascript name=Code/javaScriptFiles/map.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L111-L136
export class Map {
    /*...*/
    loadTileData(mapData, tilesetImage) {
        let hoehe0 = null
        let hoehe1 = null
        let hoehe2 = null
        let wall = null
        let design = null
        let tileSetNrDesign
        for (let i = 0; i < this.mapDataTiles.length; i++) {
            switch (this.mapDataTiles[i].name) {
                case "Hoehe0":
                    hoehe0 = this.mapDataTiles[i].data
                    break;
                case "Hoehe1":
                    hoehe1 = this.mapDataTiles[i].data
                    break;
                case "Hoehe2":
                    hoehe2 = this.mapDataTiles[i].data
                    break;
                case "Wall":
                    wall = this.mapDataTiles[i].data
                    break;
                case "Design":
                    design = this.mapDataTiles[i].data
                    break;
            }
        }
        for (let i = 0; i < this.mapHeightTile; i++) {
            /*...*/
    }
    /*...*/
}
```

Notes:
- The implementation expects specific layer names and order. If you use other layer names from Tiled, update the switch mapping.
- Tileset selection uses tile global ids and firstgid to map to the correct tileset image.

---

## Rendering: main canvas (draw & drawTile)

Rendering strategy:
- Determine left/top border based on player global coordinates and FOV to calculate which tiles intersect the viewport.
- For each tile row/column in the viewport, compute source tile rectangle from the tileset image and draw partial tiles where the viewport does not align with tile boundaries (subpixel clipping avoided by integer math).

Key draw / drawTile methods (truncated for clarity):
```javascript name=Code/javaScriptFiles/map.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L215-L340
export class Map {
    /*...*/
    drawTile(tileRowWalker, tileColumnWalker, leftBorder, topBorder, i, j) {
        i = Math.floor(i);      //subPixelRendering, ohne das gibt es weiße Linien auf dem Canvas
        j = Math.floor(j);
        if (!(this.isTileOutOfBorder(tileRowWalker, tileColumnWalker))) {
            let leftOffset = this.tilelength - this.offsetToBorder(leftBorder)
            let topOffset = this.tilelength - this.offsetToBorder(topBorder)
            let tile = this.tileData[tileRowWalker][tileColumnWalker]
            this.ctx.drawImage(this.tilesetImage[tile.linkToTileSet.index],                                      //Datei aus der das Tile stammt
                tile.tileSetX + leftOffset,                                               //X Koordinate im TileSet
                tile.tileSetY + topOffset,                                               //Y Koordinate im TileSet
                /*...*/
    }
    /*...*/
    draw(player) {
        if (this.miniMapLoaded && this.tilesSetsLoaded.every(v => v === true) && this.tileDataLoaded) {
            let leftBorder = Math.floor(player.globalEntityX + (player.hitbox.width / 2) - this.FOVwidth / 2)
            let topBorder = Math.floor(player.globalEntityY + (player.hitbox.height / 2) - this.FOVheight / 2)
            let tileRow = Math.floor(topBorder / this.tilelength)
            let tileRowWalker = tileRow
            let tileColumn = Math.floor(leftBorder / this.tilelength)
            let tileColumnWalker = tileColumn

            this.drawTile(tileRowWalker, tileColumnWalker, leftBorder, topBorder, 0, 0)                // draw top-left tile

            for (let i = this.offsetToBorder(leftBorder); i < this.FOVwidth; i += this.tilelength) {
                tileColumnWalker++
                /*...*/
    }
    /*...*/
}
```

Tips:
- draw uses integer rounding (Math.floor) to prevent flicker caused by subpixel rendering.
- offsetToBorder() computes how much of a tile is already "cut off" by the viewport edge.

---

## Minimap

- The minimap uses a pre-rendered PNG (`png` parameter) of the whole map for a visually cheap minimap.
- drawMiniMap computes an image sub-rectangle so the player remains centered (within limits at map edges) and draws a red rectangle/point for player position.

See drawMiniMap:
```javascript name=Code/javaScriptFiles/map.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L297-L317
export class Map {
    /*...*/
    drawMiniMap(player) {
        if (!this.miniMapLoaded) return
        this.ctx.fillStyle = 'black'
        this.ctx.fillRect(this.miniMapX - 4, this.miniMapY - 4, this.miniMapWidth + 8, this.miniMapHeight + 8)
        ...
        let startTileX = player.globalEntityX / this.tilelength - this.miniMapTileView / 2
        let startTileY = player.globalEntityY / this.tilelength - this.miniMapTileView / 2
        startTileX = Math.max(0, Math.min(startTileX, this.mapWidthTile - this.miniMapTileView))
        startTileY = Math.max(0, Math.min(startTileY, this.mapHeightTile - this.miniMapTileView))
        startTileX = Math.floor(startTileX)
        startTileY = Math.floor(startTileY)

        this.ctx.drawImage( // MiniMap-Ausschnitt zeichnen
            this.mapImage,
            startTileX * this.miniMapTilePixelSizeX, startTileY * this.miniMapTilePixelSizeY,
            this.mapCutWidth, this.mapCutHeight,
            this.miniMapX, this.miniMapY,
            this.miniMapWidth, this.miniMapHeight
        )

        this.ctx.fillStyle = 'red'
        this.ctx.fillRect(Math.floor(this.miniMapX + (player.globalEntityX - startTileX * this.tilelength) * (this.miniMapWidth / (this.miniMapTileView * this.tilelength)) - 2),
            Math.floor(this.miniMapY + (player.globalEntityY - startTileY * this.tilelength) * (this.miniMapHeight / (this.miniMapTileView * this.tilelength)) - 2),
            4, 4)
    }
}
```

---

## Collision & tile queries

- Tile lookup: findTile(x, y) -> returns tile info at pixel coordinates (x, y).
```javascript name=Code/javaScriptFiles/map.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L48-L64
export class Map {
    /*...*/
    maxAbs(x, y) {
        return Math.abs(x) >= Math.abs(y) ? x : y;
    }

    findTile(x, y) {
        let column = Math.floor(x / this.tilelength)
        let row = Math.floor(y / this.tilelength)
        if (row < 0 || row >= this.mapHeightTile || column < 0 || column >= this.mapWidthTile) return {
            walkable: false, height: 0
        };

        if (!this.tileData[row] || !this.tileData[row][column]) {
            return {walkable: false, height: 0};
        }

        return (this.tileData[row][column])
    }
    /*...*/
}
```

- checkIfFree(...) performs collision checks for an entity moving by some offset; it uses findTile and tile heights/walkability to determine allowable movement.

Excerpt:
```javascript name=Code/javaScriptFiles/map.js url=https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L67-L77
export class Map {
    /*...*/
    checkIfFree(entityX, entityY, moveLengthHoriz, moveLengthVert, mapLengthOrWidth, directionX, directionY, hitboxWidth, hitboxHeight) {
        let mapLong = mapLengthOrWidth * this.tilelength
        let mainEntityKoordInt
        let moveLength = this.maxAbs(moveLengthHoriz, moveLengthVert)
        if (moveLengthVert == 0) {
            mainEntityKoordInt = entityX
        } else mainEntityKoordInt = entityY

        if (mainEntityKoordInt + moveLength > mapLong) return mapLong
        if (mainEntityKoordInt + moveLength < 0) return 0

        let mapTileNOorSW = this.findTile(entityX + hitboxWidth, entityY + hitboxHeight) 
        /*...*/
    }
    /*...*/
}
```

---

## Public API (summary)

- new Map(mapData, png, FOVwidth, FOVheight, ctx)
- map.render(player) — draws main view and minimap (calls draw and drawMiniMap internally)
- map.findTile(x, y) — returns tile metadata at pixel coords
- map.checkIfFree(...) — used by entity movement to constrain movement by map collisions

---

## Usage example

(This is an example of how to create and use Map inside the game loop — adapt to your app structure.)

```javascript
// simplified example
const ctx = canvas.getContext('2d')
const mapData = await fetch('maps/level1.json').then(r => r.json())
const minimapPng = 'maps/level1_full.png' // must match constructor expectation
const map = new Map(mapData, minimapPng, canvas.width, canvas.height, ctx)

// in game loop:
function gameLoop(player) {
  map.render(player)        // draws visible tiles + minimap
  // then draw entities, UI, etc.
}
```

---

## Where to look in the repository

Primary implementation:
- Code/javaScriptFiles/map.js (main Map class and all related logic)

Key sections (per-line references):
- Constructor & setup: lines ~4–20  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L4-L20
- findTile, maxAbs: lines ~41–64  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L41-L64
- loadTileData (layer → tileData decoding): lines ~111–164  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L111-L164
- draw & drawTile: lines ~215–340  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L215-L340
- drawMiniMap: lines ~297–317  
  https://github.com/Der-Mehlmann/Projektseminar_E-Business/blob/0a1ea43c02d673261de3fcad580df668447ef28d/Code/javaScriptFiles/map.js#L297-L317

(Use the links above to jump to the exact implementation.)

---

## Extending & maintenance notes

- If you change tile sizes, update tilelength and ensure tilesets image widths correspond.
- To add new collision or height layers, adapt the loadTileData layer-name mapping.
- If you want to generate the minimap dynamically instead of using a PNG, you can render the entire map to an offscreen canvas and use it similarly to mapImage.
- Performance: draw iterates only through visible tiles (clipped), but drawing many large tiles can still cost; consider batching or layers if needed.

---

## Troubleshooting

- White lines between tiles: The code already uses Math.floor and offset math to avoid subpixel rendering. If you see seams, double-check tilelength, image sizes, and ensure tileset image dimensions are exact multiples of tilelength.
- Minimap not showing: confirm `png` URL is valid and mapImage.onload sets miniMapLoaded to true and `miniMapTileView` is defined.
- Collisions wrong: verify layer arrays (Hoehe*, Wall) contain expected global tile IDs and that getTilesetPathByNr uses correct firstgid boundaries.