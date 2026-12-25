# Audit audio — synthèse et ressources physiques

Lecture statique de fight.js, boss.js et arbre main. 0 fichier audio autonome identifié par extension. Cela ne prouve pas l'absence de données audio intégrées. Les sons du moteur sont synthétisés par Web Audio ; pas de certification d'écoute.

## Ambiances déclarées

| Stage | Paramètres |
|---|---|
| shore | filter:'lowpass',hz:540,level:.075,cue:'surf',interval:9,x:.18 |
| terminal | filter:'lowpass',hz:680,level:.038,hum:58,cue:'door',interval:12,x:.86 |
| terminal-hangar | filter:'lowpass',hz:360,level:.025,hum:58,cue:'door',interval:16,x:.86 |
| battlefield | filter:'bandpass',hz:380,level:.055,cue:'radio',interval:13,x:.16 |
| mule-camp | filter:'highpass',hz:1250,level:.035,cue:'beacon',interval:11,x:.87 |
| mule-camp-dry | filter:'bandpass',hz:720,level:.06,cue:'beacon',interval:11,x:.87 |
| heartman-lab | filter:'lowpass',hz:170,level:.022,hum:72,cue:'ecg',interval:7,x:.12 |
| mama-workshop | filter:'bandpass',hz:340,level:.03,hum:92,cue:'winch',interval:12,x:.82 |
| ruined-factory | filter:'lowpass',hz:410,level:.045,hum:49,cue:'pipe',interval:10,x:.84 |
| timefall-shelter | filter:'lowpass',hz:1900,level:.06,cue:'drip',interval:6,x:.1 |
| tar-basin | filter:'lowpass',hz:260,level:.055,cue:'bubble',interval:9,x:.84 |
| mountain-pass | filter:'bandpass',hz:960,level:.07,cue:'gust',interval:11,x:.16 |
| port-knot | filter:'lowpass',hz:430,level:.052,cue:'surf',interval:12,x:.15 |
| incinerator | filter:'bandpass',hz:560,level:.04,hum:52,cue:'gust',interval:14,x:.72 |
| south-knot-ruins | filter:'lowpass',hz:1700,level:.055,cue:'drip',interval:8,x:.16 |
| timefall-farm | filter:'lowpass',hz:1450,level:.05,cue:'gust',interval:12,x:.82 |
| mountain-knot-approach | filter:'bandpass',hz:1020,level:.065,cue:'gust',interval:11,x:.15 |
| magellan-ds2 | filter:'lowpass',hz:620,level:.035,hum:64,cue:'winch',interval:14,x:.84 |
| plate-gate-ds2 | filter:'bandpass',hz:280,level:.035,hum:48,cue:'gust',interval:16,x:.24 |
| sandstorm-ds2 | filter:'lowpass',hz:1850,level:.055,cue:'gust',interval:10,x:.82 |
| dunes-ds2 | filter:'bandpass',hz:1180,level:.04,cue:'gust',interval:15,x:.18 |

## Signatures sonores

- sam
- fragile
- higgs
- cliff
- mule
- diehardman
- mama
- heartman

Dix familles de cues : surf, door, radio, beacon, ecg, winch, pipe, drip, bubble, gust. Boss : oscillateur et bruit filtré ; sons de garde, dégâts, livraison et avertissement déclarés. Le rapport historique ambience-qa-20261119.json couvre 11 profils via VM, sans écoute matérielle. Ne pas assimiler ces preuves à une recette actuelle.

## Backlog proposé

Vérifier couverture des arènes sans preset, kits originaux et DS2, voix, impacts spécifiques, interfaces, musiques originales ou licenciées, mixage, boucles et accessibilité. Aucun extrait officiel n'est déclaré livré par cet audit.
