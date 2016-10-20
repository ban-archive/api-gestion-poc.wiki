# Schéma simplifié des ressources principales
![](https://github.com/odorie/files/blob/master/ban/modele/modele_main_ressources.png)


#Ressources principales

Le modèle comprend les ressources principales suivantes :

- __housenumber__ définit une adresse logique (numéro, ordinal (bis, ter, A, B …) …) et est la classe centrale du modèle
- __group__ permet de modéliser les regroupements d'adresses, typiquement les voies, les lieux-dits, quartier, ancienne commune…. Un « HouseNumber » a un groupe principal parent_id (relation [n 1]) et éventuellement des groupes secondaires (la relation Hn\_group\_through  [n m] )
- __postcode__ définit les codes postaux. Un « HouseNumber » a un « Postcode » postcode_id (relation [n 1]). Attention dans la BAN, les codes postaux sont découpés aux communes
- __municipality__ définit les communes. Un « PostCode » et un « Group » ont une « Municipality » municipality_id (relation [n 1])
- __position__ précise la localisation physique d’une adresse. Elle peut aussi contenir des informations complémentaires (source de la donnée, type de localisation (« Bâtiment », « Entrée »…).   C’est la seule classe géométrique du modèle. Un « HouseNumber » peut avoir 0 ou n positions

Une adresse est au final représentée par la composition de ces différents éléments.

#Champs spécifiques des ressources principales

## Municipality

Champs|Type|Description|Liste de valeurs possibles               
:-----|:---|:----------|--------------------------
name|varchar(200)|Nom
alias|varchar(255)[]|Autres noms
insee|varchar(5)|Code insee
siren|varchar(9)|Code siren de la commune
postcodes|varchar[50]()|Liste des postcodes liés à la municipality

## PostCode

Champs|Type|Description|Liste de valeurs possibles               
:-----|:---|:----------|--------------------------
name|varchar(200)|Nom
alias|varchar(255)[]|Autres noms
code|varchar(255)|Code postal
municipality|varchar(50)|Lien vers la municipality
                 
## Group

Champs|Type|Description|Liste de valeurs possibles               
:-----|:---|:----------|--------------------------
name|varchar(200)|Nom
alias|varchar(255)[]|Autres noms
kind|varchar(64)|Type du groupe|area : lieu-dit
    |           |              |way : voie
adressing|varchar(16)|Type d'adressage|anarchical : les numéros de la voie ne sont pas ordonnés
         |           |                |classical : un côté de la rue porte des numéros pairs, l’autre des numéros impairs. Les numéros sont ordonnés
         |           |                |linear : les numéros sont ordonnés le long de chaque côté de la rue, mais sans distinction pair ou impair.
         |           |                |metric : les numéros correspondent à la distance entre leurs positions et le point origine de la rue.
         |           |                |mixed : la rue comporte 2 types d'adressages différents
fantoir|varchar(255)|code fantoir
laposte|varchar(10)|identifiant poste
ign|varchar(24)|identifiant ign
municipality_id|varchar(50)|Lien vers la municipality
                
## Housenumber

Champs|Type|Description|Liste de valeurs possibles               
:-----|:---|:----------|--------------------------
number|varchar(16)|Numéro
ordinal|varchar(16)|Extension ("BIS", "A" ...)
cia|varchar(100)|Clé d’interopérabilité du house number (concaténation du code insee, du code rivoli de la voie/lieu-dit, du numéro et de l’extension)
laposte|varchar(10)|Identifiant poste
ign|varchar(24)|Identifiant ign
parent|varchar(50)|Lien vers le groupe principal
ancestors|varchar(50)[]|Lien vers les groupes secondaires
postcode|varchar(50)|Lien vers le postcode

## Position

Champs|Type|Description|Liste de valeurs possibles               
:-----|:---|:----------|--------------------------
center|Point|Géométrie ponctuelle de l'adresse en WGS84
name|varchar(200)|Complément d'adressage|Par exemple "Entrée A", "Résidence des fleurs" ...
source|varchar(64)|Source de la donnée
kind|varchar(64)|Type de la localisation géométrique de la position|entrance : identifie le point d'accès principal à une enceinte ouverte ou fermée, un groupe de bâtiments, un terrain
    |           |                                                  |building : identifie un bâtiment ou une partie de bâtiment.
    |           |                                                  |staircase : identifie une cage d’escalier, en temps normal à l’intérieur d’un bâtiment
    |           |                                                  |unit : identifie un logement ou une pièce à l’intérieur d’un bâtiment
    |           |                                                  |parcel : identifie une parcelle cadastrale
    |           |                                                  |segment : position dérivée du segment de la voie de rattachement.
    |           |                                                  |utility : identifie un point d’accès technique (ex : local disposant d’organe de coupure eau, électricité, gaz, etc)
    |           |                                                  |postal : identifie un point de délivrance postale (boîte aux lettres)
    |           |                                                  |area : placé dans le lieu-dit
    |           |                                                  |unknown : type inconnu
positioning|varchar(32)|Méthode de positionnement|dgps : GPS différentiel
           |           |                         |gps : GPS
           |           |                         |imagery : saisie sur ortho ou autre
           |           |                         |projection : projection du centre parcelle sur le tronçon linéaire représentant la rue
           |           |                         |interpolation : placement par interpolation des numéros portés par le le tronçon linéaire représentant la rue 
           |           |                         |other : autre méthode
comment|text|Commentaire
ign|varchar(24)|Identifiant ign
parent|varchar(50)|Lien vers le groupe principal
ancestors|varchar(50)[]|Lien vers les groupes secondaires
postcode|varchar(50)|Lien vers le postcode
                 

## municipality

* name : lecture/écriture, not null
* insee : lecture/écriture, unique, taille 5, not null, identifier
* siren : lecture/écriture, unique, taille 9, identifier
* alias : lecture/écriture

### postcode

* name : lecture/écriture, not null
* code : lecture/écriture, not null
* alias : lecture/écriture
* municipality : lecture seule, not null, =municipality.id

### group

* name : lecture/écriture, not null
* fantoir : lecture/écriture, unique, identifier
* ign : lecture/écriture, unique, identifier
* laposte : lecture/écriture, unique, identifier
* kind : lecture/écriture, not null, (way, area)
* alias : lecture/écriture
* addressing : lecture/écriture, (classical, metric, linear, mixed, anarchical)
* municipality : lecture seule, not null, =municipality.id
### housenumber

* number : lecture/écriture
* ign : lecture/écriture, unique, identifier
* cia : lecture/écriture, unique, identifier
* laposte : lecture/écriture, unique, identifier
* ordinal : lecture/écriture
* source : lecture/écriture
* parent : lecture seule, not null, =group.id
* ancestors : lecture seule, =group.id
* postcode : lecture seule, =postcode.id

### position

* source : lecture/écriture
* positioning : lecture/écriture, not null, (dgpd, gpd, imagery, projection, interpolation, other)
* kind : lecture/écriture, not null, (postal, entrance, building, staircase, unit, parcel, segment, utility, unknown)
* center : lecture/écriture
* ign : lecture/écriture, unique
* comments : lecture/écriture
* complement : lecture/écriture
* housenumber : lecture seule, =housenumber.id