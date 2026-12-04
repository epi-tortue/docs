# Jalons de validation (go / no-go)

## J0 - Avant-projet figé

Taille, division (autonome vs non-habitée), route et saison tranchées.

→ Voir [Décisions à trancher](decisions.md)

---

## J1 - Prototype logiciel

Autonomie validée en bassin/lac :

- Suivi de waypoints ✓
- Modes dégradés en injection de fautes ✓
- Anti-louvoiement réglé ✓

!!! success "Go si tous les replis se déclenchent correctement en SITL"

→ [S10](../solutions/s10-logiciel.md) · [S13](../solutions/s13-validation.md)

---

## J1b - Auto-redressement *(nouveau - conditionne toute la coque)*

Ce jalon **choisit la carène** entre S1, ses variantes durcies (C3/C4) et S1b.

!!! info "État au 4/12/2026"
    1. **Calcul : fait.** L'[étude Testa du 3/12/2026](https://github.com/epi-tortue/Testa/blob/main/docs/README.md) classe en tête les concepts à crête (S1b) :
        - C1 est le choix par défaut, C1-bas une alternative ;
        - S1, C3 et C4 sont NO-GO à 0,90 m de large.
    2. **Contrôle FreeCAD : partiel.** Ship Workbench ([free-cad-sim](https://github.com/epi-tortue/free-cad-sim)) retrouve la courbe GZ jusqu'à 15°. Il manque les plateaux, et l'assiette est bloquée.
    3. **Prochaine étape décidée :** recalculer dans Testa la coque retouchée dans FreeCAD pour la maquette. **Si les calculs concordent, imprimer la maquette 1:3.**
    4. **Essais en piscine** : après l'impression, voir le protocole ci-dessous.

    La décision de coque (S1 ou S1b) reste à valider par l'équipe : voir [Décisions](decisions.md#carene-s1-ailes-inondables-s1-durcie-c3c4-ou-s1b-tortue-a-crete).

Ni les ailes inondables ([S1](../solutions/s1-coque.md)) ni la tortue à crête ([S1b](../solutions/s1b-crete.md)) n'ont **jamais été validées en traversée**. La validation se fait en trois temps :

1. **Calcul** : courbe GZ(φ) sur 0-180°, en **état A (ailes sèches) et état B (ailes pleines)** pour S1. Aucune valeur négative en état B. Pour S1b : aucune valeur négative, crête intacte puis partiellement envahie.
2. **Maquette 1:3 modulaire** : essai de chavirage en piscine, filmé, redressement complet depuis 180° en moins de 60 s (soit ~104 s en vraie grandeur, temps × √3), selon le protocole ci-dessous.
3. **Grandeur nature** : chavirage volontaire du bateau complet, lesté et équipé, en eau abritée.

### Protocole de la maquette 1:3 modulaire

Une **coque basse unique** et des **dessus interchangeables** :

| Repère | Dessus |
|---|---|
| **A** | Ailes percées (S1) |
| **B** | Ailes asymétriques, ouvertures côté pont (C4 et C3) |
| **C** | Crête (S1b) |
| **C'** | Crête et petit quillon (S1b et C5) |

!!! warning "Dessus A et B à confirmer"
    La maquette préparée en décembre 2026 (Testa, FreeCAD) ne porte que des **crêtes** (dessus C). Fabriquer aussi les dessus A et B (ailes) reste une décision de l'équipe. S1, C3 et C4 étant NO-GO en calcul, les tester ne servirait qu'à confirmer ce verdict.

**Échelle λ = 3 (similitude de Froude)** : longueurs ÷ 3, masses ÷ 27, temps ÷ √3 sur la maquette (temps réel = temps maquette × √3). Le KG est réglé, puis **vérifié par une expérience d'inclinaison**.

| Masse du bateau réel | Masse maquette (÷ 27) |
|---:|---:|
| 70 kg (hypothèse du protocole) | ~2,6 kg (cible ~2,5 kg) |
| 35-43 kg (hypothèse du calcul 2D et de l'ancien modèle Testa R0) | ~1,3-1,6 kg |
| **50,3 kg (Testa, C1 arrondi, 3/12/2026)** | **~1,86 kg** (×0,976 en eau douce) |

!!! warning "Masse cible à arrêter avant de construire"
    Le protocole part de 70 kg réels, le calcul 2D de 35-43 kg, Testa (C1) de 50,3 kg. **Ces trois valeurs ne sont pas compatibles.**

    - La valeur de Testa est celle qui correspond à la maquette prévue.
    - Elle repose sur des masses **supposées** : batteries 8 kg, panneaux 2 kg/m², crête en mousse de 45 kg/m³.
    - Elle est à recalculer avec la coque retouchée dans FreeCAD.

    Pesée et essai d'inclinaison de la maquette avant tout lâcher.

### Prédictions Testa pour la maquette (C1 arrondi, 3/12/2026)

Calculées sur les cotes de Testa. Ce sont **des prédictions, pas des mesures**. Elles sont à refaire sur la coque retouchée dans FreeCAD.

| Crête (grandeur réelle) | Crête maquette | Prédiction |
|---:|---:|---|
| 16 cm | 5,3 cm | **ne se redresse pas** |
| 17,5 cm (option) | 5,8 cm | ne se redresse pas avec le KG prévu ; résultat sensible à l'erreur sur G |
| 22 cm | 7,3 cm | se redresse, et tient D4mc, D5, D7 et D8 |
| 28 cm | 9,3 cm | se redresse, et tient D4mc, D5, D7 et D8 |

- **Limite de redressement prédite :** crête de **18,4 cm**, soit 6,1 cm sur la maquette. Elle va de 17,7 à 19,2 cm pour une erreur de KG de −2 à +2 cm.
- **Correction une fois KG mesuré :** GZ corrigé = GZ prédit − (KG mesuré − KG prédit) × sin(gîte).
- **Détail :** [6. Recommandation](https://github.com/epi-tortue/Testa/blob/main/docs/06-recommandation.md).
- **Les crêtes 16, 22 et 28 cm sont nécessaires** pour valider le modèle des deux côtés de la limite.

**Étapes**

1. **GZ statique au peson**, de 0° à 180°, comparé au calcul
2. **10 lâchers retournés par configuration**, filmés et chronométrés
3. **Matrice de défaillances** (ci-dessous)
4. **Essai en vagues**
5. **Essai de chavirage en grandeur réelle au port**

| Défaillance simulée | A | B | C | C' |
|---|:---:|:---:|:---:|:---:|
| Trous scotchés, toutes les ailes | x | x | - | - |
| Trous scotchés, une seule aile | x | x | - | - |
| Évents scotchés | x | x | - | - |
| Toile simulant les sargasses | x | x | x | x |
| Crête qui prend 10 % d'eau | - | - | x | x |
| Crête qui prend 25 % d'eau | - | - | x | x |
| +5 % de masse sur le pont | x | x | x | x |
| +5 % de masse sous la coque | x | x | x | x |
| Lest décalé | x | x | x | x |
| Un plateau (ou une aile) retiré | x | x | x | x |

x : à essayer ; - : sans objet. Pour B, « toutes les ailes » se réduit à l'aile inondable.

!!! danger "Critère"
    **Redressement à 100 % dans chaque cas de défaillance unique.** Le test « trous scotchés » décide du sort de S1.

!!! note "Limite de l'échelle pour A et B"
    À 1:3, un trou de 8 mm devient ~2,7 mm : tension superficielle et viscosité y pèsent plus qu'en vraie grandeur. Le **temps d'inondation** mesuré sur maquette n'est donc qu'indicatif et ne suffit pas, seul, à condamner une variante.

!!! danger "No-go absolu"
    Tant que le bateau réel ne se redresse pas seul depuis 180°, **rien d'autre ne compte**. Ce jalon passe avant les bancs d'endurance : il peut invalider la coque entière et imposer un retour à la quille lestée.

→ [S1](../solutions/s1-coque.md) · [S1b](../solutions/s1b-crete.md) · [Décision carène](decisions.md#carene-s1-ailes-inondables-s1-durcie-c3c4-ou-s1b-tortue-a-crete)

---

## J2 - Bancs d'endurance

- Moteur : **milliers d'heures** sans défaillance
- Barre : **millions de cycles** sans défaillance
- **Bilan énergétique mesuré** : chaque poste de [S7](../solutions/s7-bilan-energie.md) relevé à l'INA226 sur 24 h en conditions représentatives, estimations remplacées par des mesures

!!! danger "No-go tant que la barre n'a pas dépassé largement la durée de mission"

→ [S5](../solutions/s5-barre.md) · [S3](../solutions/s3-moteur.md)

---

## J3 - Étanchéité

- Immersion prolongée ✓
- « Test de secouage » : rien ne cliquette, zéro infiltration ✓
- Balise survit à une coupure de l'alimentation principale ✓

!!! success "Go si l'enceinte reste sèche"

→ [S9](../solutions/s9-etancheite.md) · [S18](../solutions/s18-balise.md)

---

## J4 - Soak test réel

Déploiement côtier/lac de **plusieurs semaines** :

- Tient sans intervention ✓
- Télémétrie de santé nominale ✓
- Bugs lents (temporels, thermiques, fouling) : aucun ✓

!!! success "Go si le bateau tient et la télémétrie est nominale"

→ [S13](../solutions/s13-validation.md)

---

## J5 - Engagement Microtransat

- Règlement de l'année vérifié (révision décembre) ✓
- Fenêtre météo confirmée ✓
- Mothership et airtime prêts ✓

→ [S19](../solutions/s19-route.md)

---

## Jc - Compétition *(optionnel mais recommandé)*

**SailBot/WRSC** intercalée entre J1 et J4 comme **répétition générale à bas enjeu**.

→ [S20](../solutions/s20-demarche.md)
