# `C_entity` — the scriptable-NPC actor and its AI brain

**Created** 2026-07-10 22:46 +0200 · **Modified** 2027-01-01 11:16 +0100

`C_entity` derives from `C_human` (kind `0x1b` over `C_human`'s 3). It is the scriptable-NPC
**AI/perception brain**: it owns a `C_program` (the script VM), perception logs / sensors /
attention, target selection, weapon-choice AI, the action-tick state machine, and the per-subsystem
SaveGame chain.

| | |
|---|---|
| PC prefix | `entity_` |
| PC kind (`+0x10`) | `0x1b`, stamped by `entity_ctor` over `C_human`'s 3 (`basic/artifacts/actor_kind.md` §1) |
| PC vtable | `g_entity_vt` @ `0x0063b488`, 39 slots: 0–12 the `C_actor_track` interface, 13–38 the `C_actor` virtual order; the `C_program` base-subobject vtable @ `0x0063b45c` has 10 slots (§4) |
| PC base class | `C_human` (`structs/human.md`); the `C_program` subobject sits at `+0xa9c` (§4) |
| PC instance size | `0x128c` |
| PC constructor | `entity_ctor` @ `0x004114d0` |
| PC translation unit | `[0x0040f700, 0x0043b000)` (§8) |
| PS2 class | `C_entity` (tag `8C_entity`), 110 methods: 102 in §3, 8 with no PC function in §9 |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

C_entity-specific fields; the object also carries the full `C_actor` + `C_human` bands
(`structs/actor.md`, `structs/human.md`). PC offsets. The PS2 offsets and the band deltas are in §9.
`+0x78` is `C_human`'s `act_state` (`structs/human.md`), which `entity_clear_act_state`,
`entity_set_act_state_shock`, `entity_force_ai` and `entity_force_script` reach from this class.

```c
typedef struct C_entity {                   // : C_human; PC offsets, C_entity band only
    /* +0xa9c */ struct C_program program;  // [H] THE SCRIPT VM sub-object. See §4.
    /* +0xafc */ float    ai_priority;      // [H] = program+0x60, set by the script's setaipriority (§2)
    // ---- THE SAVEGAME SUB-BLOCKS ---------------------------------------------------------
    /* +0xb04 */ struct ai_vis_logs vis_logs;  // [H] the sight log, ticked by entity_ai (structs/ai_vis_logs.md)
    /* +0xbb4 */ struct ai_sensors sensors; // [H] the ai_sensors sub-object base (structs/ai_sensors.md)
    /* +0xbc0 */ /* sensors serialized */   // [H] = sensors + 0xc, where serialization begins; constant 0x3a0
    /* +0xc74 */ struct { uint32_t t; uint32_t type; } heard_events[]; // [H] the sound-contact ring, stride 0x20; type 2 = gunfire
    /* +0xe88 */ struct ai_logs   ai_logs;  // [H] the ai_logs sub-object base, ticked by entity_ai
    /* +0xeac */ /* ai_logs list */         // [H] = ai_logs + 0x24; serialized size variable (a list)
    /* +0xebc */ struct ai_character character; // [H] the ai_character sub-object base, 0x28 bytes (structs/ai_character.md)
    // ---- SCRIPT-COMMAND BAND (+0xee4..+0xf1b) ---------------------------------------------
    /* +0xee4 */ S_vector script_look_target; // [H] the point LOOKTO / LOOK / ENTER_DOOR turn the head to (§2)
    /* +0xef0 */ S_vector script_move_target; // [H] the point USE_RAILWAY / EXIT_RAILWAY walk to; the script route's destination
    /* +0xefc */ S_vector railway_exit_dir;   // [H] the station entry's XZ direction from EXIT_RAILWAY; no reader but the savegame (class census)
    /* +0xf08 */ uint32_t entity_flags;     // [H] the script/AI flag word, also reached as program+0x46c; bits in §2b
    /* +0xf0c */ uint32_t script_cmd_step;  // [H] the running script command's progress word and step counter (§2)
    /* +0xf10 */ uint32_t script_move_mode; // [H] entity_script_tick's mode: 0 head turn, 1 follow script_route
    /* +0xf14 */ uint32_t script_replan_ms; // [H] no new script route before this time, ms
    /* +0xf18 */ C_actor *script_train;     // [H] the train USE_RAILWAY boards and EXIT_RAILWAY leaves
    /* +0xf1c */ struct ai_modifier anger;  // [H] {value, rate_per_ms, remaining_ms}, stride 0xc
    /* +0xf28 */ struct ai_modifier fear;   // [H] same triple
    /* +0xf34 */ struct ai_modifier threat; // [H] same triple
    /* +0xf40 */ uint32_t ai_state;         // [H] the entity's AI state enum; the value 4 is special-cased (§2)
    /* +0xf44 */ uint32_t ai_substate;      // [H] the sub-state inside ai_state; in AI state 0, 1 = the AI phase holds the entity
    /* +0xf48 */ uint32_t flags;            // [H] flag word: bit 3, bit 0x10 in a line of fire, bit 0x20 a shooter's warning (§2)
    /* +0xf4c */ E_human_type_group human_type_group; // [H] set once by entity_game_init from human_type (+0x5fc); values in §2c
    /* +0xf50 */ uint32_t ai_flags;         // [H] bit 0 lets a group-1 entity in AI state 4 refuse entity_force_script, bit 1 suspends the state switcher
    /* +0xf54 */ uint32_t police_session_id; // [H] the police squad session the entity serves (= squad +0x30)
    /* +0xf58 */ float    ai_demand;        // [H] the AI phase's claim against ai_priority (entity_script_switch, §2)
    /* +0xf5c */ float    force_range;      // [H] the forced action's range, the fifth argument of entity_force_ai
    /* +0xf60 */ uint32_t cross_fire_next_ms; // [H] the next entity_beware_cross_fire check, ms
    /* +0xf64 */ struct ai_fight_modes fight_modes; // [H] the ai_fight_modes sub-object base, 6 slots of 0x34 (structs/ai_fight_modes.md)
    // ---- THE SUBSTATE-LOCK TABLE (+0x10b4..+0x10c8) -----------------------------------------
    /* +0x10b4 */ uint8_t  lock_vec_alloc;  // [H] the lock vector's allocator byte, stored by entity_ctor
    /* +0x10b8 */ struct ai_substate_lock *lock_vec_begin; // [H] vector<ai_substate_lock>, stride 0xc, rows of §1bx
    /* +0x10bc */ struct ai_substate_lock *lock_vec_end;   // [H] one past the last lock row; (end - begin) / 0xc is the row count
    /* +0x10c0 */ struct ai_substate_lock *lock_vec_cap;   // [H] the end of the allocated rows
    /* +0x10c4 */ uint32_t locked_state;     // [H] the locked state; 0x29a (= 666) means no lock
    /* +0x10c8 */ uint32_t lock_aux;         // [H] write-only: entity_lock_substate's aux; only the savegame reads it
    /* +0x10cc */ struct ai_talkman talk;    // [H] the NPC speech scheduler, 0x98 bytes (structs/ai_talkman.md)
    /* +0x1164 */ struct ai_action_manager actions; // [H] the action-queue sub-object (structs/ai_action_manager.md)
    /* +0x1198 */ uint8_t  bc_alloc;        // [H] the blocked-con vector's allocator byte; its address is the vector
    /* +0x119c */ struct blocked_con *bc_begin; // [H] std::vector<blocked_con> (head +0x1198), stride 0x10: nav-graph edges the entity may not use
    /* +0x11a0 */ struct blocked_con *bc_end;   // [H] one past the last blocked connection; (end - begin) >> 4 is the count
    /* +0x11a4 */ struct blocked_con *bc_cap;   // [H] the end of the allocated elements
    /* +0x11a8 */ uint32_t action_tick_flags; // [H] the flags word entity_actions_tick hands to entity_action_tick (§2)
    /* +0x11ac */ uint32_t ai_group_id;     // [H] the ai_group the entity belongs to, 0 = none
    /* +0x11b0 */ struct ai_path *script_route; // [H] the route entity_script_tick follows in script_move_mode 1
    // ---- HEAD / PERCEPTION-ORIGIN BAND (+0x11b4..+0x11cb) -----------------------------------
    /* +0x11b4 */ S_vector head_dir;       // [H] head/look DIRECTION (entity_get_head_dir)
    /* +0x11c0 */ S_vector head_pos;       // [H] head POSITION, the eye/ear point perception is measured from (entity_get_head_pos)
    /* +0x11cc */ struct I3D_frame *neck_frame; // [H] the model's child frame "Neck" (else "neck"); 0 when there is none
    // ---- WEAPON-AI BAND (+0x11d0..+0x11ec) --------------------------------------------------
    /* +0x11d0 */ float    weapon_def_param;  // [H] write-only copy of weapon_def+0x6c (§2)
    /* +0x11d4 */ float    weapon_max_range;  // [H] from weapon_def+0x74; entity_weapon_get_max_range
    /* +0x11d8 */ float    weapon_best_range; // [H] from weapon_def+0x70; entity_weapon_get_best_range
    /* +0x11dc */ float    weapon_spread;     // [H] from weapon_def+0x88; entity_weapon_get_spread
    /* +0x11e0 */ float    weapon_reload_need;  // [H] need to reload 0..1: 1.0 = empty magazine, 0 = 4 s of fire or more left (§2)
    /* +0x11e4 */ uint32_t weapon_ready_ms;   // [H] ms of the last readiness update; top nibble 0xf after a weapon switch (§2)
    /* +0x11e8 */ E_entity_weapon_state weapon_state; // [H] which kind of weapon the NPC holds or asks for (§2ca)
    /* +0x11ec */ uint8_t  weapon_is_armed;   // [H] 1 = a ranged weapon is in the hand; entity_weapon_is_armed
    // ---- FIRE TIMING (+0x11f0..+0x1207) -----------------------------------------------------
    /* +0x11f0 */ uint32_t fire_burst_ms;      // [H] the constant part of a burst, ms
    /* +0x11f4 */ uint32_t fire_pause_rand_ms; // [H] the random part of a pause, ms
    /* +0x11f8 */ uint32_t fire_pause_ms;      // [H] the constant part of a pause, ms
    /* +0x11fc */ uint32_t fire_burst_rand_ms; // [H] the random part of a burst, ms
    /* +0x1200 */ uint32_t fire_burst_end_ms;  // [H] the end of the current burst, ms
    /* +0x1204 */ uint32_t fire_pause_end_ms;  // [H] the end of the pause after it, ms
    /* +0x1208 */ struct ai_fire_area fire_area; // [H] 0x28 bytes, filled and tested per candidate shooter by entity_beware_cross_fire (§1a)
    /* +0x1230 */ struct S_using_object use_record; // [H] 0x38 bytes: the entity's own usable-object record (structs/using_object.md §1a)
    // ---- ai_ghost COLLISION EXEMPTIONS (+0x1268) --------------------------------------------
    /* +0x1268 */ struct ai_ghost ghost;    // [H] the object base (structs/ai_ghost.md); vector begin / end at +0x126c / +0x1270
    /* +0x127c */ C_actor *ai_target_fear;  // [H] best-by-fear target slot (ai_logs_get_max_fear)
    /* +0x1280 */ C_actor *ai_target_angry; // [H] best-by-anger target slot (ai_logs_get_max_angry)
    /* +0x1284 */ void  *fight_party_target; // [H] the target whose fight party entity_ai joined
    /* +0x1288 */ uint32_t fight_party_ms;  // [H] ms of entity_ai's last fight-branch tick
} C_entity;                                 // partial - C_entity AI band only; instance 0x128c
```

**The bands.**

* **The savegame sub-blocks.** `C_entity`'s savegame is the `C_human` parent, the `C_program` and six
  sub-blocks. Each sub-block has a `Get<X>Size` / `Save<X>` / `Load<X>` triple, and
  `entity_save_game_get_size` sums them, which is how the whole chain is proven: a size function names
  its own members. Four are the objects at `+0xb04`, `+0xbb4`, `+0xe88` and `+0xebc`; "State" is the
  blocked-con vector at `+0x119c` / `+0x11a0` plus the substate-lock table, and "ActionMan" is the
  `ai_action_manager` at `+0x1164` (`entity_get_action_man_size` reads `+0x1168`).
* **The script-command band** is written by `entity_process_command`'s command arms as
  `program+0x448..+0x47c` and driven each frame by `entity_script_tick` (§2).
* **The head band** holds the two vectors perception is computed from, read by `ai_vis_logs_tick`
  together with `entity_get_sight_range`; `entity_ai` writes both each frame from `neck_frame`.
* **The weapon-AI band** is a cached copy of the held weapon's stats, refreshed by
  `entity_weapon_get_info` from the weapon-definition record, so the AI reads weapon parameters every
  tick without walking the item table.
* **The fire timing** is seeded by `entity_weapon_timing_setup` per held slot; `entity_do_shoot_timed`
  fires while now ≤ `fire_burst_end_ms`, holds until `fire_pause_end_ms`, then draws both ends again.
* **The `ai_ghost` collision exemptions.** The head is `{+0x00 allocator, +0x04 begin, +0x08 end,
  +0x0c cap, +0x10 changed-flag byte}`; the records are `ai_ghost_actor`, stride `0x1c`:
  `{vec3 pos; uint32 expiry @+0x0c; float drift_radius2 @+0x10; C_actor * @+0x14;
  tDynamicCollObject * @+0x18}`. `ai_path_tick` and `ai_path_revalidate_for_actor` ghost the blocker of
  the current detour waypoint, with kind-dependent expiry (500 / 800 / 2000 ms) and radius² (0.09 /
  0.25 / 1.0); `entity_tick_ghosts` walks the vector backwards once per frame, erases every record
  expired by time or drift, and rebuilds the collision ignore list at `C_human+0x698` from the
  survivors' colliders, so the entity's movement collision skips them.

The three emotion ramps at `+0xf1c` / `+0xf28` / `+0xf34` are three embedded **`ai_modifier`**
instances, stride `0xc`; there is no modifier *list*. `ai_modifier_tick` (`0x00425850`) does
`value += min(dt, remaining) * rate; remaining -= min(dt, remaining)`. `entity_ai` inlines the ANGER
ramp and calls `ai_modifier_tick` for the other two. The `ai_logs` target scorer multiplies its
derived anger (`log+0x4c`) by `+0xf1c`, its derived fear (`log+0x50`) by `+0xf28`, and scales its
threat term by `+0xf34` — so a script or event can push a temporary emotional multiplier with a decay
rate and a time budget, and it ramps back on its own.

**The array fields.** `heard_events[]` is the `sound[8]` array of the embedded `ai_sensors`: eight slots of
stride `0x20`, because `ai_sensors_init` and `ai_sensors_destroy` walk eight, each slot one heard sound source
(`structs/ai_sensors.md` §1). `shooter_pos[3]` and `aim_dir[3]` of `ai_fire_area` are one 3D vector each,
x, y, z, kept as three floats: their only accesses are the per-component stores of
`entity_is_in_entity_fire_area` and `entity_is_in_player_fire_area`.

### 1a. `ai_fire_area` — the out-struct of the fire-metrics pair

`entity_get_fire_metrics` / `entity_get_player_fire_metrics` both FILL an `ai_fire_area`:

```c
typedef struct ai_fire_area {               // 0x28 bytes
    /* +0x00 */ float shooter_pos[3];        // [H] the shooter's position
    /* +0x0c */ float aim_dir[3];            // [H] the unit aim direction, shooter -> target
    /* +0x18 */ float range;                 // [H] engagement range
    /* +0x1c */ float dodge_cos;             // [H] the dodge cone, a cosine
    /* +0x20 */ float line_of_fire_cos;      // [H] the line-of-fire cone, a cosine
    /* +0x24 */ float measured_cos;          // [H] the measured cosine
} ai_fire_area;
```

The area lives at `C_entity+0x1208`, filled and tested by `entity_beware_cross_fire` for each candidate
shooter it walks. Inside the `+0x20` cone and within range the entity marks itself in the line of fire
(`+0xf48` bit `0x10`); only when the measured cosine also exceeds `+0x1c` does it queue
`ai_action_new_strafe_beware`, which copies the whole `0x28`-byte area into its payload. A cosine of
0 makes the cone a half-space, so for a melee weapon anyone ahead and in range counts.

### 1b. `S_police_action_payload` — the payload of action type `0x21`

`ai_action_new_police_action` allocates it, `0x60` bytes, and hangs it on the action's `inner` (§6a).
Case `0x21` of `entity_action_tick` runs the fine-or-arrest state machine on it.

```c
typedef struct S_police_action_payload {    // 0x60 bytes
    /* +0x00 */ S_vector  route_goal_pos;        // [H] suspect position the current path was planned to
    /* +0x0c */ S_vector  search_pos;            // [H] last smelled, heard or squad-reported suspect position
    /* +0x18 */ S_vector  search_dir;            // [H] direction to look in at search_pos
    /* +0x24 */ float     unread_24;             // [H] the factory's float argument; never loaded
    /* +0x28 */ uint32_t  route_time_ms;         // [H] earliest re-plan: planned + 1000 ms
    /* +0x2c */ uint32_t  scent_time_ms;         // [H] time of the last smell trace or squad sighting
    /* +0x30 */ uint32_t  state_time_ms;         // [H] state entry stamp or deadline (§2d)
    /* +0x34 */ uint32_t  state;                 // [H] 0..12 (§2d)
    /* +0x38 */ uint32_t  route_filter;          // [H] wayfind filter of every path plan (3)
    /* +0x3c */ uint32_t  look_around_ms;        // [H] time since the last look-around (state 9)
    /* +0x40 */ uint32_t  look_around_period_ms; // [H] random period of the look-arounds
    /* +0x44 */ E_police_action_mode mode;       // [H] POLICE_ACTION_ARREST 0, POLICE_ACTION_FINE 1
    /* +0x48 */ uint32_t  next_callout_ms;       // [H] next whistle or talk line and pursuit dispatch
    /* +0x4c */ uint32_t  chase_ms;              // [H] time spent chasing a suspect who moves away
    /* +0x50 */ uint32_t  stop_call_ms;          // [H] last "stop the car" call of the squad
    /* +0x54 */ uint32_t  stop_call_count;       // [H] "stop the car" calls made
    /* +0x58 */ C_actor  *suspect;               // [H] the actor being fined or arrested
    /* +0x5c */ ai_path  *path;                  // [H] current path, 0 = none
} S_police_action_payload;
```

### 1c. `S_normal_fight_payload` — the payload of action type `0x1e`

`ai_action_new_normal_fight` allocates it, `0x58` bytes; case `0x1e` of `entity_action_tick` runs
the stand-up firefight on it. `+0x00`..`+0x20` and `+0x28`..`+0x30` hold the same fields as in §1b.

```c
typedef struct S_normal_fight_payload {     // 0x58 bytes
    /* +0x00 */ S_vector  route_goal_pos;        // [H] enemy position the current path was planned to
    /* +0x0c */ S_vector  search_pos;            // [H] last smelled, heard or squad-reported enemy position
    /* +0x18 */ S_vector  search_dir;            // [H] direction to look in at search_pos
    /* +0x24 */ float     replan_radius;         // [H] how far the enemy may move before a re-plan
    /* +0x28 */ uint32_t  route_time_ms;         // [H] planned + 1500 ms, or the entry into state 10 (enemy lost)
    /* +0x2c */ uint32_t  scent_time_ms;         // [H] time of the last smell trace or squad sighting
    /* +0x30 */ uint32_t  state_time_ms;         // [H] state entry stamp (§2e)
    /* +0x34 */ uint32_t  pose_time_ms;          // [H] last pose reset (150 / 250 ms throttle)
    /* +0x38 */ uint32_t  state;                 // [H] 0..11 (§2e)
    /* +0x3c */ uint32_t  route_filter;          // [H] wayfind filter of every path plan (3)
    /* +0x40 */ uint32_t  unread_40;             // [H] 2 after a shortest route, 3 after a flee route; never loaded
    /* +0x44 */ uint32_t  unread_44;             // [H] 0 from the factory; never loaded
    /* +0x48 */ uint32_t  unread_48;             // [H] 0 from the factory; never loaded
    /* +0x4c */ C_actor  *enemy;                 // [H] the actor being fought
    /* +0x50 */ ai_path  *path;                  // [H] current path, 0 = none
    /* +0x54 */ I3D_frame *aim_frame;            // [H] the enemy's Back2 frame, else its root frame
} S_normal_fight_payload;
```

### 1d. `ai_modifier` — the emotion ramps at `+0xf1c`, `+0xf28` and `+0xf34`

`ai_modifier_tick` advances one ramp; `entity_ai` ticks `fear` and `threat` through it and
open-codes the same step for `anger` (§1).

```c
typedef struct ai_modifier {                // 0xc bytes
    /* +0x00 */ float    value;             // [H] the multiplier
    /* +0x04 */ float    rate_per_ms;       // [H] added per ms while remaining_ms lasts
    /* +0x08 */ uint32_t remaining_ms;      // [H] the time budget left
} ai_modifier;
```

### 1e. `S_move_payload` — the payload of action type `0x00`

`ai_action_new_move` allocates it, 0x20 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field. `E_move_plan_mode` is a four-byte enum: `MOVE_PLAN_SHORTEST` 0, the shortest route to `goal_pos`;
`MOVE_PLAN_HIDE` 1, a route to a corner that hides from it; `MOVE_PLAN_FLEE` 2, a route away from it.

```c
typedef struct S_move_payload {      // 0x20 bytes
    /* +0x00 */ S_vector goal_pos;             // [H] where to go, the factory's position argument
    /* +0x0c */ E_move_plan_mode plan_mode;     // [H] which route: 0 shortest, 1 to a corner that hides from goal_pos, 2 away from goal_pos
    /* +0x10 */ uint32_t route_filter;          // [H] node category mask of the route planners
    /* +0x14 */ uint32_t flags;                 // [H] bit 0 run, bit 1 finish within goal_radius
    /* +0x18 */ float goal_radius;              // [H] arrival distance with flags bit 1; the flee radius in plan mode 2
    /* +0x1c */ ai_path *path;                 // [H] the route, 0 = none
} S_move_payload;
```

### 1f. `S_follow_payload` — the payload of action type `0x01`

`ai_action_new_follow` allocates it, 0x14 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_follow_payload {    // 0x14 bytes
    /* +0x00 */ C_actor *target;               // [H] the actor to follow
    /* +0x04 */ float keep_dist;                // [H] distance to keep from the target
    /* +0x08 */ uint32_t flags;                 // [H] 1 copy crouch, 2 use vehicles, 4 end on arrival, 8 run, 0x10 end in the same vehicle
    /* +0x0c */ uint32_t route_filter;          // [H] node category mask, also handed to FOLLOW_LINK
    /* +0x10 */ ai_path *path;                 // [H] the route, 0 = none
} S_follow_payload;
```

### 1g. `S_turn_to_payload` — the payload of action type `0x05`

`ai_action_new_turn_to` allocates it, 0x4 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_turn_to_payload {   // 0x4 bytes
    /* +0x00 */ C_actor *target;               // [H] the actor to face
} S_turn_to_payload;
```

### 1h. `S_fire_payload` — the payload of action type `0x06`

`ai_action_new_fire` allocates it, 0xc bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_fire_payload {      // 0xc bytes
    /* +0x00 */ float fire_range;               // [H] used instead of the weapon's range when flags bit 0 is set
    /* +0x04 */ uint32_t flags;                // [H] the flags argument, bit 0 set when arg_00 >= 0
    /* +0x08 */ C_actor *target;               // [H] the actor to shoot at
} S_fire_payload;
```

### 1i. `S_follow_link_payload` — the payload of action type `0x08`

`ai_action_new_follow_link` allocates it, 0x18 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_follow_link_payload { // 0x18 bytes
    /* +0x00 */ C_human *target;               // [H] the human to follow
    /* +0x04 */ C_actor *vehicle;               // [H] the target's train or car, 0 from the factory
    /* +0x08 */ uint32_t route_filter;          // [H] node category mask of the route planner
    /* +0x0c */ uint32_t flags;                 // [H] 1 lock train, 2 locked, 4 car stored, 8 end in radius, 0x10 end next tick, 0x20 aboard
    /* +0x10 */ float radius_sq;               // [H] the radius argument squared
    /* +0x14 */ ai_path *path;                 // [H] the route, 0 = none
} S_follow_link_payload;
```

### 1j. `S_blocked_way_payload` — the payload of action type `0x09`

`ai_action_new_blocked_way` allocates it, 0x8 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_blocked_way_payload { // 0x8 bytes
    /* +0x00 */ uint32_t retry_at_ms;           // [H] mission clock from which the action is done
    /* +0x04 */ uint32_t unread_04;             // [U] the only caller passes 0; no reader
} S_blocked_way_payload;
```

### 1k. `S_runaway_dist_payload` — the payload of action type `0x0a`

`ai_action_new_runaway_dist` allocates it, 0x20 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_runaway_dist_payload { // 0x20 bytes
    /* +0x00 */ C_actor *threat;               // [H] the actor to flee from
    /* +0x04 */ float distance;                // [H] the distance to reach; 1.0 or less becomes 20.0
    /* +0x08 */ uint32_t route_filter;          // [H] node category mask of the route planner
    /* +0x0c */ uint32_t look_state;            // [H] last look: 0 back or none, 1 left, 2 right; bit 3 finish once safe
    /* +0x10 */ uint32_t look_interval_ms;      // [H] bound of the random roll compared with since_look_ms
    /* +0x14 */ uint32_t unread_14;             // [U] 0 from the factory; only saved and restored
    /* +0x18 */ uint32_t since_look_ms;         // [H] milliseconds since the last look
    /* +0x1c */ ai_path *path;                 // [H] the route, 0 = none
} S_runaway_dist_payload;
```

### 1l. `S_side_look_payload` — the payload of action type `0x0b`

`ai_action_new_side_look` allocates it, 0x18 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_side_look_payload { // 0x18 bytes
    /* +0x00 */ S_vector dir;                  // [H] the factory's vector argument
    /* +0x0c */ float unread_0c;                // [U] every caller passes 1.0; no reader but the savegame
    /* +0x10 */ uint32_t hold_ms;               // [H] how long the pose is held
    /* +0x14 */ uint32_t phase;                 // [H] 0 pose, 1 reset and finish
} S_side_look_payload;
```

### 1m. `S_back_look_payload` — the payload of action type `0x0c`

`ai_action_new_back_look` allocates it, 0x20 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_back_look_payload { // 0x20 bytes
    /* +0x00 */ S_vector look_dir;             // [H] half the sum of the side vector and back_dir
    /* +0x0c */ S_vector back_dir;             // [H] the negated direction argument
    /* +0x18 */ uint32_t phase;                 // [H] 0 turn, 1 pose, 2 reset the pose, 3 turn back
    /* +0x1c */ uint32_t hold_ms;               // [H] how long the pose is held
} S_back_look_payload;
```

### 1n. `S_unlink_payload` — the payload of action type `0x0d`

`ai_action_new_unlink` allocates it, 0x4 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_unlink_payload {    // 0x4 bytes
    /* +0x00 */ uint32_t unread_00;             // [U] every caller passes 0; no reader
} S_unlink_payload;
```

### 1o. `S_run_closer_to_payload` — the payload of action type `0x10`

`ai_action_new_run_closer_to` allocates it, 0x24 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_run_closer_to_payload { // 0x24 bytes
    /* +0x00 */ C_actor *target;               // [H] the actor to approach
    /* +0x04 */ S_vector target_pos;           // [H] the target's world position at creation
    /* +0x10 */ float target_dist_sq;          // [H] the target distance squared
    /* +0x14 */ float tolerance_dist_sq;       // [H] the tolerance distance squared
    /* +0x18 */ uint32_t route_filter;          // [H] node category mask of both route planners
    /* +0x1c */ uint32_t flags;                 // [H] 1 run, 2 finish on arrival
    /* +0x20 */ ai_path *path;                 // [H] the route, 0 = none
} S_run_closer_to_payload;
```

### 1p. `S_freeze_payload` — the payload of action type `0x12`

`ai_action_new_freeze` allocates it, 0x4 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_freeze_payload {    // 0x4 bytes
    /* +0x00 */ uint32_t shock_variant;         // [H] 0 to 2 the shock clip variant, + 3 while its clips run
} S_freeze_payload;
```

### 1q. `S_move_to_car_payload` — the payload of action type `0x14`

`ai_action_new_move_to_car` allocates it, 0x28 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_move_to_car_payload { // 0x28 bytes
    /* +0x00 */ S_vector seat_pos;             // [H] the first position car_seat_get_attach_positions returns
    /* +0x0c */ float unread_0c;                // [U] a squared distance (callers 100 to 250); no reader
    /* +0x10 */ float arrival_dist_sq;          // [H] squared arrival distance to the seat, also the drift that forces a new route
    /* +0x14 */ uint32_t seat_idx;             // [H] the seat index
    /* +0x18 */ uint32_t route_filter;          // [H] node category mask of the route planners
    /* +0x1c */ U_move_to_car_flags flags;      // [H] 1 run, 2 limit the stuck time, 4 given up; the high word is the stuck time
    /* +0x20 */ C_car *car;                    // [H] the car to go to
    /* +0x24 */ ai_path *path;                 // [H] the route, 0 = none
} S_move_to_car_payload;
```

### 1r. `S_step_away_payload` — the payload of action type `0x15`

`ai_action_new_step_away` allocates it, 0x14 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_step_away_payload { // 0x14 bytes
    /* +0x00 */ S_vector start_pos;             // [H] own position when the direction was chosen
    /* +0x0c */ uint32_t step_dir;              // [H] 0 choose, 1 forward, 2 back, 3 right, 4 left
    /* +0x10 */ C_actor *actor;                // [H] the factory's actor argument
} S_step_away_payload;
```

### 1s. `S_strafe_payload` — the payload of action type `0x16`

`ai_action_new_strafe` allocates it, 0x1c bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_strafe_payload {    // 0x1c bytes
    /* +0x00 */ S_vector actor_pos;            // [H] the actor argument's world position at creation
    /* +0x0c */ float radius_sq;               // [H] the radius argument squared
    /* +0x10 */ uint32_t flags;                 // [H] the strafe flags of the script command, + 0x20 forward, 0x40 back
    /* +0x14 */ uint32_t next_test_ms;          // [H] no obstacle test before this time
    /* +0x18 */ uint32_t duration_ms;           // [H] how long to strafe
} S_strafe_payload;
```

### 1t. `S_jump_payload` — the payload of action type `0x17`

`ai_action_new_jump` allocates it, 0x4 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_jump_payload {      // 0x4 bytes
    /* +0x00 */ uint32_t flags;                 // [H] 1 left, 2 right, 4 forward, none climb, 8 test, 0x10 stand up, 0x80 tried
} S_jump_payload;
```

### 1u. `S_corner_take_pos_payload` — the payload of action type `0x18`

`ai_action_new_corner_take_pos` allocates it, 0x40 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_corner_take_pos_payload { // 0x40 bytes
    /* +0x00 */ ai_corner_hide_info hide;       // [H] the cover corner and where to hide at it
    /* +0x24 */ S_vector planned_target_pos;    // [H] the target's position when the route was planned
    /* +0x30 */ uint32_t replan_at_ms;          // [H] earliest time of a new route for a moved target
    /* +0x34 */ uint32_t state;                 // [H] step of the action's own state machine, 0 from the factory
    /* +0x38 */ ai_path *path;                 // [H] the route, 0 from the factory
    /* +0x3c */ C_actor *target;               // [H] the factory's actor argument
} S_corner_take_pos_payload;
```

### 1v. `S_corner_look_payload` — the payload of action type `0x19`

`ai_action_new_corner_look` allocates it, 0x10 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_corner_look_payload { // 0x10 bytes
    /* +0x00 */ uint32_t flags;                 // [H] bit 0 finish when the target is seen
    /* +0x04 */ uint32_t state;                 // [H] 0 start the clip, 1 wait until the body is free, 2 done
    /* +0x08 */ int32_t corner_view;           // [H] the C_human corner view 0..2
    /* +0x0c */ C_actor *target;               // [H] the factory's actor argument
} S_corner_look_payload;
```

### 1w. `S_corner_cover_fire_payload` — the payload of action type `0x1a`

`ai_action_new_corner_cover_fire` allocates it, 0x10 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_corner_cover_fire_payload { // 0x10 bytes
    /* +0x00 */ uint32_t unread_00;             // [U] callers pass 3 and 0; no reader
    /* +0x04 */ uint32_t state;                 // [H] 0 start the clip, 1 keep shooting, 2 done
    /* +0x08 */ int32_t corner_view;           // [H] the C_human corner view 0..2
    /* +0x0c */ C_actor *target;               // [H] the factory's actor argument
} S_corner_cover_fire_payload;
```

### 1x. `S_corner_fire_payload` — the payload of action type `0x1b`

`ai_action_new_corner_fire` allocates it, 0x10 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_corner_fire_payload { // 0x10 bytes
    /* +0x00 */ uint32_t flags;                 // [H] bit 0 stop firing when the target is not seen
    /* +0x04 */ uint32_t state;                 // [H] 0 start the clip, 1 keep shooting, 2 done
    /* +0x08 */ int32_t corner_view;           // [H] the C_human corner view 0..2
    /* +0x0c */ C_actor *target;               // [H] the factory's actor argument
} S_corner_fire_payload;
```

### 1y. `S_corner_fight_payload` — the payload of action type `0x1c`

`ai_action_new_corner_fight` allocates it, 0x48 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_corner_fight_payload { // 0x48 bytes
    /* +0x00 */ ai_corner_hide_info hide;      // [H] a copy of the factory's hide info
    /* +0x24 */ uint32_t state;                 // [H] step of the action's own state machine, 0 to 11
    /* +0x28 */ uint32_t last_move;             // [H] the last move added, 8 = none yet
    /* +0x2c */ uint32_t flags;                // [H] rand(16) | 2, bit 0 set when the corner's flag bit 0 is set
    /* +0x30 */ uint32_t last_move_ms;          // [H] when the last move was added
    /* +0x34 */ uint32_t last_contact_ms;       // [H] the later of the two times of target_log
    /* +0x38 */ uint32_t move_chosen_ms;        // [H] when a move other than staying was chosen last
    /* +0x3c */ int32_t corner_view;           // [H] from hide.side: 0 gives 1, 1 gives 0, 2 gives 2
    /* +0x40 */ C_actor *target;               // [H] the actor to fight
    /* +0x44 */ ai_character_log *target_log;  // [H] the NPC's log about the target, 0 from the factory
} S_corner_fight_payload;
```

### 1z. `S_crouch_fight_payload` — the payload of action type `0x1d`

`ai_action_new_crouch_fight` allocates it, 0x40 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_crouch_fight_payload { // 0x40 bytes
    /* +0x00 */ S_vector hold_pos;              // [H] the point the NPC stays near
    /* +0x0c */ S_vector enemy_pos;            // [H] the enemy's world position at creation
    /* +0x18 */ float hold_radius_sq;           // [H] divides the squared distance from hold_pos
    /* +0x1c */ float hit_stat;                // [H] ai_fight_modes_get_hit_stat of mode 1
    /* +0x20 */ float hit_stat_rise;            // [H] change of the hit statistic since the last test
    /* +0x24 */ uint32_t last_test_ms;          // [M] when the steps were last tested; not read by the action
    /* +0x28 */ uint32_t last_step_ms;          // [H] when a step was last chosen or skipped
    /* +0x2c */ uint32_t last_contact_ms;       // [H] the time that belongs to enemy_pos
    /* +0x30 */ uint32_t flags;                // [H] rand(4) | the flags argument
    /* +0x34 */ uint32_t last_step;             // [H] the last step: 0 right, 1 left, 2 forward, 3 back, 4 none
    /* +0x38 */ C_actor *enemy;                // [H] the actor being fought
    /* +0x3c */ I3D_frame *aim_frame;          // [H] the enemy's Back2 frame, else its root frame
} S_crouch_fight_payload;
```

### 1aa. `S_barricade_fight_payload` — the payload of action type `0x1f`

`ai_action_new_barricade_fight` allocates it, 0x1c bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_barricade_fight_payload { // 0x1c bytes
    /* +0x00 */ S_vector anchor_pos;           // [H] the anchor actor's world position at creation
    /* +0x0c */ float unread_0c;                // [U] the caller passes 5.0; no reader
    /* +0x10 */ float engage_radius;            // [H] the target is fought while nearer than this to anchor_pos
    /* +0x14 */ uint32_t state;                 // [H] 0 wait, 1 fight
    /* +0x18 */ C_actor *target;               // [H] the factory's target argument
} S_barricade_fight_payload;
```

### 1ab. `S_follow_in_rail_payload` — the payload of action type `0x20`

`ai_action_new_follow_in_rail` allocates it, 0x14 bytes, and hangs it on the action's `inner` (§6a). Bytes the
factory does not write have no field.

```c
typedef struct S_follow_in_rail_payload { // 0x14 bytes
    /* +0x00 */ S_vector exit_pos;              // [H] inner side of the nearest door, in the train's own space
    /* +0x0c */ uint32_t state;                 // [H] 1 walk in, 2, 4 look, 8 turn to the door, 0x10 wait for a stop, 0x20 get out
    /* +0x10 */ C_human *target;               // [H] the human to follow
} S_follow_in_rail_payload;
```

### 1ac. `S_entity_car_hunt_payload` — the arguments of script command `0x100c` CAR_HUNT

`entity_script_decode_params` allocates it, 0x18 bytes, into the instruction's `payload` (§4);
`entity_script_format_command` prints it back as `Entity_CarHunt(%d,%d,%d,%d,%f)`.

```c
typedef struct S_entity_car_hunt_payload { // 0x18 bytes
    /* +0x00 */ int32_t  arg_0;                // [H] actor register of the car
    /* +0x04 */ int32_t  arg_1;                // [H] actor register of the person to chase
    /* +0x08 */ uint32_t flags;                // [M] 0x100 by default; 0x200, 0x400 or 0x800 by the mode word
    /* +0x0c */ int32_t  arg_3;                // [M] always 15000: the test for the fourth argument cannot be reached
    /* +0x10 */ uint32_t speed_percent;        // [M] always 100: the test for the fifth argument cannot be reached
    /* +0x14 */ int32_t  result_float_reg;     // [H] float register that takes the result, 666 = none
} S_entity_car_hunt_payload;
```

### 1ad. `S_entity_car_escape_payload` — the arguments of script command `0x100d` CAR_ESCAPE

```c
typedef struct S_entity_car_escape_payload { // 0x1c bytes
    /* +0x00 */ int32_t  arg_0;                // [M] the first argument
    /* +0x04 */ int32_t  arg_1;                // [M] the second argument
    /* +0x08 */ int32_t  arg_2;                // [M] the third argument
    /* +0x0c */ int32_t  arg_3;                // [M] 1 for the word `stop` with four or seven arguments, else 0
    /* +0x10 */ float    value_10;             // [M] 30.0 by default
    /* +0x14 */ float    value_14;             // [M] 1000.0 by default
    /* +0x18 */ float    value_18;             // [M] 1.0 by default
} S_entity_car_escape_payload;
```

### 1ae. `S_entity_car_move_to_payload` — the arguments of script command `0x100e` CAR_MOVETO

```c
typedef struct S_entity_car_move_to_payload { // 0x14 bytes
    /* +0x00 */ int32_t  actor_reg;            // [H] actor register index of the car, the first argument
    /* +0x04 */ int32_t  frame_reg;            // [H] frame register index of the goal, the second argument
    /* +0x08 */ uint32_t flag_8;               // [M] 0 or 1 by the third argument
    /* +0x0c */ uint32_t flag_c;               // [M] 0 or 1 by the third argument
    /* +0x10 */ uint32_t flag_10;              // [M] 0x200000 for the word `natvrdo`, else 0
} S_entity_car_move_to_payload;
```

`entity_script_format_command` prints all five words of CAR_MOVETO with `%d`.

### 1af. `S_kick_driver_payload` — the payload of action type `0x23`

`ai_action_new_kick_driver` allocates it, 0x28 bytes, and hangs it on the action's `inner` (§6a). The
factory writes every dword.

```c
typedef struct S_kick_driver_payload { // 0x28 bytes
    /* +0x00 */ S_vector route_goal_pos;       // [H] seat position the current path was planned to; (0, 666.0, 0) = none yet
    /* +0x0c */ float    abandon_dist_sq;      // [H] the job ends beyond this squared distance to the occupant
    /* +0x10 */ float    seat_dist_sq;         // [H] closer than this to the seat the NPC pulls the occupant out
    /* +0x14 */ uint32_t route_filter;         // [H] wayfind filter of the path plans (3)
    /* +0x18 */ uint32_t state;                // [H] 0 approach and pull, 1 occupant thrown out, 2 wait up to 5000 ms
    /* +0x1c */ C_car   *car;                  // [H] the occupant's vehicle when it is a C_car
    /* +0x20 */ C_human *occupant;             // [H] the human to be thrown out
    /* +0x24 */ ai_path *path;                 // [H] the factory's path argument
} S_kick_driver_payload;
```

### 1ag. `S_flags_and_stuck_ms` — the two halves of a car action's flag dword

`U_move_to_car_flags` views the dword at +0x1c of `S_move_to_car_payload` through it.

```c
typedef struct S_flags_and_stuck_ms {    // 0x4 bytes
    /* +0x00 */ uint16_t flags;                 // [H] the action's flags
    /* +0x02 */ uint16_t stuck_ms;              // [H] milliseconds the path was abandoned or blocked
} S_flags_and_stuck_ms;
```

### 1ah. `S_aim_pose_payload` — the payload of action AIM_POSE

No factory makes this action (§6b); `entity_load_action_man` allocates the payload, 0x4 bytes, when it loads
a saved action.

```c
typedef struct S_aim_pose_payload {      // 0x4 bytes
    /* +0x00 */ C_actor *target;                // [H] the actor the action is about
} S_aim_pose_payload;
```

### 1ai. `S_open_door_payload` — the payload of action OPEN_DOOR

No factory makes this action (§6b); `entity_load_action_man` allocates the payload, 0x4 bytes, when it loads
a saved action.

```c
typedef struct S_open_door_payload {     // 0x4 bytes
    /* +0x00 */ C_door *door;                   // [H] the door to open
} S_open_door_payload;
```

### 1aj. `S_car_stop_payload` — the payload of action CAR_STOP and CAR_AIM

The action's factory allocates it, 0x20 bytes, and hangs it on the action's `inner` (§6a).

```c
typedef struct S_car_stop_payload {      // 0x20 bytes
    /* +0x00 */ S_vector goal_pos;              // [H] where to go
    /* +0x0c */ uint32_t state;                 // [H] step of the action's own state machine
    /* +0x10 */ uint32_t retry_ms;              // [H] next retry time
    /* +0x14 */ uint32_t route_filter;          // [H] route filter passed to the path planner
    /* +0x18 */ ai_path *path;                  // [H] the route, 0 = none
    /* +0x1c */ C_car *car;                     // [H] the car
} S_car_stop_payload;
```

### 1ak. `S_police_call_payload` — the payload of action POLICE_CALL

The action's factory allocates it, 0x30 bytes, and hangs it on the action's `inner` (§6a).

```c
typedef struct S_police_call_payload {   // 0x30 bytes
    /* +0x00 */ uint32_t deadline_ms;           // [H] time at which the action gives up
    /* +0x04 */ uint32_t recheck_ms;            // [H] next recheck time
    /* +0x08 */ int32_t telephone_idx;          // [H] index of the telephone
    /* +0x0c */ uint32_t state;                 // [H] step of the action's own state machine
    /* +0x10 */ uint32_t route_filter;          // [H] route filter passed to the path planner
    /* +0x14 */ ai_path *path;                  // [H] the route, 0 = none
    /* +0x18 */ S_vector approach_pos;          // [H] where to stand
    /* +0x24 */ S_vector receiver_pos;          // [H] position of the receiver
} S_police_call_payload;
```

### 1al. `S_entity_move_payload` — the arguments of script command `0x1000` MOVE

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_move_payload {   // 0xc bytes
    /* +0x00 */ S_script_operand node_id;       // [M] web node id
    /* +0x08 */ bool run;                       // [M] run instead of walk
} S_entity_move_payload;
```

### 1am. `S_entity_play_anim_payload` — the arguments of script command `0x1001` PLAYANIM

`entity_script_decode_params` allocates it, 0x50 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_play_anim_payload { // 0x50 bytes
    /* +0x00 */ char name[64];                  // [M] name, 64 bytes
    /* +0x40 */ int32_t length_float_reg;       // [M] float register that takes the clip length, -1 = none
    /* +0x44 */ bool simple;                    // [M] the simple flag
} S_entity_play_anim_payload;
```

### 1an. `S_entity_set_state_payload` — the arguments of script command `0x1025` SETSTATE

`entity_script_decode_params` allocates it, 0x10 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_set_state_payload { // 0x10 bytes
    /* +0x00 */ uint32_t state;                 // [M] state index
    /* +0x04 */ uint32_t substate;              // [M] substate index
    /* +0x08 */ uint32_t unread_8;              // [U] 2 from the decoder; only printed
    /* +0x0c */ float time;                     // [H] the `force_range` handed to `entity_force_ai`
} S_entity_set_state_payload;
```

### 1ao. `S_entity_debug_graphs_payload` — the arguments of script command `0x1032` DEBUG_GRAPHS

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4); no function
reads it back.

```c
typedef struct S_entity_debug_graphs_payload { // 0x8 bytes
    /* +0x00 */ uint32_t mode;                  // [M] mode word
    /* +0x04 */ uint32_t on;                    // [M] 1 = on, 0 = off
} S_entity_debug_graphs_payload;
```

### 1ap. `S_entity_action_car_jump_payload` — the arguments of script command `0x1033` ACTION_CARJUMP

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_action_car_jump_payload { // 0x4 bytes
    /* +0x00 */ uint32_t repeat;                // [M] 1 = repeat, 0 = once
} S_entity_action_car_jump_payload;
```

### 1aq. `S_entity_look_payload` — the arguments of script command `0x1005` LOOK

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_look_payload {   // 0x4 bytes
    /* +0x00 */ int32_t actor_reg;              // [M] actor register index
} S_entity_look_payload;
```

### 1ar. `S_entity_use_car_payload` — the arguments of script command `0x1008` USECAR

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_use_car_payload { // 0x8 bytes
    /* +0x00 */ int32_t actor_reg;              // [H] actor register of the car; below 0 or past the registers = get out of the own car
    /* +0x04 */ int32_t seat_idx;               // [H] seat index
} S_entity_use_car_payload;
```

### 1as. `S_entity_find_corner_payload` — the arguments of script command `0x100a` FINDCORNER

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_find_corner_payload { // 0x4 bytes
    /* +0x00 */ int32_t actor_reg;              // [H] actor register of the actor to hide from; without one the own position
} S_entity_find_corner_payload;
```

### 1at. `S_entity_action_move_payload` — the arguments of script command `0x1011` ACTION_MOVE

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_action_move_payload { // 0x8 bytes
    /* +0x00 */ int32_t node_id;                // [M] web node id
    /* +0x04 */ uint32_t route_flags;           // [M] route flags, 0 or 1
} S_entity_action_move_payload;
```

### 1au. `S_entity_action_follow_payload` — the arguments of script command `0x1012` ACTION_FOLLOW

`entity_script_decode_params` allocates it, 0x10 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_action_follow_payload { // 0x10 bytes
    /* +0x00 */ int32_t actor_reg;              // [M] actor register index
    /* +0x04 */ uint32_t flags;                 // [M] flag word
    /* +0x08 */ int32_t frame_reg;              // [M] frame register index
    /* +0x0c */ float distance;                 // [M] distance argument
} S_entity_action_follow_payload;
```

### 1av. `S_entity_enter_door_payload` — the arguments of script command `0x1013` ENTER_DOOR

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_enter_door_payload { // 0x8 bytes
    /* +0x00 */ int32_t actor_reg;              // [M] actor register index
    /* +0x04 */ uint32_t close;                 // [M] close the door behind
} S_entity_enter_door_payload;
```

### 1aw. `S_entity_action_runaway_payload` — the arguments of script command `0x1016` ACTION_RUNAWAY

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_action_runaway_payload { // 0xc bytes
    /* +0x00 */ int32_t actor_reg;              // [M] actor register index
    /* +0x04 */ uint32_t flags;                 // [M] flag word
    /* +0x08 */ float distance;                 // [M] distance argument
} S_entity_action_runaway_payload;
```

### 1ax. `S_entity_action_side_look_payload` — the arguments of script command `0x1017` ACTION_SIDELOOK

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_action_side_look_payload { // 0x8 bytes
    /* +0x00 */ int32_t actor_reg;              // [M] actor register index
    /* +0x04 */ int32_t arg_4;                  // [U] the second argument, meaning unknown
} S_entity_action_side_look_payload;
```

### 1ay. `S_entity_action_back_look_payload` — the arguments of script command `0x1018` ACTION_BACKLOOK

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_action_back_look_payload { // 0x4 bytes
    /* +0x00 */ int32_t arg_0;                  // [U] the argument, no reader
} S_entity_action_back_look_payload;
```

### 1az. `S_entity_run_closer_to_payload` — the arguments of script command `0x1019` ACTION_RUNCLOSERTO

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_run_closer_to_payload { // 0xc bytes
    /* +0x00 */ int32_t actor_reg;              // [M] actor register index
    /* +0x04 */ float target_dist;              // [M] distance to reach
    /* +0x08 */ float tolerance_dist;           // [M] tolerance around that distance
} S_entity_run_closer_to_payload;
```

### 1ba. `S_entity_blind_payload` — the arguments of script command `0x101a` VIDIM

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_blind_payload {  // 0x4 bytes
    /* +0x00 */ uint32_t on;                    // [H] 1 = blind, 0 = sees again; any other value does nothing
} S_entity_blind_payload;
```

### 1bb. `S_entity_move_to_frame_payload` — the arguments of script command `0x101c` MOVE_TO_FRAME

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_move_to_frame_payload { // 0xc bytes
    /* +0x00 */ int32_t frame_reg;              // [M] frame register index
    /* +0x04 */ uint32_t flags;                 // [H] flag word of the walk; bit 2 is always added
    /* +0x08 */ float arg_8;                    // [M] the last argument, the goal radius of the walk
} S_entity_move_to_frame_payload;
```

### 1bc. `S_entity_get_state_payload` — the arguments of script command `0x101d` GETSTATE

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_get_state_payload { // 0x4 bytes
    /* +0x00 */ int32_t float_reg;              // [M] float register index
} S_entity_get_state_payload;
```

### 1bd. `S_entity_box_take_payload` — the arguments of script command `0x101f` BOX_TAKE

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_box_take_payload { // 0x4 bytes
    /* +0x00 */ int32_t box_group;              // [M] box group id
} S_entity_box_take_payload;
```

### 1be. `S_entity_use_detector_payload` — the arguments of script command `0x1024` USE_DETECTOR

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_use_detector_payload { // 0x4 bytes
    /* +0x00 */ int32_t actor_reg;              // [M] actor register index
} S_entity_use_detector_payload;
```

### 1bf. `S_entity_lock_state_payload` — the arguments of script command `0x1026` LOCKSTATE

`entity_script_decode_params` allocates it, 0x10 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_lock_state_payload { // 0x10 bytes
    /* +0x00 */ uint32_t state;                 // [M] state index
    /* +0x04 */ uint32_t substate;              // [M] substate index
    /* +0x08 */ E_script_lock_mode mode;        // [H] what to do with the lock (§2dg)
    /* +0x0c */ float time;                     // [M] time argument
} S_entity_lock_state_payload;
```

### 1bg. `S_entity_turn_back_payload` — the arguments of script command `0x1027` TURNBACK

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_turn_back_payload { // 0x4 bytes
    /* +0x00 */ int32_t actor_reg;              // [M] actor register index
} S_entity_turn_back_payload;
```

### 1bh. `S_entity_group_new_payload` — the arguments of script command `0x102a` GROUP_NEW

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_group_new_payload { // 0x4 bytes
    /* +0x00 */ int32_t float_reg;              // [M] float register index
} S_entity_group_new_payload;
```

### 1bi. `S_entity_group_del_payload` — the arguments of script command `0x102c` GROUP_DEL

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_group_del_payload { // 0x8 bytes
    /* +0x00 */ int32_t float_reg;              // [M] float register index
    /* +0x04 */ int32_t actor_reg;              // [M] actor register index
} S_entity_group_del_payload;
```

### 1bj. `S_entity_block_checkpoint_payload` — the arguments of script command `0x1030` BLOCK_CHECKPOINT

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_block_checkpoint_payload { // 0x4 bytes
    /* +0x00 */ int32_t node_id;                // [M] web node id
} S_entity_block_checkpoint_payload;
```

### 1bk. `S_entity_shut_up_payload` — the arguments of script command `0x1031` SHUT_UP

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_shut_up_payload { // 0x4 bytes
    /* +0x00 */ uint32_t on;                    // [M] 1 = on, 0 = off
} S_entity_shut_up_payload;
```

### 1bl. `S_entity_watch_payload` — the arguments of script command `0x1035` WATCH

`entity_script_decode_params` allocates it, 0x14 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_watch_payload {  // 0x14 bytes
    /* +0x00 */ int32_t actor_reg;              // [H] actor register of the watcher
    /* +0x04 */ int32_t target_reg;             // [H] actor register of the target, any kind of actor
    /* +0x08 */ int32_t float_reg;              // [H] float register that gets 1.0 or 0.0
    /* +0x0c */ float min_dot;                  // [H] smallest value that counts as looking; for a person the dot product is raised by the visible bones
    /* +0x10 */ float max_distance;             // [M] largest distance
} S_entity_watch_payload;
```

### 1bm. `S_entity_group_add_car_payload` — the arguments of script command `0x1036` GROUP_ADDCAR

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_group_add_car_payload { // 0xc bytes
    /* +0x00 */ int32_t float_reg;              // [M] float register index
    /* +0x04 */ int32_t actor_reg;              // [M] actor register index
    /* +0x08 */ uint32_t speed_percent;         // [M] speed argument times 100, 100 by default
} S_entity_group_add_car_payload;
```

### 1bn. `S_entity_group_attack_payload` — the arguments of script command `0x1037` GROUP_CHCIPNI_HAJZLE

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_group_attack_payload { // 0x8 bytes
    /* +0x00 */ int32_t float_reg;              // [M] float register index
    /* +0x04 */ int32_t actor_reg;              // [M] actor register index
} S_entity_group_attack_payload;
```

### 1bo. `S_look_around_payload` — the payload of action LOOK_AROUND

No factory makes this action (§6b); `entity_load_action_man` allocates the payload, 0x10 bytes, when it
loads a saved action.

```c
typedef struct S_look_around_payload {   // 0x10 bytes
    /* +0x00 */ uint32_t period_ms;             // [H] period of the look
    /* +0x04 */ uint32_t unk_04;                // [U] meaning unknown
    /* +0x08 */ uint32_t unk_08;                // [U] meaning unknown
    /* +0x0c */ ai_path *path;                  // [H] a route, 0 from the loader
} S_look_around_payload;
```

### 1bp. `S_search_payload` — the payload of action SEARCH

The action's factory allocates it, 0x34 bytes, and hangs it on the action's `inner` (§6a).

```c
typedef struct S_search_payload {        // 0x34 bytes
    /* +0x00 */ S_vector target_pos;            // [H] centre of the search
    /* +0x0c */ S_vector exact_pos;             // [H] goal of the direct route; the same position at the start
    /* +0x18 */ float range_sq;                 // [H] search radius, squared
    /* +0x1c */ uint32_t idle_until_ms;         // [H] end of the idle phase
    /* +0x20 */ uint32_t state;                 // [H] step of the action's own state machine
    /* +0x24 */ uint32_t route_filter;          // [H] route filter passed to the path planner
    /* +0x28 */ uint32_t since_side_look_ms;    // [H] milliseconds since the last side look
    /* +0x2c */ uint32_t since_back_look_ms;    // [H] milliseconds since the last back look
    /* +0x30 */ ai_path *path;                  // [H] the route, 0 = none
} S_search_payload;
```

### 1bq. `S_strafe_him_payload` — the payload of action STRAFE_HIM

The action's factory allocates it, 0xc bytes, and hangs it on the action's `inner` (§6a).

```c
typedef struct S_strafe_him_payload {    // 0xc bytes
    /* +0x00 */ uint32_t flags;                 // [H] flag word
    /* +0x04 */ uint32_t deadline_ms;           // [H] time at which the action gives up
    /* +0x08 */ C_human *target;                // [H] the human that steps aside
} S_strafe_him_payload;
```

### 1br. `S_strafe_beware_payload` — the payload of action STRAFE_BEWARE

The action's factory allocates it, 0x30 bytes, and hangs it on the action's `inner` (§6a).

```c
typedef struct S_strafe_beware_payload { // 0x30 bytes
    /* +0x00 */ ai_fire_area area;              // [H] the fire area to avoid
    /* +0x28 */ uint32_t flags;                 // [H] flag word
    /* +0x2c */ uint32_t deadline_ms;           // [H] time at which the action gives up
} S_strafe_beware_payload;
```

### 1bs. `U_move_to_car_flags` — a record two or more temporaries share

`entity_action_tick` clears the high word on its own and adds the frame time back through the whole dword.

```c
typedef union U_move_to_car_flags {     // 0x4 bytes
    /* +0x00 */ uint32_t all;                   // [H] the whole dword
    /* +0x00 */ S_flags_and_stuck_ms part;      // [H] the flag word and the stuck time
} U_move_to_car_flags;
```

### 1bt. `U_ai_action_payload` — a record two or more temporaries share

The compiler shares the ends of several arms of `entity_action_tick` and `entity_load_action_man`, so one
register holds a different payload per arm. `action->type` picks the member.

```c
typedef union U_ai_action_payload {     // 0x60 bytes
    /* +0x00 */ S_move_payload move;            // [H] `S_move_payload`
    /* +0x00 */ S_blocked_way_payload blocked_way; // [H] `S_blocked_way_payload`
    /* +0x00 */ S_side_look_payload side_look;  // [H] `S_side_look_payload`
    /* +0x00 */ S_back_look_payload back_look;  // [H] `S_back_look_payload`
    /* +0x00 */ S_unlink_payload unlink;        // [H] `S_unlink_payload`
    /* +0x00 */ S_freeze_payload freeze;        // [H] `S_freeze_payload`
    /* +0x00 */ S_jump_payload jump;            // [H] `S_jump_payload`
    /* +0x00 */ S_look_around_payload look_around; // [H] `S_look_around_payload`
    /* +0x00 */ S_strafe_payload strafe;        // [H] `S_strafe_payload`
    /* +0x00 */ S_search_payload search;        // [H] `S_search_payload`
    /* +0x00 */ S_strafe_beware_payload strafe_beware; // [H] `S_strafe_beware_payload`
    /* +0x00 */ S_fire_payload fire;            // [H] `S_fire_payload`
    /* +0x00 */ S_strafe_him_payload strafe_him; // [H] `S_strafe_him_payload`
    /* +0x00 */ S_step_away_payload step_away;  // [H] `S_step_away_payload`
    /* +0x00 */ S_follow_in_rail_payload follow_in_rail; // [H] `S_follow_in_rail_payload`
    /* +0x00 */ S_corner_look_payload corner_look; // [H] `S_corner_look_payload`
    /* +0x00 */ S_corner_cover_fire_payload corner_cover_fire; // [H] `S_corner_cover_fire_payload`
    /* +0x00 */ S_corner_fire_payload corner_fire; // [H] `S_corner_fire_payload`
    /* +0x00 */ S_corner_take_pos_payload corner_take_pos; // [H] `S_corner_take_pos_payload`
    /* +0x00 */ S_normal_fight_payload normal_fight; // [H] `S_normal_fight_payload`
    /* +0x00 */ S_police_action_payload police_action; // [H] `S_police_action_payload`
    /* +0x00 */ S_move_to_car_payload move_to_car; // [H] `S_move_to_car_payload`
    /* +0x00 */ S_kick_driver_payload kick_driver; // [H] `S_kick_driver_payload`
    /* +0x00 */ S_follow_payload follow; // [H] `S_follow_payload`
    /* +0x00 */ S_turn_to_payload turn_to; // [H] `S_turn_to_payload`
    /* +0x00 */ S_aim_pose_payload aim_pose; // [H] `S_aim_pose_payload`
    /* +0x00 */ S_open_door_payload open_door; // [H] `S_open_door_payload`
    /* +0x00 */ S_run_closer_to_payload run_closer_to; // [H] `S_run_closer_to_payload`
} U_ai_action_payload;
```

### 1bu. `U_segment_or_guid` — a record two or more temporaries share

`entity_save_action_man` keeps the segment of its corner search in this stack slot and, in other cases, a `net_guid`.

```c
typedef union U_segment_or_guid {       // 0x04 bytes
    /* +0x00 */ check_seg *segment;             // [H] the segment being searched
    /* +0x00 */ uint32_t guid;                  // [H] the net_guid of the payload's actor
} U_segment_or_guid;
```

### 1bv. `S_hostile_coverage_payload` — the payload of action type `0x24`

`ai_action_new_hostile_coverage` allocates it, 0x84 bytes, and hangs it on the action's `inner` (§6a).

```c
typedef struct S_hostile_coverage_payload { // 0x84 bytes
    /* +0x00 */ ai_space_coverage coverage;    // [H] the scores and biases of the eight directions
    /* +0x5c */ S_vector look_dir;             // [H] the direction looked at
    /* +0x68 */ uint32_t next_look_ms;         // [H] time of the next look change
    /* +0x6c */ uint32_t look_period_ms;       // [H] base time between two look changes, plus a random part
    /* +0x70 */ uint32_t look_dir_index;       // [H] index of the chosen direction, 0x29a = none
    /* +0x74 */ uint32_t state;                // [H] 0 pick, 1 and 2 pose the head, 3 turn, 4 watch
    /* +0x78 */ float look_dot;                // [H] dot of the neck's forward axis and look_dir
    /* +0x7c */ C_entity *entity;              // [H] the entity that runs the action
    /* +0x80 */ std::vector<C_actor *> *targets; // [H] the hostiles, 0 = no list; owned by the action
} S_hostile_coverage_payload;
```

### 1bw. `S_car_jump_payload` — the payload of action type `0x25`

`ai_action_new_car_jump` allocates it, 0x10 bytes, and hangs it on the action's `inner` (§6a).

```c
typedef struct S_car_jump_payload {     // 0x10 bytes
    /* +0x00 */ uint32_t flags;                // [H] bit 0: keep running and look for a car once per second
    /* +0x04 */ uint32_t last_check_ms;        // [H] time of the last look for a car
    /* +0x08 */ uint32_t unread_08;            // [U] never written, never read
    /* +0x0c */ uint32_t unread_0c;            // [U] never written, never read
} S_car_jump_payload;
```

### 1bx. `ai_substate_lock` — one row of the substate-lock table at `+0x10b8`

```c
typedef struct ai_substate_lock {       // 0xc bytes
    /* +0x00 */ uint32_t state;                // [H] the AI state the row locks
    /* +0x04 */ uint32_t substate;             // [H] the substate to force in that state
    /* +0x08 */ float force_range;             // [H] the float argument for entity_force_ai
} ai_substate_lock;
```

### 1by. `S_entity_look_to_payload` — the arguments of script command `0x1003` LOOKTO

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_look_to_payload {// 0xc bytes
    /* +0x00 */ S_vector target;                // [H] the world position of the web node, looked up when the line is compiled
} S_entity_look_to_payload;
```

### 1bz. `S_entity_talk_payload` — the arguments of script command `0x1006` TALK

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_talk_payload {  // 0xc bytes
    /* +0x00 */ int32_t speaker_reg;            // [H] actor register index of the speaker, -1 = this NPC
    /* +0x04 */ int32_t string_id;              // [H] text database id of the line
    /* +0x08 */ int32_t playback_options;       // [M] the third argument, 0 by default
} S_entity_talk_payload;
```

### 1ca. `S_entity_compare_owner_payload` — the arguments of script command `0x1009` COMPAREOWNERWITH

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_compare_owner_payload {// 0xc bytes
    /* +0x00 */ int32_t actor_reg;              // [H] actor register index compared with this NPC's vehicle
    /* +0x04 */ int32_t same_label;             // [H] label number when they are the same
    /* +0x08 */ int32_t other_label;            // [H] label number when they differ
} S_entity_compare_owner_payload;
```

### 1cb. `S_entity_move_to_car_payload` — the arguments of script command `0x100b` MOVE_TO_CAR

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_move_to_car_payload {// 0xc bytes
    /* +0x00 */ int32_t actor_reg;              // [H] actor register index of the car
    /* +0x04 */ int32_t seat_idx;               // [H] seat index
    /* +0x08 */ uint32_t run;                   // [H] 1 = run
} S_entity_move_to_car_payload;
```

### 1cc. `S_entity_text_payload` — the arguments of script command `0x1010` TEXT

`entity_script_decode_params` allocates it, 0x20 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_text_payload {  // 0x20 bytes
    /* +0x00 */ char text[32];                  // [H] the message, copied without a length check
} S_entity_text_payload;
```

### 1cd. `S_entity_action_fire_payload` — the arguments of script command `0x1014` ACTION_FIRE

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_action_fire_payload {// 0x8 bytes
    /* +0x00 */ int32_t actor_reg;              // [H] actor register index of the target
    /* +0x04 */ float range;                    // [M] distance to fire from; -1.0 without the argument
} S_entity_action_fire_payload;
```

### 1ce. `S_entity_use_railway_payload` — the arguments of script command `0x1015` USE_RAILWAY

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_use_railway_payload {// 0x4 bytes
    /* +0x00 */ float radius_sq;                // [H] the argument squared
} S_entity_use_railway_payload;
```

### 1cf. `S_entity_box_goto_payload` — the arguments of script command `0x101e` BOX_GOTO

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_box_goto_payload {// 0x8 bytes
    /* +0x00 */ int32_t box_group;              // [H] box group id
    /* +0x04 */ float goal_radius;              // [M] the move ends inside it; 2.0 without the argument
} S_entity_box_goto_payload;
```

### 1cg. `S_entity_step_away_payload` — the arguments of script command `0x1021` ACTION_STEPAWAY

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_step_away_payload {// 0x4 bytes
    /* +0x00 */ int32_t actor_reg;              // [H] actor register index of the actor to step away from
} S_entity_step_away_payload;
```

### 1ch. `S_entity_action_strafe_payload` — the arguments of script command `0x1022` ACTION_STRAFE

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_action_strafe_payload {// 0x8 bytes
    /* +0x00 */ uint32_t flags;                 // [H] 1 DISTANCE, 2 RUN, 4 CROUCH, 8 LEFT, 0x10 RIGHT, 0x80 TESTCOL, 0x100 STANDUP
    /* +0x04 */ float limit;                    // [H] the first argument, used twice: cut to a whole number as the duration in ms, as a float as the radius
} S_entity_action_strafe_payload;
```

### 1ci. `S_entity_action_jump_payload` — the arguments of script command `0x1023` ACTION_JUMP

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_action_jump_payload {// 0x4 bytes
    /* +0x00 */ uint32_t flags;                 // [H] 1 LEFT, 2 RIGHT, 4 FRONT, 8 TESTCOL, 0x10 STANDUP
} S_entity_action_jump_payload;
```

### 1cj. `S_entity_kick_driver_payload` — the arguments of script command `0x1029` KICKDRIVER

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_kick_driver_payload {// 0x4 bytes
    /* +0x00 */ int32_t actor_reg;              // [H] actor register index of the driver
} S_entity_kick_driver_payload;
```

### 1ck. `S_entity_group_add_payload` — the arguments of script command `0x102b` GROUP_ADD

`entity_script_decode_params` allocates it, 0xc bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_group_add_payload {// 0xc bytes
    /* +0x00 */ int32_t float_reg;              // [H] float register that holds the group id
    /* +0x04 */ int32_t actor_reg;              // [H] actor register index of the new member
    /* +0x08 */ E_ai_group_role role;           // [H] RECEIVE or CAST, else a full member (`structs/ai_group.md`)
} S_entity_group_add_payload;
```

### 1cl. `S_entity_naserse_payload` — the arguments of script command `0x102e` NASERSE

`entity_script_decode_params` allocates it, 0x8 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_naserse_payload {// 0x8 bytes
    /* +0x00 */ int32_t actor_reg;              // [H] actor register index of the culprit
    /* +0x04 */ float strength;                 // [M] 50.0 without the argument
} S_entity_naserse_payload;
```

### 1cm. `S_entity_podvadim_payload` — the arguments of script command `0x1034` PODVADIM_JAK

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_podvadim_payload {// 0x4 bytes
    /* +0x00 */ uint32_t on;                    // [H] 1 for the first keyword, 0 for the second; unwritten for any other word
} S_entity_podvadim_payload;
```

### 1cn. `S_entity_phone_call_payload` — the arguments of script command `0x1039` ACTION_PHONECALL

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_phone_call_payload {// 0x4 bytes
    /* +0x00 */ uint32_t telephone_index;       // [H] index in the game's telephone list
} S_entity_phone_call_payload;
```

### 1co. `S_entity_na_prdeli_vaute_payload` — the arguments of script command `0x103a` NAPRDELIVAUTE

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_na_prdeli_vaute_payload {// 0x4 bytes
    /* +0x00 */ uint32_t on;                    // [H] 1 yes, 0 no
} S_entity_na_prdeli_vaute_payload;
```

### 1cp. `S_entity_follow_player_payload` — the arguments of script command `0x103b` FOLLOWPLAYER

`entity_script_decode_params` allocates it, 0x4 bytes, into the instruction's `payload` (§4);
`entity_process_command` runs the command from it.

```c
typedef struct S_entity_follow_player_payload {// 0x4 bytes
    /* +0x00 */ uint32_t on;                    // [H] 1 yes, 0 no
} S_entity_follow_player_payload;
```

### 1cq. `U_entity_script_payload` — a record two or more temporaries share

`entity_script_decode_params` keeps the new payload of most commands in one pointer, because all arms share the error exit.

```c
typedef union U_entity_script_payload { // 0x14 bytes
    /* +0x00 */ int32_t words[5];               // [H] the plain words, for code that several commands share
    /* +0x00 */ S_entity_talk_payload talk;     // [H] command `0x1006`
    /* +0x00 */ S_entity_use_car_payload use_car;// [H] command `0x1008`
    /* +0x00 */ S_entity_move_to_car_payload move_to_car;// [H] command `0x100b`
    /* +0x00 */ S_entity_car_move_to_payload car_move_to;// [H] command `0x100e`
    /* +0x00 */ S_entity_action_move_payload action_move;// [H] command `0x1011`
    /* +0x00 */ S_entity_action_follow_payload follow;// [H] command `0x1012`
    /* +0x00 */ S_entity_enter_door_payload enter_door;// [H] command `0x1013`
    /* +0x00 */ S_entity_action_fire_payload fire;// [H] command `0x1014`
    /* +0x00 */ S_entity_use_railway_payload use_railway;// [H] command `0x1015`
    /* +0x00 */ S_entity_action_runaway_payload runaway;// [H] command `0x1016`
    /* +0x00 */ S_entity_run_closer_to_payload run_closer_to;// [H] command `0x1019`
    /* +0x00 */ S_entity_blind_payload blind;   // [H] command `0x101a`
    /* +0x00 */ S_entity_box_goto_payload box_goto;// [H] command `0x101e`
    /* +0x00 */ S_entity_box_take_payload box_take;// [H] command `0x101f`
    /* +0x00 */ S_entity_action_strafe_payload strafe;// [H] command `0x1022`
    /* +0x00 */ S_entity_kick_driver_payload kick_driver;// [H] command `0x1029`
    /* +0x00 */ S_entity_group_add_payload group_add;// [H] command `0x102b`
    /* +0x00 */ S_entity_naserse_payload naserse;// [H] command `0x102e`
    /* +0x00 */ S_entity_shut_up_payload shut_up;// [H] command `0x1031`
    /* +0x00 */ S_entity_podvadim_payload podvadim;// [H] command `0x1034`
    /* +0x00 */ S_entity_watch_payload watch;   // [H] command `0x1035`
    /* +0x00 */ S_entity_group_add_car_payload group_add_car;// [H] command `0x1036`
    /* +0x00 */ S_entity_na_prdeli_vaute_payload na_prdeli_vaute;// [H] command `0x103a`
    /* +0x00 */ S_entity_follow_player_payload follow_player;// [H] command `0x103b`
} U_entity_script_payload;
```

### 1cr. `S_text_guard` — the heap copy a script line is split in

`entity_script_decode_params` frees `text` on every way out, also when an exception unwinds.

```c
typedef struct S_text_guard {           // 0x8 bytes
    /* +0x00 */ void *unused;                   // [M] always NULL
    /* +0x04 */ char *text;                     // [H] the copy of the argument text
} S_text_guard;
```

### 1cs. `U_script_decode_slot` — a record two or more temporaries share

`entity_script_decode_params` holds the guard of the text copy in this stack slot and, for LOOKTO, the position of the web node.

```c
typedef union U_script_decode_slot {    // 0xc bytes
    /* +0x00 */ S_vector node_pos;              // [H] the position of the web node
    /* +0x00 */ S_text_guard guard;             // [H] the guard of the text copy
} U_script_decode_slot;
```

### 1ct. `U_script_slot_wide` — a record two or more temporaries share

`entity_process_command` keeps a different value per script command in this stack slot; an unsigned word is widened to 64 bits before it becomes a float.

```c
typedef union U_script_slot_wide {      // 0x8 bytes
    /* +0x00 */ uint32_t word;                  // [H] a plain word: a counter, a hit mask, a flag
    /* +0x00 */ float value;                    // [H] a range, a scale or a squared distance
    /* +0x00 */ C_actor *actor;                 // [H] the actor of the command
    /* +0x00 */ ai_action *action;              // [H] the idle or modifier queued with the main action
    /* +0x00 */ uint64_t wide;                  // [H] the word with a zero upper half, for the conversion to float
    /* +0x00 */ double number;                  // [H] ACTION_BACKLOOK's unused length
    /* +0x00 */ uint32_t words[2];              // [H] the two halves of `wide`
    /* +0x00 */ I3D_scene_vtbl *methods;        // [H] the scene's vtable around a mesh test
} U_script_slot_wide;
```

### 1cu. `U_script_slot` — a record two or more temporaries share

Three more stack slots of `entity_process_command` that hold another value per script command.

```c
typedef union U_script_slot {           // 0x4 bytes
    /* +0x00 */ uint32_t word;                  // [H] a plain word: an index, an id, a state
    /* +0x00 */ float value;                    // [H] a length or a direction component
    /* +0x00 */ void *memory;                   // [H] a fresh allocation
    /* +0x00 */ C_human *human;                 // [H] the watcher or the watched person of WATCH
    /* +0x00 */ S_entity_use_railway_payload *railway; // [H] the arguments of USE_RAILWAY
    /* +0x00 */ GM_Menu *panel;                 // [H] the notice panel of TEXT and BLUESCREEN
    /* +0x00 */ I3D_scene_vtbl *methods;        // [H] the scene's vtable around a mesh test
} U_script_slot;
```

### 1cv. `U_script_vector_slot` — a record two or more temporaries share

Two vectors of two commands of `entity_process_command` in one stack slot.

```c
typedef union U_script_vector_slot {    // 0x10 bytes
    /* +0x00 */ std::vector<C_actor *> officers; // [H] ARREST_PLAYER: the one officer handed to the police board
    /* +0x00 */ std::vector<tDynamicCollObject *> line_hits; // [H] WATCH: the dynamic objects on the line
} U_script_vector_slot;
```

### 1cw. `U_entity_ai_slot` — a record two or more temporaries share

`entity_ai` shares this stack slot between its head direction and the values of single states.

```c
typedef union U_entity_ai_slot {        // 0xc bytes
    /* +0x00 */ S_vector dir;                   // [H] the forward direction of the head; the way to the car seat
    /* +0x00 */ uint32_t word;                  // [H] a saved seat number
    /* +0x00 */ uint64_t wide;                  // [H] the frame time or the rest of the anger ramp, for the conversion to float
    /* +0x00 */ uint32_t words[2];              // [H] the two halves of `wide`
    /* +0x00 */ ai_action_manager *actions;     // [H] the NPC's own action queues
    /* +0x00 */ S_kick_driver_payload *kick_driver; // [H] the payload of the running kick-driver job
} U_entity_ai_slot;
```

### 1cx. `U_entity_ai_frame_time` — a record two or more temporaries share

The argument of `entity_ai`. The body reuses its slot after it has copied the frame time.

```c
typedef union U_entity_ai_frame_time {  // 0x4 bytes
    /* +0x00 */ uint32_t ms;                    // [H] the frame time; later a party member index or a seat number
    /* +0x00 */ float range;                    // [H] the range of the job to queue
    /* +0x00 */ bool is_odd;                    // [H] the seat number is odd
    /* +0x00 */ ai_police_action *squad;        // [H] the squad of substate 9
} U_entity_ai_frame_time;
```

## 2. Field evidence

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0xa9c | **`C_program` sub-object** | H | `entity_game_init` (the `C_program` init), `entity_duplicate_from` (`program_duplicate_from`) | `entity_death` (calls its vtable through `*(this+0xa9c)`), `entity_script_is_fake` (`program+0x10`/`+0x14`), `entity_get_program` (returns `program+0xc`), `program_process_command` (the program of an actor of kind 0x1b) | the embedded script VM (§4); `entity_process_command` recovers the entity from it as `lea ecx,[ebp-0xa9c]` |
| +0xafc | ai_priority | H | `program_ctor`, `program_init`, `program_set_ai_priority`, `entity_script_is_fake` (clears) | `entity_force_ai`, `entity_script_switch` | = `program+0x60` (`structs/program.md` §1); the script's `setaipriority xx` stores `(100 - xx) * 0.01`, so a high xx gives a low value. `entity_force_ai` bails when ≥ 0.75; `entity_script_switch` compares it with `ai_demand` `+0xf58` |
| +0xb04 | **`ai_vis_logs` sub-object** | H | `ai_vis_logs_init`, `ai_vis_logs_tick`, `entity_load_vis_logs` | `entity_ai`, `entity_save_vis_logs`, `entity_can_safe_shoot` | the OBJECT BASE (`lea ecx,[esi+0xb04]` at all 19 `entity_ai` callsites); its eight seen-actor slots and the savegame block are `structs/ai_vis_logs.md`. Address accessor `entity_get_ai_vis_logs` (`0x00425b70`) |
| +0xbb4 | sensors | H | `ai_sensors_new_sound_contact`, `entity_load_sensors` | `sound_arena_update_entity_sound_contacts`, `entity_save_sensors`, `police_action_tick`, `police_board_update_sighting`, `ai_action_new_hostile_coverage` (address) | the `ai_sensors` sub-object, the OBJECT BASE (`lea ecx,[ebp+0xbb4]`). The three-sense contact system: `structs/ai_sensors.md`. Address accessor `entity_get_ai_sensors` (`0x00425b80`) |
| +0xbc0 | (serialized start of `sensors`) | H | `entity_load_sensors` | `entity_save_sensors`, `police_action_tick`, `police_board_update_sighting` | = `ai_sensors + 0xc` = `visual[0].actor`, where serialization begins — **not** the object base. Serialized size = constant 0x3a0 |
| +0xc74 | **heard_events[]** (= `ai_sensors + 0xc0`) | H | `ai_sensors_new_sound_contact` (`0x0040faf0`), driven by `sound_arena_update_entity_sound_contacts`; killed by `ai_sensors_cancel_sound_contact` | `entity_has_heard_gunfire` | ring of sound CONTACTS, stride 0x20: `entry[0]` = timestamp, `entry[1]` = type, **type 2 = GUNFIRE**; `entity_has_heard_gunfire` looks for a type-2 entry still inside its deadline (`t + window > now`). Audibility is gated by the NPC's hearing stat (`intensity > 1.05 − entity_get_hearing_sensitivity()`), not a constant radius. Cancelling ZEROES the type field at `+0xc78`, which is what makes the type-2 scan miss it. Full chain: `structs/ai_sensors.md` §5 |
| +0xe88 | ai_logs | H | `ai_logs_tick`, `entity_ctor`, `entity_load_logs` (through the insert) | `entity_ai`, `entity_save_logs`, `entity_get_logs_size`, `entity_beware_cross_fire`, `ai_logs_get_max_*`, `ai_logs_get_log_for_actor`, `police_action_tick`, `police_board_update_sighting`, `ai_action_new_hostile_coverage` (address) | the `ai_logs` sub-object, the OBJECT BASE (`lea ecx,[esi+0xe88]` at all 19 `entity_ai` callsites); `+0xeac` is its internal list (`ai_logs + 0x24`). Address accessor `entity_get_ai_logs` (`0x00425b90`) |
| +0xeac | (the list of `ai_logs`) | H | `entity_ctor`, `entity_load_logs` (through the insert) | `entity_save_logs`, `entity_get_logs_size`, `entity_beware_cross_fire`, `ai_logs_get_max_*`, `ai_logs_get_log_for_actor`, `police_action_tick`, `police_board_update_sighting` | the AI logs the AI scores targets from. Serialized size is VARIABLE (a list) |
| +0xebc | **`ai_character` sub-object** | H | `ai_character_init`; serialized by `entity_save_character` | all `ai_character_get_*`, `entity_get_sight_range`, `entity_get_hearing_sensitivity`; restored by `entity_load_character` | the OBJECT BASE (`add ecx,0xebc`), size 0x28. The NPC personality/stat block: `structs/ai_character.md`. Its serialized part `+0xebc..+0xec8` is the nine stat deltas. Serialized size = constant 0x24: `ai_character_init` zeroes exactly nine dwords (`+0x00..+0x20`) and stores the cfg backpointer at `+0x24`, which is a live pointer and is deliberately not saved |
| +0xee4 | script_look_target | H | `entity_game_init` (the normalised frame row `+0x70..+0x78`), `entity_load_state`, `entity_process_command` (`LOOKTO`: the web node's position; `LOOK`: the actor's frame position `+0x40..+0x48`, +1.5 in Y for kinds 2, 3, `0x1b`; `ENTER_DOOR` steps 0 and 2: the door's frame position) | `entity_script_tick` (passed to `human_look_to`), `entity_save_state` | the script's head-turn target, an `S_vector`: `entity_save_state` and `entity_load_state` copy it as one 12-byte block. Each command writer sets `entity_flags` bit `0x8` and clears `0x10`. Reached as `program+0x448` |
| +0xef0 | script_move_target | H | `entity_game_init` (0), `entity_process_command` (`USE_RAILWAY`: the outer entry from `railway_get_outer_entry_near`, at step 1 the own frame's `+0x80..+0x88`; `EXIT_RAILWAY`: the inner entry from `railway_get_inner_entry_near`) | `entity_script_tick` (the route destination of `ai_wayfind_plan_shortest_route`), `entity_process_command` (`USE_RAILWAY`, `EXIT_RAILWAY`: the squared-distance tests 0.25, 1.0, 0.04) | the script's move target point, an `S_vector`: `entity_script_tick` passes its address to `ai_wayfind_plan_shortest_route` as the route destination, and the savegame pair copies it as one 12-byte block. Reached as `program+0x454` |
| +0xefc | railway_exit_dir | H | `entity_game_init` (0), `entity_load_state`, `entity_process_command` (`EXIT_RAILWAY`: the second out-argument of `railway_get_inner_entry_near`, the entry's normalised XZ direction) | `entity_save_state` | an `S_vector`, copied as one 12-byte block by `entity_save_state` and `entity_load_state`. No reader but the savegame: searched over the class's methods, every access of the program band in `entity_process_command` (`program+0x460`) and the whole of `entity_action_tick` |
| +0xf08 | entity_flags | H | `entity_game_init`, `entity_script_tick`, `entity_script_switch`, `entity_force_script`, `entity_suspend_ai_and_hide`, `entity_resume_ai_and_show`; as `program+0x46c`: `entity_script_callback`, `entity_process_command` | `entity_ai`, `entity_action_tick`, `entity_script_tick`, `entity_script_switch`, `entity_force_ai`, `entity_force_script`, `entity_switch_ai_state`, `ai_sensors_get_smelled_target_info`, `entity_resume_ai_and_show`, `entity_process_command` | §2b |
| +0xf0c | script_cmd_step | H | `entity_game_init`, `entity_force_script` (0), `entity_process_command` | `entity_process_command` | the running command's progress word: 1 once a command has queued its action or dispatched its pursuit event, 0 when it ends; the step counter of `ENTER_DOOR` (0..4), `USE_RAILWAY` (0..5), `EXIT_RAILWAY` (1..3). `TALK` stores the speech channel here and `WAIT` passes it to `game_human_talk_del`. Reached as `program+0x470` |
| +0xf10 | script_move_mode | H | `entity_game_init`, `entity_script_tick` (0 when done), `entity_process_command` (`STOP` 0, `FINDCORNER` 1, `ENTER_DOOR` 1 with its route and 0 at the door, `USE_RAILWAY` 1 and 0 on arrival) | `entity_script_tick` | 0 = turn the head to `script_look_target`, 1 = follow `script_route`. Reached as `program+0x474` |
| +0xf14 | script_replan_ms | H | `entity_game_init`, `entity_script_tick` (now + 5500 after a failed route) | `entity_script_tick` | no new route is planned before this time, ms |
| +0xf18 | script_train | H | `entity_game_init`, `entity_load_state` (by frame name), `entity_process_command` (`USE_RAILWAY`: a kind-8 actor standing in a station within the parameter's squared range, 0 at its step 5; `EXIT_RAILWAY`: the vehicle link when its kind is 8 and it stands in a station, 0 at its step 3) | `entity_process_command` (`human_use_actor(+0xf18, 1)` in `USE_RAILWAY` step 0, `human_use_actor(+0xf18, 2)` in `EXIT_RAILWAY` step 2), `entity_save_state` | the train the script boards or leaves. Reached as `program+0x47c` |
| +0xf1c | **ANGER ramp** `{value, rate_per_ms, remaining_ms}` `+0xf1c` / `+0xf20` / `+0xf24` | H | `entity_game_init` (seeds 1.0 / 0 / 0), `entity_ai` (open-codes the advance on this slot), `ai_fight_modes_enact_active_mode` mode 5 (2.0, −0.0001 per ms, 10 000 ms) | the `ai_logs` target scorer, which multiplies its derived anger (`log+0x4c`) by `+0xf1c` | an embedded `ai_modifier` |
| +0xf28 | **FEAR ramp** `+0xf28` / `+0xf2c` / `+0xf30` | H | `entity_ai` via `ai_modifier_tick` | the scorer multiplies its derived fear (`log+0x50`) by `+0xf28` | an embedded `ai_modifier` |
| +0xf34 | **THREAT ramp** `+0xf34` / `+0xf38` / `+0xf3c` | H | `entity_ai` via `ai_modifier_tick`, `ai_vis_logs_tick` (2.0, −0.0001 per ms, 10 000 ms on a corpse it holds no log for) | the scorer scales its threat term by `+0xf34` | an embedded `ai_modifier`; `ai_modifier_tick` (`0x00425850`) is class-less, and these three slots are its only known users |
| +0xf40 | ai_state | H | `entity_force_ai` | `entity_force_script`, `entity_force_ai`, `entity_script_switch`, `entity_update`, `entity_process_command` (`GETSTATE`), `police_board_resume_npcs`, `police_board_suspend_npcs` | the AI state enum; value **4** is special-cased, and `entity_force_script` gates on `ai_state != 0 \|\| !force_if_idle`. `entity_update`: `== 3` keeps `fight_party_target`, `< 0x29a` gates the actor-invalidation loop. `GETSTATE` waits while the state is above 6, so its 666 / 10000 strip branches never run |
| +0xf44 | ai_substate | H | `entity_game_init`, `entity_reset`, `entity_reset_state`, `entity_force_ai` (its argument), `entity_force_script`, `entity_ai`, `entity_script_switch` (0 / 1), `entity_dispatch_event` (0, 4, 5, 8, 9) | `entity_ai`, `entity_script_switch`, `entity_force_ai`, `police_action_tick`, `police_action_dispatch_officer_commands` | the sub-state inside `ai_state`; in AI state 0, 1 means the AI phase holds the entity (`entity_script_switch`) |
| +0xf48 | flags | H | `entity_ai`, `entity_dispatch_event` (bit 3 on events `0x13`, `0xc`, cleared by `0x15`; bit `0x20` on event `0x1b`), `police_action_dispatch_officer_commands` (clears bit 3), `entity_beware_cross_fire` (bit `0x10`; clears `0x20`), `entity_force_ai` (the whole word, its fourth argument), `entity_game_init`, `entity_reset`, `entity_reset_state`, `entity_force_script` (0), `entity_death` (bit 3), `entity_action_tick` case `0x1f` (bit 3 when the clock is 10 s past `time_ms`: 70 s after creation, or 10 s after the target last came within the radius) | `police_manager_npc_list_tick` (bit 3), `entity_beware_cross_fire` (bit `0x20`), `entity_action_tick` cases `0x1e` (bit `0x10`: close-engage) and `0x1f` (bit 3), `entity_death` (bit 3) | flag word. Bit `0x10`: in a shooter's line of fire (§1a). Bit `0x20`: `entity_can_safe_shoot` sends event `0x1b` to a friendly in its line of fire |
| +0xf4c | human_type_group | H | `entity_game_init` (from `human_type` `+0x5fc`), `entity_load_state` | `entity_force_script`, `entity_force_ai`, `entity_switch_ai_state`, `entity_action_tick`, `entity_hit`, `entity_dispatch_event`, `ai_logs_event`, `ai_fight_manager_join_party` / `_leave_party`, `ai_fight_followship_take_car`, `police_board_suspend_npcs` / `_resume_npcs`; getter `entity_get_human_type_group` (`0x00425b60`) | an `E_human_type_group` (§2c), set once: `human_type` `0x2`→0, `0x4`→2, `0x8`→3, `0x10`→4, `0x20`→5, `0x40`→6, any other bit→1. Parties accept only members of one group; `ai_logs_event` switches on it for owner and target; `police_board_suspend_npcs` skips group 2. Tested `== 1` as the arrest-sound gate. Who is in each group: §2c |
| +0xf50 | ai_flags | H | `entity_game_init` / `entity_reset` / `entity_reset_state` (= 1), `entity_set_ai_state_resettable` (bit 0, script `HUMAN_RETURNFROMPANIC`), `entity_set_state_switcher_suspended` (bit 1); `VIDIM`, `SETSTATE`, `ARREST_PLAYER` (§5) | `entity_force_script` (bit 0), `entity_switch_ai_state` (bit 1) | only bits 0 and 1 exist. Bit 0: a group-1 entity in AI state 4 refuses `entity_force_script`. Bit 1: `entity_switch_ai_state` early-returns, freezing the AI state and the target slots `+0x127c` / `+0x1280` |
| +0xf54 | police_session_id | H | `entity_game_init`, `entity_ai` (= the squad's `+0x30`), `entity_spawn_police_response` | `entity_hit`, `entity_ai`, `entity_action_tick` (cases 6, `0x1c`, `0x1d`, `0x1e`, `0x21`) | the police squad session; with `human_type_group` 2, `entity_action_tick` finds the board group by it (`police_board_find_group_by_session_id`) |
| +0xf58 | ai_demand | H | `entity_force_ai` (1.0 on every call), `entity_actions_tick` (0 when the job queue is empty), `entity_game_init`, `entity_reset`, `entity_reset_state`, `entity_force_script` (0) | `entity_script_switch` | the AI phase's claim against `ai_priority`: in AI state 0, `ai_priority < ai_demand` hands the entity to the AI (only `0x1c000` of `entity_flags` kept, `program_leave_compact_block`, `ai_substate` 1); with `ai_substate` 1, `ai_demand < ai_priority` hands it back (`ai_substate` 0, `entity_flags \|= 0x400`) |
| +0xf5c | force_range | H | `entity_force_ai` (its fifth argument), the init functions (0) | `entity_ai` | the forced action's range: the `ai_action_new_search` radius (100.0 when ≤ 0), the `ai_action_new_crouch_fight` distance (5.0 or 6.0 when ≤ 0), the `ai_action_new_runaway_dist` distance |
| +0xf60 | cross_fire_next_ms | H | `entity_game_init` (0), `entity_beware_cross_fire` (now + 500) | `entity_beware_cross_fire` | the time of the next cross-fire check, ms |
| +0xf64 | **`ai_fight_modes` sub-object** | H | `ai_fight_modes_set_enemy`, `ai_fight_modes_reset`, `ai_fight_modes_apply_hit` | `ai_fight_modes_get_hit_stat`, `ai_fight_modes_consume_finish_request`, `entity_get_ai_fight_modes` (address accessor, `0x00425ba0`) | the OBJECT BASE, byte-proven two independent ways: `lea ecx,[esi+0xf64]` at four `set_enemy` / `reset` callsites, and `mov ecx,[edi+0x30]` + `add ecx,0xf64` at the `apply_hit` callsite inside `ai_logs_event` (`edi+0x30` is the `ai_logs` owner backpointer, i.e. this). The 6-slot combat-mode scorer (stride 0x34): `structs/ai_fight_modes.md` |
| +0x10b4 | lock_vec_alloc | H | `entity_ctor` (the byte) | - | the substate-lock vector's allocator byte; `entity_lock_substate` and `entity_load_state` take the vector's address here |
| +0x10b8 | lock_vec_begin — the **substate-lock vector** | H | `entity_lock_substate`, `entity_unlock_substate` | `entity_has_locked_substate`, `entity_get_state_size`, `entity_save_state`, `entity_load_state` | `std::vector<ai_substate_lock>`, stride 0xc, rows of §1bx. `entity_get_state_size` sums `nlocks * 0xc` into the savegame "State" block, which confirms the member independently |
| +0x10bc | lock_vec_end | H | `entity_lock_substate`, `entity_unlock_substate` | `entity_has_locked_substate`, `entity_get_state_size`, `entity_save_state`, `entity_load_state` | the end pointer of the vector at `+0x10b8` |
| +0x10c0 | lock_vec_cap | H | `entity_ctor`, `entity_dtor`, `entity_lock_substate`, `entity_load_state` (on growth) | `entity_lock_substate` | the capacity pointer of the vector at `+0x10b8`; `entity_lock_substate` reaches it as `[esi+0xc]` after `lea esi,[ecx+0x10b4]` |
| +0x10c4 | **locked_state** | H | `entity_lock_substate` (when its trailing bool is set) | `entity_has_locked_state` | **0x29a (= 666) = NO LOCK**, the project-wide "none" sentinel, in both int and float form (`ai_vis_logs_init` uses 0x44268000 = 666.0f). Generic substate locking, not pursuit-specific |
| +0x10c8 | lock_aux | H | `entity_lock_substate` (the `aux` param), `entity_game_init`, `BRAINWASH` | the savegame pair only | write-only: no game logic reads it |
| +0x10cc | `ai_talkman` sub-object | H | `ai_talkman_init` (from `entity_game_init`, owner = the entity), `ai_talkman_say` | `ai_talkman_tick`, `ai_talkman_begin_frame` (both from `entity_ai`) | the speech scheduler, 0x98 bytes, ending at `+0x1164`; `lea ecx,[reg+0x10cc]` at 22 callsites: `structs/ai_talkman.md` |
| +0x1164 | **`ai_action_manager` sub-object** | H | `ai_action_manager_clear_all`, `ai_action_manager_new_job` | `ai_action_manager_get_base_job`, `ai_action_manager_has_action`, `entity_get_action_man_size` | the OBJECT BASE (`lea ecx,[reg+0x1164]` at 12+ callsites). Three `ai_action*` lists — jobs `+0x04`, idles `+0x14`, modifiers `+0x24` — plus the action-UID counter at `+0x30`: `structs/ai_action_manager.md` |
| +0x1198 | bc_alloc | H | `entity_ctor` (the byte) | - | the blocked-con vector's allocator byte; its address is the vector `entity_script_tick` and `entity_action_tick` (×22) hand to `ai_wayfind_set_blocked_cons`, and `entity_add_blocked_con` takes it too |
| +0x119c | bc_begin — the **`vector<blocked_con>`** | H | `entity_add_blocked_con`, `entity_load_state` (restores), `entity_game_done` (clears) | the route planner, installed with the vector head `+0x1198` by `entity_action_tick` (×22) and `entity_script_tick`; `entity_get_state_size`, `entity_save_state` | blocked connections — nav-graph edges the entity may not use (element type: §9). Stride 0x10; `row[2]` carries the 0x29a (= 666) sentinel |
| +0x11a0 | bc_end | H | `entity_add_blocked_con`, `entity_load_state` (restores), `entity_game_done` (clears) | the route planner, installed with the vector head `+0x1198` by `entity_action_tick` (×22) and `entity_script_tick`; `entity_get_state_size`, `entity_save_state` | the end pointer of the vector at `+0x119c` |
| +0x11a4 | bc_cap | H | `entity_ctor`, `entity_dtor`, `entity_add_blocked_con` (on growth) | `entity_add_blocked_con` (the growth test) | the capacity pointer of the vector at `+0x119c` |
| +0x11a8 | action_tick_flags | H | `entity_game_init`, `entity_reset` (0), `entity_load_state`, `entity_actions_tick`, `entity_action_tick` (through its fifth argument) | `entity_actions_tick`, `entity_action_tick` (the prologue's bit-4 test), `entity_save_state` | `entity_actions_tick` passes its address as `entity_action_tick`'s last argument. Bit `0x1`: set before the top job's tick, cleared by the arms still turning or moving; when it stays set the driver runs `human_do_breath`. Bit `0x2`: cleared before the tick, never set or read. Bit `0x4`: set by cases `0x19`..`0x1b` while their corner animation starts and runs; the prologue then skips `entity_is_tickable`, and the driver sets `0x8`. At entry a set `0x8` clears `0x4` and `0x8` |
| +0x11ac | ai_group_id | H | `entity_game_init`, `entity_reset`, `ai_group_add_member`, `entity_process_command` (`GROUP_DEL`: 0 on the removed member) | `entity_force_ai`, `entity_dispatch_event`, `ai_fight_manager_join_party`, `ai_fight_followship_set_commander`, `ai_fight_followship_take_car`, `ai_fight_manager_tick`, `police_board_create_and_engage`, `entity_action_tick` (case `0x1e`: `ai_group_send_sniff_event`) | the `ai_group` the entity belongs to, 0 = none |
| +0x11b0 | script_route | H | `entity_game_init` (0), `entity_script_tick` (builds and frees it), `entity_process_command` (`FINDCORNER`, `ENTER_DOOR`, `USE_RAILWAY` free it and build a new one) | `entity_script_tick` (×21), `entity_process_command` | an `ai_path *`, followed while `script_move_mode` is 1. Reached as `program+0x714` |
| +0x11b4 | head_dir | H | `entity_ai` (each frame: the neck frame's forward row `+0x30..+0x38`, normalised, else (0, 0, 1)), `entity_load_state` (restores the 12 bytes) | `entity_get_head_dir`, `entity_save_state` | the head/look direction, an `S_vector`: `entity_get_head_dir` copies it whole into its out-vector and the savegame pair as one 12-byte block; `ai_vis_logs_tick` reads it through `entity_get_head_dir` together with `entity_get_sight_range` |
| +0x11c0 | head_pos | H | `entity_ai` (each frame: the neck frame's world position `+0x40..+0x48`, else the body frame's) | `entity_get_head_pos` | the eye/ear point perception is measured from, an `S_vector`: `entity_get_head_pos` copies it whole into its out-vector |
| +0x11cc | neck_frame | H | `entity_rebind_neck_frame` (the model's child `"Neck"`, else `"neck"`; 0 when neither is found), `entity_game_init` | `entity_ai`, `entity_action_tick` (cases `0xb`, `0xc`, `0x24`: its world position and forward) | an `I3D_frame *`, looked up again after a model swap; case `0x24` uses it with no null test |
| +0x11d0 | weapon_def_param | H | `entity_weapon_get_info`, `entity_weapon_choose` | the savegame pair only | a write-only copy of `predmety.def` `+0x6c` for the held weapon: 2 for every melee item, 3 Colt Detective Special, 4 Colt 1911, 5 the other guns, 0 the Mosin-Nagant and every non-weapon |
| +0x11d4 | weapon_max_range | H | `entity_weapon_get_info`, `entity_weapon_choose` | `entity_weapon_get_max_range` | from weapon_def+0x74. Consumers compute `radius² − dist² > 0` ⇒ target in range, so it stores a LINEAR range, squared at the callsite |
| +0x11d8 | weapon_best_range | H | `entity_weapon_get_info`, `entity_weapon_choose` | `entity_weapon_get_best_range` | from weapon_def+0x70 |
| +0x11dc | weapon_spread | H | `entity_weapon_get_info`, `entity_weapon_choose` | `entity_weapon_get_spread`, `entity_can_safe_shoot` | from weapon_def+0x88; feeds the safe-shot cone `cos(spread*0.0002546479 + 0.17)` |
| +0x11e0 | weapon_reload_need | H | `entity_weapon_choose`, `entity_weapon_get_info`, `entity_game_init`, `entity_reset`, `entity_equip_weapon_by_id` | `entity_weapon_get_reload_need`, `entity_action_tick` (cases `0x1d`, `0x1e`; through the getter cases 6, `0x1c`, `0x1e`) | how close the magazine is to empty. `entity_weapon_choose` refreshes it at most every 500 ms: 1 - rounds in the magazine × fire cycle in ms × 0.00025, kept within 0 and 1; an empty magazine stores 1.0. A weapon change stores 0. Readers gate on `≤ 0.9999` = rounds are left. Above 0.98, cases `0x1d` and `0x1e` call `ai_talkman_say` |
| +0x11e4 | weapon_ready_ms | H | `entity_game_init`, `entity_reset` (0), `entity_weapon_choose`, `entity_equip_weapon_by_id` | `entity_weapon_choose`, `entity_equip_weapon_by_id` | low 28 bits: ms of the last readiness update (a 500 ms gate); top nibble `0xf`: set on a weapon switch, cleared once the held slot `+0x1e8` is 1..3. While the nibble is clear, a substate-3 lock with p1 5..7 is released |
| +0x11e8 | weapon_state | H | `entity_equip_weapon_by_id`, `entity_weapon_choose` (3, 4, 6), `entity_game_init` | `entity_weapon_choose` | `E_entity_weapon_state`, §2ca; the change to `WEAPON_STATE_GUN` from an empty or melee hand also sets `weapon_is_armed` |
| +0x11ec | weapon_is_armed | H | `entity_weapon_get_info`, `entity_equip_weapon_by_id`, `entity_weapon_choose`, `entity_game_init`, `entity_reset` | `entity_weapon_is_armed` | byte. 1 for a ranged weapon in the hand, 0 for a melee weapon or empty hands: `entity_equip_weapon_by_id` tests the item's `ITEM_RANGED` flag, `entity_weapon_get_info` tests `weapon_class` 1..3. It has no vision input |
| +0x11f0 | fire_burst_ms | H | `entity_game_init`, `entity_weapon_timing_setup` (by the held slot `+0x1e8`: 1 → 600, 2 → 2000, 3 with weapon 10 → 2000, 3 → 1000, else 2500) | `entity_do_shoot_timed` | `fire_burst_end_ms = now + fire_burst_ms + rand(fire_burst_rand_ms)` |
| +0x11f4 | fire_pause_rand_ms | H | `entity_game_init`, `entity_weapon_timing_setup` (1000 / 1000 / 750 / 500 / 1500, the same slot order) | `entity_do_shoot_timed` | the random part of the pause |
| +0x11f8 | fire_pause_ms | H | `entity_game_init`, `entity_weapon_timing_setup` (1000 / 2500 / 1500 / 2000 / 1000) | `entity_do_shoot_timed` | `fire_pause_end_ms = fire_burst_end_ms + fire_pause_ms + rand(fire_pause_rand_ms)` |
| +0x11fc | fire_burst_rand_ms | H | `entity_game_init`, `entity_weapon_timing_setup` (1500 / 3000 / 2000 / 3000 / 2000) | `entity_do_shoot_timed` | the random part of the burst |
| +0x1200 | fire_burst_end_ms | H | `entity_game_init`, `entity_do_shoot_timed` | `entity_do_shoot_timed` | the entity shoots while now ≤ it |
| +0x1204 | fire_pause_end_ms | H | `entity_game_init`, `entity_do_shoot_timed` | `entity_do_shoot_timed` | no shot until now passes it; then both ends are drawn again |
| +0x1208 | fire_area | H | `entity_beware_cross_fire` | `entity_beware_cross_fire` | an `ai_fire_area` (§1a), filled for each candidate shooter it walks; the strafe action it queues copies the whole area |
| +0x1230 | use_record | H | `entity_ctor`, `entity_game_init` (position (0, 1, 0) through the frame matrix, `radius_sq` 0.7, flags 0, owner this, `item_id` 1, `action_code` from event 60000), `entity_add_using_object` | `entity_add_using_object`, `human_change_state` (`using_object_del_object`, behind kind `0x1b`), `entity_game_done`, `entity_unregister_using_object` | an embedded `S_using_object`, `0x38` bytes (`structs/using_object.md` §1a): the entity's own record in the usable-object registry; `+0x123c`..`+0x125c` and `+0x1264` are its members |
| +0x1268 | **`ai_ghost` (collision exemptions)** | H | `ai_ghost_add_or_refresh`, `ai_ghost_add_human_colliders` | `entity_tick_ghosts`, `ai_ghost_invalidate_actor` | the object base; `+0x126c` / `+0x1270` are the vector's begin / end pointers. Records are `ai_ghost_actor`, stride **0x1c**. Written by `ai_path_tick` / `ai_path_revalidate_for_actor` for the blocker of the current detour waypoint, with kind-dependent expiry (500/800/2000 ms) and radius² (0.09/0.25/1.0); expired per frame by time OR drift. Their colliders form the collision ignore list at `C_human+0x698`. `structs/ai_ghost.md`. The head spans `+0x1268..+0x1278` |
| +0x127c | ai_target_fear | H | `entity_switch_ai_state`, `entity_invalidate_actor`, `entity_game_init` | `entity_ai`, `entity_force_ai`, `entity_invalidate_actor` | per-tick best-target pick by fear: `entity_switch_ai_state` stores what `ai_logs_get_max_fear` returns |
| +0x1280 | ai_target_angry | H | `entity_switch_ai_state`, `entity_invalidate_actor`, `entity_game_init` | `entity_ai`, `entity_force_ai`, `entity_switch_ai_state`, `entity_invalidate_actor` | per-tick best-target pick by anger: `entity_switch_ai_state` stores what `ai_logs_get_max_angry` returns |
| +0x1284 | fight_party_target | H | `entity_game_init`, `entity_ai` (= `ai_target_angry` after joining that target's fight party), `entity_update` (0 unless the AI state is 3) | `entity_ai`, `entity_update` | the target whose fight party the entity joined |
| +0x1288 | fight_party_ms | H | `entity_game_init` (now), `entity_ai` (now, in its fight branch) | `entity_update` | older than now means the fight branch did not run this frame; `entity_update` then leaves a party that is gone or whose `+0x30 != 1` |

### 2a. `ai_fire_area`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | shooter_pos | H | `entity_is_in_entity_fire_area`, `entity_is_in_player_fire_area` (on a hit), `ai_action_new_strafe_beware`, `entity_load_action_man` | `ai_action_new_strafe_beware` (copies the whole area) | three floats |
| +0x0c | aim_dir | H | `entity_is_in_entity_fire_area`, `entity_is_in_player_fire_area` | `ai_action_new_strafe_beware` (copies the whole area), `entity_action_tick` | the unit aim direction, shooter → target |
| +0x18 | range | H | `entity_get_fire_metrics`, `entity_get_player_fire_metrics` | `ai_action_new_strafe_beware` (copies the whole area) | ← `entity_weapon_get_max_range()`. When the player holds no weapon, `entity_get_player_fire_metrics` defaults it to **1.5f** |
| +0x1c | dodge_cos | H | `entity_get_fire_metrics`, `entity_get_player_fire_metrics`, `entity_is_in_entity_fire_area`, `entity_is_in_player_fire_area` (the 0.94 cap within 10 units) | `entity_beware_cross_fire` | `cos(spread × 0.0005093 + 0.17)`; capped at 0.94 within 10 units; 0 when the range is **< 4.0** |
| +0x20 | line_of_fire_cos | H | `entity_get_fire_metrics`, `entity_get_player_fire_metrics`, `entity_is_in_entity_fire_area`, `entity_is_in_player_fire_area` (the 0.86 cap within 10 units) | `entity_beware_cross_fire` | `cos(spread × 0.0002546 + 0.17)`; capped at 0.86 within 10 units; 0 when the range is **< 4.0** |
| +0x24 | measured_cos | H | `entity_is_in_entity_fire_area`, `entity_is_in_player_fire_area` | `entity_beware_cross_fire` | compared against the two cones |

### 2b. The flag word `+0xf08`

`+0xf08` is one word with three spellings. The `C_entity` methods address it as `+0xf08`; the five
`C_program` overrides (§4) run with `this` = the program subobject at `+0xa9c` and address it as
**`program+0x46c`** — `entity_script_callback` and every command arm of `entity_process_command`.

The script keywords below are the names the shipped scripts use (§5). Every bit with its writers
and readers:

| bit | set by | cleared by | read by — what it gates |
|---|---|---|---|
| `0x2` | `PLAYANIM` | `STOPANIM`, `STOP` | `entity_ai`: a script-started animation is playing |
| `0x4` | - | `STOP` | `entity_script_tick` passes it to `human_move_to` as the run flag; no code sets it, so a scripted walk never runs |
| `0x8` | `LOOKTO`, `LOOK`, `ENTER_DOOR` | `STOP`, `USE_RAILWAY`, `entity_script_tick` once the head turn ends | `entity_script_tick`: a head turn is pending |
| `0x10` | `entity_game_init`, `STOP`, `ENTER_DOOR`, `USE_RAILWAY`, `entity_script_tick` | `LOOKTO`, `LOOK`, `FINDCORNER`, `ENTER_DOOR`, `USE_RAILWAY` | `WAIT` blocks until it is set: the current command has finished |
| `0x20` | `TALK` | `WAIT`, once the speech channel is silent | `WAIT`: a line is being spoken |
| `0x80` | `ENTER_DOOR` | `ENTER_DOOR` | the same arm: a door passage is in progress |
| `0x100` | `USE_RAILWAY` | `USE_RAILWAY` | the same arm: boarding is in progress |
| `0x200` | `entity_script_callback` (callback 0, raised by `program_set_event`) | `entity_script_callback` (callback 1, with `0x400` / `0x800`) | `entity_ai`: the script program drives the entity (`program_call_process` + `entity_script_tick`) |
| `0x400` | `entity_script_switch`, while `0x200` is set | the 16 action commands ¹ | an action command finishes once it is set: the AI phase has handed control back |
| `0x800` | the 16 action commands ¹ | the 16 action commands ¹ | `entity_ai`: the action queue also runs while the script drives |
| `0x1000` | `ACTION_FOLLOW` | `entity_force_script` | it becomes `0x2000` when the AI interrupts the follow |
| `0x2000` | `entity_force_script` | `entity_process_command`'s prologue | the prologue skips the interrupted command when `0x200` is clear |
| `0x4000` | `PODVADIM_JAK` | the same command | `ai_sensors_get_smelled_target_info`: the target's live position instead of the cached scent |
| `0x8000` | `NAPRDELIVAUTE` | the same command | `ACTION_FIRE` passes it to its action |
| `0x10000` | `FOLLOWPLAYER` | the same command | `entity_action_tick`: the in-vehicle follow and seat hand-off block |
| `0x20000` | `entity_suspend_ai_and_hide` | `entity_resume_ai_and_show` | the hide latch the resume half undoes |
| `0x40000` | `AZ_PO_PANICE_HOVNO` | - | `entity_force_ai`: no other state is forced while the entity is in AI state 4 |
| `0x80000` | `NEVYHAZUJ` | - | `entity_action_tick`: no `ai_action_new_kick_driver`, the entity never carjacks |
| `0x100000` | `LOCKSTATE`, `IGNORE_CORPSE` | - | `entity_switch_ai_state`: no reaction to a corpse |
| `0x200000` | `BLASTFIRE` | - | `entity_action_tick`: aim at a target car's fuel tank (`car_get_fuel_tank_world_pos`) |

¹ The commands that queue an AI action and wait for it: `MOVE`, `MOVE_TO_CAR`, `ACTION_MOVE`,
`ACTION_FOLLOW`, `ACTION_FIRE`, `ACTION_RUNAWAY`, `ACTION_SIDELOOK`, `ACTION_BACKLOOK`,
`ACTION_RUNCLOSERTO`, `MOVE_TO_FRAME`, `BOX_GOTO`, `ACTION_STEPAWAY`, `ACTION_STRAFE`,
`ACTION_JUMP`, `KICKDRIVER`, `ACTION_PHONECALL` — measured by walking `entity_process_command`'s
control flow from each jump-table entry to the instructions that set `0x800` and clear `0xc00`.

`entity_script_switch` keeps only `0x1c000` when it hands the entity to the AI, so the three
persistent script switches `0x4000` / `0x8000` / `0x10000` survive the hand-over.

### 2c. The type group `+0xf4c` and where `human_type` comes from

`entity_game_init` fixes the group once, from the single `human_type` bit at `C_human+0x5fc` (§1).
`human_type` itself has two sources:

* **A placed NPC carries it in the scene.** Each object definition of a `scene2.bin` hands its
  `0xAE24` record to the actor's `LoadData` (`structs/mission.md` §6a). For a `C_entity` the record
  opens with `human_load_data`'s part: a version byte, then, in versions 3 to 6, the `human_type`
  dword, then the stats block. Every shipped record is version 6. The cutscene characters a `.chg`
  difference file adds (`structs/chunk.md` §4b) carry the same record.
* **An NPC spawned at run time gets a literal:** `4` from `police_manager_apply_state` and
  `pedestrian_manager_spawn_cop_from_pedestrian`, `0x10` from `pedestrian_spawn_gang_on_hit` and
  `traffic_car_spawn_mafia_pursuit_car`, `0x80` from `pedestrian_wave_at_taxi`. `human_init` clears
  the field and `player_init` sets the player's.

The census reads the `0xAE24` record of every kind-`0x1b` and kind-`2` object in the 79 shipped
`scene2.bin`. All 46 player records carry `0x1`, the value the code gives the player, which checks
the reading. The 924 `C_entity` records:

| `human_type` | group | NPCs | scenes | example frame names (scene) | reading |
|---|---:|---:|---:|---|---|
| `0x2` | 0 | 51 | 26 | Paulie (MISE01), Sam (MISE01), Salieri (MISE06-MESTO), Frank (MISE06-MESTO), Ralph (MISE06-MESTO), SalMan01K (MISE09-PREJIMKA) | the NPCs that follow the player (gameplay reading) |
| `0x8` | 3 | 196 | 32 | Guard2 (MISE08-HOTEL), PortGuard4 (MISE15-PRISTAV), Luigi (MISE04-SALIERY), VincenzoHIGH (MISE04-SALIERY), Cop02 (MISE08-HOTEL), GatesMan2 (MISE12-GARAGE) | NPCs that do not follow the player (gameplay reading); nothing narrower is established |
| `0x10` | 4 | 324 | 32 | Enemy02 (MISE01), Hoolig (MISE07-SARA), Detektiv (MISE09-PREJIMKA), pol01 (MISE08-HOTEL), Delnik9 (MISE15-PRISTAV), odstrelovac01 (EXTREME) | the mission's enemies, by the frame names; also the run-time gang members |
| `0x20` | 5 | 4 | 2 | PoliceMan (MISE07-SARA), acivil (MISE10-LETISTE), civil10 (MISE10-LETISTE), Czena5 (MISE10-LETISTE) | a special case confined to these two scenes; nothing more is known |
| `0x80` | 1 | 348 | 41 | civil2 (MISE02-ULICKA), Czena3 (MISE02-ULICKA), waiter (MISE08-HOTEL), barman (MISE03-MORELLO), sailor (MISE14-MESTO), Vratny (MISE18-MESTO) | civilians; also the run-time taxi passenger |
| `0x100` | 1 | 1 | 1 | invisible (EXTREME) | a single helper NPC |
| `0x4` | 2 | 0 | 0 | none, run-time only | the police |
| `0x40` | 6 | 0 | 0 | none, run-time only | the aggressive driver `human_do_throw_occupant_from_car` makes for a stolen traffic car |

The 463 cutscene characters the `.chg` files add (`FMVTommyHIGH`, `FMVPaul`, …) carry `0x1` (457) or
`0` (6), so all of them fall in group 1.

What the census settles:

* **Group 2 is the police**, and only run-time police reach it. That is why
  `police_board_suspend_npcs` skips group 2: when `entity_action_tick` case `0x21` captures the
  player, it freezes every other `C_entity` and leaves the police running
  (`structs/police-board.md` §3).
* **Group 1 is the civilians**, the group `entity_force_script` and `entity_force_ai` single out in
  AI state 4 (§1, §2).
* **The type is a per-scene role, not a character's identity.** One frame name lands in different
  groups from scene to scene: `Paulie` is `0x2` in 19 records, `0x8` in 5 and `0x80` in 2; `pol` is
  `0x10` in 22, `0x8` in 10 and `0x80` in 2.

`human_type_group` is typed `E_human_type_group`, a 4-byte enum. The names are this project's, read
from the census above; the value set 0..6 is closed by `entity_game_init`'s switch on `human_type`.

| Value | Name | `human_type` | Meaning |
|---|---|---|---|
| 0 | `HUMAN_GROUP_FOLLOWER` | `0x2` | the NPCs that follow the player |
| 1 | `HUMAN_GROUP_CIVILIAN` | any other bit | civilians, the cutscene characters and the single helper NPC |
| 2 | `HUMAN_GROUP_POLICE` | `0x4` | the police, run-time only |
| 3 | `HUMAN_GROUP_NON_FOLLOWER` | `0x8` | NPCs that do not follow the player |
| 4 | `HUMAN_GROUP_ENEMY` | `0x10` | the mission's enemies and the run-time gang members |
| 5 | `HUMAN_GROUP_5` | `0x20` | four NPCs in two scenes; nothing more is known |
| 6 | `HUMAN_GROUP_6` | `0x40` | the aggressive driver that gets out of a stolen traffic car (`human_do_throw_occupant_from_car`) |

The relationship classes `ai_logs_event` assigns between the groups are in `structs/ai_logs.md`
§4d.

### 2d. `S_police_action_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | route_goal_pos | H | `ai_action_new_police_action` (the suspect's frame position), `entity_action_tick` (state 0: the suspect position the path was planned to) | `entity_action_tick` (state 1) | state 1 re-plans once `route_time_ms` has passed and the suspect moved more than 3 m from it (1 m when closer than 10 m) |
| +0x0c | search_pos | H | `entity_action_tick` (`ai_sensors_get_smelled_target_info`; the squad's `anchor_pos` when the squad tracks another vehicle; state 4: `ai_sensors_get_heard_sound_info`) | `entity_action_tick` (states 2, 3, 5) | the target of the search path; state 2 gives up 8 s after arriving within 5 m |
| +0x18 | search_dir | H | `entity_action_tick` (the smell direction; the squad's `anchor_dir`; state 4: the normalised direction to the heard sound) | `entity_action_tick` (state 6) | state 6 strafes and side-looks along it |
| +0x24 | unread_24 | H | `ai_action_new_police_action` (its float argument; `entity_spawn_police_response` passes 5.0) | - | - |
| +0x28 | route_time_ms | H | `ai_action_new_police_action` (now), `entity_action_tick` (state 0: now + 1000) | `entity_action_tick` (state 1) | - |
| +0x2c | scent_time_ms | H | `ai_action_new_police_action` (now), `entity_action_tick` (the smell trace time; the squad's `last_sighting_ts_ms`) | `entity_action_tick` (state 2) | a traced scent blob emitted after it raises event `0xb` and re-plans (state 3) |
| +0x30 | state_time_ms | H | `ai_action_new_police_action` (now), `entity_action_tick` | `entity_action_tick` | a stamp in states 2, 4, 7 (timeouts 5 s, 8 s, 30 s, 3 s); now + 3000 after a failed plan, which nothing reads; a deadline in state 10 (now + 800) and in state 11 (the end of the longer animation) |
| +0x34 | state | H | `ai_action_new_police_action` (1), `entity_action_tick` | `entity_action_tick` (the arm's switch), `police_action_tick_sighting_timers` | 0 plan a path to the suspect, 1 approach, 2 follow the path to search_pos, 3 plan to search_pos, 4 listen, 5 plan to search_pos then listen, 6 look toward search_dir, 7 wait 3 s, 8 wait for state_time_ms, 9 look around, 10 take the arrest position, 11 play the animations, 12 wait for them to end; the arm handles 5 and 8 but stores neither |
| +0x38 | route_filter | H | `ai_action_new_police_action` (its second uint argument; `entity_spawn_police_response` passes 3) | `entity_action_tick` (the `filter` of `ai_wayfind_plan_shortest_route`) | - |
| +0x3c | look_around_ms | H | `ai_action_new_police_action` (0), `entity_action_tick` (state 9: + dt, 0 after a look) | `entity_action_tick` (state 9) | - |
| +0x40 | look_around_period_ms | H | `ai_action_new_police_action` (`rand_range(4000)`), `entity_action_tick` (state 9: `rand_range(10000)` after each look) | `entity_action_tick` (state 9) | a side look or a back look starts once look_around_ms passes it |
| +0x44 | mode | H | `ai_action_new_police_action` (its first uint argument) | `entity_action_tick`, `entity_spawn_police_response` | 0 arrest (`PolicajtZatykajici_I3D` / `PolicajtZatykany_I3D`; shows the HUD police icon, symbol 2, when the officer is not in type group 2); 1 fine (`PolicajtPokutujici_I3D` / `PolicajtPokutovany_I3D`; handcuffs escalation after 15 s of chase or after 4 stop calls) |
| +0x48 | next_callout_ms | H | `ai_action_new_police_action` (0), `entity_action_tick` (state 1: now + 4000 + `rand_range(3000)`; + 2000 on every return to state 1) | `entity_action_tick` (state 1) | when passed: a whistle (sound `0xa3`) or a talk line, then `police_manager_try_dispatch_pursuit_for_target` |
| +0x4c | chase_ms | H | `ai_action_new_police_action` (0), `entity_action_tick` (states 1, 8, 9: + dt; + 5000 on the state-2 timeout) | `entity_action_tick` (state 1) | in mode 1, over 15000: `police_board_raise_handcuffs_escalation` |
| +0x50 | stop_call_ms | H | `ai_action_new_police_action` (now), `entity_action_tick` (state 1), `entity_dispatch_event` (event `0x17` for the same suspect: now + 1000) | `entity_action_tick` (state 1) | a call every 5 s while the suspect sits in a car slower than 1.0 within 3.5 m; `police_board_broadcast_for_target` follows each call; the 7 s test after a call reads the time stored just before, so it always holds |
| +0x54 | stop_call_count | H | `ai_action_new_police_action` (0), `entity_action_tick` (state 1: + 1) | `entity_action_tick` (state 1) | over 3, within 7 s of the last call: `police_board_raise_handcuffs_escalation` |
| +0x58 | suspect | H | `ai_action_new_police_action` (its actor argument) | `entity_action_tick`, `entity_dispatch_event`, `entity_spawn_police_response`, `entity_is_in_danger` | - |
| +0x5c | path | H | `ai_action_new_police_action` (0), `entity_action_tick` (`ai_wayfind_build_optimal_path`; 0 after `ai_path_destroy`) | `entity_action_tick`, `ai_action_destroy_action`, `ai_action_invalidate_path_for_actor`, `police_action_tick_sighting_timers` | - |

### 2e. `S_normal_fight_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | route_goal_pos | H | `ai_action_new_normal_fight` (the enemy's frame position), `entity_action_tick` (states 0 and 9: the enemy position the path was planned to), `entity_load_action_man` | `entity_action_tick` (states 1, 11), `entity_load_action_man` | a re-plan follows when the enemy moved more than `replan_radius` from it (state 1 scales the radius by min(distance² / 100, 4)) |
| +0x0c | search_pos | H | `entity_action_tick` (the smell trace; the squad's `anchor_pos` for type group 2; state 4: the heard sound), `entity_load_action_man` | `entity_action_tick` (states 2, 3, 4, 5), `entity_save_action_man` | - |
| +0x18 | search_dir | H | `entity_action_tick` (the smell direction; the squad's `anchor_dir`; state 4), `entity_load_action_man` | `entity_action_tick` (state 6), `entity_save_action_man` | - |
| +0x24 | replan_radius | H | `ai_action_new_normal_fight` (its float argument: `entity_ai` 1.5 unarmed / 4.0 armed, `ai_fight_modes_enact_active_mode` 2.0 / 5.0), `entity_load_action_man` | `entity_action_tick` (states 1, 11), `entity_save_action_man` | - |
| +0x28 | route_time_ms | H | `ai_action_new_normal_fight` (now), `entity_action_tick` (now + 1500 after a plan; now on entering state 10), `entity_load_action_man` | `entity_action_tick` (states 0, 1), `entity_save_action_man` | state 0 of a police squad member raises event `0x11` once the route has been lost for 4 s |
| +0x2c | scent_time_ms | H | `ai_action_new_normal_fight` (now), `entity_action_tick` (the smell trace time; the squad's `last_sighting_ts_ms`), `entity_load_action_man` | `entity_action_tick` (state 2), `entity_save_action_man` | as in §2d |
| +0x30 | state_time_ms | H | `ai_action_new_normal_fight` (now), `entity_action_tick`, `entity_load_action_man` | `entity_action_tick` (states 2, 7), `entity_save_action_man` | timeouts 5 s, 8 s near search_pos and 30 s in state 2, 2 s in state 7 |
| +0x34 | pose_time_ms | H | `ai_action_new_normal_fight` (0), `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | `human_pose_null_rotate` at most every 250 ms (150 ms in state 11); also stamped without a pose reset |
| +0x38 | state | H | `ai_action_new_normal_fight` (1), `entity_action_tick`, `entity_load_action_man` | `entity_action_tick` (the arm's switch), `police_action_tick_sighting_timers`, `program_process_command` (== 10), `entity_save_action_man` | 0 plan a path to the enemy, 1 fight, 2 follow the path to search_pos, 3 plan to search_pos, 4 listen, 5 plan to search_pos then listen, 6 look toward search_dir, 7 wait, 8 finish (the arm returns 1), 9 plan a flee route, 10 target lost, 11 unarmed approach; the arm handles 5 but never stores it |
| +0x3c | route_filter | H | `ai_action_new_normal_fight` (its uint argument; both callers pass 3), `entity_load_action_man` | `entity_action_tick` (the `filter` of `ai_wayfind_plan_shortest_route` and `ai_wayfind_plan_flee_route`), `entity_save_action_man` | - |
| +0x40 | unread_40 | H | `ai_action_new_normal_fight` (0), `entity_action_tick` (2 after a shortest route, 3 after a flee route), `entity_load_action_man` | `entity_save_action_man` | - |
| +0x44 | unread_44 | H | `ai_action_new_normal_fight` (0), `entity_load_action_man` | `entity_save_action_man` | - |
| +0x48 | unread_48 | H | `ai_action_new_normal_fight` (0), `entity_load_action_man` | `entity_save_action_man` | - |
| +0x4c | enemy | H | `ai_action_new_normal_fight` (its first actor argument) | `entity_action_tick`, `ai_fight_modes_enact_active_mode`, `entity_is_in_danger`, `entity_save_action_man`, `entity_get_target`, `entity_load_action_man` | - |
| +0x50 | path | H | `ai_action_new_normal_fight` (0), `entity_action_tick` | `entity_action_tick`, `ai_action_destroy_action`, `ai_action_invalidate_path_for_actor`, `police_action_tick_sighting_timers` | - |
| +0x54 | aim_frame | H | `ai_action_new_normal_fight` (`find_child_frame("Back2")`, else the root frame) | `entity_action_tick` (states 1, 11: the aim point), `entity_load_action_man` | in a car the arm aims at the `Neck` frame instead |

### 2f. `E_ai_action_type` — the values of `ai_action.type` (`+0x00`, §6a)

A 4-byte enum. The names are this project's: a factory type takes its PS2 factory's name
(`NewMove` gives `AI_ACTION_MOVE`), a producerless type its dispatcher arm's role (§6b).
`ai_action_manager_has_action`, `ai_action_manager_get_job_by_type` and `entity_get_action_size`
take it as their type parameter.

| Value | Name | Writer(s) | Meaning |
|---|---|---|---|
| 0x00 | `AI_ACTION_MOVE` | `ai_action_new_move` | the factory's action (§6) |
| 0x01 | `AI_ACTION_FOLLOW` | `ai_action_new_follow` | the factory's action (§6) |
| 0x02 | `AI_ACTION_2` | - | no factory and no dispatcher arm |
| 0x03 | `AI_ACTION_AIM_POSE` | - | producerless: aims the body pose at an actor (§6b) |
| 0x04 | `AI_ACTION_4` | - | no factory and no dispatcher arm |
| 0x05 | `AI_ACTION_TURN_TO` | `ai_action_new_turn_to` | the factory's action (§6) |
| 0x06 | `AI_ACTION_FIRE` | `ai_action_new_fire` | the factory's action (§6) |
| 0x07 | `AI_ACTION_OPEN_DOOR` | - | producerless: opens a door (§6b) |
| 0x08 | `AI_ACTION_FOLLOW_LINK` | `ai_action_new_follow_link` | the factory's action (§6) |
| 0x09 | `AI_ACTION_BLOCKED_WAY` | `ai_action_new_blocked_way` | the factory's action (§6) |
| 0x0a | `AI_ACTION_RUNAWAY_DIST` | `ai_action_new_runaway_dist` | the factory's action (§6) |
| 0x0b | `AI_ACTION_SIDE_LOOK` | `ai_action_new_side_look` | the factory's action (§6) |
| 0x0c | `AI_ACTION_BACK_LOOK` | `ai_action_new_back_look` | the factory's action (§6) |
| 0x0d | `AI_ACTION_UNLINK` | `ai_action_new_unlink` | the factory's action (§6) |
| 0x0e | `AI_ACTION_WAIT` | - | producerless: waits on payload `+0x00` (§6b) |
| 0x0f | `AI_ACTION_F` | - | no factory and no dispatcher arm; a case of `ai_action_destroy_action` only |
| 0x10 | `AI_ACTION_RUN_CLOSER_TO` | `ai_action_new_run_closer_to` | the factory's action (§6) |
| 0x11 | `AI_ACTION_LOOK_AROUND` | - | producerless: an idle look-around on foot (§6b) |
| 0x12 | `AI_ACTION_FREEZE` | `ai_action_new_freeze` | the factory's action (§6) |
| 0x13 | `AI_ACTION_CLOSE_DOOR` | - | producerless: closes a door (§6b) |
| 0x14 | `AI_ACTION_MOVE_TO_CAR` | `ai_action_new_move_to_car` | the factory's action (§6) |
| 0x15 | `AI_ACTION_STEP_AWAY` | `ai_action_new_step_away` | the factory's action (§6) |
| 0x16 | `AI_ACTION_STRAFE` | `ai_action_new_strafe` | the factory's action (§6) |
| 0x17 | `AI_ACTION_JUMP` | `ai_action_new_jump` | the factory's action (§6) |
| 0x18 | `AI_ACTION_CORNER_TAKE_POS` | `ai_action_new_corner_take_pos` | the factory's action (§6) |
| 0x19 | `AI_ACTION_CORNER_LOOK` | `ai_action_new_corner_look` | the factory's action (§6) |
| 0x1a | `AI_ACTION_CORNER_COVER_FIRE` | `ai_action_new_corner_cover_fire` | the factory's action (§6) |
| 0x1b | `AI_ACTION_CORNER_FIRE` | `ai_action_new_corner_fire` | the factory's action (§6) |
| 0x1c | `AI_ACTION_CORNER_FIGHT` | `ai_action_new_corner_fight` | the factory's action (§6) |
| 0x1d | `AI_ACTION_CROUCH_FIGHT` | `ai_action_new_crouch_fight` | the factory's action (§6) |
| 0x1e | `AI_ACTION_NORMAL_FIGHT` | `ai_action_new_normal_fight` | the factory's action (§6) |
| 0x1f | `AI_ACTION_BARRICADE_FIGHT` | `ai_action_new_barricade_fight` | the factory's action (§6) |
| 0x20 | `AI_ACTION_FOLLOW_IN_RAIL` | `ai_action_new_follow_in_rail` | the factory's action (§6) |
| 0x21 | `AI_ACTION_POLICE_ACTION` | `ai_action_new_police_action` | the factory's action (§6) |
| 0x22 | `AI_ACTION_SEARCH` | `ai_action_new_search` | the factory's action (§6) |
| 0x23 | `AI_ACTION_KICK_DRIVER` | `ai_action_new_kick_driver` | the factory's action (§6) |
| 0x24 | `AI_ACTION_HOSTILE_COVERAGE` | `ai_action_new_hostile_coverage` | the factory's action (§6) |
| 0x25 | `AI_ACTION_CAR_JUMP` | `ai_action_new_car_jump` | the factory's action (§6) |
| 0x26 | `AI_ACTION_CAR_STOP` | `ai_action_new_car_stop` | the factory's action (§6) |
| 0x27 | `AI_ACTION_CAR_AIM` | `ai_action_new_car_aim` | the factory's action (§6) |
| 0x28 | `AI_ACTION_POLICE_CALL` | `ai_action_new_police_call` | the factory's action (§6) |
| 0x29 | `AI_ACTION_STRAFE_HIM` | `ai_action_new_strafe_him` | the factory's action (§6) |
| 0x2a | `AI_ACTION_STRAFE_BEWARE` | `ai_action_new_strafe_beware` | the factory's action (§6) |

### 2g. `ai_modifier`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | value | H | `ai_modifier_tick` (+ consumed x rate_per_ms), `entity_ai` (the same step for anger), `entity_game_init` (1.0), `ai_fight_modes_enact_active_mode` (anger 2.0), `ai_vis_logs_tick` (threat 2.0) | `ai_modifier_tick`, `entity_ai`, `ai_logs_compute_attitude` | `ai_logs_compute_attitude` multiplies a log's anger, fear and threat terms by it |
| +0x04 | rate_per_ms | H | `entity_game_init` (0), `ai_fight_modes_enact_active_mode`, `ai_vis_logs_tick` (-0.0001) | `ai_modifier_tick`, `entity_ai` | - |
| +0x08 | remaining_ms | H | `ai_modifier_tick` and `entity_ai` (- consumed), `entity_game_init` (0), `ai_fight_modes_enact_active_mode`, `ai_vis_logs_tick` (10000) | `ai_modifier_tick`, `entity_ai` | 0 makes the ramp inert |

### 2h. `S_move_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | goal_pos | H | `ai_action_new_move` (*vec), `entity_action_tick`, `entity_load_action_man` | - | - |
| +0x0c | plan_mode | H | `ai_action_new_move` (its second argument), `entity_load_action_man` | `entity_action_tick` | - |
| +0x10 | route_filter | H | `ai_action_new_move` (its third argument), `entity_load_action_man` | `entity_action_tick` | - |
| +0x14 | flags | H | `ai_action_new_move` (its fourth argument), `entity_load_action_man` | `entity_action_tick` | - |
| +0x18 | goal_radius | H | `ai_action_new_move` (its float argument), `entity_load_action_man` | `entity_action_tick` | - |
| +0x1c | path | H | `ai_action_new_move` (its path argument), `entity_load_action_man` | `ai_action_destroy_action`, `ai_action_invalidate_path_for_actor`, `entity_action_tick` | - |

### 2i. `S_follow_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | target | H | `ai_action_new_follow` (its actor argument), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x04 | keep_dist | H | `ai_action_new_follow` (its float argument), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x08 | flags | H | `ai_action_new_follow` (its fourth argument), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x0c | route_filter | H | `ai_action_new_follow` (its third argument), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x10 | path | H | `ai_action_new_follow` (its path argument), `entity_load_action_man` | `ai_action_destroy_action`, `ai_action_invalidate_path_for_actor`, `entity_action_tick` | - |

### 2j. `S_turn_to_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | target | H | `ai_action_new_turn_to` (its actor argument), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |

### 2k. `S_fire_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | fire_range | H | `ai_action_new_fire` (its float argument; >= 0 also sets bit 0 of flags), `entity_load_action_man` | `entity_action_tick` | - |
| +0x04 | flags | H | `ai_action_new_fire` (see Notes), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | the flags argument, bit 0 set when `arg_00` >= 0 |
| +0x08 | target | H | `ai_action_new_fire` (its actor argument), `entity_load_action_man` | `entity_get_target`, `entity_is_in_danger`, `entity_ai`, `entity_save_action_man`, `entity_load_action_man`, `entity_action_tick` | - |

### 2l. `S_follow_link_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | target | H | `ai_action_new_follow_link` (its actor argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x04 | vehicle | H | `ai_action_new_follow_link` (0 from the factory), `entity_load_action_man` (an actor found by name), `entity_action_tick` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x08 | route_filter | H | `ai_action_new_follow_link` (its second argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x0c | flags | H | `ai_action_new_follow_link` (its third argument), `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x10 | radius_sq | H | `ai_action_new_follow_link` (the radius squared), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x14 | path | H | `ai_action_new_follow_link` (its path argument), `entity_load_action_man` | `ai_action_destroy_action`, `ai_action_invalidate_path_for_actor`, `entity_action_tick` | - |

### 2m. `S_blocked_way_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | retry_at_ms | H | `ai_action_new_blocked_way` (its first argument), `entity_load_action_man` | `entity_action_tick` | - |
| +0x04 | unread_04 | U | `ai_action_new_blocked_way` (its second argument), `entity_load_action_man` | - | - |

### 2n. `S_runaway_dist_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | threat | H | `ai_action_new_runaway_dist` (the actor to flee from), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man`, `entity_ai` | - |
| +0x04 | distance | H | `ai_action_new_runaway_dist` (its float argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x08 | route_filter | H | `ai_action_new_runaway_dist` (its fifth argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x0c | look_state | H | `ai_action_new_runaway_dist` (its third argument), `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x10 | look_interval_ms | H | `ai_action_new_runaway_dist` (its fourth argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x14 | unread_14 | U | `ai_action_new_runaway_dist` (0 from the factory), `entity_load_action_man` | `entity_save_action_man` | - |
| +0x18 | since_look_ms | H | `ai_action_new_runaway_dist` (0 from the factory), `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x1c | path | H | `ai_action_new_runaway_dist` (its path argument), `entity_load_action_man` | `ai_action_destroy_action`, `ai_action_invalidate_path_for_actor`, `entity_action_tick` | - |

### 2o. `S_side_look_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | dir | H | `ai_action_new_side_look` (its vector argument), `entity_load_action_man` | `entity_action_tick` | - |
| +0x0c | unread_0c | U | `ai_action_new_side_look` (its float argument), `entity_load_action_man` | `entity_save_action_man` | - |
| +0x10 | hold_ms | H | `ai_action_new_side_look` (its third argument), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x14 | phase | H | `ai_action_new_side_look` (0 from the factory), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |

### 2p. `S_back_look_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | look_dir | H | `ai_action_new_back_look` ((side + back_dir) / 2), `entity_load_action_man` | `entity_action_tick` | - |
| +0x0c | back_dir | H | `ai_action_new_back_look` (-dir), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x18 | phase | H | `ai_action_new_back_look` (0 from the factory), `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x1c | hold_ms | H | `ai_action_new_back_look` (its second argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |

### 2q. `S_unlink_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | unread_00 | U | `ai_action_new_unlink` (its first argument), `entity_load_action_man` | - | - |

### 2r. `S_run_closer_to_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | target | H | `ai_action_new_run_closer_to` (its actor argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x04 | target_pos | H | `ai_action_new_run_closer_to` (the target frame position), `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x10 | target_dist_sq | H | `ai_action_new_run_closer_to` (the target distance squared), `entity_load_action_man` | `entity_save_action_man` | - |
| +0x14 | tolerance_dist_sq | H | `ai_action_new_run_closer_to` (the tolerance distance squared), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x18 | route_filter | H | `ai_action_new_run_closer_to` (its fifth argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x1c | flags | H | `ai_action_new_run_closer_to` (its fourth argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x20 | path | H | `ai_action_new_run_closer_to` (its path argument), `entity_load_action_man` | `ai_action_destroy_action`, `ai_action_invalidate_path_for_actor`, `entity_action_tick` | - |

### 2s. `S_freeze_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | shock_variant | H | `ai_action_new_freeze` (its second argument), `entity_load_action_man`, `entity_action_tick` | `entity_action_tick` | - |

### 2t. `S_move_to_car_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | seat_pos | H | `ai_action_new_move_to_car` (car_seat_get_attach_positions), `entity_action_tick` | `entity_action_tick` | - |
| +0x0c | unread_0c | U | `ai_action_new_move_to_car` (its first distance squared) | - | - |
| +0x10 | arrival_dist_sq | H | `ai_action_new_move_to_car` (its second distance squared) | `entity_action_tick` | - |
| +0x14 | seat_idx | H | `ai_action_new_move_to_car` (the seat index) | `entity_ai`, `entity_action_tick` | - |
| +0x18 | route_filter | H | `ai_action_new_move_to_car` (its sixth argument) | `entity_action_tick` | - |
| +0x1c | flags | H | `ai_action_new_move_to_car` (its fifth argument), `entity_action_tick` | `entity_action_tick`, `entity_ai` | - |
| +0x20 | car | H | `ai_action_new_move_to_car` (the car to go to) | `entity_ai`, `entity_action_tick` | - |
| +0x24 | path | H | `ai_action_new_move_to_car` (its path argument) | `ai_action_destroy_action`, `ai_action_invalidate_path_for_actor`, `entity_action_tick` | - |

### 2u. `S_step_away_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | start_pos | H | `entity_load_action_man`, `entity_action_tick` | `entity_action_tick` | - |
| +0x0c | step_dir | H | `ai_action_new_step_away` (0 from the factory), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x10 | actor | H | `ai_action_new_step_away` (its actor argument), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |

### 2v. `S_strafe_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_pos | H | `ai_action_new_strafe` (the actor frame position), `entity_load_action_man` | `entity_action_tick` | - |
| +0x0c | radius_sq | H | `ai_action_new_strafe` (the radius squared), `entity_load_action_man` | `entity_action_tick` | - |
| +0x10 | flags | H | `ai_action_new_strafe` (its third argument), `entity_load_action_man` | `entity_action_tick` | - |
| +0x14 | next_test_ms | H | `ai_action_new_strafe` (now), `entity_load_action_man`, `entity_action_tick` | `entity_action_tick` | - |
| +0x18 | duration_ms | H | `ai_action_new_strafe` (its second argument), `entity_load_action_man` | `entity_action_tick` | - |

### 2w. `S_jump_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | `ai_action_new_jump` (its first argument), `entity_load_action_man`, `entity_action_tick` | `entity_action_tick` | - |

### 2x. `S_corner_take_pos_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | hide | H | `ai_action_new_corner_take_pos` (the cover corner), `entity_load_action_man`, `entity_action_tick` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x24 | planned_target_pos | H | `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x30 | replan_at_ms | H | `entity_load_action_man`, `entity_action_tick` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x34 | state | H | `ai_action_new_corner_take_pos` (0 from the factory), `entity_load_action_man`, `entity_action_tick` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x38 | path | H | `ai_action_new_corner_take_pos` (its path argument), `entity_load_action_man` | `ai_action_destroy_action`, `ai_action_invalidate_path_for_actor`, `entity_action_tick` | - |
| +0x3c | target | H | `ai_action_new_corner_take_pos` (its actor argument), `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |

### 2y. `S_corner_look_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | `ai_action_new_corner_look` (its second argument), `entity_load_action_man` | `entity_action_tick` | - |
| +0x04 | state | H | `ai_action_new_corner_look` (its third argument), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x08 | corner_view | H | `ai_action_new_corner_look` (see Notes), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x0c | target | H | `ai_action_new_corner_look` (its actor argument), `entity_load_action_man` | `entity_save_action_man`, `entity_load_action_man`, `entity_action_tick` | - |

### 2z. `S_corner_cover_fire_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | unread_00 | U | `ai_action_new_corner_cover_fire` (its second argument), `entity_load_action_man` | - | - |
| +0x04 | state | H | `ai_action_new_corner_cover_fire` (its third argument), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x08 | corner_view | H | `ai_action_new_corner_cover_fire` (see Notes), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x0c | target | H | `ai_action_new_corner_cover_fire` (its actor argument), `entity_load_action_man` | `entity_save_action_man`, `entity_load_action_man`, `entity_action_tick` | - |

### 2aa. `S_corner_fire_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | `ai_action_new_corner_fire` (its second argument), `entity_load_action_man` | `entity_action_tick` | - |
| +0x04 | state | H | `ai_action_new_corner_fire` (its third argument), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x08 | corner_view | H | `ai_action_new_corner_fire` (see Notes), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x0c | target | H | `ai_action_new_corner_fire` (its actor argument), `entity_load_action_man` | `entity_save_action_man`, `entity_load_action_man`, `entity_action_tick` | - |

### 2ab. `S_corner_fight_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | hide | H | `ai_action_new_corner_fight` (a word-by-word copy of its hide argument), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x24 | state | H | `ai_action_new_corner_fight` (4 from the factory), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x28 | last_move | H | `ai_action_new_corner_fight` (8 from the factory), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x2c | flags | H | `ai_action_new_corner_fight` (see Notes), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | rand(16) \| 2, bit 0 set when bit 0 of the corner's `flags` is set |
| +0x30 | last_move_ms | H | `ai_action_new_corner_fight` (now), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x34 | last_contact_ms | H | `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x38 | move_chosen_ms | H | `ai_action_new_corner_fight` (now), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x3c | corner_view | H | `ai_action_new_corner_fight` (see Notes), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | from `hide.side`: 0 gives 1, 1 gives 0, 2 gives 2 |
| +0x40 | target | H | `ai_action_new_corner_fight` (its actor argument), `entity_load_action_man` | `entity_get_target`, `entity_is_in_danger`, `ai_fight_modes_enact_active_mode`, `entity_save_action_man`, `entity_action_tick` | - |
| +0x44 | target_log | H | `ai_action_new_corner_fight` (0 from the factory), `entity_load_action_man` (`ai_logs_get_log_for_actor` of the target), `entity_action_tick` | `entity_action_tick` | NULL is accepted |

### 2ac. `S_crouch_fight_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | hold_pos | H | `ai_action_new_crouch_fight` (self's frame position), `entity_load_action_man`, `entity_action_tick` | `entity_load_action_man`, `entity_action_tick` | - |
| +0x0c | enemy_pos | H | `ai_action_new_crouch_fight` (the enemy frame position), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x18 | hold_radius_sq | H | `ai_action_new_crouch_fight` (the distance argument squared), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x1c | hit_stat | H | `ai_action_new_crouch_fight` (ai_fight_modes_get_hit_stat(1)), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x20 | hit_stat_rise | H | `ai_action_new_crouch_fight` (0.0 from the factory), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x24 | last_test_ms | M | `ai_action_new_crouch_fight` (now), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man` | - |
| +0x28 | last_step_ms | H | `ai_action_new_crouch_fight` (time_24_ms), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x2c | last_contact_ms | H | `ai_action_new_crouch_fight` (now), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x30 | flags | H | `ai_action_new_crouch_fight` (see Notes), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | rand(4) \| the flags argument |
| +0x34 | last_step | H | `ai_action_new_crouch_fight` (4 from the factory), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x38 | enemy | H | `ai_action_new_crouch_fight` (its first actor argument) | `entity_get_target`, `entity_is_in_danger`, `ai_fight_modes_enact_active_mode`, `entity_ai`, `entity_save_action_man`, `entity_load_action_man`, `entity_action_tick` | - |
| +0x3c | aim_frame | H | `ai_action_new_crouch_fight` (find_child_frame("Back2"), else the root frame) | `entity_load_action_man`, `entity_action_tick` | - |

### 2ad. `S_barricade_fight_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | anchor_pos | H | `ai_action_new_barricade_fight` (the anchor actor's frame position), `entity_load_action_man` | `entity_load_action_man`, `entity_action_tick` | - |
| +0x0c | unread_0c | U | `ai_action_new_barricade_fight` (its first float argument), `entity_load_action_man` | `entity_save_action_man` | - |
| +0x10 | engage_radius | H | `ai_action_new_barricade_fight` (its second float argument), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x14 | state | H | `ai_action_new_barricade_fight` (0 from the factory), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x18 | target | H | `ai_action_new_barricade_fight` (its actor argument) | `entity_save_action_man`, `entity_spawn_police_response`, `entity_load_action_man`, `entity_action_tick` | - |

### 2ae. `S_follow_in_rail_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | exit_pos | H | `ai_action_new_follow_in_rail` (railway_get_inner_entry_near), `entity_load_action_man` | `entity_action_tick` | - |
| +0x0c | state | H | `ai_action_new_follow_in_rail` (1 from the factory), `entity_load_action_man`, `entity_action_tick` | `entity_action_tick` | - |
| +0x10 | target | H | `ai_action_new_follow_in_rail` (its actor argument) | `entity_load_action_man`, `entity_action_tick` | - |

### 2af. `S_entity_car_hunt_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | arg_0 | M | `entity_script_decode_params` (`crt_atoi`) | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | arg_1 | M | `entity_script_decode_params` (`crt_atoi`) | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | flags | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x0c | arg_3 | M | `entity_script_decode_params` (15000) | `entity_script_format_command`, `entity_process_command` | - |
| +0x10 | speed_percent | M | `entity_script_decode_params` (100) | `entity_script_format_command` (times 0.01), `entity_process_command` | - |
| +0x14 | result_float_reg | H | `entity_script_decode_params` (666) | `entity_process_command` | - |

### 2ag. `S_entity_car_escape_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | arg_0 | M | `entity_script_decode_params` (`crt_atoi`) | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | arg_1 | M | `entity_script_decode_params` (`crt_atoi`) | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | arg_2 | M | `entity_script_decode_params` (`crt_atoi`) | `entity_script_format_command`, `entity_process_command` | - |
| +0x0c | arg_3 | M | `entity_script_decode_params` (0) | `entity_script_format_command`, `entity_process_command` | - |
| +0x10 | value_10 | M | `entity_script_decode_params` (30.0) | `entity_script_format_command`, `entity_process_command` | - |
| +0x14 | value_14 | M | `entity_script_decode_params` (1000.0) | `entity_script_format_command`, `entity_process_command` | - |
| +0x18 | value_18 | M | `entity_script_decode_params` (1.0) | `entity_script_format_command`, `entity_process_command` | - |

### 2ah. `S_entity_car_move_to_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `entity_script_decode_params` (`crt_atoi`) | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | frame_reg | H | `entity_script_decode_params` (`crt_atoi`) | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | flag_8 | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x0c | flag_c | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x10 | flag_10 | M | `entity_script_decode_params` (0) | `entity_script_format_command`, `entity_process_command` | - |

### 2ai. `S_kick_driver_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | route_goal_pos | H | `ai_action_new_kick_driver` (0, 666.0, 0), `entity_load_action_man`, `entity_action_tick` | `entity_action_tick` | - |
| +0x0c | abandon_dist_sq | H | `ai_action_new_kick_driver` (`abandon_dist * abandon_dist`), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x10 | seat_dist_sq | H | `ai_action_new_kick_driver` (`seat_dist * seat_dist`), `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | measured in the ground plane |
| +0x14 | route_filter | H | `ai_action_new_kick_driver`, `entity_load_action_man` | `entity_save_action_man`, `entity_action_tick` | - |
| +0x18 | state | H | `ai_action_new_kick_driver` (0), `entity_load_action_man`, `entity_action_tick` | `entity_save_action_man`, `entity_action_tick` | state 2 takes its start time from the action's `time_ms` |
| +0x1c | car | H | `ai_action_new_kick_driver` (the occupant's `vehicle_link` when its kind is `KIND_C_car`, else 0), `entity_action_tick` | `entity_load_action_man`, `entity_action_tick`, `entity_save_action_man` | - |
| +0x20 | occupant | H | `ai_action_new_kick_driver` (its first argument) | `entity_load_action_man`, `entity_action_tick`, `entity_save_action_man`, `entity_ai` | - |
| +0x24 | path | H | `ai_action_new_kick_driver` (its path argument), `entity_action_tick` | `entity_action_tick` | - |

### 2aj. `S_flags_and_stuck_ms`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | - | - | - |
| +0x02 | stuck_ms | H | `entity_action_tick` | `entity_action_tick` | - |

### 2ak. `S_aim_pose_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | target | H | `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |

### 2al. `S_open_door_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | door | H | `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |

### 2am. `S_car_stop_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | goal_pos | H | `ai_action_new_car_stop`, `ai_action_new_car_aim` | `entity_action_tick`, `entity_ai` | - |
| +0x0c | state | H | `ai_action_new_car_stop`, `ai_action_new_car_aim`, `entity_action_tick` | `entity_action_tick` | - |
| +0x10 | retry_ms | H | `ai_action_new_car_stop`, `ai_action_new_car_aim`, `entity_action_tick` | `entity_action_tick` | - |
| +0x14 | route_filter | H | `ai_action_new_car_stop`, `ai_action_new_car_aim` | `entity_action_tick` | - |
| +0x18 | path | H | `ai_action_new_car_stop`, `ai_action_new_car_aim`, `entity_action_tick` | `entity_action_tick` | - |
| +0x1c | car | H | `ai_action_new_car_stop`, `ai_action_new_car_aim` | `entity_action_tick`, `entity_ai` | - |

### 2an. `S_police_call_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | deadline_ms | H | `ai_action_new_police_call`, `entity_action_tick` | `entity_action_tick` | - |
| +0x04 | recheck_ms | H | `ai_action_new_police_call`, `entity_action_tick` | `entity_action_tick` | - |
| +0x08 | telephone_idx | H | `ai_action_new_police_call`, `entity_action_tick` | `entity_action_tick` | - |
| +0x0c | state | H | `ai_action_new_police_call`, `entity_action_tick` | `entity_action_tick` | - |
| +0x10 | route_filter | H | `ai_action_new_police_call` | `entity_action_tick` | - |
| +0x14 | path | H | `ai_action_new_police_call`, `entity_action_tick` | `entity_action_tick` | - |
| +0x18 | approach_pos | H | `ai_action_new_police_call` | `entity_action_tick` | - |
| +0x24 | receiver_pos | H | `ai_action_new_police_call` | `entity_action_tick` | - |

### 2ao. `S_entity_move_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | node_id | M | `entity_script_decode_params` | `entity_process_command` | - |
| +0x08 | run | M | `entity_script_decode_params` | `entity_process_command` | - |

### 2ap. `S_entity_play_anim_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | name | M | `entity_script_decode_params` | `entity_process_command` | - |
| +0x40 | length_float_reg | M | `entity_script_decode_params` | `entity_process_command` | - |
| +0x44 | simple | M | `entity_script_decode_params` | `entity_process_command` | - |

### 2aq. `S_entity_set_state_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | state | M | `entity_script_decode_params` | `entity_process_command` | - |
| +0x04 | substate | M | `entity_script_decode_params` | `entity_process_command` | - |
| +0x08 | unread_8 | U | `entity_script_decode_params` | `entity_script_format_command` | only printed |
| +0x0c | time | M | `entity_script_decode_params` | `entity_process_command` | - |

### 2ar. `S_entity_debug_graphs_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | mode | M | `entity_script_decode_params` | - | - |
| +0x04 | on | M | `entity_script_decode_params` | - | - |

### 2as. `S_entity_action_car_jump_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | repeat | M | `entity_script_decode_params` | `entity_process_command` | - |

### 2at. `S_entity_look_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2au. `S_entity_use_car_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | seat_idx | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2av. `S_entity_find_corner_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2aw. `S_entity_action_move_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | node_id | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | route_flags | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2ax. `S_entity_action_follow_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | flags | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | frame_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x0c | distance | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2ay. `S_entity_enter_door_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | close | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2az. `S_entity_action_runaway_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | flags | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | distance | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2ba. `S_entity_action_side_look_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | arg_4 | U | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bb. `S_entity_action_back_look_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | arg_0 | U | `entity_script_decode_params` | `entity_script_format_command` | - |

### 2bc. `S_entity_run_closer_to_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | target_dist | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | tolerance_dist | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bd. `S_entity_blind_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | on | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2be. `S_entity_move_to_frame_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | frame_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | flags | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | arg_8 | U | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bf. `S_entity_get_state_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | float_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bg. `S_entity_box_take_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | box_group | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bh. `S_entity_use_detector_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bi. `S_entity_lock_state_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | state | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | substate | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | mode | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x0c | time | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bj. `S_entity_turn_back_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bk. `S_entity_group_new_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | float_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bl. `S_entity_group_del_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | float_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bm. `S_entity_block_checkpoint_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | node_id | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bn. `S_entity_shut_up_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | on | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bo. `S_entity_watch_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | target_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | float_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x0c | min_dot | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x10 | max_distance | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bp. `S_entity_group_add_car_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | float_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | speed_percent | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2bq. `S_entity_group_attack_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | float_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | actor_reg | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2br. `S_look_around_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | period_ms | H | `entity_load_action_man` | `entity_action_tick` | - |
| +0x04 | unk_04 | U | `entity_load_action_man` | `entity_save_action_man` | - |
| +0x08 | unk_08 | U | `entity_load_action_man` | `entity_load_action_man`, `entity_save_action_man` | - |
| +0x0c | path | H | `entity_load_action_man` (0) | `ai_action_destroy_action` | - |

### 2bs. `S_search_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | target_pos | H | `ai_action_new_search`, `entity_load_action_man` | `entity_action_tick` | - |
| +0x0c | exact_pos | H | `ai_action_new_search`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x18 | range_sq | H | `ai_action_new_search`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x1c | idle_until_ms | H | `ai_action_new_search`, `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x20 | state | H | `ai_action_new_search`, `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x24 | route_filter | H | `ai_action_new_search`, `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x28 | since_side_look_ms | H | `ai_action_new_search`, `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x2c | since_back_look_ms | H | `ai_action_new_search`, `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x30 | path | H | `ai_action_new_search`, `entity_load_action_man`, `entity_action_tick` | `entity_action_tick` | - |

### 2bt. `S_strafe_him_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | `ai_action_new_strafe_him`, `entity_load_action_man`, `entity_action_tick` | `entity_action_tick` | - |
| +0x04 | deadline_ms | H | `ai_action_new_strafe_him`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |
| +0x08 | target | H | `ai_action_new_strafe_him`, `entity_load_action_man` | `entity_action_tick`, `entity_save_action_man` | - |

### 2bu. `S_strafe_beware_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | area | H | `ai_action_new_strafe_beware`, `entity_load_action_man` | `entity_action_tick` | - |
| +0x28 | flags | H | `ai_action_new_strafe_beware`, `entity_load_action_man`, `entity_action_tick` | `entity_action_tick` | - |
| +0x2c | deadline_ms | H | `ai_action_new_strafe_beware`, `entity_load_action_man` | `entity_action_tick` | - |

### 2bv. `U_move_to_car_flags`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | all | H | `ai_action_new_move_to_car`, `entity_action_tick` | `entity_action_tick`, `entity_ai` | - |
| +0x00 | part | H | `entity_action_tick` | `entity_action_tick` | - |

### 2bw. `U_ai_action_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | move | H | `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_load_action_man` | - |
| +0x00 | blocked_way | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | side_look | H | `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_load_action_man` | - |
| +0x00 | back_look | H | `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_load_action_man` | - |
| +0x00 | unlink | H | `entity_action_tick` | `entity_action_tick` | - |
| +0x00 | freeze | H | `entity_action_tick` | `entity_action_tick` | - |
| +0x00 | jump | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | look_around | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | strafe | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | search | H | `entity_action_tick`, `entity_load_action_man` | `entity_action_tick`, `entity_load_action_man` | - |
| +0x00 | strafe_beware | H | `entity_action_tick` | `entity_action_tick`, `entity_load_action_man` | - |
| +0x00 | fire | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | strafe_him | H | `entity_action_tick` | `entity_action_tick`, `entity_load_action_man` | - |
| +0x00 | step_away | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | follow_in_rail | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | corner_look | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | corner_cover_fire | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | corner_fire | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | corner_take_pos | H | `entity_action_tick` | `entity_action_tick` | - |
| +0x00 | normal_fight | H | `entity_action_tick` | `entity_action_tick` | - |
| +0x00 | police_action | H | `entity_action_tick` | `entity_action_tick` | - |
| +0x00 | move_to_car | H | `entity_action_tick` | `entity_action_tick` | - |
| +0x00 | kick_driver | H | `entity_action_tick` | `entity_action_tick` | - |
| +0x00 | follow | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | turn_to | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | aim_pose | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | open_door | H | `entity_load_action_man` | `entity_load_action_man` | - |
| +0x00 | run_closer_to | H | `entity_load_action_man` | `entity_load_action_man` | - |

### 2bx. `E_ai_tick_result` — the return of `entity_action_tick` and `last_tick_result`

A 4-byte enum. The names are this project's, from what `entity_actions_tick` does with each value.
An action other than the top job counts only as finished or not.

| Value | Name | Meaning |
|---|---|---|
| 0 | `AI_TICK_JOB_ONLY` | the job goes on; no helper action is ticked |
| 1 | `AI_TICK_DONE` | the action is finished and is retired |
| 2 | `AI_TICK_WITH_HELPERS` | the job goes on; its modifiers and then its idles are ticked |
| 3 | `AI_TICK_WITH_MODIFIERS` | the job goes on; only its modifiers are ticked |

### 2by. `E_ai_tick_mode` — the `mode` parameter of `entity_action_tick`

A 4-byte enum: the list the ticked action comes from. The names are this project's.

| Value | Name | Passed for |
|---|---|---|
| 0 | `AI_TICK_MODE_JOB` | the top job |
| 1 | `AI_TICK_MODE_IDLE` | an entry of the idles list |
| 2 | `AI_TICK_MODE_MODIFIER` | an entry of the modifiers list |

### 2bz. `E_entity_event` — the events of `entity_dispatch_event`

A 4-byte enum, also the event parameter of `ai_logs_event` and `police_action_broadcast_event`. The names are
this project's. `0x19` and `0x1a` have no sender and no effect.

| Value | Name | Sent by | Meaning |
|---|---|---|---|
| 0x00 | `ENTITY_EVENT_HIT` | `entity_hit` | the NPC was hit |
| 0x01 | `ENTITY_EVENT_FRIEND_HIT` | `entity_process_command`, `ai_group_process_events`, `traffic_car_spawn_mafia_pursuit_car` | logged as a hit on a friend; the script and group senders use it to turn the NPC against an actor |
| 0x02 | `ENTITY_EVENT_ENEMY_HIT` | `entity_cb_hit_info` | the NPC hit an enemy |
| 0x03 | `ENTITY_EVENT_SIGHT_GAINED` | `ai_sensors_new_visual_contact` | sight of the actor gained |
| 0x04 | `ENTITY_EVENT_SIGHT_LOST` | `ai_sensors_cancel_visual_contact` | sight of the actor lost |
| 0x05 | `ENTITY_EVENT_SOUND_TYPE_2` | `ai_sensors_new_sound_contact` | a new sound contact of type 2 |
| 0x06 | `ENTITY_EVENT_SOUND_TYPE_1` | `ai_sensors_new_sound_contact` | a new sound contact of type 1 |
| 0x07 | `ENTITY_EVENT_PATH_BLOCKED` | `ai_path_revalidate_for_actor` | the NPC's own way is blocked by the actor |
| 0x08 | `ENTITY_EVENT_STEP_ASIDE` | `entity_action_tick`, `human_movement_intern`, the three detour searches, `ai_path_revalidate_for_actor` | the actor asks the NPC to step aside |
| 0x09 | `ENTITY_EVENT_STRAFE` | - | strafe for 1000 ms |
| 0x0a | `ENTITY_EVENT_GAME_INIT` | `entity_game_init` | sent with the NPC itself; no effect |
| 0x0b | `ENTITY_EVENT_SCENT` | `entity_action_tick`, `entity_process_command`, `ai_group_send_sniff_event`, `ai_fight_manager_tick` | a scent blob; the NPC consumes it |
| 0x0c | `ENTITY_EVENT_LEAVE_SQUAD` | `police_action_tick`, `entity_ai` | leave the squad: all actions dropped, then as `ENTITY_EVENT_RELEASED` |
| 0x0d | `ENTITY_EVENT_GUN_RESPONSE` | `police_board_raise_gun_escalation`, `police_board_promote_gun_escalation`, `entity_ai` | answer the suspect in the gun tier |
| 0x0e | `ENTITY_EVENT_HANDCUFFS_RESPONSE` | `police_board_raise_handcuffs_escalation`, `police_board_promote_handcuffs_escalation`, `entity_ai` | answer the suspect in the handcuffs tier |
| 0x0f | `ENTITY_EVENT_LEAVE_CAR` | `police_action_tick`, `police_action_dispatch_officer_commands`, `police_action_on_vehicle_lost` | get out of the car: `ai_substate` 5 |
| 0x10 | `ENTITY_EVENT_BOARD_CAR` | `police_action_tick`, `police_action_dispatch_officer_commands` | get into the squad's car: `ai_substate` 4 |
| 0x11 | `ENTITY_EVENT_RETURN_TO_CAR` | `police_action_disband`, `police_action_tick`, `entity_ai`, `entity_action_tick` | go back to the squad's car: `ai_substate` 8; without one as `ENTITY_EVENT_LEAVE_SQUAD` |
| 0x12 | `ENTITY_EVENT_PHONE` | `police_action_tick` | go to a phone and call the police: `ai_substate` 9 |
| 0x13 | `ENTITY_EVENT_RELEASED` | `police_manager_tick` | released from the squad: bit 8 of `flags` |
| 0x14 | `ENTITY_EVENT_MARK_ENEMY` | `entity_spawn_police_response` | the actor's log gets `relation` 1 |
| 0x15 | `ENTITY_EVENT_THROWN_FROM_CAR` | `human_do_throw_occupant_from_car` | thrown out of a car; logged as two hits of 25.0 |
| 0x16 | `ENTITY_EVENT_CORPSE_SEEN` | `ai_vis_logs_tick` | a corpse was seen |
| 0x17 | `ENTITY_EVENT_CALLOUT` | `police_board_broadcast_for_target` | another officer called out to the same suspect |
| 0x18 | `ENTITY_EVENT_SUSPECT_ARMED` | - | raises the squad to the gun tier when the event names its target |
| 0x1b | `ENTITY_EVENT_IN_LINE_OF_FIRE` | `entity_can_safe_shoot` | the NPC stands in a shooter's line of fire |

### 2ca. `E_entity_weapon_state` — the values of `weapon_state` (`+0x11e8`)

A 4-byte enum. The names are this project's. No store of 1 or 2 is found; `entity_weapon_choose` handles both.

| Value | Name | Writer(s) | Meaning |
|---|---|---|---|
| 0 | `WEAPON_STATE_NONE` | `entity_game_init` | nothing chosen yet |
| 1 | `WEAPON_STATE_TO_MELEE` | - | put the gun away and take a melee weapon, else empty hands |
| 2 | `WEAPON_STATE_TO_GUN` | - | take a gun that has ammunition |
| 3 | `WEAPON_STATE_MELEE` | `entity_weapon_choose`, `entity_equip_weapon_by_id` | a melee weapon or empty hands |
| 4 | `WEAPON_STATE_GUN` | `entity_weapon_choose`, `entity_equip_weapon_by_id` | a gun |
| 6 | `WEAPON_STATE_NO_GUN` | `entity_weapon_choose` | a gun was asked for and none has ammunition |

### 2cb. `U_segment_or_guid`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | segment | H | `entity_save_action_man` | `entity_save_action_man` | - |
| +0x00 | guid | H | `entity_save_action_man` | `entity_save_action_man` | - |

### 2cc. `E_police_response` — the `response` of `entity_spawn_police_response`

A 4-byte enum; the value also becomes `ai_substate` in AI state 6. The names are this project's.

| Value | Name | Sent by | Meaning |
|---|---|---|---|
| 1 | `POLICE_RESPONSE_BARRICADE` | `police_board_create_and_engage` | roadblock squad: a barricade-fight job on the target |
| 2 | `POLICE_RESPONSE_GUN_ON_FOOT` | `police_board_create_and_engage`, `entity_dispatch_event` | gun tier, the officer is on foot |
| 3 | `POLICE_RESPONSE_GUN_IN_CAR` | `police_board_create_and_engage`, `entity_dispatch_event` | gun tier, the officer is in a car |
| 6 | `POLICE_RESPONSE_ARREST_IN_CAR` | `police_board_create_and_engage`, `entity_dispatch_event` | fine or handcuffs tier in a car; drops all actions |
| 7 | `POLICE_RESPONSE_ARREST_ON_FOOT` | `police_board_create_and_engage`, `entity_dispatch_event`, `entity_ai` | fine or handcuffs tier on foot: a police-action job on the target |

### 2cd. `S_hostile_coverage_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | coverage | H | `ai_action_new_hostile_coverage` | `ai_action_new_hostile_coverage`, `entity_action_tick` | - |
| +0x5c | look_dir | H | `ai_action_new_hostile_coverage`, `entity_action_tick` | `entity_action_tick` | - |
| +0x68 | next_look_ms | H | `ai_action_new_hostile_coverage`, `entity_action_tick` | `entity_action_tick` | the factory adds 500 ms, the tick the period and a random part |
| +0x6c | look_period_ms | H | `ai_action_new_hostile_coverage` | `entity_action_tick` | - |
| +0x70 | look_dir_index | H | `ai_action_new_hostile_coverage` (0x29a), `entity_action_tick` | `entity_action_tick` | - |
| +0x74 | state | H | `ai_action_new_hostile_coverage` (4), `entity_action_tick` | `entity_action_tick` | - |
| +0x78 | look_dot | H | `entity_action_tick` | `entity_action_tick` | not written by the factory |
| +0x7c | entity | H | `ai_action_new_hostile_coverage` | - | - |
| +0x80 | targets | H | `ai_action_new_hostile_coverage` | `entity_action_tick`, `ai_action_destroy_action` | the destroy function frees the vector |

### 2ce. `S_car_jump_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | `ai_action_new_car_jump` | `entity_action_tick` | - |
| +0x04 | last_check_ms | H | `ai_action_new_car_jump` (0), `entity_action_tick` | `entity_action_tick` | - |
| +0x08 | unread_08 | U | - | - | - |
| +0x0c | unread_0c | U | - | - | - |

### 2cf. `ai_substate_lock`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | state | H | `entity_lock_substate`, `entity_unlock_substate`, `entity_load_state` | `entity_has_locked_substate`, `entity_lock_substate`, `entity_unlock_substate`, `entity_save_state` | both writers of a row search it by this field |
| +0x04 | substate | H | `entity_lock_substate`, `entity_unlock_substate`, `entity_load_state` | `entity_has_locked_substate`, `entity_unlock_substate` | - |
| +0x08 | force_range | H | `entity_lock_substate`, `entity_unlock_substate`, `entity_load_state` | `entity_has_locked_substate`, `entity_unlock_substate` | a row of state 2 is used only while this is below 1e6 |

### 2cg. `S_entity_look_to_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | target | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2ch. `S_entity_talk_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | speaker_reg | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | string_id | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | playback_options | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | the `speech_mode` of `speech_channel_speak_line`, an `E_speech_mode` (`structs/speech.md` §2c) |

### 2ci. `S_entity_compare_owner_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | same_label | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | other_label | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2cj. `S_entity_move_to_car_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | seat_idx | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | run | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2ck. `S_entity_text_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | text | H | `entity_script_decode_params` | `entity_script_format_command` | - |

### 2cl. `S_entity_action_fire_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | range | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2cm. `S_entity_use_railway_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | radius_sq | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2cn. `S_entity_box_goto_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | box_group | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | goal_radius | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2co. `S_entity_step_away_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `entity_script_decode_params` | `entity_process_command` | - |

### 2cp. `S_entity_action_strafe_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | `entity_script_decode_params` | `entity_process_command` | - |
| +0x04 | limit | M | `entity_script_decode_params` | `entity_process_command` | - |

### 2cq. `S_entity_action_jump_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | `entity_script_decode_params` | `entity_process_command` | - |

### 2cr. `S_entity_kick_driver_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `entity_script_decode_params` | `entity_process_command` | - |

### 2cs. `S_entity_group_add_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | float_reg | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | actor_reg | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x08 | role | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2ct. `S_entity_naserse_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |
| +0x04 | strength | M | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2cu. `S_entity_podvadim_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | on | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2cv. `S_entity_phone_call_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | telephone_index | H | `entity_script_decode_params` | `entity_process_command` | - |

### 2cw. `S_entity_na_prdeli_vaute_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | on | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2cx. `S_entity_follow_player_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | on | H | `entity_script_decode_params` | `entity_script_format_command`, `entity_process_command` | - |

### 2cy. `U_entity_script_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | words | H | `entity_script_decode_params` | - | - |
| +0x00 | talk | H | `entity_script_decode_params` | - | - |
| +0x00 | use_car | H | `entity_script_decode_params` | - | - |
| +0x00 | move_to_car | H | `entity_script_decode_params` | - | - |
| +0x00 | car_move_to | H | `entity_script_decode_params` | - | - |
| +0x00 | action_move | H | `entity_script_decode_params` | - | - |
| +0x00 | follow | H | `entity_script_decode_params` | - | - |
| +0x00 | enter_door | H | `entity_script_decode_params` | - | - |
| +0x00 | fire | H | `entity_script_decode_params` | - | - |
| +0x00 | use_railway | H | `entity_script_decode_params` | - | - |
| +0x00 | runaway | H | `entity_script_decode_params` | - | - |
| +0x00 | run_closer_to | H | `entity_script_decode_params` | - | - |
| +0x00 | blind | H | `entity_script_decode_params` | - | - |
| +0x00 | box_goto | H | `entity_script_decode_params` | - | - |
| +0x00 | box_take | H | `entity_script_decode_params` | - | - |
| +0x00 | strafe | H | `entity_script_decode_params` | - | - |
| +0x00 | kick_driver | H | `entity_script_decode_params` | - | - |
| +0x00 | group_add | H | `entity_script_decode_params` | - | - |
| +0x00 | naserse | H | `entity_script_decode_params` | - | - |
| +0x00 | shut_up | H | `entity_script_decode_params` | - | - |
| +0x00 | podvadim | H | `entity_script_decode_params` | - | - |
| +0x00 | watch | H | `entity_script_decode_params` | - | - |
| +0x00 | group_add_car | H | `entity_script_decode_params` | - | - |
| +0x00 | na_prdeli_vaute | H | `entity_script_decode_params` | - | - |
| +0x00 | follow_player | H | `entity_script_decode_params` | - | - |

### 2cz. `S_text_guard`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | unused | M | `entity_script_decode_params`, `text_guard_dtor` | `text_guard_dtor` | only freed |
| +0x04 | text | H | `entity_script_decode_params`, `text_guard_dtor` | `text_guard_dtor` | only freed |

### 2da. `U_script_decode_slot`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | node_pos | H | `entity_script_decode_params` | `entity_script_decode_params` | - |
| +0x00 | guard | H | `entity_script_decode_params` | - | - |

### 2db. `U_script_slot_wide`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | word | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | value | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | actor | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | action | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | wide | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | number | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | words | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | methods | H | `entity_process_command` | `entity_process_command` | - |

### 2dc. `U_script_slot`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | word | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | value | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | memory | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | human | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | railway | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | panel | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | methods | H | `entity_process_command` | `entity_process_command` | - |

### 2dd. `U_script_vector_slot`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | officers | H | `entity_process_command` | `entity_process_command` | - |
| +0x00 | line_hits | H | `entity_process_command` | `entity_process_command` | - |

### 2de. `U_entity_ai_slot`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | dir | H | `entity_ai` | `entity_ai` | - |
| +0x00 | word | H | `entity_ai` | `entity_ai` | - |
| +0x00 | wide | H | `entity_ai` | `entity_ai` | - |
| +0x00 | words | H | `entity_ai` | `entity_ai` | - |
| +0x00 | actions | H | `entity_ai` | `entity_ai` | - |
| +0x00 | kick_driver | H | `entity_ai` | `entity_ai` | - |

### 2df. `U_entity_ai_frame_time`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | ms | H | `entity_ai` | `entity_ai` | - |
| +0x00 | range | H | `entity_ai` | `entity_ai` | - |
| +0x00 | is_odd | H | `entity_ai` | `entity_ai` | - |
| +0x00 | squad | H | `entity_ai` | `entity_ai` | - |

### 2dg. `E_script_lock_mode` — the `mode` of script command LOCKSTATE

A 4-byte enum. The names are this project's. `entity_process_command` runs one arm per value; a larger value does nothing.

| Value | Name | Writer(s) | Meaning |
|---|---|---|---|
| 0 | `SCRIPT_LOCK` | `entity_script_decode_params` | lock the substate |
| 1 | `SCRIPT_LOCK_CLEAR` | `entity_script_decode_params` | clear the action queues, then lock the substate |
| 2 | `SCRIPT_UNLOCK` | `entity_script_decode_params` | remove the lock of the state |

## 3. Method family

Coverage: of the **110** PS2 `8C_entity` methods, **102** are in the tables below — 93 CONFIRMED
twins (including the three savegame adjustor thunks), 2 STRUCTURAL, 1 `inlined` (`actionTick_2`)
and 6 base stubs — and **8** have no PC function and are listed in §9. The `@3056@__dt__`
thunk is not one of the 110 (³). A further **12** `entity_*` PC functions have no PS2 twin,
and §3a / §3d hold the translation unit's static-init code and free helpers (§8).

The PC cluster `[0x00410000, 0x00437000)` holds **216** true function starts against these 110
methods — a block of roughly 50 `vec2_*` / `vec3_*` / HUD / freeride helpers is emitted straight
through the middle of the C_entity code, and the `entity_dtor → entity_force_ai` gap alone is PC 85
against PS2 28. Emission order is nevertheless monotone between the builds.

Every C_entity lifecycle method calls its `C_human` **parent** — an unambiguous, build-independent
signal, and the lever that anchors the lifecycle block of this table.

### 3a. Construction & destruction

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0040f700 | `crt_static_init_guard_0040f700` | the translation unit | - | - | - | the unit's `.CRT$XCU` dynamic initializer: sets bit 0 of `0x006f9ae0` and tail-jumps to the registrar below |
| 0x0040f720 | `crt_atexit_register_0040f720` | the translation unit | - | - | - | registers the shared do-nothing unit destructor `crt_atexit_noop_dtor_0060b700` with `atexit` |
| 0x0040f740 | `vec_up_00655208_static_init` | `g_vec_up_00655208` | - | - | - | static initialiser of the constant up-vector `(0, 1.0, 0)` |
| 0x004114d0 | `entity_ctor` | instance | `__ct__8C_entityFv` | 0x00311300 | CONFIRMED | kind = 0x1b, vtable `0x0063b488` |
| 0x00411620 | `entity_scalar_deleting_dtor` | instance | - | - | - | MSVC scalar-deleting destructor, vtable slot 16 ¹ |
| 0x00411640 | `entity_dtor` | instance | `__dt__8C_entityFv` | 0x00311490 | CONFIRMED | base dtor |
| 0x004255a0 | `dir8_unit_xz_006551a8_static_init` | `g_dir8_unit_xz_006551a8` | - | - | - | fills this unit's copy of the normalised 8-direction table, the same 24 constants as the copy at `0x006550d8` |
| 0x0043abe0 | `dword_vec_copy_ctor` | a vector of dwords (`{alloc, begin, end, cap}`) | - | - | - | copy constructor: allocates a buffer at exact capacity and copies the leading byte and each dword |
| 0x0043b030 | `program_base_thunk_entity_scalar_deleting_dtor` | instance | `@3056@__dt__8C_entity` | - | CONFIRMED | MI adjustor thunk: `C_program*` → `C_entity*`, then jump ³ |

### 3b. Accessors

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x004257a0 | `entity_clear_act_state` | - | - | - | stores `HUMAN_ACT_NONE` to `act_state` `+0x78`; 6 callsites |
| 0x004257b0 | `entity_set_act_state_shock` | - | - | - | stores `HUMAN_ACT_SHOCK` to `act_state` `+0x78`; 2 callsites |
| 0x004258b0 | `entity_get_program` | `GetProgram__8C_entityFv` | 0x0034b140 | CONFIRMED | a real virtual getter returning `this + 0xaa8` — §4 |
| 0x00425b60 | `entity_get_human_type_group` | - | - | - | returns `human_type_group` `+0xf4c`, an `E_human_type_group` (§2c) |
| 0x00425b70 | `entity_get_ai_vis_logs` | - | - | - | returns `this + 0xb04`, the `ai_vis_logs` sub-object |
| 0x00425b80 | `entity_get_ai_sensors` | - | - | - | returns `this + 0xbb4`, the `ai_sensors` sub-object; 32 callsites |
| 0x00425b90 | `entity_get_ai_logs` | - | - | - | returns `this + 0xe88`, the `ai_logs` sub-object; 11 callsites |
| 0x00425ba0 | `entity_get_ai_fight_modes` | - | - | - | returns `this + 0xf64`, the `ai_fight_modes` sub-object; 32 callsites, 31 of them in `entity_action_tick` |
| 0x00432ea0 | `entity_weapon_get_max_range` | `WeaponGetMaxRange__8C_entityFv` | 0x0033f840 | CONFIRMED | getter for `+0x11d4`; consumer-proven a range |
| 0x00432eb0 | `entity_weapon_get_best_range` | `WeaponGetBestRange__8C_entityFv` | 0x0033f850 | CONFIRMED | getter for `+0x11d8` |
| 0x00432ec0 | `entity_weapon_get_spread` | `WeaponGetRozptyl__8C_entityFv` | 0x0033f860 | CONFIRMED | getter for `+0x11dc` (*rozptyl* = spread) |
| 0x00432ed0 | `entity_weapon_get_reload_need` | `WeaponGetReady__8C_entityFv` | 0x0033f870 | CONFIRMED | getter for `+0x11e0`; 0 = plenty of rounds, 1 = empty magazine |
| 0x00432ee0 | `entity_weapon_is_armed` | `WeaponIsArmed__8C_entityFv` | 0x0033f880 | CONFIRMED | **byte** getter for `+0x11ec` (`undefined1` on both) |

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x004117a0 | `entity_init` | `Init__8C_entityFP9I3D_frame` | 0x00311650 | CONFIRMED | thin override forwarding to the `C_human` parent (`human_init` ×1 ↔ `Init__7C_human` ×1). **The parent call is the decisive class signal for this whole family** |
| 0x004117c0 | `entity_duplicate_from` | `DuplicateFrom__8C_entityFP7C_actor` | 0x00311670 | CONFIRMED | parent `human_duplicate_from`, then duplicates the script VM (`program_duplicate_from` ↔ `DuplicateProgramFrom__9C_program`) |
| 0x00411800 | `entity_game_init` | `GameInit__8C_entityFv` | 0x003116c0 | CONFIRMED | the real construction step: parent `human_game_init`, then inits the AI sub-objects (§7) — C_program, `ai_vis_logs_init`, `ai_sensors_init`, `ai_character_init`, `ai_logs_init`. Two exact counts: `program_is_event_id` ×2; `rand_range` ×2 ↔ `rnd__Fi` ×2 |
| 0x00411e80 | `entity_reset` | `Reset__8C_entityFv` | 0x00311bd0 | CONFIRMED | the FULL per-entity AI reset — re-inits every AI sub-object (vis_logs / sensors / character / logs inits, `ai_sensors_destroy`, action-manager clear, `human_do_crouched`, `human_pose_null_rotate`) |
| 0x00411fb0 | `entity_reset_state` | `ResetState__8C_entityFv` | 0x00311ca0 | CONFIRMED | the LIGHT reset, a strict subset of `entity_reset`. Exact 3:3 callee match (`ai_sensors_destroy`, `ai_vis_logs_init`, action-manager clear). `ai_sensors_destroy` leaves the sensors in their post-init state: it writes every field `ai_sensors_init` writes, frees each slot's buffer first and keeps the owner pointer, so no re-init is needed |
| 0x00412060 | `entity_game_done` | `GameDone__8C_entityFv` | 0x00311d10 | CONFIRMED | teardown: action-manager clear, the blocked-con list emptied, `ai_fight_modes_destroy`, `ai_sensors_destroy` (frees the scent blobs), parent `human_game_done`, `program_done`, and `use_record` removed from the usable-object registry |
| 0x00412100 | `entity_save_data` | `SaveData__8C_entityFP7C_chunk` | 0x00311de0 | CONFIRMED | writes the entity to a mission **.dta chunk** (not the savegame path). Exact 3:3: parent `human_save_data` + `dtaWrite` + `program_save_source_code` |
| 0x00412150 | `entity_load_data` | `LoadData__8C_entityFP7C_chunk` | 0x00311e60 | CONFIRMED | reads it back: parent `human_load_data` + `dtaSeek` + `dtaRead` + `program_load_source_code`. True extent 149 B |
| 0x004121f0 | `entity_collision` | `Collision__8C_entityF…` | 0x00311f30 | CONFIRMED | a 16-byte override forwarding to `human_collision`; C_entity adds nothing to collision handling |
| 0x00412200 | `entity_hit` | `Hit__8C_entityF10E_hit_type…` | 0x00311f40 | CONFIRMED | reaction to being hit: reset `ai_ghost`, parent `human_hit`, then read the attacker's KIND and special-case a CAR whose owner is the PLAYER or another `C_entity`; logs the attacker and drives the police response (sighting + gun/handcuffs escalation). Same kind gate, same constants **4 / 2 / 0x1b** in the same nesting order, plus `car_get_owner` ↔ `GetOwner__5C_car` |
| 0x00412410 | `entity_cb_hit_info` | `cbHitInfo__8C_entityF10E_hit_typefP7C_actor` | 0x00312240 | CONFIRMED | signature matches exactly: `(E_hit_type, float, C_actor*)` — a float in the middle slot is a strong discriminator |
| 0x00412480 | `entity_ai` | `AI__8C_entityFUi` | 0x00312300 | CONFIRMED | the **AI BRAIN** — the per-frame perceive→decide→act tick: perception + logs + event ring, target and weapon choice, then it builds an `ai_action` from the 35-strong factory family (§6), installs it and drives the action queue; also runs the entity's script program (`program_call_process` ×12). 8560 B. **Reached ONLY by virtual dispatch — vtable slot 13**: the sole absolute reference to its VA is at `0x0063b4bc` inside `g_entity_vt`, which is why it has zero textual callsites. Callee multiset matches with two exact counts (`CallProcess` ×12, `WeaponChoose` ×7) |
| 0x004145f0 | `entity_action_tick` | `actionTick__8C_entityFP9ai_actionUiUiPUi` | 0x00315040 | CONFIRMED | **singular** — advances ONE `ai_action`, switching on its type across **40 outer cases** in `0x00..0x2a` (`0x0f` unused). Exact signature `this + (ai_action*, uint, uint, uint*)`; the outer case set equals `actionTick ∪ actionTick_2` exactly; sole caller ×4, mode multiset {0,1,2,2} on both |
| - | - | `actionTick_2__8C_entityFP9ai_actionUiUiPUi` | 0x003201f0 | inlined | a **PS2-only source split** of `entity_action_tick`'s switch, not a distinct method: its sole caller is `actionTick`, which passes all 5 args through verbatim, and it handles the high type tail `0x1d..0x2a`. MSVC emitted all 40 cases as ONE function |
| 0x00425740 | `entity_is_tickable` | - | - | - | returns 1 when the entity is alive (`+0x5d`), its `movement_mode` (`+0x40c`) is 1, 2 or 9, and `+0x1b0` / `+0x1c8` are not both set; 7 callsites; `entity_actions_tick` has the test inlined three times |
| 0x004258c0 | `entity_actions_tick` | `actionsTick__8C_entityFUi` | 0x0032eaa0 | CONFIRMED | **plural** — the per-frame driver that ticks the entity's top job and, as its result asks (§2bx), the job's modifiers and idles. Sole caller of the singular tick; exactly 4 callsites; same mode multiset {0,1,2,2} on both builds |
| 0x00425bb0 | `entity_update` | `Update__8C_entityFUi` | 0x0032ef40 | CONFIRMED | the per-frame Update override: leaves a stale fight party, parent `human_update`, then makes every other entity release a switched-off NPC (`entity_invalidate_actor`) and takes one without a frame out of the police board, the AI groups, the follow groups and the fight parties. The parent-Update call is the decisive class signal |
| 0x00425cb0 | `entity_death` | `Death__8C_entityFv` | 0x0032f430 | CONFIRMED | **shared magic constant `0xea61`** on both builds in the same guard, plus the identical chain IsEventID → SetEvent → vtable → CallProcess → `ai_action` Clear → parent `human_death`. This diff exposed the whole `C_program` script-VM class on the PC side |
| 0x00425d30 | `entity_script_decode_params` | `DecodeParams__8C_entityFPcRQ29C_program13S_instruction` | 0x0032f580 | CONFIRMED | `this = +0xa9c` script VM; a C_entity **override** of the C_program virtual. Signature `(char*, S_instruction&)`; uses `__strcmpi` (the script language is case-insensitive), `__ftol`, `web_path_find_node_id` |
| 0x00427690 | `entity_script_decode_instruction` | `DecodeInstruction__8C_entityFPcRi` | 0x00332ab0 | CONFIRMED | `this = +0xa9c` script VM. 9744 B, with **0 direct `E8` callsites** — only ever reached through the vtable, and identified by slot position: its single `.rdata` reference is `0x0063b474`, the slot between `DecodeParams` and `Process` in C_entity's `C_program` base-subobject vtable (`0x0063b45c`..`0x0063b480`), mirroring the PS2 `@3056@` thunk address order. Both builds materialise the same ~4.3 KB command-descriptor table in a local stack frame; PC unrolls the copy, which is the whole size difference |
| 0x00429ca0 | `entity_script_format_command` | `DecompileCommand__8C_entityFiPc` | 0x00332c10 | CONFIRMED | `this = +0xa9c` script VM override; renders an instruction back to source text via `crt_sprintf` (`Enemy_UseCar_act(%i,…)`, `EntityMoveToFrame(%d,%f)`) |
| 0x0042a660 | `entity_process_command` | `Process__8C_entityFUi` | 0x003336b0 | CONFIRMED | `this = +0xa9c` the script-VM instruction processor for the 64 entity commands (§5); `this` is the program subobject (§4). Opens with the MSVC SEH prologue `64 a1 00 00 00 00` after NOP padding |
| 0x0042de60 | `entity_script_tick` | `scriptTick__8C_entityFUi` | 0x00338df0 | CONFIRMED | the per-frame SCRIPT tick — the branch of the brain that runs under script control, against `entity_actions_tick` for the action queue. Gated on `+0x5d` and `movement_mode` (`+0x40c`) ∈ {1,2,9}; also feeds the blocked-con list. Exact ×10 ↔ ×10 callsites from the confirmed `entity_ai` twin, and the only ×10 callee on either side |
| 0x0042e530 | `entity_get_sight_range` | `GetVisibleRange__8C_entityFv` | 0x00339580 | CONFIRMED | **SIGHT RANGE in world units** = the embedded `ai_character`'s sight stat × **200.0** (`add ecx,0xebc; call ai_character_get_sight; fmul [0x63b5f4]`). Consumer-proven a range: `ai_vis_logs_tick` compares it to inter-entity distance (×4 on both builds) |
| 0x0042e550 | `entity_get_hearing_sensitivity` | `GetHearQuality__8C_entityFv` | 0x003395b0 | CONFIRMED | **HEARING SENSITIVITY** — forwards to the embedded `ai_character`. Consumer proves *sensitivity*, not "quality": `sound_arena_update_entity_sound_contacts` registers a contact iff loudness > `1.05 − this` ⇒ higher = hears quieter sounds |
| 0x0042e560 | `entity_get_head_dir` | `GetHeadDir__8C_entityFv` | 0x003395c0 | CONFIRMED | head/look DIRECTION vec3 @ `+0x11b4`. Identical sibling of the next row — separated by **order** (lower offset + earlier VA on both builds), not by body |
| 0x0042e590 | `entity_get_head_pos` | `GetHeadPos__8C_entityFv` | 0x003395d0 | CONFIRMED | head POSITION — the eye/ear point perception is measured from — vec3 @ `+0x11c0`. Identical sibling — separated by order (higher offset + later VA on both builds) |
| 0x0042e5c0 | `entity_script_switch` | `ScriptSwitch__8C_entityFv` | 0x003395e0 | CONFIRMED | ×2 ↔ ×2 from the confirmed `entity_ai` twin, identical nesting and **byte-identical flag logic** `if (f & 0x200) f \|= 0x400` on `+0xf08` (§2b) |
| 0x0042e650 | `entity_force_ai` | `ForceAI__8C_entityFUiUiUif` | 0x003396a0 | CONFIRMED | force an AI action |
| 0x0042e7f0 | `entity_script_is_fake` | `isFakeScript__8C_entityFv` | 0x003398e0 | CONFIRMED | reads the `C_program` instruction vector (`+0xaac`/`+0xab0` = `program+0x10`/`+0x14`) and returns 1 when the pc is past the end = the script is a placeholder. There is no lock involved |
| 0x0042e8a0 | `entity_force_script` | `ForceScript__8C_entityFbb` | 0x00339a00 | CONFIRMED | forces the entity back under script control, abandoning its current `ai_action`. Shared event constant `3`; calls `isFakeScript`; `Do_ShockUp ↔ human_do_shock_up` |
| 0x0042e990 | `entity_script_callback` | `CallBack__8C_entityFQ29C_program11E_cb_action` | 0x00339b50 | CONFIRMED | `this = +0xa9c` **byte-identical** — the same magic constants `0x200` / `0xfffff1ff` on the same enum values 0/1 (`E_cb_action`, `structs/program.md` §2l), on `program+0x46c` = `+0xf08` (§2b) |
| 0x0042e9c0 | `entity_dispatch_event` | `Event__8C_entityFP7C_actorUiPv` | 0x00339c40 | CONFIRMED | delivers one `E_entity_event` (§2bz): `ai_logs_event` logs it, then the NPC acts on it |
| 0x00432550 | `entity_weapon_choose` | `WeaponChoose__8C_entityFv` | 0x0033eba0 | CONFIRMED | pick a weapon (AI); also ramps `+0x11e0` |
| 0x00432c50 | `entity_equip_weapon_by_id` | `WeaponChoose__8C_entityFUi` | 0x0033f5b0 | CONFIRMED | the **ID-taking overload**: same "weapon in hand ⇒ return 1" early-out through the inventory vector, same search, same return contract |
| 0x00432ef0 | `entity_weapon_get_info` | `WeaponGetInfo__8C_entityFv` | 0x0033f890 | CONFIRMED | writes the whole weapon band from the weapon-def record |
| 0x00432f60 | `entity_do_shoot_timed` | `Do_Shoot_Timed__8C_entityFbP8S_vectorP7C_actor` | 0x0033f920 | CONFIRMED | timed shot (calls C_human `Do_Shoot`) |
| 0x00433030 | `entity_weapon_timing_setup` | `WeaponTimingSetup__8C_entityFUi` | 0x0033fa20 | CONFIRMED | weapon timing setup |
| 0x00433170 | `entity_invalidate_actor` | `InvalidateActor__8C_entityFP7C_actor` | 0x0033fb60 | CONFIRMED | invalidate a referenced actor |
| 0x00433290 | `entity_rebind_neck_frame` | `InvalidateSelf__8C_entityFv` | 0x0033fcd0 | CONFIRMED | stores the model frame's child `"Neck"`, else `"neck"`, found by the frame vtable lookup, in `neck_frame` `+0x11cc`; `0xffff` is the lookup's last argument on both builds. Its only caller is `human_change_model` behind `if (kind == 0x1b)`, and the PS2 twin's caller guards the identical statement position the same way. Same two string literals in order, same retry-on-zero shape |
| 0x004332d0 | `entity_can_safe_shoot` | `CanSafeShoot__8C_entityFP7C_actorbb` | 0x0033fd50 | CONFIRMED | line-of-fire safety check |
| 0x00433910 | `entity_trace_human_scent` | `TraceHuman__8C_entityFP7C_humanP7ai_blob` | 0x00340570 | CONFIRMED | walks a human's **scent trail**: loops the target's `ai_blob_log` via `ai_blob_log_get_blob`, subtracting `blob.pos − frame.pos` per blob. Same frame fetch, same `& 0x20` staleness flag + `UpdateWMatrixProc`. The PS2 signature `(C_human*, ai_blob*)` is what identifies the loop subject as scent blobs. `structs/ai_blob_log.md` |
| 0x004339e0 | `entity_add_using_object` | `AddUsingObject__8C_entityFv` | 0x00340680 | CONFIRMED | registers the entity as a user of a `C_using_object`: script-event check, world-matrix refresh, dedup-ing push onto the user list. Reads its `+0x1230`..`+0x1258` band. Two exact callee matches (`program_is_event_id`, `UpdateWMatrixProc`) plus the field band and a forced position; its third callee pair is **refuted** (`using_object_add_object` is not `AddObject__14C_using_object`), so the row rests on two |
| 0x00433ab0 | `entity_switch_ai_state` | `StateSwitcher__8C_entityFv` | 0x00340740 | CONFIRMED | **the AI state machine.** Reads the strongest fear / anger / death / threat targets from `ai_logs`, checks the substate locks, then forces an AI state via `entity_force_ai` (×12) or returns control to the script; caches the target picks at `+0x127c`/`+0x1280`. Three exact call-count matches on independently confirmed twins |
| 0x004340c0 | `entity_spawn_police_response` | `SpawnPolice__8C_entityFP7C_humanUiUifUi` | 0x00341140 | CONFIRMED | builds the whole police AI response: forces AI states (×5), installs police / barricade-fight / car-jump actions, sets the fight-mode enemy, dispatches an entity event. **Seven exact call-counts.** It also **seeds a smell contact** (`ai_blob_log_get_blob` → `ai_sensors_build_smell_contact_from_blob` → `ai_sensors_new_smell_contact` → free) — the same chain `ai_sensors_cancel_visual_contact` runs on losing sight |
| 0x004342b0 | `entity_lock_substate` | `LockSubstate__8C_entityFUiUifUib` | 0x00341400 | CONFIRMED | upsert into the `std::vector<ai_substate_lock>` at `+0x10b8`; commits `state` to `+0x10c4` when its trailing bool is set. Same find→erase→insert shape; 6 params on both; PC's trailing `char` = PS2's `b`. PS2's `insert__…<ai_substate_lock>` template argument names the row type |
| 0x00434550 | `entity_unlock_substate` | `UnlockSubstate__8C_entityFUi` | 0x003414e0 | CONFIRMED | find the lock row for `state` and erase it. PC inlines the vector erase (shift-down + `end -= 0xc`); PS2 calls `erase__…<ai_substate_lock>` |
| 0x004345e0 | `entity_has_locked_state` | `hasLockedState__8C_entityFv` | 0x00341550 | CONFIRMED | **byte-identical**: `return *(this+0x10c4) != 0x29a` — the shared magic 0x29a (=666) "no lock" sentinel. Generic substate locking, not pursuit-specific |
| 0x004345f0 | `entity_has_locked_substate` | `hasLockedSubstate__8C_entityFUiPUiPf` | 0x00341560 | CONFIRMED | is AI state `state` locked, and if so hand back the row's `substate` and `force_range` (both out-params NULL-checked). Identical: stride 0xc, key at row+0, outputs at row+4/+8, same 0/1 return. PS2's signature `(uint, uint*, float*)` types the payload |
| 0x00434680 | `entity_get_group_position` | `GetGroupPosition__8C_entityFP7C_actorP8S_vector` | 0x003415f0 | CONFIRMED | returns an actor's position **only if this entity can see it**. Exact 2:2: `ai_sensors_can_see` ↔ `isVisible__10ai_sensors` + `UpdateWMatrixProc` |
| 0x004346e0 | `entity_mem_write` | `MemWrite__8C_entityFPPvPvUiUi` | 0x00341670 | CONFIRMED | the byte-level write primitive the whole SaveGame chain is built on ² |
| 0x00434720 | `entity_mem_read` | `MemRead__8C_entityFPPvPvUiUi` | 0x003416c0 | CONFIRMED | the byte-level read primitive ² |
| 0x00434760 | `entity_get_vis_logs_size` | `GetVisLogsSize__8C_entityFv` | 0x00341710 | CONFIRMED | **constant 0x184** ² |
| 0x00434770 | `entity_save_vis_logs` | `SaveVisLogs__8C_entityFPPv` | 0x00341720 | CONFIRMED | VIS-LOGS block; field band `+0xb14`/`+0xba4` ² |
| 0x00434840 | `entity_load_vis_logs` | `LoadVisLogs__8C_entityFPPv` | 0x00341850 | CONFIRMED | the load half ² |
| 0x004348e0 | `entity_get_sensors_size` | `GetSensorsSize__8C_entityFv` | 0x003419c0 | CONFIRMED | **constant 0x3a0** ² |
| 0x004348f0 | `entity_save_sensors` | `SaveSensors__8C_entityFPPv` | 0x003419d0 | CONFIRMED | SENSORS block, base `+0xbc0`; the sound-contact ring at `+0xc74` lies inside it ² |
| 0x00434c10 | `entity_load_sensors` | `LoadSensors__8C_entityFPPv` | 0x00341ec0 | CONFIRMED | the load half ² |
| 0x00434ea0 | `entity_get_logs_size` | `GetLogsSize__8C_entityFv` | 0x00342340 | CONFIRMED | **variable** — it loops the list ² |
| 0x00434f00 | `entity_save_logs` | `SaveLogs__8C_entityFPPv` | 0x00342390 | CONFIRMED | AI-LOGS block, base `+0xeac` ² |
| 0x004351e0 | `entity_load_logs` | `LoadLogs__8C_entityFPPv` | 0x00342740 | CONFIRMED | the load half ² |
| 0x00435410 | `entity_get_character_size` | `GetCharacterSize__8C_entityFv` | 0x00342a00 | CONFIRMED | **constant 0x24** ² |
| 0x00435420 | `entity_save_character` | `SaveCharacter__8C_entityFPPv` | 0x00342a10 | CONFIRMED | CHARACTER block, band `+0xebc`..`+0xec8` ² |
| 0x004354e0 | `entity_load_character` | `LoadCharacter__8C_entityFPPv` | 0x00342b10 | CONFIRMED | the load half ² |
| 0x004355a0 | `entity_get_state_size` | `GetStateSize__8C_entityFv` | 0x00342c10 | CONFIRMED | **identical formula**: `(list_bytes/0x10)*0x10 + CONST + nlocks*0xc`; the constant differs per build (PC `0x168`). The savegame "State" block is the blocked-con list **plus the substate-lock table** — independent confirmation of what `+0x10b8` is |
| 0x00435600 | `entity_save_state` | `SaveState__8C_entityFPPv` | 0x00342c60 | CONFIRMED | exact count: `entity_mem_write` ×**27** ↔ `MemWrite` ×**27**. Serialises the substate-lock vector and the blocked-con list |
| 0x004358f0 | `entity_load_state` | `LoadState__8C_entityFPPv` | 0x00343060 | CONFIRMED | rebuilds the same two containers in the same order at the forced 1:1 position. Counts differ (`entity_mem_read` ×27 vs `MemRead` ×21) because PC inlines PS2's vector ops as `fill_n_stride_0xc` / `copy_range_stride_0xc` / `vec_count_stride_0xc`; the container evidence carries the row |
| 0x00435e00 | `entity_get_action_size` | `GetActionSize__8C_entityFUi` | 0x00343480 | CONFIRMED | the **serialized** size of one saved `ai_action`, switched on its type id. Its case set is neither a subset nor a superset of the factory table (§6) |
| 0x00435f60 | `entity_get_action_man_size` | `GetActionManSize__8C_entityFv` | 0x003435b0 | CONFIRMED | reads `+0x1168` = the `ai_action_manager` at `+0x1164` ² |
| 0x00436020 | `entity_save_action_man` | `SaveActionMan__8C_entityFPPv` | 0x003436d0 | CONFIRMED | every queued `ai_action` ² |
| 0x00436cf0 | `entity_load_action_man` | `LoadActionMan__8C_entityFPPv` | 0x00344da0 | CONFIRMED | the load half ² |
| 0x00438430 | `entity_save_game_get_size` | `SaveGameGetSize__8C_entityFv` | 0x00346b30 | CONFIRMED | **the same eight callees**: the `C_human` parent + the `C_program` + all six sub-block size getters (vis_logs, sensors, logs, character, state, action_man). It calls `human_save_game_get_size` as its parent, which is why the two were confusable |
| 0x00438490 | `entity_save_game_save` | `SaveGameSave__8C_entityFPPv` | 0x00346bc0 | CONFIRMED | parent → C_program → each sub-block ² |
| 0x00438550 | `entity_save_game_load` | `SaveGameLoad__8C_entityFPPv` | 0x00346cc0 | CONFIRMED | true extent 192 B ² |
| 0x00438610 | `entity_is_in_entity_fire_area` | `isInEntityFireArea__8C_entityF…` | 0x00346dd0 | CONFIRMED | friendly-fire test; exact arity `this` + 3 ² |
| 0x00438970 | `entity_is_in_player_fire_area` | `isInPlayerFireArea__8C_entityF…` | 0x003471d0 | CONFIRMED | exact arity `this` + 2 ² |
| 0x00438ea0 | `entity_get_fire_metrics` | `GetFireMetrics__8C_entityFP12ai_fire_area` | 0x003475d0 | CONFIRMED | fills an `ai_fire_area` (§1a) ² |
| 0x00438f00 | `entity_get_player_fire_metrics` | `GetPlayerFireMetrics__8C_entityF…` | 0x003476a0 | CONFIRMED | the same out-struct for the player ² |
| 0x00438fa0 | `entity_get_target` | `GetTarget__8C_entityFv` | 0x003477a0 | CONFIRMED | reads the PENDING `ai_action` and switches on its type id (case 6 = `NewFire`, `0x1c` = `NewCornerFight`), returning the target from its payload — a third, independent use of the type enum ² |
| 0x00439050 | `entity_beware_cross_fire` | `BewareCrossFire__8C_entityFUi` | 0x00347870 | CONFIRMED | crossfire avoidance; companion of the type-`0x2a` `ai_action_new_strafe_beware` ² |
| 0x004392e0 | `entity_has_heard_gunfire` | `isHearedShooting__8C_entityFUiUi` | 0x00347c00 | CONFIRMED | byte-level match; magic **type 2 = GUNFIRE**; reads `+0xc74`/`+0xc78` ² |
| 0x0043a150 | `entity_is_in_danger` | `IsInDanger__8C_entityFv` | 0x003495a0 | CONFIRMED | asks "is ANY `C_entity` running a fight/fire action targeting me?" Both builds scan the mission actor vector, gate on kind `0x1b`, then run a `GetJob(type)` chain comparing each action's payload to `this`. Shared type ids `0x1e` / `0x1d`; PC additionally tests `0x1c`, `0x21`, 6 |
| 0x0043a220 | `entity_tick_ghosts` | `TickGhost__8C_entityFUi` | 0x00349710 | CONFIRMED | the per-frame tick of the `ai_ghost` vector: walks it BACKWARDS, shift-down-erases records past their expiry or drifted beyond their radius, then rebuilds the collision ignore list at `+0x698`. Same reverse walk, same time and drift tests, same erase and rebuild; ×1 ↔ ×1 from the confirmed `entity_ai` twin |
| 0x0043a850 | `entity_suspend_ai_and_hide` | `SedniNaPrdelASledujKino__8C_entityFb` | 0x00349f20 | STRUCTURAL | adds 666 to the AI state, pushing it out of every `switch` range the AI dispatches on, so the entity stops being driven without losing state, then plays a breath animation. When the caller asks for it AND the frame is visible AND the entity is alive AND `+0x04 & 5` is clear it also latches `+0xf08 \|= 0x20000`, hides the I3D frame through the frame vtable `+0x24`, removes the shadow caster and clears `+0x47c`. Sole caller `game_entity_block` (§9). Dev-joke PS2 name |
| 0x0043a8e0 | `entity_resume_ai_and_show` | `VzbudSeUzSouTitulky__8C_entityFv` | 0x00349f30 | STRUCTURAL | the inverse of the row above: subtracts 666, undoes the hide when the `0x20000` latch is set. Sole caller `game_entity_block` (§9). Dev-joke PS2 name |
| 0x0043a980 | `entity_add_blocked_con` | `AddBlockedCon__8C_entityFP11blocked_con` | 0x00349fc0 | CONFIRMED | dedup-on-insert into the `vector<blocked_con>` at `+0x119c`. Shared magic `0x29a` tested on `param_2[2]` on both; stride 0x10; same dedup-with-early-return; the load callers pair (`LoadState` ×1 ↔ `entity_load_state` ×1). PC callers: `entity_action_tick` ×20, `entity_script_tick` ×1, `entity_load_state` ×1. **PS2's signature names the element type** |
| 0x0043b040 | `program_base_thunk_entity_save_game_get_size` | `@3056@SaveGameGetSize__8C_entityFv` | 0x0034b8c0 | CONFIRMED | MI adjustor thunk |
| 0x0043b050 | `program_base_thunk_entity_save_game_save` | `@3056@SaveGameSave__8C_entityFPPv` | 0x0034b8b0 | CONFIRMED | MI adjustor thunk |
| 0x0043b060 | `program_base_thunk_entity_save_game_load` | `@3056@SaveGameLoad__8C_entityFPPv` | 0x0034b8a0 | CONFIRMED | MI adjustor thunk |
| 0x00461180 | `stub_noop_args4_00461180` | `NetDirect__8C_entityFUi` | 0x0032ef30 | base-stub | slot 15; does nothing; the PS2 body is `jr ra; nop`, an empty function. A stub shared with other vtables (`structs/actor.md` §3c) |
| 0x005c8fa0 | `entity_get_ai_state_base_code` | - | - | - | reads the AI state `+0xf40` and strips both biases — minus 10000 when `>= 10000`, then modulo 666 — returning the base state code |
| 0x005c8fe0 | `entity_set_ai_state_resettable` | - | - | - | writes bit 0 of `ai_flags` `+0xf50` (script `HUMAN_RETURNFROMPANIC`, §2); a header inline with no symbol on either build |
| 0x005c9010 | `entity_set_state_switcher_suspended` | - | - | - | sets or clears bit 1 of `ai_flags` `+0xf50`, which makes `entity_switch_ai_state` return at once |
| 0x005c9040 | `entity_unregister_using_object` | - | - | - | removes the entity's `S_using_object` record at `+0x1230` from the mission-level usable-object registry |
| - | - | `@3056@CallBack__8C_entityF…` | 0x0034b850 | base-stub | MI adjustor thunk (8 B) |
| - | - | `@3056@DecompileCommand__8C_entityFiPc` | 0x0034b860 | base-stub | MI adjustor thunk |
| - | - | `@3056@Process__8C_entityFUi` | 0x0034b870 | base-stub | MI adjustor thunk |
| - | - | `@3056@DecodeInstruction__8C_entityFPcRi` | 0x0034b880 | base-stub | MI adjustor thunk |
| - | - | `@3056@DecodeParams__8C_entityF…` | 0x0034b890 | base-stub | MI adjustor thunk |

¹ An MSVC-only construct, so it can have no PS2 symbol. ² Recovered through the emission-order trailing
gap; the proof is structural — `entity_save_game_get_size` sums these members and so names them.
³ The PS2 `@3056@__dt__` thunk is not one of the 110 methods counted here. The five `@3056@` MI
thunks at the end of 3c are genuine stubs: the five overrides they would adjust fill the `C_program`
base-subobject vtable directly (§4).

### 3d. Free helpers

The translation unit also holds generic helpers: COMDAT emissions of inline vector math and STL
templates, which land in whichever object file used them, and a few inline accessors of other
classes. They are listed because they live in this unit; none is a `C_entity` method.

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x00424e80 | `vec2_set_xy` | - | - | - | sets the two components of a 2D vector |
| 0x00424ea0 | `vec2_length_sq` | - | - | - | squared length of a 2D vector |
| 0x00424ec0 | `vec2_normalize_in_place` | - | - | - | normalises a 2D vector in place |
| 0x00424f00 | `vec2_signed_distance_to_line` | - | - | - | signed distance of a 2D point from a line |
| 0x00424f60 | `vec3_scale_to_by_ptr` | - | - | - | scales a vector into an out-vector |
| 0x00424f90 | `vec3_scale_in_place` | - | - | - | scales a vector in place |
| 0x00424fb0 | `vec3_negate_to` | - | - | - | negates a vector into an out-vector |
| 0x00424fd0 | `vec3_add_to` | - | - | - | adds two vectors into an out-vector |
| 0x00425000 | `vec3_add_in_place` | - | - | - | adds a vector in place |
| 0x00425030 | `vec3_sub_in_place` | - | - | - | subtracts a vector in place |
| 0x00425060 | `vec3_clear` | - | - | - | zeroes a vector |
| 0x004250f0 | `vec3_length_sq` | - | - | - | squared length of a vector; the result is in ST0 only, so the decompiler shows an empty body |
| 0x00425110 | `vec3_cross_to` | - | - | - | cross product into an out-vector |
| 0x00425150 | `vec3_cross_up_with` | - | - | - | cross product: up x operand |
| 0x004251a0 | `vec3_cross_with_up` | - | - | - | cross product: operand x up |
| 0x00425390 | `mission_get_game` | - | - | - | returns the `C_game` singleton `*(act_mission+0x24)`; 330+ callsites |
| 0x004253a0 | `folded_get_dword_0x10` | - | - | - | the ICF-folded kind reader (`structs/actor.md` §3b) |
| 0x00425420 | `stub_ret0_args4_00425420` | - | - | - | returns 0; the inherited `GetMaterialID` slot 32 of `g_entity_vt` (`structs/actor.md` §3c) |
| 0x004254f0 | `railway_set_suspended` | - | - | - | `g_railways_suspended = value`, 1 while the trams stand still; `railway_ai` is its only reader |
| 0x00427650 | `text_guard_dtor` | - | - | - | destructor of `S_text_guard`: frees both pointers that are not NULL and clears them; reached only from the unwind code of `entity_script_decode_params` (`0x006352c0`) |
| 0x0042dc90 | `vec3_dot_product_free` | - | - | - | a second COMDAT emission of the 3D dot product; 3 callsites, all in `entity_process_command` |
| 0x0043ac80 | `blocked_con_vector_at` | - | - | - | `std::vector<blocked_con>::operator[]`, `*(this+4) + idx*0x10`; 4 callsites |
| 0x0043ac90 | `std_vector10_insert_n` | - | - | - | `std::vector::_Insert_n` for 16-byte elements |
| 0x0043afa0 | `uint_ptr_min` | - | - | - | minimum by dereference; on equality the second pointer wins |
| 0x0043afe0 | `stl_construct_stride_0x1c` | - | - | - | guarded copy of one `0x1c`-byte record; 10 callers in five unrelated regions |

## 4. The `C_program` sub-object

The script VM is a `C_program` sub-object embedded at **`+0xa9c`**, proven twice from the PC side:
`entity_death` calls its vtable through `*(this+0xa9c)`, and `entity_script_is_fake` reads
`+0xaac`/`+0xab0` = `program+0x10`/`+0x14`, the instruction vector.

PC `C_program` internals as this class uses them:

| item | PC offset (in the program) | note |
|---|---|---|
| instruction list | `begin +0x10`, `end +0x14` | the count is **computed** as `(end − begin) >> 3`, stride 8 |
| pc | `+0x1c` | - |
| cleared on the fake-script path | `+0x60` | = entity `+0xafc`, `ai_priority` |

`C_entity` **overrides three `C_program` virtuals** — `DecodeParams` / `DecodeInstruction` /
`DecompileCommand` — plus the savegame trio, which is why the entity carries adjustor thunks
(`program_base_thunk_entity_*`, `0x0043b030`..`0x0043b060`) that convert a `C_program *` receiver back
to a `C_entity *`.

**`entity_get_program` (`0x004258b0`) returns `this + 0xaa8`, i.e. `program + 0xc`.** A callsite that
does `GetProgram()->field` is indexing from `+0xc`; subtract `0xc` before comparing against the table
above. `+0xa9c` is the base — never "correct" it to `+0xaa8`. The getter has **0 direct `E8`
callsites** (pure vtable dispatch); it was found through its single `.rdata` data reference, C_entity
vtable **slot 35** (`0x0063b514`), whose neighbours identify it: the slot before holds
`human_get_bound_points_2d` (GetBoundPoints2D) and the slot after `human_arm_bloody_footprints`
(cbCollTester), exactly `GetProgram`'s position in the `C_actor` virtual order; three slots earlier
the shared `return 0` stub `stub_ret0_args4_00425420` fills the `GetMaterialID` position.

`program + 0xc` is the header of the instruction vector: MSVC's `{allocator, begin, end, cap}`, with
`begin` / `end` at `program+0x10` / `+0x14`. The vector indexer `vec_index_addr_stride_0x8` takes
exactly this address from `program_process_command` and from `entity_action_tick`
(`structs/program.md` §9), so `GetProgram` hands out the compiled script, not the `C_program`
object. The cross-build comparison of the skew is in §9.

**The five overrides run on the program subobject.** `entity_script_decode_params`,
`entity_script_decode_instruction`, `entity_process_command`, `entity_script_format_command` and
`entity_script_callback` fill slots 5..9 of the `C_program` base-subobject vtable (`0x0063b45c`)
directly, with no adjustor thunk, and the `C_program` code calls them with `ecx` = the program
(`program_set_event`). Inside them every entity field is program-relative: `+0x46c` is `+0xf08`,
`+0x4b4` is `+0xf50`, `+0x628` / `+0x62c` are `+0x10c4` / `+0x10c8`, and `entity_process_command`
recovers the entity itself as `lea ecx,[ebp-0xa9c]`.

## 5. The entity script commands

`entity_script_decode_instruction` builds its keyword table on the stack, an
`S_script_keyword keyword_table[121]` (`structs/program.md` §1e): 64 opcodes `0x1000..0x103f`, each
record a name of at most 29 characters and the opcode. A scan of that table gives every keyword;
nearly all exist twice, as `ENEMY_<name>` and `ENTITY_<name>` with the same opcode, and the tables
in §2b and here give
the `<name>`. `entity_script_format_command`
prints its own debug name per opcode (`Entity_Blind(%d)` for `VIDIM`, and so on).

| opcode | name | opcode | name | opcode | name | opcode | name |
|---|---|---|---|---|---|---|---|
| `0x1000` | `MOVE` | `0x1010` | `TEXT` ¹ | `0x1020` | `BOX_PUT` | `0x1030` | `BLOCK_CHECKPOINT` |
| `0x1001` | `PLAYANIM` | `0x1011` | `ACTION_MOVE` ¹ | `0x1021` | `ACTION_STEPAWAY` | `0x1031` | `SHUT_UP` |
| `0x1002` | `STOPANIM` | `0x1012` | `ACTION_FOLLOW` | `0x1022` | `ACTION_STRAFE` | `0x1032` | `DEBUG_GRAPHS` ¹ |
| `0x1003` | `LOOKTO` | `0x1013` | `ENTER_DOOR` | `0x1023` | `ACTION_JUMP` | `0x1033` | `ACTION_CARJUMP` ¹ |
| `0x1004` | `WAIT` | `0x1014` | `ACTION_FIRE` | `0x1024` | `USE_DETECTOR` | `0x1034` | `PODVADIM_JAK` |
| `0x1005` | `LOOK` | `0x1015` | `USE_RAILWAY` | `0x1025` | `SETSTATE` | `0x1035` | `WATCH` |
| `0x1006` | `TALK` | `0x1016` | `ACTION_RUNAWAY` | `0x1026` | `LOCKSTATE` | `0x1036` | `GROUP_ADDCAR` |
| `0x1007` | `STOP` | `0x1017` | `ACTION_SIDELOOK` | `0x1027` | `TURNBACK` | `0x1037` | `GROUP_CHCIPNI_HAJZLE` |
| `0x1008` | `USECAR` | `0x1018` | `ACTION_BACKLOOK` | `0x1028` | `BRAINWASH` | `0x1038` | `NAROHYSEVYSER` |
| `0x1009` | `COMPAREOWNERWITH` ² | `0x1019` | `ACTION_RUNCLOSERTO` | `0x1029` | `KICKDRIVER` | `0x1039` | `ACTION_PHONECALL` |
| `0x100a` | `FINDCORNER` ¹ | `0x101a` | `VIDIM` | `0x102a` | `GROUP_NEW` | `0x103a` | `NAPRDELIVAUTE` |
| `0x100b` | `MOVE_TO_CAR` | `0x101b` | `EXIT_RAILWAY` | `0x102b` | `GROUP_ADD` | `0x103b` | `FOLLOWPLAYER` |
| `0x100c` | `CAR_HUNT` | `0x101c` | `MOVE_TO_FRAME` | `0x102c` | `GROUP_DEL` | `0x103c` | `AZ_PO_PANICE_HOVNO` |
| `0x100d` | `CAR_ESCAPE` | `0x101d` | `GETSTATE` | `0x102d` | `ARREST_PLAYER` | `0x103d` | `NEVYHAZUJ` ³ |
| `0x100e` | `CAR_MOVETO` | `0x101e` | `BOX_GOTO` | `0x102e` | `NASERSE` | `0x103e` | `IGNORE_CORPSE` |
| `0x100f` | `BLUESCREEN` ¹ | `0x101f` | `BOX_TAKE` | `0x102f` | `ACTIONSCLEAR` | `0x103f` | `BLASTFIRE` |

¹ `ENTITY_` form only. ² The bare keyword `COMPAREOWNERWITH`. ³ `ENEMY_` form only (listed twice).

**Matching and fallback.** Each `name` is stored with a trailing space (`"ENTITY_TEXT "`) and is
compared with the start of the source line through `crt_strnicmp`, so a command that takes
arguments must be followed by a space; the first matching record wins. A line that no record
matches goes to `program_decode_instruction` (`structs/program.md` §1e), and an opcode outside
`0x1000..0x103f` reaches `program_process_command` through the `default` arm of
`entity_process_command`. An NPC script therefore knows every `C_program` command plus these 64,
and a detector or a global program knows none of them. The two spellings compile to the same
instruction: the one shipped `entity_` command line, `entity_action_follow 1, 2, nonext` in the
`1Paulie` script of MISE19-BANKA, runs as `ACTION_FOLLOW`.

**The three debug commands.** `TEXT`, `BLUESCREEN` and `DEBUG_GRAPHS` appear in no shipped script.
They were tested in game by placing them in the `use` event of an NPC:

| command | arguments (`entity_script_decode_params`) | what `entity_process_command` does | observed in game |
|---|---|---|---|
| `TEXT` | exactly one, split on commas, quotes kept, copied into a 32-byte buffer with no length check | the modal notice panel of `gui_notice_panel_ctor_from_strings`, caption `entity script`, the text as its message, run by `gui_menu_execute_modal` | the panel with the text |
| `BLUESCREEN` | no argument | the same modal panel through `gui_notice_panel_ctor`, with the text ids 96 and 97 | an empty panel: neither id is in the shipped text database |
| `DEBUG_GRAPHS` | two: a mode `preffers` / `corners` / `crouch` / `hitstat` (1..4) and `y` / `n` (1 / 0, default 1), an 8-byte payload | `case 0x1032` is an empty `break`: nothing reads the payload | nothing |

After the three commands the script went on: a second `TEXT` placed after them showed its panel,
and the rest of the event handler ran unchanged.

The `+0xf50` and lock writes of the command arms: `VIDIM` with 1 sets `+0xf50` bit 1 and with 0
clears it; `SETSTATE` forces an AI state through `entity_force_ai` and then writes `+0xf50 = 2`;
`ARREST_PLAYER` sets bit 1; `BRAINWASH` re-inits the sensors, empties the substate-lock vector and
the `ai_logs` list, and resets `+0x10c4` to 666 and `+0x10c8` to 0.

## 6. The `ai_action` type table (35 factory types)

Every `ai_action` carries its TYPE at offset 0 of its `0x24`-byte header. `entity_action_tick`
switches on exactly this value across **40 outer cases**, and 35 of those types are built by one
factory each; the PC and PS2 factory sets join **1:1 on the type id**. This is the NPC AI action
vocabulary — what an AI-driven person in Mafia can be told to do. Only types **0x21** and **0x28**
are police-specific; `0x18..0x1c` are the **cover system**, the AI-action side of the C_human
`Do_Corner*` family.

**The table below is the FACTORY set, not the whole type space.** Five more type ids have
dispatcher arms and no factory — see below.

| type | PC factory (`ai_action_new_*`) | PS2 factory | inner (PC) | role |
|---|---|---|---|---|
| 0x00 | `_move` | `NewMove` | 0x20 | walk/run to a world position |
| 0x01 | `_follow` | `NewFollow` | 0x14 | follow an actor |
| 0x05 | `_turn_to` | `NewTurnTo` | 0x04 | rotate to face an actor |
| 0x06 | `_fire` | `NewFire` | 0x0c | shoot at an actor |
| 0x08 | `_follow_link` | `NewFollowLink` | 0x18 | follow along a path link |
| 0x09 | `_blocked_way` | `NewBlockedWay` | 0x08 | react to a blocked route |
| 0x0a | `_runaway_dist` | `NewRunawayDist` | 0x20 | flee until a distance is reached |
| 0x0b | `_side_look` | `NewSideLook` | 0x18 | glance sideways |
| 0x0c | `_back_look` | `NewBackLook` | 0x20 | glance behind |
| 0x0d | `_unlink` | `NewUnLink` | 0x04 | detach from a path link |
| 0x10 | `_run_closer_to` | `NewRunCloserTo` | 0x24 | approach an actor |
| 0x12 | `_freeze` | `NewFreeze` | 0x04 | stand still |
| 0x14 | `_move_to_car` | `NewMoveToCar` | 0x28 | go to a car (the boarding path) |
| 0x15 | `_step_away` | `NewStepAway` | 0x14 | step aside |
| 0x16 | `_strafe` | `NewStrafe` | 0x1c | strafe |
| 0x17 | `_jump` | `NewJump` | 0x04 | jump |
| **0x18** | `_corner_take_pos` | `NewCornerTakePos` | 0x40 | **cover** — take a cover position |
| **0x19** | `_corner_look` | `NewCornerLook` | 0x10 | **cover** — peek from cover |
| **0x1a** | `_corner_cover_fire` | `NewCornerCoverFire` | 0x10 | **cover** — suppressing fire from cover |
| **0x1b** | `_corner_fire` | `NewCornerFire` | 0x10 | **cover** — fire from cover |
| **0x1c** | `_corner_fight` | `NewCornerFight` | 0x48 | **cover** — full fight-from-cover behaviour |
| 0x1d | `_crouch_fight` | `NewCrouchFight` | 0x40 | fight while crouched |
| 0x1e | `_normal_fight` | `NewNormalFight` | 0x58 | default stand-up firefight |
| 0x1f | `_barricade_fight` | `NewBarricadeFight` | 0x1c | fight from behind a barricade |
| 0x20 | `_follow_in_rail` | `NewFollowInRail` | 0x14 | follow a human along a rail/track |
| **0x21** | `_police_action` | `NewPoliceAction` | 0x60 | **police** — the fine/arrest action (drives the busted cutscene and the HUD police symbol) |
| 0x22 | `_search` | `NewSearch` | 0x34 | search the area around a position; `entity_ai` passes the searching NPC itself |
| 0x23 | `_kick_driver` | `NewKickDriver` | 0x28 | the carjack eject (cf. `human_do_throw_occupant_from_car`). The ctor's FIRST parameter is the `C_human` to be thrown out: it goes to `inner+0x20`, and `inner+0x1c` caches THAT human's vehicle, not the running entity's |
| 0x24 | `_hostile_coverage` | `NewHostileCoverage` | 0x84 | biggest action; look around, weighted towards the hostiles of a `vector<C_actor*>` that the NPC has a scent of |
| 0x25 | `_car_jump` | `NewCarJump` | 0x10 | jump out of the way of a car |
| 0x26 | `_car_stop` | `NewCarStop` | 0x20 | make a car stop |
| 0x27 | `_car_aim` | `NewCarAim` | 0x20 | walk to a spot and aim at a car, on foot |
| **0x28** | `_police_call` | `NewPoliceCall` | 0x30 | **police** — radio for backup (the callable-device path) |
| 0x29 | `_strafe_him` | `NewStrafeHim` | 0x0c | make a human step aside |
| 0x2a | `_strafe_beware` | `NewStrafeBeware` | 0x30 | strafe while avoiding a friendly line of fire (takes an `ai_fire_area`) |

The payloads of types `0x21` and `0x1e` are typed in §1b and §1c, those of the other factory
types in §1e to §1ab.
`police_action_tick_sighting_timers` tests job type 6 (the compare at `0x00446384`) and then reads
`+0x34` and `+0x5c` with the type-`0x21` layout of §1b from the 12-byte fire payload, so both loads
run past the end of that payload.

**`entity_get_action_size` is not a cross-check of this table.** Its case set adds `3`, `7`, `0x11`,
`0x13` and omits `0x14`, `0x21`, `0x24`, `0x25`, `0x26`, `0x27`, `0x28`, which fall through to its
`return 0` — i.e. **those seven action types are not persisted at all**, a separate finding about the
savegame. Its values are also SAVE widths, not inner-payload sizes: type `5` allocates an inner of
**4** and sizes at `0x20`; type `6` allocates **0xc** and sizes at `0x28`. Compare it with the
savegame writer, never with the `inner (PC)` column.

### 6a. The `ai_action` object layout

Proven by all 35 factories at once — every one builds the same header, and the type id it stamps at
offset 0 is what makes the 1:1 join possible.

```c
typedef struct ai_action {          // 0x24-byte header + a per-type inner payload
    /* +0x00 */ E_ai_action_type type; // [H] THE TYPE ID (§2f); entity_action_tick switches on it (§6)
    /* +0x04 */ uint32_t uid;       // [H] from ai_action_generate_UID()
    /* +0x08 */ uint32_t owner_uid; // [H] the job this action belongs to, the factory's uid argument
    /* +0x0c */ uint32_t parent_uid;// [H] the same argument at creation, 0 for a root
    /* +0x10 */ uint32_t time_ms;   // [H] a phase stamp, an age base or a deadline, by type (entity_action_tick)
    /* +0x14 */ uint32_t inner_size;// [H] size of the inner payload (varies per type - see §6)
    /* +0x18 */ uint32_t signal_bits;// [H] 0 from every factory; ai_action_manager_signal_children ORs a mask in
    /* +0x1c */ E_ai_tick_result last_tick_result; // [H] the previous tick's result (§2bx); 0 from every factory
    /* +0x20 */ void    *inner;     // [H] the per-type payload (a second operator_new)
} ai_action;
```

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | type | H | the 35 `ai_action_new_*` factories | `entity_action_tick` (the outer switch), `entity_get_action_size`, `entity_get_target`, `entity_is_in_danger` | the type id of §6; each factory stamps it as `*outer = <TYPE>` |
| +0x04 | uid | H | the 35 factories (`ai_action_generate_UID`) | `entity_action_tick` (cases `0xa`, `0x10`, `0x11`, `0x1d`, `0x1e`, `0x21`, `0x22`, `0x26`, `0x28`) | the owner uid of every child action those cases build and of `ai_action_manager_signal_children` |
| +0x08 | owner_uid | H | the 35 factories (their uid argument) | `ai_action_manager_retire_top_job`, `ai_action_manager_signal_children`, `entity_actions_tick` | `entity_action_tick` does not read it |
| +0x0c | parent_uid | H | the 35 factories, the adopt functions, `ai_action_manager_derive_job` | `entity_actions_tick` | 0 for a root; its readers among the `ai_action_manager` methods are not read for this doc (`structs/ai_action_manager.md`) |
| +0x10 | time_ms | H | the 35 factories (the world clock), `entity_action_tick` (cases 0, 1, 8, `0xa`..`0xc`, `0x10`, `0x11`, `0x14`, `0x15`, `0x1f`, `0x23`) | `entity_action_tick` (cases 0, 1, 3, 8, `0xa`..`0xc`, `0x10`..`0x16`, `0x1f`, `0x23`, `0x26`..`0x28`) | by type a phase stamp (0, 1, 8, `0x14`, `0x15`, `0x1f`, `0x23`), an age base (3, `0x11`, `0x13`, `0x1f`, `0x23`) or a deadline (`0xa`, `0xb`, `0xc`, `0x10`, `0x12`); 0 means never planned in cases 0, 1, 8, `0x14`, `0x26`..`0x28` |
| +0x14 | inner_size | H | the 35 factories | - | the inner payload's size per type (§6); no reader read for this doc |
| +0x18 | signal_bits | H | the 35 factories (0), `ai_action_manager_signal_children` (ORs its mask) | `entity_action_tick` (bit 0: cases `0xb`, `0xc`, `0x22`, `0x24`; bit 7: cases `0x25`..`0x27`) | `entity_action_tick` sends mask 1 from cases `0xa`, `0x10` and case `0x21` substate 9, and mask `0x80` from case `0x21` substate `0xa` |
| +0x1c | last_tick_result | H | the 35 factories (0), `entity_load_action_man`, `entity_actions_tick` (the tick's result, top job only) | `entity_save_action_man`, `entity_action_tick` (case `0xa` twice, case `0x10`) | `== 2` with mode 0 makes cases `0xa` and `0x10` call `human_pose_null_rotate` and `ai_action_manager_signal_children(1, uid)` |
| +0x20 | inner | H | the 35 factories (a second `operator_new`) | `entity_action_tick` (every arm), `entity_get_target` | the per-type payload |

**The type id is the invariant across builds, not the inner size** (§9).

### 6b. The five producerless action types — `0x03`, `0x07`, `0x0e`, `0x11`, `0x13`

40 outer cases − 35 factories = **5 types the dispatcher handles but that nothing
constructs**:

| type | where it is handled | what its arm does |
|---|---|---|
| `0x03` | a `case` in `entity_get_action_size`; a full arm in `entity_action_tick` | **aims the body pose at an actor**: once 500 ms have passed since the action started, it takes the actor in payload `+0x00`, adds 1.5 to its frame's world height and calls `human_pose_set_pose_normal`, or `human_pose_set_pose_aimed` when the human's `+0x1e5` byte is set |
| **`0x07`** | a `case` in `entity_get_action_size`; a full arm in `entity_action_tick` | **opens a door** — `inner+0x00` is a `C_door *` (`structs/door.md` §7b) |
| `0x0e` | an outer `case` in `entity_action_tick` | **waits on payload `+0x00`**: the action completes once that dword is 0 and keeps running while it is not; `entity_load_action_man` queues a loaded one without a payload |
| `0x11` | a `case` in `entity_get_action_size` and in `ai_action_invalidate_path_for_actor`'s case set; a full arm in `entity_action_tick` | **an idle look-around, on foot only**: a random roll against the time since its last trigger queues a 2000 ms `ai_action_new_back_look` over one shoulder, always the same one, or a 2000 ms `ai_action_new_side_look` to the right or left as an idle action, then restarts its clock; in a vehicle it waits |
| **`0x13`** | a `case` in `entity_get_action_size`; a full arm in `entity_action_tick` | **closes a door once clear of it**, on a time + distance gate (`structs/door.md` §7b) |

No code constructs any of the five:

- every action takes its UID from `ai_action_generate_UID`, and a byte census of the `call` and
  `jmp` instructions that reach it returns exactly **35**, one in each named factory, none of
  which stamps one of these types;
- exactly **35** PC functions allocate a `0x24`-byte `ai_action`, and all 35 are the named factories
  (the other five `0x24`-allocators in the binary are unrelated — a float-const setter, a ring
  buffer, and so on);
- there is no in-place mutation of the type field anywhere in the dispatcher;
- a scan of the whole `.text` for `mov dword [reg], imm32` with one of the five values finds 11
  sites, all in script-parameter decoding, the police board, the rail classes and two GUI key
  handlers.

The five arms can therefore only receive an action that `entity_load_action_man` restores from a
savegame, and no running game creates one to save. For the two door arms this matches the game:
NPCs open doors through the path follower and the use-action (`structs/door.md` §7b), and in game
NPCs are seen opening doors and never closing one.

## 7. The `C_entity` AI sub-objects and the per-frame perception chain

A `C_entity` is an **aggregate of AI sub-objects**, each its own class with its own method family.
Every base below is byte-proven from the receiver setup at the callsites — `lea ecx,[this+N]` /
`add ecx,N` = **embedded**.

| PC base | class | methods | doc |
|---|---|---|---|
| `+0xa9c` | `C_program` (script VM) | - | §4 |
| `+0xb04` | `ai_vis_logs` | 4 | `structs/ai_vis_logs.md` |
| `+0xbb4` | `ai_sensors` | 23 | `structs/ai_sensors.md` |
| `+0xe88` | `ai_logs` | 14 | `structs/ai_logs.md` |
| `+0xebc` | `ai_character` | 6 | `structs/ai_character.md` |
| `+0xf64` | `ai_fight_modes` | 13 | `structs/ai_fight_modes.md` |
| `+0x10cc` | `ai_talkman` (speech scheduler) | 4 | `structs/ai_talkman.md` — four talk slots; `entity_ai` clears the per-frame request bits, the actions request talk groups, the tick plays them |
| `+0x1164` | `ai_action_manager` | 58 | `structs/ai_action_manager.md` — 58/58 accounted; the object is 0x34 bytes: three `std::vector<ai_action*>` (jobs `+0x04`, idles `+0x14`, modifiers `+0x24`) plus the action-UID counter at `+0x30` |
| `+0x1268` | `ai_ghost` (collision exemptions) | 5 | `structs/ai_ghost.md` — the blockers of the NPC's current detour, which its movement collision ignores for 0.5–2 s; not a position-history trail |

### The per-frame perception chain

`entity_ai` (vtable slot 13) runs this triple **19×** — once per branch of its state machine:

```
  lea ecx,[esi+0xe88] ; call ai_logs_tick
  lea ecx,[esi+0xb04] ; call ai_vis_logs_tick
  mov eax,[0x65115c] ; push esi ; mov ecx,[eax+0x24]
  add ecx,0x2b3c     ; call sound_arena_update_entity_sound_contacts
```

The PS2 build throttles the middle call instead of running it per entity — §9.

## 8. The translation unit

The `C_entity` code lies between the CRT static-init guard `crt_static_init_guard_0040f700` (with
its registrar `crt_atexit_register_0040f720`) and the next guard, `crt_static_init_guard_0043b000`:
`[0x0040f700, 0x0043b000)`. A guard-to-guard range is a lower bound on what one object file holds
and can also span object files that have no static initializer of their own. Inside it:

* the AI sub-object classes of §7: `ai_sensors` and `ai_vis_logs` before `entity_ctor`, then
  `ai_action_manager`, `ai_character`, `ai_fight_modes`, `ai_talkman`, `ai_space_coverage` and
  `ai_ghost` between the `C_entity` methods;
* between `entity_action_tick` and `entity_actions_tick`, a block of inline accessors of other
  classes (`hud_*`, `i3d_frame_*`, `actor_*`, `vehicle_*`, `game_get_*`, `ai_path_*`,
  `ai_wayfind_*`, `door_get_state`, `human_*`) and the vector-math COMDATs of §3d;
* the STL and vector helpers of §3d at the tail.

The four `program_base_thunk_entity_*` adjustor thunks sit just past the closing guard at
`0x0043b030`..`0x0043b060`, and the four header-inline `entity_*` functions at
`0x005c8fa0`..`0x005c9040` were emitted inside the `C_program` translation unit's band.

## 9. PC vs PS2

**Element types named by PS2 signatures (§2).** PS2's `insert__…<ai_substate_lock>` template
argument names the `+0x10b8` row type. `AddBlockedCon__8C_entityFP11blocked_con` names the
`+0x119c` element type outright, and the PS2 `actionTick` / `actionTick_2` pair calls that adder ×20
(6 + 14), as the PC `entity_action_tick` does.

**C_entity band deltas.** The PC→PS2 delta **varies per band** — the layout was reorganised for the
port, so never rebase across a band boundary:

| PC | PS2 | delta | band |
|---|---|---|---|
| `+0xa9c` | `+0xbf0` | 0x154 | `C_program` |
| `+0xb04` / `+0xbb4` | `+0xc50` / `+0xd00` | 0x14c | `ai_vis_logs`, `ai_sensors` |
| `+0xc74`/`+0xc78` | `+0xdd0`/`+0xdd4` | - | the sound-contact ring: PS2 stride 0x30 against PC 0x20, and it sits at PS2 `ai_sensors+0xd0` against PC `+0xc0` — 3 S_vectors of drift |
| `+0xe88` | `+0x1060` | 0x1d8 | `ai_logs` |
| `+0xebc` | `+0x1090` | 0x1d4 | `ai_character` |
| `+0xf08` | `+0x10f0` | 0x1e8 | the flag word |
| `+0xf40` / `+0xf4c` / `+0xf50` | `+0x1128` / `+0x1134` / `+0x1138` | 0x1e8 | AI state band |
| `+0xf64` | `+0x114c` | 0x1e8 | `ai_fight_modes` (its internal layout has zero delta) |
| `+0x10b8` / `+0x10c4` / `+0x10c8` | `+0x129c` / `+0x12a8` / `+0x12ac` | 0x1e4 | substate locks (PS2 renders count @`+0x12a0`, data @`+0x12a4`) |
| `+0x10cc` | `+0x12b0` | 0x1e4 | `ai_talkman` |
| `+0x1164` | `+0x1348` | 0x1e4 | `ai_action_manager` |
| `+0x119c` / `+0x11a0` | `+0x1370` / `+0x1374` | 0x1d4 | blocked connections |
| `+0x11b4` | `+0x1390` | 0x1dc | head_dir |
| `+0x11c0` | `+0x13a0` | 0x1e0 | head_pos |
| `+0x11cc` | `+0x13b0` | 0x1e4 | neck-bone cache |
| `+0x11d0`..`+0x11ec` | `+0x13b4`..`+0x13d0` | 0x1e4 | weapon band (the pre-proven anchor) |
| `+0x1268` | `+0x1460` | 0x1f8 | `ai_ghost` (PS2 keeps `begin` at base+0x00; records stride 0x20 with the timestamp at `+0x10`) |

The head band walks by +4 per vector (`0x1dc` → `0x1e0` → `0x1e4`) because a PS2 `S_vector` is 16 B
where a PC vec3 is 12 B — the same drift that makes the `ai_ghost` record 0x20 on PS2 against 0x1c
on PC.

**The flag word is PS2 `C_entity+0x10f0`.** `CallBack` sets `0x200` / masks `0xfffff1ff` there,
`Sniff__10ai_sensors` tests `& 0x4000` and `ScriptSwitch` runs `if (f & 0x200) f |= 0x400` on it. PS2
reaches `CallBack` through an `@3056@` adjustor thunk, so its body is entity-relative; the PC calls
the override directly on the program subobject, which is why the PC body spells the word
`+0x46c` (§2b, §4). PS2 `GameInit` also sets bit `0x400000` when the type group is 0; the PC has no
writer of that bit.

**The `EntityBlock` pair and the police-board pair.** PS2 `EntityBlock__6C_gameFbb` calls
`SedniNaPrdelASledujKino(bool)` to block and `VzbudSeUzSouTitulky()` to unblock every `C_entity`;
both bodies are empty on PS2 (`jr ra`). Its PC twin `game_entity_block` makes the same two calls in
the same branches to `entity_suspend_ai_and_hide(char)` / `entity_resume_ai_and_show()`, their only
caller, so the pairs are twins with the PS2 bodies gutted; graded STRUCTURAL because an empty body
cannot be diffed. The other PS2 pair, `NeserADejchej` / `NeserANedejchej`, adds / subtracts 10000 and
updates `ai_sight_manager`; its only callers are the PS2 police board's `VseckyUbozakyStopni` and
`VseckyUbozakyRozejdi`, which walk the `C_entity` actors. Their PC twins are
`police_board_suspend_npcs` / `police_board_resume_npcs`, statement for statement, which open-code
the ±10000 with no call (`structs/police-board.md` §8). The two bumps are distinct on both builds: PS2 `SightFilter` strips 10000 once and then 666
repeatedly before it switches on the state.

**The eight PS2 methods with no PC function.** They are counted among the 110 of §3:

| PS2 VA | PS2 method | Why there is no PC function |
|---|---|---|
| 0x00339ba0 | `ChangeState__8C_entityFv` | 160 B, inlined into its callers on PC: the `entity_force_ai → entity_dispatch_event` gap contains exactly 3 real PC functions and all 3 are body-confirmed as `isFakeScript` / `ForceScript` / `CallBack` |
| 0x0033fd40 | `InvalidatePaths__8C_entityFv` | 12 B; sole caller `InterCity_ChangeMission__9C_missionFv`, part of the PS2's city streaming |
| 0x00347c60 | `canAim__8C_entityFUi` | 320 B, a frame-budget-gated, 1000 ms-cached line-of-sight test (below) |
| 0x00349f40 | `NeserADejchej__8C_entityFv` | adds 10000 to the AI state; open-coded on PC in `police_board_suspend_npcs` |
| 0x00349f60 | `NeserANedejchej__8C_entityFv` | subtracts 10000; open-coded on PC in `police_board_resume_npcs` |
| 0x0034a290 | `UpdateAttention__8C_entityFv` | 3144 B; builds the per-human attention-delay table (below) |
| 0x0034aff0 | `GetAttentionDelay__8C_entityFP7C_human` | 92 B; reads that table |
| 0x0034b050 | `SightFilter__8C_entityFv` | 240 B; called only by the two ticks of `ai_sight_manager`, itself PS2-only (below) |

**The PS2-only members.** `SightFilter` belongs to `ai_sight_manager` (below).
`InvalidatePaths` is called only by `InterCity_ChangeMission`, part
of the PS2's city streaming. `canAim` opens with `ai_framerater::GetFPS` (the frame-budget throttle
the PC does not have) and caches its line test in PS2 `+0x1480`; the PS2 `actionTick` /
`actionTick_2` pair calls it 8 times, and `entity_action_tick` makes no collision call at all. `UpdateAttention` builds a
`{delay, C_human *}` table at PS2 `+0x1484` that `GetAttentionDelay` reads from `ai_vis_logs::Tick`
(default 668 ms, +200 in one state); the PC's fused `ai_vis_logs_tick` has no such lookup, and the
3144-byte builder cannot be inlined into the PC `entity_update` (256 B) or `entity_game_init`
(1664 B).

**`C_program` internals differ.** Only the vector base at `program+0x10` coincides:

| | PC (`entity_script_is_fake`) | PS2 (`isFakeScript`) |
|---|---|---|
| instruction list | `{begin @ +0x10, end @ +0x14}`, count **computed** as `(end−begin)>>3` | `{count @ +0xc, base @ +0x10}` — count **stored** |
| pc | `+0x1c` | `+0x14` |
| cleared on the fake path | `+0x60` (= entity `+0xafc`) | `+0x54` (= entity `+0xc44`) |

PS2's `C_program` sits at `C_entity+0xbf0`, proven by three methods that take the program as `this`
(`IsEventID`, `SetEvent`, `CallProcess`, all reading `+0xc`/`+0x10`/`+0x14`) plus `isFakeScript`,
which inlines the same access entity-relative at `+0xbfc`/`+0xc00`/`+0xc04`.

**`GetProgram`'s skew differs per build.** PS2 returns `program + 8` on every class that overrides it
(`C_detector` `+0x80` → `+0x88`, `C_entity` `+0xbf0` → `+0xbf8`; `C_actor`'s override returns 0):
on both builds the getter returns the instruction vector's header, which the PS2 build keeps at
`program+0x8` (count at `+0xc`, base at `+0x10`) and the PC at `program+0xc` (§4). The PC skew is
`0xc` (`+0xa9c` → `+0xaa8`). Use `0xc` for PC callsites and `8` for PS2 ones, and do not carry
one across. The `C_detector` case is what settles the PS2 side: `AI__10C_detector` reads `+0x94` (pc)
and `+0x8c` (count) and then calls `CallProcess__9C_program` with `a0` set to `this + 0x80` in the
delay slot — so the program is at `+0x80` while the getter returns `+0x88`.

**Perception is throttled on PS2 and not on PC.** PS2's `AI__8C_entity` calls `Tick__11ai_vis_logs`
**zero** times. Instead a central **`ai_sight_manager`** (7 methods: `Init` / `Add(C_entity*)` /
`Del` / `Next` / `NextCorpses` / `Tick` / `TickCorpses`), driven by `Tick__10ai_manager`,
round-robins: each frame it advances a cursor and ticks only **one** entity's vis_logs. PS2's
`GameInit__8C_entity` calls `Add__16ai_sight_manager` ×2 and `GameDone` calls
`Del__16ai_sight_manager` + `Del__16ai_panic_manager`, none of which has a PC equivalent.
**`ai_sight_manager` is PS2-only.** Outside its own class it is called by `ai_manager::Init` /
`Destroy` / `Tick`, by `C_entity::GameInit` / `GameDone` / `Death` / `ChangeState` /
`NeserADejchej` / `NeserANedejchej`, and by five `C_shvestky` methods. `ChangeState`, the two
`Neser*` and `Tick__10ai_managerFUi` have no PC function, and the PC twins of the others drop
exactly the sight-manager statement:

| PC function | PC statements | PS2 twin | PS2 statements |
|---|---|---|---|
| `police_manager_free_temp_enemy` | `human_deactivate`, `entity_reset_state` | `FreeTempEnemy` | `Deactivate`, `if (kind == 0x1b) Del`, `ResetState` |
| `entity_game_done` | ..., `using_object_del_object` | `GameDone` | ..., `DelObject`, sight `Del`, panic `Del` |
| `entity_death` | ..., `ai_fight_manager_leave_party` | `Death` | ..., `LeaveParty`, sight `Del`, panic `Del` |

The PC `ai_manager` keeps a code-less two-vector member where the PS2 places the sight manager
(`structs/ai_manager.md` §7). Gameplay consequence, worth an in-game check (§11): on PS2 an NPC's
vision updates only on its turn, so perception latency scales with the number of live NPCs, which
predicts PS2 NPCs are slower to notice the player in crowded scenes.

**The `ai_action` factory set (§6).** PS2's `ai_action_manager` exposes exactly **35** typed
factories, the same set as the PC; `NewJob` / `NewModifier` / `NewIdle` are **install wrappers**
taking an *existing* `ai_action*`, not factories. `GenUID__17ai_action_managerFv` has exactly 35
callers, all of them `New*` factories, so the PS2 has no producer for the five factory-less types
either. Inner payload sizes differ per build (type `0x24`: PS2 `0x90` against PC `0x84`; types
`0x1e` and `0x21`: PS2 `0x70` against PC `0x58` / `0x60`) — expected MIPS-vs-x86 packing.

**The type-6 read is in both builds.** `PanoveCekamVasNaWCSesynchronizujemSiCas__16ai_police_actionFUi`,
the twin of `police_action_tick_sighting_timers`, makes the same `*job == 6` test and reads PS2
`+0x40` / `+0x68`, the type-`0x21` offsets of that build, while PS2 `NewFire` also allocates `0xc`
bytes (§6).

**Other structural differences in the tables:** the PC fuses `Tick` + `TickCorpses`
into one `ai_vis_logs_tick` (`structs/ai_vis_logs.md` §3c); PS2 splits `actionTick` into two functions where MSVC emitted one
(§3); PS2's `ChangeState` is inlined on PC (below); the savegame "State" constant differs per build
(PC `0x168`, PS2 `0x14c`).

## 10. Related

- `structs/actor.md` (the `C_actor` base), `structs/human.md` (the `C_human` base).
- `structs/ai_action_manager.md` — the `+0x1164` action-queue sub-object.
- `structs/ai_vis_logs.md`, `structs/ai_sensors.md`, `structs/ai_character.md`, `structs/ai_logs.md`,
  `structs/ai_fight_modes.md`, `structs/ai_ghost.md`, `structs/ai_blob_log.md` — the AI sub-objects.
- `structs/program.md` — the `C_program` script VM.
- `basic/artifacts/actor_kind.md` — the kind enum: `0x1b` is `C_entity`, and the script name `Enemy`.

## 11. Open items

| Item | State |
|---|---|
| PS2 perception latency | the round-robin predicts PS2 NPCs notice the player later in crowded scenes than PC NPCs; not tested in game (§9) |
| Factory payload fields | the `arg_*` and `unk_*` fields of §1e to §1ab are named from their factories only; `entity_action_tick` reads them through its type arms (§2h to §2ae list the readers whose reads the decomp types) |
