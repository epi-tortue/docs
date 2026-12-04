# S1b - Carène tortue à crête (candidate)

**Répond à :** [P1](../problematiques/structure.md) (survie coque), [P2](../problematiques/structure.md) (auto-redressement), [P3](../problematiques/structure.md) (ouvertures), [P10](../problematiques/energie.md) (production solaire), [P24](../problematiques/menaces.md) (enchevêtrement), [P28](../problematiques/survie.md) (flottabilité)

!!! warning "Concept candidat, pas retenu"
    S1b (repérée **C1** dans le rapport d'étude) est en concurrence avec [S1](s1-coque.md) et ses [variantes durcies C3/C4](s1-coque.md#variantes-durcies-c3-c4). Le choix se fera à la **maquette 1:3 modulaire** ([J1b](../synthese/jalons.md)). Cette configuration n'a **jamais navigué**.

!!! warning "Étude Testa du 3/12/2026 : la crête en tête du calcul 3D, décision de l'équipe en attente"
    L'[étude de comparaison des concepts](https://github.com/epi-tortue/Testa/blob/main/docs/README.md) de Testa a calculé 8 concepts en 3D, à 0,90 m de largeur hors-tout, avec deux tuyères. Ce sont des **calculs**, rien n'est encore mesuré.

    - Les **4 concepts à crête** sont GO et tiennent tous les cas dégradés éliminatoires (D1 à D8). C1 obtient 213,7 points, C1-bas 208,5, C5 196,1 et C1-court 169,5.
    - S1 (R0) et ses variantes C3 et C4 sont **NO-GO**.

    **C1 est le choix par défaut, C1-bas une alternative de même valeur.** Leur écart de 2,5 % vient entièrement du modèle de vent, qui n'est pas calé. Si l'équipe valide ces résultats, S1b (C1) devient la solution de coque.

## Pourquoi une alternative à S1

Le redressement de S1 dépend de trous **mouillés et ouverts en permanence**. S'ils se bouchent (anatifes, sargasses, sel, évent d'air obstrué), le bateau retourné flotte sur environ 0,80 m de large et **reste à l'envers**. C'est une défaillance **ponctuelle et silencieuse**.

Ordre de grandeur : la croissance moyenne mesurée sur *Lepas anserifera* est de **1,05 mm par jour** (UNSW). Un trou de 8 mm peut donc être obstrué en une à deux semaines si des larves s'y fixent (calcul simple, non mesuré sur nos trous), pour une mission de plusieurs mois.

La norme ISO 12217-2 détermine l'angle de stabilité nulle en supposant **étanches** toutes les ouvertures d'envahissement potentielles. Un concept qui *compte sur* l'inondation sort de ce cadre. La norme vise les voiliers habitables d'au moins 6 m : elle sert ici de **référence de méthode**, elle ne s'impose pas au bateau.

## Principe

On ne détruit plus la flottabilité retournée en inondant des ailes : on la **rend étroite**. Retourné, le bateau ne repose plus que sur une crête, donc il est instable et bascule.

### Géométrie de départ

| Élément | Valeur de départ (à optimiser) |
|---|---|
| Coque | U arrondi, ~0,50 m de large |
| Crête dorsale | étanche, **remplie de mousse à cellules fermées**, ~0,30 m de large × 0,20 m de haut, sur ~1,8 m |
| Plateaux solaires | minces (15-20 mm), **sans volume creux**, ~0,90 m de largeur hors-tout |
| Masses lourdes | batteries et lest au fond de coque |
| Option | crête un peu plus haute à l'arrière (biais de flottabilité arrière) |

### Coupe à l'endroit et retournée

```
 À L'ENDROIT - stable

                 ┌────────────┐          ← crête mousse pleine, étanche (~0,30 × 0,20 m)
                 │  ░░░░░░░░  │
  ═══════════════╪════════════╪═══════════════   ← plateaux minces (~0,90 m hors-tout)
            ╲                           ╱
 ~~~~~~~~~~~~╲~~~~~~~~~~~~~~~~~~~~~~~~~╱~~~~~~~~  flottaison
              ╲                       ╱
               ╰────── ▓▓▓▓▓▓▓ ──────╯     ← batteries + lest au fond (G bas)


 RETOURNÉ - instable, le bateau bascule

               ╭────── ▓▓▓▓▓▓▓ ──────╮     ← masses lourdes en haut : G haut
              ╱                       ╲
            ╱                           ╲
  ═══════════════╪════════════╪═══════════════   ← plateaux : ni caisson ni trou
                 │  ░░░░░░░░  │
 ~~~~~~~~~~~~~~~~│~~~~~~~~~~~~│~~~~~~~~~~~~~~~~  flottaison
                 └────────────┘            ← appui étroit (~0,30 m) au lieu de ~0,80 m
```

*Schéma de principe, pas à l'échelle : la position exacte des flottaisons sort du calcul.*

## Comparaison avec S1

Sauf mention contraire, ce tableau est une **appréciation de conception**, à confirmer en 3D puis sur maquette.

| Critère | S1 - ailes inondables | S1b - tortue à crête |
|---|---|---|
| Redressement intact | Oui, si les ailes s'inondent | Oui en calcul 2D (GZ > 0 de 0° à 180°) |
| Redressement dégradé | **Perdu si les trous sont bouchés** (silencieux) | Ne dépend d'aucune ouverture ; prise d'eau **lente** si la peau est abîmée |
| Accrochage | Quasi nul | Quasi nul sous l'eau ; bords de plateaux à soigner |
| Solaire | ~1,15 m² (valeur [S1](s1-coque.md)) | Testa (C1, 0,90 m) : 1,68 m² projetés, ombre de la crête **estimée à 16 %** de perte |
| Traînée | Plus élevée (surface mouillée) | Moins de surface mouillée ; **fardage de la crête en plus** |
| Fabrication | Caissons d'ailes creux, complexes | Plus simple : crête mousse + plateaux |
| Coût matériaux | 265-675 € (maquette comprise) | 400-900 € (**estimation non sourcée**) |
| Maturité | Maquette (aXatlantic), jamais en traversée | Calcul 2D, puis **calcul 3D Testa** (3/12/2026) ; contrôle FreeCAD partiel (4/12/2026) ; briques éprouvées séparément ; aucune mesure |

## Origine : un assemblage de briques éprouvées

Ce n'est **pas un bateau existant**.

| Brique | Ce qu'on en reprend | Ce qui ne s'y trouve pas |
|---|---|---|
| Canots auto-redressables de la **RNLI** | Volume haut étanche et masse basse | Plateaux solaires, taille de drone |
| Brevet de l'**université de technologie de Dalian** US 2020/0047860 | Pont étanche profilé « with middle and rear bulges » | Crête mousse, panneaux en débord |
| **Guan et al. 2020** | Optimisation automatique d'un pont auto-redressant (exemple : USV de 7 m) | Notre gabarit |
| Drone de surf **WHOI/Stanford** (Francis & Traykovski, 2021, 15 kg) | Dessus étanche qui redresse un petit engin *(d'après le rapport, article non lu)* | Endurance océanique |
| **Spotter Scout** (Sofar) | Panneaux débordant de la coque | Son redressement vient d'une **batterie en bas de quille**, et sa coque est librement inondée : ce n'est pas une preuve du principe de la crête |

Le site [aXatlantic](https://axatlantic.de) envisage aussi un grand capot rond au-dessus des panneaux et l'écarte pour son **fardage**. C'est la principale critique à laquelle S1b doit répondre. Il précise par ailleurs que le principe du pont interne fonctionne aussi sans ailes, avec un panneau plat posé sur une coque en forme de canot de sauvetage.

## Calcul 2D préliminaire

Coupe simplifiée, masses proches de [Testa](https://github.com/epi-tortue/Testa) (35-43 kg).

| Configuration | Résultat (estimation 2D) |
|---|---|
| **Crête de 20 cm** | GZ > 0 de 0° à 180°, ~65 mm de marge vers 150-165° |
| Crête de 12 cm | **Insuffisante** : GZ < 0 entre 150° et 165° |
| Pont plat | **Stable à l'envers** dès ~135° |
| **Crête en mousse pleine** (recommandée) | Un peu moins de GZ (~3,5 kg en haut), mais ne peut pas se remplir d'un coup |

!!! warning "Ordres de grandeur en 2D, dépassés par le calcul 3D"
    Ces chiffres 2D sont conservés pour l'historique. Depuis le 3/12/2026, [Testa](https://github.com/epi-tortue/Testa) modélise en 3D la crête, les plateaux minces et la largeur de 0,90 m. Voir la section suivante.

## Calcul 3D Testa (3/12/2026)

Sources : [docs/ de Testa](https://github.com/epi-tortue/Testa/blob/main/docs/README.md), pages
[5. Optimisation](https://github.com/epi-tortue/Testa/blob/main/docs/05-resultats-optimisation.md) et
[6. Recommandation](https://github.com/epi-tortue/Testa/blob/main/docs/06-recommandation.md). Tout est **calculé** :
aucune mesure.

| Grandeur | C1 optimisé | Départ 2D |
|---|---|---|
| Crête | ~21-23 cm de large × 23 cm de haut, sur 2,20 m | ~30 × 20 cm sur ~1,8 m |
| Plateaux | 18 mm, 0,90 m hors-tout | 15-20 mm, ~0,90 m |
| Coque | 2,35 m × 0,46 m au pont, V de 26°, tumblehome −10° | U arrondi ~0,50 m |
| LOA | 2,380 m (tuyères et 3 cm d'antennes compris) | – |
| Masse / KG | 50,3 kg (dont 9,9 kg de plomb coulé) / 16,0 cm | 35-43 kg |
| GZ | > 0 de 0° à 180° ; GZ min [90°, 170°] = 3,1 cm avec KG + 1 cm | > 0, ~65 mm de marge vers 150-165° |
| Production / traînée | 735 Wh/j ; 2,96 Wh/km à 1 m/s | – |

**Ce que le calcul a ajouté :**

- **Crête en 8 tronçons étanches.** D'un seul bloc, une crête dont 25 % du volume se remplit d'eau fait
  chavirer tous les concepts (−4,7 cm de GZ). En 8 tronçons, avec la masse des cloisons (~0,8 kg), le pire
  tronçon à 25 % d'eau garde +1,4 cm de GZ.
- **Lest coulé dans le V.** Avec des lingots du commerce, G monte de 0,5 à 0,9 cm.
- **Limite de redressement : crête de 18,4 cm** (17,7 à 19,2 cm pour une erreur de KG de ±2 cm). Une crête de
  12 cm est donc bien insuffisante, ce que donnait déjà le 2D.
- **Marges minces.** Une crête plus lourde, des panneaux à 3 kg/m², un Cd de fardage de 1,4 ou un G plus haut
  de 2 cm font perdre un critère (marge de GZ, gîte, franc-bord), mais pas le redressement. Il faut **peser une
  éprouvette** de crête et de panneau.

**Ce qui reste incertain :**

- le modèle de vent (il départage C1 et C1-bas) ;
- la traînée des appendices ;
- l'ombrage ;
- la structure des plateaux ;
- les vagues et la dynamique, absentes du calcul ;
- l'intégration du pont trapèze.

!!! warning "Contrôle FreeCAD (4/12/2026) et prochaine étape"
    Ship Workbench (dépôt [free-cad-sim](https://github.com/epi-tortue/free-cad-sim)) retrouve la courbe GZ de
    Testa **jusqu'à 15° de gîte**, à 1 mm près. Au-delà, les deux courbes divergent : le solide FreeCAD n'a pas
    les plateaux et son assiette est bloquée. La coque a depuis été retouchée dans FreeCAD pour la maquette.

    **Prochaine étape décidée :** recalculer la coque FreeCAD dans Testa. Si les calculs concordent, imprimer la
    maquette 1:3 ([J1b](../synthese/jalons.md)).

## La masse des panneaux, contrainte de conception

Le calcul 2D montre qu'au-delà d'**environ 10 kg de panneaux tout en haut**, le bateau devient instable **même droit** (estimation 2D). Il faut des **panneaux souples ou semi-souples, sans verre ni cadre alu**. Voir [Composants](../composants.md).

## Faisabilité

**Moyenne.** La fabrication devrait être plus simple que les caissons d'ailes, mais le concept est moins mûr.

| Sous-tâche | Difficulté | Qui |
|---|---|---|
| Crête et plateaux dans Testa (GZ 3D) | Moyenne | Équipe logicielle - **fait (3/12/2026)** |
| Crête mousse stratifiée | Moyenne | Fab-lab + formation |
| Plateaux minces résistants aux chocs | Élevée | Partenaire recommandé |
| Essais sur maquette modulaire | Faible à moyenne | Équipe, piscine |

## Matériel / composants

- Mousse rigide **à cellules fermées** (crête, âmes)
- Tissu de verre, résine époxy, renforts à la jonction plateau/coque
- Panneaux souples ou semi-souples ([S7](s7-bilan-energie.md))
- Lest interne au fond de coque, selon calcul GZ

## Coût estimatif

| Poste | Bas | Haut |
|---|---:|---:|
| **Matériaux (total)** | **400 €** | **900 €** |

*Estimation **non sourcée**, hors main-d'œuvre.*

## Avantages / Inconvénients / Risques

**Avantages**

- **Plus aucune ouverture** dont dépend le redressement
- Surface solaire conservée grâce aux plateaux minces
- Moins de surface mouillée
- Fabrication plus simple que les caissons d'ailes

**Inconvénients**

- Superstructure de ~20 cm : fardage et centre de gravité plus haut
- Remet en question la décision « [pont plat](../synthese/decisions.md#geometrie-du-pont-solaire-tranchee) » : ombre portée et cellules sur la crête à simuler
- Aucun retour d'expérience en mer dans cette configuration

**Risques**

| Risque | Gravité | Mitigation |
|---|---|---|
| Plateaux minces arrachés par une déferlante | Élevée | Dimensionner aux chocs ; cas « un plateau retiré » de la matrice J1b |
| Fardage de la crête | Moyenne | La garder la plus basse possible, la couvrir de cellules |
| Prise d'eau lente de la mousse si la peau est abîmée | Élevée | Cellules fermées, peau renforcée, **crête en 8 tronçons étanches** (Testa), essais à 10 % puis 25 % d'eau |
| Position stable à 90° si les plateaux sont trop larges ou trop flottants | Critique | À vérifier sur la courbe GZ ; même pleins, ils déplacent de l'eau |
| Panneaux trop lourds en haut | Critique | Panneaux souples, masse pesée avant collage |
| Écart entre calcul et réalité | Critique | Testa 3D (fait), contrôle FreeCAD (partiel), maquette, puis chavirage grandeur nature |

## Autres pistes du rapport

- **C3 / C4** : variantes durcies des ailes inondables, voir [S1](s1-coque.md#variantes-durcies-c3-c4).
- **C5 - quillon court intégré logeant la batterie** : famille considérée par le rapport comme la plus éprouvée en mer. *SeaLeon* (quille en plomb intégrée à la coque) a une courbe **calculée** positive jusqu'à 171°. Déroge en partie à « rien ne dépasse ».
- **C8 - sac de redressement au CO₂ à levier pesant** : secours seulement.

**Concepts écartés**

- **Sphère avec pendule interne** : la coque tourne librement, donc pas de pont solaire fixe.
- **Capot rond par-dessus les panneaux** : écarté par aXatlantic pour son fardage.

## Exemples & sources

- [RNLI, *How do lifeboats self-right?*](https://rnli.org/magazine/magazine-featured-list/2021/november/how-do-lifeboats-self-right) et [Paffett, *Failsafe part 1* (1984)](https://lifeboatmagazinearchive.rnli.org/volume/49/487/failsafe-part-1-capsizing-and-righting-by-james-paffett-rcnc-ceng-frina-honfni-frsa-chairman-of-the-technical-consultative-committee)
- [Brevet Dalian US 2020/0047860](https://patents.google.com/patent/US20200047860A1/en)
- [Guan et al. 2020](https://eld.bl.uk/catalog/100116293990_0x000001) (résumé)
- [Francis & Traykovski 2021](https://par.nsf.gov/biblio/10316266) (notice)
- [Sofar Ocean, Spotter Scout](https://www.sofarocean.com/posts/how-spotter-scout-is-engineered-for-months-at-sea)
- [Akiyama et al. 2021 (*SeaLeon*)](https://mdpi-res.com/d_attachment/applsci/applsci-11-08046/article_deploy/applsci-11-08046-v2.pdf)
- [EurekAlert/UNSW, croissance des *Lepas*](https://www.eurekalert.org/news-releases/793489)
- [ISO 12217-2:2022 (extrait)](https://cdn.standards.iteh.ai/samples/79073/29b26dc98fec442d9d9681758fc1b707/ISO-12217-2-2022.pdf), définition de l'angle de stabilité nulle
- Rapport d'étude interne et calculs de stabilité 2D (non publiés ici)
- [Testa, étude de comparaison des concepts](https://github.com/epi-tortue/Testa/blob/main/docs/README.md) (3/12/2026), calcul 3D
- [free-cad-sim](https://github.com/epi-tortue/free-cad-sim) : contrôle Ship Workbench et coque de la maquette (4/12/2026)

Niveau de lecture de chaque source : [Sources & références](../synthese/sources.md).
