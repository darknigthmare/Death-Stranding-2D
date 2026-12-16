# Audit de connectivité statique de la campagne

Graphe consolidé : 211 salles, 465 occurrences. Les verrous sont ignorés et les mutations runtime absentes : aucune conclusion de jouabilité.

- Atteignables depuis arrival : 16
- Retour possible vers arrival : 211
- Occurrences sans arc inverse direct : 35
- Salles isolées : 0

## Salles hors parcours statique depuis arrival

- v_threshold
- v_hub
- v_ford
- v_bank
- v_greenhouse
- v_mill
- v_weather
- v_cliffs
- v_observatory
- v_ridge
- v_drain
- v_sluice
- v_cistern
- v_archive
- v_lock
- v_relay
- f_edge
- f_lodge
- f_roots
- f_cut
- f_sawmill
- f_marsh
- f_relay
- f_ascent
- f_walkway
- f_crown
- f_mast
- f_watch
- f_hollow
- f_aqueduct
- f_archive
- f_power
- p_entry
- p_farm
- p_fields
- p_gate
- p_west
- p_yard
- p_east
- p_relay
- p_ridge
- p_watch
- p_silo
- p_roof
- p_drain
- p_culvert
- p_vault
- p_machine
- i_entry
- i_hub
- i_yard
- i_bridge
- i_sort
- i_depot
- i_dock
- i_relay
- i_stair
- i_roof
- i_crane
- i_control
- i_drain
- i_cable
- i_power
- i_vault
- m_entry
- m_base
- m_ascent
- m_gate
- m_shelter
- m_cross
- m_station
- m_relay
- m_scree
- m_ridge
- m_pass
- m_lookout
- m_drain
- m_gallery
- m_power
- m_vault
- u_entry
- u_square
- u_parking
- u_atrium
- u_tram
- u_market
- u_yard
- u_relay
- u_stair
- u_residences
- u_reserves
- u_roofs
- u_pump
- u_substation
- u_metro
- u_store
- l_entry
- l_harbor
- l_west
- l_wreck
- l_breakwater
- l_island
- l_cove
- l_relay
- l_mast
- l_deck
- l_crane
- l_signal
- l_pump
- l_engine
- l_hold
- l_vault
- dc_factory_gate
- dc_factory_floor
- dc_factory_vault
- dc_track
- v22_demens_gate
- v22_demens_core
- v22_catcher
- v23_beach_clock
- v23_beach_trench
- v23_beach_storm
- v23_crater_plains
- v23_crater_industry
- v24_aperture_vault
- v24_cyber_node
- v24_cyber_vault
- d2_magellan_bridge
- d2_magellan_hangar
- d2_magellan_lab
- d2_magellan_deck
- d2_magellan_private
- d2_magellan_corpus
- d2_vr_neil
- d2_strange_realm
- d2_mx_beachhead
- d2_mx_canyon
- d2_mx_shelter
- d2_mx_mine
- d2_mx_monorail
- d2_mx_fireline
- d2_mx_animal
- d2_mx_relay
- d2_au_entry
- d2_au_outback
- d2_au_sandstorm
- d2_au_quake
- d2_au_forest
- d2_au_terminal
- d2_au_mech
- d2_au_higgs
- d2_au_coffin
- d2_au_wilder
- v25_suite_hub
- v25_memory_gallery
- v25_memory_beach
- v25_bestiary_reserve
- v25_bestiary_depths
- v25_aperture_trials
- v25_cyber_gig
- v25_magellan_suite
- v25_magellan_ecology
- v25_wilder_night
- o_entry
- o_hub
- o_valley
- o_pass
- o_lift
- o_dish
- o_wind
- o_relay
- o_path
- o_weather
- o_array
- o_beacon
- o_cable
- o_switch
- o_store
- o_archive
- h_entry
- h_hub
- h_bridge
- h_court
- h_gate
- h_receivers
- h_core
- h_end
- h_roof
- h_walk
- h_antenna
- h_view
- h_tunnel
- h_power
- h_store
- h_archive

## Salles sans retour statique vers arrival



## Arcs sans inverse direct

| Source | Destination | Type |
|---|---|---|
| v_threshold | terminal | left |
| f_edge | v_relay | left |
| p_entry | f_relay | left |
| i_entry | p_relay | left |
| i_relay | i_hub | portal |
| m_entry | i_relay | left |
| m_relay | m_base | portal |
| u_entry | m_relay | left |
| l_entry | u_relay | left |
| dc_factory_gate | i_hub | portal |
| dc_track | v_hub | portal |
| v22_demens_gate | p_relay | portal |
| v22_catcher | o_relay | portal |
| v23_beach_clock | o_hub | portal |
| v23_beach_storm | h_hub | portal |
| v23_crater_plains | p_relay | portal |
| v23_crater_industry | i_hub | portal |
| v24_aperture_vault | dc_factory_vault | left |
| v24_cyber_node | u_substation | left |
| d2_magellan_bridge | h_hub | portal |
| d2_strange_realm | d2_magellan_lab | portal |
| d2_mx_beachhead | d2_magellan_deck | portal |
| d2_mx_relay | d2_magellan_deck | portal |
| d2_au_entry | d2_magellan_deck | portal |
| d2_au_wilder | d2_magellan_deck | portal |
| v25_suite_hub | h_hub | left |
| v25_memory_gallery | v25_suite_hub | left |
| v25_bestiary_reserve | o_hub | left |
| v25_aperture_trials | v24_aperture_vault | left |
| v25_cyber_gig | v24_cyber_vault | left |
| v25_magellan_suite | d2_magellan_hangar | left |
| v25_wilder_night | d2_au_wilder | left |
| o_entry | l_relay | left |
| h_entry | o_relay | left |
| h_walk | h_court | portal |

Un arc sans inverse direct peut avoir un retour indirect ou être volontaire. Vérifier les portails conditionnels et les ajouts runtime avant correction.

## Mutations latérales retrouvées

9 affectations littérales W.byId ; graphe augmenté (union, sans ordre ni conditions) : 160 identifiants atteignables depuis arrival.

| Source | Direction | Destination |
|---|---|---|
| terminal | right | v_threshold |
| v_relay | right | f_edge |
| f_relay | right | p_entry |
| p_relay | right | i_entry |
| i_relay | right | m_entry |
| m_relay | right | u_entry |
| u_relay | right | l_entry |
| l_relay | right | o_entry |
| o_relay | right | h_entry |

Ce calcul est une approximation optimiste et non un état exécutable.
