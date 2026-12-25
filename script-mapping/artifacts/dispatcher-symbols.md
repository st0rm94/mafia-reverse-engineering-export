# Named locals, tail labels and accessors of `program_process_command`

**Created** 2026-06-16 21:58 +0200 · **Modified** 2026-12-25 17:48 +0100

`program_process_command` (the script-VM dispatcher) is one switch with 375 case arms. This document
explains the names that many arms share, in three categories:

1. **Function-scoped locals** — one name for one role in the whole function.
2. **Shared tail labels** — jump targets that several commands use.
3. **Field accessors** — three one-line getters on `C_game` that the boolean query cases call.

---

## 1. Function-scoped locals

Every arm opens the same way: it takes the instruction under the pc and then its payload, whose layout
`structs/program.md` §5h lists per command.

```c
cur_instr = vec_index_addr_stride_0x8(instr_vec, this->pc);
args = cur_instr->payload;          // whole numbers: args[0], args[1], ... in the order of the payload
```

| Local | Type | Role |
|---|---|---|
| `instr_vec` | `vector_S_instruction *` | the program's instruction vector (`C_program+0x0c`), set once at the top |
| `cur_instr` | `S_instruction *` | the instruction under the pc |
| `args` | `int *` | a payload of whole numbers |
| `float_args` | `float *` | a payload of floats |
| `reg_index` | `int` | a register index out of the payload, tested against `float_reg_count`, `frame_reg_count` or `actor_reg_count` |
| `flt_base` | `float *` | `this->float_regs` in the arms that work on runs of 3, 4 or 16 slots |
| `actor_kind` | `E_actor_kind` | the kind of an actor, in front of every cast to a class |
| `cmd_human`, `cmd_car`, `cmd_frame`, `cmd_actor`, `cmd_door`, `cmd_sound` | the class | the object the command works on, out of `act[]` or `frm[]` |
| `cur_game`, `cur_scene`, `cur_player` | `C_game *`, `I3D_scene *`, `C_actor *` | the game, the mission's scene, the active player |
| `actor_frame` | `I3D_frame *` | the frame of an actor |
| `tail_value` | `float` | the value for the shared store `script_flt_write` |
| `jump_label` | `char *` | the argument of `program_next_command`: a label's name, `NULL` for a step to the next line |

A payload with a record of its own has a pointer of that type, named after the group:

| Local | Record | Commands |
|---|---|---|
| `goto_args` | `S_program_goto_payload` | `goto`, `gosub` |
| `operand_args` | `S_script_operand` | `wait`, `setmissionnumber`, `camera_setfov`, `freeride_scoreset`, `freeride_scoreadd`, `police_speed_factor` |
| `let_args`, `if_args` | `S_let_payload`, `S_if_payload` | `let`, `if` |
| `find_args` | `S_program_find_frame_payload` | `findframe`, `findactor`, `recaddactor` |
| `fade_args` | `S_program_sound_fade_payload` | `soundfade`, `stream_fadevol`, `create_physicalobject` |
| `swing_args` | `S_program_camera_set_swing_payload` | `camera_setswing`, `police_support` |
| `airplane_args` | `S_program_airplane_start_payload` | `airplane_start`, `car_setdooropen` |
| `range_args` | `S_program_detector_in_range_payload` | `door_setopenpose`, `car_setspeed` |
| `property_args` | `S_program_human_set_property_payload` | `human_setproperty`, `human_getproperty` |
| `model_args` | `S_program_model_play_anim_payload` | `model_playanim`, `model_create`, `human_changemodel`, `fuckingbox_add`, `fuckingbox_add_dest`, `stream_create` |
| `projector_args` | `S_program_car_set_projector_payload` | `car_setprojector`, `vect_set` |
| `scale_args` | `S_program_vect_mul_scl_payload` | `vect_mul_scl`, `quat_mul_scl`, `sound_setvolume`, `car_setactlevel`, `frm_getchild` |
| `group_args` | `S_program_group_disband_payload` | `group_disband`, which keeps its phase in it |

The other records serve one command each and are named after it (`play_args`, `signal_args`, `mission_args`, ...).

In the arms that work on vectors and quaternions the names say which operand a register index belongs to:
`source_reg` is the operand that is read only, `vector_part_reg`, `angle_reg`, `matrix_reg` and
`quat_arg_reg` are the first slots of an axis, an angle, a matrix and a quaternion.

---

## 2. Shared tail labels

| Label | Address | Used by | Body |
|---|---|---|---|
| `jump_to_label` | `0x005bb356` | `goto`, `gosub` | the jump to the payload's label, or to the label whose number a register holds |
| `next_command` | `0x005c76dc` | every arm with a label | `program_next_command(this, jump_label)` and the end of the function |
| `step_on` | `0x005c76da` | the default arm and every `break` | `NULL` as label, then `next_command` |
| `zero_registers` | `0x005bb7e9` | `dim_flt`, `dim_frm`, `dim_act` | fills a new register file with zeros |
| `clear_frame_reg` | `0x005bfc05` | `findframe`, `model_create` | `NULL` into the `frm[]` register |
| `write_off` | `0x005c7541` | `frm_ison`, `frameistelephone` | 0.0 into `flt[args[1]]` |
| `store_true`, `store_false` | `0x005c3232`, `0x005c0f60` | `car_getspeccoll`, `ifplayerstealcar` | 1.0 or 0.0 into `flt[args[1]]` |
| `script_flt_write` | `0x005c76d4` | `getmissionnumber`, `vlvp`, `policeitchforplayer`, `freeride_scoreget`, `getlastsavenum`, `isvalidtaxipassenger` | `this->float_regs[reg_index] = tail_value` |
| `script_flt_write_zero` | `0x005c76ce` | `vlvp`, `policeitchforplayer`, `isvalidtaxipassenger` | `tail_value = 0.0`, then `script_flt_write`, which stands 6 bytes behind it |
| `script_vlvp_no_player_zero` | `0x005c4d7e` | `vlvp`, `policeitchforplayer` | 0.0 into the register without `tail_value`, when there is no player |
| `reset_look` | `0x005bd823` | `human_looktoactor`, `human_looktoframe` | turns the head back to neutral |
| `clear_fire_event` | `0x005bf781` | `setplayerfireevent`, `setplayerhornevent` | clears the FIRE event, also for a bad argument of the horn command |
| `resector_above_ground` | `0x005bf0ce` | `actor_setpos`, `actor_setplacement` | links the frame to the sector that holds the point 0.5 above it |
| `refresh_lights` | `0x005bf92f` | `camera_lock`, `camera_unlock` | `game_recompute_light_cache` |
| `apply_npc_block` | `0x005c2c9d` | `enemy_block`, `enemy_unblock` | `game_entity_block` with the two flags |
| `retire_actor` | `0x005c6ada` | `destroy_physicalobject`, `actor_delete`, `human_returntotraff` | `game_remove_temporary_actor` |
| `compare_slots` | `0x005c4f4d` | `compareactors`, `compareframes` | 1.0 or 0.0 for two equal or different registers |
| `store_frame_vector`, `store_frame_rotation` | `0x005c4848`, `0x005c4932` | `frm_getworlddir` and `frm_getworldpos`; `frm_getrot` and `frm_getworldrot` | three or four floats into `flt[]` |
| `copy_quat_back`, `store_quat_result` | `0x005c4322`, `0x005c46c8` | `quat_add`, `quat_sub`, `quat_mul_scl`; `quat_inverse`, `quat_mul_scl`, `quat_slerp` | the four floats of a result into `flt[]` |
| `store_point_test` | `0x005c52cd` | `ispointinsector`, `ispointinarea` | 1.0 or 0.0 into the result register |
| `set_music_pause` | `0x005c5109` | `citymusic_off`, `citymusic_on` | `game_city_music_set_paused` with the flag |
| `hide_element` | `0x005c591b` | `pm_showsymbol`, `pm_showprogress` | `hud_hide_element` with the HUD bit |
| `store_score` | `0x005c69b9` | `freeride_scoreset`, `freeride_scoreadd` | `game_freeride_score_set` |

---

## 3. Field accessors on `C_game`

All three are `__fastcall` one-line bodies whose receiver is the **`C_game`** singleton. The receiver
chain at the callsites is byte-level:

```
mov ecx,[0x65115c]            ; g_act_mission
call mission_get_game     ; eax = C_game
mov ecx,eax
call game_get_player_actor / game_get_police_manager
```

| VA | Name | Body | Callsites | What it returns |
|---|---|---|---|---|
| `0x00425390` | `mission_get_game` | `return *(this + 0x24);` | 330+ | the `C_game` singleton; `this` is the act_mission framework root (`*g_act_mission`, `0x0065115c`) |
| `0x00425530` | `game_get_player_actor` | `return *(this + 0xe4);` | 38 ¹ | the player's `C_actor *`, or 0 before the player exists |
| `0x00425560` | `game_get_police_manager` | `return this + 0x2da0;` | 24 ² | the address of the `police_manager` embedded at `C_game+0x2da0` (`structs/police_manager.md` §4) |

¹ 34 of the 38 share the exact receiver chain above, byte-read at `0x005bc438`.
² A scan of `.text` for relative calls to `0x00425560` finds 24, and every one is preceded by
`call mission_get_game; mov ecx,eax`, so its receiver is always the `C_game`.

`game_get_player_actor` is the canonical "who is the player" read throughout the script VM and the
AI dispatch, and the source of the `*(world+0xe4) == this` "am I the player?" gate several `C_human`
methods use. In `vlvp` and `policeitchforplayer` a zero return takes the no-player tail.

`game_get_police_manager` is address-of, not a dereference: POLICEITCHFORPLAYER calls it to set up
ECX for `police_manager_count_officers_alive_for_target` and
`police_manager_target_identity_pending`.
