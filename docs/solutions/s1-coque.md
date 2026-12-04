# S1 - Carène auto-redressante à ailes inondables, sans quille lestée

**Répond à :** [P1](../problematiques/structure.md) (survie coque), [P2](../problematiques/structure.md) (auto-redressement), [P3](../problematiques/structure.md) (ouvertures), [P24](../problematiques/menaces.md) (enchevêtrement), [P28](../problematiques/survie.md) (flottabilité)

!!! warning "Carène en cours de choix : une défaillance silencieuse identifiée"
    Le redressement de S1 dépend de trous **mouillés en permanence**. S'ils se bouchent (anatifes, sargasses, sel, évent d'air obstrué), le bateau retourné flotte sur environ 0,80 m de large et **reste à l'envers**, sans aucun symptôme préalable.

    Deux réponses sont à l'étude : la [carène tortue à crête (S1b)](s1b-crete.md), et les [variantes durcies C3 et C4](#variantes-durcies-c3-c4) ci-dessous. **Le choix se fera à la maquette** ([J1b](../synthese/jalons.md)) : rien n'est figé avant.

!!! warning "Étude Testa du 3/12/2026 : S1 NO-GO en calcul, décision de l'équipe en attente"
    L'[étude de comparaison des concepts](https://github.com/epi-tortue/Testa/blob/main/docs/README.md) de Testa (3 décembre 2026) a comparé 8 concepts de coque, tous à 0,90 m de largeur hors-tout et avec la même propulsion (deux tuyères). Ce sont des **calculs**, rien n'est encore mesuré.

    - **R0, le modèle de S1, est NO-GO.**
        - Phase 1 : son meilleur candidat échoue six cas dégradés, dont trous bouchés (D1 et D2).
        - Phase 2 : l'optimiseur n'a trouvé qu'une coque de 1,08 m qui n'avance plus par travers de 10 m/s (vitesse utile 0 m/s pour 0,3 m/s exigés).
    - **Les variantes durcies C3 et C4 sont NO-GO** dès la phase 1 : aucun candidat GO sur 8 192 tirages.
    - **Les quatre concepts à crête (famille S1b) sont GO** et tiennent tous les cas dégradés éliminatoires. C1 est en tête.

    Si l'équipe valide ces résultats, **S1b (C1) devient la solution de coque, et S1 passe en alternative.** Tant qu'elle ne l'a pas fait, cette page reste en l'état. Voir la [vue globale](../global/index.md#7-decisions-a-prendre-et-mises-a-jour-du-site).

!!! success "Une seule décision de conception qui résout trois problèmes"
    Supprimer la quille lestée supprime **l'appendice qui accroche les filets** (P24), libère un **pont solaire large et plat** (P10) et n'oblige plus à emporter 15 kg de plomb. L'auto-redressement est obtenu autrement : par des **ailes qui s'inondent** au chavirage.

## Pourquoi on abandonne la quille lestée

La v1 du plan reposait sur un bulbe lesté bas (approche Peruagus, ~16 kg de plomb sur 2,2 m). C'est la méthode classique, éprouvée - et c'est aussi **le meilleur crochet à filets qu'on puisse dessiner**.

| | Quille lestée | Ailes inondables |
|---|---|---|
| Auto-redressement | Éprouvé, simple à calculer | Éprouvé en bassin, **jamais validé en traversée** |
| Accroche filets/cordages/algues | **Élevée** - appendice profond, arête vive | Quasi nulle - carène lisse |
| Masse | +12 à 18 kg de plomb | 0 |
| Surface solaire | Limitée à la largeur de coque | **Pont élargi par les ailes** |
| Traînée | Faible (profil NACA) | Plus élevée (largeur, surface mouillée) |
| Fardage | Faible | Faible si profil bas |
| Fabrication | Simple | Moules plus complexes |

La devise du projet - *« rien ne sert de courir, on finit toujours dans les filets »* - décrit précisément le mode d'échec dominant du Microtransat. Emporter un appendice profond en sachant cela est une contradiction. On l'enlève.

## Principe : la carène aXatlantic

Concept repris du projet allemand [aXatlantic](https://axatlantic.de) (Johannes & Heinrich, TU Berlin / Bauhaus Weimar), qui l'a optimisé sous CAESES avec le groupe *Dynamics of Maritime Systems* de la TU Berlin.

### Géométrie

```
     ┌──────── pont solaire (panneaux) ────────┐
 ╔═══╡  aile bâbord  │  ....  │  aile tribord  ╞═══╗   ← trous Ø6-8 mm en haut des ailes
 ║       (creuse)    │ PONT   │   (creuse)     ║        et juste au-dessus de la flottaison
 ║                   │ INTERNE│                ║
 ╚═══════════╗  coque en U profond   ╔═════════╝   ← masses lourdes au fond (batteries, moteur)
             ╚═══════════════════════╝
```

Trois éléments, et c'est tout :

1. **Une coque à section arrondie profonde**, sans appendice lesté, avec **toutes les masses lourdes plaquées au fond** (bancs LiFePO4, moteur, lest interne éventuel en plomb coulé dans le fond de coque). Le centre de gravité descend sans que rien ne dépasse.

2. **Un « pont interne »** - un volume de flottabilité étanche situé **juste sous les panneaux solaires**. C'est lui qui rend la position retournée instable.

3. **Deux « ailes » creuses** de part et d'autre, qui portent les panneaux et sont **percées de trous** au bord supérieur, juste au-dessus de la flottaison.

### Cycle de redressement

=== "1 - Position normale"
    Les ailes sont **hors de l'eau et sèches** : leur air est de la flottabilité de réserve. Elles jouent le rôle de balanciers et raidissent le pont solaire. Le profil reste **bas** : peu de fardage, pas d'effet de voile.

=== "2 - Knockdown"
    Le bateau est couché par une déferlante. Les ailes passent sous l'eau, les trous se retrouvent immergés : **elles s'inondent en quelques secondes**.

=== "3 - Position retournée"
    Les ailes pleines d'eau n'apportent plus aucune poussée. Il ne reste que le **pont interne** pour flotter, avec un CG bas et une carène ronde au-dessus : **la position retournée est instable**, le bateau ne peut pas s'y stabiliser. Il repart en rotation.

=== "4 - Retour"
    Dès qu'une aile émerge, elle **se vide par les mêmes trous** et récupère sa poussée : le moment redresseur augmente, le mouvement s'achève tout seul jusqu'à la position droite.

!!! info "Précédents du principe"
    Ce n'est pas une invention *ex nihilo* : certaines vedettes de sauvetage inondent volontairement des volumes pour abaisser leur franc-bord, et des offshores RC utilisent des chambres inondables pour se remettre à l'endroit. aXatlantic l'a transposé à un drone océanique en gardant un pont solaire plein format.

## Le point critique : les trous

C'est la pièce maîtresse du système, et c'est un **trou dans le bateau**. À traiter comme tel.

!!! danger "Deux trous minimum par caisson, à des extrémités opposées"
    Un caisson percé d'un seul trou **ne s'inonde pas** : la poche d'air ne peut pas s'échapper. Il faut au minimum une entrée d'eau et une sortie d'air éloignées l'une de l'autre, et de préférence une répartition sur toute la longueur de l'aile pour que le remplissage soit rapide quel que soit l'angle de chavirage.

**Dimensionnement du vidage.** Le temps de vidange conditionne la fin du redressement. Débit par gravité :

$$ Q = C_d \cdot A \cdot \sqrt{2 g h} \qquad t \approx \frac{V_{\text{aile}}}{Q} $$

avec \(C_d \approx 0{,}6\), \(A\) la section totale des trous, \(h\) la hauteur d'eau résiduelle.

| Configuration (aile de 8 L) | Section totale | Temps de vidange |
|---|---:|---:|
| 10 × Ø4 mm | 1,3 cm² | ~110 s |
| 10 × Ø8 mm | 5,0 cm² | ~27 s |
| 16 × Ø8 mm | 8,0 cm² | ~17 s |

!!! warning "Ces trous vont se boucher"
    Anatifes, sargasses, sel cristallisé : **c'est la défaillance silencieuse** du concept. On perd l'auto-redressement sans aucun symptôme visible en télémétrie, et on ne s'en aperçoit qu'au premier knockdown.

    **Mitigations :** surdimensionner (Ø8 mm minimum, jamais Ø4), multiplier le nombre de trous (redondance), chanfreiner les bords, appliquer un revêtement *foul-release* siliconé sur tout le pourtour des trous ([S17](s17-fouling.md)), et **placer un capteur de niveau dans chaque aile** pour détecter en télémétrie une aile qui reste pleine.

## Variantes durcies (C3, C4)

Deux façons de garder le principe de l'inondation en réduisant le risque d'obstruction. Elles sont à comparer à [S1b](s1b-crete.md) sur la même maquette.

| Variante | Principe | Limite |
|---|---|---|
| **C3 - ailes durcies** | Ouvertures sur les faces **côté pont**, fentes larges (≥ 15-25 mm), évents dédiés, drains en bec de canard, cuivre autour des ouvertures | Le redressement dépend toujours d'ouvertures |
| **C4 - ailes asymétriques** | Une aile inondable, une aile **scellée en mousse** : la dissymétrie amorce la rotation (inspiré du [brevet PowerVision US 11 273 889](https://patents.google.com/patent/US11273889)) | Le brevet associe une cavité inondable à une cavité **étanche** (air ou composants) et s'appuie **aussi sur une hélice** inversée. La mousse y est un complément optionnel |

Les dimensions de C3 viennent du rapport d'étude et n'ont pas été essayées. Attention à la compatibilité entre le cuivre et le *foul-release* préconisé plus haut.

Le modèle [Testa](https://github.com/epi-tortue/Testa) signale un piège voisin, **trous ouverts** : tant que les ailes ne sont pas remplies, le bateau a en général un équilibre stable vers 150-160°, et le remplissage prend de l'ordre de la minute. Des évents sont nécessaires pour laisser sortir l'air.

Depuis décembre 2026, Testa ne modélise plus seulement les ailes inondables. Il compare 8 concepts, dont C3 et C4. Dans le cas modélisé (8 fentes de 20 × 100 mm et 4 évents de 20 mm par aile), les deux variantes sont **NO-GO** à 0,90 m de largeur hors-tout. C3 échoue six cas dégradés, C4 deux (eau dans un volume scellé, D3 et D4). Les dimensions des fentes et des évents sont « à caler » dans le modèle. Voir les [résultats de la phase 1](https://github.com/epi-tortue/Testa/blob/main/docs/04-resultats-phase1.md) (calcul du 2/12/2026).

## Méthode de conception

L'auto-redressement ne se constate pas, il **se calcule** avant de stratifier.

### Critère

Tracer la **courbe de bras de levier de redressement** GZ(φ) de 0° à 180° :

- **Critère éliminatoire :** GZ(φ) > 0 pour **tout** φ ∈ [0°, 180°]. Une seule valeur négative = le bateau a une position d'équilibre retournée = perte définitive.
- **Objectif 1 :** maximiser GZ_max (énergie de redressement).
- **Objectif 2 :** minimiser le **centre d'aire de la courbe GZ** - le pousser vers les petits angles améliore la stabilité initiale (moins de roulis, meilleur rendement des panneaux, moins de travail pour la barre).

Ces deux objectifs sont **antagonistes** : aXatlantic a explicitement choisi de privilégier un GZ_max élevé au détriment du centre d'aire.

### Deux jeux de calculs, pas un

La spécificité du concept : il faut calculer la stabilité dans **deux états de flottabilité**.

| État | Ailes | Utilisé pour |
|---|---|---|
| **A - intact** | sèches, étanches | stabilité initiale, tenue à la mer, roulis |
| **B - inondé** | pleines d'eau | vérification de l'auto-redressement à grand angle |

C'est le passage de A à B pendant le chavirage qui fait tout le travail. Un calcul mené uniquement en état A est **trompeur** et conclura à tort à une position retournée stable.

### Outils accessibles à une petite équipe

aXatlantic a utilisé CAESES (licence sponsorisée) avec un modèle paramétrique à 5 variables : épaisseur des ailes, deux poids de la NURBS de section, poids du point central du pont interne, épaississement du bord extérieur des ailes. Exploration par algorithme de **Sobol** (100 designs) puis optimisation multi-objectif par **recuit simulé (MOSA)** sur 2 000 designs supplémentaires.

Sans CAESES, la chaîne réaliste :

| Besoin | Outil | Coût |
|---|---|---|
| Coque paramétrique | FreeCAD + Python, ou Rhino/Grasshopper (licence académique) | 0 € |
| Hydrostatique + courbe GZ | **Delftship Free**, ou script Python (intégration des sections immergées) | 0 € |
| Balayage de l'espace de conception | `scipy.optimize` / `pymoo` (NSGA-II) sur le script hydrostatique | 0 € |
| Vérification | **Essai de chavirage sur maquette** échelle 1:3 en piscine | ~100 € |

!!! tip "Le vrai livrable de S1"
    Un **script de stabilité versionné dans ce dépôt** qui, pour une géométrie et une répartition de masses données, sort GZ(φ) en états A et B. Tout le reste (moules, stratification) découle. C'est un livrable d'informaticiens, pas d'architectes navals - c'est votre terrain.

## Construction

Structure conservée de la v1, elle est bonne :

- **Âme en mousse rigide** (PIR/Celotex ou PU haute densité) **stratifiée verre/époxy** : durable, réparable, **flottabilité positive intrinsèque** même coque percée (P28)
- Moules (plugs) découpés au **fil chaud / CNC du fab-lab**
- **Une seule trappe scellée** (double joint torique) + passages de câbles au mastic polyuréthane, pas de connecteurs traversants (P3)

!!! danger "Le fab-lab ne fait pas la coque porteuse"
    L'impression 3D sert aux plugs, fittings et pod. **Jamais à la coque porteuse imprimée pleine** - faiblesse inter-couches et dégradation UV/sel sur plusieurs mois.

**Spécifique aux ailes :** ce sont des caissons structurels qui portent les panneaux et encaissent les chocs de mer. Prévoir des **cloisons transversales** tous les 30-40 cm (raidissement + limitation des carènes liquides quand une aile est partiellement pleine) et un congé généreux à la jonction aile/coque.

## Gain énergétique (l'effet de bord qui compte)

Les ailes existent pour le redressement, mais elles élargissent le pont - donc la surface de panneaux, qui est le **facteur limitant n°1** du projet (voir [S7 - Bilan énergétique](s7-bilan-energie.md)).

| Configuration | Largeur pont | Surface exploitable | Puissance crête (cellules 22 %) |
|---|---:|---:|---:|
| Coque nue 2,0 m × 0,45 m | 0,45 m | ~0,55 m² | ~120 Wc |
| **Avec ailes, 2,0 m × 0,80 m** | 0,80 m | **~1,15 m²** | **~250 Wc** |

C'est un facteur 2 sur la production, c'est-à-dire la différence entre un bateau qui dérive la moitié du temps et un bateau qui avance.

!!! warning "Vérifier le règlement de l'année"
    Le Microtransat limite la **longueur** à 2,4 m. La largeur n'est pas contrainte à ce jour, mais **le règlement est révisé chaque décembre** - à confirmer avant de figer les moules.

## Faisabilité

**Moyenne-basse.** C'est la brique la plus exigeante du projet, et elle a monté d'un cran par rapport à la version quille.

| Sous-tâche | Difficulté | Qui |
|---|---|---|
| Script de stabilité GZ (états A/B) | Moyenne | **Équipe logicielle** - faisable en interne |
| Modèle paramétrique + optimisation | Moyenne | Équipe logicielle (pymoo) |
| Plugs mousse + moules | Élevée | Fab-lab + formation |
| Stratification des ailes creuses | **Élevée** | **Partenaire fortement recommandé** |
| Essai de chavirage maquette | Faible | Piscine + GoPro |

Partenaires à démarcher : **ENSTA Bretagne** (Lab-STICC, Breizh Spirit), **École Navale (Brest)**, club nautique ou artisan composite local. Un stratifieur professionnel une journée sur les ailes vaut mieux que trois mois d'apprentissage.

## Matériel / composants

- Mousse rigide (panneaux PIR ou blocs PU haute densité)
- Tissu de verre E-glass (200-300 g/m²) + roving pour les ailes
- Résine époxy + durcisseur, microballons pour les congés
- Gelcoat ou peinture polyuréthane UV haute visibilité ([S15](s15-ais.md))
- **Lest interne** : plomb coulé ou plaques inox boulonnées au fond de coque (~5-10 kg selon calcul GZ) - **à l'intérieur**, rien ne dépasse. Pour comparaison, les optimums de Testa (3/12/2026) finissent tous près de la borne de 10 kg : 9,9 kg de plomb **coulé** dans le V pour C1. Avec des lingots du commerce, G monte de 0,5 à 0,9 cm (calculé)
- 2 × capteur de niveau d'eau dans les ailes (2 électrodes inox + GPIO, ~2 €)
- Consommables, outillage fil chaud/CNC du fab-lab

## Coût estimatif

| Poste | Bas | Haut |
|---|---:|---:|
| Matériaux coque + ailes | 180 € | 450 € |
| Lest interne | 20 € | 60 € |
| Maquette d'essai 1:3 | 60 € | 150 € |
| Capteurs de niveau ailes | 5 € | 15 € |
| **Total** | **~265 €** | **~675 €** |

*Hors main-d'œuvre et hors prestation composite éventuelle (compter 300-800 € si les ailes sont sous-traitées).*

## Avantages / Inconvénients / Risques

**Avantages**

- **Rien ne dépasse sous la coque** : le mode d'échec n°1 du Microtransat est attaqué à la racine ([P24](../problematiques/menaces.md))
- **Pont solaire doublé** - desserre la contrainte énergétique qui plafonne tout le projet
- Pas de plomb à emporter : ~15 kg gagnés
- Profil bas : peu de fardage, pas de dérive incontrôlée sous le vent
- Flottabilité positive intrinsèque conservée (mousse)

**Inconvénients**

- Largeur et surface mouillée plus grandes → **traînée supérieure** à une coque étroite à quille (à quantifier au bassin ou en CFD)
- Moules plus complexes, stratification de caissons creux
- Deux jeux de calculs de stabilité au lieu d'un

**Risques**

| Risque | Gravité | Mitigation |
|---|---|---|
| **Trous obstrués par le fouling** → auto-redressement perdu silencieusement | Critique | Ø8 mm mini, redondance, foul-release, **capteur de niveau par aile en télémétrie** |
| Concept jamais validé en traversée réelle | Élevée | Essai de chavirage maquette **puis grandeur nature en mer** avant J0 |
| Aile qui reste partiellement pleine → carène liquide, gîte permanente | Moyenne | Cloisons transversales, trous de vidange en point bas |
| Traînée supplémentaire non compensée par le gain solaire | Moyenne | Arbitrer sur le [bilan énergétique](s7-bilan-energie.md), pas à l'intuition |
| Erreur de calcul GZ → position retournée stable | Critique | Double calcul états A/B + essai maquette **obligatoire au jalon J1** |

!!! danger "Statut réel du concept de référence"
    aXatlantic **n'a pas encore traversé** : leur tracker affiche toujours *« still in dry dock »*, et leur coque fait 2,8 m - **hors gabarit Microtransat**. On reprend un principe validé en bassin et sur maquette, pas une traversée réussie. L'essai de chavirage grandeur nature n'est donc **pas optionnel** : c'est un jalon go/no-go.

!!! info "Vérification de la source au 1/12/2026"
    Le rapport d'étude n'a trouvé **aucune source externe** sur aXatlantic. Le site [axatlantic.de](https://axatlantic.de) **répond** et décrit bien les ailes percées, le pont interne et l'optimisation CAESES. Son suivi affiche toujours *« Still in dry dock »*. Deux nuances : le seul essai physique qu'il décrit est un premier prototype dans un **évier de cuisine** (la mention « validé en bassin » n'y est pas étayée), et c'est le **projet de deux étudiants** de ces universités, sponsorisé par Friendship Systems et le groupe DMS.

## Exemples & sources

- **aXatlantic** (TU Berlin / Bauhaus Weimar) - concept ailes inondables + pont interne, optimisation CAESES (Sobol puis MOSA sur 2 000 designs), vidéos de redressement en maquette - *axatlantic.de*
- **Friendship Systems / CAESES** et le groupe **DMS de la TU Berlin** - partenaires de l'optimisation de carène
- **SeaCharger** (2,3 m, ~23 kg, mousse/fibre) et le bateau solaire 2025 de McMillan (2,6 m, 28 kg) - construction mousse+stratifié de référence
- **Peruagus** (Southampton) - approche quille NACA lestée, désormais **écartée** ici : *ceur-ws.org/Vol-2331/paper2.pdf*
- **AutoNaut** - auto-redressement démontré en conditions opérationnelles réelles
- **ENSTA Bretagne** *Breizh Spirit* - partenaire potentiel : *ensta-bretagne.fr*
