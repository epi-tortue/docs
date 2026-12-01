# A - Structure, coque & tenue à la mer

## P1 - Survie de la coque sur plusieurs mois

**Description.** La coque doit rester étanche et structurellement saine pendant **80 à 185 jours** d'exposition continue : rayonnement UV, eau salée, cycles thermiques, sollicitations cycliques de la houle, chocs avec débris flottants ou animaux.

**Historique / cause.**

- L'avarie de coque/pont survient surtout en tempête - cas *That'll Do* 2016 : coque inondée, mât tordu, quille et gouvernail arrachés
- Les coques imprimées en 3D « pleines » sont fragiles sur la durée (faiblesse inter-couches, porosité, dégradation UV/sel)
- SeaCharger a subi des entailles attribuées à des morsures de requin ; des planeurs sous-marins ont retrouvé une dent de requin fichée dans la coque

**Impact.** Une voie d'eau ou une rupture structurelle est généralement **fatale et irréversible** : c'est la fin de mission, souvent sans récupération.

**Solution principale :** [S1 - Coque auto-redressante](../solutions/s1-coque.md)

---

## P2 - Auto-redressement et stabilité après chavirage

**Description.** Le bateau **sera** couché (*knockdown*) par la houle et le vent. Il doit se redresser seul, y compris partiellement endommagé ou envahi.

**Historique / cause.**

- L'absence d'auto-redressement transforme un simple knockdown en perte définitive
- Les engins qui durent l'intègrent par conception : AutoNaut « a chaviré et s'est auto-redressé en conditions opérationnelles réelles » ; Sailbuoy et DataXplorer insistent sur ce point
- Peruagus a utilisé une quille NACA lestée de ~16 kg de plomb + une superstructure asymétrique

**Impact.** Sans auto-redressement garanti, un seul gros coup de mer suffit à terminer la campagne. Avec, le bateau encaisse et repart.

!!! warning "La solution classique crée le problème P24"
    La méthode éprouvée - un bulbe lesté bas - est aussi **le meilleur crochet à filets qu'on puisse dessiner** ([P24](menaces.md)). Le projet a donc écarté la quille au profit d'une carène à **ailes inondables** : au chavirage, les ailes se remplissent par des trous percés au-dessus de la flottaison, la flottabilité ne subsiste que sur un pont interne bas, et la position retournée devient instable.

**Solutions candidates :** [S1 - Coque à ailes inondables](../solutions/s1-coque.md) · [S1b - Tortue à crête](../solutions/s1b-crete.md)

!!! danger "Nouveau mode de défaillance à surveiller"
    Ce choix introduit un risque qui n'existait pas avec une quille : **des trous de vidange obstrués par le fouling** font perdre l'auto-redressement **sans aucun symptôme** jusqu'au premier knockdown. D'où les capteurs de niveau d'aile en télémétrie prévus en S1.

    Ces capteurs ont une limite : ils détectent une aile qui **reste pleine**, pas un trou bouché sur une aile **sèche**. La défaillance reste donc silencieuse, et un bateau retourné avec ses trous bouchés **reste à l'envers** (~0,80 m de largeur d'appui). C'est ce qui motive la [tortue à crête (S1b)](../solutions/s1b-crete.md), qui ne dépend d'aucune ouverture. Le choix se fera sur maquette ([J1b](../synthese/jalons.md)).

---

## P3 - Minimiser et fiabiliser les ouvertures de coque

**Description.** Chaque trappe, passage de câble ou traversée d'arbre est un point d'entrée d'eau potentiel.

**Historique / cause.**

- L'historique attribue de nombreuses pannes en cascade à une infiltration initiale (joint, presse-étoupe, passage d'arbre)
- Cas emblématique : une simple **vis desserrée** a court-circuité l'autopilote d'un Sailbuoy précoce

**Impact.** Fiabilité électronique et flottabilité directement en jeu ; cause racine fréquente d'autres défaillances (voir [Domaine E](electronique.md)).

**Solutions :** [S1 - Coque](../solutions/s1-coque.md) · [S1b - Tortue à crête](../solutions/s1b-crete.md) · [S2 - Couplage magnétique](../solutions/s2-couplage.md) · [S9 - Étanchéité](../solutions/s9-etancheite.md)
