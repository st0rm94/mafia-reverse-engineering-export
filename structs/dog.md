# `C_dog` — the guard dog

**Created** 2026-08-13 12:57 +0200 · **Modified** 2026-12-31 13:36 +0100

A patrolling guard dog. It walks a route of `C_web_node`s, remembers which connections
it has found blocked, re-plans through `ai_wayfind` when it gets stuck, and switches to
an attack state when the player comes close enough. Hurt, it leaves blood stains; after
stepping into blood it leaves ten fading bloody paw prints (§6). It can be decapitated, and a
vehicle at speed kills it in one hit.

Its whole behaviour hangs off one field, the **state at `+0xb4`** (§2a). `dog_enter_state` writes it and picks the
animation that goes with the state; `dog_ai` makes the two moves 6 -> 8 and 8 -> 7 by itself. Every other method either reads
the state or feeds it.

| | |
|---|---|
| PC prefix | `dog_` |
| PC kind (`+0x10`) | `0x15` |
| PC vtable | `g_dog_vt` @ `0x0063c0d0` (39 slots) |
| PC base class | `C_actor` (`structs/actor.md`), not `C_entity` (§4) |
| PC instance size | `0x310` (entity factory `case 0x15`) |
| PC constructor | `dog_ctor` @ `0x0047ab60` |
| PC translation unit | `[0x0047aae0, 0x004800c0)`, guard to guard: 52 starts, all named. The unit's head holds five `C_detector` functions and its tail the helpers of §9 |
| PS2 class | `C_dog`, 40 methods, 38 mapped |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

```c
typedef struct C_dog {                         /* 0x310 bytes */
    /* +0x000 */ C_actor   base;               // [H] kind 0x15 at +0x10, frame at +0x68
    /* +0x070 */ float     walk_speed;         // [H] 1.0; the speed cap in state 1
    /* +0x074 */ float     run_speed;          // [H] 5.5; the speed cap in every other moving state
    /* +0x078 */ float     acceleration;       // [H] 4.0; units per second per second towards the cap
    /* +0x07c */ float     max_health;         // [H] 100.0; dog_game_init copies it into health
    /* +0x080 */ float     bite_damage;        // [H] 40.0; dog_ai passes it to the target's Hit (slot 31) in state 8
    /* +0x084 */ float     acquire_range;      // [H] 20.0; dog_acquire_player_target chases a player closer than this
    /* +0x088 */ bool      starts_hostile;     // [H] 1; dog_game_init copies it into +0x30f
    /* +0x089 */ bool      print_flag;         // [H] set by dog_arm_bloody_paw_prints, cleared at 0 prints
    /* +0x08c */ int32_t   sound_id[5];        // [H] the sound id of each slot; saved and duplicated (§7)
    /* +0x0a0 */ I3D_sound *sound[5];          // [H] the live object of each slot, lazily created (§7)
    /* +0x0b4 */ E_dog_state state;            // [H] the behaviour state (§2a)
    /* +0x0b8 */ S_vector  forward;            // [H] unit heading (§2)
    /* +0x0c4 */ uint8_t   unused_c4[12];      // [U] no access (.text scan)
    /* +0x0d0 */ float     health;             // [H] dog_hit subtracts damage; dog_on_collision subtracts 100
    /* +0x0d4 */ float     speed;              // [H] the current speed; accelerates to the cap
    /* +0x0d8 */ int32_t   unread_d8;          // [U] the ctor's 0; no reader (.text scan)
    /* +0x0dc */ E_dog_anim anim_cur;          // [H] last clip id pushed to the machine (§2b)
    /* +0x0e0 */ E_dog_anim anim_pending;      // [H] clip id dog_apply_pending_anim plays next (§2b)
    /* +0x0e4 */ bool      anim_play_once;     // [H] anim_machine_set_anim's play-once flag
    /* +0x0e5 */ bool      anim_use_track;     // [H] anim_machine_set_anim's track flag: loads <clip>.tck, forces play-once
    /* +0x0e6 */ bool      anim_tick_enabled;  // [H] dog_ai ticks the machine only while set; no store of 0
    /* +0x0e7 */ bool      overlay_active;     // [H] state 0x10: the bark overlay is playing
    /* +0x0e8 */ C_animations_machine_de_luxe anim; // [H] embedded, 0x128 bytes (structs/anim_machine.md)
    /* +0x210 */ I3D_animation_set *overlay_anim;   // [H] Dbark3, opened on entry to state 0x10
    /* +0x214 */ uint32_t  overlay_elapsed;    // [H] ms the overlay has played
    /* +0x218 */ uint32_t  overlay_duration;   // [H] the clip's length, from the object's virtual +8
    /* +0x21c */ uint32_t  unread_21c;         // [U] the ctor's 0; no reader (.text scan)
    /* +0x220 */ uint32_t  unread_220;         // [U] the ctor's 200; no reader (.text scan)
    /* +0x224 */ uint32_t  bleed_elapsed;      // [H] ms towards the next blood drop below a third of max_health
    /* +0x228 */ uint32_t  bleed_period;       // [H] 2000
    /* +0x22c */ uint32_t  wait_elapsed;       // [H] ms spent in state 9
    /* +0x230 */ uint32_t  wait_period;        // [H] 1000 + a random amount, set on entry to state 9
    /* +0x234 */ tDynamicCollObject *coll_sphere;    // [H] owned; a sphere (type 0x42), word +0x08 = 0x100002; erased by Death / GameDone
    /* +0x238 */ tDynamicCollObject *coll_box;       // [H] owned; an oriented box (type 0x40), word +0x08 = 0x100001; erased by Death / GameDone
    /* +0x23c */ S_vector  destination;        // [H] the route goal
    /* +0x248 */ S_vector  ground_normal;      // [H] out-param of dog_snap_to_ground's ray; saved
    /* +0x254 */ S_matrix  inverse_world;      // [H] inverse of the frame's world matrix; both collision objects' +0x40
    /* +0x294 */ S_matrix  world;              // [H] copy of the frame's world matrix
    /* +0x2d4 */ C_web_node *node_cur;         // [H] the current route node, record stride 0x1e
    /* +0x2d8 */ C_web_node *node_prev;        // [H] avoids doubling back
    /* +0x2dc */ uint32_t  ground_elapsed;     // [H] ms towards the next ground ray
    /* +0x2e0 */ uint32_t  ground_period;      // [H] 200
    /* +0x2e4 */ uint32_t  target_elapsed;     // [H] ms towards the next target test
    /* +0x2e8 */ uint32_t  target_period;      // [H] 2000, or 4000 after a lost chase
    /* +0x2ec */ uint32_t  idle_elapsed;       // [H] 0 on entry to state 0xc; no reader (.text scan)
    /* +0x2f0 */ uint32_t  idle_period;        // [H] 300 on entry to state 0xc; no reader (.text scan)
    /* +0x2f4 */ C_actor  *enemy;              // [H] the acquired player; cleared on return to patrol
    /* +0x2f8 */ ai_path  *path;               // [H] owned; destroyed on every re-plan
    /* +0x2fc */ std::vector<blocked_con> blocked; // [H] the blocked connections the dog remembers; the route search reads them
    /* +0x30c */ uint8_t   blood_drops;        // [H] drops spawned by dog_update and dog_hit; stops at 10
    /* +0x30d */ uint8_t   print_total;        // [H] the alpha denominator, synced from +0x30e
    /* +0x30e */ uint8_t   prints_left;        // [H] armed to 10, one per placed print
    /* +0x30f */ bool      hostile;            // [H] gates dog_update's target test; from +0x088 at GameInit, set by dog_hit
} C_dog;
```

**Why five sounds.** `sound_id` and `sound` are parallel, one entry per sound slot of §7: `dog_create_all_sounds`,
`dog_release_all_sounds` and the ctor's loop all run to 5, and each slot has its own job (footstep, a slot nothing plays, bark,
yelp, attack). `unread_21c` / `unread_220`, a timer pair the ctor sets to 0 / 200 and nothing arms, and
`unused_c4` are kept so that the typedef stays contiguous.

## 2. Field evidence

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | base | H | `dog_ctor`, `dog_dtor` | `dog_ai`, `dog_save_game_load`, `dog_game_init`, `dog_game_done`, `dog_spawn_severed_head`, `dog_hit`, `dog_death`, `dog_follow_path`, `dog_move_toward_target`, `dog_turn_toward_target`, `dog_enter_state`, `dog_update`, `dog_test_move_collision`, `dog_choose_next_web_node`, `dog_snap_to_ground`, `dog_frame_notify_callback`, `dog_place_bloody_paw_print`, `dog_create_all_sounds`, `dog_create_sound_slot`, `dog_acquire_player_target`, `dog_replan_path`, `dog_set_destination_and_plan`, `dog_save_game_get_size`, `dog_save_game_save` | the vtable; kind at `+0x10` from the ctor; `+0x1c`, `+0x24..+0x38`, `+0x68` are `C_actor` fields (`structs/actor.md`) |
| +0x70 | walk_speed | H | `dog_ctor`, `dog_load_data`, `dog_duplicate_from` | `dog_move_toward_target`, `dog_save_data` | - |
| +0x74 | run_speed | H | `dog_ctor`, `dog_load_data`, `dog_duplicate_from` | `dog_move_toward_target`, `dog_save_data` | - |
| +0x78 | acceleration | H | `dog_ctor`, `dog_load_data`, `dog_duplicate_from` | `dog_move_toward_target`, `dog_save_data` | - |
| +0x7c | max_health | H | `dog_ctor`, `dog_load_data`, `dog_duplicate_from` | `dog_game_init`, `dog_save_data`, `dog_update` | - |
| +0x80 | bite_damage | H | `dog_ctor`, `dog_load_data`, `dog_duplicate_from` | `dog_ai`, `dog_save_data` | - |
| +0x84 | acquire_range | H | `dog_ctor`, `dog_load_data`, `dog_duplicate_from` | `dog_acquire_player_target`, `dog_save_data` | - |
| +0x88 | starts_hostile | H | `dog_ctor`, `dog_load_data`, `dog_duplicate_from` | `dog_game_init`, `dog_save_data` | - |
| +0x89 | print_flag | H | `dog_arm_bloody_paw_prints`, `dog_ctor`, `dog_game_init`, `dog_place_bloody_paw_print` | `dog_frame_notify_callback` | `dog_frame_notify_callback` reads it (§8) |
| +0x8c | sound_id | H | `dog_ctor`, `dog_load_data` | `dog_create_sound_slot`, `dog_duplicate_from`, `dog_save_data`, `dog_create_all_sounds` | - |
| +0xa0 | sound | H | `dog_create_sound_slot` | `dog_create_all_sounds`, `dog_ctor`, `dog_get_sound`, `dog_hit`, `dog_on_collision`, `dog_release_all_sounds`, `dog_stop_sound` | - |
| +0xb4 | state | H | `dog_ai`, `dog_ctor`, `dog_enter_state`, `dog_game_init`, `dog_save_game_load` | `dog_ai`, `dog_move_toward_target`, `dog_save_game_load`, `dog_save_game_save`, `dog_snap_to_ground`, `dog_update` | §2a |
| +0xb8 | forward | H | `dog_turn_toward_target`, `dog_update`, `dog_game_init` | `dog_ai`, `dog_follow_path`, `dog_game_init`, `dog_turn_toward_target`, `dog_update` | copied from the frame by `dog_update`, rotated at 4 rad/s by `dog_turn_toward_target` |
| +0xc4 | unused_c4 | U | - | - | no access (.text scan) |
| +0xd0 | health | H | `dog_game_init`, `dog_hit`, `dog_on_collision`, `dog_save_game_load` | `dog_hit`, `dog_on_collision`, `dog_save_game_save`, `dog_update` | - |
| +0xd4 | speed | H | `dog_ctor`, `dog_move_toward_target` | `dog_move_toward_target` | - |
| +0xd8 | unread_d8 | U | `dog_ctor` | - | the ctor's 0; no reader (.text scan) |
| +0xdc | anim_cur | H | `dog_apply_pending_anim`, `dog_ctor`, `dog_game_init`, `dog_save_game_load` | `dog_apply_pending_anim`, `dog_save_game_save` | - |
| +0xe0 | anim_pending | H | `dog_ai`, `dog_ctor`, `dog_enter_state`, `dog_game_init`, `dog_move_toward_target`, `dog_save_game_load` | `dog_apply_pending_anim` | - |
| +0xe4 | anim_play_once | H | `dog_ai`, `dog_ctor`, `dog_enter_state`, `dog_game_init`, `dog_move_toward_target`, `dog_save_game_load` | `dog_apply_pending_anim`, `dog_save_game_save` | `dog_apply_pending_anim` calls `anim_machine_set_anim(clip, 0, 0, +0xe4, 4.0, start, +0xe5, 0, 0, 0, -1)`, the argument shape of `pumper_set_anim` (`structs/pumper.md` §2); in the callee's parameter order this is the play-once flag (`structs/anim_machine.md` §2 `stage0_play_once`). 1 in states 2, 3, `0xd`, `0xf`, `0x11` and the attack (`dog_ai` case 8), the clips whose end `dog_ai` waits for |
| +0xe5 | anim_use_track | H | `dog_ai`, `dog_ctor`, `dog_enter_state`, `dog_game_init`, `dog_move_toward_target`, `dog_save_game_load` | `dog_apply_pending_anim`, `dog_save_game_save` | the track parameter of `anim_machine_set_anim`: when set the callee loads `<clip>.tck` and forces play-once (`structs/pumper.md` §2). 1 in states 9 and `0xf` only (the `Dbreath` wait, `Ddeath`) |
| +0xe6 | anim_tick_enabled | H | `dog_ai`, `dog_game_init` | `dog_ai` | both writers store 1 |
| +0xe7 | overlay_active | H | `dog_ai`, `dog_game_init`, `dog_save_game_load` | `dog_ai`, `dog_save_game_save` | - |
| +0xe8 | anim | H | `dog_ctor` | `dog_acquire_player_target`, `dog_ai`, `dog_apply_pending_anim`, `dog_dtor`, `dog_game_init`, `dog_hit`, `dog_return_to_patrol`, `dog_save_game_save` | the receiver of the machine's methods; its own fields are in `structs/anim_machine.md` |
| +0x210 | overlay_anim | H | `dog_ctor`, `dog_enter_state` | `dog_ai`, `dog_enter_state` | - |
| +0x214 | overlay_elapsed | H | `dog_ai`, `dog_ctor`, `dog_enter_state` | `dog_ai` | - |
| +0x218 | overlay_duration | H | `dog_ctor`, `dog_enter_state` | `dog_ai` | - |
| +0x21c | unread_21c | U | `dog_ctor` | - | the ctor's 0; no reader (.text scan) |
| +0x220 | unread_220 | U | `dog_ctor` | - | the ctor's 200; no reader (.text scan) |
| +0x224 | bleed_elapsed | H | `dog_ctor`, `dog_game_init`, `dog_save_game_load`, `dog_update` | `dog_save_game_save`, `dog_update` | - |
| +0x228 | bleed_period | H | `dog_ctor`, `dog_game_init`, `dog_save_game_load`, `dog_update` | `dog_save_game_load`, `dog_update` | - |
| +0x22c | wait_elapsed | H | `dog_ai`, `dog_ctor`, `dog_enter_state` | `dog_ai` | - |
| +0x230 | wait_period | H | `dog_ctor`, `dog_enter_state` | `dog_ai` | - |
| +0x234 | coll_sphere | H | `dog_ctor`, `dog_death`, `dog_game_done`, `dog_game_init` | `dog_acquire_player_target`, `dog_ai`, `dog_death`, `dog_game_done`, `dog_game_init`, `dog_snap_to_ground`, `dog_update`, `dog_test_move_collision` | - |
| +0x238 | coll_box | H | `dog_ctor`, `dog_death`, `dog_game_done`, `dog_game_init` | `dog_death`, `dog_game_done`, `dog_game_init`, `dog_update` | - |
| +0x23c | destination | H | `dog_ctor`, `dog_enter_state`, `dog_set_destination_and_plan`, `dog_game_init`, `dog_save_game_load` | `dog_ai`, `dog_game_init`, `dog_replan_path`, `dog_save_game_load`, `dog_save_game_save`, `dog_set_destination_and_plan` | - |
| +0x248 | ground_normal | H | `dog_snap_to_ground`, `dog_save_game_load` | `dog_save_game_load`, `dog_save_game_save`, `dog_update` | written through the ray's out-parameter |
| +0x254 | inverse_world | H | `dog_game_init`, `dog_update` | - | - |
| +0x294 | world | H | `dog_update` | - | no reader of the copy in the class |
| +0x2d4 | node_cur | H | `dog_choose_next_web_node`, `dog_ctor`, `dog_enter_state`, `dog_game_init`, `dog_replan_path`, `dog_return_to_patrol`, `dog_save_game_load` | `dog_choose_next_web_node`, `dog_game_init`, `dog_is_segment_blocked`, `dog_replan_path`, `dog_save_game_save` | - |
| +0x2d8 | node_prev | H | `dog_choose_next_web_node`, `dog_enter_state`, `dog_game_init`, `dog_replan_path`, `dog_save_game_load` | `dog_choose_next_web_node`, `dog_save_game_save` | - |
| +0x2dc | ground_elapsed | H | `dog_ctor`, `dog_save_game_load`, `dog_snap_to_ground` | `dog_save_game_save`, `dog_snap_to_ground` | - |
| +0x2e0 | ground_period | H | `dog_ctor`, `dog_save_game_load`, `dog_snap_to_ground` | `dog_save_game_load`, `dog_snap_to_ground` | - |
| +0x2e4 | target_elapsed | H | `dog_acquire_player_target`, `dog_ai`, `dog_ctor`, `dog_save_game_load`, `dog_update` | `dog_save_game_save`, `dog_update` | - |
| +0x2e8 | target_period | H | `dog_acquire_player_target`, `dog_ai`, `dog_ctor`, `dog_save_game_load` | `dog_save_game_load`, `dog_save_game_save`, `dog_update` | - |
| +0x2ec | idle_elapsed | H | `dog_ctor`, `dog_enter_state`, `dog_game_init` | - | 0 from the ctor, `dog_game_init` and on entry to state `0xc`; no reader (.text scan) |
| +0x2f0 | idle_period | H | `dog_ctor`, `dog_enter_state`, `dog_game_init` | - | 0 from the ctor and `dog_game_init`, 300 on entry to state `0xc`; no reader (.text scan) |
| +0x2f4 | enemy | H | `dog_acquire_player_target`, `dog_ai`, `dog_ctor`, `dog_game_init`, `dog_hit`, `dog_return_to_patrol`, `dog_save_game_load` | `dog_acquire_player_target`, `dog_ai`, `dog_enter_state` | - |
| +0x2f8 | path | H | `dog_ctor`, `dog_replan_path`, `dog_set_destination_and_plan` | `dog_ai`, `dog_follow_path`, `dog_move_toward_target`, `dog_replan_path`, `dog_set_destination_and_plan`, `dog_update` | - |
| +0x2fc | blocked | H | `dog_ctor`, `dog_dtor`, `dog_follow_path`, `dog_game_done`, `dog_game_init` | `dog_dtor`, `dog_follow_path`, `dog_game_done`, `dog_game_init`, `dog_is_segment_blocked`, `dog_replan_path`, `dog_set_destination_and_plan` | stride `0x10`; begin `+0x300`, end `+0x304`, cap `+0x308`; `dog_game_init` and `dog_game_done` empty it and keep the buffer |
| +0x30c | blood_drops | H | `dog_ctor`, `dog_game_init`, `dog_hit`, `dog_save_game_load`, `dog_update` | `dog_hit`, `dog_save_game_save`, `dog_update` | - |
| +0x30d | print_total | H | `dog_arm_bloody_paw_prints`, `dog_ctor`, `dog_game_init` | `dog_place_bloody_paw_print` | - |
| +0x30e | prints_left | H | `dog_arm_bloody_paw_prints`, `dog_ctor`, `dog_game_init`, `dog_place_bloody_paw_print` | `dog_arm_bloody_paw_prints`, `dog_place_bloody_paw_print` | - |
| +0x30f | hostile | H | `dog_game_init`, `dog_hit`, `dog_save_game_load` | `dog_save_game_save`, `dog_update` | - |

### 2a. `state`

`dog_enter_state(state, range)` stores `state`, or `rand_range(range)` when `range` is not 0, so `(4, 2)` means walk or run at
random and `(4, 4)` any of states 0 to 3. State 4, `DOG_RANDOM`, is only that argument: it has no arm in either function and is
never stored in the field. The names are the constants of the
4-byte enum `E_dog_state`, the type of the field and of `dog_enter_state`'s parameter.

| Value | Name | Meaning | Evidence |
|---|---|---|---|
| 0 | `DOG_RUN_ROUTE` | run the route, clip `Drun` | `dog_follow_path`; route done -> `(4, 4)`, blocked -> 5 |
| 1 | `DOG_WALK_ROUTE` | walk the route, clip `Dwalk`, speed cap `walk_speed` | the same |
| 2 | `DOG_BARK` | bark, clip `Dbark1` | clip end -> `(4, 2)` |
| 3 | `DOG_SIT_DOWN` | sit down, clip `Dsit` | clip end -> `0x10` |
| 4 | `DOG_RANDOM` | one of the states below `range` at random | an argument of `dog_enter_state` only, always with a range |
| 5 | `DOG_REANCHOR` | re-anchor | `dog_enter_state` takes the nearest web node, then `(4, 2)` |
| 6 | `DOG_CHASE` | chase `enemy`, clip `Dbreath` | re-plans when the enemy moved 0.3; within 1.3 with a clear line -> 8; a lost route -> `target_period` 4000 and back to patrol |
| 7 | `DOG_ATTACK` | attack, clip `Datack` | clip end -> 6, or 3 when the target's `+0x5e` is set |
| 8 | `DOG_TURN_TO_TARGET` | turn to the destination | turned -> 7: in two of three cases the target's `Hit` runs with `bite_damage`, and sound slot 4 plays |
| 9 | `DOG_WAIT` | wait, clip `Dbreath` | `wait_period` elapsed -> 6; no code enters this state |
| 10 (`0xa`) | `DOG_RETURN_TO_ENEMY_POINT` | go back to the point the enemy held | `dog_follow_path`; done -> `dog_acquire_player_target`, blocked -> 5 |
| `0xc` | `DOG_INIT_IDLE` | the state `dog_game_init` leaves, clip `Dstand` | the next tick -> `(4, 2)` |
| `0xd` | `DOG_STAND_UP` | stand up, clip `Dstand` | clip end -> `(4, 2)` |
| `0xe` | `DOG_HURT` | hurt, clip `Dhit` | clip end -> `dog_acquire_player_target` |
| `0xf` | `DOG_DEAD` | dead, clip `Ddeath` | clip end -> virtual `+0x74`, `actor_set_act_state(2)` |
| `0x10` | `DOG_SITTING` | sitting, clip `Dsitting`, with the `Dbark3` overlay | overlay end -> `0xd` |
| `0x11` | `DOG_CLIP_DDRB` | clip `Ddrb` | clip end -> `0xd` |

### 2b. `E_dog_anim` — the values of `anim_pending` and `anim_cur`

A 4-byte enum: the clip ids `dog_apply_pending_anim` switches on. The names are the clip names.

| Value | Name | Clip |
|---|---|---|
| 0 | `DOG_ANIM_BREATH` | `Dbreath` |
| 1 | `DOG_ANIM_WALK` | `Dwalk` |
| 2 | `DOG_ANIM_RUN` | `Drun` |
| 3 | `DOG_ANIM_SIT` | `Dsit` |
| 4 | `DOG_ANIM_STAND` | `Dstand` |
| 5 | `DOG_ANIM_HIT` | `Dhit` |
| 6 | `DOG_ANIM_DEATH` | `Ddeath` |
| 7 | `DOG_ANIM_SITTING` | `Dsitting` |
| 8 | `DOG_ANIM_BARK1` | `Dbark1` |
| 9 | `DOG_ANIM_TURN_L` | `DturnL` |
| `0xa` | `DOG_ANIM_TURN_R` | `DturnR` |
| `0xb` | `DOG_ANIM_ATTACK` | `Datack` |
| `0xc` | `DOG_ANIM_DRB` | `Ddrb` |

## 3. Method family

38 of the 40 PS2 methods mapped; the other 2 are in §10. An override of the `C_actor` vtable carries its slot.

### 3a. Construction & destruction

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0047aae0 | `crt_static_init_guard_0047aae0` | the translation unit | - | - | - | the unit's `.CRT$XCU` initializer |
| 0x0047ab00 | `crt_atexit_register_0047ab00` | the translation unit | - | - | - | registers the unit's static destructor |
| 0x0047ab60 | `dog_ctor` | instance | `__ct__5C_dogFv` | 0x0014c790 | CONFIRMED | construct a C_dog |
| 0x0047ad60 | `dog_scalar_deleting_dtor` | instance | - | - | - | slot 16: MSVC-only construct |
| 0x0047ad80 | `dog_dtor` | instance | `__dt__5C_dogFv` | 0x0014ca50 | CONFIRMED | destroy a C_dog |

### 3b. Accessors

None.

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x0047ae00 | `dog_save_data` | `SaveData__5C_dogFP7C_chunk` | 0x0014cb20 | CONFIRMED | slot 19: write a version byte 1 and the designer fields into a mission chunk, `0x2e` bytes |
| 0x0047af40 | `dog_load_data` | `LoadData__5C_dogFP7C_chunk` | 0x0014ccc0 | CONFIRMED | slot 20: read the designer fields back out of a mission chunk; the version is not tested |
| 0x0047b160 | `dog_duplicate_from` | `DuplicateFrom__5C_dogFP7C_actor` | 0x0014d100 | CONFIRMED | slot 21: copy another dog's designer band onto this one |
| 0x0047b1c0 | `dog_game_init` | `GameInit__5C_dogFv` | 0x0014d180 | CONFIRMED | slot 25: bring the dog to life when the scene starts |
| 0x0047b680 | `dog_load_tracks` | `LoadTCK__5C_dogFv` | 0x0014d880 | CONFIRMED | load the dog's three keyframe tracks |
| 0x0047b6a0 | `dog_game_done` | `GameDone__5C_dogFv` | 0x0014d8c0 | CONFIRMED | slot 26: tear the dog down at scene end; the last route `path` is not freed (possible game bug, static reading) |
| 0x0047b800 | `dog_spawn_severed_head` | `LoseHead__5C_dogFRC8S_vector` | 0x0014db00 | CONFIRMED | detach the dog's head and spawn it as a `C_drop_in_weapon` with the item `ITEM_DOGS_HEAD` |
| 0x0047bdd0 | `dog_hit` | `Hit__5C_dogF10E_hit_typeRC8S_vectorRC8S_vectorRC8S_vectorfP7C_actorUiP9I3D_frame` | 0x0014e220 | CONFIRMED | slot 31: subtract the damage, set `hostile`, take a player attacker as `enemy`, spawn blood, enter a hurt or dead state; an explosion always takes the head off |
| 0x0047c190 | `dog_death` | `Death__5C_dogFv` | 0x0014e6c0 | CONFIRMED | slot 29: release the dog's world resources on death |
| 0x0047c210 | `dog_ai` | `AI__5C_dogFUi` | 0x0014e7a0 | CONFIRMED | slot 13: the dog's per-frame brain |
| 0x0047c990 | `dog_follow_path` | `SolvePath__5C_dogFUi` | 0x0014f170 | CONFIRMED | advance along the computed route, re-planning when blocked; returns an `E_dog_follow_result` (§5) |
| 0x0047d0e0 | `dog_move_toward_target` | `AI_walk_run__5C_dogFUiRC8S_vector` | 0x0014fac0 | CONFIRMED | step along the route at `speed`, accelerating to the state's cap; a step that `dog_test_move_collision` blocks is left out only when the route search finds no detour |
| 0x0047d450 | `dog_turn_toward_target` | `AI_turn__5C_dogFUiRC8S_vector` | 0x0014ff40 | CONFIRMED | rotate `forward` towards a point at 4 rad/s; returns true once within 0.349 rad (20 degrees) |
| 0x0047d7f0 | `dog_enter_state` | `ChooseAction__5C_dogFQ25C_dog7E_stateUc` | 0x00150320 | CONFIRMED | enter a behaviour state, given or at random, and select the clip that goes with it; most states also do some work of their own (stop the sounds, choose a node, plan a way) |
| 0x0047dba0 | `dog_update` | `Update__5C_dogFUi` | 0x00150900 | CONFIRMED | slot 14: per frame the look for the player (every `target_period` ms while `hostile`), the ground, the tilt to the slope, the collision objects, the path check and the bleeding |
| 0x0047e0e0 | `dog_apply_pending_anim` | `SetAnim__5C_dogFf` | 0x00150d90 | CONFIRMED | start the pending clip in the machine if it is not the running one; the argument is the place in the clip to start at, 0 to 1 |
| 0x0047e1e0 | `dog_test_move_collision` | `TestCollision__5C_dogFR8S_vector` | 0x00150ed0 | CONFIRMED | sweep a sphere along a step; true = something is in the way, and the step was changed to the free way or to a push of 0.02 along the hit normal |
| 0x0047e480 | `dog_choose_next_web_node` | `ChooseNextCheckPoint__5C_dogFb` | 0x001511b0 | CONFIRMED | pick the next patrol node, one of the two that need the smallest turn, and plan the way to it; without a usable one turn back |
| 0x0047e740 | `dog_is_segment_blocked` | `IsBlocked__5C_dogFUi` | 0x00151600 | CONFIRMED | has this dog found the connection to a given node blocked? |
| 0x0047e7f0 | `dog_snap_to_ground` | `ground__5C_dogFUi` | 0x001516e0 | CONFIRMED | drop the dog onto the surface beneath it, on a 200 ms timer |
| 0x0047e900 | `dog_frame_notify_callback` | `dog_notify_callback__FP9I3D_frame21LS3D_CALLBACK_MESSAGEUiUi` | 0x00151820 | CONFIRMED | a free function on both builds (§10), installed by `dog_game_init` on the frame named `notify` |
| 0x0047eaf0 | `dog_place_bloody_paw_print` | `BloodStep__5C_dogFUi` | 0x00151a80 | CONFIRMED | place one paw print under the frame the event names and decrement `prints_left` (§8) |
| 0x0047eda0 | `dog_create_all_sounds` | `InitSounds__5C_dogFv` | 0x00151c80 | CONFIRMED | create all five of the dog's sound objects |
| 0x0047ee10 | `dog_create_sound_slot` | `InitSound__5C_dogFUi` | 0x00151d70 | CONFIRMED | create one of the dog's five sound objects by index, or load the sound anew into the one that is there |
| 0x0047eeb0 | `dog_release_all_sounds` | `ReleaseSounds__5C_dogFv` | 0x00151e60 | CONFIRMED | release all five sound objects |
| 0x0047eee0 | `dog_get_sound` | `GetSound__5C_dogFUi` | 0x00151ee0 | CONFIRMED | fetch one sound object, creating it on first use |
| 0x0047ef20 | `dog_stop_sound` | `StopSound__5C_dogFUi` | 0x00151f30 | CONFIRMED | stop one of the dog's sounds |
| 0x0047ef40 | `dog_return_to_patrol` | `ReturnFromAttackAI__5C_dogFv` | 0x00151f80 | CONFIRMED | drop the enemy, take the nearest web node and enter one of the states 0 to 3 at random |
| 0x0047efb0 | `dog_acquire_player_target` | `TestEnemy__5C_dogFv` | 0x00152010 | CONFIRMED | look for the player and, if close enough, make him the target; returns true when the dog goes for him; the line test runs away from the player (possible game bug, static reading) |
| 0x0047f290 | `dog_replan_path` | `UnblockPath__5C_dogFv` | 0x00152410 | CONFIRMED | throw away the current route and plan a fresh one to the same destination; its first web node becomes `node_cur` |
| 0x0047f3a0 | `dog_set_destination_and_plan` | `UpdatePath__5C_dogFRC8S_vector` | 0x001525d0 | CONFIRMED | set a new destination and plan a route to it |
| 0x0047f490 | `dog_save_game_get_size` | `SaveGameGetSize__5C_dogFv` | 0x00152750 | CONFIRMED | slot 22: how many savegame bytes this dog needs |
| 0x0047f4a0 | `dog_save_game_save` | `SaveGameSave__5C_dogFPPv` | 0x00152770 | CONFIRMED | slot 23: write the dog into a savegame |
| 0x0047f680 | `dog_save_game_load` | `SaveGameLoad__5C_dogFPPv` | 0x001529a0 | CONFIRMED | slot 24: read the dog back out of a savegame; the saved heading is overwritten before it returns, and `enemy` is set for the states 6 and 7 only (both possible game bug, static reading) |
| 0x0047f950 | `dog_on_collision` | `Collision__5C_dogFP7C_actorRC8S_vectorRC8S_vectorRC8S_vectorfP9I3D_frame` | 0x00152ff0 | CONFIRMED | slot 30: a car or a tram ran into the dog: 100 health, whatever the speed |
| 0x0047f9e0 | `dog_arm_bloody_paw_prints` | `cbCollTester__5C_dogFP18tDynamicCollObject` | 0x001530d0 | CONFIRMED | slot 36: called by `collision_line_in_dynamics` (`case 0x48`) when the ground ray crosses a blood decal's sphere (§8) |
| 0x004ae890 | `actor_subclass_init_require_frame` | - | - | - | slot 18: an ICF fold shared with other classes (§9): `if (!frame) return false; return actor_init(frame) != 0;` |

### 3d. Free helpers

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x0047fe40 | `i3d_open_notify_forward_cb` | - | - | - | hands the message of an engine `open` to the caller's own callback (`structs/i3d_cache.md` §1d); taken by address at 60 places, 0 direct callsites; no dog method calls it |

## 4. It derives from `C_actor`, so it has no smell sense

`C_dog` is a **`C_actor`**, not a `C_entity`. It therefore has **none** of the C_entity
AI sub-objects — no `ai_sensors`, no `ai_logs`, no `ai_blob_log`, no `ai_action_manager`
(`structs/entity.md` §7 lists them; none is present here).

A scent sense would make the dog the obvious consumer of the `ai_sensors` smell band, but across
all 39 functions **nothing in this class touches a blob, a scent contact, the smell extrema or any
part of `ai_sensors`.**

What the dog actually has instead is `dog_acquire_player_target` — a raw distance test
against the player actor, re-armed every 2000 ms. That is the entire perception system.

⇒ The smell sense's consumers are elsewhere. The producer half is documented in
`structs/ai_blob_log.md` and `structs/ai_group.md` §5; the consumer half is **not in this class**.

## 5. Navigation — the part worth reusing

The dog is the cleanest small consumer of the whole navigation stack, which makes it a
good worked example for `structs/web_path.md` / `ai_wayfind.md` / `ai_path.md`:

| step | function | what it does |
|---|---|---|
| pick a goal | `dog_choose_next_web_node` | walks the current `C_web_node`'s connection list (`+0x18`, count byte `+0x1d`, stride 8), skipping one-way and blocked links |
| plan | `dog_set_destination_and_plan` | writes the destination, publishes the blocked list, runs the shortest-route search |
| walk | `dog_follow_path` → `dog_move_toward_target` → `dog_turn_toward_target` | consumes the `ai_path`, turns then steps |
| test | `dog_test_move_collision` | sweeps a sphere from 0.3 ahead of the dog over another 0.3 plus the step |
| re-plan | `dog_replan_path` | same search again after a blocked segment |
| remember | `dog_is_segment_blocked` | scans the `vector<blocked_con>` for this connection |

🔑 **The blocked-connection record is `blocked_con`** — the same type as
`C_entity+0x119c`.
The PC decomp shows only a stride-`0x10` array; the type name comes from the PS2 symbol
`reserve__Q23gif23vector<11blocked_con,2>Fi`, which is emitted **inside `C_dog.cpp`** (§10).
Each record is `{node_a, node_b, [U], expiry}`, and `dog_is_segment_blocked` compares the
node pair in **both orders**, so a blocked connection is undirected.

`dog_follow_path` writes the records. Three of its appends copy the path's embedded `blocked_con`
(`ai_path+0x30`) when the `ai_path` reports state 3 or a detour search makes it invalid
(`structs/ai_path.md`). The fourth belongs to a door on the way that is not open: one record per
connection from the waypoint before to the current one, with the expiry set to the mission
clock + 3000 ms. Each append is followed by `dog_replan_path`.

`dog_follow_path` returns the 4-byte enum `E_dog_follow_result`:

| Value | Name | Meaning |
|---|---|---|
| 0 | `DOG_FOLLOW_ON_THE_WAY` | the dog is still walking |
| 1 | `DOG_FOLLOW_DONE` | the route is finished; also the result of a successful new plan (possible game bug, static reading) |
| 2 | `DOG_FOLLOW_BLOCKED` | no route or no new plan; also when a second detour follows the first (possible game bug, static reading) |

The list is handed to the planner through the singleton field
`g_ai_wayfind_blocked_cons` (= `ai_wayfind + 0x5c`), set immediately before the
search (`dog_replan_path`, `dog_set_destination_and_plan`). Neither function clears it: the pointer stays
on this dog until the next search installs a list. `entity_script_tick` sets and clears the field for
`C_entity`'s own list.

## 6. The animation table

`dog_apply_pending_anim` maps `anim_pending` through a 13-case switch to a clip name; the table is in §2b, and its clip names identify
the class on their own.

The clips carry the events `dog_frame_notify_callback` reacts to, on the frame named `notify`.
In the shipped `.5DS` files a notes block is the flag dword `0x10`, a 16-bit count, the 16-bit
frame numbers and the 16-bit values. The values are the 4-byte enum `E_dog_notify_event`:
`DOG_NOTIFY_PAW_V` 1, `DOG_NOTIFY_PAW_P` 2, `DOG_NOTIFY_PAW_N` 4, `DOG_NOTIFY_PAW_J` 5, named after the paw
frames of §8, and `DOG_NOTIFY_BARK` `0x5a`.

| clip | note frames | values | what the callback does |
|---|---|---|---|
| `Dbark1.5DS` (id 8) | 3, 15, 24, 33 | `0x5a` ×4 | re-creates and plays sound slot 2 |
| `Dbark3.5DS` | 3, 15, 24, 33 | `0x5a` ×4 | the same; `dog_enter_state` loads this clip as a random overlay in state `0x10` |
| `Dwalk.5DS` (id 1) | 1, 5, 12, 16 | 1, 5, 2, 4 | footstep: sound slot 0, and a bloody paw print (§8) |
| `Drun.5DS` (id 2) | 4, 6, 9, 12 | 2, 1, 4, 5 | the same |

The severed head is a separate model, `hlavapsa.I3D` (Czech *hlava psa*), spawned by
`dog_spawn_severed_head`. `dog_load_tracks` loads three `.tck` keyframe tracks at start.

## 7. The sound bank

Five slots, two parallel arrays: ids at `+0x8c[5]`, live objects at `+0xa0[5]`.

| function | role |
|---|---|
| `dog_create_all_sounds` | build all five |
| `dog_create_sound_slot` | build one by index |
| `dog_get_sound` | fetch one, creating it on first use |
| `dog_stop_sound` | stop one |
| `dog_release_all_sounds` | release all five |

The slot index is the 4-byte enum `E_dog_sound`, the parameter of the three functions by index:

| Value | Name | Default id |
|---|---|---|
| 0 | `DOG_SOUND_FOOTSTEP` | `0x7f` |
| 1 | `DOG_SOUND_NOT_PLAYED` | `0x7f` |
| 2 | `DOG_SOUND_BARK` | `0x7e` |
| 3 | `DOG_SOUND_YELP` | `0x81` |
| 4 | `DOG_SOUND_ATTACK` | `0x80` |
| 5 | `DOG_SOUND_COUNT` | - |

Slot 2 is the bark re-triggered on the `0x5a` notes of the bark clips (§6), slot 3 the yelp played
by `dog_hit` and `dog_on_collision`, and slot 4 the attack sound `dog_ai` starts in state 8 only (clip
`Datack`); at the end of state 7 it calls `set_on_2(false, true)` on it when it is not playing. Slot 1 is created by `dog_create_all_sounds` and stopped by
`dog_enter_state`, but nothing fetches or plays it; its default id is slot 0's.

## 8. Bloody paw prints

A small closed loop worth reading as a unit, because four functions and three fields make
the whole feature:

1. `dog_snap_to_ground` casts the dog's ground ray every 200 ms with
   `g_collision_next_query_actor` set to the dog. When that ray crosses the collision sphere a
   blood decal carries, `collision_line_in_dynamics` (`case 0x48`) calls the dog's vtable
   slot 36 (`structs/collision.md` §5c, `structs/blood.md` §7e).
2. `dog_arm_bloody_paw_prints` (slot 36): when the print counter `+0x30e` is 0 it arms ten
   prints (`+0x30e` = `+0x30d` = 10); otherwise it re-syncs `+0x30d` to `+0x30e` and raises
   the print flag `+0x89`.
3. `dog_frame_notify_callback` — installed by `dog_game_init` on the frame named
   `notify` — fires on the footstep events 1/2/4/5 and, at effects quality above 1
   (`g_act_mission+0x9c`) while `+0x89` is set, calls
4. `dog_place_bloody_paw_print`, which places one decal of texture 8 (`2dogfoot.bmp`) under
   the paw frame the event names (`v`, `p`, `n`, `j`), with alpha `(+0x30e + 2) / +0x30d`,
   and decrements `+0x30e`, clearing `+0x89` when it reaches zero.

The dog's own bleeding is a different path: `dog_hit`, `dog_enter_state` and `dog_update`
spawn blood drops (`structs/blood.md` §6).

## 9. Not part of this class, and the slots it does not override

| PC VA | what it is |
|---|---|
| `0x0047ab10`–`0x0047ab50` | **five `C_detector` functions**, COMDAT-placed after the unit's own CRT pair: four `sub ecx,0x70; jmp` adjustor thunks plus `detector_get_program`. See `structs/detector.md` §4a |
| `0x0047fa10` | `i3d_cache_anim_create` — a method of the model/animation cache singleton at `0x006f93c8`, 12 callsites across `human_*`, `npc_*`, `anim_machine_set_anim`, `program_process_command` (`structs/i3d_cache.md`) |
| `0x0047fe40` | `i3d_open_notify_forward_cb` — the notify function of every engine `open` (`structs/i3d_cache.md` §1d), taken by address at 60 places; 0 direct callsites |
| `0x0047fe60` / `0x0047ffe0` / `0x00480040` | `i3d_cache_items_insert_one` / `i3d_cache_items_copy_range` / `i3d_cache_items_copy_backward_range` — container helpers for `C_I3D_cache<T>::S_itm` `{T *object, C_string name}`, the model / sound / animation cache record (`structs/i3d_cache.md`; 65 / 30 / 1 references) |
| `0x004800a0` | `i3d_cache_items_scalar_deleting_dtor` — the scalar deleting destructor of that element type; 2 callers, both outside this TU |

**Inherited, not overridden** (the vtable points outside the TU): slot 15 `NetDirect`,
slot 17 `Release__7C_actorFv`, slot 27 `ChangeState`, slot 28 `actor_get_actor_speed`,
slot 32 `GetMaterialID`, slot 34 `actor_get_bound_points_2d`, slots 35/37/38 shared
stubs.

**Slot 18 `Init` is an ICF fold, not a twin.** It points at `actor_subclass_init_require_frame`
(`0x004ae890`), outside the TU, whose body is `if (!frame) return false; return actor_init(frame)
!= 0;` — a body so trivial that MSVC folded every class's identical `Init` onto one function. That
is a role, not a twin.

## 10. PC vs PS2

* **Two PS2 methods are PS2-port-only:** `ChangeSceneInit__5C_dogFv` and
  `ChangeSceneDone__5C_dogFv`. A `ChangeScene` name is itself the city-streaming tell (the PS2
  loads the city in parts; the PC does not), and after the mapping in §3 no unclaimed PC
  start is left in the TU for either.
* **The class-band field delta is a flat `+0x11c`** on the designer band (PC `+0x70` ↔
  PS2 `+0x18c`) but it does **not** hold across the whole object — the sound arrays sit
  at PC `+0x8c`/`+0xa0` against PS2 `+0x14c`, and the blocked-connection vector at PC
  `+0x2fc` against PS2 `+0x33c`. Do not rebase band-wise. The designer fields agree: the PS2
  constructor writes 40.0 at `+0x19c` and 20.0 at `+0x1a0` (PC `+0x80` / `+0x84`), and the
  designer byte with default 1 sits at `+0x1b0` and is copied by `DuplicateFrom`.
* **The `C_web_node` record differs in size across builds** (PC `0x1e`, PS2 `0x20`) and
  every node-pointer computation in this class reflects it. Field offsets inside the
  record are identical — `structs/web_node.md`.
* **`dog_notify_callback` is a free function on both builds**, emitted between `ground`
  and `BloodStep` in the same source position, which is what pinned it.
* **PS2 allocates its `ai_blob`-style records through `ai_spageman`;** this class
  allocates nothing of the sort on either build, because it uses no scent (§4).

### 10a. PS2 methods without a PC function

| PS2 VA | PS2 method | Why there is no PC function |
|---|---|---|
| 0x00153100 | `ChangeSceneInit__5C_dogFv` | PS2-port-only: city streaming; no unclaimed PC start is left in the unit |
| 0x00153150 | `ChangeSceneDone__5C_dogFv` | PS2-port-only: city streaming; no unclaimed PC start is left in the unit |

## 11. Related

`basic/artifacts/actor_kind.md` §1 (the kind enum) · `structs/actor.md` (the base) ·
`structs/anim_machine.md` §4 (the embedded machine) · `structs/web_path.md` / `web_node.md` /
`ai_wayfind.md` / `ai_path.md` (the navigation stack it consumes) · `structs/detector.md` (the
previous TU) · `structs/door.md` (the next TU).

## 12. Open items

| item | state |
|---|---|
| a road kill | `dog_on_collision` enters state `0xf` and starts the clip; at its end `dog_ai` calls `dog_death`, which erases the collision objects and the light, and switches the dog off. A dog that `dog_hit` kills goes the same way, and no function of the class fades the body. What is seen of a road kill is not tested in game |
