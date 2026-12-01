# Architecture retenue

Le cahier des charges interne a déjà tranché plusieurs grands choix. Cette page les récapitule.

## Carène

!!! warning "Carène en cours de choix"
    L'absence de quille lestée profonde est acquise, la forme ne l'est pas. Le choix se fera sur [maquette 1:3 modulaire (J1b)](../synthese/jalons.md).

- Mono-coque **auto-redressante sans quille lestée**, avec deux candidates :
    - **S1** - principe [aXatlantic](https://axatlantic.de) : **ailes creuses inondables** + pont interne de flottabilité sous les panneaux. Point faible : trous bouchés = défaillance silencieuse
    - **S1b** - **tortue à crête** : crête étroite en mousse pleine et plateaux solaires minces, sans ouverture dont dépende le redressement. Point faible : calcul 2D seulement, jamais navigué
- Toutes les masses lourdes plaquées au fond de coque ; lest **interne** uniquement, rien ne dépasse
- Matériau : **mousse + fibre de verre/époxy**
- L'impression 3D est réservée aux moules, pièces et fittings - **jamais à la coque porteuse**

!!! success "Décision structurante"
    Supprimer la quille supprime l'appendice qui accroche les filets ([P24](../problematiques/menaces.md)) **et** élargit le pont solaire de ~0,55 à ~1,15 m² - les deux problèmes qui font perdre les bateaux motorisés.

→ [S1 - Coque à ailes inondables](../solutions/s1-coque.md) · [S1b - Tortue à crête (candidate)](../solutions/s1b-crete.md) · [Décision](../synthese/decisions.md#carene-s1-ailes-inondables-s1-durcie-c3c4-ou-s1b-tortue-a-crete)

## Propulsion

Socle de type **SeaCharger** :

- Moteur **brushless bas-Kv** + réduction
- Entraînement par **couplage magnétique** dans un pod immergé (aucun joint tournant)
- Couche expérimentale optionnelle : ailerons à vagues - validée séparément, **jamais sur le chemin critique**

→ [S2 - Couplage magnétique](../solutions/s2-couplage.md) · [S3 - Motorisation brushless](../solutions/s3-moteur.md)

## Énergie

- Panneaux flexibles **≥ 200 Wc, cible 250 Wc** (dimensionnement justifié en [S7](../solutions/s7-bilan-energie.md))
- Batterie **LiFePO4** ~480 Wh (sécurité, endurance cycles)
- **MPPT** par circuit
- **Deux circuits solaire + batterie totalement indépendants**
- Gestion avec délestage et passage en dérive si batterie basse
- **Le solaire est la seule source d'énergie du bord** - l'hydrogénération a été retirée du projet

→ [S7 - Bilan énergétique](../solutions/s7-bilan-energie.md) · [S6 - Double circuit énergie](../solutions/s6-energie.md) · [S8 - Gestion d'énergie hiérarchisée](../solutions/s8-gestion-energie.md)

## Direction

- Actionneur robuste dimensionné « millions de cycles »
- **Redondance** : 2e gouvernail et/ou poussée différentielle
- **Option ouverte** : deux propulseurs en tuyère et direction différentielle, **sans safran** ([décision](../synthese/decisions.md#safran-ou-direction-differentielle))
- Failsafe « gouvernail mort » → dérive contrôlée

→ [S5 - Barre robuste & redondante](../solutions/s5-barre.md)

## Autonomie logicielle

- Machine à états avec **modes dégradés explicites**
- **Watchdog matériel**
- Codage défensif
- Validation par **SITL + injection de fautes**
- Boîte noire

→ [S10 - Architecture logicielle](../solutions/s10-logiciel.md) · [S11 - Watchdog](../solutions/s11-watchdog.md) · [S13 - Validation](../solutions/s13-validation.md)

## Communication

- Liaison **satellite Iridium** (RockBLOCK)
- Soin de la **CEM** (séparation des antennes)

→ [S14 - Liaison satellite](../solutions/s14-satellite.md)

## Sécurité

- **AIS classe B**, réflecteur radar, feu de navigation, marquage hi-vis multilingue

→ [S15 - AIS & visibilité](../solutions/s15-ais.md)

## Survie

- **Balise totalement indépendante** (MCU, batterie, GPS, liaison propres)
- Flottabilité positive par âme en mousse

→ [S18 - Balise de survie](../solutions/s18-balise.md)

## Cadre général

| Paramètre | Valeur |
|---|---|
| LOA | ≤ 2,4 m, safrans, bout-dehors et antennes compris |
| Taille | À trancher : ~1 m (prototype) vs ~1,5-2 m, jusqu'à ~2,35 m (traversée) |
| Route | Ouest→Est (recommandé) |
| Division | Autonome (objectif) vs non-habitée (à confirmer) |

!!! info "Décisions encore à trancher"
    Voir [Décisions à trancher](../synthese/decisions.md) pour les arbitrages non encore finalisés (carène, safran ou direction différentielle, taille, division, propulsion principale, acheter vs fabriquer).
