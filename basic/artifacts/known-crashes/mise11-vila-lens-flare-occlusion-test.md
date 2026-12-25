# Crash: a lens flare's occlusion test in MISE11-VILA with Multipass rendering off

**Created** 2026-12-15 20:40 +0100 · **Modified** 2026-12-15 20:41 +0100

In mission `MISE11-VILA` the game crashes with an access violation inside `ls3df.dll` while it draws
the scene. The fault is in the triangle loop of the engine's scene ray test, which a lens flare runs
to find out whether anything hides it. A triangle of a mesh on the ray's path reads the vertex index
0x4D30, and the vertex address it computes lies past the end of the vertex memory.

## 1. Conditions

Observed in game:

| Condition | Result |
|---|---|
| `MISE11-VILA`, **Multipass rendering off** (Setup.exe), night mission | the crash occurs |
| the same on notebooks with an integrated GPU | the crash occurs almost every time the villa is played |
| the same on a desktop GPU | the crash occurs, much more rarely |
| **Multipass rendering on** | the crash never occurs |
| the night-mission flag off (`game_nightmission 0`) | the crash never occurs |

The reports place the crash where the lights of a car shine onto the glass of the villa's doors and
windows.

**The settings behind the conditions.** Setup.exe stores Multipass rendering in byte `+0x13` of the
registry value `LS3D_setup` (`structs/app_bootstrap.md`); with it at 0, `ls3df.dll` writes
`Using SINGLEPASS rendering.` to the game's `log.txt`. The mission's `gameinitstart` script starts
with `game_nightmission 1`, which sets `C_game.night_mission` (`structs/game.md`). The byte is read
only by vehicle code (`car_game_init`, `car_update`, `car_reset`, `car_reset_seats_and_routes`,
`car_deactivate`, the traffic-car functions), the train lights (`railway_game_init`,
`railway_cb_enum_lights`), `actor_shot_set_weapon`, `human_change_weapon_model` and
`hud_load_speedometer_odometer_texture`; `game_init` only clears it. With the flag set, the vehicle
lights are on: each lamp is a glow billboard and an `I3D_projector` visual (`structs/vehicle.md`,
`S_LIGHT`).

## 2. The crash report

The report was obtained from a patched `Game.exe` that writes the game's own crash report
(`structs/crash_report.md`) to a file and appends the return addresses found on the stack above ESP.
Names are those of `Game-ghidra.exe.functions.md`.

```
Address: 00000023:00FA007F
Exception code: C0000005 (ACCESS_VIOLATION)

eax = 14c420a0, ebx = 179fb748, ecx = 08a60044, edx = 00000020
esi = 0009a5e0, edi = 0009a600, ebp = 00000000, esp = 001af308

Module: ls3df.dll
     <unknown>, <unknovn>, addr 0x00FA007F

Return addresses above ESP:
  esp+072C  005F9820   engine_game_loop+0x2E0
  esp+0764  005F9FD9   engine_main+0x629
  esp+07E8  00623E85   winmain+0x45
  esp+0BE4  00626FE8   crt_startup+0xCE
```

The scan also lists `mission_close+0x1F9`, `crt_output_write_string`, `crt_output`, `istream_ctor`,
`crt_msize`, `crt_onexit` and `crt_atexit`; those are stale values left by earlier calls. The
reporter names a module only when the address lies between the module's base and base + size, so
the faulting address is code of `ls3df.dll`, which was relocated at run time.

**The load base.** `ls3df.dll` prefers `0x10000000` and was loaded at **`0x00F90000`**: of the
64 KB-aligned bases whose image contains `0x00FA007F`, it is the only one that puts the address on an
instruction that explains every register. The fault is `ls3df+0x1007F`, which is `0x1001007F` at the
preferred base. The triangle loop there:

```
10010060  mov   ecx, [esp+0x10]        ; the index pointer of the face group
10010064  mov   edx, [esp+0x158]       ; the vertex stride: 0x20
1001006b  movzx edi, word [ecx+2]      ; second index of the triangle
1001006f  movzx esi, word [ecx]        ; first index
10010072  imul  edi, edx
10010075  mov   eax, [esp+0x148]       ; the vertex pointer of the level
1001007c  imul  esi, edx
1001007f  fld   dword [edi+eax]        ; second vertex: faults
```

The registers match: `edx` = 0x20, `esi` = 0x4D2F × 0x20 and `edi` = 0x4D30 × 0x20 (two consecutive
16-bit indices), `ecx` = the index pointer and `eax` = the vertex pointer. The address
`0x14C420A0 + 0x9A600` lies in a page that is not mapped.

## 3. What happens

1. **`engine_game_loop` draws the scene** once per frame through the scene's `render` (`I3D_scene`
   table `+0x54`), which hands the scene to the driver's `render` (`+0x1c`,
   `structs/ls3d_engine.md`). The first `Game.exe` return address is the one after that call, so
   everything above it on the stack is `ls3df.dll`.
2. **A lens flare runs its occlusion test.** A lens flare's `draw` (`I3D_lensflare` table `+0x8c`,
   `structs/i3d_frame.md` §1k) runs the test whenever its `test_interval` has passed: it sets its
   visibility to 1.0 and its transmitted colour to (1, 1, 1) and casts a ray through the scene's
   `test_col_geo` (`+0xcc`) towards the flare, skipping the flare's parent frame, with flags
   `0x61030000` and a hit callback that receives the colour.
3. **The ray test walks the frame tree.** The walk at `0x1000EA30` tests each frame's bounds and,
   for a visual tagged `'OBJ_'`, `'LMAP'`, `'BBRD'`, `'MRPH'`, `'SNGM'`, `'SMMR'` or `'MIRR'`, calls the
   triangle test at `0x1000EE40` on the chosen level of detail (`structs/i3d_frame.md` §8).
4. **The triangle test reads the mesh.** The vertex pointer comes from the level's `lock_vertices`
   and the index pointer from each face group's `get_faces` (`structs/i3d_frame.md` §1h, §1i). For
   every face it reads three 16-bit indices and the vertices at index × 0x20 from the vertex pointer.
5. **One triangle reads index 0x4D30**, and the second vertex's address falls outside the vertex
   memory.

Two properties of that code bear on the run-time state it reads:

- **The vertices and the indices sit in shared buffers.** `lock_vertices` returns the buffer's lock
  pointer + the buffer's vertex size × the level's first vertex; `get_faces` returns the index buffer's
  lock pointer + 2 × the group's first index. Many levels and face groups share one buffer.
- **The ray test keeps the index buffer locked.** It pairs `lock_vertices` with `unlock_vertices`,
  but calls `get_faces` without `unlock_faces`. `get_faces` locks the buffer read-only only when it
  holds no lock and otherwise returns the pointer it holds, so every later caller reuses the first
  pointer. The triangle loop also steps through the vertices as 0x20 bytes (0x18 for `'SNGM'`
  and `'SMMR'`) whatever the buffer's own vertex size.

## 4. Why this mission and these conditions

**The villa is full of lens flares.** `MISE11-VILA` places 85 of the 495 lens flares of the shipped
missions (scene file chunk `0xB110`, `structs/mission.md`), all on chandeliers (`9lustr*`) and lamps
(`xsvetlo*`); `MISE12-GARAGE` has 35 and `MISE20-GALERY` 30. Each flare casts its occlusion ray
through the villa's meshes at its test interval, so the villa runs far more ray tests per frame than
any other mission.

**Multipass rendering off changes how every mesh is drawn.** With the setting at 0, `ls3df.dll` sets
its own single-pass flag, and the face-group draw of every mesh visual (`render_fgroup`, with its own
bodies for the lightmapped and the billboard visuals, `structs/i3d_frame.md` §1l) branches on it. In
game the change is visible: the cars lose their reflections. The crash needs this mode.

**The night-mission flag switches the vehicle lights**, each a glow billboard and a projector; with
the flag off the crash never occurs.

**The mission's mesh data index within range.** No face of a mesh in the mission's `scene.4ds`
indexes past its level's vertex count, and its largest level has 1 284 vertices. The same holds for
the 159 of the 210 models its scene file places that were read (largest level 884 vertices); 26 are
not in the extracted model folder, and 25 carry skinned or projector visuals that were not decoded,
among them the chandeliers `9lustr*`. An index of 0x4D30 is not in the meshes that were read.

## 5. What a capture adds

The patched `Game.exe` also writes, for every report: the base and size of every loaded module, a
second stack scan for return addresses into `ls3df.dll` (printed as `ls3df+RVA`), and, when the
fault lies in the triangle loop (`ls3df+0x10060` to `ls3df+0x10168`), the objects that loop was
using:

- the visual frame's tag and name;
- the mesh level's vertex count and first vertex, its vertex buffer's vertex size and lock pointer;
- the face group's face count, first index, index buffer and lock pointer;
- the vertex pointer, the stride in use, the index pointer, the faces left and the triangle's three
  indices.

Every read is checked first, so an unreadable value prints as `FFFFFFFF` and an unreadable name as
`?`. An index pointer outside the face group's own range (lock pointer + 2 × first index, for its
face count) shows a reused, outdated pointer; a vertex size other than 0x20 shows a stride mismatch;
a vertex count above 0x4D30 shows a level built at run time with that many vertices.

## 6. Related

`structs/i3d_frame.md` (§1h, §1i the shared buffers, §1k the lens flare, §8 the ray tests) ·
`structs/ls3d_engine.md` (the driver) · `structs/app_bootstrap.md` (the setup value) ·
`structs/mission.md` (chunk `0xB110`) · `structs/game.md` (`night_mission`) · `structs/vehicle.md`
(the lamps) · `structs/crash_report.md` (the report format) · `basic/artifacts/dll.md` (what
`ls3df.dll` holds).

## 7. Open items

1. **The run-time state behind index 0x4D30.** The code allows three readings: the index pointer the
   ray test reuses no longer points at the face group's indices; the level's vertex buffer has a
   vertex size other than 0x20; or the level was built at run time with that many vertices. A capture
   of the fault decides between them (§5).
2. **The path from single-pass drawing and the vehicle lights to the buffers the ray test reads.**
   The crash needs both (§1); the code that connects them to the shared vertex and index buffers was
   not located.
3. **Why integrated GPUs crash far more often.** Not located.
4. **A remedy.** None designed yet.
