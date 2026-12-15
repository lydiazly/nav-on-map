# nav-on-map

A demo page that shows turn-by-turn style navigation on a map, built with OpenStreetMap data and route planning.

## Data and services

The page loads the following libraries, data and services at runtime. None of them are bundled in this repository, and each is governed by its own license or terms of use, not by this repository's license.

| Component | Used for | License / terms |
| --- | --- | --- |
| [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) | Map rendering | BSD-3-Clause |
| [OpenFreeMap](https://openfreemap.org/) | Street map tiles and styles (Liberty, Fiord) | [Terms of service](https://openfreemap.org/tos/); styles BSD-3-Clause code with CC-BY design |
| [OpenMapTiles](https://openmaptiles.org/) | Vector tile schema | BSD-3-Clause code, CC-BY-4.0 design |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Map, search and routing data | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/) |
| [Photon](https://github.com/komoot/photon) (photon.komoot.io) | Place search | Apache-2.0; public API for occasional, fair use only |
| [OSRM](https://project-osrm.org/) (router.project-osrm.org) | Route planning | BSD-2-Clause; demo server for reasonable non-commercial use, max 1 request per second |
| Esri World Imagery and reference layers | Satellite view | Esri Master License Agreement (proprietary) |

Required attributions are shown in the bottom-left corner of the map. Keep them visible when recording, and when publishing a video include a link to <https://www.openstreetmap.org/copyright> in its description or end credits.

The satellite layers are not open data. Check Esri's terms of use before using the satellite view in public or commercial material.

## License

The code in this repository is released under the [MIT License](LICENSE). The license covers only this repository's code, not the map data or services listed above.
