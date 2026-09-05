# S2 - Transmission par couplage magnétique dans un pod immergé

**Répond à :** [P5](../problematiques/propulsion.md) (joint d'arbre supprimé), [P3](../problematiques/structure.md), [P7](../problematiques/direction.md) (arbre de gouvernail), [P14](../problematiques/electronique.md) (corrosion/étanchéité)

!!! success "La décision de fiabilité au plus fort effet de levier de tout le projet"
    C'est la décision de conception qui supprime **par conception** le point de fuite n°1.

## Principe

Le moteur (et idéalement l'actionneur de barre) transmet son couple à travers une **paroi pleine et étanche** par couplage de deux jeux d'aimants néodyme :

- Le moteur reste **au sec**
- L'hélice tourne dehors
- **Aucun joint dynamique tournant** ne traverse la coque

C'est le principe des pompes industrielles « sans joint », réputées pour leur fiabilité. Appliqué à l'arbre de gouvernail, le même principe **supprime aussi** la traversée de coque la plus exposée du système de direction.

## Faisabilité

!!! success "Élevée - idéale pour un fab-lab"
    Des amateurs en construisent avec des couronnes d'aimants néodyme. K&J Magnetics et la communauté Model Boats documentent des montages DIY.

Le couple transmissible dépend du nombre/taille des aimants et de l'épaisseur de paroi - à dimensionner et **valider au banc**.

Une option *turnkey* existe : **Blue Trail Engineering**, moteurs/propulseurs à couplage magnétique « conçus pour des mois de fonctionnement continu jusqu'à 300 m ».

## Matériel / composants

- Aimants néodyme (couronnes ou cylindres)
- Paroi de séparation amagnétique (résine/POM/inox 316)
- Roulements étanches côté hélice
- Logement imprimé 3D (pod)
- *Version commerciale* : Blue Trail MTR-2000 ou propulseur 100 W à couplage magnétique (moteur Maxon)

## Coût estimatif

| Option | Coût |
|---|---|
| DIY (aimants + impression pod) | 30-60 € |
| Commercial (Blue Trail) | Plusieurs centaines d'€ |

## Avantages / Inconvénients / Risques

**Avantages**

- Supprime **par conception** le point de fuite n°1
- Éprouvé 155 jours / ~12 000 km sur SeaCharger (le moteur est resté sec)
- Applicables aussi à la barre → double bénéfice

**Inconvénients**

- Limite de couple
- Décrochage possible en surcharge (hélice happée par un filet peut faire « patiner » le couplage - ce qui est aussi une **sécurité**)

**Risques**

- Sous-dimensionnement (perte de couple)
- Corrosion des aimants si non protégés

Mitiger par test de couple au banc et enrobage des aimants.

## Benchmark de bascule

!!! tip "Benchmark de bascule"
    Si les tests de banc montrent que le couplage magnétique DIY ne tient pas >2 000 h, basculer sur le **Blue Robotics T200** (moteur noyé, sans joint) bridé - et accepter la pénalité de rendement. Le T200 a été testé 300 h en continu (~200 €) mais est optimisé pour la **poussée**, pas le rendement à basse vitesse.

## Exemples & sources

- **SeaCharger** : moteur « parfaitement au sec » via couplage magnétique - c'est le **gouvernail** qui a lâché (d'où l'intérêt d'appliquer aussi le couplage à la barre)
- **Blue Trail Engineering** : unités ASV-grade
- Documentation DIY communautaire : K&J Magnetics, Model Boats
