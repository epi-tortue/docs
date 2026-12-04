# Glossaire

Les termes d'architecture navale et de projet utilisés sur ce site et dans [Testa](outils-calcul.md). Les seuils
cités viennent de `coque/params.py` de Testa (commit `44de3d6`, 3/12/2026).

## Stabilité

### Carène

La partie immergée de la coque. Par extension, la forme de la coque elle-même (« carène tortue à crête »).
Le **centre de carène B** est le centre du volume d'eau déplacé : c'est là que s'applique la poussée
d'Archimède.

### Carènes inclinées (méthode des)

Méthode de calcul de la courbe GZ. Pour chaque angle de gîte, on cherche le plan d'eau qui porte exactement
le poids du bateau, puis on mesure l'écart horizontal entre G et B.

### G, KG

G est le centre de gravité. KG est sa hauteur au-dessus de la quille (K). Plus KG est bas, plus le bateau est
raide à l'endroit, et plus il est instable à l'envers. Testa relève KG de 1 cm pour tous ses critères
(marge de devis de masse).

### GZ

Le bras de levier de redressement : l'écart horizontal entre la verticale de G et celle de B. Le couple vaut
`masse × g × GZ`. GZ > 0 ramène le bateau vers la position droite. GZ < 0 l'en éloigne. La **courbe GZ**
donne GZ de 0° (droit) à 180° (retourné).

### GM0

La pente de la courbe GZ à l'origine, c'est-à-dire la raideur pour les petites gîtes (hauteur métacentrique
initiale). Critère Testa : ≥ 3 cm.

### AVS (*angle of vanishing stability*)

L'angle où GZ repasse à zéro. Au-delà, le bateau part vers l'envers. Un bateau auto-redressant a un AVS de
180°.

### Franc-bord

La hauteur entre la flottaison et le bord du pont (au maître-bau, dans Testa). C'est la réserve avant que
l'eau n'embarque. Critère Testa : ≥ 8 cm au repos.

### Flottaison retournée

La largeur de la surface sur laquelle flotte le bateau à l'envers. Étroite, il bascule et se redresse ;
large, il reste à l'envers.

### Fardage

La surface et la traînée des parties hors de l'eau exposées au vent.

## Forme de coque

### Bouchain

La zone où le fond rejoint le flanc. Il peut être vif (un angle) ou arrondi. Testa le règle par deux
paramètres : `F_BOUCHAIN` (étendue de l'arrondi) et `W_BOUCHAIN` (poids de la courbe).

### Deadrise (relevé de varangue)

L'angle du V du fond par rapport à l'horizontale (`DEADRISE`, de 0 à 45°). C1 : 26°.

### Tumblehome

Un flanc qui rentre vers l'intérieur en montant : la coque est plus large sous le pont qu'au pont.
`FLARE` < 0 dans Testa (l'évasement, *flare*, est le contraire). C1 : −10°. Plus difficile à démouler.

### LOA (*length overall*)

La longueur hors-tout. Pour le Microtransat, elle est ≤ 2,4 m, safrans, bout-dehors et antennes compris.

### Crête, plateaux, quillon

La crête est un volume étanche en mousse posé sur le pont (concepts C1). Les plateaux sont des panneaux
minces et pleins qui portent les cellules solaires de part et d'autre. Le quillon est un court appendice
sous la coque qui loge les batteries (concept C5).

## Ailes inondables (concept S1 / R0)

### États A et B des ailes

Le concept S1 se calcule dans deux états de flottabilité :

- **état A**, ailes **sèches** et étanches : sert à la stabilité initiale et à la tenue à la mer ;
- **état B**, ailes **pleines d'eau** : sert à vérifier le redressement à grand angle.

Le chavirage fait passer de A à B. Un calcul en état A seul conclut à tort à une position retournée stable.
Testa calcule aussi une courbe « réelle » : chaque aile porte jusqu'à ce que ses trous passent sous l'eau,
puis est noyée définitivement.

### Piège ailes sèches

Juste après un chavirage, les ailes ne sont pas encore pleines : il leur faut de l'ordre de la minute, voire
plus (environ 150 s calculées pour 12 trous de 8 mm). Tant qu'elles portent, le bateau a souvent une position
stable vers 150-160°, couché sur une aile. Si, dans cette position, les trous ne sont pas assez sous l'eau,
l'aile ne se remplit jamais et **le bateau reste couché**. Critère Testa : trous à au moins 2 cm sous l'eau à
chaque équilibre stable « ailes sèches » entre 90° et 180°. Il faut aussi des **évents** pour que l'air
sorte.

## Cas dégradés D1 à D8

Des défaillances qu'on peut avoir en mer **sans le savoir**. Chacune est appliquée seule. Le bateau doit encore
se redresser : une seule position stable, à moins de 20° de la verticale.

| Code | Cas | Concerne |
|---|---|---|
| **D1** | Tous les trous des ailes bouchés | ailes inondables |
| **D2** | Trous d'une seule aile bouchés | ailes inondables |
| **D3** | Un volume étanche avec 10 % d'eau (3 % répartis dans une mousse) | tous |
| **D4** | Un volume creux avec 25 % d'eau | tous |
| D4m | Mousse de la crête avec 25 % d'eau concentrée en haut : **test extrême**, non éliminatoire | crêtes |
| D4mc | Même chose, crête cloisonnée : 25 % d'eau dans un seul tronçon. Test extrême, à 4 tronçons dans l'étude ; consigne de construction : 8 | crêtes |
| **D5** | +5 % du déplacement sur le pont (fouling, eau, matériel) | tous |
| **D6** | +5 % du déplacement sous la coque | tous |
| **D7** | Lest décalé de 3 cm sur le côté | tous |
| **D8** | Un plateau solaire arraché | concepts à plateaux |

## Échelle et essais

### Similitude de Froude, λ

Règle de mise à l'échelle des maquettes de bateaux : elle conserve le rapport entre l'inertie et la
pesanteur. À l'échelle λ = 3 :

- les longueurs sont divisées par 3 ;
- les masses par 27 ;
- les moments par 81 ;
- les temps par √3.

Un temps de 60 s sur la maquette vaut donc environ 104 s en grandeur réelle. L'hydrostatique (GZ,
équilibres) se transpose exactement. La traînée, elle, ne se transpose pas sans correction.

### Essai d'inclinaison

On déplace une masse connue sur le côté et on mesure la gîte obtenue : on en déduit GM, puis KG. C'est le
premier essai à faire sur la maquette.

### SITL (*software in the loop*)

Faire tourner le vrai logiciel de pilotage (ArduPilot) sur un simulateur, sans bateau, des milliers de fois.
Voir [S13](../solutions/s13-validation.md).

### Injection de fautes

Simuler volontairement une panne (GPS perdu, capteur qui ment, barre bloquée) pour vérifier que le repli se
déclenche.

### Soak test

Un déploiement long (plusieurs semaines), sur un lac ou en zone côtière. Il fait sortir les bugs lents :
débordements de compteurs, dérives d'horloge, effets thermiques, fouling. Jalon J4.

## Projet et optimisation

### GO / NO-GO

Deux sens sur ce site :

- pour un **jalon**, c'est la décision de passer à l'étape suivante ou non ([Jalons](../synthese/jalons.md)) ;
- dans **Testa**, une coque est GO quand elle respecte tous les critères à l'état intact (voir
  [Outils de calcul](outils-calcul.md#4-les-criteres-go)).

### Score brut, score pénalisé

Le score brut vaut production solaire / énergie par km. Le score pénalisé lui retire les pénalités : c'est
ce que l'optimiseur maximise. Les deux ne se comparent pas entre eux.

### CMA-ES, Sobol

CMA-ES est un algorithme d'optimisation évolutionnaire. Sobol est une suite de tirages répartis uniformément,
utilisée pour balayer l'espace des formes avant d'optimiser.

### Butée

Une variable d'optimisation qui finit à la limite de son intervalle. Elle est alors fixée par la borne
choisie, pas par la physique.

### R0, C1, C1-bas, C1-court, C2, C3, C4, C5

Les concepts de coque comparés par Testa (décembre 2026) :

- **R0** : ailes inondables, c'est-à-dire S1 ;
- **C3** : ailes durcies ;
- **C4** : ailes asymétriques ;
- **C2** : dos de baleine ;
- **C1** : tortue à crête, c'est-à-dire S1b ;
- **C1-bas** : crête basse et large ;
- **C1-court** : crête courte ;
- **C5** : crête et quillon porte-batteries.
