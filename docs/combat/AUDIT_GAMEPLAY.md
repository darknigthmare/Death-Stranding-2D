# Audit des catalogues de gameplay

Extraction des catalogues générés de main ; valeurs du simulateur, non canoniques. Les empreintes source déclarées ne sont pas recalculées et le moteur n'est pas exécuté.

## Actions duel et boss

| Mode | ID | Propriétaire | Nom | Coût | Timing déclaré |
|---|---|---|---|---:|---|
| Duel | MOVE:common:light | common | Coup léger | 0 | 5/3/10 |
| Duel | MOVE:common:heavy | common | Coup lourd | 0 | 14/4/19 |
| Duel | MOVE:common:sweep | common | Balayage | 0 | 8/4/16 |
| Duel | MOVE:common:lift | common | Coup montant | 0 | 12/4/22 |
| Duel | MOVE:common:air | common | Frappe aérienne | 0 | 7/6/15 |
| Duel | MOVE:common:grab | common | Projection | 0 | 7/2/24 |
| Duel | MOVE:sam:sam | sam | Bola de liaison | 28 | 16/1/23 |
| Duel | MOVE:higgs:higgs | higgs | Marée noire | 28 | 25/5/20 |
| Duel | MOVE:fragile:fragile | fragile | Pas de Grève | 28 | 12/4/18 |
| Duel | MOVE:cliff:cliff | cliff | Écho de section | 28 | 17/9/21 |
| Duel | MOVE:sam:brace | sam | Reprise d’appui | 14 | 8/6/18 |
| Duel | MOVE:sam:parry | sam | Parade au lien | 18 | 4/5/25 |
| Duel | MOVE:fragile:fan | fragile | Éventail de pluie | 18 | 11/4/20 |
| Duel | MOVE:fragile:beacon | fragile | Point de retour | 16 | 15/1/13 |
| Duel | MOVE:higgs:mine | higgs | Empreinte d’or | 21 | 18/1/16 |
| Duel | MOVE:higgs:feint | higgs | Faux départ | 14 | 9/10/20 |
| Duel | MOVE:cliff:post | cliff | Poste avancé | 18 | 19/1/15 |
| Duel | MOVE:cliff:recall | cliff | Rappel de section | 16 | 12/1/22 |
| Duel | MOVE:mule:mule | mule | Balayage de capteur | 28 | 18/12/17 |
| Duel | MOVE:mule:crate | mule | Consigne mobile | 18 | 16/1/18 |
| Duel | MOVE:mule:retrieve | mule | Saisie de lot | 16 | 13/3/24 |
| Duel | MOVE:diehardman:diehardman | diehardman | Ordre de maintien | 28 | 11/5/21 |
| Duel | MOVE:diehardman:gate | diehardman | Ligne d’arrêt | 18 | 17/6/22 |
| Duel | MOVE:diehardman:relief | diehardman | Relève | 16 | 8/4/16 |
| Duel | MOVE:mama:mama | mama | Point d’ancrage | 28 | 18/1/16 |
| Duel | MOVE:mama:deck | mama | Tablier | 18 | 16/10/21 |
| Duel | MOVE:mama:winch | mama | Treuil | 16 | 12/8/15 |
| Duel | MOVE:heartman:heartman | heartman | Impulsion témoin | 28 | 15/16/18 |
| Duel | MOVE:heartman:memory | heartman | Mémoire de phase | 18 | 14/1/17 |
| Duel | MOVE:heartman:syncope | heartman | Syncope du signal | 16 | 10/6/24 |
| Boss | BOSS_MOVE:common:light | common | Léger | 0 | {"firstEffect":6,"clearAt":20,"nextUncancelledStartAt":21,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:common:heavy | common | Lourd | 0 | {"firstEffect":14,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:common:sweep | common | Balayage | 0 | {"firstEffect":6,"clearAt":20,"nextUncancelledStartAt":21,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:common:lift | common | Montant | 0 | {"firstEffect":14,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:common:grab | common | Frappe d’appui / Colis | 0 | {"firstEffect":6,"clearAt":20,"nextUncancelledStartAt":21,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:common:finish | common | Charge chirale | 70 | {"firstEffect":22,"clearAt":52,"nextUncancelledStartAt":53,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:sam:bola | sam | Bola de liaison | 28 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:sam:brace | sam | Reprise d’appui | 14 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:sam:parry | sam | Parade au lien | 18 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:fragile:blink | fragile | Pas de Grève | 28 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:fragile:fan | fragile | Éventail de pluie | 18 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:fragile:beacon | fragile | Point de retour | 16 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:higgs:tar | higgs | Marée noire | 28 | {"firstEffect":23,"clearAt":45,"nextUncancelledStartAt":46,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:higgs:mine | higgs | Empreinte d’or | 21 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:higgs:feint | higgs | Faux départ | 14 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:cliff:salvo | cliff | Écho de section | 28 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:cliff:post | cliff | Poste avancé | 18 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:cliff:recall | cliff | Rappel de section | 16 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:mule:scan | mule | Balayage de capteur | 28 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:mule:crate | mule | Consigne mobile | 18 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:mule:retrieve | mule | Saisie de lot | 16 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:diehardman:order | diehardman | Ordre de maintien | 28 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:diehardman:gate | diehardman | Ligne d’arrêt | 18 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:diehardman:relief | diehardman | Relève | 16 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:mama:anchor | mama | Point d’ancrage | 28 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:mama:deck | mama | Tablier | 18 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:mama:winch | mama | Treuil | 16 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:heartman:pulse | heartman | Impulsion témoin | 28 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:heartman:memory | heartman | Mémoire de phase | 18 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |
| Boss | BOSS_MOVE:heartman:syncope | heartman | Syncope du signal | 16 | {"firstEffect":12,"clearAt":34,"nextUncancelledStartAt":35,"unit":"pas de simulation à 60 Hz","convention":"Effet unique quand frame atteint delay ; suppression à frame >= duration. Pas de fenêtre active de mêlée persistante."} |

## Rencontres historiques

| ID | Nom | Stage | Patterns |
|---|---|---|---|
| lion | Catcher léonin | tar-basin | charge, ring, pounce |
| squid | Catcher aquatique | shore | spikes, orbs, ring |
| whale | Baleine de goudron | tar-basin | orbs, spikes, breach |
| giant | Géant de goudron | shore | stomp, ring, orbs |
| truck | Camion MULE | mule-camp-dry | bolts, charge, bolts |
| convoy | Convoi MULE | mule-camp | bolts, charge, bolts |

## Dialogues relationnels

| ID | Identités | Orientations |
|---|---|---|
| REL:fragile:sam | sam, fragile | 2 |
| REL:higgs:sam | sam, higgs | 2 |
| REL:cliff:sam | sam, cliff | 2 |
| REL:mule:sam | sam, mule | 2 |
| REL:diehardman:sam | sam, diehardman | 2 |
| REL:mama:sam | sam, mama | 2 |
| REL:heartman:sam | sam, heartman | 2 |
| REL:fragile:higgs | fragile, higgs | 2 |
| REL:cliff:fragile | fragile, cliff | 2 |
| REL:fragile:mule | fragile, mule | 2 |
| REL:diehardman:fragile | fragile, diehardman | 2 |
| REL:fragile:mama | fragile, mama | 2 |
| REL:fragile:heartman | fragile, heartman | 2 |
| REL:cliff:higgs | higgs, cliff | 2 |
| REL:higgs:mule | higgs, mule | 2 |
| REL:diehardman:higgs | higgs, diehardman | 2 |
| REL:higgs:mama | higgs, mama | 2 |
| REL:heartman:higgs | higgs, heartman | 2 |
| REL:cliff:mule | cliff, mule | 2 |
| REL:cliff:diehardman | cliff, diehardman | 2 |
| REL:cliff:mama | cliff, mama | 2 |
| REL:cliff:heartman | cliff, heartman | 2 |
| REL:diehardman:mule | mule, diehardman | 2 |
| REL:mama:mule | mule, mama | 2 |
| REL:heartman:mule | mule, heartman | 2 |
| REL:diehardman:mama | diehardman, mama | 2 |
| REL:diehardman:heartman | diehardman, heartman | 2 |
| REL:heartman:mama | mama, heartman | 2 |

8 miroirs déclarés. Les dialogues sont des créations du simulateur. Les actions boss et duel sont des unités distinctes ; ne pas assimiler aux sprites. Le Consignateur relève du module original séparé.
