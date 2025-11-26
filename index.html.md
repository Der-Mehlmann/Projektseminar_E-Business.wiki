# Index (Einstiegspunkt)

Die `index.html` bildet das Grundgerüst der Anwendung und dient als Einstiegspunkt für das Spiel.

## Struktur

*   **Canvas (`<canvas id="game">`)**
    *   Dies ist die zentrale Zeichenfläche für das Spiel.
    *   **Auflösung:** Festgelegt auf `800x800` Pixel.
    *   Hierauf zeichnet der `ctx` (Context), der an Klassen wie `Map` übergeben wird.

*   **Benutzeroberfläche (UI)**
    *   Enthält einen Startbildschirm-Container (`<div id="Startscreen">`) mit dem Spieltitel "Vampirio".

## Einbindung von Ressourcen

*   **Stylesheets:**
    *   Das Styling wird über `./Code/cssFiles/style.css` geladen.
*   **JavaScript-Logik:**
    *   Die Hauptlogik wird über das Modul `./Code/javaScriptFiles/game.js` eingebunden.
    *   **Wichtig:** Das Script wird als `type="module"` geladen, was die Verwendung von `import`/`export` Syntax in den JavaScript-Dateien ermöglicht (z. B. Import der `Map` Klasse in `game.js`).