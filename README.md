# mutka-data

Road tiles for the Mutka motorcycle route app (Finland, versions 2026-11 and 2026-12; Åland from 2026-12e).

Data: Overture Maps Foundation transportation, places and divisions themes (derived from OpenStreetMap and others),
released 2026-11. Contains information from OpenStreetMap, made available under the Open Database License (ODbL);
Overture Maps data is available under CDLA-Permissive-2.0 and ODbL where applicable. See https://docs.overturemaps.org/attribution/.

Layout: `fi/<version>/t/<row>_<col>_{a,b,c}.json` (0.5° x 1° tiles; a = main roads, places and sights; b = minor roads; c = residential streets, version 2026-12 onward).

`packs.json` (app v77 onward): the data version each pack is at now (`fi` = Finland). The app moves to a listed newer version
by itself only when it keeps the road-id lineage (`ids`). Upload a new version's folder first and change `packs.json` last.
