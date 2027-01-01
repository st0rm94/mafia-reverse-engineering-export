# Mafia: The City of Lost Heaven (PC, 2002) — reverse-engineering export

<!-- version -->
**Export version:** `2027.01.01`
<!-- /version -->

Created 2026-09-28 18:41 +0200 · history in `CHANGELOG.md`

## What this is

- A reverse-engineering study of the retail PC `Game.exe` (image base `0x00400000`, no symbols, no RTTI for the
  game's own classes).
- **Game version: 1.0** — version resource FileVersion `Master 1.0`, PE build timestamp `0x3d51286b` =
  **2002-08-07 14:02:19 UTC** (read from the retail executable).
- The analysed file is a cracked no-CD copy of that build, because the retail code is SafeDisc 2.70.030
  encrypted: 2,486,272 bytes, MD5 `92419435416499862cc981199566c14b`. Its PE timestamp field was
  overwritten by the crack (`GiMP`); details in `basic/artifacts/crack.md`.
- Goal: a readable, fully named decompilation plus documentation of the game's systems
  (police/pursuit, script VM, AI, vehicles, HUD, menus, racing, save/load, CRT/runtime).
- This directory is a partial copy of the project: the documentation set and the decompiler outputs.
  Tools, trackers and working notes are not included.
- **AI-assisted:** the whole reverse-engineering effort is AI-assisted. The analysis, the names,
  the comments in the decompilation and all documentation were produced with
  [Claude Code](https://claude.com/claude-code) (Anthropic), directed and reviewed by the author,
  with in-game verification by the author.

## Contents

### Documentation

The documents cite each other by path from the root of this directory (`structs/actor.md`). In the comments of the
decompilation the same path often starts with `exe-re/`, the name of the project directory.

| directory | files | what |
|---|---:|---|
| `basic/artifacts/` | 17 | gameplay and engine write-ups, the script command reference; topic subdirectories `racing/`, `garage/` and `known-crashes/` (analysed crashes of the game) |
| `police-system/artifacts/` | 5 | the police and offence system |
| `structs/` | 120 | one doc per class/subsystem: layout, fields, methods, PC↔PS2 twin tables |
| `def-files-docs/` | 5 | shipped data formats and tables |
| `script-mapping/artifacts/` | 3 | the mission-script VM: opcode ↔ command ↔ handler |

- **basic/artifacts:** `actor_kind.md`, `cheats.md`, `crack.md`, `dll.md`, `freeride-score.md`,
  `game-loop.md`, `hud_elements.md`, `npc-player-interactions.md`, `player-interactions.md`, `racing.md`,
  `script-commands.md`, `script-opcode-dispatch.md`, `vehicle-movement.md`;
  `racing/lap-gates-and-lap-glitch.md` (figures in `racing/img/`),
  `garage/storing-cars-in-the-garage.md`, `known-crashes/mise11-vila-lens-flare-occlusion-test.md`,
  `known-crashes/mise13-mesto-change-mission-car-entry.md`
- **police-system/artifacts:** `boosting.md`, `offences.md`, `police-board-action.md`,
  `police-manager.md`, `police-system.md`
- **structs:** `actor.md`, `actor_shot.md`, `actor_track.md`, `ai_action_manager.md`, `ai_blob_log.md`,
  `ai_character.md`, `ai_check.md`, `ai_fight_manager.md`, `ai_fight_modes.md`, `ai_follow_manager.md`,
  `ai_ghost.md`, `ai_group.md`, `ai_loc.md`, `ai_logs.md`, `ai_manager.md`, `ai_path.md`,
  `ai_sensors.md`, `ai_space_coverage.md`, `ai_talkman.md`, `ai_vis_logs.md`, `ai_wayfind.md`,
  `airplane.md`, `anim_machine.md`, `app_bootstrap.md`, `bendable_plant.md`, `blood.md`, `bottle.md`,
  `box.md`, `box_new.md`, `bridge.md`, `cache_base_block.md`, `camera.md`, `car.md`, `car_database.md`,
  `car_extended.md`, `car_save_record.md`, `carcyclopedia.md`, `cartridge.md`, `check_seg.md`,
  `chunk.md`, `clock.md`, `collision.md`, `collision_records.md`, `console.md`, `crash_obj.md`,
  `crash_report.md`, `crt_runtime_tail.md`, `debris.md`, `def_tables.md`, `detector.md`, `dog.md`,
  `door.md`, `driver.md`, `drop_in_weapon.md`, `dropout.md`, `entity.md`, `fake_shadow.md`, `fire.md`,
  `force_feedback.md`, `game.md`, `game_menus.md`, `garage.md`, `glass_shatter.md`, `grenade.md`,
  `gui_screen.md`, `gui_widget.md`, `hud.md`, `human.md`, `i3d_cache.md`, `i3d_frame.md`, `ijoy_inet.md`,
  `input.md`, `inventory.md`, `lightness.md`, `line_batch.md`, `loadsave.md`, `ls3d_engine.md`,
  `mission.md`, `multiplayer.md`, `net_event_msg.md`, `net_session.md`, `particle.md`, `pedestrian.md`,
  `physical_object.md`, `player.md`, `police-action.md`, `police-board.md`, `police_manager.md`,
  `program.md`, `public_physics.md`, `pumper.md`, `pursuit_event.md`, `race_session.md`, `racecam.md`,
  `racing.md`, `racing_menus.md`, `railway.md`, `railway_switch.md`, `random_morph.md`, `recorder.md`,
  `roads.md`, `safedisc_stub.md`, `savegame_records.md`, `screen_fade.md`, `seagull_flock.md`,
  `shot_skeleton.md`, `smoke_trail.md`, `sound_arena.md`, `sound_table.md`, `speech.md`,
  `spike_strip.md`, `string.md`, `textdb.md`, `traffic_car.md`, `using_object.md`, `uv_scroll.md`,
  `vehicle.md`, `wagon.md`, `web_node.md`, `web_path.md`
- **def-files-docs:** `materialy.md`, `predmety.md`, `textdb.csv`, `textdb.json`, `vehicles-bin.md`
- **script-mapping/artifacts:** `dispatcher-symbols.md`, `opcode-table.md`, `opcodes-verified.md`

### Decompiler outputs (`ghidra/`)

| file | what |
|---|---|
| `Game-ghidra.exe.readable.c` | **the readable PC decompilation** — the main deliverable (19 MB): game code in address order, then an appendix with start-up code, jump stubs, empty functions, crack left-overs, library functions and SafeDisc |
| `Game-ghidra.exe.functions.md` | function registry: VA · project name · PS2 twin · group · reviewed (5,098 rows) |
| `Game.exe.gzf` | **Ghidra 12.2** database with all project names and data types (File → Import File); older Ghidra versions cannot open it |
| `SLUS_206.71.c` | raw export of the PS2 build (unstripped — carries the developers' symbols) |
| `SLUS_206.71.functions.md` | PS2 symbol table: mangled + demangled names |

## Reviewed and not reviewed functions

Every function carries a line `// Review: reviewed` or `// Review: not reviewed` in the decompilation, and `yes` / `no`
in the function registry.

- **Reviewed** (2,281 of 5,098): the function was read and checked in full, with its types, local names and docblock.
  This covers the police, the actor base class, entity and AI, human and player, the script VM, the base types and
  engine wrappers, the game core loop, the racing code that the race of mission 5 uses, and the small actor classes
  (doors, bottles, grenades, bridges, detectors, dogs, petrol pumps, wagons and others).
- **Not reviewed** (the rest): vehicles and traffic, the other racing code, rail and physics, HUD, camera, input,
  recorder, saves, menus, network, console and crash report, library code. Function names and struct fields are the
  project's, but names, types and comments there can still be wrong, and 1,715 of these functions still have locals
  with the decompiler's names (`iVar1`, `local_10`).

## What changed against Ghidra's default auto-analysis of `Game.exe`

<!-- stats -->
| change | result |
|---|---|
| function names | 5,097 functions named, **0 `FUN_` left**; 4,945 still show Ghidra's id (`Renamed from FUN_xxxxxxxx`) |
| review | **2,281 functions read and checked in full**, 2,144 of them among the 3,938 functions of the game code; the rest is marked `not reviewed` |
| PS2 twins | 2,635 functions mapped to their original PS2 developer method, each named in the registry column and in the function's own docblock |
| docblocks | ~5,000: what it does, parameters, return value, evidence |
| comments inside bodies | ~500 docblocks at the `case` labels of the script and AI dispatchers; ~1,100 lines of section banners and their notes; ~400 generated notes on merged record copies |
| globals and data | ~900 globals named (`g_*`); raw `DAT_` names 1,253 → 14 |
| data types | arrays, vectors, tables, structs and enums typed in the Ghidra database, from which the decompilation is exported |
| function set | missing function starts recovered (e.g. the CRT tail, callbacks); a lost jump table restored; ~300 phantom functions invented by the Aggressive Instruction Finder removed |
| cleanup | Ghidra `WARNING` lines removed (2,688 → 0); the compiler's `Unwind_*` / `EHHandler_*` functions left out; game code in address order |
<!-- /stats -->

## Approach

- **PS2 cross-build matching:** the PS2 build keeps its symbols; PC functions are matched to PS2 methods by
  diffing both bodies (callees, constants, field offsets, vtable slots, class emission order).
- **Byte-level probes of `Game.exe`:** disassembly of call sites, ECX receiver analysis for `__thiscall`,
  vtable and `.rdata` table dumps, field read/write censuses.
- **Shipped game data:** `.def` tables, mission scripts, `textdb` strings, scene files and asset names
  used to name tables, commands and features.
- **Headless Ghidra passes:** function-start recovery, data typing, jump-table override, name import;
  the decompilation is rebuilt from the database, and the docblocks and section banners are carried over.
- **In-game verification:** Cheat Engine watches and play tests; an in-game observation outranks static reading.
- **Evidence grades:** names and twins are tagged CONFIRMED / STRUCTURAL / CANDIDATE by the strength of the evidence.
