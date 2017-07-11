voici une liste d'adresses et leur modélisation dans la BAN:

1. Rue et lieu-dit avec code postal différent de celui de  sa commune

    Adresse |
    --------:|
    2 avenue d’Adoua, Juan les Pins, 06160 Antibes|

=> 1 housenumber ("2"), 1 Group ("avenue .."), 1 Group secondaire ("Juan les pins"), 1 Postcode ("06160), 1 Municipality ("Antibes")

2. Deux voies homonymes, avec lieu-dit

    Adresse 1 | Adresse 2
    ----------:|----------:
    1 place de la République, **Romette**, 05000 Gap |1 place de la République, 05000 Gap

=> appariement: 1 adresse avec lieux-dit

3. Deux voies homonymes, sans lieu-dit

    Voie 1 | Voie 2
    -------:|-------:
    rue des Fermes, 01500 Ambronay **(CEA= 010072236H)** |rue des Fermes, 01500 Ambronay **(CEA= 010072236T)**
    rue du Four, 01350 Ceyzerieu **(CEA= 0107322269)** |rue du Four, 01350 Ceyzerieu **(CEA= 01073222AM)**
    impasse du Four, 01350 Ceyzerieu **(CEA= 01073222A6)** |impasse du Four, 01350 Ceyzerieu **(CEA= 01073222C3)**

=> 2 adresses

4. Numéro dans un lieu-dit non dénommé en tant que voie

    Adresse |
    --------:|
    6 Jourdan, 33500 Arveyres|

=> le Group est un lieu-dit

5. Voie scindée non numérotée (sur commune pluri-CP)

    Voie 1 | Voie 2
    -------:|-------:
    La Biollaz, **01200** Chezery Forens |La Biollaz, **01410** Chezery Forens

=> 2 group différents
 
6. même numéro sur voies homonymes, avec CP différent (dont l'une des voies est attachée à un quartier)

    Adresse 1 | Adresse 2
    ----------:|----------:
    8 allée des Mimosas, **Juan Les Pins**, **06160** Antibes |8 allée des Mimosas, **06600** Antibes

=> 2 adresses

7. voie non numérotée attachée un quartier (ancienne commune) d'une commune

    Voie |
    -----:|
    L'Enchastre, **Châteauneuf les Moustiers**, 04120 La Palud sur Verdon|
    Impasse du Ravelin, **Romette**, 05000 Gap  

=> housenumber vide

8. Le code postal sur une voie  

Sur une route, une ou plusieurs adresses dépende(nt) d’un code postal différent. Il faut regarder hexavia, puri-distribué

=> OK puisque les adresses sont directement rattachées à un code postal 


9. Le type de voie  


Une voie commence en classique et se termine en métrique, ou linéaire et metrique.
Exemple: sur murat le quaire la rue avenue du maréchal leclerc est en linéaire et sur la bourboule la rue est en métrique.   
  
=> OK avec l'attribut "adressing" dans Group


10. Les empilements d’adresses IGN  

Les piles à l'IGN (Exemple: résidence Les sablons à Port Leucate )

=> 1 housenumber par numéro et la meilleure position

Si les empilements d’adresses se font sur des voies de type différent  
Exemple: La rue a le même nom de rue sur les 2 communes mais il y a des adresses  ID_SGA pour chaque commune, ce qui crée un empilement. Exemple : sur murat le quaire la rue avenue du maréchal leclerc est en linéaire et sur la bourboule la rue est en métrique. 
  
=> créer des group avec des adressing différents




