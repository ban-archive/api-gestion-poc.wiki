![](https://github.com/laurentlabrunie/Utile/blob/master/utile/model.png)

Click droit [ICI](https://github.com/laurentlabrunie/Utile/blob/master/utile/model.pdf) puis "enregistrer le lien sous" pour obtenir le pdf.

la nouvelle entité Group recense les zones de groupement d'adresses (Street, Area)

l'entité Position héberge la géométrie du numéro ou de la voie; elle permet aussi de référencer les compléments d'adresse (genre RESIDENCE, BATIMENT, ENTREE, ...), tout en autorisant de construire une hiéarchie entre ces compléments (via la colonne parent_id, qui permet de lier 2 occurences de Position entre elles)

enfin l'entité Postcode référencie les codes postaux (avec le libellé Acheminement)

* la cas d'une voie non numérotée avec 2 CP nécessite de dupliquer HN avec number à null, avec 1 CEA (1 par CP) propre à chaque cas