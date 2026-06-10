# La Vraie Taille des Pays 🌍

Application web pour comparer la **vraie superficie** des pays, sans la distorsion des cartes classiques (projection de Mercator), où le Groenland paraît aussi grand que l'Afrique alors qu'il est 14 fois plus petit.

## Fonctionnalités

- Chaque pays est dessiné avec une **projection azimutale équivalente de Lambert** (aires égales), à la même échelle
- Comparaison de 2 à 8 pays simultanément
- Deux modes : **Superposer** (formes déplaçables à la souris) et **Côte à côte**
- Tableau de comparaison avec superficies et ratios
- Barre d'échelle en km
- Option « Territoire principal uniquement » pour ignorer les îles et territoires d'outre-mer éloignés
- Recherche en français, insensible aux accents

## Technique

Fichier unique `index.html` (HTML/CSS/JS), sans build. Dépendances chargées via CDN :

- [D3.js](https://d3js.org/) — projections cartographiques et rendu SVG
- [TopoJSON](https://github.com/topojson/topojson-client) + données [Natural Earth](https://www.naturalearthdata.com/) (`world-atlas@2`, résolution 1:50m)

Les superficies sont calculées sur la sphère terrestre (`d3.geoArea` × R²), d'où de légers écarts avec les chiffres officiels.

Une connexion internet est requise (données géographiques chargées au démarrage).

## Utilisation

Ouvrir `index.html` dans un navigateur, ou servir le dossier avec n'importe quel serveur statique.
