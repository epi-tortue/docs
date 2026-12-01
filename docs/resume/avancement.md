# État d'avancement & enjeux

## Où en est le projet ?

!!! note "Stade actuel : avant-projet / page blanche"
    Le bateau n'existe pas encore. Le projet en est à ses débuts. Les seuls livrables actuels sont les **documents d'analyse** (dont ce site fait partie).

!!! info "Carène en cours de choix"
    Une étude a mis en évidence la **défaillance silencieuse** des ailes inondables ([S1](../solutions/s1-coque.md)) et propose une alternative, la [tortue à crête (S1b)](../solutions/s1b-crete.md). Prochaine marche : la **maquette 1:3 modulaire** ([J1b](../synthese/jalons.md)). Rien n'est figé avant.

Cette situation est **normale et saine** pour un projet pluriannuel. Toutes les équipes de référence ont commencé ainsi :

- L'**ENSTA Bretagne** a construit *Breizh Spirit I* comme simple **plateforme de test** avant d'en dériver deux bateaux
- L'IFREMER/ENSTA a fait évoluer *VAIMOS* sur des sorties de plus en plus longues (>100 km, puis >350 km) dans la rade de Brest avant toute ambition océanique

Le bon réflexe n'est pas de viser l'Atlantique d'emblée, mais de **gravir des marches** (voir [S20 - Démarche progressive](../solutions/s20-demarche.md)).

## Enjeux techniques

Le bateau doit fonctionner **seul pendant 2,5 à 4 mois** dans l'un des milieux les plus hostiles au monde, sans aucune maintenance.

### Trois familles de risque (par ordre de fréquence dans l'historique)

=== "Logiciel"
    **18 % de la probabilité d'échec prédite** (analyse Peruagus).
    
    L'incapacité du code à gérer un événement non prévu : capteur qui ment, météo extrême, état dégradé, combinaisons rares.
    
    → Problèmes [P16](../problematiques/logiciel.md), [P17](../problematiques/logiciel.md), [P18](../problematiques/logiciel.md), [P19](../problematiques/logiciel.md)

=== "Dangers humains externes"
    Capture par bateaux de pêche, enchevêtrement dans des filets, collision.
    
    C'est la cause d'échec **la plus citée par les organisateurs**.
    
    Le **ramassage par des pêcheurs** y est plus fréquent que l'accrochage dans un filet ([P24](../problematiques/menaces.md)).

    → Problèmes [P22](../problematiques/securite.md), [P23](../problematiques/securite.md), [P24](../problematiques/menaces.md)

=== "Mécanique"
    Pannes d'usure, dont **le gouvernail est le tueur n°1 récurrent**.
    
    SeaCharger est mort deux fois sur une perte de gouvernail/hélice.
    
    → Problèmes [P7](../problematiques/direction.md), [P8](../problematiques/direction.md), [P9](../problematiques/direction.md)

## Enjeux humains

Une équipe de ce type est par nature **pluridisciplinaire et tournante**. Les équipes SailBot qui durent sont composées de membres en mécanique, génie naval, électronique et logiciel.

Deux impératifs :

- **Documenter sans relâche** pour assurer la transmission entre générations de contributeurs 
- **Financement et animation** : l'ENSTA Bretagne a réinvesti les 10 000 € du Trophée Poséidon DCNS dans la version suivante de son robot

## Enjeux calendaires

Le projet est intrinsèquement **pluriannuel** :

- La traversée elle-même dure des mois
- La construction et la **validation** en durent bien davantage
- Peruagus a fait tourner son moteur **plus de 3 000 heures** au banc avant lancement
- Un servo de barre doit encaisser **2 à 3 millions de cycles**

La **fenêtre de lancement** est contrainte : pour la route Ouest→Est, l'été est le bon créneau (la fenêtre de SB Met, départ début juin).

!!! warning "Règlement à vérifier chaque année"
    Les règles sont **révisées chaque décembre**. Vérifier impérativement le règlement de l'année, les lignes de départ/arrivée et la procédure d'inscription avant tout engagement de conception.
