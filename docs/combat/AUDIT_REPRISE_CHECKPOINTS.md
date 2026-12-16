# Comparaison à trois arbres — modifications historiques

Base commune 8d274a015e0edf314a853630031d5eb507354811. Pour chaque chemin modifié entre la base et un checkpoint, comparaison de son état final avec main. identical = état repris exactement ; different = état différent, à examiner ; absent = chemin absent de main. Une différence n'est pas une perte fonctionnelle.

| Checkpoint | Chemin | État | SHA checkpoint | SHA main |
|---|---|---|---|---|
| echos-extension-boss-checkpoint-20261125 | modes/echos-de-la-greve/boss.js | different | 2c8a08b666ca1535b3d88a8f54811bb6998978e7 | b6b57f95cd0cfc74ef69c59212cd3fa6f759829f |
| echos-extension-boss-checkpoint-20261125 | modes/echos-de-la-greve/netplay-server.cjs | different | 94ae53bd4ad6d9cb03605c47c8861ac54987effe | 1ad1b649a031984d321daa332c4124fe4872a7d8 |
| echos-extension-boss-checkpoint-20261125 | modes/echos-de-la-greve/qa/reseau-logique.cjs | different | ed659d1a6522b07b03d1feac4bc0d0c8d42a6e9a | b1b5b8df7d8c2a7dac67c4fcf911084ca79650e5 |
| echos-extension-boss-checkpoint-20261125 | docs/combat/BOSS_ET_RENCONTRES.md | different | 69f89a8478ac4537e087c3a08805616012c5af21 | 81ceeb00f9d4eff5418822ad3188a4288513b318 |
| echos-extension-boss-checkpoint-20261125 | docs/combat/data/boss-et-rencontres.json | different | dda8cc300be6f180a4b70bee73acdd7c72536cd4 | 6f3a558d0cf515fa836d6fb8b7b9e4c5c1653136 |
| echos-extension-boss-checkpoint-20261125 | docs/combat/production/20261125-extension/BOSS_COMPENDIUM.md | identical | c4bb955dceb49b7d41dc8cf05994b8c891330183 | c4bb955dceb49b7d41dc8cf05994b8c891330183 |
| echos-extension-boss-checkpoint-20261125 | docs/combat/production/20261125-extension/boss-compendium-verification.json | identical | 5a4964fbed7b7e5542a739c67dfbad31398985ea | 5a4964fbed7b7e5542a739c67dfbad31398985ea |
| echos-extension-boss-checkpoint-20261125 | docs/combat/production/20261125-extension/integration-verification.json | identical | b4b1e837e5c9b3e5727fb39cd52be7e62807e0f0 | b4b1e837e5c9b3e5727fb39cd52be7e62807e0f0 |
| echos-extension-boss-checkpoint-20261125 | docs/combat/production/20261125-extension/network-verification.json | identical | 7cfa6ed7a712050e3a2a48f32bf1dad7cabee53e | 7cfa6ed7a712050e3a2a48f32bf1dad7cabee53e |
| echos-extension-boss-checkpoint-20261125 | docs/combat/production/20261125-extension/static-gallery-verification.json | identical | b58198dd2cc57b11b5bc830b378a42bbc63b3ba4 | b58198dd2cc57b11b5bc830b378a42bbc63b3ba4 |
| echos-extension-boss-checkpoint-20261125 | modes/echos-de-la-greve/boss-data.js | different | 910bd11560f5a3a30bdc631176a247c4fb41713b | 365d9cdb37b9ffd694de6fa12c2ab102488bd412 |
| echos-extension-boss-checkpoint-20261125 | modes/echos-de-la-greve/boss-guide.css | identical | dd1e8a96c7275c64a935d3ee318e0d858e205f5a | dd1e8a96c7275c64a935d3ee318e0d858e205f5a |
| echos-extension-boss-checkpoint-20261125 | modes/echos-de-la-greve/boss-guide.js | identical | ab0185eb7fb6ebf8b15b71b37cc6c9e54af3b029 | ab0185eb7fb6ebf8b15b71b37cc6c9e54af3b029 |
| echos-extension-boss-checkpoint-20261125 | modes/echos-de-la-greve/qa/boss-compendium.cjs | different | b7383f7e3fbafafce94bab74032d34ec7f9dfe22 | 1d1c891edf523ac5af1cd6af0b47bdf7bb5cb4ec |
| echos-extension-boss-checkpoint-20261125 | outils/generer_catalogue_boss.cjs | identical | 1d5307fae532a31d8d97ba646ac871da57ac1ec2 | 1d5307fae532a31d8d97ba646ac871da57ac1ec2 |
| echos-extension-boss-checkpoint-20261125 | outils/lib/boss-engine.cjs | different | f3b4ae01a7281db3b6ebbee96bdf9da5625b13ae | 8d0ec13e673499b11edbc94801916584a38f8396 |
| echos-extension-docs-checkpoint-20261125 | README.md | different | b181d606f98325d2088437fa8b864563f7bc7031 | 1ebf14d01870db11f0a16a45bbfe27f0086bef1e |
| echos-extension-docs-checkpoint-20261125 | docs/combat/BIBLE_COMBAT.md | different | 1932e6af7df12ed0ba79d75d4b7318196b839305 | 6e8178aa955d45381708881394abafece968656e |
| echos-extension-docs-checkpoint-20261125 | docs/combat/REGISTRE_PRODUCTION.md | different | acdb1e42e17d7f32a3f490135ce67abac7be0a44 | bbd639b00e265a32a7ae9bdd80a53b9a96441b40 |
| echos-extension-docs-checkpoint-20261125 | docs/combat/UNIVERS_DS.md | different | 7e592127470b1b9108e066125069a40a997ee8ec | f548806f03d4e19d335f6bedfd1d63bd872e2b2e |
| echos-extension-docs-checkpoint-20261125 | docs/combat/production/20261125-extension/reference-research.json | different | bad1d5db965358d0eb5c4ffd5c97b248680d47a6 | debb0810a10ce78444678a062f8bb1d669d86257 |
| echos-extension-dojo-checkpoint-20261125 | modes/echos-de-la-greve/app.js | different | 016694b440b89695428ef45d1f48f732f1b3eb3c | b9edf177233641ac1f1cca695d6b4871bb31a73f |
| echos-extension-dojo-checkpoint-20261125 | modes/echos-de-la-greve/index.html | different | 7bd6c0721dd6b0c3f692b5336bbf2ed3f789f243 | 9258924bb98256386e404437731c50db244f45a8 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/DOJO.md | identical | d140fa575747cb8de867615d26cb487474c43d61 | d140fa575747cb8de867615d26cb487474c43d61 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/firing-range-dc-left.webp | identical | dd3a25257e063c2443a5a7aa1b2f6f1a1b746215 | dd3a25257e063c2443a5a7aa1b2f6f1a1b746215 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/firing-range-dc-local-reduced-left.webp | identical | 4cea208cd48f5120314d6f8fe4b8d306f003218d | 4cea208cd48f5120314d6f8fe4b8d306f003218d |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/firing-range-dc-local-reduced-right.webp | identical | e75412a73f74475899bb339ec69b81d0360c730a | e75412a73f74475899bb339ec69b81d0360c730a |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/firing-range-dc-right.webp | identical | 3f341cc95c9fda05819f54901e8f56881ad91168 | 3f341cc95c9fda05819f54901e8f56881ad91168 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/firing-range-dc-training-normal-left.webp | identical | fc907bce73fc64dff6b1a29b91156f4a4b8cd77f | fc907bce73fc64dff6b1a29b91156f4a4b8cd77f |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/firing-range-dc-training-normal-right.webp | identical | 5a93cc86ad8bf5cd72f740b60c2594410509727f | 5a93cc86ad8bf5cd72f740b60c2594410509727f |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/firing-range-dc-training-reduced-left.webp | identical | 5af1710e79bd3aafcb855b469774d2f9c9e7728a | 5af1710e79bd3aafcb855b469774d2f9c9e7728a |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/firing-range-dc-training-reduced-right.webp | identical | e46196970da0e82737ba1e80bf3ca9d9597a67f8 | e46196970da0e82737ba1e80bf3ca9d9597a67f8 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/night-viaduct-ds2-left.webp | identical | db667d4d86b7b35a433fb0d2a0f8b62ab0332732 | db667d4d86b7b35a433fb0d2a0f8b62ab0332732 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/night-viaduct-ds2-local-reduced-left.webp | identical | 27e14b4a97026344b9992f3c9655b948d4a2f9bb | 27e14b4a97026344b9992f3c9655b948d4a2f9bb |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/night-viaduct-ds2-local-reduced-right.webp | identical | 65f07e9a08d1f04fe5503439fae24ffc4eed0613 | 65f07e9a08d1f04fe5503439fae24ffc4eed0613 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/night-viaduct-ds2-right.webp | identical | 9c932f1daaa177b769e5ca6fce7c602bcb4953c6 | 9c932f1daaa177b769e5ca6fce7c602bcb4953c6 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/night-viaduct-ds2-training-normal-left.webp | identical | 878688d4ab69ed588a76d04a382f33a9221bf669 | 878688d4ab69ed588a76d04a382f33a9221bf669 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/night-viaduct-ds2-training-normal-right.webp | identical | ed963966ac9143727d0ada0e5af70c603407646a | ed963966ac9143727d0ada0e5af70c603407646a |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/night-viaduct-ds2-training-reduced-left.webp | identical | 8658c620b9414343b7997619790d9ee02231a4f1 | 8658c620b9414343b7997619790d9ee02231a4f1 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/night-viaduct-ds2-training-reduced-right.webp | identical | 1308a28e294b63524174dedce5c5bc1aa252d387 | 1308a28e294b63524174dedce5c5bc1aa252d387 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/red-ravine-ds2-left.webp | identical | 3e9a235ecb590b3594a5386fbf5c4e70de4b53ee | 3e9a235ecb590b3594a5386fbf5c4e70de4b53ee |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/red-ravine-ds2-local-reduced-left.webp | identical | 2e46dd26d7498398d5635ac51ff3192d594cfca9 | 2e46dd26d7498398d5635ac51ff3192d594cfca9 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/red-ravine-ds2-local-reduced-right.webp | identical | 4a0fc271e3403ad4fb70b2e71dfe51d4dea20712 | 4a0fc271e3403ad4fb70b2e71dfe51d4dea20712 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/red-ravine-ds2-right.webp | identical | dfd72e5865fc53de5428c8205c28bdc06ffbee9d | dfd72e5865fc53de5428c8205c28bdc06ffbee9d |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/red-ravine-ds2-training-normal-left.webp | identical | 0712b37ad8f425500f4e7c5c637e9ef70ae5916c | 0712b37ad8f425500f4e7c5c637e9ef70ae5916c |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/red-ravine-ds2-training-normal-right.webp | identical | fa899c461a13f0d8e30ba7e39af8929241084f34 | fa899c461a13f0d8e30ba7e39af8929241084f34 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/red-ravine-ds2-training-reduced-left.webp | identical | 0ef3298754ad91863c07bbf27da261bef8514668 | 0ef3298754ad91863c07bbf27da261bef8514668 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/red-ravine-ds2-training-reduced-right.webp | identical | a705d0c1e61018939417fd1a1f226b55715577a0 | a705d0c1e61018939417fd1a1f226b55715577a0 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/arena-renders/validation.json | identical | 1ee4054142ecd8c9289fde60847ae7c81ebe904d | 1ee4054142ecd8c9289fde60847ae7c81ebe904d |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/dojo-renders/guard-high.webp | identical | 6ab1358c62619a5c1e89f460cd46c36519fcb067 | 6ab1358c62619a5c1e89f460cd46c36519fcb067 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/dojo-renders/punish.webp | identical | 02199d2d8a197d8b6b546216fe520176d3903311 | 02199d2d8a197d8b6b546216fe520176d3903311 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/lessons-native-verification.json | identical | cd0a25eb5a93a5bd250a087567a00b674eb15c96 | cd0a25eb5a93a5bd250a087567a00b674eb15c96 |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/lessons-verification.json | identical | e25486a241cc073a3f3fb269ac452eb2e1eeeafb | e25486a241cc073a3f3fb269ac452eb2e1eeeafb |
| echos-extension-dojo-checkpoint-20261125 | docs/combat/production/20261125-extension/stage-source-measurements.json | identical | a6ebdaa294d6a082c3edee854b4acf9f721c7d09 | a6ebdaa294d6a082c3edee854b4acf9f721c7d09 |
| echos-extension-dojo-checkpoint-20261125 | modes/echos-de-la-greve/lessons.css | identical | cc629ac4fc81dd50ae0ab742a9e1e9eddddfddbc | cc629ac4fc81dd50ae0ab742a9e1e9eddddfddbc |
| echos-extension-dojo-checkpoint-20261125 | modes/echos-de-la-greve/lessons.js | different | 96d5b071278fa68d20137d9396b12a83c727c874 | 5a86c0ba8696ca08ca7eba85ac7939518c5935a6 |
| echos-extension-dojo-checkpoint-20261125 | modes/echos-de-la-greve/qa/lessons-canvas.cjs | different | 3c6717032dd427eea3f807d0bcd4e391ef1a5670 | b3bfafaca839acfbb770d924484e19c7ad0c8631 |
| echos-extension-dojo-checkpoint-20261125 | modes/echos-de-la-greve/qa/lessons.cjs | different | 359bf8f661d623c26ac5ab9af02d85dba217bf38 | 65d0a739e9dcd48598a5a5f85a377919b300533b |
