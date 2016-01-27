you can find **MCD** on Cacoo :
[MCD](https://cacoo.com/diagrams/D0AM91ztrNbaoRGp)
![](https://cacoo.com/diagrams/D0AM91ztrNbaoRGp-F5B4C.png)


la nouvelle entité Group recense les zones de groupement d'adresses (Street, Locality?, District, Postcode, ...)

* l'entité GroupType permet de définir ces différents types, avec la notion de référent, pour déterminer l'acteur responsable de sa maintenance, et peut-être des données ainsi collectées et attribuées

* la table d'association GroupThroughHn porte l'attachement multiple d'une Voie non numérotée avec plusieurs codes postaux (relation 1..n); à noter l'existence de la colonne attributes, pour associer ici le CEA (code Adresse diffusé dans HEXACLE) de cette voie avec chaque CP

* la table d'association GroupThroughMun permet elle-aussi l'attachement multiple d'une zone de groupement avec la commune, par exemple 1 CP partagé par 2 communes

l'entité Position permet de référencer aussi les compléments d'adresse (genre RESIDENCE, BATIMENT, ENTREE, ...), tout en autorisant de construire une hiéarchie entre ces compléments (via la colonne position_id, qui permet de lier 2 occurences de Position entre elles)