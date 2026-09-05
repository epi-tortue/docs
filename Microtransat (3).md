# **Plan de projet Bateau autonome motorisé pour le Microtransat**

### **Epi'tortue · classe non‑voile (motorisée) · route Ouest→Est (Terre‑Neuve → Irlande)**

*Document de travail v1 19 juin 2026\. Les valeurs chiffrées sont des cibles d'avant‑projet à affiner par l'équipe.*

## **Epi'tortue : Rien ne sert de courir, on finit toujours dans les filets.**

## ---

**Préambule comment lire ce document**

Ce plan croise deux sources :

1. **Le dossier interne de l'équipe** (rapport propulsion & fiabilité, rapport énergie, cahier des charges, arbre de défaillances). Ces documents synthétisent déjà les retours d'expérience des projets de référence SeaCharger, Peruagus (Université de Southampton), Sailbuoy SB Met, Solar Voyager, Wave Glider, AutoNaut ainsi que l'historique officiel des échecs du Microtransat.  
2. **Des recherches complémentaires en ligne** réalisées pour ce document, centrées sur ce que le dossier interne couvrait peu : les **retours d'expérience d'autres équipes et écoles** (ENSTA Bretagne, École Navale de Brest, UBC Sailbot, WPI, Cornell CUSail, KTH, Aberystwyth, Southampton), les **briques techniques logicielles** (ArduPilot Rover pour bateaux), les **normes et équipements** (AIS, certification PV, indices IP), et **l'état courant de la compétition** (éditions 2024‑2026).

La structure suit :   
**(1)** résumé du projet  
**(2)** problématiques d'ingénierie numérotées par domaine (description / cause issue des échecs / impact)  
**(3)** solutions sous forme de fiches techniques (principe / faisabilité / matériel / coût / avantages‑inconvénients‑risques / sources).   
Une **section 4** ajoute la matrice de correspondance problèmes↔solutions, le récapitulatif budgétaire, la priorisation et les jalons go/no‑go.  
Les problèmes sont numérotés **P1…P28**, les solutions **S1…S20**. Une même solution répond souvent à plusieurs problèmes : ces liens sont indiqués explicitement.

## 

## 

## 

## **Sommaire**

1. Résumé du projet  
2. Problématiques d'ingénierie identifiées (P1-P28)  
3. Solutions proposées fiches techniques (S1-S20)  
4. Synthèse & feuille de route (matrice, budget, priorisation, jalons, sources, réserves)

# ---

**1\. Résumé du projet**

## **1.1 Le défi et son contexte**

Le **Microtransat Challenge** est une course transatlantique pour bateaux autonomes de moins de 2,4 m de longueur hors‑tout, conçue en 2005 par Mark Neal (Aberystwyth University) et Yves Brière (ISAE), et tentée pour la première fois en 2010\. Deux **classes** coexistent : voile (vent seul) et **non‑voile** (toute propulsion, créée en 2015\) ; et deux **divisions** : *autonome* (aucune interaction humaine, seules des données publiques type météo/AIS peuvent être reçues) et *non‑habitée/uncrewed* (le cap peut être modifié à distance). Deux **routes** sont possibles : Ouest→Est (Amérique du Nord → Irlande, \~2 700 milles nautiques, favorisée par les vents et courants dominants) et Est→Ouest (Europe → Caraïbes, plus longue et exposée aux ouragans). Le règlement impose un report de position **au moins toutes les 6 heures**, une approche autonome d'**au moins 40 milles nautiques** avant la ligne de départ, et **disqualifie tout bateau silencieux plus de 10 jours consécutifs ou 15 jours cumulés**. La compétition reste active : des éditions ont eu lieu en 2024 et 2025, et une **édition 2026** est ouverte aux inscriptions sur microtransat.org.  
Le défi est d'une sélectivité extrême. Sur **plus de 30 tentatives** depuis 2010, **une seule a réussi** : *SB Met*, un Sailbuoy de la société norvégienne Offshore Sensing, arrivé au large de l'Irlande le 26 août 2018 après \~5 000 km en 79 jours en classe **voile**, division non‑habitée. **Aucun bateau motorisé n'a jamais terminé.** La classe non‑voile, la division autonome et la route Est→Ouest restent toutes à conquérir. C'est à la fois une opportunité (le terrain est vierge) et un avertissement (personne n'a de recette motorisée éprouvée, hormis SeaCharger qui a traversé le Pacifique pas l'Atlantique).

## **1.2 Objectif du projet**

Le projet vise à **concevoir, construire et engager un bateau entièrement autonome, à propulsion électrique, capable de traverser l'Atlantique Nord** dans la classe motorisée du Microtransat. L'ordre de priorité est **strict et non négociable** :

**1\. Fiabilité** (survivre des semaines à des mois sans assistance)  
**2\. Économie d'énergie** → *et surtout pas la vitesse.*  
Ce classement est la conséquence directe des données d'échec : presque aucun bateau ne meurt « trop lent » ; ils meurent d'une panne, d'un enchevêtrement, d'une perte de liaison ou d'un échouage. L'objectif réaliste d'une première campagne n'est donc **pas** de gagner, mais de **construire un engin qui ne disparaît jamais en silence**, qui progresse lentement et régulièrement, et dont chaque échec reste localisable et instructif pour la promotion suivante.

## **1.3 État d'avancement : un avant‑projet**

Il faut être lucide sur le point de départ : **le bateau n'existe pas encore**. Le projet est au stade **avant‑projet / page blanche**. Les seuls livrables actuels sont les **documents d'analyse** (le présent plan en fait partie), qui constituent une base de connaissances solide mais ne remplacent ni un prototype, ni des heures de banc, ni un *soak test* en conditions réelles. Le premier jalon physique une carène et une chaîne de propulsion fonctionnelles testées en bassin reste entièrement à franchir.  
Cette situation est **normale et saine** pour un projet pluriannuel. Toutes les équipes de référence ont commencé ainsi : l'ENSTA Bretagne a construit *Breizh Spirit I* comme simple **plateforme de test** avant d'en dériver deux bateaux (un de recherche, un pour la traversée) ; l'IFREMER/ENSTA a fait évoluer *VAIMOS* sur des sorties de plus en plus longues (\>100 km, puis \>350 km) dans la rade de Brest avant toute ambition océanique. Le bon réflexe n'est pas de viser l'Atlantique d'emblée, mais de **gravir des marches** (voir §1.4 et fiche S20).

## **1.4 Enjeux**

**Enjeux techniques.** Le bateau doit fonctionner **seul pendant 2,5 à 4 mois** dans l'un des milieux les plus hostiles maritimement au monde (Atlantique Nord), sans aucune maintenance. 

Les trois familles de risque qui dominent l'historique sont, dans l'ordre : 

**(a)** les défaillances **logicielles / de comportement de repli** (l'analyse Peruagus attribue 18 % de la probabilité d'échec prédite à l'incapacité du code à gérer un événement non prévu) ; 

**(b)** les **dangers externes d'origine humaine** (capture par bateaux de pêche, enchevêtrement dans des filets, collision)

**(c)** les **pannes mécaniques d'usure**, dont la **gouverne** est le tueur n°1 récurrent (SeaCharger est mort deux fois sur une perte de gouvernail/hélice). S'y ajoutent l'étanchéité, l'énergie en jours sans soleil, le biofouling et les Sargasses. **Le logiciel est à la fois le risque n°1 et le terrain d'excellence de l'équipe** c'est l'occasion de transformer la faiblesse historique du domaine en avantage compétitif, à condition de ne jamais tomber dans l'excès de confiance.

**Enjeux humains.** Une équipe de ce type est par nature **pluridisciplinaire et tournante**. Les équipes SailBot qui durent (WPI 5 titres internationaux ; UBC Sailbot ; Cornell CUSail, \>30 membres, 13 filières) sont explicitement composées de membres en **mécanique, génie naval, électronique, électrotechnique et logiciel**. L'équipe sera **forte en logiciel/robotique mais faible en naval/mécanique**. 

Deux conséquences : il faudra **recruter ou se former** sur l'architecture navale, la stratification composite et l'électrotechnique de puissance (ou nouer un partenariat voir ci‑dessous) ; et il faudra 

- **documenter sans relâche** pour assurer la transmission entre promotions, le projet dépassant largement la durée d'un cursus (les équipes nord‑américaines insistent toutes sur la documentation comme condition de survie de l'équipe).   
- Le financement (sponsors, école, prix l'ENSTA Bretagne a réinvesti les 10 000 € du Trophée Poséidon DCNS dans la version suivante de son robot) et l'animation de la communauté sont des enjeux à part entière.

**Piste forte : un partenariat académique.** L'**ENSTA Bretagne** (laboratoire Lab‑STICC, équipe robotique de Luc Jaulin / Fabrice Le Bars) est la référence française du domaine et a explicitement conçu une architecture électronique « facile à dupliquer et à modifier » sur base Arduino. **Yves Brière (ISAE‑SUPAERO)** est co‑fondateur du défi. 

L'**École Navale** de Brest apporte la compétence mécanique/hydrodynamique. Une école d'informatique gagnerait beaucoup à se rapprocher de ces acteurs pour combler son déficit naval, plutôt que de tout réapprendre seule.

**Enjeux calendaires.** Le projet est intrinsèquement **pluriannuel**. La traversée elle‑même dure des mois ; la construction et la **validation** en durent bien davantage. Peruagus a fait tourner son moteur **plus de 3 000 heures** au banc avant lancement ; un servo de barre doit encaisser **2 à 3 millions de cycles**. La **fenêtre de lancement** est contrainte : pour la route Ouest→Est, l'été (la fenêtre de SB Met, départ début juin) est le bon créneau. Enfin, **les règles sont révisées chaque décembre** : vérifier impérativement le règlement de l'année, les lignes de départ/arrivée et la procédure d'inscription avant tout engagement de conception.

## **1.5 Parti pris d'architecture (rappel des choix déjà actés par l'équipe)**

Le cahier des charges interne a déjà tranché plusieurs grands choix, que ce plan reprend et étaye :

* **Carène** mono‑coque élancée, **auto‑redressante**, en **mousse \+ fibre de verre/époxy** (impression 3D réservée aux moules, pièces et fittings jamais à la coque porteuse).  
* **Propulsion** : socle **hélice solaire‑électrique type SeaCharger** moteur brushless bas‑Kv \+ réduction, entraînement par **couplage magnétique** dans un pod immergé (aucun joint tournant). Couche expérimentale optionnelle (ailerons à vagues) validée séparément, jamais sur le chemin critique.  
* **Énergie** : panneaux flexibles \~100-200 W, batterie **LiFePO4**, MPPT par circuit, **deux circuits solaire+batterie indépendants**, gestion de charge avec délestage et passage en dérive si batterie basse.  
* **Direction** : actionneur robuste dimensionné « millions de cycles », **redondance** (2ᵉ gouvernail et/ou poussée différentielle), failsafe « gouvernail mort » → dérive contrôlée.  
* **Autonomie logicielle** : machine à états avec modes dégradés explicites, **watchdog matériel**, codage défensif, validation par **SITL \+ injection de fautes**, boîte noire.  
* **Communication** : liaison **satellite Iridium** (RockBLOCK) ; soin de la **CEM** (séparation des antennes).  
* **Sécurité** : **AIS classe B**, réflecteur radar, feu de navigation, marquage hi‑vis multilingue.  
* **Survie** : **balise totalement indépendante** (MCU, batterie, GPS, liaison propres) ; flottabilité positive par âme en mousse.  
* **Cadre** : LOA \< 2,4 m ; **taille à trancher** (1 m initial vs \~1,5-2 m) ; route **Ouest→Est** ; division (autonome vs non‑habitée) à confirmer.

# **2\. Problématiques d'ingénierie identifiées**

*Avant‑propos.* L'arbre de défaillances interne, recoupé avec l'historique officiel, donne un **classement qualitatif** des causes d'échec (du plus au moins fréquent, sur les tentatives documentées) : interception/capture par navires de pêche (9‑10), pannes logicielles/navigation (8‑9, surtout pour les lancements depuis la Manche), pannes mécaniques structurelles dont gouvernail/voile (3‑4, souvent déclencheuses). Ces catégories **se chevauchent** (un bug provoque une dérive, qui mène à un échouage, suivi d'un ramassage par un pêcheur) et leur somme dépasse le nombre de tentatives. Le classement dépend aussi du **design** : un engin motorisé, auto‑redressant, lancé au large déplace l'ordre (le logiciel et la barre remontent, l'échouage chute). Les problèmes ci‑dessous sont donc organisés **par domaine technique**, pas par fréquence brute.

## **Domaine A:  Structure, coque & tenue à la mer**

**P1 Survie de la coque sur plusieurs mois (UV, sel, fatigue, impacts).**

La coque doit rester étanche et structurellement saine pendant 80 à 185 jours d'exposition continue : rayonnement UV, eau salée, cycles thermiques, sollicitations cycliques de la houle, chocs avec débris flottants ou animaux. 

L'avarie de coque/pont survient surtout en tempête (cas *That'll Do* 2016 : coque inondée, mât tordu, quille et gouvernail arrachés). Les coques imprimées en 3D « pleines » sont fragiles sur la durée (faiblesse inter‑couches, porosité, dégradation UV/sel). SeaCharger a subi des entailles attribuées à des morsures de requin ; des planeurs sous‑marins ont retrouvé une dent de requin fichée dans la coque.

Une voie d'eau ou une rupture structurelle est généralement **fatale et irréversible** : c'est la fin de mission, souvent sans récupération.

**P2 Auto‑redressement et stabilité après chavirage.**

Le bateau **sera** couché (knockdown) par la houle et le vent. Il doit se redresser seul, y compris partiellement endommagé ou envahi. 

L'absence d'auto‑redressement transforme un simple knockdown en perte définitive. À l'inverse, les engins qui durent l'intègrent par conception (AutoNaut « a chaviré et s'est auto‑redressé en conditions opérationnelles réelles » ; Sailbuoy et DataXplorer insistent sur ce point). Peruagus a utilisé une quille NACA lestée de \~16 kg de plomb plus une superstructure asymétrique. 

Sans auto‑redressement garanti, un seul gros coup de mer suffit à terminer la campagne. Avec, le bateau encaisse et repart.

**P3 Minimiser et fiabiliser les ouvertures de coque.**

Chaque trappe, passage de câble ou traversée d'arbre est un point d'entrée d'eau potentiel. L

L'historique attribue de nombreuses pannes en cascade à une infiltration initiale (joint, presse‑étoupe, passage d'arbre). Un cas emblématique : une simple **vis desserrée** a court‑circuité l'autopilote d'un Sailbuoy précoce. 

Fiabilité électronique et flottabilité directement en jeu ; cause racine fréquente d'autres défaillances (voir Domaine E).

## **Domaine B:  Propulsion & transmission**

**P4 Avancer de façon fiable et économe, très en dessous de la vitesse de coque.** 

Sur une carène à déplacement, la « vitesse de coque » vaut ≈ 2,43 × √(longueur de flottaison en m) : \~2,4 nœuds pour 1 m de flottaison, \~3,4 nœuds pour 2 m. Pousser au‑delà coûte une puissance disproportionnée (résistance de vagues). Une traversée optimisée doit donc croiser **bien en dessous**, là où seule la traînée visqueuse compte. 

Ce n'est pas un échec observé mais une **contrainte de conception** : les données réelles montrent des besoins minuscules (Peruagus \~48 W mesurés à 1,5 nœud sur 2,2 m ; le bateau solaire 2025 de McMillan \~16 W de propulsion à 1,5 m/s, jusqu'à 25 W à 1,75 m/s par beau temps). Mal dimensionner (moteur trop rapide, hélice mal adaptée) gaspille l'énergie rare. 

Surconsommation → moins d'autonomie nocturne et par temps couvert → arrêts plus fréquents → mission plus longue → plus d'exposition aux dangers.

**P5 Éliminer le joint d'arbre tournant (point de fuite classique).** 

Un arbre d'hélice qui traverse la coque exige un joint dynamique, historiquement l'un des composants les plus sujets aux fuites et à l'usure. 

C'est le raisonnement qui sous‑tend les pompes industrielles « sans joint » à entraînement magnétique. SeaCharger a gardé son moteur « parfaitement au sec » pendant 155 jours précisément en supprimant ce joint via un couplage magnétique.

Un joint d'arbre qui fuit noie le moteur et l'électronique → perte. C'est un point de défaillance qu'on peut **supprimer par conception**.

**P6 Protéger l'hélice de l'enchevêtrement et de la casse.** 

L'hélice est exposée aux lignes de pêche, cordages, algues et chocs. 

*Solar Voyager* pourtant robuste (5,5 m alu, 280 W, 2,4 kWh) a échoué après quelques centaines de milles parce que son **hélice s'est prise dans des engins de pêche**, prouvant que l'évitement des dangers prime sur tout le reste. SeaCharger a fini avec des **pales d'hélice cassées**. Le biofouling et les Sargasses encrassent et freinent l'hélice. 

Hélice bloquée \= propulsion perdue ; au pire, le bateau entier est happé par le filet et disparaît.

## **Domaine C:  Direction & gouverne *(le tueur mécanique n°1)***

**P7 Usure / panne de l'actionneur de barre sur des millions de cycles.**   
La barre corrige le cap en permanence pendant des mois. L'actionneur doit encaisser un nombre de cycles colossal en milieu salin. 

C'est **la** panne mécanique récurrente. SeaCharger : « après 155 jours en mer, le gouvernail a cessé de répondre », \~300 milles avant la Nouvelle‑Zélande ; McMillan anticipait « 2 à 3 millions de cycles » pour le servo. *Scout/GoTransat* a échoué sur un **contrôleur de servo de barre grillé**. Un servo coreless hobby tient typiquement **1 000-3 000 h** marginal pour 80‑185 jours de barre continue. L'analyse Peruagus cite explicitement « servos de gouvernail défaillants … et perte totale du gouvernail » comme causes majeures des petits engins océaniques, ce qui a justifié une **double redondance de barre**. 

Sans barre, le bateau ne tient plus le cap → dérive, cercles, échouage. Historiquement **fatal**.

**P8 Absence de redondance de direction / mode dégradé.** 

Une barre unique est un point de défaillance unique. 

SeaCharger reconnaissait n'avoir « aucune redondance sur les autres composants, surtout pour limiter les coûts » faiblesse assumée. À l'inverse, *Solar Voyager* et Peruagus utilisaient **deux hélices** pour ne pas tout perdre sur une avarie, et Peruagus **deux gouvernails**. 

En l'absence de plan B (2ᵉ gouvernail ou poussée différentielle), une seule avarie de barre termine la mission.

**P9 Louvoiement (« weaving ») et instabilité de cap.**

Un asservissement de barre mal réglé fait osciller le bateau de part et d'autre de sa route au lieu de la suivre proprement gaspillage d'énergie et usure accrue de l'actionneur. 

C'est un problème **bien documenté** des pilotes de type rover : la documentation ArduPilot Rover lui consacre une section entière (réglage de NAVL1\_DAMPING, WP\_OVERSHOOT, et pour la poussée différentielle PIVOT\_TURN\_ANGLE). Plusieurs entrées Microtransat ont tourné en cercle ou louvoyé (*SeaLeon* 2018, *OpenTransat* 2019, *Breizh Tigresse* 2015). 

Consommation et usure accrues ; au pire, blocage en cercle (perte de progression, disqualification à terme).

## **Domaine D: Énergie**

**P10 Production électrique suffisante et redondante en jours sans soleil.** 

Le solaire est la source primaire mais **fortement variable** : nuages, embruns, salissure, nuit. Il faut produire assez pour l'électronique vitale **en toutes circonstances**, et idéalement pour avancer. 

Le déséquilibre du bilan énergétique sur jours sans soleil est une cause d'échec (*OpenTransat* 2019 : messages rares « possiblement dus à des batteries défaillantes ou à un manque de soleil »). La sortie réelle des panneaux est très inférieure au pic : le panneau Sunbeam 126 W du bateau 2025 donnait « plutôt 100 W » réels. SeaCharger n'avait que **2 panneaux pour redondance** (et rien d'autre redondé).

Si la production tombe sous la consommation vitale plusieurs jours, l'électronique s'éteint → perte de liaison → disqualification puis perte.

**P11 Stockage : chimie, froid, et redondance.** 

La batterie doit offrir de nombreux cycles, une sécurité intrinsèque, et tolérer le froid de l'Atlantique Nord (eau/air 95 % à 0 °C, \~88 % à −10 °C, \~79 % à −20 °C, réversible), mais c'est **charger** à froid qui détruit la cellule. 

Une chimie inadaptée ou une charge à froid mal verrouillée dégrade ou tue le banc → panne d'énergie → perte.

**P12 Gestion logicielle de l'énergie.**

Il faut arbitrer en continu entre propulsion, calcul, communication et balise selon l'état de charge et l'ensoleillement. 

McMillan, qui a pourtant réussi 2 traversées Pacifique (dont 13 322 km en 2025), désigne lui‑même **la gestion logicielle de l'énergie** comme son maillon faible tous les sous‑systèmes matériels ayant parfaitement tenu. « Il n'y a pas tout à fait assez de batterie pour avancer plein pot toute la nuit » : il faut donc réduire le throttle, voire couper le moteur la nuit.

Une mauvaise priorisation peut soit vider la batterie (perte de l'électronique vitale), soit gaspiller de l'énergie disponible (progression sous‑optimale).

## **Domaine E:  Électronique embarquée, étanchéité & CEM**

**P13 Étanchéité du boîtier électronique sur la durée.**  
L'électronique doit rester sèche malgré l'immersion répétée du pont, la pression, les cycles thermiques. 

« C'est là que les projets de fab‑lab échouent habituellement. » Voie d'eau par joint/presse‑étoupe, infiltration par les passages d'arbre/servo. Le modem **RockBLOCK 9602/9603 n'est pas étanche** (préférer une version durcie/Plus ou un potting soigné).  
Court‑circuit, corrosion, faux contacts → pannes en cascade ; cause racine fréquente d'autres défaillances.

**P14 Corrosion et tenue aux vibrations.** 

L'eau salée corrode connecteurs et fixations ; les vibrations desserrent et fatiguent. 

Corrosion des connecteurs (oxydation, faux contacts intermittents), accastillage/fixations rompus, et l'archétype de la **vis desserrée** qui court‑circuite. Les couplages galvaniques mal maîtrisés accélèrent la corrosion.

Pannes intermittentes très difficiles à diagnostiquer à distance ; ruptures mécaniques.

**P15 Compatibilité électromagnétique (CEM) entre antennes et électronique.** 

GPS, liaison satellite, AIS, éventuellement LoRa/GSM, plus les hacheurs de puissance (ESC, MPPT) cohabitent dans un volume minuscule.

Leçon directe d'autres projets (*DeepPlankter*) : des antennes mal séparées se brouillent mutuellement. Les hacheurs polluent le bus et peuvent perturber le GPS/compas. La corruption de carte SD sous alimentation instable est un problème connu d'ArduPilot/Pixhawk.

Perte de position, télémétrie dégradée, dysfonctionnement de l'autopilote.

## **Domaine F Logiciel, autonomie & navigation**

**P16 Incapacité du logiciel à gérer un événement non prévu.** 

Le code doit affronter des mois d'aléas que personne n'a anticipés : capteur qui ment, météo extrême, état mécanique dégradé, combinaisons rares.

**Le risque n°1 prédit.** L'analyse Peruagus (plus de 200 événements identifiés) attribue « la plus grande contribution à l'échec (18 %) … à l'incapacité du Pixhawk (et du code) à gérer un événement hors fonctionnement normal ». 

Corroboré par des cas réels : *ABoat Time* 2015 (bug logique de cap → droit sur la Nouvelle‑Écosse) ; *Endeavour* 2020 (condition « sud jusqu'à 4°O » jamais atteinte, arrêt à 3,5°O → échouage à Jersey) ; *Pinta* 2010 (« l'ordinateur principal aurait défailli », bateau jamais retrouvé). 

Blocage, dérive, route erronée → toutes les conséquences en cascade (échouage, capture, perte). Potentiellement **la** cause d'échec dominante d'un engin moderne bien étanche.

**P17 Failsafe dangereux, bugs temporels et figeage du calculateur.** 

Les modes de repli doivent être **sûrs**, et le système doit survivre 100+ jours sans dérive temporelle ni saturation. 

L'erreur fatale de référence : *SB Wave* (2017) avait, après une panne d'antenne satellite, un failsafe qui **tentait de revenir au point de départ** il a parcouru \~4 500 km en 2 mois puis a été ramassé par un pêcheur à mi‑Atlantique. Bugs temporels longue durée : débordement de millis(), saturation des logs, usure de la flash. Figeage du calculateur sans redémarrage (absence de watchdog). 

Un failsafe mal conçu peut activement détruire une mission par ailleurs réussie ; un overflow non audité peut figer le bateau après des semaines.

**P18 Navigation : tenue de cap, perte de capteurs, données corrompues.** 

Suivre une route par waypoints en s'appuyant sur GPS, compas/magnétomètre et IMU, dont chacun peut défaillir. 

Panne/dérive de compas, magnétomètre, IMU ; perte de lock GPS ou données erronées. Les robots voiliers de l'ENSTA ont montré qu'on peut **se passer de capteur de vent** sans réelle difficulté utile pour un motorisé qui n'en dépend pas. Le « weaving » (P9) est aussi un problème de navigation/asservissement.

Cap dévié, route fausse, sur‑consommation ; au pire, blocage.

**P19 Validation insuffisante (le système n'a jamais été éprouvé sur la durée).** 

Un système non testé en conditions longues **échouera** en mer. 

Plusieurs entrées ont été lancées sans tests convaincants (l'ENSTA note a posteriori que « des tests probants auraient sans doute été nécessaires avant de lancer le robot »). À l'inverse, **SB Met avait passé des mois en mer du Nord** avant de réussir, et Peruagus a fait tourner son moteur 3 000+ h. La règle d'ingénierie : prévoir 2 à 3× la puissance théorique, tester chaque composant via un **processus de validation en 9 étapes** (méthode Southampton/MDPI), minimiser le nombre de pièces. 

C'est la cause racine « invisible » de la plupart des autres échecs.

## **Domaine G Communication & télémétrie**

**P20 Perte de télémétrie → disqualification puis perte.** 

Le bateau doit émettre sa position ≥ toutes les 6 h ; un silence de \>10 jours consécutifs (ou \>15 cumulés) entraîne la disqualification. 

**Cause majeure des « perdus ».** Nombreux cas : *Pinta* 2010, *OpenTransat* 2016 (silence le 7 octobre, disqualifié le 17, jamais retrouvé), *Gortobot V2* 2016 (silence le 24 octobre, retrouvé aux Açores en juillet 2017), *That'll Do Two* 2018, *EC Crossing* 2019, *Brave Puffin* 2020, *Bearly Assailable* 2020\. Causes sous‑jacentes : panne/avarie d'antenne satellite, modem noyé, alimentation coupée.

Sans liaison, on ne sait plus où est le bateau ni pourquoi il s'est arrêté → disqualification, perte, et **aucun retour d'expérience**.

**P21 Réception fiable des données publiques (météo, AIS) pour le re‑routage.** 

En division autonome, le bateau peut **recevoir** des données publiques (météo, AIS) mais aucune commande humaine. Le re‑routage météo et l'évitement reposent sur cette réception. 

Liaison intermittente (*Breizh Spirit DCNS* 2012, SPOT « très intermittent »). La frontière entre « donnée publique reçue » (autorisée en autonome) et « commande » (interdite en autonome) doit être **claire dans l'architecture** pour ne pas se disqualifier soi‑même. 

Sans données à jour, impossible d'éviter dynamiquement tempêtes, rails de navigation et zones de pêche.

## 

## 

## **Domaine H Sécurité, visibilité & évitement de collision**

**P22 Être vu des navires (ne pas se faire écraser).** 

Un engin de \<2,4 m est quasi invisible, de jour comme de nuit, pour un cargo ; la densité de trafic en Atlantique NE est élevée. 

*That'll Do* 2016 portait des **traces de peinture rouge** suggérant une collision. Le règlement recommande (sans l'imposer) feu visible à 2 nm, conformité COLREGs, réflecteur radar et panneaux voyants. 

Une collision avec un navire est en général fatale et imprévisible.

**P23 Ne pas se faire ramasser par curiosité ; rester identifiable.** 

Un objet flottant non identifié est récupéré « par bonne intention » ou par curiosité. *Causes identifiées.* La cause d'échec **la plus citée par les organisateurs** est la récupération par des navires (souvent de pêche) : *ABoat Time*, *Trawler Bait*, *Phil's Boat*, *Snoopy Sloop 11*, *Breizh Spirit* 2011, *Erwan 1* 2013, SeaCharger (par le *Sofrana Tourville*). 

Fin de mission, même bateau intact et fonctionnel.

## **Domaine I Menaces externes : enchevêtrement, fouling, faune**

**P24 Enchevêtrement dans filets et cordages.** 

Deux ennemis **de nature opposée** : les filets actifs (cartographiables, évitables) et les **filets fantômes** (non cartographiables, à tolérer). L'objectif est « quasi sûr », pas 100 %.

Les organisateurs résument : les bateaux finissent « pris dans des filets de pêche, récupérés par des navires, ou perdus ». *ABoat Time* (2014) pris par un chalutier à coquilles ; *Solar Voyager* hélice happée. 

L'enchevêtrement peut **faire disparaître le bateau** entier pas seulement le ralentir.

**P25 Sargasses et biofouling.** 

La salissure marine (algues, coquillages) freine progressivement le bateau sur des mois ; la **mer des Sargasses** et la ceinture atlantique de sargasses accrochent quilles, gouvernails et hélices. 

Le biofouling a visiblement ralenti SeaCharger sur des semaines et limite même les Wave Gliders à « quelques mois ». « Le plus gros problème vient des algues qui s'accrochent aux gouvernails à safran et aux quilles à bulbe et créent de la traînée. » Peruagus a délibérément **contourné** la mer des Sargasses. 

Perte de vitesse, vibrations, perte de gouverne, traînée → mission allongée, donc plus exposée ; au pire, gouverne bloquée.  
**P26 Faune marine (mineur mais réel).**

Morsures de requin, interactions avec des baleines. 

SeaCharger : entailles dans la coque ; dent de requin retrouvée dans des planeurs sous‑marins. 

Généralement non fatal, mais peut amorcer une voie d'eau (lien avec P1).

## **Domaine J Survie & fin de mission**

**P27 Aucun scénario ne doit aboutir à une perte silencieuse.** 

Description. Même un échec doit rester **localisable et instructif** : un bateau bloqué doit continuer d'émettre sa position. 

Trop d'entrées ont **simplement disparu** (jamais retrouvées). Une panne de l'autopilote ou du circuit principal ne doit pas entraîner la perte de la fonction « émettre où je suis ».

Sans balise indépendante, chaque panne majeure \= bateau perdu **et** retour d'expérience perdu le pire résultat pour une équipe qui apprend.

**P28 Flottabilité positive garantie.** 

Le bateau doit rester à flot même envahi ou endommagé. 

Une flottabilité négative transforme toute voie d'eau en naufrage. Les engins qui durent ont une **âme en mousse** assurant la flottabilité de réserve. 

Conditionne la survie après avarie et la récupérabilité (donc le retour d'expérience).

# **3\. Solutions proposées fiches techniques**

*Chaque fiche indique les problèmes traités (P‑xx), le principe, la faisabilité pour une petite équipe informatique, le matériel, un coût estimatif (en euros, indicatif à confirmer), les avantages/inconvénients/risques, et des exemples/sources. Les solutions transverses (S18, S19, S20) répondent à plusieurs problèmes à la fois et conditionnent la réussite globale.*

## 

## 

## 

## **S1 Carène mono‑coque élancée, auto‑redressante, en mousse \+ stratifié verre/époxy**

**Répond à : P1 (survie coque), P2 (auto‑redressement), P3 (ouvertures), et soutient P28 (flottabilité).**

**Principe :**   
Une carène à **déplacement** longue et fine (rapport longueur/largeur élevé) minimise la traînée à basse vitesse et se prête à l'auto‑redressement. La structure retenue est l'**âme en mousse rigide** (PIR/Celotex ou mousse PU haute densité) **stratifiée de fibre de verre/époxy** : durable des mois en mer, réparable, et surtout **à flottabilité positive intrinsèque** (la mousse flotte même coque percée). L'auto‑redressement est obtenu par un **bulbe lesté bas** (quille courte ou skeg lesté) qui place le centre de gravité très en dessous du centre de carène : couché à 90°+, le bateau revient seul. Une **seule trappe scellée** (double joint torique) et des **passages de câbles au mastic** plutôt que des connecteurs traversants réduisent les points d'entrée d'eau (P3).

**Faisabilité.** 

C'est le **point dur pour une école d'informatique** : la stratification composite et l'architecture navale ne s'improvisent pas. 

Trois options, par ordre de robustesse :   
**(a)** se former et fabriquer un **plug** (forme mâle) en mousse découpée au fil chaud/CNC du fab‑lab, puis mouler/stratifier dessus ;   
**(b)** sous‑traiter ou co‑réaliser la coque avec un partenaire (École Navale, club nautique, artisan composite, ou ENSTA Bretagne) ;   
**(c)** partir d'une **coque de voilier RC existante** de taille proche pour le tout premier prototype de validation logicielle, avant de fabriquer la coque définitive. Le fab‑lab sert pour le **plug, les fittings, le pod et les pièces** **jamais pour la coque porteuse imprimée pleine**, trop fragile sur plusieurs mois.

**Matériel / composants.** 

Mousse rigide (panneaux PIR ou blocs PU), tissu de verre (E‑glass), résine époxy \+ durcisseur, gelcoat ou peinture polyuréthane UV, plomb de lest (ordre de grandeur : \~16 kg sur 2,2 m chez Peruagus, à recalculer selon la taille), consommables (pinceaux, ponçage, vide éventuel). Outillage : fil chaud / CNC mousse du fab‑lab.

**Coût estimatif.** Matériaux coque **\~100-300 €** (hors main‑d'œuvre, qui est le vrai coût pour une équipe non formée). Plomb de lest **\~30-80 €**.

**Avantages / inconvénients / risques.** 

*Avantages* : flottabilité positive « gratuite », réparable, éprouvé (SeaCharger, Peruagus). 

*Inconvénients* : exige une compétence composite que l'équipe n'a pas initialement ; chronophage. 

*Risques* : stratification mal faite (porosité, délaminage à terme) ; mauvais calcul de stabilité (auto‑redressement non garanti à **vérifier par essai de chavirage** en bassin). Mitiger via partenariat et test de redressement réel.

**Exemples & sources.** SeaCharger (2,3 m, \~22,7 kg, mousse/fibre) et le bateau solaire 2025 de Damon McMillan (2,6 m, 28 kg) ; Peruagus (Université de Southampton, quille NACA lestée \+ superstructure asymétrique, *ceur‑ws.org/Vol‑2331/paper2.pdf*) ; ENSTA Bretagne *Breizh Spirit* (plateforme de test puis bateaux dérivés, *ensta‑bretagne.fr*) ; CU Sail (Cornell) a fabriqué une coque **carbone** pour gagner en légèreté/durabilité (*cusail.com*).

## **S2 Transmission par couplage magnétique dans un pod immergé**

**Répond à : P5 (joint d'arbre supprimé) et, point clé, aussi à l'arbre de gouvernail (P3, P7) et à P14 (corrosion/étanchéité). C'est la décision de fiabilité au plus fort effet de levier de tout le projet.**

**Principe.** Le moteur (et idéalement l'actionneur de barre) transmet son couple à travers une **paroi pleine et étanche** par couplage de deux jeux d'aimants néodyme : le moteur reste **au sec**, l'hélice tourne dehors, **aucun joint dynamique tournant** ne traverse la coque. C'est le principe des pompes industrielles « sans joint », réputées pour leur fiabilité. Appliqué à l'arbre de gouvernail, le même principe **supprime aussi** la traversée de coque la plus exposée du système de direction.

**Faisabilité.** **Élevée, et idéale pour un fab‑lab.** Des amateurs en construisent avec des couronnes d'aimants néodyme ; K\&J Magnetics et la communauté Model Boats documentent des montages DIY. Le couple transmissible dépend du nombre/taille des aimants et de l'épaisseur de paroi à dimensionner et **valider au banc**. Une option *turnkey* existe (Blue Trail Engineering, moteurs/propulseurs à couplage magnétique « conçus pour des mois de fonctionnement continu jusqu'à 300 m »).

**Matériel / composants.** Aimants néodyme (couronnes ou cylindres), paroi de séparation amagnétique (résine/POM/inox 316), roulements étanches côté hélice, logement imprimé 3D (pod). Pour la version commerciale : Blue Trail MTR‑2000 ou propulseur 100 W à couplage magnétique (moteur Maxon).

**Coût estimatif.** DIY : aimants/couplage **\~30-60 €** \+ impression du pod. Commercial : **plusieurs centaines d'euros** par unité (à confirmer auprès du fournisseur).

**Avantages / inconvénients / risques.** 

*Avantages* : supprime **par conception** le point de fuite n°1 ; éprouvé 155 jours/\~12 000 km sur SeaCharger (le moteur est resté sec, c'est le **gouvernail** qui a lâché d'où l'intérêt d'appliquer aussi le couplage à la barre). 

*Inconvénients* : limite de couple ; décrochage possible en surcharge (l'hélice happée par un filet peut faire « patiner » le couplage ce qui est aussi une **sécurité**). 

*Risques* : sous‑dimensionnement (perte de couple), corrosion des aimants si non protégés. Mitiger par test de couple au banc et enrobage des aimants.

**Exemples & sources.** SeaCharger (moteur « parfaitement au sec » via couplage magnétique) ; Blue Trail Engineering (unités ASV‑grade) ; documentation DIY communautaire (K\&J Magnetics, Model Boats). *Alternative sans aucun joint* : le **Blue Robotics T200** (moteur noyé, « élimine le besoin de joints d'arbre, couplages magnétiques et compartiments à air/huile », testé 300 h en continu, \~200 €) mais il est optimisé pour la **poussée**, pas le rendement à basse vitesse, donc à faire tourner **très bridé** (voir S3, benchmark de bascule).

## **S3 Motorisation brushless bas‑Kv \+ réduction, dimensionnée pour la croisière lente**

**Répond à : P4 (avancer fiable et économe sous la vitesse de coque).**

**Principe :** 

Un moteur **brushless à faible Kv** (peu de tr/min par volt) entraînant, **via une réduction**, une **hélice multipales tournant lentement** maximise le rendement propulsif à basse vitesse. On vise une croisière **1-2 nœuds** où la résistance de vagues est négligeable. La consommation cible se situe entre quelques watts et \~25 W selon la taille et l'état de mer.

**Faisabilité.** Élevée : ce sont des composants de modélisme/robotique bien maîtrisés. Le **choix de l'hélice** (pas, diamètre, nombre de pales) est le point technique ; on peut imprimer des prototypes puis passer au laiton, et mesurer la poussée/consommation au banc (et idéalement en bassin de traction si accès via partenaire). Piloter le moteur via l'autopilote (ESC en PWM standard) est trivial sous ArduPilot.

**Matériel / composants.** Moteur brushless outrunner bas‑Kv (type Turnigy/aircraft), ESC marin ou potté, réduction par courroie GT2 (\~4:1, comme SeaCharger) ou directe si moteur dédié, hélice 3-5 pales (série Wageningen B comme Peruagus), arbre \+ pod (couple avec S2). 

**Prévoir une chaîne de propulsion de rechange complète** à bord ou en stock.  
**Coût estimatif.** Moteur \+ ESC **\~40-120 €** ; hélice **\~20-40 €** ; réduction/courroie **\~10-30 €**. Option *turnkey* ASV‑grade (Blue Trail) : plusieurs centaines d'euros.  
**Avantages / inconvénients / risques.** 

*Avantages* : rendement élevé à basse vitesse, peu cher, éprouvé.   
*Inconvénients* : la courroie est une pièce d'usure (le direct‑drive l'évite mais exige un moteur bas‑Kv dédié).   
*Risques* : hélice mal adaptée (sur‑consommation) ; ESC noyé. Mitiger par mesures au banc et potting de l'ESC.

**Exemples & sources.** Peruagus (Turnigy DST 700 Kv, réduction 4,4:1, hélices 5 pales Wageningen, bassin de Southampton) ; SeaCharger (moteur d'avion RC \+ réduction GT2 4:1). *Benchmark de bascule* : si les tests de banc montrent qu'un couplage magnétique DIY ne tient pas \>2 000 h, basculer sur le T200 (sans joint) et accepter la pénalité de rendement.

## **S4 Protection d'hélice : tuyère, coupe‑fil et géométrie chasse‑algues**

**Répond à : P6 (hélice protégée), et soutient P24 (filets) et P25 (Sargasses).**

**Principe.** Trois lignes de défense complémentaires :   
**(1)** une **tuyère/shroud** autour de l'hélice qui repousse cordages et débris ;   
**(2)** des **coupe‑fil** (line cutters) sur l'arbre qui tranchent un filin qui s'enroule ;   
**(3)** une **géométrie chasse‑algues** (bords d'attaque inclinés/fléchés) sur appendices et entrée de pod pour faire glisser les Sargasses au lieu de les accrocher. 

À considérer en R\&D : une **géométrie à rotor annulaire/sans moyeu** (rim‑driven), dont le centre ouvert laisse passer un filin résistante au fouling mais ambitieuse à fabriquer (réservée à une seconde unité/banc d'essai).

**Faisabilité.** Tuyère et déflecteurs : faciles à imprimer/stratifier au fab‑lab. Coupe‑fil : pièces simples à usiner ou disponibles en accastillage. Rotor annulaire DIY : risque de fabrication élevé **ne pas mettre sur le chemin critique**.

**Matériel / composants.** Tuyère imprimée/stratifiée, lames coupe‑fil inox, conception des bords d'attaque (CAO). Optionnel : kit propulseur à rotor annulaire (commercial, coûteux).

**Coût estimatif.** Tuyère \+ coupe‑fil **\~20-60 €** (DIY). Rotor annulaire commercial : élevé (non retenu pour v1).

**Avantages / inconvénients / risques.** 

*Avantages* : protection passive bon marché ; cohérent avec S16/S17.   
*Inconvénients* : une tuyère ajoute un peu de traînée et peut elle‑même accrocher des algues si mal dessinée.   
*Risques* : faux sentiment de sécurité la protection **réduit** le risque d'enchevêtrement, elle ne l'annule pas (d'où l'importance de la détection+dégagement, S16).

**Exemples & sources.** *Solar Voyager* (hélice happée → échec : la **leçon centrale** que l'évitement prime) ; littérature sur les rotors annulaires (Copenhagen Subsea, TSL Technology) ; brevets AUV sur le passage de filin au centre ouvert.

## **S5 Chaîne de barre robuste & redondante \+ anti‑louvoiement logiciel**

**Répond à : P7 (usure actionneur), P8 (redondance), P9 (louvoiement). C'est, avec le logiciel, le poste de fiabilité n°1.**

**Principe.** 

Attaquer le **tueur mécanique historique** sur trois fronts. 

**(1) Robustesse** : remplacer le servo hobby par un **actionneur dimensionné millions de cycles** moteur brushless type *gimbal* ou moteur pas‑à‑pas avec réducteur, idéalement **avec couplage magnétique sur l'arbre de gouvernail** (S2) et **actionneur linéaire qui tient sa position sans puissance**.   
**(2) Redondance** : un **2ᵉ gouvernail indépendant** et/ou la capacité de **direction par poussée différentielle** (deux petits propulseurs, voir S8/S12), de sorte qu'une avarie de barre n'arrête pas le bateau.   
**(3) Anti‑louvoiement logiciel** : stabilité de route par la carène (skeg/quille longue) \+ réglages d'asservissement (bande morte sur le cap, filtrage, limitation de la vitesse de braquage).

**Faisabilité.**   
L'anti‑louvoiement est **100 % logiciel** : sous ArduPilot Rover, c'est le réglage de NAVL1\_DAMPING, WP\_OVERSHOOT, et pour la poussée différentielle PIVOT\_TURN\_ANGLE (au‑delà d'un écart de cap, le bateau pivote sur place avant de repartir). La partie mécanique (actionneur robuste, 2ᵉ gouvernail) demande plus d'effort et un partenaire mécanique. **Banc d'endurance obligatoire** : faire cycler la barre des milliers d'heures avant lancement.

**Matériel / composants.** Actionneur brushless gimbal **ou** pas‑à‑pas \+ réducteur \+ driver ; ou servo étanche ASV‑grade (Blue Trail) ; tringlerie inox ; 2ᵉ ensemble gouvernail+actionneur ; couplage magnétique (S2). Capteur de position d'angle de barre.

**Coût estimatif.** Actionneur robuste **\~50-200 €** l'unité ; **prévoir deux** (redondance) → **\~100-400 €**. Servo étanche commercial : plus cher.

**Avantages / inconvénients / risques.** 

*Avantages* : s'attaque à **la** cause d'échec mécanique récurrente ; l'anti‑louvoiement réduit aussi la consommation (lien P4/P12).   
*Inconvénients* : un 2ᵉ gouvernail ajoute une traversée/appendice (à arbitrer vs poussée différentielle, qui n'ajoute pas d'ouverture).   
*Risques* : sous‑dimensionnement de la durée de vie (un servo coreless \~1 000-3 000 h est **marginal** pour 80‑185 jours) ; réglage d'asservissement qui louvoie ou sature.

**Exemples & sources.** SeaCharger (gouvernail mort à 155 j la panne fatale) ; *Scout/GoTransat* (contrôleur de servo grillé) ; Peruagus (double redondance de barre, justifiée par « servos défaillants … et perte totale du gouvernail ») ; ArduPilot Rover (« Tuning Navigation », problème de *weaving* documenté, *ardupilot.org/rover*) ; superviseur « Director » de Peruagus (détection de panne → repli).

## **S6 Système énergétique : deux circuits solaire \+ LiFePO4 indépendants**

**Répond à : P10 (production redondante), P11 (stockage). Solution à double effet : redondance de production ET de stockage.**

**Principe.**  
**Deux chaînes énergétiques totalement indépendantes**, chacune : panneau(x) flexible(s) → **MPPT dédié** → **BMS \+ banc LiFePO4**. Chaque banc seul doit pouvoir alimenter l'**électronique vitale** via **bascule automatique** (relais commandé par BMS **ou** diodes Schottky **jamais un simple VSR**, inadapté au lithium). On exige des panneaux **ETFE certifiés IEC 61701** (brouillard salin, idéalement niveau 6), **câblés en dur** (pas de connecteurs, comme SeaCharger). Le LiFePO4 est retenu pour ses **2 000-5 000+ cycles**, sa **sécurité** (pas d'emballement thermique) et son coût ; l'enceinte batterie est **isolée au cœur de la coque, sous la ligne de flottaison**, pour profiter de l'inertie thermique de l'eau (\~5-15 °C) et rester au‑dessus du seuil de charge 0 °C. Le **BMS verrouille la charge sous 0 °C** (idéalement marge à \+5 °C).

**Faisabilité.**   
Moyenne : l'électrotechnique de puissance (MPPT, BMS, fusibles, bus redondants) demande de la rigueur mais reste accessible avec des modules du commerce. L'assemblage d'un pack 26650/18650 ou l'usage de **packs LiFePO4 prêts à l'emploi** (type Blue Robotics) simplifie. Dimensionnement (voir bilan §4) : **2 bancs de \~300 Wh** (total \~600 Wh) couvrent \~3 jours d'électronique vitale sans aucune récolte, avec réserve pour la propulsion cohérent avec les 500 Wh (SeaCharger) et 532 Wh (McMillan 2025\) des bateaux ayant réellement traversé un océan.

**Matériel / composants.** 2× panneaux flexibles ETFE \~100 W (cellules SunPower/Maxeon, \~23 %) ; 2× MPPT (Victron BlueSolar/SmartSolar ou Genasun GV‑10) ; 2× bancs LiFePO4 \~300 Wh \+ BMS (équilibrage, verrou froid) ; fusibles, diodes Schottky, relais de bascule, câblage marine.  
**Coût estimatif.** Panneaux **\~150-300 €** pièce ; MPPT **\~70-120 €** pièce ; bancs LiFePO4 \+ BMS **\~150-400 €** pièce. Ordre de grandeur **\~700-1 600 €** pour les deux chaînes complètes.  
**Avantages / inconvénients / risques.** *Avantages* : une panne d'un panneau/MPPT/banc ne prive **pas** le bateau ; chimie sûre et endurante. *Inconvénients* : LiFePO4 plus lourd/volumineux (\~90-120 Wh/kg) que le NMC acceptable ici. *Risques* : charge à froid non verrouillée (dommage permanent) ; bascule mal conçue (VSR au lieu de diodes/relais BMS). Si lancement tardif (\<5 °C soutenu), passer à une **batterie auto‑chauffante** (Dakota Lithium « Even‑Heat » ou Battle Born, chauffage \~22 W activé seulement en charge à froid).  
**Exemples & sources.** SeaCharger (2× panneaux pour redondance, panneaux câblés en dur, 500 Wh LiFePO4 ; mais « aucune redondance sur les autres composants ») ; McMillan 2025 (532 Wh, MPPT Genasun, packs Blue Robotics) ; AutoNaut (disjoncteurs « surveillés et réarmables à distance », système Dynautics) ; isolation des sources par diodes Schottky (pratique des concepteurs d'ASV).

## ---

**S7 Récolte complémentaire de nature différente : hydrogénération sur l'arbre d'hélice**

**Répond à : P10 (production non‑solaire pour les nuits/jours couverts).**  
**Principe.** Sur un bateau **motorisé qui avance en permanence**, l'arbre tourne déjà : on peut récupérer de l'énergie en **régénération** à bas régime (l'hélice agit en turbine quand le bateau dérive/surfe, ou via un léger freinage régénératif). C'est une **2ᵉ source de nature différente** du solaire : elle apporte un **complément nocturne** indépendant des nuages, ce qui garantit l'électronique vitale même par plusieurs jours sans soleil. À relier de préférence au circuit dont le solaire est le plus sollicité.

**Faisabilité.** Moyenne, et **à valider impérativement par test** : à 1,5-3 nœuds, la production est faible et **mal documentée** sur ces micro‑bateaux (les courbes constructeur type Watt\&Sea concernent des voiliers à 5-8 nœuds). Le pilotage régénératif via l'ESC/MPPT demande du soin.

**Matériel / composants.** ESC capable de régénération **ou** petit alternateur/MPPT dédié sur l'arbre ; diode anti‑retour ; intégration au bus (S6).

**Coût estimatif.** Faible si on exploite l'ESC existant (**\~0-50 €**) ; un hydrogénérateur **dédié** (type Watt\&Sea Cruising, 120 W à 5 nœuds, 480 W à 8 nœuds) coûte beaucoup plus cher et n'est rentable **que si la vitesse cible dépasse \~4-5 nœuds** donc **hors scope v1**.

**Avantages / inconvénients / risques.**   
*Avantages* : source indépendante du solaire, sans ouverture supplémentaire (l'arbre existe déjà).   
*Inconvénients* : production faible à basse vitesse ; ajoute une légère traînée.   
*Risques* : enchevêtrement d'algues/filets (mutualisé avec S4) ; gain réel décevant (d'où la **validation par test** avant d'en dépendre).

**Exemples & sources.** Fiche Watt\&Sea Cruising (démarrage à 2 nœuds, 120 W à 5 nœuds) ; Wave Glider SV3 et AutoNaut (architectures **multi‑sources** houle+solaire) comme inspiration. *À écarter comme sources principales* : éolien (peu en vent arrière/faible, \~40 W à 12 nœuds apparents, fragile sur \<2,4 m) et thermoélectrique (gradients réels de quelques K → puissance dérisoire).

## 

## **S8 Gestion d'énergie hiérarchisée (délestage de la propulsion)**

**Répond à : P12 (gestion d'énergie), et soutient P19 (opération sur cycle solaire).**  
**Principe.** 

Le logiciel arbitre en **priorité absolue** : **navigation \+ communication \+ balise** d'abord, **propulsion en dernier** (première charge délestée). Concrètement : par batterie basse ou ciel couvert, l'autopilote **réduit le throttle** puis **coupe le moteur la nuit**, laissant le bateau **dériver/loiter** ; il **accélère par fort soleil**. On vise une vitesse **moyenne** \~1,5-2 nœuds, **jamais une vitesse fixe**. C'est le mode « charge‑puis‑avance » naturel d'un solaire « illimité au soleil, à l'arrêt dans le noir ».

**Faisabilité.** **E**

Une machine à états de gestion d'énergie (seuils de tension/SOC, état d'ensoleillement, heure) pilote le throttle. C'est **le maillon faible reconnu par McMillan** sur ses deux traversées : une équipe logicielle forte peut en faire un **avantage compétitif décisif**.

**Matériel / composants.**   
Capteur de tension/courant par banc (shunt/INA), entrée MPPT (puissance solaire instantanée), horloge ; logique dans l'autopilote (ArduPilot paramétrable, ou superviseur dédié S10).

**Coût estimatif.** **\~0-40 €** (capteurs) l'essentiel est du logiciel.

**Avantages / inconvénients / risques.**   
*Avantages* : évite à la fois la décharge profonde (perte de l'électronique) et le gaspillage d'énergie disponible.   
*Inconvénients* : la gestion fine de l'énergie est subtile (hystérésis, prévision).   
*Risques* : seuils mal réglés (oscillations marche/arrêt, ou décharge trop profonde). Mitiger par tests en conditions variables et marge de réserve.

**Exemples & sources.** McMillan (SeaCharger & 2025 : « pas tout à fait assez de batterie pour avancer plein pot toute la nuit » → throttle réduit, moteur off la nuit ; gestion logicielle \= maillon faible reconnu) ; stratégie « endurance : 3 jours dans le noir, illimité au soleil » de SeaCharger.

## **S9 Discipline d'étanchéité, anti‑corrosion, anti‑vibration et CEM**

**Répond à : P13 (étanchéité électronique), P14 (corrosion/vibrations), P15 (CEM). Solution transverse de « culture d'ingénierie ».**

**Principe.** 

Traiter l'étanchéité comme une **cause racine** et appliquer une discipline systématique : **conformal coating** sur toutes les cartes, **potting** des jonctions définitives, **enceintes à double joint torique** avec presse‑étoupe/penetrators de qualité, **câble marine \+ connecteurs étamés/dorés \+ graisse diélectrique**, **anodes sacrificielles**, **frein‑filet sur chaque vis**, et **« test de secouage »** avant lancement (rien ne doit cliqueter). 

Astuce navale : **incliner les sorties d'arbre à \~15°** pour que le joint sorte **au‑dessus de la flottaison** (Peruagus) utile si un arbre traversant subsiste malgré S2. 

Pour la **CEM** : séparer physiquement les antennes (GPS/sat/AIS/LoRa), éloigner les hacheurs (ESC, MPPT) de l'électronique sensible, alimenter le calculateur sur une ligne propre (éviter la corruption de carte SD). **Bus d'alimentation fusionnés et redondants.**

**Faisabilité.** Moyenne : ce sont des **bonnes pratiques** plus que de la haute technicité, mais elles exigent de la rigueur et de l'expérience. Le test de secouage et l'immersion prolongée sont des jalons go/no‑go simples à mettre en place.

**Matériel / composants.** Vernis tropicalisant (conformal coat), résine de potting, joints toriques, presse‑étoupe/penetrators (Blue Trail Cobalt 600 m, Blue Robotics), gaine et connecteurs marine, graisse diélectrique, anodes zinc/aluminium, frein‑filet, capteur de voie d'eau.

**Coût estimatif.** **\~80-250 €** (consommables \+ connecteurs de qualité). Penetrators ASV‑grade : plus cher à l'unité.

**Avantages / inconvénients / risques.**

 *Avantages* : élimine en amont une **grande famille** de pannes en cascade.  
*Inconvénients* : effort « invisible », parfois négligé sous pression calendaire.   
*Risques* : un seul passage mal scellé suffit (la **vis desserrée** est l'archétype). Mitiger par checklist et tests d'immersion.

**Exemples & sources.** SeaCharger (panneaux câblés en dur, pas de connecteurs) ; Peruagus (sorties d'arbre inclinées 15°) ; RockBLOCK 9602/9603 **non étanche** → version durcie/Plus ou potting (Ground Control, *groundcontrol.com*) ; leçon CEM de *DeepPlankter* (antennes qui se brouillent) ; Epsom College (capteur de voie d'eau déclenchant un « Mayday »).

## **S10 Architecture logicielle : machine à états \+ superviseur « Director » \+ repli sûr**

**Répond à : P16 (événement non prévu), P17 (failsafe dangereux). LE poste où l'équipe doit exceller et le risque n°1 prédit du défi.**

**Principe.** 

Deux niveaux.   
**(1) Machine à états** avec **modes dégradés explicites** : GPS perdu → navigation à l'**estime** ; gouvernail HS → **dérive contrôlée** \+ report continu ; batterie basse → **ralentir/délester** (S8) ; capteurs en désaccord → **vote/repli sûr** ; **comms perdues → on continue** (surtout pas de retour au départ).   
**(2) Superviseur indépendant** de l'autopilote le « **Director** » de Peruagus qui surveille pannes, mouvements anormaux et chavirage, et impose des **règles de repli sûres**. 

Principe cardinal : **un repli ne doit jamais aggraver la situation** ; en cas de doute, **dériver/loiter** vaut mieux que toute manœuvre « intelligente ».

**Faisabilité.** **Excellente** : c'est de l'architecture logicielle robuste, exactement ce qu'une école d'informatique sait faire à condition d'adopter une **discipline de codage défensif** (tout capteur peut renvoyer du *garbage*) et de **tout tester** (S13). Le superviseur peut tourner sur un **second microcontrôleur** indépendant de l'autopilote (séparation des préoccupations \+ tolérance de panne).

**Matériel / composants.** Calculateur principal (Pixhawk sous ArduPilot, ou Raspberry Pi/STM32) \+ **MCU superviseur indépendant** ; bus de communication inter‑MCU ; boîte noire (logs récupérables).

**Coût estimatif.** **\~100-250 €** (autopilote \+ MCU superviseur). L'essentiel est l'**effort logiciel**, pas le matériel.

**Avantages / inconvénients / risques.**   
*Avantages* : transforme la faiblesse historique du domaine en force ; un superviseur indépendant rattrape les défaillances de l'autopilote.   
*Inconvénients* : effort de conception et de test important.   
*Risques* : **excès de confiance** (le piège classique d'une équipe logicielle forte) ; un cas non prévu reste toujours possible d'où l'**injection de fautes** (S13) et le **seuil de décision** : si en essais le bateau tourne en rond ou dévie plusieurs heures sans correction autonome, **ne pas lancer**.

**Exemples & sources.** Peruagus (18 % de l'échec prédit \= événement non géré ; superviseur « Director », *ceur‑ws.org/Vol‑2331/paper2.pdf*) ; **erreur fatale de *SB Wave* 2017** (failsafe « retour au départ ») ; *ABoat Time* 2015, *Endeavour* 2020 (bugs de logique de cap) ; ENSTA Bretagne (architecture Arduino « facile à dupliquer/modifier », robots capables de circuits par waypoints sans capteur de vent, *ensta‑bretagne.fr/jaulin*).

## **S11 Watchdog matériel \+ audit des bugs temporels longue durée**

**Répond à : P17 (figeage, bugs temporels).**  
**Principe.**   
Un **watchdog matériel** indépendant **reboote l'autopilote figé** s'il cesse de « donner signe de vie » dans un délai imparti. En parallèle, un **audit systématique** des risques temporels longue durée : débordement de millis()/compteurs, taille et rotation des logs, usure/corruption de la flash, dérive d'horloge tout ce qui peut casser après des **semaines** de fonctionnement continu et que des tests courts ne révèlent pas.

**Faisabilité.** **Élevée** : un watchdog est un composant classique (timer externe ou MCU dédié qui surveille un signal périodique de l'autopilote). L'audit de code est du ressort direct de l'équipe.

**Matériel / composants.** Circuit watchdog (timer externe type TPL5010, ou le MCU superviseur de S10 qui assure aussi cette fonction) ; relais de coupure/redémarrage d'alimentation.

**Coût estimatif.** **\~5-30 €** (le watchdog peut être mutualisé avec le superviseur S10).

**Avantages / inconvénients / risques.**   
*Avantages* : rattrape un grand nombre de plantages logiciels ; bon marché.   
*Inconvénients* : un reboot ne corrige pas un bug de logique (il faut S10/S13 pour cela).   
*Risques* : boucle de reboot si la panne est permanente (prévoir une stratégie de *limp mode* après N reboots).

**Exemples & sources.** *Pinta* 2010 (« l'ordinateur principal aurait défailli » → bateau perdu) ; problème connu de **corruption de carte SD** sous alimentation instable sur ArduPilot/Pixhawk ; audit des compteurs millis() recommandé par le dossier interne.

## **S12 Navigation : ArduPilot Rover (mode bateau) \+ estime \+ codage défensif des capteurs**

**Répond à : P18 (navigation, perte de capteurs), et soutient P9 (anti‑louvoiement).**  
**Principe.**   
S'appuyer sur **ArduPilot Rover**, firmware **open‑source, gratuit et éprouvé**, qui supporte explicitement les bateaux (FRAME\_CLASS=2) avec **direction conventionnelle (servo+ESC)**, **poussée différentielle (skid steering)** ou **poussée vectorielle**. Il fournit le contrôleur de navigation **L1** (suivi de ligne entre waypoints, correction d'écart de route) utilisé en modes Auto/Guided/RTL, et les paramètres anti‑louvoiement (S5). On **enrichit** la base par : **navigation à l'estime** (cap+vitesse) en cas de perte GPS, **fusion/vote** de capteurs redondants, et **codage défensif** (bornage, détection de valeurs aberrantes). Atout pour un motorisé : on peut **se passer de capteur de vent** (démontré par l'ENSTA), ce qui supprime un capteur fragile (perdu en tempête sur *Trawler Bait*, *USNA*).

**Faisabilité.** **Excellente** : ArduPilot est très documenté, l'équipe code dessus ou par‑dessus (via MAVLink), et la communauté Rover/boats est active. **Attention** : les **failsafes par défaut d'ArduPilot (RTL \= retour au point de départ) sont DANGEREUX** pour cette mission (cf. *SB Wave*) il faut les **désactiver/remplacer** par le superviseur de repli sûr (S10).

**Matériel / composants.** Pixhawk (ou équivalent), GPS, compas/magnétomètre externe (éloigné des perturbations), IMU (intégrée), éventuellement 2ᵉ GPS/compas pour redondance. Mission Planner pour la configuration/SITL.

**Coût estimatif.** Pixhawk \+ GPS \+ compas **\~80-200 €** (déjà compté en partie dans S10).

**Avantages / inconvénients / risques.**   
*Avantages* : base mature et gratuite, gain de temps énorme ; paramètres de navigation/anti‑louvoiement bien outillés.  
*Inconvénients* : il faut **maîtriser et dompter** ses failsafes ; tuning de barre nécessaire (weaving).   
*Risques* : faire confiance aux réglages par défaut (RTL) ; perturbation du compas par les hacheurs (lien S9).

**Exemples & sources.** Documentation ArduPilot Rover (Boat Configuration FRAME\_CLASS=2, skid steering, vectored thrust, contrôleur L1, *ardupilot.org/rover* ; DeepWiki ArduPilot) ; Peruagus (base Pixhawk/ArduPilot) ; ENSTA Bretagne (suivi de waypoints sans capteur de vent, *webperso.ensta.fr/jaulin*).

## **S13 Chaîne de validation : SITL \+ injection de fautes \+ soak test**

**Répond à : P19 (validation), et c'est le filet de sécurité de toutes les solutions logicielles (P16, P17) et matérielles.**

**Principe.**   
Valider avant de risquer un bateau dans l'Atlantique, en trois temps.   
**(1) SITL (Software‑In‑The‑Loop)** : faire « naviguer » l'autopilote des **milliers de fois** en simulation (ArduPilot intègre un simulateur), sur des routes et météos variées.   
**(2) Injection de fautes** : simuler GPS perdu, capteur qui ment, gouvernail bloqué, batterie basse, comms coupées, chavirage et **vérifier que chaque mode dégradé (S10) se déclenche correctement**.   
**(3) Bancs d'endurance** (moteur 3 000+ h, barre des millions de cycles) \+ **soak test réel** : déploiement **côtier ou sur lac de plusieurs semaines** pour faire sortir les **bugs lents** (temporels, thermiques, fouling) qu'aucun test court ne révèle. La règle d'or, validée par tous : **SB Met avait passé des mois en mer du Nord avant de réussir.**

**Faisabilité.** **Excellente et peu coûteuse** :   
SITL et injection de fautes sont du **pur logiciel**. Le soak test exige un plan d'eau et de la logistique (lac, plan d'eau côtier, autorisation), mais reste à portée. Adopter un **processus de validation en 9 étapes** par composant (méthode Université de Southampton / MDPI).

**Matériel / composants.** Poste SITL (PC \+ Mission Planner/ArduPilot SITL) ; banc moteur (charge réglable) ; banc de cyclage de barre ; bassin/lac pour le soak test ; télémétrie de log.

**Coût estimatif.** SITL : **\~0 €** (open‑source). Bancs : **\~100-300 €** de matériel. Soak test : coût logistique.

**Avantages / inconvénients / risques.**   
*Avantages* : c'est **le** levier qui fait la différence entre « lancé sans tests » (échec quasi assuré) et « éprouvé » ; presque gratuit côté logiciel.   
*Inconvénients* : chronophage ; demande de la discipline et du temps calendaire.   
*Risques* : sauter cette étape sous pression de délai l'erreur la plus commune et la plus fatale.  
**Exemples & sources.** ENSTA (a posteriori : « des tests probants auraient sans doute été nécessaires avant de lancer ») ; SB Met (mois de mer du Nord avant succès) ; Peruagus (moteur 3 000+ h, processus de validation) ; SailBot/WRSC comme **bancs d'essai grandeur réelle** (voir S20).

## ---

**S14 Liaison satellite robuste & redondante \+ télémétrie de santé**

**Répond à : P20 (perte de télémétrie → disqualification), P21 (réception de données publiques).**

**Principe.** 

La **liaison satellite Iridium SBD** (type RockBLOCK) est la colonne vertébrale de la conformité (position ≥ toutes les 6 h) et du retour d'expérience. La fiabiliser : **modem étanche** (RockBLOCK Plus, **pas** le 9602/9603 nu non étanche) ou **potting** soigné, **antenne protégée et bien placée** (CEM, S9), et **télémétrie de santé** à chaque émission (position, tensions, températures, état de la machine à états, « Mayday » si voie d'eau détectée approche Epsom College). En division **autonome**, on peut **recevoir** des données publiques (météo/AIS) mais **aucune commande** : la frontière doit être **architecturée clairement** pour ne pas se disqualifier (P21). Un **tracker secondaire indépendant** (lié à la balise de survie, S18) garantit qu'on conserve la position même si l'autopilote tombe.

**Faisabilité.** Élevée : le RockBLOCK s'interface simplement (la communauté et Ground Control documentent largement le flux position→serveur→carte). Le coût récurrent (**airtime**) est à budgéter.

**Matériel / composants.** Modem Iridium SBD étanche (RockBLOCK Plus) \+ antenne ; abonnement/airtime ; serveur léger (script \+ base \+ carte) côté sol ; tracker secondaire (sur balise S18).

**Coût estimatif.** Modem **\~250-300 €** \+ **airtime** (par message/mois, à confirmer). Tracker secondaire : compté en S18.

**Avantages / inconvénients / risques.**   
*Avantages* : Iridium \= couverture **mondiale** ; télémétrie de santé \= diagnostic à distance \+ retour d'expérience même en cas d'échec.   
*Inconvénients* : coût d'airtime ; consommation à chaque émission (pics au démarrage).   
*Risques* : modem noyé (→ étanchéité) ; antenne brouillée (→ CEM) ; **conditionner la mission à un failsafe lié à la liaison** (l'erreur de *SB Wave*) à proscrire.

**Exemples & sources.** Epsom College (RockBLOCK 9602, télémétrie horaire \+ « Mayday » voie d'eau, *groundcontrol.com*) ; dossier interne (RockBLOCK 9602/9603 non étanche → version Plus) ; cas *SB Wave* (panne d'antenne → failsafe fatal) ; multiples disqualifications par silence (*OpenTransat*, *Gortobot V2*, etc., *microtransat.org/history*).

## 

## **S15 Être vu et rester identifiable : AIS classe B \+ réflecteur \+ feu \+ marquage**

**Répond à : P22 (collision), P23 (récupération par curiosité).**

**Principe.**

Contre le **seul obstacle qui peut écraser le bateau** (un navire), la défense qui marche **jour et nuit** est l'**AIS classe B** : un transpondeur qui émet en continu identité/position/cap/vitesse, vu par tous les navires équipés. On complète par **réflecteur radar**, **feu de navigation LED** (visible 2 nm, conforme COLREGs) et **couleur vive**. Contre la **récupération par curiosité**, un **marquage hi‑vis multilingue** « navire de recherche autonome ne pas récupérer contact \[tel/mail\] » \+ **QR code**, et une **silhouette propre** qui « fait bateau sérieux ». En division autonome, l'AIS **reçu** sert aussi à l'évitement (donnée publique autorisée, P21).

**Faisabilité.** Élevée à l'achat/intégration ; **le point dur est la consommation** : un transpondeur classe B (2 W d'émission, \~10 milles de portée) tire plus qu'un récepteur passif. Sur un bateau à \~1 W de charge utile, il faut **budgéter cette consommation** dans le bilan énergétique (S6/S8) éventuellement en émission **intermittente** ou alimenté en priorité. La classe **B+ (SOTDMA, 5 W)** offre plus de portée/priorité mais consomme davantage.

**Matériel / composants.** Transpondeur AIS classe B (ex. em‑trak, Digital Yacht AIB1000 « ruggedized small vessel tracking », ou MDA‑1) \+ antenne VHF ; réflecteur radar ; feu LED ; peinture haute visibilité ; plaque marquage \+ QR.

**Coût estimatif.** AIS classe B **\~300-500 €** (fourchette marché 50-120 €\*\*.

**Avantages / inconvénients / risques.**   
*Avantages* : « assurance » bon marché contre une collision fatale ; aide à la récupération volontaire en fin de mission.   
*Inconvénients* : **consommation** non négligeable ; un AIS « actif » peut aussi **attirer** la curiosité (d'où le marquage « ne pas récupérer »).   
*Risques* : sous‑dimensionner l'énergie en ajoutant l'AIS (si la charge utile mesurée dépasse \~50 Wh/j avec AIS actif, **augmenter chaque banc à \~400 Wh**).

**Exemples & sources.** Règlement Microtransat (recommande feu 2 nm, COLREGs, réflecteur, panneaux voyants ; AIS reçu \= donnée publique autorisée en autonome) ; *That'll Do* 2016 (traces de collision) ; transpondeurs classe B/B+ (Digital Yacht, em‑trak, Raymarine 2 W classe B vs 5 W B+/SOTDMA).

## 

## **S16 Stratégie anti‑filets : évitement (actifs) \+ tolérance (fantômes)**

**Répond à : P24 (enchevêtrement). À combiner avec S4 (protection hélice) et S19 (route).**

**Principe.**   
Deux ennemis opposés appellent **deux réponses**.   
**(1) Filets actifs** (cartographiables) → **évitement** : route au **nord**, minimiser le temps sur les **plateaux continentaux**, exploiter les **données d'effort de pêche** (Global Fishing Watch) pour le routage.   
**(2) Filets fantômes** (non cartographiables) → **tolérance** : **bords d'attaque tous fléchés** anti‑accroche, **fil déflecteur profilé** de l'étrave au bulbe, **détection d'accrochage robuste** (« la vitesse‑sol s'effondre alors que je propulse »), puis **séquence de dégagement** (impulsions de marche arrière du propulseur d'appoint ; mise « en drapeau » des appendices mobiles ; pivots conçus pour **faillir en drapeau**). Objectif assumé : « quasi sûr », pas 100 %.

**Faisabilité.** La **détection** et la **séquence de dégagement** sont **logicielles** : comparer vitesse‑sol GPS et commande de propulsion, déclencher une routine. Les **déflecteurs** sont du fab‑lab. Le **propulseur d'appoint** (qui sert aussi de secours de direction et d'outil d'extraction en marche arrière) est un petit moteur supplémentaire.

**Matériel / composants.** Fil/lame déflecteur profilé (étrave→bulbe), petit propulseur d'appoint réversible (peut être le 2ᵉ moteur de la poussée différentielle, mutualisé avec S5/S8), logique de détection (GPS \+ courant moteur).

**Coût estimatif.** Déflecteurs **\~10-40 €** ; propulseur d'appoint **\~40-120 €** (mutualisable). Détection : logiciel.

**Avantages / inconvénients / risques.** *Avantages* : combine évitement statique et tolérance dynamique ; le propulseur d'appoint sert **triple** (secours propulsion \+ direction différentielle \+ extraction filet). *Inconvénients* : la séquence de dégagement peut échouer sur un filet tenace. *Risques* : fausse détection (couper le moteur à tort) ; rester accroché malgré tout (l'objectif n'est pas 100 %).

**Exemples & sources.** Synthèse organisateurs (« filets, ramassage, perte ») ; *Solar Voyager* (hélice happée) ; *ABoat Time* (chalutier) ; données Global Fishing Watch (routage) ; cahier des charges interne (évitement vs tolérance, pivots « fusibles en drapeau »).

## **S17 Anti‑fouling & déflecteurs de Sargasses**

**Répond à : P25 (Sargasses/biofouling), et soutient P6 (hélice).**  
**Principe.**   
Limiter la perte de performance dans le temps par une **peinture antifouling** (ablative/auto‑polissante au cuivre, ou foul‑release silicone) sur une **carène lisse et fair**, plus une **géométrie chasse‑algues** (bords d'attaque inclinés sur quille/gouvernail/hélice/pod) pour évacuer les Sargasses. **Accepter** que le fouling fixe une **durée de mission pratique** : c'est une contrainte, pas un échec. **Ne pas** compter sur l'**ultrason** (un transducteur ne garde propre qu'un rayon \~1 m ; il en faudrait une douzaine pour toute la coque, et un petit bateau ne peut pas en payer la consommation continue).

**Faisabilité.**   
Élevée : application de peinture et conception de bords d'attaque sont accessibles. Le **choix** entre ablatif (efficace mais se déplète) et silicone (foul‑release) dépend de la durée visée.

**Matériel / composants.** Peinture antifouling marine (cuivre ablatif) **ou** revêtement silicone foul‑release ; primaire ; ponçage/fairing.

**Coût estimatif.** **\~30-100 €** de produit pour une si petite coque.

**Avantages / inconvénients / risques.**   
*Avantages* : éprouvé, bon marché ; la géométrie chasse‑algues est mutualisée avec S4/S16.   
*Inconvénients* : l'ablatif s'épuise → durée limitée ; impact environnemental du cuivre (préférer si possible un foul‑release).   
*Risques* : sous‑estimer la traînée de fouling (benchmark : si les tests montrent **\>20 % de perte de vitesse par mois**, **raccourcir la route/saison** ou passer au foul‑release).

**Exemples & sources.** SeaCharger (fort biofouling au retour, ralentissement progressif) ; consensus « ultrason inadéquat pour toute la coque » (retours de plaisanciers) ; « le plus gros problème \= algues sur safrans et bulbes » ; Peruagus (contournement de la mer des Sargasses).

## **S18 Balise de survie totalement indépendante \+ flottabilité positive**

**Répond à : P27 (jamais de perte silencieuse), P28 (flottabilité). Priorité n°1 de tout le projet.**

**Principe.** 

Une **balise de survie autonome** **son propre microcontrôleur, sa propre batterie, son propre GPS, sa propre liaison satellite** physiquement et électriquement **indépendante** de l'autopilote et du circuit principal. Même autopilote planté, moteur mort, bateau coincé : la balise **continue d'émettre la position**. Couplée à une **flottabilité positive** (âme en mousse, S1) : le bateau bloqué **reste à flot, marqué et émetteur**. C'est la garantie qu'**aucun scénario n'aboutit à une perte silencieuse**, et donc qu'on **apprend** même d'un échec. (Les fixations fusibles / largage d'appendice sont une piste validée mais de **priorité basse**, pour une itération ultérieure.)

**Faisabilité.** **Élevée** : c'est un petit système embarqué autonome (MCU basse conso \+ GPS \+ modem SBD \+ petite batterie LiFePO4/cellule dédiée), exactement le genre de sous‑système qu'une équipe logiciel conçoit bien. La règle dimensionnante : **chaque banc seul** doit tenir l'électronique vitale \~8-9 jours, et la **balise doit survivre à toute panne du reste**.

**Matériel / composants.** MCU basse consommation (STM32/AVR), GPS dédié, **2ᵉ modem Iridium SBD** (ou liaison indépendante), petite batterie dédiée \+ son MPPT/solaire propre si possible, enceinte scellée séparée.

**Coût estimatif.** **\~250-400 €** (dominé par le 2ᵉ modem satellite \+ airtime). Mousse de flottabilité : incluse dans S1.

**Avantages / inconvénients / risques.**   
*Avantages* : **le** garde‑fou ultime ; transforme un échec en données exploitables ; sert aussi de tracker secondaire (S14).   
*Inconvénients* : un 2ᵉ modem \= coût d'airtime supplémentaire.   
*Risques* : fausse indépendance (si la balise partage batterie ou antenne avec le système principal, elle ne protège plus). À **valider par test** (couper l'alimentation principale → la balise doit continuer d'émettre).

**Exemples & sources.** Multiples bateaux **« jamais retrouvés »** (*Pinta*, *OpenTransat* 2016\) → l'argument pour une balise indépendante ; *Gortobot V2* (retrouvé aux Açores grâce à un tracker) ; Epsom College (tracker \+ Mayday) ; cahier des charges interne (priorité n°1 : « on ne perd jamais le bateau en silence »).

## **S19 Stratégie de route et choix du site / saison de lancement**

**Répond à : transverse P20 (rester en zone couverte), P22 (trafic), P24 (pêche), P25 (Sargasses), et P2/P7 (éviter les conditions extrêmes au départ).**

**Principe.**   
La meilleure panne est celle qu'on ne rencontre pas.   
**(1) Route** : viser d'abord la fenêtre **estivale Ouest→Est** (la route de SB Met, départ 2 700 nm) et poussée par vents/courants dominants, **avant** d'envisager l'Est→Ouest (plus longue, **91 % de probabilité de rencontrer un ouragan** selon Peruagus). Router au **nord**, **éviter** plateaux/bancs de pêche, **rails de navigation** et **mer des Sargasses**.   
**(2) Site de lancement** : **lancer depuis une *mothership* au large** pour franchir l'**approche autonome de 40 nm** tout en **évitant la zone côtière** (échouage, courants de marée, pêche dense) c'est précisément ce qui a tué la plupart des lancements depuis la Manche.   
**(3) Saison** : éviter le froid soutenu (\<5 °C) qui complique la charge LiFePO4 (sinon S6 auto‑chauffant).

**Faisabilité.** Le **routage** est logiciel/planification ; la **mothership** est une question logistique (affréter un bateau pour quelques dizaines de milles au départ) à organiser avec un partenaire nautique.

**Matériel / composants.** Données météo/courants, données d'effort de pêche (Global Fishing Watch), cartes des rails de navigation ; logistique mothership.

**Coût estimatif.** Données : majoritairement gratuites/ouvertes. Mothership : coût logistique ponctuel (affrètement).

**Avantages / inconvénients / risques.**   
*Avantages* : déplace massivement le profil de risque (l'échouage côtier, surreprésenté dans l'historique, **chute fortement** pour un lancement au large).   
*Inconvénients* : la mothership a un coût et une logistique.   
*Risques* : fenêtre météo manquée ; sous‑estimer la dérive avant la ligne de départ.

**Exemples & sources.** SB Met (route estivale Ouest→Est, seule réussite) ; Peruagus (contournement Sargasses/pêche/rails ; 91 % d'ouragan sur Est→Ouest) ; historique des **échouages** depuis la Manche (*Snoopy Sloop*, *That'll Do*, *Endeavour*, *Return to Sender*, *microtransat.org/history*) ; règle des 40 nm autonomes (règlement).

## **S20 Démarche progressive (modèle ENSTA Bretagne / SailBot) & organisation d'équipe**

**Répond à : enjeux humains & calendaires (§1.4), et soutient P16/P19 (maturité logicielle et validation). Solution « méta » qui conditionne toutes les autres.**

**Principe.** 

**Ne pas viser l'Atlantique au premier bateau.** Gravir des marches, comme l'ont fait toutes les équipes durables :   
**(1)** un **prototype de validation** (coque RC ou simple, S1‑option c) pour éprouver le logiciel d'autonomie en bassin/lac  
**(2)** un **bateau de test côtier** pour le *soak test* de plusieurs semaines (S13)  
**(3)** éventuellement **participer à une compétition locale** **SailBot/IRSR** (≤2 m, épreuves de navigation, évitement, endurance 7 h, station‑keeping) et la **WRSC** (spin‑off du Microtransat, courses courtes \+ défis d'autonomie) comme **bancs d'essai grandeur réelle, à faible enjeu** et excellents pour recruter/former/financer  
**(4)** **enfin** le Microtransat. Côté **organisation** : équipe **pluridisciplinaire** (recruter du mécanique/électronique/naval autour du noyau logiciel, ou via partenariat ENSTA/École Navale), **documentation systématique** pour la transmission entre promotions, et **gestion de projet pluriannuelle** (jalons go/no‑go, §4.4).

**Faisabilité.** C'est une **stratégie**, pas un coût matériel : elle demande de la **discipline calendaire** et l'humilité de ne pas brûler les étapes. Très réaliste, et c'est le **facteur de réussite n°1** observé.

**Matériel / composants.** Prototypes successifs (réutilisant l'essentiel de l'électronique) ; plan d'eau/lac ; inscriptions compétitions.

**Coût estimatif.** Incrémental (chaque marche réutilise la précédente) ; principal coût \= **temps** et logistique.

**Avantages / inconvénients / risques.**   
*Avantages* : maturation progressive, montée en compétence, recrutement et notoriété (sponsors), et surtout **chaque échec arrive à bas enjeu**.   
*Inconvénients* : exige de la patience sur plusieurs promotions.   
*Risques* : pression de « lancer trop tôt » (le **seuil de décision** de S10/S13 doit primer sur l'envie d'en finir).

**Exemples & sources.** ENSTA Bretagne (*Breizh Spirit I* plateforme de test → bateaux dérivés ; VAIMOS : sorties \>100 km puis \>350 km en rade de Brest avant ambition océanique ; architecture Arduino « facile à dupliquer », *ensta‑bretagne.fr*) ; **SB Met** (mois de mer du Nord avant la traversée) ; SailBot/IRSR (compétition ≤2 m depuis 2006, *sailbot.org* ; WPI 5 titres, UBC Sailbot, Cornell CUSail \>30 membres/13 filières, KTH Maribot) ; WRSC (spin‑off du Microtransat, *Wikipedia*) ; École Navale Brest (*Erwan 1*).

# **4\. Synthèse & feuille de route**

## **4.1 Matrice de correspondance problèmes ↔ solutions**

| Domaine | Problèmes | Solution(s) principale(s) | Solutions transverses   |
| :---- | :---- | :---- | :---- |
| A. Structure / coque | P1, P2, P3 | **S1** (coque mousse+verre auto‑redressante) | S18 (flottabilité), S9 (étanchéité) |
| B. Propulsion / transmission | P4, P5, P6 | **S3** (moteur bas‑Kv), **S2** (couplage magnétique), **S4** (protection hélice) | S17 (chasse‑algues) |
| C. Direction / gouverne | P7, P8, P9 | **S5** (barre robuste+redondante+anti‑louvoiement) | S2 (couplage sur arbre de barre), S12 (tuning) |
| D. Énergie | P10, P11, P12 | **S6** (2 circuits LiFePO4), **S7** (hydrogénération), **S8** (gestion hiérarchisée) | S15 (budgéter l'AIS) |
| E. Électronique / étanchéité / CEM | P13, P14, P15 | **S9** (discipline scellage/anti‑corrosion/CEM) | S2 (supprimer traversées) |
| F. Logiciel / autonomie / navigation | P16, P17, P18, P19 | **S10** (machine à états \+ Director), **S11** (watchdog), **S12** (ArduPilot+estime), **S13** (SITL+fautes+soak) | S8 (gestion énergie) |
| G. Communication | P20, P21 | **S14** (Iridium robuste \+ télémétrie santé) | S18 (tracker secondaire) |
| H. Sécurité / visibilité | P22, P23 | **S15** (AIS B \+ réflecteur \+ feu \+ marquage) | S19 (éviter le trafic) |
| I. Menaces externes | P24, P25, P26 | **S16** (anti‑filets), **S17** (anti‑fouling), S4 | S19 (route nord/hors Sargasses) |
| J. Survie / fin de mission | P27, P28 | **S18** (balise indépendante \+ flottabilité) | S14, S1 |
| Transverse | tous | **S19** (route/site/saison), **S20** (démarche progressive) | - |

**Solutions à effet multiple (à retenir en priorité car elles « paient plusieurs fois ») :**

* **S2 (couplage magnétique)** : supprime à la fois le joint d'arbre **de propulsion** (P5) **et de gouvernail** (P3/P7) → fiabilité maximale pour un effort modéré.  
* **S6 (deux circuits)** : redondance simultanée de **production** (P10) et de **stockage** (P11).  
* **S16/propulseur d'appoint** : sert de **secours de propulsion**, de **direction différentielle** (P8) et d'**outil d'extraction de filet** (P24).  
* **S18 (balise \+ mousse)** : garantit P27 **et** P28, et fournit le **tracker secondaire** de S14.  
* **S19/S20** : déplacent le profil de risque global et conditionnent la maturité de tout le reste.

## **4.2 Récapitulatif budgétaire indicatif**

Ordres de grandeur en euros, à confirmer (prix marché, airtime, et arbitrage « acheter ASV‑grade vs fabriquer »). La **propulsion est un poste mineur** ; ce sont **comms, AIS, redondance et étanchéité** qui dominent exactement les postes où se jouent les échecs.

| Poste | Fiche | Fourchette basse | Fourchette haute   |
| :---- | :---- | ----: | ----- |
| Coque mousse+verre+époxy+lest | S1 | 130 € | 380 € |
| Couplage magnétique (DIY) \+ pod | S2 | 30 € | 60 € |
| Moteur brushless \+ ESC \+ hélice \+ réduction | S3 | 70 € | 190 € |
| Protection hélice (tuyère \+ coupe‑fil) | S4 | 20 € | 60 € |
| Chaîne de barre robuste ×2 \+ anti‑louvoiement | S5 | 100 € | 400 € |
| 2× panneaux \+ 2× MPPT \+ 2× LiFePO4/BMS | S6 | 700 € | 1 600 € |
| Hydrogénération sur arbre (via ESC) | S7 | 0 € | 50 € |
| Capteurs gestion d'énergie | S8 | 0 € | 40 € |
| Étanchéité / anti‑corrosion / CEM (consommables \+ connecteurs) | S9 | 80 € | 250 € |
| Autopilote (Pixhawk) \+ GPS \+ compas \+ MCU superviseur | S10+S12 | 180 € | 450 € |
| Watchdog | S11 | 5 € | 30 € |
| Bancs de validation (moteur, barre) | S13 | 100 € | 300 € |
| Modem Iridium (RockBLOCK Plus) \+ antenne | S14 | 250 € | 350 € |
| AIS classe B \+ réflecteur \+ feu \+ marquage | S15 | 350 € | 620 € |
| Déflecteurs \+ propulseur d'appoint | S16 | 50 € | 160 € |
| Antifouling | S17 | 30 € | 100 € |
| Balise de survie indépendante (2ᵉ modem \+ GPS \+ MCU \+ batterie) | S18 | 250 € | 400 € |
| **Sous‑total matériel (hors airtime, soak test, mothership)** |  | **\~2 400 €** | **\~5 500 €** |
| Airtime satellite (×2 liaisons), logistique soak test, mothership de lancement | S14/S18/S13/S19 | *variable* | *variable* |
| **Total réaliste de campagne** |  | **\~4 000 €** | **\~10 000 €+** |

**Leviers budgétaires** (benchmarks de bascule) : si le budget passe **sous \~5 000 €**, supprimer l'hydrogénérateur dédié et tout éolien, garder **solaire 2 circuits \+ régénération d'arbre seulement**. Si la charge utile vitale mesurée dépasse **\~50 Wh/j** (AIS actif, plus de transmissions), **augmenter chaque banc à \~400 Wh**. Si le couplage magnétique DIY ne tient pas **\>2 000 h** au banc, basculer sur **Blue Robotics T200** (sans joint) bridé. Si le fouling fait perdre **\>20 %/mois**, raccourcir la route/saison ou passer au **foul‑release**.

## **4.3 Priorisation des efforts (où mettre l'énergie de l'équipe)**

Dans cet ordre il reflète les causes d'échec, pas la difficulté :

1. **Balise de survie indépendante (S18) \+ watchdog (S11).** *On ne perd jamais le bateau en silence.* C'est le socle qui rend tous les échecs survivables et instructifs.  
2. **Robustesse logicielle & repli sûr (S10) \+ validation SITL/fautes/soak (S13).** Le risque n°1 prédit, et un terrain d'excellence potentiel. *Seuil de décision : si le bateau tourne en rond ou dévie plusieurs heures sans correction autonome en essais, on ne lance pas.*  
3. **Fiabilité de la direction (S5) \+ suppression des joints d'arbre (S2).** Le tueur mécanique historique.  
4. **Discipline d'étanchéité / anti‑vibration / CEM (S9).** Cause racine d'une grande famille de pannes.  
5. **Énergie redondante & gestion hiérarchisée (S6, S8).** Survivre aux jours sans soleil.  
6. **Stratégie de route, site et saison (S19) \+ être vu (S15) \+ anti‑filets (S16).** Éviter les dangers plutôt que les subir.  
7. **Propulsion fine (S3, S4) et anti‑fouling (S17).** Important, mais **pas** là où se jouent les échecs d'où la dernière place.  
8. **Couche expérimentale** (ailerons à vagues, rotor annulaire) : **parallèle, hors chemin critique**, validée séparément, ne graduant vers une traversée que si elle bat la baseline hélice en endurance/rendement mesurés.

## **4.4 Jalons de validation (go / no‑go)**

* **J0 Avant‑projet figé** : taille, division (autonome vs non‑habitée), route et saison tranchées (§4.5).  
* **J1 Prototype logiciel** : autonomie validée en bassin/lac (suivi de waypoints, modes dégradés en injection de fautes, anti‑louvoiement réglé). *Go si tous les replis se déclenchent correctement en SITL.*  
* **J2 Bancs d'endurance** : moteur **milliers d'heures**, barre **millions de cycles** sans défaillance. *No‑go tant que la barre n'a pas dépassé largement la durée de mission.*  
* **J3 Étanchéité** : immersion prolongée \+ « test de secouage » (rien ne cliquette, zéro infiltration). *Go si l'enceinte reste sèche et la balise survit à une coupure de l'alimentation principale.*  
* **J4 Soak test réel** : déploiement côtier/lac de **plusieurs semaines** pour faire sortir les bugs lents (temporels, thermiques, fouling). *Go si le bateau tient sans intervention et la télémétrie de santé est nominale.*  
* **J5 Engagement Microtransat** : règlement de l'année vérifié (révision décembre), fenêtre météo, mothership et airtime prêts.  
* *(Optionnel mais recommandé)* **Jc Compétition** (SailBot/WRSC) intercalée entre J1 et J4 comme répétition générale à bas enjeu.

## **4.5 Décisions à trancher en amont**

* **Taille** : 1 m initial vs **\~1,5-2 m**. Monter en taille **aide toutes les fonctions** (surface solaire, poussée, tenue à la mer, vitesse de coque \~3,4 nœuds à 2 m vs \~2,4 à 1 m) tout en restant sous la limite 2,4 m. *Recommandation : viser plutôt \~1,5-2 m pour la première vraie tentative, après un prototype plus petit pour le logiciel.*  
* **Propulsion principale** : **hélice seule** (premier essai sûr) vs hybride. *Recommandation : hélice seule en v1 ; ailerons à vagues en couche expérimentale séparée.*  
* **Division** : **autonome** (plus prestigieuse, contrainte de ne recevoir que des données publiques) vs **non‑habitée** (re‑routage à distance autorisé, plus tolérante). *À arbitrer selon l'ambition et la maturité logicielle ; l'unique réussite (SB Met) était en non‑habitée.*  
* **Route & saison** : **Ouest→Est estivale** d'abord (recommandé), Est→Ouest plus tard.  
* **Acheter vs fabriquer** les briques critiques (couplage/propulseur, servo de barre) : arbitrer fiabilité ASV‑grade vs budget.

## **4.6 Sources & références**

**Compétition & règlement**

* The Microtransat Challenge site officiel : règlement, FAQ, **historique** des tentatives, page **2026 Race**. microtransat.org *(history.php, rules.php, content.php?p=2026)*  
* The Microtransat Challenge Wikipedia (synthèse, « plus de 30 tentatives, une seule réussie »).  
* World Robotic Sailing Championship (WRSC) Wikipedia (spin‑off du Microtransat).  
* SailBot / International Robotic Sailing Regatta sailbot.org (classe ≤2 m, épreuves).

**Projets de référence (issus du dossier interne, recoupés en ligne)**

* **SeaCharger** (Damon McMillan) : 2,3 m, 500 Wh LiFePO4, couplage magnétique, 155 j / \~6 480 nm, gouvernail mort. Blog de construction.  
* **Bateau solaire 2025** (McMillan / Blue Trail) : 2,6 m, 532 Wh, 13 322 km en 4 mois (record ASV solaire), gestion logicielle d'énergie \= maillon faible reconnu.  
* **Peruagus** (Université de Southampton, 2018\) : étude motorisée la plus documentée arbre de défaillances (logiciel 18 %), double barre, hélices 5 pales, bassin de traction. ceur‑ws.org/Vol‑2331/paper2.pdf  
* **Sailbuoy SB Met** (Offshore Sensing) : seule réussite (voile, 2018), \~5 000 km en 79 j, ultra‑basse consommation.  
* **Solar Voyager**, **Wave Glider** (Liquid Robotics), **AutoNaut** : architectures ASV (multi‑sources, auto‑redressement, disjoncteurs Dynautics réarmables à distance).

**Équipes & écoles**

* **ENSTA Bretagne** *Breizh Spirit* (I/II/III), *VAIMOS* (avec IFREMER), *Optimousse* ; labo Lab‑STICC (Luc Jaulin, Fabrice Le Bars), architecture Arduino « facile à dupliquer ». ensta‑bretagne.fr ; webperso.ensta.fr/jaulin ; hal.univ‑brest.fr ; Springer « Breizh Spirit, a Reliable Boat… ».  
* **École Navale** (Brest) *Erwan 1* (mécanique/hydrodynamique).  
* **UBC Sailbot** (Thunderbird, Raye, POLARIS), **WPI** (5 titres SailBot), **Cornell CUSail** (\>30 membres, 13 filières), **KTH** (Maribot Vane). ubcsailbot.org ; wpi.edu ; cusail.com  
* **Epsom College** RockBLOCK \+ télémétrie horaire \+ « Mayday » voie d'eau. groundcontrol.com

**Briques techniques & normes**

* **ArduPilot Rover** (mode bateau FRAME\_CLASS=2, skid steering, poussée vectorielle, contrôleur L1, anti‑louvoiement NAVL1\_DAMPING/WP\_OVERSHOOT/PIVOT\_TURN\_ANGLE). ardupilot.org/rover ; deepwiki ArduPilot.  
* **AIS classe B / B+** (2 W \~10 nm vs 5 W SOTDMA ; \~200-2 000 €). Digital Yacht, em‑trak, Raymarine, MilltechMarine.  
* **Iridium SBD** RockBLOCK / RockBLOCK Plus (étanchéité). Ground Control.  
* **Énergie** : LiFePO4 (charge interdite \<0 °C ; rétention froid 95/88/79 % à 0/−10/−20 °C), batteries auto‑chauffantes (Dakota Lithium Even‑Heat, Battle Born), MPPT Victron/Genasun, panneaux ETFE **IEC 61701** ; Watt\&Sea Cruising (120 W@5 nœuds) ; Blue Robotics T200, Blue Trail Engineering. *(références du dossier interne)*

## **4.7 Réserves & limites (à garder en tête)**

* **Aucun bateau motorisé n'a jamais terminé le Microtransat.** Toutes les valeurs de puissance/endurance motorisées viennent de projets **analogues** (SeaCharger a traversé le **Pacifique**, pas l'Atlantique ; le 60 % de réussite de Peruagus est une **prédiction de conception**, non un résultat). Traiter les probabilités de succès comme des **estimations**.  
* Le **classement des causes d'échec** est une **catégorisation qualitative** de descriptions primaires (historique officiel) ; beaucoup de cas ont des causes **composées**, et l'ordre **dépend du design** retenu (un motorisé auto‑redressant lancé au large remonte le logiciel et la barre, fait chuter l'échouage).  
* Les **chiffres d'énergie** (production solaire Wh/j, charge utile \~1 W, propulsion \~16 W) proviennent souvent d'**un seul retour d'expérience** (McMillan, eaux Pacifique plus chaudes) ou d'estimations d'ingénierie ; en Atlantique Nord, avec AIS et plus de transmissions, la charge vitale peut être plus élevée d'où les **marges pire‑cas** retenues.  
* L'**hydrogénération à très basse vitesse** (1,5-3 nœuds) est une **extrapolation à valider par test** (les courbes constructeur concernent 5-8 nœuds).  
* Les **coûts** sont des ordres de grandeur en euros (souvent convertis de prix USD) ; confirmer les prix courants, **surtout AIS, airtime Iridium et propulseurs ASV‑grade**.  
* **Le règlement Microtransat est révisé chaque décembre** : vérifier impérativement les règles de l'année, les lignes de départ/arrivée et la procédure d'inscription **avant** de figer la conception.

