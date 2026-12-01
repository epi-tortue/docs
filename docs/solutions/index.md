# Solutions proposées (S1-S20)

Chaque fiche indique les problèmes traités, le principe, la faisabilité pour une petite équipe, le matériel, un coût estimatif, les avantages/inconvénients/risques, et des exemples/sources.

!!! info "Solutions transverses"
    S18, S19 et S20 répondent à plusieurs problèmes à la fois et conditionnent la réussite globale.

## Tableau récapitulatif

| Solution | Titre | Problèmes traités | Coût estimatif |
|---|---|---|---|
| [S1](s1-coque.md) | Coque auto-redressante à **ailes inondables**, sans quille | P1, P2, P3, P24, P28 | 265-675 € |
| [S1b](s1b-crete.md) | Carène **tortue à crête** *(candidate)* | P1, P2, P3, P10, P24, P28 | 400-900 € (matériaux, non sourcé) |
| [S2](s2-couplage.md) | Couplage magnétique (pod immergé) | P5, P3, P7, P14 | 30-60 € (DIY) |
| [S3](s3-moteur.md) | Motorisation brushless bas-Kv + réduction | P4 | 70-190 € |
| [S4](s4-helice.md) | Protection hélice (tuyère + coupe-fil) | P6, P24, P25 | 20-60 € |
| [S5](s5-barre.md) | Barre robuste & redondante + anti-louvoiement | P7, P8, P9 | 100-400 € |
| [S6](s6-energie.md) | Double circuit solaire + LiFePO4 | P10, P11 | 700-1 600 € |
| [S7](s7-bilan-energie.md) | **Bilan énergétique & sobriété électrique** | P10, P12 | 0 € |
| [S8](s8-gestion-energie.md) | Gestion d'énergie hiérarchisée | P12, P19 | 0-40 € |
| [S9](s9-etancheite.md) | Discipline étanchéité + anti-corrosion + CEM | P13, P14, P15 | 80-250 € |
| [S10](s10-logiciel.md) | Architecture logicielle : machine à états + Director | P16, P17 | 100-250 € |
| [S11](s11-watchdog.md) | Watchdog matériel + audit bugs temporels | P17 | 5-30 € |
| [S12](s12-navigation.md) | Navigation ArduPilot Rover + estime | P18, P9 | Inclus S10 |
| [S13](s13-validation.md) | SITL + injection de fautes + soak test | P19 | 100-300 € |
| [S14](s14-satellite.md) | Liaison satellite Iridium + télémétrie santé | P20, P21 | 250-350 € |
| [S15](s15-ais.md) | AIS classe B + réflecteur + feu + marquage | P22, P23 | 350-620 € |
| [S16](s16-filets.md) | Stratégie anti-filets (évitement + tolérance) | P24 | 50-160 € |
| [S17](s17-fouling.md) | Anti-fouling & déflecteurs de Sargasses | P25, P6 | 30-100 € |
| [S18](s18-balise.md) | Balise de survie indépendante + flottabilité | P27, P28 | 250-400 € |
| [S19](s19-route.md) | Stratégie de route, site & saison de lancement | P20, P22, P24, P25 | Variable |
| [S20](s20-demarche.md) | Démarche progressive & organisation d'équipe | Enjeux humains | Temps |

## Solutions à effet multiple (priorité haute)

- **S1** : supprime l'appendice qui accroche les filets (**P24**) *et* double la surface solaire disponible (**P10**). **S1b**, candidate concurrente, vise le même effet sans trous
- **S2** : supprime le joint d'arbre de **propulsion ET de gouvernail**
- **S6** : redondance simultanée de **production ET de stockage**
- **S16/propulseur d'appoint** : sert de secours propulsion + direction différentielle + extraction de filet
- **S18** : garantit P27 ET P28, fournit le tracker secondaire de S14
- **S19/S20** : déplacent le profil de risque global
