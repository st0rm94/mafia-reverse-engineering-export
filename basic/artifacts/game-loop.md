# Game loop — from the CRT entry point to player interaction

**Created** 2026-07-19 11:24 +0200 · **Modified** 2026-12-27 20:18 +0100

Two nested loops run the whole game: `engine_main`, the outer menu / mission state machine, and
`engine_game_loop`, the inner per-frame loop a mission runs inside. Every function named below has
its definition in the decomp under that name; `Game-ghidra.exe.functions.md` is the
registry that maps it to its VA.

## 1. Process entry → `engine_main` → `engine_game_loop`

```
crt_startup              entry, 0x00626f1a   CRT bootstrap
  └─ winmain             0x00623e40          GetModuleFileNameA → crt_chdir(exe_dir) → engine_main(h_instance)
      └─ engine_main     0x005f99b0          OUTER menu / mission state machine
           ├─ CreateMutexA("Mafia Launcher Super Mutex Shit")   single-instance guard
           ├─ the TEV and CD checks, then the exception handlers
           ├─ reads HKLM\Software\Illusion Softworks\Mafia → "LS3D_setup" over the defaults;
           │  without a 0x3f-byte value it starts setup.exe and returns
           ├─ engine_init, then six persisted quality settings into C_mission+0x90
           └─ do { gui_menu_execute_modal → switch(result) } until MENU_RESULT_QUIT
                  MENU_RESULT_NEW_GAME → intro, then mise01
                      └─ engine_game_loop   0x005f9540   INNER per-frame loop (§3)
```

`engine_main` pumps the front-end menu through `gui_menu_execute_modal` and launches a mission by
calling `engine_game_loop`, which returns only when the mission ends or the ESC menu quit is taken.
After `MENU_RESULT_QUIT`, and when the player leaves the profile screen that `MENU_RESULT_CHANGE_PROFILE`
opens, `engine_main` closes the mission, copies the live settings back into `g_ls3d_setup`, writes the
registry value and calls `engine_shutdown`. A mission that cannot be opened goes straight to
`engine_shutdown` (`0x005fa243`): the settings are not written then.

When the registry key, the `LS3D_setup` value or its `0x3f`-byte size is missing, `engine_main` starts `setup.exe` through `crt_spawnlp` with mode 1 and returns. Mode 1
does not wait (`crt_dospawn` waits only for mode 0), so the game process ends while the setup
program runs. In game, deleting the value and starting the game opens `setup.exe`. The `0x14` test
at `0x005f9aa5` reads the global, not the value, so a value's tag is not tested
(`structs/app_bootstrap.md` §9).

The main menu and the ESC menu return an `E_menu_result`. `gui_menu_execute_modal` itself returns a plain
number, because other screens use other numbers (a picked row, a text id).

| Value | Name | What it does |
|---|---|---|
| `0` | `MENU_RESULT_NONE` | the start value, before the first menu |
| `0x11` | `MENU_RESULT_TUTORIAL` | tutorial |
| `0x12` | `MENU_RESULT_NEW_GAME` | intro cutscene, then `mise01` |
| `0x13` | `MENU_RESULT_LOAD_SAVEGAME` | loads the savegame; the ESC menu returns it too |
| `0x14` | `MENU_RESULT_MULTIPLAYER` | multiplayer |
| `0x15` | `MENU_RESULT_RACING` | racing |
| `0x16` | `MENU_RESULT_INTRO` | intro cutscene on its own |
| `0x17` | `MENU_RESULT_CREDITS` | credits |
| `0x18` | `MENU_RESULT_QUIT` | leaves the menu loop |
| `0x19` | `MENU_RESULT_CARCYCLOPEDIA` | Carcyclopedia (`autosalon`) |
| `0x1a` | `MENU_RESULT_CHANGE_PROFILE` | `loadsave_profile_change`; then the main menu again, or the end of the program when the player leaves that screen |
| `0x1b` | `MENU_RESULT_EXTREME` | extreme |
| `0x1c` | `MENU_RESULT_FREEITALY` | free ride `freeitaly` |
| `0x1d` | `MENU_RESULT_FREERIDE` | free ride `freeride` |
| `0x1e` | `MENU_RESULT_FREERIDENOC` | free ride `freeridenoc` |
| `0x1f` | `MENU_RESULT_FREEKRAJINA` | free ride `freekrajina` |
| `0x20` | `MENU_RESULT_FREEKRAJINANOC` | free ride `freekrajinanoc` |
| `0x21` | `MENU_RESULT_EXIT_GAME` | ESC menu only: leaves `engine_game_loop` (§4) |
| `0x22` | `MENU_RESULT_CONTROLS_CHANGED` | ESC menu only: the controls are read again (§4) |

`mission_close` runs before each mission is opened and after its loop has returned. The multiplayer, racing
and credits entries keep the menu scene; after every other entry the scene `00menu` is opened again.

## 2. Mission startup

`engine_main` sets a story mission up in two phases. `MENU_RESULT_NEW_GAME` is the worked example.

**Phase 1 — the cutscene:**

```
mission_close()
mission_open("intro", 0, 0xffffffff, 1)
collision_load_level("missions\intro\tree.klz", 1)
g_act_mission+0x70 = 0
g_act_mission+0x74 = 0
game_init()
g_in_cutscene = 1
engine_game_loop()                  ← runs until the intro ends
g_in_cutscene = 0
mission_close()
```

**Phase 2 — gameplay:**

```
mission_open("mise01", 0, 0xffffffff, 1)
collision_load_level("missions\mise01\tree.klz", 1)
g_act_mission+0x70 = 0
g_act_mission+0x74 = 0
loadsave_savegame_new_game()
game_init()
engine_game_loop()                  ← the player plays in here
```

`tree.klz` is the level's **collision tree**, not a script: `collision_load_level` is the same entry
point the script command `loadcolltree` reaches, and a `loadcolltree` call replaces the level
collision wholesale. Layout in `structs/collision.md`.

## 3. `engine_game_loop` — the frame

`engine_game_loop` returns immediately unless the `C_game` running flag
`*(*(g_act_mission + 0x24) + 0x40)` is set, then spins as a `do { } while (true)` until that same
flag clears, the ESC menu returns `MENU_RESULT_EXIT_GAME` or the mission end action is 1. It IS the
running game — every frame of gameplay happens inside it.

```c
g_engine->null_timer();                              // restarts the clock get_timer measures from
if (!g_act_mission->game->running) return;

do {
    g_engine->process_win_messages();
    g_engine->update_mouse_data();
    g_engine->update_keyboard_data();
    pressed_key = g_engine->read_key();              // scancode of the key pressed in this frame, or 0
    delta_ms = g_engine->get_timer(0x10, 0x53);      // frame time, at least 16 and at most 83 ms
    for (d in g_joy_device_list) d->poll(1);         // every ijoy.dll device, the last one first
    input_update(0);                                 // resolve every binding into the action tables
    key_code = g_engine->read_key();
    if (key_code) { /* the cheat check, below */ }
    if (running) recorder_advance_clock(&delta_ms);  // may change the frame time
    mission_tick(delta_ms);                          // the world: scripts, AI, actors, sound
    recorder_tick_tracks(delta_ms);                  // C_recorder keyframe playback
    if (g_cache_base_block.loaded) cache_base_block_tick(delta_ms);
    /* ESC menu and the end of a sequence — §4 */
    /* mission_end_action — §5 */
    hud_tick(delta_ms);                              // minimap, race/mission timer
    g_act_mission->scene->render();                  // draws the scene
    if (g_act_mission->frame_skip_count < 1) g_engine->present();
    else g_act_mission->frame_skip_count--;
    if (g_fade_active.active) screen_fade_tick(&g_fade_active, delta_ms);
    if (g_reload_pending) { g_reload_pending = 0; engine_new_mission(); }
    fldcw(0x3f);                                     // single precision, all exceptions masked
} while (g_act_mission->game->running);
```

### 3a. Engine vtable calls (on `g_engine`)

| Offset | Slot | Called when | Role |
|---|---|---|---|
| `+0xec` | `null_timer` | once before the loop | restarts the clock that `get_timer` measures from |
| `+0x2c` | `process_win_messages` | every frame | handles the waiting window messages |
| `+0xcc` | `update_mouse_data` | every frame | reads the mouse |
| `+0x94` | `update_keyboard_data` | every frame | reads the keyboard |
| `+0x98` | `read_key` | twice per frame | the scancode (`E_dik_code`) of a key pressed in this frame, or 0 |
| `+0xf0` | `get_timer` | every frame | the ms since the last call; the arguments `0x10` and `0x53` are the lower and the upper limit |
| `+0xb8` | `get_shift_keys` | when the second `read_key` is not 0 | the state of the shift keys; its low nibble is passed to `+0xbc` |
| `+0xbc` | `translate_key` | when the second `read_key` is not 0 | turns scancode and shift state into the typed character for `game_cheat_check` |
| `+0x30` | `clear` | inside `engine_new_mission` | clears the screen before the change |
| `+0x3c` | `present` | end of frame; once in `engine_new_mission` | shows the frame; left out while `frame_skip_count` is above 0 |

### 3b. The cheat check

When the second `read_key` returns a key, the loop turns it into a character and passes that to
`game_cheat_check` (C_game). The function returns true as soon as two or more typed characters fit a cheat
code, not only when a cheat runs. The loop then sets `pressed_key` to 0, so the key opens no menu, takes
both per-action value tables with `input_get_action_values` (0 = the sampled one, 1 = the one-shot one)
and clears one entry per binding in each, so that typing a code cannot leave an action stuck on. Cheat
vocabulary: `basic/artifacts/cheats.md`.

### 3c. Loop locals

| Name | Type | Meaning |
|---|---|---|
| `frame_delta_ms` | `int` | the frame time in ms from `get_timer`; `recorder_advance_clock` may change it through its address; the argument of every tick |
| `pressed_key` | `char` | the first `read_key` result; 1 is Escape, `0x39` Space, `0x1c` Enter |
| `key_code` | `uint` | the second `read_key` result, after the device poll and `input_update`; it gates the cheat check |
| `shift_state` | `uint` | the result of `get_shift_keys` |
| `typed_char` | `int` | the result of `translate_key` |
| `sampled_table` / `oneshot_table` | `float *` | the two per-action value tables of `g_input`; `structs/input.md` |
| `menu_block` | `GM_Menu *` | the raw `0x48` bytes of the ESC menu; its stack slot holds the FPU control word `0x3f` at the end of the frame |
| `menu_result` | `E_menu_result` | what the ESC menu returned |
| `end_action` | `E_mission_end_action` | the mission end action of the game (§5) |

## 4. The ESC menu and the end of a sequence

Three values of `pressed_key` have an effect here: Escape (1), Space (`0x39`) and Enter (`0x1c`).

`recorder_is_sequence_running()` is asked for all three. It is true while `C_recorder+0xe4` is a mode other
than 0 or 4, and during the five-frame startup hold after a `.rep` is loaded — i.e. while a recorded
sequence is playing or recording. Every one of its consumers refuses an action while it is true.

**Escape.** With no sequence running, **or** with `g_in_cutscene == 0`, the ESC menu opens:
`game_pause_all_sounds()` → `operator_new(0x48)` + `gui_game_menu_ctor(0, 0)` →
`gui_menu_execute_modal` → `game_play_all_sounds(menu_result != MENU_RESULT_EXIT_GAME)`.

| Menu result | Action |
|---|---|
| `MENU_RESULT_CONTROLS_CHANGED` | the Controls screen's close code (`gui_options_controls_close` returns `0x22` when the screen has no parent at `+0x44`): `game_update_controls()`, which, while `C_game+0x40` is set, calls `player_update_controls` for every kind-2 actor of the mission; that re-applies `g_steering_linearity` to the car the player drives from seat 0 |
| `MENU_RESULT_EXIT_GAME` | quit: with no sequence running, return from `engine_game_loop`; with one running, `recorder_stop()` + `recorder_end_sequence_and_restore_scene()`, then return |
| `MENU_RESULT_LOAD_SAVEGAME` | `loadsave_savegame_load()` |
| anything else | fall through into the rest of the frame |

With a sequence running **and** `g_in_cutscene != 0` the menu is suppressed and only
`recorder_stop()` runs, so the cutscene finishes.

**Space and Enter** take that same `recorder_stop()` shortcut, and only when a sequence is running.

## 5. The mission end action and the frame-skip counter

`mission_end_action` of `C_game` (an `E_mission_end_action`, `structs/game.md` §4n) is read once per frame, right
after the ESC-menu block:

| Value | Effect |
|---|---|
| `0` | continue normally |
| `1` | return from `engine_game_loop` immediately |
| `2` | none: it is not tested here |
| `3` | zero `next_mission_number` and `mission_number`, call `loadsave_savegame_load()`, continue |

`g_act_mission+0x78` is the frame-skip counter. While it is above 0 the `present`
call is skipped and the counter is decremented instead, which gives rendering a few
frames to settle after a state change. Its complete writer set: `mission_open` stores 0,
`game_init` stores 10 through `mission_set_frame_skip_count`, and four writers raise it only when
it is lower — `recorder_stop` to 4, `recorder_end_sequence_and_restore_scene` to 2, and the script
commands `recloadfull` and `recunload` to 1 and 2 through the accessor pair. `mission_open` also
mutes the sound manager and sets the latch `g_act_mission+0x7c`; `mission_tick` restores the
volume on the first frame the counter is below 1 (`structs/mission.md` §5d).

## 6. Globals the loop touches

| global | set by | cleared by | effect |
|---|---|---|---|
| `g_in_cutscene` | `engine_main`, around a cutscene `engine_game_loop` | `engine_main`, right after it | suppresses the ESC menu while a sequence runs |
| `g_cache_base_block_loaded` | the `cache.bin` loader | - | gates `cache_base_block_tick` |
| `g_fade_active.active` | - (`structs/screen_fade.md` §4) | `screen_fade_static_ctor`, `screen_fade_tick` below 0 | gates `screen_fade_tick` |
| `g_reload_pending` | a queued mission change | `engine_game_loop`, before `engine_new_mission` | one-shot mission reload |
| `g_recorder_startup_hold_frames` | a `.rep` load | after five frames | keeps `recorder_is_sequence_running` true |

`cache_base_block_tick` releases at most one unused streaming model per frame through a round-robin cursor and,
every 100 ms or whenever the active camera of the mission's scene (`+0x17c`) has moved more than 100 units,
re-evaluates every block against that camera. `structs/cache_base_block.md`.

## 7. When the player gains control

**Engine code does not grant player control.** The loop runs identically every frame whether or not
Tommy is controllable: mouse, keyboard and joysticks are read every frame and `input_update` resolves the
bindings regardless. Whether the result reaches Tommy is decided by one byte, the control lock
`C_player+0xada`, which `player_ai` (four reads), `player_collision` and `player_hit` test.
`player_lock_controls` writes it, and locking also aborts the action in progress.

| writer | effect at a mission start |
|---|---|
| `player_game_init` | clears the byte: every mission starts unlocked |
| `engine_new_mission` | on the player carried over by `newmission`: `player_lock_controls(1)` then `player_lock_controls(0)`, which aborts his action and leaves him unlocked |
| script command `PLAYER_LOCKCONTROLS` (opcode `0x5e`) | `player_lock_controls(arg != 0)`, then `human_do_breath` |
| `ai_groups_tick` | releases a timed lock once the deadline set by `ai_groups_extend_control_lock` passes |

The other callers of `player_lock_controls` are `entity_action_tick` (three sites),
`pumper_choose_next_action`, `pumper_start_refuel`, `pumper_save_game_load` and
`racing_end_race`; `player_save_game_load` restores the byte. A mission that opens with a
scripted sequence locks and releases the player itself: mission `MISE01` does both in its
`autosave` script, which runs inside `mission_tick`. The script's command set and its dispatcher are documented in
`basic/artifacts/script-opcode-dispatch.md` and `script-mapping/artifacts/opcode-table.md`.

## 8. Per-frame actor update and player interaction

Every live actor (the on-foot character class, vtable `0x0063c908`, ctor `actor_ctor` at
`0x004c6b90`) is ticked through its virtual update at vtable slot 13 (`+0x34`) = `player_ai`
(`0x004cb1b0`). It is reached only by indirect dispatch, `(*(*actor + 0x34))(actor, dt)`, so it has
no textual caller.

Per frame, `player_ai`:

- decays a fade/hint timer (`actor+0xadc` / `+0xae0`);
- lerps an animation-blend weight (`actor+0xab8` toward `+0xabc`);
- decays the accumulated shot spread `actor+0xad0` toward 0 and pushes `spread * 3 + 1` to
  `hud_set_player_accuracy` — the aim crosshair, gated by `hud_state+0x90a4` bit `0x20`
  (`basic/artifacts/hud_elements.md`). `player_add_shot_accuracy_penalty` (`0x004ccd20`, called from
  `human_shooting`) raises the same `+0xad0` on every shot the player fires;
- when the actor is on foot (`actor+0x98 == 0`), calls `player_do_action_button_on_foot`
  (`0x004cbd00`), the context-interaction handler. On a use/interact press it gathers the nearby
  options with `using_object_find_near_objects`; more than one available builds a modal choose-action
  menu (`gui_action_menu_ctor` + `gui_menu_execute_modal(1)`, the same modal driver the ESC menu
  uses, not a `hud_state` element), then runs the picked action through a switch keyed on the action
  code, which is the textdb string id in the 2000..2017 range. Full write-up:
  `basic/artifacts/player-interactions.md`.

## 9. Per-frame ambient pedestrian tick

An ambient pedestrian is a `C_traffic_element` — a `0x200`-byte record with no vtable and no entity
kind, held in the `std::vector<C_traffic_element*>` at `g_pedestrian_list` (`0x006560c4`). Each one
is driven by `pedestrian_tick` (`0x004b7520`):

- **Movement.** `pedestrian_advance_to_next_node` (`0x004b60b0`) pops the next node off the
  pedestrian's path and copies it into the target slot, choosing a neighbour by random wander
  (`+0x19e == 0`, avoiding the previous node `+0x7c`) or by minimising `S_vector::AngleTo` toward a
  target. It caches the current node `+0x60`, the previous `+0x7c`, the node position
  `+0x64`/`+0x68`/`+0x6c` and the per-node speed `+0x70` = `(node+0x10 & 0xffff) * 0.01`, then
  advances the world position along the jittered heading.
  When the path is exhausted and the pedestrian is a witness it writes the 3000 ms report delay,
  calls `police_manager_spawn_patrol_car_reinforcements_at_radius` with `100.0`, prints console
  string `0x836` (textdb 2102, the speeding line) and plays the report bark.
  `police-system/artifacts/offences.md` §5.4.
- **Ambient voice.** `pedestrian_manager_play_pedestrian_scream` (`0x004b58c0`) plays one
  `tables\voices.def` entry as a positional, distance-attenuated one-shot WAV. The table
  (`g_game_voice_table`, `0xa4` bytes = 41 dwords per row) is indexed `row = line_id - 2`,
  `col = the speaker's voice bank`; a slot value of 0 means no sound. It is gated on
  `g_pedestrian_scream_enabled`, on `g_sound_mgr`, on the per-frame budget
  `g_traffic_scream_budget < 0x65` (`+500` per play) and on a 2-D listener-distance cull against the
  camera frame at `*(g_act_mission+0x10) + 0x17c`. Ten callers, five of them inside
  `pedestrian_tick`.
- **Recognition greeting.** `pedestrian_greet_player` (`0x004be0d0`) runs behind the same ~1.5 s
  countdown. It needs the pedestrian's voice enabled (`+0x1fc`) and wander mode (`+0x19e == 0`),
  the player in the same parent frame, in a police-board pursuit
  (`police_board_is_actor_in_pursuit`) and on foot, and it returns early when the police manager
  is enabled and officers are assigned to the player. It then sets the greeted flag `+0x1fd`;
  within 5 units and facing the player it also plays a greeting line (voices.def rows 168-173)
  and head-tracks the player through the frame vtable `+0x38` on the `neck` bone. In shipped play
  the greeting is never heard (`basic/artifacts/npc-player-interactions.md` §4).
- **Interaction reply.** `pedestrian_on_player_talk` (`0x004be050`) is the interaction-button
  counterpart, reached from the player-command dispatcher case `0x7de`. Its friendly branch is
  unlocked by `+0x1fd`; without it only the brush-off branch fires.
  `basic/artifacts/npc-player-interactions.md`.

## 10. The crowd's damage path

`pedestrian_hit` (`C_traffic_element::Hit`, `0x004bd0d0`) is the ambient pedestrian's damage entry
point. It bails when the pedestrian is already dead, hands a **type-4 (gang)** pedestrian
(`+0x15a`) to `pedestrian_spawn_gang_on_hit` and returns, and otherwise subtracts the damage from
the health float at `+0x15c` — skipping the subtraction for hit type 5 unless the attacker is a car
the player is driving. Below `0.5` it stamps `-1.0` = dead, detaches the pedestrian from its
waypath and runs the death reaction. A car killing a pedestrian is what drives
`police_manager_increase_run_over_count_for_target`.

**Where the type comes from.** `+0x158` / `+0x159` / `+0x15a` are decoded from the user string of
the model's `back1` frame, a six-character tag such as `ABA095`: after `crt_strupr`, characters
0, 1 and 2 minus `'A'` are the three bytes (`+0x15a` is the type), and `atoi` of characters 3-5
times 0.01 is the model scale `+0x154`. In the shipped models the third letter is `A` (0) or `C`
(2) for civilians, `B` (1) for `pol01`-`pol03`, `D` (3) for `pol11`-`pol13` and `E` (4) only for
`FREEgang01` / `FREEgang02`. `pedestrian_set_model`, reached through
`pedestrian_manager_add_free_person*`, zeroes the three bytes before the length test.
`pedestrian_create_model` does not; it builds every record of the pool that
`pedestrian_manager_game_init` allocates with `operator_new` and constructs with
`pedestrian_ctor`, which writes none of them, so a tag that fails the test leaves the three bytes
as the memory held. `civil05.4ds` is the one shipped pool model whose tag fails it: `ACA097`
followed by two CRLF pairs, 10 characters. A `civil05` pedestrian therefore inherits gender,
variant and type from whatever occupied that memory before, which is how it can carry type 4 and
spawn armed mafiosi. An in-game test confirmed the mechanism: with every male civilian tag padded
the same way, male civilians appeared with female animations, as armed patrol cops and as armed
mafiosi. The only other writer of `+0x15a`, `police_manager_free_temp_enemy`, stores 1.

| source | route | what reaches `pedestrian_hit` |
|---|---|---|
| a burning area | `fire_tick` → `pedestrian_manager_fire` | every live pedestrian inside the squared radius takes `(3, dir, 5, 0, source)`; the sweep refuses to run while `g_traffic_all_visible` is clear |
| an explosion | `game_new_explosion` → `pedestrian_manager_explosion` | signature `(position, radius, force)`; each pedestrian in range passes a horizontal line-of-sight test (`collision_test_line_horizontal_static`) before taking `(2, dir, 5, 0, force·distance)` |
| a collision | `pedestrian_crowd_collision` | resolves the struck pedestrian through `pedestrian_manager_get_pedestrian_from_frame`, then `(elem, 5, vector, 5, actor, abs(v) · 4.2)` |

**`pedestrian_spawn_gang_on_hit`** (`C_traffic_element::CreateMafianos`, `0x004be390`) promotes the
`0x200`-byte crowd record into a real armed actor:

1. `g_i3d_driver+0x4c` yields a new scene frame; `pedestrian_set_alpha` runs on it.
2. `game_del_frame_for_shadow` / `game_add_frame_for_shadow` move the shadow registration from the
   pedestrian's frame to the new one.
3. The pedestrian's world position (`+0x10`/`+0x14`/`+0x18`) is copied into the frame
   (`+0x80`/`+0x84`/`+0x88`).
4. The animation set comes from the gender byte `+0x158`: `1` selects set 2, anything else set 3.
5. `operator_new(0x128c)` + `entity_ctor` build the actor. Measured stamps: `+0x680` =
   `rand_range() + 0xc` (the idle animation), `+0x5fc` = `0x10` (the human type), `+0x604` = `200.0`,
   `+0x61c` = `1.1`, `+0x620` = `1.0`, `+0x63c` = `1.0`.
6. `game_add_temporary_actor` adds it to the scene, `inventory_insert_item` arms it with weapon id
   `0xa` and `0x32` rounds, `human_change_weapon_model` puts the model in its hands.
7. The actor is linked back to the source record through the `+0x6f4` pair, the record is marked
   `+0x1a5 = 1` and `pedestrian_deactivate` retires it.
8. `police_manager_npc_list_push` registers the new actor with the police manager, and the actor is
   ordered to move away from the hit direction.

Class layout and the full method table: `structs/pedestrian.md`.

## 11. Per-frame vehicle tick & how cars move

A vehicle is a C++ object built on an LS3DF `I3D_frame` scene node, with multiple inheritance — its
constructor `car_ctor` installs two vtable pointers:

| object offset | vtable VA | role |
|---|---|---|
| `+0x00` | `0x0063bc08` | primary game-class vtable, 41 slots |
| `+0x70` | `0x0063bcac` | the `C_Vehicle` second base; its one slot is an adjustor to `vehicle_open_sound` (`0x0053b850`) |

The subclass `C_car_ex` uses `car_extended_ctor`, which installs the derived pair
`0x0063bd68` / `0x0063bd64` and the flavour tag `+0x14 = 3`. Both tables are **41 slots,
slot-for-slot aligned with no shift**, and exactly **8** slots differ: 14, 16, 18, 19, 20, 21, 25,
26. `structs/car_extended.md`.

### 11a. The per-frame virtual cluster (primary vtable `0x0063bc08`)

There is no single "Update": the vehicle is ticked through a cluster of virtuals dispatched
polymorphically from the per-frame world update (the `mission_tick` → `game_tick` subsystem passes). None of them has a static caller — they are reached only by vtable
dispatch, which is why a text search of the decomp for a caller dead-ends. The cluster is the
vtable order read out of `.rdata`.

| slot | offset | function | role |
|---|---|---|---|
| 0 | `+0x00` | `car_track_record_key` | record a position/quaternion/wheel keyframe, gated to 50 ms |
| 2 | `+0x08` | `car_track_apply_pose_at_clock` | playback: lerp position, Slerp quaternion between two keyframes, write the transform, derive velocity |
| 3 | `+0x0c` | `car_track_apply_pose_at_time` | playback over a streamed keyframe list |
| 4 | `+0x10` | `car_track_get_pos_at_time` | sample the recorded motion vector at a time — read-only query |
| 13 | `+0x34` | `car_ai_tick` | engine audio (RPM to pitch and volume), flasher, horn, and the sidewalk-offence check |
| 14 | `+0x38` | `car_update` | camera-distance LOD/cull flags (`+0xd54`), path-node lifecycle (`+0x210c`), `I3D_frame::UpdateWMatrixProc`, motion cues off the `+0x1f7c` velocity |
| 14 | `+0x38` | `car_extended_update` | the `C_car_ex` override of slot 14 — five blocks, of which the burnt-corpse spawn (`ohorelec01.i3d`) is only the first; `structs/car_extended.md` §3 |

### 11b. Two ways a car's transform is set

1. **Record / playback.** Slots 0, 2, 3 and 4 record and replay transform keyframes against the
   playback clock `DAT_00656488`. On this path the world transform is *interpolated* from keyframes
   and the velocity `+0x1f7c` is *derived* as `(pos_now − pos_prev) / dt` — the reverse of
   integration. This is how scripted and replayed vehicles move.
2. **Live driving physics.** Throttle and steering become forces, velocity and position in a
   separate subsystem: the wheel-contact / suspension solver over the vehicle's ground-contact list
   (`+0xd24`, count `+0x5b0`; the `vehicle_wheel_contact_*` helpers and the `LAB_005341b4`
   ground update). It runs per frame but is not one of the class vtable slots above. `car_update`
   only READS the resulting velocity to drive LOD and audio cues; it never writes the transform.

`police-system/artifacts/police-system.md` covers how vehicle motion that strikes a cop or a cop car
turns into police offences.

## 12. Related

`structs/game.md` (`C_game`, the running flag and the mission end action) · `structs/mission.md`
(`C_mission`, `g_act_mission`) · `structs/recorder.md` (the `.rep` sequence machinery) ·
`structs/input.md` (the two action-value tables) · `structs/cache_base_block.md` ·
`structs/pedestrian.md` · `structs/car.md` · `structs/car_extended.md` · `structs/app_bootstrap.md`
(the bootstrap and the registry blob) · `basic/artifacts/vehicle-movement.md` ·
`basic/artifacts/hud_elements.md` · `basic/artifacts/cheats.md`.

## 13. Open items

Nothing is open.
