# Matrice campagne — ennemis, équipements et animations

Extraction de la bible historique. Toutes les lignes sont conçues ; implémentation campagne non vérifiée. Les équipements du combat ne prouvent pas leur fonctionnement dans La Ligne silencieuse.

## Ennemis

| Type | Fonction |
|---|---|
| MULE en patrouille | recherche le signal de cargaison, se déplace sur sa route, alerte localement et rapporte un objet saisi au dépôt. |
| MULE de récupération | privilégie les caisses au sol, peut perdre la trace de Sam mais conserver un objectif sur la cargaison. |
| MULE gardien de dépôt | protège les accès du stock. Son comportement ne se transforme pas automatiquement en poursuite à travers dix régions. |
| Groupe humain létal | séparé des MULEs par identification, comportement et conséquences. La décision d’emploi d’armes létales doit rester intelligible. |
| Échoué de proximité | perception graduée, approche lente, retenue de souffle, saisie et repli. Ne pas inventer un nom d’espèce simplement pour varier sa couleur. |
| Grande manifestation | forme référencée, règles d’attaque et scène spécifique. Les appellations de la rencontre n’en font pas une catégorie zoologique officielle. |

## Équipement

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

Les quatre dernières entrées restent en réserve selon la bible.

## Animation

- **Locomotion** : repos, observation, marche légère, marche chargée, montée, descente, course autorisée, freinage, pivot, marche accroupie et marche dans l’eau.
- **Stabilité** : léger balancement, correction gauche/droite adaptée à la vue, glissement, trébuchement récupéré, chute, réception et relèvement. Les variantes traduisent l’origine de l’effort plutôt que secouer le sprite entier.
- **Traversée** : pose d’échelle, montée et descente, prise et lâcher de corde, suspension, franchissement bas, montée au rebord, saut court, réception sur pente et reprise d’appui.
- **Cargaison** : examiner, saisir, déposer, fixer, enlever, porter une caisse en main, fixer sur un support, transférer vers casier et véhicule, ramasser un colis tombé, utiliser un traitement de conteneur.
- **Outils et combat** : scan, équipement, visée, tir, rechargement, usage du strand, neutralisation, lancer, coupe-cordon, recul d’impact et lutte contre une saisie.
- **BB et repos** : regarder, vérifier, rassurer, se reposer, reprendre son équipement. Les séquences sensibles sont animées avec continuité, pas par substitution brusque du visage.
- **Véhicules** : monter, descendre, charger, contrôler, freinage, patinage, panne et stationnement.
