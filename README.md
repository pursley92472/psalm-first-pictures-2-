# Psalm First pictures

Full-size encyclopedia pictures for the Psalm First iPhone app. The app fetches a picture from `v1/` the first time a reader opens its entry and keeps it on the phone.

- Every picture is public domain or openly licensed (CC0, CC BY, CC BY-SA). The source, author and licence of each one are in `LICENSES.json`, and in the app under Settings, Credits.
- Do not rename, delete or make this repository private: the app points at it by name.
- Files in `v1/` never change once published. New or replaced pictures go in a new folder (`v2/`), and the app is pointed at it.

## Map tiles (`map/v1/`)

Close-up pictures for the app's History Map, as Web-Mercator tiles (`<zoom>/<x>/<y>.l.webp`, 512 px; `.s.webp` is the same tile with the land cut away). Painted for the app by `tools/build-map-tiles.py` in the app's repository from open sources: Terrain Tiles (Mapzen/Tilezen, on the Registry of Open Data on AWS) for the shape of the land and sea floor, NASA Blue Marble Next Generation for colour, and the GSHHG coastline. Full credits are in the app under Settings, Credits. Files in `map/v1/` never change once published; a new set goes in `map/v2/`.
