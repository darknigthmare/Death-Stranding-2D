# Atlas technique des salles du moteur

Extraction des deux signatures littérales de room dans JOUER.html. Les coordonnées sont celles du code, pas des coordonnées géographiques. Le champ biome est une étiquette moteur, pas nécessairement une région historique. Largeur déclarée, pas distance réelle. Aucun test de parcours.

| Groupe moteur | Nombre |
|---|---:|
| coast | 3 |
| ravine | 2 |
| interior | 2 |
| cave | 3 |
| bt | 2 |
| waterfall | 1 |
| industrial | 3 |
| camp | 1 |
| terminal | 1 |
| highland | 2 |
| forest | 5 |
| forestWorks | 2 |
| canopy | 5 |
| industry | 6 |
| valley | 1 |
| plains | 3 |
| observatory | 5 |
| horizon | 4 |
| city | 3 |
| ds2_magellan | 10 |
| ds2_mexico | 8 |
| ds2_australia | 11 |

| ID | Titre | X | Y | Groupe | Type explicite | Largeur |
|---|---|---:|---:|---|---|---:|
| arrival | Arrivée BRIDGES | 0 | 0 | coast | — | 2100 |
| ramp | Rampe littorale | 1 | 0 | coast | — | 2400 |
| ravine | Le ravin | 2 | 0 | ravine | — | 2300 |
| access | Accès de secours | 1 | 1 | interior | — | 1900 |
| upper | Grotte haute | 2 | 1 | cave | — | 2500 |
| lower | Grotte basse | 2 | 2 | cave | — | 2200 |
| gallery | Galerie de service | 3 | 2 | bt | — | 2700 |
| cascade | Sous la cascade | 4 | 2 | waterfall | — | 2000 |
| pump | Station de pompage | 4 | 1 | industrial | — | 2300 |
| maintenance | Quai de maintenance | 3 | 1 | industrial | — | 2300 |
| shelter | Abri du porteur | 3 | 0 | coast | — | 2200 |
| camp | Camp abandonné | 4 | 0 | camp | — | 2700 |
| viaduct | Pente du viaduc | 5 | 0 | ravine | — | 2500 |
| terminal | Terminal isolé | 6 | 0 | terminal | — | 2000 |
| road | Raccord routier | 5 | -1 | highland | — | 2300 |
| belvedere | Belvédère du retour | 4 | -1 | highland | — | 2100 |
| f_edge | La lisière suspendue | 14 | 0 | forest | — | 2200 |
| f_lodge | La maison des sylves | 15 | 0 | forest | — | 2200 |
| f_roots | Le chemin des racines | 16 | 0 | forest | — | 2400 |
| f_cut | La fracture du viaduc forestier | 17 | 0 | forest | — | 2400 |
| f_sawmill | La scierie sans voix | 18 | 0 | forestWorks | — | 2400 |
| f_marsh | La clairière des empreintes | 19 | 0 | forest | — | 2400 |
| f_relay | Le relais des voix présentes | 20 | 0 | forestWorks | — | 2200 |
| f_ascent | Le sentier des charpentiers | 15 | -1 | canopy | — | 2100 |
| f_walkway | Les passerelles de résine | 16 | -1 | canopy | — | 2300 |
| f_crown | Le cœur des grandes branches | 17 | -1 | canopy | — | 2400 |
| f_mast | Le pylône fendu | 18 | -1 | canopy | — | 2100 |
| f_watch | La vigie des frondaisons | 19 | -1 | canopy | — | 2200 |
| f_hollow | L’envers des racines | 16 | 1 | cave | — | 2200 |
| f_aqueduct | L’aqueduc noir | 17 | 1 | bt | — | 2400 |
| f_archive | Les archives souterraines | 18 | 1 | interior | — | 2200 |
| f_power | Le transformateur des profondeurs | 19 | 1 | industrial | — | 2200 |
| dc_factory_gate | Usine en ruine · Poste de sécurité | 30 | 2 | industry | interior | 2400 |
| dc_factory_floor | Usine en ruine · Chaîne principale | 31 | 2 | industry | interior | 3000 |
| dc_factory_vault | Usine en ruine · Archive scellée | 32 | 2 | industry | interior | 2300 |
| dc_track | Fragile Circuit · Ligne d’essai | 18 | 3 | valley | track | 5200 |
| v22_demens_gate | Relais pris par les Homo Demens | 40 | 4 | plains | camp | 2800 |
| v22_demens_core | Homo Demens · dépôt radio | 41 | 4 | plains | interior | 2600 |
| v22_catcher | La plage du troisième signal | 29 | -3 | observatory | bt | 3100 |
| v23_beach_clock | Grève des horloges arrêtées | 31 | -4 | observatory | beach | 2900 |
| v23_beach_trench | Grève des tranchées | 32 | -4 | observatory | beach | 3200 |
| v23_beach_storm | Grève de la tempête dorée | 33 | -4 | horizon | beach | 3100 |
| v23_crater_plains | Cratère des hautes plaines | 42 | 4 | plains | crater | 2500 |
| v23_crater_industry | Cratère de l’usine en ruine | 33 | 2 | industry | crater | 2500 |
| v24_aperture_vault | Annexe de recherche lambda | 35 | 2 | industry | collab | 3000 |
| v24_cyber_node | Nœud de données de la sous-station | 49 | 2 | city | collab | 2800 |
| v24_cyber_vault | Coffre de données Night City | 50 | 2 | city | collab | 3100 |
| d2_magellan_bridge | Passerelle du DHV Magellan | 0 | 0 | ds2_magellan | magellan | 3000 |
| d2_magellan_hangar | Hangar du Magellan | 1 | 0 | ds2_magellan | magellan | 3200 |
| d2_magellan_lab | Laboratoire du Magellan | 2 | 0 | ds2_magellan | interior | 2900 |
| d2_magellan_deck | Pont extérieur du Magellan | 3 | 0 | ds2_magellan | magellan | 3200 |
| d2_magellan_private | Chambre privée · DHV Magellan | 4 | 0 | ds2_magellan | private | 2600 |
| d2_magellan_corpus | Corpus DRAWBRIDGE | 2 | 1 | ds2_magellan | interior | 2800 |
| d2_vr_neil | VR · les tranchées de Neil | 3 | 1 | ds2_magellan | vr | 3200 |
| d2_strange_realm | Trapped in a Strange Realm | 4 | 1 | ds2_magellan | strange | 3000 |
| d2_mx_beachhead | Tête de pont mexicaine | 0 | 0 | ds2_mexico | mexico | 3100 |
| d2_mx_canyon | Canyon des cicatrices | 1 | 0 | ds2_mexico | mexico | 3400 |
| d2_mx_shelter | Refuge de la frontière | 2 | 0 | ds2_mexico | mexico | 2800 |
| d2_mx_mine | Mine abandonnée du Mexique | 3 | 0 | ds2_mexico | mine | 3200 |
| d2_mx_monorail | Station du monorail | 4 | 0 | ds2_mexico | rail | 3300 |
| d2_mx_fireline | Ligne de feu | 5 | 0 | ds2_mexico | fire | 3400 |
| d2_mx_animal | Enclos de sauvetage | 2 | 1 | ds2_mexico | animal | 2700 |
| d2_mx_relay | Relais mexicain reconnecté | 6 | 0 | ds2_mexico | mexico | 2900 |
| d2_au_entry | Porte de l’outback | 0 | 0 | ds2_australia | australia | 3100 |
| d2_au_outback | Outback des antennes | 1 | 0 | ds2_australia | australia | 3500 |
| d2_au_sandstorm | Couloir de tempête de sable | 2 | 0 | ds2_australia | sandstorm | 3400 |
| d2_au_quake | Faille sismique | 3 | 0 | ds2_australia | quake | 3500 |
| d2_au_forest | Forêt en combustion | 4 | 0 | ds2_australia | fire | 3400 |
| d2_au_terminal | Terminal australien | 5 | 0 | ds2_australia | australia | 3000 |
| d2_au_mech | Champ des Ghost Mechs | 6 | 0 | ds2_australia | mech | 3600 |
| d2_au_higgs | Arène du réseau rouge | 7 | 0 | ds2_australia | higgs | 3600 |
| d2_au_coffin | Canal du Coffin Board | 8 | 0 | ds2_australia | coffin | 3400 |
| d2_au_wilder | To the Wilder | 9 | 0 | ds2_australia | wilder | 3600 |
| v25_suite_hub | Suite de continuité · Horizon | 18 | -1 | horizon | private | 3000 |
| v25_memory_gallery | Galerie des souvenirs reliés | 19 | -1 | horizon | memory | 3400 |
| v25_memory_beach | Grève des liens conservés | 20 | -1 | horizon | beach | 3600 |
| v25_bestiary_reserve | Réserve d’écologie des Échoués | 15 | -2 | observatory | bestiary | 3600 |
| v25_bestiary_depths | Profondeurs de la réserve chirale | 16 | -2 | observatory | bestiary | 3600 |
| v25_aperture_trials | Annexe Aperture · essais de portails | 36 | 2 | industry | collab | 3600 |
| v25_cyber_gig | Gig nocturne · réseau de Night City | 51 | 2 | city | collab | 3700 |
| v25_magellan_suite | Suite d’équipage du Magellan | 5 | 0 | ds2_magellan | private | 3300 |
| v25_magellan_ecology | Laboratoire écologique du Magellan | 6 | 0 | ds2_magellan | bestiary | 3500 |
| v25_wilder_night | To the Wilder · expédition nocturne | 10 | 2 | ds2_australia | wilder | 4000 |

Les groupes et coordonnées ne suffisent pas à établir une équivalence avec les 160 secteurs historiques. Les salles supplémentaires et les variantes doivent rester distinctes.
