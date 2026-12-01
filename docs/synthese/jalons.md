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

**Échelle λ = 3 (similitude de Froude)** : longueurs ÷ 3, masses ÷ 27, temps ÷ √3 sur la maquette (temps réel = temps maquette × √3). Le KG est réglé, puis **vérifié par une expérience d'inclinaison**.

| Masse du bateau réel | Masse maquette (÷ 27) |
|---:|---:|
| 70 kg (hypothèse du protocole) | ~2,6 kg (cible ~2,5 kg) |
| 35-43 kg (hypothèse du calcul 2D et de Testa) | ~1,3-1,6 kg |

!!! warning "Masse cible à arrêter avant de construire"
    Le protocole part de 70 kg réels, le calcul 2D de 35-43 kg. **Les deux ne sont pas compatibles** : recaler le devis de masse avant de lester la maquette.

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
