# S1b - Carène tortue à crête (candidate)

**Répond à :** [P1](../problematiques/structure.md) (survie coque), [P2](../problematiques/structure.md) (auto-redressement), [P3](../problematiques/structure.md) (ouvertures), [P10](../problematiques/energie.md) (production solaire), [P24](../problematiques/menaces.md) (enchevêtrement), [P28](../problematiques/survie.md) (flottabilité)

!!! warning "Concept candidat, pas retenu"
    S1b (repérée **C1** dans le rapport d'étude) est en concurrence avec [S1](s1-coque.md) et ses [variantes durcies C3/C4](s1-coque.md#variantes-durcies-c3-c4). Le choix se fera à la **maquette 1:3 modulaire** ([J1b](../synthese/jalons.md)). Cette configuration n'a **jamais navigué**.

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
| Solaire | ~1,15 m² (valeur [S1](s1-coque.md)) | Visé équivalent ; **ombre de la crête à chiffrer** |
| Traînée | Plus élevée (surface mouillée) | Moins de surface mouillée ; **fardage de la crête en plus** |
| Fabrication | Caissons d'ailes creux, complexes | Plus simple : crête mousse + plateaux |
| Coût matériaux | 265-675 € (maquette comprise) | 400-900 € (**estimation non sourcée**) |
| Maturité | Maquette (aXatlantic), jamais en traversée | **Calcul 2D seulement** ; briques éprouvées séparément |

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

!!! warning "Ordres de grandeur en 2D"
    À confirmer en **3D avec [Testa](https://github.com/epi-tortue/Testa)**, puis sur maquette. Testa modélise aujourd'hui une coque à pont bombé et ailes, avec une largeur hors-tout limitée à 0,80 m : il faut lui **ajouter la crête et les plateaux minces**, et relever cette limite pour tester 0,90 m.

## La masse des panneaux, contrainte de conception

Le calcul 2D montre qu'au-delà d'**environ 10 kg de panneaux tout en haut**, le bateau devient instable **même droit** (estimation 2D). Il faut des **panneaux souples ou semi-souples, sans verre ni cadre alu**. Voir [Composants](../composants.md).

## Faisabilité

**Moyenne.** La fabrication devrait être plus simple que les caissons d'ailes, mais le concept est moins mûr.

| Sous-tâche | Difficulté | Qui |
|---|---|---|
| Crête et plateaux dans Testa (GZ 3D) | Moyenne | Équipe logicielle |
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
| Prise d'eau lente de la mousse si la peau est abîmée | Élevée | Cellules fermées, peau renforcée, essais à 10 % puis 25 % d'eau |
| Position stable à 90° si les plateaux sont trop larges ou trop flottants | Critique | À vérifier sur la courbe GZ ; même pleins, ils déplacent de l'eau |
| Panneaux trop lourds en haut | Critique | Panneaux souples, masse pesée avant collage |
| Écart entre calcul 2D et réalité 3D | Critique | Testa 3D, maquette, puis chavirage grandeur nature |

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

Niveau de lecture de chaque source : [Sources & références](../synthese/sources.md).
