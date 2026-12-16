# Audit VFX — rendu procédural et sprites

Lecture statique de fight.js et boss.js. Aucun rendu exécuté. Les appels et types ne sont pas des assets uniques.

## Duel

Particules burst : durée 12 à 25 pas, vitesse initiale 1 à 6, RNG visuel. Sept types de projectile sprite : sam, higgs, cliff, recall, gate, heartman, memory. Higgs et gate ancrés au sol ; recadrage natif et conservation du ratio.

### Appels burst

- `burst(m,f.x,FLOOR-3,ICE,4)`
- `burst(m,f.x,FLOOR-78,ICE,18)`
- `burst(m,f.x,FLOOR-72,ICE,18)`
- `burst(m,f.x,FLOOR-4,stages[stageId(m)].light,5)`
- `burst(m,marker.x,FLOOR-9,AMBER,7)`
- `burst(m, f.x + f.face * 25, FLOOR - (action.key === 'fan' ? 130 : 75), ICE, 8)`
- `burst(m, f.x, FLOOR - 45, ICE, 15)`
- `burst(m, f.x, FLOOR - 55, AMBER, 7)`
- `burst(m, defender.x, FLOOR - 90, ICE, 13)`
- `burst(m,victim.x-face*16,FLOOR-victim.y-(kind==='sweep'?30:victim.crouch?60:90),blocked?ICE:shattered?AMBER:'#fff2c9',blocked?8:14)`
- `burst(m,mark.x,FLOOR-9,AMBER,14)`
- `burst(m,v.x,FLOOR-68,f.spec.trim,35)`

### Techniques explicitement testées dans effects

- syncope
- diehardman
- mama
- winch
- relief
- mule

## Boss

Cinq types de dangers : orb, bolt, spike, slam, ring ; quatre sprites distincts tar-orb, mule-bolt, tar-spike (partagé), chiral-ring. Repli géométrique si sprite indisponible. Effets circulaires de durée 22 : hit, cargo, guard, swing, blink, scan. Avertissements de zone et jauge temporelle déclarés.

## Backlog proposé

Distinguer sprites fixes, séquences animées, effets procéduraux, impacts et avertissements lisibles. Vérifier Timefall, goudron, chiralium, Odradek, BB, armes DS2, finalités, transitions et variantes originales ; aucune absence globale déduite de ce seul audit. Tester effets réduits et lisibilité sans couleur.
