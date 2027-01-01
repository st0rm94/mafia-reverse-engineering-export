# Game.exe (PC) — function definitions

Every function definition in `Game-ghidra.exe.readable.c`, recovered from the definitions themselves (the PC binary has no symbol table). 5097 function definitions (5097 named, 0 still `FUN_`; 5097 with a recovered VA). The compiler-generated EH glue (~1290 `Unwind_*` funclets and 385 `EHHandler_*` __ehhandler$ thunks) is neither listed nor in the decomp; `Catch_005cac89` is listed without a body for the same reason.

`Group`: `game` is the game's own code; every other group stands in the appendix at the end of the decomp. `Reviewed`: `yes` = the function was read and checked in full, with its types, local names and docblock (2,281 of 5,098); `no` = names, types and comments can still be wrong.

`PS2 twin` = the PS2 (`SLUS_206.71`) developer symbol identified as this function's counterpart, demangled to `class::method` (a free function shows just the method) and resolved against `SLUS_206.71.functions.md`. Most rows also carry it as a `PS2 twin:` line in the function's docblock. Blank when no twin is identified.

`VA` is resolved highest-priority-first from: (1) Ghidra's own function entry points (authoritative); (2) a `FUN_`/`Unwind_`/`EHHandler_` name that carries its own hex; (3) the address recorded when the function was named; (4) a provenance token in the immediate docblock. Blank only if all four miss.

| # | VA | Name | PS2 twin | Group | Reviewed |
|---:|---|---|---|---|---|
| 1 | 0x00401000 | ai_character_log_new_contact | ai_character_log::NewContact | game | yes |
| 2 | 0x00401060 | ai_logs_init | ai_logs::Init | game | yes |
| 3 | 0x004010b0 | ai_logs_tick | ai_logs::Tick | game | yes |
| 4 | 0x00401440 | ai_logs_event | ai_logs::Event | game | yes |
| 5 | 0x00401810 | ai_logs_get_aiming_weight | ai_logs::GetAimingWeight | game | yes |
| 6 | 0x00401880 | ai_logs_get_shooting_weight | ai_logs::GetShootingWeight | game | yes |
| 7 | 0x004018f0 | ai_logs_compute_attitude | ai_logs::ComputeAttitude | game | yes |
| 8 | 0x00401aa0 | ai_character_log_event_hit | ai_character_log::EventHit | game | yes |
| 9 | 0x00401b50 | ai_character_log_event_enemy_hit | ai_character_log::EventEnemyHit | game | yes |
| 10 | 0x00401bc0 | ai_character_log_event_friend_hit | ai_character_log::EventFriendHit | game | yes |
| 11 | 0x00401c50 | ai_character_log_event_visual_contact | ai_character_log::EventVisualCon | game | yes |
| 12 | 0x00401cd0 | ai_character_log_event_sound_contact | ai_character_log::EventSoundCon | game | yes |
| 13 | 0x00401d20 | ai_logs_has_log | ai_logs::hasLog | game | yes |
| 14 | 0x00401d90 | ai_logs_get_log_for_actor | ai_logs::GetLog | game | yes |
| 15 | 0x00401df0 | ai_logs_get_max_angry | ai_logs::GetMaxAngryCharacter | game | yes |
| 16 | 0x00401e80 | ai_logs_get_max_fear | ai_logs::GetMaxFearCharacter | game | yes |
| 17 | 0x00401f10 | ai_logs_get_max_death | ai_logs::GetMaxDeathCharacter | game | yes |
| 18 | 0x00401fa0 | ai_logs_get_max_threat_score | ai_logs::GetMaxOhrozeni | game | yes |
| 19 | 0x00402030 | ai_logs_destroy_log_for_actor | ai_logs::Destroy | game | yes |
| 20 | 0x004020d0 | ai_logs_reset_stale_logs | ai_logs::LooseDistant | game | yes |
| 21 | 0x00402290 | crt_static_init_guard_00402290 |  | start-up | no |
| 22 | 0x004022b0 | crt_atexit_register_004022b0 |  | start-up | no |
| 23 | 0x004022c0 | ai_check_builder_test_space_8dir | ai_check_builder::TestSpace8RExt | game | yes |
| 24 | 0x004025c0 | ai_check_builder_rotate_vect | ai_check_builder::RotateVect | game | yes |
| 25 | 0x00402620 | ai_check_builder_get_dir8_index | ai_check_builder::GetOrientation | game | yes |
| 26 | 0x004026c0 | vec3_set_xyz |  | game | yes |
| 27 | 0x004026e0 | vec3_sub |  | game | yes |
| 28 | 0x00402710 | vec3_make_scaled |  | game | yes |
| 29 | 0x00402740 | crt_static_init_guard_00402740 |  | start-up | no |
| 30 | 0x00402760 | crt_atexit_register_00402760 |  | start-up | no |
| 31 | 0x00402770 | thunk_dir8_unit_xz_006550d8_static_init |  | start-up | yes |
| 32 | 0x00402780 | dir8_unit_xz_006550d8_static_init |  | start-up | yes |
| 33 | 0x00402880 | thunk_dir8_square_xz_00655138_static_init |  | start-up | yes |
| 34 | 0x00402890 | dir8_square_xz_00655138_static_init |  | start-up | yes |
| 35 | 0x00402990 | thunk_vec_up_00655198_static_init |  | start-up | yes |
| 36 | 0x004029a0 | vec_up_00655198_static_init |  | start-up | yes |
| 37 | 0x004029c0 | i3d_frame_get_bound_points_2d | GetBoundPoints2D | game | yes |
| 38 | 0x00402cd4 | thunk_jmp_via_retaddr_plus_0x953b |  | crack | no |
| 39 | 0x00402ce0 | ai_wayfind_cb_corner_edge_cost | fxForwardShortest | game | yes |
| 40 | 0x00402dd0 | ai_wayfind_cb_flee_goal_beyond_radius | fxRunawayEndFuncV1 | game | yes |
| 41 | 0x00402e80 | ai_wayfind_cb_flee_edge_cost_directional | fxRunawayFuncV1 | game | yes |
| 42 | 0x00403080 | ai_wayfind_cb_forward_goal_by_mode | fxForward2EndFuncV1 | game | yes |
| 43 | 0x004030a0 | ai_wayfind_cb_forward_edge_cost | fxForward2FuncV1 | game | yes |
| 44 | 0x00403530 | ai_check_desc_unpack_data | ai_check_desc::UNPACKDATA | game | yes |
| 45 | 0x00403570 | ai_check_desc_unpack_ranges | ai_check_desc::UNPACKRANGES | game | yes |
| 46 | 0x004035e0 | ai_wayfind_build_path_node_from_nodes | ai_wayfind::GetPathNode | game | yes |
| 47 | 0x00403c30 | ai_wayfind_build_path_node_from_positions | ai_wayfind::GetPathNode | game | yes |
| 48 | 0x00403e90 | vec3_div_scalar_in_place |  | game | yes |
| 49 | 0x00403ec0 | vec3_dot_product |  | game | yes |
| 50 | 0x00403ee0 | ai_wayfind_build_optimal_path | ai_wayfind::GetOptimalPath | game | yes |
| 51 | 0x00405510 | ai_wayfind_resolve_start_node | ai_wayfind::FindStartCheckpoint | game | yes |
| 52 | 0x004059d0 | ai_wayfind_resolve_end_node | ai_wayfind::FindEndCheckpoint | game | yes |
| 53 | 0x00405dd0 | ai_wayfind_get_node_for_position | ai_wayfind::GetPosition | game | yes |
| 54 | 0x00405e10 | ai_wayfind_plan_shortest_route | ai_wayfind::FindWaySHORTEST | game | yes |
| 55 | 0x00406040 | ai_wayfind_plan_route_via_corner | ai_wayfind::FindWayCORNERNEAR | game | yes |
| 56 | 0x00406550 | ai_wayfind_plan_flee_route | ai_wayfind::FindWayRUNAWAY_V1 | game | yes |
| 57 | 0x00406930 | ai_wayfind_plan_directed_route_v2 | ai_wayfind::FindWayFORWARD_V2 | game | yes |
| 58 | 0x00406de0 | ai_wayfind_plan_directed_route_v3 | ai_wayfind::FindWayFORWARD_V3 | game | yes |
| 59 | 0x004072c0 | ai_wayfind_plan_search_route | ai_wayfind::FindWaySEARCH | game | yes |
| 60 | 0x00407620 | ai_wayfind_test_corner_hide_side | ai_wayfind::hasCornerVisHide | game | yes |
| 61 | 0x00407920 | ai_path_destroy | ai_path::Destroy | game | yes |
| 62 | 0x004079b0 | ai_path_find_spec_node_from_coll_list | ai_path::GetSpecNodeA | game | yes |
| 63 | 0x00408e70 | ai_path_find_spec_node_from_plane | ai_path::GetSpecNodeB | game | yes |
| 64 | 0x0040a0c0 | ai_path_find_spec_node_from_positions | ai_path::GetSpecNodeC | game | yes |
| 65 | 0x0040b390 | ai_path_update_spec_waypoints | ai_path::UpdateSpec | game | yes |
| 66 | 0x0040bca0 | ai_path_advance_to_next_normal_waypoint | ai_path::GetNextNormalWaypoint | game | yes |
| 67 | 0x0040bf30 | ai_path_load_normal_waypoint | ai_path::GetNormalWaypoint | game | yes |
| 68 | 0x0040c1c0 | ai_path_advance_to_next_spec_waypoint | ai_path::GetNextSpecWaypoint | game | yes |
| 69 | 0x0040c260 | ai_path_is_last_normal_waypoint | ai_path::isLastNormalWaypoint | game | yes |
| 70 | 0x0040c2a0 | ai_path_is_pos_in_connection_corridor | ai_path::isInConnection | game | yes |
| 71 | 0x0040c5c0 | ai_path_is_point2d_in_connection_corridor | ai_path::isInConnection | game | yes |
| 72 | 0x0040c930 | ai_path_is_point2d_in_checkpoint_radius | ai_path::isInCheckpoint | game | yes |
| 73 | 0x0040c970 | ai_path_tick | ai_path::Tick | game | yes |
| 74 | 0x0040cca0 | ai_path_revalidate_for_actor | ai_path::Update | game | yes |
| 75 | 0x0040d2c0 | ai_path_get_destination | ai_path::GetDestination | game | yes |
| 76 | 0x0040d310 | ai_path_arm_delay_timer | ai_path::DelayTest | game | yes |
| 77 | 0x0040d330 | ai_path_must_evade | ai_path::mustEvade | game | yes |
| 78 | 0x0040d340 | ai_path_find_segment_for_node | ai_path::GetSegments | game | yes |
| 79 | 0x0040d4e0 | ai_wayfind_find_nearest_hide_corner | ai_wayfind::FindCORNERNEAR | game | yes |
| 80 | 0x0040d700 | ai_wayfind_score_and_add_checkpoint | ai_wayfind::WeightCheckpoints | game | yes |
| 81 | 0x0040db30 | ai_path_do_connections_overlap | ai_path::areOverlaped | game | yes |
| 82 | 0x0040dc10 | ai_wayfind_compute_2d_line_intersection | ai_wayfind::Compute2DIntersection | game | yes |
| 83 | 0x0040dc90 | ai_wayfind_compute_node_left_right_gate | ai_wayfind::GetLR | game | yes |
| 84 | 0x0040e850 | ai_wayfind_compute_nearest_point_on_segment | ai_wayfind::ComputeNearestPoint | game | yes |
| 85 | 0x0040ea20 | ai_path_force_pass_side_right | ai_path::ForceRight | game | yes |
| 86 | 0x0040ea50 | ai_path_is_pos_in_next_connection | ai_path::isInNextConn | game | yes |
| 87 | 0x0040ebb0 | ai_path_find_blocking_dyn_object | ai_path::TestDetailLines | game | yes |
| 88 | 0x0040ee50 | ai_path_is_turning_at_normal_waypoint | ai_path::isTurningNormalNode | game | yes |
| 89 | 0x0040efe0 | crt_vec_ctor |  | library | no |
| 90 | 0x0040f010 | web_node_get_connection |  | game | yes |
| 91 | 0x0040f040 | vec3_copy_to |  | game | yes |
| 92 | 0x0040f060 | std_vector3c_insert_at |  | library | no |
| 93 | 0x0040f280 | vec_count_stride_0x3c |  | game | yes |
| 94 | 0x0040f2b0 | std_vector3c_erase_at |  | library | no |
| 95 | 0x0040f300 | std_vector18_erase_at |  | library | no |
| 96 | 0x0040f350 | std_vector3c_insert_n |  | library | no |
| 97 | 0x0040f650 | uninit_copy_range_stride_0x3c |  | game | yes |
| 98 | 0x0040f690 | uninit_fill_n_stride_0x3c |  | game | yes |
| 99 | 0x0040f6c0 | ai_path_node_construct_copy | ai_path_node::{ctor} | game | yes |
| 100 | 0x0040f6e0 | copy_elem_stride_0x18 |  | game | yes |
| 101 | 0x0040f700 | crt_static_init_guard_0040f700 |  | start-up | no |
| 102 | 0x0040f720 | crt_atexit_register_0040f720 |  | start-up | no |
| 103 | 0x0040f730 | thunk_vec_up_00655208_static_init |  | start-up | yes |
| 104 | 0x0040f740 | vec_up_00655208_static_init |  | start-up | yes |
| 105 | 0x0040f760 | ai_sensors_find_visual_contact | ai_sensors::hasVisualCon | game | yes |
| 106 | 0x0040f790 | ai_sensors_find_sound_contact | ai_sensors::hasSoundCon | game | yes |
| 107 | 0x0040f7f0 | ai_sensors_find_smell_contact | ai_sensors::hasSmellCon | game | yes |
| 108 | 0x0040f820 | ai_sensors_new_visual_contact | ai_sensors::NewVisualCon | game | yes |
| 109 | 0x0040f8b0 | ai_sensors_update_visual_contact | ai_sensors::UpdateVisualCon | game | yes |
| 110 | 0x0040f900 | ai_sensors_cancel_visual_contact | ai_sensors::CancelVisualCon | game | yes |
| 111 | 0x0040f9c0 | ai_sensors_recompute_visual_extrema | ai_sensors::UpdateVIS | game | yes |
| 112 | 0x0040faf0 | ai_sensors_new_sound_contact | ai_sensors::NewSoundCon | game | yes |
| 113 | 0x0040fb80 | ai_sensors_update_sound_contact | ai_sensors::UpdateSoundCon | game | yes |
| 114 | 0x0040fbf0 | ai_sensors_cancel_sound_contact | ai_sensors::CancelSoundCon | game | yes |
| 115 | 0x0040fc30 | ai_sensors_recompute_sound_extrema | ai_sensors::UpdateSND | game | yes |
| 116 | 0x0040fd70 | ai_sensors_new_smell_contact | ai_sensors::NewSmellCon | game | yes |
| 117 | 0x0040fe30 | ai_sensors_update_smell_contact | ai_sensors::UpdateSmellCon | game | yes |
| 118 | 0x0040feb0 | ai_sensors_cancel_smell_contact | ai_sensors::CancelSmellCon | game | yes |
| 119 | 0x0040ff10 | ai_sensors_recompute_smell_extrema | ai_sensors::UpdateSMELL | game | yes |
| 120 | 0x00410050 | ai_sensors_init | ai_sensors::Init | game | yes |
| 121 | 0x004100f0 | ai_sensors_destroy | ai_sensors::Destroy | game | yes |
| 122 | 0x004101b0 | ai_sensors_can_see | ai_sensors::isVisible | game | yes |
| 123 | 0x00410200 | ai_sensors_can_hear | ai_sensors::isHearable | game | yes |
| 124 | 0x00410290 | ai_sensors_can_smell | ai_sensors::isSmellable | game | yes |
| 125 | 0x00410300 | ai_sensors_get_smelled_target_info | ai_sensors::Sniff | game | yes |
| 126 | 0x004105a0 | ai_sensors_get_heard_sound_info | ai_sensors::Hear | game | yes |
| 127 | 0x00410630 | ai_sensors_build_smell_contact_from_blob | ai_sensors::AnalyzeBlob | game | yes |
| 128 | 0x00410670 | ai_vis_logs_init | ai_vis_logs::Init | game | yes |
| 129 | 0x004106c0 | ai_vis_logs_add_entity | ai_vis_logs::AddEntity | game | yes |
| 130 | 0x00410770 | ai_vis_logs_del_entity | ai_vis_logs::DelEntity | game | yes |
| 131 | 0x004107d0 | ai_vis_logs_tick | ai_vis_logs::Tick | game | yes |
| 132 | 0x004114d0 | entity_ctor | C_entity::{ctor} | game | yes |
| 133 | 0x00411620 | entity_scalar_deleting_dtor |  | game | yes |
| 134 | 0x00411640 | entity_dtor | C_entity::{dtor} | game | yes |
| 135 | 0x004117a0 | entity_init | C_entity::Init | game | yes |
| 136 | 0x004117c0 | entity_duplicate_from | C_entity::DuplicateFrom | game | yes |
| 137 | 0x00411800 | entity_game_init | C_entity::GameInit | game | yes |
| 138 | 0x00411e80 | entity_reset | C_entity::Reset | game | yes |
| 139 | 0x00411fb0 | entity_reset_state | C_entity::ResetState | game | yes |
| 140 | 0x00412040 | human_reset_pose_and_scent_trail |  | game | yes |
| 141 | 0x00412060 | entity_game_done | C_entity::GameDone | game | yes |
| 142 | 0x00412100 | entity_save_data | C_entity::SaveData | game | yes |
| 143 | 0x00412150 | entity_load_data | C_entity::LoadData | game | yes |
| 144 | 0x004121f0 | entity_collision | C_entity::Collision | game | yes |
| 145 | 0x00412200 | entity_hit | C_entity::Hit | game | yes |
| 146 | 0x00412410 | entity_cb_hit_info | C_entity::cbHitInfo | game | yes |
| 147 | 0x00412480 | entity_ai | C_entity::AI | game | yes |
| 148 | 0x004145f0 | entity_action_tick | C_entity::actionTick | game | yes |
| 149 | 0x00424e20 | hud_show_element |  | game | no |
| 150 | 0x00424e40 | hud_set_police_symbol_and_alpha |  | game | no |
| 151 | 0x00424e80 | vec2_set_xy |  | game | yes |
| 152 | 0x00424ea0 | vec2_length_sq |  | game | yes |
| 153 | 0x00424ec0 | vec2_normalize_in_place |  | game | yes |
| 154 | 0x00424f00 | vec2_signed_distance_to_line |  | game | yes |
| 155 | 0x00424f60 | vec3_scale_to_by_ptr |  | game | yes |
| 156 | 0x00424f90 | vec3_scale_in_place |  | game | yes |
| 157 | 0x00424fb0 | vec3_negate_to |  | game | yes |
| 158 | 0x00424fd0 | vec3_add_to |  | game | yes |
| 159 | 0x00425000 | vec3_add_in_place |  | game | yes |
| 160 | 0x00425030 | vec3_sub_in_place |  | game | yes |
| 161 | 0x00425060 | vec3_clear |  | game | yes |
| 162 | 0x00425070 | vec3_length | S_vector::Magnitude | game | yes |
| 163 | 0x004250f0 | vec3_length_sq |  | game | yes |
| 164 | 0x00425110 | vec3_cross_to |  | game | yes |
| 165 | 0x00425150 | vec3_cross_up_with |  | game | yes |
| 166 | 0x004251a0 | vec3_cross_with_up |  | game | yes |
| 167 | 0x004251f0 | i3d_frame_get_local_position_ptr |  | game | yes |
| 168 | 0x00425200 | i3d_frame_get_world_position_ptr |  | game | yes |
| 169 | 0x00425220 | i3d_frame_get_forward_normalized |  | game | yes |
| 170 | 0x00425390 | mission_get_game |  | game | yes |
| 171 | 0x004253a0 | folded_get_dword_0x10 |  | game | yes |
| 172 | 0x004253b0 | actor_release | C_actor::Release | game | yes |
| 173 | 0x004253d0 | actor_get_cached_world_pos |  | game | yes |
| 174 | 0x004253f0 | actor_set_direction |  | game | yes |
| 175 | 0x00425410 | folded_get_dword_0x68 | C_actor::GetFrame | game | yes |
| 176 | 0x00425420 | stub_ret0_args4_00425420 |  | empty | yes |
| 177 | 0x00425430 | actor_is_alive |  | game | yes |
| 178 | 0x00425440 | vehicle_get_speed |  | game | no |
| 179 | 0x00425450 | vehicle_get_velocity_ptr |  | game | no |
| 180 | 0x00425460 | vehicle_get_seat_count |  | game | no |
| 181 | 0x00425490 | vehicle_get_right_axis_ptr |  | game | no |
| 182 | 0x004254a0 | car_get_fuel_tank_world_pos |  | game | no |
| 183 | 0x004254e0 | traffic_car_get_registry_header_addr |  | game | no |
| 184 | 0x004254f0 | railway_set_suspended |  | game | yes |
| 185 | 0x00425500 | police_manager_set_busted_cutscene_lock |  | game | yes |
| 186 | 0x00425510 | game_get_camera |  | game | yes |
| 187 | 0x00425520 | game_get_active_actor_list |  | game | yes |
| 188 | 0x00425530 | game_get_player_actor |  | game | yes |
| 189 | 0x00425540 | game_get_frame_time_ms |  | game | yes |
| 190 | 0x00425550 | game_get_sound_arena |  | game | yes |
| 191 | 0x00425560 | game_get_police_manager |  | game | yes |
| 192 | 0x00425570 | game_get_telephone_list |  | game | yes |
| 193 | 0x00425580 | game_freeride_score_get |  | game | yes |
| 194 | 0x00425590 | thunk_dir8_unit_xz_006551a8_static_init |  | start-up | yes |
| 195 | 0x004255a0 | dir8_unit_xz_006551a8_static_init |  | start-up | yes |
| 196 | 0x004256a0 | ai_path_is_invalidated |  | game | yes |
| 197 | 0x004256b0 | ai_path_is_abandoned |  | game | yes |
| 198 | 0x004256c0 | ai_path_has_blocked_con |  | game | yes |
| 199 | 0x004256d0 | ai_path_get_state |  | game | yes |
| 200 | 0x004256e0 | ai_wayfind_set_blocked_cons |  | game | yes |
| 201 | 0x004256f0 | ai_wayfind_clear_blocked_cons |  | game | yes |
| 202 | 0x00425700 | door_get_state |  | game | yes |
| 203 | 0x00425710 | human_get_actor_speed | C_human::GetActorSpeed | game | yes |
| 204 | 0x00425730 | actor_get_vehicle |  | game | yes |
| 205 | 0x00425740 | entity_is_tickable |  | game | yes |
| 206 | 0x00425780 | human_set_shot_target_pos |  | game | yes |
| 207 | 0x004257a0 | entity_clear_act_state |  | game | yes |
| 208 | 0x004257b0 | entity_set_act_state_shock |  | game | yes |
| 209 | 0x004257c0 | ai_groups_extend_control_lock |  | game | yes |
| 210 | 0x004257e0 | ai_path_scalar_deleting_dtor |  | game | yes |
| 211 | 0x00425800 | ai_path_free_buffers |  | game | yes |
| 212 | 0x00425850 | ai_modifier_tick | ai_modifier::Tick | game | yes |
| 213 | 0x004258b0 | entity_get_program | C_entity::GetProgram | game | yes |
| 214 | 0x004258c0 | entity_actions_tick | C_entity::actionsTick | game | yes |
| 215 | 0x00425b60 | entity_get_human_type_group |  | game | yes |
| 216 | 0x00425b70 | entity_get_ai_vis_logs |  | game | yes |
| 217 | 0x00425b80 | entity_get_ai_sensors |  | game | yes |
| 218 | 0x00425b90 | entity_get_ai_logs |  | game | yes |
| 219 | 0x00425ba0 | entity_get_ai_fight_modes |  | game | yes |
| 220 | 0x00425bb0 | entity_update | C_entity::Update | game | yes |
| 221 | 0x00425cb0 | entity_death | C_entity::Death | game | yes |
| 222 | 0x00425d30 | entity_script_decode_params | C_entity::DecodeParams | game | yes |
| 223 | 0x00427650 | text_guard_dtor |  | game | yes |
| 224 | 0x00427690 | entity_script_decode_instruction | C_entity::DecodeInstruction | game | yes |
| 225 | 0x00429ca0 | entity_script_format_command | C_entity::DecompileCommand | game | yes |
| 226 | 0x0042a660 | entity_process_command | C_entity::Process | game | yes |
| 227 | 0x0042dc90 | vec3_dot_product_free |  | game | yes |
| 228 | 0x0042dcb0 | ai_group_add_car |  | game | yes |
| 229 | 0x0042de60 | entity_script_tick | C_entity::scriptTick | game | yes |
| 230 | 0x0042e530 | entity_get_sight_range | C_entity::GetVisibleRange | game | yes |
| 231 | 0x0042e550 | entity_get_hearing_sensitivity | C_entity::GetHearQuality | game | yes |
| 232 | 0x0042e560 | entity_get_head_dir | C_entity::GetHeadDir | game | yes |
| 233 | 0x0042e590 | entity_get_head_pos | C_entity::GetHeadPos | game | yes |
| 234 | 0x0042e5c0 | entity_script_switch | C_entity::ScriptSwitch | game | yes |
| 235 | 0x0042e650 | entity_force_ai | C_entity::ForceAI | game | yes |
| 236 | 0x0042e7f0 | entity_script_is_fake | C_entity::isFakeScript | game | yes |
| 237 | 0x0042e8a0 | entity_force_script | C_entity::ForceScript | game | yes |
| 238 | 0x0042e990 | entity_script_callback | C_entity::CallBack | game | yes |
| 239 | 0x0042e9c0 | entity_dispatch_event | C_entity::Event | game | yes |
| 240 | 0x0042ef70 | ai_action_manager_clear_all | ai_action_manager::Clear | game | yes |
| 241 | 0x0042f060 | ai_action_generate_UID | ai_action_manager::GenUID | game | yes |
| 242 | 0x0042f070 | ai_action_destroy_action | ai_action_manager::DestroyAction | game | yes |
| 243 | 0x0042f2f0 | ai_action_invalidate_path_for_actor | ai_action_manager::InvalidatePath | game | yes |
| 244 | 0x0042f4f0 | ai_action_manager_invalidate_actor | ai_action_manager::Invalidate | game | yes |
| 245 | 0x0042f570 | ai_action_new_move | ai_action_manager::NewMove | game | yes |
| 246 | 0x0042f620 | ai_action_new_follow | ai_action_manager::NewFollow | game | yes |
| 247 | 0x0042f6b0 | ai_action_new_turn_to | ai_action_manager::NewTurnTo | game | yes |
| 248 | 0x0042f710 | ai_action_new_fire | ai_action_manager::NewFire | game | yes |
| 249 | 0x0042f7b0 | ai_action_new_follow_link | ai_action_manager::NewFollowLink | game | yes |
| 250 | 0x0042f850 | ai_action_new_blocked_way | ai_action_manager::NewBlockedWay | game | yes |
| 251 | 0x0042f8c0 | ai_action_new_runaway_dist | ai_action_manager::NewRunawayDist | game | yes |
| 252 | 0x0042f980 | ai_action_new_side_look | ai_action_manager::NewSideLook | game | yes |
| 253 | 0x0042fa10 | ai_action_new_back_look | ai_action_manager::NewBackLook | game | yes |
| 254 | 0x0042fbb0 | ai_action_new_unlink | ai_action_manager::NewUnLink | game | yes |
| 255 | 0x0042fc20 | ai_action_new_run_closer_to | ai_action_manager::NewRunCloserTo | game | yes |
| 256 | 0x0042fd00 | ai_action_new_freeze | ai_action_manager::NewFreeze | game | yes |
| 257 | 0x0042fd70 | ai_action_new_move_to_car | ai_action_manager::NewMoveToCar | game | yes |
| 258 | 0x0042fe10 | ai_action_new_step_away | ai_action_manager::NewStepAway | game | yes |
| 259 | 0x0042fe70 | ai_action_new_strafe | ai_action_manager::NewStrafe | game | yes |
| 260 | 0x0042ff30 | ai_action_new_jump | ai_action_manager::NewJump | game | yes |
| 261 | 0x0042ffa0 | ai_action_new_corner_look | ai_action_manager::NewCornerLook | game | yes |
| 262 | 0x00430020 | ai_action_new_corner_cover_fire | ai_action_manager::NewCornerCoverFire | game | yes |
| 263 | 0x004300a0 | ai_action_new_corner_fire | ai_action_manager::NewCornerFire | game | yes |
| 264 | 0x00430120 | ai_action_new_corner_take_pos | ai_action_manager::NewCornerTakePos | game | yes |
| 265 | 0x004301a0 | ai_action_new_corner_fight | ai_action_manager::NewCornerFight | game | yes |
| 266 | 0x00430290 | ai_action_new_crouch_fight | ai_action_manager::NewCrouchFight | game | yes |
| 267 | 0x00430440 | ai_action_new_normal_fight | ai_action_manager::NewNormalFight | game | yes |
| 268 | 0x00430590 | ai_action_new_barricade_fight | ai_action_manager::NewBarricadeFight | game | yes |
| 269 | 0x00430650 | ai_action_new_follow_in_rail | ai_action_manager::NewFollowInRail | game | yes |
| 270 | 0x00430710 | ai_action_new_police_action | ai_action_manager::NewPoliceAction | game | yes |
| 271 | 0x00430810 | ai_action_new_search | ai_action_manager::NewSearch | game | yes |
| 272 | 0x004308e0 | ai_action_new_kick_driver | ai_action_manager::NewKickDriver | game | yes |
| 273 | 0x004309d0 | ai_action_new_hostile_coverage | ai_action_manager::NewHostileCoverage | game | yes |
| 274 | 0x00430cc0 | ai_action_new_car_jump | ai_action_manager::NewCarJump | game | yes |
| 275 | 0x00430d30 | ai_action_new_car_stop | ai_action_manager::NewCarStop | game | yes |
| 276 | 0x00430dc0 | ai_action_new_car_aim | ai_action_manager::NewCarAim | game | yes |
| 277 | 0x00430e50 | ai_action_new_police_call | ai_action_manager::NewPoliceCall | game | yes |
| 278 | 0x004312d0 | ai_action_new_strafe_him | ai_action_manager::NewStrafeHim | game | yes |
| 279 | 0x00431350 | ai_action_new_strafe_beware | ai_action_manager::NewStrafeBeware | game | yes |
| 280 | 0x004313d0 | ai_action_manager_add_job | ai_action_manager::AddJob | game | yes |
| 281 | 0x00431580 | ai_action_manager_new_job | ai_action_manager::NewJob | game | yes |
| 282 | 0x00431730 | ai_action_manager_add_modifier | ai_action_manager::AddModifier | game | yes |
| 283 | 0x004318e0 | ai_action_manager_new_modifier | ai_action_manager::NewModifier | game | yes |
| 284 | 0x00431a90 | ai_action_manager_add_idle | ai_action_manager::AddIdle | game | yes |
| 285 | 0x00431c40 | ai_action_manager_new_idle | ai_action_manager::NewIdle | game | yes |
| 286 | 0x00431df0 | ai_action_manager_adopt_modifiers | ai_action_manager::AdoptModifiers | game | yes |
| 287 | 0x00431e30 | ai_action_manager_adopt_idles | ai_action_manager::AdoptIdles | game | yes |
| 288 | 0x00431e70 | ai_action_manager_derive_job | ai_action_manager::DeriveJob | game | yes |
| 289 | 0x00431ec0 | ai_action_manager_get_top_job | ai_action_manager::GetJob | game | yes |
| 290 | 0x00431ee0 | ai_action_manager_get_base_job | ai_action_manager::GetBaseJob | game | yes |
| 291 | 0x00431f20 | ai_action_manager_retire_top_job | ai_action_manager::NextJob | game | yes |
| 292 | 0x004321e0 | ai_action_manager_retire_top_modifier | ai_action_manager::NextModifier | game | yes |
| 293 | 0x00432260 | ai_action_manager_retire_top_idle | ai_action_manager::NextIdle | game | yes |
| 294 | 0x004322e0 | ai_action_manager_has_idle_linked_to | ai_action_manager::hasIdle | game | yes |
| 295 | 0x00432330 | ai_action_manager_has_action | ai_action_manager::hasAction | game | yes |
| 296 | 0x00432410 | ai_action_manager_get_job_by_type | ai_action_manager::GetJob | game | yes |
| 297 | 0x00432450 | ai_action_manager_signal_children | ai_action_manager::SignalToChilds | game | yes |
| 298 | 0x004324d0 | ai_character_init | ai_character::Init | game | yes |
| 299 | 0x00432500 | ai_character_get_morale | ai_character::GetMoralka | game | yes |
| 300 | 0x00432510 | ai_character_get_intelligence | ai_character::GetInteligence | game | yes |
| 301 | 0x00432520 | ai_character_get_aggression | ai_character::GetAgresivita | game | yes |
| 302 | 0x00432530 | ai_character_get_sight | ai_character::GetZrak | game | yes |
| 303 | 0x00432540 | ai_character_get_hearing | ai_character::GetSluch | game | yes |
| 304 | 0x00432550 | entity_weapon_choose | C_entity::WeaponChoose | game | yes |
| 305 | 0x00432c50 | entity_equip_weapon_by_id | C_entity::WeaponChoose | game | yes |
| 306 | 0x00432ea0 | entity_weapon_get_max_range | C_entity::WeaponGetMaxRange | game | yes |
| 307 | 0x00432eb0 | entity_weapon_get_best_range | C_entity::WeaponGetBestRange | game | yes |
| 308 | 0x00432ec0 | entity_weapon_get_spread | C_entity::WeaponGetRozptyl | game | yes |
| 309 | 0x00432ed0 | entity_weapon_get_reload_need | C_entity::WeaponGetReady | game | yes |
| 310 | 0x00432ee0 | entity_weapon_is_armed | C_entity::WeaponIsArmed | game | yes |
| 311 | 0x00432ef0 | entity_weapon_get_info | C_entity::WeaponGetInfo | game | yes |
| 312 | 0x00432f60 | entity_do_shoot_timed | C_entity::Do_Shoot_Timed | game | yes |
| 313 | 0x00433030 | entity_weapon_timing_setup | C_entity::WeaponTimingSetup | game | yes |
| 314 | 0x00433170 | entity_invalidate_actor | C_entity::InvalidateActor | game | yes |
| 315 | 0x00433290 | entity_rebind_neck_frame | C_entity::InvalidateSelf | game | yes |
| 316 | 0x004332d0 | entity_can_safe_shoot | C_entity::CanSafeShoot | game | yes |
| 317 | 0x00433910 | entity_trace_human_scent | C_entity::TraceHuman | game | yes |
| 318 | 0x004339e0 | entity_add_using_object | C_entity::AddUsingObject | game | yes |
| 319 | 0x00433ab0 | entity_switch_ai_state | C_entity::StateSwitcher | game | yes |
| 320 | 0x004340c0 | entity_spawn_police_response | C_entity::SpawnPolice | game | yes |
| 321 | 0x004342b0 | entity_lock_substate | C_entity::LockSubstate | game | yes |
| 322 | 0x00434550 | entity_unlock_substate | C_entity::UnlockSubstate | game | yes |
| 323 | 0x004345e0 | entity_has_locked_state | C_entity::hasLockedState | game | yes |
| 324 | 0x004345f0 | entity_has_locked_substate | C_entity::hasLockedSubstate | game | yes |
| 325 | 0x00434680 | entity_get_group_position | C_entity::GetGroupPosition | game | yes |
| 326 | 0x004346e0 | entity_mem_write | C_entity::MemWrite | game | yes |
| 327 | 0x00434720 | entity_mem_read | C_entity::MemRead | game | yes |
| 328 | 0x00434760 | entity_get_vis_logs_size | C_entity::GetVisLogsSize | game | yes |
| 329 | 0x00434770 | entity_save_vis_logs | C_entity::SaveVisLogs | game | yes |
| 330 | 0x00434840 | entity_load_vis_logs | C_entity::LoadVisLogs | game | yes |
| 331 | 0x004348e0 | entity_get_sensors_size | C_entity::GetSensorsSize | game | yes |
| 332 | 0x004348f0 | entity_save_sensors | C_entity::SaveSensors | game | yes |
| 333 | 0x00434c10 | entity_load_sensors | C_entity::LoadSensors | game | yes |
| 334 | 0x00434ea0 | entity_get_logs_size | C_entity::GetLogsSize | game | yes |
| 335 | 0x00434f00 | entity_save_logs | C_entity::SaveLogs | game | yes |
| 336 | 0x004351e0 | entity_load_logs | C_entity::LoadLogs | game | yes |
| 337 | 0x00435410 | entity_get_character_size | C_entity::GetCharacterSize | game | yes |
| 338 | 0x00435420 | entity_save_character | C_entity::SaveCharacter | game | yes |
| 339 | 0x004354e0 | entity_load_character | C_entity::LoadCharacter | game | yes |
| 340 | 0x004355a0 | entity_get_state_size | C_entity::GetStateSize | game | yes |
| 341 | 0x00435600 | entity_save_state | C_entity::SaveState | game | yes |
| 342 | 0x004358f0 | entity_load_state | C_entity::LoadState | game | yes |
| 343 | 0x00435e00 | entity_get_action_size | C_entity::GetActionSize | game | yes |
| 344 | 0x00435f60 | entity_get_action_man_size | C_entity::GetActionManSize | game | yes |
| 345 | 0x00436020 | entity_save_action_man | C_entity::SaveActionMan | game | yes |
| 346 | 0x00436cf0 | entity_load_action_man | C_entity::LoadActionMan | game | yes |
| 347 | 0x00438430 | entity_save_game_get_size | C_entity::SaveGameGetSize | game | yes |
| 348 | 0x00438490 | entity_save_game_save | C_entity::SaveGameSave | game | yes |
| 349 | 0x00438550 | entity_save_game_load | C_entity::SaveGameLoad | game | yes |
| 350 | 0x00438610 | entity_is_in_entity_fire_area | C_entity::isInEntityFireArea | game | yes |
| 351 | 0x00438970 | entity_is_in_player_fire_area | C_entity::isInPlayerFireArea | game | yes |
| 352 | 0x00438ea0 | entity_get_fire_metrics | C_entity::GetFireMetrics | game | yes |
| 353 | 0x00438f00 | entity_get_player_fire_metrics | C_entity::GetPlayerFireMetrics | game | yes |
| 354 | 0x00438fa0 | entity_get_target | C_entity::GetTarget | game | yes |
| 355 | 0x00439050 | entity_beware_cross_fire | C_entity::BewareCrossFire | game | yes |
| 356 | 0x004392e0 | entity_has_heard_gunfire | C_entity::isHearedShooting | game | yes |
| 357 | 0x00439320 | ai_fight_modes_init | ai_fight_modes::Init | game | yes |
| 358 | 0x00439460 | ai_fight_modes_destroy | ai_fight_modes::Destroy | game | yes |
| 359 | 0x00439490 | ai_fight_modes_set_enemy | ai_fight_modes::SetEnemy | game | yes |
| 360 | 0x004394d0 | ai_fight_modes_reset | ai_fight_modes::Invalidate | game | yes |
| 361 | 0x00439510 | ai_fight_modes_tick | ai_fight_modes::Tick | game | yes |
| 362 | 0x00439980 | ai_fight_modes_apply_hit | ai_fight_modes::Hit | game | yes |
| 363 | 0x004399c0 | ai_fight_modes_enact_active_mode | ai_fight_modes::Select | game | yes |
| 364 | 0x00439bf0 | ai_fight_modes_get_hit_stat | ai_fight_modes::GetHitStat | game | yes |
| 365 | 0x00439c10 | ai_fight_modes_set_mode_pref_score | ai_fight_modes::PrefferMode | game | yes |
| 366 | 0x00439c50 | ai_fight_modes_finish_mode | ai_fight_modes::FinishMode | game | yes |
| 367 | 0x00439c70 | ai_fight_modes_request_finish_mode | ai_fight_modes::RequestFinishMode | game | yes |
| 368 | 0x00439c90 | ai_fight_modes_consume_finish_request | ai_fight_modes::ModeMustFinish | game | yes |
| 369 | 0x00439cb0 | ai_fight_modes_force_mode | ai_fight_modes::ForceMode | game | yes |
| 370 | 0x00439ce0 | ai_talkman_tick | ai_talkman::Tick | game | yes |
| 371 | 0x00439dd0 | ai_talkman_say | ai_talkman::Say | game | yes |
| 372 | 0x00439f10 | ai_talkman_init | ai_talkman::Init | game | yes |
| 373 | 0x00439f50 | ai_talkman_begin_frame | ai_talkman::NewFrame | game | yes |
| 374 | 0x00439f70 | ai_space_coverage_compute | ai_space_coverage::Compute | game | yes |
| 375 | 0x00439fe0 | ai_space_coverage_tick | ai_space_coverage::Tick | game | yes |
| 376 | 0x0043a0d0 | ai_space_coverage_get_look_dir | ai_space_coverage::GetLook | game | yes |
| 377 | 0x0043a120 | ai_space_coverage_prefer_dir | ai_space_coverage::Preffer | game | yes |
| 378 | 0x0043a150 | entity_is_in_danger | C_entity::IsInDanger | game | yes |
| 379 | 0x0043a220 | entity_tick_ghosts | C_entity::TickGhost | game | yes |
| 380 | 0x0043a430 | ai_ghost_add_or_refresh | ai_ghost::Add | game | yes |
| 381 | 0x0043a6e0 | ai_ghost_add_human_colliders | ai_ghost::AddHuman | game | yes |
| 382 | 0x0043a730 | ai_ghost_clear_all | ai_ghost::Init | game | yes |
| 383 | 0x0043a770 | ai_ghost_clear_all_and_mark_changed | ai_ghost::Reset | game | yes |
| 384 | 0x0043a7b0 | ai_ghost_invalidate_actor | ai_ghost::Invalidate | game | yes |
| 385 | 0x0043a850 | entity_suspend_ai_and_hide | C_entity::SedniNaPrdelASledujKino | game | yes |
| 386 | 0x0043a8e0 | entity_resume_ai_and_show | C_entity::VzbudSeUzSouTitulky | game | yes |
| 387 | 0x0043a980 | entity_add_blocked_con | C_entity::AddBlockedCon | game | yes |
| 388 | 0x0043abe0 | dword_vec_copy_ctor |  | game | yes |
| 389 | 0x0043ac50 | telephone_vector_at |  | game | yes |
| 390 | 0x0043ac60 | ai_path_normal_waypoint_at |  | game | yes |
| 391 | 0x0043ac80 | blocked_con_vector_at |  | game | yes |
| 392 | 0x0043ac90 | std_vector10_insert_n |  | library | no |
| 393 | 0x0043afa0 | uint_ptr_min |  | game | yes |
| 394 | 0x0043afb0 | ai_character_log_copy_range |  | game | yes |
| 395 | 0x0043afe0 | stl_construct_stride_0x1c |  | library | no |
| 396 | 0x0043b000 | crt_static_init_guard_0043b000 |  | start-up | no |
| 397 | 0x0043b020 | crt_atexit_register_0043b020 |  | start-up | no |
| 398 | 0x0043b030 | program_base_thunk_entity_scalar_deleting_dtor | C_entity::{dtor} | game | yes |
| 399 | 0x0043b040 | program_base_thunk_entity_save_game_get_size | C_entity::SaveGameGetSize | game | yes |
| 400 | 0x0043b050 | program_base_thunk_entity_save_game_save | C_entity::SaveGameSave | game | yes |
| 401 | 0x0043b060 | program_base_thunk_entity_save_game_load | C_entity::SaveGameLoad | game | yes |
| 402 | 0x0043b070 | ai_group_add_member | ai_group::Add | game | yes |
| 403 | 0x0043b100 | ai_group_del_member | ai_group::Del | game | yes |
| 404 | 0x0043b160 | ai_group_send_sniff_event | ai_group::GetSniff | game | yes |
| 405 | 0x0043b360 | ai_group_push_attack_event | ai_group::UnderAttack | game | yes |
| 406 | 0x0043b5c0 | ai_group_process_events | ai_group::ProcessEvents | game | yes |
| 407 | 0x0043b710 | ai_group_get_car_factor | ai_group::GetCarFactor | game | yes |
| 408 | 0x0043b770 | ai_group_get_closest_usable_car | ai_group::GetCarClosestAndUsable | game | yes |
| 409 | 0x0043bb30 | ai_groups_new_group | ai_groups::NewGroup | game | yes |
| 410 | 0x0043bd00 | ai_group_dtor | ai_group::{dtor} | game | yes |
| 411 | 0x0043bd70 | ai_groups_get_group | ai_groups::GetGroup | game | yes |
| 412 | 0x0043bdd0 | ai_groups_init | ai_groups::Init | game | yes |
| 413 | 0x0043be40 | ai_groups_destroy | ai_groups::Destroy | game | yes |
| 414 | 0x0043bfe0 | ai_groups_tick | ai_groups::Tick | game | yes |
| 415 | 0x0043c170 | ai_groups_get_save_size | ai_groups::GetSize | game | yes |
| 416 | 0x0043c250 | ai_groups_save | ai_groups::Save | game | yes |
| 417 | 0x0043c590 | ai_groups_load | ai_groups::Load | game | yes |
| 418 | 0x0043ca60 | ai_groups_invalidate_actor | ai_groups::InvalidateActor | game | yes |
| 419 | 0x0043ccf0 | ai_group_can_receive | ai_group::canReceive | game | yes |
| 420 | 0x0043cd30 | ai_group_can_cast | ai_group::canCast | game | yes |
| 421 | 0x0043cd70 | ai_groups_group_has_car | ai_groups::hasCarGroup | game | yes |
| 422 | 0x0043cdf0 | ai_follow_manager_del_follower | ai_follow_manager::DelFollower | game | yes |
| 423 | 0x0043cf80 | ai_follow_manager_add_follower | ai_follow_manager::AddFollower | game | yes |
| 424 | 0x0043d090 | ai_follow_manager_add_follower_with_destination | ai_follow_manager::AddFollower | game | yes |
| 425 | 0x0043d200 | ai_follow_manager_update | ai_follow_manager::Update | game | yes |
| 426 | 0x0043da00 | ai_follow_manager_clear_all_groups | ai_follow_manager::Init | game | yes |
| 427 | 0x0043da90 | ai_follow_manager_destroy | ai_follow_manager::Destroy | game | yes |
| 428 | 0x0043db90 | ai_follow_manager_group_fits_leader_vehicle | ai_follow_manager::CanFolloshipFollow | game | yes |
| 429 | 0x0043dcd0 | ai_follow_manager_get_car_seat_for_follower | ai_follow_manager::GetCarSeat | game | yes |
| 430 | 0x0043de20 | ai_follow_manager_invalidate_actor | ai_follow_manager::Invalidate | game | yes |
| 431 | 0x0043df40 | ai_follow_manager_event | ai_follow_manager::Event | game | yes |
| 432 | 0x0043e0a0 | ai_follow_manager_must_enter | ai_follow_manager::mustEnter | game | yes |
| 433 | 0x0043e0b0 | ai_follow_manager_must_follower_leave_vehicle | ai_follow_manager::mustLeave | game | yes |
| 434 | 0x0043e150 | ai_follow_manager_get_save_size | ai_follow_manager::GetSize | game | yes |
| 435 | 0x0043e1c0 | ai_follow_manager_save | ai_follow_manager::Save | game | yes |
| 436 | 0x0043e3d0 | ai_follow_manager_load | ai_follow_manager::Load | game | yes |
| 437 | 0x0043e610 | ai_fight_manager_join_party | ai_fight_manager::JoinParty | game | yes |
| 438 | 0x0043e870 | ai_fight_manager_leave_party | ai_fight_manager::LeaveParty | game | yes |
| 439 | 0x0043ebc0 | ai_fight_followship_set_commander | ai_fight_followship::SetCommander | game | yes |
| 440 | 0x0043ecc0 | ai_fight_followship_get_usable_seat_count | ai_fight_followship::CountFreeSeats | game | yes |
| 441 | 0x0043ee60 | ai_fight_followship_take_car | ai_fight_followship::TakeCar | game | yes |
| 442 | 0x0043f090 | ai_fight_manager_new_car_party | ai_fight_manager::NewCarParty | game | yes |
| 443 | 0x0043f110 | ai_fight_followship_add_car_member | ai_fight_followship::AddCarMember | game | yes |
| 444 | 0x0043f3f0 | ai_fight_followship_compute_position | ai_fight_followship::ComputePosition | game | yes |
| 445 | 0x0043f590 | ai_fight_followship_must_car_hunt | ai_fight_followship::mustCarHunt | game | yes |
| 446 | 0x0043f730 | ai_fight_manager_disband_followship | ai_fight_manager::DisbandCarParty | game | yes |
| 447 | 0x0043f950 | ai_fight_manager_adjust_form_time | ai_fight_manager::AdjustFormTime | game | yes |
| 448 | 0x0043f9b0 | ai_fight_manager_get_party | ai_fight_manager::GetParty | game | yes |
| 449 | 0x0043fac0 | ai_fight_manager_clear_all_parties | ai_fight_manager::Init | game | yes |
| 450 | 0x0043fb90 | ai_fight_manager_destroy | ai_fight_manager::Destroy | game | yes |
| 451 | 0x0043fce0 | ai_fight_manager_tick | ai_fight_manager::Tick | game | yes |
| 452 | 0x00440e10 | ai_fight_manager_invalidate_actor | ai_fight_manager::Invalidate | game | yes |
| 453 | 0x00441070 | vec_count_stride_0x14 |  | game | yes |
| 454 | 0x004410a0 | ai_group_destroy_range |  | game | yes |
| 455 | 0x004410d0 | ai_fight_followship_vector_insert_at |  | game | yes |
| 456 | 0x004412a0 | ai_fight_followship_vector_count |  | game | yes |
| 457 | 0x004412d0 | ai_fight_followship_destroy_range |  | game | yes |
| 458 | 0x00441300 | ai_group_vector_insert_at |  | game | yes |
| 459 | 0x00441620 | ai_follow_group_vector_insert_n |  | game | yes |
| 460 | 0x00441950 | std_vector20_insert |  | library | no |
| 461 | 0x00441c50 | ai_fight_followship_vector_insert_n |  | game | yes |
| 462 | 0x00441f90 | fill_n_stride_0x14 |  | game | yes |
| 463 | 0x00441fc0 | ai_fight_followship_uninit_copy_range |  | game | yes |
| 464 | 0x00442000 | ai_fight_followship_uninit_fill_n |  | game | yes |
| 465 | 0x00442030 | ai_fight_followship_fill_range |  | game | yes |
| 466 | 0x00442280 | ai_fight_followship_assign_range_backward |  | game | yes |
| 467 | 0x004424e0 | ai_group_copy_ctor | ai_group::{ctor} | game | yes |
| 468 | 0x004426c0 | stl_copy_dwords |  | library | no |
| 469 | 0x004426f0 | ai_follow_group_copy_ctor | ai_follow_group::{ctor} | game | yes |
| 470 | 0x004427d0 | copy_element_stride_0x14 |  | game | yes |
| 471 | 0x004427f0 | ai_fight_followship_copy_ctor | ai_fight_followship::{ctor} | game | yes |
| 472 | 0x00442910 | ai_group_copy_assign |  | game | yes |
| 473 | 0x00442b30 | ai_follow_group_copy_assign |  | game | yes |
| 474 | 0x00442cd0 | ai_fight_followship_copy_assign | ai_fight_followship::operator= | game | yes |
| 475 | 0x00442f50 | ai_group_scalar_deleting_dtor |  | game | yes |
| 476 | 0x00442f70 | std_vector4_copy_assign |  | library | no |
| 477 | 0x004430f0 | std_vector8_copy_assign |  | library | no |
| 478 | 0x00443290 | std_vector20_copy_assign |  | library | no |
| 479 | 0x004434f0 | ai_group_member_vector_capacity |  | game | yes |
| 480 | 0x00443510 | crt_static_init_guard_00443510 |  | start-up | no |
| 481 | 0x00443530 | crt_atexit_register_00443530 |  | start-up | no |
| 482 | 0x00443540 | ai_manager_static_init |  | start-up | yes |
| 483 | 0x00443550 | ai_manager_static_ctor |  | start-up | yes |
| 484 | 0x00443560 | ai_manager_register_atexit_dtor |  | start-up | yes |
| 485 | 0x00443570 | ai_manager_static_dtor |  | start-up | yes |
| 486 | 0x00443580 | ai_manager_dtor | ai_manager::{dtor} | game | yes |
| 487 | 0x00443720 | ai_manager_ctor |  | game | yes |
| 488 | 0x00443840 | ai_wayfind_dtor |  | game | yes |
| 489 | 0x00443860 | police_board_dtor |  | game | yes |
| 490 | 0x00443910 | ai_groups_dtor |  | game | yes |
| 491 | 0x00443a20 | ai_follow_manager_dtor |  | game | yes |
| 492 | 0x00443a90 | ai_fight_manager_dtor |  | game | yes |
| 493 | 0x00443b00 | std_vector_construct_empty |  | library | no |
| 494 | 0x00443b20 | ai_group_vector_destroy |  | game | yes |
| 495 | 0x00443b60 | police_action_destroy_range |  | game | yes |
| 496 | 0x00443b90 | vec_owner_scalar_deleting_dtor |  | game | yes |
| 497 | 0x00443bb0 | crt_static_init_guard_00443bb0 |  | start-up | no |
| 498 | 0x00443bd0 | crt_atexit_register_00443bd0 |  | start-up | no |
| 499 | 0x00443be0 | police_action_disband | ai_police_action::HosiKoncime | game | yes |
| 500 | 0x00443d00 | police_action_broadcast_event | ai_police_action::EventVsem | game | yes |
| 501 | 0x00443d40 | police_action_tick | ai_police_action::Tick | game | yes |
| 502 | 0x004461d0 | police_action_find_officer_index | ai_police_action::KolikatejSemSefe | game | yes |
| 503 | 0x00446200 | police_action_tick_sighting_timers | ai_police_action::PanoveCekamVasNaWCSesynchronizujemSiCas | game | yes |
| 504 | 0x004466e0 | police_action_dispatch_officer_commands | ai_police_action::TakZnovuDoToho | game | yes |
| 505 | 0x00446930 | police_action_on_vehicle_lost | ai_police_action::ZbavSeAutaSmrdi | game | yes |
| 506 | 0x004469e0 | police_board_reset | ai_police_nastenka::ZacatekSmeny | game | yes |
| 507 | 0x00446b00 | police_board_increment_counter | ai_police_nastenka::JaChcuCislo | game | yes |
| 508 | 0x00446b10 | police_board_find_group_by_officer | ai_police_nastenka::CoVlastneRobimPlukovniku | game | yes |
| 509 | 0x00446ba0 | police_board_find_group_by_session_id | ai_police_nastenka::MamCisloDejAkci | game | yes |
| 510 | 0x00446c00 | police_board_create_and_engage | ai_police_nastenka::MamProVasAkciHosi | game | yes |
| 511 | 0x004474a0 | police_board_end_pursuit | ai_police_nastenka::AkceDokoncenaPlukovniku | game | yes |
| 512 | 0x00447610 | police_board_invalidate_actor | ai_police_nastenka::ZinvalidujAktora | game | yes |
| 513 | 0x004477b0 | police_board_tick | ai_police_nastenka::Tick | game | yes |
| 514 | 0x00447820 | police_board_arrest_settle_is_zero | ai_police_nastenka::PlukovnikuMasVChladkuPlajeraFrafera | game | yes |
| 515 | 0x00447830 | police_board_raise_gun_escalation | ai_police_nastenka::PlukovnikuRadsiHoSejmemNebudemSeSrat | game | yes |
| 516 | 0x00447950 | police_board_raise_handcuffs_escalation | ai_police_nastenka::PlukovnikuRadsiHoZatknemNebudemSeSrat | game | yes |
| 517 | 0x00447a90 | police_board_disband_by_target | ai_police_nastenka::MamHoZmrdaUzHoNechte | game | yes |
| 518 | 0x00447b00 | police_board_clamp_arrest_settle_12s | ai_police_nastenka::PlukovnikuMamZmrdaPlayera | game | yes |
| 519 | 0x00447b10 | police_board_promote_handcuffs_escalation | ai_police_nastenka::PanoveZmenaZatkneteHoZmrda | game | yes |
| 520 | 0x00447bb0 | police_board_promote_gun_escalation | ai_police_nastenka::PanoveZmenaZabijteHoZmrda | game | yes |
| 521 | 0x00447c40 | police_board_update_sighting | ai_police_nastenka::PanoveKokotPremistujePrdel | game | yes |
| 522 | 0x00448150 | police_board_target_matches | ai_police_nastenka::PanoveViditeZmrdaNeboSteTupci | game | yes |
| 523 | 0x004481c0 | police_board_refresh_target_vehicle | ai_police_nastenka::PanoveVytahneteBlokyAZapisteSiZmrda | game | yes |
| 524 | 0x00448230 | police_board_has_recent_sighting | ai_police_nastenka::PanoveMateOciNaZmrdoviNeboCumitePoBabach | game | yes |
| 525 | 0x00448300 | police_board_has_group_for_target | ai_police_nastenka::PanoveJdeteNekdoPoZmrdovi | game | yes |
| 526 | 0x00448350 | police_board_broadcast_for_target | ai_police_nastenka::PanoveJaUzHoVarovalZmetka | game | yes |
| 527 | 0x004483b0 | police_board_is_busted_cutscene_active | ai_police_nastenka::PanoveHrajeteSiNaPoldy | game | yes |
| 528 | 0x004483c0 | police_board_set_busted_cutscene_active | ai_police_nastenka::MakamSefe | game | yes |
| 529 | 0x004483d0 | police_board_is_actor_in_pursuit | ai_police_nastenka::SemTrefenaLocklaKurva | game | yes |
| 530 | 0x00448470 | police_board_suspend_npcs | ai_police_nastenka::VseckyUbozakyStopni | game | yes |
| 531 | 0x00448550 | police_board_resume_npcs | ai_police_nastenka::VseckyUbozakyRozejdi | game | yes |
| 532 | 0x00448620 | police_board_has_active_group_for_target | ai_police_nastenka::HosiPrkynkujete | game | yes |
| 533 | 0x00448680 | police_board_set_taxi_passenger | ai_police_nastenka::TuMasZakaznika | game | yes |
| 534 | 0x00448690 | police_board_end_all_pursuits | ai_police_nastenka::KonecSmeny | game | yes |
| 535 | 0x004486f0 | police_board_release_all_group_vehicles | ai_police_nastenka::ZastavMotorizovaneJednotky | game | yes |
| 536 | 0x004487f0 | police_board_clear_anim_items | ai_police_nastenka::SrackyPryc | game | yes |
| 537 | 0x00448800 | ai_animitem_manager_clear | ai_animitem_manager::Clear | game | yes |
| 538 | 0x00448900 | ai_animitem_manager_init | ai_animitem_manager::Init | game | yes |
| 539 | 0x00448940 | i3d_cache_model_open | C_I3D_cache<9I3D_model>::Open | game | yes |
| 540 | 0x00448db0 | string_base_init |  | game | yes |
| 541 | 0x00448df0 | string_base_release |  | game | yes |
| 542 | 0x00448e00 | crt_operator_delete_thunk_00448e00 |  | library | no |
| 543 | 0x00448e10 | string_dtor | C_string::{dtor} | game | yes |
| 544 | 0x00448e30 | string_get_data | C_string::C_str_base::GetData | game | yes |
| 545 | 0x00448e40 | string_concat_cstr |  | game | yes |
| 546 | 0x00448fc0 | ascii_toupper |  | game | yes |
| 547 | 0x00448fe0 | string_format | C_fstring::{ctor} | game | yes |
| 548 | 0x004490b0 | police_action_vector_count |  | game | yes |
| 549 | 0x004490e0 | police_action_vector_insert_at |  | game | yes |
| 550 | 0x004493a0 | police_action_uninit_copy_range |  | game | yes |
| 551 | 0x004493e0 | police_action_uninit_fill_n |  | game | yes |
| 552 | 0x00449410 | i3d_cache_items_uninit_copy_range |  | game | yes |
| 553 | 0x00449450 | police_action_copy_assign_range |  | game | yes |
| 554 | 0x00449620 | police_action_copy_backward_range |  | game | yes |
| 555 | 0x00449800 | police_action_copy_ctor | ai_police_action::{ctor} | game | yes |
| 556 | 0x00449930 | i3d_cache_items_copy_construct_one |  | game | yes |
| 557 | 0x00449970 | police_action_assign | ai_police_action::operator= | game | yes |
| 558 | 0x00449b60 | i3d_cache_items_copy_assign_one |  | game | yes |
| 559 | 0x00449ba0 | crt_static_init_guard_00449ba0 |  | start-up | no |
| 560 | 0x00449bc0 | crt_atexit_register_00449bc0 |  | start-up | no |
| 561 | 0x00449bd0 | check_seg_has_index | check_seg::existIndex | game | yes |
| 562 | 0x00449c30 | check_seg_get_special_count | check_seg::NumSpecials | game | yes |
| 563 | 0x00449c40 | check_seg_get_type_and_data | check_seg::GetType | game | yes |
| 564 | 0x00449c60 | check_seg_get_special | check_seg::GetSpecial | game | yes |
| 565 | 0x00449c90 | check_seg_is_pos_in_any_special | check_seg::isInSpecial | game | yes |
| 566 | 0x00449d80 | check_seg_clusters_get_segment | check_seg_clusters::GetSegment | game | yes |
| 567 | 0x00449dc0 | check_seg_clusters_get_segment_count | check_seg_clusters::NumSegments | game | yes |
| 568 | 0x00449e00 | check_seg_clusters_add_segment | check_seg_clusters::AddSegment | game | yes |
| 569 | 0x0044a0f0 | check_seg_cluster_ctor | check_seg_cluster::{ctor} | game | yes |
| 570 | 0x0044a110 | check_seg_cluster_dtor | check_seg_cluster::{dtor} | game | yes |
| 571 | 0x0044a120 | folded_vector_ctor_at_0x04_0044a120 |  | game | yes |
| 572 | 0x0044a140 | check_seg_clusters_init | check_seg_clusters::Init | game | yes |
| 573 | 0x0044a200 | check_seg_clusters_clear | check_seg_clusters::Clear | game | yes |
| 574 | 0x0044a330 | check_seg_clusters_load | check_seg_clusters::Load | game | yes |
| 575 | 0x0044a620 | crt_static_init_guard_0044a620 |  | start-up | no |
| 576 | 0x0044a640 | crt_atexit_register_0044a640 |  | start-up | no |
| 577 | 0x0044a650 | actor_track_create |  | game | yes |
| 578 | 0x0044a670 | actor_shot_track_create |  | game | yes |
| 579 | 0x0044a690 | actor_shot_track_apply_key_effects |  | game | yes |
| 580 | 0x0044a780 | stub_retminus1_args4_0044a780 |  | empty | yes |
| 581 | 0x0044a790 | actor_track_apply_key_texture_anim |  | game | yes |
| 582 | 0x0044a860 | actor_track_apply_pose_at_clock |  | game | yes |
| 583 | 0x0044ad10 | actor_track_apply_pose_at_time |  | game | yes |
| 584 | 0x0044b250 | actor_track_get_pos_at_time |  | game | yes |
| 585 | 0x0044b470 | actor_track_get_rot_at_time |  | game | yes |
| 586 | 0x0044b5d0 | actor_global_list_static_init |  | start-up | yes |
| 587 | 0x0044b5e0 | actor_global_list_ctor |  | game | yes |
| 588 | 0x0044b600 | actor_global_list_register_atexit_dtor |  | start-up | yes |
| 589 | 0x0044b610 | actor_global_list_dtor |  | game | yes |
| 590 | 0x0044b650 | actor_posscoll_table_static_init |  | start-up | yes |
| 591 | 0x0044b660 | actor_posscoll_table_ctor |  | game | yes |
| 592 | 0x0044b680 | actor_posscoll_table_register_atexit_dtor |  | start-up | yes |
| 593 | 0x0044b690 | actor_posscoll_table_dtor |  | game | yes |
| 594 | 0x0044b6d0 | actor_ctor | C_actor::{ctor} | game | yes |
| 595 | 0x0044b720 | actor_scalar_deleting_dtor |  | game | yes |
| 596 | 0x0044b740 | actor_dtor | C_actor::{dtor} | game | yes |
| 597 | 0x0044b780 | actor_init | C_actor::Init | game | yes |
| 598 | 0x0044b810 | actor_internal_placement_reset | C_actor::InternalPlacementReset | game | yes |
| 599 | 0x0044b890 | actor_reset_placement | C_actor::ResetPlacement | game | yes |
| 600 | 0x0044b950 | actor_game_init | C_actor::GameInit | game | yes |
| 601 | 0x0044bd90 | actor_game_done | C_actor::GameDone | game | yes |
| 602 | 0x0044bea0 | actor_tick | C_actor::Tick | game | yes |
| 603 | 0x0044bf40 | actor_ref_save_get_size | C_actor::Actor_SaveGameGetSize | game | yes |
| 604 | 0x0044bfa0 | actor_ref_save_write | C_actor::Actor_SaveGameSave | game | yes |
| 605 | 0x0044c050 | actor_ref_save_resolve | C_actor::Actor_SaveGameLoad | game | yes |
| 606 | 0x0044c120 | actor_save_game_get_size | C_actor::SaveGameGetSize | game | yes |
| 607 | 0x0044c220 | actor_save_game_save | C_actor::SaveGameSave | game | yes |
| 608 | 0x0044c4b0 | actor_save_game_load | C_actor::SaveGameLoad | game | yes |
| 609 | 0x0044c730 | actor_save_game_load_guid | C_actor::SaveGameLoadGuid | game | yes |
| 610 | 0x0044c750 | actor_set_act_state | C_actor::SetActState | game | yes |
| 611 | 0x0044c820 | actor_rebirth | C_actor::Rebirth | game | yes |
| 612 | 0x0044c840 | actor_is_possible_coll_all | C_actor::IsPossibleCollAll | game | yes |
| 613 | 0x0044cf90 | stub_retfalse_args40_0044cf90 |  | empty | yes |
| 614 | 0x0044cfa0 | actor_get_bound_points_2d | C_actor::GetBoundPoints2D | game | yes |
| 615 | 0x0044d6d0 | actor_debustize_frame | C_actor::DebustizeFrame | game | yes |
| 616 | 0x0044d710 | actor_no_shadow_frame | C_actor::NoShadowFrame | game | yes |
| 617 | 0x0044d750 | actor_add_to_global_list | C_actor::AddActorToGlobal | game | yes |
| 618 | 0x0044d950 | actor_del_from_global_list | C_actor::DelActorFromGlobal | game | yes |
| 619 | 0x0044d9b0 | actor_is_in_global_list |  | game | yes |
| 620 | 0x0044d9e0 | actor_get_world_position | C_actor::GetWorldPos | game | yes |
| 621 | 0x0044da40 | actor_get_forward_normalized | C_actor::GetWorldDir | game | yes |
| 622 | 0x0044dbd0 | actor_add_frame_for_possible_coll | C_actor::AddFrameForPossibleColl | game | yes |
| 623 | 0x0044dde0 | actor_del_frame_for_possible_coll | C_actor::DelFrameForPossibleColl | game | yes |
| 624 | 0x0044de50 | rand_range | rnd | game | yes |
| 625 | 0x0044de70 | rand_float | rnd | game | yes |
| 626 | 0x0044de90 | vec2_signed_angle_diff | AngleTo2 | game | yes |
| 627 | 0x0044ded0 | vec3_rotate_around_y_xz_unit_in_place |  | game | yes |
| 628 | 0x0044e030 | vec3_rotate_around_y_in_place |  | game | yes |
| 629 | 0x0044e090 | compare_anim_index | compare_anim_index | game | yes |
| 630 | 0x0044e0b0 | anim_index_init | InitAnimIndex | game | yes |
| 631 | 0x0044e150 | anim_index_free | DoneAnimIndex | game | yes |
| 632 | 0x0044e160 | anim_index_of_id | GetAnimIndex | game | yes |
| 633 | 0x0044e1b0 | actor_post_hit_event |  | game | yes |
| 634 | 0x0044e300 | actor_post_collision_event |  | game | yes |
| 635 | 0x0044e440 | i3d_cache_sound_open | C_I3D_cache<9I3D_sound>::Open | game | yes |
| 636 | 0x0044e880 | i3d_cache_items_destroy_one |  | game | yes |
| 637 | 0x0044e8a0 | actor_get_actor_speed | C_actor::GetActorSpeed | game | yes |
| 638 | 0x0044e8c0 | i3d_cache_items_destroy_range |  | game | yes |
| 639 | 0x0044e8f0 | i3d_cache_items_uninit_fill_n |  | game | yes |
| 640 | 0x0044e920 | i3d_cache_items_fill_range |  | game | yes |
| 641 | 0x0044e970 | crt_static_init_guard_0044e970 |  | start-up | no |
| 642 | 0x0044e990 | crt_atexit_register_0044e990 |  | start-up | no |
| 643 | 0x0044e9a0 | actor_shot_ctor | C_actor_shot::{ctor} | game | yes |
| 644 | 0x0044e9c0 | actor_shot_scalar_deleting_dtor |  | game | yes |
| 645 | 0x0044e9e0 | actor_shot_dtor | C_actor_shot::{dtor} | game | yes |
| 646 | 0x0044e9f0 | actor_shot_init | C_actor_shot::Init | game | yes |
| 647 | 0x0044ea30 | actor_shot_update | C_actor_shot::Update | game | yes |
| 648 | 0x0044ed90 | actor_shot_game_init | C_actor_shot::GameInit | game | yes |
| 649 | 0x0044ee50 | actor_shot_game_done | C_actor_shot::GameDone | game | yes |
| 650 | 0x0044ee90 | actor_shot_set_weapon | C_actor_shot::SetWeapon | game | yes |
| 651 | 0x0044ef20 | crt_static_init_guard_0044ef20 |  | start-up | no |
| 652 | 0x0044ef40 | crt_atexit_register_0044ef40 |  | start-up | no |
| 653 | 0x0044ef50 | airplane_ctor | C_airplane::{ctor} | game | yes |
| 654 | 0x0044f0c0 | airplane_scalar_deleting_dtor |  | game | yes |
| 655 | 0x0044f0e0 | airplane_dtor | C_airplane::{dtor} | game | yes |
| 656 | 0x0044f140 | airplane_save_data | C_airplane::SaveData | game | yes |
| 657 | 0x0044f380 | airplane_load_data | C_airplane::LoadData | game | yes |
| 658 | 0x0044f600 | airplane_duplicate_from | C_airplane::DuplicateFrom | game | yes |
| 659 | 0x0044f6c0 | airplane_game_init | C_airplane::GameInit | game | yes |
| 660 | 0x004503c0 | airplane_game_done | C_airplane::GameDone | game | yes |
| 661 | 0x004504a0 | airplane_pick_next_web_node | C_airplane::NextNode | game | yes |
| 662 | 0x00450990 | airplane_fly_along_route | C_airplane::AI_fly | game | yes |
| 663 | 0x00451540 | airplane_spin_propellers | C_airplane::Vrtule | game | yes |
| 664 | 0x004516e0 | airplane_ai_tick | C_airplane::AI | game | yes |
| 665 | 0x00451990 | airplane_update | C_airplane::Update | game | yes |
| 666 | 0x00452000 | quat_multiply |  | game | yes |
| 667 | 0x004520e0 | airplane_start_ground_run | C_airplane::Start | game | yes |
| 668 | 0x004522c0 | airplane_begin_takeoff | C_airplane::Start2 | game | yes |
| 669 | 0x004522e0 | airplane_apply_propeller_visibility | C_airplane::InitVrtule | game | yes |
| 670 | 0x00452350 | airplane_hit | C_airplane::Hit | game | yes |
| 671 | 0x004525d0 | airplane_update_engine_particles | C_airplane::UpdateParticles | game | yes |
| 672 | 0x00452810 | airplane_get_engines_pos | C_airplane::GetEnginesPos | game | yes |
| 673 | 0x00452e70 | airplane_get_engine_local_offsets |  | game | yes |
| 674 | 0x00453090 | airplane_create_sounds | C_airplane::InitSounds | game | yes |
| 675 | 0x00453150 | airplane_destroy_sounds | C_airplane::ReleaseSounds | game | yes |
| 676 | 0x00453190 | airplane_is_destroyed | C_airplane::IsDestroyed | game | yes |
| 677 | 0x004531c0 | airplane_save_game_get_size | C_airplane::SaveGameGetSize | game | yes |
| 678 | 0x004531d0 | airplane_save_game_save | C_airplane::SaveGameSave | game | yes |
| 679 | 0x00453300 | airplane_save_game_load | C_airplane::SaveGameLoad | game | yes |
| 680 | 0x00453450 | airplane_play_sound | C_airplane::PlaySound | game | yes |
| 681 | 0x004534c0 | airplane_tick_sounds | C_airplane::TickSounds | game | yes |
| 682 | 0x004537c0 | airplane_on_act_state_changed | C_airplane::ChangeState | game | yes |
| 683 | 0x004538b0 | airplane_hud_damage_toggle | C_airplane::ShowDamageIndicator | game | yes |
| 684 | 0x00453900 | i3d_frame_build_scaled_rot_matrix |  | game | yes |
| 685 | 0x00453a10 | airplane_get_material_id | C_airplane::GetMaterialID | game | yes |
| 686 | 0x00453a20 | crt_static_init_guard_00453a20 |  | start-up | no |
| 687 | 0x00453a40 | crt_atexit_register_00453a40 |  | start-up | no |
| 688 | 0x00453a50 | chunk_read | C_chunk::Read | game | yes |
| 689 | 0x00453ad0 | bottle_ctor | C_bottle::{ctor} | game | yes |
| 690 | 0x00453b10 | bottle_scalar_deleting_dtor |  | game | yes |
| 691 | 0x00453b30 | bottle_dtor | C_bottle::{dtor} | game | yes |
| 692 | 0x00453b40 | bottle_init | C_bottle::Init | game | yes |
| 693 | 0x00453b70 | bottle_ai_tick | C_bottle::AI | game | yes |
| 694 | 0x00454840 | bottle_update | C_bottle::Update | game | yes |
| 695 | 0x00454920 | bottle_net_apply_remote_state | C_bottle::NetDirect | game | yes |
| 696 | 0x00455160 | bottle_game_init | C_bottle::GameInit | game | yes |
| 697 | 0x00455480 | vec3_div_scalar |  | game | yes |
| 698 | 0x004554b0 | bottle_game_done | C_bottle::GameDone | game | yes |
| 699 | 0x004554e0 | bottle_save_game_get_size | C_bottle::SaveGameGetSize | game | yes |
| 700 | 0x004554f0 | bottle_save_game_save | C_bottle::SaveGameSave | game | yes |
| 701 | 0x004555d0 | bottle_save_game_load | C_bottle::SaveGameLoad | game | yes |
| 702 | 0x00455710 | bottle_set_flight_impulse | C_bottle::AbsoluteImpulse | game | yes |
| 703 | 0x004558d0 | bottle_on_collision | C_bottle::Collision | game | yes |
| 704 | 0x00455bc0 | bottle_hit | C_bottle::Hit | game | yes |
| 705 | 0x00455eb0 | bottle_apply_net_event_msg |  | game | yes |
| 706 | 0x00456200 | bottle_post_state_net_event_msg |  | game | yes |
| 707 | 0x00456310 | bottle_post_collision_net_event_msg |  | game | yes |
| 708 | 0x00456460 | crt_static_init_guard_00456460 |  | start-up | no |
| 709 | 0x00456480 | crt_atexit_register_00456480 |  | start-up | no |
| 710 | 0x00456490 | thunk_box_static_init_gravity |  | start-up | no |
| 711 | 0x004564a0 | box_static_init_gravity |  | start-up | no |
| 712 | 0x004564c0 | box_wake_resting_bodies |  | game | no |
| 713 | 0x00456530 | box_add_impulse_at_point |  | game | no |
| 714 | 0x00456630 | box_get_contact_state_at_point |  | game | no |
| 715 | 0x00456720 | box_solve_impulse_vs_box |  | game | no |
| 716 | 0x00456b00 | box_solve_impulse_vs_car |  | game | no |
| 717 | 0x00456e60 | box_apply_impulse_pair_at_point |  | game | no |
| 718 | 0x00456fb0 | box_on_collision |  | game | no |
| 719 | 0x00457350 | box_hit |  | game | no |
| 720 | 0x00457540 | box_accumulate_forces |  | game | no |
| 721 | 0x00458000 | vec3_mul_componentwise |  | game | yes |
| 722 | 0x00458030 | matrix3_rotate_by_angular_velocity |  | game | yes |
| 723 | 0x004580a0 | matrix4_from_transposed_basis |  | game | yes |
| 724 | 0x00458130 | matrix3_orthonormalize |  | game | yes |
| 725 | 0x004585b0 | box_integrate_state |  | game | no |
| 726 | 0x00458830 | box_solve_impulse_vs_static |  | game | no |
| 727 | 0x00458a60 | box_contact_slot_acquire |  | game | no |
| 728 | 0x00458bc0 | box_contact_slot_release |  | game | no |
| 729 | 0x00458c30 | thunk_stub_noop_cdecl_00458c40 |  | jump stub | yes |
| 730 | 0x00458c40 | stub_noop_cdecl_00458c40 |  | empty | yes |
| 731 | 0x00458c50 | thunk_stub_noop_cdecl_00458c60 |  | jump stub | yes |
| 732 | 0x00458c60 | stub_noop_cdecl_00458c60 |  | empty | yes |
| 733 | 0x00458c70 | box_intersect_segment_side_faces |  | game | no |
| 734 | 0x004592f0 | obb_vs_obb_separating_axis_test |  | game | yes |
| 735 | 0x00459820 | box_generate_contacts_vs_box |  | game | no |
| 736 | 0x00459cf0 | vec3_equals |  | game | yes |
| 737 | 0x00459d30 | box_collect_contacts |  | game | no |
| 738 | 0x0045a8c0 | box_resolve_contacts |  | game | no |
| 739 | 0x0045ae00 | box_ctor |  | game | no |
| 740 | 0x0045ae80 | box_scalar_deleting_dtor |  | game | no |
| 741 | 0x0045aea0 | identity_thunk |  | game | yes |
| 742 | 0x0045aeb0 | box_init |  | game | no |
| 743 | 0x0045afb0 | box_recompute_dimensions_from_frame |  | game | no |
| 744 | 0x0045b300 | box_dtor |  | game | no |
| 745 | 0x0045b360 | box_build_dyn_collision_from_frame |  | game | no |
| 746 | 0x0045baf0 | box_game_init |  | game | no |
| 747 | 0x0045c0d0 | box_game_done |  | game | no |
| 748 | 0x0045c0f0 | box_save_data |  | game | no |
| 749 | 0x0045c150 | box_load_data |  | game | no |
| 750 | 0x0045c240 | box_ai_tick |  | game | no |
| 751 | 0x0045dcf0 | box_write_state_to_frame |  | game | no |
| 752 | 0x0045ddf0 | box_track_create |  | game | no |
| 753 | 0x0045de10 | box_track_record_key |  | game | no |
| 754 | 0x0045e1d0 | box_clamp_state_matrix |  | game | no |
| 755 | 0x0045e220 | box_post_state_net_event_msg |  | game | no |
| 756 | 0x0045e280 | box_apply_net_event_msg |  | game | no |
| 757 | 0x0045e5a0 | box_net_apply_remote_state |  | game | no |
| 758 | 0x0045f000 | i3d_frame_set_position |  | game | yes |
| 759 | 0x0045f040 | i3d_frame_set_orientation |  | game | yes |
| 760 | 0x0045f090 | i3d_frame_get_world_scale |  | game | yes |
| 761 | 0x0045f0f0 | stub_zero_vec3_out |  | game | yes |
| 762 | 0x0045f110 | stub_zero_quat_out |  | game | yes |
| 763 | 0x0045f130 | crt_static_init_guard_0045f130 |  | start-up | no |
| 764 | 0x0045f150 | crt_atexit_register_0045f150 |  | start-up | no |
| 765 | 0x0045f160 | box_new_ctor | C_box_new::{ctor} | game | no |
| 766 | 0x0045f180 | box_new_scalar_deleting_dtor |  | game | no |
| 767 | 0x0045f1a0 | box_new_dtor | C_box_new::{dtor} | game | no |
| 768 | 0x0045f1b0 | box_new_init | C_box_new::Init | game | no |
| 769 | 0x0045f2c0 | box_new_game_init | C_box_new::GameInit | game | no |
| 770 | 0x0045f390 | box_new_game_done | C_box_new::GameDone | game | no |
| 771 | 0x0045f3a0 | box_new_load_data | C_box_new::LoadData | game | no |
| 772 | 0x0045f720 | box_new_save_data | C_box_new::SaveData | game | no |
| 773 | 0x0045f890 | box_new_duplicate_from | C_box_new::DuplicateFrom | game | no |
| 774 | 0x0045f8f0 | box_new_on_collision | C_box_new::Collision | game | no |
| 775 | 0x0045f910 | box_new_hit | C_box_new::Hit | game | no |
| 776 | 0x0045f930 | crt_static_init_guard_0045f930 |  | start-up | no |
| 777 | 0x0045f950 | crt_atexit_register_0045f950 |  | start-up | no |
| 778 | 0x0045f960 | thunk_stub_noop_cdecl_0045f970 |  | jump stub | yes |
| 779 | 0x0045f970 | stub_noop_cdecl_0045f970 |  | empty | yes |
| 780 | 0x0045f980 | bridge_ctor | C_bridge::{ctor} | game | yes |
| 781 | 0x0045fa70 | bridge_scalar_deleting_dtor |  | game | yes |
| 782 | 0x0045fa90 | bridge_dtor | C_bridge::{dtor} | game | yes |
| 783 | 0x0045fae0 | bridge_init | C_bridge::Init | game | yes |
| 784 | 0x0045fc20 | bridge_ai | C_bridge::AI | game | yes |
| 785 | 0x004601b0 | bridge_update | C_bridge::Update | game | yes |
| 786 | 0x00461180 | stub_noop_args4_00461180 |  | empty | yes |
| 787 | 0x00461190 | bridge_game_init | C_bridge::GameInit | game | yes |
| 788 | 0x00462280 | bridge_game_done | C_bridge::GameDone | game | yes |
| 789 | 0x00462330 | stub_rettrue_args4_00462330 |  | empty | yes |
| 790 | 0x00462340 | bridge_load_data | C_bridge::LoadData | game | yes |
| 791 | 0x00462420 | stub_ret0_args0_00462420 |  | empty | yes |
| 792 | 0x00462430 | bridge_save_game_save | C_bridge::SaveGameSave | game | yes |
| 793 | 0x00462450 | bridge_shut_down | C_bridge::ShutDown | game | yes |
| 794 | 0x00462480 | bridge_collision | C_bridge::Collision | game | yes |
| 795 | 0x004624e0 | bridge_set_steamboat_figures |  | game | yes |
| 796 | 0x004626b0 | string_assign_cstr | C_str::operator= | game | yes |
| 797 | 0x00462730 | bridge_col_vector_insert_n |  | game | yes |
| 798 | 0x00462a60 | bridge_col_vector_copy |  | game | yes |
| 799 | 0x00462a90 | crt_static_init_guard_00462a90 |  | start-up | no |
| 800 | 0x00462ab0 | crt_atexit_register_00462ab0 |  | start-up | no |
| 801 | 0x00462ac0 | thunk_car_static_state_init |  | start-up | no |
| 802 | 0x00462ad0 | car_static_state_init |  | start-up | no |
| 803 | 0x00462af0 | car_ctor | C_car::{ctor} | game | no |
| 804 | 0x00462c20 | car_scalar_deleting_dtor |  | game | no |
| 805 | 0x00462c40 | car_dtor | C_car::{dtor} | game | no |
| 806 | 0x00462d30 | car_init | C_car::Init | game | no |
| 807 | 0x00463500 | car_seat_get_anim_placement | C_car::GetPlacementFromTCK | game | no |
| 808 | 0x00463630 | car_seat_get_attach_positions | C_car::GetPlacementFromTCK1 | game | no |
| 809 | 0x00463740 | car_seat_index_of_usable | C_car::GetUSindex | game | no |
| 810 | 0x004637a0 | car_load_materials | C_car::LoadMaterials | game | no |
| 811 | 0x00463a30 | car_load_particle_effects | C_car::LoadParticles | game | no |
| 812 | 0x00464430 | car_load_tyre_surfaces | C_car::LoadTyres | game | no |
| 813 | 0x00464720 | car_convert_tyre_surface | C_car::ConvertTyres | game | no |
| 814 | 0x004647c0 | car_set_owner | C_car::SetOwner | game | no |
| 815 | 0x00464bd0 | string_ctor_from_cstr |  | game | yes |
| 816 | 0x00464c50 | car_get_seat_property | C_car::GetSeatProperty | game | no |
| 817 | 0x00464ee0 | car_get_owner | C_car::GetOwner | game | no |
| 818 | 0x00464f40 | car_set_has_driver | C_car::SetDriver | game | no |
| 819 | 0x00464f50 | car_copy_carinit_from_actor | C_car::DuplicateFrom | game | no |
| 820 | 0x00464fa0 | car_save_data_chunk | C_car::SaveData | game | no |
| 821 | 0x00465090 | car_load_data_chunk | C_car::LoadData | game | no |
| 822 | 0x00465290 | car_load_model_level_tables | C_car::LoadLevelTables | game | no |
| 823 | 0x004656b0 | string_wildcard_match |  | game | yes |
| 824 | 0x00465760 | car_repair_position_on_ground | C_car::_RepairPosition | game | no |
| 825 | 0x00465a80 | car_set_is_traffic_car | C_car::SetTrafficCar | game | no |
| 826 | 0x00465a90 | car_get_model_level_count | C_car::GetLevelsCount | game | no |
| 827 | 0x00465ac0 | car_get_model_level | C_car::GetActualLevel | game | no |
| 828 | 0x00465ad0 | car_set_model_level | C_car::SetActualLevel | game | no |
| 829 | 0x00465bd0 | car_create_force_feedback_effects |  | game | no |
| 830 | 0x00465d30 | car_release_force_feedback_effects |  | game | no |
| 831 | 0x00465d90 | car_game_init | C_car::GameInit | game | no |
| 832 | 0x00466680 | car_game_done | C_car::GameDone | game | no |
| 833 | 0x00466840 | car_ai_tick | C_car::AI | game | no |
| 834 | 0x00466b80 | car_update | C_car::Update | game | no |
| 835 | 0x00468970 | car_recompute_velocity |  | game | no |
| 836 | 0x00468bc0 | car_explosion | C_car::CarExplosion | game | no |
| 837 | 0x004699c0 | car_deactivate | C_car::DeactivateCar | game | no |
| 838 | 0x00469ad0 | car_reset | C_car::Reset | game | no |
| 839 | 0x00469dd0 | car_reset_seats_and_routes | C_car::ResetCar | game | no |
| 840 | 0x00469fd0 | car_is_point_in_path_ahead | C_car::ChcesMeSejmout | game | no |
| 841 | 0x0046a230 | car_pack_light_state |  | game | no |
| 842 | 0x0046a270 | car_unpack_light_state |  | game | no |
| 843 | 0x0046a3b0 | car_set_shadow_receiver_frames | C_car::SetShadowsToMe | game | no |
| 844 | 0x0046a450 | car_set_transparency | C_car::SetTransparency | game | no |
| 845 | 0x0046a5b0 | car_get_surface_material_id | C_car::GetMaterialID | game | no |
| 846 | 0x0046a670 | car_hit | C_car::Hit | game | no |
| 847 | 0x0046b8a0 | car_detect_wheel | C_car::DetectWheel | game | no |
| 848 | 0x0046ba50 | car_is_possible_collision | C_car::IsPossibleColl | game | no |
| 849 | 0x0046c1b0 | car_on_collision_with_actor | C_car::Collision | game | no |
| 850 | 0x0046c360 | car_get_collision_info | C_car::Actor_Col_Info | game | no |
| 851 | 0x0046c6e0 | car_react_to_and_report_collision | C_car::Call_Collision | game | no |
| 852 | 0x0046c910 | car_react_to_collision | C_car::Call_Collision1 | game | no |
| 853 | 0x0046cbd0 | car_collision_filter_actor | C_car::Actor_Filter | game | no |
| 854 | 0x0046cc40 | car_on_collision_apply_damage | C_car::Was_Collision | game | no |
| 855 | 0x0046d520 | car_add_deform_scratch | C_car::Deform_Vehicle_Part | game | no |
| 856 | 0x0046d550 | car_clear_damage_decals | C_car::Vehicle_Repair | game | no |
| 857 | 0x0046d580 | car_break_glass | C_car::Break_Glass | game | no |
| 858 | 0x0046d620 | car_wake_up | C_car::Wake_Up | game | no |
| 859 | 0x0046d630 | car_on_body_surface_contact | C_car::Collision_Filter_Body | game | no |
| 860 | 0x0046e080 | car_collision_filter_wheel | C_car::Collision_Filter_Wheel | game | no |
| 861 | 0x0046e0c0 | car_prepare_wheel_dropout | C_car::Prepare_DropOut_Wheel | game | no |
| 862 | 0x0046e1b0 | car_prepare_body_part_dropout | C_car::Prepare_DropOut | game | no |
| 863 | 0x0046e300 | car_drop_out_part | C_car::Drop_Out | game | no |
| 864 | 0x0046e660 | car_pack_save_record | C_car::WriteSaveStruct | game | no |
| 865 | 0x0046f6f0 | car_unpack_save_record | C_car::ReadSaveStruct | game | no |
| 866 | 0x00470750 | car_get_inverse_model_matrix | C_car::GetInvModelMatrix | game | no |
| 867 | 0x004707c0 | car_get_condition_fraction | C_car::ShowCarEnergy | game | no |
| 868 | 0x00470880 | collision_earliest_contact_between_spheres | g_collision::TestSphereSphere | game | no |
| 869 | 0x004709f0 | car_get_ai_probe_point | C_car::GetAIPos | game | no |
| 870 | 0x00470a60 | car_set_enter_protect | C_car::SetEnterProtect | game | no |
| 871 | 0x00470c50 | car_set_enter_protect1 | C_car::SetEnterProtect1 | game | no |
| 872 | 0x00470c90 | car_get_wheel_coll | C_car::GetCarWheelColl | game | no |
| 873 | 0x00470ce0 | car_set_wheel_coll | C_car::SetCarWheelColl | game | no |
| 874 | 0x00470d30 | car_is_usable | C_car::IsCarUsable | game | no |
| 875 | 0x00470ea0 | car_get_navigation_corners | C_car::GetNavigationPoints | game | no |
| 876 | 0x00470f60 | car_on_act_state_changed | C_car::ChangeState | game | no |
| 877 | 0x00471090 | car_set_shadow_enabled | C_car::ShadowCarOn | game | no |
| 878 | 0x00471140 | car_get_actor_speed | C_car::GetActorSpeed | game | no |
| 879 | 0x00471160 | car_enable_sounds_for_scene | C_car::SoundsChange | game | no |
| 880 | 0x004711a0 | car_mark_parking_start_time | C_car::SetTimeParking | game | no |
| 881 | 0x004711c0 | car_get_parked_duration | C_car::GetTimeParking | game | no |
| 882 | 0x004711e0 | car_prepare_showroom_model | C_car::PrepareCarToShow | game | no |
| 883 | 0x00472d80 | car_is_seat_left | C_car::IsSeatLeft | game | no |
| 884 | 0x00472de0 | car_set_roof_visible | C_car::OdjebajTuStrechu | game | no |
| 885 | 0x00472ea0 | car_refresh_player_is_driver_flag | C_car::RefreshActivePlayer | game | no |
| 886 | 0x00472f00 | car_set_force_feedback_gains |  | game | no |
| 887 | 0x00472f40 | car_save_game_get_size | C_car::SaveGameGetSize | game | no |
| 888 | 0x00472f60 | car_save_game_save | C_car::SaveGameSave | game | no |
| 889 | 0x00473130 | car_save_game_load | C_car::SaveGameLoad | game | no |
| 890 | 0x00473380 | car_track_record_key |  | game | no |
| 891 | 0x00473590 | car_track_spawn_dropout_part |  | game | no |
| 892 | 0x00473750 | car_track_apply_pose_at_clock |  | game | no |
| 893 | 0x00473b20 | car_track_create |  | game | no |
| 894 | 0x00473b40 | car_track_apply_pose_at_time |  | game | no |
| 895 | 0x00473e40 | car_track_get_pos_at_time |  | game | no |
| 896 | 0x00473f90 | i3d_frame_match_deform_roof |  | game | yes |
| 897 | 0x004741d0 | car_carinit_vector_count |  | game | no |
| 898 | 0x00474200 | vec_count_stride_0x8 |  | game | yes |
| 899 | 0x00474220 | vec_count_stride_0x4 |  | game | yes |
| 900 | 0x00474240 | vec_count_stride_0x18 |  | game | yes |
| 901 | 0x00474270 | vector_erase_range_dwords |  | game | yes |
| 902 | 0x004742a0 | car_material_vector_insert_n |  | game | no |
| 903 | 0x00474590 | car_seat_vector_insert_n |  | game | no |
| 904 | 0x004748a0 | car_tyre_surface_vector_insert_n |  | game | no |
| 905 | 0x00474bd0 | stl_uninit_copy_stride_0x1c |  | library | no |
| 906 | 0x00474c10 | stl_fill_n_stride_0x18 |  | library | no |
| 907 | 0x00474c40 | car_carinit_vector_copy |  | game | no |
| 908 | 0x00474c80 | car_carinit_vector_copy_back |  | game | no |
| 909 | 0x00474cc0 | crt_static_init_guard_00474cc0 |  | start-up | no |
| 910 | 0x00474ce0 | crt_atexit_register_00474ce0 |  | start-up | no |
| 911 | 0x00474cf0 | car_extended_ctor | C_car_ex::{ctor} | game | no |
| 912 | 0x00474d90 | car_extended_scalar_deleting_dtor |  | game | no |
| 913 | 0x00474db0 | car_extended_dtor | C_car_ex::{dtor} | game | no |
| 914 | 0x00474e50 | car_extended_init | C_car_ex::Init | game | no |
| 915 | 0x00474e70 | car_extended_game_init | C_car_ex::GameInit | game | no |
| 916 | 0x00474f60 | car_extended_scan_frame_tags | C_car_ex::S_hlp$2074C_car_ex_cpp::cbEnumProp | game | no |
| 917 | 0x004758e0 | car_extended_game_done | C_car_ex::GameDone | game | no |
| 918 | 0x00475bc0 | car_extended_load_data_chunk | C_car_ex::LoadData | game | no |
| 919 | 0x00475be0 | car_extended_save_data_chunk | C_car_ex::SaveData | game | no |
| 920 | 0x00475c00 | car_extended_duplicate_from | C_car_ex::DuplicateFrom | game | no |
| 921 | 0x00475c10 | car_extended_add_carried_person | C_car_ex::DCAddPerson | game | no |
| 922 | 0x00475dd0 | car_extended_remove_carried_person | C_car_ex::DCDelPerson | game | no |
| 923 | 0x00475e40 | car_extended_update | C_car_ex::Update | game | no |
| 924 | 0x00476bb0 | car_extended_shake_part_vector_erase |  | game | no |
| 925 | 0x00476c00 | car_extended_shake_part_vector_insert_n | gif::vector<Q28C_car_ex6S_clap,8>::push_back | game | no |
| 926 | 0x00476f20 | car_extended_exhaust_part_vector_copy |  | game | no |
| 927 | 0x00476f50 | crt_static_init_guard_00476f50 |  | start-up | no |
| 928 | 0x00476f70 | crt_atexit_register_00476f70 |  | start-up | no |
| 929 | 0x00476f80 | cartridge_ctor |  | game | yes |
| 930 | 0x00476fb0 | cartridge_scalar_deleting_dtor |  | game | yes |
| 931 | 0x00476fd0 | cartridge_dtor |  | game | yes |
| 932 | 0x00476fe0 | cartridge_ai_tick |  | game | yes |
| 933 | 0x004771f0 | thunk_bottle_update |  | jump stub | yes |
| 934 | 0x00477200 | cartridge_game_init |  | game | yes |
| 935 | 0x00477260 | cartridge_game_done |  | game | yes |
| 936 | 0x004772e0 | cartridge_set_shotgun_shell |  | game | yes |
| 937 | 0x00477300 | crt_static_init_guard_00477300 |  | start-up | no |
| 938 | 0x00477320 | crt_atexit_register_00477320 |  | start-up | no |
| 939 | 0x00477330 | clock_ctor | C_clock::{ctor} | game | yes |
| 940 | 0x00477350 | clock_scalar_deleting_dtor | C_clock::{dtor} | game | yes |
| 941 | 0x00477370 | clock_dtor | C_clock::{dtor} | game | yes |
| 942 | 0x00477380 | clock_init | C_clock::Init | game | yes |
| 943 | 0x004773f0 | thunk_stub_noop_args4_00461180 |  | jump stub | yes |
| 944 | 0x00477400 | clock_game_init | C_clock::GameInit | game | yes |
| 945 | 0x00477540 | clock_game_done | C_clock::GameDone | game | yes |
| 946 | 0x00477550 | clock_ai_tick | C_clock::AI | game | yes |
| 947 | 0x004776c0 | crt_static_init_guard_004776c0 |  | start-up | no |
| 948 | 0x004776e0 | crt_atexit_register_004776e0 |  | start-up | no |
| 949 | 0x004776f0 | stub_noop_args4_004776f0 |  | empty | yes |
| 950 | 0x00477700 | stub_ret0_args0_00477700 |  | empty | yes |
| 951 | 0x00477710 | stub_rettrue_args4_00477710 |  | empty | yes |
| 952 | 0x00477720 | thunk_crash_obj_disable_frame_colls |  | jump stub | no |
| 953 | 0x00477730 | crash_obj_disable_frame_colls |  | game | no |
| 954 | 0x004777d0 | crash_obj_create_crash_actors | CreateCrashActors | game | no |
| 955 | 0x00477d50 | crash_obj_create_actor | S_hlp$2136C_crash_obj_cpp::CreateActor | game | no |
| 956 | 0x00478290 | crash_obj_create_from_model | CreateCrashModel | game | no |
| 957 | 0x00478580 | crash_obj_parse_model_swap_tag | DoChange | game | no |
| 958 | 0x004786c0 | crash_obj_ctor | C_crash_obj::{ctor} | game | no |
| 959 | 0x00478730 | crash_obj_scalar_deleting_dtor |  | game | no |
| 960 | 0x00478750 | crash_obj_dtor | C_crash_obj::{dtor} | game | no |
| 961 | 0x00478760 | crash_obj_ai | C_crash_obj::AI | game | no |
| 962 | 0x00478c10 | crash_obj_save_game_get_size | C_crash_obj::SaveGameGetSize | game | yes |
| 963 | 0x00478c20 | crash_obj_save_game_save | C_crash_obj::SaveGameSave | game | no |
| 964 | 0x00478c40 | crash_obj_save_game_load | C_crash_obj::SaveGameLoad | game | no |
| 965 | 0x00478c60 | crash_obj_init | C_crash_obj::Init | game | no |
| 966 | 0x00478f90 | crash_obj_game_init | C_crash_obj::GameInit | game | no |
| 967 | 0x00478fa0 | crash_obj_game_done | C_crash_obj::GameDone | game | no |
| 968 | 0x00478ff0 | crash_obj_on_collision | C_crash_obj::Collision | game | no |
| 969 | 0x00479120 | crash_obj_hit | C_crash_obj::Hit | game | no |
| 970 | 0x00479200 | crash_obj_set_model_file_name | C_crash_obj::SetModelFileName | game | no |
| 971 | 0x00479270 | crash_obj_destroy_outermost | C_crash_obj::DestroyOuterMostCrashObject | game | no |
| 972 | 0x00479370 | crt_static_init_guard_00479370 |  | start-up | no |
| 973 | 0x00479390 | crt_atexit_register_00479390 |  | start-up | no |
| 974 | 0x004793a0 | crash_obj_get_material_id | C_crash_obj::GetMaterialID | game | no |
| 975 | 0x004793b0 | detector_ctor | C_detector::{ctor} | game | yes |
| 976 | 0x00479440 | detector_scalar_deleting_dtor |  | game | yes |
| 977 | 0x00479460 | detector_dtor | C_detector::{dtor} | game | yes |
| 978 | 0x004794c0 | detector_init | C_detector::Init | game | yes |
| 979 | 0x004794f0 | detector_duplicate_from | C_detector::DuplicateFrom | game | yes |
| 980 | 0x00479530 | detector_game_init | C_detector::GameInit | game | yes |
| 981 | 0x004795b0 | detector_game_done | C_detector::GameDone | game | yes |
| 982 | 0x004795f0 | detector_save_data | C_detector::SaveData | game | yes |
| 983 | 0x00479650 | detector_load_data | C_detector::LoadData | game | yes |
| 984 | 0x00479740 | detector_save_game_get_size | C_detector::SaveGameGetSize | game | yes |
| 985 | 0x00479760 | detector_save_game_save | C_detector::SaveGameSave | game | yes |
| 986 | 0x004797d0 | detector_save_game_load | C_detector::SaveGameLoad | game | yes |
| 987 | 0x004798a0 | detector_ai | C_detector::AI | game | yes |
| 988 | 0x004798e0 | detector_update | C_detector::Update | game | yes |
| 989 | 0x00479b50 | detector_hit | C_detector::Hit | game | yes |
| 990 | 0x00479be0 | detector_create_colls | C_detector::CreateColls | game | yes |
| 991 | 0x0047a150 | detector_count_dynb_frames | C_detector::S_hlp$2205C_detector_cpp::cbDummyCount | game | yes |
| 992 | 0x0047a1a0 | detector_create_dynb_coll | C_detector::S_hlp$2205C_detector_cpp::cbDummyCreate | game | yes |
| 993 | 0x0047a610 | detector_erase_colls | C_detector::EraseColls | game | yes |
| 994 | 0x0047a6b0 | detector_create_using_object | C_detector::CreateUO | game | yes |
| 995 | 0x0047a790 | detector_use | C_detector::UseDetector | game | yes |
| 996 | 0x0047a810 | detector_program_decode_params | C_detector::DecodeParams | game | yes |
| 997 | 0x0047a820 | detector_program_decode_instruction | C_detector::DecodeInstruction | game | yes |
| 998 | 0x0047a830 | detector_program_decompile_command | C_detector::DecompileCommand | game | yes |
| 999 | 0x0047a840 | detector_program_process | C_detector::Process | game | yes |
| 1000 | 0x0047aae0 | crt_static_init_guard_0047aae0 |  | start-up | no |
| 1001 | 0x0047ab00 | crt_atexit_register_0047ab00 |  | start-up | no |
| 1002 | 0x0047ab10 | program_base_thunk_detector_scalar_deleting_dtor | @128@__dt__10C_detectorFv | game | yes |
| 1003 | 0x0047ab20 | program_base_thunk_detector_save_game_get_size | C_detector::@128@SaveGameGetSize | game | yes |
| 1004 | 0x0047ab30 | program_base_thunk_detector_save_game_save | C_detector::@128@SaveGameSave | game | yes |
| 1005 | 0x0047ab40 | program_base_thunk_detector_save_game_load | C_detector::@128@SaveGameLoad | game | yes |
| 1006 | 0x0047ab50 | detector_get_program | C_detector::GetProgram | game | yes |
| 1007 | 0x0047ab60 | dog_ctor | C_dog::{ctor} | game | yes |
| 1008 | 0x0047ad60 | dog_scalar_deleting_dtor |  | game | yes |
| 1009 | 0x0047ad80 | dog_dtor | C_dog::{dtor} | game | yes |
| 1010 | 0x0047ae00 | dog_save_data | C_dog::SaveData | game | yes |
| 1011 | 0x0047af40 | dog_load_data | C_dog::LoadData | game | yes |
| 1012 | 0x0047b160 | dog_duplicate_from | C_dog::DuplicateFrom | game | yes |
| 1013 | 0x0047b1c0 | dog_game_init | C_dog::GameInit | game | yes |
| 1014 | 0x0047b680 | dog_load_tracks | C_dog::LoadTCK | game | yes |
| 1015 | 0x0047b6a0 | dog_game_done | C_dog::GameDone | game | yes |
| 1016 | 0x0047b800 | dog_spawn_severed_head | C_dog::LoseHead | game | yes |
| 1017 | 0x0047bdd0 | dog_hit | C_dog::Hit | game | yes |
| 1018 | 0x0047c190 | dog_death | C_dog::Death | game | yes |
| 1019 | 0x0047c210 | dog_ai | C_dog::AI | game | yes |
| 1020 | 0x0047c990 | dog_follow_path | C_dog::SolvePath | game | yes |
| 1021 | 0x0047d0e0 | dog_move_toward_target | C_dog::AI_walk_run | game | yes |
| 1022 | 0x0047d450 | dog_turn_toward_target | C_dog::AI_turn | game | yes |
| 1023 | 0x0047d7f0 | dog_enter_state | C_dog::ChooseAction | game | yes |
| 1024 | 0x0047dba0 | dog_update | C_dog::Update | game | yes |
| 1025 | 0x0047e0e0 | dog_apply_pending_anim | C_dog::SetAnim | game | yes |
| 1026 | 0x0047e1e0 | dog_test_move_collision | C_dog::TestCollision | game | yes |
| 1027 | 0x0047e480 | dog_choose_next_web_node | C_dog::ChooseNextCheckPoint | game | yes |
| 1028 | 0x0047e740 | dog_is_segment_blocked | C_dog::IsBlocked | game | yes |
| 1029 | 0x0047e7f0 | dog_snap_to_ground | C_dog::ground | game | yes |
| 1030 | 0x0047e900 | dog_frame_notify_callback | dog_notify_callback | game | yes |
| 1031 | 0x0047eaf0 | dog_place_bloody_paw_print | C_dog::BloodStep | game | yes |
| 1032 | 0x0047eda0 | dog_create_all_sounds | C_dog::InitSounds | game | yes |
| 1033 | 0x0047ee10 | dog_create_sound_slot | C_dog::InitSound | game | yes |
| 1034 | 0x0047eeb0 | dog_release_all_sounds | C_dog::ReleaseSounds | game | yes |
| 1035 | 0x0047eee0 | dog_get_sound | C_dog::GetSound | game | yes |
| 1036 | 0x0047ef20 | dog_stop_sound | C_dog::StopSound | game | yes |
| 1037 | 0x0047ef40 | dog_return_to_patrol | C_dog::ReturnFromAttackAI | game | yes |
| 1038 | 0x0047efb0 | dog_acquire_player_target | C_dog::TestEnemy | game | yes |
| 1039 | 0x0047f290 | dog_replan_path | C_dog::UnblockPath | game | yes |
| 1040 | 0x0047f3a0 | dog_set_destination_and_plan | C_dog::UpdatePath | game | yes |
| 1041 | 0x0047f490 | dog_save_game_get_size | C_dog::SaveGameGetSize | game | yes |
| 1042 | 0x0047f4a0 | dog_save_game_save | C_dog::SaveGameSave | game | yes |
| 1043 | 0x0047f680 | dog_save_game_load | C_dog::SaveGameLoad | game | yes |
| 1044 | 0x0047f950 | dog_on_collision | C_dog::Collision | game | yes |
| 1045 | 0x0047f9e0 | dog_arm_bloody_paw_prints | C_dog::cbCollTester | game | yes |
| 1046 | 0x0047fa10 | i3d_cache_anim_create | C_I3D_cache<17I3D_animation_set>::Create | game | yes |
| 1047 | 0x0047fe40 | i3d_open_notify_forward_cb |  | game | yes |
| 1048 | 0x0047fe60 | i3d_cache_items_insert_one |  | game | yes |
| 1049 | 0x0047ffe0 | i3d_cache_items_copy_range |  | game | yes |
| 1050 | 0x00480040 | i3d_cache_items_copy_backward_range |  | game | yes |
| 1051 | 0x004800a0 | i3d_cache_items_scalar_deleting_dtor |  | game | yes |
| 1052 | 0x004800c0 | crt_static_init_guard_004800c0 |  | start-up | no |
| 1053 | 0x004800e0 | crt_atexit_register_004800e0 |  | start-up | no |
| 1054 | 0x004800f0 | door_ctor | C_door::{ctor} | game | yes |
| 1055 | 0x004801d0 | door_scalar_deleting_dtor |  | game | yes |
| 1056 | 0x004801f0 | door_dtor | C_door::{dtor} | game | yes |
| 1057 | 0x00480200 | door_duplicate_from | C_door::DuplicateFrom | game | yes |
| 1058 | 0x004802c0 | door_hit | C_door::Hit | game | yes |
| 1059 | 0x00480450 | door_set_state | C_door::SetState | game | yes |
| 1060 | 0x00480880 | door_ai | C_door::AI | game | yes |
| 1061 | 0x00480d50 | door_net_direct | C_door::NetDirect | game | yes |
| 1062 | 0x00480d70 | door_game_init | C_door::GameInit | game | yes |
| 1063 | 0x00481c20 | door_game_done | C_door::GameDone | game | yes |
| 1064 | 0x00481c90 | door_enable_using_object | C_door::EnableUsingObject | game | yes |
| 1065 | 0x00481d10 | door_save_data | C_door::SaveData | game | yes |
| 1066 | 0x00481ef0 | door_load_data | C_door::LoadData | game | yes |
| 1067 | 0x004823b0 | door_save_game_get_size | C_door::SaveGameGetSize | game | yes |
| 1068 | 0x004823c0 | door_save_game_save | C_door::SaveGameSave | game | yes |
| 1069 | 0x00482420 | door_save_game_load | C_door::SaveGameLoad | game | yes |
| 1070 | 0x00482690 | stub_retfalse_args24_00482690 |  | empty | yes |
| 1071 | 0x004826a0 | door_set_open_angle | C_door::SetOpenAngle | game | yes |
| 1072 | 0x00482940 | door_get_bound_points_2d | C_door::GetBoundPoints2D | game | yes |
| 1073 | 0x00482b50 | door_apply_net_event_msg |  | game | yes |
| 1074 | 0x00482b80 | door_on_act_state_change | C_door::ChangeState | game | yes |
| 1075 | 0x00482ba0 | i3d_copy_bound_volume |  | game | yes |
| 1076 | 0x00482bd0 | crt_static_init_guard_00482bd0 |  | start-up | no |
| 1077 | 0x00482bf0 | crt_atexit_register_00482bf0 |  | start-up | no |
| 1078 | 0x00482c00 | driver_ctor | C_driver::{ctor} | game | no |
| 1079 | 0x00482d50 | driver_dtor | C_driver::{dtor} | game | no |
| 1080 | 0x00482de0 | driver_compute_radius | C_driver::ComputeRadius | game | no |
| 1081 | 0x00482ff0 | driver_reset | C_driver::Reset | game | no |
| 1082 | 0x004831c0 | driver_set_car | C_driver::SetCar | game | no |
| 1083 | 0x00483360 | driver_tick | C_driver::Tick | game | no |
| 1084 | 0x00485ec0 | driver_fill_start_values | C_driver::FillStartValues | game | no |
| 1085 | 0x004861a0 | driver_optimize_next_checkpoints | C_driver::OptimizeNextCheckpoints | game | no |
| 1086 | 0x004863f0 | driver_advance_checkpoint | C_driver::NevimJakToNazvat | game | no |
| 1087 | 0x00486760 | driver_compute_brake_onset | C_driver::TakNaCemToUbrzdim | game | no |
| 1088 | 0x00486830 | driver_last_route_in_brake_path_tol | C_driver::LastRouteInBrakePathPlusToleranciaLaskaASvoboda | game | no |
| 1089 | 0x004869e0 | driver_ramp_brake_distance | C_driver::MinSOld | game | no |
| 1090 | 0x00486a60 | driver_last_route_in_brake_path | C_driver::LastRouteInBrakePath | game | no |
| 1091 | 0x00486b80 | driver_compute_corner_speed_limit | C_driver::MinV | game | no |
| 1092 | 0x00486d70 | driver_path_correction | C_driver::PathCorrection | game | no |
| 1093 | 0x004873d0 | driver_lane_change_and_park | C_driver::PrejezdZPruhuDoPruhuAParkovani | game | no |
| 1094 | 0x00487a70 | driver_predictive_sphere_lane_cross | C_driver::PredvidaciKoulePripPrejezduMeziPruhy | game | no |
| 1095 | 0x00487f40 | driver_predict_collision | C_driver::PredvidaciKolize | game | no |
| 1096 | 0x00488e20 | driver_reduce_speed_in_corner | C_driver::SnizRychlostVzatacce | game | no |
| 1097 | 0x004891e0 | driver_compute_brake_pedal | C_driver::UtekloPraseZase | game | no |
| 1098 | 0x004893e0 | driver_turn | C_driver::Zatoc | game | no |
| 1099 | 0x00489950 | driver_do_lights | C_driver::DoLights | game | no |
| 1100 | 0x00489c00 | driver_do_sounds | C_driver::DoSounds | game | no |
| 1101 | 0x00489cc0 | std_vector70_size |  | library | no |
| 1102 | 0x00489cf0 | std_vector70_insert_n |  | library | no |
| 1103 | 0x0048a010 | std_vector70_uninit_copy |  | library | no |
| 1104 | 0x0048a050 | std_vector70_uninit_fill_n |  | library | no |
| 1105 | 0x0048a080 | std_vector70_construct |  | library | no |
| 1106 | 0x0048a0a0 | crt_static_init_guard_0048a0a0 |  | start-up | no |
| 1107 | 0x0048a0c0 | crt_atexit_register_0048a0c0 |  | start-up | no |
| 1108 | 0x0048a0d0 | drop_in_weapon_ctor | C_drop_in_weapon::{ctor} | game | yes |
| 1109 | 0x0048a140 | drop_in_weapon_scalar_deleting_dtor |  | game | yes |
| 1110 | 0x0048a160 | drop_in_weapon_dtor | C_drop_in_weapon::{dtor} | game | yes |
| 1111 | 0x0048a170 | drop_in_weapon_update | C_drop_in_weapon::Update | game | yes |
| 1112 | 0x0048a1d0 | drop_in_weapon_on_act_state_changed | C_drop_in_weapon::ChangeState | game | yes |
| 1113 | 0x0048a360 | drop_in_weapon_game_init | C_drop_in_weapon::GameInit | game | yes |
| 1114 | 0x0048a440 | drop_in_weapon_game_done | C_drop_in_weapon::GameDone | game | yes |
| 1115 | 0x0048a4f0 | stub_retfalse_args32_0048a4f0 |  | empty | yes |
| 1116 | 0x0048a500 | crt_static_init_guard_0048a500 |  | start-up | no |
| 1117 | 0x0048a520 | crt_atexit_register_0048a520 |  | start-up | no |
| 1118 | 0x0048a530 | dropout_ctor | C_DropOut::{ctor} | game | yes |
| 1119 | 0x0048a5d0 | dropout_scalar_deleting_dtor | C_DropOut::{dtor} | game | yes |
| 1120 | 0x0048a5f0 | dropout_dtor | C_DropOut::{dtor} | game | yes |
| 1121 | 0x0048a630 | dropout_init | C_DropOut::Init | game | yes |
| 1122 | 0x0048a810 | dropout_game_init | C_DropOut::GameInit | game | yes |
| 1123 | 0x0048a830 | dropout_game_done | C_DropOut::GameDone | game | yes |
| 1124 | 0x0048a880 | dropout_ai_tick | C_DropOut::AI | game | yes |
| 1125 | 0x0048a8a0 | dropout_update | C_DropOut::Update | game | yes |
| 1126 | 0x0048a8c0 | dropout_on_act_state_changed | C_DropOut::ChangeState | game | yes |
| 1127 | 0x0048aa30 | dropout_init_wheel | C_DropOut::InitWheel | game | no |
| 1128 | 0x0048aa40 | dropout_init_box | C_DropOut::InitBox | game | yes |
| 1129 | 0x0048aa60 | dropout_on_collision | C_DropOut::Collision | game | yes |
| 1130 | 0x0048aaa0 | dropout_hit | C_DropOut::Hit | game | yes |
| 1131 | 0x0048aaf0 | folded_track_apply_rigid_pose_at_clock |  | game | yes |
| 1132 | 0x0048ada0 | dropout_track_create |  | game | yes |
| 1133 | 0x0048adc0 | dropout_track_record_key |  | game | yes |
| 1134 | 0x0048af00 | crt_static_init_guard_0048af00 |  | start-up | no |
| 1135 | 0x0048af20 | crt_atexit_register_0048af20 |  | start-up | no |
| 1136 | 0x0048af30 | grenade_ctor | C_grenade::{ctor} | game | yes |
| 1137 | 0x0048af60 | grenade_scalar_deleting_dtor |  | game | yes |
| 1138 | 0x0048af80 | grenade_dtor | C_grenade::{dtor} | game | yes |
| 1139 | 0x0048af90 | bottle_subclass_init_require_frame | C_grenade::Init | game | yes |
| 1140 | 0x0048afb0 | grenade_ai_tick | C_grenade::AI | game | yes |
| 1141 | 0x0048b310 | grenade_game_init | C_grenade::GameInit | game | yes |
| 1142 | 0x0048b340 | grenade_game_done | C_grenade::GameDone | game | yes |
| 1143 | 0x0048b360 | grenade_save_game_get_size | C_grenade::SaveGameGetSize | game | yes |
| 1144 | 0x0048b370 | grenade_save_game_save | C_grenade::SaveGameSave | game | yes |
| 1145 | 0x0048b400 | grenade_save_game_load | C_grenade::SaveGameLoad | game | yes |
| 1146 | 0x0048b490 | grenade_on_collision | C_grenade::Collision | game | yes |
| 1147 | 0x0048b4c0 | grenade_hit | C_grenade::Hit | game | yes |
| 1148 | 0x0048b510 | grenade_apply_net_event_msg |  | game | yes |
| 1149 | 0x0048b590 | grenade_net_apply_remote_state | C_grenade::NetDirect | game | yes |
| 1150 | 0x0048b5b0 | crt_static_init_guard_0048b5b0 |  | start-up | no |
| 1151 | 0x0048b5d0 | crt_atexit_register_0048b5d0 |  | start-up | no |
| 1152 | 0x0048b5e0 | human_track_create |  | game | yes |
| 1153 | 0x0048b600 | human_track_record_key |  | game | yes |
| 1154 | 0x0048bad0 | human_track_apply_key_anim |  | game | yes |
| 1155 | 0x0048bd30 | human_track_apply_pose_at_clock |  | game | yes |
| 1156 | 0x0048c320 | human_track_apply_pose_at_time |  | game | yes |
| 1157 | 0x0048cb40 | human_track_dump_keys |  | game | yes |
| 1158 | 0x0048cc20 | human_track_get_pos_at_time |  | game | yes |
| 1159 | 0x0048d0d0 | human_track_get_rot_at_time |  | game | yes |
| 1160 | 0x0048d590 | human_notify_callback | human_notify_callback | game | yes |
| 1161 | 0x0048e7d0 | ai_loc_init | ai_loc::Init | game | yes |
| 1162 | 0x0048e810 | ai_loc_update | ai_loc::Update | game | yes |
| 1163 | 0x0048eb50 | ai_loc_add_or_refresh_seg_stat | ai_loc::AddSegment | game | yes |
| 1164 | 0x0048edb0 | ai_loc_prune_stale_seg_stats | ai_loc::SegListUpdate | game | yes |
| 1165 | 0x0048ee60 | ai_blob_log_add_blob | ai_blob_log::Blob | game | yes |
| 1166 | 0x0048f2c0 | ai_blob_log_get_blob | ai_blob_log::GetBlob | game | yes |
| 1167 | 0x0048f310 | ai_blob_log_clear | ai_blob_log::Clear | game | yes |
| 1168 | 0x0048f330 | human_ground_height_offset | _get_delta_y_ | game | yes |
| 1169 | 0x0048f3b0 | human_ground_height_offset_static | _get_delta_nodyn_y_ | game | yes |
| 1170 | 0x0048f430 | human_ctor | C_human::{ctor} | game | yes |
| 1171 | 0x0048f650 | human_scalar_deleting_dtor |  | game | yes |
| 1172 | 0x0048f670 | human_dtor | C_human::{dtor} | game | yes |
| 1173 | 0x0048f790 | inventory_dtor |  | game | yes |
| 1174 | 0x0048f7b0 | vector_dispose_at_0x24 |  | game | yes |
| 1175 | 0x0048f7d0 | human_init | C_human::Init | game | yes |
| 1176 | 0x0048f880 | human_duplicate_from | C_human::DuplicateFrom | game | yes |
| 1177 | 0x0048f8b0 | human_save_data | C_human::SaveData | game | yes |
| 1178 | 0x0048f950 | human_load_data | C_human::LoadData | game | yes |
| 1179 | 0x0048fbd0 | human_load_stats_block_scaled | _ReadOldCharStruct | game | yes |
| 1180 | 0x0048fd30 | human_load_stats_block_plain | _ReadOldCharStructVer4 | game | yes |
| 1181 | 0x0048fe50 | human_save_game_get_size | C_human::SaveGameGetSize | game | yes |
| 1182 | 0x0048fe90 | human_save_game_save | C_human::SaveGameSave | game | yes |
| 1183 | 0x004901e0 | human_save_game_load | C_human::SaveGameLoad | game | yes |
| 1184 | 0x00490a20 | human_death | C_human::Death | game | yes |
| 1185 | 0x00490b10 | human_extern_ai_update | C_human::Extern_AI_Update | game | yes |
| 1186 | 0x00490b50 | human_sounds_change | C_human::SoundsChange | game | yes |
| 1187 | 0x00490bf0 | human_ai | C_human::AI | game | yes |
| 1188 | 0x00491b50 | human_intern_use_car | C_human::Intern_UseCar | game | yes |
| 1189 | 0x00492000 | human_intern_use_railway | C_human::Intern_UseRailway | game | yes |
| 1190 | 0x00492620 | human_intern_use_car_truck | C_human::_intern_UseCarTruck | game | yes |
| 1191 | 0x004929a0 | human_throw_from_car_truck | C_human::ThrowFromCarTruck | game | yes |
| 1192 | 0x00492ff0 | human_update | C_human::Update | game | yes |
| 1193 | 0x00494150 | human_change_carried_body_anim | C_human::ChangeDeadAnim | game | yes |
| 1194 | 0x004942c0 | human_animation_evaluate_and_dispatch | C_human::PersonAnim | game | yes |
| 1195 | 0x00494c40 | human_skip_anim_to_notify | C_human::ShiftAnimation | game | yes |
| 1196 | 0x00494d60 | human_change_state | C_human::ChangeState | game | yes |
| 1197 | 0x00495040 | human_game_init | C_human::GameInit | game | yes |
| 1198 | 0x00495c30 | human_game_done | C_human::GameDone | game | yes |
| 1199 | 0x00496110 | human_create_dyn_colls | C_human::CreateDynColls | game | yes |
| 1200 | 0x00496340 | human_erase_dyn_colls | C_human::EraseDynColls | game | yes |
| 1201 | 0x004963d0 | human_deactivate_colls | C_human::DeactivateColls | game | yes |
| 1202 | 0x00496430 | human_activate_colls | C_human::ActivateColls | game | yes |
| 1203 | 0x004964b0 | human_update_dyn_coll | C_human::UpdateDynColl | game | yes |
| 1204 | 0x00496710 | human_hit | C_human::Hit | game | yes |
| 1205 | 0x00498740 | game_item_ctor |  | game | yes |
| 1206 | 0x00498760 | human_hit_in_car | C_human::HitInCar | game | yes |
| 1207 | 0x00498970 | inventory_reset |  | game | yes |
| 1208 | 0x00498a00 | human_collision | C_human::Collision | game | yes |
| 1209 | 0x004991c0 | human_is_possible_coll | C_human::IsPossibleColl | game | yes |
| 1210 | 0x00499380 | human_track_queue_anim_event |  | game | yes |
| 1211 | 0x00499440 | human_pose_interpolate | C_human::PoseInterpolate | game | yes |
| 1212 | 0x00499b90 | human_pose_set_pose_normal | C_human::PoseSetPoseNormal | game | yes |
| 1213 | 0x0049a400 | human_pose_set_pose_aimed | C_human::PoseSetPoseAimed | game | yes |
| 1214 | 0x0049aac0 | human_pose_null_rotate | C_human::PoseNullRotate | game | yes |
| 1215 | 0x0049ab50 | human_pose_validate | C_human::PoseValidate | game | yes |
| 1216 | 0x0049ab90 | human_get_anim_id_for_death | C_human::GetAnimIDForDeath | game | yes |
| 1217 | 0x0049ac70 | human_movement | C_human::Movement | game | yes |
| 1218 | 0x0049bbc0 | human_movement_intern | C_human::MovementIntern | game | yes |
| 1219 | 0x0049d0c0 | human_test_move_coll | C_human::TestMoveColl | game | yes |
| 1220 | 0x0049d540 | human_set_next_coll_owners | C_human::DynSetNextCollOwnerMult | game | yes |
| 1221 | 0x0049d640 | human_test_move_coll_in_owner | C_human::TestMoveCollInOwner | game | yes |
| 1222 | 0x0049d840 | human_do_stop_anim | C_human::Do_StopAnim | game | yes |
| 1223 | 0x0049d870 | human_do_breath | C_human::Do_Breath | game | yes |
| 1224 | 0x0049d8c0 | human_go_forward | C_human::Go_Front | game | yes |
| 1225 | 0x0049d990 | human_go_back | C_human::Go_Back | game | yes |
| 1226 | 0x0049da30 | human_go_left | C_human::Go_Left | game | yes |
| 1227 | 0x0049db00 | human_go_right | C_human::Go_Right | game | yes |
| 1228 | 0x0049dbd0 | human_go_forward_left | C_human::Go_FrontLeft | game | yes |
| 1229 | 0x0049ddc0 | human_go_forward_right | C_human::Go_FrontRight | game | yes |
| 1230 | 0x0049dfb0 | human_go_back_left | C_human::Go_BackLeft | game | yes |
| 1231 | 0x0049e170 | human_go_back_right | C_human::Go_BackRight | game | yes |
| 1232 | 0x0049e260 | human_change_anim | C_human::ChangeAnim | game | yes |
| 1233 | 0x0049e520 | human_get_anim_id_for_use_car | C_human::GetAnimIDForUseCar | game | yes |
| 1234 | 0x0049e580 | human_put_in_car_at_seat | C_human::Intern_UseCar | game | yes |
| 1235 | 0x0049ea60 | human_intern_from_car | C_human::Intern_FromCar | game | yes |
| 1236 | 0x0049eee0 | human_repair_weapon_position | C_human::RepairWeaponPosition | game | yes |
| 1237 | 0x0049f180 | human_change_weapon_model | C_human::ChangeWeaponModel | game | yes |
| 1238 | 0x0049faa0 | human_do_change_weapon | C_human::Do_ChangeWeapon | game | yes |
| 1239 | 0x0049fd80 | human_do_aimed | C_human::Do_Aimed | game | yes |
| 1240 | 0x0049fdf0 | human_do_crouched | C_human::Do_Crouched | game | yes |
| 1241 | 0x0049fef0 | human_inventory_truncate | C_human::InventoryTruncate | game | yes |
| 1242 | 0x0049fff0 | human_drop_out_items | C_human::DropOutItems | game | yes |
| 1243 | 0x004a0740 | human_find_blocking_drawbridge | C_human::TozNaselJsemTenNejvyssiMost | game | yes |
| 1244 | 0x004a0840 | human_has_throw_out_space | C_human::Can_DropOutFromCar_Free | game | yes |
| 1245 | 0x004a0b10 | human_can_exit_car_at_seat | C_human::Can_DropOutFromCar | game | yes |
| 1246 | 0x004a0e10 | human_can_enter_car | C_human::Can_EnterToCar | game | yes |
| 1247 | 0x004a11f0 | human_leave_overturned_car | C_human::ZasrateLezeniZAuta_ve2rano | game | yes |
| 1248 | 0x004a1770 | human_leave_car_at_front_or_rear | C_human::ZasrateVybliknutiZAuta_ve3rano | game | yes |
| 1249 | 0x004a2400 | human_climb_to_neighbour_seat | C_human::Do_ClimbInCarLR | game | yes |
| 1250 | 0x004a26d0 | human_use_actor | C_human::Use_Actor | game | yes |
| 1251 | 0x004a3ae0 | human_do_attack | C_human::Do_Shoot | game | yes |
| 1252 | 0x004a4490 | human_do_throw_grenade | C_human::Do_ThrowGrenade | game | yes |
| 1253 | 0x004a4560 | human_find_special_stroke_victim | C_human::Can_SpecialStroke | game | yes |
| 1254 | 0x004a49d0 | human_do_castrate | C_human::Do_Castrate | game | yes |
| 1255 | 0x004a4aa0 | human_do_hard_head | C_human::Do_HardHead | game | yes |
| 1256 | 0x004a4b70 | human_shooting | C_human::Shooting | game | yes |
| 1257 | 0x004a6070 | force_feedback_manager_is_enabled |  | game | no |
| 1258 | 0x004a6090 | inventory_get_in_hand_item |  | game | yes |
| 1259 | 0x004a60b0 | human_do_reload | C_human::Do_Reload | game | yes |
| 1260 | 0x004a61d0 | human_do_holster | C_human::Do_Holster | game | yes |
| 1261 | 0x004a6300 | human_weapon_drop | C_human::Do_WeaponDrop | game | yes |
| 1262 | 0x004a63f0 | human_do_play_anim | C_human::Do_PlayAnim | game | yes |
| 1263 | 0x004a64b0 | human_get_bound_points_2d | C_human::GetBoundPoints2D | game | yes |
| 1264 | 0x004a6700 | human_do_jump | C_human::Do_Jump | game | yes |
| 1265 | 0x004a6970 | human_do_climb | C_human::Do_Climb | game | yes |
| 1266 | 0x004a75b0 | human_do_side_jump | C_human::Do_SideJump | game | yes |
| 1267 | 0x004a7700 | human_change_model | C_human::_intern_ChangeModel | game | yes |
| 1268 | 0x004a7d10 | human_create_force_feedback_effects |  | game | yes |
| 1269 | 0x004a7df0 | human_release_force_feedback_effects |  | game | yes |
| 1270 | 0x004a7e40 | human_force_death | C_human::_intern_ForceDeath | game | yes |
| 1271 | 0x004a8130 | human_do_shock_start | C_human::Do_ShockStart | game | yes |
| 1272 | 0x004a8190 | human_do_shock_down | C_human::Do_ShockDown | game | yes |
| 1273 | 0x004a8220 | human_do_shock_up | C_human::Do_ShockUp | game | yes |
| 1274 | 0x004a8260 | human_do_shock_stumble | C_human::Do_ShockStumble | game | yes |
| 1275 | 0x004a82a0 | human_arm_bloody_footprints | C_human::cbCollTester | game | yes |
| 1276 | 0x004a82e0 | human_do_throw_occupant_from_car | C_human::Do_ThrowCocotFromCar | game | yes |
| 1277 | 0x004a90b0 | human_intern_throw_self_from_car | C_human::_intern_ThrowMeFromCar | game | yes |
| 1278 | 0x004a96b0 | human_set_carried_box | C_human::Do_FuckingBox | game | yes |
| 1279 | 0x004a9bf0 | human_relocate_box_dropped_in_car | C_human::Do_FuckingBoxCancel | game | yes |
| 1280 | 0x004aa190 | human_do_dead_body_pick_up | C_human::Do_DeadBody | game | yes |
| 1281 | 0x004aab10 | human_die_in_exploding_car | C_human::EineMeineKleineAutoInLuft | game | yes |
| 1282 | 0x004aad00 | human_can_aim | C_human::Can_Aimed | game | yes |
| 1283 | 0x004aaed0 | human_do_corner_breath | C_human::Do_CornerBreath | game | yes |
| 1284 | 0x004aaf10 | human_do_corner_view | C_human::Do_CornerView | game | yes |
| 1285 | 0x004aafd0 | human_do_corner_fire | C_human::Do_CornerFire | game | yes |
| 1286 | 0x004ab0f0 | human_do_corner_fire_aimed | C_human::Do_CornerFireAimed | game | yes |
| 1287 | 0x004ab1c0 | human_force_ready_to_act | C_human::Force_CanWorking | game | yes |
| 1288 | 0x004ab1d0 | human_turn_in_place | C_human::Turn_Turn | game | yes |
| 1289 | 0x004ab200 | human_activate | C_human::Activate | game | yes |
| 1290 | 0x004ab8a0 | human_deactivate | C_human::Deactivate | game | yes |
| 1291 | 0x004ab9e0 | human_new_scream | C_human::NewScream | game | yes |
| 1292 | 0x004abc00 | human_do_box_drop | C_human::Do_FuckingBoxDrop | game | yes |
| 1293 | 0x004abd50 | human_do_dead_body_drop | C_human::Do_DeadBodyDrop | game | yes |
| 1294 | 0x004abde0 | human_reset_actions | C_human::ResetActions | game | yes |
| 1295 | 0x004abe40 | human_recompile_death_pos | C_human::RecompileDeathPos | game | yes |
| 1296 | 0x004ac430 | human_death_pose_align_to_ground |  | game | yes |
| 1297 | 0x004ac9f0 | human_death_pose_push_out_of_wall |  | game | yes |
| 1298 | 0x004ace80 | human_death_pose_settle_to_ground |  | game | yes |
| 1299 | 0x004ad3c0 | human_process_death_pos | C_human::ProcessDeathPos | game | yes |
| 1300 | 0x004ad4b0 | car_is_used_by_any_human | C_human::IsThisCarStealing | game | yes |
| 1301 | 0x004ad520 | human_free_hand | C_human::FreeHand | game | yes |
| 1302 | 0x004ad770 | human_weapon_effect_no_magazine | C_human::BezZasobnikuWeaponEffect | game | yes |
| 1303 | 0x004ad7c0 | human_start_weapon_effect | C_human::StartWeaponEffect | game | yes |
| 1304 | 0x004adf70 | human_tick_weapon_effect | C_human::TickWeaponEffect | game | yes |
| 1305 | 0x004ae460 | human_reset_weapon_effects | C_human::ResetWeaponEffects | game | yes |
| 1306 | 0x004ae710 | human_show_weapon_slide_back | C_human::FakeWeaponEffect | game | yes |
| 1307 | 0x004ae770 | human_is_hit_allowed_between_types | C_human::Can_Hit_FilterHumanType | game | yes |
| 1308 | 0x004ae7f0 | clear1_dword_at_0x04 |  | game | yes |
| 1309 | 0x004ae800 | crt_static_init_guard_004ae800 |  | start-up | no |
| 1310 | 0x004ae820 | crt_atexit_register_004ae820 |  | start-up | no |
| 1311 | 0x004ae830 | spike_strip_ctor | C_irenka::{ctor} | game | yes |
| 1312 | 0x004ae860 | spike_strip_scalar_deleting_dtor | C_irenka::{dtor} | game | yes |
| 1313 | 0x004ae880 | spike_strip_dtor | C_irenka::{dtor} | game | yes |
| 1314 | 0x004ae890 | actor_subclass_init_require_frame |  | game | yes |
| 1315 | 0x004ae8b0 | spike_strip_ai_tick | C_irenka::AI | game | yes |
| 1316 | 0x004ae8c0 | spike_strip_game_init | C_irenka::GameInit | game | yes |
| 1317 | 0x004aeb70 | spike_strip_game_done | C_irenka::GameDone | game | yes |
| 1318 | 0x004aebb0 | spike_strip_deactivate | C_irenka::Deactivate | game | yes |
| 1319 | 0x004aebe0 | spike_strip_activate |  | game | yes |
| 1320 | 0x004aeda0 | spike_strip_test_segment_crossing | C_irenka::ZapichameSi | game | yes |
| 1321 | 0x004af000 | crt_static_init_guard_004af000 |  | start-up | no |
| 1322 | 0x004af020 | crt_atexit_register_004af020 |  | start-up | no |
| 1323 | 0x004af030 | bendable_plant_ctor |  | game | yes |
| 1324 | 0x004af080 | bendable_plant_scalar_deleting_dtor |  | game | yes |
| 1325 | 0x004af0a0 | bendable_plant_dtor |  | game | yes |
| 1326 | 0x004af0d0 | bendable_plant_init |  | game | yes |
| 1327 | 0x004af100 | bendable_plant_save_data |  | game | yes |
| 1328 | 0x004af150 | bendable_plant_load_data |  | game | yes |
| 1329 | 0x004af230 | bendable_plant_duplicate_from |  | game | yes |
| 1330 | 0x004af270 | bendable_plant_game_init |  | game | yes |
| 1331 | 0x004af6b0 | bendable_plant_game_done |  | game | yes |
| 1332 | 0x004af710 | bendable_plant_push_element |  | game | yes |
| 1333 | 0x004af7b0 | bendable_plant_ai |  | game | yes |
| 1334 | 0x004afa80 | crt_static_init_004afa80 |  | library | no |
| 1335 | 0x004afa90 | bendable_plant_static_list_ctor |  | game | yes |
| 1336 | 0x004afab0 | crt_atexit_register_004afab0 |  | start-up | no |
| 1337 | 0x004afac0 | bendable_plant_static_list_free |  | game | yes |
| 1338 | 0x004afae0 | bendable_plant_element_vector_insert |  | game | yes |
| 1339 | 0x004afe10 | crt_static_init_guard_004afe10 |  | start-up | no |
| 1340 | 0x004afe30 | crt_atexit_register_004afe30 |  | start-up | no |
| 1341 | 0x004afe40 | human_look_to | HumanLookTo | game | yes |
| 1342 | 0x004b0280 | human_move_to | HumanMoveTo | game | yes |
| 1343 | 0x004b0d00 | crt_static_init_guard_004b0d00 |  | start-up | no |
| 1344 | 0x004b0d20 | crt_atexit_register_004b0d20 |  | start-up | no |
| 1345 | 0x004b0d30 | crt_static_init_004b0d30 |  | library | no |
| 1346 | 0x004b0d40 | pedestrian_list_static_ctor | C_traffic_generator::array | start-up | no |
| 1347 | 0x004b0d60 | crt_atexit_register_004b0d60 |  | start-up | no |
| 1348 | 0x004b0d70 | pedestrian_list_static_dtor |  | start-up | no |
| 1349 | 0x004b0db0 | crt_static_init_004b0db0 |  | library | no |
| 1350 | 0x004b0dc0 | pedestrian_anim_list_static_ctor | C_traffic_generator::anims | start-up | no |
| 1351 | 0x004b0de0 | crt_atexit_register_004b0de0 |  | start-up | no |
| 1352 | 0x004b0df0 | pedestrian_anim_list_static_dtor |  | start-up | no |
| 1353 | 0x004b0e30 | thunk_stub_noop_cdecl_004b0e40 |  | jump stub | yes |
| 1354 | 0x004b0e40 | stub_noop_cdecl_004b0e40 |  | empty | yes |
| 1355 | 0x004b0e50 | pedestrian_crowd_ctor | C_don_ocas::{ctor} | game | no |
| 1356 | 0x004b0e70 | pedestrian_crowd_scalar_deleting_dtor |  | game | no |
| 1357 | 0x004b0e90 | pedestrian_crowd_dtor | C_don_ocas::{dtor} | game | no |
| 1358 | 0x004b0ea0 | pedestrian_crowd_game_init | C_don_ocas::GameInit | game | no |
| 1359 | 0x004b0eb0 | pedestrian_crowd_is_possible_coll | C_don_ocas::IsPossibleColl | game | no |
| 1360 | 0x004b1260 | pedestrian_crowd_collision | C_don_ocas::Collision | game | no |
| 1361 | 0x004b1500 | pedestrian_crowd_hit | C_don_ocas::Hit | game | no |
| 1362 | 0x004b19d0 | pedestrian_crowd_get_bound_points_2d | C_don_ocas::GetBoundPoints2D | game | no |
| 1363 | 0x004b1c20 | pedestrian_manager_ctor | C_traffic_generator::{ctor} | game | no |
| 1364 | 0x004b1c90 | pedestrian_manager_scalar_deleting_dtor |  | game | no |
| 1365 | 0x004b1cb0 | pedestrian_manager_dtor | C_traffic_generator::{dtor} | game | no |
| 1366 | 0x004b1d20 | pedestrian_manager_duplicate_from | C_traffic_generator::DuplicateFrom | game | no |
| 1367 | 0x004b1e80 | pedestrian_manager_save_data | C_traffic_generator::SaveData | game | no |
| 1368 | 0x004b2030 | pedestrian_manager_load_data | C_traffic_generator::LoadData | game | no |
| 1369 | 0x004b2610 | pedestrian_manager_save_game_get_size | C_traffic_generator::SaveGameGetSize | game | no |
| 1370 | 0x004b2630 | pedestrian_manager_save_game_save | C_traffic_generator::SaveGameSave | game | no |
| 1371 | 0x004b2930 | pedestrian_manager_save_game_load | C_traffic_generator::SaveGameLoad | game | no |
| 1372 | 0x004b2d10 | pedestrian_manager_game_init | C_traffic_generator::GameInit | game | no |
| 1373 | 0x004b3000 | pedestrian_manager_game_done | C_traffic_generator::GameDone | game | no |
| 1374 | 0x004b3080 | pedestrian_manager_player_talked_to_pedestrian | C_traffic_generator::PlayerPromluvilNaTehoChuja | game | no |
| 1375 | 0x004b30a0 | pedestrian_manager_make_pedestrian_watch_player_on_weapon_drawn | C_traffic_generator::PlayerHoMaVytaseneho | game | no |
| 1376 | 0x004b3170 | pedestrian_manager_set_visible | C_traffic_generator::SetVisible | game | no |
| 1377 | 0x004b31d0 | pedestrian_manager_is_possible_coll_pedestrian | C_traffic_generator::IsPossibleCollElem | game | no |
| 1378 | 0x004b33f0 | pedestrian_manager_add_pedestrian | C_traffic_generator::AddElement | game | no |
| 1379 | 0x004b3510 | pedestrian_manager_del_pedestrian | C_traffic_generator::DelElement | game | no |
| 1380 | 0x004b35c0 | pedestrian_manager_ai | C_traffic_generator::AI | game | no |
| 1381 | 0x004b3780 | pedestrian_manager_tick_pedestrians | C_traffic_generator::TickElements | game | no |
| 1382 | 0x004b38a0 | pedestrian_manager_is_car_claimed_by_pedestrian | C_traffic_generator::IsCarHasOcas | game | no |
| 1383 | 0x004b38f0 | pedestrian_manager_try_send_pedestrian_to_parked_car | C_traffic_generator::TryGoToAssHole | game | no |
| 1384 | 0x004b3f50 | pedestrian_manager_player_in_taxi | C_traffic_generator::PlayerInTaxi | game | no |
| 1385 | 0x004b3fe0 | pedestrian_manager_generate_passenger_for_taxi | C_traffic_generator::GeneratePassengerForTaxi | game | no |
| 1386 | 0x004b4500 | pedestrian_manager_enable_taxi_driver | C_traffic_generator::EnableTaxiDriver | game | no |
| 1387 | 0x004b4520 | pedestrian_manager_end_all_taxi_waves | C_traffic_generator::ZrusVsechnyMavajici | game | no |
| 1388 | 0x004b4560 | pedestrian_manager_clear_pedestrians | C_traffic_generator::ClearElements | game | no |
| 1389 | 0x004b45f0 | pedestrian_manager_spawn_cop_from_pedestrian | C_traffic_generator::FizlosNamakatDoAkce | game | no |
| 1390 | 0x004b4c60 | pedestrian_manager_explosion | C_traffic_generator::Explosion | game | no |
| 1391 | 0x004b4f90 | pedestrian_manager_fire | C_traffic_generator::Fire | game | no |
| 1392 | 0x004b5040 | pedestrian_manager_get_pedestrian_from_frame | C_traffic_generator::GetElemFromFrame | game | no |
| 1393 | 0x004b5070 | pedestrian_manager_deactivate_all_pedestrians | C_traffic_generator::FreeDynCollElements | game | no |
| 1394 | 0x004b50b0 | pedestrian_manager_get_nearest_pedestrian_dist_sq | C_traffic_generator::GetNearElementDist2 | game | no |
| 1395 | 0x004b5130 | pedestrian_manager_find_pedestrian_ahead | C_traffic_generator::IsNearElementBefore | game | no |
| 1396 | 0x004b51e0 | pedestrian_manager_new_panic_at_position | C_traffic_generator::NewPanic | game | no |
| 1397 | 0x004b5240 | pedestrian_manager_new_panic_at_frame | C_traffic_generator::NewPanic | game | no |
| 1398 | 0x004b5270 | pedestrian_manager_railway_in_station | C_traffic_generator::RailwayInStation | game | no |
| 1399 | 0x004b5710 | pedestrian_manager_add_free_person | C_traffic_generator::AddFreePerson | game | no |
| 1400 | 0x004b5790 | pedestrian_manager_add_free_person_from_car | C_traffic_generator::AddFreePersonFromCar | game | no |
| 1401 | 0x004b58c0 | pedestrian_manager_play_pedestrian_scream | C_traffic_generator::ElementNewScream | game | no |
| 1402 | 0x004b5ab0 | pedestrian_manager_release_pedestrians_from_car | C_traffic_generator::VyfunOdTeMasiny | game | no |
| 1403 | 0x004b5bb0 | pedestrian_ctor | C_traffic_element::{ctor} | game | no |
| 1404 | 0x004b5c10 | pedestrian_avoid_obstacle | C_traffic_element::ObejdiTuPicovinu | game | no |
| 1405 | 0x004b6070 | vec2_length |  | game | yes |
| 1406 | 0x004b6090 | vec2_dot |  | game | yes |
| 1407 | 0x004b60b0 | pedestrian_advance_to_next_node | C_traffic_element::SetNewNode | game | no |
| 1408 | 0x004b6840 | pedestrian_wave_at_taxi | C_traffic_element::MavaNaTaxi | game | no |
| 1409 | 0x004b74f0 | pedestrian_end_taxi_wave | C_traffic_element::EndMavaniNaTaxi | game | no |
| 1410 | 0x004b7520 | pedestrian_tick | C_traffic_element::Tick | game | no |
| 1411 | 0x004bacf0 | pedestrian_update_model | C_traffic_element::UpdateModel | game | no |
| 1412 | 0x004bae30 | pedestrian_set_model | C_traffic_element::SetModel | game | no |
| 1413 | 0x004bb240 | pedestrian_create_model | C_traffic_element::CreateModel | game | no |
| 1414 | 0x004bb6a0 | pedestrian_set_alpha | C_traffic_element::SetAlpha | game | no |
| 1415 | 0x004bb6c0 | pedestrian_destroy_model | C_traffic_element::DestroyModel | game | no |
| 1416 | 0x004bb7a0 | pedestrian_activate_free | C_traffic_element::ActivateFree | game | no |
| 1417 | 0x004bbff0 | pedestrian_activate | C_traffic_element::Activate | game | no |
| 1418 | 0x004bcfc0 | pedestrian_deactivate | C_traffic_element::Deactivate | game | no |
| 1419 | 0x004bd0d0 | pedestrian_hit | C_traffic_element::Hit | game | no |
| 1420 | 0x004bdc50 | pedestrian_set_anim | C_traffic_element::SetAnim | game | no |
| 1421 | 0x004bde50 | pedestrian_set_panic | C_traffic_element::SetPanic | game | no |
| 1422 | 0x004bdfb0 | pedestrian_set_mega_panic | C_traffic_element::SetMegaPanic | game | no |
| 1423 | 0x004be050 | pedestrian_on_player_talk | C_traffic_element::PlayerNaMneMluvi | game | no |
| 1424 | 0x004be0d0 | pedestrian_greet_player | C_traffic_element::Karle_hoj | game | no |
| 1425 | 0x004be250 | pedestrian_drop_umbrella | C_traffic_element::DropUmbrella | game | no |
| 1426 | 0x004be390 | pedestrian_spawn_gang_on_hit | C_traffic_element::CreateMafianos | game | no |
| 1427 | 0x004be660 | chunk_vector_allocate |  | game | yes |
| 1428 | 0x004be680 | chunk_ctor |  | game | yes |
| 1429 | 0x004be6b0 | chunk_open_file | C_chunk::OpenFile | game | yes |
| 1430 | 0x004be720 | chunk_dtor |  | game | yes |
| 1431 | 0x004be810 | crt_static_init_guard_004be810 |  | start-up | no |
| 1432 | 0x004be830 | crt_atexit_register_004be830 |  | start-up | no |
| 1433 | 0x004be840 | physical_object_build_world_inertia_tensor |  | game | no |
| 1434 | 0x004be910 | physical_object_ctor | C_PhThing::{ctor} | game | no |
| 1435 | 0x004bea00 | physical_object_scalar_deleting_dtor |  | game | no |
| 1436 | 0x004bea20 | physical_object_dtor | C_PhThing::{dtor} | game | no |
| 1437 | 0x004bea60 | physical_object_init | C_PhThing::Init | game | no |
| 1438 | 0x004bebd0 | physical_object_game_init | C_PhThing::GameInit | game | no |
| 1439 | 0x004beff0 | physical_object_update_rest_state | C_PhThing::FindActors | game | no |
| 1440 | 0x004bf0c0 | physical_object_game_done | C_PhThing::GameDone | game | no |
| 1441 | 0x004bf120 | physical_object_ai_tick | C_PhThing::AI | game | no |
| 1442 | 0x004bf260 | physical_object_update | C_PhThing::Update | game | no |
| 1443 | 0x004bfa80 | physical_object_on_act_state_changed | C_PhThing::ChangeState | game | no |
| 1444 | 0x004bfae0 | physical_object_move_wheel | C_PhThing::MoveWheel | game | no |
| 1445 | 0x004c1dd0 | physical_object_move_box | C_PhThing::MoveBox | game | no |
| 1446 | 0x004c2a40 | physical_object_integrate_transform | C_PhThing::MoveCount | game | no |
| 1447 | 0x004c31a0 | physical_object_accumulate_contact_impulse_diag | C_PhThing::CollisionCount | game | no |
| 1448 | 0x004c3890 | physical_object_accumulate_contact_impulse_matrix | C_PhThing::CollisionCount | game | no |
| 1449 | 0x004c4000 | physical_object_init_wheel | C_PhThing::InitWheel | game | no |
| 1450 | 0x004c41a0 | physical_object_init_box | C_PhThing::InitBox | game | no |
| 1451 | 0x004c4880 | physical_object_on_collision | C_PhThing::Collision | game | no |
| 1452 | 0x004c4b10 | physical_object_hit | C_PhThing::Hit | game | no |
| 1453 | 0x004c5260 | physical_object_get_contact_terms | C_PhThing::GetRVelMassJ | game | no |
| 1454 | 0x004c53f0 | physical_object_apply_impulse_at_point | C_PhThing::ExternalImpuls | game | no |
| 1455 | 0x004c5590 | physical_object_remove_surrounding_actor | C_PhThing::InvalidateActor | game | no |
| 1456 | 0x004c5640 | physical_object_collision_filter | C_PhThing::CollisionFilter | game | no |
| 1457 | 0x004c5670 | physical_object_refresh_world_transform | C_PhThing::UpdateImportantVariables | game | no |
| 1458 | 0x004c5750 | physical_object_save_game_get_size | C_PhThing::SaveGameGetSize | game | no |
| 1459 | 0x004c5760 | physical_object_save_game_save | C_PhThing::SaveGameSave | game | no |
| 1460 | 0x004c5940 | physical_object_save_game_load | C_PhThing::SaveGameLoad | game | no |
| 1461 | 0x004c5d90 | physical_object_broadcast_state_net_event_msg |  | game | no |
| 1462 | 0x004c5e40 | physical_object_post_state_net_event_msg |  | game | no |
| 1463 | 0x004c5fd0 | physical_object_net_restart_local_sim |  | game | no |
| 1464 | 0x004c6150 | physical_object_apply_net_event_msg |  | game | no |
| 1465 | 0x004c6380 | physical_object_net_snapshot_state |  | game | no |
| 1466 | 0x004c6480 | physical_object_net_apply_remote_state | C_PhThing::NetDirect | game | no |
| 1467 | 0x004c6b20 | i3d_frame_set_direction |  | game | yes |
| 1468 | 0x004c6b50 | crt_static_init_guard_004c6b50 |  | start-up | no |
| 1469 | 0x004c6b70 | crt_atexit_register_004c6b70 |  | start-up | no |
| 1470 | 0x004c6b80 | player_set_navi_point | SetPlayerNaviPoint | game | yes |
| 1471 | 0x004c6b90 | player_ctor | C_player::{ctor} | game | yes |
| 1472 | 0x004c6c20 | player_scalar_deleting_dtor |  | game | yes |
| 1473 | 0x004c6c40 | player_dtor | C_player::{dtor} | game | yes |
| 1474 | 0x004c6c80 | player_init | C_player::Init | game | yes |
| 1475 | 0x004c6cb0 | player_duplicate_from | C_player::DuplicateFrom | game | yes |
| 1476 | 0x004c6cc0 | player_save_data | C_player::SaveData | game | yes |
| 1477 | 0x004c6ce0 | player_load_data | C_player::LoadData | game | yes |
| 1478 | 0x004c6d00 | player_save_game_get_size | C_player::SaveGameGetSize | game | yes |
| 1479 | 0x004c6d10 | player_save_game_save | C_player::SaveGameSave | game | yes |
| 1480 | 0x004c6da0 | player_save_game_load | C_player::SaveGameLoad | game | yes |
| 1481 | 0x004c6ec0 | player_death | C_player::Death | game | yes |
| 1482 | 0x004c6ed0 | player_ai_walk | C_player::AI_walk | game | yes |
| 1483 | 0x004c91f0 | player_ai_drive | C_player::AI_drive | game | yes |
| 1484 | 0x004ca570 | player_ai_car_fire | C_player::AI_car_fire | game | yes |
| 1485 | 0x004cb1b0 | player_ai | C_player::AI | game | yes |
| 1486 | 0x004cba50 | player_update | C_player::Update | game | yes |
| 1487 | 0x004cba60 | player_game_init | C_player::GameInit | game | yes |
| 1488 | 0x004cbb80 | player_game_done | C_player::GameDone | game | yes |
| 1489 | 0x004cbbc0 | player_collision | C_player::Collision | game | yes |
| 1490 | 0x004cbc10 | player_hit | C_player::Hit | game | yes |
| 1491 | 0x004cbcc0 | player_update_controls | C_player::UpdateControls | game | yes |
| 1492 | 0x004cbd00 | player_do_action_button_on_foot | C_player::Do_AB_OwnerNULL | game | yes |
| 1493 | 0x004cc950 | player_do_action_button_in_car | C_player::Do_AB_OwnerCar | game | yes |
| 1494 | 0x004ccc80 | player_indicator_set_aimed | C_player::IndicatorSetAimed | game | yes |
| 1495 | 0x004ccd20 | player_add_shot_accuracy_penalty | C_player::ShootDeAimed | game | yes |
| 1496 | 0x004ccdd0 | player_set_sniper_mode | C_player::SetSniperMode | game | yes |
| 1497 | 0x004ccf00 | player_change_model | C_player::_intern_ChangeModel | game | yes |
| 1498 | 0x004ccf80 | player_start_car_break_in | C_player::Can_UseCar | game | yes |
| 1499 | 0x004cd5c0 | player_show_car_damage_bar | C_player::SetCarDamage | game | yes |
| 1500 | 0x004cd5f0 | player_invalidate_car_damage_bar | C_player::InvalidateCarDamage | game | yes |
| 1501 | 0x004cd640 | player_add_alpha_object | C_player::AddAlphaObject | game | yes |
| 1502 | 0x004cd680 | player_alpha_list_add_frame_tree | C_player::S_hlp$8169C_player_cpp::cbAlpha | game | yes |
| 1503 | 0x004cd700 | player_del_alpha_object | C_player::DelAlphaObject | game | yes |
| 1504 | 0x004cd720 | player_alpha_list_remove_frame_tree |  | game | yes |
| 1505 | 0x004cd7a0 | player_set_alpha | C_player::SetAlpha | game | yes |
| 1506 | 0x004cd800 | player_show_weapon_name | C_player::ShowWeaponName | game | yes |
| 1507 | 0x004cd890 | player_lock_controls | C_player::LockControls | game | yes |
| 1508 | 0x004cda20 | player_set_hand_scale |  | game | yes |
| 1509 | 0x004cdb40 | player_fade_reset | C_player::FadeReset | game | yes |
| 1510 | 0x004cdb60 | std_vector4_insert_n |  | library | no |
| 1511 | 0x004cdd70 | crt_static_init_guard_004cdd70 |  | start-up | no |
| 1512 | 0x004cdd90 | crt_atexit_register_004cdd90 |  | start-up | no |
| 1513 | 0x004cdda0 | crt_static_init_004cdda0 |  | library | no |
| 1514 | 0x004cddb0 | public_physics_list_init |  | game | no |
| 1515 | 0x004cddd0 | crt_atexit_register_004cddd0 |  | start-up | no |
| 1516 | 0x004cdde0 | public_physics_list_free |  | game | no |
| 1517 | 0x004cde20 | public_physics_ctor | C_public_physics::{ctor} | game | no |
| 1518 | 0x004cde40 | public_physics_scalar_deleting_dtor |  | game | no |
| 1519 | 0x004cde60 | public_physics_dtor | C_public_physics::{dtor} | game | no |
| 1520 | 0x004cde70 | thunk_physical_object_ai_tick |  | jump stub | no |
| 1521 | 0x004cde80 | thunk_physical_object_update |  | jump stub | no |
| 1522 | 0x004cde90 | thunk_physical_object_net_apply_remote_state |  | jump stub | no |
| 1523 | 0x004cdea0 | thunk_physical_object_init |  | jump stub | no |
| 1524 | 0x004cdeb0 | public_physics_game_init | C_public_physics::GameInit | game | no |
| 1525 | 0x004cdf90 | public_physics_game_done | C_public_physics::GameDone | game | no |
| 1526 | 0x004cdfb0 | public_physics_on_collision | C_public_physics::Collision | game | no |
| 1527 | 0x004cdfc0 | public_physics_hit | C_public_physics::Hit | game | no |
| 1528 | 0x004cdfd0 | crt_static_init_guard_004cdfd0 |  | start-up | no |
| 1529 | 0x004cdff0 | crt_atexit_register_004cdff0 |  | start-up | no |
| 1530 | 0x004ce000 | pumper_ctor | C_pumper::{ctor} | game | yes |
| 1531 | 0x004ce1a0 | pumper_scalar_deleting_dtor |  | game | yes |
| 1532 | 0x004ce1c0 | pumper_dtor | C_pumper::{dtor} | game | yes |
| 1533 | 0x004ce220 | pumper_save_data | C_pumper::SaveData | game | yes |
| 1534 | 0x004ce300 | pumper_load_data | C_pumper::LoadData | game | yes |
| 1535 | 0x004ce500 | pumper_duplicate_from | C_pumper::DuplicateFrom | game | yes |
| 1536 | 0x004ce540 | pumper_game_init | C_pumper::GameInit | game | yes |
| 1537 | 0x004d0180 | pumper_game_done | C_pumper::GameDone | game | yes |
| 1538 | 0x004d03e0 | pumper_on_collision | C_pumper::Collision | game | yes |
| 1539 | 0x004d0460 | pumper_hit | C_pumper::Hit | game | yes |
| 1540 | 0x004d04d0 | pumper_ai | C_pumper::AI | game | yes |
| 1541 | 0x004d0c10 | pumper_ai_walk | C_pumper::AI_walk | game | yes |
| 1542 | 0x004d0e80 | pumper_ai_turn | C_pumper::AI_turn | game | yes |
| 1543 | 0x004d1000 | pumper_update | C_pumper::Update | game | yes |
| 1544 | 0x004d12d0 | pumper_snap_to_ground | C_pumper::ground | game | yes |
| 1545 | 0x004d1380 | pumper_set_anim | C_pumper::SetAnim | game | yes |
| 1546 | 0x004d13f0 | pumper_choose_next_action | C_pumper::ChooseNextAction | game | yes |
| 1547 | 0x004d1bb0 | pumper_advance_to_next_node | C_pumper::NextNode | game | yes |
| 1548 | 0x004d1c30 | pumper_start_refuel | C_pumper::Start | game | yes |
| 1549 | 0x004d2070 | pumper_can_pump | C_pumper::CanPump | game | yes |
| 1550 | 0x004d2460 | pumper_notify_callback | pumper_notify_callback | game | yes |
| 1551 | 0x004d2840 | pumper_start_pump_fuel | C_pumper::StartPumpFuel | game | yes |
| 1552 | 0x004d2870 | pumper_end_pump_fuel | C_pumper::EndPumpFuel | game | yes |
| 1553 | 0x004d28c0 | pumper_init_sounds | C_pumper::InitSounds | game | yes |
| 1554 | 0x004d28e0 | pumper_init_sound | C_pumper::InitSound | game | yes |
| 1555 | 0x004d29a0 | pumper_release_sounds | C_pumper::ReleaseSounds | game | yes |
| 1556 | 0x004d29e0 | pumper_get_special_anim_name | C_pumper::GetSpecAnimName | game | yes |
| 1557 | 0x004d2a70 | pumper_panic | C_pumper::PumperPanic | game | yes |
| 1558 | 0x004d2c30 | pumper_save_game_get_size | C_pumper::SaveGameGetSize | game | yes |
| 1559 | 0x004d2c40 | pumper_save_game_save | C_pumper::SaveGameSave | game | yes |
| 1560 | 0x004d2e80 | pumper_save_game_load | C_pumper::SaveGameLoad | game | yes |
| 1561 | 0x004d3210 | pumper_play_sound | C_pumper::PlaySound | game | yes |
| 1562 | 0x004d3240 | pumper_release_colls | C_pumper::ReleaseColls | game | yes |
| 1563 | 0x004d32b0 | pumper_is_pumping | C_pumper::IsPumping | game | yes |
| 1564 | 0x004d32d0 | pumper_is_in_panic | C_pumper::IsInPanic | game | yes |
| 1565 | 0x004d32e0 | pumper_script_can_pump | C_pumper::ScriptCanPump | game | yes |
| 1566 | 0x004d3330 | i3d_cache_items_erase_at |  | game | yes |
| 1567 | 0x004d33a0 | crt_static_init_guard_004d33a0 |  | start-up | no |
| 1568 | 0x004d33c0 | crt_atexit_register_004d33c0 |  | start-up | no |
| 1569 | 0x004d33d0 | racecam_ctor | C_racecam::{ctor} | game | yes |
| 1570 | 0x004d33f0 | racecam_scalar_deleting_dtor |  | game | yes |
| 1571 | 0x004d3410 | racecam_dtor | C_racecam::{dtor} | game | yes |
| 1572 | 0x004d3420 | racecam_init | C_racecam::Init | game | yes |
| 1573 | 0x004d3480 | racecam_save_data | C_racecam::SaveData | game | yes |
| 1574 | 0x004d34b0 | racecam_load_data | C_racecam::LoadData | game | yes |
| 1575 | 0x004d3530 | racecam_duplicate_from | C_racecam::DuplicateFrom | game | yes |
| 1576 | 0x004d3550 | racecam_game_init | C_racecam::GameInit | game | yes |
| 1577 | 0x004d35a0 | racecam_game_done | C_racecam::GameDone | game | yes |
| 1578 | 0x004d35c0 | crt_static_init_guard_004d35c0 |  | start-up | no |
| 1579 | 0x004d35e0 | crt_atexit_register_004d35e0 |  | start-up | no |
| 1580 | 0x004d35f0 | rail_seats_find_free_seat | S_RailSeats::FindFreeSeat | game | no |
| 1581 | 0x004d3740 | rail_seats_count_free | S_RailSeats::NumFreeSeats | game | no |
| 1582 | 0x004d3780 | rail_seats_get_seat_pos | S_RailSeats::GetSeatPos | game | no |
| 1583 | 0x004d39a0 | rail_seats_get_seat_dir | S_RailSeats::GetSeatDir | game | no |
| 1584 | 0x004d3a10 | rail_seats_empty_seat | S_RailSeats::EmptySeat | game | no |
| 1585 | 0x004d3aa0 | rail_seats_reserve_seat | S_RailSeats::ReserveSeat | game | no |
| 1586 | 0x004d3b20 | rail_seats_occupy_seat | S_RailSeats::FullSeat | game | no |
| 1587 | 0x004d3c10 | rail_seats_add_row | S_RailSeats::AddRow | game | no |
| 1588 | 0x004d3c90 | rail_seats_duplicate_rows | S_RailSeats::Duplicate | game | no |
| 1589 | 0x004d3d50 | rail_seats_init | S_RailSeats::Init | game | no |
| 1590 | 0x004d41c0 | rail_seats_destroy | S_RailSeats::Destroy | game | no |
| 1591 | 0x004d4210 | rail_passenger_ctor | S_rail_human::{ctor} | game | no |
| 1592 | 0x004d4240 | rail_passenger_rotate_to | S_rail_human::RotateTo | game | no |
| 1593 | 0x004d44b0 | rail_passenger_move_to | S_rail_human::MoveTo | game | no |
| 1594 | 0x004d50d0 | rail_passenger_set_anim | S_rail_human::SetAnim | game | no |
| 1595 | 0x004d5160 | rail_passenger_kill | S_rail_human::Kill | game | no |
| 1596 | 0x004d5200 | rail_passenger_create_coll | S_rail_human::CreateColl | game | no |
| 1597 | 0x004d5360 | rail_passenger_update_coll | S_rail_human::UpdateColl | game | no |
| 1598 | 0x004d5430 | rail_passenger_done | S_rail_human::Done | game | no |
| 1599 | 0x004d5480 | rail_passenger_do_panic | S_rail_human::DoPanic | game | no |
| 1600 | 0x004d5520 | railway_traffic_ai | C_railway::trafficAI | game | no |
| 1601 | 0x004d71e0 | rail_passenger_is_woman | S_rail_human::IsWoman | game | no |
| 1602 | 0x004d7250 | railway_any_passenger_wants_off | C_railway::WantLeave | game | no |
| 1603 | 0x004d72b0 | railway_anyone_waiting_to_board | C_railway::WantEnter | game | no |
| 1604 | 0x004d7300 | crt_static_init_rail_clamp_candidates |  | library | no |
| 1605 | 0x004d7310 | crt_zero_init_rail_clamp_candidates |  | library | no |
| 1606 | 0x004d7330 | crt_atexit_register_004d7330 |  | start-up | no |
| 1607 | 0x004d7340 | rail_clamp_candidates_static_dtor |  | start-up | no |
| 1608 | 0x004d7360 | crt_static_init_rail_schedule_log |  | library | no |
| 1609 | 0x004d7370 | crt_zero_init_rail_schedule_log |  | library | no |
| 1610 | 0x004d7390 | crt_atexit_register_004d7390 |  | start-up | no |
| 1611 | 0x004d73a0 | rail_schedule_log_static_dtor |  | start-up | no |
| 1612 | 0x004d73e0 | crt_static_init_rail_semaphore_list |  | library | no |
| 1613 | 0x004d73f0 | crt_zero_init_rail_semaphore_list |  | library | no |
| 1614 | 0x004d7410 | crt_atexit_register_004d7410 |  | start-up | no |
| 1615 | 0x004d7420 | rail_semaphore_list_static_dtor |  | start-up | no |
| 1616 | 0x004d7460 | crt_static_init_railway_list |  | library | no |
| 1617 | 0x004d7470 | crt_zero_init_railway_list |  | library | no |
| 1618 | 0x004d7490 | crt_atexit_register_004d7490 |  | start-up | no |
| 1619 | 0x004d74a0 | railway_list_static_dtor |  | start-up | no |
| 1620 | 0x004d74e0 | railway_ctor | C_railway::{ctor} | game | no |
| 1621 | 0x004d7670 | railway_scalar_deleting_dtor |  | game | no |
| 1622 | 0x004d7690 | railway_dtor | C_railway::{dtor} | game | no |
| 1623 | 0x004d77f0 | railway_init | C_railway::Init | game | no |
| 1624 | 0x004d7820 | railway_duplicate_from | C_railway::DuplicateFrom | game | no |
| 1625 | 0x004d7850 | railway_save_data | C_railway::SaveData | game | no |
| 1626 | 0x004d7950 | railway_load_data | C_railway::LoadData | game | no |
| 1627 | 0x004d7b60 | railway_build_back_node_vector | C_railway::CreateBackVector | game | no |
| 1628 | 0x004d7ce0 | railway_build_forward_node_vector | C_railway::CreateForwardVector | game | no |
| 1629 | 0x004d8050 | railway_is_semaphore_point | C_railway::IsSemaPoint | game | no |
| 1630 | 0x004d8440 | railway_must_stop | C_railway::MustStop | game | no |
| 1631 | 0x004d86d0 | railway_find_back_pos | C_railway::FindBackPos | game | no |
| 1632 | 0x004d8c60 | railway_spring_process | C_railway::SpringProcess | game | no |
| 1633 | 0x004d9070 | railway_ai | C_railway::AI | game | no |
| 1634 | 0x004da400 | railway_update | C_railway::Update | game | no |
| 1635 | 0x004db2c0 | railway_game_init | C_railway::GameInit | game | no |
| 1636 | 0x004dded0 | railway_game_done | C_railway::GameDone | game | no |
| 1637 | 0x004de460 | railway_on_collision | C_railway::Collision | game | no |
| 1638 | 0x004de7c0 | railway_is_possible_coll | C_railway::IsPossibleColl | game | no |
| 1639 | 0x004def00 | railway_fill_track_curve | C_railway::FillCurve | game | no |
| 1640 | 0x004df6b0 | railway_clamp_movement_against_traffic | C_railway::PreduceMovement | game | no |
| 1641 | 0x004e0790 | railway_place_on_track | C_railway::Place | game | no |
| 1642 | 0x004e1070 | railway_collide | C_railway::Collide | game | no |
| 1643 | 0x004e1d90 | railway_hit | C_railway::Hit | game | no |
| 1644 | 0x004e2710 | railway_get_safe_speed | C_railway::GetSafeSpeed | game | no |
| 1645 | 0x004e3b30 | railway_add_person | C_railway::AddPerson | game | no |
| 1646 | 0x004e3f10 | railway_remove_person | C_railway::RemovePerson | game | no |
| 1647 | 0x004e3fb0 | railway_get_nearest_vagon | C_railway::GetNearestVagon | game | no |
| 1648 | 0x004e4050 | railway_enumerate_scene_frames | C_railway::Enumerate | game | no |
| 1649 | 0x004e4c50 | railway_cb_enum_dummies | cbEnumDummies | game | no |
| 1650 | 0x004e57e0 | railway_cb_enum_dummies_vagons | cbEnumDummiesVagons | game | no |
| 1651 | 0x004e5a20 | railway_cb_enum_lights | cbEnumLights | game | no |
| 1652 | 0x004e5f10 | railway_cb_enum_destroy | cbEnumDestroy | game | no |
| 1653 | 0x004e5f20 | rail_entries_add_entry | rail_entries::AddEntry | game | no |
| 1654 | 0x004e5f90 | rail_entries_destroy | rail_entries::Destroy | game | no |
| 1655 | 0x004e5fa0 | railway_destroy_entries | C_railway::DestroyEntries | game | no |
| 1656 | 0x004e5fd0 | railway_gen_entries | C_railway::GenEntries | game | no |
| 1657 | 0x004e6350 | railway_add_outer_entries | C_railway::AddOuterEntries | game | no |
| 1658 | 0x004e63b0 | railway_add_inner_entries | C_railway::AddInnerEntries | game | no |
| 1659 | 0x004e6410 | railway_remove_outer_entries | C_railway::RemoveOuterEntries | game | no |
| 1660 | 0x004e6470 | railway_remove_inner_entries | C_railway::RemoveInnerEntries | game | no |
| 1661 | 0x004e64d0 | railway_get_outer_entry_for_actor | C_railway::GetOuterEntry | game | no |
| 1662 | 0x004e69d0 | railway_get_outer_entry_at | C_railway::GetOuterEntry | game | no |
| 1663 | 0x004e6d00 | railway_get_inner_entry_for_actor | C_railway::GetInnerEntry | game | no |
| 1664 | 0x004e6f80 | railway_get_entry_for_actor | C_railway::GetEntry | game | no |
| 1665 | 0x004e6fc0 | railway_get_outer_entry_near | C_railway::GetOuterEntry | game | no |
| 1666 | 0x004e7450 | railway_get_inner_entry_near | C_railway::GetInnerEntry | game | no |
| 1667 | 0x004e7650 | railway_export_entries | C_railway::ExportEntries | game | no |
| 1668 | 0x004e7a50 | rail_doors_open | rail_doors::Open | game | no |
| 1669 | 0x004e7a60 | rail_doors_close | rail_doors::Close | game | no |
| 1670 | 0x004e7a70 | rail_doors_place | rail_doors::Place | game | no |
| 1671 | 0x004e7b50 | rail_doors_tick | rail_doors::Tick | game | no |
| 1672 | 0x004e7bc0 | rail_doors_add_leaf_frame | rail_doors::AddFrame | game | no |
| 1673 | 0x004e7c90 | rail_doors_init | rail_doors::Init | game | no |
| 1674 | 0x004e7ce0 | rail_doors_destroy | rail_doors::Destroy | game | no |
| 1675 | 0x004e7d10 | rail_glass_game_init | rail_glass::GameInit | game | no |
| 1676 | 0x004e7d90 | rail_glass_game_done | rail_glass::GameDone | game | no |
| 1677 | 0x004e7df0 | rail_glass_add_window | rail_glass::AddWindow | game | no |
| 1678 | 0x004e7e90 | rail_window_restore | rail_window::Restore | game | no |
| 1679 | 0x004e7f00 | rail_window_hit | rail_window::Hit | game | no |
| 1680 | 0x004e7fe0 | railway_sweep_sphere_along_curve | C_railway::PreduceMovementCar | game | no |
| 1681 | 0x004e8250 | railway_is_in_station | C_railway::isInStation | game | no |
| 1682 | 0x004e8270 | railway_is_in_stop | C_railway::isInStop | game | no |
| 1683 | 0x004e82d0 | railway_get_vagon | C_railway::GetVagon | game | no |
| 1684 | 0x004e8300 | railway_save_game_get_size | C_railway::SaveGameGetSize | game | no |
| 1685 | 0x004e8310 | railway_save_game_save | C_railway::SaveGameSave | game | no |
| 1686 | 0x004e8440 | railway_save_game_load | C_railway::SaveGameLoad | game | no |
| 1687 | 0x004e8bd0 | railway_lock | C_railway::Lock | game | no |
| 1688 | 0x004e8be0 | railway_unlock | C_railway::Unlock | game | no |
| 1689 | 0x004e8c00 | railway_is_on_schedule | C_railway::IsOnSchedule | game | no |
| 1690 | 0x004e8e50 | railway_do_panic | C_railway::DoPanic | game | no |
| 1691 | 0x004e8ee0 | railway_set_state | C_railway::SetRLWState | game | no |
| 1692 | 0x004e8f10 | railway_update_curve_squeal_sound | C_railway::DoBrousicka | game | no |
| 1693 | 0x004e92b0 | railway_on_act_state_changed | C_railway::ChangeState | game | no |
| 1694 | 0x004e93d0 | railway_get_bound_points_2d | C_railway::GetBoundPoints2D | game | no |
| 1695 | 0x004e99e0 | railway_find_vehicle_ahead |  | game | no |
| 1696 | 0x004e9b60 | railway_hold_behind_vehicle_ahead |  | game | no |
| 1697 | 0x004e9bf0 | railway_set_rain_dummy | C_railway::SetRainDummy | game | no |
| 1698 | 0x004e9cc0 | railway_get_material_id | C_railway::GetMaterialID | game | no |
| 1699 | 0x004e9cd0 | railway_get_actor_speed | C_railway::GetActorSpeed | game | no |
| 1700 | 0x004e9e90 | vec_count_stride_0x24 |  | game | yes |
| 1701 | 0x004e9ec0 | curve_sphere_vector_insert |  | game | yes |
| 1702 | 0x004ea0a0 | vec_erase_range_stride_0x20 |  | game | yes |
| 1703 | 0x004ea0f0 | stl_fill_n_stride_0x24 |  | library | no |
| 1704 | 0x004ea120 | stl_fill_n_dwords |  | library | no |
| 1705 | 0x004ea150 | stl_copy_stride_0x24 |  | library | no |
| 1706 | 0x004ea180 | stl_copy_construct_4dwords |  | library | no |
| 1707 | 0x004ea1a0 | crt_static_init_guard_004ea1a0 |  | start-up | no |
| 1708 | 0x004ea1c0 | crt_atexit_register_004ea1c0 |  | start-up | no |
| 1709 | 0x004ea1d0 | seagull_flock_ctor |  | game | yes |
| 1710 | 0x004ea220 | seagull_flock_scalar_deleting_dtor |  | game | yes |
| 1711 | 0x004ea240 | seagull_flock_dtor |  | game | yes |
| 1712 | 0x004ea280 | seagull_flock_game_init |  | game | yes |
| 1713 | 0x004eb090 | seagull_flock_game_done |  | game | yes |
| 1714 | 0x004eb100 | seagull_flock_on_collision |  | game | yes |
| 1715 | 0x004eb160 | seagull_flock_hit |  | game | yes |
| 1716 | 0x004eb310 | seagull_flock_ai |  | game | yes |
| 1717 | 0x004ec0a0 | vec3_cross_of_edges |  | game | yes |
| 1718 | 0x004ec120 | vec_count_stride_0x5c |  | game | yes |
| 1719 | 0x004ec150 | stl_fill_n_stride_0x5c |  | library | no |
| 1720 | 0x004ec180 | crt_static_init_guard_004ec180 |  | start-up | no |
| 1721 | 0x004ec1a0 | crt_atexit_register_004ec1a0 |  | start-up | no |
| 1722 | 0x004ec1b0 | pursuit_event_ctor | C_sledovacka::{ctor} | game | yes |
| 1723 | 0x004ec1e0 | pursuit_event_set_change_tables | C_sledovacka::EnableChangeTables | game | yes |
| 1724 | 0x004ec1f0 | pursuit_event_init | C_sledovacka::Init | game | yes |
| 1725 | 0x004ec4f0 | pursuit_event_done | C_sledovacka::Done | game | yes |
| 1726 | 0x004ec590 | pursuit_event_is_car_chased | C_sledovacka::HoniMiHoNekdoZKanclu | game | yes |
| 1727 | 0x004ec5f0 | pursuit_event_dispatch_pursuit_vehicle | C_sledovacka::AddCarHunt | game | yes |
| 1728 | 0x004ec980 | pursuit_event_dispatch_escape_vehicle | C_sledovacka::AddCarEscape | game | yes |
| 1729 | 0x004ed0b0 | pursuit_event_dispatch_move_to_vehicle | C_sledovacka::AddCarMoveTo | game | yes |
| 1730 | 0x004edac0 | pursuit_event_remove_vehicle | C_sledovacka::RemoveCar | game | yes |
| 1731 | 0x004edc20 | pursuit_event_recompile_path | C_sledovacka::RecompilePath | game | yes |
| 1732 | 0x004ee740 | pursuit_event_prepare_path | C_sledovacka::PreparePath | game | yes |
| 1733 | 0x004ee900 | pursuit_event_tick_driver | C_sledovacka::TickDriver | game | yes |
| 1734 | 0x004efcf0 | pursuit_event_tick | C_sledovacka::Tick | game | yes |
| 1735 | 0x004f4470 | pursuit_event_record_get_action_status_by_vehicle | C_sledovacka::ActionStatus | game | yes |
| 1736 | 0x004f44d0 | pursuit_event_record_set_action_status_by_vehicle | C_sledovacka::SetActionStatus | game | yes |
| 1737 | 0x004f4530 | pursuit_event_record_get_mode_by_vehicle | C_sledovacka::GetVoleMode | game | yes |
| 1738 | 0x004f4590 | pursuit_event_drop_actor_references | C_sledovacka::VypicujMiToyotu | game | yes |
| 1739 | 0x004f46c0 | i3d_frame_get_world_matrix_ptr |  | game | yes |
| 1740 | 0x004f46e0 | pursuit_event_record_is_chase_tracking_by_vehicle | C_sledovacka::DevaaateeeZasNeznaCas | game | yes |
| 1741 | 0x004f4760 | pursuit_event_save_game_get_size | C_sledovacka::SaveGameGetSize | game | yes |
| 1742 | 0x004f4870 | pursuit_event_save_game_save | C_sledovacka::SaveGameSave | game | yes |
| 1743 | 0x004f4dc0 | pursuit_event_save_game_load | C_sledovacka::SaveGameLoad | game | yes |
| 1744 | 0x004f5570 | std_vector2_insert_one |  | library | no |
| 1745 | 0x004f5710 | std_vector2_size |  | library | no |
| 1746 | 0x004f5730 | std_vector2_erase_one |  | library | no |
| 1747 | 0x004f5770 | std_vector44_size |  | library | no |
| 1748 | 0x004f57a0 | std_vector44_at |  | library | no |
| 1749 | 0x004f57c0 | actor_is_death_processed |  | game | yes |
| 1750 | 0x004f57d0 | actor_is_in_camera_sector |  | game | yes |
| 1751 | 0x004f57e0 | driver_path_node_at |  | game | no |
| 1752 | 0x004f5800 | std_vector70_insert_one |  | library | no |
| 1753 | 0x004f5a30 | vehicle_get_engine_on |  | game | no |
| 1754 | 0x004f5a40 | vehicle_set_automatic_gearbox |  | game | no |
| 1755 | 0x004f5a50 | vehicle_set_horn |  | game | no |
| 1756 | 0x004f5a60 | vehicle_get_siren |  | game | no |
| 1757 | 0x004f5a70 | vehicle_is_throttle_applied |  | game | no |
| 1758 | 0x004f5aa0 | vehicle_get_up_axis |  | game | no |
| 1759 | 0x004f5ab0 | vehicle_get_wheel_count |  | game | no |
| 1760 | 0x004f5ac0 | vehicle_get_wheel_at |  | game | no |
| 1761 | 0x004f5ad0 | car_set_condition_channel |  | game | no |
| 1762 | 0x004f5af0 | std_vector2_insert_at |  | library | no |
| 1763 | 0x004f5d00 | std_vector44_insert_one |  | library | no |
| 1764 | 0x004f5f10 | std_vector70_erase_range |  | library | no |
| 1765 | 0x004f5f60 | stl_copy_range_stride2 |  | library | no |
| 1766 | 0x004f5f90 | stl_fill_n_stride2 |  | library | no |
| 1767 | 0x004f5fc0 | stl_copy_range_stride8 |  | library | no |
| 1768 | 0x004f5ff0 | stl_fill_n_stride8 |  | library | no |
| 1769 | 0x004f6020 | stl_fill_n_stride44 |  | library | no |
| 1770 | 0x004f6050 | array_copy_u16 |  | game | yes |
| 1771 | 0x004f6070 | stl_copy_range_stride70 |  | library | no |
| 1772 | 0x004f60a0 | stl_copy_one_stride2 |  | library | no |
| 1773 | 0x004f60b0 | crt_static_init_guard_004f60b0 |  | start-up | no |
| 1774 | 0x004f60d0 | crt_atexit_register_004f60d0 |  | start-up | no |
| 1775 | 0x004f60e0 | smoke_trail_ctor | C_smoke_trail::{ctor} | game | yes |
| 1776 | 0x004f6110 | smoke_trail_scalar_deleting_dtor |  | game | yes |
| 1777 | 0x004f6130 | smoke_trail_dtor | C_smoke_trail::{dtor} | game | yes |
| 1778 | 0x004f6140 | smoke_trail_ai_tick | C_smoke_trail::AI | game | yes |
| 1779 | 0x004f61b0 | smoke_trail_update | C_smoke_trail::Update | game | yes |
| 1780 | 0x004f61d0 | thunk_bottle_net_apply_remote_state | C_smoke_trail::NetDirect | jump stub | yes |
| 1781 | 0x004f61e0 | smoke_trail_game_init | C_smoke_trail::GameInit | game | yes |
| 1782 | 0x004f6240 | smoke_trail_game_done | C_smoke_trail::GameDone | game | yes |
| 1783 | 0x004f6270 | crt_static_init_guard_004f6270 |  | start-up | no |
| 1784 | 0x004f6290 | crt_atexit_register_004f6290 |  | start-up | no |
| 1785 | 0x004f62a0 | crt_static_init_004f62a0 |  | library | no |
| 1786 | 0x004f62b0 | crt_static_ctor_004f62b0 |  | library | no |
| 1787 | 0x004f62d0 | crt_atexit_register_004f62d0 |  | start-up | no |
| 1788 | 0x004f62e0 | traffic_adopted_elements_static_dtor |  | start-up | no |
| 1789 | 0x004f6320 | crt_static_init_004f6320 |  | library | no |
| 1790 | 0x004f6330 | crt_static_ctor_004f6330 |  | library | no |
| 1791 | 0x004f6350 | crt_atexit_register_004f6350 |  | start-up | no |
| 1792 | 0x004f6360 | traffic_bridge_slots_static_dtor |  | start-up | no |
| 1793 | 0x004f63a0 | crt_static_init_004f63a0 |  | library | no |
| 1794 | 0x004f63b0 | crt_static_ctor_004f63b0 |  | library | no |
| 1795 | 0x004f63d0 | crt_atexit_register_004f63d0 |  | start-up | no |
| 1796 | 0x004f63e0 | traffic_car_registry_static_dtor |  | start-up | no |
| 1797 | 0x004f6420 | crt_static_init_004f6420 |  | library | no |
| 1798 | 0x004f6430 | crt_static_ctor_004f6430 |  | library | no |
| 1799 | 0x004f6450 | crt_atexit_register_004f6450 |  | start-up | no |
| 1800 | 0x004f6460 | traffic_parking_cars_static_dtor |  | start-up | no |
| 1801 | 0x004f64a0 | crt_static_init_004f64a0 |  | library | no |
| 1802 | 0x004f64b0 | crt_static_ctor_004f64b0 |  | library | no |
| 1803 | 0x004f64d0 | crt_atexit_register_004f64d0 |  | start-up | no |
| 1804 | 0x004f64e0 | traffic_stolen_cars_static_dtor |  | start-up | no |
| 1805 | 0x004f6520 | crt_static_init_004f6520 |  | library | no |
| 1806 | 0x004f6530 | crt_static_ctor_004f6530 |  | library | no |
| 1807 | 0x004f6550 | crt_atexit_register_004f6550 |  | start-up | no |
| 1808 | 0x004f6560 | traffic_mafia_crews_static_dtor |  | start-up | no |
| 1809 | 0x004f65a0 | traffic_car_ctor | C_traffic_car::{ctor} | game | no |
| 1810 | 0x004f6610 | traffic_car_scalar_deleting_dtor |  | game | no |
| 1811 | 0x004f6630 | traffic_car_dtor | C_traffic_car::{dtor} | game | no |
| 1812 | 0x004f6660 | traffic_car_init | C_traffic_car::Init | game | no |
| 1813 | 0x004f66b0 | traffic_car_change_state | C_traffic_car::ChangeState | game | no |
| 1814 | 0x004f67e0 | traffic_car_registry_set_hidden | C_traffic_car::Scipni | game | no |
| 1815 | 0x004f6900 | traffic_car_duplicate_from | C_traffic_car::DuplicateFrom | game | no |
| 1816 | 0x004f69c0 | traffic_car_save_data | C_traffic_car::SaveData | game | no |
| 1817 | 0x004f6af0 | traffic_car_load_data | C_traffic_car::LoadData | game | no |
| 1818 | 0x004f6ef0 | traffic_car_collision | C_traffic_car::Collision | game | no |
| 1819 | 0x004f6f00 | traffic_car_deactivate_element | C_traffic_car::DeactivateElem | game | no |
| 1820 | 0x004f76c0 | traffic_car_element_dtor |  | game | yes |
| 1821 | 0x004f76d0 | traffic_car_activate_elements | C_traffic_car::ActivateElems | game | no |
| 1822 | 0x004faf30 | vec2_scale_to |  | game | yes |
| 1823 | 0x004faf50 | vec2_add_in_place |  | game | yes |
| 1824 | 0x004faf70 | vec2_sub_to |  | game | yes |
| 1825 | 0x004faf90 | vec2_line_intersect |  | game | yes |
| 1826 | 0x004fb000 | traffic_car_get_next_pos_info | C_traffic_car::GetNewPosInfo | game | no |
| 1827 | 0x004fb4e0 | traffic_car_find_last_crossing | C_traffic_car::FindLastCrossing | game | no |
| 1828 | 0x004fba80 | traffic_car_ai | C_traffic_car::AI | game | no |
| 1829 | 0x004feef0 | traffic_car_prepare_next_direction | C_traffic_car::PrepareNextDir | game | no |
| 1830 | 0x004ffc50 | traffic_car_clear_lane_blocking | C_traffic_car::ClearBlocking | game | no |
| 1831 | 0x004ffce0 | traffic_car_lock_crossing | C_traffic_car::LockCrossing | game | no |
| 1832 | 0x005010b0 | traffic_car_update | C_traffic_car::Update | game | no |
| 1833 | 0x005012e0 | traffic_car_game_init | C_traffic_car::GameInit | game | no |
| 1834 | 0x00503e40 | traffic_car_element_ctor |  | game | no |
| 1835 | 0x00503e50 | traffic_car_game_done | C_traffic_car::GameDone | game | no |
| 1836 | 0x005042c0 | traffic_car_release_stolen_car | C_traffic_car::Corovacka | game | no |
| 1837 | 0x00504380 | traffic_car_get_parking_cars | C_traffic_car::GetParkingCars | game | no |
| 1838 | 0x00504390 | traffic_car_seat_pedestrian_as_driver | C_traffic_car::ChodDoRici | game | no |
| 1839 | 0x00504780 | traffic_car_activate_or_spawn_pursuit_vehicles | C_traffic_car::HulaaaaaMuf | game | no |
| 1840 | 0x005052a0 | traffic_car_on_collision_try_register_assault_on_police_car | C_traffic_car::CoDelasTyCuraku | game | no |
| 1841 | 0x00505310 | traffic_car_on_collision_try_register_assault_on_gang_car | C_traffic_car::CoDelasTyCuraku1 | game | no |
| 1842 | 0x005053a0 | traffic_car_release_cop_car_slot | C_traffic_car::ChlupatejVystrik | game | no |
| 1843 | 0x005053c0 | traffic_car_release_mafia_car_slot | C_traffic_car::MafianVystrik | game | no |
| 1844 | 0x005053e0 | traffic_car_spawn_mafia_pursuit_car | C_traffic_car::Krles | game | no |
| 1845 | 0x00506130 | traffic_car_take_over_cruising_car | C_traffic_car::SebraliMiKaaaruSvine | game | no |
| 1846 | 0x00506760 | traffic_car_get_bridge_car_count | C_traffic_car::GetBridgeCarCount | game | no |
| 1847 | 0x005067f0 | traffic_car_is_possible_coll | C_traffic_car::IsPossibleColl | game | no |
| 1848 | 0x00506900 | traffic_car_hit | C_traffic_car::Hit | game | no |
| 1849 | 0x00506b60 | traffic_car_find_car_heading_at_point | C_traffic_car::ChcesMeSejmout | game | no |
| 1850 | 0x00506bb0 | traffic_car_deactivate_adopted_elements | C_traffic_car::TakATedSiVasKupim_Vsecky | game | no |
| 1851 | 0x00506c00 | traffic_car_kill_occupant_on_hit | C_traffic_car::DostalJsemRanuKachlou | game | no |
| 1852 | 0x00506cf0 | traffic_car_adopt_car_with_new_driver | C_traffic_car::NoTakMiTedaDajTuPleckuJaJuOdvezu | game | no |
| 1853 | 0x00507cc0 | traffic_car_destroy_crew_for_car | C_traffic_car::VypraskeeeKaaaru | game | no |
| 1854 | 0x00507f80 | traffic_car_save_game_get_size | C_traffic_car::SaveGameGetSize | game | no |
| 1855 | 0x00507f90 | traffic_car_save_game_save | C_traffic_car::SaveGameSave | game | no |
| 1856 | 0x00507fc0 | traffic_car_save_game_load | C_traffic_car::SaveGameLoad | game | no |
| 1857 | 0x00507ff0 | road_crossing_vector_size |  | game | yes |
| 1858 | 0x00508020 | lockcross_vector_size |  | game | yes |
| 1859 | 0x00508050 | lockcross_vector_erase |  | game | yes |
| 1860 | 0x005080b0 | lockcross_vector_clear |  | game | yes |
| 1861 | 0x005080f0 | stl_copy_range_stride_0x22 |  | library | no |
| 1862 | 0x00508120 | crt_static_init_guard_00508120 |  | start-up | no |
| 1863 | 0x00508140 | crt_atexit_register_00508140 |  | start-up | no |
| 1864 | 0x00508150 | railway_switch_ctor | C_turnout::{ctor} | game | yes |
| 1865 | 0x00508260 | railway_switch_scalar_deleting_dtor |  | game | yes |
| 1866 | 0x00508280 | railway_switch_dtor | C_turnout::{dtor} | game | yes |
| 1867 | 0x00508290 | railway_switch_save_data | C_turnout::SaveData | game | yes |
| 1868 | 0x005083f0 | railway_switch_load_data | C_turnout::LoadData | game | yes |
| 1869 | 0x00508620 | railway_switch_duplicate_from | C_turnout::DuplicateFrom | game | yes |
| 1870 | 0x005086b0 | railway_switch_game_init | C_turnout::GameInit | game | yes |
| 1871 | 0x00508b30 | railway_switch_game_done | C_turnout::GameDone | game | yes |
| 1872 | 0x00508c00 | railway_switch_ai | C_turnout::AI | game | yes |
| 1873 | 0x00508dd0 | railway_switch_update | C_turnout::Update | game | yes |
| 1874 | 0x00509000 | railway_switch_start_switching | C_turnout::Start | game | yes |
| 1875 | 0x00509050 | railway_switch_set_coll_pos | C_turnout::SetCollPos | game | yes |
| 1876 | 0x00509170 | railway_switch_get_web_nodes | C_turnout::NodesOK | game | yes |
| 1877 | 0x00509200 | railway_switch_save_game_get_size | C_turnout::SaveGameGetSize | game | yes |
| 1878 | 0x00509210 | railway_switch_save_game_save | C_turnout::SaveGameSave | game | yes |
| 1879 | 0x00509250 | railway_switch_save_game_load | C_turnout::SaveGameLoad | game | yes |
| 1880 | 0x00509400 | crt_static_init_guard_00509400 |  | start-up | no |
| 1881 | 0x00509420 | crt_atexit_register_00509420 |  | start-up | no |
| 1882 | 0x00509430 | thunk_stub_noop_cdecl_00509440 |  | jump stub | yes |
| 1883 | 0x00509440 | stub_noop_cdecl_00509440 |  | empty | yes |
| 1884 | 0x00509450 | crt_static_init_00509450 |  | library | no |
| 1885 | 0x00509460 | vehicle_tyre_list_static_ctor |  | start-up | no |
| 1886 | 0x00509480 | crt_atexit_register_00509480 |  | start-up | no |
| 1887 | 0x00509490 | vehicle_tyre_list_static_dtor |  | start-up | no |
| 1888 | 0x005094d0 | crt_static_init_005094d0 |  | library | no |
| 1889 | 0x005094e0 | vehicle_material_list_static_ctor |  | start-up | no |
| 1890 | 0x00509500 | crt_atexit_register_00509500 |  | start-up | no |
| 1891 | 0x00509510 | vehicle_material_list_static_dtor |  | start-up | no |
| 1892 | 0x00509550 | crt_static_init_00509550 |  | library | no |
| 1893 | 0x00509560 | vehicle_particle_list_static_ctor |  | start-up | no |
| 1894 | 0x00509580 | crt_atexit_register_00509580 |  | start-up | no |
| 1895 | 0x00509590 | vehicle_particle_list_static_dtor |  | start-up | no |
| 1896 | 0x005095d0 | crt_static_init_005095d0 |  | library | no |
| 1897 | 0x005095e0 | vehicle_projector_sector_list_static_ctor |  | start-up | no |
| 1898 | 0x00509600 | crt_atexit_register_00509600 |  | start-up | no |
| 1899 | 0x00509610 | vehicle_projector_sector_list_static_dtor |  | start-up | no |
| 1900 | 0x00509650 | crt_static_init_00509650 |  | library | no |
| 1901 | 0x00509660 | vehicle_sound_sector_list_static_ctor |  | start-up | no |
| 1902 | 0x00509680 | crt_atexit_register_00509680 |  | start-up | no |
| 1903 | 0x00509690 | vehicle_sound_sector_list_static_dtor |  | start-up | no |
| 1904 | 0x005096d0 | vehicle_ctor | C_Vehicle::{ctor} | game | no |
| 1905 | 0x00509bb0 | vehicle_init | C_Vehicle::Init | game | no |
| 1906 | 0x0050b6f0 | vehicle_init_parts_and_defaults |  | game | no |
| 1907 | 0x0050cc10 | vehicle_init_axes | C_Vehicle::InitAxis | game | no |
| 1908 | 0x0050d0c0 | vehicle_init_lights | C_Vehicle::InitLights | game | no |
| 1909 | 0x0050db60 | vehicle_dtor | C_Vehicle::{dtor} | game | no |
| 1910 | 0x0050e0c0 | vehicle_create_light_projector | C_Vehicle::CreateLightProjector | game | no |
| 1911 | 0x0050e670 | vehicle_create_special_light_projector | C_Vehicle::CreateSpecialLightProjector | game | no |
| 1912 | 0x0050ee60 | vehicle_deactivate | C_Vehicle::Deactivate | game | no |
| 1913 | 0x0050f140 | vehicle_reset_from_frame | C_Vehicle::Reset1 | game | no |
| 1914 | 0x0050f7f0 | vehicle_reset | C_Vehicle::Reset | game | no |
| 1915 | 0x00510150 | vehicle_game_init | C_Vehicle::GameInit | game | no |
| 1916 | 0x00511890 | vehicle_game_done | C_Vehicle::GameDone | game | no |
| 1917 | 0x00511b50 | vehicle_set_tyres | C_Vehicle::SetTyres | game | no |
| 1918 | 0x00511eb0 | vehicle_close_tyres | C_Vehicle::CloseTyres | game | no |
| 1919 | 0x00511f40 | vehicle_set_materials | C_Vehicle::SetVehicleMaterials | game | no |
| 1920 | 0x00511fb0 | vehicle_close_materials | C_Vehicle::CloseVehicleMaterials | game | no |
| 1921 | 0x00511ff0 | vehicle_set_particles | C_Vehicle::AddParticle | game | no |
| 1922 | 0x005122b0 | vehicle_close_particles | C_Vehicle::CloseParticles | game | no |
| 1923 | 0x00512340 | vehicle_get_wheel_cam_pos | C_Vehicle::GetWheelCamPos | game | no |
| 1924 | 0x005123d0 | vehicle_apply_carinit_params | C_Vehicle::InitCar | game | no |
| 1925 | 0x00517370 | vehicle_get_carinit_params | C_Vehicle::GetInit | game | no |
| 1926 | 0x005173a0 | vehicle_set_gear | C_Vehicle::SetGear | game | no |
| 1927 | 0x00517460 | vehicle_set_power | C_Vehicle::SetPower | game | no |
| 1928 | 0x00517600 | vehicle_set_brake | C_Vehicle::SetBrake | game | no |
| 1929 | 0x00517790 | vehicle_set_clutch | C_Vehicle::SetClutch | game | no |
| 1930 | 0x00517800 | vehicle_set_steer | C_Vehicle::SetSteer | game | no |
| 1931 | 0x005178a0 | vehicle_set_steering_linearity | C_Vehicle::SetSteeringLinearity | game | no |
| 1932 | 0x005178e0 | vehicle_set_engine_on | C_Vehicle::SetEngineOn | game | no |
| 1933 | 0x005179d0 | vehicle_set_speed_limit | C_Vehicle::SetSpeedLimit | game | no |
| 1934 | 0x00517a10 | vehicle_set_fuel | C_Vehicle::SetFuel | game | no |
| 1935 | 0x00517a40 | vehicle_set_handbrake | C_Vehicle::SetHandbrake | game | no |
| 1936 | 0x00517ab0 | vehicle_enable_sounds | C_Vehicle::EnableSounds | game | no |
| 1937 | 0x00517ae0 | vehicle_set_cut_time | C_Vehicle::SetCutTime | game | no |
| 1938 | 0x00517b10 | vehicle_apply_external_impulse | C_Vehicle::ExternalImpuls | game | no |
| 1939 | 0x00517f00 | vehicle_apply_external_force | C_Vehicle::ExternalForce | game | no |
| 1940 | 0x005180a0 | vehicle_do_collision | C_Vehicle::DoCollision | game | no |
| 1941 | 0x00518500 | vehicle_get_contact_impulse_terms | C_Vehicle::GetRVelMassJ | game | no |
| 1942 | 0x00518670 | vehicle_get_head_pos | C_Vehicle::GetHeadPos | game | no |
| 1943 | 0x00518680 | vehicle_get_max_engine_torque_at_rpm | C_Vehicle::_GetMaxMomentByRot | game | no |
| 1944 | 0x00518730 | vehicle_set_seat_mass | C_Vehicle::SetSeatMass | game | no |
| 1945 | 0x00518a90 | vehicle_encode_position | C_Vehicle::CodePos | game | no |
| 1946 | 0x00518b40 | vehicle_decode_position | C_Vehicle::DecodePos | game | no |
| 1947 | 0x00518c10 | vehicle_get_part_name_tag | C_Vehicle::CodeIndexDan | game | no |
| 1948 | 0x00518d10 | vehicle_find_part_by_name_tag | C_Vehicle::DecodeIndexDan | game | no |
| 1949 | 0x00518d70 | vehicle_encode_part_position |  | game | no |
| 1950 | 0x00518f70 | vehicle_find_part_at_encoded_position |  | game | no |
| 1951 | 0x005195e0 | vehicle_get_engine_rpm | C_Vehicle::GetRotations | game | no |
| 1952 | 0x00519600 | vehicle_is_unstable | C_Vehicle::IsVehicleUnstable | game | no |
| 1953 | 0x00519610 | vehicle_get_size | C_Vehicle::GetVehicleSize | game | no |
| 1954 | 0x00519630 | vehicle_get_pivot_pos | C_Vehicle::GetVehiclePivotPos | game | no |
| 1955 | 0x00519650 | vehicle_lock | C_Vehicle::LockVehicle | game | no |
| 1956 | 0x00519690 | vehicle_set_projector_size | C_Vehicle::SetProjectorSize | game | no |
| 1957 | 0x00519a70 | vehicle_open_door | C_Vehicle::OpenDoor | game | no |
| 1958 | 0x00519b10 | vehicle_set_max_door_angle | C_Vehicle::SetMaxDoorAngle | game | no |
| 1959 | 0x00519b30 | vehicle_set_door_open_speed | C_Vehicle::SetSpeedDoorOpen | game | no |
| 1960 | 0x00519b60 | vehicle_set_special_dynamic_colls | C_Vehicle::SetSpecialDynamicColls | game | no |
| 1961 | 0x00519d30 | vehicle_set_dynamic_colls_off | C_Vehicle::SetDynamicCollsOn | game | no |
| 1962 | 0x00519e50 | vehicle_update_cached_transform | C_Vehicle::UpdateImportantVariables | game | no |
| 1963 | 0x0051a150 | vehicle_clear_body_coll_add_track | C_Vehicle::ClearBodyCollAddTrack | game | no |
| 1964 | 0x0051a250 | vehicle_add_projector_lights_to_sectors | C_Vehicle::AddProjectorLightsToSectors | game | no |
| 1965 | 0x0051a3b0 | vehicle_remove_projector_lights_from_sectors | C_Vehicle::DeleteProjectorLightsFromSectors | game | no |
| 1966 | 0x0051a520 | vehicle_register_projector_light_sector | C_Vehicle::AddSectorForProjectorLights | game | no |
| 1967 | 0x0051a720 | vehicle_register_sound_sector | C_Vehicle::AddSectorForSounds | game | no |
| 1968 | 0x0051a920 | vehicle_settle | C_Vehicle::CalmVehicle | game | no |
| 1969 | 0x0051aac0 | vehicle_get_save_state_size | C_Vehicle::GetVehicleStateSize | game | no |
| 1970 | 0x0051ad90 | vehicle_save_state | C_Vehicle::SaveVehicleState | game | no |
| 1971 | 0x0051ba40 | vehicle_load_state | C_Vehicle::LoadVehicleState | game | no |
| 1972 | 0x0051ccf0 | vehicle_cb_enum_objects | CbEnumObj | game | no |
| 1973 | 0x0051cdc0 | vehicle_cb_enum_one_object | CbEnumObj1 | game | no |
| 1974 | 0x0051cdd0 | vehicle_cb_enum_object_list | CbEnumObj6 | game | no |
| 1975 | 0x0051cf80 | vehicle_cb_enum_body_colls | CbEnumBodyColl | game | no |
| 1976 | 0x0051d280 | vehicle_body_coll_attach_to_parent | IsParent | game | no |
| 1977 | 0x0051d330 | vehicle_colbody_head_dtor | C_Vehicle::ReleaseBodyColls | game | no |
| 1978 | 0x0051d3b0 | vehicle_collect_coll_spheres | EnumColSphere | game | no |
| 1979 | 0x0051d440 | vehicle_cb_enum_coll_sphere | CbEnumCollsActiveSphere | game | no |
| 1980 | 0x0051d710 | vehicle_prepare_body_colls | C_Vehicle::PrepareBodyColls | game | no |
| 1981 | 0x0051d9a0 | vehicle_cb_enum_deform_zones | CbEnumDeform | game | no |
| 1982 | 0x0051ddf0 | vehicle_set_callback_collision_info | C_Vehicle::SetCallbackACI | game | no |
| 1983 | 0x0051de00 | vehicle_set_callback_collision | C_Vehicle::SetCallbackCC | game | no |
| 1984 | 0x0051de10 | vehicle_set_callback_collision_quiet | C_Vehicle::SetCallbackCC1 | game | no |
| 1985 | 0x0051de20 | vehicle_set_callback_actor_filter | C_Vehicle::SetCallbackAF | game | no |
| 1986 | 0x0051de30 | vehicle_set_callback_was_collision | C_Vehicle::SetCallbackWC | game | no |
| 1987 | 0x0051de40 | vehicle_set_callback_prepare_dropout | C_Vehicle::SetCallbackPD | game | no |
| 1988 | 0x0051de50 | vehicle_set_callback_prepare_wheel_dropout | C_Vehicle::SetCallbackPDW | game | no |
| 1989 | 0x0051de60 | vehicle_set_callback_break_glass | C_Vehicle::SetCallbackBG | game | no |
| 1990 | 0x0051de70 | vehicle_set_callback_wake_up | C_Vehicle::SetCallbackWU | game | no |
| 1991 | 0x0051de80 | vehicle_set_callback_body_collision_filter | C_Vehicle::SetCallbackCFB | game | no |
| 1992 | 0x0051de90 | vehicle_set_callback_wheel_collision_filter | C_Vehicle::SetCallbackCFW | game | no |
| 1993 | 0x0051dea0 | vehicle_set_callback_deform_part | C_Vehicle::SetCallbackDVP | game | no |
| 1994 | 0x0051deb0 | vehicle_set_callback_repair | C_Vehicle::SetCallbackVR | game | no |
| 1995 | 0x0051dec0 | vehicle_colbody_head_vector_destroy |  | game | no |
| 1996 | 0x0051df00 | std_vector18_insert_at |  | library | no |
| 1997 | 0x0051e100 | vehicle_door_list_insert_at |  | game | no |
| 1998 | 0x0051e310 | vehicle_door_list_size |  | game | no |
| 1999 | 0x0051e340 | vehicle_colbody_head_vector_insert_n |  | game | no |
| 2000 | 0x0051e6d0 | std_vector20_insert_n |  | library | no |
| 2001 | 0x0051e970 | std_vector24_insert_n |  | library | no |
| 2002 | 0x0051ec70 | std_vector1c_insert_n |  | library | no |
| 2003 | 0x0051ef90 | vehicle_special_coll_list_insert_n |  | game | no |
| 2004 | 0x0051f290 | std_vector34_uninit_copy |  | library | no |
| 2005 | 0x0051f2d0 | std_vector34_uninit_fill_n |  | library | no |
| 2006 | 0x0051f300 | std_vector1c_copy_range |  | library | no |
| 2007 | 0x0051f330 | vehicle_special_coll_list_copy_range |  | game | no |
| 2008 | 0x0051f360 | vehicle_colbody_head_copy |  | game | no |
| 2009 | 0x0051f520 | std_vector20_construct_copy |  | library | no |
| 2010 | 0x0051f540 | vehicle_deform_zone_copy |  | game | no |
| 2011 | 0x0051f560 | vehicle_colbody_sphere_vector_copy_assign |  | game | no |
| 2012 | 0x0051f7a0 | vehicle_colbody_head_scalar_deleting_dtor |  | game | no |
| 2013 | 0x0051f7c0 | vehicle_coll_sphere_list_copy_assign |  | game | no |
| 2014 | 0x0051fa20 | vehicle_colbody_head_vector_copy_assign |  | game | no |
| 2015 | 0x0051fca0 | vehicle_coll_sphere_list_copy_range |  | game | no |
| 2016 | 0x0051fcd0 | crt_static_init_guard_0051fcd0 |  | start-up | no |
| 2017 | 0x0051fcf0 | crt_atexit_register_0051fcf0 |  | start-up | no |
| 2018 | 0x0051fd00 | vehicle_emit_wheel_skid_segment | C_Vehicle::Slaif | game | no |
| 2019 | 0x005214e0 | vehicle_end_wheel_skid_segment | C_Vehicle::SlaifEnd | game | no |
| 2020 | 0x00521580 | vehicle_prepare_deform_zone | C_Vehicle::PrepareDeformZone | game | no |
| 2021 | 0x005219a0 | vehicle_init_deform_glass_texture | C_Vehicle::InitDeformGlassTexture | game | no |
| 2022 | 0x00521a40 | vehicle_init_deform | C_Vehicle::InitDeform | game | no |
| 2023 | 0x00521d30 | vehicle_init_damage | C_Vehicle::InitDamage | game | no |
| 2024 | 0x00521e60 | vehicle_deform | C_Vehicle::Deform | game | no |
| 2025 | 0x00522dd0 | vehicle_switch_special_projector_texture | C_Vehicle::SwitchSpecialProjectorTexture | game | no |
| 2026 | 0x00522ec0 | vehicle_deform_glass | C_Vehicle::DeformGlass | game | no |
| 2027 | 0x00522f70 | vehicle_apply_damage | C_Vehicle::DamageVehicle | game | no |
| 2028 | 0x00523090 | vehicle_update_axis | C_Vehicle::UpdateAxis | game | no |
| 2029 | 0x00523fa0 | vehicle_animate_doors | C_Vehicle::DoDoors | game | no |
| 2030 | 0x005242d0 | vehicle_open_window | C_Vehicle::OpenWindow | game | no |
| 2031 | 0x00524320 | vehicle_animate_windows | C_Vehicle::DoWindows | game | no |
| 2032 | 0x005244d0 | vehicle_is_window_open | C_Vehicle::IsWindowOpen | game | no |
| 2033 | 0x00524520 | vehicle_apply_light_state | C_Vehicle::DoLights | game | no |
| 2034 | 0x005289c0 | i3d_frame_get_local_forward_normalized |  | game | yes |
| 2035 | 0x00528b70 | i3d_frame_get_parent_ptr |  | game | yes |
| 2036 | 0x00528b80 | vehicle_update_strips | C_Vehicle::UpdateStrips | game | no |
| 2037 | 0x0052a1b0 | vehicle_update_motor_particles | C_Vehicle::UpdateMotorParticles | game | no |
| 2038 | 0x0052a670 | vehicle_update_steering_wheels | C_Vehicle::UpdateSteeringWheels | game | no |
| 2039 | 0x0052aa30 | vehicle_update_rotation_wheels | C_Vehicle::UpdateRotationWheels | game | no |
| 2040 | 0x0052af10 | vehicle_update_wheel_particles | C_Vehicle::UpdateWheelParticles | game | no |
| 2041 | 0x0052b8a0 | vehicle_update_exhaust_particles | C_Vehicle::UpdateExhaustParticles | game | no |
| 2042 | 0x0052bf20 | vehicle_emit_body_collision_particles | C_Vehicle::UpdateBodyParticles | game | no |
| 2043 | 0x0052c350 | vehicle_light_at |  | game | no |
| 2044 | 0x0052c360 | vehicle_special_projector_at |  | game | no |
| 2045 | 0x0052c380 | crt_static_init_guard_0052c380 |  | start-up | no |
| 2046 | 0x0052c3a0 | crt_atexit_register_0052c3a0 |  | start-up | no |
| 2047 | 0x0052c3b0 | vehicle_tick_drivetrain | C_Vehicle::Tick | game | no |
| 2048 | 0x0052d480 | vehicle_update_visuals | C_Vehicle::Update | game | no |
| 2049 | 0x0052dfa0 | vehicle_compute_motor_force | C_Vehicle::MotorForce | game | no |
| 2050 | 0x0052e220 | vehicle_compute_moment | C_Vehicle::ComputeMoment | game | no |
| 2051 | 0x0052e3c0 | vehicle_update_motor_revs | C_Vehicle::MotorRot | game | no |
| 2052 | 0x0052e6d0 | vehicle_substep_move | C_Vehicle::Engine | game | no |
| 2053 | 0x0052ea80 | vehicle_move | C_Vehicle::Move | game | no |
| 2054 | 0x005334e0 | vehicle_wheel_contact_solve | C_Vehicle::DoWheelsCollision | game | no |
| 2055 | 0x00535610 | vehicle_body_coll_resolve | C_Vehicle::BodyCollision | game | no |
| 2056 | 0x00537300 | vehicle_body_coll_sphere_sort_list_static_dtor |  | start-up | no |
| 2057 | 0x00537320 | vehicle_body_coll_head_sort_list_static_dtor |  | start-up | no |
| 2058 | 0x00537340 | std_vector74_size |  | library | no |
| 2059 | 0x00537370 | std_vector8_erase_range |  | library | no |
| 2060 | 0x005373b0 | crt_static_init_guard_005373b0 |  | start-up | no |
| 2061 | 0x005373d0 | crt_atexit_register_005373d0 |  | start-up | no |
| 2062 | 0x005373e0 | vehicle_init_sounds | C_Vehicle::InitSounds | game | no |
| 2063 | 0x00537880 | vehicle_add_sounds_to_sectors | C_Vehicle::AddSoundsToSectors | game | no |
| 2064 | 0x00537d50 | vehicle_remove_sounds_from_sectors | C_Vehicle::DeleteSoundsFromSectors | game | no |
| 2065 | 0x00538220 | vehicle_update_engine_sound | C_Vehicle::EngineSnd | game | no |
| 2066 | 0x005385b0 | vehicle_update_engine_pitch | C_Vehicle::EngineFreq | game | no |
| 2067 | 0x00539550 | vehicle_update_environment_sound | C_Vehicle::EnvironmentalSnd | game | no |
| 2068 | 0x005398d0 | vehicle_update_flat_tyre_sound | C_Vehicle::CrashTyreSnd | game | no |
| 2069 | 0x00539c60 | vehicle_update_skid_sound | C_Vehicle::SkidSnd | game | no |
| 2070 | 0x00539f80 | vehicle_play_gear_change_sound | C_Vehicle::GearSnd | game | no |
| 2071 | 0x0053a080 | vehicle_play_handbrake_sound | C_Vehicle::HandBrake | game | no |
| 2072 | 0x0053a120 | vehicle_play_engine_start_fail_sound | C_Vehicle::EngineSndNFS | game | no |
| 2073 | 0x0053a1b0 | vehicle_play_horn_sound | C_Vehicle::HornSnd | game | no |
| 2074 | 0x0053a280 | vehicle_play_siren_sound | C_Vehicle::SirenSnd | game | no |
| 2075 | 0x0053a350 | vehicle_play_tyre_burst_sound | C_Vehicle::TyreBreakSnd | game | no |
| 2076 | 0x0053a410 | vehicle_play_crash_sound | C_Vehicle::CrashSnd | game | no |
| 2077 | 0x0053b0c0 | vehicle_play_wheel_sound | C_Vehicle::WheelSnd | game | no |
| 2078 | 0x0053b120 | vehicle_play_door_sound | C_Vehicle::DoorSnd | game | no |
| 2079 | 0x0053b2c0 | vehicle_stop_motor_sounds | C_Vehicle::MotorSoundOff | game | no |
| 2080 | 0x0053b3f0 | vehicle_stop_all_sounds | C_Vehicle::SoundOff | game | no |
| 2081 | 0x0053b840 | vehicle_set_global_sound_volume |  | game | no |
| 2082 | 0x0053b850 | vehicle_open_sound | C_Vehicle::OpenSnd | game | no |
| 2083 | 0x0053b880 | vehicle_sound_slot_init | C_Vehicle::SoundInit | game | no |
| 2084 | 0x0053bbf0 | vehicle_release_sounds | C_Vehicle::ReleaseSounds | game | no |
| 2085 | 0x0053c1d0 | isnd_source_get_file_name |  | game | yes |
| 2086 | 0x0053c280 | crt_static_init_guard_0053c280 |  | start-up | no |
| 2087 | 0x0053c2a0 | crt_atexit_register_0053c2a0 |  | start-up | no |
| 2088 | 0x0053c2b0 | wagon_ctor | C_wagon::{ctor} | game | yes |
| 2089 | 0x0053c360 | wagon_scalar_deleting_dtor |  | game | yes |
| 2090 | 0x0053c380 | wagon_dtor | C_wagon::{dtor} | game | yes |
| 2091 | 0x0053c400 | folded_actor_init_bool | C_door::Init | game | yes |
| 2092 | 0x0053c420 | wagon_save_game_get_size | C_wagon::SaveGameGetSize | game | yes |
| 2093 | 0x0053c470 | wagon_save_game_save | C_wagon::SaveGameSave | game | yes |
| 2094 | 0x0053c630 | wagon_save_game_load | C_wagon::SaveGameLoad | game | yes |
| 2095 | 0x0053ca50 | wagon_extend_back_node_path | C_wagon::CreateBackVector | game | yes |
| 2096 | 0x0053cc40 | wagon_build_forward_node_path | C_wagon::CreateForwardVector | game | yes |
| 2097 | 0x0053d040 | wagon_node_is_stop_point | C_wagon::IsStopPoint | game | yes |
| 2098 | 0x0053d070 | wagon_distance_to_next_stop | C_wagon::MustStop | game | yes |
| 2099 | 0x0053d2d0 | wagon_find_point_on_back_path | C_wagon::FindBackPos | game | yes |
| 2100 | 0x0053d890 | wagon_apply_spring_sway | C_wagon::SpringProcess | game | yes |
| 2101 | 0x0053dca0 | wagon_ai | C_wagon::AI | game | yes |
| 2102 | 0x0053f360 | wagon_update | C_wagon::Update | game | yes |
| 2103 | 0x0053f7d0 | wagon_game_init | C_wagon::GameInit | game | yes |
| 2104 | 0x00540590 | wagon_collect_wheel_frames | C_wagon::S_hlp$3866C_wagon_cpp::cbEnumFrame | game | yes |
| 2105 | 0x00540620 | wagon_game_done | C_wagon::GameDone | game | yes |
| 2106 | 0x00540770 | wagon_rebuild_all_forward_paths | C_wagon::RecompileNewPath | game | yes |
| 2107 | 0x005407f0 | crt_static_init_guard_005407f0 |  | start-up | no |
| 2108 | 0x00540810 | crt_atexit_register_00540810 |  | start-up | no |
| 2109 | 0x00540820 | thunk_recorder_static_zero_globals |  | start-up | no |
| 2110 | 0x00540830 | recorder_static_zero_globals |  | start-up | no |
| 2111 | 0x00540850 | curve_ease_in_out |  | game | yes |
| 2112 | 0x00540920 | recorder_interp_key_pos_and_pair |  | game | no |
| 2113 | 0x00540ac0 | recorder_interp_key_pos |  | game | no |
| 2114 | 0x00540c30 | recorder_new_track |  | game | no |
| 2115 | 0x00540db0 | recorder_track_reset_fields |  | game | no |
| 2116 | 0x00540de0 | recorder_set_mode |  | game | no |
| 2117 | 0x00540fb0 | recorder_get_mode |  | game | no |
| 2118 | 0x00540fc0 | recorder_set_clock |  | game | no |
| 2119 | 0x005411d0 | recorder_get_source_clock_ms |  | game | no |
| 2120 | 0x005411e0 | recorder_get_playback_clock_ms |  | game | no |
| 2121 | 0x005411f0 | recorder_add_track |  | game | no |
| 2122 | 0x005413f0 | recorder_attach_existing_track |  | game | no |
| 2123 | 0x00541450 | recorder_remove_track |  | game | no |
| 2124 | 0x00541520 | recorder_release_all_key_streams |  | game | no |
| 2125 | 0x00541620 | recorder_has_track |  | game | no |
| 2126 | 0x00541680 | recorder_set_track_active |  | game | no |
| 2127 | 0x005417b0 | recorder_has_track_in_either_list |  | game | no |
| 2128 | 0x00541810 | recorder_snapshot_track_list |  | game | no |
| 2129 | 0x00541a30 | recorder_track_snapshot_static_dtor |  | start-up | no |
| 2130 | 0x00541a50 | recorder_tick_tracks |  | game | no |
| 2131 | 0x00542670 | recorder_track_rewind_cursors |  | game | no |
| 2132 | 0x005426d0 | recorder_track_step_keys_to_clock |  | game | no |
| 2133 | 0x00542790 | recorder_track_stop_and_rewind |  | game | no |
| 2134 | 0x005427b0 | recorder_track_seek_to_clock |  | game | no |
| 2135 | 0x005427f0 | recorder_load_replay_file |  | game | no |
| 2136 | 0x00543040 | recorder_save_replay_file |  | game | no |
| 2137 | 0x00543540 | recorder_advance_clock |  | game | no |
| 2138 | 0x00543620 | recorder_binding_block_size |  | game | no |
| 2139 | 0x005436b0 | recorder_binding_block_write |  | game | no |
| 2140 | 0x00543840 | recorder_binding_block_read |  | game | no |
| 2141 | 0x00543980 | recorder_bind_object_by_name |  | game | no |
| 2142 | 0x005439c0 | recorder_unbind_object_by_name |  | game | no |
| 2143 | 0x00543a00 | recorder_names_ctor |  | game | no |
| 2144 | 0x00543a20 | recorder_names_alloc_id |  | game | no |
| 2145 | 0x00543a30 | recorder_names_append |  | game | no |
| 2146 | 0x00543b50 | recorder_names_find_id |  | game | no |
| 2147 | 0x00543bd0 | recorder_names_find_name_by_id |  | game | no |
| 2148 | 0x00543c10 | recorder_names_get_value_by_id |  | game | no |
| 2149 | 0x00543c50 | recorder_names_set_value_by_id |  | game | no |
| 2150 | 0x00543c90 | recorder_names_get_count |  | game | no |
| 2151 | 0x00543ca0 | recorder_names_clear |  | game | no |
| 2152 | 0x00543cd0 | recorder_names_copy_from_block |  | game | no |
| 2153 | 0x00543d50 | recorder_names_copy_to_block |  | game | no |
| 2154 | 0x00543db0 | recorder_names_read_stdio |  | game | no |
| 2155 | 0x00543e50 | recorder_names_write_stdio |  | game | no |
| 2156 | 0x00543ec0 | recorder_names_read_dta |  | game | no |
| 2157 | 0x00543f60 | recorder_names_reset |  | game | no |
| 2158 | 0x00543f80 | recorder_names_serialized_size |  | game | no |
| 2159 | 0x00543fa0 | recorder_get_or_create_name_id |  | game | no |
| 2160 | 0x00544030 | recorder_load_anim_by_name |  | game | no |
| 2161 | 0x00544190 | recorder_get_object_by_id |  | game | no |
| 2162 | 0x005441c0 | recorder_get_object_by_name |  | game | no |
| 2163 | 0x00544200 | recorder_get_name_for_id |  | game | no |
| 2164 | 0x00544210 | recorder_load_tck |  | game | no |
| 2165 | 0x00544590 | chunk_close | C_chunk::Close | game | yes |
| 2166 | 0x00544680 | recorder_load_anim_for_object |  | game | no |
| 2167 | 0x005447d0 | recorder_motion_track_free_vectors |  | game | no |
| 2168 | 0x00544800 | recorder_rebuild_object_table |  | game | no |
| 2169 | 0x005449f0 | recorder_release_object_table |  | game | no |
| 2170 | 0x00544a60 | recorder_anim_object_free_vectors |  | game | no |
| 2171 | 0x00544a90 | recorder_get_or_create_name_id_direct |  | game | no |
| 2172 | 0x00544ad0 | recorder_get_name_value |  | game | no |
| 2173 | 0x00544ae0 | recorder_set_name_value |  | game | no |
| 2174 | 0x00544af0 | recorder_rewind_timeline_cursor |  | game | no |
| 2175 | 0x00544b00 | recorder_set_timeline_enabled |  | game | no |
| 2176 | 0x00544b10 | recorder_get_timeline_enabled |  | game | no |
| 2177 | 0x00544b20 | recorder_clear_binding_values |  | game | no |
| 2178 | 0x00544b30 | recorder_add_binding_value |  | game | no |
| 2179 | 0x00544b40 | recorder_load_bindings_file |  | game | no |
| 2180 | 0x00544b50 | recorder_detach_object_binding |  | game | no |
| 2181 | 0x00544b60 | recorder_attach_object_binding |  | game | no |
| 2182 | 0x00544b90 | recorder_compact_bindings |  | game | no |
| 2183 | 0x00544ba0 | recorder_end_sequence_and_restore_scene |  | game | no |
| 2184 | 0x00544eb0 | recorder_replay_state_write |  | game | no |
| 2185 | 0x00544f80 | recorder_replay_state_read |  | game | no |
| 2186 | 0x005450e0 | recorder_replay_state_size |  | game | no |
| 2187 | 0x00545110 | recorder_singleton_static_init |  | start-up | no |
| 2188 | 0x00545120 | recorder_singleton_construct |  | game | no |
| 2189 | 0x00545130 | recorder_ctor |  | game | no |
| 2190 | 0x00545320 | recorder_bindings_free_vectors |  | game | no |
| 2191 | 0x00545350 | recorder_singleton_register_atexit |  | game | no |
| 2192 | 0x00545360 | recorder_singleton_destruct |  | game | no |
| 2193 | 0x00545370 | recorder_dtor |  | game | no |
| 2194 | 0x00545460 | recorder_bindings_init |  | game | no |
| 2195 | 0x005454e0 | recorder_bindings_has_key_arena |  | game | no |
| 2196 | 0x005454f0 | recorder_bindings_adopt_key_arena |  | game | no |
| 2197 | 0x00545520 | recorder_bindings_find_by_name |  | game | no |
| 2198 | 0x005455d0 | recorder_bindings_find_by_name_pair |  | game | no |
| 2199 | 0x005456e0 | recorder_bindings_remove_for_object |  | game | no |
| 2200 | 0x005457b0 | recorder_bindings_clear_all |  | game | no |
| 2201 | 0x00545840 | recorder_bindings_release_key_arena |  | game | no |
| 2202 | 0x005458b0 | recorder_bindings_compact_and_rebind |  | game | no |
| 2203 | 0x005459c0 | recorder_bindings_clear_values |  | game | no |
| 2204 | 0x005459f0 | recorder_bindings_add_value |  | game | no |
| 2205 | 0x00545c30 | recorder_bindings_bind_track_by_name |  | game | no |
| 2206 | 0x00545f50 | recorder_add_track_binding |  | game | no |
| 2207 | 0x005461c0 | recorder_bindings_load_file |  | game | no |
| 2208 | 0x00546430 | recorder_bindings_detach_object |  | game | no |
| 2209 | 0x005464a0 | recorder_bindings_attach_object |  | game | no |
| 2210 | 0x00546510 | recorder_open_speech_sound_for_text_id |  | game | no |
| 2211 | 0x005465f0 | recorder_get_constant_5 |  | game | no |
| 2212 | 0x00546600 | recorder_set_overlay_texture |  | game | no |
| 2213 | 0x00546630 | recorder_rebind_speaker_channel |  | game | no |
| 2214 | 0x00546660 | recorder_tick_speech |  | game | no |
| 2215 | 0x00546670 | recorder_open_synced_stream |  | game | no |
| 2216 | 0x005466d0 | recorder_set_stream_time_base |  | game | no |
| 2217 | 0x005466e0 | recorder_sync_stream_to_clock |  | game | no |
| 2218 | 0x00546790 | recorder_stop |  | game | no |
| 2219 | 0x005467c0 | recorder_is_sequence_running |  | game | no |
| 2220 | 0x005467e0 | stl_vector_ctor_with_allocator |  | library | no |
| 2221 | 0x00546810 | chunk_open_stack_free |  | game | yes |
| 2222 | 0x00546840 | stl_copy_stride_0x58 |  | library | no |
| 2223 | 0x00546880 | stl_fill_n_stride_0x58 |  | library | no |
| 2224 | 0x005468b0 | stl_copy_stride_0x28 |  | library | no |
| 2225 | 0x005468f0 | stl_fill_n_stride_0x28 |  | library | no |
| 2226 | 0x00546920 | stl_copy_stride_0x24_00546920 |  | library | no |
| 2227 | 0x00546960 | stl_construct_stride_0x58 |  | library | no |
| 2228 | 0x00546980 | stl_construct_stride_0x28 |  | library | no |
| 2229 | 0x005469a0 | speech_morph_list_static_init_entry |  | start-up | yes |
| 2230 | 0x005469b0 | speech_morph_list_static_init |  | start-up | yes |
| 2231 | 0x005469d0 | speech_morph_list_register_atexit |  | game | yes |
| 2232 | 0x005469e0 | speech_morph_list_static_dtor | std::__vector_deleter<16G_DabingMorphObj,Q23std29allocator<16G_DabingMorphObj>>::{dtor} | start-up | yes |
| 2233 | 0x00546a00 | speech_init_channels | DabingInit | game | yes |
| 2234 | 0x00546a50 | speech_release_channels | DabingDone | game | yes |
| 2235 | 0x00546ae0 | speech_get_free_channel | DabingGetFreeChanel | game | yes |
| 2236 | 0x00546b10 | speech_channel_set_human | DabingSetHuman | game | yes |
| 2237 | 0x00546ea0 | speech_release_channels_and_reset_morphs |  | game | yes |
| 2238 | 0x00547050 | speech_channel_set_model | DabingSetModel | game | yes |
| 2239 | 0x00547210 | speech_invalidate_channel_for_actor | DabingInvalidate | game | yes |
| 2240 | 0x005473b0 | speech_channel_speak_line | DabingSpeak | game | yes |
| 2241 | 0x00547960 | speech_channel_set_look_at_frame |  | game | yes |
| 2242 | 0x00547a80 | speech_channel_is_speaking | DabingIsSpeaking | game | yes |
| 2243 | 0x00547b00 | speech_channel_stop | DabingStop | game | yes |
| 2244 | 0x00547b50 | speech_update_look_at_targets |  | game | yes |
| 2245 | 0x00547c10 | speech_tick_channels | DabingTick | game | yes |
| 2246 | 0x00548420 | speech_pause_all_channels | DabingPauseSounds | game | yes |
| 2247 | 0x005484b0 | speech_apply_recorder_key |  | game | yes |
| 2248 | 0x005485a0 | speech_morph_frame_list_add |  | game | yes |
| 2249 | 0x00548830 | crt_static_init_guard_00548830 |  | start-up | no |
| 2250 | 0x00548850 | crt_atexit_register_00548850 |  | start-up | no |
| 2251 | 0x00548860 | thunk_crt_static_init_zero_vector_00656930 |  | jump stub | no |
| 2252 | 0x00548870 | crt_static_init_zero_vector_00656930 |  | library | no |
| 2253 | 0x00548890 | recorder_key_stream_clear |  | game | no |
| 2254 | 0x005488a0 | recorder_key_stream_size |  | game | no |
| 2255 | 0x00548900 | actor_track_key_offset_of |  | game | yes |
| 2256 | 0x00548950 | actor_track_key_stream_size |  | game | yes |
| 2257 | 0x005489b0 | recorder_key_stream_new_chunk |  | game | no |
| 2258 | 0x005489e0 | recorder_key_stream_alloc |  | game | no |
| 2259 | 0x00548a60 | actor_track_set_recording |  | game | yes |
| 2260 | 0x00548a80 | actor_track_set_playback |  | game | yes |
| 2261 | 0x00548aa0 | actor_track_apply_mode_changes |  | game | yes |
| 2262 | 0x00548ac0 | hud_static_init |  | start-up | no |
| 2263 | 0x00548ad0 | hud_static_ctor |  | start-up | no |
| 2264 | 0x00548ae0 | hud_register_atexit_dtor |  | start-up | no |
| 2265 | 0x00548af0 | hud_static_dtor |  | start-up | no |
| 2266 | 0x00548b00 | hud_dtor | G_IndicatorsClass::{dtor} | game | no |
| 2267 | 0x00548bf0 | hud_ctor | G_IndicatorsClass::{ctor} | game | no |
| 2268 | 0x00548d50 | hud_reset_values | G_IndicatorsClass::ResetValues | game | no |
| 2269 | 0x00548f90 | hud_load_font | G_IndicatorsClass::LoadFont | game | no |
| 2270 | 0x00549060 | hud_language_select | G_IndicatorsClass::LanguageSelect | game | no |
| 2271 | 0x00549120 | hud_create | G_IndicatorsClass::Create | game | no |
| 2272 | 0x005492f0 | hud_destroy | G_IndicatorsClass::Destroy | game | no |
| 2273 | 0x005494b0 | hud_load_speedometer_odometer_texture |  | game | no |
| 2274 | 0x00549590 | hud_game_done | G_IndicatorsClass::GameDone | game | no |
| 2275 | 0x005495f0 | hud_timer_set_time | G_IndicatorsClass::TimerSetTime | game | no |
| 2276 | 0x00549630 | hud_timer_set_interval | G_IndicatorsClass::TimerSetInterval | game | no |
| 2277 | 0x005496e0 | hud_timer_get_time | G_IndicatorsClass::TimerGetTime | game | no |
| 2278 | 0x00549710 | hud_timer_get_interval | G_IndicatorsClass::TimerGetInterval | game | no |
| 2279 | 0x00549730 | vec2_mul_to |  | game | yes |
| 2280 | 0x00549750 | vec2_add_to |  | game | yes |
| 2281 | 0x00549770 | hud_build_needle_quad | G_IndicatorsClass::_SpocitejRafiku2 | game | no |
| 2282 | 0x00549a80 | hud_build_indicator_icon_quads | G_IndicatorsClass::_PridejWingPodklad | game | no |
| 2283 | 0x00549bc0 | hud_build_ammo_icon_quads | G_IndicatorsClass::_PridejAmmoPodklad | game | no |
| 2284 | 0x00549cb0 | hud_build_indicator_value_digits | G_IndicatorsClass::_PridejWingLives | game | no |
| 2285 | 0x0054a080 | hud_build_ammo_mag_reserve_quads | G_IndicatorsClass::_PridejAmmo | game | no |
| 2286 | 0x0054a780 | hud_speedometer_set_gear | G_IndicatorsClass::TachometrSetGear | game | no |
| 2287 | 0x0054a7a0 | hud_speedometer_set_values | G_IndicatorsClass::TachometrSetValues | game | no |
| 2288 | 0x0054a9d0 | hud_set_player_health_value | G_IndicatorsClass::PlayerSetLives | game | no |
| 2289 | 0x0054aa00 | hud_set_player_ammo_mag_reserve | G_IndicatorsClass::PlayerSetAmmo | game | no |
| 2290 | 0x0054aa30 | hud_set_player_accuracy | G_IndicatorsClass::PlayerSetAccuracy | game | no |
| 2291 | 0x0054aa40 | hud_wingman_set_portrait_for_slot | G_IndicatorsClass::PlayerSetWingmanName | game | no |
| 2292 | 0x0054aa60 | hud_wingman_set_indicator_value_for_slot | G_IndicatorsClass::PlayerSetWingmanLives | game | no |
| 2293 | 0x0054aa80 | hud_subtitles_clear | G_IndicatorsClass::SubtitlesClear | game | no |
| 2294 | 0x0054aad0 | hud_subtitles_add | G_IndicatorsClass::SubtitlesAdd | game | no |
| 2295 | 0x0054ae30 | hud_subtitles_add_from_record |  | game | no |
| 2296 | 0x0054b160 | hud_intro_subtitles_add_intern | G_IndicatorsClass::IntroSubtitlesAddIntern | game | no |
| 2297 | 0x0054b5a0 | hud_intro_subtitles_queue_id_range | G_IndicatorsClass::IntroSubtitlesAdd | game | no |
| 2298 | 0x0054b7b0 | hud_intro_subtitles_add_centered |  | game | no |
| 2299 | 0x0054ba60 | hud_intro_subtitles_clear | G_IndicatorsClass::IntroSubtitlesClear | game | no |
| 2300 | 0x0054bad0 | hud_mission_help_clear | G_IndicatorsClass::MissionHelpClear | game | no |
| 2301 | 0x0054bb20 | hud_mission_help_add | G_IndicatorsClass::MissionHelpAdd | game | no |
| 2302 | 0x0054be10 | hud_mission_help_set_time | G_IndicatorsClass::MissionHelpSetTime | game | no |
| 2303 | 0x0054be40 | hud_map_enable | G_IndicatorsClass::MapEnable | game | no |
| 2304 | 0x0054be70 | hud_console_clear | G_IndicatorsClass::ConsoleClear | game | no |
| 2305 | 0x0054be80 | hud_console_push_message | G_IndicatorsClass::ConsoleAddText | game | no |
| 2306 | 0x0054bf10 | hud_console_print | G_IndicatorsClass::ConsoleAddTextByID | game | no |
| 2307 | 0x0054bf40 | hud_push_blood_splat |  | game | no |
| 2308 | 0x0054c150 | hud_compass_set_destination_frame | G_IndicatorsClass::CompassSetDestination | game | no |
| 2309 | 0x0054c160 | hud_set_timed_action_bar_value | G_IndicatorsClass::ThiefIndicatorSetValue | game | no |
| 2310 | 0x0054c170 | hud_set_airplane_damage_fill | G_IndicatorsClass::RefullingIndicatorSetValue | game | no |
| 2311 | 0x0054c180 | hud_widescreen_build_bars | G_IndicatorsClass::WideScreenSetRatio | game | no |
| 2312 | 0x0054c420 | hud_widescreen_fade_bars |  | game | no |
| 2313 | 0x0054c490 | hud_fade_set | G_IndicatorsClass::FadeInOut | game | no |
| 2314 | 0x0054c500 | hud_fade_get_state | G_IndicatorsClass::FadeInOutGetState | game | no |
| 2315 | 0x0054c520 | hud_fade_is_active | G_IndicatorsClass::FadeInOutIsDark | game | no |
| 2316 | 0x0054c530 | hud_set_screen_tint |  | game | no |
| 2317 | 0x0054c550 | hud_set_overlay_texture |  | game | no |
| 2318 | 0x0054c5c0 | hud_radar_clear | G_IndicatorsClass::RadarClear | game | no |
| 2319 | 0x0054c620 | hud_radar_set_player_car | G_IndicatorsClass::RadarSetPlayerCar | game | no |
| 2320 | 0x0054c630 | hud_radar_add_car_with_color | G_IndicatorsClass::RadarAddCar | game | no |
| 2321 | 0x0054c840 | hud_radar_remove_car | G_IndicatorsClass::RadarRemoveCar | game | no |
| 2322 | 0x0054c8a0 | hud_radar_add_object_with_color | G_IndicatorsClass::RadarAddObject | game | no |
| 2323 | 0x0054cab0 | hud_radar_remove_object | G_IndicatorsClass::RadarRemoveObject | game | no |
| 2324 | 0x0054cb10 | hud_radar_set_left_edge | G_IndicatorsClass::RadarSetLeftEdge | game | no |
| 2325 | 0x0054cd10 | hud_radar_set_right_edge | G_IndicatorsClass::RadarSetRightEdge | game | no |
| 2326 | 0x0054cf10 | hud_set_race_start_flag | G_IndicatorsClass::RaceSetStartFlag | game | no |
| 2327 | 0x0054cfc0 | hud_set_race_time_text | G_IndicatorsClass::RaceSetTime | game | no |
| 2328 | 0x0054d000 | hud_set_race_laptime_text | G_IndicatorsClass::RaceSetLapTime | game | no |
| 2329 | 0x0054d040 | hud_set_race_besttime_text | G_IndicatorsClass::RaceSetBestTime | game | no |
| 2330 | 0x0054d080 | hud_set_race_position_text | G_IndicatorsClass::RaceSetPosition | game | no |
| 2331 | 0x0054d0b0 | hud_set_race_lap_text | G_IndicatorsClass::RaceSetLaps | game | no |
| 2332 | 0x0054d0e0 | hud_set_race_banner_text | G_IndicatorsClass::RaceFlashText | game | no |
| 2333 | 0x0054d130 | hud_freeride_update_score_text | G_IndicatorsClass::BonusSetCount | game | no |
| 2334 | 0x0054d180 | hud_render_all | G_IndicatorsClass::DrawAll | game | no |
| 2335 | 0x005532e0 | hud_rebuild_layout_for_resolution | G_IndicatorsClass::ResolutionChanged | game | no |
| 2336 | 0x00553ed0 | vec2_div_scalar_to |  | game | yes |
| 2337 | 0x00553ef0 | hud_build_rect_quad |  | game | no |
| 2338 | 0x00553fd0 | hud_build_diamond_quad |  | game | no |
| 2339 | 0x005540b0 | hud_tick | G_IndicatorsClass::Tick | game | no |
| 2340 | 0x00554fd0 | hud_text_measure | G_IndicatorsClass::TextSize | game | no |
| 2341 | 0x00555090 | hud_text_find_line_break | G_IndicatorsClass::HledejZlom | game | no |
| 2342 | 0x005551a0 | hud_text_draw_line | G_IndicatorsClass::OutText | game | no |
| 2343 | 0x00556040 | hud_text_draw_multiline | G_IndicatorsClass::OutTextMultiLine | game | no |
| 2344 | 0x005560b0 | hud_text_measure_fixed_pitch |  | game | no |
| 2345 | 0x00556100 | hud_text_draw_line_alt_font |  | game | no |
| 2346 | 0x00556d80 | hud_draw_mouse_cursor |  | game | no |
| 2347 | 0x00556ea0 | std_vector_end |  | library | no |
| 2348 | 0x00556eb0 | std_vector1c_size |  | library | no |
| 2349 | 0x00556ee0 | crt_static_init_guard_00556ee0 |  | start-up | no |
| 2350 | 0x00556f00 | crt_atexit_register_00556f00 |  | start-up | no |
| 2351 | 0x00556f10 | loadsave_static_init |  | start-up | no |
| 2352 | 0x00556f20 | loadsave_static_ctor_call |  | start-up | no |
| 2353 | 0x00556f30 | loadsave_static_atexit_register |  | start-up | no |
| 2354 | 0x00556f40 | loadsave_static_dtor_call |  | start-up | no |
| 2355 | 0x00556f50 | car_database_static_init |  | start-up | no |
| 2356 | 0x00556f60 | car_database_static_ctor |  | start-up | no |
| 2357 | 0x00556f70 | car_database_register_atexit_dtor |  | start-up | no |
| 2358 | 0x00556f80 | car_database_static_dtor |  | start-up | no |
| 2359 | 0x00556f90 | loadsave_init | G_LoadSaveClass::Init | game | no |
| 2360 | 0x005570c0 | loadsave_close | G_LoadSaveClass::Close | game | no |
| 2361 | 0x00557100 | loadsave_profile_change | G_LoadSaveClass::ProfileChange | game | no |
| 2362 | 0x005571d0 | loadsave_ctor | G_LoadSaveClass::{ctor} | game | no |
| 2363 | 0x00557270 | loadsave_all_default | G_LoadSaveClass::AllDefault | game | no |
| 2364 | 0x005572f0 | loadsave_profile_enum_files | G_LoadSaveClass::ProfileEnumFiles | game | no |
| 2365 | 0x005575c0 | loadsave_profile_enum_release | G_LoadSaveClass::ProfileEnumRelease | game | no |
| 2366 | 0x005575f0 | folded_return_this |  | game | yes |
| 2367 | 0x00557600 | loadsave_profile_select | G_LoadSaveClass::ProfileSelect | game | no |
| 2368 | 0x00557650 | loadsave_profile_create | G_LoadSaveClass::ProfileCreate | game | no |
| 2369 | 0x005577d0 | loadsave_profile_delete | G_LoadSaveClass::ProfileDelete | game | no |
| 2370 | 0x00557880 | loadsave_profile_load | G_LoadSaveClass::ProfileLoad | game | no |
| 2371 | 0x00557a20 | loadsave_profile_save | G_LoadSaveClass::ProfileSave | game | no |
| 2372 | 0x00557b50 | loadsave_savegame_enum_files | G_LoadSaveClass::SaveGameEnumFiles | game | no |
| 2373 | 0x00557e40 | loadsave_savegame_enum_release | G_LoadSaveClass::SaveGameEnumRelease | game | no |
| 2374 | 0x00557e70 | loadsave_savegame_select | G_LoadSaveClass::SaveGameSelect | game | no |
| 2375 | 0x00557eb0 | loadsave_savegame_get_selected_number | G_LoadSaveClass::SaveGameGetSelectedNumber | game | no |
| 2376 | 0x00557ec0 | loadsave_savegame_create | G_LoadSaveClass::SaveGameCreate | game | no |
| 2377 | 0x00558020 | loadsave_savegame_new_game | G_LoadSaveClass::SaveGameNewGame | game | no |
| 2378 | 0x00558050 | loadsave_savegame_load_header | G_LoadSaveClass::SaveGameLoadHeader | game | no |
| 2379 | 0x00558180 | loadsave_savegame_load | G_LoadSaveClass::SaveGameLoad | game | no |
| 2380 | 0x00558db0 | loadsave_save_actor_proc | G_LoadSaveClass::_SaveProc | game | no |
| 2381 | 0x00558ed0 | loadsave_savegame_save | G_LoadSaveClass::SaveGameSave | game | no |
| 2382 | 0x00559310 | loadsave_get_screenshot_idx | G_LoadSaveClass::GetScreenShotIdx | game | no |
| 2383 | 0x00559320 | loadsave_savegame_from_script | G_LoadSaveClass::SaveGameFromScript | game | no |
| 2384 | 0x00559390 | loadsave_language_select | G_LoadSaveClass::LanguageSelect | game | no |
| 2385 | 0x005593f0 | loadsave_binding_set |  | game | no |
| 2386 | 0x00559430 | loadsave_binding_set_from_event |  | game | no |
| 2387 | 0x00559490 | loadsave_binding_find_conflict |  | game | no |
| 2388 | 0x00559550 | loadsave_binding_clear_conflicts |  | game | no |
| 2389 | 0x00559630 | loadsave_default_key_bindings |  | game | no |
| 2390 | 0x00559a90 | loadsave_apply_key_bindings |  | game | no |
| 2391 | 0x00559ae0 | loadsave_default_settings | G_LoadSaveClass::DefaultSettings | game | no |
| 2392 | 0x00559ba0 | inventory_get_in_hand_item_def | G_Inventory::GetWeaponInRightHand | game | yes |
| 2393 | 0x00559bd0 | inventory_get_left_hand_item_def | G_Inventory::GetWeaponInLeftHand | game | yes |
| 2394 | 0x00559be0 | inventory_select_slot | G_Inventory::Select | game | yes |
| 2395 | 0x0055a1f0 | inventory_select_by_id | G_Inventory::SelectByID | game | yes |
| 2396 | 0x0055a2c0 | inventory_holster | G_Inventory::Holster | game | yes |
| 2397 | 0x0055a540 | inventory_has_item_with_property | G_Inventory::HaveSomeWeapon | game | yes |
| 2398 | 0x0055a610 | inventory_have_items | G_Inventory::HaveItems | game | yes |
| 2399 | 0x0055a790 | inventory_build_cycle_list | G_Inventory::CyclePrepare | game | yes |
| 2400 | 0x0055a910 | inventory_cycle_to_prev | G_Inventory::CycleUp | game | yes |
| 2401 | 0x0055a9b0 | inventory_cycle_to_next | G_Inventory::CycleDown | game | yes |
| 2402 | 0x0055aa40 | inventory_contains_item | G_Inventory::IsIn | game | yes |
| 2403 | 0x0055aac0 | inventory_can_accept_item | G_Inventory::HaveSpaceFor | game | yes |
| 2404 | 0x0055ac60 | inventory_merge_ammo_into_slot | G_Inventory::DobijNaboje | game | yes |
| 2405 | 0x0055ad00 | inventory_place_in_free_slot |  | game | yes |
| 2406 | 0x0055ae40 | inventory_insert_new_item | G_Inventory::InsertNew | game | yes |
| 2407 | 0x0055b2d0 | inventory_insert_item | G_Inventory::Insert | game | yes |
| 2408 | 0x0055b580 | inventory_remove_slot | G_Inventory::RemoveByIdx | game | yes |
| 2409 | 0x0055b600 | inventory_remove_item_by_id | G_Inventory::Remove | game | yes |
| 2410 | 0x0055b940 | inventory_set_can_carry_big_weapon | G_Inventory::SetCanHaveBigWeapon | game | yes |
| 2411 | 0x0055bb80 | inventory_set_in_car | G_Inventory::SetInCar | game | yes |
| 2412 | 0x0055bbd0 | inventory_collect_items_to_list | G_Inventory::EnemyToList | game | yes |
| 2413 | 0x0055bcd0 | inventory_remove_item_by_ptr | G_Inventory::RemoveByPtr | game | yes |
| 2414 | 0x0055bd40 | inventory_get_active_weapon_ammo | G_Inventory::GetAmmo | game | yes |
| 2415 | 0x0055bd80 | inventory_get_ammo_by_id | G_Inventory::GetAmmoByID | game | yes |
| 2416 | 0x0055be70 | inventory_consume_round | G_Inventory::Vystrel | game | yes |
| 2417 | 0x0055be90 | inventory_reload_magazine | G_Inventory::Nabij | game | yes |
| 2418 | 0x0055bf20 | inventory_reload_one_round | G_Inventory::NabijJeden | game | yes |
| 2419 | 0x0055bf60 | inventory_can_reload_one_round | G_Inventory::MuzeNabitJeden | game | yes |
| 2420 | 0x0055bfa0 | inventory_compact_slots | G_Inventory::_Sesyp | game | yes |
| 2421 | 0x0055c020 | inventory_savegame_get_size | G_Inventory::SaveGameGetSize | game | yes |
| 2422 | 0x0055c030 | inventory_savegame_save | G_Inventory::SaveGameSave | game | yes |
| 2423 | 0x0055c150 | inventory_savegame_load | G_Inventory::SaveGameLoad | game | yes |
| 2424 | 0x0055c270 | enabled_cars_have_car | G_EnabledCars::HaveCar | game | yes |
| 2425 | 0x0055c310 | car_database_ctor | G_CarDatabase::{ctor} | game | no |
| 2426 | 0x0055c370 | car_database_init | G_CarDatabase::Init | game | no |
| 2427 | 0x0055c440 | car_database_close | G_CarDatabase::Close | game | no |
| 2428 | 0x0055c480 | car_database_get_car | G_CarDatabase::GetCar | game | no |
| 2429 | 0x0055c4b0 | car_database_get_car_details | G_CarDatabase::GetCarDetails | game | no |
| 2430 | 0x0055c4e0 | car_database_get_player_record |  | game | no |
| 2431 | 0x0055c510 | car_database_get_player_model | G_CarDatabase::GetPlayerModel | game | no |
| 2432 | 0x0055c540 | car_database_get_car_name | G_CarDatabase::GetCarName | game | no |
| 2433 | 0x0055c570 | car_database_get_color_name_id | G_CarDatabase::GetCarSecondName | game | no |
| 2434 | 0x0055c620 | car_database_clamp_packed_id | G_CarDatabase::RepairIndex | game | no |
| 2435 | 0x0055c670 | car_database_get_max_color_index | G_CarDatabase::GetCarMaxColor | game | no |
| 2436 | 0x0055c6b0 | car_database_get_car_model | G_CarDatabase::GetCarModel | game | no |
| 2437 | 0x0055c710 | car_database_get_car_params | G_CarDatabase::GetCarParams | game | no |
| 2438 | 0x0055c7a0 | car_database_pack_id | G_CarDatabase::GetIDByParams | game | no |
| 2439 | 0x0055c7c0 | car_database_pack_id_by_model |  | game | no |
| 2440 | 0x0055c7e0 | car_database_get_index_by_model | G_CarDatabase::GetIdxByModel | game | no |
| 2441 | 0x0055c830 | car_database_get_index_by_model_filename | G_CarDatabase::GetIdxByModelLong | game | no |
| 2442 | 0x0055c8f0 | car_database_pack_id_from_car | G_CarDatabase::GetIDByActor | game | no |
| 2443 | 0x0055c950 | car_database_get_wreck_model | G_CarDatabase::GetWreckageByModel | game | no |
| 2444 | 0x0055ca10 | car_database_get_shadow_model | G_CarDatabase::GetShadowByModel | game | no |
| 2445 | 0x0055cad0 | car_database_get_civil_mask_by_model | G_CarDatabase::GetCivilMaskByModel | game | no |
| 2446 | 0x0055cb30 | car_database_collect_cars_by_class_mask | G_CarDatabase::GetCarsByClass | game | no |
| 2447 | 0x0055cbe0 | car_database_collect_cars_by_manufacturer | G_CarDatabase::GetCarsByManufacturer | game | no |
| 2448 | 0x0055cca0 | car_database_collect_cars_by_carcyclopedia_mask | G_CarDatabase::GetCarsByCarcyclopediaMask | game | no |
| 2449 | 0x0055cd40 | car_database_is_enabled_for_race | G_CarDatabase::IsEnabledForRace | game | no |
| 2450 | 0x0055cd70 | car_database_is_enabled_for_championship | G_CarDatabase::IsEnabledForChampionship | game | no |
| 2451 | 0x0055cda0 | car_database_is_enabled_for_freeride | G_CarDatabase::IsEnabledForFreeride | game | no |
| 2452 | 0x0055cdd0 | car_database_get_car_class_mask | G_CarDatabase::GetCarClass | game | no |
| 2453 | 0x0055ce00 | car_database_get_steal_time | G_CarDatabase::GetStealTime | game | no |
| 2454 | 0x0055ce60 | car_database_get_player_civil_mask_by_model | G_CarDatabase::GetPlayerCivilMaskByModel | game | no |
| 2455 | 0x0055ceb0 | car_database_collect_player_models_by_civil_mask |  | game | no |
| 2456 | 0x0055cf30 | car_database_load_details | G_CarDatabase::LoadDetails | game | no |
| 2457 | 0x0055cfc0 | car_database_unload_details | G_CarDatabase::UnloadDetails | game | no |
| 2458 | 0x0055d010 | stream_ctor | G_Stream::{ctor} | game | yes |
| 2459 | 0x0055d040 | stream_dtor | G_Stream::{dtor} | game | yes |
| 2460 | 0x0055d050 | stream_set_params | G_Stream::SetParams | game | yes |
| 2461 | 0x0055d070 | stream_open_read | G_Stream::OpenRead | game | yes |
| 2462 | 0x0055d0c0 | stream_open_write | G_Stream::OpenWrite | game | yes |
| 2463 | 0x0055d130 | stream_close | G_Stream::Close | game | yes |
| 2464 | 0x0055d160 | stream_begin_block | G_Stream::WantWrite | game | yes |
| 2465 | 0x0055d190 | stream_end_block | G_Stream::Write | game | yes |
| 2466 | 0x0055d1d0 | stream_read_block | G_Stream::Read | game | yes |
| 2467 | 0x0055d220 | stream_encrypt_dwords | G_Stream::Crypt | game | yes |
| 2468 | 0x0055d270 | stream_decrypt_dwords | G_Stream::Decrypt | game | yes |
| 2469 | 0x0055d2b0 | stream_write_record | G_Stream::WriteAdr | game | yes |
| 2470 | 0x0055d340 | stream_read_record | G_Stream::ReadAdr | game | yes |
| 2471 | 0x0055d3c0 | loadsave_replay_tick | G_LoadSaveClass::ReplayTick | game | no |
| 2472 | 0x0055d430 | loadsave_replay_set_mode | G_LoadSaveClass::ReplaySet | game | no |
| 2473 | 0x0055d490 | loadsave_replay_load | G_LoadSaveClass::ReplayLoad | game | no |
| 2474 | 0x0055d560 | loadsave_replay_save |  | game | no |
| 2475 | 0x0055d640 | loadsave_replay_read_next_frame | G_LoadSaveClass::_replayGetNext | game | no |
| 2476 | 0x0055d680 | loadsave_replay_write_next_frame | G_LoadSaveClass::_replayPutNext | game | no |
| 2477 | 0x0055d6b0 | loadsave_race_cars_enable | G_LoadSaveClass::RaceCarsEnable | game | no |
| 2478 | 0x0055d6d0 | loadsave_race_cars_disable | G_LoadSaveClass::RaceCarsDisable | game | no |
| 2479 | 0x0055d6f0 | loadsave_race_cars_get_enabled | G_LoadSaveClass::RaceCarsGetEnabled | game | no |
| 2480 | 0x0055d700 | loadsave_race_cars_unlock_from_car | G_LoadSaveClass::RaceCarsAddWin | game | no |
| 2481 | 0x0055d730 | loadsave_objectives_clear | G_LoadSaveClass::ObjectivesClear | game | no |
| 2482 | 0x0055d760 | loadsave_objectives_add | G_LoadSaveClass::ObjectivesAdd | game | no |
| 2483 | 0x0055d940 | loadsave_objectives_remove | G_LoadSaveClass::ObjectivesRemove | game | no |
| 2484 | 0x0055d990 | loadsave_objectives_display | G_LoadSaveClass::ObjectivesDisplay | game | no |
| 2485 | 0x0055d9e0 | garage_clear | G_GarageClass::Clear | game | no |
| 2486 | 0x0055da10 | garage_add_car_by_index | G_GarageClass::AddCarByIdx | game | no |
| 2487 | 0x0055da90 | garage_add_car_by_actor | G_GarageClass::AddCarByActor | game | no |
| 2488 | 0x0055db40 | garage_remove_car_by_model | G_GarageClass::RemoveCar | game | no |
| 2489 | 0x0055db90 | garage_game_init | G_GarageClass::GameInit | game | no |
| 2490 | 0x0055e6e0 | garage_game_done | G_GarageClass::GameDone | game | no |
| 2491 | 0x0055f510 | garage_run_car_select_menu | G_GarageClass::CarManager | game | no |
| 2492 | 0x0055fa90 | garage_destroy_car | G_GarageClass::DestroyCar | game | no |
| 2493 | 0x0055fc90 | garage_request_add_last_stolen | G_GarageClass::AddLastStolen | game | no |
| 2494 | 0x0055fca0 | garage_request_show_results | G_GarageClass::ShowResults | game | no |
| 2495 | 0x0055fcb0 | garage_show_results | G_GarageClass::GarageShowResultsProc | game | no |
| 2496 | 0x0055fea0 | garage_set_last_entered_car | G_GarageClass::CarIsStolen | game | no |
| 2497 | 0x0055feb0 | garage_set_blocked_car | G_GarageClass::CarCantGetOut | game | no |
| 2498 | 0x0055fec0 | garage_enable_steal_for_letter | G_GarageClass::EnableSteal | game | no |
| 2499 | 0x0055ff00 | garage_can_steal_car_model | G_GarageClass::CanSteal | game | no |
| 2500 | 0x0055ff40 | garage_is_car_parked | G_GarageClass::IsCarIn | game | no |
| 2501 | 0x0055ff70 | loadsave_freeride_enable_car_group | G_LoadSaveClass::FreerideEnableCar | game | no |
| 2502 | 0x0055ffb0 | loadsave_freeride_get_enabled_cars | G_LoadSaveClass::FreerideGetEnabledCars | game | no |
| 2503 | 0x0055ffc0 | loadsave_apply_settings | G_LoadSaveClass::Refresh | game | no |
| 2504 | 0x00560120 | loadsave_get_key_binding_label_id |  | game | no |
| 2505 | 0x00560140 | credits_render_one | RenderOneCredit | game | no |
| 2506 | 0x00560550 | hud_text_draw_line_scaled |  | game | no |
| 2507 | 0x005605b0 | credits_parse | ParseCredits | game | no |
| 2508 | 0x00560690 | loadsave_execute_credits | G_LoadSaveClass::ExecuteCredits | game | no |
| 2509 | 0x00560890 | loadsave_dtor | G_LoadSaveClass::{dtor} | game | no |
| 2510 | 0x005608e0 | loadsave_freeride_set_mode | G_LoadSaveClass::FreerideEnable | game | no |
| 2511 | 0x005608f0 | loadsave_freeride_store_params | G_LoadSaveClass::FreerideStoreA | game | no |
| 2512 | 0x00560930 | loadsave_freeride_store_state | G_LoadSaveClass::FreerideStoreB | game | no |
| 2513 | 0x00560940 | loadsave_freeride_get_state | G_LoadSaveClass::FreerideGetState | game | no |
| 2514 | 0x00560950 | loadsave_freeride_apply_script_params | G_LoadSaveClass::FreerideSetupFromScript | game | no |
| 2515 | 0x005609a0 | loadsave_freeride_setup_scene | G_LoadSaveClass::FreerideSetupCar | game | no |
| 2516 | 0x00560ec0 | loadsave_freeride_setup_after | G_LoadSaveClass::FreerideSetupAfter | game | no |
| 2517 | 0x00560f20 | loadsave_profile_count |  | game | no |
| 2518 | 0x00560f50 | stl_insert_n_grow_stride_0xc |  | library | no |
| 2519 | 0x00561170 | vector_insert_stride_0x54 | std::__vector_imp<16ai_character_log,Q23std29allocator<16ai_character_log>,0>::insert | game | yes |
| 2520 | 0x00561480 | stl_insert_n_stride_0x18 |  | library | no |
| 2521 | 0x00561780 | stl_insert_n_shift_stride_0xc |  | library | no |
| 2522 | 0x00561ab0 | profile_head_uninit_copy_range |  | game | yes |
| 2523 | 0x00561af0 | profile_head_uninit_fill_n |  | game | yes |
| 2524 | 0x00561b20 | vec3_copy |  | game | yes |
| 2525 | 0x00561b40 | crt_static_init_guard_00561b40 |  | start-up | no |
| 2526 | 0x00561b60 | crt_atexit_register_00561b60 |  | start-up | no |
| 2527 | 0x00561b70 | carcyclopedia_ctor | GM_Carcyclopedia::OnCreate | game | no |
| 2528 | 0x00561fd0 | carcyclopedia_scalar_deleting_dtor |  | game | no |
| 2529 | 0x00561ff0 | carcyclopedia_dtor | GM_Carcyclopedia::{dtor} | game | no |
| 2530 | 0x00562040 | carcyclopedia_on_close | GM_Carcyclopedia::OnClose | game | no |
| 2531 | 0x00562080 | carcyclopedia_on_exchange | GM_Menu::OnExchange | game | no |
| 2532 | 0x005620b0 | carcyclopedia_refresh_display |  | game | no |
| 2533 | 0x00562120 | carcyclopedia_tick | GM_Carcyclopedia::OnTick | game | no |
| 2534 | 0x00562bb0 | carcyclopedia_build_car_list | GM_Carcyclopedia::OnCreate | game | no |
| 2535 | 0x00562da0 | carcyclopedia_refresh_car | GM_Carcyclopedia::RefreshCar | game | no |
| 2536 | 0x00562fa0 | gui_mp_person_select_ctor |  | game | no |
| 2537 | 0x005634a0 | gui_menu_on_exchange_forward_to_parent | GM_Menu::OnExchange | game | no |
| 2538 | 0x005634b0 | gui_mp_person_select_on_close |  | game | no |
| 2539 | 0x005634d0 | gui_mp_person_select_tick |  | game | no |
| 2540 | 0x005639e0 | gui_mp_person_select_show_model |  | game | no |
| 2541 | 0x00563b00 | crt_static_init_guard_00563b00 |  | start-up | no |
| 2542 | 0x00563b20 | crt_atexit_register_00563b20 |  | start-up | no |
| 2543 | 0x00563b30 | gui_mp_menu_ctor |  | game | no |
| 2544 | 0x00563c20 | gui_mp_menu_refresh_mode_items |  | game | no |
| 2545 | 0x00563cc0 | gui_mp_menu_tick |  | game | no |
| 2546 | 0x00563ee0 | gui_mp_lobby_ctor |  | game | no |
| 2547 | 0x00564110 | gui_mp_lobby_on_child_result |  | game | no |
| 2548 | 0x00564320 | gui_mp_lobby_tick |  | game | no |
| 2549 | 0x00564f20 | gui_mp_settings_ctor |  | game | no |
| 2550 | 0x00565610 | gui_mp_settings_scalar_deleting_dtor |  | game | no |
| 2551 | 0x00565630 | gui_mp_settings_dtor |  | game | no |
| 2552 | 0x00565760 | gui_mp_settings_on_exchange |  | game | no |
| 2553 | 0x00565a70 | gui_mp_settings_read_widgets |  | game | no |
| 2554 | 0x00565ac0 | gui_mp_settings_write_widgets |  | game | no |
| 2555 | 0x00565bc0 | gui_mp_settings_on_change |  | game | no |
| 2556 | 0x00565d00 | gui_mp_settings_tick |  | game | no |
| 2557 | 0x00565db0 | gui_mp_settings_set_advanced_visible |  | game | no |
| 2558 | 0x00565e90 | gui_mp_settings_resize_window |  | game | no |
| 2559 | 0x00565f00 | gui_race_champ_select_ctor |  | game | no |
| 2560 | 0x005660f0 | gui_race_champ_select_tick |  | game | no |
| 2561 | 0x00566190 | gui_mp_message_screen_ctor |  | game | no |
| 2562 | 0x00566200 | vector_dispose_at_0x04 |  | game | yes |
| 2563 | 0x00566220 | copy_range_stride_0x8 |  | game | yes |
| 2564 | 0x00566250 | crt_static_init_guard_00566250 |  | start-up | no |
| 2565 | 0x00566270 | crt_atexit_register_00566270 |  | start-up | no |
| 2566 | 0x00566280 | gui_race_root_ctor | GM_Racing::OnBeforeCreate | game | no |
| 2567 | 0x00566310 | gui_race_root_tick | GM_Racing::OnClick | game | no |
| 2568 | 0x00566490 | gui_race_root_open_single_race | GM_Racing::OpenMenuForSingleRace | game | no |
| 2569 | 0x00566560 | gui_race_root_open_championship | GM_Racing::OpenMenuForChampionship | game | no |
| 2570 | 0x005666a0 | gui_race_championship_ctor | GM_Championship::OnCreate | game | no |
| 2571 | 0x005668c0 | gui_race_championship_tick | GM_Championship::OnClick | game | no |
| 2572 | 0x005669f0 | gui_race_round_select_ctor | GM_SelectInRound::OnCreate | game | no |
| 2573 | 0x00566b80 | gui_race_round_select_tick | GM_SelectInRound::OnClick | game | no |
| 2574 | 0x00566c80 | gui_race_champ_launch_ctor | GM_ChampionshipRace::OnCreate | game | no |
| 2575 | 0x00567170 | gui_race_champ_launch_on_close_child | GM_ChampionshipRace::OnCloseChild | game | no |
| 2576 | 0x00567280 | gui_race_champ_launch_tick | GM_ChampionshipRace::OnClick | game | no |
| 2577 | 0x00567450 | gui_race_champ_results_ctor | GM_ChampionshipResults::OnCreate | game | no |
| 2578 | 0x00567b20 | gui_race_champ_results_tick | GM_ChampionshipResults::OnClick | game | no |
| 2579 | 0x00567fb0 | gui_race_setup_ctor | GM_SingleRace::OnCreate | game | no |
| 2580 | 0x00568100 | gui_race_setup_on_close_child | GM_SingleRace::OnCloseChild | game | no |
| 2581 | 0x005681e0 | gui_race_setup_tick | GM_SingleRace::OnClick | game | no |
| 2582 | 0x00568410 | gui_race_circuit_select_ctor | GM_SelectCircuit::OnCreate | game | no |
| 2583 | 0x005685d0 | gui_race_circuit_select_tick | GM_SelectCircuit::OnClick | game | no |
| 2584 | 0x005686f0 | gui_race_opponents_ctor | GM_SelectOpponents::OnCreate | game | no |
| 2585 | 0x00568830 | gui_race_opponents_on_close_child | GM_SelectOpponents::OnCloseChild | game | no |
| 2586 | 0x00568880 | gui_race_opponents_tick | GM_SelectOpponents::OnClick | game | no |
| 2587 | 0x005689c0 | gui_race_car_maker_ctor | GM_SelectCarManufacturer::OnCreate | game | no |
| 2588 | 0x00568c70 | gui_race_car_maker_on_close_child | GM_SelectCarManufacturer::OnCloseChild | game | no |
| 2589 | 0x00568cc0 | gui_race_car_maker_tick | GM_SelectCarManufacturer::OnClick | game | no |
| 2590 | 0x00568d90 | gui_race_car_model_ctor | GM_SelectCarModel::OnCreate | game | no |
| 2591 | 0x00569080 | gui_race_car_model_scalar_deleting_dtor |  | game | no |
| 2592 | 0x005690a0 | gui_race_car_model_dtor | GM_SelectCarModel::{dtor} | game | no |
| 2593 | 0x005690d0 | gui_race_car_model_close | GM_SelectCarModel::OnClose | game | no |
| 2594 | 0x00569100 | gui_race_car_model_on_close_child | GM_SelectCarModel::OnCloseChild | game | no |
| 2595 | 0x00569150 | gui_race_car_model_tick | GM_SelectCarModel::OnClick | game | no |
| 2596 | 0x005693d0 | gui_race_car_color_ctor | GM_SelectCarModification::OnCreate | game | no |
| 2597 | 0x00569500 | thunk_gui_menu_close |  | jump stub | no |
| 2598 | 0x00569510 | gui_race_car_color_tick | GM_SelectCarModification::OnClick | game | no |
| 2599 | 0x00569660 | gui_race_launch_ctor | GM_SingleRaceSecond::OnCreate | game | no |
| 2600 | 0x00569ab0 | gui_race_launch_on_close_child |  | game | no |
| 2601 | 0x00569bd0 | gui_race_launch_tick | GM_SingleRaceSecond::OnClick | game | no |
| 2602 | 0x00569da0 | gui_race_results_ctor | GM_SingleRaceResults::OnCreate | game | no |
| 2603 | 0x0056a570 | gui_race_results_tick | GM_SingleRaceResults::OnClick | game | no |
| 2604 | 0x0056ab40 | gui_race_bonus_car_ctor | GM_BonusCar::OnCreate | game | no |
| 2605 | 0x0056acd0 | gui_race_bonus_car_tick | GM_BonusCar::OnClick | game | no |
| 2606 | 0x0056adc0 | crt_static_init_guard_0056adc0 |  | start-up | no |
| 2607 | 0x0056ade0 | crt_atexit_register_0056ade0 |  | start-up | no |
| 2608 | 0x0056adf0 | thunk_gui_scale_static_init |  | start-up | no |
| 2609 | 0x0056ae00 | gui_scale_static_init |  | start-up | no |
| 2610 | 0x0056ae20 | thunk_gui_mouse_pos_static_init |  | start-up | no |
| 2611 | 0x0056ae30 | gui_mouse_pos_static_init |  | start-up | no |
| 2612 | 0x0056ae50 | gui_menu_ctor | GM_Menu::{ctor} | game | no |
| 2613 | 0x0056aef0 | gui_menu_scalar_deleting_dtor |  | game | no |
| 2614 | 0x0056af10 | gui_menu_dtor | GM_Menu::{dtor} | game | no |
| 2615 | 0x0056af70 | gui_screen_design_table_load |  | game | no |
| 2616 | 0x0056afb0 | gui_widget_create_from_design |  | game | no |
| 2617 | 0x0056c060 | stub_ret0_args8_0056c060 |  | empty | yes |
| 2618 | 0x0056c070 | stub_ret0_args20_0056c070 |  | empty | yes |
| 2619 | 0x0056c080 | gui_widget_scalar_deleting_dtor |  | game | no |
| 2620 | 0x0056c0a0 | gui_widget_frame_ctor |  | game | no |
| 2621 | 0x0056c0f0 | gui_widget_rect_tex_file_scalar_deleting_dtor |  | game | no |
| 2622 | 0x0056c110 | gui_widget_rect_tex_alpha_scalar_deleting_dtor |  | game | no |
| 2623 | 0x0056c130 | thunk_gui_widget_rect_tex_file_dtor |  | jump stub | no |
| 2624 | 0x0056c140 | gui_widget_rect_tex_dynamic_scalar_deleting_dtor |  | game | no |
| 2625 | 0x0056c160 | gui_widget_rect_tex_dynamic_dtor | GM_RectangleTexture::{dtor} | game | no |
| 2626 | 0x0056c1b0 | gui_widget_scalar_deleting_dtor_common |  | game | no |
| 2627 | 0x0056c1d0 | gui_menu_clone_component_under | GM_Menu::PridejComponentPod | game | no |
| 2628 | 0x0056c600 | gui_menu_add_component_from_template | GM_Menu::PridejComponent | game | no |
| 2629 | 0x0056cb80 | gui_menu_layout_add_vertical_space |  | game | no |
| 2630 | 0x0056cc20 | gui_menu_delete_component | GM_Menu::DeleteComponent | game | no |
| 2631 | 0x0056cc90 | gui_menu_i3d_draw_callback |  | game | no |
| 2632 | 0x0056ccc0 | gui_menu_execute_modal | GM_Menu::ExecuteMenu | game | no |
| 2633 | 0x0056e3f0 | gui_notice_panel_present_once |  | game | no |
| 2634 | 0x0056e500 | gui_menu_build_components_from_design | GM_Menu::CreateCompsByDef | game | no |
| 2635 | 0x0056e850 | gui_menu_free_components |  | game | no |
| 2636 | 0x0056e8a0 | gui_menu_destroy | GM_Menu::Destroy | game | no |
| 2637 | 0x0056e8f0 | gui_menu_on_close_child | GM_Menu::OnCloseChild | game | no |
| 2638 | 0x0056e930 | gui_menu_close | GM_Menu::MenuClose | game | no |
| 2639 | 0x0056e960 | gui_menu_draw | GM_Menu::Draw | game | no |
| 2640 | 0x0056ea70 | gui_menu_tick | GM_Menu::Tick | game | no |
| 2641 | 0x0056eeb0 | gui_menu_update_hover_focus |  | game | no |
| 2642 | 0x0056ef20 | gui_menu_activate_by_id | GM_Menu::ActivateByID | game | no |
| 2643 | 0x0056ef60 | gui_menu_activate_by_id_or_prev | GM_Menu::ActivateByIDOrPrev | game | no |
| 2644 | 0x0056efa0 | gui_menu_clear_focus |  | game | no |
| 2645 | 0x0056efc0 | gui_menu_refocus_if_disabled |  | game | no |
| 2646 | 0x0056eff0 | gui_menu_set_component_text | GM_Menu::SetText | game | no |
| 2647 | 0x0056f030 | gui_menu_set_component_string | GM_Menu::SetString | game | no |
| 2648 | 0x0056f070 | gui_menu_get_component_enabled | GM_Menu::GetDisabled | game | no |
| 2649 | 0x0056f0a0 | gui_menu_set_component_enabled | GM_Menu::SetDisabled | game | no |
| 2650 | 0x0056f100 | gui_menu_set_component_visible | GM_Menu::SetHidden | game | no |
| 2651 | 0x0056f160 | gui_menu_get_component_text_ptr | GM_Menu::GetText | game | no |
| 2652 | 0x0056f190 | gui_menu_set_component_text_ptr | GM_Menu::SetText | game | no |
| 2653 | 0x0056f1c0 | gui_menu_get_component_float | GM_Menu::GetFloat | game | no |
| 2654 | 0x0056f1f0 | gui_menu_set_component_float | GM_Menu::SetFloat | game | no |
| 2655 | 0x0056f220 | gui_menu_get_component_pointer |  | game | no |
| 2656 | 0x0056f250 | gui_menu_set_component_pointer | GM_Menu::SetPointer | game | no |
| 2657 | 0x0056f280 | gui_menu_get_component_dword | GM_Menu::GetDword | game | no |
| 2658 | 0x0056f2b0 | gui_menu_set_component_dword | GM_Menu::SetDword | game | no |
| 2659 | 0x0056f2e0 | gui_menu_get_component_text_id | GM_Menu::GetTextID | game | no |
| 2660 | 0x0056f310 | gui_menu_set_component_text_id | GM_Menu::SetTextID | game | no |
| 2661 | 0x0056f360 | gui_menu_force_update_component | GM_Component::ForceUpdate | game | no |
| 2662 | 0x0056f390 | gui_menu_force_update_all | GM_Component::ForceUpdate | game | no |
| 2663 | 0x0056f3c0 | gui_menu_tick_components |  | game | no |
| 2664 | 0x0056f3f0 | gui_menu_set_component_text_from_option_list |  | game | no |
| 2665 | 0x0056f430 | gui_menu_set_component_option_list | GM_ComboBox::SetPointer | game | no |
| 2666 | 0x0056f450 | gui_menu_find_component_by_id | GM_Menu::FindComponentByID | game | no |
| 2667 | 0x0056f480 | gui_menu_find_component_by_id_prev | GM_Menu::FindComponentByIDPrev | game | no |
| 2668 | 0x0056f510 | gui_menu_find_component_by_id_next | GM_Menu::FindComponentByIDNext | game | no |
| 2669 | 0x0056f5a0 | gui_menu_find_prev_selectable_in_order |  | game | no |
| 2670 | 0x0056f610 | gui_menu_find_next_selectable_in_order |  | game | no |
| 2671 | 0x0056f680 | gui_draw_line | Line | game | no |
| 2672 | 0x0056f720 | gui_draw_rect_outline | Rectangle | game | no |
| 2673 | 0x0056f880 | gui_draw_rect_filled | RectangleFilled | game | no |
| 2674 | 0x0056f9a0 | gui_draw_rect_filled_partial | RectangleProgress | game | no |
| 2675 | 0x0056fad0 | gui_draw_rect_gradient_h |  | game | no |
| 2676 | 0x0056fbf0 | gui_draw_rect_gradient_v |  | game | no |
| 2677 | 0x0056fd10 | gui_draw_rect_double_bevel | RectangleBB | game | no |
| 2678 | 0x005701f0 | gui_draw_triangle_dir | Triangle | game | no |
| 2679 | 0x00570400 | gui_set_clip_rect | SetViewport | game | no |
| 2680 | 0x005704b0 | gui_widget_ctor | GM_Component::{ctor} | game | no |
| 2681 | 0x00570580 | gui_widget_copy_ctor_below | GM_Component::{ctor} | game | no |
| 2682 | 0x005705f0 | gui_widget_is_point_inside | GM_Component::IsOverActive | game | no |
| 2683 | 0x00570680 | gui_widget_window_draw |  | game | no |
| 2684 | 0x00570740 | gui_widget_window_titled_draw | GM_Window::Draw | game | no |
| 2685 | 0x005708f0 | gui_widget_window_drag_mouse |  | game | no |
| 2686 | 0x00570950 | gui_widget_frame_draw |  | game | no |
| 2687 | 0x00570a90 | gui_widget_window_scroll_draw | GM_WindowScroll::Draw | game | no |
| 2688 | 0x00570b10 | gui_widget_window_scroll_mouse |  | game | no |
| 2689 | 0x00570b50 | gui_widget_window_scroll_tick | GM_WindowScroll::Tick | game | no |
| 2690 | 0x00570c10 | gui_widget_window_scroll_page_up |  | game | no |
| 2691 | 0x00570c20 | gui_widget_window_scroll_page_down |  | game | no |
| 2692 | 0x00570c30 | gui_widget_window_scroll_by |  | game | no |
| 2693 | 0x00570c40 | gui_widget_window_scroll_to_show |  | game | no |
| 2694 | 0x00570c90 | gui_widget_clip_draw | GM_Orezavac::Draw | game | no |
| 2695 | 0x00570d40 | gui_widget_viewport_draw |  | game | no |
| 2696 | 0x00570d80 | gui_widget_rect_outline_draw | GM_Rectangle::Draw | game | no |
| 2697 | 0x00570e30 | gui_widget_rect_tex_draw |  | game | no |
| 2698 | 0x00570e90 | gui_widget_rect_tex_file_set_text |  | game | no |
| 2699 | 0x00570ec0 | gui_widget_rect_tex_file_dtor |  | game | no |
| 2700 | 0x00570f20 | gui_widget_rect_tex_alpha_set_text |  | game | no |
| 2701 | 0x00570f50 | gui_widget_rect_gradient_v_draw |  | game | no |
| 2702 | 0x00570fa0 | gui_widget_rect_gradient_h_draw |  | game | no |
| 2703 | 0x00570ff0 | gui_widget_rect_tex_dynamic_draw | GM_RectangleTexture::Draw | game | no |
| 2704 | 0x00571030 | gui_widget_rect_tex_dynamic_force_update |  | game | no |
| 2705 | 0x00571070 | gui_widget_rect_tex_dynamic_set_text | GM_RectangleTexture::SetString | game | no |
| 2706 | 0x005710b0 | gui_widget_line_draw | GM_Line::Draw | game | no |
| 2707 | 0x005710f0 | gui_widget_resize_grip_draw |  | game | no |
| 2708 | 0x00571170 | gui_widget_resize_grip_mouse |  | game | no |
| 2709 | 0x00571250 | gui_widget_item_draw | GM_MenuItem::Draw | game | no |
| 2710 | 0x005712c0 | gui_widget_item_buffered_draw | GM_MenuItemMem::Draw | game | no |
| 2711 | 0x00571330 | gui_widget_item_num_draw | GM_MenuItemNum::Draw | game | no |
| 2712 | 0x00571510 | gui_widget_item_num_key | GM_MenuItemNum::Key | game | no |
| 2713 | 0x00571560 | gui_widget_item_num_mouse |  | game | no |
| 2714 | 0x005715a0 | gui_widget_select_item_ctor |  | game | no |
| 2715 | 0x005715d0 | gui_widget_select_item_draw |  | game | no |
| 2716 | 0x005716a0 | gui_widget_select_item_key |  | game | no |
| 2717 | 0x005716d0 | gui_widget_select_item_mouse |  | game | no |
| 2718 | 0x00571700 | gui_widget_race_round_ctor | GM_RaceRoundItem::{ctor} | game | no |
| 2719 | 0x00571770 | gui_widget_race_round_force_update | GM_RaceRoundItem::SetBool | game | no |
| 2720 | 0x005717c0 | gui_widget_race_round_draw | GM_RaceRoundItem::Draw | game | no |
| 2721 | 0x005718d0 | gui_widget_text_ctor | GM_StaticText::{ctor} | game | no |
| 2722 | 0x00571910 | gui_widget_text_left_draw | GM_StaticText::Draw | game | no |
| 2723 | 0x00571960 | gui_widget_text_center_draw |  | game | no |
| 2724 | 0x005719b0 | gui_widget_text_right_draw |  | game | no |
| 2725 | 0x00571a00 | gui_widget_text_buffered_draw | GM_StaticTextMem::Draw | game | no |
| 2726 | 0x00571ad0 | gui_widget_text_buffered_set_text | GM_StaticTextMem::SetText | game | no |
| 2727 | 0x00571b00 | gui_widget_text_num_force_update | GM_StaticTextNum::SetDword | game | no |
| 2728 | 0x00571b30 | gui_widget_text_num_draw | GM_StaticTextNum::Draw | game | no |
| 2729 | 0x00571c00 | gui_widget_text_time_force_update | GM_StaticTextTime::SetDword | game | no |
| 2730 | 0x00571c70 | gui_widget_text_time_draw | GM_StaticTextTime::Draw | game | no |
| 2731 | 0x00571d00 | gui_widget_button_center_draw | GM_Button::Draw | game | no |
| 2732 | 0x00571d70 | gui_widget_button_left_draw |  | game | no |
| 2733 | 0x00571de0 | gui_widget_button_right_draw |  | game | no |
| 2734 | 0x00571e50 | gui_widget_button_highlight_draw |  | game | no |
| 2735 | 0x00571ec0 | gui_widget_button_right_white_draw |  | game | no |
| 2736 | 0x00571f20 | gui_widget_triangle_draw | GM_Triangle::Draw | game | no |
| 2737 | 0x00571f60 | gui_widget_activate_on_hover_mouse |  | game | no |
| 2738 | 0x00571f80 | gui_widget_checkbox_draw | GM_CheckBox::Draw | game | no |
| 2739 | 0x005720f0 | gui_widget_checkbox_key | GM_CheckBox::Key | game | no |
| 2740 | 0x00572110 | gui_widget_checkbox_mouse |  | game | no |
| 2741 | 0x00572130 | gui_widget_combo_draw | GM_ComboBox::Draw | game | no |
| 2742 | 0x005722e0 | gui_widget_combo_key | GM_ComboBox::Key | game | no |
| 2743 | 0x00572390 | gui_widget_combo_mouse |  | game | no |
| 2744 | 0x00572430 | gui_widget_combo_range_ctor |  | game | no |
| 2745 | 0x00572690 | gui_widget_combo_range_scalar_deleting_dtor |  | game | no |
| 2746 | 0x005726b0 | gui_widget_combo_range_dtor |  | game | no |
| 2747 | 0x00572700 | gui_widget_combo_range_force_update |  | game | no |
| 2748 | 0x00572720 | gui_widget_combo_range_key |  | game | no |
| 2749 | 0x005727d0 | gui_widget_combo_range_mouse |  | game | no |
| 2750 | 0x00572870 | gui_widget_slider_float_draw | GM_Slider::Draw | game | no |
| 2751 | 0x00572b10 | gui_widget_slider_float_key | GM_Slider::Key | game | no |
| 2752 | 0x00572b80 | gui_widget_slider_float_mouse |  | game | no |
| 2753 | 0x00572c90 | gui_widget_slider_num_draw | GM_SliderNum::Draw | game | no |
| 2754 | 0x00572e70 | gui_widget_slider_num_key | GM_SliderNum::Key | game | no |
| 2755 | 0x00572f10 | gui_widget_slider_num_mouse |  | game | no |
| 2756 | 0x00572ff0 | gui_widget_slider_int_draw | GM_SliderInteger::Draw | game | no |
| 2757 | 0x005731b0 | gui_widget_slider_int_key | GM_SliderInteger::Key | game | no |
| 2758 | 0x00573230 | gui_widget_slider_int_mouse |  | game | no |
| 2759 | 0x005733d0 | gui_widget_scrollbar_draw |  | game | no |
| 2760 | 0x00573490 | gui_widget_scrollbar_mouse |  | game | no |
| 2761 | 0x00573510 | gui_widget_progress_bar_draw |  | game | no |
| 2762 | 0x00573580 | gui_widget_progress_bar_track_draw | GM_ProgressBar::Draw | game | no |
| 2763 | 0x00573600 | gui_widget_axis_range_draw |  | game | no |
| 2764 | 0x00573860 | gui_widget_axis_range_mouse |  | game | no |
| 2765 | 0x005739f0 | gui_widget_key_binding_ctor |  | game | no |
| 2766 | 0x00573b50 | gui_widget_key_binding_draw |  | game | no |
| 2767 | 0x00573c70 | gui_widget_key_binding_force_update |  | game | no |
| 2768 | 0x00573da0 | gui_widget_key_binding_key |  | game | no |
| 2769 | 0x00573f00 | gui_widget_key_binding_mouse |  | game | no |
| 2770 | 0x00573f80 | gui_widget_save_slot_ctor |  | game | no |
| 2771 | 0x00574180 | gui_widget_save_slot_scalar_deleting_dtor |  | game | no |
| 2772 | 0x005741a0 | gui_widget_save_slot_copy_ctor |  | game | no |
| 2773 | 0x00574350 | gui_widget_save_slot_dtor |  | game | no |
| 2774 | 0x005743a0 | gui_widget_save_slot_draw |  | game | no |
| 2775 | 0x00574560 | gui_widget_save_slot_set_text |  | game | no |
| 2776 | 0x005745b0 | gui_widget_net_player_ctor | GM_NetPlayer::{ctor} | game | no |
| 2777 | 0x00574680 | gui_widget_net_player_scalar_deleting_dtor |  | game | no |
| 2778 | 0x005746a0 | gui_widget_net_player_dtor |  | game | no |
| 2779 | 0x005746b0 | gui_widget_net_player_draw | GM_NetPlayer::Draw | game | no |
| 2780 | 0x005749f0 | gui_widget_net_player_is_point_inside |  | game | no |
| 2781 | 0x00574a40 | stub_noop_args0_00574a40 |  | empty | yes |
| 2782 | 0x00574a50 | gui_widget_key_activate | GM_Button::Key | game | no |
| 2783 | 0x00574a70 | gui_widget_click_activate |  | game | no |
| 2784 | 0x00574a90 | gui_widget_net_player_set_row |  | game | no |
| 2785 | 0x00574b00 | gui_widget_net_player_get_pointer | GM_NetPlayer::GetPointer | game | no |
| 2786 | 0x00574b10 | gui_widget_edit_text_ctor | GM_TextEdit::{ctor} | game | no |
| 2787 | 0x00574b70 | gui_widget_edit_text_key_max10 | GM_TextEdit::Key | game | no |
| 2788 | 0x00574cf0 | gui_widget_edit_text_set_text | GM_TextEdit::SetText | game | no |
| 2789 | 0x00574d30 | gui_widget_edit_text_get_text | GM_TextEdit::GetText | game | no |
| 2790 | 0x00574d60 | gui_widget_edit_text_draw | GM_TextEdit::Draw | game | no |
| 2791 | 0x00574e20 | gui_widget_edit_text_key_max31 |  | game | no |
| 2792 | 0x00574fa0 | gui_widget_edit_number_ctor | GM_EditNum::{ctor} | game | no |
| 2793 | 0x00575000 | gui_widget_edit_number_draw | GM_EditNum::Draw | game | no |
| 2794 | 0x005750a0 | gui_widget_edit_number_key | GM_EditNum::Key | game | no |
| 2795 | 0x00575270 | gui_widget_edit_number_set_value | GM_EditNum::SetDword | game | no |
| 2796 | 0x005752b0 | gui_widget_edit_number_get_value | GM_EditNum::GetDword | game | no |
| 2797 | 0x005752d0 | gui_format_ip_address |  | game | no |
| 2798 | 0x00575350 | gui_widget_edit_ip_ctor |  | game | no |
| 2799 | 0x005753b0 | gui_widget_edit_ip_draw |  | game | no |
| 2800 | 0x00575540 | gui_widget_edit_ip_key |  | game | no |
| 2801 | 0x005756f0 | gui_widget_text_block_ctor | GM_StaticTextBig::{ctor} | game | no |
| 2802 | 0x00575780 | gui_widget_text_block_draw | GM_StaticTextBig::Draw | game | no |
| 2803 | 0x005757f0 | stub_ret0_args20_005757f0 |  | empty | yes |
| 2804 | 0x00575800 | gui_widget_text_block_clear | GM_StaticTextBig::Clear | game | no |
| 2805 | 0x00575810 | gui_widget_text_block_add_text | GM_StaticTextBig::AddText | game | no |
| 2806 | 0x005758d0 | gui_widget_car_carousel_ctor | GM_ListCars::{ctor} | game | no |
| 2807 | 0x00575920 | gui_widget_dtor | GM_Component::{dtor} | game | no |
| 2808 | 0x00575930 | gui_widget_car_carousel_draw | GM_ListCars::Draw | game | no |
| 2809 | 0x00575a60 | stub_ret0_args8_00575a60 |  | empty | yes |
| 2810 | 0x00575a70 | gui_widget_car_carousel_mouse |  | game | no |
| 2811 | 0x00575b50 | gui_widget_car_carousel_tick | GM_ListCars::Tick | game | no |
| 2812 | 0x00575be0 | gui_widget_car_carousel_set_list | GM_ListCars::SetPointer | game | no |
| 2813 | 0x00575bf0 | gui_widget_car_carousel_set_index | GM_ListCars::SetDword | game | no |
| 2814 | 0x00575c00 | stub_noop_args8_00575c00 |  | empty | yes |
| 2815 | 0x00575c10 | stl_construct_dword |  | library | no |
| 2816 | 0x00575c20 | crt_static_init_guard_00575c20 |  | start-up | no |
| 2817 | 0x00575c40 | crt_atexit_register_00575c40 |  | start-up | no |
| 2818 | 0x00575c50 | gui_combo_dropdown_screen_ctor | GM_ComboMenu::{ctor} | game | no |
| 2819 | 0x00575ea0 | gui_combo_dropdown_tick | GM_ComboMenu::OnClick | game | no |
| 2820 | 0x00575f50 | gui_notice_panel_ctor |  | game | no |
| 2821 | 0x005761d0 | gui_notice_panel_ctor_from_strings |  | game | no |
| 2822 | 0x00576450 | gui_notice_panel_tick |  | game | no |
| 2823 | 0x005764c0 | gui_question_box_ctor | GM_QuestionBox::{ctor} | game | no |
| 2824 | 0x00576560 | gui_question_box_tick | GM_QuestionBox::OnClick | game | no |
| 2825 | 0x00576620 | gui_message_box_ctor |  | game | no |
| 2826 | 0x005767a0 | gui_message_box_tick |  | game | no |
| 2827 | 0x00576810 | gui_main_menu_exit_box_ctor | GM_MainMenuExit::OnCreate | game | no |
| 2828 | 0x00576890 | gui_main_menu_exit_box_tick | GM_MainMenuExit::OnClick | game | no |
| 2829 | 0x00576920 | gui_main_menu_ctor | GM_MainMenu::OnCreate | game | no |
| 2830 | 0x00576a20 | gui_main_menu_tick | GM_MainMenu::OnClick | game | no |
| 2831 | 0x00576cc0 | gui_game_menu_exit_box_ctor | GM_GameMenuExit::OnCreate | game | no |
| 2832 | 0x00576d40 | gui_game_menu_exit_box_tick | GM_GameMenuExit::OnClick | game | no |
| 2833 | 0x00576dd0 | gui_game_menu_ctor | GM_GameMenu::OnCreate | game | no |
| 2834 | 0x00576e30 | gui_game_menu_on_exchange |  | game | no |
| 2835 | 0x00576e60 | gui_game_menu_tick | GM_GameMenu::OnClick | game | no |
| 2836 | 0x00576fe0 | gui_options_audio_video_ctor |  | game | no |
| 2837 | 0x005771a0 | thunk_gui_menu_on_close_child |  | jump stub | no |
| 2838 | 0x005771b0 | gui_options_audio_video_tick |  | game | no |
| 2839 | 0x00577990 | gui_options_ctor | GM_Options::OnCreate | game | no |
| 2840 | 0x00577a20 | gui_options_tick | GM_Options::OnClick | game | no |
| 2841 | 0x00577b10 | gui_options_controls_ctor | GM_OptionsControls::OnCreate | game | no |
| 2842 | 0x00577b90 | gui_options_controls_on_exchange | GM_OptionsControls::SetUpTexts | game | no |
| 2843 | 0x00577d20 | gui_options_controls_close |  | game | no |
| 2844 | 0x00577d50 | gui_options_controls_tick | GM_OptionsControls::OnClick | game | no |
| 2845 | 0x005782e0 | gui_key_capture_ctor |  | game | no |
| 2846 | 0x00578370 | gui_key_capture_on_close_child |  | game | no |
| 2847 | 0x005783a0 | gui_key_capture_tick |  | game | no |
| 2848 | 0x005786e0 | gui_key_conflict_ctor |  | game | no |
| 2849 | 0x00578790 | gui_menu_scalar_deleting_dtor_common |  | game | no |
| 2850 | 0x005787b0 | thunk_gui_menu_dtor |  | jump stub | no |
| 2851 | 0x005787c0 | gui_key_conflict_tick |  | game | no |
| 2852 | 0x00578940 | gui_inventory_format_slot_row |  | game | no |
| 2853 | 0x00578a30 | gui_inventory_ctor |  | game | no |
| 2854 | 0x00578d10 | gui_inventory_on_close_child |  | game | no |
| 2855 | 0x00578d90 | gui_inventory_tick |  | game | no |
| 2856 | 0x00579020 | gui_action_menu_ctor | GM_ItemPickUp::OnCreate | game | no |
| 2857 | 0x00579480 | gui_action_menu_scalar_deleting_dtor |  | game | no |
| 2858 | 0x005794a0 | gui_action_menu_dtor | GM_ItemPickUp::{dtor} | game | no |
| 2859 | 0x005794d0 | gui_action_menu_pick_up | GM_ItemPickUp::PickUp | game | no |
| 2860 | 0x00579590 | gui_action_menu_on_close_child |  | game | no |
| 2861 | 0x00579610 | gui_action_menu_tick | GM_ItemPickUp::OnKey | game | no |
| 2862 | 0x00579900 | gui_profile_select_ctor | GM_ProfileSelect::OnCreate | game | no |
| 2863 | 0x005799d0 | gui_profile_select_on_exchange |  | game | no |
| 2864 | 0x00579a00 | gui_profile_select_build_rows |  | game | no |
| 2865 | 0x00579bf0 | gui_profile_select_on_close_child | GM_ProfileSelect::OnCloseChild | game | no |
| 2866 | 0x00579cc0 | gui_profile_select_tick | GM_ProfileSelect::OnClick | game | no |
| 2867 | 0x00579fb0 | gui_profile_create_ctor | GM_ProfileCreate::OnCreate | game | no |
| 2868 | 0x0057a070 | gui_profile_create_scalar_deleting_dtor |  | game | no |
| 2869 | 0x0057a090 | gui_profile_create_dtor |  | game | no |
| 2870 | 0x0057a0f0 | gui_profile_create_tick | GM_ProfileCreate::OnClick | game | no |
| 2871 | 0x0057a1f0 | gui_profile_delete_ctor | GM_ProfileDelete::OnCreate | game | no |
| 2872 | 0x0057a370 | gui_profile_delete_on_close_child | GM_ProfileDelete::OnCloseChild | game | no |
| 2873 | 0x0057a3c0 | gui_profile_delete_tick | GM_ProfileDelete::OnClick | game | no |
| 2874 | 0x0057a4a0 | gui_load_game_ctor | GM_LoadGame::OnCreate | game | no |
| 2875 | 0x0057a670 | gui_load_game_tick | GM_LoadGame::OnClick | game | no |
| 2876 | 0x0057aaf0 | gui_free_ride_ctor | GM_FreeRide::OnCreate | game | no |
| 2877 | 0x0057ac40 | gui_free_ride_on_close_child | GM_FreeRide::OnCloseChild | game | no |
| 2878 | 0x0057ad80 | gui_free_ride_tick | GM_FreeRide::OnClick | game | no |
| 2879 | 0x0057aff0 | gui_free_ride_location_ctor |  | game | no |
| 2880 | 0x0057b0b0 | gui_free_ride_location_tick |  | game | no |
| 2881 | 0x0057b150 | gui_session_list_ctor |  | game | no |
| 2882 | 0x0057b2e0 | gui_session_list_tick |  | game | no |
| 2883 | 0x0057b3a0 | gui_gun_shop_ctor | GM_GunShop::OnCreate | game | no |
| 2884 | 0x0057b530 | gui_gun_shop_format_slot_row |  | game | no |
| 2885 | 0x0057b600 | gui_gun_shop_refresh_slots | GM_GunShop::RefreshInventory | game | no |
| 2886 | 0x0057b700 | gui_gun_shop_tick | GM_GunShop::OnClick | game | no |
| 2887 | 0x0057b930 | gui_garage_select_ctor | GM_GarageSelect::OnCreate | game | no |
| 2888 | 0x0057bd10 | gui_garage_select_tick | GM_GarageSelect::OnClick | game | no |
| 2889 | 0x0057bfa0 | gui_garage_full_ctor | GM_GarageFull::OnCreate | game | no |
| 2890 | 0x0057c340 | gui_garage_full_tick | GM_GarageFull::OnClick | game | no |
| 2891 | 0x0057c540 | gui_garage_summary_ctor | GM_GarageSummary::OnCreate | game | no |
| 2892 | 0x0057c880 | gui_garage_summary_tick | GM_GarageSummary::OnKey | game | no |
| 2893 | 0x0057c8e0 | gui_game_over_ctor | GM_GameFailed::OnCreate | game | no |
| 2894 | 0x0057ca40 | gui_game_over_tick | GM_GameFailed::OnClick | game | no |
| 2895 | 0x0057cab0 | gui_racing_game_menu_ctor | GM_GameMenuRacing::OnCreate | game | no |
| 2896 | 0x0057cb40 | gui_racing_game_menu_tick | GM_GameMenuRacing::OnClick | game | no |
| 2897 | 0x0057cc90 | gui_load_progress_ctor | GM_LoadProgress::OnCreate | game | no |
| 2898 | 0x0057cf80 | gui_load_progress_on_exchange |  | game | no |
| 2899 | 0x0057d0c0 | gui_load_progress_tick | GM_LoadProgress::OnTick | game | no |
| 2900 | 0x0057d240 | gui_load_progress_set_progress_game_init | GM_LoadProgress::SetProgressGameInit | game | no |
| 2901 | 0x0057d320 | gui_load_progress_set_progress_mission_open | GM_LoadProgress::SetProgressMissionOpen | game | no |
| 2902 | 0x0057d400 | gui_load_progress_set_caption |  | game | no |
| 2903 | 0x0057d420 | gui_load_progress_present | GM_LoadProgress::Present | game | no |
| 2904 | 0x0057d4b0 | gui_free_ride_mode_ctor |  | game | no |
| 2905 | 0x0057d580 | gui_free_ride_mode_tick |  | game | no |
| 2906 | 0x0057d6e0 | crt_static_init_guard_0057d6e0 |  | start-up | no |
| 2907 | 0x0057d700 | crt_atexit_register_0057d700 |  | start-up | no |
| 2908 | 0x0057d710 | crt_static_init_textdb |  | library | no |
| 2909 | 0x0057d720 | crt_zero_init_textdb |  | library | no |
| 2910 | 0x0057d730 | crt_atexit_register_textdb |  | start-up | no |
| 2911 | 0x0057d740 | crt_atexit_free_textdb |  | library | no |
| 2912 | 0x0057d750 | textdb_ctor | G_TextDatabase::{ctor} | game | yes |
| 2913 | 0x0057d760 | textdb_dtor | G_TextDatabase::{dtor} | game | yes |
| 2914 | 0x0057d770 | textdb_load | G_TextDatabase::LoadDatabase | game | yes |
| 2915 | 0x0057d820 | textdb_unload | G_TextDatabase::Unload | game | yes |
| 2916 | 0x0057d850 | textdb_get_string_by_id | G_TextDatabase::GetText | game | yes |
| 2917 | 0x0057d8b0 | textdb_get_string_by_id_or_null | G_TextDatabase::GetTextOrNULL | game | yes |
| 2918 | 0x0057d910 | crt_static_init_guard_0057d910 |  | start-up | no |
| 2919 | 0x0057d930 | crt_atexit_register_0057d930 |  | start-up | no |
| 2920 | 0x0057d940 | crt_static_init_guard_0057d940 |  | start-up | no |
| 2921 | 0x0057d960 | crt_atexit_register_0057d960 |  | start-up | no |
| 2922 | 0x0057d970 | crt_static_init_collision |  | library | no |
| 2923 | 0x0057d980 | collision_construct_singleton |  | game | no |
| 2924 | 0x0057d990 | crt_atexit_register_collision |  | start-up | no |
| 2925 | 0x0057d9a0 | crt_atexit_free_collision |  | library | no |
| 2926 | 0x0057d9b0 | collision_dtor | g_collision::{dtor} | game | no |
| 2927 | 0x0057da00 | collision_free_level_data | g_collision::DeleteCollsLevel | game | no |
| 2928 | 0x0057dab0 | collision_classify_static_primitives | GrantCoherence | game | no |
| 2929 | 0x0057dca0 | collision_load_level | g_collision::LoadCollision | game | no |
| 2930 | 0x0057e740 | collision_dyn_optimize_tick | g_collision::DynOptimizeTick | game | no |
| 2931 | 0x0057e7f0 | collision_dyn_insert | g_collision::DynInsert | game | no |
| 2932 | 0x0057e9e0 | collision_dyn_erase | g_collision::DynErase | game | no |
| 2933 | 0x0057ebf0 | collision_dyn_update | g_collision::DynUpdate | game | no |
| 2934 | 0x0057ee40 | collision_dyn_set_next_owner | g_collision::DynSetNextCollOwner | game | no |
| 2935 | 0x0057ee90 | collision_dyn_set_next_multiple_owners | g_collision::DynSetNextCollOwnerMult | game | no |
| 2936 | 0x0057eed0 | collision_dyn_clear_all | g_collision::DynWipeOut | game | no |
| 2937 | 0x0057f150 | collision_dyn_take_out_to_list | g_collision::DynGetIn | game | no |
| 2938 | 0x0057f300 | collision_dyn_put_back_from_list | g_collision::DynGetOut | game | no |
| 2939 | 0x0057f360 | collision_box_in_dynamics | g_collision::BoxInDynamic | game | no |
| 2940 | 0x0057f5e0 | collision_box_in_primitive_volume | g_collision::BoxInNonFace | game | no |
| 2941 | 0x0057f7f0 | collision_box_in_tree_level | g_collision::BoxInTreeLevel | game | no |
| 2942 | 0x0057f9e0 | collision_test_moving_box | g_collision::_TestDBox | game | no |
| 2943 | 0x005800d0 | collision_ctor |  | game | no |
| 2944 | 0x00580140 | crt_static_init_collision_line |  | library | no |
| 2945 | 0x00580160 | crt_atexit_register_collision_line |  | start-up | no |
| 2946 | 0x00580170 | collision_line_in_dynamics | g_collision::LineInDynamics | game | no |
| 2947 | 0x005806b0 | collision_line_in_dynamics_inner | g_collision::LineInDynamicsInnerDyn | game | no |
| 2948 | 0x00580c50 | collision_line_vs_aabb | g_collision::LineInAABox | game | no |
| 2949 | 0x00580ff0 | collision_line_vs_aabb_from_inside | g_collision::LineInAABoxInverted | game | no |
| 2950 | 0x00581210 | collision_line_in_primitive_volume | g_collision::LineInNonface | game | no |
| 2951 | 0x005817d0 | collision_line_in_tree_level | g_collision::LineInTreeLevel | game | no |
| 2952 | 0x00581c40 | collision_test_line_vertical | g_collision::_TestLineV | game | no |
| 2953 | 0x00582120 | collision_test_line_vertical_inner_dyn | g_collision::_TestLineVInnerDyn | game | no |
| 2954 | 0x00582600 | collision_test_line_horizontal_static | g_collision::TestLineHStatic | game | no |
| 2955 | 0x00583570 | collision_test_line_horizontal_dynamic | g_collision::TestLineHDynamic | game | no |
| 2956 | 0x005838a0 | collision_test_line_horizontal | g_collision::_TestLineH | game | no |
| 2957 | 0x005848e0 | collision_line_in_vehicle | g_collision::LineInVehicle | game | no |
| 2958 | 0x00584cb0 | collision_test_line_in_vehicle | g_collision::TestLineInVehicle | game | no |
| 2959 | 0x00584f70 | crt_static_init_collision_collect |  | library | no |
| 2960 | 0x00584f90 | crt_atexit_register_collision_collect |  | start-up | no |
| 2961 | 0x00584fa0 | collision_collect_primitive_volume_in_sphere | g_collision::LocalityInNonface | game | no |
| 2962 | 0x005854a0 | collision_collect_tree_level_in_sphere | g_collision::LocalityInTreeLevel | game | no |
| 2963 | 0x00585510 | collision_collect_static_hits_in_sphere | g_collision::FindStaticCollsInLocality | game | no |
| 2964 | 0x005856c0 | collision_find_hits_for_frame | g_collision::FindCollsByFrame | game | no |
| 2965 | 0x00585890 | collision_find_dynamic_line_hits | g_collision::FindDynamicCollsInLine | game | no |
| 2966 | 0x00586080 | crt_static_init_collision_sphere |  | library | no |
| 2967 | 0x005860a0 | crt_atexit_register_collision_sphere |  | start-up | no |
| 2968 | 0x005860b0 | collision_sphere_in_dynamics | g_collision::SphereInDynamics | game | no |
| 2969 | 0x00586fd0 | collision_sphere_vs_edge | g_collision::SphereInEdge | game | no |
| 2970 | 0x00587570 | collision_sphere_vs_triangle | g_collision::SphereInFace | game | no |
| 2971 | 0x00588140 | collision_sphere_vs_aabb | g_collision::SphereInAABox | game | no |
| 2972 | 0x0058c6a0 | collision_sphere_in_primitive_volume | g_collision::SphereInNonface | game | no |
| 2973 | 0x0058e970 | collision_sphere_in_tree_level | g_collision::SphereInTreeLevel | game | no |
| 2974 | 0x0058eaa0 | collision_test_sphere_swept | g_collision::_TestSphereB | game | no |
| 2975 | 0x0058f670 | collision_slide_sphere |  | game | no |
| 2976 | 0x0058fb00 | collision_earliest_contact_between_paths | g_collision::TestCurveCurve | game | no |
| 2977 | 0x0058fd30 | collision_sphere_in_vehicle | g_collision::SphereInVehicle | game | no |
| 2978 | 0x00590590 | collision_test_sphere_in_vehicle | g_collision::TestSphereInVehicle | game | no |
| 2979 | 0x005909d0 | crt_static_init_collision_api |  | library | no |
| 2980 | 0x005909f0 | crt_atexit_register_collision_api |  | start-up | no |
| 2981 | 0x00590a00 | collision_teardown | g_collision::GameDone | game | no |
| 2982 | 0x00590a10 | collision_test_line_vertical_thunk | g_collision::TestLineV | game | no |
| 2983 | 0x00590a20 | collision_test_line_vertical_inner_dyn_thunk | g_collision::TestLineVInnerDyn | game | no |
| 2984 | 0x00590a30 | thunk_collision_test_line_horizontal | g_collision::TestLineH | jump stub | no |
| 2985 | 0x00590a40 | collision_test_sphere_swept_thunk | g_collision::TestSphereB | game | no |
| 2986 | 0x00590a60 | collision_test_sphere_slide |  | game | no |
| 2987 | 0x00590ab0 | thunk_collision_test_moving_box | g_collision::TestDBox | jump stub | no |
| 2988 | 0x00590ac0 | collision_test_character_proxy | g_collision::TestPanak2 | game | no |
| 2989 | 0x00591530 | collision_test_character_proxy_in_vehicle | g_collision::TestPanak2InVehicle | game | no |
| 2990 | 0x00591f20 | crt_static_init_line_batch |  | library | no |
| 2991 | 0x00591f40 | crt_atexit_register_line_batch |  | start-up | no |
| 2992 | 0x00591f50 | line_batch_add |  | game | no |
| 2993 | 0x00591fe0 | line_batch_draw |  | game | no |
| 2994 | 0x00592030 | line_batch_reset |  | game | no |
| 2995 | 0x00592050 | crt_static_init_def_tables |  | library | no |
| 2996 | 0x00592070 | crt_atexit_register_def_tables |  | start-up | no |
| 2997 | 0x00592080 | data_load_def_tables | LoadMaterialsFromBin | game | yes |
| 2998 | 0x00592240 | data_unload_def_tables | UnloadMaterials | game | yes |
| 2999 | 0x005922c0 | crt_static_init_shot_skeleton |  | library | no |
| 3000 | 0x005922e0 | crt_atexit_register_shot_skeleton |  | start-up | no |
| 3001 | 0x005922f0 | shot_skeleton_init | C_ShotSkeleton::Init | game | yes |
| 3002 | 0x00592350 | shot_skeleton_test_collision | C_ShotSkeleton::TestCollision | game | yes |
| 3003 | 0x005929c0 | crt_static_init_event_msg |  | library | no |
| 3004 | 0x005929e0 | crt_atexit_register_005929e0 |  | start-up | no |
| 3005 | 0x005929f0 | event_msg_serialize_bytes |  | game | no |
| 3006 | 0x00592a40 | event_msg_serialize_bytes_at |  | game | no |
| 3007 | 0x00592a90 | event_msg_deserialize_bytes |  | game | no |
| 3008 | 0x00592ad0 | event_msg_deserialize_cstring |  | game | no |
| 3009 | 0x00592b10 | event_msg_serialize_cstring |  | game | no |
| 3010 | 0x00592b40 | event_msg_serialize_header |  | game | no |
| 3011 | 0x00592b70 | event_msg_deserialize_header |  | game | no |
| 3012 | 0x00592ba0 | event_msg_set_body_from_wire |  | game | no |
| 3013 | 0x00592bf0 | event_msg_chat_serialize |  | game | no |
| 3014 | 0x00592c20 | event_msg_chat_deserialize |  | game | no |
| 3015 | 0x00592c60 | event_msg_player_list_serialize |  | game | no |
| 3016 | 0x00592d10 | event_msg_player_list_deserialize |  | game | no |
| 3017 | 0x00592e20 | event_msg_player_add_serialize |  | game | no |
| 3018 | 0x00592e60 | event_msg_player_add_deserialize |  | game | no |
| 3019 | 0x00592eb0 | event_msg_session_start_serialize |  | game | no |
| 3020 | 0x00592ed0 | event_msg_session_start_deserialize |  | game | no |
| 3021 | 0x00592ef0 | event_msg_u8_serialize |  | game | no |
| 3022 | 0x00592f20 | event_msg_u8_deserialize |  | game | no |
| 3023 | 0x00592f50 | event_msg_blob8_serialize |  | game | no |
| 3024 | 0x00592f80 | event_msg_blob8_deserialize |  | game | no |
| 3025 | 0x00592fb0 | event_msg_blob16_serialize |  | game | no |
| 3026 | 0x00592fe0 | event_msg_blob16_deserialize |  | game | no |
| 3027 | 0x00593010 | event_msg_dword_pair_deserialize |  | game | no |
| 3028 | 0x00593050 | event_msg_peer_latency_table_serialize |  | game | no |
| 3029 | 0x005930c0 | event_msg_peer_latency_table_deserialize |  | game | no |
| 3030 | 0x00593130 | event_msg_actor_guid_table_serialize |  | game | no |
| 3031 | 0x005931c0 | event_msg_actor_state_serialize |  | game | no |
| 3032 | 0x00593280 | event_msg_actor_state_deserialize |  | game | no |
| 3033 | 0x00593340 | event_msg_bottle_state_serialize |  | game | no |
| 3034 | 0x00593370 | event_msg_bottle_state_deserialize |  | game | no |
| 3035 | 0x005933b0 | event_msg_bottle_collision_serialize |  | game | no |
| 3036 | 0x005933e0 | event_msg_bottle_collision_deserialize |  | game | no |
| 3037 | 0x00593410 | event_msg_grenade_spawn_serialize |  | game | no |
| 3038 | 0x00593440 | event_msg_grenade_spawn_deserialize |  | game | no |
| 3039 | 0x00593470 | event_msg_explosion_serialize |  | game | no |
| 3040 | 0x005934b0 | event_msg_explosion_deserialize |  | game | no |
| 3041 | 0x00593500 | event_msg_fire_serialize |  | game | no |
| 3042 | 0x00593530 | event_msg_fire_deserialize |  | game | no |
| 3043 | 0x00593560 | event_msg_physics_state_serialize |  | game | no |
| 3044 | 0x005935f0 | event_msg_physics_state_deserialize |  | game | no |
| 3045 | 0x00593690 | event_msg_car_state_serialize |  | game | no |
| 3046 | 0x005936d0 | event_msg_car_state_deserialize |  | game | no |
| 3047 | 0x00593720 | event_msg_car_glass_break_serialize |  | game | no |
| 3048 | 0x00593770 | event_msg_car_glass_break_deserialize |  | game | no |
| 3049 | 0x005937d0 | hit_event_payload_fill |  | game | no |
| 3050 | 0x00593840 | hit_event_payload_serialize |  | game | no |
| 3051 | 0x005938c0 | hit_event_payload_deserialize |  | game | no |
| 3052 | 0x00593950 | collision_event_payload_fill |  | game | no |
| 3053 | 0x005939c0 | collision_event_payload_serialize |  | game | no |
| 3054 | 0x00593a30 | collision_event_payload_deserialize |  | game | no |
| 3055 | 0x00593aa0 | event_msg_dword_byte_serialize |  | game | no |
| 3056 | 0x00593ad0 | event_msg_dword_byte_deserialize |  | game | no |
| 3057 | 0x00593b10 | event_msg_dword_pair_serialize |  | game | no |
| 3058 | 0x00593b40 | event_msg_car_damage_serialize |  | game | no |
| 3059 | 0x00593cf0 | event_msg_car_damage_deserialize |  | game | no |
| 3060 | 0x00593ef0 | event_msg_dword_pair_reversed_serialize |  | game | no |
| 3061 | 0x00593f20 | event_msg_car_collision_damage_serialize |  | game | no |
| 3062 | 0x00593fd0 | event_msg_car_collision_damage_deserialize |  | game | no |
| 3063 | 0x00594230 | event_msg_car_part_dropout_payload_ctor |  | game | no |
| 3064 | 0x00594290 | event_msg_car_part_dropout_payload_init |  | game | no |
| 3065 | 0x005942a0 | event_msg_car_part_dropout_payload_dtor |  | game | no |
| 3066 | 0x005942c0 | event_msg_car_part_dropout_serialize |  | game | no |
| 3067 | 0x00594330 | event_msg_car_part_dropout_deserialize |  | game | no |
| 3068 | 0x005943b0 | event_msg_slot_flag_serialize |  | game | no |
| 3069 | 0x005943e0 | event_msg_slot_flag_deserialize |  | game | no |
| 3070 | 0x00594420 | event_msg_session_setting_serialize |  | game | no |
| 3071 | 0x00594460 | event_msg_session_setting_deserialize |  | game | no |
| 3072 | 0x005944b0 | event_msg_ai_racer_add_serialize |  | game | no |
| 3073 | 0x005944f0 | event_msg_ai_racer_add_deserialize |  | game | no |
| 3074 | 0x00594540 | event_msg_ai_racer_remove_serialize |  | game | no |
| 3075 | 0x00594570 | event_msg_ai_racer_remove_deserialize |  | game | no |
| 3076 | 0x005945a0 | event_msg_race_finish_serialize |  | game | no |
| 3077 | 0x005945e0 | event_msg_race_finish_deserialize |  | game | no |
| 3078 | 0x00594630 | event_msg_dword_pair_payload_ctor |  | game | no |
| 3079 | 0x00594650 | event_msg_dword_pair_payload_init |  | game | no |
| 3080 | 0x00594660 | event_msg_dword_pair_reversed_deserialize |  | game | no |
| 3081 | 0x005946a0 | event_msg_door_state_payload_ctor |  | game | no |
| 3082 | 0x005946c0 | event_msg_door_state_payload_init |  | game | no |
| 3083 | 0x005946d0 | event_msg_door_state_serialize |  | game | no |
| 3084 | 0x00594700 | event_msg_door_state_deserialize |  | game | no |
| 3085 | 0x00594740 | crt_static_init_guard_00594740 |  | start-up | no |
| 3086 | 0x00594760 | crt_atexit_register_00594760 |  | start-up | no |
| 3087 | 0x00594770 | race_open_menu_scene | OpenMenuScene | game | no |
| 3088 | 0x005947e0 | race_winners_replay_begin |  | game | yes |
| 3089 | 0x005948f0 | race_winners_replay_end |  | game | yes |
| 3090 | 0x005949c0 | race_game_loop | GameLoopSingle1 | game | yes |
| 3091 | 0x00594e90 | race_game_loop_net |  | game | no |
| 3092 | 0x00595390 | race_net_load_sync |  | game | no |
| 3093 | 0x00595a30 | race_run | RunRacing | game | no |
| 3094 | 0x00595d90 | race_menu_run | ExecuteRacingMenu | game | no |
| 3095 | 0x00595f20 | net_wait_for_session_mode |  | game | no |
| 3096 | 0x00595fb0 | net_host_session_start |  | game | no |
| 3097 | 0x00596280 | net_open_session_browser |  | game | no |
| 3098 | 0x00596370 | net_multiplayer_run |  | game | no |
| 3099 | 0x00596ad0 | race_mission6_init | RacingMisse06 | game | yes |
| 3100 | 0x00596bd0 | race_mission6_execute_loop | RacingMisse06ExecuteLoop | game | yes |
| 3101 | 0x00596c20 | event_msg_ctor |  | game | no |
| 3102 | 0x00596c50 | crt_static_init_guard_00596c50 |  | start-up | no |
| 3103 | 0x00596c70 | crt_atexit_register_00596c70 |  | start-up | no |
| 3104 | 0x00596c80 | net_session_peer_ctor |  | game | no |
| 3105 | 0x00596d00 | net_session_peer_ctor_unset |  | game | no |
| 3106 | 0x00596d80 | net_session_peer_update_latency |  | game | no |
| 3107 | 0x00596e20 | net_session_peer_append_message_bytes |  | game | no |
| 3108 | 0x00596e90 | net_session_peer_dtor |  | game | no |
| 3109 | 0x00596ed0 | net_session_ctor |  | game | no |
| 3110 | 0x00597130 | net_session_create_connection |  | game | no |
| 3111 | 0x00597190 | net_session_init_provider |  | game | no |
| 3112 | 0x005971f0 | net_session_dtor |  | game | no |
| 3113 | 0x005974c0 | net_session_enumerate_providers |  | game | no |
| 3114 | 0x00597710 | net_session_settings_addr |  | game | no |
| 3115 | 0x00597720 | net_session_game_settings_addr |  | game | no |
| 3116 | 0x00597730 | net_session_settings_save |  | game | no |
| 3117 | 0x005977e0 | net_session_settings_apply_saved |  | game | no |
| 3118 | 0x005977f0 | net_session_set_state |  | game | no |
| 3119 | 0x00597800 | net_session_settings_apply |  | game | no |
| 3120 | 0x005978b0 | net_session_selected_provider_is_valid |  | game | no |
| 3121 | 0x005978f0 | net_session_find_provider_index_by_type |  | game | no |
| 3122 | 0x00597930 | net_session_connect_selected_provider |  | game | no |
| 3123 | 0x00597ab0 | net_session_create_as_host |  | game | no |
| 3124 | 0x00597ba0 | net_session_list_available |  | game | no |
| 3125 | 0x00597e00 | net_session_join |  | game | no |
| 3126 | 0x00597eb0 | net_session_send_queued_messages |  | game | no |
| 3127 | 0x005980b0 | net_session_peer_flush_send_buffer |  | game | no |
| 3128 | 0x00598360 | net_session_send_event_msg_direct |  | game | no |
| 3129 | 0x00598460 | net_session_post_event_msg |  | game | no |
| 3130 | 0x005986f0 | net_session_send_chat_message |  | game | no |
| 3131 | 0x00598860 | net_session_find_peer_by_id |  | game | no |
| 3132 | 0x00598890 | net_session_find_peer_by_slot |  | game | no |
| 3133 | 0x005988e0 | net_session_set_name |  | game | no |
| 3134 | 0x005988f0 | net_session_leave |  | game | no |
| 3135 | 0x005989b0 | net_session_start |  | game | no |
| 3136 | 0x00598a30 | net_session_set_password |  | game | no |
| 3137 | 0x00598a40 | net_session_trim_message_log |  | game | no |
| 3138 | 0x00598aa0 | net_session_ping_tick |  | game | no |
| 3139 | 0x00598be0 | net_session_get_peer_latency_ms |  | game | no |
| 3140 | 0x00598c50 | net_session_average_remote_latency |  | game | no |
| 3141 | 0x00598cd0 | net_find_actor_by_guid |  | game | no |
| 3142 | 0x00598d50 | net_session_build_actor_guid_table |  | game | no |
| 3143 | 0x00598ea0 | net_session_clear_message_log |  | game | no |
| 3144 | 0x00598f00 | net_session_peer_id_for_actor_guid |  | game | no |
| 3145 | 0x00598f20 | net_session_game_settings_ctor |  | game | no |
| 3146 | 0x00599130 | net_session_game_settings_dtor |  | game | no |
| 3147 | 0x00599170 | net_session_set_ready_flag |  | game | no |
| 3148 | 0x005991e0 | net_session_request_ready_flag |  | game | no |
| 3149 | 0x00599250 | net_session_all_peers_ready |  | game | no |
| 3150 | 0x00599280 | net_session_broadcast_setting |  | game | no |
| 3151 | 0x00599420 | net_session_get_car_model_for_player |  | game | no |
| 3152 | 0x00599490 | net_session_return_to_lobby |  | game | no |
| 3153 | 0x005994f0 | net_session_all_players_finished_race |  | game | no |
| 3154 | 0x00599540 | net_session_reset_wait_timer |  | game | no |
| 3155 | 0x00599560 | net_session_wait_timer_expired |  | game | no |
| 3156 | 0x00599580 | net_session_is_active |  | game | no |
| 3157 | 0x005995a0 | net_session_can_start |  | game | no |
| 3158 | 0x005995d0 | net_session_local_player_is_configured |  | game | no |
| 3159 | 0x00599610 | net_session_remove_peer |  | game | no |
| 3160 | 0x005997b0 | net_session_take_roster_dirty_flag |  | game | no |
| 3161 | 0x005997c0 | net_session_push_system_message |  | game | no |
| 3162 | 0x005999d0 | net_session_tick |  | game | no |
| 3163 | 0x00599a40 | net_session_add_ai_racer |  | game | no |
| 3164 | 0x00599b50 | net_session_remove_ai_racer |  | game | no |
| 3165 | 0x00599c30 | net_session_disable_timeout_watchdog |  | game | no |
| 3166 | 0x00599cc0 | net_session_enable_timeout_watchdog |  | game | no |
| 3167 | 0x00599d20 | net_session_clear_ai_racers |  | game | no |
| 3168 | 0x00599d80 | net_session_validate_car_for_championship |  | game | no |
| 3169 | 0x00599e50 | net_session_post_scene_done |  | game | no |
| 3170 | 0x00599ed0 | net_deactivate_actors_of_peer |  | game | no |
| 3171 | 0x00599fa0 | net_session_settings_init_defaults |  | game | no |
| 3172 | 0x0059a070 | net_session_transfer_actor_ownership |  | game | no |
| 3173 | 0x0059a150 | net_session_partition_peers_by_relevance |  | game | no |
| 3174 | 0x0059a520 | net_session_build_position_grid |  | game | no |
| 3175 | 0x0059a810 | net_session_decode_position |  | game | no |
| 3176 | 0x0059a8c0 | net_session_encode_position |  | game | no |
| 3177 | 0x0059aaa0 | net_encode_fixed16 |  | game | no |
| 3178 | 0x0059ab10 | net_decode_fixed16 |  | game | no |
| 3179 | 0x0059ab90 | crt_static_init_guard_0059ab90 |  | start-up | no |
| 3180 | 0x0059abb0 | crt_atexit_register_0059abb0 |  | start-up | no |
| 3181 | 0x0059abc0 | car_net_snapshot_state |  | game | no |
| 3182 | 0x0059ad50 | thunk_car_clear_collision_damage_records |  | jump stub | no |
| 3183 | 0x0059ad60 | car_net_apply_remote_state |  | game | no |
| 3184 | 0x0059c0a0 | car_broadcast_state_net_event_msg |  | game | no |
| 3185 | 0x0059c200 | car_post_reduced_state_net_event_msg |  | game | no |
| 3186 | 0x0059c3a0 | car_post_state_net_event_msg |  | game | no |
| 3187 | 0x0059c690 | car_apply_net_event_msg |  | game | no |
| 3188 | 0x0059d2f0 | car_post_break_glass_net_event_msg |  | game | no |
| 3189 | 0x0059d3a0 | car_post_tyre_burst_net_event_msg |  | game | no |
| 3190 | 0x0059d410 | car_post_part_dropout_net_event_msg |  | game | no |
| 3191 | 0x0059d4d0 | car_post_dirty_net_event_msgs |  | game | no |
| 3192 | 0x0059d640 | car_post_collision_damage_net_event_msg |  | game | no |
| 3193 | 0x0059d6d0 | car_clear_collision_damage_records |  | game | no |
| 3194 | 0x0059d740 | car_get_collision_damage_records |  | game | no |
| 3195 | 0x0059d750 | car_queue_collision_damage_record |  | game | no |
| 3196 | 0x0059d950 | car_post_explosion_net_event_msg |  | game | no |
| 3197 | 0x0059d9d0 | crt_static_init_guard_0059d9d0 |  | start-up | no |
| 3198 | 0x0059d9f0 | crt_atexit_register_0059d9f0 |  | start-up | no |
| 3199 | 0x0059da00 | event_msg_dtor |  | game | no |
| 3200 | 0x0059da30 | crt_static_init_guard_0059da30 |  | start-up | no |
| 3201 | 0x0059da50 | crt_atexit_register_0059da50 |  | start-up | no |
| 3202 | 0x0059da60 | net_session_receive_messages |  | game | no |
| 3203 | 0x0059e120 | net_session_handle_event_msg |  | game | no |
| 3204 | 0x005a14b0 | net_session_is_host |  | game | no |
| 3205 | 0x005a14c0 | net_session_get_relevant_peer_list |  | game | no |
| 3206 | 0x005a14d0 | racing_reset_phase_timer |  | game | no |
| 3207 | 0x005a14f0 | matrix4_element_addr |  | game | yes |
| 3208 | 0x005a1510 | net_session_send_racing_setup_to_peer |  | game | no |
| 3209 | 0x005a17b0 | vec_index_addr_stride_0x4 |  | game | yes |
| 3210 | 0x005a17c0 | std_vector_begin |  | library | no |
| 3211 | 0x005a17d0 | folded_get_dword_0x18 |  | game | yes |
| 3212 | 0x005a17e0 | actor_state_event_payload_ctor |  | game | yes |
| 3213 | 0x005a1830 | event_msg_actor_state_ctor |  | game | no |
| 3214 | 0x005a1860 | event_msg_physics_state_ctor |  | game | no |
| 3215 | 0x005a1890 | event_msg_car_state_ctor |  | game | no |
| 3216 | 0x005a18c0 | event_msg_car_glass_break_ctor |  | game | no |
| 3217 | 0x005a18f0 | event_msg_car_damage_payload_init |  | game | no |
| 3218 | 0x005a1900 | event_msg_car_damage_ctor |  | game | no |
| 3219 | 0x005a1930 | event_msg_dword_pair_payload_init_005a1930 |  | game | no |
| 3220 | 0x005a1940 | event_msg_dword_pair_reversed_ctor |  | game | no |
| 3221 | 0x005a1970 | event_msg_car_collision_damage_payload_init |  | game | no |
| 3222 | 0x005a1980 | event_msg_car_collision_damage_ctor |  | game | no |
| 3223 | 0x005a19b0 | event_msg_tyre_burst_ctor |  | game | no |
| 3224 | 0x005a19e0 | event_msg_car_part_dropout_ctor |  | game | no |
| 3225 | 0x005a1a10 | event_msg_car_explosion_ctor |  | game | no |
| 3226 | 0x005a1a40 | event_msg_hit_ctor |  | game | no |
| 3227 | 0x005a1a70 | event_msg_collision_ctor |  | game | no |
| 3228 | 0x005a1aa0 | event_msg_race_camera_ctor |  | game | no |
| 3229 | 0x005a1ad0 | event_msg_door_state_ctor |  | game | no |
| 3230 | 0x005a1b00 | crt_static_init_guard_005a1b00 |  | start-up | no |
| 3231 | 0x005a1b20 | crt_atexit_register_005a1b20 |  | start-up | no |
| 3232 | 0x005a1b30 | vec3_scatter_direction |  | game | yes |
| 3233 | 0x005a1d60 | particle_dtor | C_Particle::{dtor} | game | yes |
| 3234 | 0x005a1d70 | particle_release |  | game | yes |
| 3235 | 0x005a1da0 | particle_create | C_Particle::Create | game | yes |
| 3236 | 0x005a22d0 | particle_begin_phase | C_Particle::UpdateDataByPhase | game | yes |
| 3237 | 0x005a2830 | particle_tick | C_Particle::Tick | game | yes |
| 3238 | 0x005a3150 | crt_static_init_guard_005a3150 |  | start-up | no |
| 3239 | 0x005a3170 | crt_atexit_register_005a3170 |  | start-up | no |
| 3240 | 0x005a3180 | particle_effect_dtor | C_ParticleEmitter::{dtor} | game | yes |
| 3241 | 0x005a3220 | particle_effect_destroy | C_ParticleEmitter::Destroy | game | yes |
| 3242 | 0x005a3290 | particle_effect_init | C_ParticleEmitter::Init | game | yes |
| 3243 | 0x005a3320 | particle_effect_spawn_particle | C_ParticleEmitter::CreateParticle | game | yes |
| 3244 | 0x005a3570 | particle_effect_tick | C_ParticleEmitter::Tick | game | yes |
| 3245 | 0x005a38d0 | stl_copy_dwords_fastcall |  | library | no |
| 3246 | 0x005a38f0 | crt_static_init_guard_005a38f0 |  | start-up | no |
| 3247 | 0x005a3910 | crt_atexit_register_005a3910 |  | start-up | no |
| 3248 | 0x005a3920 | particle_pool_static_init |  | start-up | yes |
| 3249 | 0x005a3930 | particle_pool_static_ctor |  | start-up | yes |
| 3250 | 0x005a3950 | particle_pool_register_atexit_dtor |  | start-up | yes |
| 3251 | 0x005a3960 | particle_pool_static_dtor |  | start-up | yes |
| 3252 | 0x005a3980 | particle_type_pool_static_init |  | start-up | yes |
| 3253 | 0x005a3990 | particle_type_pool_static_ctor |  | start-up | yes |
| 3254 | 0x005a39b0 | particle_type_pool_register_atexit_dtor |  | start-up | yes |
| 3255 | 0x005a39c0 | particle_type_pool_static_dtor |  | start-up | yes |
| 3256 | 0x005a39e0 | particle_phase_pool_static_init |  | start-up | yes |
| 3257 | 0x005a39f0 | particle_phase_pool_static_ctor |  | start-up | yes |
| 3258 | 0x005a3a10 | particle_phase_pool_register_atexit_dtor |  | start-up | yes |
| 3259 | 0x005a3a20 | particle_phase_pool_static_dtor |  | start-up | yes |
| 3260 | 0x005a3a40 | particle_effect_pool_static_init |  | start-up | yes |
| 3261 | 0x005a3a50 | particle_effect_pool_static_ctor |  | start-up | yes |
| 3262 | 0x005a3a70 | particle_effect_pool_register_atexit_dtor |  | start-up | yes |
| 3263 | 0x005a3a80 | particle_effect_pool_static_dtor |  | start-up | yes |
| 3264 | 0x005a3aa0 | particle_manager_ctor | C_ParticleManager::{ctor} | game | yes |
| 3265 | 0x005a3b20 | particle_manager_dtor | C_ParticleManager::{dtor} | game | yes |
| 3266 | 0x005a3ba0 | particle_manager_mission_start | C_ParticleManager::Mission_Start | game | yes |
| 3267 | 0x005a3bf0 | particle_manager_mission_done | C_ParticleManager::Mission_Done | game | yes |
| 3268 | 0x005a3da0 | particle_manager_load_data | C_ParticleManager::LoadData | game | yes |
| 3269 | 0x005a40b0 | particle_manager_create_particle | C_ParticleManager::CreateParticle | game | yes |
| 3270 | 0x005a4100 | particle_manager_create_particle_from_type | C_ParticleManager::CreateParticle | game | yes |
| 3271 | 0x005a4af0 | particle_manager_tick | C_ParticleManager::ClientTick | game | yes |
| 3272 | 0x005a4bb0 | particle_manager_find_by_guid | C_ParticleManager::FindGuid | game | yes |
| 3273 | 0x005a4c60 | particle_manager_destroy_particle | C_ParticleManager::DestroyParticle | game | yes |
| 3274 | 0x005a4cd0 | particle_manager_is_particle_alive | C_ParticleManager::IsParticleAlive | game | yes |
| 3275 | 0x005a4cf0 | particle_manager_set_particle_emitting | C_ParticleManager::PauseParticle | game | yes |
| 3276 | 0x005a4d10 | particle_manager_clear_emitters | C_ParticleManager::ClearEmitters | game | yes |
| 3277 | 0x005a4d70 | particle_manager_clear_data | C_ParticleManager::ClearData | game | yes |
| 3278 | 0x005a4dc0 | particle_manager_create_static_particle | C_ParticleManager::CreateSParticle | game | yes |
| 3279 | 0x005a5750 | particle_manager_load_static_particles | C_ParticleManager::LoadStaticParticles | game | yes |
| 3280 | 0x005a5b90 | string_get_mutable_data_at |  | game | yes |
| 3281 | 0x005a5c10 | chunk_open_stack_insert_at |  | game | yes |
| 3282 | 0x005a5db0 | chunk_open_stack_insert_n |  | game | yes |
| 3283 | 0x005a5fb0 | crt_static_init_guard_005a5fb0 |  | start-up | no |
| 3284 | 0x005a5fd0 | crt_atexit_register_005a5fd0 |  | start-up | no |
| 3285 | 0x005a5fe0 | chunk_enter_next | C_chunk::RAscend | game | yes |
| 3286 | 0x005a61b0 | chunk_leave | C_chunk::Descend | game | yes |
| 3287 | 0x005a6250 | chunk_bytes_remaining | C_chunk::Size | game | yes |
| 3288 | 0x005a6280 | chunk_read_string_and_leave |  | game | yes |
| 3289 | 0x005a63d0 | particle_data_type_ctor | C_PData_Type::{ctor} | game | yes |
| 3290 | 0x005a6490 | particle_data_type_load_data | C_PData_Type::LoadData | game | yes |
| 3291 | 0x005a69f0 | particle_data_ctor |  | game | yes |
| 3292 | 0x005a6a10 | particle_data_scalar_deleting_dtor | C_PData::{dtor} | game | yes |
| 3293 | 0x005a6a30 | particle_data_dtor | C_PData::{dtor} | game | yes |
| 3294 | 0x005a6a50 | particle_data_type_scalar_deleting_dtor |  | game | yes |
| 3295 | 0x005a6a70 | particle_data_type_dtor | C_PData_Type::{dtor} | game | yes |
| 3296 | 0x005a6b50 | particle_data_emitter_scalar_deleting_dtor |  | game | yes |
| 3297 | 0x005a6b70 | particle_data_emitter_dtor | C_PData_Emitter::{dtor} | game | yes |
| 3298 | 0x005a6c50 | particle_type_dtor |  | game | yes |
| 3299 | 0x005a6d80 | particle_type_reset |  | game | yes |
| 3300 | 0x005a6f60 | particle_type_init |  | game | yes |
| 3301 | 0x005a7070 | crt_static_init_guard_005a7070 |  | start-up | no |
| 3302 | 0x005a7090 | crt_atexit_register_005a7090 |  | start-up | no |
| 3303 | 0x005a70a0 | thunk_vec3_zero_static_init |  | start-up | yes |
| 3304 | 0x005a70b0 | vec3_zero_static_init |  | start-up | yes |
| 3305 | 0x005a70d0 | thunk_dir8_unit_xz_static_init |  | start-up | yes |
| 3306 | 0x005a70e0 | dir8_unit_xz_static_init |  | start-up | yes |
| 3307 | 0x005a71e0 | thunk_dir8_square_xz_static_init |  | start-up | yes |
| 3308 | 0x005a71f0 | dir8_square_xz_static_init |  | start-up | yes |
| 3309 | 0x005a72f0 | thunk_dir16_square_xz_static_init |  | start-up | yes |
| 3310 | 0x005a7300 | dir16_square_xz_static_init |  | start-up | yes |
| 3311 | 0x005a74f0 | crt_static_init_guard_005a74f0 |  | start-up | no |
| 3312 | 0x005a7510 | crt_atexit_register_005a7510 |  | start-up | no |
| 3313 | 0x005a7520 | crt_static_init_guard_005a7520 |  | start-up | no |
| 3314 | 0x005a7540 | crt_atexit_register_005a7540 |  | start-up | no |
| 3315 | 0x005a7550 | cache_base_block_static_init |  | start-up | yes |
| 3316 | 0x005a7560 | cache_base_block_static_ctor |  | start-up | yes |
| 3317 | 0x005a7570 | cache_base_block_register_atexit_dtor |  | start-up | yes |
| 3318 | 0x005a7580 | cache_base_block_static_dtor |  | start-up | yes |
| 3319 | 0x005a7590 | cache_base_block_ctor | C_cache_base_block::{ctor} | game | yes |
| 3320 | 0x005a75c0 | cache_base_block_dtor | C_cache_base_block::{dtor} | game | yes |
| 3321 | 0x005a7710 | cache_base_block_close | C_cache_base_block::Close | game | yes |
| 3322 | 0x005a7800 | cache_base_block_prepare_scene | C_cache_base_block::PrepareScene | game | yes |
| 3323 | 0x005a7830 | cache_base_block_prepare_scene_cb | C_cache_base_block::S_hlp$2095_m_cache_cpp::cbDupl | game | yes |
| 3324 | 0x005a7910 | cache_base_block_open | C_cache_base_block::Open | game | yes |
| 3325 | 0x005a8180 | cache_base_block_free_block |  | game | yes |
| 3326 | 0x005a81b0 | cache_base_block_open_model | C_cache_base_block::OpenModel | game | yes |
| 3327 | 0x005a85a0 | vector_dispose_at_0x08 |  | game | yes |
| 3328 | 0x005a85c0 | cache_base_block_tick | C_cache_base_block::Tick | game | yes |
| 3329 | 0x005a8a20 | cache_base_block_activate_block | C_cache_base_block::ActivateBlock | game | yes |
| 3330 | 0x005a8e80 | cache_base_block_deactivate_block | C_cache_base_block::DeactivateBlock | game | yes |
| 3331 | 0x005a8f90 | cache_base_block_walk_block_objects |  | game | yes |
| 3332 | 0x005a90e0 | cache_base_block_find_model | C_cache_base_block::FindModel | game | yes |
| 3333 | 0x005a9120 | cache_base_block_destroy_frame | C_cache_base_block::DestroyFrame | game | yes |
| 3334 | 0x005a91f0 | cache_base_block_reset_all_blocks | C_cache_base_block::VisibleAllFrames | game | yes |
| 3335 | 0x005a93c0 | cache_base_block_is_block_in_range | C_cache_base_block::IsBlockInRange | game | yes |
| 3336 | 0x005a9720 | cache_base_block_blocks_destroy |  | game | yes |
| 3337 | 0x005a9760 | std_vector14_destroy |  | library | no |
| 3338 | 0x005a97a0 | cache_base_block_model_pool_erase_at |  | game | yes |
| 3339 | 0x005a97e0 | cache_base_block_blocks_insert_at |  | game | yes |
| 3340 | 0x005a99e0 | cache_base_block_blocks_destroy_range |  | game | yes |
| 3341 | 0x005a9a10 | cache_base_block_model_sets_insert_at |  | game | yes |
| 3342 | 0x005a9be0 | cache_base_block_model_sets_destroy_range |  | game | yes |
| 3343 | 0x005a9c10 | std_vector44_uninit_copy |  | library | no |
| 3344 | 0x005a9c50 | cache_base_block_blocks_uninit_copy |  | game | yes |
| 3345 | 0x005a9c90 | cache_base_block_blocks_uninit_fill_n |  | game | yes |
| 3346 | 0x005a9cc0 | cache_base_block_model_sets_uninit_copy |  | game | yes |
| 3347 | 0x005a9d00 | cache_base_block_model_sets_uninit_fill_n |  | game | yes |
| 3348 | 0x005a9d30 | cache_base_block_blocks_copy_assign_forward |  | game | yes |
| 3349 | 0x005a9ee0 | cache_base_block_blocks_fill_range |  | game | yes |
| 3350 | 0x005aa0a0 | cache_base_block_blocks_copy_backward |  | game | yes |
| 3351 | 0x005aa250 | cache_base_block_model_sets_fill_range |  | game | yes |
| 3352 | 0x005aa400 | cache_base_block_model_sets_copy_backward |  | game | yes |
| 3353 | 0x005aa5d0 | std_vector44_copy_one |  | library | no |
| 3354 | 0x005aa5f0 | cache_base_block_block_construct_copy |  | game | yes |
| 3355 | 0x005aa740 | cache_base_block_model_set_construct_copy |  | game | yes |
| 3356 | 0x005aa7f0 | cache_base_block_instances_copy_assign |  | game | yes |
| 3357 | 0x005aaa50 | crt_static_init_guard_005aaa50 |  | start-up | no |
| 3358 | 0x005aaa70 | crt_atexit_register_005aaa70 |  | start-up | no |
| 3359 | 0x005aaa80 | anim_track_table_static_init |  | start-up | yes |
| 3360 | 0x005aaa90 | anim_track_table_static_ctor |  | start-up | yes |
| 3361 | 0x005aaab0 | anim_track_table_register_atexit_dtor |  | start-up | yes |
| 3362 | 0x005aaac0 | anim_track_table_static_dtor |  | start-up | yes |
| 3363 | 0x005aab20 | anim_machine_ctor | C_animations_machine_de_luxe::{ctor} | game | yes |
| 3364 | 0x005aab30 | anim_machine_load_track | C_animations_machine_de_luxe::LoadTrack | game | yes |
| 3365 | 0x005aaf80 | anim_track_dtor |  | game | yes |
| 3366 | 0x005aafb0 | anim_machine_get_track | C_animations_machine_de_luxe::GetTrack | game | yes |
| 3367 | 0x005ab020 | anim_machine_clear_non_base_tracks | C_animations_machine_de_luxe::ClearNoBaseTracks | game | yes |
| 3368 | 0x005ab170 | anim_machine_init_from_actor | C_animations_machine_de_luxe::Init | game | yes |
| 3369 | 0x005ab1e0 | anim_machine_init_from_traffic_element | C_animations_machine_de_luxe::Init | game | yes |
| 3370 | 0x005ab250 | anim_machine_init_from_model | C_animations_machine_de_luxe::Init | game | yes |
| 3371 | 0x005ab2b0 | anim_machine_reset | C_animations_machine_de_luxe::Reset | game | yes |
| 3372 | 0x005ab300 | anim_machine_sync_slot_time | C_animations_machine_de_luxe::EqualTime | game | yes |
| 3373 | 0x005ab3a0 | anim_machine_get_active_anim_time | C_animations_machine_de_luxe::GetActiveAnimTime | game | yes |
| 3374 | 0x005ab3f0 | anim_machine_stop_anims | C_animations_machine_de_luxe::StopAnims | game | yes |
| 3375 | 0x005ab410 | anim_machine_recompile_matrix | C_animations_machine_de_luxe::RecompileMatrix | game | yes |
| 3376 | 0x005ab460 | anim_machine_set_anim | C_animations_machine_de_luxe::SetAnim | game | yes |
| 3377 | 0x005abc80 | anim_machine_is_active | C_animations_machine_de_luxe::IsActive | game | yes |
| 3378 | 0x005abcc0 | anim_machine_tick | C_animations_machine_de_luxe::Tick | game | yes |
| 3379 | 0x005acb70 | anim_machine_set_extended_anim | C_animations_machine_de_luxe::SetExtendedAnim | game | yes |
| 3380 | 0x005acc60 | anim_machine_del_extended_anim | C_animations_machine_de_luxe::DelExtendedAnim | game | yes |
| 3381 | 0x005acce0 | anim_machine_get_placement_from_track | C_animations_machine_de_luxe::GetPlacementFromTCK | game | yes |
| 3382 | 0x005ace20 | anim_machine_get_track_end_point | C_animations_machine_de_luxe::GetEndPointOfTCK | game | yes |
| 3383 | 0x005ace60 | anim_machine_get_track_mixing_point | C_animations_machine_de_luxe::GetMixingPointOfTCK | game | yes |
| 3384 | 0x005acee0 | anim_machine_stage_blending_tick | C_animations_machine_de_luxe::StageBlendingTick | game | yes |
| 3385 | 0x005ad000 | anim_track_keys_resize |  | game | yes |
| 3386 | 0x005ad290 | anim_track_table_size |  | game | yes |
| 3387 | 0x005ad2c0 | anim_track_table_insert_at |  | game | yes |
| 3388 | 0x005ad4a0 | anim_track_table_destroy_range |  | game | yes |
| 3389 | 0x005ad4d0 | anim_track_table_uninit_copy |  | game | yes |
| 3390 | 0x005ad510 | anim_track_table_uninit_fill_n |  | game | yes |
| 3391 | 0x005ad540 | anim_track_table_fill_range |  | game | yes |
| 3392 | 0x005ad760 | anim_track_table_copy_backward |  | game | yes |
| 3393 | 0x005ad970 | anim_track_construct_copy |  | game | yes |
| 3394 | 0x005adaf0 | anim_track_assign |  | game | yes |
| 3395 | 0x005add00 | std_vectorc_copy_assign |  | library | no |
| 3396 | 0x005adf60 | vec_capacity_stride_0xc |  | game | yes |
| 3397 | 0x005adf80 | crt_static_init_guard_005adf80 |  | start-up | no |
| 3398 | 0x005adfa0 | crt_atexit_register_005adfa0 |  | start-up | no |
| 3399 | 0x005adfb0 | blood_tick | C_blood::Tick | game | no |
| 3400 | 0x005ae130 | blood_init | C_blood::Init | game | no |
| 3401 | 0x005ae180 | blood_manager_game_init | C_blood_manager::GameInit | game | no |
| 3402 | 0x005ae1b0 | blood_manager_game_done | C_blood_manager::GameDone | game | no |
| 3403 | 0x005ae200 | blood_manager_tick | C_blood_manager::Tick | game | no |
| 3404 | 0x005ae2a0 | blood_manager_add_blood | C_blood_manager::AddBlood | game | no |
| 3405 | 0x005ae480 | crt_static_init_guard_005ae480 |  | start-up | no |
| 3406 | 0x005ae4a0 | crt_atexit_register_005ae4a0 |  | start-up | no |
| 3407 | 0x005ae4b0 | force_feedback_effect_zero_member_at_0x04 |  | game | no |
| 3408 | 0x005ae4c0 | force_feedback_effect_ctor |  | game | no |
| 3409 | 0x005ae510 | force_feedback_effect_upload_common_params |  | game | no |
| 3410 | 0x005ae550 | force_feedback_effect_is_playing |  | game | no |
| 3411 | 0x005ae580 | force_feedback_effect_create_on_device |  | game | no |
| 3412 | 0x005ae5b0 | force_feedback_effect_constant_upload_params |  | game | no |
| 3413 | 0x005ae5d0 | force_feedback_effect_ramp_upload_params |  | game | no |
| 3414 | 0x005ae5f0 | force_feedback_effect_periodic_ctor |  | game | no |
| 3415 | 0x005ae660 | force_feedback_effect_periodic_upload_params |  | game | no |
| 3416 | 0x005ae690 | force_feedback_effect_condition_upload_params |  | game | no |
| 3417 | 0x005ae6b0 | force_feedback_manager_ctor |  | game | no |
| 3418 | 0x005ae6f0 | folded_vector_pair_free_at_0x04_0x14 | C_sledovacka::{dtor} | game | yes |
| 3419 | 0x005ae720 | force_feedback_manager_reset_handle_counter |  | game | no |
| 3420 | 0x005ae730 | force_feedback_manager_game_init |  | game | no |
| 3421 | 0x005ae7c0 | force_feedback_manager_game_done |  | game | no |
| 3422 | 0x005ae890 | force_feedback_manager_create_effect |  | game | no |
| 3423 | 0x005aeb10 | force_feedback_manager_find_effect_by_handle |  | game | no |
| 3424 | 0x005aeb80 | force_feedback_manager_set_constant_magnitude |  | game | no |
| 3425 | 0x005aebc0 | force_feedback_manager_set_ramp_range |  | game | no |
| 3426 | 0x005aec00 | force_feedback_manager_set_periodic_params |  | game | no |
| 3427 | 0x005aec60 | force_feedback_manager_set_condition_params |  | game | no |
| 3428 | 0x005aece0 | force_feedback_manager_set_gain |  | game | no |
| 3429 | 0x005aed10 | force_feedback_manager_set_direction |  | game | no |
| 3430 | 0x005aed40 | force_feedback_manager_set_duration |  | game | no |
| 3431 | 0x005aed80 | force_feedback_manager_play_effect |  | game | no |
| 3432 | 0x005af010 | force_feedback_manager_release_effect |  | game | no |
| 3433 | 0x005af0e0 | force_feedback_manager_stop_effect |  | game | no |
| 3434 | 0x005af140 | force_feedback_manager_find_evictable_effect |  | game | no |
| 3435 | 0x005af200 | force_feedback_manager_find_highest_priority_pending |  | game | no |
| 3436 | 0x005af240 | force_feedback_manager_tick |  | game | no |
| 3437 | 0x005af260 | force_feedback_manager_retry_pending_effects |  | game | no |
| 3438 | 0x005af290 | crt_static_init_guard_005af290 |  | start-up | no |
| 3439 | 0x005af2b0 | crt_atexit_register_005af2b0 |  | start-up | no |
| 3440 | 0x005af2c0 | crt_static_init_guard_005af2c0 |  | start-up | no |
| 3441 | 0x005af2e0 | crt_atexit_register_005af2e0 |  | start-up | no |
| 3442 | 0x005af2f0 | program_ctor | C_program::{ctor} | game | yes |
| 3443 | 0x005af340 | program_scalar_deleting_dtor |  | game | yes |
| 3444 | 0x005af360 | program_dtor | C_program::{dtor} | game | yes |
| 3445 | 0x005af3c0 | program_save_source_code | C_program::SaveSourceCode | game | yes |
| 3446 | 0x005af4b0 | program_load_source_code | C_program::LoadSourceCode | game | yes |
| 3447 | 0x005af730 | program_set_source_code | C_program::SetSourceCode | game | yes |
| 3448 | 0x005af780 | program_init | C_program::Init | game | yes |
| 3449 | 0x005af8a0 | program_done | C_program::Done | game | yes |
| 3450 | 0x005af9d0 | program_duplicate_from | C_program::DuplicateProgramFrom | game | yes |
| 3451 | 0x005afa30 | program_split_params | C_program::ExtrudeParams | game | yes |
| 3452 | 0x005afb00 | program_decode_operand_float | C_program::DecodeOperand | game | yes |
| 3453 | 0x005afbb0 | program_decode_operand_int | C_program::DecodeOperandInt | game | yes |
| 3454 | 0x005afc60 | program_extract_quoted_string | C_program::ExtrudeString | game | yes |
| 3455 | 0x005afca0 | program_decode_let | C_program::DecodeLet | game | yes |
| 3456 | 0x005afdd0 | program_decode_if | C_program::DecodeIf | game | yes |
| 3457 | 0x005afe70 | program_decode_params | C_program::DecodeParams | game | yes |
| 3458 | 0x005b1b60 | program_decode_instruction | C_program::DecodeInstruction | game | yes |
| 3459 | 0x005ba6a0 | program_compile | C_program::Compile | game | yes |
| 3460 | 0x005ba9a0 | program_get_float_reg | C_program::GetFloatReg | game | yes |
| 3461 | 0x005ba9c0 | program_get_frame_reg | C_program::GetFrameReg | game | yes |
| 3462 | 0x005ba9e0 | program_get_actor_reg | C_program::GetActorReg | game | yes |
| 3463 | 0x005baa00 | program_set_float_reg | C_program::SetFloatReg | game | yes |
| 3464 | 0x005baa20 | program_set_frame_reg | C_program::SetFrameReg | game | yes |
| 3465 | 0x005baa40 | program_set_actor_reg | C_program::SetActorReg | game | yes |
| 3466 | 0x005baa60 | program_next_command | C_program::NextCommand | game | yes |
| 3467 | 0x005baae0 | program_call_subroutine | C_program::CallSubroutine | game | yes |
| 3468 | 0x005bab20 | program_leave_compact_block | C_program::LeaveCompactBlock | game | yes |
| 3469 | 0x005babd0 | program_call_process | C_program::CallProcess | game | yes |
| 3470 | 0x005bac10 | program_clear_after_end | C_program::ClearAfterEnd | game | yes |
| 3471 | 0x005bacb0 | program_set_event | C_program::SetEvent | game | yes |
| 3472 | 0x005bad90 | program_is_event_id | C_program::IsEventID | game | yes |
| 3473 | 0x005bade0 | program_invalidate_actor_reg | C_program::InvalidateActorReg | game | yes |
| 3474 | 0x005bae10 | program_save_game_get_size | C_program::SaveGameGetSize | game | yes |
| 3475 | 0x005bae90 | program_save_game_save | C_program::SaveGameSave | game | yes |
| 3476 | 0x005bb020 | program_save_game_load | C_program::SaveGameLoad | game | yes |
| 3477 | 0x005bb2a0 | program_find_actor_later | C_program::FindActorLater | game | yes |
| 3478 | 0x005bb2d0 | program_process_command | C_program::Process | game | yes |
| 3479 | 0x005c7da0 | hud_set_element_flags |  | game | no |
| 3480 | 0x005c7db0 | hud_hide_element |  | game | no |
| 3481 | 0x005c7dd0 | hud_element_is_visible |  | game | no |
| 3482 | 0x005c7df0 | hud_push_element_flags |  | game | no |
| 3483 | 0x005c7fb0 | hud_pop_element_flags |  | game | no |
| 3484 | 0x005c8010 | hud_set_police_wanted_bar |  | game | no |
| 3485 | 0x005c8020 | matrix4_zero |  | game | yes |
| 3486 | 0x005c8030 | matrix4_invert_in_place |  | game | yes |
| 3487 | 0x005c8060 | quat_add |  | game | yes |
| 3488 | 0x005c80b0 | quat_sub_w_add_xyz |  | game | yes |
| 3489 | 0x005c8100 | quat_multiply_in |  | game | yes |
| 3490 | 0x005c81f0 | quat_scale_to |  | game | yes |
| 3491 | 0x005c8240 | quat_dot |  | game | yes |
| 3492 | 0x005c8270 | racing_get_racer_array_ptr |  | game | no |
| 3493 | 0x005c8280 | racing_get_racer_count |  | game | no |
| 3494 | 0x005c8290 | cache_base_block_is_loaded |  | game | yes |
| 3495 | 0x005c82a0 | i3d_frame_get_type_ptr |  | game | yes |
| 3496 | 0x005c82b0 | i3d_frame_set_position_xyz_ptrs |  | game | yes |
| 3497 | 0x005c8300 | i3d_frame_set_scale |  | game | yes |
| 3498 | 0x005c8360 | folded_get_ptr_0x90 |  | game | yes |
| 3499 | 0x005c8370 | i3d_frame_get_rotation_ptr |  | game | yes |
| 3500 | 0x005c83a0 | i3d_frame_get_world_rotation_quat |  | game | yes |
| 3501 | 0x005c83f0 | i3d_frame_get_scaled_rot_matrix_ptr |  | game | yes |
| 3502 | 0x005c8510 | i3d_frame_is_on |  | game | yes |
| 3503 | 0x005c8520 | i3d_frame_get_name |  | game | yes |
| 3504 | 0x005c8530 | i3d_frame_get_child_count_ptr |  | game | yes |
| 3505 | 0x005c8540 | i3d_animation_set_set_default_options |  | game | yes |
| 3506 | 0x005c8550 | i3d_face_group_get_material_ptr |  | game | yes |
| 3507 | 0x005c8560 | i3d_mesh_level_get_face_group_count_ptr |  | game | yes |
| 3508 | 0x005c8570 | i3d_mesh_object_get_lod_count_ptr |  | game | yes |
| 3509 | 0x005c8580 | i3d_frame_get_tag_ptr |  | game | yes |
| 3510 | 0x005c8590 | i3d_frame_get_mesh_object_ptr |  | game | yes |
| 3511 | 0x005c85a0 | i3d_camera_get_fov_ptr |  | game | yes |
| 3512 | 0x005c85b0 | i3d_lit_object_get_level_ptr |  | game | yes |
| 3513 | 0x005c85d0 | i3d_frame_get_model_name |  | game | yes |
| 3514 | 0x005c85e0 | i3d_scene_get_active_camera_ptr |  | game | yes |
| 3515 | 0x005c85f0 | i3d_scene_get_primary_sector_ptr |  | game | yes |
| 3516 | 0x005c8600 | i3d_scene_set_frame_sector_pos | I3D_scene::SetFrameSectorPos | game | yes |
| 3517 | 0x005c8630 | i3d_sound_get_volume_ptr |  | game | yes |
| 3518 | 0x005c8640 | mission_get_actor_list |  | game | yes |
| 3519 | 0x005c8650 | mission_get_particle_manager |  | game | yes |
| 3520 | 0x005c8660 | mission_set_next_mission_number |  | game | yes |
| 3521 | 0x005c8670 | mission_get_mission_number |  | game | yes |
| 3522 | 0x005c8680 | mission_commit_next_mission_number |  | game | yes |
| 3523 | 0x005c8690 | mission_set_frame_skip_count |  | game | yes |
| 3524 | 0x005c86a0 | mission_get_frame_skip_count |  | game | yes |
| 3525 | 0x005c86b0 | using_object_record_ctor |  | game | yes |
| 3526 | 0x005c86e0 | actor_get_class_id |  | game | yes |
| 3527 | 0x005c86f0 | actor_set_cached_world_pos |  | game | yes |
| 3528 | 0x005c8710 | actor_get_direction |  | game | yes |
| 3529 | 0x005c8730 | actor_mark_created_at_runtime |  | game | yes |
| 3530 | 0x005c8740 | actor_set_save_excluded |  | game | yes |
| 3531 | 0x005c8750 | actor_get_global_list |  | game | yes |
| 3532 | 0x005c8760 | program_set_ai_priority |  | game | yes |
| 3533 | 0x005c8770 | loadsave_set_mission_name_id |  | game | no |
| 3534 | 0x005c8780 | vehicle_get_special_dynamic_colls |  | game | no |
| 3535 | 0x005c8790 | vehicle_set_velocity |  | game | no |
| 3536 | 0x005c8840 | vehicle_set_angular_velocity |  | game | no |
| 3537 | 0x005c8880 | vehicle_set_auto_indicators_from_steering |  | game | no |
| 3538 | 0x005c88b0 | vehicle_set_emergency_lights |  | game | no |
| 3539 | 0x005c88e0 | vehicle_set_left_indicator |  | game | no |
| 3540 | 0x005c8920 | vehicle_set_right_indicator |  | game | no |
| 3541 | 0x005c8960 | vehicle_set_headlights |  | game | no |
| 3542 | 0x005c89a0 | vehicle_set_light_script_override |  | game | no |
| 3543 | 0x005c89e0 | vehicle_get_light_script_override |  | game | no |
| 3544 | 0x005c89f0 | car_set_tank_hit_count |  | game | no |
| 3545 | 0x005c8a10 | car_set_must_steal |  | game | no |
| 3546 | 0x005c8a20 | car_set_destroy_motor |  | game | no |
| 3547 | 0x005c8a30 | car_set_broken_motor |  | game | no |
| 3548 | 0x005c8a40 | car_get_model_name_ptr |  | game | no |
| 3549 | 0x005c8a50 | car_set_show_damage |  | game | no |
| 3550 | 0x005c8a60 | car_adjust_brake_hold_count |  | game | no |
| 3551 | 0x005c8a90 | car_set_remove_at_game_done |  | game | no |
| 3552 | 0x005c8aa0 | car_set_auto_headlights_suppressed |  | game | no |
| 3553 | 0x005c8ab0 | car_set_effect_mask |  | game | no |
| 3554 | 0x005c8ac0 | car_set_damage_inhibit_mask |  | game | no |
| 3555 | 0x005c8ad0 | cutscene_set_active |  | game | yes |
| 3556 | 0x005c8ae0 | camera_get_car |  | game | no |
| 3557 | 0x005c8af0 | police_manager_is_enabled |  | game | yes |
| 3558 | 0x005c8b00 | police_manager_set_speed_thresholds |  | game | yes |
| 3559 | 0x005c8b20 | game_get_using_object |  | game | yes |
| 3560 | 0x005c8b30 | game_request_clear_differences |  | game | yes |
| 3561 | 0x005c8b40 | game_get_pursuit_event_manager |  | game | yes |
| 3562 | 0x005c8b50 | game_get_frame_count |  | game | yes |
| 3563 | 0x005c8b60 | game_set_night_mission |  | game | yes |
| 3564 | 0x005c8b70 | game_set_timer_timeout_event |  | game | yes |
| 3565 | 0x005c8b90 | game_set_player_fire_event |  | game | yes |
| 3566 | 0x005c8bb0 | game_set_player_horn_event |  | game | yes |
| 3567 | 0x005c8bd0 | game_set_player_water_fall_event |  | game | yes |
| 3568 | 0x005c8bf0 | game_set_mission_end_action |  | game | yes |
| 3569 | 0x005c8c00 | game_set_race_state |  | game | yes |
| 3570 | 0x005c8c20 | game_get_race_state |  | game | yes |
| 3571 | 0x005c8c30 | game_set_race_result_register |  | game | yes |
| 3572 | 0x005c8c40 | game_set_actor_lightness_flag |  | game | yes |
| 3573 | 0x005c8c50 | game_set_heavy_init_enabled |  | game | yes |
| 3574 | 0x005c8c60 | game_set_rain_buffer_size |  | game | yes |
| 3575 | 0x005c8c70 | game_set_script_mission_end |  | game | yes |
| 3576 | 0x005c8c80 | car_extended_can_board |  | game | no |
| 3577 | 0x005c8ca0 | wagon_set_event |  | game | yes |
| 3578 | 0x005c8cc0 | wagon_get_target_node_id |  | game | yes |
| 3579 | 0x005c8d00 | detector_get_signal |  | game | yes |
| 3580 | 0x005c8d10 | detector_set_signal |  | game | yes |
| 3581 | 0x005c8d30 | pedestrian_manager_set_scream_enabled |  | game | no |
| 3582 | 0x005c8d40 | human_pose_set_look_target_frame |  | game | yes |
| 3583 | 0x005c8d50 | human_set_wingman_indicator |  | game | yes |
| 3584 | 0x005c8d70 | human_set_fire_target_frame |  | game | yes |
| 3585 | 0x005c8d80 | human_set_no_hit_anim |  | game | yes |
| 3586 | 0x005c8d90 | human_set_idle_anims_enabled |  | game | yes |
| 3587 | 0x005c8da0 | human_set_silent |  | game | yes |
| 3588 | 0x005c8db0 | hud_set_car_damage_bar_enabled |  | game | no |
| 3589 | 0x005c8dc0 | ai_groups_add_tracked_actor |  | game | yes |
| 3590 | 0x005c8f70 | ai_logs_clear_all_logs |  | game | yes |
| 3591 | 0x005c8fa0 | entity_get_ai_state_base_code |  | game | yes |
| 3592 | 0x005c8fe0 | entity_set_ai_state_resettable |  | game | yes |
| 3593 | 0x005c9010 | entity_set_state_switcher_suspended |  | game | yes |
| 3594 | 0x005c9040 | entity_unregister_using_object |  | game | yes |
| 3595 | 0x005c9060 | program_switch_light_map | C_program::S_help_4741C_program_cpp::SwitchLightMap | game | yes |
| 3596 | 0x005c90d0 | std_vector8_push_back |  | library | no |
| 3597 | 0x005c9290 | program_instructions_clear |  | game | yes |
| 3598 | 0x005c92c0 | program_return_stack_back |  | game | yes |
| 3599 | 0x005c92d0 | program_return_stack_push |  | game | yes |
| 3600 | 0x005c9480 | program_return_stack_pop |  | game | yes |
| 3601 | 0x005c94b0 | std_vector8_insert_at |  | library | no |
| 3602 | 0x005c96f0 | stl_max_float_ptr | Max<f> | library | no |
| 3603 | 0x005c9710 | stl_max_int_ptr |  | library | no |
| 3604 | 0x005c9720 | crt_static_init_guard_005c9720 |  | start-up | no |
| 3605 | 0x005c9740 | crt_atexit_register_005c9740 |  | start-up | no |
| 3606 | 0x005c9750 | racing_optimal_segment_ctor | C_racing_osegment::{ctor} | game | yes |
| 3607 | 0x005c9770 | racing_record_segment_points |  | game | yes |
| 3608 | 0x005c99a0 | racing_create_segments | C_racing::CreateSegments | game | yes |
| 3609 | 0x005c9c90 | racing_save_segments |  | game | yes |
| 3610 | 0x005c9e30 | racing_load_segments | C_racing::LoadSegments | game | yes |
| 3611 | 0x005ca040 | racing_clear_segments | C_racing::ClearSegments | game | yes |
| 3612 | 0x005ca0a0 | racing_get_segment_bank_for_car |  | game | yes |
| 3613 | 0x005ca0f0 | racing_finish_segment_and_advance |  | game | yes |
| 3614 | 0x005ca290 | crt_static_init_guard_005ca290 |  | start-up | no |
| 3615 | 0x005ca2b0 | crt_atexit_register_005ca2b0 |  | start-up | no |
| 3616 | 0x005ca2c0 | random_morph_static_init |  | start-up | no |
| 3617 | 0x005ca2d0 | random_morph_static_ctor |  | start-up | no |
| 3618 | 0x005ca2e0 | random_morph_register_atexit_dtor |  | start-up | no |
| 3619 | 0x005ca2f0 | random_morph_static_dtor |  | start-up | no |
| 3620 | 0x005ca300 | random_morph_set_load_raw | RMRF_S_SETREF::LoadRAWSet | game | no |
| 3621 | 0x005ca4b0 | random_morph_ctor | C_rmorf::{ctor} | game | no |
| 3622 | 0x005ca4c0 | random_morph_dtor | C_rmorf::{dtor} | game | no |
| 3623 | 0x005ca510 | random_morph_set_destroy | RMRF_S_SETREF::{dtor} | game | no |
| 3624 | 0x005ca560 | random_morph_mission_start | C_rmorf::Mission_Start | game | no |
| 3625 | 0x005ca680 | std_string_ctor_formatted | fstring::{ctor} | library | no |
| 3626 | 0x005ca790 | random_morph_mission_done | C_rmorf::Mission_Done | game | no |
| 3627 | 0x005ca7e0 | random_morph_tick | C_rmorf::Tick | game | no |
| 3628 | 0x005caba0 | std_string_dtor |  | library | no |
| 3629 | 0x005cabe0 | std_string_tidy |  | library | no |
| 3630 | 0x005cac30 | std_string_grow_buffer |  | library | no |
| 3631 | 0x005cac89 | Catch_005cac89 |  | glue | no |
| 3632 | 0x005cad40 | crt_static_init_guard_005cad40 |  | start-up | no |
| 3633 | 0x005cad60 | crt_atexit_register_005cad60 |  | start-up | no |
| 3634 | 0x005cad70 | police_manager_ctor | C_shvestky::{ctor} | game | yes |
| 3635 | 0x005cae30 | police_manager_dtor | C_shvestky::{dtor} | game | yes |
| 3636 | 0x005caf00 | police_manager_game_init | C_shvestky::GameInit | game | yes |
| 3637 | 0x005caff0 | police_manager_game_done | C_shvestky::GameDone | game | yes |
| 3638 | 0x005cb330 | police_manager_record_free_officers |  | game | yes |
| 3639 | 0x005cb350 | police_manager_add_tracked_police_car | C_shvestky::DezoSebralGumyIRadio | game | yes |
| 3640 | 0x005cb510 | police_manager_tick | C_shvestky::Tick | game | yes |
| 3641 | 0x005cc9a0 | vec3_is_near_zero |  | game | yes |
| 3642 | 0x005cc9e0 | police_manager_apply_state | C_shvestky::SetActive | game | yes |
| 3643 | 0x005cd960 | police_manager_register_actor | C_shvestky::AddPerson | game | yes |
| 3644 | 0x005cdbd0 | police_manager_unregister_actor | C_shvestky::DelPerson | game | yes |
| 3645 | 0x005cdca0 | police_manager_register_gunfire_offence_for_target | C_shvestky::Firing | game | yes |
| 3646 | 0x005cdd30 | police_manager_link_target_to_vehicle | C_shvestky::DriveCar | game | yes |
| 3647 | 0x005cde10 | police_manager_register_collision_offence_for_target | C_shvestky::CarCollision | game | yes |
| 3648 | 0x005ce150 | police_manager_register_sidewalk_offence_for_target | C_shvestky::CarIllegalPath | game | yes |
| 3649 | 0x005ce1b0 | police_manager_register_violence_offence_for_target | C_shvestky::HumanBoxing | game | yes |
| 3650 | 0x005ce230 | police_manager_set_car_theft_offence_for_target | C_shvestky::CarSteal | game | yes |
| 3651 | 0x005ce2b0 | police_manager_escalate_handcuffs_with_optional_wanted | C_shvestky::ForceArrest | game | yes |
| 3652 | 0x005ce320 | police_manager_register_traffic_sign_offence_for_target | C_shvestky::DestroySignalMark | game | yes |
| 3653 | 0x005ce3a0 | police_manager_increase_run_over_count_for_target | C_shvestky::NextNaSrackySoudruh | game | yes |
| 3654 | 0x005ce3e0 | police_manager_report_police_car_stealing_sighting | C_shvestky::CorujuPoldumMasinu | game | yes |
| 3655 | 0x005ce460 | police_manager_enable_roadblock_flag_for_target | C_shvestky::SerSeMuDoCesty | game | yes |
| 3656 | 0x005ce4c0 | police_manager_get_offense_bits_for_target | C_shvestky::GetHumanStatus | game | yes |
| 3657 | 0x005ce510 | police_manager_get_committed_police_state | C_shvestky::JakPicusNaTomJest | game | yes |
| 3658 | 0x005ce560 | police_manager_get_crashtime_for_target | C_shvestky::GetCrashTime | game | yes |
| 3659 | 0x005ce5a0 | police_manager_get_firetime_for_target | C_shvestky::GetFireTime | game | yes |
| 3660 | 0x005ce5e0 | police_manager_count_officers_for_target | C_shvestky::PocetNasranych | game | yes |
| 3661 | 0x005ce630 | police_manager_count_officers_alive_for_target | C_shvestky::PocetNasranychZivych | game | yes |
| 3662 | 0x005ce6a0 | police_manager_get_capture_count | C_shvestky::PocetPrestupku | game | yes |
| 3663 | 0x005ce6e0 | police_manager_target_identity_pending | C_shvestky::NeviDoKterePiceVlezl | game | yes |
| 3664 | 0x005ce730 | police_manager_is_wanted_substate_active_for_target | C_shvestky::ChceHoOpichatKazdyPoldaNaOkresku | game | yes |
| 3665 | 0x005ce770 | police_manager_deploy_vehicle_from_pool | C_shvestky::CreateCar | game | yes |
| 3666 | 0x005ce8d0 | police_manager_deploy_temp_spike_strip |  | game | yes |
| 3667 | 0x005ce9e0 | police_manager_deploy_npc_from_pool |  | game | yes |
| 3668 | 0x005ceb00 | police_manager_spawn_roadblock_in_neighbor_cells |  | game | yes |
| 3669 | 0x005cf3c0 | police_manager_acquire_from_pool_by_name | C_shvestky::MasVolnouPlecku | game | yes |
| 3670 | 0x005cf540 | police_manager_vehicle_pool_pop_random | C_shvestky::GetTempCar | game | yes |
| 3671 | 0x005cf610 | police_manager_free_temp_car | C_shvestky::FreeTempCar | game | yes |
| 3672 | 0x005cf6b0 | police_manager_get_free_officers_count | C_shvestky::GetFreeEnemy | game | yes |
| 3673 | 0x005cf6e0 | police_manager_spike_strip_pool_pop |  | game | yes |
| 3674 | 0x005cf720 | police_manager_free_temp_spike_strip | C_shvestky::FreeTempIris | game | yes |
| 3675 | 0x005cf790 | police_manager_officer_pool_pop_random | C_shvestky::GetTempEnemy | game | yes |
| 3676 | 0x005cf810 | police_manager_free_temp_enemy | C_shvestky::FreeTempEnemy | game | yes |
| 3677 | 0x005cf960 | police_manager_free_temp_actor | C_shvestky::FreeMyTempActor | game | yes |
| 3678 | 0x005cf9a0 | police_manager_npc_list_push | C_shvestky::AddDoRiciActor | game | yes |
| 3679 | 0x005cfb60 | police_manager_npc_list_erase | C_shvestky::DelDoRiciActor | game | yes |
| 3680 | 0x005cfc00 | police_manager_npc_list_tick | C_shvestky::TickDoRiciActors | game | yes |
| 3681 | 0x005cff60 | police_manager_invalidate_discarded_npcs | C_shvestky::ZlikvidujVsechnyNasraneVyhozeneCuraky | game | yes |
| 3682 | 0x005d0060 | police_manager_spawn_patrol_car_reinforcements_at_radius | C_shvestky::DalsiChalpiDoPartie | game | yes |
| 3683 | 0x005d06c0 | police_manager_remove_officer_from_all_records | C_shvestky::GlobalDelNasrany | game | yes |
| 3684 | 0x005d0700 | police_manager_add_officer_to_target |  | game | yes |
| 3685 | 0x005d0750 | police_manager_record_add_officer | C_shvestky::S_shvestky::AddNasrany | game | yes |
| 3686 | 0x005d0900 | police_manager_record_delete_officer | C_shvestky::S_shvestky::DelNasrany | game | yes |
| 3687 | 0x005d0960 | police_manager_record_raise_police_state | C_shvestky::DamMuPokuritJesteVice | game | yes |
| 3688 | 0x005d09d0 | police_manager_record_clear_pursuit_state | C_shvestky::DobreMiPokuril_MuzeJitDom | game | yes |
| 3689 | 0x005d0b00 | police_manager_try_dispatch_pursuit_for_target | C_shvestky::VasekSelChlastatNaOslavu | game | yes |
| 3690 | 0x005d1100 | police_manager_record_begin_wanted_substate | C_shvestky::NabonzovalJsemHo | game | yes |
| 3691 | 0x005d11c0 | police_manager_register_assault_on_police_officer_for_target | C_shvestky::DalJsemPochuzkariDoDrzky | game | yes |
| 3692 | 0x005d1220 | police_manager_register_assault_on_police_car_for_target | C_shvestky::StrcilJsemHoPoldumDoVyfuku | game | yes |
| 3693 | 0x005d12d0 | police_manager_record_set_tracked_vehicle_for_target | C_shvestky::ZalozSpisATahniDoRiti_Haleluja | game | yes |
| 3694 | 0x005d1340 | police_manager_are_cops_after_player | C_shvestky::IdePoliciePoPlayeroviBoPumper | game | yes |
| 3695 | 0x005d13b0 | police_manager_rename_police_car | C_shvestky::RenamePoliceCar | game | yes |
| 3696 | 0x005d1420 | roads_get_node_or_crossing_pos |  | game | yes |
| 3697 | 0x005d1470 | std_vector4_erase_at |  | library | no |
| 3698 | 0x005d14a0 | crt_static_init_guard_005d14a0 |  | start-up | no |
| 3699 | 0x005d14c0 | crt_atexit_register_005d14c0 |  | start-up | no |
| 3700 | 0x005d14d0 | input_ctor |  | game | no |
| 3701 | 0x005d1560 | input_dtor |  | game | no |
| 3702 | 0x005d1610 | input_release_all |  | game | no |
| 3703 | 0x005d1740 | input_set_mouse_axis_range |  | game | no |
| 3704 | 0x005d1770 | input_init_devices |  | game | no |
| 3705 | 0x005d1a70 | input_clear_bindings |  | game | no |
| 3706 | 0x005d1b20 | input_get_action_values |  | game | no |
| 3707 | 0x005d1bc0 | input_get_action_value |  | game | no |
| 3708 | 0x005d1c30 | input_set_binding |  | game | no |
| 3709 | 0x005d1ec0 | input_get_binding |  | game | no |
| 3710 | 0x005d1f30 | input_update |  | game | no |
| 3711 | 0x005d2ad0 | input_poll_joysticks |  | game | no |
| 3712 | 0x005d2b40 | input_capture_binding |  | game | no |
| 3713 | 0x005d3180 | input_binding_get_label |  | game | no |
| 3714 | 0x005d3990 | input_joy_states_copy_range |  | game | no |
| 3715 | 0x005d39d0 | input_joy_states_fill_n |  | game | no |
| 3716 | 0x005d3a10 | input_joy_states_copy_one |  | game | no |
| 3717 | 0x005d3a30 | crt_static_init_guard_005d3a30 |  | start-up | no |
| 3718 | 0x005d3a50 | crt_atexit_register_005d3a50 |  | start-up | no |
| 3719 | 0x005d3a60 | console_registry_static_init |  | start-up | no |
| 3720 | 0x005d3a70 | console_registry_static_ctor |  | start-up | no |
| 3721 | 0x005d3a90 | console_registry_register_atexit_dtor |  | start-up | no |
| 3722 | 0x005d3aa0 | console_registry_static_dtor |  | start-up | no |
| 3723 | 0x005d3ac0 | console_ctor | C_console::{ctor} | game | no |
| 3724 | 0x005d3b20 | console_dtor | C_console::{dtor} | game | no |
| 3725 | 0x005d3b70 | console_clear | C_console::Clear | game | no |
| 3726 | 0x005d3bf0 | console_tick | C_console::Tick | game | no |
| 3727 | 0x005d3ce0 | console_render | C_console::Render | game | no |
| 3728 | 0x005d4230 | console_register | ConsoleReg | game | no |
| 3729 | 0x005d4440 | console_unregister | ConsoleUnReg | game | no |
| 3730 | 0x005d44f0 | console_render_all | ConsoleRender | game | no |
| 3731 | 0x005d45c0 | console_load_font |  | game | no |
| 3732 | 0x005d4620 | console_font_init | ConsolesInit | game | no |
| 3733 | 0x005d4630 | console_font_release | ConsolesDone | game | no |
| 3734 | 0x005d4640 | console_unused_vector_static_init |  | start-up | no |
| 3735 | 0x005d4650 | console_unused_vector_static_ctor |  | start-up | no |
| 3736 | 0x005d4670 | console_unused_vector_register_atexit_dtor |  | start-up | no |
| 3737 | 0x005d4680 | console_unused_vector_static_dtor |  | start-up | no |
| 3738 | 0x005d46a0 | copy_range_stride_0xc |  | game | yes |
| 3739 | 0x005d46e0 | fill_n_stride_0xc |  | game | yes |
| 3740 | 0x005d4720 | crt_static_init_guard_005d4720 |  | start-up | no |
| 3741 | 0x005d4740 | crt_atexit_register_005d4740 |  | start-up | no |
| 3742 | 0x005d4750 | crt_static_init_guard_005d4750 |  | start-up | no |
| 3743 | 0x005d4770 | crt_atexit_register_005d4770 |  | start-up | no |
| 3744 | 0x005d4780 | thunk_stub_noop_cdecl_005d4790 |  | jump stub | yes |
| 3745 | 0x005d4790 | stub_noop_cdecl_005d4790 |  | empty | yes |
| 3746 | 0x005d47a0 | thunk_stub_noop_cdecl_005d47b0 |  | jump stub | yes |
| 3747 | 0x005d47b0 | stub_noop_cdecl_005d47b0 |  | empty | yes |
| 3748 | 0x005d47c0 | thunk_stub_noop_cdecl_005d47d0 |  | jump stub | yes |
| 3749 | 0x005d47d0 | stub_noop_cdecl_005d47d0 |  | empty | yes |
| 3750 | 0x005d47e0 | thunk_stub_noop_cdecl_005d47f0 |  | jump stub | yes |
| 3751 | 0x005d47f0 | stub_noop_cdecl_005d47f0 |  | empty | yes |
| 3752 | 0x005d4800 | camera_dialog_actors_static_init |  | start-up | no |
| 3753 | 0x005d4810 | camera_dialog_actors_static_ctor |  | start-up | no |
| 3754 | 0x005d4830 | camera_dialog_actors_register_atexit_dtor |  | start-up | no |
| 3755 | 0x005d4840 | camera_dialog_actors_static_dtor |  | start-up | no |
| 3756 | 0x005d4860 | thunk_stub_noop_cdecl_005d4870 |  | jump stub | yes |
| 3757 | 0x005d4870 | stub_noop_cdecl_005d4870 |  | empty | yes |
| 3758 | 0x005d4880 | thunk_stub_noop_cdecl_005d4890 |  | jump stub | yes |
| 3759 | 0x005d4890 | stub_noop_cdecl_005d4890 |  | empty | yes |
| 3760 | 0x005d48a0 | camera_ctor | G_Camera::{ctor} | game | no |
| 3761 | 0x005d4910 | camera_dtor | G_Camera::{dtor} | game | no |
| 3762 | 0x005d4950 | camera_reset | G_Camera::Reset | game | no |
| 3763 | 0x005d4a30 | camera_game_done | G_Camera::GameDone | game | no |
| 3764 | 0x005d4a60 | camera_set_i3d_camera | G_Camera::SetCamera | game | no |
| 3765 | 0x005d4a80 | camera_set_player | G_Camera::SetPlayer | game | no |
| 3766 | 0x005d4aa0 | camera_set_car | G_Camera::SetCar | game | no |
| 3767 | 0x005d4af0 | camera_link_to_frame | G_Camera::Link | game | no |
| 3768 | 0x005d4b20 | camera_set_swing | G_Camera::SetSwing | game | no |
| 3769 | 0x005d4c40 | camera_look_around | G_Camera::LookAround | game | no |
| 3770 | 0x005d4cf0 | camera_is_look_from_eyes | G_Camera::LookFromEyes | game | no |
| 3771 | 0x005d4d10 | camera_set_mode | G_Camera::SetMode | game | no |
| 3772 | 0x005d4d70 | camera_set_climbing_into_car | G_Camera::LezeDoToyoty | game | no |
| 3773 | 0x005d4dd0 | camera_tick | G_Camera::Tick | game | no |
| 3774 | 0x005d9710 | camera_apply_desired_pos_car | G_Camera::WantPosCar | game | no |
| 3775 | 0x005d9b90 | camera_apply_desired_pos | G_Camera::WantPos | game | no |
| 3776 | 0x005da4b0 | camera_begin_mode | G_Camera::Begin | game | no |
| 3777 | 0x005daa60 | camera_end_mode | G_Camera::End | game | no |
| 3778 | 0x005daad0 | camera_enable_free_look | G_Camera::EnableFreeLook | game | no |
| 3779 | 0x005dab30 | camera_free_look | G_Camera::FreeLook | game | no |
| 3780 | 0x005dae20 | camera_free_look_base | G_Camera::FreeLookBase | game | no |
| 3781 | 0x005db000 | camera_lock_at | G_Camera::LockAt | game | no |
| 3782 | 0x005db080 | camera_lock_at_human_pair | G_Camera::CumNaNe | game | no |
| 3783 | 0x005db5d0 | camera_unlock | G_Camera::Unlock | game | no |
| 3784 | 0x005db5f0 | camera_push_mode | G_Camera::PushMode | game | no |
| 3785 | 0x005db820 | camera_pop_mode | G_Camera::PopMode | game | no |
| 3786 | 0x005db8e0 | camera_dialog_look | G_Camera::DialogLook | game | no |
| 3787 | 0x005db970 | camera_dialog_start | G_Camera::DialogStart | game | no |
| 3788 | 0x005dbc50 | camera_dialog_stop | G_Camera::DialogStop | game | no |
| 3789 | 0x005dbc90 | camera_is_in_dialog | G_Camera::IsInDialog | game | no |
| 3790 | 0x005dbca0 | camera_add_race_camera | G_Camera::AddRaceCamera | game | no |
| 3791 | 0x005dbe70 | camera_remove_race_camera | G_Camera::RemoveRaceCamera | game | no |
| 3792 | 0x005dbed0 | camera_init_race_cameras | G_Camera::InitRaceCameras | game | no |
| 3793 | 0x005dc000 | camera_set_look_to | G_Camera::SetLookTo | game | no |
| 3794 | 0x005dc070 | camera_set_sniper_fov | G_Camera::SetSniperFov | game | no |
| 3795 | 0x005dc0b0 | camera_set_sniper_mode | G_Camera::SetSniperMode | game | no |
| 3796 | 0x005dc0f0 | camera_get_race_camera_at |  | game | no |
| 3797 | 0x005dc120 | copy_range_stride_0x14 |  | game | yes |
| 3798 | 0x005dc160 | crt_static_init_guard_005dc160 |  | start-up | no |
| 3799 | 0x005dc180 | crt_atexit_register_005dc180 |  | start-up | no |
| 3800 | 0x005dc190 | console_log_static_init |  | start-up | no |
| 3801 | 0x005dc1a0 | console_log_static_ctor |  | start-up | no |
| 3802 | 0x005dc1b0 | console_log_register_atexit_dtor |  | start-up | no |
| 3803 | 0x005dc1c0 | console_log_static_dtor |  | start-up | no |
| 3804 | 0x005dc1d0 | console_overlay_static_init |  | start-up | no |
| 3805 | 0x005dc1e0 | console_overlay_static_ctor |  | start-up | no |
| 3806 | 0x005dc1f0 | console_overlay_register_atexit_dtor |  | start-up | no |
| 3807 | 0x005dc200 | console_overlay_static_dtor |  | start-up | no |
| 3808 | 0x005dc210 | game_set_human | C_game::SetHuman | game | yes |
| 3809 | 0x005dc240 | game_init | C_game::Init | game | yes |
| 3810 | 0x005df210 | gui_show_load_progress | _show_progress_ | game | no |
| 3811 | 0x005df240 | game_create_easter_egg_detectors |  | game | yes |
| 3812 | 0x005df610 | game_enum_sectors_for_projector_lights | C_game::S_hlp$3427game_cpp::cbEnumSectors | game | yes |
| 3813 | 0x005df650 | anim_track_load_by_name |  | game | yes |
| 3814 | 0x005df6b0 | game_done | C_game::Done | game | yes |
| 3815 | 0x005e0780 | game_done_intern | C_game::DoneIntern | game | yes |
| 3816 | 0x005e0ad0 | game_change_act_state | C_game::ChangeActState | game | yes |
| 3817 | 0x005e0c20 | game_tick | C_game::Tick | game | yes |
| 3818 | 0x005e27e0 | game_car_gun_tick | C_game::DoubleKiss | game | yes |
| 3819 | 0x005e3220 | game_add_temporary_actor | C_game::AddTemporaryActor | game | yes |
| 3820 | 0x005e3400 | game_remove_temporary_actor | C_game::RemoveTemporaryActor | game | yes |
| 3821 | 0x005e35d0 | game_add_temporary_actor_intern | C_game::InternTempActAdd | game | yes |
| 3822 | 0x005e37a0 | game_remove_temporary_actor_intern | C_game::InternTempActDel | game | yes |
| 3823 | 0x005e3920 | game_remove_temporary_actor_now | C_game::_RemoveTemporaryActor | game | yes |
| 3824 | 0x005e39c0 | game_clear_temporary_actors | C_game::ClearTemporaryActors | game | yes |
| 3825 | 0x005e3a50 | game_update_controls | C_game::UpdateControls | game | yes |
| 3826 | 0x005e3a90 | game_cheat_check |  | game | yes |
| 3827 | 0x005e3dc0 | game_set_traffic_visible | C_game::SetTrafficVisible | game | yes |
| 3828 | 0x005e3df0 | game_new_shoot | C_game::NewShoot | game | yes |
| 3829 | 0x005e47c0 | game_tick_shoot | C_game::TickShoot | game | yes |
| 3830 | 0x005e6760 | game_new_explosion | C_game::NewExplosion | game | yes |
| 3831 | 0x005e7070 | actor_apply_explosion_damage | _explosion | game | yes |
| 3832 | 0x005e72e0 | game_new_smoke_trail | C_game::NewSmokeTrail | game | yes |
| 3833 | 0x005e7580 | game_new_small_fires | C_game::NewSmallFires | game | yes |
| 3834 | 0x005e7800 | game_new_fire | C_game::NewFire | game | yes |
| 3835 | 0x005e7a40 | game_new_cartridge | C_game::NewCartidge | game | yes |
| 3836 | 0x005e8010 | game_new_grenade | C_game::NewGrenade | game | yes |
| 3837 | 0x005e8600 | game_play_3d_sound_by_name | C_game::Play3DSound | game | yes |
| 3838 | 0x005e8790 | game_stop_3d_sound | C_game::Stop3DSound | game | yes |
| 3839 | 0x005e8840 | game_play_3d_sound | C_game::Play3DSound | game | yes |
| 3840 | 0x005e8a90 | game_clear_effects | C_game::ClearEffects | game | yes |
| 3841 | 0x005e8b40 | game_fake_shadow_compare_by_distance |  | game | yes |
| 3842 | 0x005e8b70 | game_add_fake_shadow_buffer |  | game | yes |
| 3843 | 0x005e8da0 | game_bind_fake_shadow_buffer |  | game | yes |
| 3844 | 0x005e8e30 | game_add_frame_for_shadow | C_game::AddFrameForShadow | game | yes |
| 3845 | 0x005e91d0 | game_set_frame_for_shadow | C_game::SetFrameForShadow | game | yes |
| 3846 | 0x005e9350 | game_del_frame_for_shadow | C_game::DelFrameForShadow | game | yes |
| 3847 | 0x005e9490 | actor_apply_net_guid_table |  | game | yes |
| 3848 | 0x005e9540 | game_enum_traffic_signal_frames | cbSemaphores | game | yes |
| 3849 | 0x005e9950 | game_load_traffic_signals | C_game::LoadSemaphores | game | yes |
| 3850 | 0x005e99b0 | game_free_traffic_signals | C_game::FreeSemaphores | game | yes |
| 3851 | 0x005e9a60 | game_tick_traffic_signals | C_game::TickSemaphores | game | yes |
| 3852 | 0x005e9b20 | game_load_city_music_areas | C_game::LoadCityMusicAreas | game | yes |
| 3853 | 0x005e9b70 | game_enum_city_music_areas | C_game::S_hlp$12237game_cpp::cbCityMusic | game | yes |
| 3854 | 0x005e9d70 | game_city_music_off | C_game::CityMusicOff | game | yes |
| 3855 | 0x005e9df0 | game_city_music_set_paused | C_game::CityMusicPaused | game | yes |
| 3856 | 0x005e9e10 | game_set_film_music | C_game::SetFilmMusic | game | yes |
| 3857 | 0x005e9fd0 | game_get_film_music | C_game::GetFilmMusic | game | yes |
| 3858 | 0x005ea010 | game_clear_film_music |  | game | yes |
| 3859 | 0x005ea070 | game_clear_frame_from_bullet_holes | C_game::ClearFrameFromFireHole | game | yes |
| 3860 | 0x005ea0c0 | game_load_differences |  | game | yes |
| 3861 | 0x005eb480 | i3d_frame_ensure_owner_cell |  | library | no |
| 3862 | 0x005eb4a0 | i3d_frame_set_owner_cell |  | library | no |
| 3863 | 0x005eb4e0 | game_clear_differences | C_game::ClearDiffData | game | yes |
| 3864 | 0x005eb920 | game_free_frame_placement_recursive | C_game::S_hlp$13685game_cpp::cbFreeFramePlacement | game | yes |
| 3865 | 0x005eb9d0 | game_global_program_run | C_game::GlobalProgramRun | game | yes |
| 3866 | 0x005eba30 | game_invalidate_coll | C_game::InvalidateColl | game | yes |
| 3867 | 0x005ebac0 | game_invalidate_actor | C_game::InvalidateActor | game | yes |
| 3868 | 0x005ebe90 | game_invalidate_frame | C_game::InvalidateFrame | game | yes |
| 3869 | 0x005ebeb0 | game_invalidate_frame_recursive | C_game::S_hlp$14436game_cpp::cbDelFrame | game | yes |
| 3870 | 0x005ebf80 | game_add_frame_placement | C_game::AddFramePlacement | game | yes |
| 3871 | 0x005ec250 | game_del_frame_placement | C_game::DelFramePlacement | game | yes |
| 3872 | 0x005ec2e0 | game_raise_timer_timeout_script_event | C_game::Timer_TimeOut | game | yes |
| 3873 | 0x005ec300 | game_raise_player_fire_script_event | C_game::PFire_Fire | game | yes |
| 3874 | 0x005ec320 | game_raise_horn_script_event | C_game::PHorn_Horn | game | yes |
| 3875 | 0x005ec340 | game_raise_water_fall_script_event | C_game::WFall_Player | game | yes |
| 3876 | 0x005ec360 | game_add_npc_kill_event | C_game::AddNPCKillEvent | game | yes |
| 3877 | 0x005ec3d0 | game_do_npc_kill_event | C_game::Do_NPCKillEvent | game | yes |
| 3878 | 0x005ec460 | game_add_driver_man | C_game::AddDriverMan | game | yes |
| 3879 | 0x005ec700 | game_del_driver_man | C_game::DelDriverMan | game | yes |
| 3880 | 0x005ec7e0 | game_create_track_effect | C_game::CreateTrackEffect | game | yes |
| 3881 | 0x005ecfb0 | vec3_dot_difference |  | game | yes |
| 3882 | 0x005ecff0 | game_create_track_effect_with_up | C_game::CreateTrackEffect | game | yes |
| 3883 | 0x005ed7e0 | vec3_make_basis_from_direction |  | game | yes |
| 3884 | 0x005ed920 | game_create_grenade_track_effect | C_game::CreateTrackEffect_Grenade | game | yes |
| 3885 | 0x005ed9d0 | game_projector_advance_ring_cursor |  | game | yes |
| 3886 | 0x005ed9f0 | game_clear_projectors_for_frame | C_game::ClearProjectorsForFrame | game | yes |
| 3887 | 0x005eda20 | game_inventory_stack_clear | C_game::InventoryStackClear | game | yes |
| 3888 | 0x005eda90 | game_inventory_stack_push | C_game::InventoryStackPush | game | yes |
| 3889 | 0x005edd30 | game_inventory_stack_pop | C_game::InventoryStackPop | game | yes |
| 3890 | 0x005edfa0 | game_float_stack_clear | C_game::FloatStackClear | game | yes |
| 3891 | 0x005edfd0 | game_float_stack_push | C_game::FloatStackPush | game | yes |
| 3892 | 0x005ee1b0 | game_float_stack_pop | C_game::FloatStackPop | game | yes |
| 3893 | 0x005ee210 | camera_snap_next_update |  | game | no |
| 3894 | 0x005ee220 | game_character_stack_clear | C_game::CharacterStackClear | game | yes |
| 3895 | 0x005ee250 | game_character_stack_push | C_game::CharacterStackPush | game | yes |
| 3896 | 0x005ee3d0 | game_character_stack_pop | C_game::CharacterStackPop | game | yes |
| 3897 | 0x005ee690 | game_box_add | C_game::BoxPlacementAdd | game | yes |
| 3898 | 0x005eeb70 | game_box_del | C_game::BoxPlacementDel | game | yes |
| 3899 | 0x005eec50 | game_box_recompile | C_game::BoxPlacementRecompile | game | yes |
| 3900 | 0x005eeeb0 | game_box_dest_add | C_game::BoxPlacementDestAdd | game | yes |
| 3901 | 0x005ef080 | game_box_dest_set_ou | C_game::BoxPlacementDestSetOU | game | yes |
| 3902 | 0x005ef220 | game_box_repose_dest_player | C_game::BoxPlacementReposeDestPlayer | game | yes |
| 3903 | 0x005ef340 | game_box_save_info | C_game::BoxPlacement_SaveInfo | game | yes |
| 3904 | 0x005ef720 | game_box_del_info | C_game::BoxPlacement_DelInfo | game | yes |
| 3905 | 0x005ef7a0 | game_box_restore_info | C_game::BoxPlacement_RestoreInfo | game | yes |
| 3906 | 0x005ef890 | game_box_get_start_point | C_game::BoxPlacement_GetStartPoint | game | yes |
| 3907 | 0x005ef910 | game_box_place_at_dest | C_game::BoxPlacementGetNextDest | game | yes |
| 3908 | 0x005efca0 | game_box_get_next_frame | C_game::BoxPlacementGetEnemyDest | game | yes |
| 3909 | 0x005efe20 | game_box_count_group | C_game::BoxPlacement_GetBox | game | yes |
| 3910 | 0x005efe60 | game_box_dest_count_group | C_game::BoxPlacement_GetBoxDest | game | yes |
| 3911 | 0x005efea0 | game_box_move_to_dest | C_game::BoxPlacement_MoveBoxToDest | game | yes |
| 3912 | 0x005eff70 | game_box_recompile_for_car | C_game::BoxRecompileBoxForCar | game | yes |
| 3913 | 0x005f0170 | game_box_count_group_on_car | C_game::BoxPlacementPoPiciNaZkurvenemAute | game | yes |
| 3914 | 0x005f01e0 | game_death_actor_add | C_game::DeathActorAdd | game | yes |
| 3915 | 0x005f03a0 | game_process_death_actors | C_game::DeathActorProcess | game | yes |
| 3916 | 0x005f0410 | game_get_actor_from_guid | C_game::GetActorFromGUID | game | yes |
| 3917 | 0x005f0450 | game_save_game_get_size | C_game::SaveGameGetSize | game | yes |
| 3918 | 0x005f05a0 | game_save_game_save | C_game::SaveGameSave | game | yes |
| 3919 | 0x005f0990 | game_save_game_load | C_game::SaveGameLoad | game | yes |
| 3920 | 0x005f1090 | game_save_game_load_before | C_game::SaveGameLoadBefore | game | yes |
| 3921 | 0x005f10d0 | game_lightness_add | C_game::LightnessAdd | game | yes |
| 3922 | 0x005f1370 | game_lightness_del | C_game::LightnessDel | game | yes |
| 3923 | 0x005f1400 | game_lightness_clear | C_game::LightnessClear | game | yes |
| 3924 | 0x005f1460 | game_lightness_tick | C_game::LightnessTick | game | yes |
| 3925 | 0x005f1750 | game_lightness_apply_recursive |  | game | yes |
| 3926 | 0x005f17c0 | game_add_shoot_light | C_game::AddShootLight | game | yes |
| 3927 | 0x005f1900 | game_use_light_cache_system | C_game::UseLightCacheSystem | game | yes |
| 3928 | 0x005f1950 | game_light_cache_collect_recursive | C_game::S_hlp$18015game_cpp::cbLight | game | yes |
| 3929 | 0x005f19c0 | game_recompute_light_cache | C_game::RecomputeLightCache | game | yes |
| 3930 | 0x005f1b10 | game_media_create | C_game::CreateIShow | game | yes |
| 3931 | 0x005f1d90 | game_media_open | C_game::OpenIShow | game | yes |
| 3932 | 0x005f1f40 | game_media_destroy | C_game::DestroyIShow | game | yes |
| 3933 | 0x005f2030 | game_media_destroy_all | C_game::DestroyIShowAll | game | yes |
| 3934 | 0x005f2140 | game_media_get | C_game::GetIShow | game | yes |
| 3935 | 0x005f21a0 | game_media_store_volume | C_game::IShowStoreVolume | game | yes |
| 3936 | 0x005f2200 | game_media_set_loop | C_game::IShowLoop | game | yes |
| 3937 | 0x005f2280 | game_media_apply_volumes | C_game::IShowSetVolume | game | yes |
| 3938 | 0x005f22e0 | game_media_fade_all | C_game::IShowFadeDownAll | game | yes |
| 3939 | 0x005f2390 | game_media_fade | C_game::IShowFade | game | yes |
| 3940 | 0x005f2650 | game_load_road_blocks | C_game::LoadRoadBlocks | game | yes |
| 3941 | 0x005f26d0 | game_collect_road_block_node | C_game::S_hlp$18574game_cpp::cbRoadBlock | game | yes |
| 3942 | 0x005f2790 | game_load_taxi_points | C_game::LoadTaxiPoints | game | yes |
| 3943 | 0x005f27e0 | game_collect_taxi_point | C_game::S_hlp$18659game_cpp::cbFindTaxiPoints | game | yes |
| 3944 | 0x005f2990 | game_is_valid_taxi_passenger | C_game::IsValidTaxiPassenger | game | yes |
| 3945 | 0x005f29d0 | game_del_traffic_signal | C_game::DelSemaphore | game | yes |
| 3946 | 0x005f2a80 | game_load_telephones | C_game::LoadTelephones | game | yes |
| 3947 | 0x005f2e30 | game_collect_telephone | C_game::S_hlp$18990game_cpp::cbTelephones | game | yes |
| 3948 | 0x005f30c0 | game_telephone_list_erase_by_key | C_game::DelTelephones | game | yes |
| 3949 | 0x005f3180 | game_telephone_list_contains_key | C_game::IsTelephoneExist | game | yes |
| 3950 | 0x005f31e0 | game_human_talk_add | C_game::AddHumanTalk | game | yes |
| 3951 | 0x005f33b0 | game_human_talk_del | C_game::DelHumanTalk | game | yes |
| 3952 | 0x005f3440 | game_human_talk_stop_for_human | C_game::DeathHumanTalk | game | yes |
| 3953 | 0x005f34e0 | game_build_road_sign_model_idx | C_game::CreateSignalMarkIDX | game | yes |
| 3954 | 0x005f3860 | game_destroy_control_signal | C_game::DestroyControlSignal | game | yes |
| 3955 | 0x005f3b50 | game_entity_block | C_game::EntityBlock | game | yes |
| 3956 | 0x005f3bf0 | game_add_invisible_actor | C_game::AddInvisibleActor | game | yes |
| 3957 | 0x005f3dd0 | game_flush_pending_actor_lookups | C_game::FindActorsVect | game | yes |
| 3958 | 0x005f3e60 | game_particle_add |  | game | yes |
| 3959 | 0x005f4010 | game_particle_destroy_all |  | game | yes |
| 3960 | 0x005f4070 | game_stop_all_sounds | C_game::StopAllSounds | game | yes |
| 3961 | 0x005f40b0 | game_pause_all_sounds | C_game::PauseAllSounds | game | yes |
| 3962 | 0x005f41c0 | game_pause_scene_sounds_recursive |  | game | yes |
| 3963 | 0x005f4270 | game_play_all_sounds | C_game::PlayAllSounds | game | yes |
| 3964 | 0x005f4400 | game_scratch_add | C_game::ScratchAdd | game | yes |
| 3965 | 0x005f4830 | game_scratch_recompile | C_game::ScratchRecompile | game | yes |
| 3966 | 0x005f48a0 | game_scratch_delete_from_car | C_game::ScratchDeleteFromCar | game | yes |
| 3967 | 0x005f48e0 | game_scratch_get_free_idx | C_game::ScratchGetFreeIdx | game | yes |
| 3968 | 0x005f4af0 | game_add_created_frame | C_game::AddCreatedFrameToVector | game | yes |
| 3969 | 0x005f4cc0 | game_del_created_frame | C_game::DelCreatedFrameToVector | game | yes |
| 3970 | 0x005f4d30 | game_load_scream_areas | C_game::LoadScreamAreas | game | yes |
| 3971 | 0x005f4d90 | game_collect_scream_area | C_game::S_hlp$20556game_cpp::cbScreamArea | game | yes |
| 3972 | 0x005f5010 | game_tick_scream_areas | C_game::TickScreamAreas | game | yes |
| 3973 | 0x005f51c0 | game_apply_weather_detail_level | C_game::OsefujPocasi | game | yes |
| 3974 | 0x005f5310 | game_dying_human_add | C_game::AddDeadHumanForTick | game | yes |
| 3975 | 0x005f54d0 | game_dying_human_del | C_game::DelDeadHumanForTick | game | yes |
| 3976 | 0x005f5540 | game_dying_human_tick | C_game::TickDeadHumanForTick | game | yes |
| 3977 | 0x005f57e0 | game_add_hydrant | C_game::AddHydrant | game | yes |
| 3978 | 0x005f5b40 | game_del_all_hydrants | C_game::DelAllHydrants | game | yes |
| 3979 | 0x005f5bf0 | game_freeride_score_set_on | C_game::ScoreSetOn | game | yes |
| 3980 | 0x005f5c30 | game_freeride_score_set | C_game::ScoreSet | game | yes |
| 3981 | 0x005f5c60 | game_set_camera_rot_repair | C_game::SetCameraRotRepair | game | yes |
| 3982 | 0x005f5cd0 | game_clear_cartridges | C_game::ClearCartridges | game | yes |
| 3983 | 0x005f5d30 | compare_car_snd_by_distance | compare_car_snd | game | yes |
| 3984 | 0x005f5d60 | game_tick_car_sound_manager | C_game::TickCarSoundManager | game | yes |
| 3985 | 0x005f5f60 | game_item_blur_done | C_game::ItemBlurDone | game | yes |
| 3986 | 0x005f5fe0 | game_item_blur_tick | C_game::ItemBlurTick | game | yes |
| 3987 | 0x005f6690 | game_item_blur_del_item | C_game::ItemBlurDelItem | game | yes |
| 3988 | 0x005f6770 | vec_clear_stride_0x4 |  | game | yes |
| 3989 | 0x005f67a0 | frame_placement_vector_size |  | game | yes |
| 3990 | 0x005f67d0 | item_blur_vector_clear |  | game | yes |
| 3991 | 0x005f6800 | ushort_vector_erase_range |  | game | yes |
| 3992 | 0x005f6830 | std_vector4_insert_at |  | library | no |
| 3993 | 0x005f69d0 | telephone_vector_erase_range |  | game | yes |
| 3994 | 0x005f6a20 | std_vector5c_insert_at |  | library | no |
| 3995 | 0x005f6c40 | vec_erase_at_stride_0x18 |  | game | yes |
| 3996 | 0x005f6c90 | vec_erase_range_stride_0x14 |  | game | yes |
| 3997 | 0x005f6ce0 | std_vector8_insert_at_005f6ce0 |  | library | no |
| 3998 | 0x005f6e90 | std_vector14_insert_n |  | library | no |
| 3999 | 0x005f71a0 | std_vector28_insert_n |  | library | no |
| 4000 | 0x005f74a0 | copy_range_stride_0x10 |  | game | yes |
| 4001 | 0x005f74f0 | copy_range_stride_0x5c |  | game | yes |
| 4002 | 0x005f7530 | copy_range_stride_0x18 |  | game | yes |
| 4003 | 0x005f7570 | fill_n_stride_0x10 |  | game | yes |
| 4004 | 0x005f75b0 | stl_copy_range_stride_0x34 |  | library | no |
| 4005 | 0x005f75e0 | stl_copy_range_stride_0x20 |  | library | no |
| 4006 | 0x005f7610 | stl_copy_range_stride_0x5c |  | library | no |
| 4007 | 0x005f7640 | stl_copy_range_stride_0x28 |  | library | no |
| 4008 | 0x005f7670 | stl_copy_range_stride_0x14 |  | library | no |
| 4009 | 0x005f76a0 | copy_assign_range_stride_0x10 |  | game | yes |
| 4010 | 0x005f76e0 | stl_copy_range_stride_0xc |  | library | no |
| 4011 | 0x005f7710 | stl_copy_construct_stride_0x14 |  | library | no |
| 4012 | 0x005f77b0 | stl_copy_one_stride_0x5c |  | library | no |
| 4013 | 0x005f77d0 | stl_copy_one_stride8 |  | library | no |
| 4014 | 0x005f77e0 | std_vector4_copy_assign_at_0x04 |  | library | no |
| 4015 | 0x005f7980 | road_block_scalar_deleting_dtor |  | game | yes |
| 4016 | 0x005f79a0 | crt_static_init_guard_005f79a0 |  | start-up | no |
| 4017 | 0x005f79c0 | crt_atexit_register_005f79c0 |  | start-up | no |
| 4018 | 0x005f79d0 | crt_static_init_guard_005f79d0 |  | start-up | no |
| 4019 | 0x005f79f0 | crt_atexit_register_005f79f0 |  | start-up | no |
| 4020 | 0x005f7a00 | load_progress_callback | cbLoadScene | game | yes |
| 4021 | 0x005f7bc0 | crt_static_init_guard_005f7bc0 |  | start-up | no |
| 4022 | 0x005f7be0 | crt_atexit_register_005f7be0 |  | start-up | no |
| 4023 | 0x005f7bf0 | thunk_ls3d_setup_static_init |  | start-up | yes |
| 4024 | 0x005f7c00 | ls3d_setup_static_init |  | start-up | yes |
| 4025 | 0x005f7cd0 | mission_static_init |  | start-up | yes |
| 4026 | 0x005f7ce0 | mission_static_ctor |  | start-up | yes |
| 4027 | 0x005f7cf0 | mission_register_atexit_dtor |  | start-up | yes |
| 4028 | 0x005f7d00 | mission_static_dtor |  | start-up | yes |
| 4029 | 0x005f7d10 | i3d_model_cache_static_init |  | start-up | yes |
| 4030 | 0x005f7d20 | i3d_model_cache_static_ctor |  | start-up | yes |
| 4031 | 0x005f7d30 | i3d_model_cache_register_atexit_dtor |  | start-up | yes |
| 4032 | 0x005f7d40 | i3d_model_cache_static_dtor |  | start-up | yes |
| 4033 | 0x005f7d50 | i3d_model_cache_dtor | C_I3D_model_cache::{dtor} | game | yes |
| 4034 | 0x005f7e70 | i3d_model_cache_ctor |  | game | yes |
| 4035 | 0x005f7eb0 | i3d_model_cache_scalar_deleting_dtor |  | game | yes |
| 4036 | 0x005f7ed0 | i3d_sound_cache_static_init |  | start-up | yes |
| 4037 | 0x005f7ee0 | i3d_sound_cache_static_ctor |  | start-up | yes |
| 4038 | 0x005f7ef0 | i3d_sound_cache_register_atexit_dtor |  | start-up | yes |
| 4039 | 0x005f7f00 | i3d_sound_cache_static_dtor |  | start-up | yes |
| 4040 | 0x005f7f10 | i3d_sound_cache_dtor | C_I3D_sound_cache::{dtor} | game | yes |
| 4041 | 0x005f8020 | i3d_sound_cache_ctor |  | game | yes |
| 4042 | 0x005f8060 | i3d_sound_cache_scalar_deleting_dtor |  | game | yes |
| 4043 | 0x005f8080 | i3d_anim_cache_static_init |  | start-up | yes |
| 4044 | 0x005f8090 | i3d_anim_cache_static_ctor |  | start-up | yes |
| 4045 | 0x005f80a0 | i3d_anim_cache_register_atexit_dtor |  | start-up | yes |
| 4046 | 0x005f80b0 | i3d_anim_cache_static_dtor |  | start-up | yes |
| 4047 | 0x005f80c0 | i3d_anim_cache_dtor | C_I3D_anim_cache::{dtor} | game | yes |
| 4048 | 0x005f81d0 | i3d_anim_cache_ctor |  | game | yes |
| 4049 | 0x005f8210 | i3d_anim_cache_scalar_deleting_dtor |  | game | yes |
| 4050 | 0x005f8230 | input_static_init |  | start-up | no |
| 4051 | 0x005f8240 | input_static_ctor |  | start-up | no |
| 4052 | 0x005f8250 | input_register_atexit_dtor |  | start-up | no |
| 4053 | 0x005f8260 | input_static_dtor |  | start-up | no |
| 4054 | 0x005f8270 | joy_device_list_static_init |  | start-up | no |
| 4055 | 0x005f8280 | joy_device_list_static_ctor |  | start-up | no |
| 4056 | 0x005f82a0 | joy_device_list_register_atexit_dtor |  | start-up | no |
| 4057 | 0x005f82b0 | joy_device_list_static_dtor |  | start-up | no |
| 4058 | 0x005f82d0 | screen_fade_static_init |  | start-up | yes |
| 4059 | 0x005f82e0 | screen_fade_static_ctor |  | start-up | yes |
| 4060 | 0x005f8310 | screen_fade_register_atexit_dtor |  | start-up | yes |
| 4061 | 0x005f8330 | thunk_stub_noop_cdecl_005f8340 |  | jump stub | yes |
| 4062 | 0x005f8340 | stub_noop_cdecl_005f8340 |  | empty | yes |
| 4063 | 0x005f8350 | thunk_stub_noop_cdecl_005f8360 |  | jump stub | yes |
| 4064 | 0x005f8360 | stub_noop_cdecl_005f8360 |  | empty | yes |
| 4065 | 0x005f8370 | force_feedback_manager_static_init |  | start-up | no |
| 4066 | 0x005f8380 | force_feedback_manager_static_ctor |  | start-up | no |
| 4067 | 0x005f8390 | force_feedback_manager_register_atexit_dtor |  | start-up | no |
| 4068 | 0x005f83a0 | force_feedback_manager_static_dtor |  | start-up | no |
| 4069 | 0x005f83b0 | engine_set_wbuffer | SetWBuffer | game | yes |
| 4070 | 0x005f83e0 | joy_devices_init |  | game | no |
| 4071 | 0x005f8660 | joy_devices_done |  | game | no |
| 4072 | 0x005f86c0 | engine_draw_overlay_callback | cbScene | game | yes |
| 4073 | 0x005f8700 | engine_new_mission | InternMissionInit | game | yes |
| 4074 | 0x005f9540 | engine_game_loop | GameLoopSingle | game | yes |
| 4075 | 0x005f98e0 | engine_igraph_error_callback |  | game | yes |
| 4076 | 0x005f99b0 | engine_main | main | game | yes |
| 4077 | 0x005fa2a0 | ls3d_setup_set_defaults |  | game | yes |
| 4078 | 0x005fa320 | engine_init | InitSystem | game | yes |
| 4079 | 0x005fb330 | engine_show_init_error | InitErrorMessageBox | game | yes |
| 4080 | 0x005fb4f0 | engine_shutdown | CloseSystem | game | yes |
| 4081 | 0x005fb6e0 | i3d_cache_model_create | C_I3D_cache<9I3D_model>::Create | game | yes |
| 4082 | 0x005fbaf0 | i3d_cache_model_add_dir | C_I3D_cache<9I3D_model>::AddDir | game | yes |
| 4083 | 0x005fbcb0 | string_base_init_concat |  | game | yes |
| 4084 | 0x005fbd10 | i3d_cache_model_del_dir | C_I3D_cache<9I3D_model>::DelDir | game | yes |
| 4085 | 0x005fbf20 | string_ref_assign |  | game | yes |
| 4086 | 0x005fbf60 | i3d_cache_model_resolve_name |  | game | yes |
| 4087 | 0x005fc260 | i3d_cache_base_model_dtor | C_I3D_cache_base<9I3D_model>::{dtor} | game | yes |
| 4088 | 0x005fc270 | i3d_cache_sound_create | C_I3D_cache<9I3D_sound>::Create | game | yes |
| 4089 | 0x005fc680 | i3d_cache_sound_add_dir | C_I3D_cache<9I3D_sound>::AddDir | game | yes |
| 4090 | 0x005fc830 | i3d_cache_sound_del_dir | C_I3D_cache<9I3D_sound>::DelDir | game | yes |
| 4091 | 0x005fca40 | i3d_cache_sound_resolve_name |  | game | yes |
| 4092 | 0x005fcd30 | i3d_cache_base_sound_dtor | C_I3D_cache_base<9I3D_sound>::{dtor} | game | yes |
| 4093 | 0x005fcd40 | i3d_cache_set_size | C_I3D_cache<9I3D_model>::SetCacheSize | game | yes |
| 4094 | 0x005fcd50 | i3d_cache_anim_open | C_I3D_cache<17I3D_animation_set>::Open | game | yes |
| 4095 | 0x005fd180 | i3d_cache_clear | C_I3D_cache<9I3D_model>::Clear | game | yes |
| 4096 | 0x005fd210 | i3d_cache_anim_add_dir | C_I3D_cache<17I3D_animation_set>::AddDir | game | yes |
| 4097 | 0x005fd3c0 | i3d_cache_anim_del_dir | C_I3D_cache<17I3D_animation_set>::DelDir | game | yes |
| 4098 | 0x005fd5d0 | i3d_cache_clear_dirs | C_I3D_cache<9I3D_model>::ClearDirs | game | yes |
| 4099 | 0x005fd640 | i3d_cache_num_dirs | C_I3D_cache<9I3D_model>::NumDirs | game | yes |
| 4100 | 0x005fd660 | i3d_cache_get_dir | C_I3D_cache<9I3D_model>::GetDir | game | yes |
| 4101 | 0x005fd680 | i3d_cache_anim_resolve_name |  | game | yes |
| 4102 | 0x005fd970 | i3d_cache_base_anim_dtor | C_I3D_cache_base<17I3D_animation_set>::{dtor} | game | yes |
| 4103 | 0x005fd980 | i3d_model_cache_duplicate | C_I3D_model_cache::Duplicate | game | yes |
| 4104 | 0x005fd9b0 | i3d_model_cache_cb_null_data | C_I3D_model_cache::cbNullData | game | yes |
| 4105 | 0x005fd9c0 | i3d_model_cache_create_new | C_I3D_model_cache::CreateNew | game | yes |
| 4106 | 0x005fd9d0 | i3d_sound_cache_duplicate | C_I3D_sound_cache::Duplicate | game | yes |
| 4107 | 0x005fda10 | i3d_sound_cache_create_new | C_I3D_sound_cache::CreateNew | game | yes |
| 4108 | 0x005fda20 | i3d_anim_cache_create_new | C_I3D_anim_cache::CreateNew | game | yes |
| 4109 | 0x005fda30 | i3d_cache_model_scalar_deleting_dtor |  | game | yes |
| 4110 | 0x005fda50 | i3d_cache_model_dtor | C_I3D_cache<9I3D_model>::{dtor} | game | yes |
| 4111 | 0x005fdb60 | i3d_cache_base_model_scalar_deleting_dtor |  | game | yes |
| 4112 | 0x005fdb80 | i3d_cache_sound_scalar_deleting_dtor |  | game | yes |
| 4113 | 0x005fdba0 | i3d_cache_sound_dtor | C_I3D_cache<9I3D_sound>::{dtor} | game | yes |
| 4114 | 0x005fdcb0 | i3d_cache_base_sound_scalar_deleting_dtor |  | game | yes |
| 4115 | 0x005fdcd0 | i3d_cache_anim_scalar_deleting_dtor |  | game | yes |
| 4116 | 0x005fdcf0 | i3d_cache_anim_dtor | C_I3D_cache<17I3D_animation_set>::{dtor} | game | yes |
| 4117 | 0x005fde00 | i3d_cache_base_anim_scalar_deleting_dtor |  | game | yes |
| 4118 | 0x005fde20 | string_vector_destroy |  | game | yes |
| 4119 | 0x005fde80 | i3d_cache_items_vector_destroy |  | game | yes |
| 4120 | 0x005fdec0 | string_range_release |  | game | yes |
| 4121 | 0x005fdef0 | string_vector_insert_n |  | game | yes |
| 4122 | 0x005fe190 | string_range_uninit_copy |  | game | yes |
| 4123 | 0x005fe1d0 | string_range_uninit_fill_n |  | game | yes |
| 4124 | 0x005fe200 | anim_track_table_copy_range |  | game | yes |
| 4125 | 0x005fe420 | string_range_fill |  | game | yes |
| 4126 | 0x005fe460 | string_range_copy_backward |  | game | yes |
| 4127 | 0x005fe4b0 | string_ref_construct_at |  | game | yes |
| 4128 | 0x005fe4c0 | string_ref_scalar_deleting_dtor |  | game | yes |
| 4129 | 0x005fe4f0 | crt_static_init_guard_005fe4f0 |  | start-up | no |
| 4130 | 0x005fe510 | crt_atexit_register_005fe510 |  | start-up | no |
| 4131 | 0x005fe520 | crt_static_init_guard_005fe520 |  | start-up | no |
| 4132 | 0x005fe540 | crt_atexit_register_005fe540 |  | start-up | no |
| 4133 | 0x005fe550 | frame_map_key_less |  | game | yes |
| 4134 | 0x005fe5b0 | mission_ctor | C_mission::{ctor} | game | yes |
| 4135 | 0x005fe6b0 | mission_dtor | C_mission::{dtor} | game | yes |
| 4136 | 0x005fe7d0 | mission_init | C_mission::Init | game | yes |
| 4137 | 0x005fe950 | mission_uninit | C_mission::UnInit | game | yes |
| 4138 | 0x005feac0 | mission_add_anim_model | C_mission::AddAnimModel | game | yes |
| 4139 | 0x005fecb0 | mission_del_anim_model | C_mission::DelAnimModel | game | yes |
| 4140 | 0x005fed10 | mission_clear_game_anim_models | C_mission::ClearGameAnimModels | game | yes |
| 4141 | 0x005fed70 | mission_create_actor | C_mission::CreateActor | game | yes |
| 4142 | 0x005ff400 | mission_add_actor | C_mission::AddActor | game | yes |
| 4143 | 0x005ff5e0 | mission_unload_actor | C_mission::UnloadActor | game | yes |
| 4144 | 0x005ff690 | mission_del_actor | C_mission::DelActor | game | yes |
| 4145 | 0x005ff7a0 | mission_del_actors | C_mission::DelActors | game | yes |
| 4146 | 0x005ff860 | mission_del_not_me_actors | C_mission::DelNotMeActors | game | yes |
| 4147 | 0x005ff980 | mission_is_persistent_actor |  | game | yes |
| 4148 | 0x005ff9f0 | mission_find_actor_by_name | C_mission::FindActorByName | game | yes |
| 4149 | 0x005ffa80 | mission_global_program_game_init | C_mission::GlobalProgramGameInit | game | yes |
| 4150 | 0x005ffab0 | mission_global_program_game_done | C_mission::GlobalProgramGameDone | game | yes |
| 4151 | 0x005ffae0 | mission_global_program_run | C_mission::GlobalProgramRun | game | yes |
| 4152 | 0x005ffb40 | mission_close | C_mission::Close | game | yes |
| 4153 | 0x005ffd40 | mission_tick | C_mission::Tick | game | yes |
| 4154 | 0x005ffeb0 | scene_load_report_progress | ShowProgress | game | yes |
| 4155 | 0x005fff30 | mission_open | C_mission::Open | game | yes |
| 4156 | 0x00600540 | scene_load_progress_callback | __SceneErrFnc | game | yes |
| 4157 | 0x00600560 | scene_fill_sector_bits | C_mission::S_hlp$4890Mission_cpp::cbSectorBitFill | game | yes |
| 4158 | 0x006005a0 | mission_open_bin | C_mission::OpenBin | game | yes |
| 4159 | 0x006047a0 | uv_scroll_channel_init |  | game | no |
| 4160 | 0x006047d0 | uv_scroll_add_channel |  | game | no |
| 4161 | 0x00604a10 | string_append_cstr_in_place |  | game | yes |
| 4162 | 0x00604b20 | scene_register_frame_by_name_cb |  | game | yes |
| 4163 | 0x00604c20 | frame_map_destroy |  | game | yes |
| 4164 | 0x00604ce0 | mission_fade_in_object | C_mission::AddTimeTransparentObject | game | yes |
| 4165 | 0x00604ef0 | mission_finish_object_fade_ins | C_mission::FinishTimeTransparentObjects | game | yes |
| 4166 | 0x00604f70 | mission_update_settings | C_mission::UpdateSettings | game | yes |
| 4167 | 0x00605010 | mission_restore_settings | C_mission::RestoreSettings | game | yes |
| 4168 | 0x00605060 | mission_settings_set_details_scale |  | game | yes |
| 4169 | 0x006050a0 | mission_settings_set_draw_distance_scale |  | game | yes |
| 4170 | 0x006050e0 | mission_settings_set_effects_quality |  | game | yes |
| 4171 | 0x00605110 | mission_settings_set_sounds_quality |  | game | yes |
| 4172 | 0x00605140 | mission_settings_set_shadow_quality |  | game | yes |
| 4173 | 0x006051a0 | mission_settings_get_shadow_quality_idx |  | game | yes |
| 4174 | 0x006051f0 | mission_settings_set_particles_quality |  | game | yes |
| 4175 | 0x00605220 | mission_get_scene_bounds |  | game | yes |
| 4176 | 0x00605250 | scene_accumulate_frame_bounds |  | game | yes |
| 4177 | 0x00605340 | mission_actor_cache_store | C_mission::FrmActBuff_StoreActor | game | yes |
| 4178 | 0x00605630 | car_clear_all_seat_owners | ClearCarSeats | game | no |
| 4179 | 0x00605670 | mission_model_cache_store | C_mission::FrmActBuff_StoreModel | game | yes |
| 4180 | 0x006058e0 | mission_actor_cache_take | C_mission::FrmActBuff_GetActor | game | yes |
| 4181 | 0x00605a30 | mission_model_cache_take | C_mission::FrmActBuff_GetModel | game | yes |
| 4182 | 0x00605b30 | mission_active_actor_store | C_mission::FrmActBuff_StoreActiveActor | game | yes |
| 4183 | 0x00605d40 | mission_active_actor_drop | C_mission::FrmActBuff_RemoveActiveActor | game | yes |
| 4184 | 0x00605dd0 | mission_active_actor_take | C_mission::FrmActBuff_IsActiveActor | game | yes |
| 4185 | 0x00605e90 | mission_actor_sound_cache_store | C_mission::FrmActBuff_StoreActorSound | game | yes |
| 4186 | 0x00606100 | mission_actor_sound_cache_take | C_mission::FrmActBuff_GetActorSound | game | yes |
| 4187 | 0x006061d0 | mission_carry_caches_clear | C_mission::FrmActBuff_ClearAll | game | yes |
| 4188 | 0x00606370 | i3d_dummy_set_bound_box |  | game | yes |
| 4189 | 0x00606390 | mission_get_uv_scroll |  | game | yes |
| 4190 | 0x006063a0 | vec_dword_push_back_by_ref |  | game | yes |
| 4191 | 0x00606550 | vec_count_stride_0x10 |  | game | yes |
| 4192 | 0x00606570 | vec_count_stride_0xc |  | game | yes |
| 4193 | 0x00606590 | roads_nodes_clear | std::__vector_deleter<13S_road_node_1,Q23std26allocator<13S_road_node_1>>::clear | game | yes |
| 4194 | 0x006065c0 | actor_mark_scene_placed |  | game | yes |
| 4195 | 0x006065d0 | vec_index_addr_stride_0x8 |  | game | yes |
| 4196 | 0x006065e0 | frame_map_at_or_insert |  | game | yes |
| 4197 | 0x00606690 | i3d_cache_items_clear |  | game | yes |
| 4198 | 0x00606700 | roads_crossings_erase_range | std::__vector_imp<17S_road_crossing_1,Q23std30allocator<17S_road_crossing_1>,0>::erase | game | yes |
| 4199 | 0x00606750 | game_ctor |  | game | yes |
| 4200 | 0x00606e20 | game_dtor |  | game | yes |
| 4201 | 0x00607400 | uv_scroll_clear_channels |  | game | no |
| 4202 | 0x00607450 | glass_shatter_dtor |  | game | no |
| 4203 | 0x00607500 | folded_vector_pair_free_at_0x04_0x14_00607500 |  | game | yes |
| 4204 | 0x00607530 | frame_map_insert |  | game | yes |
| 4205 | 0x00607610 | frame_map_ctor |  | game | yes |
| 4206 | 0x00607640 | frame_map_begin |  | game | yes |
| 4207 | 0x00607650 | frame_map_pair_construct |  | game | yes |
| 4208 | 0x00607670 | i3d_cache_items_erase_range |  | game | yes |
| 4209 | 0x00607710 | chunk_get_dta_handle |  | game | yes |
| 4210 | 0x00607720 | chunk_read_dword_and_leave |  | game | yes |
| 4211 | 0x00607820 | frame_map_insert_00607820 |  | game | yes |
| 4212 | 0x00607a80 | frame_map_erase_node |  | game | yes |
| 4213 | 0x00607e70 | frame_map_destroy_subtree |  | game | yes |
| 4214 | 0x00607ec0 | frame_map_init |  | game | yes |
| 4215 | 0x00607f40 | stl_fill_n_stride_0x1c |  | library | no |
| 4216 | 0x00607f70 | frame_map_insert_node |  | game | yes |
| 4217 | 0x006081e0 | frame_map_rotate_left |  | game | yes |
| 4218 | 0x00608240 | frame_map_rotate_right |  | game | yes |
| 4219 | 0x006082a0 | frame_map_alloc_node |  | game | yes |
| 4220 | 0x006082c0 | frame_map_iter_decrement |  | game | yes |
| 4221 | 0x00608320 | frame_map_iter_increment |  | game | yes |
| 4222 | 0x00608370 | frame_map_pair_copy_construct |  | game | yes |
| 4223 | 0x00608390 | crt_static_init_guard |  | library | no |
| 4224 | 0x006083b0 | crt_register_atexit_stub |  | library | no |
| 4225 | 0x006083c0 | web_node_dtor | C_web_node::{dtor} | game | yes |
| 4226 | 0x006083f0 | web_node_resize_connection_array | C_web_node::Resize | game | yes |
| 4227 | 0x006084d0 | web_node_add_connection | C_web_node::AddConn | game | yes |
| 4228 | 0x00608590 | web_node_delete_connection | C_web_node::DeleteConn | game | yes |
| 4229 | 0x006085d0 | web_node_find_connection_index | C_web_node::FindConnIdx | game | yes |
| 4230 | 0x00608610 | web_path_dtor | C_web_path::{dtor} | game | yes |
| 4231 | 0x00608650 | web_path_resize_node_array | C_web_path::Resize | game | yes |
| 4232 | 0x006087e0 | web_path_add_node | C_web_path::AddNode | game | yes |
| 4233 | 0x00608840 | web_path_delete_node | C_web_path::DeleteNode | game | yes |
| 4234 | 0x00608980 | web_path_toggle_connection | C_web_path::CreateConnect | game | yes |
| 4235 | 0x00608b00 | web_path_is_connection_legal | C_web_path::LegalConnect | game | yes |
| 4236 | 0x00608bc0 | web_path_validate_node_connections | C_web_path::ControlNodeConn | game | yes |
| 4237 | 0x00608cf0 | web_path_load_nodes | C_web_path::LoadNodes | game | yes |
| 4238 | 0x00608f70 | web_path_merge_nodes | C_web_path::MergeNodes | game | yes |
| 4239 | 0x00609210 | web_path_recompute_connection_costs | C_web_path::RecompileDistance | game | yes |
| 4240 | 0x00609340 | web_path_clear_all_selections | C_web_path::ReleaseSelect | game | yes |
| 4241 | 0x00609390 | web_path_find_node_id | C_web_path::FindNodeID | game | yes |
| 4242 | 0x006093d0 | web_path_find_path_by_roads | C_web_path::FindPath_FastByRoads | game | yes |
| 4243 | 0x00609970 | web_path_find_path | C_web_path::FindPath | game | yes |
| 4244 | 0x00609f30 | web_path_find_path_with_cost_fn | C_web_path::FindPathCompFunc | game | yes |
| 4245 | 0x0060a480 | web_path_find_path_to_goal_fn | C_web_path::FindPathCompFunc | game | yes |
| 4246 | 0x0060a9d0 | web_path_find_selected_connection | C_web_path::FindSelectedLine | game | yes |
| 4247 | 0x0060aa50 | web_path_insert_node_in_connection | C_web_path::IncludeNode | game | yes |
| 4248 | 0x0060ad00 | web_path_set_connection_one_way | C_web_path::FlipOneWay | game | yes |
| 4249 | 0x0060add0 | web_path_find_nearest_node | C_web_path::GetNearNode | game | yes |
| 4250 | 0x0060afd0 | web_path_sort_nodes_by_x | C_web_path::SortNodesByX | game | yes |
| 4251 | 0x0060b120 | web_path_is_sorted_by_x | C_web_path::IsSorted | game | yes |
| 4252 | 0x0060b150 | web_path_clear_marker_bits | C_web_path::DeRiciConns | game | yes |
| 4253 | 0x0060b1a0 | stub_noop_args8_0060b1a0 |  | empty | yes |
| 4254 | 0x0060b1b0 | vector_uint_append_all | _STDVECTCOPY | game | yes |
| 4255 | 0x0060b370 | web_graph_dfs_expand | nodeproc | game | yes |
| 4256 | 0x0060b680 | web_path_find_path_jipo | C_web_path::FindPathCompFuncJIPO | game | yes |
| 4257 | 0x0060b6f0 | web_conn_ctor | C_web_connection::{ctor} | game | yes |
| 4258 | 0x0060b700 | crt_atexit_noop_dtor_0060b700 |  | library | no |
| 4259 | 0x0060b710 | web_node_ctor | C_web_node::{ctor} | game | yes |
| 4260 | 0x0060b740 | crt_static_init_guard_0060b740 |  | start-up | no |
| 4261 | 0x0060b760 | crt_atexit_register_0060b760 |  | start-up | no |
| 4262 | 0x0060b770 | best_time_ctor | C_best_time::{ctor} | game | yes |
| 4263 | 0x0060b7a0 | circuit_ctor | C_circuit::{ctor} | game | yes |
| 4264 | 0x0060b880 | circuit_dtor | C_circuit::{dtor} | game | no |
| 4265 | 0x0060ba00 | circuit_load_gates_from_scene | C_circuit::LoadGatesFromScene | game | yes |
| 4266 | 0x0060bda0 | circuit_get_first_gate | C_circuit::GetFirstGate | game | yes |
| 4267 | 0x0060bdc0 | circuit_clear_gates | C_circuit::ClearGates | game | yes |
| 4268 | 0x0060be10 | circuit_clear_paths | C_circuit::ClearPaths | game | yes |
| 4269 | 0x0060be70 | circuit_clear_race_cams | C_circuit::ClearRaceCams | game | yes |
| 4270 | 0x0060bed0 | circuit_load_path | C_circuit::LoadPaths | game | yes |
| 4271 | 0x0060bfb0 | circuit_determine_race_cams | C_circuit::DetermineRaceCams | game | yes |
| 4272 | 0x0060c0a0 | circuit_save_best_times | C_circuit::SaveBestTimes | game | yes |
| 4273 | 0x0060c130 | circuit_load_best_times | C_circuit::LoadBestTimesDta | game | yes |
| 4274 | 0x0060c360 | circuit_get_class_qualify_time_min |  | game | yes |
| 4275 | 0x0060c380 | circuit_get_class_qualify_time_max |  | game | yes |
| 4276 | 0x0060c3a0 | champ_circuit_ctor | C_champ_circuit::{ctor} | game | no |
| 4277 | 0x0060c3e0 | champ_circuit_dtor | C_champ_circuit::{dtor} | game | no |
| 4278 | 0x0060c450 | champ_circuit_load_profile | C_champ_circuit::LoadProfile | game | yes |
| 4279 | 0x0060c4c0 | champ_circuit_save_profile | C_champ_circuit::SaveProfile | game | yes |
| 4280 | 0x0060c520 | champ_circuit_set_lock_state | C_champ_circuit::SetLockState | game | yes |
| 4281 | 0x0060c540 | champ_circuit_final_positions_set | C_champ_circuit::FinalPositionsSet | game | yes |
| 4282 | 0x0060c640 | championship_ctor | C_championship::{ctor} | game | yes |
| 4283 | 0x0060c6a0 | championship_dtor | C_championship::{dtor} | game | no |
| 4284 | 0x0060c7d0 | championship_add_circuit | C_championship::AddCircuit | game | yes |
| 4285 | 0x0060c980 | championship_load_profile | C_championship::LoadProfile | game | yes |
| 4286 | 0x0060c9f0 | championship_save_profile | C_championship::SaveProfile | game | yes |
| 4287 | 0x0060ca60 | championship_set_opponents | C_championship::SetOpponents | game | yes |
| 4288 | 0x0060cc60 | racing_fill_champ_results | C_racing::FillChampResults | game | yes |
| 4289 | 0x0060cda0 | opponent_ctor | C_opponent::{ctor} | game | yes |
| 4290 | 0x0060ce50 | opponent_ctor_with_id | C_opponent::{ctor} | game | yes |
| 4291 | 0x0060cf00 | opponent_dtor | C_opponent::{dtor} | game | yes |
| 4292 | 0x0060cf10 | opponent_game_done | C_opponent::GameDone | game | yes |
| 4293 | 0x0060cfa0 | opponent_game_init | C_opponent::GameInit | game | yes |
| 4294 | 0x0060e000 | opponent_create_driver | C_opponent::CreateDriver | game | yes |
| 4295 | 0x0060e0d0 | opponent_recover | C_opponent::Recover | game | yes |
| 4296 | 0x0060eb40 | opponent_do_recover | C_opponent::DoRecover | game | yes |
| 4297 | 0x0060ed10 | opponent_tick_recover | C_opponent::TickRecover | game | yes |
| 4298 | 0x0060ee40 | opponent_create_driver_path | C_opponent::CreateDriverPath | game | yes |
| 4299 | 0x0060f6c0 | racing_set_race_camera_index | C_racing::SetRCamIndex | game | yes |
| 4300 | 0x0060f750 | opponent_get_race_points | C_opponent::GetRacePoints | game | no |
| 4301 | 0x0060f7c0 | opponent_get_race_points_for_place | C_opponent::GetRacePoints | game | yes |
| 4302 | 0x0060f830 | opponent_set_death | C_opponent::SetDeath | game | yes |
| 4303 | 0x0060f910 | racing_ctor | C_racing::{ctor} | game | yes |
| 4304 | 0x0060fb30 | gif_vector_ctor |  | game | no |
| 4305 | 0x0060fb50 | racing_dtor | C_racing::{dtor} | game | no |
| 4306 | 0x0060fc90 | racing_load_circuits | C_racing::LoadCircuits | game | yes |
| 4307 | 0x0060ff10 | racing_load_champs | C_racing::LoadChamps | game | yes |
| 4308 | 0x00610230 | racing_get_circuit | C_racing::GetCircuit | game | yes |
| 4309 | 0x00610260 | racing_get_current_circuit | C_racing::GetCurrentCircuit | game | yes |
| 4310 | 0x00610270 | racing_set_current_champ | C_racing::SetCurrentChamp | game | no |
| 4311 | 0x006102f0 | racing_set_current_champ_circuit | C_racing::SetCurrentChampCircuit | game | no |
| 4312 | 0x00610370 | racing_add_opponents | C_racing::AddOpponents | game | no |
| 4313 | 0x00610400 | racing_add_racer_for_player |  | game | no |
| 4314 | 0x00610480 | racing_add_racer_for_ai_slot |  | game | no |
| 4315 | 0x00610510 | racing_bind_local_player_racer |  | game | no |
| 4316 | 0x00610540 | racing_add_opponent | C_racing::AddOpponent | game | no |
| 4317 | 0x006105b0 | racing_generate_opponents | C_racing::GenerateOpponents | game | yes |
| 4318 | 0x00610810 | racing_clear_opponents | C_racing::ClearOpponents | game | no |
| 4319 | 0x00610870 | racing_get_opponent_count | C_racing::GetOpponentCount | game | yes |
| 4320 | 0x00610880 | racing_fill_opponent_name_and_model | C_racing::FillOpponentNameModel | game | yes |
| 4321 | 0x00610a10 | racing_place_cars | C_racing::PlaceCars | game | yes |
| 4322 | 0x00610c00 | racing_init_racers | C_racing::InitRacers | game | yes |
| 4323 | 0x00610d40 | race_compare_qualification_time | compareQtime | game | yes |
| 4324 | 0x00610db0 | race_compare_result_points |  | game | yes |
| 4325 | 0x00610dd0 | race_compare_champ_points | compareChampPoint | game | yes |
| 4326 | 0x00610e30 | race_compare_participant_slot |  | game | yes |
| 4327 | 0x00610eb0 | race_compare_position | comparePos | game | yes |
| 4328 | 0x00610fc0 | racing_load_champs_profile | C_racing::LoadChampsProfile | game | yes |
| 4329 | 0x00611050 | racing_save_champs_profile | C_racing::SaveChampsProfile | game | yes |
| 4330 | 0x006110e0 | racing_load_best_times | C_racing::LoadBestTimes | game | yes |
| 4331 | 0x00611140 | racing_save_best_times | C_racing::SaveBestTimes | game | yes |
| 4332 | 0x006111a0 | racing_can_run_race | C_racing::CanRunRace | game | no |
| 4333 | 0x006111e0 | racing_game_init | C_racing::GameInit | game | yes |
| 4334 | 0x00611380 | racing_game_done | C_racing::GameDone | game | yes |
| 4335 | 0x00611430 | racing_activate_racers | C_racing::ActivateRacers | game | yes |
| 4336 | 0x00611630 | opponent_play_death | C_opponent::PlayDeath | game | yes |
| 4337 | 0x00611700 | opponent_tick | C_opponent::Tick | game | yes |
| 4338 | 0x006117e0 | opponent_tick_overtake | C_opponent::TickObjizdecka | game | yes |
| 4339 | 0x00611d10 | opponent_end_overtake | C_opponent::EndOjed | game | yes |
| 4340 | 0x00611f90 | opponent_test_node_vs_cars | C_opponent::ObjzTestNodeValidCars | game | yes |
| 4341 | 0x00612100 | opponent_test_node_vs_track_edges | C_opponent::ObjzTestNodeValid | game | yes |
| 4342 | 0x00612290 | opponent_overtake | C_opponent::Ojed | game | yes |
| 4343 | 0x006137c0 | opponent_fill_path_node | C_opponent::FillObjzNode | game | yes |
| 4344 | 0x00613880 | opponent_get_next_driver_route | C_opponent::GetNextDriverRoute | game | yes |
| 4345 | 0x006138d0 | opponent_get_prev_driver_route | C_opponent::GetPrevDriverRoute | game | yes |
| 4346 | 0x00613920 | opponent_get_next_driver_route_from | C_opponent::GetNextDriverRoute | game | yes |
| 4347 | 0x00613970 | opponent_get_prev_driver_route_from | C_opponent::GetPrevDriverRoute | game | yes |
| 4348 | 0x006139c0 | racing_tick | C_racing::Tick | game | yes |
| 4349 | 0x006141e0 | racing_next_finish_place |  | game | yes |
| 4350 | 0x00614220 | opponent_finish | C_opponent::Finish | game | yes |
| 4351 | 0x00614280 | racing_set_phase |  | game | no |
| 4352 | 0x00614290 | racing_show_time_banner | C_racing::FlushText | game | yes |
| 4353 | 0x00614340 | racing_test_best_lap | C_racing::TestBestLap | game | yes |
| 4354 | 0x00614660 | racing_test_best_race | C_racing::TestBestRace | game | yes |
| 4355 | 0x00614820 | racing_end_race | C_racing::EndRace | game | yes |
| 4356 | 0x00614db0 | racing_set_current_circuit | C_racing::SetCurrentCircuit | game | yes |
| 4357 | 0x00614dd0 | racing_generate_qualification | C_racing::GenerateQualification | game | yes |
| 4358 | 0x00614ee0 | racing_get_difficulty_scale | C_racing::GetDifficulty2 | game | yes |
| 4359 | 0x00614f30 | racing_get_power_coeff_by_difficulty | C_racing::GetPowerCoeffByDifficulty | game | yes |
| 4360 | 0x00614fd0 | racing_pause_clock_begin |  | game | yes |
| 4361 | 0x00614ff0 | racing_pause_clock_end |  | game | yes |
| 4362 | 0x00615020 | racing_toggle_results_visibility | C_racing::GMenuTogleResultsVisibility | game | no |
| 4363 | 0x00615030 | racing_get_results_visibility | C_racing::GMenuGetResultsVisibility | game | no |
| 4364 | 0x00615060 | championship_get_results | C_championship::GetResults | game | yes |
| 4365 | 0x00615080 | championship_get_position | C_championship::GetChampionshipPos | game | yes |
| 4366 | 0x006150a0 | racing_get_replay_setup_size |  | game | no |
| 4367 | 0x006150c0 | racing_save_replay_setup |  | game | no |
| 4368 | 0x00615120 | racing_load_replay_setup | C_racing::LoadReplay | game | no |
| 4369 | 0x006151d0 | racing_get_current_circuit_id | C_racing::GetCurrentCircuitID | game | yes |
| 4370 | 0x00615200 | racing_get_current_champ_id | C_racing::GetCurrentChampID | game | no |
| 4371 | 0x00615230 | racing_get_segment_id_for_car | GetSegmentIdFromCarIdG | game | yes |
| 4372 | 0x006152d0 | racing_set_player_racer_model |  | game | no |
| 4373 | 0x00615330 | racing_remove_racer_for_player |  | game | no |
| 4374 | 0x00615370 | racing_remove_racer_for_ai_slot |  | game | no |
| 4375 | 0x006153b0 | racing_remove_opponent_at |  | game | no |
| 4376 | 0x006154c0 | racing_find_opponent_by_player |  | game | no |
| 4377 | 0x00615500 | racing_find_opponent_by_ai_slot |  | game | no |
| 4378 | 0x00615540 | line2d_intersect_params | PrusecikPrimek | game | yes |
| 4379 | 0x00615610 | seg2d_intersect_in_range | PrusecikUsecek | game | yes |
| 4380 | 0x00615710 | racing_set_damage_enabled | C_racing::SetDamage | game | yes |
| 4381 | 0x00615810 | racing_spawn_winners_scene |  | game | yes |
| 4382 | 0x00616070 | racing_release_winners_scene |  | game | yes |
| 4383 | 0x006160e0 | racing_fake_final_positions | C_racing::FakeFinalPositions | game | yes |
| 4384 | 0x00616150 | racing_test_gate | C_racing::TestGate | game | yes |
| 4385 | 0x00616200 | racing_test_all_gates | C_racing::TestAllGates | game | yes |
| 4386 | 0x00616280 | racing_test_gate_crossing | C_racing::InternTestGate | game | yes |
| 4387 | 0x00616510 | racing_do_gates | C_racing::DoGates | game | yes |
| 4388 | 0x00616ce0 | racing_is_last_champ_circuit | C_racing::IsLastChampCircuit | game | yes |
| 4389 | 0x00616d30 | racing_update_driver_power_coeff | C_racing::UpdateDriverPowerC | game | yes |
| 4390 | 0x00616e10 | racing_get_distance_by_gates | C_racing::GetDistanceByGates | game | yes |
| 4391 | 0x00616f20 | racing_predict_car_collision | C_racing::TestniPredvidaciKolize | game | no |
| 4392 | 0x00617430 | racing_fill_driver_curve | C_racing::FillDriverCurve | game | no |
| 4393 | 0x00617a60 | crt_static_init_guard_00617a60 |  | start-up | no |
| 4394 | 0x00617a80 | crt_atexit_register_00617a80 |  | start-up | no |
| 4395 | 0x00617a90 | ram_compress_or_expand | Compress | game | no |
| 4396 | 0x00617db0 | crt_static_init_guard_00617db0 |  | start-up | no |
| 4397 | 0x00617dd0 | crt_atexit_register_00617dd0 |  | start-up | no |
| 4398 | 0x00617de0 | roads_ctor | C_roads::{ctor} | game | yes |
| 4399 | 0x00617e10 | roads_dtor | C_roads::{dtor} | game | yes |
| 4400 | 0x00617e50 | roads_save_data | C_roads::SaveData | game | yes |
| 4401 | 0x00617f70 | roads_load_data | C_roads::LoadData | game | yes |
| 4402 | 0x00618320 | roads_merge_data |  | game | yes |
| 4403 | 0x00618730 | roads_recompile_distances | C_roads::RecompileDistances | game | yes |
| 4404 | 0x00619480 | roads_get_near_node | C_roads::GetNearNode | game | yes |
| 4405 | 0x00619680 | roads_find_crossing | C_roads::FindCrossing | game | yes |
| 4406 | 0x006196e0 | roads_find_road_slot_to_crossing | C_roads::NPC_FindCrossIdxToCross | game | yes |
| 4407 | 0x00619820 | roads_find_car_path_from_node_to_crossing | C_roads::NPC_FindPathFromNodeToCross | game | yes |
| 4408 | 0x00619be0 | roads_find_car_path_to_next_crossing | C_roads::NPC_FindPathToNextCross1 | game | yes |
| 4409 | 0x00619d20 | roads_fill_path_from_node_to_crossing | C_roads::FillPathFromNodeToCross | game | yes |
| 4410 | 0x00619de0 | roads_find_crossing_from_node | C_roads::FindCrossingFromNode | game | yes |
| 4411 | 0x00619f20 | roads_find_near_crossing_from_node | C_roads::FindNearCrossingFromNode | game | yes |
| 4412 | 0x0061a070 | roads_find_path_between_crossings | C_roads::FindPathBeweenCross | game | yes |
| 4413 | 0x0061a540 | roads_pathfind_entry_ctor | C_roads::S_pathfind$3865road_web_cpp::{ctor} | game | yes |
| 4414 | 0x0061a550 | roads_fill_path_from_crossing_to_crossing | C_roads::FillPathFromCrossToCross | game | yes |
| 4415 | 0x0061a5f0 | roads_find_path | C_roads::FindPath | game | yes |
| 4416 | 0x0061a9a0 | roads_sort_nodes_by_x | C_roads::SortNodesByX | game | yes |
| 4417 | 0x0061abb0 | roads_is_sorted | C_roads::IsSorted | game | yes |
| 4418 | 0x0061ac10 | roads_disconnect_unused_road_links | C_roads::DestroyAllOffPaths | game | yes |
| 4419 | 0x0061aca0 | roads_crossings_insert_n | std::__vector_imp<17S_road_crossing_1,Q23std30allocator<17S_road_crossing_1>,0>::insert | game | yes |
| 4420 | 0x0061aff0 | crt_static_init_guard_0061aff0 |  | start-up | no |
| 4421 | 0x0061b010 | crt_atexit_register_0061b010 |  | start-up | no |
| 4422 | 0x0061b020 | thunk_zero_vector_006f96b0_static_init |  | start-up | yes |
| 4423 | 0x0061b030 | zero_vector_006f96b0_static_init |  | start-up | yes |
| 4424 | 0x0061b050 | crt_static_init_guard_0061b050 |  | start-up | no |
| 4425 | 0x0061b070 | crt_atexit_register_0061b070 |  | start-up | no |
| 4426 | 0x0061b080 | thunk_dir8_unit_xz_006f96c0_static_init |  | start-up | yes |
| 4427 | 0x0061b090 | dir8_unit_xz_006f96c0_static_init |  | start-up | yes |
| 4428 | 0x0061b190 | thunk_dir8_square_xz_006f9590_static_init |  | start-up | yes |
| 4429 | 0x0061b1a0 | dir8_square_xz_006f9590_static_init |  | start-up | yes |
| 4430 | 0x0061b2a0 | thunk_dir16_square_xz_006f95f0_static_init |  | start-up | yes |
| 4431 | 0x0061b2b0 | dir16_square_xz_006f95f0_static_init |  | start-up | yes |
| 4432 | 0x0061b4a0 | sound_group_static_init |  | start-up | yes |
| 4433 | 0x0061b4b0 | sound_group_static_ctor |  | start-up | yes |
| 4434 | 0x0061b4d0 | sound_group_register_atexit_dtor |  | start-up | yes |
| 4435 | 0x0061b4e0 | sound_group_static_dtor |  | start-up | yes |
| 4436 | 0x0061b500 | sound_table_static_init |  | start-up | yes |
| 4437 | 0x0061b510 | sound_table_static_ctor |  | start-up | yes |
| 4438 | 0x0061b520 | sound_table_register_atexit_dtor |  | start-up | yes |
| 4439 | 0x0061b530 | sound_table_static_dtor |  | start-up | yes |
| 4440 | 0x0061b540 | compass_activate | C_compass::Activate | game | yes |
| 4441 | 0x0061b5e0 | screen_fade_tick | C_silver_screen::Tick | game | yes |
| 4442 | 0x0061b650 | fire_ctor | C_fire::{ctor} | game | no |
| 4443 | 0x0061b670 | fire_dtor | C_fire::{dtor} | game | no |
| 4444 | 0x0061b6a0 | fire_init | C_fire::Init | game | no |
| 4445 | 0x0061b850 | fire_tick | C_fire::Tick | game | no |
| 4446 | 0x0061bb30 | using_object_add_object | C_using_object::AddObject | game | yes |
| 4447 | 0x0061bce0 | using_object_del_object | C_using_object::DelObject | game | yes |
| 4448 | 0x0061bdb0 | using_object_clear_objects | C_using_object::ClearObjects | game | yes |
| 4449 | 0x0061be50 | using_object_is_any_object_near | C_using_object::IsAnyObjectNear | game | yes |
| 4450 | 0x0061bf50 | using_object_find_near_objects | C_using_object::FindNearObjects | game | yes |
| 4451 | 0x0061c1b0 | using_object_clear_invalid_items | C_using_object::ClearInvalidItems | game | yes |
| 4452 | 0x0061c1e0 | using_object_add_invalid_item | C_using_object::AddInvalidItem | game | yes |
| 4453 | 0x0061c390 | using_object_del_invalid_item | C_using_object::DelInvalidItem | game | yes |
| 4454 | 0x0061c3f0 | using_object_is_invalid_item | C_using_object::IsInvalidItem | game | yes |
| 4455 | 0x0061c430 | using_object_save_game_get_size | C_using_object::SaveGameGetSize | game | yes |
| 4456 | 0x0061c4b0 | using_object_save_game_save | C_using_object::SaveGameSave | game | yes |
| 4457 | 0x0061c750 | using_object_save_game_load | C_using_object::SaveGameLoad | game | yes |
| 4458 | 0x0061cba0 | sound_table_ctor | C_sound_table::{ctor} | game | yes |
| 4459 | 0x0061cbd0 | sound_table_dtor | C_sound_table::{dtor} | game | yes |
| 4460 | 0x0061cc30 | sound_table_free_tables | C_sound_table::FreeTables | game | yes |
| 4461 | 0x0061cd00 | sound_table_add_group | C_sound_table::AddGroup | game | yes |
| 4462 | 0x0061cd50 | sound_table_del_group | C_sound_table::DelGroup | game | yes |
| 4463 | 0x0061ce50 | sound_table_add_sound | C_sound_table::AddSound | game | yes |
| 4464 | 0x0061cef0 | sound_table_del_sound | C_sound_table::DelSound | game | yes |
| 4465 | 0x0061cfe0 | sound_table_get_record_by_id | C_sound_table::GetTableFromIDX | game | yes |
| 4466 | 0x0061d040 | sound_table_set_file_name | C_sound_table::SetFileName | game | yes |
| 4467 | 0x0061d0a0 | sound_table_sort_variants_by_weight | C_sound_table::OptimalizeTable | game | yes |
| 4468 | 0x0061d160 | sound_table_load_tables | C_sound_table::LoadTables | game | yes |
| 4469 | 0x0061d3b0 | sound_table_save_tables | C_sound_table::SaveTables | game | yes |
| 4470 | 0x0061d5f0 | sound_table_construct_sound | C_sound_table::ConstructSound | game | yes |
| 4471 | 0x0061d7d0 | sound_table_test_construct_sound | C_sound_table::TestConstructSound | game | yes |
| 4472 | 0x0061d7e0 | sound_table_clear_invisible_flag | C_sound_table::ClearInvisibleFlag | game | yes |
| 4473 | 0x0061d820 | sound_arena_emit_sound | soundArena::SoundEmit | game | yes |
| 4474 | 0x0061d970 | sound_arena_update_entity_sound_contacts | soundArena::GetSounds | game | yes |
| 4475 | 0x0061dac0 | sound_arena_init | soundArena::Init | game | yes |
| 4476 | 0x0061dae0 | sound_arena_invalidate_actor | soundArena::InvalidateActor | game | yes |
| 4477 | 0x0061db10 | sound_table_record_list_erase_range |  | game | yes |
| 4478 | 0x0061db60 | std_vector10_erase_range |  | library | no |
| 4479 | 0x0061dbb0 | sound_table_get_num_sounds | C_sound_table::GetNumSounds | game | yes |
| 4480 | 0x0061dbe0 | sound_table_record_list_insert_n | std::__vector_imp<Q213C_sound_table13S_sound_table,Q23std43allocator<Q213C_sound_table13S_sound_table>,0>::insert | game | yes |
| 4481 | 0x0061df00 | crt_static_init_guard_0061df00 |  | start-up | no |
| 4482 | 0x0061df20 | crt_atexit_register_0061df20 |  | start-up | no |
| 4483 | 0x0061df30 | uv_scroll_channel_tick | S_tshift_elem::Tick | game | no |
| 4484 | 0x0061e010 | folded_vector_ctor_at_0x04 | C_tshift::{ctor} | game | yes |
| 4485 | 0x0061e030 | folded_vector_free_at_0x04 | C_tshift::{dtor} | game | yes |
| 4486 | 0x0061e050 | uv_scroll_tick | C_tshift::Tick | game | no |
| 4487 | 0x0061e0d0 | crt_static_init_guard_0061e0d0 |  | start-up | no |
| 4488 | 0x0061e0f0 | crt_atexit_register_0061e0f0 |  | start-up | no |
| 4489 | 0x0061e100 | glass_shatter_merge_settled_shards | PrepareGlassSingleObject | game | no |
| 4490 | 0x0061e8f0 | glass_shatter_init | C_Break_plain_glass::Init | game | no |
| 4491 | 0x0061ea60 | glass_shatter_done | C_Break_plain_glass::Done | game | no |
| 4492 | 0x0061ecd0 | glass_shatter_tick | C_Break_plain_glass::Tick | game | no |
| 4493 | 0x0061fb20 | glass_shatter_pane_copy_assign |  | game | no |
| 4494 | 0x0061fc90 | glass_shatter_break_frame | C_Break_plain_glass::BreakGlass | game | no |
| 4495 | 0x006202a0 | glass_shatter_cut_mesh | C_Break_plain_glass::CutMesh | game | no |
| 4496 | 0x00621130 | glass_shatter_prepare_object | C_Break_plain_glass::PrepareObject | game | no |
| 4497 | 0x00621660 | std_vector4_capacity |  | library | no |
| 4498 | 0x00621680 | std_allocator_deallocate |  | library | no |
| 4499 | 0x00621690 | std_vector20_insert_at |  | library | no |
| 4500 | 0x00621830 | std_vector20_size |  | library | no |
| 4501 | 0x00621850 | glass_shatter_triface_list_insert_at |  | game | no |
| 4502 | 0x00621a50 | glass_shatter_triface_list_size |  | game | no |
| 4503 | 0x00621a70 | glass_shatter_pane_list_insert_n |  | game | no |
| 4504 | 0x00621d70 | glass_shatter_triface_list_insert_n |  | game | no |
| 4505 | 0x00622070 | stl_uninit_copy_stride_0x20 |  | library | no |
| 4506 | 0x006220b0 | stl_fill_n_stride_0x20 |  | library | no |
| 4507 | 0x006220e0 | glass_shatter_triface_list_uninit_copy |  | game | no |
| 4508 | 0x00622120 | glass_shatter_triface_list_fill_n |  | game | no |
| 4509 | 0x00622160 | glass_shatter_pane_construct_copy |  | game | no |
| 4510 | 0x00622210 | glass_shatter_triface_list_construct_copy |  | game | no |
| 4511 | 0x00622230 | crt_static_init_guard_00622230 |  | start-up | no |
| 4512 | 0x00622250 | crt_atexit_register_00622250 |  | start-up | no |
| 4513 | 0x00622260 | debris_init | C_Debris::Init | game | no |
| 4514 | 0x006222f0 | debris_done | C_Debris::Done | game | no |
| 4515 | 0x006223a0 | debris_tick | C_Debris::Tick | game | no |
| 4516 | 0x00622a30 | debris_generate | C_Debris::GenerateDebris | game | no |
| 4517 | 0x006230f0 | debris_generate_flash | C_Debris::GenerateFlash | game | no |
| 4518 | 0x00623700 | debris_prepare_object | C_Debris::PrepareObject | game | no |
| 4519 | 0x00623ab0 | debris_list_erase_at |  | game | no |
| 4520 | 0x00623b00 | std_vector44_insert_at |  | library | no |
| 4521 | 0x00623e10 | crt_static_init_guard_00623e10 |  | start-up | no |
| 4522 | 0x00623e30 | crt_atexit_register_00623e30 |  | start-up | no |
| 4523 | 0x00623e40 | winmain |  | game | yes |
| 4524 | 0x00623ea0 | crt_static_init_guard_00623ea0 |  | start-up | no |
| 4525 | 0x00623ec0 | crt_atexit_register_00623ec0 |  | start-up | no |
| 4526 | 0x00623ed0 | win_message_box |  | game | yes |
| 4527 | 0x00623f80 | win_load_string_resource |  | game | yes |
| 4528 | 0x00623fa0 | win_set_app_icon |  | game | yes |
| 4529 | 0x00623fc0 | cd_find_game_file |  | game | no |
| 4530 | 0x00624070 | cd_require_disc |  | game | no |
| 4531 | 0x006240b0 | cd_file_exists |  | game | no |
| 4532 | 0x006240e0 | cd_scan_drives_for_disc |  | crack | no |
| 4533 | 0x00624190 | std_string_reserve |  | library | no |
| 4534 | 0x006242b0 | crt_static_init_guard_006242b0 |  | start-up | no |
| 4535 | 0x006242d0 | crt_atexit_register_006242d0 |  | start-up | no |
| 4536 | 0x006242e0 | I3D_frame::UpdateWMatrixProc |  | jump stub | no |
| 4537 | 0x006242e6 | S_vector::RotateByMatrix |  | jump stub | no |
| 4538 | 0x006242ec | S_matrix::Identity |  | jump stub | no |
| 4539 | 0x006242f2 | S_vector::operator* |  | jump stub | no |
| 4540 | 0x006242f8 | I3D_frame::UpdateHRBoundVol |  | jump stub | no |
| 4541 | 0x006242fe | S_matrix::SetRot3 |  | jump stub | no |
| 4542 | 0x00624304 | S_quat::Normalize |  | jump stub | no |
| 4543 | 0x0062430a | S_vector::AngleTo |  | jump stub | no |
| 4544 | 0x00624310 | S_vector::operator*= |  | jump stub | no |
| 4545 | 0x00624316 | S_quat::RotationMatrix |  | jump stub | no |
| 4546 | 0x0062431c | S_quat::Make |  | jump stub | no |
| 4547 | 0x00624322 | S_quat::Slerp |  | jump stub | no |
| 4548 | 0x00624328 | S_matrix::GetScale |  | jump stub | no |
| 4549 | 0x0062432e | S_matrix::Inverse |  | jump stub | no |
| 4550 | 0x00624334 | S_quat::Make |  | jump stub | no |
| 4551 | 0x0062433a | S_quat::SetDir |  | jump stub | no |
| 4552 | 0x00624340 | S_matrix::SetDir3 |  | jump stub | no |
| 4553 | 0x00624346 | S_matrix::operator* |  | jump stub | no |
| 4554 | 0x0062434c | S_matrix::SetRot |  | jump stub | no |
| 4555 | 0x00624352 | S_matrix::operator*= |  | jump stub | no |
| 4556 | 0x00624358 | S_plane::IntersectionLine |  | jump stub | no |
| 4557 | 0x0062435e | S_quat::RotateByMatrix |  | jump stub | no |
| 4558 | 0x00624364 | I3D_frame::UpdateHRBoundVolW |  | jump stub | no |
| 4559 | 0x0062436a | dbgPrintf |  | game | no |
| 4560 | 0x00624370 | S_matrix::SetDir |  | jump stub | no |
| 4561 | 0x00624376 | GetIGraph |  | jump stub | no |
| 4562 | 0x0062437c | I3DGetDriver |  | jump stub | no |
| 4563 | 0x00624382 | S_vector::RotateByNormMatrix |  | jump stub | no |
| 4564 | 0x00624388 | S_matrix::GetUScale |  | jump stub | no |
| 4565 | 0x0062438e | S_quat::GetDir |  | jump stub | no |
| 4566 | 0x00624394 | S_quat::Inverse |  | jump stub | no |
| 4567 | 0x0062439a | TEV |  | jump stub | no |
| 4568 | 0x006243a0 | ISndGetDriver |  | jump stub | no |
| 4569 | 0x006243a6 | I3D_visual::UpdateWBoundProc |  | jump stub | no |
| 4570 | 0x006243ac | operator_delete | operator delete | game | yes |
| 4571 | 0x006243b7 | std_string_xlen |  | library | no |
| 4572 | 0x00624411 | std_logic_error_ctor_from_string |  | library | no |
| 4573 | 0x00624475 | std_logic_error_what | std::logic_error::what | library | no |
| 4574 | 0x00624482 | std_logic_error_throw_copy |  | library | no |
| 4575 | 0x0062449f | std_logic_error_dtor |  | library | no |
| 4576 | 0x006244dc | std_logic_error_scalar_deleting_dtor | std::logic_error::{dtor} | library | no |
| 4577 | 0x006244f8 | std_logic_error_copy_ctor |  | library | no |
| 4578 | 0x00624555 | std_length_error_dtor |  | library | no |
| 4579 | 0x00624592 | std_length_error_throw_copy |  | library | no |
| 4580 | 0x006245af | std_length_error_scalar_deleting_dtor | std::length_error::{dtor} | library | no |
| 4581 | 0x006245cb | std_length_error_copy_ctor |  | library | no |
| 4582 | 0x006245e3 | std_string_xran |  | library | no |
| 4583 | 0x0062463d | std_out_of_range_dtor |  | library | no |
| 4584 | 0x0062467a | std_out_of_range_throw_copy |  | library | no |
| 4585 | 0x00624697 | std_out_of_range_scalar_deleting_dtor |  | library | no |
| 4586 | 0x006246b3 | std_out_of_range_copy_ctor |  | library | no |
| 4587 | 0x006246cb | std_string_assign_substring |  | library | no |
| 4588 | 0x00624799 | std_string_assign_buffer | std::basic_string<c,Q23std14char_traits<c>,Q23std12allocator<c>>::assign | library | no |
| 4589 | 0x006247ce | std_string_erase |  | library | no |
| 4590 | 0x00624835 | std_string_freeze |  | library | no |
| 4591 | 0x00624865 | crt_static_init_guard_00624865 |  | start-up | no |
| 4592 | 0x0062488f | crt_atexit_register_0062488f |  | start-up | no |
| 4593 | 0x0062489b | crt_atexit_register_0062489b |  | start-up | no |
| 4594 | 0x006248a8 | _CreateJoyBase_20 |  | jump stub | no |
| 4595 | 0x006248ae | _CreateINetBase_4 |  | jump stub | no |
| 4596 | 0x006248b4 | dtaWrite |  | jump stub | no |
| 4597 | 0x006248ba | dtaRead |  | jump stub | no |
| 4598 | 0x006248c0 | dtaSeek |  | jump stub | no |
| 4599 | 0x006248c6 | dtaClose |  | jump stub | no |
| 4600 | 0x006248cc | dtaOpen |  | jump stub | no |
| 4601 | 0x006248d2 | dtaOpenWrite |  | jump stub | no |
| 4602 | 0x006248d8 | dtaCreate |  | jump stub | no |
| 4603 | 0x006248de | dtaSetDtaFirstForce |  | jump stub | no |
| 4604 | 0x006248e4 | crt_fp_init |  | library | no |
| 4605 | 0x006248fb | crt_fpclear |  | library | no |
| 4606 | 0x006248fc | crt_cfltcvt_init |  | library | no |
| 4607 | 0x00624934 | operator_new |  | library | no |
| 4608 | 0x00624942 | crt_onexit |  | library | no |
| 4609 | 0x006249af | crt_atexit |  | library | no |
| 4610 | 0x006249c1 | crt_onexit_init |  | library | no |
| 4611 | 0x006249f0 | __ftol |  | library | no |
| 4612 | 0x00624a17 | crt_eh_jump_to_continuation |  | library | no |
| 4613 | 0x00624a4b | crt_eh_call_member_function_00624a4b |  | library | no |
| 4614 | 0x00624a52 | crt_eh_call_member_function_00624a52 |  | library | no |
| 4615 | 0x00624a59 | crt_eh_unwind_nested_frames |  | library | no |
| 4616 | 0x00624aa8 | crt_cxx_frame_handler |  | library | no |
| 4617 | 0x00624ade | crt_eh_call_catch_block |  | library | no |
| 4618 | 0x00624b32 | crt_eh_catch_guard_handler |  | library | no |
| 4619 | 0x00624b57 | crt_eh_call_se_translator |  | library | no |
| 4620 | 0x00624c0b | crt_eh_translator_guard_handler |  | library | no |
| 4621 | 0x00624c80 | crt_eh_get_try_range_to_check |  | library | no |
| 4622 | 0x00624cfc | __global_unwind2 |  | library | no |
| 4623 | 0x00624d1c | crt_seh_unwind_collision_handler |  | library | no |
| 4624 | 0x00624d3e | __local_unwind2 |  | library | no |
| 4625 | 0x00624da6 | __abnormal_termination |  | library | no |
| 4626 | 0x00624dc9 | __NLG_Notify1 |  | library | no |
| 4627 | 0x00624dd2 | crt_nlg_notify |  | library | no |
| 4628 | 0x00624df0 | math_acos_x87_entry |  | library | no |
| 4629 | 0x00624e0d | math_acos_continuation |  | library | no |
| 4630 | 0x00624ebb | crt_atof |  | library | no |
| 4631 | 0x00624f08 | crt_atol |  | library | no |
| 4632 | 0x00624f93 | crt_atoi |  | library | no |
| 4633 | 0x00624fa0 | crt_chkstk |  | library | no |
| 4634 | 0x00624fcf | crt_sprintf |  | library | no |
| 4635 | 0x00625021 | crt_vsnprintf |  | library | no |
| 4636 | 0x00625071 | crt_ehvec_dtor |  | library | no |
| 4637 | 0x006250d9 | crt_ehvec_dtor_unwind_funclet |  | library | no |
| 4638 | 0x006250f1 | crt_eh_array_unwind |  | library | no |
| 4639 | 0x0062514f | crt_ehvec_ctor |  | library | no |
| 4640 | 0x006251b9 | crt_ehvec_ctor_unwind_funclet |  | library | no |
| 4641 | 0x006251d1 | crt_fclose |  | library | no |
| 4642 | 0x00625227 | crt_fwrite |  | library | no |
| 4643 | 0x00625331 | crt_fsopen |  | library | no |
| 4644 | 0x00625351 | crt_fopen |  | library | no |
| 4645 | 0x00625370 | _strrchr |  | library | no |
| 4646 | 0x00625397 | crt_srand |  | library | no |
| 4647 | 0x006253a1 | crt_rand |  | library | no |
| 4648 | 0x006253bf | crt_qsort |  | library | no |
| 4649 | 0x00625513 | crt_qsort_shortsort |  | library | no |
| 4650 | 0x00625561 | crt_qsort_swap |  | library | no |
| 4651 | 0x0062558d | crt_strupr |  | library | no |
| 4652 | 0x0062562b | crt_sscanf |  | library | no |
| 4653 | 0x00625660 | _strncmp |  | library | no |
| 4654 | 0x00625698 | crt_isalpha |  | library | no |
| 4655 | 0x006256c6 | crt_isspace |  | library | no |
| 4656 | 0x00625700 | _strchr |  | library | no |
| 4657 | 0x006257c0 | _strstr |  | library | no |
| 4658 | 0x00625840 | crt_memmove |  | library | no |
| 4659 | 0x00625b75 | crt_fprintf |  | library | no |
| 4660 | 0x00625bb0 | _strncpy |  | library | no |
| 4661 | 0x00625cae | crt_ceil |  | library | no |
| 4662 | 0x00625d7d | crt_floor |  | library | no |
| 4663 | 0x00625e4c | crt_fread |  | library | no |
| 4664 | 0x00625f34 | crt_remove |  | library | no |
| 4665 | 0x00625f60 | math_pow_x87_entry |  | library | no |
| 4666 | 0x00625f82 | math_pow_continuation |  | library | no |
| 4667 | 0x00626155 | math_x87_integer_parity_pop |  | library | no |
| 4668 | 0x00626180 | _strncat |  | library | no |
| 4669 | 0x006262a3 | crt_purecall |  | library | no |
| 4670 | 0x006262ac | char_to_upper_locale |  | library | no |
| 4671 | 0x00626378 | char_to_lower_locale |  | library | no |
| 4672 | 0x00626443 | crt_realloc |  | library | no |
| 4673 | 0x006266e3 | _malloc |  | jump stub | no |
| 4674 | 0x006266f5 | __nh_malloc |  | library | no |
| 4675 | 0x00626721 | crt_heap_alloc |  | library | no |
| 4676 | 0x00626795 | crt_free |  | library | no |
| 4677 | 0x00626800 | __aulldiv |  | library | no |
| 4678 | 0x00626870 | __allmul |  | library | no |
| 4679 | 0x006268a4 | crt_vsprintf |  | library | no |
| 4680 | 0x00626900 | __allshl |  | library | no |
| 4681 | 0x00626920 | math_asin_x87_entry |  | library | no |
| 4682 | 0x0062693d | math_asin_continuation |  | library | no |
| 4683 | 0x006269eb | crt_time |  | library | no |
| 4684 | 0x00626ac7 | crt_strtol |  | library | no |
| 4685 | 0x00626ade | crt_strtoxl |  | library | no |
| 4686 | 0x00626ce6 | crt_strtoul |  | library | no |
| 4687 | 0x00626cfd | crt_call_init_fns |  | library | no |
| 4688 | 0x00626d2a | crt_exit |  | library | no |
| 4689 | 0x00626d3b | __exit |  | library | no |
| 4690 | 0x00626d4c | crt_doexit |  | library | no |
| 4691 | 0x00626de5 | crt_initterm |  | library | no |
| 4692 | 0x00626dff | crt_getcwd |  | library | no |
| 4693 | 0x00626e12 | crt_getdcwd |  | library | no |
| 4694 | 0x00626ee3 | crt_drive_is_valid |  | library | no |
| 4695 | 0x00626f1a | crt_startup |  | library | no |
| 4696 | 0x00627010 | __amsg_exit |  | library | no |
| 4697 | 0x00627035 | crt_fast_error_exit |  | library | no |
| 4698 | 0x00627059 | exception_scalar_deleting_dtor | std::exception::{dtor} | library | no |
| 4699 | 0x00627075 | exception_ctor_from_cstr |  | library | no |
| 4700 | 0x006270b2 | exception_copy_ctor |  | library | no |
| 4701 | 0x006270fc | exception::~exception |  | library | no |
| 4702 | 0x00627112 | exception_what | std::exception::what | library | no |
| 4703 | 0x0062711f | type_info_dtor |  | library | no |
| 4704 | 0x00627134 | type_info_scalar_deleting_dtor |  | library | no |
| 4705 | 0x00627150 | _strlen |  | library | no |
| 4706 | 0x006271cc | crt_seh_prolog |  | library | no |
| 4707 | 0x006271eb | __CxxThrowException_8 |  | library | no |
| 4708 | 0x00627230 | crt_memcpy |  | library | no |
| 4709 | 0x00627565 | crt_set_default_fp_precision |  | library | no |
| 4710 | 0x00627577 | crt_fdiv_erratum_selftest |  | library | no |
| 4711 | 0x006275b5 | crt_detect_fdiv_erratum |  | library | no |
| 4712 | 0x006275de | crt_forcdecpt |  | library | no |
| 4713 | 0x00627638 | crt_cropzeros |  | library | no |
| 4714 | 0x00627686 | crt_positive |  | library | no |
| 4715 | 0x0062769e | __fassign |  | library | no |
| 4716 | 0x006276dc | crt_cftoe |  | library | no |
| 4717 | 0x006277e0 | crt_cftof |  | library | no |
| 4718 | 0x006278be | crt_cftog |  | library | no |
| 4719 | 0x00627959 | crt_cftoe_preconverted |  | library | no |
| 4720 | 0x00627980 | crt_cftof_preconverted |  | library | no |
| 4721 | 0x006279a3 | __cfltcvt |  | library | no |
| 4722 | 0x006279f4 | crt_cvt_shift_string |  | library | no |
| 4723 | 0x00627a19 | crt_msize |  | library | no |
| 4724 | 0x00627a7a | crt_eh_handle_frame |  | library | no |
| 4725 | 0x00627b15 | crt_eh_find_handler |  | library | no |
| 4726 | 0x00627cbc | crt_eh_find_handler_for_foreign_exception |  | library | no |
| 4727 | 0x00627d64 | crt_eh_catch_type_matches |  | library | no |
| 4728 | 0x00627dc1 | crt_eh_unwind_frame_to_state |  | library | no |
| 4729 | 0x00627e5f | crt_eh_unhandled_exception_filter |  | library | no |
| 4730 | 0x00627e70 | thunk_crt_terminate |  | jump stub | no |
| 4731 | 0x00627e75 | crt_eh_enter_catch_handler |  | library | no |
| 4732 | 0x00627ef0 | crt_eh_run_catch_block |  | library | no |
| 4733 | 0x00627fb6 | crt_eh_run_catch_block_finally |  | library | no |
| 4734 | 0x00627ffc | crt_eh_rethrow_exception_filter |  | library | no |
| 4735 | 0x00628026 | crt_eh_build_catch_object |  | library | no |
| 4736 | 0x006281e2 | crt_eh_terminate_funclet_006281e2 |  | library | no |
| 4737 | 0x006281ea | crt_eh_destroy_exception_object |  | library | no |
| 4738 | 0x00628249 | crt_eh_terminate_funclet_00628249 |  | library | no |
| 4739 | 0x00628251 | crt_eh_adjust_pointer |  | library | no |
| 4740 | 0x00628280 | __CallSettingFrame_12 |  | library | no |
| 4741 | 0x006282cc | crt_terminate |  | library | no |
| 4742 | 0x00628322 | crt_unexpected |  | library | no |
| 4743 | 0x00628380 | math_x87_dispatch_by_operand_class |  | library | no |
| 4744 | 0x006283e7 | math_x87_dispatch_by_operand_class_pair |  | library | no |
| 4745 | 0x00628478 | math_x87_return_first_operand |  | library | no |
| 4746 | 0x00628486 | math_x87_return_zero |  | library | no |
| 4747 | 0x0062848d | math_x87_return_one |  | library | no |
| 4748 | 0x00628492 | math_x87_return_nan_operand |  | library | no |
| 4749 | 0x00628539 | math_x87_mark_operand_snan |  | library | no |
| 4750 | 0x00628550 | __startTwoArgErrorHandling |  | library | no |
| 4751 | 0x00628567 | __startOneArgErrorHandling |  | library | no |
| 4752 | 0x006285b0 | math_x87_exp2 |  | library | no |
| 4753 | 0x006285c5 | math_x87_mask_exceptions |  | library | no |
| 4754 | 0x006285dc | math_x87_classify_nan |  | library | no |
| 4755 | 0x006285f5 | __fload_withFB |  | library | no |
| 4756 | 0x00628638 | math_x87_exponent_or_nan_bits |  | library | no |
| 4757 | 0x0062864e | math_x87_restore_control_word |  | library | no |
| 4758 | 0x0062865b | __math_exit |  | library | no |
| 4759 | 0x0062868b | math_x87_check_result_range_prespilled |  | library | no |
| 4760 | 0x00628699 | math_x87_check_result_range |  | library | no |
| 4761 | 0x0062873c | crt_string_to_double |  | library | no |
| 4762 | 0x006287cd | crt_isctype |  | library | no |
| 4763 | 0x00628842 | crt_flsbuf |  | library | no |
| 4764 | 0x00628957 | crt_output |  | library | no |
| 4765 | 0x00629098 | crt_output_write_char |  | library | no |
| 4766 | 0x006290cd | crt_output_write_multi_char |  | library | no |
| 4767 | 0x006290fe | crt_output_write_string |  | library | no |
| 4768 | 0x00629136 | crt_output_get_int_arg |  | library | no |
| 4769 | 0x00629143 | crt_output_get_int64_arg |  | library | no |
| 4770 | 0x00629153 | crt_output_get_short_arg |  | library | no |
| 4771 | 0x0062916c | crt_except_handler3 |  | library | no |
| 4772 | 0x00629229 | __seh_longjmp_unwind_4 |  | library | no |
| 4773 | 0x00629244 | crt_close |  | library | no |
| 4774 | 0x006292f7 | __freebuf |  | library | no |
| 4775 | 0x00629322 | crt_fflush |  | library | no |
| 4776 | 0x0062935d | crt_flush_stream |  | library | no |
| 4777 | 0x006293b9 | crt_flushall |  | library | no |
| 4778 | 0x006293c2 | flsall |  | library | no |
| 4779 | 0x0062942f | crt_write |  | library | no |
| 4780 | 0x006295dc | crt_openfile |  | library | no |
| 4781 | 0x0062974c | crt_getstream |  | library | no |
| 4782 | 0x006297d0 | crt_strcpy |  | library | no |
| 4783 | 0x006297e0 | crt_strcat |  | library | no |
| 4784 | 0x006298c0 | crt_lcmapstring_ansi |  | library | no |
| 4785 | 0x00629a84 | crt_lcmapstring_ansi_except_filter |  | library | no |
| 4786 | 0x00629ae4 | crt_input |  | library | no |
| 4787 | 0x0062a509 | crt_input_hex_digit_value |  | library | no |
| 4788 | 0x0062a540 | crt_input_getc |  | library | no |
| 4789 | 0x0062a55a | crt_input_ungetc |  | library | no |
| 4790 | 0x0062a571 | crt_input_skip_whitespace |  | library | no |
| 4791 | 0x0062a595 | crt_setup_temp_buffer |  | library | no |
| 4792 | 0x0062a622 | crt_flush_temp_buffer |  | library | no |
| 4793 | 0x0062a65f | math_raise_domain_error |  | library | no |
| 4794 | 0x0062a6b2 | math_raise_fp_exception |  | library | no |
| 4795 | 0x0062a74a | math_raise_ieee_exception |  | library | no |
| 4796 | 0x0062a9fd | math_apply_masked_exception_result |  | library | no |
| 4797 | 0x0062ac14 | math_invoke_matherr |  | library | no |
| 4798 | 0x0062ac9c | math_set_errno_for_exception_type |  | library | no |
| 4799 | 0x0062acc2 | math_function_name_for_id |  | library | no |
| 4800 | 0x0062ace7 | math_exception_type_from_flags |  | library | no |
| 4801 | 0x0062ad14 | __frnd |  | library | no |
| 4802 | 0x0062ad26 | math_double_set_exponent |  | library | no |
| 4803 | 0x0062ad4f | math_classify_double_special |  | library | no |
| 4804 | 0x0062ada9 | math_frexp |  | library | no |
| 4805 | 0x0062ae6a | math_x87_read_status_word |  | library | no |
| 4806 | 0x0062ae78 | math_x87_read_and_clear_status_word |  | library | no |
| 4807 | 0x0062ae87 | math_x87_merge_control_word |  | library | no |
| 4808 | 0x0062aeaa | math_x87_raise_status_flags |  | library | no |
| 4809 | 0x0062af00 | crt_filbuf |  | library | no |
| 4810 | 0x0062afd9 | crt_read |  | library | no |
| 4811 | 0x0062b1cf | crt_dosmaperr |  | library | no |
| 4812 | 0x0062b251 | math_exp_finite_argument_arm |  | library | no |
| 4813 | 0x0062b344 | thunk_math_x87_return_zero |  | jump stub | no |
| 4814 | 0x0062b391 | math_exp_infinite_argument_arm |  | library | no |
| 4815 | 0x0062b39e | math_exp_fraction_core |  | library | no |
| 4816 | 0x0062b3e1 | math_x87_integer_parity |  | library | no |
| 4817 | 0x0062b415 | math_pow_special_case_x87_wrapper |  | library | no |
| 4818 | 0x0062b447 | math_pow_special_case_result |  | library | no |
| 4819 | 0x0062b577 | math_double_integer_parity |  | library | no |
| 4820 | 0x0062b5dc | crt_sbh_heap_init |  | library | no |
| 4821 | 0x0062b624 | crt_sbh_find_block |  | library | no |
| 4822 | 0x0062b64f | crt_sbh_free_block |  | library | no |
| 4823 | 0x0062b978 | crt_sbh_alloc_block |  | library | no |
| 4824 | 0x0062bc81 | crt_sbh_alloc_new_region |  | library | no |
| 4825 | 0x0062bd32 | crt_sbh_alloc_new_group |  | library | no |
| 4826 | 0x0062be2d | crt_sbh_resize_block |  | library | no |
| 4827 | 0x0062c123 | crt_old_sbh_new_region |  | library | no |
| 4828 | 0x0062c267 | crt_old_sbh_release_region |  | library | no |
| 4829 | 0x0062c2bd | crt_old_sbh_decommit_pages |  | library | no |
| 4830 | 0x0062c37f | crt_old_sbh_find_block |  | library | no |
| 4831 | 0x0062c3d6 | crt_old_sbh_free_block |  | library | no |
| 4832 | 0x0062c41b | crt_old_sbh_alloc_block |  | library | no |
| 4833 | 0x0062c623 | crt_old_sbh_alloc_from_page |  | library | no |
| 4834 | 0x0062c747 | crt_old_sbh_resize_block |  | library | no |
| 4835 | 0x0062c7f0 | crt_call_new_handler |  | library | no |
| 4836 | 0x0062c80b | crt_get_image_linker_version |  | library | no |
| 4837 | 0x0062c838 | crt_heap_select |  | library | no |
| 4838 | 0x0062c980 | crt_heap_init |  | library | no |
| 4839 | 0x0062c9dd | crt_local_time_to_time_t |  | library | no |
| 4840 | 0x0062ca9f | crt_exception_filter |  | library | no |
| 4841 | 0x0062cbe0 | crt_xcpt_action_lookup |  | library | no |
| 4842 | 0x0062cc23 | crt_get_cmdline_args |  | library | no |
| 4843 | 0x0062cc7b | crt_build_environ |  | library | no |
| 4844 | 0x0062cd34 | crt_setup_argv |  | library | no |
| 4845 | 0x0062cdcd | crt_parse_cmdline |  | library | no |
| 4846 | 0x0062cf81 | crt_get_environment_strings_ansi |  | library | no |
| 4847 | 0x0062d0b3 | crt_init_file_handles |  | library | no |
| 4848 | 0x0062d25e | crt_write_runtime_error_banner |  | library | no |
| 4849 | 0x0062d297 | crt_write_runtime_error_message |  | library | no |
| 4850 | 0x0062d3f0 | _strcmp |  | library | no |
| 4851 | 0x0062d474 | crt_cxx_unhandled_exception_filter |  | library | no |
| 4852 | 0x0062d4ba | crt_cxx_install_unhandled_exception_filter |  | library | no |
| 4853 | 0x0062d4cb | crt_cxx_restore_unhandled_exception_filter |  | library | no |
| 4854 | 0x0062d4d8 | crt_control87 |  | library | no |
| 4855 | 0x0062d50d | crt_controlfp |  | library | no |
| 4856 | 0x0062d523 | crt_fp_control_word_decode |  | library | no |
| 4857 | 0x0062d5b5 | crt_fp_control_word_encode |  | library | no |
| 4858 | 0x0062d63e | crt_ld12_bits_below_are_zero |  | library | no |
| 4859 | 0x0062d687 | crt_ld12_add_one_at_bit |  | library | no |
| 4860 | 0x0062d6dd | crt_ld12_round_at_bit |  | library | no |
| 4861 | 0x0062d769 | crt_ld12_mantissa_copy |  | library | no |
| 4862 | 0x0062d784 | crt_ld12_mantissa_clear |  | library | no |
| 4863 | 0x0062d790 | crt_ld12_mantissa_is_zero |  | library | no |
| 4864 | 0x0062d7ab | crt_ld12_mantissa_shift_right |  | library | no |
| 4865 | 0x0062d838 | crt_ld12_to_ieee |  | library | no |
| 4866 | 0x0062d9a4 | crt_ld12_to_double |  | library | no |
| 4867 | 0x0062d9ba | crt_ld12_to_float |  | library | no |
| 4868 | 0x0062d9d0 | crt_atodbl |  | library | no |
| 4869 | 0x0062d9fd | crt_atoflt |  | library | no |
| 4870 | 0x0062da2a | crt_fptostr |  | library | no |
| 4871 | 0x0062daa1 | crt_fltout |  | library | no |
| 4872 | 0x0062db05 | crt_double_to_ld10 |  | library | no |
| 4873 | 0x0062dbc0 | _memset |  | library | no |
| 4874 | 0x0062dc18 | crt_fp_not_loaded_trap |  | library | no |
| 4875 | 0x0062dc21 | crt_is_readable_pointer |  | library | no |
| 4876 | 0x0062dc3d | crt_is_writable_pointer |  | library | no |
| 4877 | 0x0062dc59 | crt_is_executable_pointer |  | library | no |
| 4878 | 0x0062dc71 | crt_abort |  | library | no |
| 4879 | 0x0062dc88 | math_raise_fp_exception_for_type |  | library | no |
| 4880 | 0x0062dd58 | crt_string_to_ld12 |  | library | no |
| 4881 | 0x0062e229 | crt_getstringtype_ansi |  | library | no |
| 4882 | 0x0062e372 | crt_lseek |  | library | no |
| 4883 | 0x0062e40c | crt_getbuf |  | library | no |
| 4884 | 0x0062e450 | crt_isatty |  | library | no |
| 4885 | 0x0062e476 | crt_initstdio |  | library | no |
| 4886 | 0x0062e51b | crt_endstdio |  | library | no |
| 4887 | 0x0062e52f | crt_wctomb |  | library | no |
| 4888 | 0x0062e5a0 | __aullrem |  | library | no |
| 4889 | 0x0062e615 | crt_alloc_osfhandle_slot |  | library | no |
| 4890 | 0x0062e6aa | crt_set_osfhandle |  | library | no |
| 4891 | 0x0062e721 | crt_free_osfhandle_slot |  | library | no |
| 4892 | 0x0062e79b | crt_get_osfhandle |  | library | no |
| 4893 | 0x0062e7d8 | crt_commit |  | library | no |
| 4894 | 0x0062e82f | crt_sopen |  | library | no |
| 4895 | 0x0062eae8 | crt_mbtowc |  | library | no |
| 4896 | 0x0062ebb0 | crt_ungetc |  | library | no |
| 4897 | 0x0062ec1e | crt_matherr_default |  | library | no |
| 4898 | 0x0062ec30 | math_x87_fdiv_erratum_divide_core |  | library | no |
| 4899 | 0x0062ed47 | math_x87_fdiv_erratum_register_divide_dispatch |  | library | no |
| 4900 | 0x0062f1e6 | math_x87_fdiv_erratum_divide |  | library | no |
| 4901 | 0x0062f1f9 | math_x87_fdiv_erratum_reverse_divide |  | library | no |
| 4902 | 0x0062f20c | math_x87_fdiv_erratum_divide_by_float |  | library | no |
| 4903 | 0x0062f258 | math_x87_fdiv_erratum_divide_by_double |  | library | no |
| 4904 | 0x0062f2a4 | math_x87_fdiv_erratum_divide_by_int16 |  | library | no |
| 4905 | 0x0062f2d8 | math_x87_fdiv_erratum_divide_by_int32 |  | library | no |
| 4906 | 0x0062f30c | math_x87_fdiv_erratum_reverse_divide_by_float |  | library | no |
| 4907 | 0x0062f358 | math_x87_fdiv_erratum_reverse_divide_by_double |  | library | no |
| 4908 | 0x0062f3a4 | math_x87_fdiv_erratum_reverse_divide_by_int16 |  | library | no |
| 4909 | 0x0062f3d8 | math_x87_fdiv_erratum_reverse_divide_by_int32 |  | library | no |
| 4910 | 0x0062f40c | math_x87_fdiv_erratum_fdivp |  | library | no |
| 4911 | 0x0062f421 | math_x87_fdiv_erratum_fdivrp |  | library | no |
| 4912 | 0x0062f436 | math_x87_fdiv_erratum_fprem_core |  | library | no |
| 4913 | 0x0062f63c | math_x87_fdiv_erratum_fprem_scale_denormal |  | library | no |
| 4914 | 0x0062f6ee | math_x87_fdiv_erratum_fprem1_core |  | library | no |
| 4915 | 0x0062f8f4 | math_x87_fdiv_erratum_fprem1_scale_denormal |  | library | no |
| 4916 | 0x0062f9a9 | math_x87_fdiv_erratum_fprem |  | library | no |
| 4917 | 0x0062f9af | math_x87_fdiv_erratum_fprem1 |  | library | no |
| 4918 | 0x0062f9b5 | math_x87_fdiv_erratum_fpatan |  | library | no |
| 4919 | 0x0062f9b8 | math_x87_fdiv_erratum_fptan |  | library | no |
| 4920 | 0x0062f9bb | math_fpclass_double |  | library | no |
| 4921 | 0x0062fa4d | crt_tzset_once |  | library | no |
| 4922 | 0x0062fa62 | crt_tzset |  | library | no |
| 4923 | 0x0062fcc0 | crt_is_in_dst |  | library | no |
| 4924 | 0x0062fe6c | crt_dst_rule_to_yearday |  | library | no |
| 4925 | 0x0062ffac | crt_ismbblead |  | library | no |
| 4926 | 0x0062ffbd | crt_ismbbtype |  | library | no |
| 4927 | 0x0062ffee | crt_setmbcp |  | library | no |
| 4928 | 0x00630187 | crt_resolve_mbcs_codepage |  | library | no |
| 4929 | 0x006301d1 | crt_lcid_for_mbcs_codepage |  | library | no |
| 4930 | 0x00630204 | crt_mbcs_set_single_byte |  | library | no |
| 4931 | 0x0063022d | crt_mbcs_build_case_tables |  | library | no |
| 4932 | 0x006303b2 | crt_mbcs_init_once |  | library | no |
| 4933 | 0x006303ce | crt_message_box |  | library | no |
| 4934 | 0x00630457 | crt_ld12_add_dword_carry |  | library | no |
| 4935 | 0x00630478 | ___add_12 |  | library | no |
| 4936 | 0x006304d6 | crt_ld12_shift_left_1 |  | library | no |
| 4937 | 0x00630504 | crt_ld12_shift_right_1 |  | library | no |
| 4938 | 0x00630531 | crt_ld12_from_decimal_digits |  | library | no |
| 4939 | 0x006305f8 | crt_ld10_to_decimal_digits |  | library | no |
| 4940 | 0x0063088b | crt_raise |  | library | no |
| 4941 | 0x006309b8 | crt_xcpt_action_lookup_by_signal |  | library | no |
| 4942 | 0x006309fd | crt_ld12_multiply |  | library | no |
| 4943 | 0x00630c1d | crt_ld12_multiply_by_power_of_ten |  | library | no |
| 4944 | 0x00630c99 | crt_calloc |  | library | no |
| 4945 | 0x00630d4a | crt_fcloseall |  | library | no |
| 4946 | 0x00630da2 | crt_chsize |  | library | no |
| 4947 | 0x00630ee8 | crt_getenv |  | library | no |
| 4948 | 0x00630f65 | crt_setmode |  | library | no |
| 4949 | 0x00630fdb | __mbsnbicoll |  | library | no |
| 4950 | 0x0063101a | crt_environ_from_wide |  | library | no |
| 4951 | 0x00631088 | crt_comparestring_ansi |  | library | no |
| 4952 | 0x006312ae | crt_comparestring_ansi_except_filter |  | library | no |
| 4953 | 0x00631305 | crt_strnlen |  | library | no |
| 4954 | 0x00631330 | crt_setenv |  | library | no |
| 4955 | 0x006314b7 | crt_environ_find_index |  | library | no |
| 4956 | 0x0063150f | crt_environ_duplicate |  | library | no |
| 4957 | 0x00631576 | crt_mbschr |  | library | no |
| 4958 | 0x006315e9 | crt_strdup |  | library | no |
| 4959 | 0x00631620 | crashreport_map_stream_static_init |  | start-up | no |
| 4960 | 0x00631630 | crashreport_map_stream_static_ctor |  | start-up | no |
| 4961 | 0x00631640 | crashreport_map_stream_register_atexit_dtor |  | start-up | no |
| 4962 | 0x00631650 | crashreport_map_stream_static_dtor |  | start-up | no |
| 4963 | 0x00631670 | crashreport_symbol_compare_by_address |  | game | no |
| 4964 | 0x00631690 | crashreport_find_file_in_tree |  | game | no |
| 4965 | 0x00631870 | crashreport_find_module_for_address |  | game | no |
| 4966 | 0x006318d0 | crashreport_build_report |  | game | no |
| 4967 | 0x00631fa0 | crt_operator_delete_thunk_00631fa0 |  | library | no |
| 4968 | 0x00631fc0 | crashreport_module_load_map_symbols |  | game | no |
| 4969 | 0x00632670 | crashreport_symbol_dtor |  | game | no |
| 4970 | 0x006326a0 | crashreport_module_list_build |  | game | no |
| 4971 | 0x006328d0 | crashreport_module_dtor |  | game | no |
| 4972 | 0x00632980 | crashreport_unhandled_exception_filter |  | game | no |
| 4973 | 0x00632a30 | crashreport_install_handler |  | game | no |
| 4974 | 0x00632a60 | crashreport_module_vector_destroy |  | game | no |
| 4975 | 0x00632aa0 | crashreport_symbol_range_destroy |  | game | no |
| 4976 | 0x00632ad0 | crashreport_symbol_vector_insert_n |  | game | no |
| 4977 | 0x00632e10 | crashreport_module_vector_insert_n |  | game | no |
| 4978 | 0x00633180 | crashreport_symbol_construct_at |  | game | no |
| 4979 | 0x006331f0 | crashreport_module_construct_at |  | game | no |
| 4980 | 0x00633350 | crashreport_symbol_assign |  | game | no |
| 4981 | 0x006333b0 | crashreport_module_assign |  | game | no |
| 4982 | 0x00633560 | crashreport_module_string_vector_assign |  | game | no |
| 4983 | 0x00633770 | crashreport_symbol_vector_assign |  | game | no |
| 4984 | 0x00633a10 | crashreport_symbol_scalar_deleting_dtor |  | game | no |
| 4985 | 0x00633a40 | string_range_copy_assign |  | game | yes |
| 4986 | 0x00633a90 | string_ref_construct_at_cdecl |  | game | yes |
| 4987 | 0x00633ab0 | ifstream_ctor |  | library | no |
| 4988 | 0x00633b36 | ifstream_scalar_deleting_dtor |  | library | no |
| 4989 | 0x00633b61 | ifstream_dtor |  | library | no |
| 4990 | 0x00633b74 | ifstream_open |  | library | no |
| 4991 | 0x00633bb0 | ifstream_close |  | library | no |
| 4992 | 0x00633bdf | ios_ctor |  | library | no |
| 4993 | 0x00633c11 | ios_scalar_deleting_dtor |  | library | no |
| 4994 | 0x00633c2d | ios_dtor |  | library | no |
| 4995 | 0x00633c56 | ios_set_streambuf |  | library | no |
| 4996 | 0x00633c85 | istream_get_line |  | library | no |
| 4997 | 0x00633d3f | filebuf_ctor |  | library | no |
| 4998 | 0x00633d59 | filebuf_scalar_deleting_dtor |  | library | no |
| 4999 | 0x00633d75 | filebuf_dtor |  | library | no |
| 5000 | 0x00633dba | filebuf_close |  | library | no |
| 5001 | 0x00633deb | filebuf_overflow |  | library | no |
| 5002 | 0x00633e5c | streambuf_sputc |  | library | no |
| 5003 | 0x00633e7e | filebuf_underflow |  | library | no |
| 5004 | 0x00633f0e | streambuf_in_avail |  | library | no |
| 5005 | 0x00633f1e | filebuf_seekoff |  | library | no |
| 5006 | 0x00633f62 | filebuf_sync |  | library | no |
| 5007 | 0x0063403a | filebuf_setbuf |  | library | no |
| 5008 | 0x00634079 | istream_scalar_deleting_dtor |  | library | no |
| 5009 | 0x006340a4 | istream_ctor |  | library | no |
| 5010 | 0x0063411a | istream_dtor |  | library | no |
| 5011 | 0x00634129 | istream_ipfx |  | library | no |
| 5012 | 0x006341ab | streambuf_sputbackc |  | library | no |
| 5013 | 0x006341d0 | istream_eatwhite |  | library | no |
| 5014 | 0x00634211 | filebuf_open |  | library | no |
| 5015 | 0x0063435a | streambuf_snextc |  | library | no |
| 5016 | 0x006343a6 | streambuf_stossc |  | library | no |
| 5017 | 0x006343df | streambuf_sgetc |  | library | no |
| 5018 | 0x00634404 | streambuf_ctor |  | library | no |
| 5019 | 0x00634431 | streambuf_scalar_deleting_dtor |  | library | no |
| 5020 | 0x0063444d | streambuf_dtor |  | library | no |
| 5021 | 0x00634471 | streambuf_setbuf |  | library | no |
| 5022 | 0x006344a5 | streambuf_xsputn |  | library | no |
| 5023 | 0x006344fb | streambuf_xsgetn |  | library | no |
| 5024 | 0x00634592 | streambuf_sync |  | library | no |
| 5025 | 0x006345a9 | streambuf_allocate |  | library | no |
| 5026 | 0x006345c7 | streambuf_doallocate |  | library | no |
| 5027 | 0x006345f4 | streambuf_setb |  | library | no |
| 5028 | 0x00634624 | streambuf_seekoff |  | library | no |
| 5029 | 0x0063462a | streambuf_seekpos |  | library | no |
| 5030 | 0x0063463c | streambuf_pbackfail |  | library | no |
| 5031 | 0x00634698 | ostream_flush |  | library | no |
| 5032 | 0x006346c0 | RtlUnwind |  | jump stub | no |
| 5033 | 0x006346c6 | Module32Next |  | jump stub | no |
| 5034 | 0x006346cc | Module32First |  | jump stub | no |
| 5035 | 0x006346d2 | CreateToolhelp32Snapshot |  | jump stub | no |
| 5036 | 0x006346e0 | crt_stricmp |  | library | no |
| 5037 | 0x00634770 | crt_strnicmp |  | library | no |
| 5038 | 0x0063481d | crt_itoa |  | library | no |
| 5039 | 0x0063484a | crt_xtoa |  | library | no |
| 5040 | 0x006348a6 | crt_spawnlp |  | library | no |
| 5041 | 0x006348be | crt_chdir |  | library | no |
| 5042 | 0x00634944 | crt_spawnvpe |  | library | no |
| 5043 | 0x00634a8d | crt_spawnve |  | library | no |
| 5044 | 0x00634ade | crt_mbctoupper |  | library | no |
| 5045 | 0x00634b59 | crt_access |  | library | no |
| 5046 | 0x00634b9d | crt_mbsrchr |  | library | no |
| 5047 | 0x00634bfd | crt_dospawn |  | library | no |
| 5048 | 0x00634ddc | crt_cenvarg |  | library | no |
| 5049 | 0x006ff05e | safedisc_stub_entry |  | SafeDisc | no |
| 5050 | 0x006ff119 | safedisc_jmp_oep |  | SafeDisc | no |
| 5051 | 0x006ff120 | safedisc_run |  | SafeDisc | no |
| 5052 | 0x006ff430 | safedisc_resolve_kernel32_imports |  | SafeDisc | no |
| 5053 | 0x006ff8c0 | safedisc_resolve_user32_imports |  | SafeDisc | no |
| 5054 | 0x006ff900 | safedisc_extract_under_mutex |  | SafeDisc | no |
| 5055 | 0x006ff9d0 | safedisc_get_proc_address |  | SafeDisc | no |
| 5056 | 0x006ffa20 | safedisc_restore_import_directory |  | SafeDisc | no |
| 5057 | 0x006ffa70 | safedisc_load_extracted_dll |  | SafeDisc | no |
| 5058 | 0x006ffad0 | safedisc_load_library_from_dir |  | SafeDisc | no |
| 5059 | 0x006ffc20 | safedisc_pe_get_headers |  | SafeDisc | no |
| 5060 | 0x006ffc40 | safedisc_pe_drop_last_section |  | SafeDisc | no |
| 5061 | 0x006ffc90 | safedisc_pe_section_for_rva |  | SafeDisc | no |
| 5062 | 0x006ffce0 | safedisc_pe_get_section_count |  | SafeDisc | no |
| 5063 | 0x006ffd10 | safedisc_pe_set_section_count |  | SafeDisc | no |
| 5064 | 0x006ffd40 | safedisc_pe_section_lookup |  | SafeDisc | no |
| 5065 | 0x006ffd80 | safedisc_pe_headers_size_paged |  | SafeDisc | no |
| 5066 | 0x006ffdd0 | safedisc_extract_payload |  | SafeDisc | no |
| 5067 | 0x006fff20 | safedisc_make_temp_dir |  | SafeDisc | no |
| 5068 | 0x006ffff0 | safedisc_make_unique_subdir |  | SafeDisc | no |
| 5069 | 0x007001c0 | safedisc_path_append |  | SafeDisc | no |
| 5070 | 0x00700230 | safedisc_make_dir_tree |  | SafeDisc | no |
| 5071 | 0x00700490 | safedisc_extract_archive |  | SafeDisc | no |
| 5072 | 0x007008c0 | safedisc_extract_one_file |  | SafeDisc | no |
| 5073 | 0x00700a90 | safedisc_decrypt_stream_to_file |  | SafeDisc | no |
| 5074 | 0x00700c00 | safedisc_rollback_extraction |  | SafeDisc | no |
| 5075 | 0x00700e90 | safedisc_create_lock_file |  | SafeDisc | no |
| 5076 | 0x00701030 | safedisc_launch_loader_process |  | SafeDisc | no |
| 5077 | 0x00701370 | safedisc_string_at |  | SafeDisc | no |
| 5078 | 0x00701670 | safedisc_string_decode |  | SafeDisc | no |
| 5079 | 0x007016c0 | safedisc_string_decode_alloc |  | SafeDisc | no |
| 5080 | 0x00701710 | safedisc_report_getprocaddress_error |  | SafeDisc | no |
| 5081 | 0x00701780 | safedisc_report_createfile_error |  | SafeDisc | no |
| 5082 | 0x00701800 | safedisc_report_readfile_error |  | SafeDisc | no |
| 5083 | 0x00701870 | safedisc_report_writefile_error |  | SafeDisc | no |
| 5084 | 0x007018d0 | safedisc_report_loadlibrary_error |  | SafeDisc | no |
| 5085 | 0x00701950 | safedisc_report_globalalloc_error |  | SafeDisc | no |
| 5086 | 0x007019b0 | safedisc_report_createdirectory_error |  | SafeDisc | no |
| 5087 | 0x00701a30 | safedisc_report_createprocess_error |  | SafeDisc | no |
| 5088 | 0x00701ab0 | safedisc_report_getfilesize_error |  | SafeDisc | no |
| 5089 | 0x00701b20 | safedisc_report_createmutex_error |  | SafeDisc | no |
| 5090 | 0x00701b90 | safedisc_format_error_prefix |  | SafeDisc | no |
| 5091 | 0x00701c40 | safedisc_show_error_box |  | SafeDisc | no |
| 5092 | 0x00701dc0 | safedisc_stub_ret0 |  | SafeDisc | no |
| 5093 | 0x00701dd0 | safedisc_message_box |  | SafeDisc | no |
| 5094 | 0x00701df0 | safedisc_itoa |  | SafeDisc | no |
| 5095 | 0x00701e30 | safedisc_xtoa |  | SafeDisc | no |
| 5096 | 0x00701ea0 | safedisc_mbsrchr |  | SafeDisc | no |
| 5097 | 0x00701ee0 | safedisc_mbschr |  | SafeDisc | no |
| 5098 | 0x00701f20 | safedisc_mbslen |  | SafeDisc | no |
