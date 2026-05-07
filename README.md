# DXF to GLB — Prozedurale 3D-Modellierung mit SwissALTI3D

**Dieser Code wurde mit Claude Sonnet 4.6 generiert und funktioniert in diesem Beispiel. Es wird keine Garantie für Fehler übernommen.**

Dieses Python-Skript konvertiert DXF-Grundrisspläne zusammen mit SwissALTI3D-Höhenmodell-Kacheln automatisch in georeferenzierte GLB-Dateien (glTF Binary). Gebäude, Strassen und Plätze werden dabei als separate 3D-Meshes mit echten LV95-Koordinaten (EPSG:2056) exportiert.

---

## Funktionsweise

1. **DXF einlesen** – Polylinien aus den Layern werden nach Kategorie und Höhe erkannt
2. **Höhenmodell laden** – SwissALTI3D GeoTIFF-Kacheln werden zu einem Interpolator zusammengeführt
3. **Boolean-Differenz** – Gebäude stanzen Plätze und Strassen aus (keine Überlappungen)
4. **3D-Extrusion** – Jedes Polygon wird auf Basis des DEM auf die Geländehöhe gesetzt und extrudiert
5. **GLB-Export** – Pro Kategorie wird eine georeferenzierte `.glb`-Datei geschrieben

---

## Voraussetzungen

- Python 3.9 oder neuer
- SwissALTI3D GeoTIFF-Kacheln (swisstopo, `.tif`)
- Eine DXF-Datei mit korrekt benannten Layern (siehe unten)
- Internetzugang beim ersten Start (automatische Paketinstallation)

Folgende Pakete werden beim ersten Ausführen **automatisch installiert**, falls nicht vorhanden:

```
ezdxf · rasterio · numpy · scipy · pygltflib · shapely · mapbox_earcut
```

---

## Ordnerstruktur

Alle Dateien müssen im **selben Verzeichnis** wie das Skript liegen:

```
projektordner/
├── DXF_to_GLB_prozedurale_Modellierung.py
├── mein_grundriss.dxf
├── swissalti3d_2056_2615_1195.tif
├── swissalti3d_2056_2616_1195.tif   ← mehrere Kacheln möglich
└── output_glb/                      ← wird automatisch erstellt
    ├── gebaeude.glb
    ├── strassen.glb
    └── plaetze.glb
```

> Die TIF-Kacheln müssen dem Muster `swissalti3d_*.tif` entsprechen. Bei mehreren Kacheln werden diese automatisch zu einem Mosaik zusammengeführt.

---

## Layer-Namenskonvention im DXF

Der Layer-Name muss die **Kategorie** und die **Objekthöhe** enthalten. Gross-/Kleinschreibung und Umlaute werden automatisch normalisiert.

| Kategorie | Beispiel-Layernames | Höhenangabe |
|-----------|---------------------|-------------|
| Gebäude | `Gebaeude_4m`, `Gebäude_13m`, `GEB_9m` | nur Meter (`m`) |
| Strassen | `Strassen_15cm`, `Strasse_0.3m` | Meter (`m`) oder Zentimeter (`cm`) |
| Plätze | `Plaetze_20cm`, `Platz_0.2m`, `Pl_20cm` | Meter (`m`) oder Zentimeter (`cm`) |

Layer, die keinem dieser Muster entsprechen, werden ignoriert.

---

## Geschoss-Logik für Gebäude

Die Gesamthöhe eines Gebäudes wird automatisch in Einzelgeschosse aufgeteilt (Schweizer Standard):

| Gesamthöhe | Geschosse |
|------------|-----------|
| 4 m | EG |
| 7 m | EG + 1 OG |
| 9 m | EG + 2 OG |
| 13 m | EG + 3 OG |
| 16 m | EG + 4 OG |
| 19 m | EG + 5 OG |

Bei Abweichungen ≤ 1 m wird der nächste Tabellenwert verwendet. Für alle anderen Höhen wird EG = 4 m angesetzt, der Rest gleichmässig in 3-m-Scheiben aufgeteilt.

---

## Konfiguration im Skript

Die folgenden Variablen können direkt im Skript angepasst werden:

```python
DXF_PATH_OVERRIDE = None           # Optional: expliziten DXF-Pfad angeben
                                   #   None = automatisch im Skriptordner suchen

TIF_PATTERN = str(SCRIPT_DIR / "swissalti3d_*.tif")  # Suchmuster für DEM-Kacheln

COLORS = {
    "gebaeude": (0.75, 0.75, 0.80),   # Hellgrau-Blau
    "strassen": (0.25, 0.25, 0.25),   # Dunkelgrau
    "plaetze":  (0.60, 0.55, 0.45),   # Beige
}
```

---

## Skript ausführen

```bash
cd projektordner
python DXF_to_GLB_prozedurale_Modellierung.py
```

Die Ausgabe erscheint im Unterordner `output_glb/`:

```
SwissALTI3D + DXF => GLB Konverter  [LV95-Koordinaten]
============================================================
Lade 2 DEM-Kachel(n)...
  DEM: 3600x2400px  X[2614500..2617000]  Y[1194500..1196500]
Lese DXF: grundriss.dxf
  ...
-- GEBAEUDE --
  Gespeichert: gebaeude.glb  (42 Objekte, 312 KB)
  Georef: EPSG:2056  E=2615423.1  N=1195812.4  H=421.3
```

---

## Wie erhalte ich die SwissALTI3D-Kacheln?

1. [swisstopo.admin.ch](https://www.swisstopo.admin.ch) öffnen
2. Produkt **swissALTI3D** suchen → Download-Bereich
3. Gewünschte Kacheln im Format **GeoTIFF / LV95** herunterladen
4. Dateien ins Projektverzeichnis legen (Dateinamen dürfen `swissalti3d_` als Prefix enthalten)

> Alternativ können die Kacheln über den **STAC-Browser** von swisstopo bezogen werden: [https://data.geo.admin.ch](https://data.geo.admin.ch)

---

## Ausgabe-Format (GLB)

Jede GLB-Datei enthält:

- **Absolute LV95-Koordinaten** direkt in den Vertex-Positionen (kein lokaler Ursprung)
- **Georef-Metadaten** im Root-Node (`extras`): `crs`, `origin_E`, `origin_N`, `origin_H`
- **Achsenkonvention**: GLB X = LV95 E (Ost) · GLB Y = LV95 N (Nord) · GLB Z = Höhe

### Vorschau im Browser

[gltf-viewer.donmccurdy.com](https://gltf-viewer.donmccurdy.com/)

### Import in Blender

1. `File` → `Import` → `glTF 2.0 (.glb/.gltf)`
2. Achtung: Objekte liegen in echten LV95-Koordinaten (~2 600 000 / 1 200 000)
3. Blender-Achsen nach Import: **X = Ost · Y = Nord · Z = Höhe**

### Import in LichtFeld Studio

[(lichtfeld.io)](https://lichtfeld.io/)

1. **LichtFeld-Studio** öffnen
2. `File` → `Import Mesh`
3. Die importierten GLB-Dateien können mit 3DGS-Szenen kombiniert werden

---

## Priorität & Boolean-Differenz

Überlappungen zwischen den Kategorien werden automatisch aufgelöst:

```
Gebäude (Priorität 3)  >  Plätze (Priorität 2)  >  Strassen (Priorität 1)
```

D.h. Gebäudegrundrisse werden aus Strassen- und Platzkonturen ausgestanzt, Platzkonturen aus Strassenflächen – so entstehen keine sich überlappenden Meshes.
