# The racing classes — `C_racing` and the objects it owns

**Created** 2026-08-16 07:38 +0200 · **Modified** 2026-12-30 14:00 +0100

One translation unit holds **six classes** plus the free comparators; all six are **non-polymorphic on both builds** (`__vt__` count 0
for every one). A second unit holds the optimal-line segments (§12). Subsystem write-up, with what shipped, what was cut, the file
formats and the mod: `basic/artifacts/racing.md`. The entity class that goes with these: `structs/racecam.md`.

**Naming.** `racing_` / `circuit_` / `champ_circuit_` / `championship_` / `opponent_` / `best_time_` map the PS2 class tags
`8C_racing`, `9C_circuit`, `15C_champ_circuit`, `14C_championship`, `10C_opponent`, `11C_best_time` onto lowercase subsystem prefixes.
Free functions of the unit take `race_`. `racing_optimal_segment_` extends `racing_`, so anything that selects `C_racing`'s methods by
`startswith("racing_")` pulls `racing_optimal_segment_ctor` in unless the longer prefix is excluded.

| | |
|---|---|
| PC prefix | `racing_optimal_segment_`, `champ_circuit_`, `championship_`, `best_time_`, `opponent_`, `circuit_`, `racing_`, `race_` |
| PC kind (`+0x10`) | - |
| PC vtable | - |
| PC base class | - |
| PC instance size | `C_racing` `0x428` (`race_mission6_init`, `net_host_session_start`); `C_opponent` `0x198`; `C_circuit` `0xdc`; `C_championship` `0xe0`; `C_champ_circuit` `0x74`; `C_racing_gate` `0x2c`; `C_best_time` `0x28`; `C_racing_optimal_segment` `0xa8` |
| PC constructor | `racing_ctor`, `circuit_ctor`, `championship_ctor`, `champ_circuit_ctor`, `opponent_ctor`, `opponent_ctor_with_id`, `best_time_ctor`, `racing_optimal_segment_ctor` |
| PC translation unit | `[0x0060b740, 0x00617a60)`, guard to guard, 131 starts, all named; the segment unit `[0x005c9720, 0x005ca290)` |
| PS2 class | `C_racing` (tag `8C_racing`), 63 methods; `C_opponent` (`10C_opponent`), 30; `C_circuit` (`9C_circuit`), 14; `C_championship` (`14C_championship`), 11; `C_champ_circuit` (`15C_champ_circuit`), 13; `C_best_time` (`11C_best_time`), 1; `C_racing_osegment` (`17C_racing_osegment`), 1 |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

Each record holds every offset its class's code accesses; those with no recovered meaning are listed in Open item 1. The vectors are MSVC `std::vector`:
an allocator byte, then begin, end and capacity.

**Why these counts.** `entrants` holds 20 pointers and `racers` 21, the entrants plus the player, as many as `C_championship` has
standings slots; `net_session_add_ai_racer` refuses at `0x15`. `segment_banks`, `class_time_min` and `class_time_max` hold 7 because
`racing_get_segment_id_for_car` returns a car performance class 0..6. `winners_actors` and `winners_models` hold 6: the top three of
the winners' scene, one car and one driver each (`racing_spawn_winners_scene`, frames `FMVZavod0%i` and `FMVcar0%i`).
`final_positions` has one slot per standings row. Behind both class tables of `C_circuit` lies room for an eighth class (`+0x88`, `+0xa8`);
`circuits.def` has a value for it, `circuit_ctor` copies 7. `pts` and `speed` of a segment hold 10 points per stretch of racing line.

### 1a. `C_racing`

```c
typedef struct C_racing {  // the singleton, g_racing at 0x006f958c
    /* +0x00 */ uint8_t unread_00; // [U] racing_game_init stores 0; no reader (class census)
    /* +0x01 */ uint8_t race_active; // [H] 1 for the life of the race scene; gates the net handler's racer events
    /* +0x02 */ uint8_t results_visible; // [H] racing_toggle_results_visibility flips it, racing_get_results_visibility reads it
    /* +0x03 */ uint8_t mission6_race; // [H] 1 from race_mission6_init: the mission-6 race rules (§2a)
    /* +0x04 */ uint8_t rerun_race; // [H] race_run reloads the circuit and races again while it is set
    /* +0x08 */ std::vector<C_circuit *> circuits; // [H] one per record of circuits.def; 11 ship
    /* +0x18 */ std::vector<C_championship *> championships; // [H] one per record of championship.def; 7 ship
    /* +0x28 */ E_race_menu_mode menu_mode; // [H] 1 championship, 2 single race and mission 5, 3 replay
    /* +0x2c */ E_race_mode race_mode; // [H] 1 practice, 2 qualifying, 3 race
    /* +0x30 */ C_circuit * current_circuit; // [H] the track being raced
    /* +0x34 */ C_champ_circuit * current_round; // [H] the round being raced
    /* +0x38 */ C_championship * current_championship; // [H] written by racing_set_current_champ
    /* +0x3c */ uint32_t difficulty; // [H] 0 to 4 (§5d); 1 in mission 5
    /* +0x40 */ C_opponent player_entrant; // [H] the player's entrant, embedded (§1b)
    /* +0x1d8 */ C_opponent * entrants[20];   // [H] the AI entrants; see the array note below
    /* +0x228 */ C_opponent * racers[21];   // [H] the live racers, in standings order: 20 entrants and the player
    /* +0x27c */ uint32_t total_laps; // [H] the race's total lap count; ctor 3
    /* +0x280 */ uint32_t saved_total_laps; // [H] total_laps saved by race_menu_run, restored by racing_end_race
    /* +0x284 */ uint32_t entrant_count; // [H] excludes the player's entrant
    /* +0x288 */ uint32_t racer_count; // [H] live racers; not interchangeable with entrant_count
    /* +0x28c */ uint32_t standings_count; // [H] rows of racers the results tables walk
    /* +0x290 */ uint32_t race_time_ms; // [H] elapsed race time
    /* +0x294 */ uint32_t pause_stamp; // [H] set by racing_pause_clock_begin, read by racing_pause_clock_end
    /* +0x298 */ uint32_t race_start_stamp; // [H] timeGetTime when the countdown ends
    /* +0x29c */ uint32_t tick_accum_ms; // [H] gate-check accumulator
    /* +0x2a0 */ uint32_t tick_period_ms; // [H] ctor 200; 1000 once a race runs
    /* +0x2a4 */ E_race_phase phase; // [H] 0 countdown, 1 racing, 2 and 3 waits before a network race
    /* +0x2a8 */ uint32_t countdown_step; // [H] 0 to 3 on the HUD; the race starts at 4
    /* +0x2ac */ uint32_t wrong_way_stamp; // [H] stamped when the player drives away from the gate; HUD bit 0x800000 after 5001 ms
    /* +0x2b0 */ uint32_t bonus_car; // [H] the car a won championship awards, unlocked on CONTINUE
    /* +0x2b4 */ uint8_t mirror_track; // [H] the mirrored track: the %s mirror scene and mrsegm%i.sav
    /* +0x2b5 */ uint8_t replay_playback; // [H] 1 while a replay plays; race_run picks the replay mode from it
    /* +0x2b6 */ uint8_t segment_learn; // [H] gates the commit in racing_finish_segment_and_advance
    /* +0x2b7 */ uint8_t damage_enabled; // [H] ctor 1; racing_set_damage_enabled
    /* +0x2b8 */ uint32_t race_camera_racer; // [H] racing_set_race_camera_index clamps into it
    /* +0x2bc */ uint32_t race_camera_timer; // [H] the cycle timer
    /* +0x2c0 */ uint32_t race_camera_dwell; // [H] 10000 ms for a running racer, 1000 ms for a retired one
    /* +0x2c4 */ S_segment_bank segment_banks[7]; // [H] one per car performance class (§1j, §12a)
    /* +0x334 */ C_racing_optimal_segment segment_scratch; // [H] the record being recorded (§1i)
    /* +0x3dc */ uint32_t segment_index; // [H] the recorder's current segment
    /* +0x3e0 */ uint32_t point_cursor; // [H] the recorder's point write cursor
    /* +0x3e4 */ S_vector last_sample_pos; // [H] the last sampled car position
    /* +0x3f0 */ C_actor *winners_actors[6]; // [H] the winners' scene actors
    /* +0x408 */ I3D_model * winners_models[6]; // [H] their models
    /* +0x420 */ uint32_t power_accum_ms; // [H] driver-power update accumulator
    /* +0x424 */ uint32_t power_period_ms; // [H] ctor 200; 1000 once a race runs
} C_racing;
```

### 1b. `C_opponent`

```c
typedef struct C_opponent {  // 0x198 bytes
    /* +0x00 */ char name[32];   // [H] the driver's display name; opponent_ctor copies Tommy Angelo
    /* +0x20 */ uint32_t driver_model; // [H] ctor default 0x3a; racing_add_racer_for_player copies S_net_peer.driver_model here
    /* +0x24 */ int32_t entrant_id; // [H] packed car id: car row in the low 16 bits, colour in the top byte; -1 none
    /* +0x28 */ C_car * car; // [H] the racer's car
    /* +0x2c */ C_player * player; // [H] set only for the player's entrant
    /* +0x30 */ I3D_model * car_model; // [H] released by opponent_game_done
    /* +0x34 */ I3D_model * driver_model_rig; // [H] released by opponent_game_done
    /* +0x38 */ int32_t qualify_time; // [H] ms; 0 from the constructors, -1 no time
    /* +0x3c */ uint32_t lap_start_ms; // [H] the race time at the line; lap time = now - this
    /* +0x40 */ uint32_t unused_40; // [U] no access; no reader (class census)
    /* +0x44 */ uint8_t place_settled; // [H] 1 once the racer has a place, finished or out (§8e)
    /* +0x45 */ uint8_t start_crossing; // [H] while set, a finish crossing adds no lap
    /* +0x46 */ uint8_t timed_lap; // [H] while set, a finish crossing runs racing_test_best_lap
    /* +0x47 */ uint8_t rebuild_path; // [H] set => opponent_tick_overtake rebuilds the driver path, then clears it
    /* +0x48 */ C_driver * driver; // [H] opponent_tick deletes it when the car dies
    /* +0x4c */ float zone_t; // [H] 0 at the previous gate's line, 1 at the current gate's
    /* +0x50 */ S_net_peer * session_player; // [H] a human player's session record; PC only
    /* +0x54 */ S_net_ai_slot * session_ai_slot; // [H] an AI opponent slot; PC only
    /* +0x58 */ int32_t race_camera_index; // [H] the race camera the player of a network race watches after the finish; -1 none
    /* +0x5c */ C_racing_gate * current_gate; // [H] the gate the racer is heading for
    /* +0x60 */ uint8_t is_player; // [H] 1 on the player's entrant: opponent_game_init builds a C_player
    /* +0x64 */ uint32_t position; // [H] 1-based race position after each sort
    /* +0x68 */ uint32_t finish_place; // [H] 1-based, 0 none yet (§8e)
    /* +0x6c */ uint32_t lap; // [H] the lap counter
    /* +0x70 */ C_best_time * new_lap_record; // [H] the record this racer added to the best-lap table
    /* +0x74 */ C_best_time * new_race_record; // [H] the record this racer added to the best-race table
    /* +0x78 */ uint32_t best_lap_ms; // [H] the racer's own best lap
    /* +0x7c */ uint32_t lap_time; // [H] current lap or finish time; zeroed by opponent_set_death
    /* +0x80 */ uint8_t retired; // [H] out of the race; race_compare_position and race_compare_qualification_time put it last
    /* +0x84 */ uint32_t stuck_ms; // [H] ms the car has not stood on its wheels (§8e)
    /* +0x88 */ uint32_t recover_timer; // [H] both constructors seed 0
    /* +0x8c */ uint32_t recover_period; // [H] 200, then 1000
    /* +0x90 */ uint8_t recover_step; // [H] shown on the HUD start flag for the player's entrant; step 4 restores collisions
    /* +0x94 */ S_car_node overtake_node_a; // [H] the first overtaking path node, 0x70 bytes
    /* +0x104 */ S_car_node overtake_node_b; // [H] the second overtaking path node, 0x70 bytes
    /* +0x174 */ C_car * overtake_target; // [H] the car being overtaken
    /* +0x178 */ E_overtake_dir overtake_dir_bit; // [H] the overtaking direction in work, 0 none (§8d)
    /* +0x17c */ E_overtake_dir overtake_reject_mask; // [H] the directions rejected in this call, the same bits
    /* +0x180 */ uint8_t overtake_advance_count; // [H] counts to 2 during an overtake
    /* +0x181 */ uint8_t overtake_skip_count; // [H] path nodes to search back on ending
    /* +0x184 */ uint32_t overtake_rejoin_index; // [H] the route node after the inserted pair
    /* +0x188 */ uint32_t overtake_saved_index; // [H] the driver route index restored on ending
    /* +0x18c */ float overtake_start_dist_sq; // [M] squared distance to the target at the start; no reader (class census)
    /* +0x190 */ uint32_t overtake_scan_index; // [H] route cursor of the forward scan
    /* +0x194 */ I3D_frame * start_frame; // [H] the grid frame start%i
} C_opponent;
```

### 1c. `C_circuit`

```c
typedef struct C_circuit {  // 0xdc bytes, one per record of tables/circuits.def
    /* +0x00 */ char name[32];   // [H] the display name
    /* +0x20 */ char mission_name[32];   // [H] the mission folder: mission_open, the mirror scene, tree.klz
    /* +0x40 */ std::vector<C_racing_gate *> gates; // [H] element 0 is the start and finish line
    /* +0x50 */ E_race_lock_state lock_state; // [H] 0 won, 1 open, 2 locked; anything but 2 is selectable
    /* +0x54 */ std::vector<C_best_time *> best_times; // [H] the best-lap table, at most 12
    /* +0x64 */ uint32_t unused_64; // [U] no access; no reader (class census)
    /* +0x68 */ uint32_t default_opponent_count; // [H] opponents of a race without a set number; record +0x40 of circuits.def
    /* +0x6c */ uint32_t class_time_min[7]; // [H] qualifying time per car class, MIN
    /* +0x8c */ uint32_t class_time_max[7]; // [H] qualifying time per car class, MAX
    /* +0xac */ std::vector<C_web_node *> left_line; // [H] the left racing line, from web node 2 on
    /* +0xbc */ std::vector<C_web_node *> right_line; // [H] the right racing line, from web node 3 on
    /* +0xcc */ std::vector<S_race_cam *> race_cams; // [H] the camera nodes
} C_circuit;
```

### 1d. `C_racing_gate`

```c
typedef struct C_racing_gate {  // 0x2c bytes, linked into a ring
    /* +0x00 */ C_web_node *track_node;   // [H] one end of the gate line
    /* +0x04 */ C_web_node *outer_marker; // [H] the node with one connection, the other end
    /* +0x08 */ S_vector midpoint;        // [H] the midpoint of the two nodes
    /* +0x14 */ C_racing_gate *next;      // [H] ring link
    /* +0x18 */ C_racing_gate *previous;  // [H] ring link
    /* +0x1c */ uint32_t number;          // [H] the index in the gate vector
    /* +0x20 */ uint8_t  prints_time;     // [H] prints the checkpoint time
    /* +0x24 */ uint32_t split_time;      // [H] the stored split time
    /* +0x28 */ float    to_next;         // [H] the distance to the next gate's midpoint
} C_racing_gate;
```

### 1e. `C_championship`

```c
typedef struct C_championship {  // 0xe0 bytes, one per record of tables/championship.def
    /* +0x00 */ S_standing standings[21];   // [H] {C_opponent *, points}, stride 8
    /* +0xa8 */ uint32_t index; // [H] the constructor's argument; no reader (class census)
    /* +0xac */ std::vector<C_champ_circuit *> rounds; // [H] the rounds
    /* +0xbc */ std::vector<S_roster_entry *> roster; // [H] the opponents: car and driver name (§1l)
    /* +0xcc */ E_race_lock_state progress; // [H] 0 won, 1 open, 2 locked
    /* +0xd0 */ uint32_t difficulty; // [H] ctor 1; racing_set_current_champ copies it to C_racing +0x3c
    /* +0xd4 */ uint32_t opponent_count; // [H] from record +0x04 of championship.def
    /* +0xd8 */ uint32_t car_mask; // [H] the cars allowed, record +0x0c
    /* +0xdc */ uint32_t bonus_car; // [H] the car awarded on winning, record +0x10
} C_championship;
```

### 1f. `C_champ_circuit`

```c
typedef struct C_champ_circuit {  // 0x74 bytes, one per round
    /* +0x00 */ C_circuit * circuit; // [H] the track; not owned, the circuits live in C_racing's vector
    /* +0x04 */ uint8_t positions_valid; // [H] the positions-valid flag
    /* +0x08 */ E_race_lock_state lock_state; // [H] 0 won, 1 open, 2 locked; champ_circuit_set_lock_state mirrors it into the C_circuit
    /* +0x0c */ uint32_t final_positions[21];   // [H] the final positions
    /* +0x60 */ uint32_t lap_count; // [H] the round's lap count; ctor 3
    /* +0x64 */ std::vector<C_best_time *> best_races; // [H] the best-race table, at most 10
} C_champ_circuit;
```

### 1g. `C_best_time`

```c
typedef struct C_best_time {  // 0x28 bytes
    /* +0x00 */ char     name[32];        // [H] the holder; default mafia test driver
    /* +0x20 */ uint32_t time;            // [H] the lap time
    /* +0x24 */ uint32_t car_id;          // [H] the car
} C_best_time;
```

### 1h. `S_race_cam`

```c
typedef struct S_race_cam {  // 12 bytes
    /* +0x00 */ C_web_node *node;         // [H] the camera node
    /* +0x04 */ C_racing_gate *gate_a;    // [H] the first of its two gates
    /* +0x08 */ C_racing_gate *gate_b;    // [H] the second of its two gates
} S_race_cam;
```

### 1i. `C_racing_optimal_segment`

```c
typedef struct C_racing_optimal_segment {  // 0xa8 bytes
    /* +0x00 */ S_vector pts[10];         // [H] gate-crossing points along the racing line
    /* +0x78 */ float   speed[10];        // [H] the car's speed at each point; seeded 1000.0
    /* +0xa0 */ uint32_t count;           // [H] points actually recorded
    /* +0xa4 */ int32_t  time_ms;         // [H] elapsed ms for this stretch; -1 never recorded
} C_racing_optimal_segment;
```

### 1j. `S_segment_bank` — one bank of optimal segments, 0x10 bytes

A `std::vector<C_racing_optimal_segment *>`: `racing_ctor` builds the seven banks with
`crt_ehvec_ctor(gif_vector_ctor)`, `racing_create_segments` / `racing_load_segments` append records,
`racing_clear_segments` deletes them.

```c
typedef struct S_segment_bank {              // 0x10 bytes; C_racing + 0x2c4, seven of them
    /* +0x00 */ uint8_t alloc;               // [H] the empty allocator
    /* +0x04 */ C_racing_optimal_segment **begin; // [H] first record pointer
    /* +0x08 */ C_racing_optimal_segment **end;   // [H] one past the last
    /* +0x0c */ C_racing_optimal_segment **cap;   // [H] end of the storage
} S_segment_bank;
```

### 1k. `S_standing` — one line of the championship table

`C_championship.standings` holds one per entrant; `racing_fill_champ_results` sorts them by points.

```c
typedef struct S_standing {              // 0x8 bytes
    /* +0x00 */ C_opponent *opponent;           // [H] the entrant, 0 = empty line
    /* +0x04 */ int32_t points;                 // [H] points so far
} S_standing;
```

### 1l. `S_roster_entry` — one opponent of a championship

```c
typedef struct S_roster_entry {  // 0x8 bytes
    /* +0x00 */ uint32_t car_id; // [H] packed car id of the opponent
    /* +0x04 */ uint32_t name_index; // [H] row of the driver names
} S_roster_entry;
```

### 1m. `S_circuit_def` — one record of `tables\circuits.def`

```c
typedef struct S_circuit_def {  // 0x88 bytes; 11 ship
    /* +0x00 */ char name[32]; // [H] display name
    /* +0x20 */ char mission_name[32]; // [H] mission folder
    /* +0x40 */ uint32_t opponent_count; // [H] opponents of a race that does not name a number
    /* +0x44 */ uint32_t unread_44; // [U] file data; no reader (racing_load_circuits, the only accessor)
    /* +0x48 */ uint32_t class_time_min[7]; // [H] shortest qualifying time per car class, ms
    /* +0x64 */ uint32_t unread_64; // [U] file data, an eighth class; no reader (circuit_ctor copies 7)
    /* +0x68 */ uint32_t class_time_max[7]; // [H] longest qualifying time per car class, ms
    /* +0x84 */ uint32_t unread_84; // [U] file data, an eighth class; no reader (circuit_ctor copies 7)
} S_circuit_def;
```

### 1n. `S_championship_def` — one record of `tables\championship.def`

```c
typedef struct S_championship_def {  // 0xb8 bytes; 7 ship
    /* +0x00 */ uint32_t id; // [H] goes to C_championship.index
    /* +0x04 */ uint32_t opponent_count; // [H] opponents, 7 in every shipped record
    /* +0x08 */ uint32_t unread_08; // [U] file data; no reader (racing_load_champs, the only accessor)
    /* +0x0c */ uint32_t car_mask; // [H] the car classes allowed
    /* +0x10 */ uint32_t bonus_car; // [H] packed id of the prize car
    /* +0x14 */ uint32_t round_count; // [H] rounds, 1 or 3 in the shipped records
    /* +0x18 */ uint32_t round_circuits[10]; // [H] circuit id per round
    /* +0x40 */ uint32_t round_laps[10]; // [H] laps per round
    /* +0x68 */ uint32_t roster_cars[10]; // [H] packed car id per opponent
    /* +0x90 */ uint32_t roster_names[10]; // [H] row of the driver names per opponent
} S_championship_def;
```

## 2. Field evidence

Offsets of an embedded record are in the record's own table. The cells come from a register-tag census of each class's functions, plus the outside users named in the old witness notes.

### 2a. `C_racing`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | unread_00 | U | `racing_game_init` | - | stores 0; no reader (class census, and no `g_racing + 0` load in the decomp); the `gif_vector_ctor` stores at `+0x00` are `segment_banks` elements (§3a) |
| +0x1 | race_active | H | `racing_game_done`, `racing_game_init`, `net_session_handle_event_msg` | `net_session_handle_event_msg` | `racing_game_init` 1, `racing_game_done` 0, the handler's setting arm 0 clears it; the handler applies its four racer-event arms only while it is set |
| +0x2 | results_visible | H | `racing_game_init`, `racing_toggle_results_visibility` | `racing_get_results_visibility`, `racing_toggle_results_visibility` | - |
| +0x3 | mission6_race | H | `racing_ctor`, `race_mission6_init` | `game_done`, `game_tick`, `gui_race_results_tick`, `race_game_loop`, `race_mission6_execute_loop`, `racing_generate_opponents`, `racing_init_racers`, `racing_tick` | ctor 0, `race_mission6_init` 1. While set: car `0x2b` for entrant 0, the grid by index, the player's qualifying time 5, the player's driver dropped at the start, no winners scene, RETRY RACE disabled, and `game_done` frees `g_racing` |
| +0x4 | rerun_race | H | `racing_ctor`, `racing_end_race`, `racing_game_init`, `race_run` | `race_game_loop`, `race_run` | 0 from the ctor and `racing_game_init`; `racing_end_race` sets 1 on RETRY RACE, SHOW REPLAY and a finished qualifying; `race_run` reloads the circuit and runs the race again while it is set |
| +0x8 | circuits | H | `racing_ctor`, `racing_dtor`, `racing_load_circuits` | `racing_dtor`, `racing_load_circuits`, `racing_ctor`, `racing_get_circuit`, `racing_get_current_circuit_id`, `racing_load_best_times`, `racing_save_best_times`, `gui_mp_lobby_tick`, `gui_race_setup_tick`, `net_session_handle_event_msg`, `race_mission6_init` | `racing_load_circuits` fills it, `racing_get_circuit` indexes it, `racing_dtor` frees it |
| +0x18 | championships | H | `racing_ctor`, `racing_dtor`, `racing_load_champs` | `racing_ctor`, `racing_dtor`, `racing_end_race`, `racing_get_current_champ_id`, `racing_load_champs_profile`, `racing_save_champs_profile`, `racing_load_champs`, `gui_race_champ_select_ctor`, `gui_race_champ_select_tick`, `gui_race_championship_ctor`, `gui_race_championship_tick`, `gui_race_root_open_championship`, `net_session_handle_event_msg` | `racing_load_champs` fills it, `racing_dtor` frees it |
| +0x28 | menu_mode | H | `race_mission6_init`, `gui_race_root_tick`, `race_menu_run`, `net_host_session_start`, `net_session_handle_event_msg` | `racing_can_run_race`, `racing_do_gates`, `racing_end_race`, `racing_tick`, `gui_mp_lobby_tick`, `gui_race_car_maker_ctor`, `gui_race_car_model_ctor`, `gui_race_results_ctor`, `race_game_loop`, `race_run`, `net_session_handle_event_msg` | `E_race_menu_mode` (§5a); not set by the constructor |
| +0x2c | race_mode | H | `race_menu_run`, `race_mission6_init`, `racing_ctor`, `racing_end_race`, `racing_load_replay_setup`, `net_host_session_start`, `net_session_handle_event_msg` | `racing_do_gates`, `racing_end_race`, `racing_init_racers`, `racing_save_replay_setup`, `racing_tick`, `gui_race_champ_results_ctor`, `gui_race_results_ctor`, `race_game_loop`, `race_run`, `net_session_handle_event_msg` | `E_race_mode` (§5a); the constructor stores 0 |
| +0x30 | current_circuit | H | `racing_ctor`, `racing_set_current_champ_circuit`, `racing_set_current_circuit` | `racing_activate_racers`, `racing_can_run_race`, `racing_create_segments`, `racing_do_gates`, `racing_game_done`, `racing_game_init`, `racing_generate_opponents`, `racing_generate_qualification`, `racing_get_current_circuit`, `racing_get_current_circuit_id`, `racing_get_distance_by_gates`, `racing_init_racers`, `racing_load_segments`, `racing_record_segment_points`, `racing_save_segments`, `racing_test_all_gates`, `racing_test_best_lap` | `racing_get_current_circuit` returns it; `racing_do_gates` and `racing_get_distance_by_gates` index its gate vector through it |
| +0x34 | current_round | H | `racing_ctor`, `racing_set_current_champ_circuit` | `racing_can_run_race`, `racing_end_race`, `racing_fill_champ_results`, `racing_is_last_champ_circuit`, `racing_test_best_race`, `racing_tick` | `racing_fill_champ_results` stops summing points at it; `racing_tick` reads its `+0x04`; the championship launch and results screens list its `+0x68` best-race table (`structs/racing_menus.md` §9) |
| +0x38 | current_championship | H | `racing_ctor`, `racing_set_current_champ` | `racing_can_run_race`, `racing_end_race`, `racing_fill_champ_results`, `racing_get_current_champ_id`, `racing_is_last_champ_circuit`, `racing_set_current_champ`, `race_compare_champ_points`, `racing_spawn_winners_scene` | written by `racing_set_current_champ`; read by `racing_fill_champ_results` and `race_compare_champ_points` |
| +0x3c | difficulty | H | `racing_ctor`, `racing_set_current_champ`, `race_mission6_init`, `gui_race_opponents_tick` | `racing_get_difficulty_scale`, `racing_get_power_coeff_by_difficulty`, `gui_race_opponents_ctor`, `gui_race_opponents_tick` | 0 to 4 (§5d); copied from championship `+0xd0` |
| +0x40 | player_entrant | H | `racing_ctor` (by address, `opponent_ctor`), `racing_bind_local_player_racer`, `racing_end_race`, `racing_init_racers`, `racing_load_replay_setup`, `racing_set_current_champ`, `racing_set_current_champ_circuit`, `racing_set_current_circuit`, `racing_set_player_racer_model`, `racing_tick` | `racing_bind_local_player_racer`, `racing_ctor`, `racing_do_gates`, `racing_dtor`, `racing_end_race`, `racing_fill_champ_results`, `racing_game_done`, `racing_init_racers`, `racing_test_best_lap`, `racing_tick`, `racing_update_driver_power_coeff`, `racing_get_segment_bank_for_car`, `racing_generate_opponents`, `racing_place_cars`, `racing_game_init`, `champ_circuit_final_positions_set`, `opponent_tick_recover`, `racing_activate_racers`, `racing_show_time_banner`, `opponent_set_death`, `opponent_finish`, `race_game_loop`, `race_mission6_execute_loop` | `racing_tick` ticks it alone in race mode 2; `racing_fill_champ_results` appends it as the last result row; `racing_update_driver_power_coeff` measures every AI racer's distance from it |
| +0x1d8 | entrants[20] | H | `racing_ctor` (0), `racing_add_opponent`, `racing_add_opponents`, `racing_add_racer_for_ai_slot`, `racing_add_racer_for_player`, `racing_clear_opponents`, `racing_generate_opponents`, `racing_load_replay_setup`, `racing_remove_opponent_at` | `racing_clear_opponents`, `racing_fill_champ_results`, `racing_fill_opponent_name_and_model`, `racing_find_opponent_by_ai_slot`, `racing_find_opponent_by_player`, `racing_game_done`, `racing_generate_qualification`, `racing_load_replay_setup`, `racing_remove_racer_for_ai_slot`, `racing_remove_racer_for_player`, `racing_save_replay_setup`, `racing_set_current_champ_circuit`, `racing_set_player_racer_model`, `champ_circuit_final_positions_set`, `net_session_handle_event_msg`, `racing_init_racers` | `racing_generate_qualification` walks it |
| +0x228 | racers[21] | H | `racing_ctor` (0), `racing_generate_qualification`, `racing_init_racers`, `racing_remove_opponent_at`; the reorders `opponent_set_death`, `racing_end_race`, `racing_place_cars`, `racing_tick` (by address, `crt_qsort`) | `racing_activate_racers`, `racing_ctor`, `racing_end_race`, `racing_fake_final_positions`, `racing_get_racer_array_ptr`, `racing_init_racers`, `racing_place_cars`, `racing_remove_opponent_at`, `racing_tick`, `racing_update_driver_power_coeff`, `gui_race_champ_results_ctor`, `gui_race_results_ctor`, `racing_set_race_camera_index`, `racing_next_finish_place`, `racing_spawn_winners_scene` | 20 entrants and the player: `racing_ctor` clears the 21st slot by itself, `racing_init_racers` fills it with 20 opponents; `racing_tick` and `opponent_set_death` walk it, the accessor is `racing_get_racer_array_ptr` (`0x005c8270`) |
| +0x27c | total_laps | H | `racing_ctor`, `racing_end_race`, `racing_load_replay_setup`, `racing_set_current_champ_circuit`, `race_mission6_init` | `racing_activate_racers`, `racing_do_gates`, `racing_save_replay_setup`, `racing_test_best_lap` | `racing_do_gates` pushes it to the HUD with the current lap |
| +0x280 | saved_total_laps | H | `race_menu_run`, `racing_ctor` | `racing_end_race` | ctor 3; `race_menu_run` saves `total_laps` before forcing 99 or 1; `racing_end_race` restores it |
| +0x284 | entrant_count | H | `racing_add_opponent`, `racing_add_opponents`, `racing_add_racer_for_ai_slot`, `racing_add_racer_for_player`, `racing_clear_opponents`, `racing_ctor`, `racing_generate_opponents`, `racing_load_replay_setup`, `racing_remove_opponent_at` | `racing_add_opponent`, `racing_add_opponents`, `racing_add_racer_for_ai_slot`, `racing_add_racer_for_player`, `racing_can_run_race`, `racing_end_race`, `racing_fill_champ_results`, `racing_fill_opponent_name_and_model`, `racing_find_opponent_by_ai_slot`, `racing_find_opponent_by_player`, `racing_game_done`, `racing_generate_qualification`, `racing_get_opponent_count`, `racing_get_replay_setup_size`, `racing_init_racers`, `racing_load_replay_setup`, `racing_remove_opponent_at`, `racing_remove_racer_for_ai_slot`, `racing_remove_racer_for_player`, `racing_save_replay_setup`, `racing_set_current_champ_circuit`, `racing_set_player_racer_model` | `racing_get_opponent_count` (`0x00610870`) reads it; it excludes the player entrant |
| +0x288 | racer_count | H | `racing_clear_opponents`, `racing_ctor`, `racing_init_racers`, `racing_remove_opponent_at` | `racing_activate_racers`, `racing_fake_final_positions`, `racing_get_racer_count`, `racing_init_racers`, `racing_place_cars`, `racing_predict_car_collision`, `racing_remove_opponent_at`, `racing_set_race_camera_index`, `racing_tick`, `racing_update_driver_power_coeff`, `racing_spawn_winners_scene`, `opponent_set_death` | `racing_get_racer_count` (`0x005c8280`) reads it. Two adjacent counts, two accessors — `+0x284` and `+0x288` are not interchangeable |
| +0x28c | standings_count | H | `racing_clear_opponents`, `racing_ctor`, `racing_end_race`, `racing_init_racers`, `racing_remove_opponent_at` | `racing_end_race`, `racing_remove_opponent_at`, `racing_next_finish_place` | `racing_init_racers` sets it to 1, then to `+0x284` + 1 in race modes 2 and 3; `racing_end_race` sets it to `+0x284` + 1 before sorting `+0x228` by qualifying time; `racing_remove_opponent_at` decrements it with `+0x288`; read by `racing_next_finish_place`, both results screens, `camera_tick` and `net_session_handle_event_msg` |
| +0x290 | race_time_ms | H | `racing_ctor`, `racing_game_init`, `racing_tick` | `racing_activate_racers`, `racing_do_gates`, `racing_test_best_race`, `racing_tick` | `racing_tick` computes `now - +0x298` and feeds `hud_set_race_time_text` |
| +0x294 | pause_stamp | H | `racing_ctor`, `racing_pause_clock_begin`, `racing_pause_clock_end` | `racing_pause_clock_end` | the two `racing_pause_clock_*` helpers |
| +0x298 | race_start_stamp | H | `racing_pause_clock_end`, `racing_tick` | `racing_pause_clock_end`, `racing_tick` | `racing_tick` stamps it with `timeGetTime()` when the countdown ends |
| +0x29c | tick_accum_ms | H | `racing_ctor`, `racing_game_init`, `racing_reset_phase_timer`, `racing_tick` | `racing_tick` | `racing_tick`; the period is **1000 ms** in both states. Reset together by `racing_reset_phase_timer` (`0x005a14d0`), a `C_racing` setter emitted inside the `g_net_session` translation unit and called from the type-`0xe` arm of `net_session_handle_event_msg` right after `racing_set_phase(0)`. In race phase 1 `racing_do_gates` runs only when the accumulator passes the period, so every racer's gates are checked about once per second (§6) |
| +0x2a0 | tick_period_ms | H | `racing_ctor`, `racing_game_init`, `racing_reset_phase_timer`, `racing_tick` | `racing_tick` | - |
| +0x2a4 | phase | H | `racing_game_init`, `racing_set_phase`, `racing_tick` | `racing_tick`, `opponent_recover` | `E_race_phase`, the switch of `racing_tick` (§5a) |
| +0x2a8 | countdown_step | H | `racing_game_init`, `racing_tick` | `racing_tick` | `racing_tick` feeds it to `hud_set_race_start_flag` as 0,1,2,3 and starts the race at 4 |
| +0x2ac | wrong_way_stamp | H | `racing_init_racers`, `racing_tick` | `racing_tick` | `racing_tick` stamps it with the race time when the car's velocity points away from the current gate's `midpoint`, and raises HUD bit `0x800000` after 5001 ms |
| +0x2b0 | bonus_car | H | `racing_end_race`, `racing_game_init` | `racing_end_race` | 0 from `racing_game_init`; `racing_end_race` copies the championship's `bonus_car` (`+0xdc`) on winning, and on CONTINUE (`0x33`) a value other than 0 and -1 is unlocked through `loadsave_race_cars_unlock_from_car` and shown on the bonus-car screen |
| +0x2b4 | mirror_track | H | `gui_race_setup_tick`, `racing_ctor` | `gui_race_setup_ctor`, `race_run`, `racing_load_segments`, `racing_save_segments` | the setup screen's Track Mode toggle; selects the `%s mirror` scene, `mirror tree.klz` and `mrsegm%i.sav` over `mrseg%i.sav` (§12c); also posted as type-`0x31` selector 4 (§10) |
| +0x2b5 | replay_playback | H | `race_menu_run`, `racing_ctor`, `racing_end_race` | `race_run` | 0 from the ctor and `racing_end_race`; 1 from `racing_end_race` on SHOW REPLAY and from `race_menu_run` for a replay load; `race_run` calls `loadsave_replay_set_mode(!flag, flag)` |
| +0x2b6 | segment_learn | H | `racing_ctor` | `racing_finish_segment_and_advance` | gates the commit in `racing_finish_segment_and_advance` (§12b); the only store is the 0 of the constructor (`.text scan`, 2 accesses), so the commit branch never runs (Open item 3) |
| +0x2b7 | damage_enabled | H | `racing_ctor`, `racing_set_damage_enabled` | `gui_race_champ_launch_ctor`, `gui_race_launch_ctor`, `opponent_game_init`, `racing_activate_racers`, `racing_set_damage_enabled`, `racing_tick` | `racing_ctor` seeds it to 1 |
| +0x2b8 | race_camera_racer | H | `racing_set_race_camera_index` | `racing_set_race_camera_index`, `racing_tick` | `racing_set_race_camera_index` clamps into it. Not a lap count |
| +0x2bc | race_camera_timer | H | `race_game_loop`, `racing_ctor`, `racing_game_init`, `racing_set_race_camera_index`, `racing_tick` | `racing_tick` | 10000 ms for a running racer, 1000 ms for a retired one |
| +0x2c0 | race_camera_dwell | H | `race_game_loop`, `racing_ctor`, `racing_game_init`, `racing_set_race_camera_index` | `racing_tick` | - |
| +0x2c4 | segment_banks[7] | H | `racing_ctor` (by address, `crt_ehvec_ctor`), `racing_clear_segments`, `racing_create_segments`, `racing_game_done`, `racing_load_segments` | `racing_clear_segments`, `racing_create_segments`, `racing_ctor`, `racing_dtor`, `racing_game_done`, `racing_save_segments`, `racing_finish_segment_and_advance`, `racing_game_init`, `opponent_create_driver_path` | `racing_ctor` builds them with `crt_ehvec_ctor(…, 0x10, 7, …)`; one bank per car performance class (§12a) |
| +0x334 | segment_scratch | H | `racing_ctor` (by address, `racing_optimal_segment_ctor`), `racing_finish_segment_and_advance`, `racing_game_init`, `racing_record_segment_points` | `racing_ctor`, `racing_finish_segment_and_advance`, `racing_game_init` | byte-proven by `lea ecx,[esi+0x334]` in `racing_ctor` calling `racing_optimal_segment_ctor` |
| +0x3dc | segment_index | H | `racing_finish_segment_and_advance`, `racing_game_init` | `racing_finish_segment_and_advance`, `racing_record_segment_points` | `racing_record_segment_points` |
| +0x3e0 | point_cursor | H | `racing_finish_segment_and_advance`, `racing_game_init`, `racing_record_segment_points` | `racing_record_segment_points` | - |
| +0x3e4 | last_sample_pos | H | `racing_game_init`, `racing_tick` | `racing_tick` | - |
| +0x3f0 | winners_actors[6] | H | `racing_game_init` (0), `racing_release_winners_scene` (0), `racing_spawn_winners_scene` | `racing_release_winners_scene` | `racing_spawn_winners_scene` / `racing_release_winners_scene` |
| +0x408 | winners_models[6] | H | `racing_game_init` (0), `racing_release_winners_scene` (0), `racing_spawn_winners_scene` | `racing_game_init`, `racing_release_winners_scene` | - |
| +0x420 | power_accum_ms | H | `racing_ctor`, `racing_game_init`, `racing_tick` | `racing_tick` | `racing_tick` drives `racing_update_driver_power_coeff` off it |
| +0x424 | power_period_ms | H | `racing_ctor`, `racing_game_init`, `racing_tick` | `racing_tick` | - |

### 2b. `C_opponent`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | name[32] | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_fill_opponent_name_and_model` | `opponent_get_race_points`, `racing_fill_opponent_name_and_model`, `racing_test_best_lap`, `racing_test_best_race` | - |
| +0x20 | driver_model | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_add_racer_for_player`, `racing_ctor`, `racing_fill_opponent_name_and_model` | `opponent_game_init`, `program_process_command` | `0x3a` is that field's default (`net_session.md` §1d) |
| +0x24 | entrant_id | H | `opponent_ctor`, `opponent_ctor_with_id`, `net_session_handle_event_msg`, `race_mission6_init` | `opponent_create_driver_path`, `opponent_game_init`, `gui_race_champ_launch_on_close_child`, `racing_get_segment_bank_for_car`, `racing_generate_opponents`, `racing_test_best_lap`, `racing_test_best_race`, `racing_generate_qualification` | a packed car id, the argument of `car_database_get_car_params` and `car_database_get_car_model`; the driver names have an index of their own, the argument of `racing_fill_opponent_name_and_model` |
| +0x28 | car | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_done`, `opponent_game_init` | `opponent_create_driver`, `opponent_create_driver_path`, `opponent_do_recover`, `opponent_end_overtake`, `opponent_game_init`, `opponent_overtake`, `opponent_recover`, `opponent_test_node_vs_cars`, `opponent_tick`, `opponent_tick_overtake`, `opponent_tick_recover`, `net_session_handle_event_msg`, `racing_activate_racers`, `racing_remove_opponent_at`, `racing_tick`, `racing_get_segment_bank_for_car`, `racing_set_race_camera_index`, `racing_game_init`, `racing_do_gates`, `racing_end_race`, `racing_test_gate`, `racing_test_all_gates` | `opponent_tick`, `opponent_game_init`, `opponent_create_driver` |
| +0x2c | player | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_done`, `opponent_game_init` | `opponent_play_death`, `racing_activate_racers`, `racing_tick`, `racing_end_race` | `opponent_game_init` stores it, `opponent_game_done` clears it |
| +0x30 | car_model | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_done`, `opponent_game_init` | `opponent_game_done`, `opponent_game_init`, `racing_spawn_winners_scene` | both released by `opponent_game_done` |
| +0x34 | driver_model_rig | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_done`, `opponent_game_init` | `opponent_game_done`, `racing_tick`, `racing_spawn_winners_scene` | - |
| +0x38 | qualify_time | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_end_race`, `racing_generate_qualification`, `racing_init_racers`, `racing_set_current_circuit` | `race_compare_qualification_time` | the ctors write 0; `racing_generate_qualification` writes it, `racing_init_racers` the grid index in the mission-6 race, `race_compare_qualification_time` reads it |
| +0x3c | lap_start_ms | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_init`, `racing_do_gates`, `racing_init_racers` | `racing_activate_racers`, `racing_do_gates`, `racing_test_best_lap`, `racing_tick` | `racing_init_racers` writes 0, `racing_do_gates` the race time at the line and reads it for the split; the lap time is now minus this; `racing_tick` and `racing_activate_racers` show the player's on the HUD through `C_racing +0x7c` |
| +0x40 | unused_40 | U | - | - | no access; no reader (class census) |
| +0x44 | place_settled | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_finish`, `opponent_set_death`, `champ_circuit_final_positions_set`, `net_session_handle_event_msg`, `racing_init_racers`, `racing_end_race`, `racing_fake_final_positions` | `opponent_recover`, `opponent_set_death`, `champ_circuit_final_positions_set`, `racing_do_gates`, `racing_tick`, `racing_next_finish_place`, `racing_show_time_banner`, `racing_test_best_lap`, `racing_fake_final_positions`, `race_game_loop` | `opponent_set_death` |
| +0x45 | start_crossing | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_do_gates`, `racing_init_racers` | `opponent_tick_overtake`, `race_compare_position`, `racing_do_gates` | set by both constructors and `racing_init_racers`; `racing_do_gates` clears it when gate 2 becomes current and on a backward finish crossing; `race_compare_position` ranks a racer heading for the finish gate with it clear ahead of one with it set |
| +0x46 | timed_lap | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_init`, `racing_do_gates` | `racing_do_gates` | `racing_do_gates` sets it when gate 2 becomes current or on an untimed lap completion; while set, a finish crossing runs `racing_test_best_lap`; cleared by a backward finish crossing and by `opponent_game_init` |
| +0x47 | rebuild_path | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_tick_overtake`, `racing_do_gates` | `opponent_tick_overtake` | ctors 0; `racing_do_gates` sets 1 past gate 2 when the racer has a driver; `opponent_tick_overtake` then calls `opponent_create_driver_path` and clears it |
| +0x48 | driver | H | `opponent_create_driver`, `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_done`, `opponent_tick`, `racing_tick` | `opponent_create_driver`, `opponent_create_driver_path`, `opponent_end_overtake`, `opponent_game_done`, `opponent_game_init`, `opponent_get_next_driver_route`, `opponent_get_next_driver_route_from`, `opponent_get_prev_driver_route`, `opponent_get_prev_driver_route_from`, `opponent_overtake`, `opponent_test_node_vs_track_edges`, `opponent_tick`, `opponent_tick_overtake`, `racing_do_gates`, `racing_update_driver_power_coeff`, `racing_tick`, `racing_end_race` | `opponent_tick` deletes it when the car dies |
| +0x4c | zone_t | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_test_gate_crossing` | `race_compare_position`, `racing_test_gate`, `racing_test_all_gates` | written by `racing_test_gate_crossing`; the final tie-break in `race_compare_position` |
| +0x50 | session_player | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_dtor`, `racing_add_racer_for_player` | `opponent_do_recover`, `opponent_game_init`, `race_compare_participant_slot`, `racing_activate_racers`, `racing_find_opponent_by_player`, `racing_tick`, `racing_place_cars`, `racing_do_gates` | **PC-only.** Written by `racing_add_racer_for_player`; read by `racing_activate_racers`, `racing_find_opponent_by_player` and `race_compare_participant_slot`, which orders on the id byte at `player+0x2c` (`structs/net_session.md`) |
| +0x54 | session_ai_slot | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_dtor`, `racing_add_racer_for_ai_slot` | `opponent_game_init`, `race_compare_participant_slot`, `racing_tick`, `racing_place_cars`, `racing_do_gates` | **PC-only.** Written by `racing_add_racer_for_ai_slot`; `race_compare_participant_slot` orders on the slot index at `slot+0x28` |
| +0x58 | race_camera_index | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_init` (-1), `camera_tick` (the own player's), `net_session_handle_event_msg` (message `0x3a`) | `net_session_partition_peers_by_relevance` | index into `G_Camera.race_cameras`; once `place_settled` is set, the choice of the peers a state message goes to takes the place of that camera for this player, before that the place of his car |
| +0x5c | current_gate | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_do_gates`, `racing_init_racers` | `opponent_recover`, `opponent_tick_overtake`, `race_compare_position`, `racing_get_distance_by_gates`, `racing_tick`, `racing_test_gate` | seeded with the finish gate by `racing_init_racers`, moved by `racing_do_gates`; `race_compare_position` reads its gate number `+0x1c` |
| +0x60 | is_player | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_init_racers` | `opponent_game_init` | ctors 0, `racing_init_racers` 1 on the embedded entrant; a byte read in `opponent_game_init` selects the `C_player` branch (`player_ctor`) over an AI driver |
| +0x64 | position | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_activate_racers`, `racing_end_race`, `racing_init_racers`, `racing_tick` | `racing_activate_racers`, `racing_do_gates`, `racing_tick` | the 1-based race position after each sort; the HUD shows the player's through `C_racing +0xa4`; `racing_do_gates` reads it as the finish place |
| +0x68 | finish_place | H | `opponent_finish`, `opponent_set_death`, `champ_circuit_final_positions_set`, `racing_init_racers`, `racing_end_race`, `racing_fake_final_positions` | `opponent_get_race_points`, `program_process_command`, `race_compare_position`, `champ_circuit_final_positions_set`, `racing_end_race`, `racing_spawn_winners_scene`, `racing_fake_final_positions`, `race_mission6_execute_loop` | `opponent_set_death` |
| +0x6c | lap | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_do_gates`, `racing_init_racers` | `race_compare_position`, `racing_get_distance_by_gates`, `racing_activate_racers`, `racing_test_best_lap` | `race_compare_position` |
| +0x70 | new_lap_record | H | `opponent_ctor`, `opponent_ctor_with_id`, `racing_init_racers`, `racing_test_best_lap` | `gui_race_results_ctor`, `racing_test_best_lap` | the `C_best_time` this racer added to the circuit's best-lap table, 0 for none; the results screen highlights it |
| +0x74 | new_race_record | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_init`, `racing_init_racers`, `racing_test_best_race` | `gui_race_champ_results_ctor` | the same for the round's best-race table |
| +0x78 | best_lap_ms | H | `opponent_game_init`, `racing_test_best_lap` | `gui_race_champ_results_ctor`, `gui_race_results_ctor`, `racing_test_best_lap` | the racer's own best lap; `opponent_game_init` writes 0; the championship results show it in widget `0x69` |
| +0x7c | lap_time | H | `opponent_finish`, `opponent_game_init`, `opponent_set_death`, `racing_generate_qualification`, `racing_init_racers` | `racing_end_race` | zeroed by `opponent_set_death` |
| +0x80 | retired | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_init`, `opponent_set_death` | `opponent_get_race_points`, `race_compare_qualification_time`, `race_compare_position`, `racing_set_race_camera_index`, `champ_circuit_final_positions_set`, `racing_tick`, `racing_next_finish_place`, `racing_end_race`, `racing_fake_final_positions` | `opponent_set_death` writes it; `race_compare_position` and `race_compare_qualification_time` put a retired racer last |
| +0x84 | stuck_ms | H | `opponent_game_init`, `opponent_tick` | `opponent_tick` | `opponent_tick` adds the frame time while `car_is_usable` with `CAR_USABLE_ON_WHEELS` is false; above 5000 the car is repaired (§8e) |
| +0x88 | recover_timer | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_do_recover`, `opponent_tick_recover` | `opponent_tick_recover` | both constructors seed `0` / `200`; `opponent_tick_recover` adds the frame time to `+0x88` and advances the step counter every `+0x8c` ms (200, then 1000) |
| +0x8c | recover_period | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_do_recover`, `opponent_tick_recover` | `opponent_tick_recover` | - |
| +0x90 | recover_step | H | `opponent_do_recover`, `opponent_game_init`, `opponent_tick_recover` | `opponent_recover`, `opponent_tick`, `opponent_tick_recover` | a byte: every store and load is one byte; 0..4 the steps, 5 idle. `opponent_tick_recover`: the player's entrant shows it on the HUD start flag; the car fades in from 0.2 opacity over the steps, and at step 4 it gets its dynamic collisions back and full opacity |
| +0x94 | overtake_node_a | H | `opponent_overtake` (by address, `opponent_fill_path_node`) | `opponent_overtake` | an `S_car_node` (`0x70` B, `structs/driver.md`); inserted into the driver path and tested by `opponent_test_node_vs_cars` and `opponent_test_node_vs_track_edges`; `+0x94..+0x9c` is its position |
| +0x104 | overtake_node_b | H | `opponent_overtake` (by address, `opponent_fill_path_node`) | `opponent_overtake` | the second node, used as the first; ends at `+0x173` |
| +0x174 | overtake_target | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_end_overtake`, `opponent_overtake`, `opponent_tick_overtake` | `opponent_overtake`, `opponent_test_node_vs_cars`, `opponent_tick_overtake` | the car being overtaken; `opponent_end_overtake` clears it |
| +0x178 | overtake_dir_bit | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_end_overtake`, `opponent_overtake` | `opponent_overtake`, `opponent_test_node_vs_cars`, `opponent_test_node_vs_track_edges`, `opponent_tick_overtake` | `E_overtake_dir` (§8d), 0 while no overtake is on |
| +0x17c | overtake_reject_mask | H | `opponent_overtake`, `opponent_test_node_vs_cars`, `opponent_test_node_vs_track_edges` | `opponent_overtake`, `opponent_test_node_vs_cars`, `opponent_test_node_vs_track_edges` | the bits of `+0x178`, accumulated over the rejected directions; `opponent_overtake` clears it |
| +0x180 | overtake_advance_count | H | `opponent_ctor`, `opponent_overtake` | `opponent_overtake`, `opponent_tick_overtake` | `opponent_overtake` resets it to 0; it counts to 2 |
| +0x181 | overtake_skip_count | H | `opponent_ctor`, `opponent_overtake`, `opponent_tick_overtake` | `opponent_end_overtake`, `opponent_overtake` | `opponent_overtake` increments it, `opponent_tick_overtake` clears it; `opponent_end_overtake` searches that many path nodes back |
| +0x184 | overtake_rejoin_index | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_overtake` | `opponent_overtake` | the route index + 2: the node after the inserted pair |
| +0x188 | overtake_saved_index | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_overtake`, `opponent_tick_overtake` | `opponent_end_overtake`, `opponent_overtake`, `opponent_tick_overtake` | the driver route index `opponent_end_overtake` restores |
| +0x18c | overtake_start_dist_sq | M | `opponent_tick_overtake` | - | the squared distance to the target when an overtake starts; no reader (class census); the name rests on the writer's formula |
| +0x190 | overtake_scan_index | H | `opponent_overtake`, `opponent_tick_overtake` | `opponent_overtake` | the route cursor of the forward scan |
| +0x194 | start_frame | H | `opponent_ctor`, `opponent_ctor_with_id`, `opponent_game_init` | `opponent_create_driver_path`, `opponent_game_init` | `opponent_game_init` resolves it by name and copies its transform onto the car |

### 2c. `C_circuit`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | name[32] | H | `circuit_ctor` | `gui_mp_lobby_ctor`, `gui_race_champ_launch_ctor`, `gui_race_launch_ctor`, `gui_race_setup_ctor`, `gui_race_setup_on_close_child` | the display name, record `+0x00` of `circuits.def`; the screens pass the record's address as a label's text |
| +0x20 | mission_name[32] | H | `circuit_ctor` | `race_run` | record `+0x20`: the mission folder for `mission_open`, the `%s mirror` scene and the `tree.klz` paths |
| +0x40 | gates | H | `circuit_ctor`, `circuit_clear_gates`, `circuit_dtor` | `circuit_dtor`, `circuit_load_gates_from_scene`, `circuit_clear_gates`, `circuit_determine_race_cams`, `circuit_get_first_gate`, `camera_init_race_cameras`, `net_session_handle_event_msg`, `racing_do_gates`, `racing_get_distance_by_gates`, `racing_test_all_gates` | `circuit_get_first_gate` returns element 0 = the start and finish line |
| +0x50 | lock_state | H | `champ_circuit_load_profile`, `champ_circuit_set_lock_state`, `circuit_ctor` | `gui_race_circuit_select_ctor` | ctor 2; written by `champ_circuit_set_lock_state` — this is the track-unlock mechanism; `!= 2` makes the circuit selectable |
| +0x54 | best_times | H | `circuit_ctor`, `circuit_load_best_times`, `circuit_dtor`, `racing_test_best_lap` | `circuit_dtor`, `circuit_save_best_times`, `circuit_load_best_times`, `gui_race_launch_ctor`, `gui_race_results_ctor`, `racing_activate_racers`, `racing_test_best_lap` | at most 12 records; `circuit_save_best_times` writes them |
| +0x64 | unused_64 | U | - | - | no access; no reader (class census) |
| +0x68 | default_opponent_count | H | `racing_load_circuits` | `racing_generate_opponents` | how many opponents race when the caller of `racing_generate_opponents` passes -1; copied from record `+0x40` by `racing_load_circuits`; 7 for every shipped circuit except `trat12`/`trat13` (5) in the mod pack |
| +0x6c | class_time_min[7] | H | `circuit_ctor` | `circuit_get_class_qualify_time_min` | from record `+0x48`, which `racing_load_circuits` hands over; read by `circuit_get_class_qualify_time_min`. Order proven by the lerp `t*(max-min)+min` in `racing_generate_qualification` |
| +0x8c | class_time_max[7] | H | `circuit_ctor` | `circuit_get_class_qualify_time_max` | from record `+0x68`, which `racing_load_circuits` hands over; read by `circuit_get_class_qualify_time_max` |
| +0xac | left_line | H | `circuit_ctor`, `circuit_dtor`, `circuit_clear_paths` | `circuit_clear_paths`, `circuit_dtor`, `racing_record_segment_points`, `racing_create_segments`, `racing_load_segments`, `racing_game_init`, `opponent_create_driver_path`, `opponent_recover`, `opponent_test_node_vs_track_edges`, `racing_activate_racers` | loaded from web node 2 on; the side is pinned in §13a |
| +0xbc | right_line | H | `circuit_ctor`, `circuit_dtor`, `circuit_clear_paths` | `circuit_clear_paths`, `circuit_dtor`, `racing_record_segment_points`, `racing_create_segments`, `racing_game_init`, `opponent_create_driver_path`, `opponent_recover`, `opponent_test_node_vs_track_edges`, `racing_activate_racers` | loaded from web node 3 on; the side is pinned in §13a |
| +0xcc | race_cams | H | `circuit_ctor`, `circuit_dtor`, `circuit_clear_race_cams` | `circuit_clear_race_cams`, `circuit_determine_race_cams`, `circuit_dtor`, `circuit_load_gates_from_scene`, `camera_init_race_cameras` | `S_race_cam` records (§1h) |

### 2d. `C_racing_gate`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | track_node | H | `circuit_load_gates_from_scene` | `racing_test_gate_crossing`, `circuit_determine_race_cams`, `opponent_recover`, `opponent_create_driver_path` | - |
| +0x4 | outer_marker | H | `circuit_load_gates_from_scene` | `racing_test_gate_crossing`, `opponent_recover`, `opponent_create_driver_path` | - |
| +0x8 | midpoint | H | `circuit_load_gates_from_scene` | `racing_tick`, `opponent_recover` | `racing_tick` tests the car's velocity against the direction to it for the wrong-way stamp (`C_racing +0x2ac`) |
| +0x14 | next | H | `circuit_load_gates_from_scene` | `racing_test_gate`, `racing_do_gates`, `opponent_tick_overtake` | - |
| +0x18 | previous | H | `circuit_load_gates_from_scene` | `racing_test_gate`, `racing_test_gate_crossing`, `racing_do_gates`, `opponent_recover`, `opponent_create_driver_path` | - |
| +0x1c | number | H | `circuit_load_gates_from_scene` | `race_compare_position`, `racing_get_distance_by_gates`, `racing_do_gates`, `circuit_determine_race_cams` | - |
| +0x20 | prints_time | H | `circuit_load_gates_from_scene` | `racing_do_gates` | the outer marker's connection bit `0x80` |
| +0x24 | split_time | H | `racing_do_gates`, `circuit_load_gates_from_scene` | `racing_do_gates` | cleared on every gate at each forward step, so the compare-with-split branch never runs |
| +0x28 | to_next | H | `circuit_load_gates_from_scene` | `racing_get_distance_by_gates` | - |

### 2e. `C_championship`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | standings[21] | H | `racing_fill_champ_results`, `racing_set_current_champ` | `championship_get_results`, `racing_end_race` | 20 entrants plus the player |
| +0xa8 | index | H | `championship_ctor` | - | no reader (class census, Open item 2) |
| +0xac | rounds | H | `championship_ctor`, `championship_add_circuit`, `championship_dtor` | `championship_add_circuit`, `championship_dtor`, `championship_load_profile`, `championship_save_profile`, `racing_fill_champ_results`, `racing_ctor`, `gui_race_championship_tick`, `gui_race_root_open_championship`, `net_multiplayer_run`, `net_session_broadcast_setting`, `net_session_handle_event_msg`, `race_run`, `racing_end_race`, `racing_is_last_champ_circuit` | one per round of the record; a round whose circuit is unknown is left out |
| +0xbc | roster | H | `championship_ctor`, `championship_dtor`, `championship_set_opponents` | `championship_set_opponents`, `championship_dtor`, `racing_set_current_champ` | `S_roster_entry` records (§1l) |
| +0xcc | progress | H | `championship_ctor`, `championship_load_profile` (by address, `dtaRead`), `racing_ctor`, `racing_end_race` | `championship_save_profile`, `gui_race_championship_ctor`, `race_run` | `E_race_lock_state` (§5a): the constructor 2, `racing_ctor` 1 for the first championship; `racing_end_race` stores 0 when the player leads the table after the last round, and 1 in the next championship; the championship screen enables every entry but 2 |
| +0xd0 | difficulty | H | `championship_ctor` | `racing_set_current_champ` | - |
| +0xd4 | opponent_count | H | `racing_load_champs` | `championship_load_profile`, `championship_save_profile`, `championship_set_opponents`, `gui_race_champ_launch_ctor`, `racing_set_current_champ` | record `+0x04` of `championship.def` |
| +0xd8 | car_mask | H | `racing_load_champs` | `gui_race_car_maker_ctor`, `gui_race_car_model_ctor` | record `+0x0c` |
| +0xdc | bonus_car | H | `racing_load_champs` | `racing_end_race` | record `+0x10`; copied to `C_racing +0x2b0` on winning |

### 2f. `C_champ_circuit`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | circuit | H | `champ_circuit_ctor` | `champ_circuit_load_profile`, `champ_circuit_set_lock_state`, `racing_ctor` | - |
| +0x4 | positions_valid | H | `champ_circuit_ctor`, `champ_circuit_final_positions_set`, `racing_set_current_champ_circuit` | `racing_tick` | a byte: every store and load is one byte |
| +0x8 | lock_state | H | `champ_circuit_ctor`, `champ_circuit_set_lock_state` | `champ_circuit_load_profile`, `champ_circuit_save_profile` | `E_race_lock_state` (§5a) |
| +0xc | final_positions[21] | H | `champ_circuit_ctor` (0), `champ_circuit_final_positions_set`, `champ_circuit_load_profile` (by address, `dtaRead`), `racing_set_current_champ_circuit` (0 in a session) | `champ_circuit_ctor`, `champ_circuit_load_profile`, `racing_fill_champ_results`, `champ_circuit_save_profile` | - |
| +0x60 | lap_count | H | `champ_circuit_ctor`, `racing_load_champs` | `racing_set_current_champ_circuit` | ctor 3; `racing_load_champs` copies record `+0x40 + round * 4` |
| +0x64 | best_races | H | `champ_circuit_ctor`, `champ_circuit_dtor`, `racing_test_best_race` | `champ_circuit_dtor`, `gui_race_champ_launch_ctor`, `gui_race_champ_results_ctor`, `racing_test_best_race` | at most 10 records |

### 2g. `C_best_time`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | name | H | `best_time_ctor`, `circuit_load_best_times`, `racing_test_best_lap`, `racing_test_best_race` | `circuit_save_best_times` | - |
| +0x20 | time | H | `best_time_ctor`, `circuit_load_best_times`, `racing_test_best_lap`, `racing_test_best_race` | `circuit_save_best_times`, `gui_race_champ_launch_ctor`, `racing_test_best_race`, `racing_activate_racers`, `racing_test_best_lap` | - |
| +0x24 | car_id | H | `best_time_ctor`, `circuit_load_best_times`, `racing_test_best_lap`, `racing_test_best_race` | `circuit_save_best_times`, `gui_race_champ_launch_ctor`, `gui_race_champ_results_ctor` | - |

### 2h. `S_race_cam`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | node | H | `circuit_load_gates_from_scene` | `camera_init_race_cameras`, `circuit_determine_race_cams`, `circuit_load_gates_from_scene` | - |
| +0x4 | gate_a | H | `circuit_determine_race_cams`, `circuit_load_gates_from_scene` (0) | `camera_init_race_cameras` | the gate with the lower number |
| +0x8 | gate_b | H | `circuit_determine_race_cams`, `circuit_load_gates_from_scene` (0) | `camera_init_race_cameras` | the gate with the higher number |

### 2i. `C_racing_optimal_segment`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | pts | H | `racing_record_segment_points`, `racing_finish_segment_and_advance`, `racing_load_segments`, `racing_game_init` | `opponent_create_driver_path`, `racing_save_segments`, `racing_game_init` | - |
| +0x78 | speed | H | `racing_record_segment_points`, `racing_load_segments`, `racing_create_segments` | `opponent_create_driver_path`, `racing_save_segments` | - |
| +0xa0 | count | H | `racing_optimal_segment_ctor`, `racing_finish_segment_and_advance`, `racing_game_init`, `racing_load_segments`, `racing_create_segments` | `racing_record_segment_points`, `racing_save_segments`, `opponent_create_driver_path`, `racing_create_segments` | - |
| +0xa4 | time_ms | H | `racing_optimal_segment_ctor`, `racing_finish_segment_and_advance`, `racing_game_init`, `racing_load_segments`, `racing_record_segment_points` | `racing_finish_segment_and_advance`, `racing_save_segments`, `racing_record_segment_points` | - |

### 2j. `S_segment_bank`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | alloc | H | `gif_vector_ctor` | - | - |
| +0x04 | begin | H | `gif_vector_ctor`, `racing_create_segments`, `racing_load_segments` | `racing_game_init`, `racing_clear_segments`, `racing_save_segments`, `racing_load_segments`, `racing_game_done`, `racing_finish_segment_and_advance`, `opponent_create_driver_path` | - |
| +0x08 | end | H | `gif_vector_ctor`, `racing_clear_segments`, `racing_create_segments`, `racing_load_segments`, `racing_game_done` | `racing_clear_segments`, `racing_create_segments`, `racing_save_segments`, `racing_load_segments`, `racing_game_done`, `racing_finish_segment_and_advance`, `opponent_create_driver_path` | `racing_clear_segments` / `racing_game_done` set it to `begin` |
| +0x0c | cap | H | `gif_vector_ctor`, `racing_create_segments`, `racing_load_segments` | - | - |

### 2k. `S_standing`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | opponent | H | `racing_fill_champ_results`, `racing_set_current_champ` | `championship_get_position`, `championship_get_results`, `gui_race_champ_launch_ctor`, `gui_race_champ_launch_on_close_child`, `racing_end_race`, `racing_fill_champ_results`, `racing_set_current_champ` | - |
| +0x04 | points | H | `racing_fill_champ_results`, `racing_set_current_champ` | `championship_get_results`, `gui_race_champ_launch_ctor`, `racing_fill_champ_results`, `race_compare_result_points` | - |

### 2l. `S_roster_entry`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | car_id | H | `championship_set_opponents` | `racing_set_current_champ` | goes to `C_opponent.entrant_id` |
| +0x4 | name_index | H | `championship_set_opponents` | `racing_set_current_champ` | goes to `racing_fill_opponent_name_and_model` |

### 2m. `S_circuit_def`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | name | H | `racing_load_circuits` (by address, `dtaRead`) | `racing_load_circuits` | to `C_circuit.name` |
| +0x20 | mission_name | H | `racing_load_circuits` (by address, `dtaRead`) | `racing_load_circuits` | to `C_circuit.mission_name` |
| +0x40 | opponent_count | H | `racing_load_circuits` (by address, `dtaRead`) | `racing_load_circuits` | to `C_circuit.default_opponent_count` |
| +0x44 | unread_44 | U | `racing_load_circuits` (by address, `dtaRead`) | - | no reader (the only accessor) |
| +0x48 | class_time_min[7] | H | `racing_load_circuits` (by address, `dtaRead`) | `racing_load_circuits` | to `C_circuit.class_time_min` |
| +0x64 | unread_64 | U | `racing_load_circuits` (by address, `dtaRead`) | - | no reader: `circuit_ctor` copies 7 of 8 |
| +0x68 | class_time_max[7] | H | `racing_load_circuits` (by address, `dtaRead`) | `racing_load_circuits` | to `C_circuit.class_time_max` |
| +0x84 | unread_84 | U | `racing_load_circuits` (by address, `dtaRead`) | - | no reader: `circuit_ctor` copies 7 of 8 |

### 2n. `S_championship_def`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | id | H | `racing_load_champs` (by address, `dtaRead`) | `racing_load_champs` | to `C_championship.index` |
| +0x4 | opponent_count | H | `racing_load_champs` (by address, `dtaRead`) | `racing_load_champs` | to `C_championship.opponent_count` |
| +0x8 | unread_08 | U | `racing_load_champs` (by address, `dtaRead`) | - | 0 in the first six shipped records, 1 in the last; no reader (the only accessor) |
| +0xc | car_mask | H | `racing_load_champs` (by address, `dtaRead`) | `racing_load_champs` | to `C_championship.car_mask` |
| +0x10 | bonus_car | H | `racing_load_champs` (by address, `dtaRead`) | `racing_load_champs` | to `C_championship.bonus_car` |
| +0x14 | round_count | H | `racing_load_champs` (by address, `dtaRead`) | `racing_load_champs` | bound of the loop over the rounds |
| +0x18 | round_circuits[10] | H | `racing_load_champs` (by address, `dtaRead`) | `racing_load_champs` | `racing_get_circuit` looks each one up |
| +0x40 | round_laps[10] | H | `racing_load_champs` (by address, `dtaRead`) | `racing_load_champs` | to `C_champ_circuit.lap_count` |
| +0x68 | roster_cars[10] | H | `racing_load_champs` (by address, `dtaRead`) | `racing_load_champs` | to `championship_set_opponents` |
| +0x90 | roster_names[10] | H | `racing_load_champs` (by address, `dtaRead`) | `racing_load_champs` | to `championship_set_opponents` |

## 3. Method family

Every PC start of both units has a row; the per-class counts are in §11a. Role cells are taken from each function's docblock.

### 3a. Construction & destruction

#### `C_racing`

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0060f910 | `racing_ctor` | instance | `__ct__8C_racingFv` | 0x0039a2e0 | CONFIRMED | empties the vectors, builds `player_entrant`, the seven segment banks and `segment_scratch`, loads both tables, the best times and the championship profile, and opens the first championship |
| 0x0060fb50 | `racing_dtor` | instance | `__dt__8C_racingFv` | 0x0039a6f0 | CONFIRMED | destroys and frees every `C_circuit`, then every `C_championship`, clears the opponents and tears down the seven segment banks |

#### `C_racing_optimal_segment`

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x005c9750 | `racing_optimal_segment_ctor` | instance | `__ct__17C_racing_osegmentFv` | 0x001db9d0 | CONFIRMED | sets `time_ms` to -1 (not driven) and `count` to 0; the points and speeds stay as the memory was |

#### `C_circuit`

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0060b7a0 | `circuit_ctor` | instance | `__ct__9C_circuitFPcPcPUiPUi` | 0x00394b40 | CONFIRMED | one per record of `tables/circuits.def`: empties the five vectors, locks the circuit, copies the two names and the qualifying times of 7 car classes |
| 0x0060b880 | `circuit_dtor` | instance | `__dt__9C_circuitFv` | 0x00394d00 | CONFIRMED | deletes every gate, then every best-time record, then releases the storage of all five vectors (gates, best times, the two racing lines, the race cams) |

#### `C_championship`

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0060c640 | `championship_ctor` | instance | `__ct__14C_championshipFUi` | 0x00395f60 | CONFIRMED | empties the vectors `rounds` and `roster`, stores the record id in `index`, sets `progress` to locked and `difficulty` to 1 |
| 0x0060c6a0 | `championship_dtor` | instance | `__dt__14C_championshipFv` | 0x00395fe0 | CONFIRMED | destroys every `C_champ_circuit` in the rounds vector at `+0xb0` and frees it, then frees the 8-byte opponent pairs in the roster vector at `+0xc0`, then releases both vectors' storage |

#### `C_champ_circuit`

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0060c3a0 | `champ_circuit_ctor` | instance | `__ct__15C_champ_circuitFP9C_circuitUi` | 0x003959f0 | CONFIRMED | binds the round to a `C_circuit`, sets it to locked, to three laps and to no final positions; the number of opponents it is handed is not used |
| 0x0060c3e0 | `champ_circuit_dtor` | instance | `__dt__15C_champ_circuitFv` | 0x00395a90 | STRUCTURAL | releases the round's owned storage |

#### `C_opponent`

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0060cda0 | `opponent_ctor` | instance | `__ct__10C_opponentFv` | 0x003964c0 | CONFIRMED | the player's own racer: copies "Tommy Angelo" into `name`, sets `entrant_id` and `race_camera_index` to -1, `driver_model` to `0x3a`, `recover_period` to 200 and `start_crossing` to 1, clears the rest |
| 0x0060ce50 | `opponent_ctor_with_id` | instance | `__ct__10C_opponentFUi` | 0x003965e0 | CONFIRMED | every other racer: the same values with the given `entrant_id` and the name "***"; `overtake_advance_count` and `overtake_skip_count` stay unset |
| 0x0060cf00 | `opponent_dtor` | instance | `__dt__10C_opponentFv` | 0x003966e0 | STRUCTURAL | clears `session_player` and `session_ai_slot`; the records belong to the session, the models and the driver go in `opponent_game_done` |

#### `C_best_time`

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0060b770 | `best_time_ctor` | instance | `__ct__11C_best_timeFv` | 0x00394b00 | CONFIRMED | copies the default holder name `"mafia test driver"` into the record's 0x20-byte name field and seeds `+0x20` with `100` and `+0x24` with `0` |

#### the units' CRT pairs and templates

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x005c9720 | `crt_static_init_guard_005c9720` | the file scope | - | - | - | sets bit 0 of the module init flag at 0x006f9ae0 if it is clear, then TAIL-JUMPS to `crt_atexit_register_005c9740`, which registers this unit's static destructor |
| 0x005c9740 | `crt_atexit_register_005c9740` | the file scope | - | - | - | `push 0x0060b700 / call atexit / pop ecx / ret` |
| 0x0060b740 | `crt_static_init_guard_0060b740` | the file scope | - | - | - | sets bit 0 of the module init flag at 0x006f9ae0 if it is clear, then TAIL-JUMPS to `crt_atexit_register_0060b760`, which registers this unit's static destructor |
| 0x0060b760 | `crt_atexit_register_0060b760` | the file scope | - | - | - | `push 0x0060b700 / call atexit / pop ecx / ret` |
| 0x0060fb30 | `gif_vector_ctor` | the file scope | - | - | - | `this = +0x2c4` one `segment_banks` element per call from `crt_ehvec_ctor`; writes an uninitialised byte to `+0x00` and zeroes the three pointers at `+0x04`, `+0x08` and `+0x0c` |

### 3b. Accessors

#### `C_racing`

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x005c8270 | `racing_get_racer_array_ptr` | - | - | - | returns the address of `racers`, the 21 live-racer pointers whose count is `racer_count` |
| 0x005c8280 | `racing_get_racer_count` | - | - | - | returns `*(this + 0x288)`, the live-racer count |
| 0x00610260 | `racing_get_current_circuit` | `GetCurrentCircuit__8C_racingFv` | 0x0039ac90 | CONFIRMED | returns `current_circuit` |
| 0x00610870 | `racing_get_opponent_count` | `GetOpponentCount__8C_racingFv` | 0x0039b3d0 | CONFIRMED | returns `entrant_count`; the player's own entrant is not counted |
| 0x00614280 | `racing_set_phase` | - | - | - | writes `+0x2a4`, the state `racing_tick` switches on |

### 3c. Behaviour

#### `C_racing`

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x005a14d0 | `racing_reset_phase_timer` | - | - | - | zeroes the tick accumulator at `C_racing+0x29c` and stores the new period in `+0x2a0` |
| 0x005c9770 | `racing_record_segment_points` | - | - | - | per frame: stores where the movement crosses the next line across the track, and the speed, in the scratch record (§12b); it goes on to the next line only after a crossing |
| 0x005c99a0 | `racing_create_segments` | `CreateSegments__8C_racingFv` | 0x001dba10 | CONFIRMED | fills each of the seven banks with the middle of the two racing lines, ten points a segment, speed 1000; neighbouring segments share a point |
| 0x005c9c90 | `racing_save_segments` | - | - | - | writes the seven banks to `savegame\mrseg%i.sav` (`mrsegm%i.sav` for the mirrored track) (§12c) |
| 0x005c9e30 | `racing_load_segments` | `LoadSegments__8C_racingFbPcUi` | 0x001dbe70 | CONFIRMED | reads the seven banks from `system\mrseg%i.sav` (`mrsegm%i.sav`) and tests their size against the left racing line (§12c) |
| 0x005ca040 | `racing_clear_segments` | `ClearSegments__8C_racingFUi` | 0x001dc3b0 | CONFIRMED | deletes every segment of the seven banks; the banks keep their buffers |
| 0x005ca0a0 | `racing_get_segment_bank_for_car` | - | - | - | takes the car's database row out of the player's packed car id and hands it with the top speed of his car to `racing_get_segment_id_for_car` |
| 0x005ca0f0 | `racing_finish_segment_and_advance` | - | - | - | stores a faster segment only while `segment_learn` is set, which no code does; then always copies the next stored segment into `segment_scratch` (§12b) |
| 0x0060cc60 | `racing_fill_champ_results` | `FillChampResults__8C_racingFP14C_championship` | 0x00396330 | CONFIRMED | writes one row of `standings` per entrant and one for the player, the points of all rounds up to `current_round`, and sorts them by points |
| 0x0060f6c0 | `racing_set_race_camera_index` | `SetRCamIndex__8C_racingFUi` | 0x00399e90 | CONFIRMED | stores the racer the race camera watches (0 when the index is too large), 10000 ms for a running one, 1000 ms for a retired one, and points the camera at his car |
| 0x0060fc90 | `racing_load_circuits` | `LoadCircuits__8C_racingFv` | 0x0039a850 | CONFIRMED | constructs one `C_circuit` per `S_circuit_def` of `tables\circuits.def`; the index in the vector is the circuit id |
| 0x0060ff10 | `racing_load_champs` | `LoadChamps__8C_racingFv` | 0x0039a9d0 | CONFIRMED | constructs one `C_championship` with its rounds and roster per `S_championship_def` of `tables\championship.def` |
| 0x00610230 | `racing_get_circuit` | `GetCircuit__8C_racingFUi` | 0x0039ac50 | CONFIRMED | the circuit with a given id, NULL when there is none |
| 0x00610270 | `racing_set_current_champ` | `SetCurrentChamp__8C_racingFP14C_championship` | 0x0039aca0 | CONFIRMED | stores the championship in `+0x38` and copies its difficulty from `championship+0xd0` into `+0x3c` |
| 0x006102f0 | `racing_set_current_champ_circuit` | `SetCurrentChampCircuit__8C_racingFP15C_champ_circuit` | 0x0039ad30 | CONFIRMED | stores the round in `+0x34` and its circuit in `+0x30`, copies the round's lap count from `+0x60` into `+0x27c`, clears every entrant's place and the player's own place counter, and in a networked |
| 0x00610370 | `racing_add_opponents` | `AddOpponents__8C_racingFPUiUi` | 0x0039adc0 | CONFIRMED | resets the opponent count, then for every non-zero model id in the array constructs a `C_opponent`, gives it a random unused driver name and stores it in the next slot |
| 0x00610400 | `racing_add_racer_for_player` | - | - | - | destroys whatever occupies the next free slot, constructs a `C_opponent` with no model of its own, copies the player's typed name out of the record (`player+4`, 0x20 bytes) instead of drawing one |
| 0x00610480 | `racing_add_racer_for_ai_slot` | - | - | - | destroys whatever occupies the next free slot, constructs a `C_opponent` from the slot's car model (`slot+0x24`), and either applies the slot's stored driver-name index (`slot+0x20`) or draws a fresh |
| 0x00610510 | `racing_bind_local_player_racer` | - | - | - | stores the player record in `+0x90`, copies the player's typed name into the entrant's name field at `+0x40` and the record's car id into `+0x60` |
| 0x00610540 | `racing_add_opponent` | `AddOpponent__8C_racingFUiUi` | 0x0039aec0 | CONFIRMED | destroys whatever occupies the next free slot, constructs a `C_opponent` (0x198 bytes) around the model id, applies the requested name-table index, stores it at `+0x1d8 + count*4` and increments |
| 0x006105b0 | `racing_generate_opponents` | `GenerateOpponents__8C_racingFUi` | 0x0039af70 | CONFIRMED | fills the grid with cars of the class of the player's car, one entry per car and colour, each with a driver name nobody has; in mission 5 the first opponent always gets car `0x2b` |
| 0x00610810 | `racing_clear_opponents` | `ClearOpponents__8C_racingFv` | 0x0039b350 | CONFIRMED | walks all **twenty** opponent slots at `+0x1d8`, destroys and frees each live entrant, and zeroes the three counts `+0x284`, `+0x288` and `+0x28c` |
| 0x00610880 | `racing_fill_opponent_name_and_model` | `FillOpponentNameModel__8C_racingFP10C_opponentUi` | 0x0039b6e0 | CONFIRMED | gives an opponent one of fourteen driver names and the driver's model that belongs to it (`0x39` to `0x3d`) |
| 0x00610a10 | `racing_place_cars` | `PlaceCars__8C_racingFv` | 0x0039ba00 | CONFIRMED | loads the driver's animation and runs `opponent_game_init` for every racer; in a network race it sorts them by session slot, in a championship then by points |
| 0x00610c00 | `racing_init_racers` | `InitRacers__8C_racingFv` | 0x0039bf90 | CONFIRMED | builds `racers` in grid order, sorted by qualifying time, and resets every racer; in mission 5 the player gets the time 5 and opponent i the time i |
| 0x00610fc0 | `racing_load_champs_profile` | `LoadChampsProfile__8C_racingFv` | 0x0039c4a0 | CONFIRMED | reads `savegame\mr%03u.sav` of the active profile through `championship_load_profile`; stops at the first short read |
| 0x00611050 | `racing_save_champs_profile` | `SaveChampsProfile__8C_racingFv` | 0x0039c600 | CONFIRMED | writes `savegame\mr%03u.sav` of the active profile through `championship_save_profile` |
| 0x006110e0 | `racing_load_best_times` | `LoadBestTimes__8C_racingFb` | 0x0039cd20 | CONFIRMED | reads `savegame\mrtimes.sav` through `circuit_load_best_times`; stops at the first short read |
| 0x00611140 | `racing_save_best_times` | `SaveBestTimes__8C_racingFb` | 0x0039cfa0 | CONFIRMED | writes `savegame\mrtimes.sav` through `circuit_save_best_times` |
| 0x006111a0 | `racing_can_run_race` | `CanRunRace__8C_racingFv` | 0x0039d140 | CONFIRMED | for a single race (`+0x28` == 2) it needs a car class chosen (`+0x64` != -1), a circuit (`+0x30`) and at least one opponent (`+0x284`); for a championship (`+0x28` == 1) it needs the car class, a |
| 0x006111e0 | `racing_game_init` | `GameInit__8C_racingFv` | 0x0039d1f0 | CONFIRMED | builds the race in the loaded scene: gates, the two racing lines, race cameras, segment banks, grid, cars, recorder; starts in phase 0, in a network race in phase 2 |
| 0x00611380 | `racing_game_done` | `GameDone__8C_racingFv` | 0x0039d3d0 | CONFIRMED | writes the segment file, deletes the gates, the race cameras and the records of the seven banks, empties the two racing lines and runs `opponent_game_done` for every racer; entrants, circuits and championships stay (§5b) |
| 0x00611430 | `racing_activate_racers` | `ActivateRacers__8C_racingFv` | 0x0039d500 | CONFIRMED | the last step of `racing_game_init`: places in `position`, the player's human and car for the camera, the race texts, the radar with all cars and both edges of the track, one brake hold on every car, the HUD of the race |
| 0x006139c0 | `racing_tick` | `Tick__8C_racingFUi` | 0x003a0f90 | CONFIRMED | one frame: ticks the racers, then by `phase` the start lights, or the clock, the gate check with the sort (§6) and the power of the AI racers, or the two waits of a network race; then the segment recorder and the race camera |
| 0x006141e0 | `racing_next_finish_place` | - | - | - | network races only: the number of racers that have finished, plus 1; offline `racing_do_gates` hands over the racer's `position` |
| 0x00614290 | `racing_show_time_banner` | `FlushText__8C_racingFPcUiUi` | 0x003a19b0 | CONFIRMED | writes `label m:ss:mmm`, with a prefix on a line of its own, and hands it to the race banner for 2 seconds; nothing once the player's place is settled |
| 0x00614340 | `racing_test_best_lap` | `TestBestLap__8C_racingFP10C_opponentUi` | 0x003a1b40 | CONFIRMED | enters a finished lap in `C_circuit.best_times` (§7a), keeps the racer's own best lap and shows the player's lap as a banner |
| 0x00614660 | `racing_test_best_race` | `TestBestRace__8C_racingFP10C_opponent` | 0x003a1ed0 | CONFIRMED | enters a finished race in `C_champ_circuit.best_races` of the current round (§7a) |
| 0x00614820 | `racing_end_race` | `EndRace__8C_racingFv` | 0x003a20e0 | CONFIRMED | closes the race for the player: his car drives on by itself, the best times are saved, places or points by `race_mode`, then the result screens (§5c) |
| 0x00614db0 | `racing_set_current_circuit` | `SetCurrentCircuit__8C_racingFP9C_circuit` | 0x003a2ae0 | CONFIRMED | stores the circuit in `current_circuit` and sets the player's `qualify_time` to -1 |
| 0x00614dd0 | `racing_generate_qualification` | `GenerateQualification__8C_racingFv` | 0x003a2b20 | CONFIRMED | draws a qualifying time for every opponent between the shortest and the longest time of his car class, by chance and difficulty (§5d), and puts him into `racers` behind the player |
| 0x00614ee0 | `racing_get_difficulty_scale` | `GetDifficulty2__8C_racingFv` | 0x003a2cc0 | CONFIRMED | the difficulty as a number from 0.0 to 1.0 (§5d) |
| 0x00614f30 | `racing_get_power_coeff_by_difficulty` | `GetPowerCoeffByDifficulty__8C_racingFRfRf` | 0x003a2d40 | CONFIRMED | stores the two engine power factors of the difficulty, inside and outside of the camera's sector (§5d) |
| 0x00614fd0 | `racing_pause_clock_begin` | - | - | - | stores the system time in `pause_stamp`; `race_game_loop` does it in every frame before it looks at the ESC key |
| 0x00614ff0 | `racing_pause_clock_end` | - | - | - | adds the time since `pause_stamp` to `race_start_stamp`, so the game menu does not count as race time, and leaves that length in `pause_stamp` |
| 0x00615020 | `racing_toggle_results_visibility` | `GMenuTogleResultsVisibility__8C_racingFv` | 0x003a2dc0 | CONFIRMED | flips `results_visible` |
| 0x00615030 | `racing_get_results_visibility` | `GMenuGetResultsVisibility__8C_racingFv` | 0x003a2de0 | CONFIRMED | returns `results_visible` |
| 0x006150a0 | `racing_get_replay_setup_size` | - | - | - | returns `0x2c + opponentCount * 0x24` — a four-dword header plus one 0x24-byte record per entrant |
| 0x006150c0 | `racing_save_replay_setup` | - | - | - | writes `+0x27c`, `+0x2c`, `+0x64` and `+0x60` as the first four dwords, then one 0x24-byte record per opponent carrying the car model (`opponent+0x24`) and the drawn name index (`opponent+0x20`) |
| 0x00615120 | `racing_load_replay_setup` | `LoadReplay__8C_racingFUiPv` | 0x003a2e80 | CONFIRMED | reads the four header dwords back into `+0x27c` (lap count), `+0x2c` (race mode), `+0x64` (car class) and `+0x60`; derives the entrant count from the blob length as `(len - 8) / 0x24 - 1`; clears the |
| 0x006151d0 | `racing_get_current_circuit_id` | `GetCurrentCircuitID__8C_racingFv` | 0x003a2fe0 | CONFIRMED | the index of `current_circuit` in `circuits`, `0xffffffff` when it is not there |
| 0x00615200 | `racing_get_current_champ_id` | `GetCurrentChampID__8C_racingFv` | 0x003a3030 | CONFIRMED | linear-scans the championship vector at `+0x1c`/`+0x20` for the pointer held in `+0x38` and returns its index |
| 0x00615230 | `racing_get_segment_id_for_car` | `GetSegmentIdFromCarIdG__FUi` | 0x003a3080 | CONFIRMED | the bank 0 to 6 of a car: `0x2b`, `0x2c`, `0x2d`, `0x3b` have 3 to 6, every other model goes by its top speed: below 140 km/h 0, below 170 km/h 1, else 2 |
| 0x006152d0 | `racing_set_player_racer_model` | - | - | - | if the player is the local one (`+0x90` matches) it also updates the embedded player entrant's model at `+0x60`; then finds the racer whose `+0x50` is that player and writes the new model id into |
| 0x00615330 | `racing_remove_racer_for_player` | - | - | - | walks the opponent array looking for `opponent+0x50` equal to the given player record and calls `racing_remove_opponent_at` for each match |
| 0x00615370 | `racing_remove_racer_for_ai_slot` | - | - | - | walks the opponent array looking for `opponent+0x54` equal to the given AI slot record and calls `racing_remove_opponent_at` for each match |
| 0x006153b0 | `racing_remove_opponent_at` | - | - | - | swap-erases the opponent at the given index out of the array at `+0x1d8` and decrements `+0x284`; then finds the same object in the live racer array `+0x228`, swap-erases it there too, decrements |
| 0x006154c0 | `racing_find_opponent_by_player` | - | - | - | scans the opponent array `+0x1d8` (count `+0x284`) for the racer whose `+0x50` back-pointer is the given player record and returns it |
| 0x00615500 | `racing_find_opponent_by_ai_slot` | - | - | - | scans the opponent array `+0x1d8` (count `+0x284`) for the racer whose `+0x54` back-pointer is the given AI slot record and returns it |
| 0x00615710 | `racing_set_damage_enabled` | `SetDamage__8C_racingFb` | 0x003a3360 | CONFIRMED | stores `damage_enabled`; the host of a session also posts `0x3b` or `0x3c`, so that the clients store the same |
| 0x00615810 | `racing_spawn_winners_scene` | - | - | - | builds the drivers and then the cars of the places 1 to 3 for the winners' scene, each from a second copy of its model, under the frame names the recorded scene moves (§5e) |
| 0x00616070 | `racing_release_winners_scene` | - | - | - | removes the six actors of the winners' scene from the game and releases their models (§5e) |
| 0x006160e0 | `racing_fake_final_positions` | `FakeFinalPositions__8C_racingFv` | 0x003a3370 | CONFIRMED | gives every racer without a place the next one in race order, after the last place given; the winners' scene needs places for all |
| 0x00616150 | `racing_test_gate` | `TestGate__8C_racingFP10C_opponent` | 0x003a3420 | CONFIRMED | takes the car's AI probe point (`car_get_ai_probe_point(1)`) and tests it with `racing_test_gate_crossing` in a FIXED order: the zone of the racer's current gate, of its `next`, of its `previous`; returns an `E_gate_step` (§6) |
| 0x00616200 | `racing_test_all_gates` | `TestAllGates__8C_racingFP10C_opponent` | 0x003a3550 | CONFIRMED | tests the gates of the circuit in the order 0, 1, 2 .. and returns the first one whose zone holds the car, `0xffffffff` for none; stores `zone_t` (§6) |
| 0x00616280 | `racing_test_gate_crossing` | `InternTestGate__8C_racingFP13C_racing_gateR8S_vectorRf` | 0x003a3600 | CONFIRMED | is a point between the line of the gate before and the gate's own line: `t` from 0 to 1, both ends included; stores `t` in the racer's `zone_t` (§6) |
| 0x00616510 | `racing_do_gates` | `DoGates__8C_racingFP10C_opponent` | 0x003a3910 | CONFIRMED | one gate check for one racer, every 1000 ms: moves his `current_gate`, counts laps, prints the checkpoint time, finishes him (§6) |
| 0x00616ce0 | `racing_is_last_champ_circuit` | `IsLastChampCircuit__8C_racingFv` | 0x003a3df0 | CONFIRMED | compares `current_round` with the last row of the championship's `rounds` |
| 0x00616d30 | `racing_update_driver_power_coeff` | `UpdateDriverPowerC__8C_racingFv` | 0x003a3e40 | CONFIRMED | stores the two power coefficients of the difficulty in every AI driver, x0.7 for a racer more than 100 units ahead of the player, x0.6 above 150 (§6a) |
| 0x00616e10 | `racing_get_distance_by_gates` | `GetDistanceByGates__8C_racingFP10C_opponentP10C_opponent` | 0x003a41e0 | CONFIRMED | sums `to_next` of the gates between the current gates of two racers, positive when the second one is ahead (§6a) |
| 0x00616f20 | `racing_predict_car_collision` | `TestniPredvidaciKolize__8C_racingFP5C_carP8C_driver` | 0x003a4530 | CONFIRMED | clears the car's `+0x200c` predicted-contact slot, builds its swept curve with `racing_fill_driver_curve`, then walks the mission's live actor vector (`mission+0xf0`) for every other kind-4 actor |
| 0x00617430 | `racing_fill_driver_curve` | `FillDriverCurve__8C_racingFP5C_carP8C_driverPQ23gif49vector<Q211g_collision22gcol_CurveSphereStruct,8>bf` | 0x003a4f10 | CONFIRMED | zeroes the caller's curve container, then walks the driver's path-node vector (`C_driver+0x164`, stride 0x70) from the current index `+0x170`, emitting a sphere per node scaled by the car's speed |

#### `C_circuit`

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x0060ba00 | `circuit_load_gates_from_scene` | `LoadGatesFromScene__9C_circuitFv` | 0x00394e50 | CONFIRMED | walks the navigation web from node id **`0x27c`** and makes one gate per track node and one `S_race_cam` per camera node beside it (§6) |
| 0x0060bda0 | `circuit_get_first_gate` | `GetFirstGate__9C_circuitFv` | 0x00395300 | CONFIRMED | returns gate 0, NULL when there are no gates |
| 0x0060bdc0 | `circuit_clear_gates` | `ClearGates__9C_circuitFv` | 0x00395320 | CONFIRMED | deletes every gate and empties `gates`; the buffer stays |
| 0x0060be10 | `circuit_clear_paths` | `ClearPaths__9C_circuitFv` | 0x00395380 | CONFIRMED | empties `left_line` and `right_line`; the nodes belong to the navigation web |
| 0x0060be70 | `circuit_clear_race_cams` | `ClearRaceCams__9C_circuitFv` | 0x00395390 | CONFIRMED | deletes every record of `race_cams` and empties the vector; the buffer stays |
| 0x0060bed0 | `circuit_load_path` | `LoadPaths__9C_circuitFUiPQ23std54vector<P10C_web_node,Q23std24allocator<P10C_web_node>>` | 0x003953f0 | CONFIRMED | from the node with the given id (2 left, 3 right) on, always to the first neighbour that is not the node before; appends each node to the vector until the line ends. The line must be open: nothing notices a node that was visited before |
| 0x0060bfb0 | `circuit_determine_race_cams` | `DetermineRaceCams__9C_circuitFv` | 0x00395510 | CONFIRMED | a camera node has two connections, each to the track node of a gate: stores the two gates in the camera's record, the one with the lower number in `gate_a`; without both gates the record keeps NULL |
| 0x0060c0a0 | `circuit_save_best_times` | `SaveBestTimes__9C_circuitFR8G_Stream` | 0x00395660 | CONFIRMED | writes the number of records, then per record 32 bytes `name`, `car_id` and `time` |
| 0x0060c130 | `circuit_load_best_times` | `LoadBestTimesDta__9C_circuitFi` | 0x00395890 | CONFIRMED | reads what `circuit_save_best_times` wrote and appends the records to `best_times`, in the order of the file and without a limit |
| 0x0060c360 | `circuit_get_class_qualify_time_min` | - | - | - | returns `class_time_min` of a car class, -1 for a class of 7 or more |
| 0x0060c380 | `circuit_get_class_qualify_time_max` | - | - | - | returns `class_time_max` of a car class, -1 for a class of 7 or more |

#### `C_championship`

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x0060c7d0 | `championship_add_circuit` | `AddCircuit__14C_championshipFP15C_champ_circuit` | 0x003960e0 | STRUCTURAL | appends a round to `rounds` |
| 0x0060c980 | `championship_load_profile` | `LoadProfile__14C_championshipFR8G_Stream` | 0x00396130 | CONFIRMED | reads `progress`, then lets every round read its part (`champ_circuit_load_profile`) |
| 0x0060c9f0 | `championship_save_profile` | `SaveProfile__14C_championshipFR8G_Stream` | 0x003961d0 | CONFIRMED | writes `progress`, then lets every round write its part (`champ_circuit_save_profile`) |
| 0x0060ca60 | `championship_set_opponents` | `SetOpponents__14C_championshipFPUiPUi` | 0x00396270 | STRUCTURAL | appends one `S_roster_entry` per opponent, built from the car ids and the name indices it is handed |
| 0x00615060 | `championship_get_results` | `GetResults__14C_championshipFP10C_opponent` | 0x003a2df0 | CONFIRMED | returns the points of a racer from `standings`, 0 when no row has him |
| 0x00615080 | `championship_get_position` | `GetChampionshipPos__14C_championshipFP10C_opponent` | 0x003a2e40 | CONFIRMED | returns the 1-based row of a racer in `standings`, 0 when no row has him; right only after `racing_fill_champ_results` has sorted them |

#### `C_champ_circuit`

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x0060c450 | `champ_circuit_load_profile` | `LoadProfile__15C_champ_circuitFR8G_StreamUi` | 0x00395b30 | CONFIRMED | reads `lock_state`; for a won or open round also the places of the entrants and the player, and hands the state on to the round's circuit |
| 0x0060c4c0 | `champ_circuit_save_profile` | `SaveProfile__15C_champ_circuitFR8G_StreamUi` | 0x00395bf0 | CONFIRMED | writes `lock_state` and, for a won or open round, the places of the entrants and the player |
| 0x0060c520 | `champ_circuit_set_lock_state` | `SetLockState__15C_champ_circuitF13ER_lock_state` | 0x00395ca0 | CONFIRMED | stores the state; won and open go on to the round's circuit, locked stays in the round |
| 0x0060c540 | `champ_circuit_final_positions_set` | `FinalPositionsSet__15C_champ_circuitFv` | 0x00395dc0 | CONFIRMED | stores the place of every entrant and of the player in `final_positions`, 0 for a retired one; a racer still on the track gets the next free place, in the order of the entrant list |

#### `C_opponent`

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x0060cf10 | `opponent_game_done` | `GameDone__10C_opponentFv` | 0x00396730 | CONFIRMED | forgets the car and the player, which belong to the game, and releases the two models and the driver (§8c) |
| 0x0060cfa0 | `opponent_game_init` | `GameInit__10C_opponentFP17I3D_animation_setUi` | 0x00396800 | CONFIRMED | loads the car's model, builds the car on the frame `start%i`, then the player's `C_player` or the model and the driver of an AI racer (§8c) |
| 0x0060e000 | `opponent_create_driver` | `CreateDriver__10C_opponentFb` | 0x00397f60 | CONFIRMED | makes the `C_driver`: racing mode, end speed 1000, the two power coefficients of the difficulty, then the path |
| 0x0060e0d0 | `opponent_recover` | `Recover__10C_opponentFv` | 0x00398010 | CONFIRMED | the player's recover key: finds the place on the middle of the track for his car (§8a) |
| 0x0060eb40 | `opponent_do_recover` | `DoRecover__10C_opponentFR8S_vectorR8S_vector` | 0x00398af0 | CONFIRMED | puts the car at a place and direction, starts the four seconds of the recovery (§8a) and, in a network race, posts message `0x3d` for the own player |
| 0x0060ed10 | `opponent_tick_recover` | `TickRecover__10C_opponentFUi` | 0x00398c50 | CONFIRMED | runs the four seconds of the recovery: start lights for the player, opacity from 0.2 to 1, then collisions and brake (§8a) |
| 0x0060ee40 | `opponent_create_driver_path` | `CreateDriverPath__10C_opponentFb` | 0x00399000 | CONFIRMED | fills the driver's path with one node per node of the left racing line, from the optimal segments of the car's class (§8b) |
| 0x0060f750 | `opponent_get_race_points` | `GetRacePoints__10C_opponentFv` | 0x0039a000 | CONFIRMED | returns 0 for a retired racer (`+0x80`), otherwise maps its finishing place (`+0x68`) through the same 10/8/7/5/4/3/2/1 ladder |
| 0x0060f7c0 | `opponent_get_race_points_for_place` | `GetRacePoints__10C_opponentFUi` | 0x0039a090 | CONFIRMED | points for a place given as the argument, in a register; no racer is read |
| 0x0060f830 | `opponent_set_death` | `SetDeath__10C_opponentFb` | 0x0039a110 | CONFIRMED | with true: takes the racer out, gives him the last place still open, sorts the racers and shows the banner while the player's place is open; with false only clears `retired` (§8e) |
| 0x00611630 | `opponent_play_death` | `PlayDeath__10C_opponentFv` | 0x0039d7e0 | CONFIRMED | a racer with a `player`: a car crash with his Energy + 1 as damage, then his death clip runs to its end in one step; nothing for an AI racer |
| 0x00611700 | `opponent_tick` | `Tick__10C_opponentFUi` | 0x0039d8a0 | CONFIRMED | one racer for one frame: full tank, overtaking, `driver_tick`, the wreck test, the car that does not stand on its wheels (§8e), then the recovery (§8a) |
| 0x006117e0 | `opponent_tick_overtake` | `TickObjizdecka__10C_opponentFUi` | 0x0039dae0 | CONFIRMED | the overtaking of an AI racer for one frame: looks for a car ahead and starts, plans anew or ends the overtake (§8d) |
| 0x00611d10 | `opponent_end_overtake` | `EndOjed__10C_opponentFv` | 0x0039e2f0 | CONFIRMED | ends an overtake: clears direction and target, sets the driver's cursor back and moves it to the nearest of the skipped nodes, maybe one further (§8d) |
| 0x00611f90 | `opponent_test_node_vs_cars` | `ObjzTestNodeValidCars__10C_opponentFR10S_car_node` | 0x0039e5d0 | CONFIRMED | rejects the direction in work when the node lies in the bound volume of a third car, widened by 1.2 times the x of the own car's size; the height is not tested |
| 0x00612100 | `opponent_test_node_vs_track_edges` | `ObjzTestNodeValid__10C_opponentFR10S_car_nodeUi` | 0x0039e5e0 | CONFIRMED | rejects the direction in work when the way from the route node with the given index to the new node crosses the left or the right racing line between the node before and that node |
| 0x00612290 | `opponent_overtake` | `Ojed__10C_opponentFP5C_car` | 0x0039f4b0 | CONFIRMED | plans the two nodes around the target and puts them into the driver's path, or ends the overtake when both directions fail (§8d) |
| 0x006137c0 | `opponent_fill_path_node` | `FillObjzNode__10C_opponentFR8S_vectorfR8S_vectorP10S_car_node` | 0x003a0cd0 | CONFIRMED | clears a path node and fills it: position, speed cap, the distance to a reference point as `segment_len[0]`, `reach_radius` 0.5 |
| 0x00613880 | `opponent_get_next_driver_route` | `GetNextDriverRoute__10C_opponentFv` | 0x003a0e10 | CONFIRMED | `path_cursor` + 1, 0 behind the last node; 0 without a driver |
| 0x006138d0 | `opponent_get_prev_driver_route` | `GetPrevDriverRoute__10C_opponentFv` | 0x003a0e70 | CONFIRMED | `path_cursor` - 1, the last node in front of node 0; 0 without a driver, -1 at cursor 0 with an empty path |
| 0x00613920 | `opponent_get_next_driver_route_from` | `GetNextDriverRoute__10C_opponentFUi` | 0x003a0ed0 | CONFIRMED | the given index + 1, 0 behind the last node; the index itself without a driver |
| 0x00613970 | `opponent_get_prev_driver_route_from` | `GetPrevDriverRoute__10C_opponentFUi` | 0x003a0f30 | CONFIRMED | the given index - 1, the last node in front of node 0; the index itself without a driver, -1 for node 0 with an empty path |
| 0x00614220 | `opponent_finish` | `Finish__10C_opponentFUiUi` | 0x003a1860 | CONFIRMED | stores place and race time, sets `place_settled` and shows the banner while the player's place is open; does not look whether the racer has a place (§8e) |

### 3d. Free helpers

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x00610d40 | `race_compare_qualification_time` | `compareQtime__FPCvPCv` | 0x0039c1f0 | CONFIRMED | the shortest qualifying time first, then racers without a time, then retired ones |
| 0x00610db0 | `race_compare_result_points` | - | - | - | orders `S_standing` rows by their stored points, the most first |
| 0x00610dd0 | `race_compare_champ_points` | `compareChampPoint__FPCvPCv` | 0x0039c2b0 | CONFIRMED | orders racers by their points in the current championship, the most first; a tie goes to `race_compare_participant_slot` |
| 0x00610e30 | `race_compare_participant_slot` | - | - | - | orders the racers of a network race: AI racers by `slot_index`, then human players by `slot` |
| 0x00610eb0 | `race_compare_position` | `comparePos__FPCvPCv` | 0x0039c350 | CONFIRMED | orders racers by place: running before retired, then lap, then gate, then `zone_t` |
| 0x00615540 | `line2d_intersect_params` | `PrusecikPrimek__FR9S_vector2R9S_vector2R9S_vector2R9S_vector2R9S_vector2RfRf` | 0x003a30b0 | CONFIRMED | intersects two infinite 2-D lines and returns both line parameters |
| 0x00615610 | `seg2d_intersect_in_range` | `PrusecikUsecek__FRC9S_vector2RC9S_vector2RC9S_vector2RC9S_vector2R9S_vector2ffff` | 0x003a31e0 | CONFIRMED | intersects two 2-D segments and reports the hit only inside given parameter bands |

Notes on the rows: `racing_get_difficulty_scale` is 80 B against 124 B, and two PC-only helpers sit between `racing_tick` and it; with them placed, the rank matches. `racing_activate_racers` is statement for statement with exactly one callsite, in `racing_game_init`. `circuit_load_best_times` serves both PS2 loaders. `opponent_dtor` is STRUCTURAL because the PS2's is the empty delete-flag destructor; `opponent_game_done` is statement-identical; `opponent_tick_recover` has size ratio 0.32. `opponent_get_race_points` takes no place and reads the racer's own `+0x68`, `opponent_get_race_points_for_place` takes the place as an argument. `racing_get_segment_bank_for_car` is a wrapper, `racing_finish_segment_and_advance` absorbs `GetSegments`, and `racing_get_segment_id_for_car` is a free function on the PS2.

## 4. The object graph

```
g_racing  (0x006f958c)  ->  C_racing                     the singleton; in retail built by mission 6 only
                             |
                             +-- vector<C_circuit*>       +0x08   one per track   (11 ship)
                             |     |
                             |     +-- vector<C_racing_gate*>  +0x40   the lap gates
                             |     +-- vector<C_best_time*>    +0x54   the record table
                             |     +-- vector<C_web_node*>     +0xac   left racing line
                             |     +-- vector<C_web_node*>     +0xbc   right racing line
                             |     +-- vector<S_race_cam*>       +0xcc   camera nodes + their 2 gates
                             |
                             +-- vector<C_championship*>  +0x18   one per championship (7 ship)
                             |     |
                             |     +-- vector<C_champ_circuit*>  +0xac   the rounds
                             |     +-- vector<S_roster_entry*>   +0xbc   the opponent roster
                             |
                             +-- C_opponent*[20]          +0x1d8  entrants   (count +0x284)
                             +-- C_opponent*[21]          +0x228  live racers (count +0x288)
                             +-- C_opponent               +0x40   the player's entrant, embedded
```

`C_champ_circuit` points at a `C_circuit` but does **not** own it: the circuits live in
`C_racing`'s own vector and outlive every round.

## 5. `C_racing` — the singleton

The root object of the whole mode. `g_racing` (`0x006f958c`, PS2 `CRacing`) is the only
pointer to it. **In the retail PC build it is constructed in mission 6 only**: the mission's
`GameInitStart` script runs `racing_mission6_init`, and `race_mission6_init` builds the object,
writes `menu_mode` 2 and `race_mode` 3, and selects circuit 0 (`basic/artifacts/racing.md` §8a,
`structs/race_session.md` §6). In every other mission it is NULL, which is why ~310 references to
it in ordinary gameplay code are `== 0` tests: they are "are we in a race?" gates.

The menu front end is `race_menu_run` (`0x00595d90`, PS2 `ExecuteRacingMenu`): it builds the
design-`0x16` Racing menu and dispatches practice (`race_mode` 1, 99 laps), qualifying (2, one lap),
the race (3, the value the mission 6 race also uses), replay load, multiplayer and exit. Its
sole caller is `engine_main` case `0x15`, immediately after `racing_ctor`; that path is reached
only through the `Racing` main-menu item the shipped executable deletes.

### 5a. The values of the four state fields

| Enum | Value | Name | Meaning |
|---|---|---|---|
| `E_race_mode` (`race_mode`) | 0 | `RACE_MODE_NONE` | nothing chosen |
| `E_race_mode` | 1 | `RACE_MODE_PRACTICE` | 99 laps, the player alone |
| `E_race_mode` | 2 | `RACE_MODE_QUALIFYING` | one lap alone; `racing_end_race` makes the grid order from the times and goes on with 3 |
| `E_race_mode` | 3 | `RACE_MODE_RACE` | the race against the opponents, also in mission 5 |
| `E_race_menu_mode` (`menu_mode`) | 1 | `RACE_MENU_CHAMPIONSHIP` | a round of a championship |
| `E_race_menu_mode` | 2 | `RACE_MENU_SINGLE_RACE` | a single race, also mission 5 |
| `E_race_menu_mode` | 3 | `RACE_MENU_REPLAY` | a loaded replay |
| `E_race_phase` (`phase`) | 0 | `RACE_PHASE_COUNTDOWN` | the start lights: 800 ms for the first step, then 1000 ms each |
| `E_race_phase` | 1 | `RACE_PHASE_RACING` | the race runs |
| `E_race_phase` | 2 | `RACE_PHASE_NET_START_WAIT` | network race only: 3000 ms before the start |
| `E_race_phase` | 3 | `RACE_PHASE_NET_LATENCY_WAIT` | network race only: the mean latency of the players, then 0 |
| `E_race_lock_state` (`lock_state`, `progress`) | 0 | `RACE_LOCK_WON` | round: the player came in among the first three; championship: he led the table after its last round |
| `E_race_lock_state` | 1 | `RACE_LOCK_OPEN` | can be raced |
| `E_race_lock_state` | 2 | `RACE_LOCK_LOCKED` | cannot be chosen yet |

The meaning of `progress` rests on its writers and readers: `racing_end_race` stores 0 in the championship that was just won and 1 in the
next one; `gui_race_championship_ctor` gives an entry the value 1.0 for 0 and 0.0 for 1 and disables it for 2; `race_run` opens the
championship screen after the last round when the value is 0.

### 5b. What `racing_game_init` makes and `racing_game_done` frees

| What | Made by | Freed by |
|---|---|---|
| gates and race cameras of `current_circuit` | `circuit_load_gates_from_scene` | `racing_game_done`: records deleted, vectors kept |
| `left_line`, `right_line` | `circuit_load_path` | `racing_game_done` empties them; the nodes belong to the navigation web |
| the records of the seven `segment_banks` | `racing_load_segments`, else `racing_create_segments` | `racing_game_done`: records deleted, vectors kept |
| cars, humans, drivers and models of the racers | `racing_place_cars` (§8c) | `racing_game_done` through `opponent_game_done` |
| `race_active` | 1 | 0 |
| `winners_actors`, `winners_models` | set to 0; filled by `racing_spawn_winners_scene` | `racing_release_winners_scene` only |
| circuits, championships, entrants, the storage of the banks | not here: `racing_ctor` and the menu or the script | `racing_dtor` |

`game_done` calls `racing_game_done` at the end of every scene with a race, and deletes the `C_racing` itself only while `mission6_race` is set. Leaving
a menu race through Exit Game while the winners' scene runs frees the six rows nowhere: the next `racing_game_init` overwrites them (static reading).

### 5c. The end of a race and its screens

`racing_end_race` runs once, in the frame in which the player gets a place. Then it goes from screen to screen; `gui_menu_execute_modal` returns an
`E_race_screen_result` for each. `race_game_loop` gets three values of the same set from the game menu during the race.

| `E_race_screen_result` | Name | What follows |
|---|---|---|
| `0xb` | `RACE_SCREEN_YES` | the question "Abort game?": the session is left, the function returns false |
| `0xc` | `RACE_SCREEN_NO` | back to the race results |
| `0x21` | `RACE_SCREEN_EXIT_GAME` | game menu: the race is left |
| `0x22` | `RACE_SCREEN_RESUME_GAME` | game menu: the race goes on |
| `0x23` | `RACE_SCREEN_SKIP_RACE` | game menu: the player is out of the race |
| `0x2f` | `RACE_SCREEN_CONTINUE` | `total_laps` is restored; after a qualifying the race follows (`rerun_race`), a single race is done, a championship shows its results |
| `0x30` | `RACE_SCREEN_SHOW_REPLAY` | `replay_playback` and `rerun_race` 1 |
| `0x31` | `RACE_SCREEN_SAVE_REPLAY` | `loadsave_replay_save` |
| `0x32` | `RACE_SCREEN_RETRY` | `rerun_race` 1 |
| `0x33` | `RACE_SCREEN_CHAMPIONSHIP_DONE` | the bonus car screen when one was won, else done |
| `0x34` | `RACE_SCREEN_BONUS_CAR_DONE` | done |
| `0x35` | `RACE_SCREEN_UNKNOWN_35` | as `0xb`; no screen returns it as a literal |
| `0x39` | `RACE_SCREEN_NET_CONTINUE` | network: the championship results once, then the lobby |
| `0x3a` | `RACE_SCREEN_NET_ABORT` | network: asks "Abort game?" |

Any other result ends the function and leaves `rerun_race` as it is. In mission 5 only `RACE_SCREEN_CONTINUE` is left: the replay buttons are off for a
single race of the mission, and `gui_race_results_tick` switches the retry off (static reading).

In a championship a place among the first three wins the round and opens the next one. The test looks at `finish_place` alone, so a retired
player with at most two racers in front of him passes it too (static reading).

### 5d. The difficulty

| `difficulty` | Scale of the qualifying times | Power factor in the camera's sector | Outside of it |
|---|---|---|---|
| 0 | 0.0 | 0.9 | 0.9 |
| 1 (default, mission 5) | 0.2 | 0.93 | 0.85 |
| 2 | 0.5 | 1.0 | 1.0 |
| 3 | 0.8 | 1.2 | 1.3 |
| 4 | 1.0 | 1.3 | 1.4 |

A qualifying time is `min + (max - min) * (1 - (0.8 * chance + 0.2 * scale))`, with the two limits of the car's class: level 0 lies between 0.2 and 1.0 of
the way from the shortest to the longest time, level 4 between 0.0 and 0.8. A car of class 7 or higher has no limits and gets 1 ms (static reading). The
power factors go to `C_driver.power_coeff_in_sector` and `power_coeff_out_sector`; the distance to the player cuts them (§6a).

### 5e. The winners' scene

`racing_spawn_winners_scene` fills the rows after a `RACE_MODE_RACE` of the racing menu; mission 5 leaves `race_game_loop` before it.

| Row | Actor | Frame name | Chosen by |
|---|---|---|---|
| 0 to 2 | `C_human` on a copy of the driver's model | `FMVZavod0%i` | `finish_place`; after the last round of a championship the place in the table |
| 3 to 5 | `C_car` on a copy of the car's model | `FMVcar0%i` | `finish_place` |

So after the last round a driver can stand beside the car of another racer (static reading). A row whose model or actor cannot be made stays 0.

## 6. The lap gates

`circuit_load_gates_from_scene` builds the gates from the mission's navigation web (`check.bin`).
Starting at the web node with ID `0x27c`, each node of the walk becomes a gate's **track node**;
its neighbour with exactly one connection is the gate's **outer marker**, the neighbour with more
connections is the next node of the walk, and neighbours with node category bit `0x8`
(category value 2, `structs/racecam.md` §4b) are race-camera nodes collected for `+0xcc`. The gates are linked into a ring. A gate prints the
checkpoint time when the first connection of its outer marker carries flag bit `0x80`. Circuit 0
(mission 6) has 27 gates; gates 9, 14 and 20 print.

**The zone test.** `racing_test_gate_crossing` puts a point inside gate *G*'s zone when, on the
X/Z plane, it lies between the infinite line of the previous gate and the infinite line of *G*:
`t = d_prev / (d_prev + d_cur)`, inside when `0 <= t <= 1`. The lines are unbounded, so a zone
has no side limit and appears again, mirrored, past the crossing point of two non-parallel
lines. Zones of different gates therefore overlap widely.

**The gate check.** Every 1000 ms (`C_racing+0x29c`) `racing_do_gates` runs for each racer.
`racing_test_gate` tests the current gate's zone, then the next gate's, then the previous gate's,
always in that order. The direction of the car is not tested anywhere. Its result:

| `E_gate_step` | Name | What `racing_do_gates` does |
|---|---|---|
| 0 | `GATE_STEP_STAY` | nothing |
| 1 | `GATE_STEP_FORWARD` | the next gate becomes the current one; off gate 0 with `start_crossing` clear the racer gets a lap |
| -1 | `GATE_STEP_BACK` | the gate before becomes the current one; onto gate 0 he loses a lap, `start_crossing` and `timed_lap` are cleared |
| -100 | `GATE_STEP_LOST` | `racing_test_all_gates` gives the lowest-numbered gate whose zone holds the car; lap and flags stay |

When gate 2 becomes the current one by a step forward, `start_crossing` is cleared, `timed_lap` is set and a racer with a driver
gets `rebuild_path`. A counted lap runs `racing_test_best_lap` when `timed_lap` is set. With the last lap the racer gets the
`position` of the sort after the check before as his `finish_place`: the racers are sorted after the gate check, so the place
is one check old (static reading). `lap` can go below 0.

In a network session only the machine that owns the car counts by itself: it counts the forward lap and posts it, but it only
posts the step back onto gate 0, so its own `lap` and flags stay there (static reading; `structs/net_event_msg.md` §1z).

### 6a. The distance between two racers

`racing_get_distance_by_gates` adds up `to_next` of the gates between the current gates of two racers, so the result moves in
whole gates. `racing_update_driver_power_coeff` takes it once a second for every AI racer against the player:

| Distance to the player | Factor on both power coefficients |
|---|---|
| behind him, or up to 100 units ahead | 1 |
| 100 to 150 units ahead | 0.7 |
| more than 150 units ahead | 0.6 |

Around the finish line the sum is wrong (static reading). A racer between the last gate and the line has gate 0 and still the old
`lap`, and counts as if he stood at the start of that lap: while the player is there, the AI racers behind him on the same lap
count as far ahead. For an opponent with a higher `lap` the way from the line to his gate is subtracted and not added
(`0x00616f12`), so his lead comes out too short by twice that way.

## 7. `C_championship` and `C_champ_circuit`

One championship per record of `tables/championship.def`; one `C_champ_circuit` per round. `C_championship+0x00` is the standings table, scanned by `championship_get_results` and rebuilt by `racing_fill_champ_results`.

`champ_circuit_set_lock_state` is the **track-unlock mechanism**: a place among the first three stores 0 (won) in the round and 1 (open) in the next one, and both go on to the `C_circuit`, which is what makes the track selectable in single-race mode. The racing mod's readme describes exactly this behaviour from the player's side ("Races can be played in reverse from single race menu once you unlock them through winning in championship").

### 7a. The best lap and best race tables

Both are vectors of `C_best_time *`, the fastest first; a time equal to an older one goes behind it.

| | `racing_test_best_lap` | `racing_test_best_race` |
|---|---|---|
| Table | `C_circuit.best_times`, at most 12 records | `C_champ_circuit.best_races`, at most 10 records |
| Time | `race_time` minus `lap_start_ms` | `race_time_ms` |
| Runs | for every timed lap, also in mission 5 | at the finish of a championship race |
| Faster than a row | goes before it; in a full table the last record leaves the vector | the same |
| Slower than all rows | appended while there is room, else dropped | the same |
| The racer's own field | `best_lap_ms`, and `new_lap_record` when the record is his fastest | `new_race_record` |
| Kept | in `mrtimes.sav` | until `racing_dtor` |

A record that leaves a full table is not deleted (static reading). The player's banner says "BEST LAP TIME" for a new first row, "lap time" else, and
"LAST LAP!" above it when one lap is left.

## 8. `C_opponent` — one racer

The heaviest class of the family: 30 PS2 methods, of which the overtaking AI (`Ojed*`, `TickObjizdecka`, `ObjzTestNodeValid*`) is more than half.

**An entrant's look is its car.** `opponent_game_init` builds the car model's file name from the car database record selected by the low 16 bits of `entrant_id` (`car_database_get_car_model`, `"%s%02d.i3d"`, whose two digits are that record's colour variant). No other `C_opponent` field carries a colour or a skin.

### 8a. The recovery of the player's car

`opponent_recover` runs for the player's racer when the recover action is pressed, and only while `recover_step` is 5, `phase` is
`RACE_PHASE_RACING` and the racer has a car and no place yet. The car does not have to be stuck. On the X/Z plane it takes the share of the way the
car has covered between the midpoints of the gate before and the current gate, lays a line across the track at that share of the two gates'
nodes, and meets the left and the right racing line with it. The car is put halfway between the two points, at the height it has, looking along the
left line.

| `recover_step` | Entered | Left |
|---|---|---|
| 5 | `opponent_game_init`; the end of the recovery | by `opponent_do_recover` |
| 0 | `opponent_do_recover`: one brake hold more, collisions off, opacity 0.2 | after 1000 ms |
| 1, 2, 3 | `opponent_tick_recover` | after 1000 ms each |
| 4 | `opponent_tick_recover`, after the fourth second | at once to 5: collisions on, opacity 1, one brake hold less |

An AI racer never gets here. When his car is not usable for more than 5000 ms and it is out of the camera's sector, `opponent_tick` sets it on the ground
where it is.

Static reading, worked out with the navigation web of circuit 0 and not tried in game: from the finish line until gate 2 becomes the current gate the
key does nothing, because the search for the left segment starts behind the last node of the line. In curves the cross line runs through the straight
connection of the two gates, so the new place can lie off the old one: up to 67 units in front of gate 12, 36 in front of gate 11, 28 in front of gate
4, elsewhere mostly under 5.

### 8b. The path of an AI racer

`opponent_create_driver_path` empties `C_driver.path` and appends one `S_car_node` (`structs/driver.md` §1a) per node of the left racing line. The node
points are the points of the segments of the car's bank; the first point of a segment is averaged with the last one of the segment before.

| Field of the node | Value |
|---|---|
| `entry_point[0]` | the point of the segment |
| `entry_point[1]`, `entry_point[2]` | the node of the left and of the right racing line with this index |
| `speed_cap` | the speed stored with the point |
| `segment_len[0]` | the distance to the node BEFORE; node 0: to the last node |
| `entry_index`, `entry_count`, `driving_lane_count` | 0, 1, 1 |
| `reach_radius`, `claim_flag` | 3.0, 1 |
| all others | 0 |

With `start_path` node 0 is moved onto the line of the first gate and the last node onto the line of the gate before it, each beside the racer's
`start_frame`: he leaves the grid in his own lane. The path is built so by `opponent_create_driver` and again while `start_crossing` is set.
The difficulty changes nothing in the path; it acts through the two power coefficients (§6a).

### 8c. What `opponent_game_init` makes

| Field | Made | Given back by `opponent_game_done` |
|---|---|---|
| `car` | `C_car`, a temporary actor of the game | the pointer is cleared; the game owns the actor |
| `car_model` | the model of the car, named `racing_car%u`, through the model cache | released |
| `player` | the player and network players: `C_player`, a temporary actor | the pointer is cleared; the game owns the actor |
| `driver_model_rig` | the model of the human or the driver, `racing_player` or `racing_driver%u` | taken out of the game's driver men, detached, released |
| `driver` | AI racers: `opponent_create_driver` | destroyed |
| `start_frame` | found by its name `start%i` | not cleared |

An AI racer first asks for the car model of the second colour bank (colour + 10) and takes the plain file when there is none. In a network session the
car and the player get the net id of the peer that owns them; an AI slot belongs to the player `slot_index` modulo the number of players.

### 8d. The overtaking of an AI racer

`opponent_tick_overtake` runs it every frame for a racer with a driver. An overtake puts two nodes of its own, `overtake_node_a` and `overtake_node_b`, into
the driver's path in front of the route node at the cursor. The next frame takes them out and plans them anew, until the overtake ends.

The angle from the own direction of travel to the forward axis of the target tells which edge of the target faces the racer; where the target
stands plays no part. The own forward line cuts that edge, and the half it cuts chooses between two ways around. Left, right, front and rear are those of
the TARGET.

| `E_overtake_dir` | Name | Edge that faces the racer, angle | Chosen when the line cuts | Node a, node b |
|---|---|---|---|---|
| `0x1` | `OVERTAKE_REAR_LEFT` | rear, below 45 or above 315 degrees | the left half | left rear, left front corner |
| `0x20` | `OVERTAKE_REAR_RIGHT` | rear | the right half | right rear, right front |
| `0x40` | `OVERTAKE_FRONT_LEFT` | front, 135 to 225 degrees | the left half | left front, left rear |
| `0x80` | `OVERTAKE_FRONT_RIGHT` | front | the right half | right front, right rear |
| `0x100` | `OVERTAKE_LEFT_REAR` | left, 45 to 135 degrees | the rear half | left rear, right rear |
| `0x400` | `OVERTAKE_LEFT_FRONT` | left | the front half | left front, right front |
| `0x800` | `OVERTAKE_RIGHT_FRONT` | right, 225 to 315 degrees | the front half | right front, left front |
| `0x200` | `OVERTAKE_RIGHT_REAR` | right | the rear half | right rear, left rear |

The corners are moved out by the x of the own car's size. When one direction of an edge is rejected the other one is taken; both nodes must pass
`opponent_test_node_vs_track_edges` and `opponent_test_node_vs_cars`, else the direction goes into `overtake_reject_mask` and the choice starts again.

| Step | Where | Condition |
|---|---|---|
| begins | `opponent_tick_overtake` | a car is predicted ahead (`C_driver.predicted_obstacle`) and the distance divided by the relative speed is below 2.7 seconds; the speed has no sign, so a car that drives away counts too |
| planned anew | `opponent_overtake`, once per frame | an overtake is on |
| ends | `opponent_overtake` | both directions of the facing edge are rejected |
| ends | `opponent_tick_overtake` | the cursor is past both nodes |
| ends | `opponent_tick_overtake` | no car predicted ahead, the target more than 4 units away, no node of the pair passed, the own speed below 1.2 times the target's |

While the pair is planned the cursor moves on over route nodes that do not lie past node b or lie nearer to it than 8 units, as long as the squared distance
from the own car stays below the squared distance of the target plus 400. `overtake_skip_count` counts them, and `opponent_end_overtake` looks through that many
nodes for the one nearest the car's front probe. A driver with a detour node (`DRIVER_STATE_DETOUR`, `structs/driver.md` §2a) neither begins nor ends an overtake.

Three things look like slips (static reading, what is seen on screen was not followed). At the end the cursor moves one node on while the car is still FARTHER
from the next node than 0.707 of the piece, and stays when it is nearer (`0x00611f6a` to `0x00611f81`), so near the end of a piece the driver keeps a node
that lies behind him. The length of node a is measured from the route node it is put in front of, all other lengths from the node before
(`0x00612652` and its seven sisters). The length written into the node behind the pair (`0x00613586`) stays when the pair is taken out, until the path is
built again.

### 8e. Wreck, death and finish of a racer

| State | Entered | What it does |
|---|---|---|
| off its wheels | `opponent_tick`: AI racer, slower than 1.0 with fewer than 3 wheels in contact (`CAR_USABLE_ON_WHEELS`) | counts `stuck_ms`; above 5000 the car is set on the ground, only out of the camera's sector. A car on its wheels in front of a wall never counts |
| wrecked | `opponent_tick`: AI racer, `car_is_usable` with `CAR_USABLE_CAN_DRIVE` is false: engine, gearbox or fuel at 0, dead, driver dead or a wheel lost | deletes the driver, then out of the race; `opponent_play_death` does nothing for him |
| out of the race | `opponent_set_death` with true, from `opponent_tick`, `racing_tick`, `race_game_loop` (Skip Race, death volume) or a network message | `retired` and `place_settled` 1, the last place still open, `lap_time` 0 |
| finished | `opponent_finish`, from `racing_do_gates` or a network message | `place_settled` 1, the place, `lap_time` = the race time; the car drives on |

A racer with `place_settled` cannot get out of the race any more, but `opponent_finish` does not test the flag: offline a racer who goes back over the finish line
and crosses it again gets a new place and time (static reading). The banner of either is shown for 2 seconds while the PLAYER has no place.

`opponent_set_death` counts the places from the end of `racers`. When all other racers are out, the one left gets place 1, also when he drops out himself;
`race_mission6_execute_loop` looks at the place alone, so mission 5 would count as won then (static reading).

## 9. The free comparators

Five callbacks of `crt_qsort`, which is not stable: racers that compare as equal stand in an order that depends on where they stood before.
Four have no direct call; `race_compare_champ_points` also calls `race_compare_participant_slot`.

| Comparator | Elements | Order |
|---|---|---|
| `race_compare_qualification_time` | `C_opponent *` | not retired with the shortest `qualify_time` first, then without a time (-1), then retired |
| `race_compare_result_points` | `S_standing` | the stored `points`, the most first; a tie compares as 0 |
| `race_compare_champ_points` | `C_opponent *` | the points `championship_get_results` finds for the racer, the most first; a tie goes by participant slot |
| `race_compare_participant_slot` | `C_opponent *` | AI racers by `S_net_ai_slot.slot_index`, then human players by `S_net_peer.slot`; a racer with neither record compares as equal |
| `race_compare_position` | `C_opponent *` | running before retired (these by `finish_place`), then the higher `lap`, the higher gate, the higher `zone_t` |

An AI racer goes in front of a human one (`0x00610e66` to `0x00610e75`). In `race_compare_position` gate 0 counts as the last gate of the
lap, and as the first while `start_crossing` is set; two racers with the same `zone_t` give -1 in both directions.
`racing_place_cars` sorts the grid of a network race by participant slot, and in a championship then by points, so that every
machine gets the same grid; `racing_fill_champ_results` sorts the table by the stored points.

## 10. Racing over the network

**Six message types belong to racing**, which makes the multiplayer racing mode the single
heaviest consumer of the event-message layer after `C_car`:

| type | what | producer |
|---|---|---|
| `0x31` | a lobby setting changed | `net_session_broadcast_setting` |
| `0x32` | an AI opponent added | `net_session_add_ai_racer` |
| `0x33` | an AI opponent removed | `net_session_remove_ai_racer` |
| `0x37` / `0x38` | a racer finished | `racing_do_gates` |
| `0x3a` | the race camera changed | `camera_tick` |

**The type-`0x31` selector map is a free field decode.** Its producer resolves the selector before
posting: 0 = `racing_get_current_circuit_id`, 1 = `g_racing+0x64`, 2 = `session+0x228` (also
written back to `g_racing+0x60`), 3 = `g_racing+0x27c`, 4 = `mirror_track` (`g_racing+0x2b4`),
5 = `racing_get_current_champ_id`. Selector 5 additionally prunes every racer whose car fails
`car_database_is_enabled_for_championship`.

**A 21-slot cap.** `net_session_add_ai_racer` refuses once peers + AI racers reach `0x15`.

The type-`0x3a` producer sits inside `camera_tick` (`Tick__8G_CameraFUi`), the `G_Camera`
per-frame driver: it picks `g_active_race_camera` from a range list and stores its index in the player's `race_camera_index`.
See `structs/camera.md`.

Full write-up of the message layer: `structs/net_event_msg.md`.

## 11. Coverage of the translation unit

`[0x0060c130, 0x00617a60)` enumerates to **120 real starts** — a scan for the decompiler's
Aggressive-Instruction-Finder artifact shapes finds none left in that range — and every body has
been read. The TU as a whole is 131/131.

### 11a. Measured coverage

| class | PC prefix | PC named in TU | PS2 methods | PS2 accounted |
|---|---|---|---|---|
| `C_racing` | `racing_` | 69 | 63 | 46 |
| `C_opponent` | `opponent_` | 26 | 30 | 26 |
| `C_circuit` | `circuit_` | 13 | 14 | 11 |
| `C_championship` | `championship_` | 8 | 11 | 8 |
| `C_champ_circuit` | `champ_circuit_` | 6 | 13 | 6 |
| `C_best_time` | `best_time_` | 1 | 1 | 1 |
| `C_racing_osegment` | - | 0 | 1 | 0 |
| *free functions of the TU* | `race_` / `gif_` / `line2d_` / `seg2d_` | 8 | 7 | 5 |

The figures are counted from the function registry `Game-ghidra.exe.functions.md` and the PS2
symbol table, never asserted.

### 11b. Twelve PC-only functions are the multiplayer half of `C_racing`

`racing_add_racer_for_player`, `racing_add_racer_for_ai_slot`,
`racing_bind_local_player_racer`, `racing_set_player_racer_model`,
`racing_remove_racer_for_player`, `racing_remove_racer_for_ai_slot`,
`racing_remove_opponent_at`, `racing_find_opponent_by_player`,
`racing_find_opponent_by_ai_slot`, plus `race_compare_participant_slot` and the two
`racing_pause_clock_*` helpers.

They all reach into the session object documented in `structs/net_session.md`. A `C_opponent`
carries exactly one back-pointer: `+0x50` to a human player record, `+0x54` to an AI opponent
slot. The distinguishing detail between the two adders is what the entrant brings: a human player
brings a **name string**, an AI slot brings an **index into the driver-name table**.

The other PC-only rows: the replay triple (`racing_get_replay_setup_size` /
`racing_save_replay_setup`, feeding `"savegame\reply%03d\r%02d"`), the winners' scene pair
(`racing_spawn_winners_scene` / `racing_release_winners_scene`, placing the top three at
the `"FMVZavod0%i"` / `"FMVcar0%i"` frames), `racing_next_finish_place`,
`racing_set_phase`, and the two per-class qualifying-time accessors.

### 11c. The segment subsystem is on the PC too — in a second translation unit

Three PC-side facts place it:

1. **`racing_get_segment_id_for_car`** (`0x00615230`) is `GetSegmentIdFromCarIdG__FUi`, at the
   exact matching rank — one of the three free functions in the PS2 gap at `0x003a3080`. It
   returns 0..6.
2. **`C_racing+0x2c4` is an array of seven segment banks.** `racing_ctor` builds them with
   `crt_ehvec_ctor(this+0x2c4, 0x10, 7, gif_vector_ctor, vector_dispose_at_0x04)`,
   `racing_game_done` frees all seven element by element, and `racing_game_init` copies a
   42-dword record out of `[i]` into the live trail at `+0x334`.
3. **The out-of-line segment methods sit at `[0x005c9720, 0x005ca290)`**, called from
   `racing_game_init` / `racing_game_done`. That mirrors the PS2 exactly: the PS2 emits
   `CreateSegments` / `LoadSegments` / `ClearSegments` / `GetSegments` / `GetSegmentTotalTime` in
   a **different link run**, next to `C_racecam`, not in the `C_racing` run.

The full write-up of that cluster is §12.

### 11d. PS2 methods with no PC start in this TU

Each was checked at the position of its PS2 callers inside the matching PC function.

Inlined, and marked in the PC decomp with `//` banners at the exact statement:
`GetLeftPath` / `GetRightPath` (in `racing_game_init` and `racing_activate_racers`),
`GetOpponentName` / `GetOpponentNameIdx` (in `racing_fill_opponent_name_and_model`),
`GetOpponentFromCar` (twice in `racing_predict_car_collision`), the four `OjedMe*` quadrant
arms (in `opponent_overtake`).

Absent, with the PC doing something else at the caller's position (§13):
`SetRCamIndexFirstRacer`, `GetSegmentTotalTime`, `GetRecoverTime`, `PreloadWrecks`,
`CreateBestTimes` with its comparator `compSegID`, the four small siblings of
`FinalPositionsSet` (`SetFinalPos`, `FinalPositionsClear`, `FinalPositionsStore`,
`FinalPositionsRestore`), and the six `C_championship` / `C_champ_circuit` best-time streamers. The two `C_circuit` loaders are one PC function,
`circuit_load_best_times` (§3).

## 12. The optimal-line SEGMENT system

The AI racing-line database, its own translation unit at `[0x005c9720, 0x005ca290)` — the second
PC cluster §11c places.

### 12a. What it stores

`C_racing` keeps **seven banks** of segments at `+0x2c4` (stride `0x10`), one per car
performance class; `racing_get_segment_id_for_car` (`0x00615230`) returns the bank index
0..6 from the car's top speed and model id, and `racing_get_segment_bank_for_car` is the
`C_racing` method that resolves it for the player's chosen car (`+0x64`).

Each bank holds pointers to `C_racing_optimal_segment` records:

(the record is §1i)

The class name `C_racing_osegment` does not settle whether its "o" stands for *optimal* or
*opponent*: the records are written by the best-time learner (§12b) and read by the
opponents' path builder (§12d), and no symbol or string of either build spells the word out.
The PC prefix follows the learner.

**`C_racing` EMBEDS one at `+0x334`** as the scratch record being recorded — byte-proven
by `lea ecx,[esi+0x334]` in `racing_ctor` calling `racing_optimal_segment_ctor`. The three
fields after it are the recorder's own cursors: `+0x3dc` current segment index, `+0x3e0`
point write cursor, `+0x3e4..+0x3ef` the last sampled car position.

**The class has NO destructor on either build.** No `__dt__17C_racing_osegment` symbol
exists in the PS2 ELF, and both builds free a record with a bare `operator delete`. The
record owns no pointer, so there is nothing to destroy — this is a measurement, not a gap.

### 12b. How it is filled — a best-time learner, not a recording

`racing_tick` calls `racing_record_segment_points` every frame with the car's position, its
displacement since the last frame and its speed. When the movement crosses the next cross-line
(left-path node *i* to right-path node *i*), the crossing point and the speed go into the scratch
record; a line that was missed is waited for. When the scratch fills,
`racing_finish_segment_and_advance` commits it into the bank **only if this lap's time for
that stretch beat the stored one** and the learn flag at `C_racing+0x2b6` is set, drops each
point onto the ground with a downward ray, then advances to the next segment.

That min-time gate is what makes the stored data an *optimal* line rather than a trace.

**The code never sets `segment_learn`**: its only store is the 0 of `racing_ctor`, so the commit is not reached and the banks
keep what was loaded or created. An in-game test is Open item 3.

### 12c. Files

| file | direction | when |
|---|---|---|
| `system\mrseg%i.sav` / `system\mrsegm%i.sav` | read | `racing_game_init`, per circuit id |
| `savegame\mrseg%i.sav` / `savegame\mrsegm%i.sav` | write | `racing_game_done` |

The `m` variant is selected by `mirror_track` (`C_racing+0x2b4`). The shipped data lives in `system\`; the copy in
`savegame\` holds the banks as they were loaded or created, and no function reads it back. When the file in
`system\` is missing or does not fit the track, `racing_create_segments` fills the banks.

Per bank the format is a segment count, then per segment: point count, segment time, the
points, the speeds. Every bank of the shipped `mrseg0.sav` has 16 segments with 140 path points in all, as many as the left racing line
of circuit 0 has nodes. The four banks of mission 5, read from the file:

| Bank | Car | `speed_cap` from, to | Sum of the segment times |
|---|---|---|---|
| 3 | `0x2b` | 18.1, 54.4 | 145131 ms |
| 4 | `0x2c` | 16.2, 55.0 | 113238 ms |
| 5 | `0x2d` | 17.4, 51.2 | 97872 ms |
| 6 | `0x3b` | 19.0, 55.5 | 89396 ms |

### 12d. Who reads it — the AI racers' driving line

`opponent_create_driver_path` resolves the bank of the racer's car class
(`racing_get_segment_id_for_car`, then `C_racing+0x2c4 + class * 0x10`) and copies each
segment's points and per-point speeds into the racer's `C_driver` path (`structs/driver.md`
§3). The stored line is what the AI racers drive along, at the speeds recorded with it.

## 13. PC vs PS2

All cross-build material for these classes lives in this section.

| Area | PC | PS2 |
|---|---|---|
| the optimal-line segment subsystem | present, but in a **second translation unit** at `[0x005c9720, 0x005ca290)` (§12) | in the `C_racing` run, as `C_racing_osegment` + `CreateSegments` / `LoadSegments` / `ClearSegments` / `GetSegments` / `GetSegmentTotalTime` |
| how a qualifying time is derived | interpolates between the circuit's per-class MIN/MAX tables from `circuits.def` | scales `GetSegmentTotalTime(segId, 0)` by a difficulty term |
| `championship.def` record | **0xb8 bytes** | 0xdc bytes |
| `carcyclopedia.def` record | **200 bytes** | 204 bytes |
| `circuits.def` record | 0x88 bytes | 0x88 bytes — the one table that is portable |
| best-times serialisation | writes the driver **name** as a 0x20-byte string via `dtaWrite` | writes a 0x10 record `{name INDEX, +0x20, +0x24}` via `G_Stream::WriteAdr` |
| `C_championship` instance | 0xe0 B | 0x5c B |
| `C_champ_circuit` instance | 0x74 B | 0x50 B |
| `C_circuit` instance | 0xdc B | 0xc8 B |
| championship ctor seed at `+0xcc`/`+0xd0` | `{2, 1}` | `{2, 2}` |
| `SetDeath` tail | stops after clearing the lap time | also writes the championship final position and refills the results |
| best-time loading | `racing_load_best_times` reads `savegame\mrtimes.sav` circuit by circuit through `circuit_load_best_times`; on failure `racing_ctor` writes the file from the circuits' tables, which are empty without a file | `LoadBestTimes(0)`; on failure `LoadBestTimes(1)`, which reads the `.dta` archive through `LoadBestTimesDta` (×3 classes); on failure again `CreateBestTimes` (sorted with `compSegID`); then `SaveBestTimes` |
| circuit best-time loaders | one function, `circuit_load_best_times` | two, `LoadBestTimes` and `LoadBestTimesDta` |
| full best-time tables | 12 laps, 10 races; the record taken out is not deleted | cut to 5 after an insert; the record is deleted |
| best-time file scope | circuits only | circuits and championships (`C_championship` / `C_champ_circuit` `SaveBestTimes`, `LoadBestTimes`, `LoadBestTimesDta`) |
| next race-camera racer | `racing_tick` calls `racing_set_race_camera_index(current + 1)`, `racing_end_race` calls it with 0 | both sites call `SetRCamIndexFirstRacer`: the first racer not yet placed, else the next one |
| segment completeness | no total-time test anywhere: qualifying times interpolate the circuit tables, `racing_init_racers` derives none, `opponent_create_driver_path` reads the bank directly | `GetSegmentTotalTime` in `GenerateQualification`, `InitRacers` and `CreateDriverPath` |
| recovery length | 4 steps of 1000 ms in `opponent_tick_recover`, constant | `GetRecoverTime` (0..3, from the difficulty) in `TickRecover` |
| wreck models | no preload step in `racing_game_init` (`racing_init_racers`, `racing_place_cars`, `racing_activate_racers`) | `PreloadWrecks` between `InitRacers` and `PlaceCars` loads every racer's wreck model |
| scene web-path node stride | 0x1e B | 0x20 B |
| the class emission run | a run of its own around `0x0060b770`, reached from the `.text` string xrefs | run 1, immediately after `C_racecam.cpp` |
| championship standings table (`C_championship+0x00`) | **21** `{C_opponent*, points}` slots ⇒ 20 entrants + the player | **6** slots ⇒ 5 entrants + the player |
| difficulty levels | **5** (`racing_get_power_coeff_by_difficulty` 0.9/0.9 · 0.93/0.85 · 1.0/1.0 · 1.2/1.3 · 1.3/1.4) | **4** (0.7/0.7 · 0.8/0.8 · 1.0/1.0 · 1.0/1.1) |
| AI rubber-banding law | by the distance in gates, only for racers ahead of the player: ×0.7 past 100 units, ×0.6 past 150 | takes ahead or behind from the race position; cuts the power of racers AHEAD (by up to 0.7, 0.4, 0.2, 0.1 for difficulty 0 to 3) and raises that of racers BEHIND (by up to 0.2, 0.2, 0.1, 0.1), growing over 300 units |
| grid placement | copies the `"start%i"` frame transform straight onto the car | additionally derives a lateral offset with `PrusecikPrimek` against the circuit's left/right racing lines |
| session back-pointers on `C_opponent` (`+0x50` / `+0x54`) | present — the multiplayer half of the class (§11b) | no trace |
| end of an overtake | the cursor goes one node on while the car is farther from the next node than 0.707 of the piece (§8d) | it goes on when the front probe is past the node at the cursor; the driver's `target_actor` is cleared too |
| length of the first overtaking node | from the route node it is put in front of | from the node before that one (`GetPrevDriverRoute`) |
| length of the node behind the removed pair | stays as the overtake wrote it | measured again from the node before |
| choice of the way around | by the angle alone; goes on when the lines are parallel and no direction was chosen | looks at the bearing of the target too; ends the overtake when no direction was chosen |
| target during an overtake | every car predicted ahead replaces it | only a nearer one |
| own speed at which an overtake is given up | below 1.2 times the target's | below the target's |
| overtaking node on a third car | rejected by `opponent_test_node_vs_cars` | `ObjzTestNodeValidCars` is empty |
| AI racer who does not move | nothing: only a car off its wheels is repaired | `opponent_recover` after 15000 ms within 1 unit |
| free comparators | **5** (adds `race_compare_result_points` + `race_compare_participant_slot`) | 3 (+ `compSegID`) |
| sort of the championship table | by the points stored in the rows (`race_compare_result_points`) | `compareChampPoint`: looks every total up through `GetResults`; on a tie a racer whose place is settled goes behind |
| compiled size of the comparators | `race_compare_qualification_time` 112 B, `race_compare_position` 272 B | `compareQtime` 184 B, `comparePos` 328 B |
| `C_game` frame-placement record | **0x34 bytes**, key at `+0x00` | 0x40 bytes, key at `+0x30` |
| `G_CarDatabase` car-list record | **0xa4 bytes** | 0xa8 bytes |
| camera-mode latches | **two** — `g_camera_last_vehicle_mode` (modes 7-15) and `g_camera_last_onfoot_mode` (modes 1-3) | one (`DAT_004f6290`, modes 7-15 only) |
| race phases in `Tick` | **four** — 0 countdown, 1 racing, **2 wait of 3000 ms before a network race (posts event `0xf`)**, **3 wait for the mean latency of the players** | two (0 and 1); anything else falls through |
| gate check period in `Tick` | **1000 ms** | 500 ms |
| neighbour order in `TestGate` | current, next, previous, always | current, then previous first when the racer's last zone parameter is below 0.5, otherwise next first |
| backward crossing of the finish gate in `DoGates` | lap counter −1, start-crossing flag cleared | lap counter kept, start-crossing flag set so the next finish crossing adds nothing |
| circuit 0 gates (`MISE06-AUTODROM/check.bin`) | 27 gates from 860 nodes | the same 27 gates, identical coordinates, from 409 nodes |

**The divergence runs BOTH ways.** The PS2 has the extra championship record fields, the
memory-card profile path and the champ-results tail; the PC has race phases 2 and 3 that the PS2
`Tick` does not have, two comparator helpers the PS2 lacks, the whole session back-pointer layer,
and a championship that holds four times as many entrants. Read this as "a different branch that
the PS2 later extended in some places and the PC extended in others", not as a strict ordering.

**Do not write "the PC inlined it" for the segment methods.** There is positive PC-side evidence
of a *different placement* — a second translation unit (§12) — not of absence.

### 13a. Field pairs

| class | PC | PS2 | field |
|---|---|---|---|
| `C_racing` | `+0x0c` | `+0x5f0` | `vector<C_circuit*>` |
| `C_racing` | `+0x1c` | `+0x5fc` | `vector<C_championship*>` |
| `C_racing` | `+0x30` | `+0xa54` | current `C_circuit` |
| `C_racing` | `+0x34` | `+0xa58` | current `C_champ_circuit` |
| `C_racing` | `+0x38` | `+0xa5c` | current `C_championship` |
| `C_racing` | `+0x3c` | `+0xab0` | difficulty level (5 levels on PC, 4 on PS2) |
| `C_racing` | `+0x40` | `+0x400` | the player's embedded entrant |
| `C_racing` | `+0x1d8` | `+0xa28` | entrant array |
| `C_racing` | `+0x228` | `+0xa3c` | live racer array |
| `C_racing` | `+0x27c` | `+0xab8` | total lap count |
| `C_racing` | `+0x284` | `+0xac0` | entrant count |
| `C_racing` | `+0x288` | `+0xac4` | live racer count |
| `C_racing` | `+0x2b7` | `+0xb07` | damage enabled (PS2 copies it into `zmisse6damage`) |
| `C_racing` | `+0x2b8` | `+0xaf0` | race-camera racer index |
| `C_racing` | `+0x2bc` / `+0x2c0` | `+0xaa0` / `+0xaa4` | race-camera cycle timer / dwell period (PS2 50000 ms) |
| `C_racing` | `+0x420` / `+0x424` | `+0xa90` / `+0xa94` | driver-power update accumulator / period (PS2 500 ms) |
| `C_circuit` | `+0x44` | `+0x4c` | gate vector |
| `C_circuit` | `+0x50` | `+0x00` | lock state (PS2 mirrors it at circuit `+0x00`) |
| `C_circuit` | `+0x58` | `+0x58` | best-lap table |
| `C_circuit` | `+0xb0` | `+0x64` | left racing line ¹ |
| `C_circuit` | `+0xc0` | `+0x70` | right racing line ¹ |
| `C_circuit` | `+0xd0` | `+0x7c` | race-camera nodes |
| `C_opponent` | `+0x00` | `+0x15c` | driver name |
| `C_opponent` | `+0x24` | `+0x180` | entrant id |
| `C_opponent` | `+0x28` | `+0x134` | `C_car*` |
| `C_opponent` | `+0x2c` | `+0x140` | `C_player*` |
| `C_opponent` | `+0x30` / `+0x34` | `+0x148` / `+0x14c` | car model / driver rig |
| `C_opponent` | `+0x38` | `+0x188` | qualification time |
| `C_opponent` | `+0x44` | `+0x1df` | place-settled guard |
| `C_opponent` | `+0x45` | `+0x1e0` | start-crossing flag |
| `C_opponent` | `+0x46` | `+0x1e1` | timed-lap flag |
| `C_opponent` | `+0x48` | `+0x144` | `C_driver*` |
| `C_opponent` | `+0x4c` | `+0x1cc` | zone parameter `t` |
| `C_opponent` | `+0x5c` | `+0x13c` | current gate |
| `C_opponent` | `+0x68` | `+0x198` | finishing place |
| `C_opponent` | `+0x6c` | `+0x19c` | lap counter |
| `C_opponent` | `+0x7c` | `+0x1a4` | current lap / finish time |
| `C_opponent` | `+0x80` | `+0x1e4` | retired flag |
| `C_opponent` | `+0x84` | `+0x1a8` | stuck timer |
| `C_opponent` | `+0x88` / `+0x8c` | `+0x154` / `+0x158` | recovery step timer / period |
| `C_opponent` | `+0x90` | `+0x1dc` | recovery step counter |
| `C_opponent` | `+0x194` | `+0x150` | grid start frame |
| `C_racing_gate` | `+0x00` / `+0x04` | `+0x10` / `+0x14` | track node / outer marker |
| `C_racing_gate` | `+0x14` / `+0x18` | `+0x18` / `+0x1c` | next / previous gate |
| `C_racing_gate` | `+0x1c` | `+0x20` | gate number |
| `C_racing_gate` | `+0x20` | `+0x2c` | prints checkpoint time |

¹ The sides are pinned by `RadarSetLeftEdge` taking `circuit+0x64` on PS2 and the vector at `+0xac` on PC, and
by `RadarSetRightEdge` for the right line.

**The PC↔PS2 delta is NOT uniform** — `+0x228`↔`+0xa3c` is `0x814`, `+0x288`↔`+0xac4` is
`0x83c`, `+0x2b7`↔`+0xb07` is `0x850`. Do not rebase band-wise; the two builds are different
revisions of the class, not a shifted copy (the same holds for `structs/detector.md` §7 and
`structs/pumper.md` §8).

### 13b. PS2-only methods

| PS2 VA | PS2 method | Why there is no PC function |
|---|---|---|
| 0x001dc4b0 | `GetSegments__8C_racingFUiUi` | absorbed by `racing_finish_segment_and_advance` |
| 0x001dc500 | `GetSegmentTotalTime__8C_racingFUiUi` | absent, with the PC doing something else at the caller's position: qualifying times interpolate the circuit tables |
| 0x001dbe40 | `GetRightPath__9C_circuitFv` | inlined into `racing_game_init` and `racing_activate_racers` |
| 0x001dbe60 | `GetLeftPath__9C_circuitFv` | inlined into `racing_game_init` and `racing_activate_racers` |
| 0x00395730 | `LoadBestTimes__9C_circuitFR8G_Stream` | one PC function, `circuit_load_best_times`, serves both PS2 loaders |
| 0x00395ce0 | `SetFinalPos__15C_champ_circuitFUiUi` | absent: one store behind a bound test; `champ_circuit_final_positions_set` has no such test, and the PS2 `FinalPositionsSet` does not call it either |
| 0x00395d10 | `FinalPositionsClear__15C_champ_circuitFv` | absent as a method: `champ_circuit_ctor` and `racing_set_current_champ_circuit` clear the places themselves |
| 0x00395d80 | `FinalPositionsRestore__15C_champ_circuitFv` | absent: the PC record has no second array of places |
| 0x00395da0 | `FinalPositionsStore__15C_champ_circuitFv` | absent: the PC record has no second array of places |
| 0x00399f70 | `SetRCamIndexFirstRacer__8C_racingFv` | absent, with the PC doing something else at the caller's position: `racing_tick` calls `racing_set_race_camera_index` with current + 1 |
| 0x0039b3e0 | `GetOpponentName__8C_racingFUi` | inlined into `racing_fill_opponent_name_and_model` |
| 0x0039b4d0 | `GetOpponentNameIdx__8C_racingFPc` | inlined into `racing_fill_opponent_name_and_model` |
| 0x0039c760 | `compSegID__FP11C_best_timeP11C_best_time` | the comparator of `CreateBestTimes`, absent with it |
| 0x0039c770 | `CreateBestTimes__8C_racingFv` | absent, with the PC doing something else at the caller's position: on a load failure `racing_ctor` writes the file from the empty tables |
| 0x0039e870 | `OjedMeZePredu__10C_opponentFP5C_car` | inlined into `opponent_overtake` |
| 0x0039eb80 | `OjedMeZleva__10C_opponentFP5C_car` | inlined into `opponent_overtake` |
| 0x0039ee90 | `OjedMeZprava__10C_opponentFP5C_car` | inlined into `opponent_overtake` |
| 0x0039f1a0 | `OjedMeZeZadu__10C_opponentFP5C_car` | inlined into `opponent_overtake` |
| 0x003a44d0 | `GetOpponentFromCar__8C_racingFP5C_car` | inlined into `racing_predict_car_collision`, twice |
| 0x003a59f0 | `GetRecoverTime__8C_racingFv` | absent, with the PC doing something else at the caller's position: `opponent_tick_recover` runs 4 steps of 1000 ms, constant |
| 0x003a5a60 | `SaveBestTimes__14C_championshipFR8G_Stream` | absent: the PC's best-time file holds circuits only |
| 0x003a5ae0 | `LoadBestTimes__14C_championshipFR8G_Stream` | absent: the PC's best-time file holds circuits only |
| 0x003a5b60 | `LoadBestTimesDta__14C_championshipFi` | absent: the PC's best-time file holds circuits only |
| 0x003a5be0 | `SaveBestTimes__15C_champ_circuitFR8G_Stream` | absent: the PC's best-time file holds circuits only |
| 0x003a5cb0 | `LoadBestTimes__15C_champ_circuitFR8G_Stream` | absent: the PC's best-time file holds circuits only |
| 0x003a5e10 | `LoadBestTimesDta__15C_champ_circuitFi` | absent: the PC's best-time file holds circuits only |
| 0x003a5f70 | `PreloadWrecks__8C_racingFv` | absent, with the PC doing something else at the caller's position: no preload step in `racing_game_init` |

## 14. Related

`basic/artifacts/racing.md` (the subsystem) · `basic/artifacts/racing/lap-gates-and-lap-glitch.md` (the gates in play) · `structs/racecam.md` · `structs/race_session.md` · `structs/net_session.md` · `structs/driver.md` (`S_car_node`, stride `0x70`) · `structs/racing_menus.md`.

## 15. Open items

1. **Offsets with no recovered meaning**, each with its store and the scope of the absence:

| Class | Offset | Field | Store | Scope |
|---|---|---|---|---|
| `C_racing` | +0x0 | `unread_00` | `racing_game_init` 0 | class census; offset 0 cannot be base-traced |
| `C_opponent` | +0x40 | `unused_40` | - | class census |
| `C_circuit` | +0x64 | `unused_64` | - | class census |
| `S_circuit_def` | +0x44, +0x64, +0x84 | `unread_44`, `unread_64`, `unread_84` | the file | `racing_load_circuits`, `circuit_ctor` |
| `S_championship_def` | +0x8 | `unread_08` | the file | `racing_load_champs` |

2. **`C_championship` `index`** has no reader (class census).
3. **In game (needs the racing mod):** drive a circuit twice, improving on one stretch, and check that `savegame\mrseg<circuit>.sav` grows or changes; that would confirm the learner runs in the shipped build rather than only in a developer configuration.
