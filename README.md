# halalici-packs

**Français.** Ce dépôt ne contient pas de code. Il publie, dans ses « releases », les paquets de villes téléchargés par l'app Android Halalici pour fonctionner hors ligne :

- `index.json` : la liste des villes, avec la taille et l'empreinte SHA-256 de chaque fichier ;
- `<ville>-pack.json` : les adresses halal de la ville (extraites d'OpenStreetMap) ;
- `<ville>-basemap.pmtiles` : le fond de carte de la ville (format PMTiles), extrait des builds Protomaps, eux-mêmes produits à partir des données OpenStreetMap.

Les fichiers sont à plat (sans dossier). L'app les lit à l'adresse stable `https://github.com/itsnazzym/halalici-packs/releases/latest/download/<fichier>`.

Données © les contributeurs d'OpenStreetMap, licence ODbL : https://www.openstreetmap.org/copyright

**English.** This repository holds no code. Its releases publish the city packs that the Halalici Android app downloads to work offline:

- `index.json`: the list of cities, with the size and SHA-256 of every file;
- `<city>-pack.json`: the city's halal places (from OpenStreetMap);
- `<city>-basemap.pmtiles`: the city's basemap (PMTiles), extracted from Protomaps builds of OpenStreetMap data.

Files are flat (no folders). The app reads them from the stable URL `https://github.com/itsnazzym/halalici-packs/releases/latest/download/<file>`.

Data © OpenStreetMap contributors, ODbL licence: https://www.openstreetmap.org/copyright
