voici une liste d'adresses type
le but est de vérifier que la modélisation retenue fonctionne bien pour tous les cas d’adresses existantes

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
    Impasse du Ravelin, **Romette**, 05000 Gap|
