[![](https://github.com/laurentlabrunie/Utile/blob/master/utile/model.png)](https://github.com/laurentlabrunie/Utile/blob/master/utile/model.pdf)

Click droit [ICI](https://github.com/laurentlabrunie/Utile/blob/master/utile/model.pdf) puis "enregistrer sous" pour obtenir le pdf.

la nouvelle entité Group recense les zones de groupement d'adresses (Street, Area)

* l'entité GroupType permet de définir ces différents types, avec la notion de référent, pour déterminer l'acteur responsable de sa maintenance, et peut-être des données ainsi collectées et attribuées

l'entité Position héberge la géométrie du numéro ou de la voie; elle permet aussi de référencer les compléments d'adresse (genre RESIDENCE, BATIMENT, ENTREE, ...), tout en autorisant de construire une hiéarchie entre ces compléments (via la colonne position_id, qui permet de lier 2 occurences de Position entre elles)

* l'entité PositionType permet également de recenser les différents types de positions (complément d'adresse; boîte aux lettres; compteurs gaz, edf; ...)

enfin l'entité Postcode référencie les codes postaux (avec le libellé Acheminement)

* la cas d'une voie non numérotée avec 2 CP nécessite de dupliquer HN avec number à null, avec 1 CEA (1 par CP) propre à chaque cas