# HeroLand.Idle

**▶ Jetzt spielen: https://ibaked161.github.io/HeroLand.Idle/**

Ein Idle-Skilling-Spiel im Browser, inspiriert von Melvor Idle und RuneScape. Ein Pixel-Held mit Blaster levelt Skills, sammelt Rohstoffe, verarbeitet sie weiter und kämpft gegen Monster, Dungeon-Bosse und Weltbosse. Der Fortschritt läuft auch offline weiter.

## Spielen

`index.html` im Browser öffnen. Es wird nichts installiert, alles steckt in dieser einen Datei. Der Spielstand wird im Browser gespeichert und lässt sich im Tab „Heim“ als Code exportieren und importieren.

## Inhalt

- **12 Skills:** Holzfällen, Bergbau, Angeln, Kräuterkunde, Feuermachen, Kochen, Schmieden, Handwerk, Alchemie, Runenkunde, Diebstahl und Kampf
- **Kampf:** Angriff, Stärke, Verteidigung, Lebenspunkte, Bogenschießen und Magie
- **4 Gebiete:** Grünland, Glutwüste, Eisgebirge und Unterwelt, mit 7 Dungeons und Bossen
- **Weltbosse:** Alle 3 Stunden für 30 Minuten
- **Ausrüstung:** 7 Plätze, Seltenheitsstufen (Selten, Episch, Legendär) und Verzaubern bis +10
- **Meisterschaft, Haustiere, Bestiarium und Erfolge**
- **Dorf:** tägliche Truhe mit Serie, Aufträge mit Ruf und ein Händlerwagen
- **Heim:** Haus mit 7 Räumen, Gasthaus-Arbeiter und Wiedergeburt (Prestige)

## Grafik

Der Held und die neuen Gegner sind Pixel-Art-Bilder, die mit einer Bild-KI erstellt und dann ausgeschnitten wurden (Ordner `sprites/`). Sie stecken als eingebettete Bilder direkt in `index.html`. Die übrigen Objekte und Gegner nutzen noch die alten 8x8-Pixel-Grafiken und werden nach und nach ersetzt.

Im Code liegt außerdem eine eigene kleine WebGL-3D-Engine, die aktuell abgeschaltet ist (`USE3D=false`).

## Schrift

Das Spiel nutzt die eigene Pixel-Schrift **HeroPixel** (5×7-Raster). Sie steckt direkt in `index.html`, es wird nichts von fremden Servern geladen. Die Datei `font/heropixel.py` enthält jeden Buchstaben als Pixelraster und baut daraus `font/HeroPixel.woff` (benötigt `fontTools`):

```
python3 font/heropixel.py font/HeroPixel.woff
```
