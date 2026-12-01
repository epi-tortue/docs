# Matrice problèmes ↔ solutions

## Vue d'ensemble

| Domaine | Problèmes | Solution(s) principale(s) | Solutions transverses |
|---|---|---|---|
| **A. Structure / coque** | P1, P2, P3 | [S1](../solutions/s1-coque.md) (ailes inondables) **ou** [S1b](../solutions/s1b-crete.md) (tortue à crête, candidate), toutes deux sans quille | S18 (flottabilité), S9 (étanchéité) |
| **B. Propulsion / transmission** | P4, P5, P6 | [S3](../solutions/s3-moteur.md) (moteur bas-Kv), [S2](../solutions/s2-couplage.md) (couplage magnétique), [S4](../solutions/s4-helice.md) (protection hélice) | S17 (chasse-algues) |
| **C. Direction / gouverne** | P7, P8, P9 | [S5](../solutions/s5-barre.md) (barre robuste+redondante+anti-louvoiement, **ou** deux tuyères différentielles sans safran) | S3/S4 (deux propulseurs protégés), S2 (couplage sur arbre de barre), S12 (tuning) |
| **D. Énergie** | P10, P11, P12 | [S7](../solutions/s7-bilan-energie.md) (bilan & dimensionnement), [S6](../solutions/s6-energie.md) (2 circuits LiFePO4), [S8](../solutions/s8-gestion-energie.md) (gestion hiérarchisée) | S1 ou S1b (surface de pont), S15 (budgéter l'AIS) |
| **E. Électronique / étanchéité / CEM** | P13, P14, P15 | [S9](../solutions/s9-etancheite.md) (discipline scellage/anti-corrosion/CEM) | S2 (supprimer traversées) |
| **F. Logiciel / autonomie / navigation** | P16, P17, P18, P19 | [S10](../solutions/s10-logiciel.md) (machine à états + Director), [S11](../solutions/s11-watchdog.md) (watchdog), [S12](../solutions/s12-navigation.md) (ArduPilot+estime), [S13](../solutions/s13-validation.md) (SITL+fautes+soak) | S8 (gestion énergie) |
| **G. Communication** | P20, P21 | [S14](../solutions/s14-satellite.md) (Iridium robuste + télémétrie santé) | S18 (tracker secondaire) |
| **H. Sécurité / visibilité** | P22, P23 | [S15](../solutions/s15-ais.md) (AIS B + réflecteur + feu + marquage) | S19 (éviter le trafic) |
| **I. Menaces externes** | P24, P25, P26 | [S1](../solutions/s1-coque.md) ou [S1b](../solutions/s1b-crete.md) (**aucun appendice lesté**), [S16](../solutions/s16-filets.md) (anti-filets), [S17](../solutions/s17-fouling.md) (anti-fouling), S4 | S19 (route nord/hors Sargasses) |
| **J. Survie / fin de mission** | P27, P28 | [S18](../solutions/s18-balise.md) (balise indépendante + flottabilité) | S14, S1 ou S1b |
| **Transverse** | tous | [S19](../solutions/s19-route.md) (route/site/saison), [S20](../solutions/s20-demarche.md) (démarche progressive) | - |

## Solutions à effet multiple (priorité haute)

Ces solutions « paient plusieurs fois » et méritent une attention particulière :

### S1 - Carène à ailes inondables
Supprime la quille lestée : plus d'appendice à accrocher les filets (**P24**), et un pont élargi qui **double la surface de panneaux** (**P10**). Une décision de carène qui règle un problème de menaces et un problème d'énergie.

### S1b - Carène tortue à crête *(candidate)*
Même effet sur **P24** et **P10**, et supprime en plus la dépendance à des trous ouverts (**P2**, **P3**, et l'effet de **P25** sur le redressement). Contrepartie : fardage, et aucune validation au-delà du calcul 2D. Choix au jalon [J1b](jalons.md).

### S2 - Couplage magnétique
Supprime à la fois le joint d'arbre **de propulsion** (P5) **et de gouvernail** (P3/P7) → fiabilité maximale pour un effort modéré.

### S6 - Double circuit énergie
Redondance simultanée de **production** (P10) et de **stockage** (P11).

### S16/propulseur d'appoint
Sert de **secours de propulsion**, de **direction différentielle** (P8) et d'**outil d'extraction de filet** (P24).

### S18 - Balise + mousse
Garantit P27 **et** P28, et fournit le **tracker secondaire** de S14.

### S19/S20
Déplacent le profil de risque global et conditionnent la maturité de tout le reste.
