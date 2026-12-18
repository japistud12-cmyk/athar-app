# Athar

Checks an off-road route against Environment Agency – Abu Dhabi (EAD) critical habitat maps, suggests detours around mapped areas, and prints a receipt of the distance kept off habitat. Team TriplePoint, Tatweer Hackathon Edition 2, Track 1 Environment.

App: https://japistud12-cmyk.github.io/athar-app/  
Route bulletin: https://japistud12-cmyk.github.io/athar-app/audit.html

## Official DCT routes, checked 18 Dec 2026

| Route | Length | Critical habitat crossed | After all detours | Detours | Extra km |
|---|---|---|---|---|---|
| Al Remah | 95.14 km | 13.71 km (7.56 km ghaf tree cover) | 1.07 km | 15 | +1.24 |
| Al Wagan to White Sands | 152.54 km | 10.37 km | 1.95 km | 16 | +2.87 |
| Liwa Crossing | 109.34 km | 5.34 km | 0.70 km | 11 | +1.51 |
| Hameem Loop | 54.87 km (published line; DCT says 70–80 km) | 0 | 0 | 0 | 0 |
| Umm Al Oush, Al Khazna | no line published | – | – | – | – |
| **Total** | 411.89 km | **29.42 km** | **3.72 km (−87%)** | 42 | **+5.62 (1.4%)** |

Figures are modelled overlap of the route line with mapped polygons (EAD survey 2011–13), not a count of plants or a measure of damage. Detours follow the edge of mapped areas and are not surveyed tracks: check the ground before driving them.

## Layers checked
Avoided (detours suggested): sand sheets and dunes with shrubs (ADSDI 147), ghaf tree cover (148), burqas and mesas (132). Reported only: wadis and mountain slopes, gravel plains, lithified dunes (EAD Enviroportal Critical_Habitats), and the 19 EAD protected areas (127).

## Data
OpenStreetMap contributors (OpenFreeMap, Valhalla at FOSSGIS, OSRM, Photon); place search also by Esri; EAD habitat layers via ADSDI and EAD Enviroportal; AWS Terrain Tiles; Sentinel-2 cloudless 2025 by EOX (CC BY-NC-SA 4.0, modified Copernicus Sentinel data); GBIF; route lines by DCT Abu Dhabi. Libraries: MapLibre GL JS, three.js, proj4js. Font: Inter.
