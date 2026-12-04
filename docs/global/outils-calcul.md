# Outils de calcul : Testa

*État au **4 décembre 2026**. Sources : le [README de Testa](https://github.com/epi-tortue/Testa/blob/main/README.md),
[`coque/params.py`](https://github.com/epi-tortue/Testa/blob/main/coque/params.py) et l'étude
[docs/](https://github.com/epi-tortue/Testa/blob/main/docs/README.md) du 3/12/2026, tous sur le commit `44de3d6` de `main`.*

[Testa](https://github.com/epi-tortue/Testa) est le programme Python qui **dessine, évalue et optimise la
coque** d'Epi'Tortue. Il répond à une question : quelle forme de coque se redresse seule après un chavirage,
reste stable sous le vent et porte le plus de panneaux solaires pour la moindre énergie de propulsion ?

!!! warning "Un calcul, pas une mesure"
    Aucun résultat de Testa n'a encore été confronté à une mesure. Le README précise aussi que le code a été
    écrit presque entièrement par une IA et n'a pas encore été vérifié par un humain. Des garde-fous existent :
    des tests automatiques (88 sur 88 réussis d'après le journal du 3/12/2026), dont un test de non-régression, un journal des choix faits sans validation, et des
    hypothèses commentées dans `params.py`. La maquette 1:3 servira de premier contrôle.

## 1. Ce que Testa calcule

| Étape | Ce que fait le programme | Fichiers |
|---|---|---|
| **Géométrie** | Construit une coque à partir de 15 paramètres (longueur, largeur, creux, V du fond, évasement, bouchain, relèvements, pont bombé). Les sections sont des courbes de Bézier, assemblées en un maillage 3D fermé (trimesh). S'y ajoutent des composants : ailes, crête, plateaux, quillon, tuyères, aileron | `coque/geometrie.py`, `mesh.py`, `ailes.py`, `composants.py`, `concepts.py` |
| **Masses** | Additionne la structure (sandwich mousse et verre-époxy calculé sur les surfaces), les batteries, l'électronique, les panneaux et le lest. Les masses lourdes sont logées au plus bas dans la coque | `masses.py` |
| **Stabilité** | Calcule la **courbe GZ** de 0° à 180° par la méthode des « carènes inclinées » : pour chaque gîte, il cherche le plan d'eau qui porte le poids, assiette libre, puis le bras de levier | `gz.py`, `flottaison.py` (moteur rapide, environ 1 ms par équilibre), `stabilite.py` |
| **Traînée** | Frottement selon la ligne ITTC-57, facteur de forme, terme de vague forfaitaire, appendices (tuyères, supports, aileron) et traînée de l'air (fardage) | `propulsion.py`, `evaluation.py` |
| **Production solaire** | Aire des panneaux × 85 % de couverture × **615 Wh/m²/j** × cos(gîte sous le vent moyen), moins l'ombre de la crête | `energie.py`, `plt/pont/pont_solaire.py` |
| **Vent** | Gîte d'équilibre sous 7 et 10 m/s. Vitesse utile par vent de travers et face au vent avec la puissance disponible | `vent.py`, `evaluation.py` |
| **Cas dégradés** | Rejoue la stabilité avec une panne cachée : trous bouchés, eau dans un volume, masse en trop, lest décalé, plateau arraché (D1 à D8, voir le [glossaire](glossaire.md#cas-degrades-d1-a-d8)) | `evaluation.py` |
| **Optimisation** | **CMA-ES** multi-départs : un algorithme évolutionnaire qui fait évoluer une population de coques vers le meilleur score, avec reprise automatique. Un balayage **Sobol** (tirages répartis uniformément) sert à trouver des points de départ | `optim.py`, `resolve.py`, `comparer_concepts.py` |

Testa contient **deux modèles** :

- **R0 historique** (`resolve.py`) : la coque S1 à ailes inondables. 19 variables (15 de coque, 3 d'ailes, le
  lest), largeur hors-tout ≤ 0,80 m. C'est le modèle décrit en premier dans le README.
- **Comparaison de concepts** (`comparer_concepts.py`, ajoutée début décembre 2026) : 8 concepts (R0, C1,
  C1-bas, C1-court, C2, C3, C4, C5), tous avec deux tuyères. Chacun a ses variables propres (crête, plateaux,
  aileron...), la largeur hors-tout est limitée à 0,90 m, et les cas dégradés D1 à D8 sont testés.

## 2. Les notions à connaître

Une figure vaut mieux qu'un long texte : voir [1. Principes](https://github.com/epi-tortue/Testa/blob/main/docs/01-principes.md)
dans le dépôt Testa.

- **G, le centre de gravité.** Il ne dépend que de la répartition des masses. Sa hauteur au-dessus de la quille
  s'appelle **KG**. Plus KG est bas, plus le bateau est stable à l'endroit, et moins il l'est à l'envers.
- **B, le centre de carène.** C'est le centre du volume d'eau déplacé. Quand le bateau gîte, B se déplace.
- **GZ, le bras de levier de redressement.** C'est l'écart horizontal entre la verticale de G et celle de B. Le
  couple de redressement vaut `masse × g × GZ`. GZ > 0 : le bateau revient vers la position droite. GZ < 0 : il
  part vers l'envers.
- **La courbe GZ** donne GZ pour chaque gîte, de 0° (droit) à 180° (retourné). Un bateau **auto-redressant** a
  GZ > 0 sur tout ]0°, 180°[ : il n'a aucune position d'équilibre stable autre que droite.
- **GM0** est la pente de la courbe à l'origine : la raideur pour les petites gîtes. Trop faible, le bateau
  roule et se couche sous le vent ; ses panneaux voient alors moins le ciel.
- **AVS** (*angle of vanishing stability*) est l'angle où GZ repasse à zéro. Au-delà, le bateau part à l'envers.
  Testa veut **AVS = 180°**.
- **Le franc-bord** est la hauteur entre la flottaison et le bord du pont. C'est la réserve avant que l'eau
  n'embarque.

Pour un bateau qui doit se redresser seul, ce qui compte est la **largeur de la flottaison une fois retourné**.
Si elle est large, le bateau flotte à l'envers comme un radeau et y reste. Si elle est étroite, comme une crête,
il bascule et se redresse.

## 3. Le score

```
score = production solaire [Wh/j] × cos(gîte sous 7 m/s)
        ─────────────────────────────────────────────────  −  pénalités
              énergie pour 1 km à 1 m/s [Wh/km]
```

Le quotient se lit en **kilomètres parcourus par jour avec l'énergie du jour**, à 1 m/s. Ce n'est pas une
prévision de vitesse : c'est un indicateur pour **comparer** des coques entre elles.

- Le **score brut** (« score Testa ») est le quotient seul.
- Le **score pénalisé** est ce que l'optimiseur maximise : le score brut moins les pénalités. Par exemple,
  200 points par cm de GZ manquant, 20 points par degré de trop, 300 points par cas dégradé raté, 5 points par
  watt qui manque pour tenir le vent.
- **Ne comparez jamais un score brut à un score pénalisé.** C1 fait 248 en brut et 213,7 en pénalisé.

## 4. Les critères GO

Un concept est **GO** quand il respecte **tous** ces critères à l'état intact. Chacun est expliqué ici.

!!! note "Marge sur G"
    Tous les critères de GZ sont évalués avec **KG relevé de 1 cm** (`MARGE_KG`), soit environ 300 g oubliés
    sur le pont : GZ_robuste(φ) = GZ(φ) − 1 cm × sin φ.

| Critère | Seuil (`params.py`) | Pourquoi |
|---|---|---|
| GZ > 0 sur ]0°, 180°[ | partout | Aucune position stable à l'envers ou couchée |
| GZ minimal entre 90° et 170° | **≥ 3 cm** | Assez de couple pour revenir quand le bateau est très couché. 1 cm ne vaut que 3,5 N·m pour 36 kg |
| GM0 | **≥ 3 cm** | Un plancher de raideur initiale ; c'est la gîte sous le vent qui dimensionne vraiment |
| Aire sous GZ de 0 à 60° | ≥ 15 mm·rad | Réserve d'énergie face aux vagues |
| Gîte sous 10 m/s (~20 nœuds) | **≤ 12°** | Tenue au vent fort |
| Gîte sous 7 m/s (vent moyen) | **≤ 5°** | Les panneaux doivent rester face au ciel |
| Franc-bord au repos | **≥ 8 cm** | Réserve avant embarquement d'eau |
| Largeur hors-tout | **≤ 0,80 m** (R0) ; **≤ 0,90 m** (comparaison) | Choix de conception, le règlement ne borne pas la largeur |
| LOA, réserve antennes comprise | ≤ 2,40 m | Règlement |
| *Ailes inondables seulement* : aile basse inondée **après 25°** de gîte | ≥ 25°, et 5° au-delà de la gîte sous 10 m/s | Sinon l'aile se remplit au premier coup de gîte et la coque perd sa raideur |
| *Ailes inondables seulement* : pas de **piège ailes sèches** | trous à ≥ 2 cm sous l'eau à chaque équilibre stable « ailes sèches » entre 90° et 180° | Sinon le bateau reste couché sur une aile qui ne se remplit jamais |
| *Comparaison* : tuyères immergées | jusqu'à 15° de gîte | Garder la poussée et la direction |
| *Comparaison* : assiette au repos | ≤ 5° | Pas de coque qui pique du nez |
| *Comparaison* : vitesse utile par travers de 10 m/s | ≥ 0,3 m/s (seul critère de vent éliminatoire) | Pouvoir encore progresser |

Dans l'étude de comparaison, un concept doit aussi **se redresser dans chaque cas dégradé éliminatoire**, D1 à
D8, appliqués un par un. D4m et D4mc sont des tests extrêmes, rapportés mais non éliminatoires.

### Hypothèses fixes principales

Ce sont des **hypothèses**, pas des mesures. Source : `coque/params.py`.

| Hypothèse | Valeur | Statut |
|---|---|---|
| Batteries LiFePO4 | 8 kg (~480 Wh avec marge) | Deux batteries de 12 V 20 Ah du commerce pèsent plutôt 2,5 à 3 kg chacune : **à peser** |
| Moteur | T200 : 1 kg (R0) ; deux tuyères de 1 kg chacune (comparaison) | estimé |
| Électronique / divers | 2 kg / 1,5 kg | estimé |
| Structure | Mousse de 45 kg/m³, stratifié de 1 600 kg/m³, coque de 3 mm + 20 mm (≈ 5,7 kg/m²) | estimé |
| Panneaux | 2 kg/m² (souples, câblage compris) | à peser |
| Production | 615 Wh/m²/j, 85 % de couverture | Cohérent avec [S7](../solutions/s7-bilan-energie.md) : 4,0 × 0,22 × 0,70 |
| Rendements | hélice 0,50 ; chaîne électrique 0,85 | à caler |
| Vent apparent pour le fardage | 2 m/s ; Cd de fardage 1,1 | à caler |
| Charge de bord (critères de vent) | 78 Wh/j = 114 − 36 (pas de servo de barre) | dépend de la direction retenue |

Un scénario **« prudent »** (`TESTA_SCENARIO=prudent`) applique toutes les hypothèses défavorables à la fois :

- G 2 cm plus haut ;
- panneaux à 3 kg/m² ;
- crête 20 % plus lourde ;
- Cd de fardage de 1,4.

## 5. Comment le lancer

Les commandes viennent du [README](https://github.com/epi-tortue/Testa/blob/main/README.md). Sous Windows,
remplacez `python3` par `python` et activez l'environnement avec `.venv\Scripts\activate`.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Modèle R0 (ailes inondables)
python3 -m coque.params                 # bornes et défauts des 19 variables
python3 resolve.py --test               # rapport complet de la coque de référence -> outputs/test_*
python3 resolve.py --test --valeurs x.json
python3 resolve.py                      # optimisation CMA-ES multi-départs (reprise automatique)
python3 chercher_coques_redressantes.py --n 256   # balayage Sobol
pytest                                  # tests

# Comparaison de concepts
python3 comparer_concepts.py              # phase 1 : balayage + comparaison
python3 comparer_concepts.py --optimiser  # phase 2 (reprise automatique sur checkpoint)
python3 comparer_concepts.py --sensibilite
python3 docs/generer_figures.py           # régénère figures et tableaux de docs/
python3 maquette.py C1 --valeurs outputs/comparaison_concepts/optim/arrondi_C1.json --nom arrondi
```

Ordres de grandeur, d'après l'étude : la phase 1 prend environ 35 min sur 14 cœurs. Un départ d'optimisation de
6 000 évaluations prend de quelques dizaines de minutes à plus d'une heure.

**Lire un rapport.** Regardez d'abord deux choses :

- le **bilan des marges** : valeur, seuil, marge, « au seuil » ou « VIOLÉE » ;
- le **tableau des variables en butée**.

Une variable en butée est dessinée par la borne, pas par la physique. Dans l'étude, la longueur, le lest et le
bombé finissent presque tous en butée.

## 6. Ses limites

| Limite | Conséquence |
|---|---|
| **Eau plate, quasi statique** | Aucune vague, aucune dynamique : ni inertie, ni amortissement, ni période de roulis. Un vrai chavirage dans une déferlante peut se passer autrement |
| **Pas de vagues dans le vent** | Les critères de vent (gîte, vitesse utile, dérive) sont calculés en eau calme. La « marge vagues » ×1,5 est un coefficient forfaitaire |
| **Hypothèses à caler** | Traînée des appendices (environ un tiers du total), Cd de fardage, ombrage, masses surfaciques, terme de vague, vent apparent. Elles décident du classement C1 / C1-bas |
| **Eau embarquée** | Elle suit la gîte instantanément dans le modèle. Le ballottement n'est pas modélisé |
| **Structure** | Aucun calcul de résistance : ni chocs sur les plateaux, ni flexion. Seule la masse est comptée |
| **Tenue de cap** | La dérive est un ordre de grandeur, la direction différentielle n'est pas simulée |
| **Fouling** | Vu seulement par sa masse (D5, D6), pas par la traînée qu'il ajoute |
| **Marges minces** | L'optimiseur s'arrête au bord des critères. Une erreur de masse de quelques centaines de grammes en hauteur fait perdre un critère (mais pas le redressement) |
| **Pont trapèze non intégré** | Le travail postérieur au commit `5e6757e` peut déplacer G |
| **Aucune validation expérimentale** | La maquette 1:3 est le premier contrôle prévu |

Ce qui est **solide** : la géométrie, les volumes, les centres de carène, les courbes GZ pour une répartition de
masses donnée. C'est de l'hydrostatique, et elle se transpose exactement à l'échelle de la maquette. Ce qui est
**fragile** : tout ce qui dépend de coefficients estimés (traînée, vent, ombrage) et des masses réelles.

→ Pour aller plus loin : [2. Méthode](https://github.com/epi-tortue/Testa/blob/main/docs/02-methode.md) et
[7. Hypothèses et limites](https://github.com/epi-tortue/Testa/blob/main/docs/07-hypotheses-et-limites.md).
Vocabulaire : [Glossaire](glossaire.md).
