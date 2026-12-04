# Epi'Tortue en 10 minutes

*Page d'entrée globale. État au **4 décembre 2026**. Chaque chiffre indique sa source et sa date.*

!!! info "Comment lire cette page"
    - **Calculé** : sorti d'un modèle (Testa, simulation solaire, bilan S7). Un calcul n'est pas une mesure.
    - **Hypothèse** : valeur posée pour avancer (cible d'avant-projet, coefficient « à caler »).
    - **Mesuré** : rien pour l'instant. **Aucune grandeur du projet n'a encore été mesurée.**

    Deux sources principales, qui ne disent plus tout à fait la même chose :

    | Source | Date | Nature |
    |---|---|---|
    | Ce site (dérivé du **plan de projet v1**) | 19 juin 2026, compléments jusqu'au 1/12/2026 | Cibles d'avant-projet, analyse de l'historique |
    | Dépôt [Testa](https://github.com/epi-tortue/Testa), étude « comparaison de concepts » ([docs/](https://github.com/epi-tortue/Testa/blob/main/docs/README.md)) | 3 décembre 2026 | Calculs de stabilité, de traînée et de production |

---

## 1. Le projet

Epi'Tortue veut concevoir, construire et engager un bateau **entièrement autonome, électrique et solaire**. Il
doit traverser l'Atlantique Nord dans le cadre du [Microtransat Challenge](https://www.microtransat.org), en
classe **Non-voile** (motorisée). Route visée : **Ouest→Est**, de Terre-Neuve à l'Irlande, environ 2 700 nm
([Le défi](../resume/defi.md)).

**Pourquoi c'est difficile.** Depuis 2010, il y a eu plus de 30 tentatives et deux arrivées, toutes deux à la voile :

- *SB Met* en 2018 ;
- *C-Star PC13* (Oshen), arrivé le 13 septembre 2026 à l'est de la Barbade.

**Aucun bateau motorisé n'a jamais terminé** ([Le défi](../resume/defi.md)).

!!! warning "C-Star PC13 : résultat à confirmer"
    L'organisateur a annoncé l'arrivée sur le [Google Group Microtransat](https://groups.google.com/g/microtransat/c/ICRowIACYtc)
    en précisant qu'elle restait soumise à la confirmation du jury. Plusieurs articles parlent de victoire
    ([Yacht](https://www.yacht.de/en/yachts/small-cruiser/microtransat-challenge-c-star-pc13-became-the-first-autonomous-robotic-boat-to-cross-the-atlantic/),
    [Maritime Journal](https://www.maritimejournal.com/news/autonomous-vessels-technology/autonomous-sailing-robot-completes-atlantic-crossing-after-127-days/)).
    Au **4/12/2026**, nous n'avons trouvé **aucune confirmation officielle du jury**. À écrire comme « arrivée
    annoncée », pas comme un résultat homologué.

## 2. Les priorités

Elles sont **strictes et non négociables** ([Objectif & priorités](../resume/objectif.md)) :

1. **La fiabilité** : survivre seul 2,5 à 4 mois, sans assistance ([État d'avancement](../resume/avancement.md)).
2. **La sobriété énergétique.**
3. **La vitesse ne compte pas.** Mais une vitesse moyenne trop faible devient un risque de survie : en novembre,
   à 50°N, la production solaire ne couvre plus la charge de bord. Ce résultat est **calculé**, voir
   [S7](../solutions/s7-bilan-energie.md).

Pour la première campagne, il ne s'agit pas de gagner. Le bateau doit avancer **lentement et régulièrement** et
**ne jamais disparaître en silence**. Si la campagne échoue, l'échec doit rester localisable et instructif.

**L'équipe** est forte en logiciel et en robotique, faible en naval et en mécanique. Partenaires visés :

- ENSTA Bretagne (Lab-STICC) ;
- École Navale de Brest ;
- Yves Brière (ISAE-SUPAERO), co-fondateur du défi.

## 3. Les contraintes du règlement

!!! warning "Règlement à revérifier"
    Le règlement est **révisé chaque décembre**. Le dernier texte complet trouvé est celui de **2021**,
    prolongé, en ligne au 1/12/2026 sur [microtransat.org/rules.php](https://www.microtransat.org/rules.php).
    **Aucun règlement 2027 trouvé au 4/12/2026.** Il faut le revérifier avant de figer quoi que ce soit.

| Règle (texte 2021) | Conséquence pour la conception |
|---|---|
| Longueur hors-tout **≤ 2,4 m**, safrans, bout-dehors et antennes compris | Testa vise une LOA de 2,380 m, avec 3 cm réservés aux antennes (calculé) |
| Une position **au moins toutes les 6 h** | Liaison satellite ([S14](../solutions/s14-satellite.md)) et balise indépendante à 3 h ([S18](../solutions/s18-balise.md)) |
| **Disqualification** après 10 jours de silence consécutifs ou 15 jours cumulés | Doubler la liaison, ou au moins son alimentation ([P20](../problematiques/communication.md)) |
| Temps compensé = temps × √L / √2,4, L mesurée hors antennes et équipements de pont | Être court avantage, mais la surface solaire en souffre |
| Approche autonome d'au moins 40 nm avant la ligne de départ | Mise à l'eau au large ([S19](../solutions/s19-route.md)) |
| Vidéo de navigation autonome à l'inscription (un lac suffit, Google Group, juillet 2026) | À prévoir dès le prototype |

La largeur n'est pas limitée par le règlement. Les limites de 0,80 m et 0,90 m sont des **choix de
conception**.

## 4. L'architecture du bateau, sous-système par sous-système

!!! warning "Le site et les calculs ne disent plus la même chose sur la coque"
    **Le site** (navigation, pages S1 et S1b) présente [S1, la coque à ailes inondables](../solutions/s1-coque.md),
    comme solution de coque, et [S1b, la carène tortue à crête](../solutions/s1b-crete.md), comme simple
    *candidate*. Le choix devait se faire sur maquette, au jalon J1b. Caractéristiques de S1 : trous de Ø6 à
    8 mm, plateforme de 0,80 m, environ 1,15 m² de panneaux.

    **L'étude Testa du 3 décembre 2026** conclut l'inverse. À 0,90 m de largeur hors-tout :

    - les concepts à ailes (R0, C3, C4) et le dos de baleine (C2) sont **NO-GO** ;
    - les **4 concepts à crête** sont GO et tiennent tous les cas dégradés éliminatoires (D1 à D8).

    Ce sont des **calculs**, rien n'est encore mesuré. Le choix revient à l'équipe : voir
    [§ 7](#7-decisions-a-prendre-et-mises-a-jour-du-site).

| Sous-système | Ce qui est retenu ou proposé | Statut au 4/12/2026 | Pages |
|---|---|---|---|
| **Coque et redressement** | Monocoque auto-redressante, **sans quille lestée**, lest interne. Mousse et verre-époxy. Pas de coque porteuse imprimée en 3D | Site : S1 retenue, S1b candidate. Testa : **C1 (crête)** par défaut, C1-bas alternative | [S1](../solutions/s1-coque.md), [S1b](../solutions/s1b-crete.md) · [P1-P3](../problematiques/structure.md), [P28](../problematiques/survie.md) |
| **Propulsion** | Site : brushless bas-Kv et couplage magnétique (S2, S3). Nomenclature : **Blue Robotics T200** (moteur noyé, sans joint). Testa : **deux T200 en tuyère** | Ouvert, les trois pages ne disent pas la même chose | [S2](../solutions/s2-couplage.md), [S3](../solutions/s3-moteur.md), [S4](../solutions/s4-helice.md) · [P4-P6](../problematiques/propulsion.md) |
| **Direction** | Option A : barre robuste et doublée. Option B : **deux tuyères, direction différentielle, sans safran** | Site : « à trancher ». Testa suppose B pour tous les concepts | [S5](../solutions/s5-barre.md), [Décisions](../synthese/decisions.md#safran-ou-direction-differentielle) · [P7-P9](../problematiques/direction.md) |
| **Énergie** | Solaire seul (hydrogénération retirée). **≥ 200 Wc, cible 250 Wc**, deux circuits indépendants (panneau, MPPT, LiFePO4), délestage | Hypothèse calculée (S7). Batterie : 480 Wh (S7, Testa) ou 2 × 300 Wh (S6) | [S6](../solutions/s6-energie.md), [S7](../solutions/s7-bilan-energie.md), [S8](../solutions/s8-gestion-energie.md) · [P10-P12](../problematiques/energie.md) |
| **Électronique et CEM** | Pixhawk 6C sous ArduPilot Rover, compas RM3100 déporté, ESP32 pour les communications, watchdogs séparés. Conformal coating, potting, antennes séparées | Nomenclature de juillet 2026, rien d'acheté ni de testé à notre connaissance | [S9](../solutions/s9-etancheite.md), [Composants](../composants.md) · [P13-P15](../problematiques/electronique.md) |
| **Logiciel** | Machine à états avec modes dégradés, superviseur « Director », watchdog matériel. **Failsafe RTL d'ArduPilot désactivé** (erreur de *SB Wave*). Validation SITL, injection de fautes, soak test | À faire (jalon J1) | [S10](../solutions/s10-logiciel.md), [S11](../solutions/s11-watchdog.md), [S12](../solutions/s12-navigation.md), [S13](../solutions/s13-validation.md) · [P16-P19](../problematiques/logiciel.md) |
| **Communications** | Iridium SBD (RockBLOCK), télémétrie de santé. Frontière nette entre données publiques reçues et commandes (division autonome) | Conception | [S14](../solutions/s14-satellite.md) · [P20-P21](../problematiques/communication.md) |
| **Sécurité et visibilité** | Récepteur AIS. Transpondeur classe B en option, à +43 Wh/j. Réflecteur, feu LED, marquage multilingue « ne pas récupérer » | Conception. Transpondeur subordonné au solaire | [S15](../solutions/s15-ais.md), [S16](../solutions/s16-filets.md), [S17](../solutions/s17-fouling.md) · [P22-P26](../problematiques/securite.md) |
| **Survie** | **Balise totalement indépendante** : ESP32-C3, GNSS, RockBLOCK, 2 × Saft LSH20. Une position toutes les 3 h, autonomie calculée d'environ 3,2 ans. Flottabilité positive par la mousse | Conception détaillée sur le papier | [S18](../solutions/s18-balise.md) · [P27-P28](../problematiques/survie.md) |
| **Transverse** | Route d'été Ouest→Est, mise à l'eau au large, démarche par marches successives | Recommandé | [S19](../solutions/s19-route.md), [S20](../solutions/s20-demarche.md) |

### 4.1 Coque et redressement : ce que dit l'étude Testa du 3 décembre

Source : [Testa, docs/README.md](https://github.com/epi-tortue/Testa/blob/main/docs/README.md) et
[06-recommandation.md](https://github.com/epi-tortue/Testa/blob/main/docs/06-recommandation.md). Tout est **calculé**.

**Pourquoi une crête plutôt que des ailes.** Une fois retourné, un bateau se redresse si sa flottaison est
**étroite**. Les ailes de S1 rendent la flottaison étroite en se remplissant d'eau par des trous. Si les trous se
bouchent (anatifes, sargasses, sel), le bateau reste couché presque à l'envers, sans aucun signe avant-coureur
(cas D1). La crête obtient une flottaison étroite **par sa seule forme**, sans aucune ouverture.

**Classement au score pénalisé**, après optimisation (phase 2) :

| Concept | Score pénalisé | Verdict | Départs | Convergence |
|---|---:|---|---:|---|
| **C1**, tortue à crête | **213,7** | GO, tous cas tenus | 10, puis affinage | convergé |
| C1-bas, crête basse et large | 208,5 | GO, tous cas tenus | 8 | convergé |
| C5, crête et quillon porte-batteries | 196,1 | GO, tous cas tenus | 3 | encore en progression |
| C1-court, crête courte | 169,5 | GO, tous cas tenus | 3 | encore en progression |
| R0, ailes inondables (= S1) | −452 | **NO-GO** à 0,90 m | 2 | référence |
| C3, C4 (ailes durcies), C2 (dos de baleine) | – | **NO-GO** dès la phase 1 | – | – |

**C1 est le choix par défaut, C1-bas une alternative de même valeur.** Leur score brut est le même (248 contre
247). L'écart de 2,5 % vient **entièrement du modèle de vent**, qui n'est pas calé.

**Le concept C1**, optimum nominal, cotes arrondies, calculé :

- **Coque** : 2,35 m de longueur de coque, 0,46 m de large au pont, fond en V de 26°, léger tumblehome.
- **Crête** : en mousse, environ **22 × 23 cm** sur 2,20 m, **en 8 tronçons étanches**.
- **Panneaux** : deux plateaux solaires minces de 18 mm, 0,89 m hors-tout, 1,68 m² de panneaux projetés.
- **Appendices** : un aileron de 0,02 m², deux tuyères écartées de 0,30 m, direction différentielle, **sans
  safran**.
- **LOA** : **2,380 m**, tuyères et 3 cm de réserve antennes compris.
- **Masses** : 50,3 kg en tout, dont 9,9 kg de plomb coulé dans le V.
- **Bilan** : production calculée de 735 Wh/j, pour 2,96 Wh/km à 1 m/s.

**Ce qui reste incertain.** C'est la liste de l'étude elle-même :

- le **modèle de vent** (il départage C1 et C1-bas) ;
- la **traînée des appendices** : environ un tiers de la traînée, avec des coefficients estimés ;
- l'**ombrage** de la crête, estimé à 16 % de perte ;
- la **version robuste**, non convergée, qui fait −32 % sous hypothèses nominales ;
- **C5 et C1-court**, qui n'ont eu que 3 départs ;
- l'**intégration du pont trapèze**, travail postérieur au commit `5e6757e` non pris en compte, qui peut déplacer G.

Les marges finales sont minces : l'optimiseur s'arrête au bord de plusieurs critères. Une crête plus lourde, des
panneaux à 3 kg/m², un Cd de fardage de 1,4 ou un G plus haut de 2 cm font perdre un critère, mais **jamais le
redressement**. Il faut **peser une éprouvette** de crête et de panneau avant de construire.

### 4.2 Énergie : où les chiffres se recoupent, et où ils divergent

| Grandeur | Site | Testa | Remarque |
|---|---|---|---|
| Production par m² de panneau | GHI 4,0 kWh/m²/j × η 0,22 × D 0,70 ≈ **616 Wh/m²/j** ([S7](../solutions/s7-bilan-energie.md)) | **615 Wh/m²/j** (`SOLAIRE_WH_M2_JOUR`) | Cohérent |
| Surface de panneaux | ~1,15 m², ~250 Wc (S1, plateforme de 0,80 m) | 1,68 m² projetés (C1, 0,90 m), 85 % couverts | À recaler : ~1,4 m² de cellules |
| Production journée moyenne | 680 Wh (250 Wc, S7) | 735 Wh/j (C1, ombrage déduit) | Même ordre de grandeur |
| Charge de bord | 114 Wh/j (S7) | 78 Wh/j = 114 − 36 Wh/j de servo (pas de safran) | Dépend de la décision safran / différentiel |
| Batterie | 480 Wh (2 × 20 Ah, S7) ; « 2 bancs de ~300 Wh » (S6) | 8 kg (~480 Wh) | S6 et S7 se contredisent ; S7 « fait foi » d'après S6 |

## 5. État d'avancement réel au 4 décembre 2026

**Avant-projet. Le bateau n'existe pas.** Il n'existe aucune coque, aucun banc et aucune mesure. À notre
connaissance, le matériel n'est ni acheté ni testé.

| Existe | N'existe pas encore |
|---|---|
| Ce site : analyse de l'historique, P1-P28, S1-S20, budget, jalons | Coque, maquette mesurée, prototype |
| Bilan énergétique S7 et simulation solaire (`tools/pont_solaire.py`) | Mesures de consommation (prévues à J2) |
| Testa : modèle de coque, comparaison de 8 concepts, cotes de C1 arrondi, STL de la maquette 1:3 (commit `44de3d6`, 3/12/2026) | Validation du modèle par une mesure |
| Contrôle croisé FreeCAD / Ship Workbench de la courbe GZ de C1 (dépôt [free-cad-sim](https://github.com/epi-tortue/free-cad-sim), 4/12/2026), partiel : voir § 6 | Maquette imprimée et essayée : d'abord recalcul Testa de la coque FreeCAD, impression si les calculs concordent (4/12/2026) |
| Conception papier de la balise S18 | Logiciel embarqué, SITL (J1) |

!!! warning "Testa : un code non relu par un humain"
    Le README de Testa le dit lui-même : le code et la documentation ont été écrits presque entièrement par une
    IA, et personne dans l'équipe n'a encore pu vérifier les calculs. Il y a des garde-fous :

    - des tests automatiques, dont un test de non-régression ;
    - un [journal](https://github.com/epi-tortue/Testa/blob/main/docs/JOURNAL_DE_NUIT.md) des choix faits sans
      validation ;
    - des hypothèses regroupées et commentées dans `coque/params.py`.

    La maquette 1:3 est précisément le premier contrôle du modèle par la réalité.

## 6. Jalons et prochaine étape

| Jalon | Contenu | Statut |
|---|---|---|
| J0 | Avant-projet figé : taille, division, route, saison | **Non atteint** (taille, division, coque, direction encore ouvertes) |
| J1 | Prototype logiciel validé en SITL et en bassin ou lac | Non commencé |
| **J1b** | **Auto-redressement**, no-go absolu : calcul, maquette 1:3 (similitude de Froude, λ = 3) qui doit se redresser depuis 180° en moins de 60 s, puis essai en grandeur réelle | **Calcul fait (Testa), contrôle FreeCAD partiel. Prochaine étape (4/12/2026) : recalcul Testa de la coque FreeCAD, puis impression si les calculs concordent** |
| J2 | Bancs d'endurance (moteur, barre), consommation mesurée | – |
| J3 | Étanchéité, test de secouage, balise | – |
| J4 | Soak test de plusieurs semaines | – |
| J5 | Engagement Microtransat | – |
| Jc | SailBot / WRSC (optionnel), entre J1 et J4 | – |

Source : [Jalons go/no-go](../synthese/jalons.md).

### La prochaine étape concrète : la maquette 1:3 (J1b)

Proposition de l'étude Testa ([06-recommandation](https://github.com/epi-tortue/Testa/blob/main/docs/06-recommandation.md)) :

- **Coque** : C1, cotes arrondies (209,9 points, tous les critères et tous les cas dégradés revalidés). À
  l'échelle 1:3 : 0,783 m de coque, 0,297 m de large.
- **Crêtes interchangeables**, chacune en 8 tronçons :

    | Crête (grandeur réelle) | À l'échelle 1:3 | Prédiction |
    |---|---|---|
    | 16 cm | 5,3 cm | **ne doit pas** se redresser |
    | 22 cm | 7,3 cm | doit se redresser |
    | 28 cm | 9,3 cm | doit se redresser |
    | 17,5 cm (en option) | 5,8 cm | résultat dépendant surtout de l'erreur sur G |

- **Limite de redressement prédite : 18,4 cm** de crête, soit 6,1 cm sur la maquette. Elle va de 17,7 à 19,2 cm
  pour une erreur de KG de −2 à +2 cm.
- **Masse prédite de la maquette** : environ **1,86 kg** en eau de mer, soit 1,88 kg avec la crête de 22 cm. En
  piscine d'eau douce, toutes les masses sont à multiplier par 0,976.
- **Ordre des essais** :
    1. peser et mesurer KG (essai d'inclinaison) ;
    2. tester le redressement depuis 180° avec chaque crête ;
    3. tester les cas D4mc, D5, D7 et D8 ;
    4. si possible, relever la courbe GZ à gîte imposée ;
    5. puis passer aux vagues.

!!! warning "Contrôle FreeCAD du 4/12/2026 : partiel"
    La courbe GZ de C1 a été recalculée dans FreeCAD avec Ship Workbench (dépôt
    [free-cad-sim](https://github.com/epi-tortue/free-cad-sim), fichier `GZ_crete1.FCStd`). Les données de masse
    sont les mêmes que dans Testa : 50,28 kg, KG = 159,5 mm.

    - **Ce qui concorde.** GZ est positif de 0 à 180° dans les deux outils. Jusqu'à 15° de gîte, les deux
      courbes coïncident à 1 mm près : 1,5 / 2,8 / 3,9 cm contre 1,5 / 2,7 / 3,8 cm à 5, 10 et 15°.
    - **Ce qui diffère.** Au-delà de 15°, les courbes s'écartent : à 40°, environ 5,8 cm contre 9,9 cm ; à 140°,
      environ 11,9 cm contre 5,5 cm. Deux causes probables :
        - le solide FreeCAD ne contient que la coque et la crête, **sans les plateaux** (508 mm de large au lieu
          de 890 mm) ;
        - l'assiette y est **bloquée** (`GZVariableTrim = false`), alors que Testa la calcule libre.

    Ce n'est donc pas encore une confirmation indépendante de la courbe complète. Pour compléter ce contrôle, il faut relancer le calcul avec les plateaux et l'assiette libre.

!!! warning "STL imprimés différents de l'export Testa"
    Les STL de [free-cad-sim](https://github.com/epi-tortue/free-cad-sim) ont été retouchés pour l'impression
    (choix volontaire, supports ajoutés le 4/12/2026). **Décision du 4/12/2026 : recalculer cette géométrie
    dans Testa avant d'imprimer, et n'imprimer que si les calculs concordent.** Coque et plateaux restent à quelques millimètres des cotes
    de Testa. La **crête** diffère nettement, à l'échelle 1:3 :

    - **longueur** : 641 mm contre 733 mm, soit environ 13 % plus courte ;
    - **hauteur** : elle ne correspond à aucune des hauteurs prévues (16, 17,5, 22 ou 28 cm) ;
    - **nombre** : une seule crête est fournie.

    Les prédictions de cette page, en particulier la limite de 18,4 cm, **ne s'appliquent donc pas telles
    quelles** tant que ce recalcul n'est pas fait. Après l'impression, il faudra encore peser la maquette et mesurer son KG. Il faudra aussi la crête de 16 cm, celle qui ne doit pas se redresser,
    pour valider le modèle des deux côtés de la limite.

!!! warning "Ce que la maquette ne fera pas"
    La maquette **valide le redressement prédit**, c'est-à-dire l'hydrostatique, qui se transpose exactement à
    l'échelle. **Elle ne départage pas C1 et C1-bas** : leur écart vient de la traînée et du vent, qui ne se
    transposent pas à l'échelle sans correction.

!!! warning "Deux protocoles J1b à concilier"
    La page [Jalons](../synthese/jalons.md) prévoit **une coque unique et quatre dessus interchangeables** :

    - A : ailes percées ;
    - B : ailes asymétriques ;
    - C : crête ;
    - C' : crête et quillon.

    Elle prévoit aussi une matrice de défaillances qui inclut les trous scotchés. La maquette proposée par Testa
    n'a **que des crêtes**. Tester aussi les ailes (A, B) reste un choix de l'équipe.

!!! warning "Masse de référence : trois valeurs incompatibles"
    | Source | Date | Masse du bateau | Masse maquette (÷ 27) |
    |---|---|---:|---:|
    | Protocole de la page [Jalons](../synthese/jalons.md) | plan v1 | 70 kg (hypothèse) | ~2,6 kg (cible ~2,5 kg) |
    | Calcul 2D de S1b et Testa R0 ([S1b](../solutions/s1b-crete.md), `params.py`) | avant le 1/12/2026 | 35-43 kg (~36 kg pour R0) | ~1,3-1,6 kg |
    | **Testa, C1 optimisé** | **3/12/2026** | **50,3 kg** (C1-bas 50,0 ; C5 47,0 ; C1-court 44,1) | **1,86 kg** |

    C'est la valeur de Testa qui correspond à la maquette proposée. Mais elle repose sur des masses
    **supposées** : batteries 8 kg, électronique 2 kg, divers 1,5 kg, panneaux 2 kg/m². Seule la pesée réelle
    tranchera.

## 7. Décisions à prendre et mises à jour du site

Ces points ne sont **pas tranchés** par cette page. C'est à l'équipe de les valider.

**Décisions de l'équipe**

1. **Solution de coque.** Si l'équipe valide l'étude Testa, **S1b (C1) devient la solution de coque** et S1
   passe en alternative ou en historique. Sinon, il faut dire pourquoi les résultats du 3/12 sont écartés.
2. **C1 ou C1-bas.** C1 par défaut. Pour départager, il faut caler le modèle de vent et la traînée des
   appendices.
3. **Direction : safran ou deux tuyères en différentiel.** Testa suppose les tuyères pour tous les concepts.
   Le site recommande d'abord un essai en bassin, avec un propulseur coupé.
4. **Propulsion** : couplage magnétique DIY (S2, S3) ou T200 (Composants, Testa).
5. **Largeur hors-tout : 0,80 m (S1) ou 0,90 m (étude).** Option secondaire de plateaux à 1,1 m, structure
   non modélisée.
6. **Masse de référence des jalons** : à corriger (voir le tableau ci-dessus).
7. **Contenu de la maquette J1b** : crêtes seules ou aussi les dessus A et B. Quelles hauteurs de crête
   imprimer ? Repasser dans Testa la crête retouchée pour l'impression avant les essais.
8. **Intégrer le pont trapèze** dans le modèle avant de construire, puis repasser C1 dans le modèle à jour.
9. Décisions déjà ouvertes sur le site : taille, division (autonome ou non-habitée), route et saison. Voir
   [Décisions à trancher](../synthese/decisions.md).

**Mises à jour recommandées sur le site** (aucune n'est faite ici)

| Page | Mise à jour |
|---|---|
| [Accueil](../index.md), [Vue d'ensemble](../resume/index.md), [Architecture](../resume/architecture.md), [Avancement](../resume/avancement.md) | Mentionner l'étude Testa du 3/12/2026 et son verdict (crêtes GO, ailes NO-GO à 0,90 m) |
| [S1](../solutions/s1-coque.md) | Ajouter le verdict R0 NO-GO à 0,90 m. Corriger la phrase sur Testa (qui ne modélise plus seulement les ailes). Préciser la masse de lest (9,9 kg calculés contre 5-10 kg) |
| [S1b](../solutions/s1b-crete.md) | Remplacer le « calcul 2D seulement » par les résultats 3D de Testa. Crête optimale ~22 × 23 cm contre 30 × 20 cm de départ. Ajouter les 8 tronçons et l'ombrage de 16 %. Lever l'avertissement « relever la limite à 0,90 m », c'est fait |
| [Jalons](../synthese/jalons.md) | Corriger la masse de la maquette (70 kg → ~50 kg réel, ~1,86 kg maquette). Ajouter les prédictions chiffrées (crête limite 18,4 cm) |
| [Décisions](../synthese/decisions.md) | Mettre à jour le tableau carène. Corriger la ligne S1b « estimation 2D » |
| [Matrice](../synthese/matrice.md), [P2](../problematiques/structure.md), [P24](../problematiques/menaces.md), [S16](../solutions/s16-filets.md), [S17](../solutions/s17-fouling.md) | Aligner sur la décision de coque |
| [S6](../solutions/s6-energie.md) | « 2 bancs de ~300 Wh » contre 480 Wh dans S7 : aligner |
| [Architecture](../resume/architecture.md), [S2](../solutions/s2-couplage.md), [Composants](../composants.md) | Couplage magnétique contre T200 : dire lequel est retenu |
| [Sources](../synthese/sources.md) | Remplacer « Testa : README, modèle de masses » par l'étude du 3/12. Marquer le rapport 2D comme dépassé |
| [Annexe solaire](../synthese/simulation-solaire.md) | Le lien « J-solaire » pointe vers un jalon qui n'existe pas |
| [Le défi](../resume/defi.md) | Revérifier en décembre 2026 le règlement et la confirmation du jury pour C-Star PC13 |

## 8. Où se trouve chaque chose

| Quoi | Où | Remarque |
|---|---|---|
| Ce site (sources Markdown) | [github.com/epi-tortue/docs](https://github.com/epi-tortue/docs), branche `main`, dossier `docs/` | MkDocs Material. Lancer `mkdocs serve` avant toute PR |
| Simulation solaire | `tools/pont_solaire.py` de ce dépôt ; copie dans Testa : `plt/pont/pont_solaire.py` | [Annexe](../synthese/simulation-solaire.md) |
| Plan de projet v1 (19 juin 2026) | `Microtransat (3).md`, à la racine de ce dépôt | Source du site |
| Outil de calcul de coque | [github.com/epi-tortue/Testa](https://github.com/epi-tortue/Testa) | [Outils de calcul](outils-calcul.md) |
| Étude de comparaison des concepts (3/12/2026) | [Testa/docs/](https://github.com/epi-tortue/Testa/blob/main/docs/README.md), pages 01 à 07, journal, `donnees/` | |
| Hypothèses et critères de Testa | [`coque/params.py`](https://github.com/epi-tortue/Testa/blob/main/coque/params.py) | |
| Cotes et prédictions de la maquette 1:3 | [06-recommandation](https://github.com/epi-tortue/Testa/blob/main/docs/06-recommandation.md), `docs/donnees/optim/maquette_C1_arrondi/` | STL exportés au commit `44de3d6` |
| Modèles FreeCAD (contrôle Ship Workbench, maquette retouchée pour l'impression, STL imprimés) | [github.com/epi-tortue/free-cad-sim](https://github.com/epi-tortue/free-cad-sim) | `GZ_crete1.FCStd`, `Maquette.FCStd`, `Maquette-*.stl` |
| Travail sur le pont trapèze non intégré | Branche locale `pont-trapeze` et sorties `outputs/trapeze*` non commitées | Seulement sur la machine de travail |

→ Vocabulaire : [Glossaire](glossaire.md).
