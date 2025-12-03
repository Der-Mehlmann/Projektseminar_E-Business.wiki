# Style (CSS)

Die Datei `Code/cssFiles/style.css` steuert das grundlegende Layout und das Erscheinungsbild der Webseite, um das Spiel im Browserfenster zu zentrieren.

## Selektoren: `body, html`

Die Styles werden global auf `body` und `html` angewendet, um den gesamten Viewport zu kontrollieren.

### Layout & Positionierung
*   **Flexbox-Zentrierung:** Durch `display: flex`, `justify-content: center` und `align-items: center` wird das Spielfeld (Canvas) horizontal und vertikal genau in der Mitte des Bildschirms platziert.
*   **Ausrichtung:** `flex-direction: column` sorgt dafür, dass Elemente (wie Titel und Spiel) untereinander angeordnet werden.
*   **Abstände:** `gap: 20px` definiert den Abstand zwischen den Elementen, `padding: 20px` den Innenabstand zum Rand.

### Visuelles Design
*   **Hintergrund:** Ein helles Grau (`#f8f6f6`).
*   **Schriftart:** Verwendet "Space Grotesk" (mit Fallback auf sans-serif) in fett (`bold`).

### Verhalten
*   **`overflow: hidden`:** Verhindert das Scrollen der Seite. Dies ist wichtig für Browser-Spiele, damit sich bei Tastenanschlägen (z.B. Pfeiltasten) nicht das Browserfenster verschiebt.