# Audit statique du moteur de campagne embarqué

Source JOUER.html de main. Extraction lexicale des appels room avec deux chaînes littérales et des affectations C.* = function. Peut inclure du code historique, des redéfinitions ou des branches non exécutées. Aucun test runtime.

## Salles déclarées

| ID | Titre |
|---|---|
| arrival | Arrivée BRIDGES |
| ramp | Rampe littorale |
| ravine | Le ravin |
| access | Accès de secours |
| upper | Grotte haute |
| lower | Grotte basse |
| gallery | Galerie de service |
| cascade | Sous la cascade |
| pump | Station de pompage |
| maintenance | Quai de maintenance |
| shelter | Abri du porteur |
| camp | Camp abandonné |
| viaduct | Pente du viaduc |
| terminal | Terminal isolé |
| road | Raccord routier |
| belvedere | Belvédère du retour |
| f_edge | La lisière suspendue |
| f_lodge | La maison des sylves |
| f_roots | Le chemin des racines |
| f_cut | La fracture du viaduc forestier |
| f_sawmill | La scierie sans voix |
| f_marsh | La clairière des empreintes |
| f_relay | Le relais des voix présentes |
| f_ascent | Le sentier des charpentiers |
| f_walkway | Les passerelles de résine |
| f_crown | Le cœur des grandes branches |
| f_mast | Le pylône fendu |
| f_watch | La vigie des frondaisons |
| f_hollow | L’envers des racines |
| f_aqueduct | L’aqueduc noir |
| f_archive | Les archives souterraines |
| f_power | Le transformateur des profondeurs |
| p_entry | La route des ballots |
| p_farm | La ferme des derniers porteurs |
| p_fields | Les champs sous surveillance |
| p_gate | La barrière du corridor |
| p_west | Le poste de tri occupé |
| p_yard | La cour du fret confisqué |
| p_east | Les sillons du retour |
| p_relay | Le relais des porteurs libres |
| p_ridge | Le sentier des guetteurs |
| p_watch | Le belvédère des antennes |
| p_silo | Les silos sans récolte |
| p_roof | Les toits du poste de tri |
| p_drain | Le fossé couvert |
| p_culvert | Le collecteur des silos |
| p_vault | La réserve sous le camp |
| p_machine | La salle des treuils |
| i_entry | Les voies ferrées mortes |
| i_hub | L’Atelier froid |
| i_yard | La cour des transformateurs |
| i_bridge | La travée ferroviaire rompue |
| i_sort | La grande halle de tri |
| i_depot | Le dépôt sous pression |
| i_dock | Le quai des colis sans réponse |
| i_relay | Le phare logistique |
| i_stair | Les coursives de la halle |
| i_roof | Les verrières et la réserve |
| i_crane | La galerie du pont roulant |
| i_control | La cabine au-dessus du tri |
| i_drain | La conduite sous l’atelier |
| i_cable | Le chemin des câbles |
| i_power | La sous-station des deux circuits |
| i_vault | La réserve à livrer |
| m_entry | Le dernier rail sous la neige |
| m_base | Le refuge du premier col |
| m_ascent | La pente des cairns |
| m_gate | La galerie obstruée |
| m_shelter | Le refuge des traversées |
| m_cross | La traversée des vents |
| m_station | La cabane des lignes de vie |
| m_relay | Le relais au-dessus des nuages |
| m_scree | Les lacets sous le givre |
| m_ridge | La crête du premier anémomètre |
| m_pass | Le col des passerelles |
| m_lookout | La vigie des changements |
| m_drain | La conduite sous le manteau blanc |
| m_gallery | Le treuil de déneigement |
| m_power | Le palier sous le refuge |
| m_vault | La réserve où quelqu’un attend |
| u_entry | Les avenues interrompues |
| u_square | La clinique de la place basse |
| u_parking | Le parking des détours |
| u_atrium | Tour A · le hall habité |
| u_tram | Les quais du tramway |
| u_market | Le marché des fenêtres allumées |
| u_yard | La cour des anciennes ambulances |
| u_relay | Le central au bord du cratère |
| u_stair | L’escalier de secours extérieur |
| u_residences | Tour A · les logements du niveau 1 |
| u_reserves | Tour A · les réserves du niveau 2 |
| u_roofs | Le jardin des toitures |
| u_pump | Le poste d’assèchement |
| u_substation | La sous-station de la tour |
| u_metro | Le quai sous la place |
| u_store | La réserve médicale du métro |
| l_entry | La route des eaux immobiles |
| l_harbor | La capitainerie des absents |
| l_west | L’appontement de la rive ouest |
| l_wreck | Le pont du cargo immobilisé |
| l_breakwater | Le quai des chaînes tendues |
| l_island | L’îlot des lampes basses |
| l_cove | La berge des remontées noires |
| l_relay | Le phare des arrivées comptées |
| l_mast | Le mât de lecture des eaux |
| l_deck | La passerelle du cargo |
| l_crane | Les haubans du quai central |
| l_signal | Le sémaphore de l’îlot |
| l_pump | Les conduites de la capitainerie |
| l_engine | Le treuil sous les quais |
| l_hold | La cale des numéros effacés |
| l_vault | La chambre étanche des registres |
| dc_factory_gate | Usine en ruine · Poste de sécurité |
| dc_factory_floor | Usine en ruine · Chaîne principale |
| dc_factory_vault | Usine en ruine · Archive scellée |
| dc_track | Fragile Circuit · Ligne d’essai |
| v22_demens_gate | Relais pris par les Homo Demens |
| v22_demens_core | Homo Demens · dépôt radio |
| v22_catcher | La plage du troisième signal |
| v23_beach_clock | Grève des horloges arrêtées |
| v23_beach_trench | Grève des tranchées |
| v23_beach_storm | Grève de la tempête dorée |
| v23_crater_plains | Cratère des hautes plaines |
| v23_crater_industry | Cratère de l’usine en ruine |
| v24_aperture_vault | Annexe de recherche lambda |
| v24_cyber_node | Nœud de données de la sous-station |
| v24_cyber_vault | Coffre de données Night City |
| d2_magellan_bridge | Passerelle du DHV Magellan |
| d2_magellan_hangar | Hangar du Magellan |
| d2_magellan_lab | Laboratoire du Magellan |
| d2_magellan_deck | Pont extérieur du Magellan |
| d2_magellan_private | Chambre privée · DHV Magellan |
| d2_magellan_corpus | Corpus DRAWBRIDGE |
| d2_vr_neil | VR · les tranchées de Neil |
| d2_strange_realm | Trapped in a Strange Realm |
| d2_mx_beachhead | Tête de pont mexicaine |
| d2_mx_canyon | Canyon des cicatrices |
| d2_mx_shelter | Refuge de la frontière |
| d2_mx_mine | Mine abandonnée du Mexique |
| d2_mx_monorail | Station du monorail |
| d2_mx_fireline | Ligne de feu |
| d2_mx_animal | Enclos de sauvetage |
| d2_mx_relay | Relais mexicain reconnecté |
| d2_au_entry | Porte de l’outback |
| d2_au_outback | Outback des antennes |
| d2_au_sandstorm | Couloir de tempête de sable |
| d2_au_quake | Faille sismique |
| d2_au_forest | Forêt en combustion |
| d2_au_terminal | Terminal australien |
| d2_au_mech | Champ des Ghost Mechs |
| d2_au_higgs | Arène du réseau rouge |
| d2_au_coffin | Canal du Coffin Board |
| d2_au_wilder | To the Wilder |
| v25_suite_hub | Suite de continuité · Horizon |
| v25_memory_gallery | Galerie des souvenirs reliés |
| v25_memory_beach | Grève des liens conservés |
| v25_bestiary_reserve | Réserve d’écologie des Échoués |
| v25_bestiary_depths | Profondeurs de la réserve chirale |
| v25_aperture_trials | Annexe Aperture · essais de portails |
| v25_cyber_gig | Gig nocturne · réseau de Night City |
| v25_magellan_suite | Suite d’équipage du Magellan |
| v25_magellan_ecology | Laboratoire écologique du Magellan |
| v25_wilder_night | To the Wilder · expédition nocturne |

## Rapprochement atlas historique

| Secteur | Titre | ID moteur | État |
|---|---|---|---|
| R01-S01 | Arrivée BRIDGES | arrival | Nom concordant |
| R01-S02 | Rampe littorale | ramp | Nom concordant |
| R01-S03 | Le ravin | ravine | Nom concordant |
| R01-S04 | Accès de secours | access | Nom concordant |
| R01-S05 | Grotte haute | upper | Nom concordant |
| R01-S06 | Grotte basse | lower | Nom concordant |
| R01-S07 | Galerie de service | gallery | Nom concordant |
| R01-S08 | Sous la cascade | cascade | Nom concordant |
| R01-S09 | Station de pompage | pump | Nom concordant |
| R01-S10 | Quai de maintenance | maintenance | Nom concordant |
| R01-S11 | Abri du porteur | shelter | Nom concordant |
| R01-S12 | Camp abandonné | camp | Nom concordant |
| R01-S13 | Pente du viaduc | viaduct | Nom concordant |
| R01-S14 | Terminal isolé | terminal | Nom concordant |
| R01-S15 | Raccord routier | road | Nom concordant |
| R01-S16 | Belvédère du retour | belvedere | Nom concordant |
| R02-S01 | Digue amont | — | Non rapproché par titre exact |
| R02-S02 | Terrasse du limnimètre | — | Non rapproché par titre exact |
| R02-S03 | Gué de gravier | — | Non rapproché par titre exact |
| R02-S04 | Sous les passerelles | — | Non rapproché par titre exact |
| R02-S05 | Ferme du confluent | — | Non rapproché par titre exact |
| R02-S06 | Chenal de dérivation | — | Non rapproché par titre exact |
| R02-S07 | Galerie de drainage | — | Non rapproché par titre exact |
| R02-S08 | Maison des pompes | — | Non rapproché par titre exact |
| R02-S09 | La rive emportée | — | Non rapproché par titre exact |
| R02-S10 | Refuge des crues | — | Non rapproché par titre exact |
| R02-S11 | Pont des trois piles | — | Non rapproché par titre exact |
| R02-S12 | Jardin des terrasses | — | Non rapproché par titre exact |
| R02-S13 | Ancienne écluse | — | Non rapproché par titre exact |
| R02-S14 | Col du verger | — | Non rapproché par titre exact |
| R02-S15 | Piste des silos | — | Non rapproché par titre exact |
| R02-S16 | Belvédère des eaux | — | Non rapproché par titre exact |
| R03-S01 | Orée des pluies | — | Non rapproché par titre exact |
| R03-S02 | Racines fendues | — | Non rapproché par titre exact |
| R03-S03 | Ravin des troncs | — | Non rapproché par titre exact |
| R03-S04 | Poste sylvicole | — | Non rapproché par titre exact |
| R03-S05 | Sentier des empreintes | — | Non rapproché par titre exact |
| R03-S06 | Souche creuse | — | Non rapproché par titre exact |
| R03-S07 | Couloir des fougères | — | Non rapproché par titre exact |
| R03-S08 | Plateforme scientifique | — | Non rapproché par titre exact |
| R03-S09 | Ligne de canopée | — | Non rapproché par titre exact |
| R03-S10 | Serre envahie | — | Non rapproché par titre exact |
| R03-S11 | Ruisseau de résine | — | Non rapproché par titre exact |
| R03-S12 | Laboratoire bas | — | Non rapproché par titre exact |
| R03-S13 | Tunnel racinaire | — | Non rapproché par titre exact |
| R03-S14 | Tour des observations | — | Non rapproché par titre exact |
| R03-S15 | Lisière industrielle | — | Non rapproché par titre exact |
| R03-S16 | Passerelle du retour | — | Non rapproché par titre exact |
| R04-S01 | Crête des capteurs | — | Non rapproché par titre exact |
| R04-S02 | Route des moissonneuses | — | Non rapproché par titre exact |
| R04-S03 | Fossé d’irrigation | — | Non rapproché par titre exact |
| R04-S04 | Silo occidental | — | Non rapproché par titre exact |
| R04-S05 | Hangar des porteurs | — | Non rapproché par titre exact |
| R04-S06 | Prairie haute | — | Non rapproché par titre exact |
| R04-S07 | Cercle des antennes | — | Non rapproché par titre exact |
| R04-S08 | Dépôt confisqué | — | Non rapproché par titre exact |
| R04-S09 | Citerne suspendue | — | Non rapproché par titre exact |
| R04-S10 | Atelier sous le silo | — | Non rapproché par titre exact |
| R04-S11 | Piste de poursuite | — | Non rapproché par titre exact |
| R04-S12 | Relais agricole | — | Non rapproché par titre exact |
| R04-S13 | Tunnel de stockage | — | Non rapproché par titre exact |
| R04-S14 | Convoi arrêté | — | Non rapproché par titre exact |
| R04-S15 | Entrée du bassin | — | Non rapproché par titre exact |
| R04-S16 | Coulée des céréales | — | Non rapproché par titre exact |
| R05-S01 | Triage extérieur | — | Non rapproché par titre exact |
| R05-S02 | Galerie de contrôle | — | Non rapproché par titre exact |
| R05-S03 | Hall des balances | — | Non rapproché par titre exact |
| R05-S04 | Montée technique | — | Non rapproché par titre exact |
| R05-S05 | Salle des disjoncteurs | — | Non rapproché par titre exact |
| R05-S06 | Puits du monte-charge | — | Non rapproché par titre exact |
| R05-S07 | Passerelle des convoyeurs | — | Non rapproché par titre exact |
| R05-S08 | Atelier froid | — | Non rapproché par titre exact |
| R05-S09 | Quai englouti | — | Non rapproché par titre exact |
| R05-S10 | Grue portique | — | Non rapproché par titre exact |
| R05-S11 | Réserve de matériaux | — | Non rapproché par titre exact |
| R05-S12 | Poste d’expédition | — | Non rapproché par titre exact |
| R05-S13 | Galerie de vapeur | — | Non rapproché par titre exact |
| R05-S14 | Sortie des crêtes | — | Non rapproché par titre exact |
| R05-S15 | Bretelle urbaine | — | Non rapproché par titre exact |
| R05-S16 | Anneau logistique | — | Non rapproché par titre exact |
| R06-S01 | Pied du col | — | Non rapproché par titre exact |
| R06-S02 | Ligne pare-avalanche | — | Non rapproché par titre exact |
| R06-S03 | Corniche du vent | — | Non rapproché par titre exact |
| R06-S04 | Refuge inférieur | — | Non rapproché par titre exact |
| R06-S05 | Traversée du névé | — | Non rapproché par titre exact |
| R06-S06 | Passage des câbles | — | Non rapproché par titre exact |
| R06-S07 | Abri des instruments | — | Non rapproché par titre exact |
| R06-S08 | Faille bleue | — | Non rapproché par titre exact |
| R06-S09 | Plateau des antennes | — | Non rapproché par titre exact |
| R06-S10 | Refuge supérieur | — | Non rapproché par titre exact |
| R06-S11 | Couloir de fonte | — | Non rapproché par titre exact |
| R06-S12 | Tour des vents | — | Non rapproché par titre exact |
| R06-S13 | Ancienne galerie | — | Non rapproché par titre exact |
| R06-S14 | Crête des signaux | — | Non rapproché par titre exact |
| R06-S15 | Col oriental | — | Non rapproché par titre exact |
| R06-S16 | Descente restaurée | — | Non rapproché par titre exact |
| R07-S01 | Périphérique sectionné | — | Non rapproché par titre exact |
| R07-S02 | Parking en spirale | — | Non rapproché par titre exact |
| R07-S03 | Rue des messages | — | Non rapproché par titre exact |
| R07-S04 | Hall de la tour fendue | — | Non rapproché par titre exact |
| R07-S05 | Escalier de secours | — | Non rapproché par titre exact |
| R07-S06 | Étage des réserves | — | Non rapproché par titre exact |
| R07-S07 | Cage d’ascenseur | — | Non rapproché par titre exact |
| R07-S08 | Clinique basse | — | Non rapproché par titre exact |
| R07-S09 | Bouches de métro | — | Non rapproché par titre exact |
| R07-S10 | Quai des archives | — | Non rapproché par titre exact |
| R07-S11 | Tunnel de ventilation | — | Non rapproché par titre exact |
| R07-S12 | Station ensevelie | — | Non rapproché par titre exact |
| R07-S13 | Cour des toitures | — | Non rapproché par titre exact |
| R07-S14 | Rebord du cratère | — | Non rapproché par titre exact |
| R07-S15 | Sortie portuaire | — | Non rapproché par titre exact |
| R07-S16 | Métro rétabli | — | Non rapproché par titre exact |
| R08-S01 | Rive du goudron | — | Non rapproché par titre exact |
| R08-S02 | Pontons supérieurs | — | Non rapproché par titre exact |
| R08-S03 | Douanes désertes | — | Non rapproché par titre exact |
| R08-S04 | Flanc du cargo | — | Non rapproché par titre exact |
| R08-S05 | Entrepont sec | — | Non rapproché par titre exact |
| R08-S06 | Salle des pompes du navire | — | Non rapproché par titre exact |
| R08-S07 | Ponton arraché | — | Non rapproché par titre exact |
| R08-S08 | Tour du phare | — | Non rapproché par titre exact |
| R08-S09 | Bassin sans rive | — | Non rapproché par titre exact |
| R08-S10 | Épave centrale | — | Non rapproché par titre exact |
| R08-S11 | Grue du large | — | Non rapproché par titre exact |
| R08-S12 | Quai oriental | — | Non rapproché par titre exact |
| R08-S13 | Galerie portuaire | — | Non rapproché par titre exact |
| R08-S14 | Station des sondes | — | Non rapproché par titre exact |
| R08-S15 | Route du relais | — | Non rapproché par titre exact |
| R08-S16 | Promontoire du retour | — | Non rapproché par titre exact |
| R09-S01 | Arrivée des balises | — | Non rapproché par titre exact |
| R09-S02 | Abri des transmissions | — | Non rapproché par titre exact |
| R09-S03 | Piste des techniciens | — | Non rapproché par titre exact |
| R09-S04 | Observatoire A | — | Non rapproché par titre exact |
| R09-S05 | Tranchée des câbles | — | Non rapproché par titre exact |
| R09-S06 | Cage d’entretien | — | Non rapproché par titre exact |
| R09-S07 | Observatoire B | — | Non rapproché par titre exact |
| R09-S08 | Plateforme de calibration | — | Non rapproché par titre exact |
| R09-S09 | Relais de secours | — | Non rapproché par titre exact |
| R09-S10 | Couloir des vents froids | — | Non rapproché par titre exact |
| R09-S11 | Observatoire C | — | Non rapproché par titre exact |
| R09-S12 | Chambre des archives | — | Non rapproché par titre exact |
| R09-S13 | Plateforme de fret | — | Non rapproché par titre exact |
| R09-S14 | Liaison de l’horizon | — | Non rapproché par titre exact |
| R09-S15 | Route des équipes | — | Non rapproché par titre exact |
| R09-S16 | Belvédère des antennes | — | Non rapproché par titre exact |
| R10-S01 | Approche de l’horizon | — | Non rapproché par titre exact |
| R10-S02 | Porte de maintenance | — | Non rapproché par titre exact |
| R10-S03 | Hall de fret silencieux | — | Non rapproché par titre exact |
| R10-S04 | Logements du relais | — | Non rapproché par titre exact |
| R10-S05 | Dispensaire d’urgence | — | Non rapproché par titre exact |
| R10-S06 | Galerie des conduites | — | Non rapproché par titre exact |
| R10-S07 | Chambre d’alimentation | — | Non rapproché par titre exact |
| R10-S08 | Ascenseur principal | — | Non rapproché par titre exact |
| R10-S09 | Plateforme extérieure | — | Non rapproché par titre exact |
| R10-S10 | Refuge intermédiaire | — | Non rapproché par titre exact |
| R10-S11 | Salle du réseau | — | Non rapproché par titre exact |
| R10-S12 | Ligne sous pression | — | Non rapproché par titre exact |
| R10-S13 | Terrasse de l’antenne | — | Non rapproché par titre exact |
| R10-S14 | Dernier raccord | — | Non rapproché par titre exact |
| R10-S15 | Salle des réponses | — | Non rapproché par titre exact |
| R10-S16 | Chemin de l’épilogue | — | Non rapproché par titre exact |

## Fonctions déclarées

- `fresh`
- `metrics`
- `place`
- `floorAt`
- `transact`
- `pickup`
- `store`
- `retrieve`
- `contract`
- `weather`
- `water`
- `portalAllowed`
- `route`
- `validate`
- `carrierMetrics`
- `carrierNear`
- `safePosition`
- `acquireCarrier`
- `carrierTransfer`
- `toggleCarrier`
- `carrierPath`
- `tickCarrier`
- `carrierService`
- `localService`
- `repairContainer`
- `restockSprays`
- `workshop`
- `track`
- `cargoPosition`
- `freight`
- `drop`
- `stealCargo`
- `forestScan`
- `forestContract`
- `cutCord`
- `plainsScan`
- `sensorPhase`
- `jamSensor`
- `plainsContract`
- `restockBolas`
- `guardCanSee`
- `neutralizeGuard`
- `tickPlains`
- `plainsEnemies`
- `industryCircuit`
- `industryContract`
- `pressurePhase`
- `industryPurge`
- `industryHazard`
- `mountainWeather`
- `mountainEnvironment`
- `mountainToggleHeater`
- `mountainTick`
- `mountainSpeed`
- `rest`
- `mountainInstall`
- `mountainContract`
- `cityLiftCheck`
- `cityDeliver`
- `cityContract`
- `lakePhase`
- `lakeFerryCheck`
- `lakeRecall`
- `tickLake`
- `lakeInstall`
- `lakeDeliver`
- `lakeContract`
- `equipSkeleton`
- `drink`
- `resupplyPorter`
- `useBlood`
- `placeSign`
- `removeSign`
- `finaleInstall`
- `finaleContact`
- `finaleDecision`
- `finaleSummary`
- `finaleContract`
- `portableNear`
- `portableBandwidth`
- `portableCheck`
- `buildPortable`
- `fabricatePCC`
- `removePortable`
- `portableTransfer`
- `portableTick`
- `vehicleSurface`
- `vehicleRoad`
- `claimVehicle`
- `mountVehicle`
- `dismountVehicle`
- `vehicleTransfer`
- `garageOperation`
- `vehicleEmergency`
- `driveVehicle`
- `vehicleTick`
- `vehicleEMP`
- `motorOrder`
- `privateService`
- `encounterOperation`
- `encounterStart`
- `encounterEscape`
- `encounterLeave`
- `encounterScan`
- `encounterThrow`
- `encounterDefeat`
- `beginSeam`
- `seamTick`
- `returnFromSeam`
- `encounterTick`
- `useEX0`
- `deliveryVehicles`
- `withDeliveryVehicles`
- `noteRefuge`
- `fragilePreview`
- `beginFragileJump`
- `fragileTick`
- `refugeClaim`
- `swapBoots`
- `refugeSupplies`
- `eatCryptobiote`
- `sootheBB`
- `refugeTick`
- `throwEX`
- `exInfluence`
- `supportAt`
- `rememberSupport`
- `returnSupport`
- `dropForRescue`
- `beginWorldReturn`
- `worldSeamTick`
- `finishWorldReturn`
- `mortuaryNear`
- `mortuaryOperation`
- `mortalityTick`
- `cargoLabel`
- `portableRename`
- `portableMaintain`
- `zipCableCheck`
- `zipLink`
- `zipUnlink`
- `zipCheck`
- `zipStart`
- `zipPose`
- `zipTick`
- `roadPortersIn`
- `roadPorterGreet`
- `roadPorterAidCheck`
- `roadPorterAid`
- `roadPorterGiftCheck`
- `roadPorterGift`
- `roadPorterTalk`
- `roadPorterTick`
- `trailSupport`
- `walkingGrade`
- `trailProfile`
- `solveTrailKnee`
- `trailFeet`
- `tripPoints`
- `tripAdd`
- `tripRemove`
- `tripMove`
- `tripEnable`
- `tripCheck`
- `tripMark`
- `tripClear`
- `tripLegs`
- `gate`
- `lowClearanceApplies`
- `chooseClimb`
- `levelAccess`
- `levelReleaseCheck`
- `levelRelease`
- `levelDiscover`
- `levelPlan`
- `cablePlatforms`
- `memoryDiscover`
- `memoryPickCheck`
- `memoryPick`
- `memoryTerminal`
- `memoryUpload`
- `memoryView`
- `localGuideSet`
- `localGuideClear`
- `localRoute`
- `dcAcceptFactory`
- `dcFactoryTick`
- `dcHackSensor`
- `dcCompleteFactory`
- `dcMaser`
- `dcMaserRestock`
- `buddyActivate`
- `buddyToggle`
- `buddyTransfer`
- `buddyTick`
- `buddyTraverse`
- `dcStructureCheck`
- `dcBuildStructure`
- `dcBridgePlatforms`
- `dcCatapultLaunch`
- `dcStructureTick`
- `dcRampStart`
- `dcPremium`
- `dcBuildTrack`
- `dcRaceStart`
- `dcRaceTick`
- `dcRangeResult`
- `v22FabricateGear`
- `v22ToggleGear`
- `v22RefillGear`
- `v22Recycle`
- `v22ConvertLegacyMetal`
- `v22IssueRoadBundle`
- `v22ContributeRoad`
- `v22RoadAt`
- `v22StructureCheck`
- `v22BuildStructure`
- `v22StructureNear`
- `v22TowerScan`
- `v22SafehouseRest`
- `v22RemoveStructure`
- `v22HotSpringUse`
- `v22ColonyCollect`
- `v22Contamination`
- `v22UnlockArsenal`
- `v22RestockWeapon`
- `v22DemensTick`
- `v22StunDemens`
- `v22DisableDemensAntenna`
- `v22CatcherFlee`
- `v22CollectCatcherCrystals`
- `v22DemensMission`
- `v22CatcherMission`
- `v22CatcherStart`
- `v22CatcherTick`
- `v22Fire`
- `v22PhotoSet`
- `v23LethalTarget`
- `v23FabricateLethal`
- `v23RestockLethal`
- `v23FireLethal`
- `v23Dead`
- `v23DemensEnemies`
- `v23FactoryEnemies`
- `v23KeepDeadGuards`
- `v23Incinerate`
- `v23BranchCargoEvacuate`
- `v23Voidout`
- `v23LethalTick`
- `v23EchoInteract`
- `v23DoomsRead`
- `v23BeachTick`
- `v23ReadContact`
- `v23MusicMood`
- `v23MusicSet`
- `v23SetProfile`
- `v23PrepareDonation`
- `v23BuildStrandBundle`
- `v23ValidateBundle`
- `v23ImportStrand`
- `v23ReceiveParcel`
- `v23SharedService`
- `v23ChallengeStart`
- `v23ChallengeTick`
- `v23ChallengeFinish`
- `v23ChallengeCancel`
- `v23Tick`
- `v24CollabAccept`
- `v24CollabDeliver`
- `v24GravityPull`
- `v24Hack`
- `v24HeadcrabRestore`
- `v24DS2Start`
- `v24DS2Complete`
- `v24DS2Terminal`
- `v24DS2Objective`
- `v24RepairMonorail`
- `v24FireAction`
- `v24SandRelay`
- `v24QuakeAnchor`
- `v24DeliverForestAnimal`
- `v24VRAction`
- `v24RealmAction`
- `v24APASUnlock`
- `v24APASToggle`
- `v24APASRespec`
- `v24D2VehicleBoard`
- `v24D2VehicleLeave`
- `v24D2VehicleLoad`
- `v24D2VehicleUnload`
- `v24D2VehicleStore`
- `v24D2VehicleTakeOut`
- `v24CoffinToggle`
- `v24DeployDecoy`
- `v24D2Attack`
- `v24Tick`
- `v24ReadCrew`
- `v24ReadCorpus`
- `v24PetFeline`
- `v24WilderStart`
- `v24WilderFinish`
- `v24SetSSSProfile`
- `v24BuildSSS`
- `v24ImportSSS`
- `v25EpisodeStart`
- `v25MemoryAnchor`
- `v25EpisodeDeliver`
- `v25BestiaryAction`
- `v25CollabIIStart`
- `v25CollabIIStep`
- `v25CollabIIDeliver`
- `v25PortalTransfer`
- `v25CyberOverclock`
- `v25CrewStart`
- `v25CrewDeliver`
- `v25RefineCrystals`
- `v25RelayCalibrate`
- `v25RelayRide`
- `v25SuiteService`
- `v25BootFabricate`
- `v25BootEquip`
- `v25ToggleModule`
- `v25VehicleVariant`
- `v25DispatchStart`
- `v25DispatchCollect`
- `v25Tick`
- `v25RepairRoom`
- `v25WilderNightStart`
- `v25WilderNightFinish`
- `vehicleMetrics`
- `v25BootScale`
- `v26ResidentPosition`
- `v26ResidentTalk`
- `v26FavorAccept`
- `v26FavorDeliver`
- `v26ResidentService`
- `v26Viewpoint`
- `v26MotionState`
- `v26Tick`
- `v27CanSwitch`
- `v27EnemyCanSee`
- `v27SetLane`
- `v27NormalizeCargo`
- `v27Tick`
- `v27EnemyLane`
- `v27SetEnemyLane`
- `dcFactoryEnemies`
- `v29SupportAt`
- `v29CanSwitch`
- `v29MovementBlock`
- `v29CoverAt`
- `inCover`
- `v29Hazards`
- `v29Tick`
- `v29GateNear`
- `v29OpenGate`
- `v30LaneSupported`
- `v30Advice`
- `v30SetProfile`
- `v30Tick`
- `v30NormalizeEntrance`
- `v30CarryPursuit`
- `v31InteractionLane`
- `v31NormalizeSpatial`
- `v32PlanIdentity`
- `v32Visit`
- `v32Review`
- `v32Tick`
- `v32LaneSupportsX`
- `v33ReadScope`
- `v33HazardPhase`
- `v33HazardsAt`
- `v33Targets`
- `v33SetMarker`
- `v33ClearMarker`
- `v33Tick`
