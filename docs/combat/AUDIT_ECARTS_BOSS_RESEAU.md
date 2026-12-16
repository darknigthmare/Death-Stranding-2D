# Écarts historiques — lot boss et réseau

Comparaison des ensembles de lignes non vides, espaces de bord ignorés. Ni ordre ni multiplicité ni équivalence fonctionnelle ne sont vérifiés.

| Fichier | Anciennes | Main | Anciennes non identiques | Nouvelles |
|---|---:|---:|---:|---:|
| modes/echos-de-la-greve/boss.js | 598 | 644 | 31 | 77 |
| modes/echos-de-la-greve/netplay-server.cjs | 173 | 220 | 5 | 52 |
| modes/echos-de-la-greve/qa/reseau-logique.cjs | 232 | 259 | 8 | 35 |
| docs/combat/BOSS_ET_RENCONTRES.md | 215 | 215 | 1 | 1 |
| docs/combat/data/boss-et-rencontres.json | 920 | 920 | 1 | 1 |
| modes/echos-de-la-greve/boss-data.js | 931 | 931 | 1 | 1 |
| modes/echos-de-la-greve/qa/boss-compendium.cjs | 133 | 146 | 3 | 16 |
| outils/lib/boss-engine.cjs | 47 | 48 | 1 | 2 |

## Exemples de lignes anciennes non identiques

### modes/echos-de-la-greve/boss.js

- const content=host.StrandContent,art=host.StrandAssets||{},bossArt=host.StrandBossAssets||{};
- ['intro','active','collect'].includes(s.phase)&&Number.isInteger(s.tick)&&s.tick>=0&&s.tick<=18000&&
- attackOK&&(!['tell','attack'].includes(b.phase)||attack)&&[1,2].includes(b.tier)&&Number.isInteger(b.cycle)&&scalar(b.cycle,0,1000)&&
- s.stats&&['damageDealt','damageTaken','guarded','avoided','attacks','signatures','cargoHits'].every(key=>scalar(s.stats[key],0,100000))&&Number.isInteger(s.nextId)&&s.nextId>0);

### modes/echos-de-la-greve/netplay-server.cjs

- 'static-completion-20261125','story-completion-20261125','static-domains-20261125','static-extension-20261125']) visit('assets/' + folder);
- 'input.js','input.css','moves-data.js','relationships.js','lessons.js','lessons.css','boss-data.js','boss-guide.js','boss-guide.css','netplay.js','netplay-server.cjs']) {
- 'docs/combat/production/20261125-extension/DOJO.md']);
- const types = {'.html':'text/html; charset=utf-8','.css':'text/css','.js':'text/javascript','.webp':'image/webp','.png':'image/png','.md':'text/plain; charset=utf-8'};

### modes/echos-de-la-greve/qa/reseau-logique.cjs

- const extensionModules=['lessons.js','lessons.css','boss-data.js','boss-guide.js','boss-guide.css'];
- const staticPoses=['static-20261125','static-universe-20261125','static-completion-20261125','story-completion-20261125','static-domains-20261125','static-extension-20261125'].map(
- proof.checks.push('Recursive fingerprint: all five new modules and extension images participate; symlinks and source formats excluded');
- for(const file of new Set(['static-assets.html','static-assets.css','static-assets.js','static-assets-data.js','campaign.js','campaign.css','input.js','input.css','moves-data.js','

### docs/combat/BOSS_ET_RENCONTRES.md

- Source principale SHA-256 : '59eaab71a30a97663c4d9d8cd087e5022ffccc2e2dbe817dd468c341a43ae806'. L’extracteur ne modifie jamais le moteur ; il ajoute un accès de lecture dans une co

### docs/combat/data/boss-et-rencontres.json

- "sha256": "59eaab71a30a97663c4d9d8cd087e5022ffccc2e2dbe817dd468c341a43ae806",

### modes/echos-de-la-greve/boss-data.js

- "sha256": "59eaab71a30a97663c4d9d8cd087e5022ffccc2e2dbe817dd468c341a43ae806",

### modes/echos-de-la-greve/qa/boss-compendium.cjs

- test('The Boss engine differs from main only in two remappable cargo instruction strings',()=>{
- const old=cp.execFileSync('git',['show','8d274a015e0edf314a853630031d5eb507354811:modes/echos-de-la-greve/boss.js'],{cwd:repo,encoding:'utf8'});
- const expected=old.replace('Colis saisi · rejoignez le dépôt à gauche puis appuyez sur T','Colis saisi · rejoignez le dépôt à gauche puis utilisez la commande Colis').replace('Appr

### outils/lib/boss-engine.cjs

- function inspectEngine(){

Aucune récupération automatique ; tests et analyse sémantique nécessaires.
