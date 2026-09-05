# Problématiques d'ingénierie (P1-P28)

## Avant-propos

L'arbre de défaillances interne, recoupé avec l'historique officiel, donne un **classement qualitatif** des causes d'échec (du plus au moins fréquent) :

1. Interception/capture par navires de pêche (9-10 cas)
2. Pannes logicielles/navigation (8-9 cas, surtout pour les lancements depuis la Manche)
3. Pannes mécaniques structurelles dont gouvernail (3-4 cas, souvent déclencheuses)

Ces catégories **se chevauchent** (un bug provoque une dérive, qui mène à un échouage, suivi d'un ramassage par un pêcheur). Les problèmes sont organisés **par domaine technique**, pas par fréquence brute.

## Tableau récapitulatif

| Domaine | Problèmes | Page |
|---|---|---|
| **A - Structure & coque** | P1 (survie coque), P2 (auto-redressement), P3 (ouvertures) | [Structure](structure.md) |
| **B - Propulsion & transmission** | P4 (avancer économe), P5 (joint d'arbre), P6 (protection hélice) | [Propulsion](propulsion.md) |
| **C - Direction & gouverne** | P7 (usure actionneur), P8 (redondance direction), P9 (louvoiement) | [Direction](direction.md) |
| **D - Énergie** | P10 (production redondante), P11 (stockage), P12 (gestion logicielle) | [Énergie](energie.md) |
| **E - Électronique & CEM** | P13 (étanchéité), P14 (corrosion/vibrations), P15 (CEM) | [Électronique](electronique.md) |
| **F - Logiciel & autonomie** | P16 (événement non prévu), P17 (failsafe), P18 (navigation), P19 (validation) | [Logiciel](logiciel.md) |
| **G - Communication** | P20 (perte télémétrie), P21 (réception données) | [Communication](communication.md) |
| **H - Sécurité & visibilité** | P22 (être vu), P23 (rester identifiable) | [Sécurité](securite.md) |
| **I - Menaces externes** | P24 (filets), P25 (Sargasses/fouling), P26 (faune) | [Menaces](menaces.md) |
| **J - Survie & fin de mission** | P27 (pas de perte silencieuse), P28 (flottabilité) | [Survie](survie.md) |

## Format de chaque fiche problème

Chaque problème est décrit selon trois axes :

- **Description** - en quoi consiste le problème
- **Cause / historique** - pourquoi ça arrive (données d'échec réels)
- **Impact** - conséquences si non résolu
