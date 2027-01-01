# `C_mission` — the mission singleton

**Created** 2026-09-03 00:36 +0200 · **Modified** 2027-01-01 00:04 +0100

The object every `g_act_mission` dereference in the decomp lands on: one file-scope object of
`Main.cpp` at **`0x006f9440`** that owns the open scene, the `C_game`, the scene's actor and script
lists, the quality settings and the caches that carry actors over a restart of the game. Its own
translation unit `Mission.cpp` also hosts the scene-file reader, a stack-local frame-name map and
several other classes' code (§3d, §6).

| | |
|---|---|
| PC prefix | `mission_` (`mission_settings_` for the settings accessors) |
| PC kind (`+0x10`) | - |
| PC vtable | - |
| PC base class | - |
| PC instance size | `0xdc`: the last vector ends at `+0xdc`, and `g_i3d_driver` begins at `+0xe0` (`0x006f9520`) |
| PC constructor | `mission_ctor` @ `0x005fe5b0`, reached by `mission_static_ctor`'s tail jump |
| PC translation unit | `[0x005fe4f0, 0x006083c0)`, `Mission.cpp`: 96 starts, all named, between its opening guards `0x005fe4f0` / `0x005fe520` and its closing pair at `0x00608390`; the static quartet sits in `Main.cpp` and seven header inlines in the `C_program` unit's tail (§3b) |
| PS2 class | `C_mission` (tag `9C_mission`), 68 methods: 35 placed in §3, 33 PS2-only (§8) |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

```c
typedef struct C_mission {                                // 0xdc bytes @ 0x006f9440
    /* +0x00 */ uint32_t scene_identity[2];               // [H] chunk 0xAFFF of the scene file
    /* +0x08 */ int32_t  next_actor_guid;                 // [H] the actor net-GUID counter
    /* +0x0c */ uint8_t  is_open;                         // [H] a mission is open
    /* +0x10 */ I3D_scene *scene;                         // [H] the LS3D scene
    /* +0x14 */ std::vector<S_anim_model> anim_models;    // [H] the animatable models (§1b)
    /* +0x24 */ C_game  *game;                            // [H] the C_game singleton
    /* +0x28 */ C_tshift *uv_scroll;                      // [H] the UV-scroll animator
    /* +0x2c */ C_web_path *web_path;                     // [H] the navigation graph
    /* +0x30 */ C_roads *roads;                           // [H] the road network
    /* +0x34 */ std::vector<C_actor *> actors;            // [H] every actor of the scene
    /* +0x44 */ std::vector<C_actor *> transient_actors;  // [H] the actors game_done destroys
    /* +0x54 */ std::vector<C_program *> global_programs; // [H] the global scripts
    /* +0x64 */ void    *camera_sector;                   // [H] the sector the camera is in
    /* +0x68 */ char    *mission_name;                    // [H] operator new[]-owned
    /* +0x6c */ C_particle_manager *particle_manager;     // [H] the particle manager
    /* +0x70 */ int32_t  next_mission_number;             // [H] the pending mission number
    /* +0x74 */ int32_t  mission_number;                  // [H] the current mission number
    /* +0x78 */ int32_t  frame_skip_count;                // [H] frames left without a present
    /* +0x7c */ uint8_t  restore_sound_volume;            // [H] 1 = set the effects volume again when `frame_skip_count` has run out
    /* +0x80 */ std::vector<S_t_transparent> fade_ins;    // [H] the pending fade-ins (§1c)
    /* +0x90 */ S_mission_settings settings;              // [H] the quality settings (§1a)
    /* +0xac */ std::vector<S_frame_actor_buffer> carried_frames;     // [H] §1d
    /* +0xbc */ std::vector<C_actor *> carried_active_actors;         // [H] parked live actors
    /* +0xcc */ std::vector<S_actor_sound_buffer> carried_actor_sounds; // [H] §1e
} C_mission;
```

Every `std::vector` is the MSVC `{alloc byte, begin, end, cap}` quadruple; `mission_ctor` writes the
allocator byte at the first offset and zeroes the three pointers, and `mission_dtor` frees them in
descending offset order.

**`scene_identity[2]` — why two.** `mission_open_bin` copies the 8-byte payload of the scene
file's chunk `0xAFFF` into `+0x00..+0x07` as one block, and the network code compares the two
dwords with a peer's pair (`race_net_load_sync`, `net_session_post_scene_done`,
`net_deactivate_actors_of_peer`, `net_session_handle_event_msg`, `net_session_remove_peer`); two
peers are in the same scene when both dwords match. The entries carry no separate meaning.

**`camera_sector`.** `game_tick` copies `I3D_scene+0x13c`, the scene's current sector, into
`+0x64` every frame; `pedestrian_tick` compares a frame's own sector (`I3D_frame+0x13c`) with it,
the "same sector as the camera" test of `structs/i3d_frame.md` §2, and `human_hit` compares it
with the sector it stored on its previous call.

### 1a. `S_mission_settings` — the quality settings, 0x1c bytes at `+0x90`

```c
typedef struct S_mission_settings {     // at C_mission+0x90
    /* +0x00 */ float details_scale;     // [H] clamped 0.4 .. 2.0
    /* +0x04 */ float draw_distance_scale; // [H] clamped 0.3 .. 1.0
    /* +0x08 */ float view_distance;     // [H] world units, default 250.0
    /* +0x0c */ int32_t effects_quality; // [H] 0..2, the level of the optional effects and of the weather
    /* +0x10 */ int32_t sounds_quality;  // [H] 0..2
    /* +0x14 */ int32_t shadow_quality;  // [H] the table value 0, 1, 3, 6, 9 or 15; the setter takes its index
    /* +0x18 */ int32_t particles_quality; // [H] 0..2, the level of the particle effects
} S_mission_settings;
```

The block has its own accessor family, and the family's receiver is byte-proven: an ECX-tracking
census of every callsite of the seven accessors finds **38 callsites, 0 unsafe**, and every
receiver is `C_mission + 0x90` (`mov ecx,[0x65115c]; add ecx,0x90`, or `lea ecx,[reg+0x90]` where
`reg` holds the mission pointer).

Two of the six quality values were decoded independently of the accessors and agree: `+0x9c`
(`effects_quality`) scales the weather particle count by `/0x14`, `>>3`, or unscaled, and at `+0xa8`
(`particles_quality`) broken hydrants spray only at level 2 or above; both have other users (§2a). Both are
confirmed in game: hydrants spray only at level 2, and at level 0 the weather shows a twentieth of
its particles. The block is mirrored into `g_ls3d_setup + 0x27 … +0x3b` on the way out to the
registry and restored from it on the way in (`structs/app_bootstrap.md`).

`shadow_quality` holds the number of the table, not the index: the setter stores `{0, 1, 3, 6, 9,
15}[index]` (`0x00605191`), and the getter looks the number up again and returns the index, or 2 for a
number that is not in the table. `game_init` (`0x005dde84`) and `game_tick` (`0x005e1858`) take that
index as the number of shadows. The mirror in `g_ls3d_setup` holds the index too.

### 1b. `S_anim_model` — one animatable model, 8 bytes

```c
typedef struct S_anim_model {
    /* +0x00 */ I3D_model *model;        // [H] the registered model
    /* +0x04 */ uint8_t    per_game;     // [H] registered for the lifetime of the game
} S_anim_model;
```

### 1c. `S_t_transparent` — one pending fade-in, 8 bytes

```c
typedef struct S_t_transparent {
    /* +0x00 */ I3D_object *object;      // [H] the object being faded in, referenced
    /* +0x04 */ int16_t      elapsed_ms; // [H] time since the fade started
    /* +0x06 */ int16_t      duration_ms; // [H] the length of the fade, at least 83 ms
} S_t_transparent;
```

### 1d. `S_frame_actor_buffer` — one parked actor or model, 0x10 bytes

```c
typedef struct S_frame_actor_buffer {
    /* +0x00 */ C_actor   *actor;        // [H] the parked actor, null for a bare model
    /* +0x04 */ I3D_frame *frame;        // [H] the actor's frame, or the bare model
    /* +0x08 */ char      *name;         // [H] the model file's basename, heap copy
    /* +0x0c */ uint8_t    owns_frame;   // [H] the row holds a reference on the frame of its actor
} S_frame_actor_buffer;
```

### 1e. `S_actor_sound_buffer` — one parked actor sound, 0xc bytes

```c
typedef struct S_actor_sound_buffer {
    /* +0x00 */ C_actor   *actor;        // [H] the owning actor
    /* +0x04 */ int32_t    sound_id;     // [H] the caller's key for the sound
    /* +0x08 */ I3D_sound *sound;        // [H] the parked sound, released on clear
} S_actor_sound_buffer;
```

### 1f. `C_frame_map` — the frame-name map of `mission_open_bin`, 0x10 bytes

The stack-local `std::map<C_string, I3D_frame *>` that `mission_open_bin` fills while it reads the scene
file and destroys before it returns (§8e); the `frame_map_*` family (§3d) is its red-black tree.

```c
typedef struct C_frame_map {
    /* +0x00 */ uint8_t           alloc;        // [H] the empty allocator object
    /* +0x01 */ uint8_t           key_compare;  // [H] the empty comparator object
    /* +0x04 */ S_frame_map_node *head;         // [H] head node: parent = root, left / right = ends
    /* +0x08 */ uint8_t           multi;        // [H] 0: unique keys
    /* +0x0c */ uint32_t          size;         // [H] the element count
} C_frame_map;
```

### 1g. `S_frame_map_pair` — one key and its frame, 8 bytes

```c
typedef struct S_frame_map_pair {
    /* +0x00 */ C_string   key;              // [H] the frame name
    /* +0x04 */ I3D_frame *frame;            // [H] the scene frame of that name
} S_frame_map_pair;
```

### 1h. `S_frame_map_node` — one tree node, 0x18 bytes

All empty links point at the one shared sentinel node `g_frame_map_nil`; `g_frame_map_nil_refcount`
counts the living maps, and the last one frees the node. `E_map_node_color` is `MAP_NODE_RED` 0 and
`MAP_NODE_BLACK` 1: a new node is red, the root ends black, the head node is red, the nil node black.

```c
typedef struct S_frame_map_node {
    /* +0x00 */ S_frame_map_node *left;      // [H] left child
    /* +0x04 */ S_frame_map_node *parent;    // [H] parent; the head node holds the root here
    /* +0x08 */ S_frame_map_node *right;     // [H] right child
    /* +0x0c */ S_frame_map_pair  value;     // [H] key and frame
    /* +0x14 */ E_map_node_color  color;     // [H] red or black
} S_frame_map_node;
```

### 1i. `S_frame_map_insert_result` — what `frame_map_insert` returns, 8 bytes

```c
typedef struct S_frame_map_insert_result {
    /* +0x00 */ S_frame_map_node *position;  // [H] the node of the key, new or existing
    /* +0x04 */ uint8_t           inserted;  // [H] 1 when the key was new
} S_frame_map_insert_result;
```

### 1j. `S_frame_sector_name` — one deferred frame link, 8 bytes

`mission_open_bin` queues a frame with a heap copy of the name of the frame it belongs under and resolves
the name through the frame map once the whole file is read (§6b). The first list links lights (frame type 2)
and sounds (type 4) into a sector (type 5) with `add_light` / `add_sound`; the second links sounds into an area
(type 0xe) with its `add_sound`. Every name is freed after its lookup; a name that is still unknown is dropped.

```c
typedef struct S_frame_sector_name {                // 8 bytes
    /* +0x00 */ I3D_frame *frame;              // [H] the light or sound frame to link
    /* +0x04 */ char      *sector_name;        // [H] heap copy of the target frame's name
} S_frame_sector_name;
```

## 2. Field evidence

Measured by a census of every `this+N` access in the `mission_*` functions, a census of every
`g_act_mission + N` access across the decomp (attributed by containing function), and body reads
of `mission_ctor`, `mission_dtor`, the carry-cache functions and the `+0x64` / `+0x78` users. The
heavily used pointer fields carry a count; the functions are listed by the census.

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | scene_identity | H | `mission_ctor` (0), `mission_open_bin` (chunk `0xAFFF`) | `race_net_load_sync`, `net_session_post_scene_done`, `net_deactivate_actors_of_peer`, `net_session_handle_event_msg`, `net_session_remove_peer` | §6 |
| +0x08 | next_actor_guid | H | `mission_open` (0, before the teardown), `actor_init` (pre-increment) | `actor_init` | stamps `C_actor+0x18` (`structs/actor.md` §7) |
| +0x0c | is_open | H | `mission_ctor` (0), `mission_open` (1), `mission_close` (0) | `mission_close` | `mission_close` does nothing while it is clear |
| +0x10 | scene | H | `mission_ctor` (0), `mission_init`, `mission_uninit` | `mission_init`, `mission_uninit`, `mission_open`, `mission_open_bin`, `mission_close`, `mission_tick`, `mission_update_settings`, `mission_restore_settings`, `folded_get_dword_0x10` (31 callsites), and 165 other functions, `player_ai_walk`, `player_ai`, `player_ai_car_fire`, `player_ai_drive`, `player_start_car_break_in`, `speech_apply_recorder_key`, `speech_channel_speak_line`, `speech_morph_frame_list_add`, `human_drop_out_items`, `human_shooting`, `using_object_save_game_load`, `program_save_game_load`, `folded_track_apply_rigid_pose_at_clock`, `particle_create`, `particle_manager_create_particle_from_type`, `particle_manager_create_static_particle`, `particle_manager_load_static_particles`, `cache_base_block_prepare_scene`, `cache_base_block_prepare_scene_cb`, `cache_base_block_tick`, `cache_base_block_activate_block`, `game_tick_car_sound_manager`, `game_item_blur_tick`, `mission_get_scene_bounds`, `engine_init`, `engine_new_mission`, `engine_game_loop`, `game_done`, `game_init`, `game_tick`, `game_new_shoot`, `game_tick_shoot`, `game_new_grenade`, `game_play_3d_sound_by_name`, `game_load_traffic_signals`, `game_load_city_music_areas`, `game_load_differences`, `game_clear_differences`, `game_create_track_effect`, `game_create_track_effect_with_up`, `game_lightness_tick`, `game_add_shoot_light`, `game_use_light_cache_system`, `game_recompute_light_cache`, `game_load_road_blocks`, `game_load_taxi_points`, `game_load_telephones`, `game_pause_all_sounds`, `game_scratch_add`, `game_scratch_get_free_idx`, `game_load_scream_areas`, `game_tick_scream_areas`, `game_apply_weather_detail_level`, `game_add_hydrant`, `game_set_camera_rot_repair`, `opponent_game_init`, `race_game_loop`, `airplane_create_sounds`, `airplane_destroy_sounds`, `bottle_update`, `door_set_state`, `door_game_init`, `bridge_game_init`, `cartridge_ai_tick`, `dog_spawn_severed_head`, `dog_update`, `dog_frame_notify_callback`, `dropout_init`, `grenade_ai_tick`, `spike_strip_activate`, `pumper_game_init`, `pumper_game_done`, `pumper_ai`, `seagull_flock_game_init`, `railway_switch_game_init`, `wagon_update`, `wagon_game_init` | `structs/i3d_frame.md` §1a |
| +0x14 | anim_models | H | `mission_ctor`, `mission_add_anim_model`, `mission_del_anim_model`, `mission_clear_game_anim_models`, `mission_close`, `mission_open_bin` (by address: `std_vector8_push_back` appends), `mission_dtor` | the same, `mission_tick` | §5a |
| +0x24 | game | H | `mission_init` (`game_ctor`), `mission_uninit` | `mission_get_game` (328 callsites), `mission_init`, `mission_uninit`, `mission_open`, `mission_close`, `mission_tick`, and 255 other functions, `human_new_scream`, `game_enum_traffic_signal_frames`, `entity_load_action_man`, `entity_load_sensors`, `pedestrian_manager_save_game_load`, `program_find_actor_later`, `pumper_save_game_load`, `pursuit_event_save_game_load`, `wagon_save_game_load`, `ai_blob_log_add_blob`, `player_save_game_load`, `player_ai_walk`, `player_ai`, `player_ai_car_fire`, `player_ai_drive`, `player_hit`, `player_update_controls`, `player_add_shot_accuracy_penalty`, `player_do_action_button_in_car`, `player_do_action_button_on_foot`, `player_indicator_set_aimed`, `player_lock_controls`, `player_set_sniper_mode`, `player_start_car_break_in`, `using_object_clear_objects`, `using_object_del_object`, `human_drop_out_items`, `human_shooting`, `using_object_save_game_load`, `program_set_event`, `sound_arena_emit_sound`, `mission_update_settings`, `mission_global_program_run`, `engine_new_mission`, `engine_game_loop`, `engine_main`, `game_create_easter_egg_detectors`, `game_cheat_check`, `game_new_explosion`, `game_new_fire`, `game_new_grenade`, `game_character_stack_pop`, `game_box_repose_dest_player`, `game_box_move_to_dest`, `game_lightness_tick`, `game_destroy_control_signal`, `racing_set_race_camera_index`, `racing_game_init`, `opponent_game_done`, `opponent_game_init`, `opponent_do_recover`, `racing_activate_racers`, `racing_tick`, `racing_spawn_winners_scene`, `racing_release_winners_scene`, `race_winners_replay_begin`, `race_winners_replay_end`, `race_game_loop`, `airplane_update`, `airplane_hit`, `door_hit`, `door_set_state`, `door_game_init`, `door_game_done`, `door_enable_using_object`, `door_save_game_load`, `cartridge_ai_tick`, `detector_program_process`, `dog_game_init`, `dog_spawn_severed_head`, `dog_hit`, `dog_death`, `dog_follow_path`, `dog_enter_state`, `dog_update`, `dog_is_segment_blocked`, `dog_place_bloody_paw_print`, `dog_acquire_player_target`, `dog_save_game_load`, `drop_in_weapon_on_act_state_changed`, `drop_in_weapon_game_init`, `dropout_on_act_state_changed`, `grenade_ai_tick`, `grenade_apply_net_event_msg`, `pumper_on_collision`, `pumper_hit`, `pumper_choose_next_action`, `pumper_start_refuel`, `pumper_end_pump_fuel`, `seagull_flock_ai`, `smoke_trail_ai_tick`, `railway_switch_game_init`, `railway_switch_game_done` | `structs/game.md` |
| +0x28 | uv_scroll | H | `mission_ctor` (0), `mission_init`, `mission_uninit` | `mission_get_uv_scroll`, `mission_init`, `mission_uninit`, `mission_close`, `mission_tick` | `structs/uv_scroll.md` |
| +0x2c | web_path | H | `mission_init`, `mission_uninit` | `mission_init`, `mission_uninit`, `mission_close`, and 77 other functions, `mission_open_bin`, `mission_open`, `game_init`, `racing_game_init`, `circuit_load_gates_from_scene`, `circuit_load_path`, `circuit_determine_race_cams`, `airplane_start_ground_run`, `airplane_save_game_save`, `airplane_save_game_load`, `airplane_pick_next_web_node`, `airplane_fly_along_route`, `dog_game_init`, `dog_follow_path`, `dog_enter_state`, `dog_choose_next_web_node`, `dog_is_segment_blocked`, `dog_return_to_patrol`, `dog_replan_path`, `dog_save_game_save`, `dog_save_game_load`, `pumper_game_init`, `pumper_ai`, `pumper_advance_to_next_node`, `pumper_save_game_save`, `pumper_save_game_load`, `seagull_flock_game_init`, `railway_switch_game_init`, `railway_switch_game_done`, `railway_switch_ai`, `railway_switch_get_web_nodes`, `railway_switch_save_game_load`, `wagon_extend_back_node_path`, `wagon_build_forward_node_path`, `wagon_node_is_stop_point`, `wagon_distance_to_next_stop`, `wagon_find_point_on_back_path`, `wagon_ai`, `wagon_get_target_node_id` | `structs/web_path.md` |
| +0x30 | roads | H | `mission_init`, `mission_uninit` | `mission_init`, `mission_uninit`, `mission_close`, and 19 other functions, `mission_open_bin`, `mission_open`, `game_collect_road_block_node` | `structs/roads.md` |
| +0x34 | actors | H | `mission_ctor`, `mission_dtor`, `mission_add_actor`, `mission_unload_actor`, `mission_del_actor`, `mission_del_actors`, `mission_del_not_me_actors` | the same, `mission_is_persistent_actor`, `mission_find_actor_by_name`, `mission_get_actor_list`, and 13 other functions ¹, `recorder_load_replay_file`, `engine_new_mission` | dwords |
| +0x44 | transient_actors | H | `mission_ctor`, `mission_dtor`, `mission_add_actor`, `mission_unload_actor`, `mission_del_actor`, `mission_del_actors`, `mission_del_not_me_actors` | `mission_add_actor`, `mission_unload_actor`, `mission_del_actor`, `mission_del_not_me_actors`, `mission_is_persistent_actor` | §5a |
| +0x54 | global_programs | H | `mission_ctor`, `mission_dtor`, `mission_open_bin` (chunk `0xAE50`) | `mission_global_program_game_init`, `mission_global_program_game_done`, `mission_global_program_run`, `mission_close` | `C_program *` |
| +0x64 | camera_sector | H | `game_tick` | `human_hit`, `pedestrian_tick` | §1 |
| +0x68 | mission_name | H | `mission_ctor` (0), `mission_open`, `mission_uninit` | `mission_open`, `mission_uninit`, `check_seg_clusters_load`, `gui_load_progress_ctor`, `loadsave_savegame_load`, `loadsave_savegame_save`, `particle_manager_load_static_particles`, `random_morph_mission_start` | - |
| +0x6c | particle_manager | H | `mission_init`, `mission_uninit` | `mission_get_particle_manager`, `mission_init`, `mission_uninit`, `net_session_handle_event_msg`, and 33 other functions that read the field directly, among them `human_hit`, `human_ai`, `game_tick`, `game_init`, `game_done`, `pumper_update`, `fire_init`, `game_new_shoot`, `game_tick_shoot`, `game_new_explosion`, `game_new_small_fires`, `game_particle_destroy_all`, `game_add_hydrant`, `game_del_all_hydrants`, `airplane_update_engine_particles`, `airplane_on_act_state_changed`, `airplane_game_done`, `grenade_ai_tick`, `pumper_game_done`, `pumper_start_refuel`, `pumper_notify_callback`, `pumper_panic`, `pumper_save_game_load` | not `C_game+0x6c` (`structs/particle.md` §4) |
| +0x70 | next_mission_number | H | `mission_set_next_mission_number`, `engine_main`, `engine_game_loop`, `game_save_game_load_before`, `loadsave_freeride_setup_after`, `race_run`, `mission_commit_next_mission_number` | `mission_commit_next_mission_number`, `game_save_game_load_before`, `loadsave_freeride_setup_after`, `race_run` | §5d |
| +0x74 | mission_number | H | `mission_commit_next_mission_number`, `engine_main`, `engine_game_loop`, `race_run`, `loadsave_freeride_setup_after`, `game_save_game_load_before` | `mission_get_mission_number`, `game_save_game_save` | §5d |
| +0x78 | frame_skip_count | H | §5d, `mission_set_frame_skip_count`, `mission_open`, `engine_game_loop`, `race_winners_replay_begin`, `race_winners_replay_end`, `race_game_loop` | `engine_game_loop`, `race_game_loop`, `race_game_loop_net`, `mission_get_frame_skip_count`, `mission_tick`, `human_do_change_weapon`, `human_do_holster`, `race_winners_replay_begin`, `race_winners_replay_end`, `recorder_stop`, `recorder_end_sequence_and_restore_scene` | §5d |
| +0x7c | restore_sound_volume | H | `mission_open` (1), `game_init` (1), `mission_tick` (0) | `mission_tick` | §5d |
| +0x80 | fade_ins | H | `mission_ctor`, `mission_dtor`, `mission_init`, `mission_fade_in_object`, `mission_finish_object_fade_ins`, `mission_tick`, `mission_close` | the same | §5b |
| +0x90 | settings | H | `mission_ctor` (the defaults), the setters of §3c, `mission_open_bin` (`view_distance`) | §2a, `human_shooting`, `mission_update_settings`, `mission_restore_settings`, `engine_main`, `game_init`, `game_tick`, `game_new_shoot`, `game_tick_shoot`, `game_new_explosion`, `game_new_small_fires`, `game_new_fire`, `game_new_cartridge`, `game_apply_weather_detail_level`, `game_add_hydrant`, `airplane_hit`, `door_set_state`, `dog_hit`, `dog_enter_state`, `dog_update`, `dog_frame_notify_callback`, `grenade_ai_tick` | §1a |
| +0xac | carried_frames | H | `mission_ctor`, `mission_dtor`, `mission_actor_cache_store`, `mission_model_cache_store`, `mission_actor_cache_take`, `mission_model_cache_take`, `mission_carry_caches_clear` | the same | §5c |
| +0xbc | carried_active_actors | H | `mission_ctor`, `mission_dtor`, `mission_active_actor_store`, `mission_active_actor_drop`, `mission_active_actor_take`, `mission_carry_caches_clear` | the same | §5c |
| +0xcc | carried_actor_sounds | H | `mission_ctor`, `mission_dtor`, `mission_actor_sound_cache_store`, `mission_actor_sound_cache_take`, `mission_carry_caches_clear` | the same | §5c |

¹ `event_msg_actor_guid_table_serialize`, `game_done`, `game_init`, `game_tick`,
`game_update_controls`, `human_track_apply_pose_at_time`, `net_session_build_actor_guid_table`,
`player_do_action_button_in_car`, `police_manager_apply_state`, `pumper_script_can_pump`,
`pursuit_event_init`, `railway_game_init`, `traffic_car_game_init`; `loadsave_savegame_load`
takes the vector's address.

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | details_scale | H | `mission_ctor` (1.0), `mission_settings_set_details_scale` | `mission_update_settings`, `engine_main`, `gui_options_audio_video_ctor` | - |
| +0x04 | draw_distance_scale | H | `mission_ctor` (1.0), `mission_settings_set_draw_distance_scale` | `mission_update_settings`, `engine_main`, `gui_options_audio_video_ctor` | - |
| +0x08 | view_distance | H | `mission_open_bin` (250.0, then scene chunk `0x3011`) | `mission_update_settings`, `mission_restore_settings` | handed to the active camera with `0.05f`; no accessor |
| +0x0c | effects_quality | H | `mission_ctor` (2), `mission_settings_set_effects_quality` | 25 functions, among them `game_apply_weather_detail_level`, `game_tick`, `car_update`, `human_update`, `human_shooting`, `engine_main`, `game_tick_shoot`, `game_new_explosion`, `game_new_cartridge`, `airplane_hit`, `dog_hit`, `dog_enter_state`, `dog_update`, `dog_frame_notify_callback` | weather detail |
| +0x10 | sounds_quality | H | `mission_ctor` (2), `mission_settings_set_sounds_quality` | 14 functions, among them `game_new_explosion`, `game_new_fire`, `grenade_ai_tick`, `door_set_state`, `engine_main`, `game_new_shoot` | - |
| +0x14 | shadow_quality | H | `mission_ctor` (3), `mission_settings_set_shadow_quality` | `mission_settings_get_shadow_quality_idx` (called by `game_init`, `game_tick`, `engine_main` and the options screen) | the table value, not the index (§1a) |
| +0x18 | particles_quality | H | `mission_ctor` (2), `mission_settings_set_particles_quality` | `folded_get_dword_0x18`, and 19 functions, among them `game_add_hydrant`, `game_new_small_fires`, `crash_obj_ai`, `human_hit`, `engine_main`, `game_new_shoot`, `game_tick_shoot`, `grenade_ai_tick` | hydrant detail |

The setters are called by `gui_options_audio_video_tick` and `engine_main`.

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | model | H | `mission_add_anim_model`, `mission_open_bin` | `mission_del_anim_model`, `mission_clear_game_anim_models`, `mission_tick`, `mission_close` | - |
| +0x04 | per_game | H | `mission_add_anim_model`, `mission_open_bin` | `mission_clear_game_anim_models` | §5a |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | object | H | `mission_fade_in_object` | `mission_tick`, `mission_finish_object_fade_ins`, `mission_close` | released when the fade ends |
| +0x04 | elapsed_ms | H | `mission_fade_in_object` (0), `mission_tick` | `mission_tick` | - |
| +0x06 | duration_ms | H | `mission_fade_in_object`, `mission_tick` | `mission_tick` | a signed compare with `0x53` (`0x00604cfa`) refuses a duration below 83 ms |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor | H | `mission_actor_cache_store`, `mission_model_cache_store` (0) | `mission_actor_cache_take`, `mission_model_cache_take`, `mission_carry_caches_clear`, `mission_actor_cache_store` (duplicate test) | - |
| +0x04 | frame | H | `mission_actor_cache_store` (`C_actor+0x68`), `mission_model_cache_store` | `mission_model_cache_take` (returned), `mission_carry_caches_clear` (released) | - |
| +0x08 | name | H | `mission_actor_cache_store`, `mission_model_cache_store` | `mission_actor_cache_take`, `mission_model_cache_take` (`_stricmp` key), `mission_carry_caches_clear` | split out of `I3D_frame+0x154` with `strrchr('\\')` |
| +0x0c | owns_frame | H | `mission_actor_cache_store` (its bool argument: 1 from `traffic_car_game_done`, 0 from `garage_game_done` and `police_manager_game_done`), `mission_model_cache_store` (0) | `mission_carry_caches_clear` | when set, clearing an actor record also releases `frame`; a take does not hand the flag out, and a row without an actor always holds a reference (§5c) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor | H | `mission_actor_sound_cache_store` | `mission_actor_sound_cache_take` | - |
| +0x04 | sound_id | H | `mission_actor_sound_cache_store`, `mission_actor_sound_cache_take` | `mission_actor_sound_cache_take` | the take matches actor and id |
| +0x08 | sound | H | `mission_actor_sound_cache_store` | `mission_actor_sound_cache_take`, `mission_carry_caches_clear` (released) | - |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | alloc | H | `frame_map_ctor` | - | - |
| +0x01 | key_compare | H | `frame_map_ctor` | - | `frame_map_key_less` is the comparison |
| +0x04 | head | H | `frame_map_init`, `frame_map_destroy` | `frame_map_erase_node`, `frame_map_insert_00607820`, `frame_map_rotate_left`, `frame_map_rotate_right`, `frame_map_begin`, `frame_map_destroy`, `frame_map_insert`, `frame_map_insert_node` | allocated with 0x18 bytes, like every node |
| +0x08 | multi | H | `frame_map_ctor` | `frame_map_insert`, `frame_map_insert_00607820` | - |
| +0x0c | size | H | `frame_map_init` (0), `frame_map_insert_00607820`, `frame_map_erase_node`, `frame_map_destroy`, `frame_map_insert_node` | `frame_map_destroy`, `frame_map_insert_node` | - |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | key | H | `frame_map_pair_construct` (adds a reference), `frame_map_at_or_insert`, `frame_map_pair_copy_construct`, `scene_register_frame_by_name_cb` | `frame_map_insert`, `frame_map_at_or_insert`, `frame_map_destroy_subtree`, `frame_map_erase_node`, `mission_open_bin`, `frame_map_pair_copy_construct`, `scene_register_frame_by_name_cb`, `frame_map_insert_00607820`, `frame_map_insert_node` | compared with `frame_map_key_less` |
| +0x04 | frame | H | `frame_map_pair_construct`, `frame_map_at_or_insert`, `scene_register_frame_by_name_cb`, `frame_map_pair_copy_construct` | `mission_open_bin`, `frame_map_pair_copy_construct` | - |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | left | H | `frame_map_init`, `frame_map_rotate_left`, `frame_map_rotate_right`, `frame_map_insert_00607820`, `frame_map_erase_node`, `frame_map_destroy`, `frame_map_insert_node` | `frame_map_iter_increment`, `frame_map_iter_decrement`, `frame_map_destroy_subtree`, `frame_map_begin`, `frame_map_destroy`, `frame_map_insert`, `frame_map_insert_node` | `g_frame_map_nil` when empty |
| +0x04 | parent | H | `frame_map_alloc_node`, `frame_map_rotate_left`, `frame_map_rotate_right`, `frame_map_erase_node`, `frame_map_destroy`, `frame_map_insert_00607820`, `frame_map_init`, `frame_map_insert_node` | `frame_map_iter_increment`, `frame_map_iter_decrement`, `frame_map_insert_00607820`, `frame_map_destroy`, `frame_map_init`, `frame_map_insert`, `frame_map_insert_node` | - |
| +0x08 | right | H | `frame_map_init`, `frame_map_rotate_left`, `frame_map_rotate_right`, `frame_map_insert_00607820`, `frame_map_erase_node`, `frame_map_destroy`, `frame_map_insert_node` | `frame_map_iter_increment`, `frame_map_iter_decrement`, `frame_map_destroy_subtree`, `frame_map_destroy`, `frame_map_insert`, `frame_map_insert_node` | `g_frame_map_nil` when empty |
| +0x0c | value | H | `frame_map_insert_00607820` (`frame_map_pair_copy_construct` of the key), `scene_register_frame_by_name_cb` | `mission_open_bin`, `frame_map_at_or_insert`, `frame_map_destroy_subtree`, `frame_map_erase_node`, `frame_map_insert`, `frame_map_insert_node` | - |
| +0x14 | color | H | `frame_map_alloc_node`, `frame_map_init`, `frame_map_insert_00607820`, `frame_map_erase_node`, `frame_map_insert_node` | `frame_map_insert_00607820`, `frame_map_erase_node`, `frame_map_insert_node`, `frame_map_iter_decrement` | the rebalance after an insert or an erase |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | position | H | `frame_map_insert`, `frame_map_insert_00607820` | `mission_open_bin`, `frame_map_at_or_insert`, `scene_register_frame_by_name_cb` | - |
| +0x04 | inserted | H | `frame_map_insert`, `frame_map_insert_00607820` | `mission_open_bin` | - |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | frame | H | `mission_open_bin` | `mission_open_bin` | the frame read from the chunk; its type picks the link |
| +0x04 | sector_name | H | `mission_open_bin` (a byte copy of the name) | `mission_open_bin` (the `frame_map_at_or_insert` key, then freed) | - |

### 2a. The settings readers

`gui_options_audio_video_ctor` / `_tick` read every quality value; `engine_main` reads and writes
the block around the registry mirror. `mission_update_settings` hands the scales, the view distance
and the weather level to the engine. The effects, sounds and particles levels are read directly
through `g_act_mission + 0x9c` / `+0xa0` / `+0xa8` by the effects code of `C_game`, `C_human`,
`C_car`, `C_dog`, the pedestrians and the railway; the shadow level only through
`mission_settings_get_shadow_quality_idx`.

## 3. Method family

Coverage: **35 of the 68** PS2 `C_mission` methods are mapped below (all CONFIRMED), plus the
static helper `cbSectorBitFill` of the nested `S_hlp`, three free functions of the PS2 band with
twins (§3d) and three inlined into `mission_open_bin`. The other **33** methods are PS2-only (§8):
26 belong to `InterCity_*` and the FQL / animation-path families of the PS2 port, three to the
garage, and `ClearFramesRefBuff` is a container difference.

### 3a. Construction & destruction

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x005f7cd0 | `mission_static_init` | `g_mission` | - | - | - | `Main.cpp`'s `.CRT$XCU` entry |
| 0x005f7ce0 | `mission_static_ctor` | `g_mission` | - | - | - | `mov ecx, 0x006f9440; jmp mission_ctor` |
| 0x005f7cf0 | `mission_register_atexit_dtor` | `g_mission` | - | - | - | `atexit(&mission_static_dtor)` |
| 0x005f7d00 | `mission_static_dtor` | `g_mission` | - | - | - | `mov ecx, 0x006f9440; jmp mission_dtor` |
| 0x005fe4f0 | `crt_static_init_guard_005fe4f0` | the translation unit | - | - | - | the unit's first `.CRT$XCU` initializer |
| 0x005fe510 | `crt_atexit_register_005fe510` | the translation unit | - | - | - | its `atexit` partner |
| 0x005fe520 | `crt_static_init_guard_005fe520` | the translation unit | - | - | - | the second initializer |
| 0x005fe540 | `crt_atexit_register_005fe540` | the translation unit | - | - | - | its `atexit` partner |
| 0x005fe5b0 | `mission_ctor` | instance | `__ct__9C_missionFv` | 0x0037a520 | CONFIRMED | zeroes the leading fields, builds the eight vectors, writes the six settings defaults (§8a) |
| 0x005fe6b0 | `mission_dtor` | instance | `__dt__9C_missionFv` | 0x0037a750 | CONFIRMED | `mission_uninit`, then frees every vector in descending offset order |
| 0x00607610 | `frame_map_ctor` | the stack-local frame map of `mission_open_bin` | - | - | - | constructs the `std::map<C_str, I3D_frame*>` (§8e) |
| 0x00608390 | `crt_static_init_guard` | the translation unit | - | - | - | the unit's closing initializer: tests bit 0 of `g_crt_static_init_flags` |

### 3b. Accessors

The seven `0x005c86xx` accessors are header inlines out-lined into the `C_program` unit's tail.

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x00425390 | `mission_get_game` | - | - | - | returns `+0x24`; 328 callsites (§8) |
| 0x004253a0 | `folded_get_dword_0x10` | - | - | - | returns `+0x10`, the `I3D_scene`; 29 of its callsites have the receiver `mov ecx,[0x65115c]`. One ICF-folded address that also serves `C_actor` and `C_sound_table` (`structs/actor.md` §3b) |
| 0x005a17d0 | `folded_get_dword_0x18` | - | - | - | returns `particles_quality` when the receiver is the settings block; ICF-folded with `C_actor`'s network GUID reader (`structs/net_event_msg.md` §6c) |
| 0x005c8640 | `mission_get_actor_list` | - | - | - | returns the address of `actors`; 3 callsites in `program_process_command` |
| 0x005c8650 | `mission_get_particle_manager` | - | - | - | returns `+0x6c`; 2 callsites in `program_process_command` |
| 0x005c8660 | `mission_set_next_mission_number` | - | - | - | writes `+0x70` |
| 0x005c8670 | `mission_get_mission_number` | - | - | - | reads `+0x74` |
| 0x005c8690 | `mission_set_frame_skip_count` | - | - | - | writes `+0x78` |
| 0x005c86a0 | `mission_get_frame_skip_count` | - | - | - | reads `+0x78` |
| 0x00606390 | `mission_get_uv_scroll` | - | - | - | returns `+0x28` |

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x005c8680 | `mission_commit_next_mission_number` | - | - | - | `+0x70` → `+0x74`, at `change_mission` |
| 0x005fe7d0 | `mission_init` | `Init__9C_missionFP10I3D_driver` | 0x0037a900 | CONFIRMED | builds the engine sub-objects and the `C_game` |
| 0x005fe950 | `mission_uninit` | `UnInit__9C_missionFv` | 0x0037b310 | CONFIRMED | tears them down |
| 0x005feac0 | `mission_add_anim_model` | `AddAnimModel__9C_missionFP9I3D_modelb` | 0x0037bca0 | CONFIRMED | registers an animatable model (§5a) |
| 0x005fecb0 | `mission_del_anim_model` | `DelAnimModel__9C_missionFP9I3D_model` | 0x0037bd60 | CONFIRMED | drops one |
| 0x005fed10 | `mission_clear_game_anim_models` | `ClearGameAnimModels__9C_missionFv` | 0x0037bdc0 | CONFIRMED | purges the `per_game` ones |
| 0x005fed70 | `mission_create_actor` | `CreateActor__9C_missionFi` | 0x0037be70 | CONFIRMED | the kind → `operator_new` → ctor factory |
| 0x005ff400 | `mission_add_actor` | `AddActor__9C_missionFP7C_actorb` | 0x0037c300 | CONFIRMED | `(actor, transient)` (§5a) |
| 0x005ff5e0 | `mission_unload_actor` | `UnloadActor__9C_missionFP7C_actor` | 0x0037c420 | CONFIRMED | takes the actor out of both lists without destroying it; true when `actors` held it |
| 0x005ff690 | `mission_del_actor` | `DelActor__9C_missionFP7C_actor` | 0x0037c520 | CONFIRMED | empties the owner cell of its frame, releases it and takes it out of both lists; an actor that `actors` does not hold is not touched |
| 0x005ff7a0 | `mission_del_actors` | `DelActors__9C_missionFv` | 0x0037c690 | CONFIRMED | the same for every actor; both lists keep their buffers |
| 0x005ff860 | `mission_del_not_me_actors` | `DelNotMeActors__9C_missionFv` | 0x0037c790 | CONFIRMED | destroys the transient set; its one caller is `game_done` |
| 0x005ff980 | `mission_is_persistent_actor` | - | - | - | in `actors` and not in `transient_actors` (§5a); its one caller is `garage_game_done` |
| 0x005ff9f0 | `mission_find_actor_by_name` | `FindActorByName__9C_missionFPCc` | 0x0037c8f0 | CONFIRMED | walks `actors` backwards and compares each frame's name (`strcmp`); of two equal names the one added last is found; the frame is not tested for NULL |
| 0x005ffa80 | `mission_global_program_game_init` | `GlobalProgramGameInit__9C_missionFv` | 0x0037c9b0 | CONFIRMED | `program_init` for every global script, last to first |
| 0x005ffab0 | `mission_global_program_game_done` | `GlobalProgramGameDone__9C_missionFv` | 0x0037ca20 | CONFIRMED | `program_done` for every global script, last to first |
| 0x005ffae0 | `mission_global_program_run` | `GlobalProgramRun__9C_missionFPc` | 0x0037ca90 | CONFIRMED | runs the global script whose `program_name` equals the argument, in any letter case; a script of the difference file hides one of the scene |
| 0x005ffb40 | `mission_close` | `Close__9C_missionFv` | 0x0037cb40 | CONFIRMED | ends the game and deletes what the scene file made; does nothing while `is_open` is clear (§5e). A banner marks the PS2-only `ClearFramesRefBuff` rank (§8e) |
| 0x005ffd40 | `mission_tick` | `Tick__9C_missionFi` | 0x0037cfe0 | CONFIRMED | one frame, in this order: the sound latch, the UV channels, the scene, the driver, `anim_models`, `game_tick` while the game runs, the fade-ins |
| 0x005fff30 | `mission_open` | `Open__9C_missionFPCcbUib` | 0x0037d3d0 | CONFIRMED | opens a mission by name: 0 open, 1 `mission_open_bin` failed, 4 no disc (§5e) |
| 0x006005a0 | `mission_open_bin` | `OpenBin__9C_missionFPCcUi` | 0x0037e840 | CONFIRMED | the scene `.bin` reader, 16 KB (§6) |
| - | - | `ReadVector3__FR7C_chunk` | 0x0037e320 | inlined | in `mission_open_bin` at chunks `0x0020`, `0x0026`, `0x002c`, `0x002d` (§8d) |
| - | - | `ReadQuatOld__FR7C_chunk` | 0x0037e480 | inlined | in `mission_open_bin` at chunk `0x0022` |
| - | - | `ReadBBoxOld__FR7C_chunkR8I3D_bbox` | 0x0037e600 | inlined | in `mission_open_bin` at chunk `0x4050` |
| 0x00604ce0 | `mission_fade_in_object` | `AddTimeTransparentObject__9C_missionFP10I3D_objects` | 0x003862c0 | CONFIRMED | starts a timed fade-in (§5b) |
| 0x00604ef0 | `mission_finish_object_fade_ins` | `FinishTimeTransparentObjects__9C_missionFv` | 0x00386370 | CONFIRMED | forces them all to completion |
| 0x00604f70 | `mission_update_settings` | `UpdateSettings__9C_missionFv` | 0x00386410 | CONFIRMED | sets the range of the active camera (with a city cache scaled by `draw_distance_scale`), hands `details_scale` to the driver as state `0x14` (at least 1.0 without a city cache) and applies the weather level |
| 0x00605010 | `mission_restore_settings` | `RestoreSettings__9C_missionFv` | 0x00386520 | CONFIRMED | puts camera range and driver state `0x14` back to the unscaled values; the weather level is not undone; its one caller is `game_done` |
| 0x00605060 | `mission_settings_set_details_scale` | - | - | - | clamps to 0.4 .. 2.0 |
| 0x006050a0 | `mission_settings_set_draw_distance_scale` | - | - | - | clamps to 0.3 .. 1.0 |
| 0x006050e0 | `mission_settings_set_effects_quality` | - | - | - | 0 .. 2 |
| 0x00605110 | `mission_settings_set_sounds_quality` | - | - | - | 0 .. 2 |
| 0x00605140 | `mission_settings_set_shadow_quality` | - | - | - | takes an index, limits it to 0 .. 5 and stores `{0, 1, 3, 6, 9, 15}[index]` |
| 0x006051a0 | `mission_settings_get_shadow_quality_idx` | - | - | - | returns the index of the stored number, 2 when it is not in the table |
| 0x006051f0 | `mission_settings_set_particles_quality` | - | - | - | 0 .. 2 |
| 0x00605220 | `mission_get_scene_bounds` | - | - | - | the world bounding box through `scene_accumulate_frame_bounds`; its one caller is `net_session_build_position_grid` |
| 0x00605340 | `mission_actor_cache_store` | `FrmActBuff_StoreActor__9C_missionFP7C_actorb` | 0x00386630 | CONFIRMED | parks an actor from `game_done` to the next `game_init` of the same scene (§5c) |
| 0x00605670 | `mission_model_cache_store` | `FrmActBuff_StoreModel__9C_missionFP9I3D_model` | 0x00386820 | CONFIRMED | parks a bare model |
| 0x006058e0 | `mission_actor_cache_take` | `FrmActBuff_GetActor__9C_missionFPci` | 0x00386920 | CONFIRMED | reclaims one by name and kind, rebirths it |
| 0x00605a30 | `mission_model_cache_take` | `FrmActBuff_GetModel__9C_missionFPc` | 0x00386ab0 | CONFIRMED | reclaims a bare model by name |
| 0x00605b30 | `mission_active_actor_store` | `FrmActBuff_StoreActiveActor__9C_missionFP7C_actor` | 0x00386bc0 | CONFIRMED | parks a live actor |
| 0x00605d40 | `mission_active_actor_drop` | `FrmActBuff_RemoveActiveActor__9C_missionFP7C_actor` | 0x00386cb0 | CONFIRMED | discards one without reviving it |
| 0x00605dd0 | `mission_active_actor_take` | `FrmActBuff_IsActiveActor__9C_missionFP7C_actor` | 0x00386d60 | CONFIRMED | revives and unparks; not a predicate on either build ² |
| 0x00605e90 | `mission_actor_sound_cache_store` | `FrmActBuff_StoreActorSound__9C_missionFP7C_actoriP9I3D_sound` | 0x00386e70 | CONFIRMED | parks an actor's sound |
| 0x00606100 | `mission_actor_sound_cache_take` | `FrmActBuff_GetActorSound__9C_missionFP7C_actori` | 0x00386f10 | CONFIRMED | reclaims it |
| 0x006061d0 | `mission_carry_caches_clear` | `FrmActBuff_ClearAll__9C_missionFv` | 0x00386fd0 | CONFIRMED | empties all three carry caches |

² Both bodies reset a car, call `Rebirth` and REMOVE the entry; the PC name states what the body
does.

### 3d. Free helpers

`Mission.cpp` is the host unit of these helpers (§6 holds the rest of the unit). The frame-map
family serves only `mission_open_bin`.

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x005fe550 | `frame_map_key_less` | - | - | - | the map's key comparison (`std::less`): the texts of two `C_string`, byte by byte, case-sensitive |
| 0x005ffeb0 | `scene_load_report_progress` | `ShowProgress__FP7C_chunk` | 0x0037d2d0 | CONFIRMED | posts the load progress from the archive cursor (`dtaSeek`), scaled by the load phase; called by `mission_open_bin` and `cache_base_block_open` |
| 0x00600540 | `scene_load_progress_callback` | `__SceneErrFnc__F21LS3D_CALLBACK_MESSAGEUiUiPv` | 0x0037d2a0 | CONFIRMED | the LS3D callback: forwards every message except `LS3D_MSG_TEXT` (`0x10`) and `0x20` (`structs/app_bootstrap.md` §6c) to `load_progress_callback` |
| 0x00600560 | `scene_fill_sector_bits` | `cbSectorBitFill__Q29C_mission21S_hlp$4890Mission_cppFP9I3D_frame` | 0x0037e190 | CONFIRMED | for every sector of a frame tree calls its `set_group_bits(0xffffffff)`; recursive, called by `mission_open` with `primary_sector` |
| 0x00604b20 | `scene_register_frame_by_name_cb` | - | - | - | the enumeration callback `mission_open_bin` passes by address: stores each frame in the frame map under its name; of several frames with one name the last one visited stays |
| 0x00604c20 | `frame_map_destroy` | - | - | - | destroys the map: frees all nodes at once, then the head node |
| 0x00605250 | `scene_accumulate_frame_bounds` | - | - | - | widens a box by the world bound of every visual of a frame tree, switched-off ones too; for `mission_get_scene_bounds`, whose box starts at the origin and so always contains it |
| 0x00605630 | `car_clear_all_seat_owners` | `ClearCarSeats__FP5C_car` | 0x003865a0 | CONFIRMED | called by `mission_actor_cache_store` and `mission_active_actor_store` (`structs/car.md`) |
| 0x006063a0 | `vec_dword_push_back_by_ref` | - | - | - | a generic dword `push_back`; 11 callsites, one in `mission_open_bin` |
| 0x00606550 | `vec_count_stride_0x10` | - | - | - | a generic element count, 42 callsites across the binary |
| 0x00606570 | `vec_count_stride_0xc` | - | - | - | the same for stride `0xc`, 31 callsites |
| 0x006065d0 | `vec_index_addr_stride_0x8` | - | - | - | a generic 8-byte `operator[]`, 377 callsites, 13 in `mission_open_bin` (§6b) |
| 0x006065e0 | `frame_map_at_or_insert` | - | - | - | `operator[]`: a name that is not in the map is added with a NULL frame |
| 0x00607500 | `folded_vector_pair_free_at_0x04_0x14_00607500` | - | - | - | frees two vectors; `game_dtor` and four unwind funclets (`structs/game.md`) |
| 0x00607530 | `frame_map_insert` | - | - | - | - |
| 0x00607640 | `frame_map_begin` | - | - | - | - |
| 0x00607650 | `frame_map_pair_construct` | - | - | - | - |
| 0x00607820 | `frame_map_insert_00607820` | - | - | - | the same insert with the branch for equal keys inlined; that branch never runs (`multi` is 0) |
| 0x00607a80 | `frame_map_erase_node` | - | - | - | - |
| 0x00607e70 | `frame_map_destroy_subtree` | - | - | - | - |
| 0x00607ec0 | `frame_map_init` | - | - | - | - |
| 0x00607f40 | `stl_fill_n_stride_0x1c` | - | - | - | a generic `uninitialized_fill_n`, 16 callsites across the binary |
| 0x00607f70 | `frame_map_insert_node` | - | - | - | - |
| 0x006081e0 | `frame_map_rotate_left` | - | - | - | - |
| 0x00608240 | `frame_map_rotate_right` | - | - | - | - |
| 0x006082a0 | `frame_map_alloc_node` | - | - | - | - |
| 0x006082c0 | `frame_map_iter_decrement` | - | - | - | - |
| 0x00608320 | `frame_map_iter_increment` | - | - | - | - |
| 0x006083b0 | `crt_register_atexit_stub` | - | - | - | the closing guard jumps to it |

## 4. The object, and the pointer that names it

| Symbol | Address | What it is |
|---|---|---|
| `g_mission` | `0x006f9440` | **the static object**, a `Main.cpp` file-scope variable |
| `g_act_mission` | `0x0065115c` | **a pointer to it**, statically initialised |

`.data:0x0065115c` holds the literal `0x006f9440`, byte-read from `Game.exe`. That is what ties the
initializer stub in `Main.cpp` to the 1500-odd `g_act_mission` dereferences elsewhere in the
decomp. `g_mission` has **zero textual existence** in the decomp: every access goes through the
pointer or through ECX, so a search for `0x006f9440` returns nothing, and its name can only ever be
a registry row, exactly as for `g_input`.

## 5. The lifecycle lists

### 5a. The scene's actors and models

`mission_add_anim_model` / `mission_del_anim_model` / `mission_clear_game_anim_models` own
`anim_models`; the `per_game` byte marks a model registered for the lifetime of the GAME, and
`mission_clear_game_anim_models` purges exactly those with a swap-with-last pass.

`mission_add_actor(actor, transient)` appends to `actors` and, when the flag is set, to
`transient_actors`; an actor that `actors` holds is left alone, whatever the flag says. `mission_del_not_me_actors`, whose sole caller is `game_done`, destroys everything in
`transient_actors`, so **`transient_actors` is the set that does NOT survive a scene change**, and
`mission_is_persistent_actor` is true for an actor in `actors` that is not in it (an actor in neither
list gives false). Callers that pass 1:
`loadsave_savegame_load`, `game_load_differences`, `racing_spawn_winners_scene`. Callers that pass 0:
`engine_new_mission` (the carried-over player and car), `loadsave_freeride_setup_scene`,
`mission_open_bin`, and `loadsave_savegame_load` for its other actor.

### 5b. The pending fade-ins

`mission_fade_in_object(obj, duration_ms)` takes a reference, sets the object's alpha to **0** and
appends `{obj, elapsed = 0, duration}`. `mission_tick` ramps the alpha to `elapsed / duration`
each frame and, on reaching the duration, forces 1.0, releases and swap-pops.
`mission_finish_object_fade_ins` sets every alpha to 1.0, gives the references back and empties the
list. An object that is fading when it is passed again gets a second row and a second
reference and starts again from alpha 0. `mission_close` gives the references back and leaves the
alpha as it is.

**Its sole producer is the city streamer.** `cache_base_block_walk_block_objects` calls it with the
literal **700** for every visual (frame type 1) with the tag `'OBJ_'` in a model that has just been
placed, small models left out, so this is the pop-in hider: streamed-in geometry fades up over 700 ms instead of
appearing at once.

### 5c. The three carry caches

Actors, models and sounds are parked here from `game_done` to the next `game_init` of the SAME scene (a
restart, a savegame of the same mission), so that they need not be loaded again. Nothing goes from one
scene to another: `mission_carry_caches_clear` empties all three at the end of `game_init`
(`0x005df1b6`) and at the start of `mission_close` (`0x005ffb65`). The player and his car, which do
change the scene, go through `g_new_mission_actors`, and both actor store functions refuse them.

| Vector | Record | Store | Take |
|---|---|---|---|
| `carried_frames` | `S_frame_actor_buffer` (§1d) | `mission_actor_cache_store` (callers `traffic_car_game_done`, `garage_game_done`, `police_manager_game_done`), `mission_model_cache_store` | `mission_actor_cache_take` (callers `traffic_car_game_init`, `garage_game_init`, `police_manager_apply_state`), `mission_model_cache_take` (callers `pedestrian_create_model`, `railway_game_init`) |
| `carried_active_actors` | `C_actor *` | `mission_active_actor_store` | `mission_active_actor_take`, `mission_active_actor_drop` |
| `carried_actor_sounds` | `S_actor_sound_buffer` (§1e) | `mission_actor_sound_cache_store` | `mission_actor_sound_cache_take` |

A `carried_frames` record holds EITHER an actor (`actor` set) or a bare model (`actor` null), which
is what the two `take` functions discriminate on. Storing an actor refuses a null frame, a frame
that is not a MODEL (type 9), the two carried new-mission actors and a duplicate; it deactivates a
car (and clears its seats) or a human, resets the placement and keys the record by the model's
basename.

No store takes a reference. What the cache owns while a row is parked, and what the clear does with it:

| Row | Owned by the cache | `mission_carry_caches_clear` |
|---|---|---|
| `carried_frames` with an actor | the actor; the reference on its frame only with `owns_frame` | `game_done` and `release` of the actor, then `release` of the frame when `owns_frame` is set |
| `carried_frames` without an actor | the caller's reference on the model | `release` of the model |
| `carried_active_actors` | nothing: the actor stays in `actors` | `game_done` |
| `carried_actor_sounds` | the caller's reference on the sound | `release` of the sound |

`mission_actor_cache_take` does not hand `owns_frame` out, although `traffic_car_game_done` parks its cars with
the flag and `garage_game_done` and `police_manager_game_done` without it; all three share the cache.

### 5d. The mission number and the frame-skip countdown

`next_mission_number` and `mission_number` are the **pending** and **current** mission number,
and the pair is superglobal: `mission_set_next_mission_number` fills `+0x70`,
`mission_commit_next_mission_number` moves it into `+0x74` at `change_mission`, and
`mission_get_mission_number` reads `+0x74`. The commit clears `+0x70`, so a mission change without a
staged number sets the current number to 0. `race_run`, `loadsave_freeride_setup_after` and
`game_save_game_load_before`, which takes the number from a savegame, hold the same two stores inline; `engine_main` and
`engine_game_loop` store both fields too.

`frame_skip_count` is a **frame countdown**. While it is above 0, `engine_game_loop` (and
`race_game_loop` / `race_game_loop_net`) decrements it once per frame and skips that frame's
present call (`g_engine` slot `+0x3c`). Its writers:

| Writer | Value | How |
|---|---|---|
| `mission_open` | 0 | stores it directly |
| `game_init` | 10 | through `mission_set_frame_skip_count` |
| `recorder_stop` | 4 | only when it is lower |
| `recorder_end_sequence_and_restore_scene` | 2 | only when it is lower |
| `race_winners_replay_begin` | 1 | only when it is lower |
| `race_winners_replay_end` | 2 | only when it is lower |
| script command `recloadfull` | 1 | only when it is lower, through the accessor pair |
| script command `recunload` | 2 | only when it is lower, through the accessor pair |
| `engine_game_loop`, `race_game_loop`, `race_game_loop_net` | minus 1 per frame | while it is above 0 |
| `human_do_change_weapon`, `human_do_holster` | minus 1 | while it is above 0 a weapon change consumes one count and skips its change animation |

`restore_sound_volume` is the sound-restore latch: `mission_tick` sets the saved volume and clears the
latch on the first frame the countdown is below 1. Two functions silence the sound:

| Function | Volume 0 | Volume back |
|---|---|---|
| `mission_open` | before `mission_open_bin`; it sets the latch too (`0x00600322`) | at once behind that call (`0x00600355`), also when it failed |
| `game_init` | `0x005dc2d8`, with the latch (`0x005dc2ef`) | through the latch, when the countdown it starts at 10 has run out |

So a scene load presents no frame for ten frames, and the silence of a normal load is that of
`game_init`.

### 5e. What `mission_open` makes and what `mission_close` frees

`mission_open` clears `pools_built` of the game (`0x005fff59`) before it calls `mission_close`
(`0x005fff62`), so `game_done_intern` leaves the pools of a mission that is still open.
`race_open_menu_scene` and `race_run` open a mission without closing the one before.

| Made by `mission_open` or `mission_open_bin` | `mission_close` |
|---|---|
| `mission_name` | kept; the next `mission_open` or `mission_uninit` frees it |
| the loading screen | kept; `game_init` deletes it at its end |
| the scene of `scene.i3d` and the frames of `scene2.bin` | `close` of the scene (`0x005ffd33`); the scene object stays |
| nodes and connections of `web_path` | the node count and the search records; the node array stays for the next load |
| crossings and nodes of `roads` | both tables emptied, the buffers stay |
| the city cache | `cache_base_block_close` |
| actors with their owner cells | `mission_del_actors` |
| rows of `anim_models`, UV channels | emptied, no reference to give back |
| models, sounds and clips in the three caches | released, the lists emptied |
| `global_programs` | deleted, the list emptied |
| rows of `fade_ins` | the references given back, the list emptied |

When `mission_open_bin` fails, `mission_open` returns 1 with `is_open` 0 (`0x006003b0`): the files are
closed, but what was loaded so far stays, and `mission_close` does nothing.

The result of opening `scene.i3d` is not looked at, and a missing `check.bin` or `road.bin` is no error.

## 6. The scene file and the rest of the unit

### 6a. The `scene2.bin` chunk vocabulary

`mission_open_bin` reads `missions\<mission>\scene2.bin` through a stack `C_chunk`
(`structs/chunk.md` §4). The *shipped* column counts occurrences in the 79 shipped files; an id the
reader handles that no shipped file contains shows 0. The files of `game-sources` hold slightly other numbers (133 983
frame records, 13 764 object definitions). Frame types are named by the type-name
function of `LS3DF.dll` (`structs/i3d_frame.md` §5b).

**The root chunk `0x4c53`:**

| Id | Shipped | Payload | What `mission_open_bin` does |
|---|---:|---|---|
| `0x0001` | 79 | `u16` major, `u16` minor, a text banner | the file version; every shipped file is 5.10. Later arms gate on it: `0x40a0` needs a major above 2, `0xb110` a major of at least 5, and a light's flag word gains `0x40` when `major × 100 + minor` is below 510 |
| `0x3010` | 79 | float, radians | the active camera's `set_fov`; 70° (1.2217) in 50 scenes |
| `0x3011` | 79 | float | the view distance: the active camera's `set_range(0.05, value)` and `settings.view_distance` (§1a); 300 in 38 scenes |
| `0x3012` | 0 | - | the active camera's `set_orthogonal(true)` |
| `0x3013` | 0 | float | the active camera's `set_ortho_scale` |
| `0x3200` | 79 | 3 floats, an RGB colour | read and discarded: the arm then stores `(0, 0, 0)` at `I3D_scene+0x220`; 7 scenes carry a non-black colour |
| `0x3211` | 79 | 2 floats | the scene's `set_backdrop_range(a, b)`; `(1, 1000)` in 49 scenes |
| `0x4000` | 79 | the frame block | one `0x4010` record per frame (below) |
| `0xAE02` | 3 | `0xAE03` records | UV-scroll channels: each `{u16 channel, float, float, u32 length, frame name}` (the name has no final 0 in the file, the loader adds it) looks the frame up and, when it is a VISUAL tagged `'LMAP'` or `'OBJ_'`, adds a channel through `uv_scroll_channel_init` and `uv_scroll_add_channel` (`structs/uv_scroll.md`) |
| `0xAE20` | 78 | `0xAE21` records | the object definitions (below) |
| `0xAE40` | 0 | - | `web_path_load_nodes`; the shipped graphs are in `check.bin` (`structs/web_path.md` §4) |
| `0xAE41` | 0 | - | `roads_load_data`; the shipped data is in `road.bin` (`structs/roads.md`) |
| `0xAE50` | 73 | `0xAE51` records | the global scripts: each builds a `C_program` (`program_ctor`, then `program_load_source_code` over the serialised form of `structs/chunk.md` §4c) and pushes it onto `global_programs` |
| `0xAEF0` | 4 | `(u32 id, u32 value)` pairs, ids 0..13 | weather parameters, the scene's `set_weather_system_param(id, value)`; only the four MISE09 scenes |
| `0xAEF1` | 4 | `u32` count, then `(u32 length, name)` entries | each DUMMY frame named is handed to the scene's `weather_system_add_dummy`; the shipped frames are named `sem_neprsi…` (roughly "no rain here") |
| `0xAFFF` | 79 | 8 bytes | copied into `scene_identity` (§1) |

**The frame record `0x4010`** (133 801 shipped):

| Id | Shipped | Payload | What `mission_open_bin` does |
|---|---:|---|---|
| `0x0010` | 133 801 | name | without a type (`0x4011` missing or 0) the record belongs to the frame of that name, or to none. With a type it makes a new frame through the I3D driver (a VISUAL by `create_visual` with the FourCC of `0x4012`, any other type by `create_frame`), names it and adds it to the scene and to the frame map; when the frame map has the name, the whole record is ignored (`0x00601249`) |
| `0x4011` | 97 730 | dword | the frame type; counts only when it stands before `0x0010` |
| `0x4012` | 0 | FourCC | the class a VISUAL is created with; the loader's variable has no start value |
| `0x0020` | 99 643 | vec3 | the local position |
| `0x0022` | 98 700 | 4 floats | the rotation quaternion |
| `0x002c` | 98 805 | vec3 | the position used instead of `0x0020` when the parent named in `0x4020` is not found; it counts only in a record with `0x0020`, and only when it stands before `0x4020` (all shipped records meet both) |
| `0x002d` | 99 168 | vec3 | the scale; without the chunk the frame keeps its own |
| `0x4020` | 93 193 | a `0x0010` name | the parent frame |
| `0x4033` | 713 | empty | marks the frame to be switched off (record flag `0x10000`; `structs/cache_base_block.md` §5a); ignored on a SOUND frame |
| `0x2012` | 72 585 | name | the model file of a MODEL frame, opened through `i3d_cache_model_open`; `.i3d` takes the place of an extension. Its child frames go into the frame map. An empty name deletes the frame (`0x006015f9`) |
| `0x4040` | 9 095 | the light block | on a LIGHT frame (below) |
| `0x4050` | 2 378 | `0x18` bytes | on a DUMMY frame, stored by `i3d_dummy_set_bound_box`: the frame's bounding box, minimum then maximum corner (`structs/i3d_frame.md` §1c) |
| `0x4060` | 5 254 | the sound block | on a SOUND frame (below) |
| `0x4083` | 7 188 | `u32` n, n × 12-byte vertices, `u32` m, m × 6-byte triangles | on an OCCLUDER frame, passed to the frame's `build`, with the vertex size 12 behind the two lists |
| `0x4090` | 31 671 | FourCC | on a VISUAL whose tag differs, a visual of that class is created by `create_visual` and takes over the frame's name, children and place, also in the frame map and in the frame list of the MODEL above it (without a MODEL above, in the scene); the shipped values are `'LMAP'` 31 175, `'LENS'` 495 and `'MRPH'` 1 |
| `0x40a0` | 31 175 | lightmap data | on an `'LMAP'` visual, read by the visual's `load` from the file's dta handle |
| `0xB100` | 0 | - | skipped |
| `0xB110` | 495 | sub-chunks `0xB112..0xB117` | the values of a `'LENS'` visual, in the order of the ids: `glow_size`, `glow_brightness`, `test_interval` (converted from a float), `fade_in_rate`, `fade_out_rate`, `max_distance` (`structs/i3d_frame.md` §1k). The loader tests neither the type nor the class of the frame; all shipped records make it a `'LENS'` visual by `0x4090` first; `MISE11-VILA` holds 85 of the 495, the most of any mission |
| `0xB151` | 493 | as `0x4083` | on an AREA frame, passed to the frame's `build` like `0x4083` |
| `0xB400` | 0 | `(id, dword)` sub-chunks | on a SECTOR frame, each passed to the sector's `set_sound_data(id, value)`; id 0 is also stored as id `0xb` |
| `0xB401` | 1 073 | sub-chunks `0x00..0x15` | on a SECTOR frame, each passed to the sector's `set_sound_data(id, value)`; ids `0x14` and `0x15` carry a vec3, the others a dword |

**The light block `0x4040`** (on a LIGHT frame; the arm first detaches the light from every sector
it is in):

| Id | Shipped | Payload | Consumer |
|---|---:|---|---|
| `0x0026` | 9 095 | vec3 | the colour, the light's `set_diffuse_2` |
| `0x4041` | 9 095 | dword | the light's `set_light_type` |
| `0x4042` | 9 095 | float | the light's `set_diffuse_power` |
| `0x4043` | 9 095 | 2 floats | the light's `set_cone` |
| `0x4044` | 9 095 | 2 floats | a range pair, the light's `set_range`; a near value of 1e-8 or less becomes 0.1, and a far value not above the near one becomes near + 0.1 |
| `0x4045` | 9 095 | dword | the flag word, the light's `set_mode` |
| `0x4046` | 12 554 | name | a SECTOR the light is added to (`add_light`); deferred to the end of the file when the sector is not loaded yet |

**The sound block `0x4060`** (on a SOUND frame; the arm first switches the frame off and calls
`set_loop(false)`, and behind the last child it switches the frame on, `0x00602eb5`):

| Id | Shipped | Payload | Consumer |
|---|---:|---|---|
| `0x0010` | 5 254 | name | the sound file: taken from the sound cache when a cached name matches it, otherwise opened through the sound's `open` and cached |
| `0x4061` | 5 254 | dword | the sound's `set_sound_type` |
| `0x4062` | 5 254 | float | the sound's `set_volume` |
| `0x4063` | 5 254 | float | the sound's `set_out_vol` |
| `0x4064` | 5 254 | 2 floats | the sound's `set_cone(a, b)` |
| `0x4065` | 0 | vec3 | the sound's `set_range(x, y, z, 1.0)` |
| `0x4066` | 3 416 | empty | the sound's `set_loop(true)` |
| `0x4067` | 5 206 | empty | skipped |
| `0x4068` | 5 254 | 4 floats | the sound's `set_range(a, b, c, d)`, the four-value form of `0x4065` |
| `0xB200` | 8 091 | name | a SECTOR the sound is added to (`add_sound`); deferred like a light's |
| `0xB201` | 212 | name | an AREA the sound is linked to (`add_sound`); deferred likewise |
| `0xB800` | 5 254 | float | the sound's `set_frequency` |

**The object definition `0xAE21`** (13 631 shipped, 78 scenes):

| Id | Shipped | Payload | What `mission_open_bin` does |
|---|---:|---|---|
| `0xAE23` | 13 631 | name | the frame the object binds to, looked up by name; an unknown frame, or one that has an actor, gets no actor (`0x00604030`) |
| `0xAE22` | 13 631 | dword | the entity kind: `mission_create_actor(kind)`, the actor's `init` with the frame, then `actor_mark_scene_placed`, `mission_add_actor` (with `transient` false) and the actor into the frame's `owner_cell`; an actor whose `init` fails is released. It needs the frame of `0xAE23` |
| `0xAE24` | 13 631 | bytes | the kind's own data, handed to the actor's `load_data`; needs the actor of `0xAE22` |

`mission_open_bin` returns 0 when the file was read, also when its root chunk has another id and nothing was
read; 1 when a chunk header could not be read (`0x00604438`): what was made before stays, the queued links are
thrown away; 3 when the file did not open. A payload that is too short for its value is skipped without an error.

### 6b. The deferred frame fix-ups

`mission_open_bin` drives **13 callsites** of `vec_index_addr_stride_0x8` (`0x006065d0`) against
two stack-local vectors of `S_frame_sector_name` deferred frame-fixup pairs (§1j). That address is a
generic `std::vector<8-byte>::operator[]` with 377 callsites image-wide; the script VM indexes
`{opcode, args}` through the same address. Whether one declared pair type or identical-COMDAT
folding of two types is behind the sharing cannot be decided from either binary
(`structs/program.md` §9).

### 6c. The rest of the unit

`Mission.cpp` also hosts other classes' code, documented with those classes: `game_ctor`,
`game_dtor` (`structs/game.md`), the `uv_scroll_*` (`structs/uv_scroll.md`), `roads_*`
(`structs/roads.md`), `chunk_*` (`structs/chunk.md`), `i3d_cache_items_*` (`structs/i3d_cache.md`)
and `string_*` (`structs/string.md`) helpers, and `i3d_dummy_set_bound_box`
(`structs/i3d_frame.md`). Full list: `Game-ghidra.exe.functions.md`, the `Mission.cpp` section and
its three siblings.

**The end of the unit.** After `0x00607f70` come five more `frame_map_*` primitives,
`frame_map_pair_copy_construct` (`0x00608370`) and the closing CRT pair: `crt_static_init_guard`
(`0x00608390`), the unit's copy of the end-of-unit guard, and the `crt_register_atexit_stub` it
jumps to (`0x006083b0`). The MSVC initializer table lists `0x005fe4f0`, `0x005fe520` and
`0x00608390` in a row, the unit's opening and closing entries. The `C_web_node` / `C_web_path`
code (`structs/web_path.md`) follows from `0x006083c0` (`web_node_dtor`) and ends with its own
guard copy at `0x0060b740`.

## 7. The new-mission transition

A mission change requested by the script command `change_mission` (`program_process_command` case
`0x33`) is not performed on the spot. The case fills a block of file-scope globals, raises
`g_reload_pending`, and the next iteration of `engine_game_loop` clears the flag and calls
**`engine_new_mission`** (`0x005f8700`, a `Main.cpp` free function).

### 7a. The request block

| PC address | PC name | What it holds |
|---|---|---|
| `0x006f9210` | `g_new_mission_rot_dir` (`S_vector`) | the arrival FORWARD vector |
| `0x006f921c` | `g_new_mission_rot_up` (`S_vector`) | the arrival UP vector |
| `0x006f9228` | `g_new_mission_pos` (`S_vector`) | the arrival position |
| `0x006f9234` | `g_new_mission_entry` (`char[32]`) | the ENTRY FRAME name in the new scene |
| `0x006f9254` | `g_reload_pending` | the one-shot request flag |
| `0x006f9258` | `g_new_mission_name` (`char[32]`) | the MISSION name |
| `0x006f9570` | `g_new_mission_actors` (`pointer[2]`) | the carried actors: slot 0 is the car the player sits in, or the player on foot; slot 1 is the player when slot 0 is a car |
| `0x006f9578` | `g_new_mission_speed_kmh` (`float`) | arrival speed, **km/h** |

The PC's `S_matrix::SetDir3(dir, up)` call splits the rotation block into its two vectors, and the
script arm's own loop bound `< 0x6f9578` bounds the 2-slot actor array (§8c). The speed's unit is
proven by `car_reset(value * 0.2777778, 1)`, i.e. 1/3.6.

### 7b. What `engine_new_mission` does

Two paths, chosen by whether `g_new_mission_entry` is empty:

* **empty** — a plain reload: `game_done`, `mission_close`, `mission_open(g_new_mission_name)`,
  `collision_load_level` on `missions\%s\tree.klz`, `game_init`.
* **set** — the player and the car he sits in go along, in this order:

| Step | What | Address |
|---|---|---|
| take out | the car, or the player on foot, leaves collisions and sectors; the frame of slot 0 is unlinked | `0x005f87ea` .. `0x005f882f` |
| inventory | the whole `G_Inventory` (`C_human+0x480 .. +0x563`) is copied to the stack, then the player's own is emptied | `0x005f88f6` .. `0x005f8ab4` |
| change | `game_done`, `mission_close`, `mission_open`, the collision tree | `0x005f8ac2` .. `0x005f8b11` |
| clean up | every player of the new scene is deleted; a carried car whose frame name exists there gets `_` behind its name | `0x005f8b24` .. `0x005f8c89` |
| game | `game_init`, with the carried actors in no list yet | `0x005f8c94` |
| put in | both actors go into `carried_actors` (`C_game+0x140`), the inventory comes back | `0x005f8c99` .. `0x005f8e43` |
| place | position and direction of the request are turned by the world matrix of the entry frame; without that frame the actor keeps its old place | `0x005f8e8c` .. `0x005f8fe5` |
| wake up | car: seats, sounds, lights, radar, speed limiter; player: colliders, animation machine, controls | `0x005f901c` .. `0x005f9338` |
| register | both go into `actors` and into `active_actors` of the game; player, camera and health are set | `0x005f933f` .. `0x005f9448` |
| speed | a car gets `car_reset` with the requested speed, at 0 it is settled as well, below 0 the step is left out | `0x005f9470` .. `0x005f94f0` |

`car_reset` gets 1 as its second argument, so a carried car with a speed of 0 or more arrives with its
damage and its shape repaired. At the end both slots of `g_new_mission_actors` are NULL.

## 8. PC vs PS2

PS2 class `C_mission`; the static object is at `0x00509b10`, constructed by `__sinit_Main.cpp` in
the same lockstep slot as the PC's. `engine_new_mission` is the PS2's `InternMissionInit__Fv`
(`Game-ghidra.exe.functions.md`). `mission_get_game` has no PS2 method: the PS2 reads
`act_mission+0x20` inline wherever the PC calls the accessor, and the seven `0x005c86xx` and the
settings accessors are likewise PS2 inline code (the PS2 writes `C_mission+0xcbc..+0xcd4`
directly).

### 8a. What the ctor / dtor diff established

**Constructor.** Both zero the leading dword, construct the member vectors, and write the six
settings defaults. The PC writes `1.0f, 1.0f, 2, 2, 3, 2` at `+0x90/+0x94/+0x9c/+0xa0/+0xa4/+0xa8`;
the PS2 writes the same six values at `+0xcbc/+0xcc0/+0xcc8/+0xccc/+0xcd0/+0xcd4`. That reproduces
the `+0x9c ↔ +0xcc8` and `+0xa8 ↔ +0xcd4` pairs the weather / hydrant detail evidence produces from
a completely different argument, an independent confirmation of both.

**Destructor.** Both call an un-init helper first and then free every member vector in
**descending offset order**: PC `0xd0, 0xc0, 0xb0, 0x84, 0x58, 0x48, 0x38, …`; PS2 `0xd50, 0xd38,
0xd08, 0xcfc, 0xcf0, 0xce4, 0xcd8, 0xcb0, … 0x4c`.

### 8b. The offset delta is the PS2's embedded particle manager

The two field maps differ by a constant `0xc2c` in the tail, and that number has a cause: **PS2
`C_mission` embeds a `C_ParticleManager` at `+0x64`**, spanning to about `+0xcb0`
(`__ct__17C_ParticleManagerFv((int)param_1 + 100)` in the constructor,
`__dt__17C_ParticleManagerFv(iVar2 + 100, …)` in the destructor). The PC has no such member: its
particle manager is the pointer at `+0x6c` (`structs/particle.md`). Below `+0x64` the two maps
agree up to the PS2's `C_game` at `+0x20` (PC `+0x24`); above it they do not. Do **not** rebase a
PS2 `C_mission` offset onto the PC by a constant.

### 8c. The new-mission request block

The PS2 symbol table names every global of the request block (§7a), with sizes, and the PC layout
matches field for field:

| PC name | PS2 symbol |
|---|---|
| `g_new_mission_rot_dir` | `NewMission_ROT` |
| `g_new_mission_rot_up` | `NewMission_ROT` + `0x10` |
| `g_new_mission_pos` | `NewMission_POS` |
| `g_new_mission_entry` | `NewMission_ENTRY` |
| `g_reload_pending` | `ActiveNewMission` |
| `g_new_mission_name` | `NewMission` |
| `g_new_mission_actors` | `NewMissionActors` |
| `g_new_mission_speed_kmh` | `NewMissionSpeed` |

The PS2 gives `NewMission_ROT` a size of 32 and `NewMissionActors` a size of 8; the PC's
`SetDir3(dir, up)` call and the script arm's loop bound prove the same splits independently.

### 8d. Three read helpers inlined on the PC

`ReadVector3__FR7C_chunk`, `ReadQuatOld__FR7C_chunk` and `ReadBBoxOld__FR7C_chunkR8I3D_bbox` have
`OpenBin` as their only caller, and each reads one value and closes the chunk. At the same
frame-record chunk ids `mission_open_bin` does exactly that inline: `0x0020`, `0x0026`, `0x002c`
and `0x002d` read 12 bytes, `0x0022` reads 16 and `0x4050` reads `0x18`, each followed by
`chunk_leave`. The PS2's one further `ReadVector3` site reads sub-chunks `0x001d` / `0x001e` of
chunk `0xB100` on an `'EMTR'` visual; the PC skips `0xB100` and no shipped scene contains it
(§6a). The PS2 helpers exist for its own layout: its vectors are 16 bytes (`ReadVector3` widens 12
to 16), it keeps a quaternion's `w` last (`ReadQuatOld` turns the file's `(w, x, y, z)` into
`(x, y, z, w)`, while the PC copies the 16 bytes as read), and its bounding box holds two 16-byte
corners (`ReadBBoxOld` reads twice, the PC once).

### 8e. The frames-ref buffer is a CONTAINER difference

The PS2 keeps a `C_mission` member `vector<I3D_frame *>` and clears it with
`ClearFramesRefBuff__9C_missionFv`. The PC keeps **no such member**: `mission_open_bin` builds a
**stack-local `std::map<C_str, I3D_frame *>`**, indexes every scene frame by name into it while
reading the file, and destroys it before returning. That map is the entire `frame_map_*` family
(§3d), 18 functions, whose single-owner census is what earns them a family name rather than a
generic red-black-tree one (`Game-ghidra.exe.functions.md`, the frame-name-map section). A banner
marks the absent rank inside `mission_close`.

### 8f. The new-mission transition needs two PS2 functions the PC does not

At the rank between the teardown and the reopen (§7b), PS2 `InternMissionInit__Fv` calls
`InternMission_Vykur__Fv`; `C_game::Init` later calls `InternMission_Spolkni__Fv`. Both are
**PS2-port-only**, measured over a closed set:

* their private API `C_car::DamageDeformGetSize` / `DamageDeformSave` / `DamageDeformLoad` has
  **exactly three callsites in the whole PS2 image, and all three are this pair**;
* the PC has no `C_car`-level deform trio at all, and the complete caller set of the `C_Vehicle`
  ones is `car_save_game_get_size` / `_save` / `_load` plus `vehicle_settle`, none in the
  mission-transition path;
* `Vykur` calls `SchovejPero__7C_human` and `Spolkni` calls `VystrcPero__7C_human`, the
  PS2-port-only model teardown / rebuild pair.

**The cause is the model cache.** `Spolkni` asks the driver for a fresh `I3D_model`, evicts the
stale cache entry and re-opens by the saved name before restoring the deformation, because the PS2
flushes its model cache between city parts. The PC keeps the object alive and re-parents its
frame, so there is nothing to serialise. A banner marking the absent rank sits in
`engine_new_mission` in the decomp.

`InternMissionInit_InterCity__FR11G_Inventory` is PS2-only for the ordinary reason: one caller,
gated on the InterCity flag, every distinctive callee `InterCity_*`. Two PS2 **free** functions of
the band are PS2-only on the same argument: `ReleaseUniqueTextures__Fv` (its state is
`inter_city_texture`) and `DelPicaModelDel__Fv`. `MC_DeleteData` / `MC_LoadData` / `MC_Format`,
immediately before the constructor, are the memory-card layer.

### 8g. The 33 PS2 methods with no PC counterpart

`InterCity` appears 127 times on the PS2 and **0** times on the PC: the city-part streaming
subsystem is PS2-port-only.

| PS2 VA | PS2 method | Why there is no PC function |
|---|---|---|
| 0x00387240 | `ClearFramesRefBuff__9C_missionFv` | the PC keeps the frames as a stack-local map in `mission_open_bin` (§8e) |
| 0x00388aa0 | `InterCity_Prebuffering__9C_missionFPc` | the InterCity subsystem |
| 0x00389130 | `InterCity_Init__9C_missionFPc` | the InterCity subsystem |
| 0x00389dd0 | `InterCity_PicaDelActors__9C_missionFv` | the InterCity subsystem |
| 0x00389e50 | `InterCity_Done__9C_missionFv` | the InterCity subsystem |
| 0x0038a070 | `InterCity_GameInit__9C_missionFv` | the InterCity subsystem |
| 0x0038a420 | `InterCity_GameDone__9C_missionFv` | the InterCity subsystem |
| 0x0038a4c0 | `InterCity_GameDoneInGameDone__9C_missionFv` | the InterCity subsystem |
| 0x0038a8e0 | `InterCity_ActorsToMission__9C_missionFb` | the InterCity subsystem |
| 0x0038b5f0 | `InterCity_ActorsFromMission__9C_missionFv` | the InterCity subsystem |
| 0x0038b660 | `InterCity_ChangeMission__9C_missionFv` | the InterCity subsystem |
| 0x0038bd50 | `InterCity_SetMissionName__9C_missionFPc` | the InterCity subsystem |
| 0x0038bd60 | `InterCity_RepairDirName__9C_missionFPc` | the InterCity subsystem |
| 0x0038bde0 | `InterCity_AddGlobalActor__9C_missionFP7C_actor` | the InterCity subsystem |
| 0x0038be70 | `InterCity_DelGlobalActor__9C_missionFP7C_actor` | the InterCity subsystem |
| 0x0038bed0 | `IsInterCityGlobalActor__9C_missionFP7C_actor` | the InterCity subsystem; its PS2 call in `FrmActBuff_StoreActor` has no PC counterpart, and a banner marks the rank in `mission_actor_cache_store` |
| 0x0038bf20 | `LoadFQLPath__9C_missionFv` | the FQL path / index family: `mission_open` calls nothing at the rank where the PS2 `Open` calls `OpenFQLFile` |
| 0x0038bfc0 | `UnloadFQLPath__9C_missionFv` | the FQL family |
| 0x0038bff0 | `GetFQLPath__9C_missionFPc` | the FQL family |
| 0x0038c0c0 | `LoadAnimationPath__9C_missionFv` | the same family, animation half |
| 0x0038c160 | `UnloadAnimationPath__9C_missionFv` | the same family, animation half |
| 0x0038c190 | `GetAnimationPath__9C_missionFPc` | the same family, animation half |
| 0x0038c260 | `InterCity_SaveLoadInit__9C_missionFv` | the InterCity subsystem |
| 0x0038c2d0 | `InterCity_SaveLoadDone__9C_missionFv` | the InterCity subsystem |
| 0x0038c3b0 | `InterCity_RepairActorActState__9C_missionFv` | the InterCity subsystem |
| 0x0038c550 | `InterCity_AddTempAct__9C_missionFP7C_actor` | the InterCity subsystem |
| 0x0038c5e0 | `InterCity_DelTempAct__9C_missionFP7C_actor` | the InterCity subsystem |
| 0x0038c640 | `InterCity_TickTempAct__9C_missionFv` | the InterCity subsystem |
| 0x0038c890 | `Garage_AddCar__9C_missionFP5C_car` | the PC has a `garage_*` family in its own unit; not searched against it (Open item 1) |
| 0x0038c9b0 | `Garage_DelCar__9C_missionFP5C_car` | as `Garage_AddCar` |
| 0x0038cde0 | `Freeride_ChangeCar__9C_missionFP5C_carUi` | as `Garage_AddCar` |
| 0x0038d710 | `OpenFQLFile__9C_missionFPc` | the FQL family |
| 0x0038d790 | `CloseFQLFile__9C_missionFv` | the FQL family |

The grouping is an inventory by family; no single method of it was body-read to a verdict.

## 9. Related

- `structs/app_bootstrap.md` — `Main.cpp`, the static object's host, and the settings mirror.
- `structs/game.md` — the `C_game` at `+0x24`.
- `structs/i3d_frame.md` — the `I3D_scene` at `+0x10` and the frame types the scene file uses.
- `structs/actor.md` — the net-GUID stamp and `folded_get_dword_0x10`.
- `structs/i3d_cache.md` — the item-vector helpers `mission_close` and `mission_uninit` call.
- `structs/chunk.md` — the scene file's chunk reader.
- `structs/uv_scroll.md`, `structs/web_path.md`, `structs/roads.md`, `structs/particle.md` — the
  sub-objects.
- `structs/inventory.md` — the inventory block `engine_new_mission` carries across.

## 10. Open items

1. **`Garage_AddCar` / `Garage_DelCar` / `Freeride_ChangeCar` (§8g)** have not been searched
   against the PC `garage_*` family.
2. **In game: the fade-in.** Streamed-in city geometry should fade up over about 0.7 s rather than
   popping (`mission_fade_in_object`, §5b).
3. **In game: scene-placed cars.** A car placed by the scene `.bin` should survive a mission change
   while one spawned by script should not: the `C_actor+0x66` `scene_placed` flag (§5c and
   `structs/actor.md`).
