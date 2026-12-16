# Audit commandes, réseau et campagne Les Nœuds rompus

Lecture statique de input.js, netplay.js et campaign.js de main. Pas de test matériel, réseau ni navigateur.

## Commandes

| ID | Action | Manette déclarée |
|---|---|---|
| left | Gauche | Croix / stick vers la gauche |
| right | Droite | Croix / stick vers la droite |
| up | Saut | Croix / stick haut · bouton du bas (A / ×) |
| down | Bas | Croix / stick bas |
| light | Coup léger | Bouton de gauche (X / □) |
| heavy | Coup lourd | Bouton du haut (Y / △) |
| special | Signature | Bouton de droite (B / ○) |
| guard | Garde | Épaule ou gâchette gauche (LB / L1 · LT / L2) |
| throw | Projection · Colis / Appui en Boss | Épaule droite (RB / R1) |
| finish | Finalité | Gâchette droite (RT / R2) |
| taunt | Geste de défi · duels locaux | Clic du stick gauche (L3) · duels locaux |

Trois profils, deux joueurs, sept valeurs de zone morte, détection de collision de touches, migration de la commande taunt. Réseau : dix commandes déclarées, taunt exclu. Opérations littérales call détectées : leave. Relais HTTP(S), reprise de session, options audio et décor statique déclarés ; disponibilité du serveur non testée.

## Campagne originale Les Nœuds rompus

- balise-sans-adresse : Balise sans adresse
- detour-higgs : Le détour d’Higgs
- ordre-ferme : L’ordre fermé
- memoire-ouverte : Ce qui répond encore
- convoi-des-retours : Le convoi des retours
- dernier-lien : Le dernier lien

Les scènes sont une fiction du simulateur, distincte de La Ligne silencieuse et des chapitres officiels. Trois difficultés, sauvegarde indépendante et transitions de victoire/défaite déclarées. Vérifier la reprise, les conditions de victoire, la compatibilité des commandes et les restrictions de roster par mode.
