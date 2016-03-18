voici une liste d'adresses type
le but est de vérifier que la modélisation retenue fonctionne bien pour tous les cas d’adresses existantes

**Pour La Poste:**

1. Lieu-dit avec CP différent de celui de  sa commune

    Adresse |
    --------:|
    2 avenue d’Adoua, Juan les Pins, 06160 Antibes|

2. Deux voies homonymes, avec lieu-dit

    Adresse 1 | Adresse 2
    ----------:|----------:
    1 place de la République, **Romette**, 05000 Gap |1 place de la République, 05000 Gap

3. Deux voies homonymes, sans lieu-dit

    Voie 1 | Voie 2
    -------:|-------:
    rue des Fermes, 01500 Ambronay **(CEA= 010072236H)** |rue des Fermes, 01500 Ambronay **(CEA= 010072236T)**
    rue du Four, 01350 Ceyzerieu **(CEA= 0107322269)** |rue du Four, 01350 Ceyzerieu **(CEA= 01073222AM)**
    impasse du Four, 01350 Ceyzerieu **(CEA= 01073222A6)** |impasse du Four, 01350 Ceyzerieu **(CEA= 01073222C3)**

4. Numéro dans un lieu-dit non dénommé en tant que voie

    Adresse |
    --------:|
    6 Jourdan, 33500 Arveyres|

5. Voie scindée non numérotée (sur commune pluri-CP)

    Voie 1 | Voie 2
    -------:|-------:
    La Biollaz, **01200** Chezery Forens |La Biollaz, **01410** Chezery Forens

    :memo: à noter que ce cas est dénombré seulement 53 fois
 
6. même numéro sur voies homonymes, avec CP différent (dont l'une des voies est attachée à un quartier)

    Adresse 1 | Adresse 2
    ----------:|----------:
    8 allée des Mimosas, **Juan Les Pins**, **06160** Antibes |8 allée des Mimosas, **06600** Antibes

7. voie non numérotée attachée un quartier (ancienne commune) d'une commune

    Voie |
    -----:|
    L'Enchastre, **Châteauneuf les Moustiers**, 04120 La Palud sur Verdon|
    Impasse du Ravelin, **Romette**, 05000 Gap  


8. Le code postal sur une voie  

Sur une route, une ou plusieurs adresses dépende(nt) d’un code postal différent. Il faut regarder hexavia, puri-distribué
(on cherche des exemples concrets - il y en a beaucoup, ne serait-ce qu'en Normandie)    


9. Le type de voie  


Une voie commence en classique et se termine en métrique, ou linéaire et metrique.
Exemple: sur murat le quaire la rue avenue du maréchal leclerc est en linéaire et sur la bourboule la rue est en métrique.   
  


**Spécificité Pour l'IGN:**  

Ce qui est important pour nous, pour notre SI est de gérer dans la BAN l'empilement d'adresses, c'est à dire une superposition géométrique de points adresses, qui n'avaient pas de géométrie initialement, et qui ont été interpolées (à la parcelle, à la voie ou à la commune). A priori dans la BAN, on ne fait pas cependant d'interpolation, donc je ne sais pas si ce sera un problème. 

A titre d'exemples:
1. Les empilements d’adresses dans des résidences  

Les piles en particulier les adresses correspondent à des immeubles, résidence ou lotissement mais il n’y a pas d’adressage structuré pour reporter le toponyme sur le lieu-dit ou l’allias des tronçons et borner les voies.
Exemple: résidence Les sablons à Port Leucate  


2. Les empilements d’adresses sur des voies de type différent  

Cas 1: La rue a le même nom de rue sur les 2 communes mais il y a des adresses  ID_SGA pour chaque commune, ce qui crée un empilement. Exemple : sur murat le quaire la rue avenue du maréchal leclerc est en linéaire et sur la bourboule la rue est en métrique.   

Cas 2: Empilements pour la « cité du moulin à vent » sur la communes de Lempdes: nom de rue droite cite « le moulin a vent » en linéaire et nom de rue gauche R DE LA TREILLE en classique.  


3. Les attributs d’adresses entraînant des empilements  

La ville d’Arles dispose d’attributs sur les adresses qui sont importants (nb de caractères) et ne peuvent être intégrés dans le SGA :   
_ Types d’adresses métriques qui peuvent aller jusqu’à 15 551 (plus de 4 caractères)  
_ Indices de répétition numérique dépassant le 9 (plus de 1 caractère)   


4. Mauvais appariement entraînant des empilements  

Mauvais appariement des adresses à cause des types de voies non prises en compte (adresses rue de paris et avenue de paris vont être appariées)

