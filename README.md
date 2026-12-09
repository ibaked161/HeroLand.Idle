# HeroLand.Idle

**▶ Jetzt spielen: https://ibaked161.github.io/HeroLand.Idle/**

Ein Idle-Skilling-Spiel im Browser, inspiriert von Melvor Idle und RuneScape. Ein Held im 3D-Voxel-Stil levelt Skills, sammelt Rohstoffe, verarbeitet sie weiter und kämpft gegen Monster, Dungeon-Bosse und Weltbosse. Der Fortschritt läuft auch offline weiter.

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

## 3D-Grafik

Die Szene oben ist echtes 3D: eine kleine eigene WebGL-Engine direkt in `index.html`, ohne fremde Bibliotheken. Der Held und alle menschlichen Figuren sind aus runden Formen gebaut, mit Gesicht, Ellbogen und Knien. Monster, Bäume, Felsen und Umgebungen sind im Voxel-Stil aus Blöcken gebaut. Arme, Beine, Flügel und Schwänze sind einzeln animiert, Werkzeuge und Waffen sind eigene 3D-Modelle. Geräte ohne WebGL zeigen automatisch die alte 2D-Pixel-Szene.

## Schrift

Das Spiel nutzt die eigene Pixel-Schrift **HeroPixel** (5×7-Raster). Sie steckt direkt in `index.html`, es wird nichts von fremden Servern geladen. Die Datei `font/heropixel.py` enthält jeden Buchstaben als Pixelraster und baut daraus `font/HeroPixel.woff` (benötigt `fontTools`):

```
python3 font/heropixel.py font/HeroPixel.woff
```
