# Crash: a mission change while the player is getting into a car

**Created** 2026-12-15 13:58 +0100 · **Modified** 2026-12-15 14:19 +0100

A scripted mission change with an entry point (`change_mission "<mission>", "<entry>", 0`) that runs
while the player is in the middle of the get-in animation leaves the player holding a pointer to a
car of the scene that is torn down. The new scene then completes the interrupted entry through that
pointer. Depending on what the freed memory holds at that moment, the game crashes with an access
violation, or the player spawns seated in an unrelated car of the new scene: a parked car, or an
ambient traffic car that keeps driving.

## 1. Reproduction

Mission 13, `MISE13-MESTO`, the drive to the restaurant with Salieri:

1. Arrive at the restaurant with the police after the player, so the mission change is held back.
2. Leave the car and wait on foot until the police lose the player.
3. Get back into the car just before the screen fades and the next mission loads.

The game crashes while `MISE13-RESTAURACE` loads. Without step 3 the load is clean.

**Why these steps.** The mission change sits in `MISE13-MESTO`, script `load mise13-restaurace`:

```
label 1
DETECTOR_INRANGE 0, 20        ; flt[0] = humans of type 0x1 (the player) within 20 m of this detector
if flt[0] = 1, -1, 1
vlvp 1                        ; a police officer has seen the player recently
if flt[1] = 1, 2, -1          ; -> label 2: Salieri's reminder lines, then back to label 1
policeitchforplayer 1
if flt[1] = 1, 2, -1          ; -> label 2
zatmyse 1                     ; fade out
wait 500
mission_objectivesclear
character_push 0
human_fromcar 1, 0            ; take Tommy out of his car
actor_setplacement 3, 0
change_mission "mise13-restaurace", "load z mise13-mesto", 0
```

The script runs on the detector `load mise13-restaurace`, a point at (-728.0, 5.8, 449.1)
beside the restaurant. `detector_inrange` counts the player and the scripted NPCs within the radius
of the detector's own frame whose type matches the detector's mask (`structs/detector.md` §2a). This
detector's mask is `0x1`, so only the player counts, and the script loops at `label 1` until the
player is within 20 m of it; `MISE04-MESTO`'s `load mise04-motorest`, mask `0x3`, counts Tommy,
Paulie and Sam instead. The two police queries then keep the script in its reminder loop, so the
change fires at the moment the police lose the player, usually while the player is moving. Without
the police it fires as soon as the player is within 20 m of the detector, normally with the player
seated. The crash needs the get-in animation to still
be running when `change_mission` runs, which leaves the 500 ms wait plus the length of the animation
as the window.

## 2. The crash report

The report below was obtained from a patched `Game.exe` that writes the game's own crash report
(`structs/crash_report.md`) to a file and appends the return addresses found on the stack above
ESP. Names are those of `Game-ghidra.exe.functions.md`.

```
Address: 00000023:00491CD2
Exception code: C0000005 (ACCESS_VIOLATION)

eax = 00000000, ebx = 00000000, ecx = 15d73e80, edx = 15d73e74
esi = 15d73e50, edi = 15d805c0, ebp = 15d80550, esp = 001af7e0

Module: Game.exe
     human_intern_use_car, Game.exe, offset 0x182

Return addresses above ESP:
  esp+002C  004CD96B   player_lock_controls+0xDB
  esp+003C  005F92EF   engine_new_mission+0xBEF
  esp+0258  005F986A   engine_game_loop+0x32A
  esp+028C  005F9FD9   engine_main+0x629
  esp+0310  00623E85   winmain+0x45
```

Each listed return address follows a call to the function above it: `engine_new_mission` calls
`player_lock_controls(1)` at `0x005f92ea`, and `player_lock_controls` calls `human_intern_use_car`
at `0x004cd966`. Higher stack values (`mission_close+0x1F9`, CRT routines) are most likely stale values left by
earlier calls; the chain above does not depend on them.

The faulting instruction, inside `human_intern_use_car`'s enter branch:

```
00491cb7  mov  eax, [esi+0xac]        ; seat_index of the human (esi)
00491cbd  lea  edx, [eax+eax*4]
00491cc0  mov  eax, [ebp+0x210c]      ; seats_begin of the car (ebp)
00491cc6  shl  edx, 5                 ; seat_index * 0xa0
00491cc9  add  eax, edx
00491cd2  mov  ebx, [eax]             ; the seat record: faults, eax = 0
```

`esi` is the player, `ebp` the car taken from the player's `transition_vehicle`. The car's
`seats_begin` (`+0x210c`) is 0, and `car_ctor` and `car_dtor` are its only writers: the object at
that address has been destroyed.

## 3. What happens

1. **The get-in animation is running.** While it runs, the car is held in the
   human's `transition_vehicle` (`+0x9c`), `vehicle_transition` (`+0x410`) is 1, and `vehicle_link`
   (`+0x98`) stays NULL until `human_intern_use_car(1)` completes the entry
   (`structs/human.md` §2).
2. **`human_fromcar 1, 0` does nothing.** Script command `human_fromcar` acts only when
   `actor_get_vehicle` (the `vehicle_link`) is a car.
3. **`change_mission` carries the player alone.** The command (dispatcher `case 0x33`) chooses the
   actors to carry into the next mission with the same test: with a car in `vehicle_link` it
   carries the car and the player, otherwise only the player. The car stays in the old scene while
   the player's `transition_vehicle` still holds its address.
4. **`engine_new_mission` tears the old scene down.** `game_done` and `mission_close` destroy its
   actors, the car included, and free their memory. `mission_open` and `game_init` then build
   `MISE13-RESTAURACE`.
5. **`player_lock_controls(1)` completes the stale entry.** After placing the carried player at
   the entry frame, `engine_new_mission` calls `player_lock_controls(1)` to cancel any action in
   progress. With `vehicle_transition` = 1 it calls `human_intern_use_car(1)`, which reads the car
   from `transition_vehicle` and indexes its seat table with the player's `seat_index`.

The carry-over logic distinguishes two states, on foot and seated. A human in the middle of a car
transition is treated as on foot while still holding a car of the old scene.

## 4. Outcomes: what the freed memory holds

A `C_car` is `operator_new(0x21f4)`. The new scene allocates its cars from the same heap and in the
same size: parked and scripted cars in `mission_create_actor` `case 4`, and the ambient traffic pool
in `traffic_car_game_init` (`structs/traffic_car.md`), whose cars are full `C_car` objects marked
`is_traffic_car`, with `enter_protect` set and a `C_driver` of their own. When one of them is built in
the freed block, `transition_vehicle` points at a valid car again, and `human_intern_use_car(1)`
completes the entry into it: `vehicle_link` is set and the player is placed at his old
`seat_index`.

| The freed block holds | Result |
|---|---|
| nothing, or an object with 0 at `+0x210c` | the access violation of §2 |
| a parked car of the new scene | the player spawns seated in it and can leave it |
| an ambient traffic car | the player spawns seated in it while the traffic driver keeps driving; the player cannot leave it while it moves |
| another object with a non-zero value at `+0x210c` | undefined: a fault elsewhere, or a corrupted object |

Which outcome occurs depends on the heap layout left by the previous scene, so the spawn-in-a-car
outcomes are rare and the access violation is the common one.

**Why the traffic car cannot be left.** The player leaves a car through the action button,
`player_do_action_button_in_car`, which takes the exit path (`human_use_actor` with use kind 2)
only while the car's `speed` (`car+0x688`, `C_Vehicle+0x618`) is at most 0.5. The traffic driver
keeps the car moving, so the button never reaches the exit; the player can leave once the car
stands still. Observed in game: the player cannot leave the moving traffic car, and leaves it when
it is stationary.

## 5. Scope

Any `change_mission` with an entry point carries the player through the same code, so the defect is
not specific to `MISE13-MESTO`. It needs the player to be mid-way through a car transition when the
command runs, and nothing in between that completes or cancels it. `MISE13-MESTO` is reproducible
because its police gate releases the change at a moment the player controls. A get-out transition
does not trigger it: during the exit `vehicle_link` still holds the car, so the car is carried with
the player.

A remedy is to clear `transition_vehicle` and `vehicle_transition` of a human that is carried on
foot, before `player_lock_controls(1)` runs; the player then arrives on foot, as if the entry had
not started.

## 6. Related

`structs/human.md` (the vehicle fields and `human_intern_use_car`) · `structs/car.md` (`seats_begin`,
`is_traffic_car`, `enter_protect`) · `structs/traffic_car.md` (the traffic pool) ·
`structs/mission.md` (the mission change) · `structs/crash_report.md` (the report format) ·
`script-mapping/artifacts/opcode-table.md` (`change_mission`, `human_fromcar`, `vlvp`,
`policeitchforplayer`).

## 7. Open items

None.
