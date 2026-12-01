# Sources & références

## Compétition & règlement

- **The Microtransat Challenge** - site officiel : règlement, FAQ, historique des tentatives, page 2026 Race. *microtransat.org* (history.php, rules.php, content.php?p=2026)
- The Microtransat Challenge - Wikipedia (synthèse, « plus de 30 tentatives, une seule réussie » : **antérieur à *C-Star PC13*, septembre 2026**)
- **World Robotic Sailing Championship (WRSC)** - Wikipedia (spin-off du Microtransat)
- **SailBot / International Robotic Sailing Regatta** - *sailbot.org* (classe ≤2 m, épreuves)

## Projets de référence

### SeaCharger (Damon McMillan)
2,3 m, 500 Wh LiFePO4, couplage magnétique, 155 j / ~6 480 nm - gouvernail mort. Blog de construction.

### Bateau solaire 2025 (McMillan / Blue Trail)
2,6 m, 532 Wh, 13 322 km en 4 mois (record ASV solaire). Gestion logicielle d'énergie = maillon faible reconnu.

### Peruagus (Université de Southampton, 2018)
Étude motorisée la plus documentée : arbre de défaillances (logiciel 18 %), double barre, hélices 5 pales Wageningen, bassin de traction.
→ *ceur-ws.org/Vol-2331/paper2.pdf*

### Sailbuoy SB Met (Offshore Sensing)
Première réussite (voile, 2018, division non-habitée) - ~5 000 km en 79 j, ultra-basse consommation.

### aXatlantic (TU Berlin / Bauhaus Weimar)
Carène auto-redressante **sans quille lestée** : ailes creuses percées qui s'inondent au chavirage + pont interne de flottabilité sous les panneaux. Optimisation paramétrique CAESES (Sobol puis recuit simulé multi-objectif sur 2 000 designs) avec le groupe DMS de la TU Berlin. **Statut : toujours à quai** - concept validé en maquette, pas en mer.
→ [axatlantic.de](https://axatlantic.de)

!!! info "Lien vérifié le 1/12/2026 : le site répond"
    Le rapport d'étude n'a trouvé **aucune source externe** sur aXatlantic, mais le site du projet est en ligne et confirme ailes percées, pont interne, CAESES, coque de 2,8 m et statut *« Still in dry dock »*. Le seul essai physique décrit est un prototype dans un **évier de cuisine**. Il s'agit du projet de deux étudiants (Bauhaus Weimar et TU Berlin), sponsorisé par Friendship Systems et le groupe DMS.

### Autres ASV de référence
- **Solar Voyager** - hélice happée par des filets de pêche (leçon centrale)
- **Wave Glider** (Liquid Robotics) - architecture multi-sources
- **AutoNaut** - auto-redressement, disjoncteurs réarmables à distance (système Dynautics)

## Équipes & écoles

| Équipe | Contribution principale |
|---|---|
| **ENSTA Bretagne** (Lab-STICC, Luc Jaulin / Fabrice Le Bars) | Architecture Arduino « facile à dupliquer », VAIMOS, Breizh Spirit |
| **École Navale (Brest)** | Erwan 1 - compétence mécanique/hydrodynamique |
| **UBC Sailbot** | Thunderbird, Raye, POLARIS - *ubcsailbot.org* |
| **WPI** | 5 titres SailBot - *wpi.edu* |
| **Cornell CUSail** | >30 membres, 13 filières - *cusail.com* |
| **KTH** | Maribot Vane |
| **Epsom College** | RockBLOCK + télémétrie horaire + « Mayday » voie d'eau - *groundcontrol.com* |

## Briques techniques & normes

### ArduPilot Rover
Mode bateau `FRAME_CLASS=2`, skid steering, poussée vectorielle, contrôleur L1, anti-louvoiement (`NAVL1_DAMPING`, `WP_OVERSHOOT`, `PIVOT_TURN_ANGLE`).
→ *ardupilot.org/rover* ; DeepWiki ArduPilot

### AIS classe B / B+
2 W ~10 nm vs 5 W SOTDMA ; ~200-2 000 €. Digital Yacht, em-trak, Raymarine, MilltechMarine.

### Iridium SBD
RockBLOCK / RockBLOCK Plus (étanchéité). Ground Control.

### Énergie
- LiFePO4 : charge interdite <0 °C ; rétention froid 95/88/79 % à 0/−10/−20 °C
- Batteries auto-chauffantes : Dakota Lithium Even-Heat, Battle Born
- MPPT : Victron BlueSolar/SmartSolar, Genasun GV-10
- Panneaux ETFE **IEC 61701** (brouillard salin)
- Blue Robotics T200, Blue Trail Engineering

## Étude « tortue à crête » (2026)

Liens testés le **1/12/2026**. Niveau de lecture, pour cette mise à jour : **entière**, **partielle** (résumé ou passages utiles), **citée** (connue par le rapport d'étude seulement).

| Source | Lecture | Sert à |
|---|---|---|
| [Règlement Microtransat en ligne](https://www.microtransat.org/rules.php) | Entière | Règles 2021 prolongées |
| [Microtransat 2021 rules (SourceForge)](https://sourceforge.net/p/microtransat/wiki/2021%20rules) | Citée - **lien non vérifié** (erreur 403, accès automatisé bloqué) | Même règlement |
| [Historique officiel Microtransat](https://www.microtransat.org/history.php) | Partielle | Ramassage par les pêcheurs |
| [Google Group, « still alive ? & 2026 Race »](https://groups.google.com/g/microtransat/c/DuZiwjFllE8) | Partielle | Vidéo autonome, un lac suffit |
| [Google Group, « Oshen PC13 crosses the Atlantic »](https://groups.google.com/g/microtransat/c/ICRowIACYtc) | Entière | Arrivée, jury en attente |
| [Yacht, C-Star PC13](https://www.yacht.de/en/yachts/small-cruiser/microtransat-challenge-c-star-pc13-became-the-first-autonomous-robotic-boat-to-cross-the-atlantic/) | Entière | 127 jours |
| [Autonocion, C-Star PC13](https://www.autonocion.com/us/4-foot-drone-boat-123-pounds-3100-miles-atlantic/) | Partielle (extrait de recherche) | 117 jours |
| [Akiyama et al., *Applied Sciences* 2021](https://mdpi-res.com/d_attachment/applsci/applsci-11-08046/article_deploy/applsci-11-08046-v2.pdf) | Partielle | *SeaLeon*, 171° (valeur calculée) |
| [Paffett, *Failsafe part 1*, RNLI 1984](https://lifeboatmagazinearchive.rnli.org/volume/49/487/failsafe-part-1-capsizing-and-righting-by-james-paffett-rcnc-ceng-frina-honfni-frsa-chairman-of-the-technical-consultative-committee) | Partielle | Volume haut étanche, masse basse |
| [RNLI, *How do lifeboats self-right?* (2021)](https://rnli.org/magazine/magazine-featured-list/2021/november/how-do-lifeboats-self-right) | Partielle | Même principe |
| [Brevet Dalian US 2020/0047860](https://patents.google.com/patent/US20200047860A1/en) | Partielle | Pont étanche bombé. Lien Google Patents : la page uspto.report du rapport répond **404** |
| [Guan et al. 2020](https://eld.bl.uk/catalog/100116293990_0x000001) | Partielle (résumé) | Optimisation de pont auto-redressant |
| [Francis & Traykovski 2021](https://par.nsf.gov/biblio/10316266) | Citée (notice seule consultée, sans résumé) | Drone de surf WHOI/Stanford |
| [Brevet PowerVision US 11 273 889](https://patents.google.com/patent/US11273889) | Partielle | Cavités asymétriques (C4) |
| [Sofar Ocean, Spotter Scout](https://www.sofarocean.com/posts/how-spotter-scout-is-engineered-for-months-at-sea) | Partielle | Panneaux en débord |
| [Make:, SeaCharger](https://makezine.com/article/technology/robotics/seacharger/) | Partielle | Panneaux sans verre ni alu, safran perdu à 155 j |
| [EurekAlert/UNSW, croissance des *Lepas*](https://www.eurekalert.org/news-releases/793489) | Partielle | 1,05 mm/jour en moyenne |
| [ISO 12217-2:2022 (extrait)](https://cdn.standards.iteh.ai/samples/79073/29b26dc98fec442d9d9681758fc1b707/ISO-12217-2-2022.pdf) | Partielle (extrait public) | Angle de stabilité nulle, ouvertures supposées étanches |
| [epi-tortue/Testa](https://github.com/epi-tortue/Testa) | Partielle (README, modèle de masses) | Modèle de stabilité 3D |
| Rapport d'étude et calculs 2D « tortue à crête » | **Non consultés directement** : résultats transmis par l'équipe | S1b, C3-C8, double tuyère |

## Réserves & limites

!!! warning "À garder en tête"

- **Aucun bateau motorisé n'a jamais terminé le Microtransat.** Toutes les valeurs de puissance/endurance motorisées viennent de projets **analogues** (SeaCharger a traversé le Pacifique, pas l'Atlantique ; le 60 % de réussite de Peruagus est une **prédiction de conception**, non un résultat).

- Le **classement des causes d'échec** est une catégorisation qualitative de descriptions primaires ; beaucoup de cas ont des causes composées.

- Les **chiffres d'énergie** proviennent souvent d'un seul retour d'expérience (McMillan, eaux Pacifique plus chaudes) - en Atlantique Nord avec AIS, la charge vitale peut être plus élevée.

- La **carène à ailes inondables** (concept aXatlantic) est validée **en bassin et sur maquette uniquement** (l'essai en bassin n'est pas documenté sur leur site, voir plus haut). aXatlantic n'a pas encore traversé et sa coque de 2,8 m est hors gabarit Microtransat. L'essai de chavirage grandeur nature est un **jalon go/no-go**, pas une formalité.

- Les **chiffres de production solaire** de [S7](../solutions/s7-bilan-energie.md) sont des estimations issues d'un modèle GHI × surface × rendement calibré sur SeaCharger. Ils doivent être **remplacés par des mesures au banc** (INA226 sur 24 h) avant J0.

- Les **coûts** sont des ordres de grandeur en euros (souvent convertis de prix USD) - confirmer les prix courants, surtout AIS, airtime Iridium et propulseurs ASV-grade.

- **Le règlement Microtransat est révisé chaque décembre** - vérifier impérativement les règles de l'année avant de figer la conception.
