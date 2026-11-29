# SurvKit Maps

Offline map packages for the [SurvKit](https://borisniehaus.de/survkit) app,
for regions that are not covered by the default map source.

SurvKit is an emergency and preparedness app for Europe that works without an
internet connection: first aid, knowledge, tools, supplies and offline maps.
More at <https://borisniehaus.de/survkit>.

Each release contains PMTiles archives (vector tiles, Protomaps Basemap v4
schema, zoom 0-15), cut from the daily Protomaps planet build by bounding box.
The app downloads a package on request and shows it without an internet
connection.

## Regions

Release `v1`, cut from the Protomaps build of 2026-11-29. The Polish quarters
overlap by 0.3 degrees so that Warsaw and the Katowice area are complete in
one package each. A bounding box is a rectangle, so every package also
contains parts of the neighbouring countries.

| Package | Region | Bounding box (W, S, E, N) |
|---|---|---|
| `poland_northwest_20261129.pmtiles` | Poland, north-west (Szczecin, Gdańsk, Poznań, Bydgoszcz) | 14.07, 51.70, 19.30, 54.84 |
| `poland_northeast_20261129.pmtiles` | Poland, north-east (Warsaw, Łódź, Białystok, Olsztyn) | 18.70, 51.70, 24.15, 54.84 |
| `poland_southwest_20261129.pmtiles` | Poland, south-west (Wrocław, Katowice, Opole) | 14.07, 49.00, 19.30, 52.30 |
| `poland_southeast_20261129.pmtiles` | Poland, south-east (Kraków, Katowice, Łódź, Lublin) | 18.70, 49.00, 24.15, 52.30 |
| `netherlands_20261129.pmtiles` | Netherlands | 3.31, 50.75, 7.23, 53.56 |
| `belgium_20261129.pmtiles` | Belgium | 2.54, 49.49, 6.41, 51.51 |
| `luxembourg_20261129.pmtiles` | Luxembourg | 5.73, 49.44, 6.53, 50.19 |
| `czechia_20261129.pmtiles` | Czechia | 12.09, 48.55, 18.86, 51.06 |

Command used for each package (with the [pmtiles CLI](https://github.com/protomaps/go-pmtiles)):

```
pmtiles extract https://build.protomaps.com/20261129.pmtiles <file> --bbox=<W,S,E,N> --maxzoom=15
```

## License and attribution

Map data © OpenStreetMap contributors, available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/).
See <https://www.openstreetmap.org/copyright>.

Tiles built with the [Protomaps Basemap](https://github.com/protomaps/basemaps)
(BSD-3-Clause), which also uses data from Natural Earth (public domain).

The archives are produced databases under the ODbL; they are offered under the
same license.
