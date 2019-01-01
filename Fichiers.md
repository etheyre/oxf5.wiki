# Fichiers
## src/csa2.py

Implémentation de CSA, traitement des requêtes, affichage du résultat, mesure du temps d'exécution.

## src/make_connections.py

Extraction à partir des données GTFS des informations intéressantes, transformation de la notion d'heure d'arrêt (GTFS) vers la notion de connexion (CSA), dates en secondes.

## src/load.py

Charge les données générées par src/make_connections.py.

## src/util.py

Des fonctions pratiques : format de date (secondes, heures, hh:mm:ss, entiers, chaînes de caractères), distance entre deux points repérés en latitude/longitude...

## src/analyze.py

Analyses diverses des données d'horaires.

## src/kml.py

Export de points géographiques nommés vers le format KML (lu par Google Earth) ; absolument inutile mais des fois c'est joli.

## reqs/req*.sh

Chacun de ces fichiers contient une requête dans Lyon, utile pour faire rapidement des tests sur des trajets un peu connus.