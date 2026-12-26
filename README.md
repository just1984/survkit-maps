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

Release `v2`, cut from the Protomaps build of 2026-12-23. The four parts of
Ukraine overlap, so that the large cities near an edge are complete in at
least one package; Crimea is in the southern one.

| Package | Region | Bounding box (W, S, E, N) |
|---|---|---|
| `ukraine_west_20261223.pmtiles` | Ukraine, west (Lviv, Ivano-Frankivsk, Rivne, Vinnytsia, Zhytomyr) | 22.10, 47.60, 28.90, 52.45 |
| `ukraine_north_20261223.pmtiles` | Ukraine, north (Kyiv, Chernihiv, Sumy, Cherkasy, Poltava) | 28.20, 48.90, 35.10, 52.45 |
| `ukraine_south_20261223.pmtiles` | Ukraine, south (Odesa, Mykolaiv, Kherson, Dnipro, Crimea) | 28.10, 44.30, 36.70, 49.20 |
| `ukraine_east_20261223.pmtiles` | Ukraine, east (Kharkiv, Dnipro, Zaporizhzhia, Donetsk, Luhansk) | 34.40, 46.00, 40.30, 52.45 |
| `turkey_20261223.pmtiles` | Türkiye | 25.50, 35.75, 44.90, 42.25 |

Release `v3`, cut from the Protomaps build of 2026-12-23.

| Package | Region | Bounding box (W, S, E, N) |
|---|---|---|
| `lebanon_20261223.pmtiles` | Lebanon (Beirut, Tripoli, Sidon, Tyre, Baalbek) | 35.05, 33.00, 36.68, 34.75 |
| `syria_20261223.pmtiles` | Syria (Damascus, Aleppo, Homs, Latakia, Deir ez-Zor) | 35.55, 32.25, 42.45, 37.40 |

Release `v4`, cut from the Protomaps build of 2026-12-23.

| Package | Region | Bounding box (W, S, E, N) |
|---|---|---|
| `denmark_20261223.pmtiles` | Denmark (Copenhagen, Aarhus, Odense, Aalborg, Bornholm) | 8.00, 54.50, 15.25, 57.80 |

Release `v5`, cut from the Protomaps build of 2026-12-23. These two packages are cut
along a polygon that follows the border instead of a bounding box (`regions/`).

| Package | Region | Polygon |
|---|---|---|
| `finland_south_20261223.pmtiles` | Finland south of 63.7° N (Helsinki, Espoo, Tampere, Turku, Åland, Jyväskylä, Kuopio, Vaasa) | `regions/finland_south.geojson` |
| `finland_north_20261223.pmtiles` | Finland north of 63.5° N (Oulu, Kokkola, Kajaani, Rovaniemi, Inari) | `regions/finland_north.geojson` |

Release `v6`, cut from the Protomaps build of 2026-12-23, also along polygons.

| Package | Region | Polygon |
|---|---|---|
| `estonia_20261223.pmtiles` | Estonia (Tallinn, Tartu, Narva, Pärnu, Saaremaa, Hiiumaa) | `regions/estonia.geojson` |
| `latvia_20261223.pmtiles` | Latvia (Riga, Daugavpils, Liepāja, Jelgava, Ventspils) | `regions/latvia.geojson` |
| `lithuania_20261223.pmtiles` | Lithuania (Vilnius, Kaunas, Klaipėda, Šiauliai, Panevėžys) | `regions/lithuania.geojson` |

Release `v7`, cut from the Protomaps build of 2026-12-23, also along polygons.

| Package | Region | Polygon |
|---|---|---|
| `portugal_20261223.pmtiles` | Mainland Portugal (Lisbon, Porto, Coimbra, Braga, Évora, Faro) | `regions/portugal.geojson` |
| `azores_20261223.pmtiles` | Azores (Ponta Delgada, Angra do Heroísmo, Horta, all nine islands) | `regions/azores.geojson` |
| `madeira_20261223.pmtiles` | Madeira and Porto Santo (Funchal) | `regions/madeira.geojson` |

Release `v8`, cut from the Protomaps build of 2026-12-26. The southern package is cut
along a polygon so that Wales is complete in one package.

| Package | Region | Bounding box (W, S, E, N) or polygon |
|---|---|---|
| `gb_scotland_20261226.pmtiles` | Scotland (Edinburgh, Glasgow, Aberdeen, Inverness, Hebrides, Orkney, Shetland) | -8.80, 54.60, -0.60, 60.95 |
| `gb_england_north_20261226.pmtiles` | Northern England (Manchester, Liverpool, Leeds, Newcastle) and the Isle of Man | -4.90, 52.90, 0.50, 55.85 |
| `gb_england_south_20261226.pmtiles` | Southern England (London, Birmingham, Bristol, Norwich, Plymouth) and Wales | `regions/england_south_wales.geojson` |
| `ireland_20261226.pmtiles` | Ireland and Northern Ireland (Dublin, Cork, Galway, Belfast, Derry) | -10.80, 51.30, -5.30, 55.50 |

Command used for each package (with the [pmtiles CLI](https://github.com/protomaps/go-pmtiles)):

```
pmtiles extract https://build.protomaps.com/<build date>.pmtiles <file> --bbox=<W,S,E,N> --maxzoom=15
```

## License and attribution

Map data © OpenStreetMap contributors, available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/).
See <https://www.openstreetmap.org/copyright>.

Tiles built with the [Protomaps Basemap](https://github.com/protomaps/basemaps)
(BSD-3-Clause), which also uses data from Natural Earth (public domain).

The archives are produced databases under the ODbL; they are offered under the
same license.
