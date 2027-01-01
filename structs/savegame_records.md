# `S_car_save_record` and its siblings — the packed records of the savegame stream

**Created** 2026-12-14 17:50 +0100 · **Modified** 2026-12-31 20:12 +0100

A savegame's actor section is one byte stream. Each class's `SaveGameSave` (vtable slot 23) first calls its base class's, then writes **one packed record
without alignment** at the stream cursor and moves the cursor past it; `SaveGameLoad` (slot 24) reads the same record back, and `SaveGameGetSize` (slot 22) returns
its size. The head that every actor record starts with is `S_actor_save_header` (`structs/actor.md`). `C_game`, `C_program`, `G_Inventory` and
`C_using_object` write their records the same way outside the actor vtable. A record starts with a version number, and the loader gives up when it differs.

| | |
|---|---|
| PC prefix | - |
| PC kind (`+0x10`) | - |
| PC vtable | - |
| PC base class | - |
| PC instance size | one per record, `0x0a` to `0x17e` bytes (§1); a saved frame name (§1v) is 2 bytes and its text |
| PC constructor | - |
| PC translation unit | none of its own: the savers and loaders lie in `[0x004531d0, 0x0061cba0)`, each in its class's unit (§3c) |
| PS2 class | - (§4) |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

A field that carries a class member's name holds that member unchanged; the typedef comment names the source only where it differs. Every record is byte-packed, so
most fields are not aligned.

### 1a. `S_airplane_save_record`

```c
typedef struct S_airplane_save_record { // 0x7c bytes, no alignment; C_airplane
    /* +0x000 */ uint8_t version;             // [H] 2; the loader refuses any other value
    /* +0x001 */ uint8_t unread_01[3];        // [U] the saver does not write it
    /* +0x004 */ E_airplane_state flight_state; // [H] the member of `C_airplane`
    /* +0x008 */ S_vector position;           // [H] cached_world_pos
    /* +0x014 */ float speed;                 // [H] the member of `C_airplane`
    /* +0x018 */ float segment_t;             // [H] the member of `C_airplane`
    /* +0x01c */ S_quat rot_cur;              // [H] the member of `C_airplane`
    /* +0x02c */ S_quat rot_spawn;            // [H] the member of `C_airplane`
    /* +0x03c */ uint8_t unread_3c[32];       // [U] the saver does not write it
    /* +0x05c */ int32_t node_target_index;   // [H] node_target as a web-path node index
    /* +0x060 */ int32_t node_prev_index;     // [H] node_prev as a web-path node index
    /* +0x064 */ float prop_angle;            // [H] the member of `C_airplane`
    /* +0x068 */ float prop_speed;            // [H] the member of `C_airplane`
    /* +0x06c */ uint8_t prop_disc_visible;   // [H] the member of `C_airplane`
    /* +0x06d */ uint8_t prop_blades_visible; // [H] the member of `C_airplane`
    /* +0x06e */ uint8_t unread_6e[2];        // [U] the saver does not write it
    /* +0x070 */ float engine_health[2];      // [H] the member of `C_airplane`
    /* +0x078 */ E_AIRPLANE_SOUND sound_cur;  // [H] the member of `C_airplane`
} S_airplane_save_record;
```

### 1b. `S_bottle_save_record`

```c
typedef struct S_bottle_save_record { // 0x53 bytes, no alignment; C_bottle
    /* +0x000 */ uint8_t version;            // [H] 1; the loader refuses any other value
    /* +0x001 */ S_vector position;          // [H] cached_world_pos
    /* +0x00d */ S_vector forward;           // [H] cached_forward
    /* +0x019 */ S_vector flight_dir;        // [H] the member of `C_bottle`
    /* +0x025 */ float flight_speed;         // [H] the member of `C_bottle`
    /* +0x029 */ float fall_accum;           // [H] the member of `C_bottle`
    /* +0x02d */ uint8_t end_sets_act_state; // [H] the member of `C_bottle`
    /* +0x02e */ S_vector contact_normal;    // [H] the member of `C_bottle`
    /* +0x03a */ float radius;               // [H] the member of `C_bottle`
    /* +0x03e */ S_vector frame_axis;        // [H] the member of `C_bottle`
    /* +0x04a */ int32_t bounce_count;       // [H] the member of `C_bottle`
    /* +0x04e */ uint8_t on_ground;          // [H] the member of `C_bottle`
    /* +0x04f */ int32_t ground_material;    // [H] the member of `C_bottle`
} S_bottle_save_record;
```

### 1c. `S_car_save_record`

```c
typedef struct S_car_save_record { // 0x7b bytes, no alignment; C_car
    /* +0x000 */ int16_t version;                    // [H] 3; the loader refuses any other value
    /* +0x002 */ uint8_t reset_flag;                 // [H] the member of `C_car`
    /* +0x003 */ uint8_t enter_protect;              // [H] the member of `C_car`
    /* +0x004 */ uint8_t police_target_link;         // [H] the member of `C_car`
    /* +0x005 */ uint8_t broken_motor;               // [H] the member of `C_car`
    /* +0x006 */ int32_t stall_phase_ms;             // [H] the member of `C_car`
    /* +0x00a */ int32_t stall_timer_ms;             // [H] the member of `C_car`
    /* +0x00e */ uint8_t stall_engine_runs;          // [H] the member of `C_car`
    /* +0x00f */ uint32_t path_ahead_state;          // [H] the member of `C_car`
    /* +0x013 */ uint8_t path_ahead_cached;          // [H] the member of `C_car`
    /* +0x014 */ uint8_t driverless_roll;            // [H] the member of `C_car`
    /* +0x015 */ int32_t tank_hit_count;             // [H] the member of `C_car`
    /* +0x019 */ int32_t tank_hit_max;               // [H] the member of `C_car`
    /* +0x01d */ uint8_t on_sidewalk;                // [H] the member of `C_car`
    /* +0x01e */ uint8_t is_traffic_car;             // [H] the member of `C_car`
    /* +0x01f */ int32_t model_level;                // [H] the member of `C_car`
    /* +0x023 */ uint32_t claim_mask;                // [H] the member of `C_car`
    /* +0x027 */ int32_t brake_hold_count;           // [H] the member of `C_car`
    /* +0x02b */ uint8_t destroy_motor;              // [H] the member of `C_car`
    /* +0x02c */ uint8_t destroy_motor_brake;        // [H] the member of `C_car`
    /* +0x02d */ uint8_t remove_at_game_done;        // [H] the member of `C_car`
    /* +0x02e */ int32_t ai_party_claim;             // [H] the member of `C_car`
    /* +0x032 */ uint8_t front_hit_static;           // [H] the member of `C_car`
    /* +0x033 */ uint8_t rear_hit_static;            // [H] the member of `C_car`
    /* +0x034 */ uint8_t unk_1ff3;                   // [H] the member of `C_car`
    /* +0x035 */ float climb_power_floor;            // [H] the member of `C_car`
    /* +0x039 */ float climb_power_scale;            // [H] the member of `C_car`
    /* +0x03d */ int32_t horn_yield_timer_ms;        // [H] the member of `C_car`
    /* +0x041 */ int32_t explosion_timer_ms;         // [H] the member of `C_car`
    /* +0x045 */ int32_t explosion_delay_ms;         // [H] the member of `C_car`
    /* +0x049 */ uint8_t explosion_pending;          // [H] the member of `C_car`
    /* +0x04a */ uint8_t show_damage;                // [H] the member of `C_car`
    /* +0x04b */ uint8_t holds_mafia_car_slot;       // [H] the member of `C_car`
    /* +0x04c */ uint8_t must_steal;                 // [H] the member of `C_car`
    /* +0x04d */ uint32_t effect_request_mask;       // [H] the member of `C_car`
    /* +0x051 */ uint32_t damage_inhibit_mask;       // [H] the member of `C_car`
    /* +0x055 */ float physics_substep_cap_s;        // [H] the member of `C_car`
    /* +0x059 */ uint8_t is_police_car;              // [H] the member of `C_car`
    /* +0x05a */ uint8_t is_gang_car;                // [H] the member of `C_car`
    /* +0x05b */ uint8_t replaced_by_wreck;          // [H] the member of `C_car`
    /* +0x05c */ int32_t lock_timer_ms;              // [H] the member of `C_car`
    /* +0x060 */ uint8_t lock_timer_locked;          // [H] the member of `C_car`
    /* +0x061 */ uint8_t auto_headlights_suppressed; // [H] the member of `C_car`
    /* +0x062 */ uint8_t collisions_off;             // [H] the member of `C_car`
    /* +0x063 */ float damage2_block[6];             // [H] the six floats from damage2_full_impulse on
} S_car_save_record;
```

### 1d. `S_detector_save_record`

```c
typedef struct S_detector_save_record { // 0xc bytes, no alignment; C_detector
    /* +0x000 */ uint8_t version;         // [H] 1; the loader refuses any other value
    /* +0x001 */ uint32_t inrange_mask;   // [H] the member of `C_detector`
    /* +0x005 */ bool signal;             // [H] the member of `C_detector`
    /* +0x006 */ uint8_t waiting_for_use; // [H] the member of `C_detector`
    /* +0x007 */ uint8_t waiting_for_hit; // [H] the member of `C_detector`
    /* +0x008 */ uint32_t action_code;    // [H] the action code of uo; the loader hands it to detector_create_using_object
} S_detector_save_record;
```

### 1e. `S_dog_save_record`

```c
typedef struct S_dog_save_record { // 0x64 bytes, no alignment; C_dog
    /* +0x000 */ uint8_t version;         // [H] 6; the loader refuses any other value
    /* +0x001 */ uint8_t unread_01[3];    // [U] the saver does not write it
    /* +0x004 */ S_vector position;       // [H] cached_world_pos
    /* +0x010 */ S_vector forward;        // [H] cached_forward
    /* +0x01c */ S_vector destination;    // [H] the member of `C_dog`
    /* +0x028 */ S_vector ground_normal;  // [H] the member of `C_dog`
    /* +0x034 */ float health;            // [H] the member of `C_dog`
    /* +0x038 */ E_dog_anim anim;         // [H] anim_cur; the loader stores it in anim_pending
    /* +0x03c */ float anim_phase;        // [H] the active clip's time over its length
    /* +0x040 */ E_dog_state state;       // [H] the member of `C_dog`
    /* +0x044 */ uint8_t blood_drops;     // [H] the member of `C_dog`
    /* +0x045 */ uint8_t anim_play_once;  // [H] the member of `C_dog`
    /* +0x046 */ uint8_t anim_use_track;  // [H] the member of `C_dog`
    /* +0x047 */ uint8_t overlay_active;  // [H] the member of `C_dog`
    /* +0x048 */ uint8_t hostile;         // [H] the member of `C_dog`
    /* +0x049 */ uint8_t unread_49[3];    // [U] the saver does not write it
    /* +0x04c */ uint32_t target_period;  // [H] the member of `C_dog`
    /* +0x050 */ uint32_t target_elapsed; // [H] the member of `C_dog`
    /* +0x054 */ uint32_t ground_elapsed; // [H] the member of `C_dog`
    /* +0x058 */ uint32_t bleed_elapsed;  // [H] the member of `C_dog`
    /* +0x05c */ int32_t node_cur_index;  // [H] node_cur as a web-path node index, -1 = none
    /* +0x060 */ int32_t node_prev_index; // [H] node_prev as a web-path node index, -1 = none
} S_dog_save_record;
```

### 1f. `S_door_save_record`

```c
typedef struct S_door_save_record { // 0xc bytes, no alignment; C_door
    /* +0x000 */ uint8_t version; // [H] 1; the loader refuses any other value
    /* +0x001 */ uint8_t state;   // [H] the member of `C_door`
    /* +0x002 */ float angle;     // [H] the member of `C_door`
    /* +0x006 */ E_door_flags flags; // [H] the member of `C_door`
    /* +0x00a */ uint8_t mirror;  // [H] the member of `C_door`
    /* +0x00b */ uint8_t locked;  // [H] the member of `C_door`
} S_door_save_record;
```

### 1g. `S_grenade_save_record`

```c
typedef struct S_grenade_save_record { // 0x1d bytes, no alignment; C_grenade
    /* +0x000 */ uint8_t version;           // [H] 1; the loader refuses any other value
    /* +0x001 */ uint8_t fuse_timed_armed;  // [H] the member of `C_grenade`
    /* +0x002 */ int32_t fuse_ms_remaining; // [H] the member of `C_grenade`
    /* +0x006 */ uint8_t fuse_on_impact;    // [H] the member of `C_grenade`
    /* +0x007 */ uint8_t do_explosion;      // [H] the member of `C_grenade`
    /* +0x008 */ float explosion_radius;    // [H] the member of `C_grenade`
    /* +0x00c */ float explosion_damage;    // [H] the member of `C_grenade`
    /* +0x010 */ uint8_t do_fire;           // [H] the member of `C_grenade`
    /* +0x011 */ int32_t fire_lifetime_ms;  // [H] the member of `C_grenade`
    /* +0x015 */ float fire_radius;         // [H] the member of `C_grenade`
    /* +0x019 */ float fire_damage_rate;    // [H] the member of `C_grenade`
} S_grenade_save_record;
```

### 1h. `S_human_save_record`

```c
typedef struct S_human_save_record { // 0x17e bytes, no alignment; C_human
    /* +0x000 */ uint8_t version;                 // [H] 6; the loader refuses any other value
    /* +0x001 */ S_vector position;               // [H] cached_world_pos
    /* +0x00d */ S_vector forward;                // [H] cached_forward
    /* +0x019 */ uint32_t anim_slot;              // [H] the loader stores it in cur_anim_id
    /* +0x01d */ uint32_t act_state;              // [H] the member of `C_human`
    /* +0x021 */ int32_t seat_index;              // [H] the member of `C_human`
    /* +0x025 */ uint8_t crouched;                // [H] the member of `C_human`
    /* +0x026 */ uint8_t aimed;                   // [H] the member of `C_human`
    /* +0x027 */ uint8_t anim_side;               // [H] the member of `C_human`
    /* +0x028 */ uint8_t shooting;                // [H] the member of `C_human`
    /* +0x029 */ S_vector shot_target;            // [H] the member of `C_human`
    /* +0x035 */ uint32_t throw_charge_start_ms;  // [H] the member of `C_human`
    /* +0x039 */ uint8_t throw_charging;          // [H] the member of `C_human`
    /* +0x03a */ uint32_t melee_button_ms;        // [H] the member of `C_human`
    /* +0x03e */ int32_t melee_combo_step;        // [H] the member of `C_human`
    /* +0x042 */ uint8_t guard_clip_active;       // [H] the member of `C_human`
    /* +0x043 */ uint8_t sniper_mode;             // [H] the member of `C_human`
    /* +0x044 */ float aim_pitch;                 // [H] the member of `C_human`
    /* +0x048 */ uint8_t pose_moving;             // [H] the member of `C_human`
    /* +0x049 */ S_vector pose_target_back1;      // [H] the member of `C_human`
    /* +0x055 */ S_vector pose_target_back2;      // [H] the member of `C_human`
    /* +0x061 */ S_vector pose_target_neck;       // [H] the member of `C_human`
    /* +0x06d */ uint16_t movement_mode;          // [H] the low word of movement_mode
    /* +0x06f */ uint16_t vehicle_transition;     // [H] the low word of vehicle_transition
    /* +0x071 */ float fall_speed;                // [H] the member of `C_human`
    /* +0x075 */ S_vector velocity;               // [H] the member of `C_human`
    /* +0x081 */ float turn_rate;                 // [H] the member of `C_human`
    /* +0x085 */ float coast_velocity[3];         // [H] the member of `C_human`
    /* +0x091 */ float motion_ramp;               // [H] the member of `C_human`
    /* +0x095 */ float ground_normal[3];          // [H] the member of `C_human`
    /* +0x0a1 */ int32_t mode_timer_ms;           // [H] the member of `C_human`
    /* +0x0a5 */ int32_t corpse_finish_ms;        // [H] the member of `C_human`
    /* +0x0a9 */ int32_t agony_clip_band;         // [H] the member of `C_human`
    /* +0x0ad */ int32_t agony_repeats_left;      // [H] the member of `C_human`
    /* +0x0b1 */ uint32_t last_shot_ms;           // [H] the member of `C_human`
    /* +0x0b5 */ uint32_t track_sweep_active;     // [H] the member of `C_human`
    /* +0x0b9 */ S_vector track_sweep_pos;        // [H] the member of `C_human`
    /* +0x0c5 */ int32_t railway_car_index;       // [H] the member of `C_human`
    /* +0x0c9 */ int32_t idle_variation_timer_ms; // [H] the member of `C_human`
    /* +0x0cd */ int32_t clip_hold_ms;            // [H] the member of `C_human`
    /* +0x0d1 */ int32_t seated_state;            // [H] the member of `C_human`
    /* +0x0d5 */ int32_t seated_step_ms;          // [H] the member of `C_human`
    /* +0x0d9 */ uint32_t seated_anim_stage;      // [H] the member of `C_human`
    /* +0x0dd */ float seated_clip_time;          // [H] the member of `C_human`
    /* +0x0e1 */ float aim_ratio;                 // [H] the member of `C_human`
    /* +0x0e5 */ float prop_cur[16];              // [H] the member of `C_human`
    /* +0x125 */ float prop_max[16];              // [H] the member of `C_human`
    /* +0x165 */ uint32_t ground_material;        // [H] the member of `C_human`
    /* +0x169 */ int32_t wingman_slot;            // [H] the member of `C_human`
    /* +0x16d */ uint32_t wingman_portrait;       // [H] the member of `C_human`
    /* +0x171 */ int32_t blood_drips_left;        // [H] the member of `C_human`
    /* +0x175 */ int32_t blood_drip_timer_ms;     // [H] the member of `C_human`
    /* +0x179 */ int16_t print_total;             // [H] the member of `C_human`
    /* +0x17b */ int16_t prints_left;             // [H] the member of `C_human`
    /* +0x17d */ uint8_t print_texture;           // [H] the member of `C_human`
} S_human_save_record;
```

### 1i. `S_player_save_record`

```c
typedef struct S_player_save_record { // 0x22 bytes, no alignment; C_player
    /* +0x000 */ uint8_t version;             // [H] 1; the loader refuses any other value
    /* +0x001 */ E_drive_axis_bits drive_primary_bits; // [H] the member of `C_player`
    /* +0x003 */ float turn_last_input;       // [H] the member of `C_player`
    /* +0x007 */ float turn_idle_s;           // [H] the member of `C_player`
    /* +0x00b */ float turn_pending;          // [H] the member of `C_player`
    /* +0x00f */ float alpha;                 // [H] the member of `C_player`
    /* +0x013 */ float alpha_target;          // [H] the member of `C_player`
    /* +0x017 */ float shot_accuracy_spread;  // [H] the member of `C_player`
    /* +0x01b */ int32_t aim_hold_ms;         // [H] the member of `C_player`
    /* +0x01f */ uint8_t horn_held;           // [H] the member of `C_player`
    /* +0x020 */ uint8_t walk_run_toggle;     // [H] the member of `C_player`
    /* +0x021 */ uint8_t controls_locked;     // [H] the member of `C_player`
} S_player_save_record;
```

### 1j. `S_pumper_save_record`

```c
typedef struct S_pumper_save_record { // 0x60 bytes, no alignment; C_pumper
    /* +0x000 */ uint8_t version;            // [H] 5; the loader refuses any other value
    /* +0x001 */ uint8_t unread_01[3];       // [U] the saver does not write it
    /* +0x004 */ uint32_t unread_cc;         // [H] the member of `C_pumper`
    /* +0x008 */ E_pumper_action action;     // [H] the member of `C_pumper`
    /* +0x00c */ S_vector position;          // [H] cached_world_pos
    /* +0x018 */ S_vector forward;           // [H] cached_forward
    /* +0x024 */ uint32_t anim_pending;      // [H] the member of `C_pumper`
    /* +0x028 */ uint8_t anim_play_once;     // [H] the member of `C_pumper`
    /* +0x029 */ uint8_t anim_use_track;     // [H] the member of `C_pumper`
    /* +0x02a */ uint8_t unread_2a[2];       // [U] the saver does not write it
    /* +0x02c */ float anim_phase;           // [H] the active clip's time over its length
    /* +0x030 */ int32_t hose_anim_time;     // [H] the hose model's animation time
    /* +0x034 */ int32_t next_node_index;    // [H] next_node as a web-path node index, -1 = none
    /* +0x038 */ int32_t prev_node_index;    // [H] prev_node as a web-path node index, -1 = none
    /* +0x03c */ int32_t third_node_index;   // [H] third_node as a web-path node index, -1 = none
    /* +0x040 */ uint32_t served_car_guid;   // [H] the net_guid of served_car, -1 = none
    /* +0x044 */ uint32_t refuel_duration;   // [H] the member of `C_pumper`
    /* +0x048 */ float fuel_per_ms;          // [H] the member of `C_pumper`
    /* +0x04c */ uint8_t fuel_flowing;       // [H] the member of `C_pumper`
    /* +0x04d */ uint8_t unread_4d[3];       // [U] the saver does not write it
    /* +0x050 */ uint32_t dwell_period;      // [H] the member of `C_pumper`
    /* +0x054 */ uint32_t dwell_timer;       // [H] the member of `C_pumper`
    /* +0x058 */ uint8_t repeat_count;       // [H] the member of `C_pumper`
    /* +0x059 */ uint8_t cigarette_hand_on;  // [H] bit 0 of cigarette_hand's flags
    /* +0x05a */ uint8_t pack_hand_on;       // [H] bit 0 of pack_hand's flags
    /* +0x05b */ uint8_t cigarette_mouth_on; // [H] bit 0 of cigarette_mouth's flags
    /* +0x05c */ uint8_t pack_left_hand_on;  // [H] bit 0 of pack_left_hand's flags
    /* +0x05d */ uint8_t unread_5d[3];       // [U] the saver does not write it
} S_pumper_save_record;
```

### 1k. `S_turnout_save_record`

```c
typedef struct S_turnout_save_record { // 0x10 bytes, no alignment; C_turnout
    /* +0x000 */ uint8_t version;      // [H] 2; the loader refuses any other value
    /* +0x001 */ uint8_t unread_01[3]; // [U] the saver does not write it
    /* +0x004 */ E_turnout_state state; // [H] the member of `C_turnout`
    /* +0x008 */ uint8_t unread_08[4]; // [U] the saver does not write it
    /* +0x00c */ float blade_angle;    // [H] the member of `C_turnout`
} S_turnout_save_record;
```

### 1l. `S_physical_object_save_record`

```c
typedef struct S_physical_object_save_record { // 0xd3 bytes, no alignment; C_PhThing
    /* +0x000 */ int16_t version;            // [H] 4; the loader refuses any other value
    /* +0x002 */ S_vector position;          // [H] the frame position
    /* +0x00e */ S_vector local_centre;      // [H] the member of `C_PhThing`
    /* +0x01a */ S_quat rotation;            // [H] the frame rotation
    /* +0x02a */ uint32_t body_type;         // [H] the member of `C_PhThing`
    /* +0x02e */ uint8_t full_inertia;       // [H] the member of `C_PhThing`
    /* +0x02f */ float max_substep_s;        // [H] the member of `C_PhThing`
    /* +0x033 */ float mass;                 // [H] the member of `C_PhThing`
    /* +0x037 */ S_vector inv_inertia_diag;  // [H] the member of `C_PhThing`
    /* +0x043 */ S_matrix inv_inertia_world; // [H] the member of `C_PhThing`
    /* +0x083 */ S_vector linear_velocity;   // [H] the member of `C_PhThing`
    /* +0x08f */ S_vector angular_velocity;  // [H] the member of `C_PhThing`
    /* +0x09b */ float friction;             // [H] the member of `C_PhThing`
    /* +0x09f */ float restitution_factor;   // [H] the member of `C_PhThing`
    /* +0x0a3 */ float contact_skin;         // [H] the member of `C_PhThing`
    /* +0x0a7 */ float contact_stiffness;    // [H] the member of `C_PhThing`
    /* +0x0ab */ float box_mass_x4;          // [H] the member of `C_PhThing`
    /* +0x0af */ float wheel_width;          // [H] the member of `C_PhThing`
    /* +0x0b3 */ float wheel_radius;         // [H] the member of `C_PhThing`
    /* +0x0b7 */ float wheel_damping;        // [H] the member of `C_PhThing`
    /* +0x0bb */ float contact_force;        // [H] the member of `C_PhThing`
    /* +0x0bf */ S_vector contact_point;     // [H] the member of `C_PhThing`
    /* +0x0cb */ float contact_skin_2;       // [H] contact_skin a second time; the loader skips it
    /* +0x0cf */ float rest_lifetime_s;      // [H] the member of `C_PhThing`
} S_physical_object_save_record;
```

### 1m. `S_wagon_save_record`

```c
typedef struct S_wagon_save_record { // 0x5f bytes, no alignment; C_wagon
    /* +0x000 */ uint8_t version;              // [H] 1; the loader refuses any other value
    /* +0x001 */ S_vector position;            // [H] cached_world_pos
    /* +0x00d */ S_vector forward;             // [H] cached_forward
    /* +0x019 */ S_vector front_position;      // [H] the member of `C_wagon`
    /* +0x025 */ S_vector rear_position;       // [H] the member of `C_wagon`
    /* +0x031 */ float target_speed;           // [H] the member of `C_wagon`
    /* +0x035 */ float speed;                  // [H] the member of `C_wagon`
    /* +0x039 */ uint8_t halted;               // [H] the member of `C_wagon`
    /* +0x03a */ uint32_t halt_ms;             // [H] the member of `C_wagon`
    /* +0x03e */ uint8_t forward_path_open;    // [H] the member of `C_wagon`
    /* +0x03f */ int32_t path_clear_countdown; // [H] the member of `C_wagon`
    /* +0x043 */ uint32_t linked_actor_guid;   // [H] the net_guid of linked_actor, -1 = none
    /* +0x047 */ uint32_t event_owner_guid;    // [H] the net_guid of event_program's owner, -1 = none
    /* +0x04b */ uint32_t event_id;            // [H] the member of `C_wagon`
    /* +0x04f */ uint16_t forward_count;       // [H] the forward node words that follow the record
    /* +0x051 */ uint16_t back_count;          // [H] the back node words that follow those
    /* +0x053 */ S_vector direction;           // [H] the member of `C_wagon`
} S_wagon_save_record;
```

### 1n. `S_pedestrian_manager_save_head`

```c
typedef struct S_pedestrian_manager_save_head { // 0xa bytes, no alignment; C_traffic_generator
    /* +0x000 */ uint8_t version;              // [H] 1; the loader refuses any other value
    /* +0x001 */ uint8_t selected;             // [H] the member of `C_traffic_generator`
    /* +0x002 */ int32_t live_count;           // [H] also the number of pedestrian records that follow
    /* +0x006 */ int32_t spawn_accumulator_ms; // [H] the member of `C_traffic_generator`
} S_pedestrian_manager_save_head;
```

### 1o. `S_program_save_record`

```c
typedef struct S_program_save_record { // 0x27 bytes, no alignment; C_program
    /* +0x000 */ uint8_t version;           // [H] 2; the loader refuses any other value
    /* +0x001 */ int32_t pc;                // [H] the member of `C_program`
    /* +0x005 */ int32_t instr_elapsed_ms;  // [H] the member of `C_program`
    /* +0x009 */ int32_t susp_elapsed_ms;   // [H] the member of `C_program`
    /* +0x00d */ int32_t susp_game_time_ms; // [H] the member of `C_program`
    /* +0x011 */ uint16_t retstack_count;   // [H] the return-stack words that follow the record
    /* +0x013 */ int32_t float_reg_count;   // [H] the member of `C_program`
    /* +0x017 */ int32_t frame_reg_count;   // [H] the member of `C_program`
    /* +0x01b */ int32_t actor_reg_count;   // [H] the member of `C_program`
    /* +0x01f */ float ai_priority;         // [H] the member of `C_program`
    /* +0x023 */ uint8_t running;           // [H] the member of `C_program`
    /* +0x024 */ uint8_t stop_on_return;    // [H] the member of `C_program`
    /* +0x025 */ uint8_t in_compact_block;  // [H] the member of `C_program`
    /* +0x026 */ E_compact_dir compact_dir; // [H] the member of `C_program`; `structs/program.md` §2q
} S_program_save_record;
```

Behind the record follow, without padding: the return stack, 2 bytes per frame; the float registers,
4 bytes each; per actor register one reference `{name size, kind, name}` with 4-byte size and kind,
written by `actor_ref_save_write`; per frame register one `S_saved_frame_name` (§1v). Actors and
frames are saved by name and looked up by name in the loader.

### 1p. `S_game_save_record`

```c
typedef struct S_game_save_record { // 0x43 bytes, no alignment; C_game
    /* +0x000 */ uint8_t version;            // [H] 10; the loader refuses any other value
    /* +0x001 */ int32_t frame_time_ms;      // [H] the member of `C_game`
    /* +0x005 */ int32_t tick_stamp;         // [H] the member of `C_game`
    /* +0x009 */ int32_t mission_number;     // [H] C_mission mission_number; the loader skips it
    /* +0x00d */ uint8_t timer_shown;        // [H] 1 = the mission timer is on the screen
    /* +0x00e */ uint32_t timer_interval;    // [H] hud_timer_get_interval
    /* +0x012 */ uint32_t timer_hours;       // [H] hud_timer_get_time, first value
    /* +0x016 */ uint32_t timer_minutes;     // [H] hud_timer_get_time, second value
    /* +0x01a */ uint32_t timer_seconds;     // [H] hud_timer_get_time, third value
    /* +0x01e */ int32_t inventory_count;    // [H] the inventory_stack records that follow
    /* +0x022 */ int32_t character_count;    // [H] the character_stack floats that follow
    /* +0x026 */ int32_t float_count;        // [H] the float_stack floats that follow
    /* +0x02a */ int32_t media_count;        // [H] the media records that follow, full save only
    /* +0x02e */ int32_t fade_count;         // [H] the media_fades records that follow, full save only
    /* +0x032 */ int32_t media_id_next;      // [H] the member of `C_game`
    /* +0x036 */ int32_t city_music_current; // [H] -1 in a short save
    /* +0x03a */ int32_t city_music_outgoing; // [H] -1 in a short save
    /* +0x03e */ uint8_t score_on;           // [H] the member of `C_game`
    /* +0x03f */ int32_t score;              // [H] the member of `C_game`
} S_game_save_record;
```

### 1q. `S_game_media_save_record`

```c
typedef struct S_game_media_save_record { // 0x19 bytes, no alignment; S_i_show
    /* +0x000 */ int32_t id;             // [H] the member of `S_i_show`
    /* +0x004 */ uint32_t flags;         // [H] the member of `S_i_show`
    /* +0x008 */ uint32_t name_length;   // [H] the characters of the name that follow the record
    /* +0x00c */ uint8_t playing;        // [H] 1 = the show was playing
    /* +0x00d */ uint32_t position;      // [H] the play position, 0 when not playing
    /* +0x011 */ uint32_t position_high; // [H] always 0
    /* +0x015 */ float volume;           // [H] the show volume over music_volume, at most 1
} S_game_media_save_record;
```

### 1r. `S_using_object_save_record`

```c
typedef struct S_using_object_save_record { // 0x30 bytes, no alignment; S_using_object
    /* +0x000 */ game_item_id item_id;   // [H] the item; always above 1
    /* +0x002 */ uint16_t magazine_out;  // [H] copied with item_id in one dword
    /* +0x004 */ uint32_t clip_ammo;     // [H] action_code, or a dropped weapon's clip_ammo
    /* +0x008 */ uint32_t reserve_ammo;  // [H] the member of `S_using_object`
    /* +0x00c */ S_using_object *source; // [H] self, or a dropped weapon's source_record
    /* +0x010 */ S_vector position;      // [H] the frame's world position
    /* +0x01c */ S_quat rotation;        // [H] the frame's world rotation
    /* +0x02c */ float radius_sq;        // [H] 0.5 for a dropped weapon
} S_using_object_save_record;
```

### 1s. `S_inventory_save_record`

```c
typedef struct S_inventory_save_record { // 0xc4 bytes, no alignment; G_Inventory
    /* +0x000 */ uint32_t flags;        // [H] can_carry_big_weapon, with bit 7 = in_car
    /* +0x004 */ S_GameItem in_hand;    // [H] the member of `G_Inventory`
    /* +0x014 */ S_GameItem car_slot;   // [H] the member of `G_Inventory`
    /* +0x024 */ S_GameItem belt[5];    // [H] the member of `G_Inventory`
    /* +0x074 */ S_GameItem big_weapon; // [H] the member of `G_Inventory`
    /* +0x084 */ S_GameItem extra[4];   // [H] item 0 = empty
} S_inventory_save_record;
```

### 1t. `S_pedestrian_save_record`

```c
typedef struct S_pedestrian_save_record { // 0xbc bytes, no alignment; C_traffic_element
    /* +0x000 */ uint16_t slot;                   // [H] the arena index of the pedestrian
    /* +0x002 */ uint8_t is_corpse;               // [H] the member of `C_traffic_element`
    /* +0x003 */ float position[3];               // [H] the member of `C_traffic_element`
    /* +0x00f */ float direction[3];              // [H] the member of `C_traffic_element`
    /* +0x01b */ float velocity[3];               // [H] the member of `C_traffic_element`
    /* +0x027 */ float anim_start_position[3];    // [H] the member of `C_traffic_element`
    /* +0x033 */ uint8_t in_camera_sector;        // [H] the member of `C_traffic_element`
    /* +0x034 */ float player_distance_sq;        // [H] the member of `C_traffic_element`
    /* +0x038 */ int32_t spawn_grace_ticks;       // [H] the member of `C_traffic_element`
    /* +0x03c */ int32_t target_node;             // [H] the member of `C_traffic_element`
    /* +0x040 */ float target_pos[3];             // [H] the member of `C_traffic_element`
    /* +0x04c */ float node_radius;               // [H] the member of `C_traffic_element`
    /* +0x050 */ int32_t previous_node;           // [H] the member of `C_traffic_element`
    /* +0x054 */ float path_points[12];           // [H] the four path_points, three floats each
    /* +0x084 */ int32_t path_state;              // [H] the member of `C_traffic_element`
    /* +0x088 */ float alpha;                     // [H] the loader sets 1.0 instead
    /* +0x08c */ float alpha_rate;                // [H] the member of `C_traffic_element`
    /* +0x090 */ float health;                    // [H] the member of `C_traffic_element`
    /* +0x094 */ int32_t current_anim;            // [H] the loader stores it in target_anim
    /* +0x098 */ int32_t following_anim;          // [H] the member of `C_traffic_element`
    /* +0x09c */ uint8_t anim_one_shot;           // [H] the member of `C_traffic_element`
    /* +0x09d */ uint8_t following_anim_one_shot; // [H] the member of `C_traffic_element`
    /* +0x09e */ int32_t anim_end_ms;             // [H] the member of `C_traffic_element`
    /* +0x0a2 */ int32_t ground_probe_ms;         // [H] the member of `C_traffic_element`
    /* +0x0a6 */ int32_t wait_ms;                 // [H] the member of `C_traffic_element`
    /* +0x0aa */ uint8_t side_stepping;           // [H] the member of `C_traffic_element`
    /* +0x0ab */ uint32_t unread_198;             // [H] the member of `C_traffic_element`
    /* +0x0af */ uint8_t panicking;               // [H] the member of `C_traffic_element`
    /* +0x0b0 */ uint8_t standing;                // [H] the member of `C_traffic_element`
    /* +0x0b1 */ uint8_t panic_latch;             // [H] the member of `C_traffic_element`
    /* +0x0b2 */ int32_t panic_expiry_ms;         // [H] the member of `C_traffic_element`
    /* +0x0b6 */ uint8_t mega_panic_level;        // [H] the member of `C_traffic_element`
    /* +0x0b7 */ uint8_t promoted;                // [H] the member of `C_traffic_element`
    /* +0x0b8 */ uint32_t assigned_car_guid;      // [H] the net_guid of assigned_car, -1 = none
} S_pedestrian_save_record;
```

### 1u. `S_vehicle_save_record` — the constant-size head of a vehicle's saved state, 0x171 bytes

`vehicle_save_state` writes it and `vehicle_load_state` refuses any version but 9. Light rows of 0xc bytes,
`S_vehicle_zone_save` rows, seat rows and wheel rows follow it.

```c
typedef struct S_vehicle_save_record {   // 0x171 bytes, packed
    /* +0x00 */ uint32_t version;               // [H] 9
    /* +0x04 */ int32_t size;                   // [H] size of the whole save block
    /* +0x08 */ float root_pos[3];              // [H] `C_Vehicle.root_pos`
    /* +0x14 */ S_quat rotation;                // [H] `C_Vehicle.rotation`
    /* +0x24 */ S_vector velocity;              // [H] `C_Vehicle.velocity`
    /* +0x30 */ S_vector angular_velocity;      // [H] `C_Vehicle.angular_velocity`
    /* +0x3c */ uint8_t handbrake_locks_wheels; // [H] `C_Vehicle.handbrake_locks_wheels`
    /* +0x3d */ int32_t lock_count;             // [H] `C_Vehicle.lock_count`
    /* +0x41 */ uint32_t net_damage_dirty;      // [H] `C_Vehicle.net_damage_dirty`
    /* +0x45 */ uint32_t light_state;           // [H] `C_Vehicle.light_state`
    /* +0x49 */ uint32_t light_state_prev;      // [H] `C_Vehicle.light_state_prev`
    /* +0x4d */ float blink_lit_s;              // [H] `C_Vehicle.blink_lit_s`
    /* +0x51 */ float blink_dark_s;             // [H] `C_Vehicle.blink_dark_s`
    /* +0x55 */ float blink_timer_s;            // [H] `C_Vehicle.blink_timer_s`
    /* +0x59 */ float auto_indicator_steer_min; // [H] `C_Vehicle.auto_indicator_steer_min`
    /* +0x5d */ float light_bar_period_s;       // [H] `C_Vehicle.light_bar_period_s`
    /* +0x61 */ float light_bar_timer_s;        // [H] `C_Vehicle.light_bar_timer_s`
    /* +0x65 */ uint32_t unread_1c0;            // [H] `C_Vehicle.unread_1c0`
    /* +0x69 */ float side_force_sum;           // [H] `C_Vehicle.side_force_sum`
    /* +0x6d */ float forward_force_sum;        // [H] `C_Vehicle.forward_force_sum`
    /* +0x71 */ uint32_t unread_1d0;            // [H] `C_Vehicle.unread_1d0`
    /* +0x75 */ float steer_linearity;          // [H] `C_Vehicle.steer_linearity`
    /* +0x79 */ float clutch_linearity;         // [H] `C_Vehicle.clutch_linearity`
    /* +0x7d */ uint32_t unread_220;            // [H] `C_Vehicle.unread_220`
    /* +0x81 */ uint32_t master_flags;          // [H] `C_Vehicle.master_flags`
    /* +0x85 */ uint32_t asleep_ms;             // [H] `C_Vehicle.asleep_ms`
    /* +0x89 */ float motor_force_factor;       // [H] `C_Vehicle.motor_force_factor`
    /* +0x8d */ float engine_damage;            // [H] `C_Vehicle.engine_damage`
    /* +0x91 */ float gearbox_damage;           // [H] `C_Vehicle.gearbox_damage`
    /* +0x95 */ int32_t traction_cap_gear;      // [H] `C_Vehicle.traction_cap_gear`
    /* +0x99 */ uint8_t brake_grip_cap;         // [H] `C_Vehicle.brake_grip_cap`
    /* +0x9a */ uint8_t has_driver;             // [H] `C_Vehicle.has_driver`
    /* +0x9b */ uint8_t in_camera_sector;       // [H] `C_Vehicle.in_camera_sector`
    /* +0x9c */ float turn_radius;              // [H] `C_Vehicle.turn_radius`
    /* +0xa0 */ float turn_radius_min;          // [H] `C_Vehicle.turn_radius_min`
    /* +0xa4 */ float throttle_out_prev;        // [H] `C_Vehicle.throttle_out_prev`
    /* +0xa8 */ float throttle_reverse_out_prev; // [H] `C_Vehicle.throttle_reverse_out_prev`
    /* +0xac */ float pedal_ramp_accum;         // [H] `C_Vehicle.pedal_ramp_accum`
    /* +0xb0 */ S_vector centre_of_mass_model;  // [H] `C_Vehicle.centre_of_mass_model`
    /* +0xbc */ uint8_t sounds_enabled;         // [H] `C_Vehicle.sounds_enabled`
    /* +0xbd */ float handbrake_out;            // [H] `C_Vehicle.handbrake_out`
    /* +0xc1 */ float inertia_inv[3];           // [H] `C_Vehicle.inertia_inv`
    /* +0xcd */ uint8_t camera_inside_request;  // [H] `C_Vehicle.camera_inside_request`
    /* +0xce */ uint8_t camera_inside;          // [H] `C_Vehicle.camera_inside`
    /* +0xcf */ float standstill_shift_timer;   // [H] `C_Vehicle.standstill_shift_timer`
    /* +0xd3 */ float engine_load;              // [H] `C_Vehicle.engine_load`
    /* +0xd7 */ float speed_limit;              // [H] `C_Vehicle.speed_limit`
    /* +0xdb */ uint8_t steer_analog;           // [H] `C_Vehicle.steer_analog`
    /* +0xdc */ uint8_t accel_analog;           // [H] `C_Vehicle.accel_analog`
    /* +0xdd */ uint8_t brake_analog;           // [H] `C_Vehicle.brake_analog`
    /* +0xde */ uint8_t clutch_analog;          // [H] `C_Vehicle.clutch_analog`
    /* +0xdf */ float ramp_rate;                // [H] `C_Vehicle.ramp_rate`
    /* +0xe3 */ uint8_t automatic_gearbox;      // [H] `C_Vehicle.automatic_gearbox`
    /* +0xe4 */ float throttle_out;             // [H] `C_Vehicle.throttle_out`
    /* +0xe8 */ float throttle_reverse_out;     // [H] `C_Vehicle.throttle_reverse_out`
    /* +0xec */ float engine_revs;              // [H] `C_Vehicle.engine_revs`
    /* +0xf0 */ uint8_t driven_wheel_spun;      // [H] `C_Vehicle.driven_wheel_spun`
    /* +0xf1 */ float road_load_torque;         // [H] `C_Vehicle.road_load_torque`
    /* +0xf5 */ int32_t gear;                   // [H] `C_Vehicle.gear`
    /* +0xf9 */ int32_t gear_selected;          // [H] `C_Vehicle.gear_selected`
    /* +0xfd */ float step_distance;            // [H] `C_Vehicle.step_distance`
    /* +0x101 */ float brake_force;              // [H] `C_Vehicle.brake_force`
    /* +0x105 */ float clutch_engagement;        // [H] `C_Vehicle.clutch_engagement`
    /* +0x109 */ float clutch_pedal_smoothed;    // [H] `C_Vehicle.clutch_pedal_smoothed`
    /* +0x10d */ float clutch_out;               // [H] `C_Vehicle.clutch_out`
    /* +0x111 */ uint32_t gearbox_state;         // [H] `C_Vehicle.gearbox_state`
    /* +0x115 */ uint8_t engine_dead;            // [H] `C_Vehicle.engine_dead`
    /* +0x116 */ float mass;                     // [H] `C_Vehicle.mass`
    /* +0x11a */ float steer_lock_now;           // [H] `C_Vehicle.steer_lock_now`
    /* +0x11e */ float steer_target;             // [H] `C_Vehicle.steer_target`
    /* +0x122 */ float steer_angle;              // [H] `C_Vehicle.steer_angle`
    /* +0x126 */ float steer_split;              // [H] `C_Vehicle.steer_split`
    /* +0x12a */ uint8_t engine_on_mirror;       // [H] `C_Vehicle.engine_on_mirror`
    /* +0x12b */ float physics_substep_s;        // [H] `C_Vehicle.physics_substep_s`
    /* +0x12f */ uint8_t engine_on;              // [H] `C_Vehicle.engine_on`
    /* +0x130 */ float fuel;                     // [H] `C_Vehicle.fuel`
    /* +0x134 */ uint8_t wake_request;           // [H] `C_Vehicle.wake_request`
    /* +0x135 */ float velocity_heading_angle;   // [H] `C_Vehicle.velocity_heading_angle`
    /* +0x139 */ uint32_t feature_flags;         // [H] `C_Vehicle.feature_flags`
    /* +0x13d */ uint32_t feature_flags_prev;    // [H] `C_Vehicle.feature_flags_prev`
    /* +0x141 */ float ext_force_sum[3];         // [H] `C_Vehicle.ext_force_sum`
    /* +0x14d */ float ext_torque_sum[3];        // [H] `C_Vehicle.ext_torque_sum`
    /* +0x159 */ float odometer;                 // [H] `C_Vehicle.odometer`
    /* +0x15d */ uint8_t engine_cut_request;     // [H] `C_Vehicle.engine_cut_request`
    /* +0x15e */ uint8_t engine_on_saved;        // [H] `C_Vehicle.engine_on_saved`
    /* +0x15f */ uint8_t special_dyn_colls;      // [H] `C_Vehicle.special_dyn_colls`
    /* +0x160 */ int32_t light_count;            // [H] light rows behind the head
    /* +0x164 */ int32_t zone_count;             // [H] deform zone rows
    /* +0x168 */ int32_t seat_count;             // [H] seat rows
    /* +0x16c */ int32_t wheel_count;            // [H] wheel rows
    /* +0x170 */ uint8_t dyn_colls_off;          // [H] `C_Vehicle.dyn_colls_off`
} S_vehicle_save_record;
```

### 1v. `S_saved_frame_name` — one frame register behind `S_program_save_record`

```c
typedef struct S_saved_frame_name { // 2 bytes and the text, no alignment
    /* +0x000 */ uint16_t size;       // [H] bytes of `name` with its NUL; 0 = a NULL register
    /* +0x002 */ char name[];         // [H] the frame's name; the next entry follows at once
} S_saved_frame_name;
```

A frame without a name is saved as the empty string, size 1. The loader asks the active scene for a
frame of that name; when there is none the register is NULL.

## 2. Field evidence

The writer is the store of the saver at the record offset; the reader is the loader's read of the same offset.

### 2a. `S_airplane_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `airplane_save_game_save` | `airplane_save_game_load` | 2; the loader refuses any other value |
| +0x01 | unread_01 | U | - | - | the saver does not write it |
| +0x04 | flight_state | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x08 | position | H | `airplane_save_game_save` | `airplane_save_game_load` | cached_world_pos |
| +0x14 | speed | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x18 | segment_t | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x1c | rot_cur | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x2c | rot_spawn | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x3c | unread_3c | U | - | - | the saver does not write it; 32 bytes behind `rot_cur` and `rot_spawn`, room for `rot_from` and `rot_to`, which are not saved |
| +0x5c | node_target_index | H | `airplane_save_game_save` | `airplane_save_game_load` | node_target as a web-path node index |
| +0x60 | node_prev_index | H | `airplane_save_game_save` | `airplane_save_game_load` | node_prev as a web-path node index |
| +0x64 | prop_angle | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x68 | prop_speed | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x6c | prop_disc_visible | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x6d | prop_blades_visible | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x6e | unread_6e | U | - | - | the saver does not write it |
| +0x70 | engine_health | H | `airplane_save_game_save` | `airplane_save_game_load` | - |
| +0x78 | sound_cur | H | `airplane_save_game_save` | `airplane_save_game_load` | - |

### 2b. `S_bottle_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `bottle_save_game_save` | `bottle_save_game_load` | 1; the loader refuses any other value |
| +0x01 | position | H | `bottle_save_game_save` | `bottle_save_game_load` | cached_world_pos |
| +0x0d | forward | H | `bottle_save_game_save` | `bottle_save_game_load` | cached_forward |
| +0x19 | flight_dir | H | `bottle_save_game_save` | `bottle_save_game_load` | - |
| +0x25 | flight_speed | H | `bottle_save_game_save` | `bottle_save_game_load` | - |
| +0x29 | fall_accum | H | `bottle_save_game_save` | `bottle_save_game_load` | - |
| +0x2d | end_sets_act_state | H | `bottle_save_game_save` | `bottle_save_game_load` | - |
| +0x2e | contact_normal | H | `bottle_save_game_save` | `bottle_save_game_load` | - |
| +0x3a | radius | H | `bottle_save_game_save` | `bottle_save_game_load` | - |
| +0x3e | frame_axis | H | `bottle_save_game_save` | `bottle_save_game_load` | - |
| +0x4a | bounce_count | H | `bottle_save_game_save` | `bottle_save_game_load` | - |
| +0x4e | on_ground | H | `bottle_save_game_save` | `bottle_save_game_load` | - |
| +0x4f | ground_material | H | `bottle_save_game_save` | `bottle_save_game_load` | - |

### 2c. `S_car_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `car_save_game_save` | `car_save_game_load` | 3; the loader refuses any other value |
| +0x02 | reset_flag | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x03 | enter_protect | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x04 | police_target_link | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x05 | broken_motor | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x06 | stall_phase_ms | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x0a | stall_timer_ms | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x0e | stall_engine_runs | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x0f | path_ahead_state | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x13 | path_ahead_cached | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x14 | driverless_roll | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x15 | tank_hit_count | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x19 | tank_hit_max | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x1d | on_sidewalk | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x1e | is_traffic_car | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x1f | model_level | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x23 | claim_mask | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x27 | brake_hold_count | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x2b | destroy_motor | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x2c | destroy_motor_brake | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x2d | remove_at_game_done | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x2e | ai_party_claim | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x32 | front_hit_static | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x33 | rear_hit_static | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x34 | unk_1ff3 | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x35 | climb_power_floor | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x39 | climb_power_scale | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x3d | horn_yield_timer_ms | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x41 | explosion_timer_ms | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x45 | explosion_delay_ms | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x49 | explosion_pending | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x4a | show_damage | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x4b | holds_mafia_car_slot | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x4c | must_steal | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x4d | effect_request_mask | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x51 | damage_inhibit_mask | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x55 | physics_substep_cap_s | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x59 | is_police_car | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x5a | is_gang_car | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x5b | replaced_by_wreck | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x5c | lock_timer_ms | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x60 | lock_timer_locked | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x61 | auto_headlights_suppressed | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x62 | collisions_off | H | `car_save_game_save` | `car_save_game_load` | - |
| +0x63 | damage2_block | H | `car_save_game_save` | `car_save_game_load` | the six floats from damage2_full_impulse on |

### 2d. `S_detector_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `detector_save_game_save` | `detector_save_game_load` | 1; the loader refuses any other value |
| +0x01 | inrange_mask | H | `detector_save_game_save` | `detector_save_game_load` | - |
| +0x05 | signal | H | `detector_save_game_save` | `detector_save_game_load` | - |
| +0x06 | waiting_for_use | H | `detector_save_game_save` | `detector_save_game_load` | - |
| +0x07 | waiting_for_hit | H | `detector_save_game_save` | `detector_save_game_load` | - |
| +0x08 | action_code | H | `detector_save_game_save` | `detector_save_game_load` | the action code of uo; the loader hands it to detector_create_using_object |

### 2e. `S_dog_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `dog_save_game_save` | `dog_save_game_load` | 6; the loader refuses any other value |
| +0x01 | unread_01 | U | - | - | the saver does not write it |
| +0x04 | position | H | `dog_save_game_save` | `dog_save_game_load` | cached_world_pos |
| +0x10 | forward | H | `dog_save_game_save` | `dog_save_game_load` | cached_forward |
| +0x1c | destination | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x28 | ground_normal | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x34 | health | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x38 | anim | H | `dog_save_game_save` | `dog_save_game_load` | anim_cur; the loader stores it in anim_pending |
| +0x3c | anim_phase | H | `dog_save_game_save` | `dog_save_game_load` | the active clip's time over its length |
| +0x40 | state | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x44 | blood_drops | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x45 | anim_play_once | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x46 | anim_use_track | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x47 | overlay_active | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x48 | hostile | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x49 | unread_49 | U | - | - | the saver does not write it |
| +0x4c | target_period | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x50 | target_elapsed | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x54 | ground_elapsed | H | `dog_save_game_save` | - | saved and never read: the load starts the timer at 199 of 200 ms |
| +0x58 | bleed_elapsed | H | `dog_save_game_save` | `dog_save_game_load` | - |
| +0x5c | node_cur_index | H | `dog_save_game_save` | `dog_save_game_load` | node_cur as a web-path node index, -1 = none |
| +0x60 | node_prev_index | H | `dog_save_game_save` | `dog_save_game_load` | node_prev as a web-path node index, -1 = none |

### 2f. `S_door_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `door_save_game_save` | `door_save_game_load` | 1; the loader refuses any other value |
| +0x01 | state | H | `door_save_game_save` | `door_save_game_load` | - |
| +0x02 | angle | H | `door_save_game_save` | `door_save_game_load` | - |
| +0x06 | flags | H | `door_save_game_save` | `door_save_game_load` | - |
| +0x0a | mirror | H | `door_save_game_save` | `door_save_game_load` | - |
| +0x0b | locked | H | `door_save_game_save` | `door_save_game_load` | - |

### 2g. `S_grenade_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `grenade_save_game_save` | `grenade_save_game_load` | 1; the loader refuses any other value |
| +0x01 | fuse_timed_armed | H | `grenade_save_game_save` | `grenade_save_game_load` | - |
| +0x02 | fuse_ms_remaining | H | `grenade_save_game_save` | `grenade_save_game_load` | - |
| +0x06 | fuse_on_impact | H | `grenade_save_game_save` | `grenade_save_game_load` | - |
| +0x07 | do_explosion | H | `grenade_save_game_save` | `grenade_save_game_load` | - |
| +0x08 | explosion_radius | H | `grenade_save_game_save` | `grenade_save_game_load` | - |
| +0x0c | explosion_damage | H | `grenade_save_game_save` | `grenade_save_game_load` | - |
| +0x10 | do_fire | H | `grenade_save_game_save` | `grenade_save_game_load` | - |
| +0x11 | fire_lifetime_ms | H | `grenade_save_game_save` | `grenade_save_game_load` | - |
| +0x15 | fire_radius | H | `grenade_save_game_save` | `grenade_save_game_load` | - |
| +0x19 | fire_damage_rate | H | `grenade_save_game_save` | `grenade_save_game_load` | - |

### 2h. `S_human_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `human_save_game_save` | `human_save_game_load` | 6; the loader refuses any other value |
| +0x01 | position | H | `human_save_game_save` | `human_save_game_load` | cached_world_pos |
| +0x0d | forward | H | `human_save_game_save` | `human_save_game_load` | cached_forward |
| +0x19 | anim_slot | H | `human_save_game_save` | `human_save_game_load` | the loader stores it in cur_anim_id |
| +0x1d | act_state | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x21 | seat_index | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x25 | crouched | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x26 | aimed | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x27 | anim_side | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x28 | shooting | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x29 | shot_target | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x35 | throw_charge_start_ms | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x39 | throw_charging | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x3a | melee_button_ms | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x3e | melee_combo_step | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x42 | guard_clip_active | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x43 | sniper_mode | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x44 | aim_pitch | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x48 | pose_moving | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x49 | pose_target_back1 | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x55 | pose_target_back2 | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x61 | pose_target_neck | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x6d | movement_mode | H | `human_save_game_save` | `human_save_game_load` | the low word of movement_mode |
| +0x6f | vehicle_transition | H | `human_save_game_save` | `human_save_game_load` | the low word of vehicle_transition |
| +0x71 | fall_speed | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x75 | velocity | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x81 | turn_rate | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x85 | coast_velocity | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x91 | motion_ramp | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x95 | ground_normal | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xa1 | mode_timer_ms | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xa5 | corpse_finish_ms | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xa9 | agony_clip_band | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xad | agony_repeats_left | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xb1 | last_shot_ms | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xb5 | track_sweep_active | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xb9 | track_sweep_pos | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xc5 | railway_car_index | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xc9 | idle_variation_timer_ms | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xcd | clip_hold_ms | H | `human_save_game_save` | `human_save_game_load` | - |
| +0xd1 | seated_state | H | `human_save_game_save` | - | the loader steps over it |
| +0xd5 | seated_step_ms | H | `human_save_game_save` | - | the loader steps over it |
| +0xd9 | seated_anim_stage | H | `human_save_game_save` | - | the loader steps over it |
| +0xdd | seated_clip_time | H | `human_save_game_save` | - | the loader steps over it |
| +0xe1 | aim_ratio | H | `human_save_game_save` | - | the loader steps over it |
| +0xe5 | prop_cur | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x125 | prop_max | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x165 | ground_material | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x169 | wingman_slot | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x16d | wingman_portrait | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x171 | blood_drips_left | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x175 | blood_drip_timer_ms | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x179 | print_total | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x17b | prints_left | H | `human_save_game_save` | `human_save_game_load` | - |
| +0x17d | print_texture | H | `human_save_game_save` | `human_save_game_load` | - |

### 2i. `S_player_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `player_save_game_save` | `player_save_game_load` | 1; the loader refuses any other value |
| +0x01 | drive_primary_bits | H | `player_save_game_save` | `player_save_game_load` | - |
| +0x03 | turn_last_input | H | `player_save_game_save` | `player_save_game_load` | - |
| +0x07 | turn_idle_s | H | `player_save_game_save` | `player_save_game_load` | - |
| +0x0b | turn_pending | H | `player_save_game_save` | `player_save_game_load` | - |
| +0x0f | alpha | H | `player_save_game_save` | - | the loader steps over it |
| +0x13 | alpha_target | H | `player_save_game_save` | - | the loader steps over it |
| +0x17 | shot_accuracy_spread | H | `player_save_game_save` | `player_save_game_load` | - |
| +0x1b | aim_hold_ms | H | `player_save_game_save` | `player_save_game_load` | - |
| +0x1f | horn_held | H | `player_save_game_save` | `player_save_game_load` | - |
| +0x20 | walk_run_toggle | H | `player_save_game_save` | `player_save_game_load` | - |
| +0x21 | controls_locked | H | `player_save_game_save` | `player_save_game_load` | - |

### 2j. `S_pumper_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `pumper_save_game_save` | `pumper_save_game_load` | 5; the loader refuses any other value |
| +0x01 | unread_01 | U | - | - | the saver does not write it |
| +0x04 | unread_cc | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x08 | action | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x0c | position | H | `pumper_save_game_save` | `pumper_save_game_load` | cached_world_pos |
| +0x18 | forward | H | `pumper_save_game_save` | `pumper_save_game_load` | cached_forward |
| +0x24 | anim_pending | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x28 | anim_play_once | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x29 | anim_use_track | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x2a | unread_2a | U | - | - | the saver does not write it |
| +0x2c | anim_phase | H | `pumper_save_game_save` | `pumper_save_game_load` | the active clip's time over its length |
| +0x30 | hose_anim_time | H | `pumper_save_game_save` | `pumper_save_game_load` | the hose model's animation time |
| +0x34 | next_node_index | H | `pumper_save_game_save` | `pumper_save_game_load` | next_node as a web-path node index, -1 = none |
| +0x38 | prev_node_index | H | `pumper_save_game_save` | `pumper_save_game_load` | prev_node as a web-path node index, -1 = none |
| +0x3c | third_node_index | H | `pumper_save_game_save` | `pumper_save_game_load` | third_node as a web-path node index, -1 = none |
| +0x40 | served_car_guid | H | `pumper_save_game_save` | `pumper_save_game_load` | the net_guid of served_car, -1 = none |
| +0x44 | refuel_duration | H | `pumper_save_game_save` | - | not read back: `pumper_game_init` takes it from the clip |
| +0x48 | fuel_per_ms | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x4c | fuel_flowing | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x4d | unread_4d | U | - | - | the saver does not write it |
| +0x50 | dwell_period | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x54 | dwell_timer | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x58 | repeat_count | H | `pumper_save_game_save` | `pumper_save_game_load` | - |
| +0x59 | cigarette_hand_on | H | `pumper_save_game_save` | `pumper_save_game_load` | bit 0 of cigarette_hand's flags |
| +0x5a | pack_hand_on | H | `pumper_save_game_save` | `pumper_save_game_load` | bit 0 of pack_hand's flags |
| +0x5b | cigarette_mouth_on | H | `pumper_save_game_save` | `pumper_save_game_load` | bit 0 of cigarette_mouth's flags |
| +0x5c | pack_left_hand_on | H | `pumper_save_game_save` | `pumper_save_game_load` | bit 0 of pack_left_hand's flags |
| +0x5d | unread_5d | U | - | - | the saver does not write it |

### 2k. `S_turnout_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `railway_switch_save_game_save` | `railway_switch_save_game_load` | 2; the loader refuses any other value |
| +0x01 | unread_01 | U | - | - | the saver does not write it |
| +0x04 | state | H | `railway_switch_save_game_save` | `railway_switch_save_game_load` | - |
| +0x08 | unread_08 | U | - | - | the saver does not write it |
| +0x0c | blade_angle | H | `railway_switch_save_game_save` | `railway_switch_save_game_load` | - |

### 2l. `S_physical_object_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `physical_object_save_game_save` | `physical_object_save_game_load` | 4; the loader refuses any other value |
| +0x02 | position | H | `physical_object_save_game_save` | `physical_object_save_game_load` | the frame position |
| +0x0e | local_centre | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x1a | rotation | H | `physical_object_save_game_save` | `physical_object_save_game_load` | the frame rotation |
| +0x2a | body_type | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x2e | full_inertia | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x2f | max_substep_s | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x33 | mass | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x37 | inv_inertia_diag | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x43 | inv_inertia_world | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x83 | linear_velocity | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x8f | angular_velocity | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x9b | friction | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0x9f | restitution_factor | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0xa3 | contact_skin | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0xa7 | contact_stiffness | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0xab | box_mass_x4 | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0xaf | wheel_width | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0xb3 | wheel_radius | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0xb7 | wheel_damping | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0xbb | contact_force | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0xbf | contact_point | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |
| +0xcb | contact_skin_2 | H | `physical_object_save_game_save` | - | contact_skin a second time; the loader skips it |
| +0xcf | rest_lifetime_s | H | `physical_object_save_game_save` | `physical_object_save_game_load` | - |

### 2m. `S_wagon_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `wagon_save_game_save` | `wagon_save_game_load` | 1; the loader refuses any other value |
| +0x01 | position | H | `wagon_save_game_save` | `wagon_save_game_load` | cached_world_pos |
| +0x0d | forward | H | `wagon_save_game_save` | `wagon_save_game_load` | cached_forward |
| +0x19 | front_position | H | `wagon_save_game_save` | `wagon_save_game_load` | - |
| +0x25 | rear_position | H | `wagon_save_game_save` | `wagon_save_game_load` | - |
| +0x31 | target_speed | H | `wagon_save_game_save` | `wagon_save_game_load` | - |
| +0x35 | speed | H | `wagon_save_game_save` | `wagon_save_game_load` | - |
| +0x39 | halted | H | `wagon_save_game_save` | `wagon_save_game_load` | - |
| +0x3a | halt_ms | H | `wagon_save_game_save` | `wagon_save_game_load` | - |
| +0x3e | forward_path_open | H | `wagon_save_game_save` | `wagon_save_game_load` | - |
| +0x3f | path_clear_countdown | H | `wagon_save_game_save` | `wagon_save_game_load` | - |
| +0x43 | linked_actor_guid | H | `wagon_save_game_save` | `wagon_save_game_load` | the net_guid of linked_actor, -1 = none |
| +0x47 | event_owner_guid | H | `wagon_save_game_save` | `wagon_save_game_load` | the net_guid of event_program's owner, -1 = none |
| +0x4b | event_id | H | `wagon_save_game_save` | `wagon_save_game_load` | - |
| +0x4f | forward_count | H | `wagon_save_game_save` | `wagon_save_game_load` | the forward node words that follow the record |
| +0x51 | back_count | H | `wagon_save_game_save` | `wagon_save_game_load` | the back node words that follow those |
| +0x53 | direction | H | `wagon_save_game_save` | `wagon_save_game_load` | - |

### 2n. `S_pedestrian_manager_save_head`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | 1; the loader refuses any other value |
| +0x01 | selected | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x02 | live_count | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | also the number of pedestrian records that follow |
| +0x06 | spawn_accumulator_ms | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |

### 2o. `S_program_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `program_save_game_save` | `program_save_game_load` | 2; the loader refuses any other value |
| +0x01 | pc | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x05 | instr_elapsed_ms | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x09 | susp_elapsed_ms | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x0d | susp_game_time_ms | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x11 | retstack_count | H | `program_save_game_save` | `program_save_game_load` | the return-stack words that follow the record |
| +0x13 | float_reg_count | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x17 | frame_reg_count | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x1b | actor_reg_count | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x1f | ai_priority | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x23 | running | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x24 | stop_on_return | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x25 | in_compact_block | H | `program_save_game_save` | `program_save_game_load` | - |
| +0x26 | compact_dir | H | `program_save_game_save` | `program_save_game_load` | - |

### 2p. `S_game_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `game_save_game_save` | `game_save_game_load`, `game_save_game_load_before` | 10; the loader refuses any other value |
| +0x01 | frame_time_ms | H | `game_save_game_save` | `game_save_game_load` | - |
| +0x05 | tick_stamp | H | `game_save_game_save` | `game_save_game_load` | - |
| +0x09 | mission_number | H | `game_save_game_save` | `game_save_game_load_before` | C_mission mission_number; the loader skips it |
| +0x0d | timer_shown | H | `game_save_game_save` | `game_save_game_load` | `HUD_TIMER`, bit 3 of the HUD element_flags; the timer fields are read only when it is 1 |
| +0x0e | timer_interval | H | `game_save_game_save` | `game_save_game_load` | hud_timer_get_interval |
| +0x12 | timer_hours | H | `game_save_game_save` | `game_save_game_load` | hud_timer_get_time, first value |
| +0x16 | timer_minutes | H | `game_save_game_save` | `game_save_game_load` | hud_timer_get_time, second value |
| +0x1a | timer_seconds | H | `game_save_game_save` | `game_save_game_load` | hud_timer_get_time, third value |
| +0x1e | inventory_count | H | `game_save_game_save` | `game_save_game_load` | the inventory_stack records that follow |
| +0x22 | character_count | H | `game_save_game_save` | `game_save_game_load` | the character_stack floats that follow |
| +0x26 | float_count | H | `game_save_game_save` | `game_save_game_load` | the float_stack floats that follow |
| +0x2a | media_count | H | `game_save_game_save` | `game_save_game_load` | the media records that follow, full save only |
| +0x2e | fade_count | H | `game_save_game_save` | `game_save_game_load` | the media_fades records that follow, full save only |
| +0x32 | media_id_next | H | `game_save_game_save` | `game_save_game_load` | - |
| +0x36 | city_music_current | H | `game_save_game_save` | `game_save_game_load` | -1 in a short save |
| +0x3a | city_music_outgoing | H | `game_save_game_save` | `game_save_game_load` | -1 in a short save |
| +0x3e | score_on | H | `game_save_game_save` | `game_save_game_load` | - |
| +0x3f | score | H | `game_save_game_save` | `game_save_game_load` | - |

### 2q. `S_game_media_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | id | H | `game_save_game_save` | `game_save_game_load` | - |
| +0x04 | flags | H | `game_save_game_save` | `game_save_game_load` | - |
| +0x08 | name_length | H | `game_save_game_save` | `game_save_game_load` | the characters of the name that follow the record |
| +0x0c | playing | H | `game_save_game_save` | `game_save_game_load` | 1 = the show was playing |
| +0x0d | position | H | `game_save_game_save` | `game_save_game_load` | the play position, 0 when not playing |
| +0x11 | position_high | H | `game_save_game_save` | `game_save_game_load` | always 0 |
| +0x15 | volume | H | `game_save_game_save` | `game_save_game_load` | the show volume over music_volume, at most 1 |

### 2r. `S_using_object_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | item_id | H | `using_object_save_game_save` | `using_object_save_game_load` | always above 1 |
| +0x02 | magazine_out | H | `using_object_save_game_save` | `using_object_save_game_load` | copied with item_id in one dword |
| +0x04 | clip_ammo | H | `using_object_save_game_save` | `using_object_save_game_load` | action_code, or a dropped weapon's clip_ammo |
| +0x08 | reserve_ammo | H | `using_object_save_game_save` | `using_object_save_game_load` | - |
| +0x0c | source | H | `using_object_save_game_save` | `using_object_save_game_load` | self, or a dropped weapon's source_record |
| +0x10 | position | H | `using_object_save_game_save` | `using_object_save_game_load` | the frame's world position |
| +0x1c | rotation | H | `using_object_save_game_save` | `using_object_save_game_load` | the frame's world rotation |
| +0x2c | radius_sq | H | `using_object_save_game_save` | `using_object_save_game_load` | 0.5 for a dropped weapon |

### 2s. `S_inventory_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | `inventory_savegame_save` | `inventory_savegame_load` | can_carry_big_weapon, with bit 7 = in_car |
| +0x04 | in_hand | H | `inventory_savegame_save` | `inventory_savegame_load` | - |
| +0x14 | car_slot | H | `inventory_savegame_save` | `inventory_savegame_load` | - |
| +0x24 | belt | H | `inventory_savegame_save` | `inventory_savegame_load` | - |
| +0x74 | big_weapon | H | `inventory_savegame_save` | `inventory_savegame_load` | - |
| +0x84 | extra | H | `inventory_savegame_save` | `inventory_savegame_load` | item 0 = empty |

### 2t. `S_pedestrian_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | slot | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | the arena index of the pedestrian |
| +0x02 | is_corpse | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x03 | position | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x0f | direction | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x1b | velocity | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x27 | anim_start_position | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x33 | in_camera_sector | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x34 | player_distance_sq | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x38 | spawn_grace_ticks | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x3c | target_node | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x40 | target_pos | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x4c | node_radius | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x50 | previous_node | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x54 | path_points | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | the four path_points, three floats each |
| +0x84 | path_state | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x88 | alpha | H | `pedestrian_manager_save_game_save` | - | the loader sets 1.0 instead |
| +0x8c | alpha_rate | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x90 | health | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x94 | current_anim | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | the loader stores it in target_anim |
| +0x98 | following_anim | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x9c | anim_one_shot | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x9d | following_anim_one_shot | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0x9e | anim_end_ms | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xa2 | ground_probe_ms | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xa6 | wait_ms | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xaa | side_stepping | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xab | unread_198 | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xaf | panicking | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xb0 | standing | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xb1 | panic_latch | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xb2 | panic_expiry_ms | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xb6 | mega_panic_level | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xb7 | promoted | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | - |
| +0xb8 | assigned_car_guid | H | `pedestrian_manager_save_game_save` | `pedestrian_manager_save_game_load` | the net_guid of assigned_car, -1 = none |

### 2u. `S_vehicle_save_record`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | version | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x04 | size | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x08 | root_pos | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x14 | rotation | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x24 | velocity | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x30 | angular_velocity | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x3c | handbrake_locks_wheels | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x3d | lock_count | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x41 | net_damage_dirty | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x45 | light_state | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x49 | light_state_prev | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x4d | blink_lit_s | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x51 | blink_dark_s | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x55 | blink_timer_s | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x59 | auto_indicator_steer_min | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x5d | light_bar_period_s | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x61 | light_bar_timer_s | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x65 | unread_1c0 | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x69 | side_force_sum | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x6d | forward_force_sum | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x71 | unread_1d0 | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x75 | steer_linearity | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x79 | clutch_linearity | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x7d | unread_220 | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x81 | master_flags | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x85 | asleep_ms | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x89 | motor_force_factor | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x8d | engine_damage | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x91 | gearbox_damage | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x95 | traction_cap_gear | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x99 | brake_grip_cap | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x9a | has_driver | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x9b | in_camera_sector | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x9c | turn_radius | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xa0 | turn_radius_min | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xa4 | throttle_out_prev | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xa8 | throttle_reverse_out_prev | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xac | pedal_ramp_accum | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xb0 | centre_of_mass_model | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xbc | sounds_enabled | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xbd | handbrake_out | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xc1 | inertia_inv | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xcd | camera_inside_request | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xce | camera_inside | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xcf | standstill_shift_timer | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xd3 | engine_load | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xd7 | speed_limit | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xdb | steer_analog | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xdc | accel_analog | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xdd | brake_analog | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xde | clutch_analog | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xdf | ramp_rate | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xe3 | automatic_gearbox | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xe4 | throttle_out | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xe8 | throttle_reverse_out | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xec | engine_revs | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xf0 | driven_wheel_spun | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xf1 | road_load_torque | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xf5 | gear | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xf9 | gear_selected | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0xfd | step_distance | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x101 | brake_force | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x105 | clutch_engagement | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x109 | clutch_pedal_smoothed | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x10d | clutch_out | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x111 | gearbox_state | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x115 | engine_dead | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x116 | mass | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x11a | steer_lock_now | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x11e | steer_target | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x122 | steer_angle | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x126 | steer_split | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x12a | engine_on_mirror | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x12b | physics_substep_s | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x12f | engine_on | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x130 | fuel | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x134 | wake_request | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x135 | velocity_heading_angle | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x139 | feature_flags | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x13d | feature_flags_prev | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x141 | ext_force_sum | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x14d | ext_torque_sum | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x159 | odometer | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x15d | engine_cut_request | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x15e | engine_on_saved | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x15f | special_dyn_colls | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x160 | light_count | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x164 | zone_count | H | `vehicle_save_state` | `vehicle_load_state`, `vehicle_save_state` | - |
| +0x168 | seat_count | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x16c | wheel_count | H | `vehicle_save_state` | `vehicle_load_state` | - |
| +0x170 | dyn_colls_off | H | `vehicle_save_state` | `vehicle_load_state` | - |

### 2v. `S_saved_frame_name`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | size | H | `program_save_game_save` | `program_save_game_load` | `program_save_game_get_size` counts it too |
| +0x02 | name | H | `program_save_game_save` | `program_save_game_load` | - |

## 3. Method family

The records have no methods; the savers and loaders that use them belong to the classes named in the Role column.

### 3a. Construction & destruction

None.

### 3b. Accessors

None.

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x004531d0 | `airplane_save_game_save` | `SaveGameSave__10C_airplaneFPPv` | 0x0011e2a0 | CONFIRMED | writes `S_airplane_save_record`; `structs/airplane.md` |
| 0x00453300 | `airplane_save_game_load` | `SaveGameLoad__10C_airplaneFPPv` | 0x0011e3f0 | CONFIRMED | reads `S_airplane_save_record`; `structs/airplane.md` |
| 0x004554f0 | `bottle_save_game_save` | `SaveGameSave__8C_bottleFPPv` | 0x001241c0 | CONFIRMED | writes `S_bottle_save_record`; `structs/bottle.md` |
| 0x004555d0 | `bottle_save_game_load` | `SaveGameLoad__8C_bottleFPPv` | 0x001242d0 | CONFIRMED | reads `S_bottle_save_record`; `structs/bottle.md` |
| 0x00472f60 | `car_save_game_save` | `SaveGameSave__5C_carFPPv` | 0x00140b20 | CONFIRMED | writes `S_car_save_record`; `structs/car.md` |
| 0x00473130 | `car_save_game_load` | `SaveGameLoad__5C_carFPPv` | 0x00140d40 | CONFIRMED | reads `S_car_save_record`; `structs/car.md` |
| 0x00479760 | `detector_save_game_save` | `SaveGameSave__10C_detectorFPPv` | 0x0014acf0 | CONFIRMED | writes `S_detector_save_record`; `structs/detector.md` |
| 0x004797d0 | `detector_save_game_load` | `SaveGameLoad__10C_detectorFPPv` | 0x0014ad90 | CONFIRMED | reads `S_detector_save_record`; `structs/detector.md` |
| 0x0047f4a0 | `dog_save_game_save` | `SaveGameSave__5C_dogFPPv` | 0x00152770 | CONFIRMED | writes `S_dog_save_record`; `structs/dog.md` |
| 0x0047f680 | `dog_save_game_load` | `SaveGameLoad__5C_dogFPPv` | 0x001529a0 | CONFIRMED | reads `S_dog_save_record`; `structs/dog.md` |
| 0x004823c0 | `door_save_game_save` | `SaveGameSave__6C_doorFPPv` | 0x001568c0 | CONFIRMED | writes `S_door_save_record`; `structs/door.md` |
| 0x00482420 | `door_save_game_load` | `SaveGameLoad__6C_doorFPPv` | 0x00156940 | CONFIRMED | reads `S_door_save_record`; `structs/door.md` |
| 0x0048b370 | `grenade_save_game_save` | `SaveGameSave__9C_grenadeFPPv` | 0x00163630 | CONFIRMED | writes `S_grenade_save_record`; `structs/grenade.md` |
| 0x0048b400 | `grenade_save_game_load` | `SaveGameLoad__9C_grenadeFPPv` | 0x001636e0 | CONFIRMED | reads `S_grenade_save_record`; `structs/grenade.md` |
| 0x0048fe90 | `human_save_game_save` | `SaveGameSave__7C_humanFPPv` | 0x00166de0 | CONFIRMED | writes `S_human_save_record`; `structs/human.md` |
| 0x004901e0 | `human_save_game_load` | `SaveGameLoad__7C_humanFPPv` | 0x00167180 | CONFIRMED | reads `S_human_save_record`; `structs/human.md` |
| 0x004b2630 | `pedestrian_manager_save_game_save` | `SaveGameSave__19C_traffic_generatorFPPv` | 0x00193d30 | CONFIRMED | writes `S_pedestrian_manager_save_head` and `S_pedestrian_save_record`; `structs/pedestrian.md` |
| 0x004b2930 | `pedestrian_manager_save_game_load` | `SaveGameLoad__19C_traffic_generatorFPPv` | 0x001940e0 | CONFIRMED | reads `S_pedestrian_manager_save_head` and `S_pedestrian_save_record`; `structs/pedestrian.md` |
| 0x004c5760 | `physical_object_save_game_save` | `SaveGameSave__9C_PhThingFPPv` | 0x001aa840 | CONFIRMED | writes `S_physical_object_save_record`; `structs/physical_object.md` |
| 0x004c5940 | `physical_object_save_game_load` | `SaveGameLoad__9C_PhThingFPPv` | 0x001aaa80 | CONFIRMED | reads `S_physical_object_save_record`; `structs/physical_object.md` |
| 0x004c6d10 | `player_save_game_save` | `SaveGameSave__8C_playerFPPv` | 0x001ab0e0 | CONFIRMED | writes `S_player_save_record`; `structs/player.md` |
| 0x004c6da0 | `player_save_game_load` | `SaveGameLoad__8C_playerFPPv` | 0x001ab190 | CONFIRMED | reads `S_player_save_record`; `structs/player.md` |
| 0x004d2c40 | `pumper_save_game_save` | `SaveGameSave__8C_pumperFPPv` | 0x001dae80 | CONFIRMED | writes `S_pumper_save_record`; `structs/pumper.md` |
| 0x004d2e80 | `pumper_save_game_load` | `SaveGameLoad__8C_pumperFPPv` | 0x001db150 | CONFIRMED | reads `S_pumper_save_record`; `structs/pumper.md` |
| 0x00509210 | `railway_switch_save_game_save` | `SaveGameSave__9C_turnoutFPPv` | 0x0022d380 | CONFIRMED | writes `S_turnout_save_record`; `structs/railway_switch.md` |
| 0x00509250 | `railway_switch_save_game_load` | `SaveGameLoad__9C_turnoutFPPv` | 0x0022d3e0 | CONFIRMED | reads `S_turnout_save_record`; `structs/railway_switch.md` |
| 0x0053c470 | `wagon_save_game_save` | `SaveGameSave__7C_wagonFPPv` | 0x0026f500 | CONFIRMED | writes `S_wagon_save_record`; `structs/wagon.md` |
| 0x0053c630 | `wagon_save_game_load` | `SaveGameLoad__7C_wagonFPPv` | 0x0026f6e0 | CONFIRMED | reads `S_wagon_save_record`; `structs/wagon.md` |
| 0x0055c030 | `inventory_savegame_save` | `SaveGameSave__11G_InventoryFPPv` | 0x0047d970 | CONFIRMED | writes `S_inventory_save_record`; `structs/inventory.md` |
| 0x0055c150 | `inventory_savegame_load` | `SaveGameLoad__11G_InventoryFPPv` | 0x0047da50 | CONFIRMED | reads `S_inventory_save_record`; `structs/inventory.md` |
| 0x005bae90 | `program_save_game_save` | `SaveGameSave__9C_programFPPv` | 0x001baad0 | CONFIRMED | writes `S_program_save_record`; `structs/program.md` |
| 0x005bb020 | `program_save_game_load` | `SaveGameLoad__9C_programFPPv` | 0x001bad40 | CONFIRMED | reads `S_program_save_record`; `structs/program.md` |
| 0x005f05a0 | `game_save_game_save` | `SaveGameSave__6C_gameFPPvb` | 0x002ff020 | CONFIRMED | writes `S_game_save_record` and `S_game_media_save_record`; `structs/game.md` |
| 0x005f0990 | `game_save_game_load` | `SaveGameLoad__6C_gameFPPv` | 0x002ff1f0 | CONFIRMED | reads `S_game_save_record` and `S_game_media_save_record`; `structs/game.md` |
| 0x0061c4b0 | `using_object_save_game_save` | `SaveGameSave__14C_using_objectFPPv` | 0x003af6a0 | CONFIRMED | writes `S_using_object_save_record`; `structs/using_object.md` |
| 0x0061c750 | `using_object_save_game_load` | `SaveGameLoad__14C_using_objectFPPv` | 0x003afa80 | CONFIRMED | reads `S_using_object_save_record`; `structs/using_object.md` |

### 3d. Free helpers

None.

## 4. PC vs PS2

The PS2 build has the same saver and loader per class (§3c). Its records are aligned where the PC's are packed: the bottle record is `0x58` bytes there against `0x53`
(`structs/bottle.md`). The PS2 symbol table names no type for any of them.

## 5. Related

- `structs/actor.md` — `S_actor_save_header`, the head of every actor record.
- `structs/pursuit_event.md` — `S_pursuit_save_record`, the pursuit record of the same stream.
- `structs/loadsave.md` — `G_LoadSaveClass`, which opens the file and walks the actors.

## 6. Open items

1. **The vehicle part of a car.** `vehicle_save_state` writes a longer record before `S_car_save_record`; its layout is not typed.
2. **The fields no loader reads.** `S_game_save_record.mission_number`, `S_physical_object_save_record.contact_skin_2` and `S_pedestrian_save_record.alpha`,
   the five fields `seated_state` to `aim_ratio` of `S_human_save_record`, and `alpha` and `alpha_target` of `S_player_save_record` are written only.
