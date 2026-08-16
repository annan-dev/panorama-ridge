# Panorama Ridge — 3D

**→ [annan-dev.github.io/panorama-ridge](https://annan-dev.github.io/panorama-ridge/)**

An interactive 3D render of the Panorama Ridge hike in Garibaldi Provincial
Park, BC, built from open government map data: real elevation as a terrain mesh,
the official BC 1:20,000 topographic sheet draped over it, and the trail sampled
onto the surface.

![preview](preview.gif)

Rubble Creek → Taylor Meadows → the 2,133 m ridge above Garibaldi Lake.
13.1 km one way, ~1,587 m of ascent.

Drag to orbit, scroll to zoom, drag the elevation profile to move along the
trail, or hit **Fly route**. `D` toggles a debug overlay.

`index.html` is entirely self-contained — terrain, texture, trail and the 3D
library are all inlined, and the page makes zero network requests. You can save
it and open it offline.

## Data

| | source |
|---|---|
| Elevation | BC TRIM DEM (CDED), [dataset 175624](https://pub.data.gov.bc.ca/datasets/175624/) |
| Topographic texture | BC 1:20,000 raster base maps, [dataset 177864](https://pub.data.gov.bc.ca/datasets/177864/) |
| Trail geometry | [OpenStreetMap](https://www.openstreetmap.org/) via Overpass |

Contains information licensed under the
[Open Government Licence – British Columbia](https://www2.gov.bc.ca/gov/content/data/open-data/open-government-licence-bc).
Trail geometry © OpenStreetMap contributors, [ODbL](https://opendatacommons.org/licenses/odbl/).
Rendered with [three.js](https://threejs.org/) (MIT).

## Accuracy notes

The elevation grid is ~20 m, which cannot resolve a summit spire — the DEM reads
2,117 m against a published 2,133 m. Distance measures 13.1 km against a signed
15 km, since OSM geometry is slightly generalised and trail signs round. Treat
this as a visualisation, not a navigation aid.
