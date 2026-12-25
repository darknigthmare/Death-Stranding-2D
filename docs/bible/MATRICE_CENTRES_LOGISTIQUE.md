# Matrice des centres, logistique et progression

Extraction de la bible historique, état conçu ; aucune implémentation déduite. Les quatre centres sont originaux au projet.

| ID | Centre | Région | Services et évolution |
|---|---|---|---|
| C01 | Station littorale BRIDGES | R01 | Réception, premier inventaire, casier, repos et apprentissage de la reconstruction. Le paysage visible depuis l’entrée permet de comparer l’avant et l’après. Le centre ne dispose pas dès le début de tous les plans du jeu. |
| C02 | Atelier froid du bassin | R05 | Cœur du transport lourd : atelier, garage, quai, capacités de stockage et redistribution des commandes. Il relie les branches rurales à la montagne et à la ville. Son activité visuelle évolue avec les travaux. |
| C03 | Clinique basse | R07 | Soins, missions de secours, conservation de fournitures et accès au métro. Les livraisons médicales ont des bénéficiaires identifiables. Les urgences sont scénarisées et compatibles avec la pause solo. |
| C04 | Abri des transmissions | R09 | Calibration, préparation des lots finaux, archives et coordination régionale. Il ne remplace pas les services des autres centres ; le transport lourd reste organisé depuis le bassin. |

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

## 13. Progression narrative

Le conflit original oppose un réseau qui confirme et des personnes qui attendent. Les messages répétés ne prouvent pas une résurrection. L’enquête révèle des automatismes, des erreurs et des décisions humaines, au milieu de phénomènes surnaturels qui restent ceux de l’univers.

La campagne comporte sept mouvements : absence de réponses ; routes mensongères ; découverte des archives répétées ; reconstruction de la confiance ; réseau sans approvisionnement ; expédition finale ; réponse authentique et épilogue.

Les fins ne reposent pas sur un choix rouge/bleu au dernier terminal. Elles lisent des faits accomplis : communautés soutenues, axes secondaires rétablis, secours préparés, archives préservées et fausses confirmations retirées du système actif. La fin minimale reste une vraie conclusion, pas une punition qui annule la campagne.

## Réception proposée

Pour chaque centre : accès, géométrie, services, stocks, interfaces, commandes, évolution visuelle et sauvegarde. Pour chaque transfert : conservation de l'identité et de la quantité des colis, échec sans duplication, reprise et test. Les extraits sont des exigences, pas des preuves de réalisation.
