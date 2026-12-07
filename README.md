# Geometry Class
Geometry Class is a WebApp to simulate simple construction in German math classes. Its goal is to provide a UI that resembles as closely as possible what students actually have to draw on their paper.
## Installation

Lade `index.html` und `style.css` gemeinsam herunter und öffne `index.html` in einem Browser. Die beiden Dateien müssen im selben Ordner liegen.

## Bedienungsanleitung

### Zeichnen und Ansicht

- Wähle den **Stift** und ziehe mit gedrückter Maustaste über die Zeichenfläche.
- Der **Textmarker** zeichnet einen breiten, transparenten Strich. Überlappungen derselben Markierungsfarbe bleiben gleich hell und werden nicht dunkler. Die Standardfarbe des Textmarkers ist Gelb; die Farbfelder wählen eine andere Farbe.
- Stelle über **Strich** die Strichstärke ein. Jede Grundfarbe öffnet fünf Helligkeitsstufen; **Standard** ist im hellen Design schwarz und im dunklen Design weiß.
- Mit dem **Radierer** löschst du gezeichnete Linien. Über **Radieren** wechselst du zwischen dem Löschen ganzer Linien und dem Löschen einzelner Bereiche.
- Mit dem Mausrad zoomst du an der Zeigerposition. Zum Verschieben wählst du das **Hand-Werkzeug** oder hältst die mittlere Maustaste gedrückt.
- Mit **Gerade Linie** oder **Pfeil** setzt du den Startpunkt per Klick und den Endpunkt per zweitem Klick. Dazwischen zeigt eine Vorschau mit Lupen-Zielhilfe die Strecke; nahe am Geodreieck rastet der Endpunkt an einer Kante ein. `Esc` verwirft den gesetzten Startpunkt.
- Mit **Objekt auswählen** markierst du eine gezeichnete Linie, einen Pfeil oder ein Koordinatensystem. Ziehe das Objekt zum Verschieben oder den Eckgriff zum proportionalen Skalieren.
- **Rückgängig** und **Wiederherstellen** stehen über die Toolbar sowie mit `Strg+Z`, `Strg+Y` und `Strg+Umschalt+Z` zur Verfügung. Der Verlauf umfasst bis zu 100 Schritte.

### Koordinatensystem

- Wähle das **Koordinatensystem**-Werkzeug und klicke auf den gewünschten Ursprung.
- Gib im Dialog Startwert und Endwert sowie den Abstand der Teilstriche in Kästchen und den Beschriftungsschritt für x- und y-Achse an. Zum Beispiel erzeugen 2 Kästchen Abstand und ein Beschriftungsschritt von 2 eine Beschriftung in Zweierschritten.
- Standardmäßig reichen beide Achsen von 0 bis 10 in Einerschritten; die Teilstriche liegen 2 Kästchen auseinander. Sie stehen an beiden Enden 5 mm über die Skala hinaus.
- Das Koordinatensystem und seine Beschriftungen lassen sich wie gezeichnete Linien ganz oder teilweise radieren.

### Geodreieck

Klicke auf die Geodreieck-Schaltfläche, um das Werkzeug ein- oder auszublenden. Ziehe es innerhalb der Fläche an eine andere Stelle. An beiden Enden der Zeichenkante lässt es sich skalieren; der Drehgriff sitzt nahe der Mitte unterhalb der Kante.

Beginne einen Strich nahe einer Kante, um ihn an dieser Kante entlangzuführen. Solange die Maustaste gedrückt ist, bleibt der Strich an der gewählten Kante.

Ein Klick auf den Halbkreis mit der Winkelskala erzeugt eine Vorschau-Linie vom Drehpunkt bis zur passenden schrägen Kante. Bewege die Maus bei gedrückter Taste, um den Winkel zu ändern. Beim Loslassen wird die Linie übernommen; sie steht etwa 3 mm über die Kante hinaus.

### Zirkel

Klicke auf die Zirkel-Schaltfläche, um den Zirkel ein- oder auszublenden.

- Ziehe die **Einstichspitze**, um den Zirkel zu versetzen.
- Ziehe die **Mine**, um Öffnung und Richtung einzustellen.
- Die Zirkelöffnung lässt sich bis auf etwa ein halbes Kästchen verkleinern.
- Ziehe den violetten **Drehknopf am Arm**, um den Zirkel zu drehen, ohne zu zeichnen. Ein einfacher Klick dreht ihn um 15°.
- Ziehe den **Zeichengriff am Gelenk** mit gedrückter Maustaste, um einen Kreisbogen zu zeichnen. Der Bogen folgt der Mausbewegung; Einstichpunkt und Radius bleiben dabei unverändert.

### Speichern, Laden und Exportieren

- **Speichern** legt die Zeichnung als JSON-Datei ab; **Laden** öffnet eine zuvor gespeicherte JSON-Zeichnung.
- **SVG exportieren** erstellt eine Vektordatei mit Raster und gezeichneten Linien im aktuellen sichtbaren Ausschnitt.
- **SVG mit Geodreieck und Zirkel exportieren** fügt zusätzlich die aktuell sichtbaren Werkzeuge samt Skalen hinzu.
- **Alles löschen** entfernt die gezeichneten Linien. Dieser Schritt lässt sich rückgängig machen.
- Über die **Theme-Schaltfläche** wechselst du zwischen hellem und dunklem Design.

## AI Usage

This entire thing is vibe coded. Don't use if you don't like that.
