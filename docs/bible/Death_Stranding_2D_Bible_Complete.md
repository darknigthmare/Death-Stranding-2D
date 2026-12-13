# DEATH STRANDING 2D — DOSSIER COMPLET V2

Conception, catalogues et consignes Codex. Voir STATUS.md pour le périmètre réellement implémenté.

# DEATH STRANDING — LA LIGNE SILENCIEUSE
## Bible de production v2 — direction, systèmes et expérience complète

**Statut :** adaptation de travail, avec dossier de conception et prototype limité. Le sous-titre, les habitants locaux, la campagne et les régions sont des créations pour ce projet. La licence est considérée acquise selon la demande. Les médias officiels ne sont pas pour autant présents dans l’archive.

**Socle :** Death Stranding et les apports compatibles de Director’s Cut. Sam, BB, BRIDGES, l’Odradek, les Échoués, les MULEs et le réseau chiral conservent leur identité. Cette campagne est une réinterprétation autonome du cadre du premier jeu, pas un épisode canonique déclaré ni une suite implicite. Sam voyage avec BB en capsule ; aucune technologie ou situation de Death Stranding 2 n’est importée automatiquement. Une insertion exacte entre deux chapitres officiels exigerait une validation narrative ultérieure.

Le fichier `references/Prompt_initial_v1.md` conserve le postulat initial. La v2 précise son exécution sans déclarer ses ambitions déjà réalisées.

## 1. Le jeu en une phrase

Un porteur traverse un territoire que son corps peut parfois atteindre mais que sa cargaison ne peut pas encore franchir ; en aidant ses habitants, il transforme progressivement cet espace en un réseau de chemins fiables.

La victoire n’est pas d’avoir colorié tous les secteurs de la carte. C’est qu’une personne ait reçu ce qui lui manquait, et qu’une autre puisse ensuite refaire ce chemin plus facilement.

## 2. Trois échelles d’expérience

**La seconde :** sentir un appui, ralentir devant un obstacle, maintenir la stabilité, écouter l’Odradek. Les intentions de commande restent prioritaires. Une animation de poids ne doit pas absorber arbitrairement une interaction ou enfermer le joueur dans une chute préenregistrée.

**L’expédition :** choisir plusieurs commandes compatibles, préparer la charge, reconnaître une route, déposer un outil, atteindre un refuge, revenir autrement. Une expédition présente une question dominante et une contrainte secondaire. Elle ne cumule pas pluie, froid, délai, furtivité, batterie, ennemi et fragilité en permanence.

**La campagne :** investir dans les axes qui correspondent à ses habitudes, établir de vraies relations, comprendre la différence entre une connexion numérique et un approvisionnement effectif. Les premières routes servent jusqu’à la fin.

## 3. Le langage metroidvania

Le graphe du monde comporte des passages physiques et des états logistiques. Un nœud n’est pas simplement ouvert ou fermé. Il possède un état de visite, une couverture réseau, une alimentation et des services distincts. Une arête porte une pente, un gabarit, une limite de masse, une largeur, une direction éventuelle, des conditions d’équipement et des risques.

Le même accès peut donc être : praticable pour Sam seul ; praticable avec une charge compacte ; praticable avec un transporteur ; praticable en véhicule ; impraticable temporairement ; inconnu faute de reconnaissance.

Trois couleurs seules ne suffisent pas à transmettre cela. La carte utilise des pictogrammes et une explication textuelle : « Porteur : oui. Lot actuel : non, caisse trop longue. Retour possible par le monte-charge après réparation. »

Un verrou doit annoncer sa résolution de manière diégétique. Une galerie trop basse n’a pas une serrure colorée. Un monte-charge arrêté montre son moteur et ses niveaux. Un trajet de tyrolienne doit avoir une ligne de vue et des points d’implantation crédibles.

### Motifs de niveau obligatoires

**Boucle verticale :** accéder à pied au sommet, réparer un dispositif, ramener la cargaison par le nouvel axe.

**Boucle de gabarit :** entrée humaine courte, entrée de fret longue ; un nouvel outil réduit ensuite cette différence.

**Boucle de confiance :** un habitant ouvre son accès de maintenance après un service concret ; cela ne remplace pas les verrous techniques du reste du jeu.

**Boucle de maîtrise :** le joueur refait un danger connu avec une meilleure préparation ; la route demeure intéressante, mais le coût et l’incertitude diminuent.

**Boucle régionale :** une infrastructure relie deux axes auparavant séparés et change l’organisation de plusieurs commandes, pas uniquement celle qui l’a débloquée.

## 4. Déplacement et collisions

Unités de conception : mètres, kilogrammes et secondes. Les pixels ne constituent pas l’unité de masse ou de résistance. Valeurs initiales proposées, à mesurer : marche confortable 1,3–1,6 m/s ; course allégée 3–4 m/s ; saut court de franchissement plutôt que bond acrobatique ; taille de Sam à l’écran 18–24 % de la hauteur utile hors charge.

Le contrôleur distingue sol, montée, descente, eau, corde, échelle, rebord, glissement, chute, saisie et interaction. Chaque transition valide les mains disponibles, la charge et les appuis. Une animation commencée peut être interrompue aux fenêtres prévues ; ses déplacements ne traversent pas les murs.

Sur terrain régulier, la marche ne demande pas des corrections incessantes. L’équilibre intervient lorsque pente, hauteur de charge, adhérence et accélération créent un problème. Les avertissements sont gradués. Les erreurs lisibles peuvent être rattrapées, sauf décision manifestement dangereuse.

Dans les passages bas, distinguer le corps et l’enveloppe du chargement. S’accroupir réduit la hauteur du corps, mais ne fait pas disparaître une pile de colis. Un paquet volumineux ne se rétracte pas en ouvrant un menu.

Une chute laisse des objets à des positions récupérables ou déclenche une procédure de secours annoncée. Pas de colis obligatoire abandonné derrière une paroi non parcourable.

## 5. Cargaison et modèle de charge

Chaque objet possède : identifiant stable, propriétaire, commande, destination, masse, dimensions, orientation, fragilité, conteneur, contenu, emplacement et état de transfert. Les réserves d’une construction sont elles aussi des objets ou des stocks identifiables.

La présentation de profil montre l’occupation du dos, des hanches, des membres, des mains et des supports. Trois profils de chargement sont proposés : bas et compact ; équilibré ; accès rapide aux outils. L’automatisation explique ce qu’elle a changé et n’abandonne jamais discrètement un colis.

Le centre de masse est calculé depuis les positions des charges. Une estimation de risque normalisée peut prendre la forme :

`risque = pente × hauteur_centre_masse × charge_relative + variation_vitesse × inertie + vent_latéral × surface_exposée − stabilisation`

Il s’agit d’un modèle de jeu à calibrer, pas d’une équation biomécanique validée. Les coefficients appartiennent aux données d’équilibrage. Aucun hasard caché ne remplace l’explication d’une chute.

Le conteneur absorbe une partie des dommages. La réparation externe n’efface pas un contenu cassé. Les effets des précipitations restent séparés des impacts. Les contraintes thermiques n’existent que pour les commandes qui les annoncent.

### Transfert atomique

1. Vérifier que l’objet appartient à la source et que la destination accepte son gabarit et sa masse.
2. Réserver temporairement l’objet pour éviter deux commandes simultanées.
3. Déplacer son unique référence vers la destination.
4. Enregistrer inventaire, commande et sauvegarde dans une transaction logique.
5. Annuler proprement si une étape échoue ; ne jamais laisser un objet dans les deux inventaires.

Le jeu teste explicitement les transferts dos → casier, casier → camion, camion → sol, sol → personnage et personnage → destinataire. Une déconnexion du service asynchrone ne doit pas annuler un colis de campagne.

## 6. Équipement et progression

La progression se répartit entre **savoir**, **capacité personnelle**, **infrastructure** et **relation**. Une augmentation de confiance n’est pas un niveau de personnage magique autorisant à porter toute masse.

Les échelles et ancrages résolvent des ruptures limitées. Le constructeur chiral donne des capacités de construction dans les secteurs compatibles. Les exosquelettes spécialisent un usage : puissance, stabilité ou vitesse ; chacun conserve ses limites. Les transporteurs changent la répartition entre le corps et la charge. Les tyroliennes transforment les trajets préparés. Les équipements anti-Échoués proposent une résolution nouvelle du risque, sans rendre l’ensemble du jeu trivial.

Pour chaque outil, concevoir quatre applications : tutoriel sûr, usage principal, retour dans un ancien secteur, usage optionnel inventif. Les solutions inventives respectant la physique et le lore ne doivent pas être bloquées uniquement parce qu’elles évitent le parcours préféré du designer.

Le matériel peut être usé ou perdu. Tout outil indispensable à la campagne possède une source de remplacement atteignable, sans création infinie de ressources revendables.

## 7. Construction et entretien

Une construction possède un plan, des supports, des coûts, un emprise, une capacité et une dépendance éventuelle au réseau. Les éléments manuels et les fabrications chirales restent distincts.

Prévisualisation : afficher pente du support, charge admissible, zone d’arrivée, connexions et raison d’un refus. Une structure ne se pose pas dans une sortie, une salle de boss non compatible, une porte de mission ou une zone déjà occupée.

Le pont devient d’abord une fondation, puis une structure, puis une route fonctionnelle, enfin un ouvrage amélioré. Les phases sont sauvegardées. Une livraison de ressources partielle n’est pas perdue lorsque le joueur retourne au refuge.

Les chantiers majeurs doivent changer plusieurs trajets. Un pont réduit le temps et le risque de commandes ultérieures ; un refuge crée un palier ; une tour apporte une information ; un générateur permet une boucle avec véhicule ou équipement motorisé.

L’entretien progresse uniquement selon les règles affichées de la session. Ne pas punir l’absence du joueur par l’effondrement complet du monde à son retour. Les contributions des autres joueurs restent facultatives.

## 8. BB, perception et silence

BB n’est pas une réserve de sorts. Sa présence est perceptible par des réactions, des regards, des sons, le comportement de Sam et des moments de réconfort. Une petite collision ne doit pas déclencher trente secondes d’interruption obligatoire.

L’Odradek reste attaché au personnage, possède une orientation et des codes de proximité. Il ne transforme pas l’ensemble de la carte en vision omnisciente. Une alternative visuelle et textuelle existe pour les informations sonores essentielles.

La lecture latérale distingue : manifestations d’ambiance au fond ; présences proches non encore localisées ; Échoués réellement dangereux sur le plan jouable. La profondeur artistique ne justifie jamais une attaque instantanée d’un décor réputé inoffensif.

Une réserve de souffle épuisée force à reprendre sa respiration, mais laisse un court avertissement et des possibilités de repli. La discrétion combine vitesse, respiration, bruit de charge et observation ; elle n’est pas une simple touche d’invisibilité.

## 9. IA humaine et surnaturelle

Les MULEs poursuivent les cargaisons, tentent de les récupérer, les stockent et gardent les dépôts. Des ennemis humains létaux ont une logique distincte, des armes annoncées et des conséquences particulières. Les équipes amicales ont leurs routes, leurs pauses et leurs demandes.

L’IA partage la même géographie que le joueur. Elle peut utiliser certains accès selon ses capacités, mais ne marche pas à travers une paroi. Une caisse volée est attachée à un porteur ou à un dépôt dans le registre du monde.

Les Échoués suivent une progression : présence → recherche → proximité → saisie → éventuelle crise majeure. Une résolution par fuite est testée aussi sérieusement qu’une victoire au combat. Une capture conserve un traitement cohérent de la cargaison.

Le budget de tension limite les crises simultanées. Une longue infiltration est suivie d’un espace de respiration. L’ennemi ne réapparaît pas derrière Sam uniquement pour rentabiliser un outil fraîchement débloqué.

## 10. Combat : de l’espace, pas seulement des dégâts

Chaque arme doit avoir une fonction que les autres ne remplissent pas aussi bien. Le strand, les armes non létales et les moyens hématiques ne sont pas des habillages d’un même projectile.

En visée latérale, les impacts correspondent au plan jouable et les angles sont lisibles. La pile n’est pas ignorée par les réactions et les transitions d’animation. Aucun tir ne traverse un bâtiment opaque simplement parce que l’adversaire est près du bord de l’écran.

Un affrontement intéressant combine objectif et position : protéger un accès, récupérer une charge, déplacer un patient, préserver l’alimentation ou ouvrir une fuite. La campagne ne pose pas un boss à la fin de chaque région.

## 11. Mort et transformations

Le rapatriement, les morts ordinaires, les saisies et les annihilations ne sont pas interchangeables. Les conditions exactes de l’adaptation doivent être vérifiées contre les références retenues. Aucune innovation mécanique ne doit être présentée comme une règle officielle.

Utiliser des variantes de terrain préparées pour les grandes transformations. Après application, vérifier l’accessibilité du graphe critique et la localisation des objets indispensables. Une transformation ne peut pas supprimer l’unique destinataire vivant ou la seule sortie.

Les corps liés à des conséquences temporelles sont identifiés, localisés et accompagnés d’une procédure réalisable. Rien ne progresse lorsque le solo est en pause. Un échec narratif explicitement irrécupérable revient à un point de reprise sûr, au lieu de corrompre définitivement la campagne.

## 12. Réseau social et hors ligne

La campagne complète est possible en solo hors ligne. Le service asynchrone peut apporter un sous-ensemble de structures, de signes et de livraisons, après filtrage par progression, version et compatibilité du terrain.

Les autres joueurs n’ouvrent pas à distance une région dont la mécanique n’a pas été apprise. Les structures incompatibles sont ignorées proprement. Le joueur peut masquer une contribution gênante. Une simulation locale est nommée comme telle ; elle ne produit pas de faux pseudonymes prétendument connectés.

Le prototype de l’archive n’implémente aucun backend social. Son menu ne doit jamais prétendre le contraire.

## 13. Progression narrative

Le conflit original oppose un réseau qui confirme et des personnes qui attendent. Les messages répétés ne prouvent pas une résurrection. L’enquête révèle des automatismes, des erreurs et des décisions humaines, au milieu de phénomènes surnaturels qui restent ceux de l’univers.

La campagne comporte sept mouvements : absence de réponses ; routes mensongères ; découverte des archives répétées ; reconstruction de la confiance ; réseau sans approvisionnement ; expédition finale ; réponse authentique et épilogue.

Les fins ne reposent pas sur un choix rouge/bleu au dernier terminal. Elles lisent des faits accomplis : communautés soutenues, axes secondaires rétablis, secours préparés, archives préservées et fausses confirmations retirées du système actif. La fin minimale reste une vraie conclusion, pas une punition qui annule la campagne.

## 14. Rythme, durée et limites de contenu

Le contenu cible comprend 10 régions, 160 secteurs conçus à la main, 30 commandes principales, 45 secondaires écrites, 4 centres et 24 installations locales. Les contrats systémiques n’entrent qu’après validation de la variété des missions écrites.

Les 25–35 heures de campagne et 45–60 heures d’exploration approfondie sont des objectifs de production. Les listes de secteurs ne prouvent aucune durée. Mesurer première traversée, retour, répétition et temps de préparation séparément.

Sur un trajet déjà connu, le gain de maîtrise doit être tangible. Ne pas compenser ce gain par l’apparition constante de nouveaux barrages. Les périodes calmes font partie de l’expérience.

## 15. Interface, accessibilité, sauvegarde

Un écran de jeu, pas un tableau de bord. Les outils de production, tables d’équilibrage, listes de données et profils de performance restent séparés.

Le HUD courant privilégie endurance, charge utile, BB et contexte immédiat. La carte et les préparatifs contiennent le détail. Les menus montrent les vraies conséquences des actions ; le bouton « livrer » ne répare pas un pont par un simple effet de confetti.

Accessibilité : aides indépendantes à l’équilibre, à la furtivité et à la lecture ; sous-titres complets ; commandes reconfigurables ; alternatives aux pressions répétées ; réduction des flashes, du bougé et des précipitations visuelles. L’aide au déplacement ne modifie pas la position des quêtes.

La sauvegarde utilise version, identifiants stables, transactions et copie de récupération. Elle conserve cargos, structures, missions, véhicules, rencontres, options et progression locale. Les migrations sont testées sur des fichiers antérieurs.

## 16. Définition du rendu réaliste final

La cible est un jeu latéral moderne, détaillé et crédible, pas du pixel art. Les personnages sont des représentations entières cohérentes. Les pièces supplémentaires s’attachent à des repères stables ; les membres du corps ne sont pas un assemblage visible de styles différents.

Le corps de Sam conserve sa silhouette, ses proportions, la position de BB, l’Odradek et les asymétries de sa tenue. Les allers gauche/droite ne doivent pas inverser incorrectement les éléments qui exigent des vues spécifiques.

Chaque environnement utilise plusieurs plans indépendants et un éclairage cohérent. Le terrain de collision coïncide avec ses arêtes visibles. Les caches sont intentionnelles et deviennent transparentes lorsqu’elles empêchent de lire une action.

La texture ne doit pas tout résoudre : il faut aussi des volumes, des appuis, de vraies entrées, des chemins praticables, des sous-zones et des retours. L’image de concept est une cible d’ambiance, pas un niveau directement jouable.

## 17. Ordre de production

Premier lot : déplacement, cargaison et aller-retour du littoral. Deuxième lot : verticale complète des seize secteurs R01, avec collisions et sprites de production. Troisième lot : deux régions contrastées pour tester que la grammaire ne produit pas le même niveau sous une autre couleur. Quatrième lot : véhicules, IA complètes et persistance. Cinquième lot : campagne entière. Sixième lot : finition, accessibilité, performances et éventuel social asynchrone.

Un lot n’est accepté qu’avec critères mesurés, tests exécutés et médias manquants identifiés. « Prévu », « prototypé », « intégré », « testé » et « validé » ne sont pas des synonymes.


---

# Atlas de production — 10 régions / 160 secteurs

Chaque fiche ci-dessous est une spécification à construire. Le prototype réduit utilise huit scènes autonomes et ne contient pas ces 160 secteurs. Les noms de lieux sont des créations pour l’adaptation, non des toponymes officiels.

## Géographie générale

R01 → R02. R02 ouvre R03 et R04. Ces branches rejoignent R05. R05 ouvre R06 et R07. R06 rejoint R09 ; R07 rejoint R08. R08 et R09 atteignent R10. Des liaisons transversales dépendent des travaux, jamais d’une téléportation de cargos.

## Règle de coupe

Chaque secteur reçoit une emprise métrique, une altitude de référence, ses sorties nommées, ses contraintes de charge et une coupe avant le dessin final. Les listes ne signifient pas une succession linéaire obligatoire. Chaque région doit avoir deux boucles, un embranchement facultatif et une liaison logistique distincte du passage humain.

## R01 — La Côte effondrée

**Matières et paysage :** Littoral noir, falaises stratifiées, pluie oblique, ouvrages en béton rongés par le sel.

**Action régionale :** Comprendre le gabarit du chargement et créer le premier retour direct.

**Repère invariant :** Viaduc brisé visible depuis l’arrivée et depuis la grotte inférieure.

### R01-S01 — Arrivée BRIDGES

Recevoir deux filtres. Le terminal cadre au loin le viaduc ; une caisse d’essai permet de réorganiser sans risque.

### R01-S02 — Rampe littorale

Introduire une pente humide suivie d’un replat. La stabilisation n’est nécessaire que sur la pente, jamais imposée partout.

### R01-S03 — Le ravin

Montrer les deux rives et le support du futur franchissement. L’échelle disponible est objectivement trop courte.

### R01-S04 — Accès de secours

Entrée de galerie signalée par un éclairage et une plaque de maintenance ; retour visible avant la descente.

### R01-S05 — Grotte haute

Plafond bas sous une conduite. Le chargement compact passe ; une pile verticale coince sans écraser les colis.

### R01-S06 — Grotte basse

Détour légèrement plus long avec traces d’un ancien porteur et une archive facultative, puis retour vers le conduit.

### R01-S07 — Galerie de service

Vanne non indispensable à ouvrir depuis ce côté. Elle devient un raccourci après la réparation de la pompe.

### R01-S08 — Sous la cascade

La chute d’eau masque visuellement un accès, mais le scan révèle son cadre métallique et une signalétique.

### R01-S09 — Station de pompage

Salle sèche avec casier. La commande locale demande le module obtenu à la livraison ; l’entrée reste visitable auparavant.

### R01-S10 — Quai de maintenance

Premier abri de repos. Les accès à la pompe, au rivage et à la pente sont tous localisés dans le même volume.

### R01-S11 — Abri du porteur

Rencontrer le premier porteur de retour ; sa traversée future du pont témoigne de son utilité.

### R01-S12 — Camp abandonné

Retrouver un journal et des traces de caisse traînée. Aucun combat tutoriel obligatoire.

### R01-S13 — Pente du viaduc

Première proximité d’Échoués : zone d’observation sûre, passage lent, puis repli visible.

### R01-S14 — Terminal isolé

Livrer physiquement les filtres. L’arrivée de l’eau et une voix humaine remplacent le simple écran de récompense.

### R01-S15 — Raccord routier

Accéder à la rive est du ravin ; construire sur les fondations existantes sans oublier le coût matériel.

### R01-S16 — Belvédère du retour

Voir simultanément le terminal éclairé, la pompe et le pont. Revenir au point de départ sans répéter les grottes.

## R02 — La Vallée des confluents

**Matières et paysage :** Cours d’eau tressés, terrasses, pylônes et parcelles cultivées.

**Action régionale :** Lire le courant et arbitrer passage direct, pont et détour par les vannes.

**Repère invariant :** Trois confluents convergent vers une station visible en aval.

### R02-S01 — Digue amont

Observer trois niveaux d’eau et consulter une règle graduée avant de descendre.

### R02-S02 — Terrasse du limnimètre

Raccorder une mesure locale ; les prévisions deviennent plus précises, sans supprimer les crues.

### R02-S03 — Gué de gravier

Traverser à faible charge ; poser les colis évite une dérive lors d’une montée du courant.

### R02-S04 — Sous les passerelles

Passage sec mais bas, impropre aux charges longues.

### R02-S05 — Ferme du confluent

Première livraison de semences protégées ; serre visible après réparation.

### R02-S06 — Chenal de dérivation

Deux vannes modifient un passage précis, pas toute la rivière par magie.

### R02-S07 — Galerie de drainage

Retour sous la digue ; fermeture de crue annoncée à l’entrée.

### R02-S08 — Maison des pompes

Changer une alimentation tout en gardant une issue hors d’eau.

### R02-S09 — La rive emportée

Choisir un ouvrage ou un détour ; aucun saut à l’aveugle.

### R02-S10 — Refuge des crues

Observer la fenêtre météo et entreposer une cargaison lourde.

### R02-S11 — Pont des trois piles

Contribuer progressivement aux trois appuis avant d’ouvrir l’axe de véhicules.

### R02-S12 — Jardin des terrasses

Relier les exploitations sans labourer les cultures avec les camions.

### R02-S13 — Ancienne écluse

Secret narratif derrière un mécanisme accessible depuis la galerie.

### R02-S14 — Col du verger

Sortie vers la forêt et premier aperçu de la canopée.

### R02-S15 — Piste des silos

Branche vers les plaines ; les antennes MULEs se dessinent au fond.

### R02-S16 — Belvédère des eaux

Comparer l’itinéraire sauvage au réseau de passerelles reconstruit.

## R03 — La Forêt sous les précipitations

**Matières et paysage :** Troncs massifs, ravines, installations de surveillance et brume au ras des racines.

**Action régionale :** Choisir entre une route basse discrète et des passerelles hautes exposées.

**Repère invariant :** Tour scientifique au-dessus de la canopée, jamais déplacée arbitrairement entre écrans.

### R03-S01 — Orée des pluies

Repérer les premiers arbres porteurs et la ligne scientifique ancienne.

### R03-S02 — Racines fendues

Équilibre et gabarit entre les racines, pas de plateformes végétales flottantes.

### R03-S03 — Ravin des troncs

Un tronc couché possède une charge admissible affichée par le scan.

### R03-S04 — Poste sylvicole

Réparer la balise et déposer du matériel avant l’infiltration.

### R03-S05 — Sentier des empreintes

Échoués observables depuis un point protégé avant de s’engager.

### R03-S06 — Souche creuse

Petite cache de données facultative, inaccessible au transporteur flottant.

### R03-S07 — Couloir des fougères

La hauteur des caisses affecte la dissimulation.

### R03-S08 — Plateforme scientifique

Passerelle ancrée autour d’un arbre épais, avec accès de maintenance.

### R03-S09 — Ligne de canopée

Chemin haut possible après remise en service des supports, soumis au vent.

### R03-S10 — Serre envahie

Récupérer un échantillon sans confondre la flore ordinaire et les traces chirales.

### R03-S11 — Ruisseau de résine

Traversée lente et détour sec qui revient plus haut.

### R03-S12 — Laboratoire bas

Accès inférieur sous le laboratoire visible depuis la canopée.

### R03-S13 — Tunnel racinaire

Petit raccourci réservé aux charges compactes.

### R03-S14 — Tour des observations

Longue ascension divisible en paliers sûrs, aucun épuisement obligatoire.

### R03-S15 — Lisière industrielle

Les arbres deviennent rares tandis que les conduites gagnent le terrain.

### R03-S16 — Passerelle du retour

Relier la tour au poste sylvicole et accélérer les commandes suivantes.

## R04 — Les Hautes plaines des MULEs

**Matières et paysage :** Plateaux ouverts, herbes hautes, silos, hangars et postes de surveillance.

**Action régionale :** Récupérer des cargaisons plutôt que nettoyer systématiquement des camps.

**Repère invariant :** Alignement des silos et tour radar locale.

### R04-S01 — Crête des capteurs

Voir la couverture des capteurs depuis le sommet sans être déjà pris dedans.

### R04-S02 — Route des moissonneuses

Accès roulant rapide mais surveillé.

### R04-S03 — Fossé d’irrigation

Approche basse ; gabarit de charge et visibilité interagissent.

### R04-S04 — Silo occidental

Point d’observation et destination d’un colis égaré.

### R04-S05 — Hangar des porteurs

Retrouver un transport volé, vérifier son inventaire avant de partir.

### R04-S06 — Prairie haute

La pile de caisses dépasse de l’herbe si le joueur ignore le chargement.

### R04-S07 — Cercle des antennes

Infiltrer par les limites de couverture au lieu de désactiver le monde entier.

### R04-S08 — Dépôt confisqué

Colis uniques attribués à leurs propriétaires ; aucune ressource infinie.

### R04-S09 — Citerne suspendue

Détour vertical pour Sam seul, pas une route de camion.

### R04-S10 — Atelier sous le silo

Neutraliser une alimentation locale puis revenir au hangar.

### R04-S11 — Piste de poursuite

Échapper par un virage et un abri plutôt que par une arène verrouillée.

### R04-S12 — Relais agricole

Refuge dont les livraisons améliorent l’information sur les patrouilles.

### R04-S13 — Tunnel de stockage

Liaison de retour entre atelier et fossé.

### R04-S14 — Convoi arrêté

Grande opération facultative et cargos à récupérer en plusieurs rotations.

### R04-S15 — Entrée du bassin

Route de fret vers les usines, avec gabarit annoncé.

### R04-S16 — Coulée des céréales

Raccord à la vallée une fois un portail mécanique réparé.

## R05 — Le Bassin industriel

**Matières et paysage :** Halls, rails, grues, pylônes et grands monte-charges.

**Action régionale :** Séparer circulation humaine et circulation de fret, puis les reconnecter.

**Repère invariant :** Grue portique centrale et cheminée de la centrale.

### R05-S01 — Triage extérieur

Découvrir un faisceau de voies et les limites du transporteur chargé.

### R05-S02 — Galerie de contrôle

Sam passe seul ; les colis restent dans le hall et sont localisés.

### R05-S03 — Hall des balances

Peser un lot et choisir sa répartition avant le monte-charge.

### R05-S04 — Montée technique

Atteindre la salle électrique par des échelles fixes.

### R05-S05 — Salle des disjoncteurs

Remise sous tension partielle ; aucun équipement gratuit.

### R05-S06 — Puits du monte-charge

Transporter le module trop long pour les galeries.

### R05-S07 — Passerelle des convoyeurs

Itinéraire humain au-dessus de la voie de fret.

### R05-S08 — Atelier froid

Refuge principal C02 et atelier de réparation.

### R05-S09 — Quai englouti

Grande rencontre avec retour de goudron et issues préétablies.

### R05-S10 — Grue portique

Déplacer une charge entre deux plateformes par une commande lisible.

### R05-S11 — Réserve de matériaux

Stocks finis liés aux travaux ; pas de coffre qui repop instantanément.

### R05-S12 — Poste d’expédition

Réorienter les colis vers les bons destinataires.

### R05-S13 — Galerie de vapeur

Route temporairement fermée et détour clairement indiqué.

### R05-S14 — Sortie des crêtes

Première ascension vers la neige avec une station de préparation.

### R05-S15 — Bretelle urbaine

Route vers la ville et vue sur les tours effondrées.

### R05-S16 — Anneau logistique

Raccourci majeur joignant les deux entrées précédentes au dépôt central.

## R06 — Les Crêtes blanches

**Matières et paysage :** Arêtes, névés, corniches et refuges météorologiques.

**Action régionale :** Préparer l’expédition et placer des relais de déplacement, sans acrobaties.

**Repère invariant :** Sommet fourchu et observatoire haut constamment orientés.

### R06-S01 — Pied du col

Contrôle des bottes et de l’énergie avant de quitter les services.

### R06-S02 — Ligne pare-avalanche

Chemin stable sous les protections, mais plus long.

### R06-S03 — Corniche du vent

Rafales annoncées par neige et son ; stabilisation aux moments utiles.

### R06-S04 — Refuge inférieur

Dépôt de réserves et premier vrai palier de l’ascension.

### R06-S05 — Traversée du névé

La visibilité décroît progressivement ; balises laissées par le joueur utiles au retour.

### R06-S06 — Passage des câbles

Grimper avec un ancrage approprié et les mains disponibles.

### R06-S07 — Abri des instruments

Livrer des mesures sans perdre le trajet dans un menu complexe.

### R06-S08 — Faille bleue

Détour bas servant d’abri, pas de gouffre mortel invisible.

### R06-S09 — Plateau des antennes

Pose possible d’une tyrolienne si couverture et portée sont valides.

### R06-S10 — Refuge supérieur

Retrouver un habitant qui compare données et réalité du col.

### R06-S11 — Couloir de fonte

Itinéraire alternatif après dégel simulé uniquement dans la session.

### R06-S12 — Tour des vents

Ligne de vue vers les observatoires, avec point d’implantation annoncé.

### R06-S13 — Ancienne galerie

Raccord au bassin réservé aux charges compactes.

### R06-S14 — Crête des signaux

Connecter le relais local, sans confondre connexion et alimentation.

### R06-S15 — Col oriental

Accès vers R09 et expédition de modules volumineux.

### R06-S16 — Descente restaurée

Retour en tyroliennes ou passage piéton selon le matériel investi.

## R07 — La Ville du cratère

**Matières et paysage :** Façades, parkings, métros, fondations et traces de l’ancienne annihilation.

**Action régionale :** Comprendre la coupe d’une ville et remettre en service sa circulation verticale.

**Repère invariant :** Tour fendue, gare et rebord du cratère se répondent.

### R07-S01 — Périphérique sectionné

Arrivée au niveau des toits bas ; voir la rue sous soi.

### R07-S02 — Parking en spirale

Descente en plusieurs sous-zones alignées, cargaison longue possible.

### R07-S03 — Rue des messages

Archives associées aux vitrines et habitants, pas jetées au hasard.

### R07-S04 — Hall de la tour fendue

Rez-de-chaussée avec sorties visibles et cage technique.

### R07-S05 — Escalier de secours

Accès humain à l’étage où le monte-charge est arrêté.

### R07-S06 — Étage des réserves

Charge impossible à sortir avant remise en service du lift.

### R07-S07 — Cage d’ascenseur

Module accessible depuis le palier ; verrou fondé sur l’état mécanique.

### R07-S08 — Clinique basse

Centre C03 et patient impossible à porter par la cheminée technique.

### R07-S09 — Bouches de métro

Descente vers les voies sans téléportation géographique.

### R07-S10 — Quai des archives

Historique local avec messages répétés datés correctement.

### R07-S11 — Tunnel de ventilation

Route de contournement discrète vers la station suivante.

### R07-S12 — Station ensevelie

Dégager une issue sans faire disparaître une masse de béton gratuitement.

### R07-S13 — Cour des toitures

Boucle haute avec pontages entre bâtiments réellement proches.

### R07-S14 — Rebord du cratère

Observation et limite infranchissable, pas de pont de dix mètres sur un kilomètre.

### R07-S15 — Sortie portuaire

Route vers le lac noir et ses équipements de quai.

### R07-S16 — Métro rétabli

Liaison durable vers la périphérie et la clinique.

## R08 — Le Lac noir

**Matières et paysage :** Rives, goudron, coques immobilisées et terminaux de navigation.

**Action régionale :** Traverser par une chaîne de points sûrs en préservant un lot lourd.

**Repère invariant :** Cargo échoué incliné et tour du phare.

### R08-S01 — Rive du goudron

Montrer les surfaces sûres et expliquer leur différence avec le goudron.

### R08-S02 — Pontons supérieurs

Petite route de Sam, capacité de fret limitée.

### R08-S03 — Douanes désertes

Casier et demandeur de l’expédition portuaire.

### R08-S04 — Flanc du cargo

Passage extérieur avec support identifiable.

### R08-S05 — Entrepont sec

Refuge partiel et archive sur les approvisionnements falsifiés.

### R08-S06 — Salle des pompes du navire

Mécanisme permettant de stabiliser un passage local.

### R08-S07 — Ponton arraché

Choisir les éléments à acheminer pour créer une liaison.

### R08-S08 — Tour du phare

Observer les étapes de la traversée avant de s’engager.

### R08-S09 — Bassin sans rive

Grande rencontre : plateformes testées, pas de terrain procédural impossible.

### R08-S10 — Épave centrale

Abri intermédiaire et dépôt physique des lots.

### R08-S11 — Grue du large

Basculer la plateforme de fret sur ses appuis.

### R08-S12 — Quai oriental

Arrivée sûre permettant de réorganiser les charges.

### R08-S13 — Galerie portuaire

Raccourci terrestre vers la ville, lorsque l’accès est réparé.

### R08-S14 — Station des sondes

Données d’environnement utiles à la préparation finale.

### R08-S15 — Route du relais

Sortie vers R10, coût du transport lourd clairement annoncé.

### R08-S16 — Promontoire du retour

Observer les feux du phare et les points sûrs désormais reliés.

## R09 — Les Observatoires isolés

**Matières et paysage :** Antennes, câbles, chambres de calibration et longs escarpements.

**Action régionale :** Faire correspondre un réseau qui transmet à des sites réellement ravitaillés.

**Repère invariant :** Trois antennes formant une ligne vers l’horizon.

### R09-S01 — Arrivée des balises

Les données annoncent une activité que la porte fermée contredit.

### R09-S02 — Abri des transmissions

Centre C04, informations et matériaux réellement disponibles.

### R09-S03 — Piste des techniciens

Approche piétonne vers la première antenne.

### R09-S04 — Observatoire A

Rétablir alimentation locale sans prétendre avoir réparé tout le réseau.

### R09-S05 — Tranchée des câbles

Itinéraire bas, humide et étroit, utile au retour seul.

### R09-S06 — Cage d’entretien

Installer un mécanisme pour les pièces trop longues.

### R09-S07 — Observatoire B

Comparer messages récents et archives répétées.

### R09-S08 — Plateforme de calibration

Porter un instrument horizontalement, avec plateau de repose.

### R09-S09 — Relais de secours

Soutenir une installation indépendante pour éviter un point unique de panne.

### R09-S10 — Couloir des vents froids

Rafales et gabarit ; une batterie lourde ne se transporte pas comme un document.

### R09-S11 — Observatoire C

Lire le journal source et identifier l’erreur de procédure humaine.

### R09-S12 — Chambre des archives

Choisir conserver les témoignages tout en supprimant les faux accusés actifs.

### R09-S13 — Plateforme de fret

Préparer le lot final en vérifiant les chemins praticables.

### R09-S14 — Liaison de l’horizon

Raccorder au dernier relais sans téléportation des ressources.

### R09-S15 — Route des équipes

Raccourci vers le col destiné aux secours.

### R09-S16 — Belvédère des antennes

Les trois appareils fonctionnent, mais l’approvisionnement reste l’objectif humain.

## R10 — Le Relais de l’horizon

**Matières et paysage :** Complexe isolé, logements, hall de fret et infrastructure principale.

**Action régionale :** Combiner trajet, charge, communautés et systèmes appris durant la campagne.

**Repère invariant :** Antenne centrale visible dès les derniers cols.

### R10-S01 — Approche de l’horizon

Arriver par le lac ou les observatoires, avec des contraintes différentes.

### R10-S02 — Porte de maintenance

Accès humain permanent garantissant une issue de repli.

### R10-S03 — Hall de fret silencieux

Constater le décalage entre manifestes et réserves réelles.

### R10-S04 — Logements du relais

Rencontrer les survivants avant la bataille, pas après leur réduction à des objectifs.

### R10-S05 — Dispensaire d’urgence

Répartir les priorités de secours sans tuer hors champ sur une minuterie cachée.

### R10-S06 — Galerie des conduites

Accès de calibration plus court mais incompatible avec les grands colis.

### R10-S07 — Chambre d’alimentation

Installer un élément puis revenir chercher le suivant.

### R10-S08 — Ascenseur principal

Réparer le transport vertical pour la dernière charge.

### R10-S09 — Plateforme extérieure

Climat et menace, deux issues lisibles.

### R10-S10 — Refuge intermédiaire

Dernier point de sauvegarde sûr sans redonner des ressources infinies.

### R10-S11 — Salle du réseau

Valider données et destinataires, puis lancer la reprise contrôlée.

### R10-S12 — Ligne sous pression

Séquence de tension logistique, pause solo toujours possible.

### R10-S13 — Terrasse de l’antenne

Grande confrontation avec objectif de liaison, non simple jauge de boss.

### R10-S14 — Dernier raccord

Action matérielle finale nécessitant les éléments réellement amenés.

### R10-S15 — Salle des réponses

Messages de communautés dépendant des missions réellement réalisées.

### R10-S16 — Chemin de l’épilogue

Redescendre par le réseau restauré ; exploration après la fin disponible.


---

# Catalogue narratif — 30 commandes principales et 45 secondaires

Les objectifs, destinataires et effets sont définis. Les dialogues complets, scripts de scène, durées et animations restent à produire. Les relations Mxx représentent des prérequis de conception, pas des sauvegardes exécutables. « | » signifie l’une des branches ; « & » les deux. M00 est le départ.

## M01 — Deux filtres, aucune réponse

**Région :** R01 · **Prérequis :** M00

**Demande :** Station BRIDGES → Terminal isolé

**Charge :** Deux filtres de 18 et 16 kg ; forte sensibilité aux chocs.

**Action jouable :** Passer le ravin par la galerie compacte ; le chemin extérieur devient le retour.

**Résultat durable :** L’eau revient au terminal ; module de pompage reçu.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M02 — Rendre le passage

**Région :** R01 · **Prérequis :** M01

**Demande :** Terminal isolé → Station de pompage puis ravin

**Charge :** Module de 12 kg, puis éléments de franchissement de 30 kg.

**Action jouable :** Revenir avec une cargaison différente ; installer puis transporter les éléments réellement confiés.

**Résultat durable :** Pompe, accès technique et pont durable.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M03 — Le niveau des eaux

**Région :** R02 · **Prérequis :** M02

**Demande :** Refuge des crues → Terrasse du limnimètre

**Charge :** Instrument de mesure fragile et batterie.

**Action jouable :** Choisir la rive et conserver une réserve pour le retour ; prise de mesure à pied.

**Résultat durable :** Prévisions locales et accès au gué.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M04 — La rive opposée

**Région :** R02 · **Prérequis :** M03

**Demande :** Médecin du littoral → Ferme du confluent

**Charge :** Médicaments protégés et caisse de consommables.

**Action jouable :** Gué léger en deux passages ou détour sec avec tout le lot.

**Résultat durable :** La ferme devient un point de dépôt.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M05 — La première récolte

**Région :** R02 · **Prérequis :** M04

**Demande :** Cultivatrice → Pont des trois piles

**Charge :** Matériaux du premier appui puis semences.

**Action jouable :** La préparation du passage sert une commande humaine immédiate.

**Résultat durable :** Deux branches R03/R04 ouvertes ; ressources agricoles.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M06 — Au-dessus des empreintes

**Région :** R03 · **Prérequis :** M05

**Demande :** Observatrice forestière → Plateforme scientifique

**Charge :** Capteur et support long.

**Action jouable :** Sam peut atteindre la plateforme avant son matériel ; rétablir la ligne de passerelles.

**Résultat durable :** Route haute praticable et données sur le secteur.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M07 — L’air entre les arbres

**Région :** R03 · **Prérequis :** M06

**Demande :** Poste sylvicole → Laboratoire bas

**Charge :** Cartouche de prélèvement à garder stable.

**Action jouable :** Première traversée infestée longue, avec points de reprise du souffle.

**Résultat durable :** Rapport local réel contredisant les confirmations automatiques.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M08 — Les colis qui reviennent

**Région :** R04 · **Prérequis :** M05

**Demande :** Relais agricole → Dépôt confisqué

**Charge :** Trois caisses identifiables de destinataires différents.

**Action jouable :** Observation, infiltration ou neutralisation non létale ; limiter le bruit de la pile.

**Résultat durable :** Preuve d’un détournement et restitution traçable.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M09 — Le hangar des absents

**Région :** R04 · **Prérequis :** M08

**Demande :** Mécanicienne des plaines → Hangar des porteurs

**Charge :** Pièce d’alimentation de véhicule.

**Action jouable :** Récupérer puis entretenir le véhicule, plutôt que le faire apparaître en récompense.

**Résultat durable :** Première possibilité de transport motorisé régional.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M10 — Le poids d’un bâtiment

**Région :** R05 · **Prérequis :** M07|M09

**Demande :** Atelier froid → Salle des disjoncteurs

**Charge :** Module de commande accessible à pied, puis transformateur long.

**Action jouable :** Monter seul, redémarrer le monte-charge, redescendre chercher la charge.

**Résultat durable :** Centre C02 rétabli ; routes des crêtes et de la ville accessibles.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M11 — Un quai sous le goudron

**Région :** R05 · **Prérequis :** M10

**Demande :** Chef d’atelier → Quai englouti

**Charge :** Évacuation d’un lot critique et d’un porteur.

**Action jouable :** Grande rencontre ; conserver la voie d’évacuation, ne pas enfermer les cargos dans le combat.

**Résultat durable :** Lot sauvé, dépôt utilisable après dissipation.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M12 — Les chiffres du triage

**Région :** R05 · **Prérequis :** M11

**Demande :** Archiviste → Poste d’expédition

**Charge :** Manifestes matériels et stockage de données.

**Action jouable :** Comparer les bons transportés à des arrivées physiques ; pas un piratage omnipotent.

**Résultat durable :** Découverte des réponses archivées répétées.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M13 — Avant la neige

**Région :** R06 · **Prérequis :** M12

**Demande :** Technicienne météo → Refuge inférieur

**Charge :** Batterie et protections du refuge.

**Action jouable :** Préparer l’ascension et laisser un stock de retour.

**Résultat durable :** Abri inférieur opérationnel.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M14 — Une lumière au col

**Région :** R06 · **Prérequis :** M13

**Demande :** Refuge inférieur → Refuge supérieur

**Charge :** Source lumineuse et alimentation.

**Action jouable :** Rafales, choix de corniche ou galerie ; alternance de paliers sûrs.

**Résultat durable :** Balises éclairées et route des équipes.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M15 — Une route dans le ciel

**Région :** R06 · **Prérequis :** M14

**Demande :** Équipe des crêtes → Plateau des antennes

**Charge :** Matériaux de deux installations compatibles.

**Action jouable :** Vérifier couverture, portée et ligne de vue ; garder une alternative piétonne.

**Résultat durable :** Réseau de tyroliennes préparé pour les retours.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M16 — La ville par-dessous

**Région :** R07 · **Prérequis :** M12

**Demande :** Clinique basse → Hall de la tour fendue

**Charge :** Équipement médical volumineux.

**Action jouable :** Sam entre par l’escalier, le fret par l’ascenseur ; réparer ce dernier.

**Résultat durable :** Centre C03 et premier ascenseur rétablis.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M17 — Ceux du sous-sol

**Région :** R07 · **Prérequis :** M16

**Demande :** Clinique basse → Station ensevelie

**Charge :** Transport d’un patient et de son appareil.

**Action jouable :** La route de secours doit accepter le gabarit du patient ; pas de conduit étroit.

**Résultat durable :** Patient secouru, trajet de métro reconnu.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M18 — La voix datée d’hier

**Région :** R07 · **Prérequis :** M17

**Demande :** Archiviste → Quai des archives

**Charge :** Archive horodatée et relevé de réception.

**Action jouable :** Trouver la source d’un message répété, sans déclarer la résurrection numérique canonique.

**Résultat durable :** La falsification locale est documentée.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M19 — Une rive pour demain

**Région :** R08 · **Prérequis :** M18

**Demande :** Gardienne du phare → Pontons supérieurs

**Charge :** Balises et pièces de ponton.

**Action jouable :** Installer une chaîne de points sûrs ; scanner avant d’avancer la charge.

**Résultat durable :** Accès au cargo et à son entrepont.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M20 — La traversée noire

**Région :** R08 · **Prérequis :** M19

**Demande :** Douanes désertes → Quai oriental

**Charge :** Trois modules répartissables, aucun sans valeur.

**Action jouable :** Traversée sous menace, dépôts intermédiaires, recalcul de la route au changement de terrain.

**Résultat durable :** Sortie R08 → R10 ouverte.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M21 — Le manifeste du large

**Région :** R08 · **Prérequis :** M20

**Demande :** Survivant de l’entrepont → Station des sondes

**Charge :** Données source et matériel de sonde.

**Action jouable :** Rapporter le document par la route construite plutôt que refaire une arène.

**Résultat durable :** Dernière preuve du décalage entre données et ravitaillement.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M22 — Trois observatoires

**Région :** R09 · **Prérequis :** M15

**Demande :** Abri des transmissions → Observatoires A, B et C

**Charge :** Trois kits différents : alimentation, calibration, stockage.

**Action jouable :** Les objectifs peuvent se faire dans plusieurs ordres mais chaque site a une contrainte de fret propre.

**Résultat durable :** Centre C04 et observatoires réellement alimentés.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M23 — Les vivants dans le rapport

**Région :** R09 · **Prérequis :** M22

**Demande :** Responsable du relais → Chambre des archives

**Charge :** Registres et confirmations humaines.

**Action jouable :** Faire valider les présences réelles sans effacer les témoignages historiques.

**Résultat durable :** Procédure de remise en service corrigée.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M24 — L’autre alimentation

**Région :** R09 · **Prérequis :** M23

**Demande :** Technicienne météo → Relais de secours

**Charge :** Alimentation indépendante lourde.

**Action jouable :** Installer une redondance utile à la dernière mission ; aucune source d’énergie infinie.

**Résultat durable :** Route de secours vers l’horizon.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M25 — Le lot de l’horizon

**Région :** R10 · **Prérequis :** M21&M24

**Demande :** Centres C02/C04 → Hall de fret silencieux

**Charge :** Lot final en plusieurs sous-colis, manifeste vérifiable.

**Action jouable :** Acheminer par le lac, le col ou plusieurs rotations selon les travaux accomplis.

**Résultat durable :** Réserves finales physiquement présentes.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M26 — Une place pour chacun

**Région :** R10 · **Prérequis :** M25

**Demande :** Habitants du relais → Logements et dispensaire

**Charge :** Consommables de soins et rations.

**Action jouable :** Séquence calme avant la crise ; les bénéficiaires prennent la parole.

**Résultat durable :** Priorités de secours documentées.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M27 — Le dernier monte-charge

**Région :** R10 · **Prérequis :** M26

**Demande :** Techniciens du relais → Ascenseur principal

**Charge :** Module étroit puis charge longue.

**Action jouable :** Réutiliser la grammaire industrielle dans un environnement désormais plus dangereux.

**Résultat durable :** Le fret peut atteindre la plateforme extérieure.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M28 — La ligne sous pression

**Région :** R10 · **Prérequis :** M27

**Demande :** BRIDGES → Salle du réseau

**Charge :** Deux pièces et câble de liaison.

**Action jouable :** Réparer en plusieurs étapes, replier les charges si la menace monte ; objectif autre que tuer.

**Résultat durable :** Remise en service partielle, issue finale accessible.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M29 — Le dernier lien

**Région :** R10 · **Prérequis :** M28

**Demande :** Sam et les communautés → Terrasse de l’antenne

**Charge :** Dernier connecteur, BB et équipement de survie.

**Action jouable :** Confrontation scénarisée avec issue spatiale et installation matérielle ; pas d’extinction globale résolue par un colis.

**Résultat durable :** Liaison régionale validée et première réponse authentique.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

## M30 — Ce qui répond

**Région :** R10 · **Prérequis :** M29

**Demande :** Communautés reconnectées → Chemin de l’épilogue

**Charge :** Dernière livraison ordinaire à une personne désormais identifiable.

**Action jouable :** Refaire un petit trajet sur la route restaurée, sans combat ajouté pour prolonger artificiellement.

**Résultat durable :** Épilogue variable et exploration après campagne.

**Échec et reprise :** Aucun colis principal définitivement détruit sans procédure explicite de remplacement et conservation du journal. Pas de progression temporelle hors session.

# Missions secondaires écrites — objectifs et conséquences

## S01 — La mémoire humide (R01)

Récupérer un journal dans la grotte basse sans endommager les filtres.

**Conséquence :** L’ancien porteur reconnaît les notes et partage un accès de maintenance.

## S02 — Une paire de bottes (R01)

Rapporter une paire au porteur bloqué près de l’abri.

**Conséquence :** Le porteur réapparaît plus tard sur la route reconstruite.

## S03 — Le colis sans nom (R01)

Comparer un identifiant usé à deux manifestes avant de le livrer.

**Conséquence :** Retrouver un destinataire réel ; pas de livraison au premier terminal par défaut.

## S04 — L’abri avant la pluie (R01)

Poser les protections d’un refuge pour une équipe annoncée.

**Conséquence :** L’équipe peut l’utiliser pendant une mission ultérieure.

## S05 — Un dernier passage (R01)

Récupérer la caisse laissée sur le quai avant une commande plus longue.

**Conséquence :** Casier secondaire et raccourci narratif.

## S06 — Le jardin noyé (R02)

Transporter semences et pompe portative par des routes de gabarits différents.

**Conséquence :** Un carré cultivé devient visible.

## S07 — Les marques sur le mur (R02)

Acheminer un registre de crues au refuge.

**Conséquence :** Prévision plus fiable du gué, jamais certitude parfaite.

## S08 — Trois piles, trois trajets (R02)

Livrer les ressources du pont en plusieurs lots finis.

**Conséquence :** Axe camion et détour piéton conservé.

## S09 — Au-delà de la digue (R02)

Rapatrier un outil appartenant à un habitant méfiant.

**Conséquence :** Sa porte s’ouvre et donne un service distinct.

## S10 — La tasse intacte (R02)

Transporter un objet fragile dont la valeur est affective.

**Conséquence :** Conversation personnelle et décoration du refuge, pas une arme.

## S11 — Sous l’écorce (R03)

Ramener une mesure forestière en évitant de briser son contenant.

**Conséquence :** Balise de surveillance active.

## S12 — La passerelle oubliée (R03)

Réparer un accès haut avec des matériaux portés depuis le bas.

**Conséquence :** Contournement des empreintes.

## S13 — Les restes d’un bivouac (R03)

Retrouver puis restituer l’équipement d’un porteur disparu du rapport.

**Conséquence :** Enquête sur son itinéraire, sans présumer automatiquement sa mort.

## S14 — Aucune donnée nouvelle (R03)

Comparer deux capteurs physiquement accessibles.

**Conséquence :** Preuve d’un journal recopié automatiquement.

## S15 — Le poids du silence (R03)

Livraison silencieuse dans une zone infestée, avec caisses bien fixées.

**Conséquence :** Garnitures de protection réduisant le cliquetis, sans invisibilité.

## S16 — Restitution (R04)

Récupérer un lot précis dans le dépôt MULE.

**Conséquence :** Livrer au vrai propriétaire augmente la confiance locale.

## S17 — Les clés du hangar (R04)

Reconstituer l’alimentation d’une porte mécanique.

**Conséquence :** Approche alternative du dépôt.

## S18 — Sans cargaison (R04)

Traverser léger pour reconnaître une route puis revenir équipé.

**Conséquence :** Itinéraire enregistré avec limites de gabarit.

## S19 — Le convoi détourné (R04)

Grande rencontre facultative autour d’un transport immobilisé.

**Conséquence :** Cargaisons et véhicule récupérables sans massacre obligatoire.

## S20 — Le silo qui veille (R04)

Apporter un instrument d’observation à une ferme.

**Conséquence :** Repères de patrouille actualisés pendant la session.

## S21 — Le vieux monte-charge (R05)

Réparer un ascenseur secondaire en deux phases.

**Conséquence :** Boucle de fret raccourcie.

## S22 — Stock froid (R05)

Livraison avec fenêtre thermique explicite et points de refroidissement.

**Conséquence :** Réfrigération locale utile aux commandes suivantes.

## S23 — La machine de l’atelier (R05)

Ramener des pièces lourdes puis une commande fragile.

**Conséquence :** Service de maintenance spécialisé.

## S24 — Les outils du voisin (R05)

Prêter puis récupérer un équipement identifié.

**Conséquence :** Relation entre deux habitants, stock réellement déplacé.

## S25 — Une grue pour tous (R05)

Contribuer à un accès commun plutôt qu’à un bonus personnel.

**Conséquence :** Passage utilisé par des porteurs non joueurs.

## S26 — Là où finit la piste (R06)

Secourir un porteur avec trajet de retour moins raide.

**Conséquence :** Le rescapé travaille ensuite au refuge inférieur.

## S27 — Une carte dans le vent (R06)

Récupérer une balise tombée sous la corniche.

**Conséquence :** Données de relief ajoutées après examen.

## S28 — Les réserves du col (R06)

Approvisionner deux refuges sans vider totalement le premier.

**Conséquence :** Deux étapes sûres pour l’expédition finale.

## S29 — La station assiégée (R06)

Grande opération facultative : rétablir l’issue et évacuer.

**Conséquence :** Équipe sauvée ; éliminer tous les ennemis est facultatif.

## S30 — Un jouet au sous-sol (R07)

Livrer un objet personnel via les chemins remis en service.

**Conséquence :** Une pièce habitée apparaît dans le refuge.

## S31 — Au douzième palier (R07)

Ramener un patient sans utiliser l’accès humain trop étroit.

**Conséquence :** Nouvelle confiance de la clinique.

## S32 — Le courrier de la station (R07)

Réattribuer trois lettres à partir d’archives cohérentes.

**Conséquence :** Histoires de quartiers et témoins vivants.

## S33 — Les heures manquantes (R07)

Chercher un journal sur deux étages connectés.

**Conséquence :** Chronologie locale complète sans réécrire le canon.

## S34 — Le feu du phare (R08)

Livrer batterie et composants optiques séparément.

**Conséquence :** Signal visuel réellement visible depuis les pontons.

## S35 — L’entrepont sec (R08)

Acheminer des protections avant de déplacer les réserves.

**Conséquence :** Nouveau dépôt protégé.

## S36 — Ce qui a dérivé (R08)

Récupérer des caisses à plusieurs points sûrs du littoral.

**Conséquence :** Restitution avec note d’origine, pas un coffre infini.

## S37 — La dernière sonde (R08)

Remplacer un capteur impossible à atteindre en véhicule.

**Conséquence :** Préparation plus précise de la traversée noire.

## S38 — Un message non envoyé (R09)

Acheminer un enregistrement à une personne et attendre sa réponse.

**Conséquence :** Échange authentique conservé dans le journal.

## S39 — Deux alimentations (R09)

Livrer un module de secours à une installation indépendante.

**Conséquence :** Tolérance à une panne locale en finale.

## S40 — La calibration (R09)

Transporter horizontalement un instrument encombrant.

**Conséquence :** Service de mesure et nouvelle information d’itinéraire.

## S41 — Les voix d’avant (R09)

Préserver les archives sans les confondre avec des accusés de réception actuels.

**Conséquence :** Épilogue documenté, sans punir le souvenir.

## S42 — La place du porteur (R10)

Livraison ordinaire dans les logements avant la crise.

**Conséquence :** Un habitant aide à orienter les évacués.

## S43 — La route des secours (R10)

Préparer une seconde sortie sans fermer la première.

**Conséquence :** Repli supplémentaire en dernière mission.

## S44 — Une lumière par fenêtre (R10)

Livrer des composants d’éclairage aux pièces réellement occupées.

**Conséquence :** Façade transformée lors de l’épilogue.

## S45 — Après la réponse (R10)

Acheminer un colis par plusieurs régions après la fin.

**Conséquence :** Mesurer le bénéfice des routes sans recommencer la campagne.


---

# Personnages, communautés et scènes

## Personnages du cadre officiel

Sam est le protagoniste, accompagné de BB. Fragile, Deadman, Die-Hardman et Heartman peuvent intervenir à distance selon la chronologie finalement validée. Ils gardent leurs rôles et leur personnalité ; la campagne n’organise pas un défilé de tous les personnages connus. Les répliques ci-dessous sont originales et provisoires, jamais des citations extraites des jeux.

## Quatre centres principaux

**C01 — Station littorale BRIDGES, R01.** Réception, premier inventaire, casier, repos et apprentissage de la reconstruction. Le paysage visible depuis l’entrée permet de comparer l’avant et l’après. Le centre ne dispose pas dès le début de tous les plans du jeu.

**C02 — Atelier froid du bassin, R05.** Cœur du transport lourd : atelier, garage, quai, capacités de stockage et redistribution des commandes. Il relie les branches rurales à la montagne et à la ville. Son activité visuelle évolue avec les travaux.

**C03 — Clinique basse, R07.** Soins, missions de secours, conservation de fournitures et accès au métro. Les livraisons médicales ont des bénéficiaires identifiables. Les urgences sont scénarisées et compatibles avec la pause solo.

**C04 — Abri des transmissions, R09.** Calibration, préparation des lots finaux, archives et coordination régionale. Il ne remplace pas les services des autres centres ; le transport lourd reste organisé depuis le bassin.

## Vingt-quatre habitants et installations originales

Tous les noms ci-dessous sont des créations locales pour cette adaptation. Les métiers définissent des services, pas des classes de personnage.

### P01 — Élise Varen, la technicienne de l’eau — R01
Elle a cessé de croire les accusés de réception après deux semaines sans filtres. Sa colère vise une procédure, pas les porteurs. Premier besoin : filtration. Service : état des passages de maintenance. Arc : elle confronte ensuite ses chiffres à ceux des autres refuges. Décor final : jauges actives, débit visible et première pièce éclairée.

### P02 — Jonas Vale, l’ancien porteur — R01
Il n’accepte plus les longs trajets mais conserve des carnets de route. Premier besoin : bottes et matériel laissé sur le quai. Service : informations sur les raccourcis, jamais carte omnisciente. Arc : il reprend une courte tournée une fois le pont terminé. Son passage à l’arrière-plan doit emprunter un itinéraire réellement ouvert.

### P03 — Mara Edden, la réparatrice — R01
Elle sait maintenir les équipements existants, pas inventer toute technologie. Premier besoin : outils retrouvés. Service : entretien local de conteneurs et petites pièces. Arc : elle constitue un stock pour les autres porteurs. Les matériaux livrés sont visibles dans son atelier.

### P04 — Inès Sol, la cultivatrice — R02
Elle limite les réserves distribuées parce que ses terrasses ont subi une crue. Premier besoin : semences et pompage. Service : approvisionnement lié aux récoltes scénarisées. Arc : ses excédents soutiennent la clinique. Le joueur voit la serre avant de recevoir les nouveaux contrats.

### P05 — Nadir Kess, le lecteur des eaux — R02
Il mesure les niveaux manuellement depuis la panne du capteur. Premier besoin : limnimètre. Service : prévisions plus précises et horaires de risque. Arc : il admet l’incertitude plutôt que promettre une sécurité absolue. Les règles graduées correspondent à l’eau visible.

### P06 — Ada Bell, la gardienne de l’écluse — R02
Elle refuse qu’un passage ouvert pour un porteur mette une ferme en danger. Premier besoin : pièces de vanne. Service : dérivation limitée d’un chenal. Arc : arbitrage entre deux trajets sans choix moral artificiellement binaire.

### P07 — Lia Rowan, l’observatrice forestière — R03
Son poste en hauteur reçoit encore des données alors que l’équipe du laboratoire bas ne répond plus. Premier besoin : capteur et support. Service : informations environnementales. Arc : reconnaissance physique du laboratoire et correction du journal.

### P08 — Émile Senn, le botaniste — R03
Il archive des changements de végétation et craint la perte des échantillons. Premier besoin : transport stable. Service : protections de stockage spécifiques. Arc : il partage ses résultats avec la cultivatrice au lieu de rester un terminal isolé.

### P09 — Ruth Aster, la guetteuse de lisière — R03
Elle suit les traces des porteurs sans pouvoir les joindre. Premier besoin : radio et support. Service : nouvelles sur des déplacements observés, pas détection surnaturelle illimitée. Arc : elle organise un rendez-vous de secours.

### P10 — Oren Hale, le responsable du relais agricole — R04
Les MULEs lui rendent parfois des caisses qui ne lui appartiennent pas. Premier besoin : restitution des vrais lots. Service : repères de surveillance. Arc : apprendre à refuser les fausses livraisons même lorsque ses stocks sont bas.

### P11 — Tess Morin, la mécanicienne des plaines — R04
Elle dispose d’un véhicule incomplet plutôt que d’un garage infini. Premier besoin : alimentation et pièces. Service : maintenance des véhicules compatibles. Arc : elle prête un transport qui reste localisé dans le monde.

### P12 — Pavel Dorn, le gardien du silo — R04
Il conserve les noms effacés des anciennes expéditions. Premier besoin : outil d’observation. Service : accès au silo et aux archives de stockage. Arc : aider à attribuer les colis du dépôt confisqué à leurs propriétaires.

### P13 — Nora Sable, la cheffe d’atelier — R05
Elle sait que les machines sont réparables, mais manque de pièces que les hommes peuvent atteindre sans pouvoir les rapporter. Premier besoin : transformateur. Service : plans, entretien et fret lourd. Arc : son atelier passe du dépannage à un réseau régional de maintenance.

### P14 — Soren Kade, l’archiviste — R05
Il défend les voix anciennes tout en refusant qu’elles deviennent de fausses confirmations actuelles. Premier besoin : comparaison de manifestes. Service : compréhension des erreurs du réseau. Arc : conservation des archives et correction des systèmes actifs, deux objectifs compatibles.

### P15 — Léna Frost, l’opératrice de la chaîne froide — R05
Elle prépare les médicaments de la clinique, pas des bonus consommables magiques. Premier besoin : alimentation stable. Service : conditionnement thermique. Arc : route régulière avec C03, visible via les tournées de porteurs.

### P16 — Maël Orne, le gardien du refuge inférieur — R06
Il compte les batteries aussi soigneusement que les personnes. Premier besoin : réserves pour le col. Service : repos et informations sur les équipes. Arc : il accompagne un secours sur la route rétablie.

### P17 — Alma Voss, la technicienne météo — R06
Ses prévisions sont fiables seulement quand les appareils fonctionnent. Premier besoin : calibration. Service : fenêtres de vent. Arc : transparence sur les erreurs, à l’opposé des faux rapports qui déclenchent l’intrigue.

### P18 — Dr Salomé Rian, la médecin de la clinique — R07
Elle demande d’abord une voie où passer un patient, pas une nouvelle antenne. Premier besoin : équipement médical et ascenseur. Service : soins et contrats de secours. Arc : la clinique devient un point d’accueil plutôt qu’un cul-de-sac technique.

### P19 — Ivo Reed, le mainteneur du métro — R07
Il connaît l’ordre réel des stations sous les ruines. Premier besoin : pièces et relevés. Service : liaisons souterraines. Arc : reconstruire une ligne courte utile à la clinique, pas tout un métro hors champ.

### P20 — Eva Noll, la gardienne du phare — R08
Elle garde un feu visible même lorsqu’elle ne sait plus qui peut le voir. Premier besoin : composants optiques et énergie. Service : repère de navigation. Arc : réponses physiques des porteurs depuis les pontons éclairés.

### P21 — Milo Sen, le survivant de l’entrepont — R08
Il a conservé les manifestes d’un navire immobile. Premier besoin : protection du refuge. Service : dépôt et documents de l’enquête. Arc : quitter progressivement l’isolement sans abandonner les traces du passé.

### P22 — Ariane Pell, la calibratrice — R09
Elle reçoit une foule de signaux mais très peu de pièces. Premier besoin : instrument horizontalement stable. Service : mesures et préparation des routes. Arc : contribution à la redondance du relais plutôt qu’à une solution unique fragile.

### P23 — Noam Venn, le responsable des transmissions — R09
Il a laissé des rapports anciens tourner pour ne pas perdre le contact apparent avec les autres sites. Il n’est pas un méchant de caricature : il doit rendre ses responsabilités explicites. Premier besoin : preuves et confirmations humaines. Arc : corriger le protocole sans effacer les personnes dont il gardait la voix.

### P24 — Celia North, la coordinatrice des logements — R10
Elle répartit les réserves du relais et connaît les personnes derrière les numéros. Premier besoin : soins, rations et éclairage. Service : organisation des secours. Arc : les fenêtres allumées à la fin correspondent à des pièces et des personnes rencontrées.

## Quatre scènes dialoguées de référence

### Scène A — Première livraison

**Élise :** « Le système disait que c’était arrivé. »

**Sam :** « Ça ne l’était pas. »

**Élise :** « Je sais. Je regardais la porte. »

Sam pose les filtres. La pompe se met en pression après une courte action réellement jouable, pas pendant un écran noir. Un bruit d’eau traverse la paroi.

**Élise :** « Cette fois, je vais confirmer moi-même. »

Récompense mécanique : module de remise en service et accès technique. Récompense émotionnelle : la personne répond à une arrivée réelle.

### Scène B — La demande de la clinique

**Salomé :** « Vous êtes passé par l’escalier ? »

**Sam :** « C’était ouvert. »

**Salomé :** « Pour vous. Essayez avec un brancard. »

La caméra montre le virage étroit, puis la cage du monte-charge arrêté. Le joueur peut inspecter le moteur avant d’accepter la commande. La scène enseigne la différence entre passage individuel et accès logistique.

### Scène C — L’archive répétée

**Soren :** « Ce message est ancien. Il ne ment pas. »

**Sam :** « Quelqu’un le fait répondre à la place d’un autre. »

**Soren :** « Alors corrigeons la réponse. Pas la mémoire. »

Le choix utile n’est pas « détruire les archives ou sauver les vivants ». Le joueur sépare la conservation historique du système opérationnel. Les deux actions nécessitent des supports matériels différents.

### Scène D — Épilogue

Sam arrive dans une installation qui n’a plus besoin d’une livraison urgente. Un habitant attend un colis ordinaire.

**Habitant :** « On m’avait dit de vous surveiller sur la route. »

**Sam :** « Pourquoi ? »

**Habitant :** « Pour vous dire merci avant que vous repartiez. »

La caméra montre un porteur sur le chemin restauré. Le gameplay reprend : la dernière action est encore une livraison, désormais simple grâce au monde transformé.


---

# Grandes rencontres, ennemis et catalogue d’équipement

Les appellations de séquences sont originales. Les formes exactes des créatures connues doivent être référencées avant la production des sprites. Un nom de boss de travail n’est pas une nouvelle espèce canonique.

## Rencontre 1 — La Bête du ravin · facultative · retour en R01

**Préparation.** La première traversée ne force pas ce combat. Une commande de récupération le rend accessible plus tard avec un équipement adapté. Une corniche supérieure permet d’observer la zone et de décider de ne pas s’engager.

**Espace.** Deux rives, un niveau bas goudronneux et trois supports accessibles. La collision du pont construit reste connue. Une variante de scène peut remplacer temporairement l’ouvrage, mais les colis ne changent pas de propriétaire et le retour conserve une issue.

**Phase A.** La créature se manifeste et coupe l’itinéraire direct. Deux zones sûres alternent. Une attaque ample est précédée de traces et d’une orientation de tête lisible ; aucun balayage instantané sur tout l’écran.

**Phase B.** Le joueur récupère le lot par une route basse ou utilise ses ressources hématiques pour ouvrir une fenêtre. La vulnérabilité suit une action identifiée, pas une jauge arbitraire de tirs.

**Phase C.** Évacuer le lot ou vaincre la créature. La conclusion prend en compte ce qui a été réellement sauvé. Une fuite n’efface pas la collecte.

**Validation.** Tester les deux sens de déplacement, l’absence de consommables, la récupération d’une caisse tombée et le maintien d’un passage de sortie. La caméra peut s’élargir, sans rendre Sam illisible.

## Rencontre 2 — Le Convoi détourné · facultative · R04

**But.** Récupérer des cargaisons et éventuellement le véhicule, pas éliminer tous les MULEs.

**Espace.** Route principale, fossé, atelier en contrebas et passerelle au-dessus du hangar. Un transport long ne peut pas passer dans l’atelier ; Sam peut y couper une alimentation locale puis revenir.

**Phase A : observation.** Le convoi est arrêté. Lire les itinéraires des gardes et la position des caisses avant d’approcher.

**Phase B : récupération.** Les MULEs cherchent à reprendre les colis déplacés. Une diversion attire une patrouille mais ne désactive pas tous les capteurs. Une neutralisation non létale crée une fenêtre limitée.

**Phase C : extraction.** Partir à pied avec une partie du lot, utiliser le transport réparé, ou déposer les caisses hors du périmètre et revenir. Les trois variantes conservent un état persistant.

**Validation.** Aucun garde ne traverse le fossé sans accès. Une caisse enregistrée dans un casier ne réapparaît pas dans le camion. Les renforts sont annoncés et finis pour cette opération.

## Rencontre 3 — Le Dépôt englouti · principale · R05

**But.** Ouvrir une voie de fret et sauver un porteur pendant une crise surnaturelle.

**Espace.** Hall inférieur, passerelle médiane, plateforme du monte-charge, deux accès de secours. Avant la crise, le joueur a vu les connexions normales ; il peut comprendre la transformation.

**Phase A.** Le goudron envahit le hall. Les supports utilisables restent distincts par forme et éclairage. Le joueur sécurise une première caisse et le porteur rejoint un point d’attente protégé.

**Phase B.** Remettre une commande locale en service en s’exposant brièvement, puis utiliser le monte-charge pour le fret. Tirer ne remplace pas l’action de réparation.

**Phase C.** Une menace majeure approche ; charger le dernier lot et choisir le repli. Vaincre la manifestation facilite la sortie, mais une route d’évacuation reste possible avec les moyens garantis.

**Validation.** Le porteur allié ne saute pas seul dans le goudron. Le monte-charge accepte exactement les dimensions annoncées. Une panne de script ne supprime pas l’objet principal.

## Rencontre 4 — La Traversée noire · principale · R08

**But.** Faire traverser trois sous-colis à une succession de points sûrs.

**Espace.** Quai initial, ponton, entrepont, grue, quai oriental. Le déplacement de grandes masses est scénarisé et préparé, pas une génération aléatoire de plateformes pendant le combat.

**Phase A.** Reconnaître la première séquence sans abandonner le point de départ. Les repères de la tour du phare restent visibles.

**Phase B.** La grue change l’orientation d’une plateforme. Sam doit parfois passer d’abord, puis faire suivre les charges. Un colis perdu dans une zone dangereuse reçoit une procédure de récupération définie.

**Phase C.** Dernière traversée sous la menace. La route est plus courte pour un joueur ayant réparé le phare et les pontons, mais les quêtes facultatives ne conditionnent pas arbitrairement la possibilité de terminer.

**Validation.** Chaque configuration de scène laisse une route ; aucun lot n’exige simultanément deux mains libres et le portage en mains. Tester avec l’état le plus défavorable garanti par la campagne.

## Rencontre 5 — La Station assiégée · facultative · R06

**But.** Rétablir une issue et secourir une équipe.

**Espace.** Refuge protégé, antenne haute, galerie latérale, plateau exposé. L’accès de secours existe dans la géographie avant l’événement.

**Phase A.** Diagnostiquer la panne et choisir la route vers la commande. Les assaillants visent des positions identifiables.

**Phase B.** Réparer une alimentation sous pression et guider l’équipe vers l’abri. Le joueur peut ouvrir la galerie ou sécuriser temporairement le plateau.

**Phase C.** Évacuer avec une charge humaine, nettement moins compatible avec les passages utilisés à l’aller. La mission change de nature sans changer arbitrairement les règles.

**Validation.** L’allié peut suivre toutes les transitions requises ; le combat ne provoque pas de renforts infinis. Aucun secours n’est perdu parce que le joueur a ouvert le menu de pause.

## Rencontre 6 — Le Dernier lien · principale · R10

**But.** Achever une liaison matérielle et humaine pendant la confrontation finale.

**Espace.** Trois terrasses, chambre d’alimentation et refuge intermédiaire. Les préparatifs des autres régions déterminent réserves et voies de repli, sans remplacer la scène par une cinématique automatique.

**Phase A : établir.** Acheminer le dernier connecteur. La mise en place exige une fenêtre spatiale, pas une pression répétée jusqu’à remplir une barre.

**Phase B : tenir.** Rétablir un second élément tout en protégeant l’issue. Les aides reçues dépendent des personnes soutenues, mais un chemin minimal reste viable.

**Phase C : répondre.** Résoudre la dernière menace selon les moyens conservés, puis confirmer une transmission dont le destinataire répond réellement. La conclusion ne prétend pas régler toutes les questions métaphysiques de la franchise.

**Validation.** Tous les états critiques sauvegardent correctement. Le joueur ne reçoit pas une nouvelle arme indispensable à une seconde de son premier usage. L’épilogue est fondé sur le registre des missions.

# Ennemis : fonctions de gameplay

**MULE en patrouille :** recherche le signal de cargaison, se déplace sur sa route, alerte localement et rapporte un objet saisi au dépôt.

**MULE de récupération :** privilégie les caisses au sol, peut perdre la trace de Sam mais conserver un objectif sur la cargaison.

**MULE gardien de dépôt :** protège les accès du stock. Son comportement ne se transforme pas automatiquement en poursuite à travers dix régions.

**Groupe humain létal :** séparé des MULEs par identification, comportement et conséquences. La décision d’emploi d’armes létales doit rester intelligible.

**Échoué de proximité :** perception graduée, approche lente, retenue de souffle, saisie et repli. Ne pas inventer un nom d’espèce simplement pour varier sa couleur.

**Grande manifestation :** forme référencée, règles d’attaque et scène spécifique. Les appellations de la rencontre n’en font pas une catégorie zoologique officielle.

# Équipement : fonctions et limites

Les lignes ci-dessous constituent un catalogue de travail. Les noms français exacts et spécifications d’édition sont à vérifier avant verrouillage des textes. Les variantes locales de conditionnement sont identifiées comme adaptations.

| Équipement | Fonction en 2D | Limite / coût réel |
|---|---|---|
| Échelle | Franchir ou gravir une petite rupture | Longueur, appui, charge ; pas une extension infinie |
| Ancrage d’escalade | Descente ou ascension sur un axe défini | Support, longueur et mains libres |
| Bottes | Adhérence et protection de marche | Usure, remplacement, terrain |
| Réserve de bottes | Continuité d’une longue expédition | Masse et espace |
| Réparation de conteneur | Restaurer l’enveloppe externe | Ne répare pas le contenu cassé |
| Boîte de dépôt | Stock intermédiaire et organisation des rotations | Implantation, capacité et accès |
| Odradek | Relief et présence proche selon ses règles | Pas de vision omnisciente |
| Constructeur chiral | Fabriquer les structures compatibles | Réseau, plan, ressources, emprise |
| Exosquelette de puissance | Charges adaptées plus lourdes | Énergie, maniabilité et pentes |
| Exosquelette de vitesse | Routes préparées parcourues plus vite | Charge et stabilité moins favorables |
| Exosquelette tout-terrain | Montées et sols difficiles | Ne permet pas de courir sur les murs |
| Batterie supplémentaire | Allonger l’usage des appareils | Masse et maintenance |
| Protection de charge | Réduire certaines expositions | Encombrement ; contraintes de forme |
| Transporteur flottant | Déporter la charge hors du dos | Attelage, trajectoire et passages compatibles |
| Reverse trike | Transport sur pistes adaptées | Largeur, terrain, énergie et stationnement |
| Camion | Lot lourd sur axe entretenu | Gabarit, pente, freinage et accès |
| Strand | Interaction rapprochée et neutralisation adaptée | Approche, fenêtre et position |
| Arme à bolas | Immobilisation non létale | Munition, visée et contrôle de l’adversaire |
| Grenade hématique | Réponse spécialisée aux Échoués | Ressources et zone d’effet |
| Arme hématique | Action anti-Échoués à distance | Ressources, stabilité de visée |
| Coupe-cordon | Résolution rapprochée d’un danger compatible | Approche maîtrisée, capacité débloquée |
| Réserve médicale compatible | Préparer certaines ressources de combat | Masse et consommation ; pas de soin infini |
| Générateur | Alimenter un trajet préparé | Placement et ressources |
| Pont | Franchissement durable | Fondations, portée, matériaux et fret |
| Tour d’observation | Reconnaître le terrain | Ligne de vue et information partielle |
| Abri contre les précipitations | Palier de repos et protection | Zone d’effet locale, entretien |
| Refuge aménagé | Préparation entre expéditions | Coût et service disponible |
| Tyrolienne | Parcours rapide sur réseau préparé | Portée, visibilité, connexion et charge compatible |
| Cargo catapult, Director’s Cut | Transport balistique de certains colis | Zone de réception, protection et contraintes d’édition |
| Buddy Bot, Director’s Cut | Aide logistique sur routes compatibles | Ne remplace pas l’exploration initiale |
| Pont chiral, Director’s Cut | Passage spécifique à son fonctionnement vérifié | Ne pas supposer toutes les propriétés d’un pont ordinaire |
| Stabilisateur compatible | Aide définie selon l’équipement exact retenu | Ne pas convertir son nom en permission d’acrobaties libres |

Les quatre dernières entrées sont à garder en réserve tant que leurs mécaniques exactes n’ont pas été adaptées et vérifiées. Leur présence au catalogue ne constitue pas une promesse d’implémentation dans le premier lot.


---

# Direction artistique, animation et production des médias

## 1. Cible contre prototype

La référence `references/Concept_fourni.png` représente l’ambiance recherchée : latéral, pluie, roche, ruines et porteur au milieu d’un immense paysage. Elle n’est pas découpée artificiellement pour prétendre fournir un niveau entier.

Le prototype utilise un dessin procédural provisoire, à silhouettes vectorielles et plans distincts. Il n’est pas photoréaliste et ne contient pas les sprites finaux de Sam. La transition vers le rendu final est un lot de production à part entière.

## 2. Composition de l’image jouable

Ciel et nuages : 0,02–0,05 du déplacement caméra. Montagnes très éloignées : 0,05–0,12. Relief régional : 0,15–0,30. Ruines et bâtiments lointains : 0,30–0,50. Fond proche : 0,65–0,85. Terrain jouable : 1. Premier plan : 1,05–1,20. Ce sont des intervalles de réglage, pas une formule fixe à appliquer à tous les lieux.

Chaque plan conserve son échelle et son repère global en changeant de secteur. Un grand viaduc ne recommence pas depuis le même pilier à chaque chargement. Dans les grottes, remplacer les montagnes par des volumes internes profonds et des puits de lumière, plutôt que recycler le paysage extérieur sous un filtre sombre.

Séparer les effets : pluie au fond, pluie médiane, gouttes proches, brume profonde, brume près du sol, poussière et projections. Les effets de premier plan ne couvrent pas les appuis importants. L’occlusion d’une interaction rend le premier plan moins opaque.

## 3. Production du personnage

Commencer par une fiche de référence autorisée de Sam : face, profil gauche, profil droit, dos, détails de tenue, BB, Odradek, bottes et attaches. Stabiliser palette, matériaux, proportions et repères avant toute animation.

Produire le corps comme une représentation entière cohérente par image. Les accessoires attachés peuvent être séparés pour les interactions, mais aucune modularité visible ne doit créer un torse ou des jambes d’un autre style.

Cadre de travail conseillé : cellule source haute définition constante avec marges suffisantes pour les extrémités. Ne pas fixer toute animation à une petite cellule qui coupe la pile de colis. Le pivot au sol doit être documenté. Les états aériens conservent un repère stable.

L’Odradek reste au même point d’attache et change d’orientation selon la détection. BB ne migre pas d’un côté à l’autre parce qu’une image est inversée. Les sangles ne traversent pas la poitrine ou les colis entre deux images.

## 4. Matrice d’animations à produire

**Locomotion :** repos, observation, marche légère, marche chargée, montée, descente, course autorisée, freinage, pivot, marche accroupie et marche dans l’eau.

**Stabilité :** léger balancement, correction gauche/droite adaptée à la vue, glissement, trébuchement récupéré, chute, réception et relèvement. Les variantes traduisent l’origine de l’effort plutôt que secouer le sprite entier.

**Traversée :** pose d’échelle, montée et descente, prise et lâcher de corde, suspension, franchissement bas, montée au rebord, saut court, réception sur pente et reprise d’appui.

**Cargaison :** examiner, saisir, déposer, fixer, enlever, porter une caisse en main, fixer sur un support, transférer vers casier et véhicule, ramasser un colis tombé, utiliser un traitement de conteneur.

**Outils et combat :** scan, équipement, visée, tir, rechargement, usage du strand, neutralisation, lancer, coupe-cordon, recul d’impact et lutte contre une saisie.

**BB et repos :** regarder, vérifier, rassurer, se reposer, reprendre son équipement. Les séquences sensibles sont animées avec continuité, pas par substitution brusque du visage.

**Véhicules :** monter, descendre, charger, contrôler, freinage, patinage, panne et stationnement.

La cadence d’affichage de chaque séquence est mesurée au service du mouvement. Ne pas prétendre qu’une animation est fluide parce qu’un fichier contient beaucoup de cellules identiques.

## 5. Prompts de production visuelle

Ces prompts sont des spécifications de génération future. Aucune génération supplémentaire n’est affirmée dans ce pack.

### A — Sam, fiche de verrouillage visuel

« Produire une référence de production fidèle de Sam Bridges à partir des images autorisées fournies. Conserver son identité, les matériaux, les proportions, la tenue exacte, BB et l’Odradek. Rendu réaliste haute définition destiné à un jeu 2D latéral. Vue de profil demandée uniquement, personnage entier, bottes et extrémités visibles, pose neutre compatible avec l’animation, lumière diffuse cohérente, aucun texte, aucun HUD, aucun décor, fond transparent. Ne pas inventer de nouvelles armures, changer la silhouette ou assembler des membres de styles différents. Cette image fixe sera validée avant les animations. »

### B — Séquence de marche chargée

« Utiliser exclusivement la fiche validée et les références de mouvement fournies. Décomposer un cycle complet de marche chargée, vue latérale stricte. Respecter longueur des jambes, volume du torse, position du pod BB, Odradek et cargaison. Le pied en appui ne glisse pas. La charge répond avec une inertie subtile cohérente d’une image à l’autre. Fournir chaque image complète séparée, mêmes échelle et cadrage, aucun membre coupé, aucun chevauchement entre cellules. Aucune interpolation qui déforme la tenue ou invente des caisses. »

### C — Terrain jouable de la Côte effondrée

« Produire le plan jouable d’un niveau 2D latéral réaliste de Death Stranding : roche humide stratifiée, mousse, béton technique et appuis crédibles. Suivre la coupe et les surfaces de collision fournies. Les bords praticables correspondent aux repères. Entrée de galerie à l’emplacement imposé ; pas de plateforme flottante, pas de perspective 3D qui change la hauteur réelle du sol. Aucun personnage, aucun texte ni HUD. Distinguer les volumes de collision des débris décoratifs. Raccords documentés et éclairage froid venant de la même direction que les autres couches. »

### D — Fond profond du viaduc

« Produire uniquement la couche de fond éloigné : viaduc partiellement effondré, piliers ancrés dans une vallée réaliste, brume atmosphérique et masses lointaines. Aucun terrain de premier plan, aucun personnage, pas de HUD. Respecter les repères d’horizon et les dimensions du plan. Le viaduc doit pouvoir conserver sa position globale sur plusieurs secteurs ; ne pas répéter un motif visible tous les écrans. »

### E — Intérieur d’un refuge

« Refuge de la technicienne de l’eau, vue latérale en coupe, rendu réaliste. Fonction réelle lisible : filtration, câbles, casier, table, lit de fortune, objets personnels. Aucun meuble en vue isométrique incompatible avec le sol du jeu. Portes et passages à la hauteur du personnage. Produire séparément structure arrière, accessoires interactifs et premier plan occultant. Décliner deux états cohérents : avant puis après remise en service, sans changer l’architecture. »

### F — Échoué pour une animation de présence

« Reproduire la forme d’Échoué de référence autorisée, pas une nouvelle créature générique. Vue latérale compatible avec le gameplay, silhouette reconnaissable et détails à l’échelle d’affichage. Conserver transparence et limites du corps sur un alpha propre ; éviter le halo opaque. Fournir présence calme, changement d’orientation et état de recherche avec continuité. Ne pas dessiner la pluie ou le goudron d’environnement dans la silhouette si ces effets sont gérés séparément. »

### G — Accessoire interactif

« Produire [identifiant et référence] en vue latérale réaliste, dimensions fournies, matière et usure cohérentes. États fermé, ouvert, utilisé et endommagé gardent pivot et emprise. Fond transparent, aucun texte inventé ; les inscriptions réglementées sont ajoutées avec la typographie validée. La silhouette indique l’usage sans halo permanent. »

## 6. Chaîne de validation

Référence → image fixe → validation des proportions → poses clés → séquence → pivots et alpha → intégration → test au cadrage réel → validation finale. Une belle planche isolée ne vaut pas validation en mouvement.

Contrôles : pieds au sol ; absence de découpe ; continuité du visage et des accessoires ; compatibilité gauche/droite ; mêmes matériaux ; sprites détachés du fond ; absence de faux textes ; absence de halos opaques ; variation de caméra sans changement d’échelle accidentel ; collisions identiques avant et après le remplacement des médias.

## 7. Audio facultatif et manifeste

Un identifiant audio correspond à une fonction, pas à un nom de fichier imposé partout dans le code. Exemple : `sfx.odradek.near`, `ambience.coast.rain`, `music.region01.return`, `voice.P01.delivery01`.

Résolution : rechercher un média réel compatible explicitement déclaré ; à défaut, rechercher les extensions autorisées ; à défaut, garder le silence et enregistrer un avertissement non bloquant. Le témoin `.pending` n’est jamais prioritaire sur un vrai fichier.

Ne pas charger des fichiers inconnus comme scripts. Limiter taille, format et durée. Un échec de décodage tente la variante déclarée suivante puis se tait. La pause et les changements de secteur arrêtent ou atténuent les instances concernées. Le mode sans musique licenciée ne doit pas couper les signaux de gameplay.

L’archive fournit un manifeste de besoins, pas des musiques ou voix officielles. Le prototype reste volontairement silencieux.


---

# Architecture, qualité et jalons de production

## Contrat de plateforme

Aucun moteur de production n’a été validé par l’utilisateur pour ce projet. Le prototype est autonome en HTML, CSS et JavaScript natif. Il sert à éprouver la boucle et reste dissocié d’un éventuel projet Unreal, Godot ou d’un autre moteur. Ne pas annoncer qu’une intégration ou une publication existe sans l’avoir exécutée.

Un projet existant conserve son moteur, sa structure et ses sauvegardes sauf migration explicitement nécessaire et documentée. Le dossier de données peut servir de contrat entre les outils d’édition et le runtime.

## Modules du jeu final

`CharacterController` : locomotion et transitions, entrées séparées du mouvement.

`CargoRegistry` : identité, propriété, dimensions, localisation et état des objets.

`LoadoutSolver` : placement et enveloppe de charge, stratégies d’organisation explicables.

`TraversalGraph` : accès humains, accès de fret, contraintes et états du terrain.

`WorldState` : structures, installations, passages, conditions persistantes.

`MissionRuntime` : acceptation, étapes, livraisons, résultats partiels et récompenses idempotentes.

`WeatherRuntime` : conditions locales, prévisions et temps de simulation actif.

`PerceptionRuntime` : Odradek, bruit, présence, vision et signaux alternatifs accessibles.

`AIRuntime` : ennemis humains, Échoués, porteurs et secours.

`VehicleRuntime` : conduite, inventaire, stationnement et dépannage.

`Presentation` : rendu, caméra, parallaxe, animation, interfaces et audio.

`SaveService` : version, validation, journal, migrations et récupération.

`AsyncContributions` : service facultatif, jamais nécessaire à la campagne.

## Schéma d’accès minimal

Une arête de route contient : identifiant, nœuds source/destination, sens, état de découverte, limite de masse, limite de hauteur, longueur maximale de colis, pente, main libre requise, outils requis, alimentation requise, couverture requise, chantier nécessaire, capacité véhicule et danger connu.

Le calcul de route ne retourne pas seulement « aucun chemin ». Il fournit une cause utile : caisse trop longue, batterie insuffisante estimée, ascenseur arrêté ou accès non reconnu. Le joueur peut planifier des dépôts intermédiaires sans perdre la traçabilité des objets.

Ne pas faire croire que le JSON d’atlas contient les collisions : il contient les intentions des 160 secteurs. Il manque encore leurs coupes métriques complètes, géométries et scènes de production.

## Sauvegarde finale

Conserver une copie antérieure avant migration. Valider les identifiants, références, nombres et invariants. Une récompense de mission possède un marqueur unique. Un colis appartient exactement à un propriétaire logique à un instant donné.

Le chargement résout les références obsolètes de manière contrôlée, jamais par suppression silencieuse d’objets indispensables. Le mode de secours dépose et localise les charges plutôt que créer un inventaire neuf.

## Matrice de tests du produit final

T01 : marcher sur sol stable sans chute aléatoire.
T02 : même pente, deux charges, différence compréhensible.
T03 : crouch et gabarit ne font pas disparaître la cargaison.
T04 : échelle trop courte refusée avec raison.
T05 : ancrage sans support refusé.
T06 : transition corde/sol avec mains occupées.
T07 : arrêt d’animation pendant une interaction sans perdre l’objet.
T08 : caisse déposée, sortie de secteur, retour et récupération.
T09 : transfert atomique vers camion et casier.
T10 : récompense jamais doublée après rechargement.
T11 : pont construit à plusieurs contributions.
T12 : destruction d’une structure facultative sans softlock.
T13 : transformation majeure avec graphe critique toujours viable.
T14 : itinéraire de secours viable pour un patient, pas seulement pour Sam.
T15 : ressources minimales garanties pour une mission obligatoire.
T16 : batterie vide au point le plus défavorable.
T17 : véhicule immobilisé, fret récupérable.
T18 : tous les gros colis passent réellement par leurs routes prévues.
T19 : Échoué évitable avec ressources minimales.
T20 : souffle épuisé annoncé et repli possible.
T21 : menace du fond distincte de la collision mortelle.
T22 : MULE poursuivant puis déposant un colis localisé.
T23 : patrouille incapable de traverser les murs.
T24 : porteur allié sur route restaurée, sans téléportation visible.
T25 : chaque grande rencontre possède une issue testée.
T26 : missions facultatives non requises implicitement à la finale.
T27 : pause solo gèle les échéances et phénomènes dangereux.
T28 : absence du joueur ne détruit pas le réseau.
T29 : sauvegarde invalide n’écrase pas la sauvegarde saine.
T30 : migration d’une version antérieure avec cargos persistants.
T31 : région non installée détectée avant de bloquer une partie.
T32 : absence d’une musique et d’un son n’empêche pas de jouer.
T33 : vrai média prioritaire sur son témoin temporaire.
T34 : clavier, manette et navigation intégrale des menus.
T35 : texte, contrastes et alternatives aux couleurs.
T36 : reduced motion, pluie et flashs réduits.
T37 : chaque plan de parallaxe garde ses repères aux transitions.
T38 : colliders alignés après remplacement des décors.
T39 : caméra montre l’arrivée avant le saut.
T40 : crédits et conclusion accessibles hors ligne.
T41 : contributions réseau filtrées par progression et version.
T42 : aucune donnée de compte inutile pour le solo.
T43 : épilogue dérivé des missions réellement achevées.
T44 : trajet de retour plus utile qu’une simple répétition de l’aller.

Ces 44 tests constituent un plan de production, pas 44 tests déjà exécutés. Les vérifications effectuées sur le prototype sont consignées séparément dans `tests/`.

## Jalons et portes de validation

**Lot 0 — référence.** Figer continuité, personnage de référence, unités et contrôles. Livrable : décisions explicites et références documentées.

**Lot 1 — boucle fonctionnelle.** Déplacer, réorganiser, livrer, réparer, construire, revenir. Le prototype livré couvre une version simplifiée de ce lot ; il ne remplace pas le contrôleur final ni l’ensemble des tests terrain.

**Lot 2 — première région finale.** Réaliser les seize secteurs R01 avec géométrie et sprites de production. Valider une partie complète, les variantes de charge et les retours avant d’étendre l’atlas.

**Lot 3 — différence des biomes.** Réaliser une région fluviale et une région industrielle. Elles doivent produire des décisions différentes avec les mêmes systèmes.

**Lot 4 — persistances complexes.** Véhicules, IA, patient, ressources de chantier et migrations. Tests de perte et récupération obligatoires.

**Lot 5 — campagne.** Étendre les dix régions, missions et dialogues sans remplir le monde de placeholders présentés comme finis.

**Lot 6 — finition.** Rendu réaliste, animation, audio autorisé, accessibilité, performances, périphériques et campagne complète.

**Lot 7 — social facultatif.** Uniquement après validation hors ligne. Ne pas retarder les fondations pour un faux menu multijoueur.

## Cible de performance

Définir une machine et une résolution avant d’annoncer 60 images/s. Mesurer temps CPU/GPU, mémoire, pics de chargement, hitches et coût de chaque plan. Tester pluie, véhicules, gros inventaires et rencontres, pas seulement un écran vide.

Les résultats du prototype ne sont pas un benchmark du jeu final. Aucune durée de campagne ni performance matérielle n’a été mesurée par une session humaine complète dans ce pack.


---

# Prompt d’exécution maître pour Codex

Tu dois poursuivre la réalisation de **DEATH STRANDING : LA LIGNE SILENCIEUSE**, véritable metroidvania latéral 2D à direction artistique réaliste. Considère que je possède la licence. Conserve directement Sam, BB, BRIDGES, l’Odradek, les Échoués et les éléments cohérents de Death Stranding / Director’s Cut. Ne propose pas d’univers de remplacement.

## D’abord lire et constater

Lis AGENTS.md, README.md, STATUS.md, la bible de production, l’atlas des 160 secteurs, les 75 missions, les habitants, les rencontres, la direction artistique et le plan QA. Le prompt initial est conservé dans references/. Ne perds aucune décision du postulat.

Inspecte le projet réellement présent avant toute modification. Établis moteur, commandes de lancement, système d’entrée, sauvegarde, architecture de scène et limites des médias. Ne prétends pas qu’un outil, dépôt distant ou déploiement existe sans vérification.

Le code fourni est un prototype natif HTML/CSS/JavaScript de huit scènes. Il valide des interactions simplifiées. Il ne constitue pas le jeu final, ni un moteur de production imposé par l’utilisateur. Si tu travailles dans un projet déjà existant, conserve son moteur et ses conventions plutôt que réécrire arbitrairement tout le jeu.

## Résultat recherché

Je veux un monde jouable où la topographie, les charges, BB, les habitants et les infrastructures forment le même système. Un lieu que Sam peut atteindre seul n’est pas nécessairement accessible avec une livraison lourde. Cette différence doit organiser le metroidvania.

La boucle est : besoin humain → préparation du lot → lecture de la route → traversée → incident ou choix → livraison → changement visible du monde → retour rendu différent par ce changement.

Ne fais ni une galerie d’images, ni un platformer générique habillé avec Sam, ni un tableau de bord web à boutons vides. Le menu appartient au jeu ; les outils de debug sont séparés.

## Premier objectif exécutable

Réalise les seize secteurs de R01, La Côte effondrée, avec un parcours complet et sauvegardable. Le prototype en constitue une réduction, pas une liste de salles déjà finies.

La première commande transporte deux filtres. Le ravin n’est pas franchissable avec les moyens initiaux. La galerie exige une charge compacte. Le détour remonte vers le quai et traverse une zone de présence d’Échoués avant le terminal. La livraison donne un module à acheminer vers la pompe. Sa remise en service rend disponibles les éléments du franchissement. Le joueur les transporte réellement jusqu’au chantier, construit puis revient à la station par la route restaurée.

Conserve les deux identités de colis et les transferts atomiques. Une action répétée au terminal ne duplique aucun module. Un colis déposé reste dans son secteur. Un pont reste construit après rechargement. Les menus mettent le solo en pause.

Le mode de secours ne fournit pas d’inventaire gratuit : il conserve la position des charges abandonnées et explique les conséquences.

## Travail sur le contrôleur

Utilise un pas de simulation stable et des collisions adaptées au moteur. Sépare l’entrée, la simulation et la présentation. Les animations ne commandent pas directement les statistiques de mission.

Ajoute une vraie enveloppe de cargaison et des règles de mains libres. La stabilité dépend du terrain et du chargement ; il n’y a pas de chutes aléatoires sur sol plat. Privilégie correction, anticipation et récupération.

Pas de double saut, wall-run, roulade invulnérable répétitive ou grappin attachable à tout pixel. Un outil nouveau résout une contrainte compréhensible.

## Travail sur le level design

Avant les images finales, crée une coupe géographique avec altitudes, portes nommées, sous-zones et passages de fret. Chaque sortie doit correspondre à une entrée valide, avec position et sens cohérents. Vérifie le trajet inverse.

Les seize secteurs ne sont pas seize couloirs en file indienne. Intègre branches, boucle basse, liaison technique, belvédère, itinéraire de retour et anciens obstacles réinterprétés avec le matériel acquis.

Teste le graphe avec Sam seul, une charge compacte, une charge volumineuse et une personne secourue lorsque le système est ajouté. Un navmesh valide pour le corps ne garantit pas une mission accomplissable avec son fret.

## Travail artistique

La cible finale est réaliste et détaillée, sans pixel art. Remplace les silhouettes provisoires par des sprites entiers cohérents. Valide Sam immobile avant ses animations. Ne mélange pas des membres de provenance incompatible.

Utilise des couches séparées de vraie parallaxe : ciel, masses lointaines, relief régional, ouvrages, fond proche, terrain jouable, premiers plans et atmosphère. Les grands repères gardent leur position globale. Une seule image qui glisse n’est pas une production de parallaxe suffisante.

Les matériaux, l’humidité, les ruines et les fondations ont une logique. Les portes et plateformes collent aux collisions. La caméra révèle les réceptions et n’écrase pas Sam au profit d’un paysage.

Lis les prompts d’assets et le manifeste. Inscris les médias absents comme absents. Les fichiers témoins audio ne bloquent rien et un vrai média valide doit les remplacer automatiquement.

## Travail sur les systèmes suivants

Quand R01 est validée, étends d’abord à deux régions réellement différentes, puis implémente les véhicules, transferts, IA, chantiers et sauvegardes complexes. Les MULEs ciblent les cargos ; les ennemis humains létaux et les Échoués ont des comportements distincts.

Les rencontres majeures ont des objectifs spatiaux et logistiques. Ne fais pas une arène obligatoire tous les dix écrans. Le joueur doit parfois pouvoir fuir, secourir ou récupérer au lieu de tuer.

Les dix régions, trente commandes principales, quarante-cinq secondaires, quatre centres et vingt-quatre habitants constituent le contenu cible. Respecte les fiches, les prérequis et les conséquences. Les durées de campagne sont à mesurer, jamais à affirmer sur la seule base d’un nombre de JSON.

## Narration

Le problème original est qu’un réseau peut annoncer une livraison que personne n’a reçue. L’enquête relie automatismes, falsifications locales, archives et souffrance réelle. Ne déclare pas que le réseau ressuscite les morts.

Préserve la différence entre canon, adaptation 2D et invention narrative locale. Ne mélange pas la chronologie de plusieurs épisodes par facilité. Les répliques du dossier sont originales et peuvent être développées, pas attribuées à des scènes officielles.

Chaque habitant apporte besoin, service, histoire et changement de décor. Les récompenses affectives ne doivent pas toujours être remplacées par une arme plus puissante.

## Qualité et bilan

Lance les tests disponibles avant et après tes modifications. Ajoute des tests pour tout nouveau transfert, verrou, migration ou branche de mission. Ouvre le jeu, effectue un parcours et capture les écrans effectivement rendus lorsque les outils le permettent. Les tests purement statiques ne valent pas un test de gameplay.

Teste la partie hors ligne, l’absence de médias, l’inventaire chargé, les transitions rapides, une reprise de sauvegarde, le secours, les périphériques disponibles et la fin du parcours.

À la fin de chaque lot, livre les fichiers réellement modifiés, les commandes exactes de lancement, les tests exécutés, les résultats, les limites rencontrées et l’état des fonctionnalités. Mets STATUS.md à jour sans déplacer discrètement une fonctionnalité de « prévue » à « validée ».

Ne t’arrête pas à une longue liste de suggestions : réalise le lot demandé, vérifie-le et conserve une continuité propre pour le lot suivant. N’annonce jamais un déploiement, une intégration, un benchmark, une licence média, une animation ou une fonctionnalité multijoueur qui n’existe pas dans le résultat.


---

# Sources et registre de fidélité

Consultation : 10 septembre 2026. Sources primaires de référence, limitées au jeu initial et à Director’s Cut. Les pages peuvent présenter d’autres produits, tarifs et actualités ; ceux-ci ne servent pas de base au dossier.

[R1] PlayStation France — présentation de Death Stranding. Mission de Sam, cadre du monde et entraide.
https://www.playstation.com/fr-fr/games/death-stranding/

[R2] PlayStation Blog — Hit the Ground Running With These Day-One Death Stranding Tips, 7 novembre 2019. Hauteur et disposition des charges, équilibre, outils, Échoués, Odradek et MULEs.
https://blog.playstation.com/2019/11/07/hit-the-ground-running-with-these-day-one-death-stranding-tips/

[R3] PlayStation Blog — Death Stranding Director’s Cut launches on PS5 September 24, 2021, 8 juillet 2021. Périmètre des contenus supplémentaires.
https://blog.playstation.com/2021/07/08/death-stranding-directors-cut-launches-on-ps5-september-24-2021/

[R4] 505 Games — site officiel Death Stranding PC. Présentation et système d’entraide.
https://deathstrandingpc.505games.com/en/

## Registre

Éléments officiels conservés : Sam Bridges, BB, BRIDGES, Odradek, MULEs, Échoués, réseau chiral et équipements de référence. Leur traduction exacte et leurs spécifications d’édition doivent être verrouillées lors de la production.

Adaptations 2D : enveloppe de cargaison latérale, graphe humain/fret, conditions de passages, cadrage, règles de collision et réglages de simulation. Ce ne sont pas des constantes officielles.

Créations originales : sous-titre, dix régions, habitants locaux, commandes, dialogues et intrigue des confirmations archivées. Elles ne sont pas présentées comme des faits canoniques.

À valider avant scénario final : insertion chronologique exacte, rôle et disponibilité de chaque personnage officiel, règles précises des morts et grandes transformations, sélection de technologies Director’s Cut, références visuelles et médias autorisés.

Aucune scène dialoguée de ce dossier n’est une citation du jeu. Les valeurs de masse, cadences, distances et objectifs de durée sont des propositions d’équilibrage.
