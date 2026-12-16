# Écarts historiques — dojo et interface

Comparaison des ensembles de lignes non vides, espaces de bord ignorés. Ni ordre ni multiplicité ni équivalence fonctionnelle ne sont vérifiés.

| Fichier | Anciennes | Main | Anciennes non identiques | Nouvelles |
|---|---:|---:|---:|---:|
| modes/echos-de-la-greve/app.js | 885 | 944 | 33 | 92 |
| modes/echos-de-la-greve/index.html | 20 | 21 | 1 | 2 |
| modes/echos-de-la-greve/lessons.js | 125 | 151 | 5 | 31 |
| modes/echos-de-la-greve/qa/lessons-canvas.cjs | 61 | 72 | 9 | 20 |
| modes/echos-de-la-greve/qa/lessons.cjs | 169 | 217 | 7 | 55 |

## Exemples de lignes anciennes non identiques

### modes/echos-de-la-greve/app.js

- const ids = Object.keys(fighters);
- const config = {mode:'story', p1:'sam', p2:'higgs', stage:'shore', difficulty:'normal', opponent:'cpu', outfit1:'atelier', outfit2:'atelier', count:'4', humans:'1', challenge:'survival',boss:'lion',bo
- const copy = {arcade:'Trois adversaires jusqu’au rival.', versus:'Duel contre l’IA ou à deux en local.', tournament:'Tableau à élimination directe.', training:'Dojo libre et huit exercices dirigés.'};
- copy.boss='Quatre Échoués géants, camion et convoi MULE.';
- '<section class="shelf"><div class="shelfhead"><h2>Modes de combat</h2></div><div class="tiles">' + tiles + '</div><div class="archives">' +

### modes/echos-de-la-greve/index.html

- <script src="content.js"></script><script src="asset-geometry-20261124.js"></script><script src="assets.js"></script><script src="boss-geometry-20261124.js"></script><script src="boss-assets.js"></scr

### modes/echos-de-la-greve/lessons.js

- {id:'combo',title:'Confirmer puis enchaîner',summary:'Sur un léger qui touche, enchaîne immédiatement le lourd.',steps:['Approche et touche avec Léger {light}.','Pendant la récupération du léger confi
- const ids=lessons.map(lesson=>lesson.id),fighters=()=>Object.keys(host.StrandContent?.fighters||{});
- if(!definition||!sheet?.techniques?.length)throw new Error('Exercice ou fiche de combattant indisponible.');
- let previous=null,lastTick=-1,firstTick=null,held=0,blocks=0,lastAttack=-120,attack=null,whiff=null,resource=null,signature=null,combo=false;
- for(const action of ['left','right','down','light','heavy'])if(!!bot[action]!==!!wanted[action]){bot[action]=!!wanted[action];commands.push([2,action,!!wanted[action]]);}

### modes/echos-de-la-greve/qa/lessons-canvas.cjs

- /* Native Canvas proof of two guided exercises. This renders StrandFight, not
- const scripts=['content.js','asset-geometry-20261124.js','assets.js','moves-data.js','lessons.js','fight.js'];
- function controls(){const held={};return wanted=>{for(const action of ['left','right','guard','light'])if(!!held[action]!==!!wanted[action]){held[action]=!!wanted[action];engine.input(1,action,!!wante
- for(const id of ['guard-high','punish']){
- const lesson=host.StrandLessons.createSession(id,'sam');let state=lesson.status(),frame=0;

### modes/echos-de-la-greve/qa/lessons.cjs

- function driver(send){const held={};return wanted=>{for(const action of ['left','right','down','guard','light','heavy','special','throw','up'])if(!!held[action]!==!!wanted[action]){held[action]=!!want
- check('All eight exercises complete through real engine inputs with measured objectives',()=>{
- for(const id of ['distance','reach','punish','resource','signatures','combo'])assert.equal(runLesson(a,id,'sam',{idle:true,optional:true,limit:400}).phase,'active',id);
- const remap={right:'e',light:'b',heavy:'c',special:'v',guard:'x',down:'n'},keys={left:'q',right:'e',up:'z',down:'n',guard:'x',light:'b',heavy:'c',special:'v',throw:'t'};
- const a=appWorld({storage,remap});a.click('[data-act="mode"][data-mode="training"]');a.click('[data-act="lessons"]');

Les 18 fichiers divergents ont désormais une comparaison textuelle dans trois rapports. Aucun test exécuté ni récupération automatique.
