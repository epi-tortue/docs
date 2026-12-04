# Décisions à trancher en amont

Ces décisions doivent être arrêtées avant de figer la conception (jalon J0).

---

## Taille du bateau

**Options :** 1 m initial vs ~1,5-2 m vs **jusqu'à ~2,35 m**

Monter en taille **aide toutes les fonctions** :

| Critère | 1 m | ~1,5-2 m | ~2,35 m |
|---|---|---|---|
| Surface solaire | Faible | Plus grande | La plus grande |
| Tenue à la mer | Limitée | Meilleure | La meilleure |
| Vitesse de coque | ~2,4 nœuds | ~3,4 nœuds (à 2 m) | Légèrement supérieure à celle de 2 m |
| Complexité | Moindre | Plus grande | Plus grande (transport, mise à l'eau) |

!!! tip "Recommandation"
    Viser **~1,5-2 m** pour la première vraie tentative, après un **prototype plus petit** pour valider le logiciel.

!!! info "Option 2,35 m (rapport d'étude)"
    Une coque de 2,0 m laisse environ **0,4 m inutilisé**. Le rapport propose **jusqu'à ~2,35 m, antennes comprises dans les 2,4 m**. La longueur hors-tout du règlement inclut tout ce qui dépasse : safrans, bout-dehors, antennes. Contrepartie : le handicap (temps × √L / √2,4) avantage les bateaux courts, avec une longueur L mesurée **hors antennes et équipements au-dessus du pont**.

---

## Puissance solaire installée *(nouvelle - la plus structurante)*

**Options :** 100 Wc (nomenclature initiale) vs **≥ 200 Wc**

| Critère | 100 Wc | 250 Wc |
|---|---|---|
| Journée moyenne, dispo propulsion | 156 Wh | 566 Wh |
| **Journée couverte** | **−34 Wh (déficit)** | +91 Wh |
| Septembre à 50°N | quasi à l'arrêt | ~1 nœud |
| Vitesse moyenne réelle | ~1,0 nd | ~1,5 nd |
| Transpondeur AIS classe B | insoutenable | budgétable |
| Surcoût | - | ~330 € |

!!! tip "Recommandation"
    **≥ 200 Wc, cible 250 Wc.** C'est le seul poste du budget dont la réduction compromet directement la mission. Voir [S7 - Bilan énergétique](../solutions/s7-bilan-energie.md).

---

## Géométrie du pont solaire *(tranchée)*

**Options :** pont plat vs plan incliné vs toit à deux pans

Un plan incliné ne rapporte que si son **azimut** pointe vers le soleil. Ici
l'azimut est esclave du **cap**, imposé par la route et non par le soleil.

| Géométrie | vs pont plat | **si le cap s'inverse** |
|---|---:|---:|
| **Pont plat** | - | - |
| Pont bombé 8° | −0,7 % | −0,7 % |
| Toit 2 pans 15° | −2,4 % | −2,4 % |
| Plan incliné 20° tribord | +1,2 % | **−9,7 %** |
| Plan incliné 35° tribord | −3,5 % | **−22,0 %** |
| *[réf.] suiveur 2 axes* | *+15,6 %* | - |

!!! tip "Recommandation - décision prise"
    **Pont plat, avec un bombé de 5 à 10° stratifié dans la forme de la carène**,
    panneaux semi-rigides collés affleurants, sans support ni fixation traversante.

    Le bombé est un choix **hydraulique** - évacuer l'eau et permettre le rinçage
    à la pluie - et non photovoltaïque : il coûte 0,7 % de récolte pour éviter un
    encrassement au sel qui se chiffre en 5-15 %.

    Bénéfice secondaire majeur : pas de superstructure inclinée, donc pas de
    centre de gravité relevé (cf. auto-redressement [S1](../solutions/s1-coque.md)),
    pas de windage parasite à 1,5 nd, pas de prise aux déferlantes ni aux filets,
    et aucun perçage du stratifié ([S9](../solutions/s9-etancheite.md)).

    La [carène S1b](../solutions/s1b-crete.md), si elle était choisie, **rouvrirait ce point** : crête d'environ 22 × 23 cm, ombre portée et cellules hors du plan du pont. Testa estime la perte d'ombrage à 16 % pour C1, avec un modèle simple (ciel uniforme, coupe au maître-bau), à confirmer.

    Justification complète : [Annexe - Simulation solaire](simulation-solaire.md).

---

## Fractionnement des MPPT *(tranchée - confirme S6)*

**Options :** 1 MPPT unique vs 1 par chaîne vs 1 par panneau

| | Coût | Gain |
|---|---|---|
| Autoconsommation (~0,12 W/unité) | ~6 Wh/j pour 2 | - |
| Rendement à charge partielle | 1-2 % | - |
| Immunité au mismatch | - | évite des pertes en dizaines de % si un panneau est souillé ou endommagé |
| Redondance | - | supprime un point de défaillance unique |

!!! tip "Recommandation - l'architecture S6 est déjà conforme"
    **Conserver 2 MPPT, un par chaîne**, comme prévu dans
    [S6](../solutions/s6-energie.md). Aucune modification nécessaire.

    Règle à respecter : **un MPPT par orientation, jamais moins**. Tous les
    panneaux étant à plat, il n'y a qu'une orientation - 2 contrôleurs suffisent,
    et leur justification est la **redondance**, pas le rendement. Un 3ᵉ ne se
    justifierait que si des panneaux de flancs étaient ajoutés, et ceux-ci ne
    devront alors jamais partager un contrôleur avec le pont.

    Le fractionnement coûte 2-3 % de rendement. Il achète la suppression d'un
    mode de panne fatal : un MPPT unique qui grille, c'est 100 % de la production
    perdue, donc le bateau.

---

## Carène : S1 ailes inondables, S1 durcie (C3/C4) ou S1b tortue à crête

*(ouverte)*

| Critère | [S1](../solutions/s1-coque.md) ailes inondables | [S1 durcie C3/C4](../solutions/s1-coque.md#variantes-durcies-c3-c4) | [S1b](../solutions/s1b-crete.md) tortue à crête |
|---|---|---|---|
| Redressement intact | Oui si inondation complète | À démontrer | Oui (**calcul 3D Testa**, 3/12/2026) |
| Verdict Testa à 0,90 m (3/12/2026) | **NO-GO** | **NO-GO** | **GO**, tous cas dégradés tenus (C1 : 213,7 points) |
| Trous bouchés | **Reste à l'envers** | Risque réduit, pas supprimé | Sans objet |
| Défaillance silencieuse | Oui | Moins probable | Prise d'eau lente de la mousse, limitée par **8 tronçons étanches** |
| Accrochage | Quasi nul | Quasi nul | Quasi nul, bords de plateaux à soigner |
| Surface solaire | ~1,15 m² | Voisine de S1 | 1,68 m² projetés (C1), ombre de crête **estimée à 16 %** |
| Fardage | Faible | Faible | **Crête d'environ 22 × 23 cm** |
| Fabrication | Caissons complexes | Encore plus complexe | Plus simple |
| Maturité | Maquette (aXatlantic) | Papier (C3), brevet voisin (C4) | Calcul 3D, contrôle FreeCAD partiel, jamais navigué |

!!! tip "Recommandation"
    **Trancher par la maquette 1:3 ([J1b](jalons.md)), sans figer avant.** Aucune commande de moules tant que la matrice de défaillances n'est pas passée. Critère : redressement à **100 % dans chaque cas de défaillance unique**.

!!! warning "Proposition à valider par l'équipe (4/12/2026)"
    Le calcul ([étude Testa du 3/12/2026](https://github.com/epi-tortue/Testa/blob/main/docs/README.md)) désigne **S1b, concept C1**, comme solution de coque. C1-bas est une alternative de même valeur : leur écart de 2,5 % vient du modèle de vent, qui n'est pas calé.

    Ordre convenu :

    1. recalculer dans Testa la coque retouchée dans FreeCAD ;
    2. si les calculs concordent, imprimer la maquette 1:3 avec des crêtes de 16, 22 et 28 cm ;
    3. essayer la maquette en piscine.

    Si la maquette confirme les prédictions, S1b devient la solution de coque et S1 passe en alternative.

---

## Safran ou direction différentielle

*(ouverte)*

| Critère | Safran(s) et actionneur ([S5](../solutions/s5-barre.md)) | Deux tuyères, direction différentielle, sans safran |
|---|---|---|
| Panne mécanique dominante | Safran et actionneur, **tueur n°1 historique** | Supprimée |
| Redondance propulsion | Non, sans propulseur d'appoint | Oui, partielle |
| Gouverne moteur arrêté | Oui, si le bateau a de l'erre | **Aucune** |
| Points d'accroche | Safran et pod | **Deux tuyères** et ailerons en V |
| Effet de la gîte | Faible | Tuyères immergées jusqu'à ~15-20° : **à vérifier** |
| Détection d'anomalie | Capteur d'angle de barre | Courant de chaque ESC |

!!! tip "Recommandation"
    **Essayer les deux tuyères** en bassin, y compris avec **un propulseur coupé**, avant d'abandonner le safran.

---

## Largeur de coque & ailes

**Options :** coque nue étroite vs **carène à ailes inondables** ([aXatlantic](https://axatlantic.de))

| Critère | Coque nue + quille | Ailes inondables |
|---|---|---|
| Surface de pont exploitable | ~0,55 m² (~120 Wc) | ~1,15 m² (~250 Wc) |
| Accroche filets | Élevée | Quasi nulle |
| Traînée | Plus faible | Plus élevée |
| Auto-redressement | Éprouvé | Validé en maquette seulement |
| Fabrication | Simple | Moules complexes |

!!! tip "Recommandation initiale - rouverte"
    Cette décision écarte la quille lestée, mais **le choix entre S1, S1 durcie et S1b est rouvert** (voir [ci-dessus](#carene-s1-ailes-inondables-s1-durcie-c3c4-ou-s1b-tortue-a-crete)). Le calcul Testa du 3/12/2026 donne S1 NO-GO à 0,90 m de largeur hors-tout.

    **Ailes inondables** ([S1](../solutions/s1-coque.md)). Réversible jusqu'au jalon [J1b](jalons.md) : si l'essai de chavirage grandeur nature échoue, retour à la quille lestée avec perte de surface solaire assumée.

---

## Propulsion principale

**Options :** hélice seule vs hybride

!!! tip "Recommandation"
    **Hélice seule en v1** - premier essai sûr.  
    Ailerons à vagues en **couche expérimentale séparée** (voir [S20](../solutions/s20-demarche.md)).

---

## Division

**Options :** autonome vs non-habitée

| Critère | Autonome | Non-habitée |
|---|---|---|
| Prestige | Plus élevé | Standard |
| Contrainte | Données publiques seulement | Re-routage à distance autorisé |
| Tolérance aux bugs | Nulle | Plus grande |
| Référence | C-Star PC13 (2026, voile, **jury à confirmer**) | SB Met a réussi ici |

!!! tip "Recommandation"
    À arbitrer selon l'**ambition et la maturité logicielle**. Les deux réussites, *SB Met* (non-habitée) et *C-Star PC13* (autonome), sont des **voiliers** : aucune référence motorisée, quelle que soit la division.

---

## Route & saison

**Options :** Ouest→Est estivale d'abord vs Est→Ouest

!!! tip "Recommandation"
    **Ouest→Est estivale** d'abord (recommandé). Est→Ouest plus tard (91 % de probabilité d'ouragan selon Peruagus).

---

## Acheter vs fabriquer les briques critiques

Arbitrer entre :

| Poste | Fabriquer (DIY) | Acheter (ASV-grade) |
|---|---|---|
| Couplage magnétique | 30-60 € - à valider au banc | Plusieurs centaines d'€ - éprouvé |
| Servo de barre | 50-200 € - incertitude durée de vie | Coûteux - certifié |
| Propulseur | Blue Robotics T200 (~200 €) | Blue Trail (centaines d'€) |

!!! info "Critère de décision"
    Si le composant DIY tient >2 000 h au banc sans défaillance → le garder. Sinon → ASV-grade.
