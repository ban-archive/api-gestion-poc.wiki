Date de la version de la base d'où est issu le MPD : 20/05/2016

![](https://github.com/laurentlabrunie/Utile/blob/master/utile/files/ban/model.png)

Click droit [ICI](https://github.com/laurentlabrunie/Utile/blob/master/utile//files/ban/model.pdf) puis "enregistrer le lien sous" pour obtenir le pdf.

* Certains type de données sont identifées à "other" car l'outil de modélisation n'a pas pu faire le rapprochement.

L'entité Group recense les zones de groupement d'adresses (Street, Area)

L'entité Position héberge la géométrie du numéro ou de la voie; elle permet aussi de référencer les compléments d'adresse (genre RESIDENCE, BATIMENT, ENTREE, ...), tout en autorisant de construire une hiéarchie entre ces compléments (via la colonne parent_id, qui permet de lier 2 occurences de Position entre elles)

Enfin l'entité Postcode référencie les codes postaux (avec le libellé Acheminement)

* la cas d'une voie non numérotée avec 2 CP nécessite de dupliquer HN avec number à null, avec 1 CEA (1 par CP) propre à chaque cas