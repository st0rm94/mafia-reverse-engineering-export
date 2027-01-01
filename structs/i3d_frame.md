# `I3D_frame` — the LS3D scene node, its derived frames and the mesh chain

**Created** 2026-08-30 19:07 +0200 · **Modified** 2027-01-01 12:16 +0100

`I3D_frame` is the LS3D engine's **scene-graph node**: a transform, a name, a sector membership, a
frame type and a four-character class tag. Every `C_actor` owns one at `actor+0x68`
(`folded_get_dword_0x68`, 253 callsites), and the mission script VM holds them directly in its
frame register file (`C_program+0x50`, typed by the signature
`SetFrameReg__9C_programFiP9I3D_frame`). The scene itself (`I3D_scene`), the camera, the sound,
the dummy and the lightmapped visual are frames too, and a visual frame reaches its mesh through a
three-class chain; their fields are documented here as sub-structures (§1a–§1j).

**The classes are not in `Game.exe`.** They are implemented in **`ls3df.dll`**, which exports only
three `I3D_frame` methods (`?UpdateWMatrixProc@I3D_frame@@AAEXXZ`, `?UpdateHRBoundVol@…`,
`?UpdateHRBoundVolW@…`). What lives in `Game.exe` is the set of **header inlines** MSVC out-lined
into whichever translation unit used them (`basic/artifacts/dll.md`). The virtual tables are in
the DLL and are typed in §1l; there is no constructor in `Game.exe` to diff, and the method table
of §3 is a table of accessors.

| | |
|---|---|
| PC prefix | `i3d_frame_`, `i3d_scene_`, `i3d_camera_`, `i3d_sound_`, `i3d_dummy_`, `i3d_mesh_object_`, `i3d_mesh_level_`, `i3d_face_group_` |
| PC kind (`+0x10`) | - |
| PC vtable | `I3D_frame_vtbl` `0x10097958` and the 33 tables of §1l, inside `ls3df.dll` |
| PC base class | - |
| PC instance size | - (allocated by `ls3df.dll`) |
| PC constructor | - |
| PC translation unit | `[0x005c82a0, 0x005c8640)`, the out-of-line tail of the `C_program` unit (`structs/program.md` §8), holds 22 of the functions of §3; the other 14 sit in their callers' units |
| PS2 class | `I3D_frame` (tag `9I3D_frame`), 48 methods, and the derived and linked classes of §1a–§1j; none has a PC function (§9) |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

Only the offsets `Game.exe` reaches are listed; the gaps are fields only `ls3df.dll` touches.

```c
typedef struct I3D_frame {
    /* +0x00  */ I3D_frame_vtbl *vtable;    // [H] the frame's virtual table, inside ls3df.dll (§1l)
    /* +0x04  */ int32_t  refcount;          // [H] the reference count: the resource caches add 1 on a hit and evict at 1
    /* +0x08  */ C_actor **owner_cell;      // [H] a cell holding the actor that owns the frame; null or an empty cell = no owner
    /* +0x0c  */ char    *property;         // [H] the frame's property text (§2)
    /* +0x10  */ S_matrix world_matrix;     // [H] the world matrix, 0x40 bytes; refreshed on demand
    /* +0x50  */ float    local_rot[3][4];  // [H] the local rotation x scale, three padded rows
    /* +0x80  */ S_vector position;         // [H] the local position
    /* +0x90  */ S_vector scale;            // [H] the local scale
    /* +0x9c  */ S_quat   rotation;         // [H] the local rotation quaternion
    /* +0xac  */ E_frame_flags flags;       // [H] validity and dirty bits (§4)
    /* +0xb0  */ S_vector bound_min;        // [H] the hierarchy bound box, minimum corner
    /* +0xbc  */ S_vector bound_max;        // [H] the hierarchy bound box, maximum corner
    /* +0xc8  */ S_vector bound_center;     // [H] the hierarchy bound volume's centre
    /* +0xd4  */ float    bound_radius;     // [H] the hierarchy bound sphere's radius
    /* +0xd8  */ S_bound_volume bound_world; // [H] the same volume in the world (§1m); valid with flag 0x100
    /* +0x100 */ char    *name;             // [H] null -> g_empty_string
    /* +0x110 */ E_frame_type frame_type;   // [H] 1..17, LS3DF.dll's FRAME_* names (§5b)
    /* +0x11c */ int32_t  child_count;      // [H] the number of child frames
    /* +0x120 */ I3D_frame *parent;         // [H] null for a root frame (§6)
    /* +0x124 */ I3D_frame *first_child;    // [H] the first child frame; null = no children
    /* +0x12c */ I3D_frame *next_sibling;   // [H] the next child of the same parent; null = the last one
    /* +0x13c */ void    *sector;           // [H] the visibility cell the frame is in
    /* +0x154 */ char    *model_name;       // [H] the model file name; null -> g_empty_string
    /* +0x1d4 */ E_visual_type class_tag;   // [H] the visual's class, a FourCC code (§5a)
} I3D_frame;
```

**The world matrix and the two rows read from it.** `i3d_frame_get_world_matrix_ptr` returns
`+0x10` after refreshing it, so the matrix spans `+0x10..+0x4f`: its translation row `+0x40..+0x48`
is the world POSITION (`i3d_frame_get_world_position_ptr`, `actor_get_world_position`), and its
third row `+0x30..+0x38` the world FORWARD direction (`i3d_frame_get_forward_normalized`).

**`local_rot[3][4]` — why three by four.** It is the 3×3 local orientation scaled by `scale`,
stored as three rows of four floats (x, y, z and an unused fourth) so each row is 16 bytes, which
is why `position` starts exactly `0x30` later. `i3d_frame_build_scaled_rot_matrix` and
`i3d_frame_get_scaled_rot_matrix_ptr` rebuild it lazily from `rotation` and `scale` (flag `0x4`
marks it valid), and `i3d_frame_set_direction` writes it through `S_matrix::SetDir3` (flag `0x10`).

**The bound volume `+0xb0..+0xd7`.** Ten floats that `ls3df.dll` computes for the frame and its
subtree in `I3D_frame::UpdateHRBoundVol`; the game calls it whenever flag `0x40` is clear (§4), at 59
sites in 40 functions, and then reads the box corners or the centre (§2). Two functions copy all ten
floats at once.

**The child list.** `first_child` is the head of a list that runs through the children's
`next_sibling`. `ls3df.dll` keeps it: `0x1001bc50` puts a new child in front of the list and
`0x1001bcc0` takes one out; both also write `parent`, `child_count` and the back link at `+0x128`,
which only the DLL reads. Four functions of the game walk the list themselves, all recursive (§2).

### 1a. `I3D_scene` — the scene root, a frame

`I3D_scene` is an `I3D_frame` with part of the base API suppressed (§9). That is why the scene and
a frame can be compared on the *same* offset `+0x13c`.

```c
typedef struct I3D_scene {                   // : I3D_frame
    /* +0x00 */ I3D_scene_vtbl *vtable;    // [H] the class's own table (§1l)
    /* +0x17c */ I3D_camera *active_camera;  // [H] the camera the scene renders through
    /* +0x210 */ I3D_sector *primary_sector;  // [H] the "Primary sector", the root most frames link under
    /* +0x214 */ I3D_sector *backdrop_sector; // [H] the "Backdrop sector", turned with the camera
    /* +0x218 */ I3D_sector *omni_sector;     // [H] the "Omni sector"
    /* +0x21c */ I3D_sector *near_sector;     // [H] the "Near sector"
    /* +0x220 */ S_vector clear_color;        // [H] the RGB colour the renderer clears the screen with
} I3D_scene;
```

**The scene's sectors.** The scene constructor in `ls3df.dll` creates four sectors with
`create_frame` type 5 and names them `Primary sector`, `Backdrop sector`, `Omni sector` and
`Near sector`. It stores them at `+0x210`, `+0x214`, `+0x218` and `+0x21c`, and each sector keeps
the scene in its own `+0x214` (§1k). `find_frame` (`+0x58`) always searches the primary sector and the
other three only under the flags `0x40000`, `0x80000` and `0x100000`.

**The clear colour.** The constructor sets `clear_color` to (0, 0.5, 0.4). The scene renderer
(`0x1005ed80` in `ls3df.dll`) multiplies the three floats by 255 and passes them as the colour of the
Direct3D 8 device's `Clear` (device table `+0x90`). `mission_open_bin` and `gui_mp_person_select_ctor`
set it to black.

**The singleton is `C_mission+0x10`** (`structs/mission.md` §1), identified by
`i3d_scene_set_frame_sector_pos`, whose receiver is that pointer. Its vtable slot `+0xbc` is
`SetFrameSectorPos(I3D_frame *, const S_vector &)`.

### 1b. `I3D_camera` — a camera frame

```c
typedef struct I3D_camera {                  // : I3D_frame, frame type 3
    /* +0x00 */ I3D_camera_vtbl *vtable;   // [H] the class's own table (§1l)
    /* +0x04 */ int32_t refcount;         // [H] the `I3D_frame` member
    /* +0x140 */ float fov;                  // [H] the field of view, radians
    /* +0x144 */ float near_range;           // [H] the near end of the view range, `set_range`
    /* +0x148 */ float far_range;            // [H] the far end of the view range, `set_range`
} I3D_camera;
```

### 1c. `I3D_dummy` — a dummy frame and its box

```c
typedef struct I3D_dummy {                   // : I3D_frame, frame type 6
    /* +0x00 */ I3D_dummy_vtbl *vtable;    // [H] the class's own table (§1l)
    /* +0x140 */ S_vector bbox_min;          // [H] the bounding box's minimum corner
    /* +0x14c */ S_vector bbox_max;          // [H] its maximum corner
} I3D_dummy;
```

The `0x18`-byte box is read out of the scene file (chunk `0x4050`, `structs/mission.md` §6a) and
stored by `i3d_dummy_set_bound_box`; its readers use it as a min / max corner pair, among them the
car's `"TANK"` frame radius (`structs/car.md` §4a) and the `~DCC` boxes, which are built only on
type-6 frames (`structs/car_extended.md` §5c).

### 1d. `I3D_sound` — a sound frame

```c
typedef struct I3D_sound {                   // : I3D_frame, frame type 4
    /* +0x00 */ I3D_sound_vtbl *vtable;    // [H] the class's own table (§1l)
    /* +0x04 */ int32_t refcount;         // [H] the `I3D_frame` member
    /* +0x148 */ uint32_t play_priority;     // [H] the voice priority the sound is played with
    /* +0x160 */ ISND_source *source;        // [H] the opened sound source, NULL before open
    /* +0x164 */ uint8_t looped;              // [H] the loop flag, set by `set_loop`
    /* +0x188 */ float out_volume;           // [H] the volume outside the sound cone, set by `set_out_vol`
    /* +0x18c */ float volume;               // [H] the volume, 0 = silent, 1 = full
    /* +0x198 */ uint32_t open_flags;        // [H] the flags the sound is opened with
} I3D_sound;
```

### 1e. `I3D_lit_object` — a lightmapped visual (`'LMAP'`)

```c
typedef struct I3D_lit_object {              // : I3D_frame, frame type 1, tag 'LMAP'
    /* +0x00 */ I3D_lit_object_vtbl *vtable;  // [H] the class's own table (§1l)
    /* +0x21c */ int32_t      active_level;  // [H] the lightmap level shown
    /* +0x220 */ S_lmap_level levels[];      // [H] one 0x38-byte record per lightmap level
} I3D_lit_object;
```

**`levels[]` — why open-ended.** `ls3df.dll` indexes the table as
`[frame+0x21c] * 0x38 + 0x220`, and entry *i* is lightmap level *i*. The table's capacity is set
inside `ls3df.dll` and `Game.exe` never reads it; every shipped `setlmlevel` call passes level 0 or
1 (for example mission `MISE11-VILA`, script `9lustr`, a chandelier), so the game uses two levels.

An `'LMAP'` frame is a visual too: it carries its mesh object at `+0x1e0`, as an `'OBJ_'` frame does
(§1j).

### 1f. `S_lmap_level` — one lightmap level, 0x38 bytes

```c
typedef struct S_lmap_level {
    /* +0x00 */ uint8_t present;             // [H] the level exists
    /* +0x10 */ void  *lod_maps[10];         // [H] one lightmap per level of detail
} S_lmap_level;
```

**`lod_maps[10]` — why ten.** The record ends at `0x38` = `0x10 + 10 × 4`, and `ls3df.dll` walks the
pointers ten at a time from record `+0x10` when it clears or queries a level: entry *i* is the
lightmap of mesh level-of-detail *i*.

### 1g. `I3D_mesh_object` — the mesh of a visual frame

```c
typedef struct I3D_mesh_object {             // reached through I3D_object+0x1e0 (§1j, §8)
    /* +0x00 */ I3D_mesh_object_vtbl *vtable; // [H] the table (§1l); slot 1 is get_lod
    /* +0x08 */ int32_t lod_count;           // [H] the number of levels of detail
} I3D_mesh_object;
```

`I3D_object+0x1e0` holds the mesh object of a type-1 visual frame, tagged `'OBJ_'` or `'LMAP'` (§1j).

### 1h. `I3D_mesh_level` — one level of detail

```c
typedef struct I3D_mesh_level {
    /* +0x00 */ I3D_mesh_level_vtbl *vtable; // [H] the table (§1l)
    /* +0x08 */ int32_t vertex_count;        // [H] the vertex count; the vertex size is the buffer's (S_vertex_pool)
    /* +0x0c */ S_vertex_pool *vertex_pool;  // [H] the shared vertex buffer the level's vertices sit in
    /* +0x14 */ int32_t first_vertex;        // [H] the level's first vertex in that buffer
    /* +0x18 */ int32_t face_group_count;    // [H] the number of face groups
    /* +0x1c */ I3D_face_group *face_groups; // [H] the face-group list head
    /* +0x3c */ uint32_t flags;              // [M] the glass code clears bit 0x8 (§2)
} I3D_mesh_level;
```

```c
typedef struct S_vertex_pool {              // a vertex buffer that several levels share
    /* +0x00 */ void    *locked;            // [H] the lock pointer while the buffer is locked, else null
    /* +0x14 */ int32_t  vertex_size;       // [H] the byte size of one vertex
    /* +0x18 */ void    *buffer;            // [H] the vertex buffer object: Lock +0x2c, Unlock +0x30
} S_vertex_pool;
```

**The vertices live in a shared buffer.** `lock_vertices` (`+0x04`) returns
`locked + vertex_size * first_vertex`; when `locked` is null it first locks the whole buffer
read-only (flag `0x800`) through the buffer's `+0x2c` and keeps the pointer. `unlock_vertices`
(`+0x08`) unlocks it through `+0x30` and clears `locked`. The vertex size belongs to the buffer, not
to the level: `Game.exe`'s glass code and the scene ray tests (§8) step through the array as 0x20
bytes.

### 1i. `I3D_face_group` — one material's faces

```c
typedef struct I3D_face_group {
    /* +0x00 */ I3D_face_group_vtbl *vtable; // [H] the table (§1l)
    /* +0x04 */ I3D_material *material;      // [H] the material
    /* +0x08 */ int32_t       face_count;    // [H] the number of faces
    /* +0x10 */ S_index_pool  *index_pool;   // [H] the shared index buffer the faces sit in
    /* +0x18 */ int32_t       first_index;   // [H] the group's first index in that buffer
} I3D_face_group;
```

```c
typedef struct S_index_pool {               // an index buffer that several face groups share
    /* +0x00 */ uint16_t *locked;           // [H] the lock pointer while the buffer is locked, else null
    /* +0x08 */ void     *buffer;           // [H] the index buffer object: Lock +0x2c, Unlock +0x30
} S_index_pool;
```

**The faces live in a shared buffer too.** The face group's `get_faces` (`+0x0c`) returns null for a
group with no faces and otherwise `locked + 2 * first_index`: three 16-bit indices per face. When
`locked` is null it locks the whole buffer read-only through `+0x2c`; when it is set it reuses the
held lock. `unlock_faces` (`+0x10`) unlocks it through `+0x30` and clears `locked`. The indices
count from the level's first vertex: `ls3df.dll`'s own ray test (§8) indexes them from the pointer
`lock_vertices` returns.

### 1j. `I3D_object` — a visual frame and its mesh

```c
typedef struct I3D_object {                  // : I3D_frame, frame type 1, tag 'OBJ_' or 'LMAP'
    /* +0x00 */ I3D_object_vtbl *vtable;   // [H] the class's own table (§1l)
    /* +0x1e0 */ I3D_mesh_object *mesh_object; // [H] the visual's mesh (§1g, §8)
} I3D_object;
```

Both tags carry the field: `i3d_frame_get_mesh_object_ptr` is called on a type-1 `'OBJ_'` frame by a
script-VM case of `program_process_command`, and on a type-1 frame tagged `'LMAP'` or `'OBJ_'` by the
uv-scroll chunk `0xAE03` of `mission_open_bin`; `glass_shatter_cut_mesh` loads it directly.

### 1k. `I3D_model` and `I3D_emitor` — a model frame and a particle emitter frame

```c
typedef struct I3D_model {                   // : I3D_frame, frame type 9
    /* +0x00 */ I3D_model_vtbl *vtable;      // [H] the model's table (§1l)
    /* +0x04 */ int32_t refcount;         // [H] the `I3D_frame` member
    /* +0x140 */ I3D_frame **frames;         // [H] the frames the model holds
    /* +0x148 */ int32_t frame_count;        // [H] the number of entries in frames
} I3D_model;
```

`create_frame` allocates `0x158` bytes for frame type 9. The model's own slots (`open`, the
animation and pose slots) start at `+0x50`; `actor_duplicate` and the model cache reach them.

**`frames` and `frame_count`.** The model's list of the frames it holds, filled inside
`ls3df.dll`. `cache_base_block_activate_block` walks it forwards and acts on its type-1 visuals;
`actor_save_game_get_size` and `actor_save_game_save` walk it backwards and save each type-9 entry's
model name, frame name, parent name and placement. No `Game.exe` function reads `+0x144`.

```c
typedef struct I3D_emitor {                  // : I3D_frame, frame type 17
    /* +0x00 */ I3D_emitor_vtbl *vtable;     // [H] the emitter's table (§1l)
} I3D_emitor;
```

`car_load_particle_effects` creates one per `tables\particles.def` record (`create_frame` type 17),
duplicates the record's model into it and sets its parameters through `set_param` (`+0x54`); the
vehicle's particle emitters read them back through `get_param` (`+0x58`) and keep the frame in
`S_VEH_PARTICLE.emitter` (`structs/vehicle.md` §1p).

Eight more classes are reached by `Game.exe` only through their tables, so each typedef holds the
table pointer and at most one field; the type is what lets a call through it read as the class's own slot.

```c
typedef struct I3D_light {                  // : I3D_frame, frame type 2
    /* +0x00 */ I3D_light_vtbl *vtable;      // [H] the light's table (§1l)
    /* +0x140 */ I3D_sector **sectors;       // [H] the sectors the light is in
    /* +0x144 */ int32_t sector_capacity;    // [H] slots allocated in `sectors`
    /* +0x148 */ int32_t sector_count;       // [H] slots in use
    /* +0x14c */ int32_t sector_growth;      // [H] slots added when it is full
    /* +0x154 */ int32_t light_type;         // [H] the kind of the light, `set_light_type`
    /* +0x168 */ float near_range;           // [H] where the light starts to fall off, `set_range`
    /* +0x16c */ float far_range;            // [H] where the light ends, `set_range`; never below `near_range`
} I3D_light;
```

```c
typedef struct I3D_target {                 // : I3D_frame, frame type 7
    /* +0x00 */ I3D_target_vtbl *vtable;     // [H] the target's table (§1l)
} I3D_target;
```

```c
typedef struct I3D_shadow {                 // : I3D_frame, frame type 15
    /* +0x00 */ I3D_shadow_vtbl *vtable;     // [H] the shadow's table (§1l)
} I3D_shadow;
```

```c
typedef struct I3D_area {                   // : I3D_frame, frame type 14
    /* +0x00 */ I3D_area_vtbl *vtable;       // [H] the area's table (§1l)
} I3D_area;
```

```c
typedef struct I3D_projector {              // : I3D_frame, frame type 1, tag 'PROJ'
    /* +0x00 */ I3D_projector_vtbl *vtable;  // [H] the projector's table (§1l)
    /* +0x234 */ int32_t face_count;         // [M] projected faces the engine draws unsorted
    /* +0x238 */ int32_t sorted_face_count;  // [M] projected faces the engine sorts by distance
} I3D_projector;
```

```c
typedef struct I3D_visual {                 // : I3D_frame, frame type 1
    /* +0x00 */ I3D_visual_vtbl *vtable;     // [H] the visual's table (§1l)
    /* +0x140 */ I3D_void_interface void_interface; // [H] the morph-weight object every visual embeds
    /* +0x184 */ S_vector world_bound_min;   // [M] lower corner of the visual's own world bound
    /* +0x190 */ S_vector world_bound_max;   // [M] upper corner of the same bound
    /* +0x1d8 */ uint32_t visual_flags;      // [M] 0x40000 = the world bound is up to date
} I3D_visual;
```

```c
typedef struct I3D_void_interface {         // embedded at +0x140 of every visual
    /* +0x00 */ I3D_void_interface_vtbl *vtable; // [M] num_levels, num_regions, set_weight, get_weight (§1l)
} I3D_void_interface;
```

The speech code drives a head's morph channels through it: `speech_channel_set_human` and
`speech_tick_channels` call `set_weight` (`+0x08`, three stack arguments) with `&visual->void_interface`
as `this`, so the object sits inside the visual rather than behind a pointer (`structs/speech.md`).

```c
typedef struct I3D_visual_part_base {       // : I3D_frame, frame type 1, tag 'PRTB'
    /* +0x00 */ I3D_visual_part_base_vtbl *vtable; // [H] the 'PRTB' visual's table (§1l)
    /* +0x1d8 */ uint32_t part_flags;       // [M] bit 2 set after each change; particle_create clears bit 13
    /* +0x1e0 */ I3D_mesh_object *mesh_object; // [H] the particle's mesh (§8)
    /* +0x214 */ float alpha;               // [M] the current alpha (§2)
    /* +0x21c */ uint16_t owner_guid;       // [M] the guid particle_create receives
    /* +0x220 */ uint32_t blend_flags;      // [M] draw flags, a bit mask; 0x101 from the constructor
    /* +0x270 */ uint8_t use_stored_matrix; // [M] non-zero: drawn with the matrix stored when it was queued
} I3D_visual_part_base;
```

```c
typedef struct I3D_sector {                 // : I3D_frame, frame type 5, 0x234 bytes
    /* +0x00 */ I3D_sector_vtbl *vtable;     // [H] the sector's table (§1l)
    /* +0x214 */ I3D_scene *scene;           // [H] the scene that created the sector
} I3D_sector;
```

The light's and the sector's own slots are named from their `ls3df.dll` bodies (§1l). The light's
`set_light_type` (`+0x50`), `set_diffuse` (`+0x54`, three floats; `set_diffuse_2` takes them as a
vector), `set_diffuse_power`, `set_mode`, `set_range` and `set_cone` store into the light's fields
`+0x150..+0x174`. A sector keeps a light list at `+0x144` (`add_light` / `delete_light`, `+0x50` /
`+0x54`) and a sound list at `+0x158` (`add_sound` / `delete_sound`, `+0x58` / `+0x5c`);
`check_point` (`+0x68`) is the containment test `ispointinsector` calls (§5b).

A light is `create_frame` type 2 (`vehicle_create_light_projector`,
`vehicle_create_special_light_projector`). A target is type 7: `human_change_model` creates one
under each hand bone and keeps it in `C_human.left_hand_mount` / `right_hand_mount`
(`structs/human.md`); the weapon code calls its `add_to_target` (`+0x50`) and
`delete_from_target` (`+0x54`). A shadow is type 15 (`game_add_fake_shadow_buffer`). An area is
type 14: `game_collect_scream_area` keeps only type-14 frames as scream areas (`structs/game.md`),
and `game_tick_scream_areas` calls their containment slot `+0x5c` (§5b). A projector
is the `'PROJ'` visual of `create_visual`: `game_init` creates one per decal and per scratch
(`structs/game.md`), the vehicle code one per lamp, and the callers use its `set_texture`
(`+0x70`), `set_orthogonal` (`+0x78`), `set_alpha` (`+0x7c`), `set_color` (`+0x84`) and
`set_mode` (`+0x88`). A visual is a type-1 frame whose class `create_visual` picks by its FourCC;
an emitter record caches one (`S_emitter_record.visual`), and every particle owns a `'PRTB'` visual
(`S_particle.frame`, `structs/particle.md`), whose own slots go past the 28 of `I3D_visual_vtbl`
(`particle_tick` calls `+0x74`) and whose fields go past the frame layout up to `+0x270`
(`particle_create`, `particle_tick`, `particle_begin_phase`; §2).

```c
typedef struct I3D_lensflare {              // : I3D_object, frame type 1, tag 'LENS'
    /* +0x00 */ I3D_lensflare_vtbl *vtable;  // [H] the lens flare's table (§1l)
    /* +0x21c */ float    glow_brightness;   // [M] the engine makes the alpha of the glow from it
    /* +0x220 */ float    glow_size;         // [M] factor on the size of the glow picture
    /* +0x228 */ uint32_t test_interval;     // [H] the time between two occlusion tests
    /* +0x22c */ uint32_t last_test_time;    // [H] the time stamp of the last occlusion test
    /* +0x238 */ float    visibility;        // [H] 1.0 when the last test reached the flare, 0 when blocked
    /* +0x248 */ S_vector transmitted_color; // [H] the colour the occlusion ray let through
    /* +0x254 */ float    fade_in_rate;      // [M] glow gained per second while the flare is seen
    /* +0x258 */ float    fade_out_rate;     // [M] glow lost per second while it is blocked
    /* +0x274 */ float    max_distance;      // [M] nothing is drawn beyond this distance
} I3D_lensflare;
```

**The lens flare.** A lens flare is a `'LENS'` visual placed by the scene file
(`structs/mission.md`, chunk `0xB110`, writes six of its fields; the names of the five floats come from what
`draw` does with them). It derives from `I3D_object`: its
table repeats the object's slots up to `+0x88` and adds one, `draw` (`+0x8c`). When
`test_interval` has passed since `last_test_time`, `draw` sets `visibility` to 1.0 and
`transmitted_color` to (1, 1, 1) and casts a ray through `test_col_geo` (§8) from the viewpoint
frame `ls3df.dll` keeps at `0x101c0ca8` towards the flare (`+0x264` = 1, a positional flare) or
along the flare's direction (a directional flare), skipping the flare's parent frame (`+0x120`).
The ray's hit callback (`0x100637b0`) receives `transmitted_color` as its user pointer; when the
colour comes back with a squared length below about 1e-8, `visibility` drops to 0.

### 1l. The vtables

The tables are in the `.rdata` of `ls3df.dll`. Each class is identified by the constructor that
stores its table: `create_frame` (driver slot `+0x4c`) switches on frame types 2 to 17, and
`create_visual` (driver slot `+0x48`) on the FourCC it then writes to `+0x1d4`.

| Struct | Built by | PC table | Slots |
|---|---|---|---|
| `I3D_frame_vtbl` | the base of every frame | `0x10097958` | 20 |
| `I3D_visual_vtbl` | the base of every visual (type 1) | `0x10099030` | 28 |
| `I3D_void_interface_vtbl` | the second table of every visual, at `+0x140` | 12 tables | 4 |
| `I3D_light_vtbl` | `create_frame` type 2 | `0x10097c28` | 27 |
| `I3D_camera_vtbl` | `create_frame` type 3 | `0x10097690` | 27 |
| `I3D_sound_vtbl` | `create_frame` type 4 | `0x10098e10` | 37 |
| `I3D_sector_vtbl` | `create_frame` type 5 | `0x10098a28` | 28 |
| `I3D_dummy_vtbl` | `create_frame` type 6 | `0x100978c0` | 21 |
| `I3D_target_vtbl` | `create_frame` type 7 | `0x10098ef0` | 23 |
| `I3D_user_vtbl` | `create_frame` type 8 | `0x10098f90` | 20 |
| `I3D_model_vtbl` | `create_frame` type 9 | `0x10098100` | 46 |
| `I3D_joint_vtbl` | `create_frame` type 10 | `0x10097a48` | 20 |
| `I3D_volume_vtbl` | `create_frame` type 11 | `0x100990f0` | 21 |
| `I3D_occluder_vtbl` | `create_frame` type 12 | `0x100983b8` | 21 |
| `I3D_scene_vtbl` | `create_frame` type 13 | `0x10098898` | 67 |
| `I3D_area_vtbl` | `create_frame` type 14 | `0x10097420` | 26 |
| `I3D_shadow_vtbl` | `create_frame` type 15 | `0x10098ae0` | 29 |
| `I3D_landscape_vtbl` | `create_frame` type 16 | `0x10097b88` | 22 |
| `I3D_emitor_vtbl` | `create_frame` type 17 | `0x100984d0` | 27 |
| `I3D_object_vtbl` | `create_visual` `'OBJ_'` | `0x100982e8` | 35 |
| `I3D_lit_object_vtbl` | `create_visual` `'LMAP'` | `0x10097d10` | 46 |
| `I3D_singlemesh_vtbl` | `create_visual` `'SNGM'` | `0x10098c38` | 39 |
| `I3D_singlemorph_vtbl` | `create_visual` `'SMMR'` | `0x10098d28` | 39 |
| `I3D_morph_vtbl` | `create_visual` `'MRPH'` | `0x10098208` | 35 |
| `I3D_billboard_vtbl` | `create_visual` `'BBRD'` | `0x100974e0` | 35 |
| `I3D_lensflare_vtbl` | `create_visual` `'LENS'` | `0x10097588` | 36 |
| `I3D_projector_vtbl` | `create_visual` `'PROJ'` | `0x100987b8` | 37 |
| `I3D_mirror_vtbl` | `create_visual` `'MIRR'` | `0x10098040` | 30 |
| `I3D_visual_part_base_vtbl` | `create_visual` `'PRTB'` | `0x10098600` | 37 |
| `I3D_visual_part_element_vtbl` | `create_visual` `'PRTE'` | `0x10098558` | 37 |
| `I3D_visual_land_patch_vtbl` | `create_visual` `'LNDP'` | `0x10097ae8` | 37 |
| `I3D_mesh_object_vtbl` | driver slot 25 | `0x10097fd0` | 8 |
| `I3D_mesh_level_vtbl` | driver slot 24 | `0x10097f9c` | 11 |
| `I3D_face_group_vtbl` | driver slot 23 | `0x10097f80` | 7 |

Every struct is flattened: a derived table repeats its base slots with the base names, so a call
reads as `vtable->link_to` on any frame. Every slot is a `__stdcall` call with `this` pushed first
(the DLL mangles its members `QAG` / `QBG`), so the argument count is the slot body's `ret N`
divided by four, minus one; a slot whose body ends in a plain `ret` is `__thiscall` with no stack
argument. A field carries a developer name only when the class's slot order is the same in both
builds (§9) or a single piece of PC evidence pins the slot (a DLL body read, a self-naming string in
the DLL, the object a factory slot builds, or a `Game.exe` caller) and the argument count agrees;
a slot with no developer name takes a name for what its DLL body does, and a slot whose purpose is not
known is `slot_NN`. A slot whose DLL body matches the PS2 method's body also takes the
name when the PC drops the method's trailing argument (the trailing-argument clause): the scene's
`render`, the driver's `render` (`structs/ls3d_engine.md`) and the face group's `get_faces` (§9).
Names are written in lower case with underscores; a second
overload of one name gets `_2`.

**The land patch.** The landscape (`create_frame` type 16) builds its 256 terrain patches with the
`'LNDP'` table; its own slots initialise, tessellate, split and render one patch.

**Two visual tables no factory slot builds.** `0x10098b78` (28 slots) is `I3D_visual_shadow`: its
constructor `0x100505d0` stores the table and the tag `'SHD'` (`0x444853`), which the DLL's type-name
lookup calls `I3D_VISUAL_SHADOW`. `0x10098460` (28 slots) is the driver's particle batch: its
`add_fgroups` groups the particles by `owner_guid`; the DLL holds no name for it.

```c
typedef struct I3D_frame_vtbl {         // 20 slots, `ls3df.dll` table `0x10097958`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
} I3D_frame_vtbl;
```

```c
typedef struct I3D_visual_vtbl {        // 28 slots, `ls3df.dll` table `0x10099030`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                        // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;            // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;            // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;      // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;      // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;        // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                    // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
} I3D_visual_vtbl;
```

```c
typedef struct I3D_void_interface_vtbl { // 4 slots, `ls3df.dll` table `+0x140 of every visual`
    /* +0x00 */ I3D_void_interface_vt_num_levels *num_levels;     // [M] no stack argument after this
    /* +0x04 */ I3D_void_interface_vt_num_regions *num_regions;   // [M] no stack argument after this
    /* +0x08 */ I3D_void_interface_vt_set_weight *set_weight;     // [M] (int32_t, int32_t, float)
    /* +0x0c */ I3D_void_interface_vt_get_weight *get_weight;     // [M] (int32_t, int32_t)
} I3D_void_interface_vtbl;
```

```c
typedef struct I3D_light_vtbl {         // 27 slots, `ls3df.dll` table `0x10097c28`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_light_vt_set_light_type *set_light_type;               // [H] (int32_t)
    /* +0x54 */ I3D_light_vt_set_diffuse *set_diffuse;                     // [H] (float, float, float)
    /* +0x58 */ I3D_light_vt_set_diffuse_2 *set_diffuse_2;                 // [H] (S_vector *)
    /* +0x5c */ I3D_light_vt_set_diffuse_power *set_diffuse_power;         // [H] (float)
    /* +0x60 */ I3D_light_vt_set_mode *set_mode;                           // [H] (uint32_t)
    /* +0x64 */ I3D_light_vt_set_range *set_range;                         // [H] (float, float)
    /* +0x68 */ I3D_light_vt_set_cone *set_cone;                           // [H] (float, float)
} I3D_light_vtbl;
```

```c
typedef struct I3D_camera_vtbl {        // 27 slots, `ls3df.dll` table `0x10097690`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_camera_vt_set_fov *set_fov;                            // [H] (float)
    /* +0x54 */ I3D_camera_vt_set_near_fov *set_near_fov;                  // [H] (float)
    /* +0x58 */ I3D_camera_vt_set_range *set_range;                        // [H] (float, float)
    /* +0x5c */ I3D_camera_vt_set_near_range *set_near_range;              // [M] (float, float)
    /* +0x60 */ I3D_camera_vt_set_ortho_scale *set_ortho_scale;            // [H] (float)
    /* +0x64 */ I3D_camera_vt_set_orthogonal *set_orthogonal;              // [M] (bool)
    /* +0x68 */ I3D_camera_vt_set_aspect_ratio *set_aspect_ratio;          // [M] (float)
} I3D_camera_vtbl;
```

```c
typedef struct I3D_sound_vtbl {         // 37 slots, `ls3df.dll` table `0x10098e10`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_sound_vt_open *open;                                   // [H] 4 stack arguments after this
    /* +0x54 */ I3D_sound_vt_is_playing *is_playing;                       // [M] (bool)
    /* +0x58 */ I3D_sound_vt_set_sound_type *set_sound_type;               // [H] (E_sound_type)
    /* +0x5c */ I3D_sound_vt_set_range *set_range;                         // [M] (float, float, float, float)
    /* +0x60 */ I3D_sound_vt_set_cone *set_cone;                           // [M] (float, float)
    /* +0x64 */ I3D_sound_vt_set_out_vol *set_out_vol;                     // [M] (float)
    /* +0x68 */ I3D_sound_vt_set_volume *set_volume;                       // [M] (float)
    /* +0x6c */ I3D_sound_vt_set_loop *set_loop;                           // [M] (bool)
    /* +0x70 */ I3D_sound_vt_set_curr_time *set_curr_time;                 // [M] (uint32_t)
    /* +0x74 */ I3D_sound_vt_set_frequency *set_frequency;                 // [M] (float)
    /* +0x78 */ I3D_sound_vt_get_range *get_range;                         // [M] (float *, float *, float *, float *)
    /* +0x7c */ I3D_sound_vt_get_cone *get_cone;                           // [M] (float *, float *)
    /* +0x80 */ I3D_sound_vt_get_curr_time *get_curr_time;                 // [M] no stack argument after this
    /* +0x84 */ I3D_sound_vt_get_play_time *get_play_time;                 // [H] no stack argument after this
    /* +0x88 */ I3D_sound_vt_set_on_2 *set_on_2;                           // [M] (bool, bool)
    /* +0x8c */ I3D_sound_vt_set_velocity *set_velocity;                   // [H] 3 stack arguments after this
    /* +0x90 */ I3D_sound_vt_force_update *force_update;                   // [M] no stack argument after this
} I3D_sound_vtbl;
```

```c
typedef struct I3D_sector_vtbl {        // 28 slots, `ls3df.dll` table `0x10098a28`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_sector_vt_add_light *add_light;                        // [H] (I3D_light *)
    /* +0x54 */ I3D_sector_vt_delete_light *delete_light;                  // [H] (I3D_light *)
    /* +0x58 */ I3D_sector_vt_add_sound *add_sound;                        // [H] (I3D_sound *)
    /* +0x5c */ I3D_sector_vt_delete_sound *delete_sound;                  // [H] (I3D_sound *)
    /* +0x60 */ I3D_sector_vt_set_sound_data *set_sound_data;              // [H] (int32_t, uint32_t)
    /* +0x64 */ I3D_sector_vt_get_sound_data *get_sound_data;              // [H] (int32_t)
    /* +0x68 */ I3D_sector_vt_check_point *check_point;                    // [H] (S_vector *)
    /* +0x6c */ I3D_sector_vt_set_group_bits *set_group_bits;              // [H] (uint32_t)
} I3D_sector_vtbl;
```

```c
typedef struct I3D_dummy_vtbl {         // 21 slots, `ls3df.dll` table `0x100978c0`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_dummy_vt_normalize *normalize;                         // [M] (uint32_t)
} I3D_dummy_vtbl;
```

```c
typedef struct I3D_target_vtbl {        // 23 slots, `ls3df.dll` table `0x10098ef0`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_target_vt_add_to_target *add_to_target;                // [M] (I3D_frame *)
    /* +0x54 */ I3D_target_vt_delete_from_target *delete_from_target;      // [M] (I3D_frame *)
    /* +0x58 */ I3D_target_vt_set_target_flags *set_target_flags;          // [M] (uint32_t)
} I3D_target_vtbl;
```

```c
typedef struct I3D_user_vtbl {          // 20 slots, `ls3df.dll` table `0x10098f90`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
} I3D_user_vtbl;
```

```c
typedef struct I3D_model_vtbl {         // 46 slots, `ls3df.dll` table `0x10098100`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_model_vt_open *open;                                   // [H] (char *, uint32_t, I3D_open_notify_cb *, void *)
    /* +0x54 */ I3D_model_vt_close *close;                                 // [M] no stack argument after this
    /* +0x58 */ I3D_model_vt_add_frame *add_frame;                         // [M] (I3D_frame *)
    /* +0x5c */ I3D_model_vt_delete_frame *delete_frame;                   // [M] (I3D_frame *)
    /* +0x60 */ I3D_model_vt_set_animation *set_animation;                 // [H] (void *, uint32_t, float, int32_t)
    /* +0x64 */ I3D_model_vt_get_animation_set *get_animation_set;         // [M] (uint32_t)
    /* +0x68 */ I3D_model_vt_stop_animation *stop_animation;               // [M] (uint32_t)
    /* +0x6c */ I3D_model_vt_start_animation *start_animation;             // [M] (uint32_t)
    /* +0x70 */ I3D_model_vt_set_anim_blend *set_anim_blend;               // [M] (uint32_t, float)
    /* +0x74 */ I3D_model_vt_get_anim_blend *get_anim_blend;               // [M] (uint32_t)
    /* +0x78 */ I3D_model_vt_set_anim_time *set_anim_time;                 // [M] (uint32_t, int32_t)
    /* +0x7c */ I3D_model_vt_get_anim_time *get_anim_time;                 // [M] (uint32_t)
    /* +0x80 */ I3D_model_vt_set_anim_options *set_anim_options;           // [M] (uint32_t, int32_t)
    /* +0x84 */ I3D_model_vt_get_anim_options *get_anim_options;           // [M] (uint32_t)
    /* +0x88 */ I3D_model_vt_anim_is_on *anim_is_on;                       // [M] (uint32_t)
    /* +0x8c */ I3D_model_vt_tick *tick_2;                                 // [M] (int32_t)
    /* +0x90 */ I3D_model_vt_set_pose *set_pose;                           // [H] (void *)
    /* +0x94 */ I3D_model_vt_set_pose_2 *set_pose_2;                       // [H] (char *, I3D_pose *): the bone by its name
    /* +0x98 */ I3D_model_vt_set_pose_3 *set_pose_3;                       // [H] (I3D_frame *, void *)
    /* +0x9c */ I3D_model_vt_set_pose_blend *set_pose_blend;               // [M] (float, void *)
    /* +0xa0 */ I3D_model_vt_set_pose_blend_2 *set_pose_blend_2;           // [M] (float)
    /* +0xa4 */ I3D_model_vt_get_pose_blend *get_pose_blend;               // [M] no stack argument after this
    /* +0xa8 */ I3D_model_vt_reset_all_poses *reset_all_poses;             // [M] no stack argument after this
    /* +0xac */ I3D_model_vt_num_interpolators *num_interpolators;         // [M] no stack argument after this
    /* +0xb0 */ I3D_model_vt_get_interpolators *get_interpolators;         // [M] returns I3D_interpolator ** (§1p)
    /* +0xb4 */ I3D_model_vt_duplicate_hierarchy *duplicate_hierarchy;     // [M] (void *)
} I3D_model_vtbl;
```

```c
typedef struct I3D_joint_vtbl {         // 20 slots, `ls3df.dll` table `0x10097a48`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
} I3D_joint_vtbl;
```

```c
typedef struct I3D_volume_vtbl {        // 21 slots, `ls3df.dll` table `0x100990f0`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_volume_vt_get_volume_type *get_volume_type;            // [M] no stack argument after this
} I3D_volume_vtbl;
```

```c
typedef struct I3D_occluder_vtbl {      // 21 slots, `ls3df.dll` table `0x100983b8`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_occluder_vt_build *build;                              // [M] (S_vector *, uint32_t, void *, uint32_t, uint32_t)
} I3D_occluder_vtbl;
```

```c
typedef struct I3D_scene_vtbl {         // 67 slots, `ls3df.dll` table `0x10098898`
    /* +0x00 */ I3D_frame_vt_release *release;                                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;                         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;                           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;                   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                                       // [H] no stack argument after this
    /* +0x50 */ I3D_scene_vt_set_callback_2 *set_callback_2;                               // [H] (void *, uint32_t)
    /* +0x54 */ I3D_scene_vt_render *render;                                               // [H] renders the scene through the driver's render (+0x1c; `ret 0x4`)
    /* +0x58 */ I3D_scene_vt_find_frame *find_frame;                                       // [H] (char *, uint32_t) -> I3D_frame *
    /* +0x5c */ I3D_scene_vt_add_frame *add_frame;                                         // [H] (I3D_frame *)
    /* +0x60 */ I3D_scene_vt_delete_frame *delete_frame;                                   // [H] (I3D_frame *)
    /* +0x64 */ I3D_scene_vt_set_global_color *set_global_color;                           // [H] (S_vector *)
    /* +0x68 */ I3D_scene_vt_get_lightness *get_lightness;                                 // [H] (S_vector *, I3D_sector *, int32_t, I3D_frame *) -> float
    /* +0x6c */ I3D_scene_vt_set_active_camera *set_active_camera;                         // [H] (I3D_camera *)
    /* +0x70 */ I3D_scene_vt_unmap_screen_point *unmap_screen_point;                       // [H] (int32_t, int32_t, S_vector *, S_vector *)
    /* +0x74 */ I3D_scene_vt_transform_points *transform_points;                           // [H] (S_vector *, S_vector4 *, uint32_t)
    /* +0x78 */ I3D_scene_vt_test_visibility *test_visibility;                             // [H] (I3D_frame *, I3D_camera *)
    /* +0x7c */ I3D_scene_vt_set_animation *set_animation;                                 // [H] (I3D_animation_set *, uint32_t, float, int32_t)
    /* +0x80 */ I3D_scene_vt_get_animation_set *get_animation_set;                         // [H] (uint32_t)
    /* +0x84 */ I3D_scene_vt_stop_animation *stop_animation;                               // [H] (uint32_t)
    /* +0x88 */ I3D_scene_vt_set_anim_blend *set_anim_blend;                               // [H] (uint32_t, float)
    /* +0x8c */ I3D_scene_vt_get_anim_blend *get_anim_blend;                               // [H] (uint32_t)
    /* +0x90 */ I3D_scene_vt_set_anim_time *set_anim_time;                                 // [H] (uint32_t, int32_t)
    /* +0x94 */ I3D_scene_vt_get_anim_time *get_anim_time;                                 // [H] (uint32_t)
    /* +0x98 */ I3D_scene_vt_anim_is_on *anim_is_on;                                       // [H] (uint32_t)
    /* +0x9c */ I3D_scene_vt_num_interpolators *num_interpolators;                         // [H] no stack argument after this
    /* +0xa0 */ I3D_scene_vt_get_interpolators *get_interpolators;                         // [H] no stack argument after this
    /* +0xa4 */ I3D_scene_vt_add_tick_frame *add_tick_frame;                               // [H] (I3D_frame *)
    /* +0xa8 */ I3D_scene_vt_delete_tick_frame *delete_tick_frame;                         // [H] (I3D_frame *)
    /* +0xac */ I3D_scene_vt_create_sector *create_sector;                                 // [H] no stack argument after this
    /* +0xb0 */ I3D_scene_vt_get_sector *get_sector;                                       // [H] (S_vector *, I3D_sector **, int32_t)
    /* +0xb4 */ I3D_scene_vt_get_sector_2 *get_sector_2;                                   // [H] (S_vector *, I3D_sector *)
    /* +0xb8 */ I3D_scene_vt_set_backdrop_range *set_backdrop_range;                       // [H] (float, float)
    /* +0xbc */ I3D_scene_vt_set_frame_sector_pos *set_frame_sector_pos;                   // [H] (I3D_frame *, S_vector *)
    /* +0xc0 */ I3D_scene_vt_open *open;                                                   // [H] (char *, uint32_t, void *, void *)
    /* +0xc4 */ I3D_scene_vt_close *close;                                                 // [H] no stack argument after this
    /* +0xc8 */ I3D_scene_vt_test_col_geo1 *test_col_geo1;                                 // [H] a line test, 9 stack arguments (`ret 0x28`; §8)
    /* +0xcc */ I3D_scene_vt_test_col_geo *test_col_geo;                                   // [H] a line test, 10 stack arguments (`ret 0x2c`; §8)
    /* +0xd0 */ I3D_scene_vt_test_col_hierarchy *test_col_hierarchy;                       // [H] (S_vector *, S_vector *, I3D_frame *, void *, uint32_t, int32_t, int32_t, int32_t); `ret 0x24`
    /* +0xd4 */ I3D_scene_vt_test_col_sphere *test_col_sphere;                             // [H] (S_vector *, S_vector *, float, uint32_t, S_vector *, I3D_frame *, void *)
    /* +0xd8 */ I3D_scene_vt_test_col_sphere_hierarchy *test_col_sphere_hierarchy;         // [H] (S_vector *, S_vector *, float, I3D_frame *, uint32_t, S_vector *, I3D_frame *, void *)
    /* +0xdc */ I3D_scene_vt_test_col_sphere_visual *test_col_sphere_visual;               // [H] (S_vector *, S_vector *, float, I3D_visual *, uint32_t, S_vector *)
    /* +0xe0 */ I3D_scene_vt_sphere_to_sphere_d *sphere_to_sphere_d;                       // [H] (float, S_vector *, S_vector *, float, S_vector *, S_vector *)
    /* +0xe4 */ I3D_scene_vt_set_space *set_space;                                         // [H] (bool)
    /* +0xe8 */ I3D_scene_vt_set_weather_system_param *set_weather_system_param;           // [H] (E_weather_param, int32_t)
    /* +0xec */ I3D_scene_vt_get_weather_system_param *get_weather_system_param;           // [H] (E_weather_param)
    /* +0xf0 */ I3D_scene_vt_weather_system_reset *weather_system_reset;                   // [H] no stack argument after this
    /* +0xf4 */ I3D_scene_vt_weather_system_add_dummy *weather_system_add_dummy;           // [H] (I3D_dummy *)
    /* +0xf8 */ I3D_scene_vt_weather_system_del_dummy *weather_system_del_dummy;           // [H] (I3D_dummy *)
    /* +0xfc */ I3D_scene_vt_weather_system_get_dummy_cnt *weather_system_get_dummy_cnt;   // [H] no stack argument after this
    /* +0x100 */ I3D_scene_vt_weather_system_get_dummies *weather_system_get_dummies;      // [H] no stack argument after this
    /* +0x104 */ I3D_scene_vt_set_viewport *set_viewport;                                  // [H] (uint32_t, uint32_t, uint32_t, uint32_t)
    /* +0x108 */ I3D_scene_vt_slot_66 *slot_66;                                            // [U] 2 stack arguments after this (`ret 0xc`)
} I3D_scene_vtbl;
```

```c
typedef struct I3D_area_vtbl {          // 26 slots, `ls3df.dll` table `0x10097420`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_area_vt_build *build;                                  // [M] (S_vector *, uint32_t, void *, uint32_t, uint32_t)
    /* +0x54 */ I3D_area_vt_add_sound *add_sound;                          // [M] (void *)
    /* +0x58 */ I3D_area_vt_delete_sound *delete_sound;                    // [M] (void *)
    /* +0x5c */ I3D_area_vt_check_point *check_point;                      // [M] (S_vector *)
    /* +0x60 */ I3D_area_vt_set_switch_fade_time *set_switch_fade_time;    // [M] (uint32_t)
    /* +0x64 */ I3D_area_vt_get_switch_fade_time *get_switch_fade_time;    // [M] no stack argument after this
} I3D_area_vtbl;
```

```c
typedef struct I3D_shadow_vtbl {        // 29 slots, `ls3df.dll` table `0x10098ae0`
    /* +0x00 */ I3D_frame_vt_release *release;                                      // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                          // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;                  // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                                      // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                          // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                            // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                                        // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                            // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                            // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                                        // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                                    // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                                      // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                                  // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                              // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;                    // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                                  // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;            // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                                    // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                                // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                                // [H] no stack argument after this
    /* +0x50 */ I3D_shadow_vt_open *open;                                           // [H] 4 stack arguments after this
    /* +0x54 */ I3D_shadow_vt_close *close;                                         // [M] no stack argument after this
    /* +0x58 */ I3D_shadow_vt_set_texture_size *set_texture_size;                   // [M] (int32_t, int32_t)
    /* +0x5c */ I3D_shadow_vt_set_range *set_range;                                 // [M] (float)
    /* +0x60 */ I3D_shadow_vt_set_max_texture_distance *set_max_texture_distance;   // [M] (float)
    /* +0x64 */ I3D_shadow_vt_set_shadow_lock *set_shadow_lock;                     // [M] (int32_t)
    /* +0x68 */ I3D_shadow_vt_set_reverse_factor *set_reverse_factor;               // [M] (float)
    /* +0x6c */ I3D_shadow_vt_set_color *set_color;                                 // [M] (S_vector *)
    /* +0x70 */ I3D_shadow_vt_set_orthogonal *set_orthogonal;                       // [M] (bool)
} I3D_shadow_vtbl;
```

```c
typedef struct I3D_landscape_vtbl {     // 22 slots, `ls3df.dll` table `0x10097b88`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_landscape_vt_init *init;                               // [H] 2 stack arguments after this
    /* +0x54 */ I3D_landscape_vt_get_height *get_height;                   // [H] 2 stack arguments after this
} I3D_landscape_vtbl;
```

```c
typedef struct I3D_object_vtbl {        // 35 slots, `ls3df.dll` table `0x100982e8`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                        // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;            // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;            // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;      // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;      // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;        // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                    // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_object_vt_set_mesh *set_mesh;                          // [H] binds a mesh object to the frame (mesh, 0)
    /* +0x74 */ I3D_object_vt_detach_mesh *detach_mesh;                    // [H] no stack argument after this
    /* +0x78 */ I3D_object_vt_update_vertices *update_vertices;            // [H] (int32_t)
    /* +0x7c */ I3D_object_vt_update_vertices_2 *update_vertices_2;        // [H] no stack argument after this
    /* +0x80 */ I3D_object_vt_set_lightness *set_lightness;                // [H] (float)
    /* +0x84 */ I3D_object_vt_set_transparency *set_transparency;          // [H] (float)
    /* +0x88 */ I3D_object_vt_invalidate_lighting *invalidate_lighting;    // [H] no stack argument after this
} I3D_object_vtbl;
```

```c
typedef struct I3D_lit_object_vtbl {    // 46 slots, `ls3df.dll` table `0x10097d10`
    /* +0x00 */ I3D_frame_vt_release *release;                                            // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                                // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;                        // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                                            // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                                // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                                  // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                                              // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                                  // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                                  // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                                              // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                                          // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                                            // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                                        // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                                    // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;                          // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                                        // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;                  // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                                          // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                                      // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                                      // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                                       // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;                           // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;                           // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;                     // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;                     // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;                       // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                                   // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                               // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_object_vt_set_mesh *set_mesh;                                         // [H] binds a mesh object to the frame (mesh, 0)
    /* +0x74 */ I3D_object_vt_detach_mesh *detach_mesh;                                   // [H] no stack argument after this
    /* +0x78 */ I3D_object_vt_update_vertices *update_vertices;                           // [H] (int32_t)
    /* +0x7c */ I3D_object_vt_update_vertices_2 *update_vertices_2;                       // [H] no stack argument after this
    /* +0x80 */ I3D_object_vt_set_lightness *set_lightness;                               // [H] (float)
    /* +0x84 */ I3D_object_vt_set_transparency *set_transparency;                         // [H] (float)
    /* +0x88 */ I3D_object_vt_invalidate_lighting *invalidate_lighting;                   // [H] no stack argument after this
    /* +0x8c */ I3D_lit_object_vt_construct *construct;                                   // [H] (I3D_scene *, S_vector *, float, uint32_t, void *, void *)
    /* +0x90 */ I3D_lit_object_vt_destruct *destruct;                                     // [M] (uint32_t)
    /* +0x94 */ I3D_lit_object_vt_load *load;                                             // [H] (int32_t)
    /* +0x98 */ I3D_lit_object_vt_save *save;                                             // [M] (int32_t)
    /* +0x9c */ I3D_lit_object_vt_set_mode *set_mode;                                     // [M] (uint32_t)
    /* +0xa0 */ I3D_lit_object_vt_set_active_level *set_active_level;                     // [H] (int32_t)
    /* +0xa4 */ I3D_lit_object_vt_get_total_lm_memory *get_total_lm_memory;               // [M] no stack argument after this
    /* +0xa8 */ I3D_lit_object_vt_get_num_rect_infos *get_num_rect_infos;                 // [M] (int32_t, int32_t)
    /* +0xac */ I3D_lit_object_vt_get_rect_infos *get_rect_infos;                         // [M] (int32_t, int32_t)
    /* +0xb0 */ I3D_lit_object_vt_update_lm_from_rect_infos *update_lm_from_rect_infos;   // [M] (int32_t, int32_t)
    /* +0xb4 */ I3D_lit_object_vt_get_rect_info_flags *get_rect_info_flags;               // [M] (int32_t, int32_t, int32_t)
} I3D_lit_object_vtbl;
```

```c
typedef struct I3D_singlemesh_vtbl {    // 39 slots, `ls3df.dll` table `0x10098c38`
    /* +0x00 */ I3D_frame_vt_release *release;                                      // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                          // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;                  // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                                      // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                          // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                            // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                                        // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                            // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                            // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                                        // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                                    // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                                      // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                                  // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                              // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;                    // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                                  // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;            // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                                    // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                                // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                                // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                                 // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;                     // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;                     // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;               // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;               // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;                 // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                             // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                         // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_object_vt_set_mesh *set_mesh;                                   // [H] binds a mesh object to the frame (mesh, 0)
    /* +0x74 */ I3D_object_vt_detach_mesh *detach_mesh;                             // [H] no stack argument after this
    /* +0x78 */ I3D_object_vt_update_vertices *update_vertices;                     // [H] (int32_t)
    /* +0x7c */ I3D_object_vt_update_vertices_2 *update_vertices_2;                 // [H] no stack argument after this
    /* +0x80 */ I3D_object_vt_set_lightness *set_lightness;                         // [H] (float)
    /* +0x84 */ I3D_object_vt_set_transparency *set_transparency;                   // [H] (float)
    /* +0x88 */ I3D_object_vt_invalidate_lighting *invalidate_lighting;             // [H] no stack argument after this
    /* +0x8c */ I3D_singlemesh_vt_get_joint_bbox *get_joint_bbox;                   // [H] (int32_t)
    /* +0x90 */ I3D_singlemesh_vt_get_vertex_pos *get_vertex_pos;                   // [H] (int32_t)
    /* +0x94 */ I3D_singlemesh_vt_get_vertex_joint *get_vertex_joint;               // [H] (int32_t, int32_t)
    /* +0x98 */ I3D_singlemesh_vt_transform_lod_vertices *transform_lod_vertices;   // [H] no stack argument after this
} I3D_singlemesh_vtbl;
```

```c
typedef struct I3D_singlemorph_vtbl {   // 39 slots, `ls3df.dll` table `0x10098d28`
    /* +0x00 */ I3D_frame_vt_release *release;                                      // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                          // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;                  // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                                      // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                          // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                            // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                                        // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                            // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                            // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                                        // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                                    // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                                      // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                                  // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                              // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;                    // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                                  // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;            // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                                    // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                                // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                                // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                                 // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;                     // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;                     // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;               // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;               // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;                 // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                             // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                         // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_object_vt_set_mesh *set_mesh;                                   // [H] binds a mesh object to the frame (mesh, 0)
    /* +0x74 */ I3D_object_vt_detach_mesh *detach_mesh;                             // [H] no stack argument after this
    /* +0x78 */ I3D_object_vt_update_vertices *update_vertices;                     // [H] (int32_t)
    /* +0x7c */ I3D_object_vt_update_vertices_2 *update_vertices_2;                 // [H] no stack argument after this
    /* +0x80 */ I3D_object_vt_set_lightness *set_lightness;                         // [H] (float)
    /* +0x84 */ I3D_object_vt_set_transparency *set_transparency;                   // [H] (float)
    /* +0x88 */ I3D_object_vt_invalidate_lighting *invalidate_lighting;             // [H] no stack argument after this
    /* +0x8c */ I3D_singlemesh_vt_get_joint_bbox *get_joint_bbox;                   // [H] (int32_t)
    /* +0x90 */ I3D_singlemesh_vt_get_vertex_pos *get_vertex_pos;                   // [H] (int32_t)
    /* +0x94 */ I3D_singlemesh_vt_get_vertex_joint *get_vertex_joint;               // [H] (int32_t, int32_t)
    /* +0x98 */ I3D_singlemesh_vt_transform_lod_vertices *transform_lod_vertices;   // [H] no stack argument after this
} I3D_singlemorph_vtbl;
```

```c
typedef struct I3D_morph_vtbl {         // 35 slots, `ls3df.dll` table `0x10098208`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                        // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;            // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;            // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;      // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;      // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;        // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                    // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_object_vt_set_mesh *set_mesh;                          // [H] binds a mesh object to the frame (mesh, 0)
    /* +0x74 */ I3D_object_vt_detach_mesh *detach_mesh;                    // [H] no stack argument after this
    /* +0x78 */ I3D_object_vt_update_vertices *update_vertices;            // [H] (int32_t)
    /* +0x7c */ I3D_object_vt_update_vertices_2 *update_vertices_2;        // [H] no stack argument after this
    /* +0x80 */ I3D_object_vt_set_lightness *set_lightness;                // [H] (float)
    /* +0x84 */ I3D_object_vt_set_transparency *set_transparency;          // [H] (float)
    /* +0x88 */ I3D_object_vt_invalidate_lighting *invalidate_lighting;    // [H] no stack argument after this
} I3D_morph_vtbl;
```

```c
typedef struct I3D_billboard_vtbl {     // 35 slots, `ls3df.dll` table `0x100974e0`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                        // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;            // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;            // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;      // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;      // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;        // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                    // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_object_vt_set_mesh *set_mesh;                          // [H] binds a mesh object to the frame (mesh, 0)
    /* +0x74 */ I3D_object_vt_detach_mesh *detach_mesh;                    // [H] no stack argument after this
    /* +0x78 */ I3D_object_vt_update_vertices *update_vertices;            // [H] (int32_t)
    /* +0x7c */ I3D_object_vt_update_vertices_2 *update_vertices_2;        // [H] no stack argument after this
    /* +0x80 */ I3D_object_vt_set_lightness *set_lightness;                // [H] (float)
    /* +0x84 */ I3D_object_vt_set_transparency *set_transparency;          // [H] (float)
    /* +0x88 */ I3D_object_vt_invalidate_lighting *invalidate_lighting;    // [H] no stack argument after this
} I3D_billboard_vtbl;
```

```c
typedef struct I3D_lensflare_vtbl {     // 36 slots, `ls3df.dll` table `0x10097588`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                        // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;            // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;            // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;      // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;      // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;        // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                    // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_object_vt_set_mesh *set_mesh;                          // [H] binds a mesh object to the frame (mesh, 0)
    /* +0x74 */ I3D_object_vt_detach_mesh *detach_mesh;                    // [H] no stack argument after this
    /* +0x78 */ I3D_object_vt_update_vertices *update_vertices;            // [H] (int32_t)
    /* +0x7c */ I3D_object_vt_update_vertices_2 *update_vertices_2;        // [H] no stack argument after this
    /* +0x80 */ I3D_object_vt_set_lightness *set_lightness;                // [H] (float)
    /* +0x84 */ I3D_object_vt_set_transparency *set_transparency;          // [H] (float)
    /* +0x88 */ I3D_object_vt_invalidate_lighting *invalidate_lighting;    // [H] no stack argument after this
    /* +0x8c */ I3D_lensflare_vt_draw *draw;                               // [H] (bool); the occlusion test and the glow (§1k)
} I3D_lensflare_vtbl;
```

```c
typedef struct I3D_projector_vtbl {     // 37 slots, `ls3df.dll` table `0x100987b8`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                        // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;            // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;            // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;      // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;      // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;        // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                    // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_projector_vt_set_texture *set_texture;                 // [M] (void *)
    /* +0x74 */ I3D_projector_vt_set_material *set_material;               // [M] (void *)
    /* +0x78 */ I3D_projector_vt_set_orthogonal *set_orthogonal;           // [M] (bool)
    /* +0x7c */ I3D_projector_vt_set_alpha *set_alpha;                     // [M] (float)
    /* +0x80 */ I3D_projector_vt_set_reverse_factor *set_reverse_factor;   // [M] (float)
    /* +0x84 */ I3D_projector_vt_set_color *set_color;                     // [M] (S_vector *)
    /* +0x88 */ I3D_projector_vt_set_mode *set_mode;                       // [M] (int32_t)
    /* +0x8c */ I3D_projector_vt_set_projector_lock *set_projector_lock;   // [M] (int32_t)
    /* +0x90 */ I3D_projector_vt_make_projection *make_projection;         // [M] (uint32_t, I3D_frame *)
} I3D_projector_vtbl;
```

```c
typedef struct I3D_mirror_vtbl {        // 30 slots, `ls3df.dll` table `0x10098040`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                        // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;            // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;            // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;      // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;      // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;        // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                    // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_mirror_vt_set_view_box *set_view_box;                  // [H] (I3D_bbox *, S_matrix *)
    /* +0x74 */ I3D_mirror_vt_set_color *set_color;                        // [H] (S_vector *)
} I3D_mirror_vtbl;
```

```c
typedef struct I3D_emitor_vtbl {        // 27 slots, `ls3df.dll` table `0x100984d0`
    /* +0x00 */ I3D_frame_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                 // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;         // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                             // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                 // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                   // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                               // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                   // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                   // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                               // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                           // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                             // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                         // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                     // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;           // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                         // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                           // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                       // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                       // [H] no stack argument after this
    /* +0x50 */ I3D_emitor_vt_set_texture *set_texture;                    // [H] (ITexture *)
    /* +0x54 */ I3D_emitor_vt_set_param *set_param;                        // [H] (void *, uint32_t)
    /* +0x58 */ I3D_emitor_vt_get_param *get_param;                        // [H] (void *)
    /* +0x5c */ I3D_emitor_vt_reset *reset;                                // [H] no stack argument after this
    /* +0x60 */ I3D_emitor_vt_kill_elements *kill_elements;                // [H] no stack argument after this
    /* +0x64 */ I3D_emitor_vt_tick_elements *tick_elements;                // [H] 1 stack argument after this
    /* +0x68 */ I3D_emitor_vt_set_elements_on *set_elements_on;            // [H] 1 stack argument after this
} I3D_emitor_vtbl;
```

```c
typedef struct I3D_visual_part_base_vtbl { // 37 slots, `ls3df.dll` table `0x10098600`
    /* +0x00 */ I3D_frame_vt_release *release;                                      // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                          // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;                  // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                                      // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                          // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                            // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                                        // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                            // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                            // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                                        // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                                    // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                                      // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                                  // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                              // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;                    // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                                  // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;            // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                                    // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                                // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                                // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                                 // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;                     // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;                     // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;               // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;               // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;                 // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                             // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                         // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_visual_part_base_vt_set_mesh *set_mesh;                         // [H] (I3D_mesh_object *, bool)
    /* +0x74 */ I3D_visual_part_base_vt_detach_mesh *detach_mesh;                   // [H] no stack argument after this
    /* +0x78 */ I3D_visual_part_base_vt_update_vertices *update_vertices;           // [H] (int32_t)
    /* +0x7c */ I3D_visual_part_base_vt_update_vertices_2 *update_vertices_2;       // [H] no stack argument after this
    /* +0x80 */ I3D_visual_part_base_vt_set_lightness *set_lightness;               // [H] (float)
    /* +0x84 */ I3D_visual_part_base_vt_set_transparency *set_transparency;         // [H] (float)
    /* +0x88 */ I3D_visual_part_base_vt_invalidate_lighting *invalidate_lighting;   // [H] no stack argument after this
    /* +0x8c */ I3D_visual_part_base_vt_set_sector *set_sector;                     // [H] 1 stack argument after this
    /* +0x90 */ I3D_visual_part_base_vt_get_sector *get_sector;                     // [H] no stack argument after this
} I3D_visual_part_base_vtbl;
```

```c
typedef struct I3D_visual_part_element_vtbl { // 37 slots, `ls3df.dll` table `0x10098558`
    /* +0x00 */ I3D_frame_vt_release *release;                                      // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                          // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;                  // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                                      // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                          // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                            // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                                        // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                            // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                            // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                                        // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                                    // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                                      // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                                  // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                              // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;                    // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                                  // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;            // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                                    // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                                // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                                // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                                 // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;                     // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;                     // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;               // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;               // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;                 // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                             // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                         // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_visual_part_base_vt_set_mesh *set_mesh;                         // [H] (I3D_mesh_object *, bool)
    /* +0x74 */ I3D_visual_part_base_vt_detach_mesh *detach_mesh;                   // [H] no stack argument after this
    /* +0x78 */ I3D_visual_part_base_vt_update_vertices *update_vertices;           // [H] (int32_t)
    /* +0x7c */ I3D_visual_part_base_vt_update_vertices_2 *update_vertices_2;       // [H] no stack argument after this
    /* +0x80 */ I3D_visual_part_base_vt_set_lightness *set_lightness;               // [H] (float)
    /* +0x84 */ I3D_visual_part_base_vt_set_transparency *set_transparency;         // [H] (float)
    /* +0x88 */ I3D_visual_part_base_vt_invalidate_lighting *invalidate_lighting;   // [H] no stack argument after this
    /* +0x8c */ I3D_visual_part_base_vt_set_sector *set_sector;                     // [H] 1 stack argument after this
    /* +0x90 */ I3D_visual_part_base_vt_get_sector *get_sector;                     // [H] no stack argument after this
} I3D_visual_part_element_vtbl;
```

```c
typedef struct I3D_visual_land_patch_vtbl { // 37 slots, `ls3df.dll` table `0x10097ae8`
    /* +0x00 */ I3D_frame_vt_release *release;                                                 // [H] no stack argument after this
    /* +0x04 */ I3D_frame_vt_set_world_pos *set_world_pos;                                     // [H] (S_vector *)
    /* +0x08 */ I3D_frame_vt_set_world_pos_dir *set_world_pos_dir;                             // [H] (S_vector *, S_vector *, float)
    /* +0x0c */ I3D_frame_vt_set_dir *set_dir;                                                 // [H] (S_vector *, float)
    /* +0x10 */ I3D_frame_vt_set_world_dir *set_world_dir;                                     // [H] (S_vector *, float)
    /* +0x14 */ I3D_frame_vt_tick *tick;                                                       // [H] (int32_t)
    /* +0x18 */ I3D_frame_vt_update *update;                                                   // [H] no stack argument after this
    /* +0x1c */ I3D_frame_vt_set_callback *set_callback;                                       // [H] (void *, uint32_t)
    /* +0x20 */ I3D_frame_vt_set_property *set_property;                                       // [H] (char *)
    /* +0x24 */ I3D_frame_vt_set_on *set_on;                                                   // [H] (bool)
    /* +0x28 */ I3D_frame_vt_set_name *set_name;                                               // [H] (char *)
    /* +0x2c */ I3D_frame_vt_link_to *link_to;                                                 // [H] (I3D_frame *, uint32_t)
    /* +0x30 */ I3D_frame_vt_get_child *get_child;                                             // [H] (int32_t)
    /* +0x34 */ I3D_frame_vt_enum_frames *enum_frames;                                         // [H] (void *, uint32_t, uint32_t, char *)
    /* +0x38 */ I3D_frame_vt_find_child_frame *find_child_frame;                               // [H] (char *, uint32_t)
    /* +0x3c */ I3D_frame_vt_duplicate *duplicate;                                             // [H] (I3D_frame *)
    /* +0x40 */ I3D_frame_vt_scalar_deleting_dtor *scalar_deleting_dtor;                       // [H] (uint8_t)
    /* +0x44 */ I3D_frame_vt_update_v *update_v;                                               // [H] no stack argument after this
    /* +0x48 */ I3D_frame_vt_save_image *save_image;                                           // [M] no stack argument after this
    /* +0x4c */ I3D_frame_vt_load_image *load_image;                                           // [H] no stack argument after this
    /* +0x50 */ I3D_visual_vt_set_space *set_space;                                            // [H] (bool)
    /* +0x54 */ I3D_visual_vt_set_shadow_mode *set_shadow_mode;                                // [H] (int32_t)
    /* +0x58 */ I3D_visual_vt_get_shadow_mode *get_shadow_mode;                                // [H] no stack argument after this
    /* +0x5c */ I3D_visual_vt_set_projector_mode *set_projector_mode;                          // [H] (int32_t)
    /* +0x60 */ I3D_visual_vt_get_projector_mode *get_projector_mode;                          // [H] no stack argument after this
    /* +0x64 */ I3D_visual_vt_update_bound_proc *update_bound_proc;                            // [H] no stack argument after this
    /* +0x68 */ I3D_visual_vt_add_fgroups *add_fgroups;                                        // [H] __thiscall, no stack argument (`ret 0x0`)
    /* +0x6c */ I3D_visual_vt_render_fgroup *render_fgroup;                                    // [H] (RENDER_FG_HELP_STRUCT *); __thiscall (`ret 0x4`)
    /* +0x70 */ I3D_visual_land_patch_vt_init *init;                                           // [H] 4 stack arguments after this
    /* +0x74 */ I3D_visual_land_patch_vt_reset *reset;                                         // [H] no stack argument after this
    /* +0x78 */ I3D_visual_land_patch_vt_tessellate *tessellate;                               // [H] no stack argument after this
    /* +0x7c */ I3D_visual_land_patch_vt_render *render;                                       // [H] no stack argument after this
    /* +0x80 */ I3D_visual_land_patch_vt_compute_variance *compute_variance;                   // [H] no stack argument after this
    /* +0x84 */ I3D_visual_land_patch_vt_split *split;                                         // [H] no stack argument after this
    /* +0x88 */ I3D_visual_land_patch_vt_recurse_tessellate *recurse_tessellate;               // [H] 7 stack arguments after this
    /* +0x8c */ I3D_visual_land_patch_vt_recurse_render *recurse_render;                       // [H] 6 stack arguments after this
    /* +0x90 */ I3D_visual_land_patch_vt_recurse_compute_variance *recurse_compute_variance;   // [H] 9 stack arguments after this
} I3D_visual_land_patch_vtbl;
```

```c
typedef struct I3D_mesh_object_vtbl {   // 8 slots, `ls3df.dll` table `0x10097fd0`
    /* +0x00 */ I3D_mesh_object_vt_release *release;                                 // [H] no stack argument after this
    /* +0x04 */ I3D_mesh_object_vt_get_lod *get_lod;                                 // [H] (int32_t)
    /* +0x08 */ I3D_mesh_object_vt_set_lod *set_lod;                                 // [H] (I3D_mesh_level *, int32_t)
    /* +0x0c */ I3D_mesh_object_vt_duplicate *duplicate;                             // [H] copies a source mesh object into this one
    /* +0x10 */ I3D_mesh_object_vt_get_info *get_info;                               // [H] 1 stack argument after this
    /* +0x14 */ I3D_mesh_object_vt_update_bound_volume *update_bound_volume;         // [H] no stack argument after this
    /* +0x18 */ I3D_mesh_object_vt_detach_materials *detach_materials;               // [H] no stack argument after this
    /* +0x1c */ I3D_mesh_object_vt_has_same_vertex_counts *has_same_vertex_counts;   // [H] 1 stack argument after this
} I3D_mesh_object_vtbl;
```

```c
typedef struct I3D_mesh_level_vtbl {    // 11 slots, `ls3df.dll` table `0x10097f9c`
    /* +0x00 */ I3D_mesh_level_vt_release *release;                         // [H] no stack argument after this
    /* +0x04 */ I3D_mesh_level_vt_lock_vertices *lock_vertices;             // [H] (int32_t)
    /* +0x08 */ I3D_mesh_level_vt_unlock_vertices *unlock_vertices;         // [H] no stack argument after this
    /* +0x0c */ I3D_mesh_level_vt_duplicate *duplicate;                     // [H] (I3D_mesh_level *)
    /* +0x10 */ I3D_mesh_level_vt_num_faces *num_faces;                     // [H] no stack argument after this
    /* +0x14 */ I3D_mesh_level_vt_get_f_group *get_f_group;                 // [H] (int32_t)
    /* +0x18 */ I3D_mesh_level_vt_get_info *get_info;                       // [H] 1 stack argument after this
    /* +0x1c */ I3D_mesh_level_vt_add_f_group *add_f_group;                 // [H] 2 stack arguments after this
    /* +0x20 */ I3D_mesh_level_vt_set_vertex_mesh *set_vertex_mesh;         // [H] (I3D_vertex *, int32_t)
    /* +0x24 */ I3D_mesh_level_vt_create_vertex_mesh *create_vertex_mesh;   // [H] (int32_t)
    /* +0x28 */ I3D_mesh_level_vt_update_bbox *update_bbox;                 // [H] no stack argument after this
} I3D_mesh_level_vtbl;
```

```c
typedef struct I3D_face_group_vtbl {    // 7 slots, `ls3df.dll` table `0x10097f80`
    /* +0x00 */ I3D_face_group_vt_set_material *set_material;         // [H] (I3D_material *)
    /* +0x04 */ I3D_face_group_vt_set_faces *set_faces;               // [H] 2 stack arguments after this
    /* +0x08 */ I3D_face_group_vt_create_faces *create_faces;         // [H] (int32_t)
    /* +0x0c */ I3D_face_group_vt_get_faces *get_faces;               // [H] returns the group's index pointer (§1i; `ret 0x4`)
    /* +0x10 */ I3D_face_group_vt_unlock_faces *unlock_faces;         // [H] unlocks the index buffer (§1i; `ret 0x4`)
    /* +0x14 */ I3D_face_group_vt_duplicate *duplicate;               // [H] (I3D_face_group *)
    /* +0x18 */ I3D_face_group_vt_detach_material *detach_material;   // [H] no stack argument after this
} I3D_face_group_vtbl;
```

### 1m. `S_bound_volume` — a copy of the frame's bound volume

```c
typedef struct S_bound_volume {             // 0x28 bytes; I3D_frame + 0xb0 copied whole
    /* +0x00 */ S_vector min;                // [H] the frame's bound_min
    /* +0x0c */ S_vector max;                // [H] the frame's bound_max
    /* +0x18 */ S_vector center;             // [H] the frame's bound_center
    /* +0x24 */ float    radius;             // [H] the frame's bound_radius
} S_bound_volume;
```

The ten floats `+0xb0..+0xd7` of §1 as one record, for the code that copies them whole: the copy
loop of `actor_get_bound_points_2d` moves them into a stack `S_bound_volume` and then reads the box
corners from it. The same record stands in every frame at `+0xd8`, in the world.

### 1n. `I3D_COLLISION` — the hit record of the scene's line test, 0x1c bytes

```c
typedef struct I3D_COLLISION {              // 0x1c bytes; filled by the scene slot test_col_hierarchy
    /* +0x00 */ float       distance;       // [H] from the ray start to the hit point
    /* +0x04 */ S_vector    normal;         // [H] the hit triangle's normal, normalised
    /* +0x10 */ I3D_triface face;           // [H] the hit triangle's three vertex indices
    /* +0x16 */ uint16_t    pad_16;         // [U] no access; alignment
    /* +0x18 */ uint32_t    unk_18;         // [U] copied from the hit face's record
} I3D_COLLISION;
```

The caller passes a stack record to `test_col_hierarchy` (scene slot `+0xd0`) and tests the
returned frame; the DLL body (`0x10011d30`) writes all 28 bytes from the walk's best hit:
the square root of the best squared distance, the triangle normal it normalises, the three
indices of the hit triangle, and a dword of that face's record. A hit on a frame that is not
tested per triangle leaves `face` and `unk_18` 0. `Game.exe` reads `distance` and `normal` back, never
`face` or `unk_18`.

### 1o. `I3D_interpolator_vtbl` — the one slot `Game.exe` calls

```c
typedef struct I3D_interpolator_vtbl {     // ls3df.dll table; only slot 0 is called
    /* +0x00 */ I3D_interpolator_vt_clear_channel *clear_channel; // [H] (int32_t channel): clears the channel's track flags
} I3D_interpolator_vtbl;
```

### 1p. `I3D_interpolator` — one entry of a model's interpolator array, at least 0xf0 bytes

```c
typedef struct I3D_interpolator {          // ls3df.dll object; the model's get_interpolators array
    /* +0x00 */ I3D_interpolator_vtbl *vtable; // [H] ls3df.dll table (§1o)
    /* +0xec */ void *target;                  // [M] its +0x104 is compared with "base"
} I3D_interpolator;
```

`human_track_apply_key_anim` walks the array of a human's model (`num_interpolators` entries), finds
the entry whose `target` carries the name `base`, and calls its slot 0 with 0 or 1 by the
track's clip slot. Nothing else in `Game.exe` reads the array.

## 2. Field evidence

Measured by body reads of every accessor of §3 and of the script-VM cases and functions named in
the notes. The classes are written inside `ls3df.dll`; a `Game.exe` writer is named where one
exists. Direct (non-accessor) accesses are recorded where a body read found them; no `.text` census
of them was made (Open item 1).

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `ls3df.dll` | every frame virtual call loads it: `actor_reset_placement` (slots `+0x2c`, `+0x18`, `+0x24`), `actor_debustize_frame` (`+0x5c`), `actor_no_shadow_frame` (`+0x54`), `i3d_scene_set_frame_sector_pos` (`+0xbc`), `car_extended_scan_frame_tags`, `car_prepare_showroom_model`, `crash_obj_create_from_model`, `human_death_pose_align_to_ground`, `human_death_pose_push_out_of_wall`, `human_death_pose_settle_to_ground`, `human_do_box_drop`, `mission_open_bin`, `gui_menu_execute_modal`, `recorder_tick_tracks`, `bridge_set_steamboat_figures`, `camera_begin_mode`, `camera_end_mode`, `garage_destroy_car`, `opponent_do_recover`, `racing_remove_opponent_at`, `speech_channel_set_look_at_frame`, `speech_channel_speak_line`, `speech_update_look_at_targets`; `police_manager_free_temp_car`; `police_manager_game_done`; `traffic_car_ai`, `police_manager_acquire_from_pool_by_name`, `police_manager_try_dispatch_pursuit_for_target`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `police_board_release_all_group_vehicles`, `human_skip_anim_to_notify`, `traffic_car_adopt_car_with_new_driver`, `human_weapon_effect_no_magazine`, `airplane_apply_propeller_visibility`, `airplane_spin_propellers`, `game_clear_cartridges`, `game_del_frame_for_shadow`, `game_new_smoke_trail`, `game_set_frame_for_shadow`, `traffic_car_registry_set_hidden`, `vehicle_emit_wheel_skid_segment`, `ai_animitem_manager_clear`, `bridge_game_done`, `cache_base_block_activate_block`, `car_extended_game_done`, `car_extended_update`, `debris_done`, `debris_tick`, `game_tick_traffic_signals`, `mission_carry_caches_clear`, `vehicle_deactivate`, `vehicle_init_deform`, `vehicle_prepare_body_colls`, `vehicle_reset_from_frame`, `vehicle_animate_windows`, `car_set_roof_visible`, `recorder_end_sequence_and_restore_scene`, `cache_base_block_close`, `cache_base_block_reset_all_blocks`, `glass_shatter_merge_settled_shards`, `debris_prepare_object`, `folded_track_apply_rigid_pose_at_clock`, `railway_cb_enum_destroy`, `game_item_blur_tick`, `game_scratch_delete_from_car`, `traffic_car_game_done`, `vehicle_collect_coll_spheres`, `railway_add_person`, `debris_generate`, `police_board_clear_anim_items`, `player_ai`, `player_game_init`, `player_alpha_list_add_frame_tree`, `player_alpha_list_remove_frame_tree`, `player_change_model`, `player_do_action_button_on_foot`, `player_lock_controls`, `player_set_hand_scale`, `player_set_sniper_mode`, `player_start_car_break_in`, `shot_skeleton_init`, `using_object_clear_objects`, `using_object_del_object`, `program_process_command`, `i3d_model_cache_duplicate`, `particle_create`, `i3d_sound_cache_duplicate`, `particle_manager_create_particle_from_type`, `particle_manager_create_static_particle`, `particle_manager_load_static_particles`, `cache_base_block_open`, `cache_base_block_prepare_scene_cb`, `cache_base_block_deactivate_block`, `cache_base_block_walk_block_objects`, `game_item_blur_del_item`, `scene_fill_sector_bits`, `scene_accumulate_frame_bounds`, `engine_new_mission`, `game_enum_sectors_for_projector_lights`, `game_done`, `game_done_intern`, `game_init`, `game_tick`, `game_car_gun_tick`, `game_new_shoot`, `game_tick_shoot`, `game_new_grenade`, `game_add_frame_for_shadow`, `game_enum_traffic_signal_frames`, `game_free_traffic_signals`, `game_clear_frame_from_bullet_holes`, `game_load_differences`, `game_free_frame_placement_recursive`, `game_create_track_effect`, `game_create_track_effect_with_up`, `game_box_restore_info`, `game_box_place_at_dest`, `game_lightness_tick`, `game_lightness_apply_recursive`, `game_add_shoot_light`, `game_recompute_light_cache`, `game_dying_human_tick`, `opponent_game_init`, `opponent_play_death`, `door_ai`, `door_game_init`, `door_save_game_load`, `door_set_open_angle`, `airplane_game_init`, `airplane_pick_next_web_node`, `airplane_update`, `airplane_start_ground_run`, `bottle_update`, `bottle_save_game_load`, `bridge_init`, `bridge_ai`, `bridge_update`, `bridge_game_init`, `cartridge_ai_tick`, `clock_init`, `clock_game_init`, `clock_ai_tick`, `detector_create_colls`, `dog_game_init`, `dog_game_done`, `dog_spawn_severed_head`, `dog_death`, `dog_ai`, `dog_update`, `dog_place_bloody_paw_print`, `drop_in_weapon_on_act_state_changed`, `drop_in_weapon_game_done`, `dropout_init`, `dropout_game_done`, `grenade_ai_tick`, `grenade_game_done`, `spike_strip_game_done`, `spike_strip_deactivate`, `spike_strip_activate`, `bendable_plant_game_init`, `bendable_plant_game_done`, `bendable_plant_ai`, `pumper_game_init`, `pumper_game_done`, `pumper_ai`, `pumper_update`, `pumper_start_refuel`, `pumper_notify_callback`, `pumper_start_pump_fuel`, `pumper_init_sound`, `pumper_panic`, `pumper_save_game_load`, `seagull_flock_game_done`, `seagull_flock_on_collision`, `seagull_flock_ai`, `smoke_trail_update`, `smoke_trail_game_done`, `seagull_flock_game_init`, `railway_switch_game_init`, `railway_switch_ai`, `railway_switch_update`, `railway_switch_save_game_load`, `wagon_save_game_load`, `wagon_ai`, `wagon_update`, `wagon_game_init`, `wagon_collect_wheel_frames`, `wagon_game_done` | the table of §1l; §9 compares its slot order with the PS2's |
| +0x04 | refcount | H | `ls3df.dll`, the cache hits of `i3d_cache_model_create`, `i3d_cache_sound_create`, `bendable_plant_game_init`, `box_init`, `car_game_init`, `crash_obj_create_actor`, `game_new_smoke_trail`, `glass_shatter_break_frame`, `human_game_init`, `public_physics_game_init`, `vehicle_init`, `mission_fade_in_object`, `particle_type_init`, `mission_open_bin` | the item vectors' users: `i3d_cache_model_open`, `i3d_cache_sound_open` and the functions that inline an `Open`, `bendable_plant_game_init`, `box_init`, `car_game_init`, `crash_obj_create_actor`, `game_new_smoke_trail`, `glass_shatter_break_frame`, `human_game_init`, `public_physics_game_init`, `vehicle_init`, `mission_fade_in_object`, `particle_type_init`, `mission_open_bin` | 1 = only the cache holds the object (`structs/i3d_cache.md` §6a) |
| +0x08 | owner_cell | H | `game_box_add` (zeroes the cell after `mission_unload_actor`, and frees it), `i3d_model_cache_cb_null_data` (stores 0 into `+0x08` of every frame of a model the model cache duplicates), `i3d_frame_ensure_owner_cell` (allocates a missing cell), `i3d_frame_set_owner_cell` (stores another cell or NULL) | `game_add_frame_placement`, `game_box_add`, `game_box_count_group_on_car`, `game_box_place_at_dest`, `game_clear_differences`, `game_light_cache_collect_recursive`, `mission_open_bin`, `speech_apply_recorder_key`, `gui_mp_person_select_ctor`, `particle_create`; `traffic_car_ai`, `racing_spawn_winners_scene`, `dog_frame_notify_callback`, `pumper_notify_callback`, `mission_del_actor`, `mission_del_actors`, `mission_del_not_me_actors`, `game_load_differences`, `i3d_frame_ensure_owner_cell`, `i3d_frame_set_owner_cell`, `door_game_init` | every reader tests the pointer and then the cell: `game_add_frame_placement` registers only a frame with no owner, `game_clear_differences` invalidates and deletes the owner, the two box functions walk the parents until the owner is a car, and the light-cache walk skips an owned subtree (`structs/lightness.md` §7). `game_load_differences` has a missing cell allocated by `i3d_frame_ensure_owner_cell` and writes the new actor into it |
| +0x0c | property | H | `ls3df.dll` (frame slot `+0x20`, `set_property`, frees the old text and stores the new one) | `i3d_frame_match_deform_roof` (searches it for `[DEFORM_ROOF]` during the `enum_frames` walk of `car_set_roof_visible`, slot `+0x34`, mask `0x10001`), `car_extended_scan_frame_tags`, `gui_mp_person_select_ctor`, `car_prepare_showroom_model`, `door_hit`, `detector_count_dynb_frames`, `detector_create_dynb_coll` | the frame's property text, distinct from `name` at `+0x100` |
| +0x10 | world_matrix | H | `ls3df.dll` (`I3D_frame::UpdateWMatrixProc`), `particle_create`, `particle_tick` | `i3d_frame_get_world_matrix_ptr`, `human_change_state`, `i3d_frame_get_world_position_ptr`, `i3d_frame_get_forward_normalized`, `i3d_frame_get_world_rotation_quat`, `i3d_frame_get_world_scale`, `car_prepare_showroom_model`, `human_death_pose_push_out_of_wall`, `traffic_car_ai`, `particle_tick` ⁶, `police_action_tick`; `vehicle_body_coll_resolve`, `police_manager_tick`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `bottle_game_init`, `fire_init` (by address: the matrix of `S_vector::operator*=`), `fire_tick` (by address: the matrix of `S_vector::operator*=`), `game_box_get_start_point` (by address: the matrix of `S_vector::operator*=`), `game_car_gun_tick` (by address: the matrix of `S_vector::operator*=`), `game_new_fire` (by address: the matrix of `S_vector::operator*=`), `human_animation_evaluate_and_dispatch` (by address: the matrix of `S_vector::operator*=`), `human_death_pose_settle_to_ground` (by address), `human_do_throw_occupant_from_car` (by address: the matrix of `S_vector::operator*=`), `human_leave_car_at_front_or_rear` (by address: the matrix of `S_vector::operator*=`), `human_intern_use_car_truck` (by address: the matrix of `S_vector::operator*=`), `opponent_overtake` (by address: the matrix of `S_vector::operator*=`), `pedestrian_manager_try_send_pedestrian_to_parked_car` (by address: the matrix of `S_vector::operator*=`), `pursuit_event_tick` (by address: the matrix of `S_vector::operator*=`), `pursuit_event_tick_driver` (by address: the matrix of `S_vector::operator*=`), `railway_get_bound_points_2d` (by address: the matrix of `S_vector::operator*=`), `railway_spring_process`, `spike_strip_activate` (by address: the matrix of `S_vector::operator*=`), `vehicle_prepare_body_colls` (by address: the matrix of `S_vector::operator*=`), `wagon_apply_spring_sway`, `opponent_test_node_vs_cars`, `collision_load_level`, `game_enum_traffic_signal_frames`, `box_game_init`, `glass_shatter_prepare_object`, `debris_generate`, `box_track_record_key`, `using_object_find_near_objects`, `ai_action_new_search`, `ai_blob_log_add_blob`, `player_ai_walk`, `player_ai`, `player_ai_car_fire`, `player_ai_drive`, `player_do_action_button_on_foot`, `speech_channel_speak_line`, `shot_skeleton_test_collision`, `human_drop_out_items`, `human_shooting`, `using_object_save_game_load`, `folded_track_apply_rigid_pose_at_clock`, `i3d_frame_get_bound_points_2d`, `i3d_scene_set_frame_sector_pos`, `sound_arena_update_entity_sound_contacts`, `cache_base_block_tick`, `cache_base_block_activate_block`, `game_tick_car_sound_manager`, `game_item_blur_tick`, `engine_new_mission`, `game_init`, `game_tick`, `game_new_shoot`, `game_tick_shoot`, `game_new_explosion`, `game_new_cartridge`, `game_new_grenade`, `game_create_track_effect`, `game_create_track_effect_with_up`, `game_box_add`, `game_box_recompile`, `game_box_dest_set_ou`, `game_box_repose_dest_player`, `game_box_get_next_frame`, `game_box_recompile_for_car`, `game_lightness_tick`, `game_add_shoot_light`, `game_recompute_light_cache`, `game_collect_road_block_node`, `game_scratch_get_free_idx`, `game_tick_scream_areas`, `game_dying_human_tick`, `game_add_hydrant`, `door_set_state`, `door_game_init`, `door_get_bound_points_2d`, `airplane_game_init`, `airplane_fly_along_route`, `airplane_update`, `bridge_update`, `bridge_game_init`, `cartridge_ai_tick`, `detector_update`, `detector_create_using_object`, `detector_program_process`, `dog_game_init`, `dog_spawn_severed_head`, `dog_hit`, `dog_enter_state`, `dog_update`, `dog_frame_notify_callback`, `dog_place_bloody_paw_print`, `drop_in_weapon_update`, `drop_in_weapon_on_act_state_changed`, `drop_in_weapon_game_init`, `grenade_ai_tick`, `spike_strip_game_init`, `bendable_plant_game_init`, `pumper_game_init`, `pumper_game_done`, `pumper_ai`, `pumper_update`, `pumper_choose_next_action`, `seagull_flock_game_init`, `seagull_flock_hit`, `railway_switch_game_init`, `wagon_save_game_load`, `wagon_ai`, `wagon_update`, `wagon_game_init` | refreshed while flag `0x20` is clear |
| +0x50 | local_rot | H | `i3d_frame_build_scaled_rot_matrix`, `i3d_frame_get_scaled_rot_matrix_ptr`, `i3d_frame_set_direction`, `uv_scroll_channel_tick` | `i3d_frame_get_rotation_ptr` (`S_quat::Make`), `i3d_frame_get_scaled_rot_matrix_ptr`, `camera_apply_desired_pos`, `car_extended_scan_frame_tags`, `human_death_pose_align_to_ground`, `human_do_dead_body_pick_up`, `human_do_throw_occupant_from_car`, `camera_free_look`, `camera_free_look_base`, `carcyclopedia_ctor`, `carcyclopedia_refresh_car`, `particle_create`, `particle_tick` ⁵, `actor_save_game_save`, `engine_new_mission`, `pedestrian_manager_railway_in_station`, `traffic_car_ai`, `vehicle_emit_wheel_skid_segment`, `debris_tick`, `vehicle_update_strips`, `game_done`, `glass_shatter_tick`, `anim_machine_recompile_matrix`, `i3d_frame_get_local_forward_normalized`, `game_init`, `game_create_track_effect_with_up`, `game_box_save_info`, `game_box_place_at_dest`, `game_scratch_add`, `airplane_game_init`, `airplane_pick_next_web_node`, `airplane_tick_sounds`, `dog_spawn_severed_head`, `dog_update`, `pumper_start_refuel`, `pumper_can_pump`, `seagull_flock_ai`, `railway_switch_game_init`, `railway_switch_update` | §1 |
| +0x80 | position | H | `i3d_frame_set_position`, `i3d_frame_set_position_xyz_ptrs`; direct stores under the write guard in `cache_base_block_activate_block`, `speech_channel_speak_line`, `speech_channel_set_look_at_frame`, `speech_update_look_at_targets`, direct stores in 143 more functions, `anim_machine_tick`, `bridge_set_steamboat_figures`, `bridge_update`, `camera_apply_desired_pos`, `camera_apply_desired_pos_car`, `camera_begin_mode`, `camera_lock_at`, `camera_set_look_to`, `camera_tick`, `carcyclopedia_refresh_car`, `cartridge_ai_tick`, `opponent_do_recover`, `particle_create`, `particle_tick`, `pumper_choose_next_action` ¹; `traffic_car_ai`, `police_manager_try_dispatch_pursuit_for_target`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `human_game_done`, `engine_new_mission`, `traffic_car_adopt_car_with_new_driver`, `car_explosion`, `vehicle_emit_wheel_skid_segment`, `car_extended_game_done`, `car_extended_update`, `debris_tick`, `glass_shatter_merge_settled_shards`, `vehicle_update_axis`, `game_done`, `vehicle_animate_windows`, `glass_shatter_tick`, `recorder_end_sequence_and_restore_scene`, `car_prepare_showroom_model`, `folded_track_apply_rigid_pose_at_clock`, `glass_shatter_prepare_object`, `vehicle_update_strips`, `game_add_hydrant`, `player_ai_walk`, `player_do_action_button_on_foot`, `game_item_blur_tick`, `game_add_shoot_light`, `bridge_game_init`, `seagull_flock_game_init` | `i3d_frame_get_local_position_ptr`, `car_extended_scan_frame_tags`, `human_death_pose_align_to_ground`, `human_death_pose_push_out_of_wall`, `human_death_pose_settle_to_ground`, `anim_machine_tick`, `particle_tick`; `traffic_car_ai`, `actor_save_game_save`, `engine_new_mission`, `debris_tick`, `vehicle_deform`, `vehicle_update_strips`, `camera_init_race_cameras`, `glass_shatter_tick`, `car_prepare_showroom_model`, `game_add_frame_placement`, `game_box_save_info`, `opponent_create_driver_path`, `bridge_game_init`, `cartridge_game_done`, `drop_in_weapon_game_done`, `dropout_track_record_key`, `pumper_can_pump`, `pumper_save_game_load`, `railway_switch_update` | - |
| +0x90 | scale | H | `i3d_frame_set_scale`, `cache_base_block_activate_block` (a placed instance's scale, and the scale of its type-1 children), direct stores in 25 more functions, `particle_create`, `particle_tick` ³, `vehicle_emit_wheel_skid_segment`, `vehicle_update_axis`, `vehicle_update_strips`, `game_done`, `car_prepare_showroom_model` | `i3d_frame_get_world_scale`, `folded_get_ptr_0x90`, `i3d_frame_build_scaled_rot_matrix`, `cache_base_block_walk_block_objects` (`+0x94` of a root frame), `car_extended_scan_frame_tags`, `particle_begin_phase`, `particle_tick`, `actor_save_game_save`, `i3d_frame_get_scaled_rot_matrix_ptr`, `game_add_frame_placement`, `game_box_add`, `door_game_init`, `airplane_game_init`, `airplane_update`, `bottle_game_init`, `detector_update`, `detector_create_colls`, `detector_create_dynb_coll`, `spike_strip_game_init`, `wagon_game_init` | - |
| +0x9c | rotation | H | `i3d_frame_set_orientation`, `i3d_frame_set_scale` (materialises it first), `i3d_frame_get_rotation_ptr` (lazily from `local_rot`), `cache_base_block_activate_block` (a placed instance's rotation), direct stores in 42 more functions ², `particle_tick` ⁴, `actor_save_game_save` (by address: `S_quat::Make` fills it), `car_explosion`, `car_extended_game_done`, `game_done`, `recorder_end_sequence_and_restore_scene`, `folded_track_apply_rigid_pose_at_clock`, `vehicle_init`, `game_item_blur_tick`, `airplane_game_init` | `i3d_frame_get_rotation_ptr`, `i3d_frame_build_scaled_rot_matrix`, `car_extended_scan_frame_tags`, `human_recompile_death_pos`, `camera_free_look`, `camera_tick`, `particle_create`, `particle_tick`, `engine_new_mission`, `pedestrian_manager_railway_in_station`, `traffic_car_ai`, `car_explosion`, `vehicle_emit_wheel_skid_segment`, `car_extended_game_done`, `debris_tick`, `game_done`, `vehicle_update_strips`, `glass_shatter_tick`, `recorder_end_sequence_and_restore_scene`, `car_prepare_showroom_model`, `vehicle_init`, `airplane_game_init` | 4 floats `+0x9c..+0xa8`: w, x, y, z |
| +0xac | flags | H | `i3d_frame_set_position_xyz_ptrs`, `i3d_frame_set_orientation`, `i3d_frame_set_scale`, `i3d_frame_set_direction`, `i3d_frame_get_rotation_ptr`, the `C_human` weapon-effect family, `drop_in_weapon` slot 18, `camera_apply_desired_pos`, `car_extended_scan_frame_tags`, `human_death_pose_align_to_ground`, `human_death_pose_push_out_of_wall`, `human_death_pose_settle_to_ground`, `anim_machine_tick`, `bridge_set_steamboat_figures`, `bridge_update`, `camera_apply_desired_pos_car`, `camera_begin_mode`, `camera_free_look`, `camera_free_look_base`, `camera_lock_at`, `camera_set_look_to`, `carcyclopedia_refresh_car`, `cartridge_ai_tick`, `opponent_do_recover`, `particle_create`, `particle_tick`, `pumper_choose_next_action`, `speech_channel_set_look_at_frame`, `speech_channel_speak_line`, `speech_update_look_at_targets`; `traffic_car_ai`, `police_manager_try_dispatch_pursuit_for_target`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `human_game_done`, `actor_save_game_save`, `engine_new_mission`, `traffic_car_adopt_car_with_new_driver`, `car_explosion`, `vehicle_emit_wheel_skid_segment`, `car_extended_game_done`, `car_extended_update`, `debris_tick`, `game_done`, `glass_shatter_merge_settled_shards`, `vehicle_update_strips`, `vehicle_animate_windows`, `glass_shatter_tick`, `recorder_end_sequence_and_restore_scene`, `car_prepare_showroom_model`, `folded_track_apply_rigid_pose_at_clock`, `glass_shatter_prepare_object`, `game_add_hydrant`, `vehicle_init`, `player_ai_walk`, `player_set_hand_scale`, `player_start_car_break_in`, `player_do_action_button_on_foot`, `human_drop_out_items`, `using_object_save_game_load`, `human_shooting`, `i3d_frame_get_local_forward_normalized`, `i3d_frame_get_scaled_rot_matrix_ptr`, `i3d_frame_build_scaled_rot_matrix`, `i3d_frame_set_position`, `cache_base_block_activate_block`, `game_item_blur_tick`, `game_create_easter_egg_detectors`, `game_init`, `game_tick`, `game_car_gun_tick`, `game_new_shoot`, `game_tick_shoot`, `game_new_explosion`, `game_new_fire`, `game_new_grenade`, `game_play_3d_sound_by_name`, `game_load_differences`, `game_add_frame_placement`, `game_create_track_effect`, `game_create_track_effect_with_up`, `game_box_save_info`, `game_box_restore_info`, `game_box_place_at_dest`, `game_add_shoot_light`, `game_scratch_add`, `game_dying_human_tick`, `game_set_camera_rot_repair`, `mission_open_bin`, `opponent_game_init`, `door_ai`, `door_game_init`, `door_set_open_angle`, `airplane_game_init`, `airplane_pick_next_web_node`, `airplane_fly_along_route`, `airplane_update`, `airplane_get_engines_pos`, `airplane_tick_sounds`, `bottle_update`, `bottle_save_game_load`, `bridge_game_init`, `cartridge_game_done`, `dog_game_init`, `dog_game_done`, `dog_spawn_severed_head`, `dog_update`, `drop_in_weapon_game_done`, `dropout_init`, `dropout_track_record_key`, `grenade_ai_tick`, `bendable_plant_game_init`, `bendable_plant_ai`, `pumper_game_init`, `pumper_ai`, `pumper_update`, `pumper_start_refuel`, `pumper_can_pump`, `pumper_panic`, `seagull_flock_ai`, `seagull_flock_game_init`, `railway_switch_game_init`, `railway_switch_update`, `wagon_save_game_load`, `wagon_update`, `wagon_game_init` | `i3d_frame_is_on`, `human_change_state`, `i3d_frame_get_scaled_rot_matrix_ptr`, `i3d_frame_set_position_xyz_ptrs`, `i3d_frame_get_world_scale`, `i3d_frame_get_bound_points_2d`, `cache_base_block_walk_block_objects`, `speech_update_look_at_targets`, the 59 bound-volume refresh sites (bit `0x40`), `camera_apply_desired_pos`, `car_extended_scan_frame_tags`, `car_prepare_showroom_model`, `human_death_pose_push_out_of_wall`, `human_death_pose_settle_to_ground`, `traffic_car_ai`, `railway_add_person`, `anim_machine_tick`, `bridge_set_steamboat_figures`, `camera_apply_desired_pos_car`, `camera_free_look`, `camera_free_look_base`, `camera_lock_at`, `camera_set_look_to`, `carcyclopedia_refresh_car`, `opponent_do_recover`, `particle_tick`, `speech_channel_set_look_at_frame`, `police_action_tick`, `police_manager_tick`, `police_manager_try_dispatch_pursuit_for_target`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `human_game_done`, `pursuit_event_tick_driver`, `traffic_car_adopt_car_with_new_driver`, `vehicle_emit_wheel_skid_segment`, `car_extended_game_done`, `debris_tick`, `game_done`, `vehicle_update_strips`, `vehicle_animate_windows`, `recorder_end_sequence_and_restore_scene`, `glass_shatter_prepare_object`, `ai_action_new_search`, `ai_blob_log_add_blob`, `player_ai_walk`, `player_ai`, `player_ai_car_fire`, `player_ai_drive`, `player_do_action_button_on_foot`, `player_set_hand_scale`, `player_start_car_break_in`, `shot_skeleton_test_collision`, `using_object_save_game_save`, `human_drop_out_items`, `human_shooting`, `using_object_save_game_load`, `i3d_frame_get_local_forward_normalized`, `i3d_frame_get_world_rotation_quat`, `i3d_frame_get_world_position_ptr`, `i3d_frame_get_forward_normalized`, `i3d_frame_build_scaled_rot_matrix`, `i3d_frame_set_position`, `i3d_frame_get_world_matrix_ptr`, `i3d_copy_bound_volume`, `i3d_scene_set_frame_sector_pos`, `sound_arena_update_entity_sound_contacts`, `particle_begin_phase`, `particle_effect_spawn_particle`, `cache_base_block_tick`, `cache_base_block_activate_block`, `game_tick_car_sound_manager`, `game_item_blur_tick`, `game_create_easter_egg_detectors`, `game_init`, `game_tick`, `game_car_gun_tick`, `game_new_shoot`, `game_tick_shoot`, `game_new_explosion`, `game_new_fire`, `game_new_cartridge`, `game_new_grenade`, `game_play_3d_sound_by_name`, `game_enum_traffic_signal_frames`, `game_load_differences`, `game_add_frame_placement`, `game_create_track_effect`, `game_create_track_effect_with_up`, `game_box_add`, `game_box_recompile`, `game_box_dest_set_ou`, `game_box_repose_dest_player`, `game_box_save_info`, `game_box_restore_info`, `game_box_get_start_point`, `game_box_place_at_dest`, `game_box_get_next_frame`, `game_box_recompile_for_car`, `game_lightness_tick`, `game_add_shoot_light`, `game_recompute_light_cache`, `game_collect_road_block_node`, `game_scratch_add`, `game_scratch_get_free_idx`, `game_tick_scream_areas`, `game_dying_human_tick`, `game_set_camera_rot_repair`, `mission_open_bin`, `opponent_game_init`, `opponent_test_node_vs_cars`, `opponent_overtake`, `door_set_state`, `door_ai`, `door_game_init`, `door_save_game_load`, `door_set_open_angle`, `door_get_bound_points_2d`, `airplane_game_init`, `airplane_pick_next_web_node`, `airplane_fly_along_route`, `airplane_ai_tick`, `airplane_update`, `airplane_get_engines_pos`, `airplane_tick_sounds`, `bottle_update`, `bottle_game_init`, `bottle_save_game_load`, `bridge_game_init`, `cartridge_game_done`, `detector_update`, `detector_create_colls`, `detector_create_dynb_coll`, `detector_create_using_object`, `detector_program_process`, `dog_game_init`, `dog_game_done`, `dog_spawn_severed_head`, `dog_hit`, `dog_enter_state`, `dog_update`, `dog_frame_notify_callback`, `dog_place_bloody_paw_print`, `drop_in_weapon_update`, `drop_in_weapon_on_act_state_changed`, `drop_in_weapon_game_init`, `drop_in_weapon_game_done`, `dropout_init`, `dropout_track_record_key`, `grenade_ai_tick`, `spike_strip_game_init`, `spike_strip_activate`, `bendable_plant_game_init`, `bendable_plant_ai`, `pumper_game_init`, `pumper_game_done`, `pumper_ai`, `pumper_update`, `pumper_start_refuel`, `pumper_can_pump`, `pumper_panic`, `pumper_save_game_save`, `pumper_save_game_load`, `seagull_flock_game_init`, `seagull_flock_hit`, `seagull_flock_ai`, `railway_switch_game_init`, `railway_switch_update`, `wagon_save_game_load`, `wagon_apply_spring_sway`, `wagon_ai`, `wagon_update`, `wagon_game_init` | §4 |
| +0xb0 | bound_min | H | `ls3df.dll` (`I3D_frame::UpdateHRBoundVol`, called by the 59 refresh sites in 40 functions while flag `0x40` is clear) | `i3d_frame_get_bound_points_2d` (x / z inflated by 0.7, mid-height from y), `cache_base_block_walk_block_objects` (the 2.0 prune, scaled by `+0x94`), `door_game_init`, `box_new_init` and the others of the 40, `human_relocate_box_dropped_in_car`, `opponent_test_node_vs_cars`, `railway_add_person`, `vehicle_init_parts_and_defaults`, `i3d_copy_bound_volume`, `game_box_add`, `game_box_recompile_for_car`, `bottle_game_init`, `detector_update`, `detector_create_colls`, `dog_game_init`, `spike_strip_game_init`, `spike_strip_activate`, `pumper_game_init`, `pumper_ai`, `pumper_update`, `wagon_save_game_load`, `wagon_update`, `wagon_game_init` | `i3d_copy_bound_volume` and `railway_game_init` copy all ten floats `+0xb0..+0xd7` |
| +0xbc | bound_max | H | `ls3df.dll`, as `bound_min` | the readers of `bound_min` | - |
| +0xc8 | bound_center | H | `ls3df.dll`, as `bound_min` | `door_ai` (transforms it into its collision centre, `structs/door.md`), `i3d_copy_bound_volume`, `railway_game_init` | - |
| +0xd4 | bound_radius | H | `ls3df.dll`, as `bound_min` | `i3d_copy_bound_volume`, `railway_game_init` (the whole-volume copies) | `I3D_frame::UpdateHRBoundVol` writes half the box diagonal, `sqrt(dx*dx + dy*dy + dz*dz)`, beside the centre; 0 for an empty box; no `Game.exe` reader of this float alone at the 59 refresh sites |
| +0xd8 | bound_world | H | `ls3df.dll` (`I3D_frame::UpdateHRBoundVolW`, called while flag `0x100` is clear) | `vehicle_init`, `wagon_game_init` (the ten-float copies) | both take the height of a wheel, `max.y - min.y`, for its radius |
| +0x100 | name | H | `ls3df.dll` | `i3d_frame_get_name`, `car_prepare_showroom_model`, `vehicle_init_parts_and_defaults`, `actor_ref_save_resolve`, `actor_save_game_get_size`, `actor_save_game_save`, `traffic_car_game_init`, `loadsave_save_actor_proc`, `entity_save_logs`, `recorder_save_replay_file`, `vehicle_prepare_body_colls`, `game_tick`, `recorder_add_track_binding`, `recorder_load_replay_file`, `entity_save_action_man`, `human_track_queue_anim_event`, `program_save_game_get_size`, `program_save_game_save`, `cache_base_block_prepare_scene_cb`, `scene_register_frame_by_name_cb`, `mission_find_actor_by_name`, `engine_new_mission`, `game_tick_shoot`, `game_enum_city_music_areas`, `game_collect_scream_area`, `bridge_init`, `bridge_game_init`, `wagon_collect_wheel_frames`, `wagon_game_init` | every disassembled callsite is `call folded_get_dword_0x68; mov ecx,eax; call i3d_frame_get_name` |
| +0x110 | frame_type | H | `ls3df.dll` | `i3d_frame_get_type_ptr` (41 callsites), `mission_open_bin`, the script-VM cases of §5b, `car_extended_scan_frame_tags`, `crash_obj_create_from_model`, `actor_save_game_get_size`, `actor_save_game_save`, `human_weapon_effect_no_magazine`, `loadsave_save_actor_proc`, `traffic_car_ai`, `game_lightness_tick`, `cache_base_block_activate_block`, `collision_load_level`, `player_game_init`, `player_alpha_list_add_frame_tree`, `player_change_model`, `speech_channel_set_human`, `speech_channel_set_model`, `speech_apply_recorder_key`, `program_switch_light_map`, `cache_base_block_open`, `cache_base_block_walk_block_objects`, `mission_actor_cache_store`, `scene_fill_sector_bits`, `scene_accumulate_frame_bounds`, `game_enum_sectors_for_projector_lights`, `game_init`, `game_tick`, `game_tick_shoot`, `game_enum_traffic_signal_frames`, `game_enum_city_music_areas`, `game_load_differences`, `game_clear_differences`, `game_lightness_add`, `game_lightness_apply_recursive`, `game_add_shoot_light`, `game_light_cache_collect_recursive`, `game_pause_scene_sounds_recursive`, `game_scratch_add`, `game_collect_scream_area`, `airplane_game_init`, `detector_create_colls`, `detector_create_using_object`, `dog_game_init`, `bendable_plant_init`, `bendable_plant_game_init`, `pumper_game_init` | §5b |
| +0x11c | child_count | H | `ls3df.dll` | `i3d_frame_get_child_count_ptr`, `car_extended_scan_frame_tags`, `pedestrian_manager_explosion`, `player_alpha_list_add_frame_tree`, `player_alpha_list_remove_frame_tree`, `cache_base_block_open`, `cache_base_block_walk_block_objects`, `scene_fill_sector_bits`, `scene_accumulate_frame_bounds`, `game_enum_sectors_for_projector_lights`, `game_init`, `game_free_frame_placement_recursive`, `game_lightness_apply_recursive`, `door_game_init`, `dog_game_init`, `bendable_plant_game_init`, `wagon_collect_wheel_frames` | - |
| +0x120 | parent | H | `ls3df.dll` | `i3d_frame_get_parent_ptr` (30 uses), `i3d_frame_get_world_scale`, the script-VM cases `0x13b`, `0xf6`, `0xda`, `crash_obj_create_from_model`, `human_death_pose_align_to_ground`, `human_recompile_death_pos`, `actor_save_game_get_size`, `actor_save_game_save`, `pedestrian_manager_railway_in_station`, `pedestrian_manager_spawn_cop_from_pedestrian`, `traffic_car_ai`, `game_lightness_tick`, `dog_frame_notify_callback`, `pumper_notify_callback`, `glass_shatter_merge_settled_shards`, `car_prepare_showroom_model`, `vehicle_prepare_body_colls`, `player_ai_walk`, `player_do_action_button_on_foot`, `cache_base_block_walk_block_objects`, `game_item_blur_tick`, `game_tick`, `game_tick_shoot`, `game_clear_frame_from_bullet_holes`, `game_add_frame_placement`, `game_box_add`, `game_box_save_info`, `game_box_place_at_dest`, `game_box_recompile_for_car`, `game_box_count_group_on_car`, `game_add_shoot_light`, `door_game_init`, `airplane_game_init`, `airplane_update`, `bottle_game_init`, `bridge_init`, `bridge_game_init`, `cartridge_game_done`, `detector_update`, `detector_create_colls`, `detector_create_dynb_coll`, `detector_create_using_object`, `drop_in_weapon_game_done`, `dropout_init`, `spike_strip_game_init`, `pumper_game_init`, `wagon_game_init` | §6 |
| +0x124 | first_child | H | `ls3df.dll` | `program_switch_light_map`, `game_light_cache_collect_recursive`, `game_invalidate_frame_recursive`, `game_pause_scene_sounds_recursive` | §1; also read as "has children" before a recursion |
| +0x12c | next_sibling | H | `ls3df.dll` | `program_switch_light_map`, `game_light_cache_collect_recursive`, `game_invalidate_frame_recursive`, `game_pause_scene_sounds_recursive` | §1 |
| +0x13c | sector | H | `ls3df.dll` | `game_tick` (copies the scene's into `C_mission+0x64`), `pedestrian_tick` (compares a frame's with it) | a frame is in the camera's sector when its `+0x13c` equals the scene's |
| +0x154 | model_name | H | `ls3df.dll` | `i3d_frame_get_model_name`, `mission_actor_cache_store`, `mission_model_cache_store`, `crash_obj_create_from_model`, `game_collect_telephone`, `racing_spawn_winners_scene`, `actor_save_game_get_size`, `actor_save_game_save`, `loadsave_save_actor_proc`, `pedestrian_manager_try_send_pedestrian_to_parked_car`, `game_enum_traffic_signal_frames`, `game_destroy_control_signal`, `wagon_game_init` | its consumer `actor_duplicate` (case `0xda`) strips the directory and opens the model through `i3d_cache_model_open` |
| +0x1d4 | class_tag | H | `ls3df.dll` | `i3d_frame_get_tag_ptr`, and direct reads as `param_1[0x75]` (§5a), `speech_morph_frame_list_add`, `traffic_car_ai`, `collision_load_level`, `car_set_transparency`, `player_game_init`, `player_change_model`, `player_alpha_list_add_frame_tree`, `speech_channel_set_human`, `speech_channel_set_model`, `program_switch_light_map`, `cache_base_block_walk_block_objects`, `game_lightness_add`, `game_lightness_apply_recursive`, `game_scratch_add` | - |

¹ The other functions that store `position` directly: `actor_game_done`, `actor_reset_placement`,
`actor_save_game_load`, `actor_shot_game_init`, `actor_track_apply_pose_at_clock`,
`actor_track_apply_pose_at_time`, `airplane_update`, `bendable_plant_game_init`,
`bottle_save_game_load`, `bottle_update`, `box_apply_net_event_msg`, `box_write_state_to_frame`,
`car_on_body_surface_contact`, `car_repair_position_on_ground`, `car_track_apply_pose_at_time`,
`car_update`, `carcyclopedia_ctor`, `carcyclopedia_tick`, `crash_obj_create_crash_actors`,
`debris_generate`, `dog_game_init`, `dog_spawn_severed_head`, `dog_update`, `door_game_init`,
`dropout_init`, `fire_init`, `game_add_shoot_light`, `game_box_place_at_dest`,
`game_box_restore_info`, `game_car_gun_tick`, `game_create_easter_egg_detectors`,
`game_create_track_effect`, `game_create_track_effect_with_up`, `game_dying_human_tick`,
`game_init`, `game_load_differences`, `game_new_explosion`, `game_new_fire`, `game_new_grenade`,
`game_new_shoot`, `game_play_3d_sound_by_name`, `game_scratch_add`, `game_tick_shoot`,
`grenade_ai_tick`, `gui_menu_execute_modal`, `gui_mp_person_select_ctor`,
`gui_mp_person_select_tick`, `human_ai`, `human_change_model`, `human_change_weapon_model`,
`human_leave_overturned_car`, `human_collision`, `human_death_pose_align_to_ground`,
`human_death_pose_push_out_of_wall`, `human_death_pose_settle_to_ground`, `human_set_carried_box`,
`human_do_change_weapon`, `human_climb_to_neighbour_seat`, `human_do_dead_body_pick_up`,
`human_do_throw_occupant_from_car`, `human_drop_out_items`, `human_leave_car_at_front_or_rear`,
`human_show_weapon_slide_back`, `human_game_init`, `human_hit`, `human_intern_from_car`,
`human_intern_throw_self_from_car`, `human_intern_use_car`, `human_intern_use_car_truck`,
`human_intern_use_railway`, `human_movement`, `human_movement_intern`, `human_new_scream`,
`human_notify_callback`, `human_process_death_pos`, `human_put_in_car_at_seat`,
`human_recompile_death_pos`, `human_repair_weapon_position`, `human_reset_weapon_effects`,
`human_save_game_load`, `human_shooting`, `human_start_weapon_effect`, `human_tick_weapon_effect`,
`human_track_apply_pose_at_clock`, `human_track_apply_pose_at_time`, `human_update`,
`human_use_actor`, `opponent_game_init`, `pedestrian_activate`, `pedestrian_activate_free`,
`pedestrian_crowd_collision`, `pedestrian_manager_add_free_person_from_car`,
`pedestrian_manager_play_pedestrian_scream`, `pedestrian_manager_railway_in_station`,
`pedestrian_manager_save_game_load`, `pedestrian_spawn_gang_on_hit`, `pedestrian_tick`,
`pedestrian_update_model`, `pedestrian_wave_at_taxi`, `physical_object_game_init`,
`physical_object_integrate_transform`, `physical_object_move_box`, `physical_object_move_wheel`,
`physical_object_save_game_load`, `physical_object_update`, `player_start_car_break_in`,
`police_manager_deploy_npc_from_pool`, `police_manager_deploy_temp_spike_strip`,
`police_manager_deploy_vehicle_from_pool`, `pumper_ai`, `pumper_game_init`, `pumper_panic`,
`pumper_start_refuel`, `pumper_update`, `rail_passenger_move_to`, `railway_cb_enum_lights`,
`railway_collide`, `railway_save_game_load`, `railway_update`, `recorder_tick_tracks`,
`seagull_flock_ai`, `traffic_car_activate_elements`, `traffic_car_seat_pedestrian_as_driver`,
`traffic_car_spawn_mafia_pursuit_car`, `traffic_car_take_over_cruising_car`,
`using_object_save_game_load`, `vehicle_apply_light_state`,
`vehicle_create_special_light_projector`, `vehicle_emit_body_collision_particles`,
`vehicle_game_done`, `vehicle_load_state`, `vehicle_move`, `vehicle_play_door_sound`,
`vehicle_play_tyre_burst_sound`, `vehicle_reset`, `vehicle_sound_slot_init`,
`vehicle_update_exhaust_particles`, `vehicle_update_motor_particles`,
`vehicle_update_wheel_particles`, `vehicle_wheel_contact_solve`, `wagon_game_init`,
`wagon_save_game_load`, `wagon_update`.

² The other functions that store `rotation` directly: `actor_game_done`, `actor_reset_placement`,
`actor_save_game_load`, `actor_track_apply_pose_at_clock`, `actor_track_apply_pose_at_time`,
`airplane_update`, `box_apply_net_event_msg`, `car_track_apply_pose_at_time`, `car_update`,
`crash_obj_create_crash_actors`, `door_ai`, `door_game_init`, `door_set_open_angle`, `dropout_init`,
`game_load_differences`, `game_tick`, `human_recompile_death_pos`, `human_reset_weapon_effects`,
`human_start_weapon_effect`, `human_tick_weapon_effect`, `human_track_apply_pose_at_clock`,
`human_track_apply_pose_at_time`, `opponent_game_init`, `pedestrian_activate`,
`pedestrian_wave_at_taxi`, `physical_object_save_game_load`, `physical_object_update`,
`pumper_game_init`, `pumper_panic`, `rail_doors_place`, `railway_cb_enum_lights`, `railway_update`,
`traffic_car_spawn_mafia_pursuit_car`, `traffic_car_take_over_cruising_car`,
`using_object_save_game_load`, `vehicle_game_done`, `vehicle_load_state`, `vehicle_reset`,
`vehicle_update_rotation_wheels`, `vehicle_update_steering_wheels`, `vehicle_update_visuals`,
`wagon_update`.

³ The other functions that store `scale` directly: `actor_save_game_load`, `car_game_init`,
`car_load_particle_effects`, `crash_obj_create_crash_actors`, `dog_game_done`,
`dog_spawn_severed_head`, `dropout_init`, `game_create_easter_egg_detectors`,
`game_create_track_effect`, `game_create_track_effect_with_up`, `game_load_differences`,
`game_new_grenade`, `game_scratch_add`, `game_tick`, `human_drop_out_items`, `mission_open_bin`,
`pedestrian_activate`, `pedestrian_activate_free`, `pedestrian_create_model`,
`pedestrian_set_model`, `pedestrian_tick`, `player_set_hand_scale`, `railway_cb_enum_lights`,
`railway_enumerate_scene_frames`, `vehicle_create_special_light_projector`.

⁵ The functions that read `local_rot` through `S_quat::Make` (the inlined `i3d_frame_get_rotation_ptr`), `S_matrix::SetRot3` or `S_matrix::SetDir3`:
`actor_internal_placement_reset`, `actor_save_game_load`, `airplane_fly_along_route`,
`airplane_get_engines_pos`, `box_game_init`, `box_track_record_key`,
`cache_base_block_activate_block`, `car_game_init`, `car_load_particle_effects`,
`car_net_snapshot_state`, `car_post_state_net_event_msg`, `car_track_record_key`,
`cartridge_game_done`, `crash_obj_create_crash_actors`, `dog_game_done`, `drop_in_weapon_game_done`,
`dropout_init`, `dropout_track_record_key`, `game_add_frame_placement`,
`game_create_easter_egg_detectors`, `game_create_track_effect`, `game_load_differences`,
`game_new_grenade`, `game_set_camera_rot_repair`, `game_tick`, `human_drop_out_items`,
`human_recompile_death_pos`, `human_save_game_load`, `human_track_queue_anim_event`,
`human_track_record_key`, `i3d_frame_set_scale`, `opponent_game_init`, `pedestrian_activate`,
`pedestrian_set_model`, `pedestrian_tick`, `pedestrian_wave_at_taxi`, `physical_object_init`,
`physical_object_net_snapshot_state`, `physical_object_post_state_net_event_msg`,
`physical_object_save_game_load`, `physical_object_save_game_save`, `player_set_hand_scale`,
`pumper_panic`, `railway_cb_enum_lights`, `railway_collide`, `railway_update`,
`recorder_load_replay_file`, `vehicle_create_special_light_projector`, `vehicle_game_init`,
`vehicle_reset`, `vehicle_reset_from_frame`, `vehicle_save_state`, `wagon_update`.

⁴ The functions that rebuild `rotation` from `local_rot` (`S_quat::Make`, the inlined `i3d_frame_get_rotation_ptr`) or pass it to `S_quat::Normalize`, `S_matrix::SetRot3` or `S_quat::RotationMatrix`:
`actor_game_init`, `actor_internal_placement_reset`, `airplane_fly_along_route`,
`airplane_get_engines_pos`, `airplane_pick_next_web_node`, `airplane_tick_sounds`, `box_ai_tick`,
`box_game_init`, `box_track_record_key`, `box_write_state_to_frame`, `car_game_init`,
`car_get_seat_property`, `car_load_particle_effects`, `car_net_apply_remote_state`,
`car_net_snapshot_state`, `car_post_state_net_event_msg`, `car_track_record_key`,
`cartridge_game_done`, `debris_generate`, `dog_game_done`, `dog_spawn_severed_head`, `dog_update`,
`drop_in_weapon_game_done`, `dropout_track_record_key`, `entity_game_init`, `entity_script_tick`,
`game_add_frame_placement`, `game_box_place_at_dest`, `game_box_save_info`,
`game_create_easter_egg_detectors`, `game_create_track_effect`, `game_create_track_effect_with_up`,
`game_init`, `game_new_grenade`, `game_scratch_add`, `game_set_camera_rot_repair`,
`gui_menu_execute_modal`, `human_activate`, `human_death_pose_align_to_ground`,
`human_do_dead_body_pick_up`, `human_drop_out_items`, `human_intern_throw_self_from_car`,
`human_intern_use_railway`, `human_look_to`, `human_save_game_load`, `human_throw_from_car_truck`,
`human_track_queue_anim_event`, `human_track_record_key`, `human_use_actor`,
`i3d_frame_get_local_forward_normalized`, `i3d_frame_get_scaled_rot_matrix_ptr`,
`pedestrian_activate_free`, `pedestrian_set_model`, `pedestrian_tick`, `physical_object_init`,
`physical_object_net_snapshot_state`, `physical_object_post_state_net_event_msg`,
`physical_object_save_game_save`, `player_set_hand_scale`, `pumper_can_pump`, `pumper_start_refuel`,
`rail_passenger_move_to`, `rail_passenger_rotate_to`, `railway_ai`, `railway_collide`,
`railway_enumerate_scene_frames`, `railway_get_actor_speed`, `railway_is_semaphore_point`,
`railway_save_game_load`, `railway_switch_game_init`, `railway_switch_update`,
`railway_update_curve_squeal_sound`, `recorder_load_replay_file`, `seagull_flock_ai`,
`vehicle_create_special_light_projector`, `vehicle_game_init`,
`vehicle_init_parts_and_defaults`, `vehicle_reset_from_frame`, `vehicle_save_state`,
`vehicle_update_axis`.

⁶ The functions that pass `world_matrix` to `S_matrix::GetScale`, `S_quat::Make` or a `RotateByMatrix`:
`actor_track_apply_pose_at_clock`, `actor_track_apply_pose_at_time`, `box_new_init`,
`cache_base_block_walk_block_objects`, `car_explosion`, `car_init`, `crash_obj_create_crash_actors`,
`detector_create_colls`, `detector_create_dynb_coll`, `dropout_init`, `human_start_weapon_effect`,
`particle_begin_phase`, `particle_create`, `particle_effect_spawn_particle`, `pedestrian_set_anim`,
`railway_cb_enum_lights`, `railway_enumerate_scene_frames`, `traffic_car_take_over_cruising_car`,
`using_object_save_game_save`, `vehicle_apply_carinit_params`, `vehicle_cb_enum_body_colls`,
`vehicle_cb_enum_coll_sphere`.
The functions that copy the whole matrix into a local: `car_detect_wheel`, `door_ai`,
`door_save_game_load`, `door_set_open_angle`, `glass_shatter_merge_settled_shards`,
`human_death_pose_align_to_ground`, `physical_object_move_wheel`, `railway_on_collision`.

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the scene's constructor in `ls3df.dll` | `i3d_scene_set_frame_sector_pos` (slot `+0xbc`), `game_item_blur_tick`, `car_game_init`, `car_hit`, `car_track_apply_pose_at_time`, `car_update`, `gui_mp_person_select_ctor`, `gui_mp_person_select_on_close`, `vehicle_emit_body_collision_particles`, `vehicle_game_init`, `vehicle_reset`, `vehicle_reset_from_frame`, `vehicle_update_exhaust_particles`, `vehicle_update_motor_particles`, `vehicle_update_visuals`, `vehicle_update_wheel_particles`, `player_ai_walk`, `player_ai_car_fire`, `player_ai_drive`, `player_start_car_break_in`, `speech_apply_recorder_key`, `speech_channel_speak_line`, `speech_morph_frame_list_add`, `human_drop_out_items`, `using_object_save_game_load`, `program_save_game_load`, `program_process_command`, `folded_track_apply_rigid_pose_at_clock`, `cache_base_block_open`, `cache_base_block_prepare_scene`, `cache_base_block_activate_block`, `mission_uninit`, `engine_init`, `mission_open`, `mission_close`, `mission_tick`, `engine_game_loop`, `game_done`, `game_init`, `game_tick_shoot`, `game_new_grenade`, `game_load_differences`, `game_clear_differences`, `game_scratch_add` (slot `+0x68`), `game_apply_weather_detail_level`, `race_game_loop`, `door_set_state`, `door_game_init` (both slot `+0xbc`), `bottle_update`, `bridge_game_init`, `dog_spawn_severed_head`, `dog_update`, `dropout_init`, `pumper_game_init`, `pumper_game_done`, `seagull_flock_game_init`, `railway_switch_game_init`, `wagon_update`, `wagon_game_init` | §1l |
| +0x17c | active_camera | H | `ls3df.dll` (`set_active_camera`) | `i3d_scene_get_active_camera_ptr`, `mission_update_settings`, `mission_open_bin`, `game_tick`, `cache_base_block_tick` (the streaming reference position), `speech_channel_speak_line` (the 12-unit subtitle distance), `gui_menu_execute_modal`, `car_update`, `player_ai_walk`, `player_ai`, `player_ai_car_fire`, `player_ai_drive`, `human_shooting`, `game_tick_car_sound_manager`, `game_item_blur_tick`, `mission_restore_settings`, `engine_new_mission`, `game_done`, `game_init`, `game_new_shoot`, `game_lightness_tick`, `game_recompute_light_cache`, `game_scratch_get_free_idx`, `game_tick_scream_areas`, `game_add_hydrant`, `game_set_camera_rot_repair`, `cartridge_ai_tick`, `dog_frame_notify_callback`, `grenade_ai_tick`, `pumper_ai` | `set_active_camera` (scene `+0x6c`, body `0x100474f0`) releases the old camera, adds a reference to the new one and stores it; `mission_open_bin` applies the camera chunks `0x3010`..`0x3013` through it; `gui_menu_execute_modal` calls its camera slots `set_fov` (`+0x50`) and `set_range` (`+0x58`) |
| +0x210 | primary_sector | H | the scene's constructor in `ls3df.dll` | `i3d_scene_get_primary_sector_ptr`, `airplane_create_sounds`, `airplane_destroy_sounds`, `human_do_dead_body_pick_up`, `car_game_init`, `car_load_particle_effects`, `gui_mp_person_select_ctor`, `vehicle_game_init`, `vehicle_reset_from_frame`, `vehicle_sound_slot_init`, `actor_game_init`, `bridge_game_init`, `cache_base_block_prepare_scene_cb`, `camera_begin_mode`, `camera_end_mode`, `car_explosion`, `car_reset`, `car_reset_seats_and_routes`, `carcyclopedia_ctor`, `crash_obj_create_actor`, `door_game_init`, `engine_new_mission`, `game_done`, `game_init`, `game_load_city_music_areas`, `game_load_differences`, `game_load_road_blocks`, `game_load_scream_areas`, `game_load_taxi_points`, `game_load_telephones`, `game_load_traffic_signals`, `game_pause_all_sounds`, `game_play_3d_sound_by_name`, `game_tick_shoot`, `game_use_light_cache_system`, `garage_game_init`, `glass_shatter_break_frame`, `human_leave_overturned_car`, `human_do_box_drop`, `human_leave_car_at_front_or_rear`, `human_free_hand`, `human_intern_from_car`, `human_intern_throw_self_from_car`, `human_intern_use_car_truck`, `human_intern_use_railway`, `human_save_game_load`, `human_start_weapon_effect`, `human_throw_from_car_truck`, `human_use_actor`, `loadsave_freeride_setup_scene`, `loadsave_savegame_load`, `mission_get_scene_bounds`, `mission_open`, `mission_open_bin`, `opponent_game_init`, `pedestrian_drop_umbrella`, `physical_object_game_init`, `pumper_game_init`, `railway_game_init`, `railway_traffic_ai`, `seagull_flock_game_init`, `traffic_car_activate_or_spawn_pursuit_vehicles`, `traffic_car_adopt_car_with_new_driver`, `traffic_car_ai`, `traffic_car_spawn_mafia_pursuit_car`, `traffic_car_take_over_cruising_car`, `using_object_save_game_load` | the airplane code adds and removes its sounds through the sector's `add_sound` (`+0x58`) and `delete_sound` (`+0x5c`) |
| +0x214 | backdrop_sector | H | the scene's constructor in `ls3df.dll` | `camera_apply_desired_pos`, `camera_set_swing`, `camera_tick`, `game_pause_all_sounds`, `mission_open_bin` | the camera code writes the camera direction into its rotation (`S_matrix::SetDir3` on `+0x50`, flags `& 0xfffffed3`) and calls its `update`; `game_pause_all_sounds` walks it after `primary_sector`; `mission_open_bin` reads its `name` |
| +0x218 | omni_sector | H | the scene's constructor in `ls3df.dll` | `door_game_init`, `mission_open_bin` | `door_game_init` links the door frames under it |
| +0x21c | near_sector | H | the scene's constructor in `ls3df.dll` | `ls3df.dll` (`find_frame`) | searched under flag `0x100000`; no `Game.exe` access |
| +0x220 | clear_color | H | the scene's constructor in `ls3df.dll`, `mission_open_bin`, `gui_mp_person_select_ctor` | `ls3df.dll` (the scene renderer `0x1005ed80`) | the constructor stores (0, 0.5, 0.4), both `Game.exe` writers black |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the camera's constructor in `ls3df.dll` | the camera code's virtual calls, `actor_track_apply_pose_at_clock`, `carcyclopedia_ctor`, `carcyclopedia_tick`, `game_done`, `game_init`, `game_tick`, `gui_menu_execute_modal`, `mission_open_bin`, `mission_restore_settings`, `mission_update_settings`, `recorder_load_replay_file`, `recorder_tick_tracks`, `gui_mp_person_select_ctor`, `camera_apply_desired_pos`, `camera_apply_desired_pos_car`, `camera_begin_mode`, `camera_dialog_stop`, `camera_end_mode`, `camera_free_look`, `camera_free_look_base`, `camera_lock_at`, `camera_lock_at_human_pair`, `camera_pop_mode`, `camera_set_look_to`, `camera_set_sniper_fov`, `camera_tick`, `gui_mp_person_select_tick`, `program_process_command` | §1l |
| +0x04 | refcount | H | `ls3df.dll`, `gui_menu_execute_modal` | the rows of `I3D_frame`, `gui_menu_execute_modal` | inherited |
| +0x140 | fov | H | `ls3df.dll` | `i3d_camera_get_fov_ptr`, `gui_menu_execute_modal`, `camera_push_mode` | its 180/π conversion matches the PS2's (§9) |
| +0x144 | near_range | H | `ls3df.dll` (`set_range`, `0x1000b490`) | `gui_menu_execute_modal`, `camera_push_mode` | the projection is built from `far_range / (far_range - near_range)` |
| +0x148 | far_range | H | `ls3df.dll` (`set_range`, `0x1000b490`) | `gui_menu_execute_modal`, `camera_push_mode`, `game_tick`, `game_recompute_light_cache` | part of the switching distance of the light cache (`structs/lightness.md` §7) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the dummy's constructor in `ls3df.dll` | the frame virtual calls on a dummy, `game_create_easter_egg_detectors`, `human_recompile_death_pos` | §1l |
| +0x140 | bbox_min | H | `i3d_dummy_set_bound_box`, `game_create_easter_egg_detectors` | the `"TANK"` radius of `structs/car.md` §4a, the `~DCC` boxes of `structs/car_extended.md` §5c, `airplane_game_init`, `bridge_game_init`, `detector_create_colls`, `detector_create_dynb_coll` | §1c |
| +0x14c | bbox_max | H | `i3d_dummy_set_bound_box`, `game_create_easter_egg_detectors` | the same, `airplane_game_init`, `bridge_game_init` | §1c |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the sound's constructor in `ls3df.dll` | the sound-frame virtual calls of the `speech_*` and sound-table code, `gui_menu_ctor`, `gui_menu_execute_modal`, `gui_menu_tick`, `bridge_update`, `cartridge_ai_tick`, `dog_ai`, `dog_frame_notify_callback`, `railway_ai`, `railway_game_done`, `railway_game_init`, `railway_on_act_state_changed`, `railway_set_state`, `railway_update`, `railway_update_curve_squeal_sound`, `speech_channel_is_speaking`, `speech_channel_speak_line`, `speech_channel_stop`, `speech_invalidate_channel_for_actor`, `speech_pause_all_channels`, `speech_release_channels`, `speech_release_channels_and_reset_morphs`, `speech_tick_channels`, `engine_shutdown`, `game_load_differences`, `human_do_throw_occupant_from_car`, `mission_close`, `mission_open_bin`, `mission_uninit`, `i3d_cache_sound_create`, `i3d_cache_sound_dtor`, `i3d_sound_cache_dtor`, `mission_carry_caches_clear`, `game_pause_scene_sounds_recursive`, `game_add_hydrant`, `player_ai_walk`, `player_game_done`, `player_do_action_button_on_foot`, `player_start_car_break_in`, `human_shooting`, `program_process_command`, `i3d_cache_sound_open`, `sound_table_construct_sound`, `game_done`, `game_done_intern`, `game_init`, `game_tick_shoot`, `game_new_explosion`, `game_new_fire`, `game_play_3d_sound_by_name`, `game_stop_3d_sound`, `game_play_3d_sound`, `game_clear_effects`, `game_play_all_sounds`, `game_del_all_hydrants`, `airplane_ai_tick`, `airplane_create_sounds`, `airplane_destroy_sounds`, `airplane_play_sound`, `airplane_tick_sounds`, `bridge_ai`, `bridge_game_init`, `bridge_game_done`, `dog_hit`, `dog_create_all_sounds`, `dog_create_sound_slot`, `dog_release_all_sounds`, `dog_stop_sound`, `dog_on_collision`, `pumper_play_sound`, `railway_switch_game_init`, `railway_switch_game_done`, `railway_switch_start_switching`, `wagon_ai`, `wagon_game_init`, `wagon_game_done` | §1l |
| +0x04 | refcount | H | `ls3df.dll`, `i3d_cache_sound_create` | the rows of `I3D_frame`, `game_load_differences`, `human_do_throw_occupant_from_car`, `i3d_cache_sound_create`, `i3d_cache_sound_open`, `player_ai_walk`, `wagon_game_init` | inherited |
| +0x148 | play_priority | H | `speech_channel_speak_line` (`0x80`, before it links the sound) | `ls3df.dll` | the sound's update (`0x10055650`) passes it as the last argument of the `ISND_sound` `play`, whose body (`0x100786e0`) stores it in the voice record and gives it to the DirectSound buffer as the priority |
| +0x160 | source | H | `ls3df.dll` | `i3d_sound_cache_duplicate`, `vehicle_sound_slot_init` (both through `isnd_source_get_file_name`, the file name the source was opened with) | an `ISND_source` (`structs/ls3d_engine.md` §1e); `get_play_time` calls its slot `+0x10` (`0x10055370`) |
| +0x164 | looped | H | `ls3df.dll` | `game_tick`, `game_pause_scene_sounds_recursive` | `game_play_all_sounds` puts it back through `set_loop` (`0x005f42c0`); a looped sound skips the position test of `game_tick` (`0x005e1517`) |
| +0x188 | out_volume | H | `ls3df.dll` | `game_pause_scene_sounds_recursive` | `game_play_all_sounds` puts it back through `set_out_vol` (`0x005f42e8`) |
| +0x18c | volume | H | `ls3df.dll` | `i3d_sound_get_volume_ptr`, `sound_getvolume` (case `0x13f`), `game_tick`, `game_pause_scene_sounds_recursive` | - |
| +0x198 | open_flags | H | `ls3df.dll` | `i3d_sound_cache_duplicate` (the flags of `Open`, with the file name of `source`) | - |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the constructor `create_visual` calls for `'LMAP'` | `program_process_command` (`SETLMLEVEL`) and `program_switch_light_map` (slot `+0xa0`), `mission_open_bin` | §1l |
| +0x21c | active_level | H | `ls3df.dll` (frame slot `+0xa0`, called by `setlmlevel` case `0x1e` and `program_switch_light_map`) | `ls3df.dll` | §7 |
| +0x220 | levels | H | `ls3df.dll` | `i3d_lit_object_get_level_ptr`, `program_switch_light_map`, the `setlmlevel` arm | §7 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | present | H | `ls3df.dll` | `program_switch_light_map`, `program_process_command` (`SETLMLEVEL`) | tested before a switch |
| +0x10 | lod_maps | H | `ls3df.dll` | `ls3df.dll` | ten per record (§1f) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `ls3df.dll` | `glass_shatter_cut_mesh`, `uv_scroll_channel_tick`, the code at `0x004fc8fd`, `rail_glass_game_init`, `debris_prepare_object`, `glass_shatter_merge_settled_shards`, `glass_shatter_prepare_object`, `rail_window_hit`, `vehicle_dtor`, `vehicle_get_save_state_size`, `vehicle_init_deform`, `vehicle_load_state`, `vehicle_prepare_deform_zone`, `vehicle_save_state`, `collision_load_level`, `particle_create`, `rail_window_restore`, `traffic_car_ai`, `program_process_command` | slot 1 `get_lod` (§1l) |
| +0x08 | lod_count | H | `ls3df.dll` | `i3d_mesh_object_get_lod_count_ptr`, `vehicle_get_save_state_size`, `vehicle_init_deform`, `vehicle_load_state`, `vehicle_prepare_deform_zone`, `vehicle_save_state`, `traffic_car_ai` | the loop bound of `GetLOD` at `0x004fc8fd` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `ls3df.dll` | `glass_shatter_cut_mesh`, the code at `0x004fc8fd`, `debris_prepare_object`, `glass_shatter_merge_settled_shards`, `glass_shatter_prepare_object`, `rail_glass_game_init`, `vehicle_deform`, `vehicle_deform_glass`, `vehicle_get_save_state_size`, `vehicle_init_deform`, `vehicle_load_state`, `vehicle_prepare_deform_zone`, `vehicle_save_state`, `collision_load_level`, `particle_create`, `rail_window_hit`, `traffic_car_ai`, `program_process_command` | slots 1 `lock_vertices`, 2 `unlock_vertices`, 5 `get_fgroup` (§1l) |
| +0x08 | vertex_count | H | `ls3df.dll` | `vehicle_get_save_state_size`, `vehicle_save_state`, `vehicle_deform`, `vehicle_init_deform` | the length of the array `lock_vertices` returns; slot 6 of the `ls3df.dll` table reports it, and `count * 0x20` as the byte size |
| +0x0c | vertex_pool | H | `ls3df.dll` | `ls3df.dll` (`lock_vertices`, `unlock_vertices`) | §1h |
| +0x14 | first_vertex | H | `ls3df.dll` | `ls3df.dll` (`lock_vertices`) | `lock_vertices` returns `vertex_pool->locked + vertex_pool->vertex_size * first_vertex` |
| +0x18 | face_group_count | H | `ls3df.dll` | `i3d_mesh_level_get_face_group_count_ptr`, `traffic_car_ai` | the loop bound of `GetFGroup` at `0x004fc8fd` |
| +0x1c | face_groups | H | `ls3df.dll` | `ls3df.dll`, `rail_window_restore` | - |
| +0x3c | flags | M | `glass_shatter_prepare_object`, `glass_shatter_merge_settled_shards` | `glass_shatter_prepare_object`, `glass_shatter_merge_settled_shards` | both read it, clear bit `0x8`, store it back and call the level's slot 10 (`+0x28`); the level is at least `0x40` bytes |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | locked | H | `ls3df.dll` (`lock_vertices` stores the lock pointer, `unlock_vertices` clears it) | `ls3df.dll` (`lock_vertices`) | null while the buffer is unlocked |
| +0x14 | vertex_size | H | `ls3df.dll` | `ls3df.dll` (`lock_vertices`) | the stride `lock_vertices` multiplies `first_vertex` by |
| +0x18 | buffer | H | `ls3df.dll` | `ls3df.dll` (`lock_vertices` calls its `+0x2c`, `unlock_vertices` its `+0x30`) | an `IDirect3DVertexBuffer8`-shaped object |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `ls3df.dll` | `glass_shatter_cut_mesh`, `debris_prepare_object`, `glass_shatter_merge_settled_shards`, `glass_shatter_prepare_object`, `vehicle_deform_glass`, `vehicle_init_deform`, `particle_create`, `rail_window_hit`, `rail_window_restore` | slot 3, which takes no stack argument (§1l) |
| +0x04 | material | H | `ls3df.dll` | `i3d_face_group_get_material_ptr`, `glass_shatter_cut_mesh` (`I3D_material::Duplicate`), `vehicle_prepare_deform_zone`, `glass_shatter_merge_settled_shards`, `particle_create`, `rail_window_hit`, `traffic_car_ai` | - |
| +0x08 | face_count | H | `ls3df.dll` | `glass_shatter_cut_mesh` | - |
| +0x10 | index_pool | H | `ls3df.dll` | `ls3df.dll` (`get_faces`, `unlock_faces`) | §1i |
| +0x18 | first_index | H | `ls3df.dll` | `ls3df.dll` (`get_faces`) | `get_faces` returns `index_pool->locked + 2 * first_index` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | locked | H | `ls3df.dll` (`get_faces` stores the lock pointer, `unlock_faces` clears it) | `ls3df.dll` (`get_faces`) | reused while it is set |
| +0x08 | buffer | H | `ls3df.dll` | `ls3df.dll` (`get_faces` calls its `+0x2c`, `unlock_faces` its `+0x30`) | an `IDirect3DIndexBuffer8`-shaped object |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the constructor `create_visual` calls for `'OBJ_'` | the frame virtual calls on a visual, `rail_window_hit`, `rail_window_restore`, `glass_shatter_break_frame`, `mission_close`, `mission_finish_object_fade_ins`, `mission_tick`, `glass_shatter_merge_settled_shards`, `railway_hit`, `vehicle_init_deform`, `vehicle_load_state`, `car_apply_net_event_msg`, `car_prepare_body_part_dropout`, `car_track_spawn_dropout_part`, `program_process_command`, `vehicle_deform`, `collision_load_level`, `glass_shatter_tick`, `vehicle_cb_enum_deform_zones`, `debris_generate`, `debris_prepare_object`, `glass_shatter_prepare_object`, `mission_fade_in_object`, `game_done_intern`, `game_scratch_recompile`, `car_set_transparency`, `player_set_alpha`, `pedestrian_set_alpha`, `game_init`, `game_lightness_tick`, `game_lightness_apply_recursive` (slot `+0x80`) | §1l |
| +0x1e0 | mesh_object | H | `ls3df.dll` | `i3d_frame_get_mesh_object_ptr` (a `program_process_command` case gated on type 1 and `'OBJ_'`; the uv-scroll chunk `0xAE03` of `mission_open_bin`, gated on type 1 and `'LMAP'` or `'OBJ_'`), `glass_shatter_cut_mesh` (a direct load), `rail_glass_game_init`, `rail_window_hit`, `vehicle_cb_enum_deform_zones`, `collision_load_level`, `glass_shatter_merge_settled_shards`, `traffic_car_ai` | §1j, §8 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the model's constructor in `ls3df.dll` | `actor_duplicate`, `human_change_state`, the model cache, `airplane_create_sounds`, `airplane_destroy_sounds`, `car_explosion`, `car_game_done`, `car_init`, `car_repair_position_on_ground`, `car_set_shadow_receiver_frames`, `car_set_transparency`, `engine_new_mission`, `game_load_city_music_areas`, `game_load_road_blocks`, `game_load_scream_areas`, `game_load_taxi_points`, `game_load_telephones`, `game_load_traffic_signals`, `gui_mp_person_select_ctor`, `gui_mp_person_select_show_model`, `gui_mp_person_select_tick`, `opponent_game_init`, `pedestrian_activate`, `pedestrian_activate_free`, `pedestrian_create_model`, `pedestrian_deactivate`, `pedestrian_destroy_model`, `pedestrian_hit`, `pedestrian_manager_save_game_load`, `pedestrian_set_model`, `pedestrian_tick`, `pedestrian_update_model`, `pedestrian_wave_at_taxi`, `pumper_ai`, `pumper_choose_next_action`, `pumper_game_done`, `pumper_game_init`, `pumper_save_game_load`, `pumper_save_game_save`, `pumper_update`, `railway_game_init`, `vehicle_dtor`, `vehicle_init`, `vehicle_init_axes`, `vehicle_init_lights`, `vehicle_init_parts_and_defaults`, `vehicle_load_state`, `vehicle_prepare_body_colls`, `vehicle_reset`, `vehicle_reset_from_frame`, `vehicle_update_visuals`, `actor_track_apply_key_texture_anim`, `dog_save_game_load`, `human_change_model`, `human_do_change_weapon`, `human_dtor`, `human_force_death`, `human_hit`, `human_pose_validate`, `human_track_apply_key_anim`, `human_track_apply_pose_at_clock`, `railway_dtor`, `human_track_apply_pose_at_time`, `anim_machine_del_extended_anim`, `anim_machine_get_active_anim_time`, `anim_machine_set_anim`, `anim_machine_set_extended_anim`, `anim_machine_stage_blending_tick`, `anim_machine_stop_anims`, `anim_machine_sync_slot_time`, `anim_machine_tick`, `carcyclopedia_ctor`, `carcyclopedia_on_close`, `carcyclopedia_refresh_car`, `game_del_driver_man`, `game_done`, `game_done_intern`, `game_init`, `mission_tick`, `opponent_game_done`, `traffic_car_ai`, `traffic_car_deactivate_element`, `bridge_game_init`, `cache_base_block_open_model`, `car_load_particle_effects`, `crash_obj_create_crash_actors`, `dog_spawn_severed_head`, `engine_shutdown`, `game_load_differences`, `game_new_grenade`, `human_drop_out_items`, `loadsave_savegame_load`, `mission_close`, `mission_uninit`, `particle_manager_create_particle_from_type`, `particle_manager_create_static_particle`, `police_manager_apply_state`, `racing_spawn_winners_scene`, `traffic_car_activate_or_spawn_pursuit_vehicles`, `traffic_car_game_init`, `traffic_car_spawn_mafia_pursuit_car`, `traffic_car_take_over_cruising_car`, `using_object_save_game_load`, `wagon_game_init`, `human_game_done`, `game_add_driver_man`, `mission_open_bin`, `mission_add_anim_model`, `pedestrian_manager_explosion`, `pedestrian_manager_set_visible`, `racing_release_winners_scene`, `traffic_car_activate_elements`, `traffic_car_adopt_car_with_new_driver`, `traffic_car_game_done`, `i3d_cache_model_create`, `i3d_cache_model_dtor`, `i3d_model_cache_dtor`, `traffic_car_release_stolen_car`, `traffic_car_seat_pedestrian_as_driver`, `human_do_throw_occupant_from_car`, `human_game_init`, `human_notify_callback`, `pedestrian_manager_spawn_cop_from_pedestrian`, `pedestrian_spawn_gang_on_hit`, `pumper_panic`, `human_pose_interpolate`, `human_recompile_death_pos`, `human_movement`, `human_die_in_exploding_car`, `speech_channel_set_model`, `program_process_command`, `i3d_cache_model_open`, `cache_base_block_activate_block`, `cache_base_block_deactivate_block`, `cache_base_block_destroy_frame`, `cache_base_block_reset_all_blocks`, `cache_base_block_close`, `cache_base_block_tick`, `game_dying_human_tick` (slot `+0x88`) | §1l |
| +0x04 | refcount | H | `ls3df.dll`, `i3d_cache_model_create` | the rows of `I3D_frame`, `bridge_game_init`, `cache_base_block_open_model`, `car_explosion`, `car_load_particle_effects`, `crash_obj_create_crash_actors`, `dog_spawn_severed_head`, `game_init`, `game_load_differences`, `game_new_grenade`, `human_drop_out_items`, `i3d_cache_model_create`, `i3d_cache_model_open`, `loadsave_savegame_load`, `opponent_game_init`, `particle_manager_create_particle_from_type`, `particle_manager_create_static_particle`, `police_manager_apply_state`, `pumper_game_init`, `racing_spawn_winners_scene`, `railway_game_init`, `traffic_car_activate_or_spawn_pursuit_vehicles`, `traffic_car_game_init`, `traffic_car_spawn_mafia_pursuit_car`, `traffic_car_take_over_cruising_car`, `using_object_save_game_load`, `wagon_game_init` | inherited |
| +0x140 | frames | H | `ls3df.dll` | `actor_save_game_get_size`, `actor_save_game_save`, `cache_base_block_activate_block`, `mission_open_bin` | §1k |
| +0x148 | frame_count | H | `ls3df.dll` | `actor_save_game_get_size`, `actor_save_game_save`, `cache_base_block_activate_block`, `mission_open_bin` | the loop bound of the same walks |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_frame` type 17 in `ls3df.dll` | `car_load_particle_effects`, `vehicle_update_motor_particles`, `vehicle_update_wheel_particles`, `vehicle_update_exhaust_particles`, `vehicle_emit_body_collision_particles`, `vehicle_close_particles` | `set_param` / `get_param` take a parameter index; §1l |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_frame` type 2 in `ls3df.dll` | `vehicle_create_light_projector`, `vehicle_create_special_light_projector`, `game_done`, `game_done_intern`, `game_init`, `vehicle_apply_light_state`, `vehicle_switch_special_projector_texture`, `gui_mp_person_select_ctor`, `gui_mp_person_select_tick`, `vehicle_remove_projector_lights_from_sectors`, `game_add_shoot_light`, `game_recompute_light_cache`, `game_load_differences`, `mission_open_bin` | §1l |
| +0x140 | sectors | H | `ls3df.dll` | `mission_open_bin`, `game_clear_differences` | - |
| +0x144 | sector_capacity | H | `ls3df.dll` | - | - |
| +0x148 | sector_count | H | `ls3df.dll` | `game_clear_differences`, `mission_open_bin` | - |
| +0x14c | sector_growth | H | `ls3df.dll` | - | - |
| +0x154 | light_type | H | `ls3df.dll` (`set_light_type`) | `game_light_cache_collect_recursive` | the light cache takes the kinds 1 and 2 (`structs/lightness.md` §7); `game_init` makes kind 1, the car projectors kind 2, the scene files hold 0 to 5 |
| +0x168 | near_range | H | `ls3df.dll` (`set_range`, `0x100208d0`) | - | no `Game.exe` function reads it |
| +0x16c | far_range | H | `ls3df.dll` (`set_range`, `0x100208d0`) | `game_tick`, `game_recompute_light_cache` | the larger of the two arguments; part of the switching distance of the light cache (`structs/lightness.md` §7) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_frame` type 7 in `ls3df.dll` | `human_change_model`, `human_change_weapon_model`, `human_do_reload`, `human_notify_callback`, `human_repair_weapon_position`, `human_do_change_weapon`, `human_game_done`, `human_game_init` | `add_to_target` / `delete_from_target` attach the weapon models; §1l |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_frame` type 15 in `ls3df.dll` | `game_add_fake_shadow_buffer`, `game_del_frame_for_shadow`, `game_set_frame_for_shadow`, `game_done_intern`, `game_done`, `game_init`, `game_tick`, `game_bind_fake_shadow_buffer` | §1l |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the scene loader in `ls3df.dll` | `game_tick_scream_areas`, `game_tick`, `program_process_command`, `mission_open_bin` | §1l |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_visual` `'PROJ'` in `ls3df.dll` | `game_init`, `game_scratch_add`, `railway_cb_enum_lights`, `vehicle_create_light_projector`, `vehicle_create_special_light_projector`, `vehicle_switch_special_projector_texture`, `game_clear_projectors_for_frame`, `game_create_track_effect`, `game_create_track_effect_with_up`, `game_done`, `game_done_intern`, `game_tick`, `vehicle_apply_light_state`, `vehicle_init_lights`, `vehicle_init_damage`, `game_scratch_delete_from_car`, `game_scratch_recompile` | §1l |
| +0x234 | face_count | M | `ls3df.dll` (the projection, `0x10044c00`) | `game_scratch_add` | the length of the first index list, three 16-bit indices a face; both counts 0 = the projection hit nothing |
| +0x238 | sorted_face_count | M | `ls3df.dll` (the projection, `0x10044c00`) | `game_scratch_add` | the length of the second list, drawn with the distance to the camera as the sort key |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_visual` in `ls3df.dll` | `actor_debustize_frame` (slot 23), `actor_no_shadow_frame` (slot 21), `game_scratch_add`, `particle_type_dtor`, `particle_type_reset`, `speech_channel_speak_line`, `car_set_shadow_receiver_frames`, `mission_open_bin` | §1l |
| +0x140 | void_interface | H | `create_visual` in `ls3df.dll` | `speech_channel_set_human`, `speech_channel_set_model`, `speech_invalidate_channel_for_actor`, `speech_release_channels_and_reset_morphs`, `speech_tick_channels`, `random_morph_set_load_raw` | taken by address as the `this` of its table's calls |
| +0x184 | world_bound_min | M | `I3D_visual::UpdateWBoundProc` in `ls3df.dll` | `scene_accumulate_frame_bounds` | refreshed when bit `0x40000` of `visual_flags` is clear |
| +0x190 | world_bound_max | M | `I3D_visual::UpdateWBoundProc` in `ls3df.dll` | `scene_accumulate_frame_bounds` | the same |
| +0x1d8 | visual_flags | M | `ls3df.dll`, `dog_game_init` | `scene_accumulate_frame_bounds`, `dog_game_init` | bit `0x40000`: the world bound is up to date (`0x00605269`); in a `'PRTB'` visual the same word is `part_flags` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | M | the visual's constructor in `ls3df.dll` | the `speech_*` morph-weight calls, `speech_channel_set_human`, `speech_channel_set_model`, `speech_invalidate_channel_for_actor`, `speech_release_channels_and_reset_morphs`, `speech_tick_channels`, `random_morph_set_load_raw` | the slot order of §1l; `set_weight` takes (group, channel, weight) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_visual` `'PRTB'` in `ls3df.dll` | `particle_begin_phase`, `particle_create`, `particle_dtor`, `particle_release`, `particle_tick` | §1l |
| +0x1d8 | part_flags | M | `particle_create`, `particle_tick`, `human_change_model` | `particle_create`, `particle_tick`, `human_change_model` | bit 2 is set after each change; `particle_create` clears bit 13 |
| +0x1e0 | mesh_object | H | `create_visual` `'PRTB'` in `ls3df.dll` | `particle_create` | `get_lod(0)`, then its face groups |
| +0x214 | alpha | M | `particle_create`, `particle_tick` | `particle_begin_phase`, `particle_tick` | `S_particle.alpha_rate` = (target - alpha) / phase seconds |
| +0x21c | owner_guid | M | `particle_create` | - | the guid argument of `particle_create` |
| +0x220 | blend_flags | M | `particle_create` | `ls3df.dll` | `particle_create` stores `1 << n \| 0x100` as an integer (`0x005a1e38`), n from the emitter record `+0x2c`; the DLL tests bits 0 and 1 to pick the blending and copies bits 0-2 and 9-10 from the emitter |
| +0x270 | use_stored_matrix | M | `particle_create` | `ls3df.dll` | bit 0 of the emitter record `+0xbc`; `add_fgroups` (`0x1003ec30`) copies the matrix to `+0x224` only when it is set, and `render_fgroup` (`0x1003f600`) then uses that copy instead of the frame's |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_frame` type 5 in `ls3df.dll` | `vehicle_add_sounds_to_sectors`, `vehicle_remove_sounds_from_sectors` (slots `+0x58`, `+0x5c`), `vehicle_add_projector_lights_to_sectors`, `vehicle_remove_projector_lights_from_sectors` (`+0x54`), `airplane_create_sounds`, `airplane_destroy_sounds`, `camera_apply_desired_pos`, `camera_set_swing`, `camera_tick`, `engine_new_mission`, `game_load_city_music_areas`, `game_load_road_blocks`, `game_load_scream_areas`, `game_load_taxi_points`, `game_load_telephones`, `game_load_traffic_signals`, `gui_mp_person_select_ctor`, `opponent_game_init`, `pumper_game_init`, `railway_game_init`, `game_load_differences`, `game_tick`, `mission_open_bin`, `game_clear_differences`, `program_process_command`, `scene_fill_sector_bits` (slot `+0x6c`), `game_add_shoot_light` (slot `+0x50`) | the elements of `g_vehicle_sound_sectors_begin` and `g_vehicle_projector_light_sectors_begin` (`structs/vehicle.md` §8a); §1l |
| +0x214 | scene | H | the scene's constructor in `ls3df.dll` | - | the scene the sector belongs to |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_visual` `'LENS'` in `ls3df.dll` | `ls3df.dll` | §1l |
| +0x21c | glow_brightness | M | `mission_open_bin` (chunk `0xB113`) | `draw` | times `+0x234` and 255 = the alpha of the glow |
| +0x220 | glow_size | M | `mission_open_bin` (chunk `0xB112`) | `draw` | times `+0x234` and the size of the picture |
| +0x228 | test_interval | H | `mission_open_bin` (chunk `0xB110`, a float converted to an integer) | `draw` | `draw` tests again once `now - last_test_time` reaches it |
| +0x22c | last_test_time | H | `draw` | `draw` | the time stamp `test_interval` is measured from |
| +0x238 | visibility | H | `draw` | `draw` | 1.0 before each test, 0 when the colour comes back below about 1e-8 |
| +0x248 | transmitted_color | H | `draw` | `draw`, the hit callback `0x100637b0` | (1, 1, 1) before each test; the callback's user pointer |
| +0x254 | fade_in_rate | M | `mission_open_bin` (chunk `0xB115`; stored back unchanged at `0xB116`) | `draw`, `mission_open_bin` | times the time passed, while the flare is seen |
| +0x258 | fade_out_rate | M | `mission_open_bin` (chunk `0xB116`; stored back unchanged at `0xB115`) | `draw`, `mission_open_bin` | the same while it is blocked |
| +0x274 | max_distance | M | `mission_open_bin` (chunk `0xB117`) | `draw` | compared with the distance to the viewpoint; the largest shipped value is 300 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x4`; `actor_reset_placement` calls it after `set_on` and `link_to` |
| +0x04 | set_world_pos | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x8`; DLL body: stores the vector at +0x80 when parent is null |
| +0x08 | set_world_pos_dir | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x10`; DLL body: calls slot 3 (dir, roll), then stores pos at +0x80 |
| +0x0c | set_dir | H | the table at `0x10097958` | not attributed per slot | PC `ret 0xc`; DLL body: normalises a direction (/x/,/y/ tests); called by slots 2, 4 |
| +0x10 | set_world_dir | H | the table at `0x10097958` | not attributed per slot | PC `ret 0xc`; DLL body: parent null -> forwards (dir, roll) to slot 3 |
| +0x14 | tick | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x8`; DLL body: empty ret 8 here; the model override ticks its animation then calls its own +0x18 |
| +0x18 | update | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x4`; DLL body: walks the children, propagates dirty bit 0x2000 |
| +0x1c | set_callback | H | the table at `0x10097958` | not attributed per slot | PC `ret 0xc`; DLL body: (fn, mask), edits callback bits 0x1e00 of +0xac |
| +0x20 | set_property | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x8`; DLL body: frees and replaces the string at +0xc |
| +0x24 | set_on | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x8`; `actor_reset_placement` calls it with false |
| +0x28 | set_name | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x8`; DLL body: compares with the name at +0x100, then replaces it |
| +0x2c | link_to | H | the table at `0x10097958` | not attributed per slot | PC `ret 0xc`; `actor_reset_placement` calls it with (0, 0) |
| +0x30 | get_child | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x8`; DLL string 'I3D_frame::GetChild()' |
| +0x34 | enum_frames | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x14`; DLL body: recursive child walk; the only 4-argument slot |
| +0x38 | find_child_frame | H | the table at `0x10097958` | not attributed per slot | PC `ret 0xc`; DLL body: (name, flags) forwarded to its own +0x34 |
| +0x3c | duplicate | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x8`; the shadow table overrides it with a body that reuses the `I3D_shadow::SetTo()` error text |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x4`; DLL body: __thiscall, deletes when flag bit 0 (MSVC) |
| +0x44 | update_v | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x0`; DLL body `0x10084150`; developer name, §9 |
| +0x48 | save_image | M | the table at `0x10097958` | not attributed per slot | PC `ret 0x0`; DLL body `0x10084150`; developer name, §9 |
| +0x4c | load_image | H | the table at `0x10097958` | not attributed per slot | PC `ret 0x0`; DLL string 'I3D_frame::LoadImage()' |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10099030` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10099030` | not attributed per slot | PC `ret 0x8`; DLL body `0x10057520`; developer name, §9 |
| +0x54 | set_shadow_mode | H | the table at `0x10099030` | not attributed per slot | PC `ret 0x8`; DLL body `0x10057570`; developer name, §9 |
| +0x58 | get_shadow_mode | H | the table at `0x10099030` | not attributed per slot | PC `ret 0x4`; DLL body `0x100575c0`; developer name, §9 |
| +0x5c | set_projector_mode | H | the table at `0x10099030` | not attributed per slot | PC `ret 0x8`; DLL body `0x100575e0`; developer name, §9 |
| +0x60 | get_projector_mode | H | the table at `0x10099030` | not attributed per slot | PC `ret 0x4`; DLL body `0x10057630`; developer name, §9 |
| +0x64 | update_bound_proc | H | the table at `0x10099030` | not attributed per slot | PC `ret 0x4`; DLL body `0x10034730`; developer name, §9 |
| +0x68 | add_fgroups | H | the table at `0x10099030` | not attributed per slot | PC `ret 0x0`, `__thiscall`; the base body is a stub; the object's (`0x100369e0`) returns when the visual has no mesh (`+0x1e0`), refreshes the world bound unless flag `0x40000` is set and measures the bound centre's distance to the camera; the object, lit object, billboard, morph and single mesh each have their own body; developer name from §9 |
| +0x6c | render_fgroup | H | the table at `0x10099030` | not attributed per slot | PC `ret 0x4`, `__thiscall`, one stack argument; the base body is a stub; the object's (`0x10037940`, shared by the morph, single mesh, single morph and lens flare), the lit object's (`0x10028670`) and the billboard's (`0x10007e50`) draw one face group (`SetVertexShader`, `SetStreamSource`, `SetIndices`, `DrawIndexedPrimitive`) and branch on the DLL's single-pass flag; developer name from §9 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | num_levels | M | the table at `+0x140 of every visual` | not attributed per slot | PC `ret 0x4`; slot order (§9) |
| +0x04 | num_regions | M | the table at `+0x140 of every visual` | not attributed per slot | PC `ret 0x4`; slot order (§9) |
| +0x08 | set_weight | M | the table at `+0x140 of every visual` | not attributed per slot | PC `ret 0x10`; slot order (§9) |
| +0x0c | get_weight | M | the table at `+0x140 of every visual` | not attributed per slot | PC `ret 0xc`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10097c28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_light_type | H | the table at `0x10097c28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body writes `+0x154` |
| +0x54 | set_diffuse | H | the table at `0x10097c28` | not attributed per slot | PC `ret 0x10`; its `ls3df.dll` body writes `+0x15c..+0x164` |
| +0x58 | set_diffuse_2 | H | the table at `0x10097c28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body writes the same three floats from a vector |
| +0x5c | set_diffuse_power | H | the table at `0x10097c28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body writes `+0x158` and scales the colour |
| +0x60 | set_mode | H | the table at `0x10097c28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body writes `+0x150` |
| +0x64 | set_range | H | the table at `0x10097c28` | not attributed per slot | PC `ret 0xc`; its `ls3df.dll` body writes `+0x168` and `+0x16c` |
| +0x68 | set_cone | H | the table at `0x10097c28` | not attributed per slot | PC `ret 0xc`; its `ls3df.dll` body writes `+0x170` and `+0x174`, then their cosines |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10097690` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_fov | H | the table at `0x10097690` | not attributed per slot | PC `ret 0x8`; DLL string 'I3D_camera::SetFOV' |
| +0x54 | set_near_fov | H | the table at `0x10097690` | not attributed per slot | PC `ret 0x8`; DLL string 'I3D_camera::SetNearFOV' |
| +0x58 | set_range | H | the table at `0x10097690` | not attributed per slot | PC `ret 0xc`; its `ls3df.dll` body writes `+0x144` and `+0x148` |
| +0x5c | set_near_range | M | the table at `0x10097690` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0x60 | set_ortho_scale | H | the table at `0x10097690` | not attributed per slot | PC `ret 0x8`; DLL string 'I3D_camera::SetOrthoScale' |
| +0x64 | set_orthogonal | M | the table at `0x10097690` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x68 | set_aspect_ratio | M | the table at `0x10097690` | not attributed per slot | PC `ret 0x8`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098e10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | open | H | the table at `0x10098e10` | not attributed per slot | PC `ret 0x14`; DLL body `0x10054a60`; developer name, §9 |
| +0x54 | is_playing | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x58 | set_sound_type | H | the table at `0x10098e10` | not attributed per slot | PC `ret 0x8`; takes an `E_sound_type` (§5c); DLL string 'I3D_sound::SetSoundType' |
| +0x5c | set_range | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x14`; slot order (§9) |
| +0x60 | set_cone | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0x64 | set_out_vol | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x68 | set_volume | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x6c | set_loop | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x70 | set_curr_time | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x74 | set_frequency | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x78 | get_range | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x14`; slot order (§9) |
| +0x7c | get_cone | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0x80 | get_curr_time | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x4`; slot order (§9) |
| +0x84 | get_play_time | H | the table at `0x10098e10` | not attributed per slot | PC `ret 0x4`; DLL body `0x10055370`: 0 without an open sound, else the length in ms from `ISND_source` slot `+0x10` (`0x10079500`: data size / bytes per ms) |
| +0x88 | set_on_2 | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0x8c | set_velocity | H | the table at `0x10098e10` | not attributed per slot | PC `ret 0x10`; DLL body `0x10055240`; developer name, §9 |
| +0x90 | force_update | M | the table at `0x10098e10` | not attributed per slot | PC `ret 0x4`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098a28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | add_light | H | the table at `0x10098a28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body adds to the list at `+0x144` |
| +0x54 | delete_light | H | the table at `0x10098a28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body removes from the list at `+0x144` |
| +0x58 | add_sound | H | the table at `0x10098a28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body adds to the list at `+0x158` |
| +0x5c | delete_sound | H | the table at `0x10098a28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body removes from the list at `+0x158` |
| +0x60 | set_sound_data | H | the table at `0x10098a28` | not attributed per slot | PC `ret 0xc`; its `ls3df.dll` body stores the value at index < `0x16` |
| +0x64 | get_sound_data | H | the table at `0x10098a28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body returns `+0x168 + index * 4` |
| +0x68 | check_point | H | the table at `0x10098a28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body tests the point against the sector's bounds |
| +0x6c | set_group_bits | H | the table at `0x10098a28` | not attributed per slot | PC `ret 0x8`; its `ls3df.dll` body writes `+0x1d4` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x100978c0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | normalize | M | the table at `0x100978c0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098ef0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | add_to_target | M | the table at `0x10098ef0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x54 | delete_from_target | M | the table at `0x10098ef0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x58 | set_target_flags | M | the table at `0x10098ef0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098f90` | not attributed per slot | inherited from `I3D_frame_vtbl` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098100` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | open | H | the table at `0x10098100` | not attributed per slot | PC `ret 0x14`; DLL string 'I3D_model::Open' |
| +0x54 | close | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x4`; slot order (§9) |
| +0x58 | add_frame | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x5c | delete_frame | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x60 | set_animation | H | the table at `0x10098100` | not attributed per slot | PC `ret 0x14`; DLL string 'I3D_model::SetAnimation' |
| +0x64 | get_animation_set | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x68 | stop_animation | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x6c | start_animation | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x70 | set_anim_blend | M | the table at `0x10098100` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0x74 | get_anim_blend | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x78 | set_anim_time | M | the table at `0x10098100` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0x7c | get_anim_time | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x80 | set_anim_options | M | the table at `0x10098100` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0x84 | get_anim_options | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x88 | anim_is_on | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x8c | tick_2 | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x90 | set_pose | H | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; DLL string 'I3D_model::SetPose' |
| +0x94 | set_pose_2 | H | the table at `0x10098100` | not attributed per slot | PC `ret 0xc`; DLL string 'I3D_model::SetPose' |
| +0x98 | set_pose_3 | H | the table at `0x10098100` | not attributed per slot | PC `ret 0xc`; DLL string 'I3D_model::SetPose' |
| +0x9c | set_pose_blend | M | the table at `0x10098100` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0xa0 | set_pose_blend_2 | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0xa4 | get_pose_blend | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x4`; slot order (§9) |
| +0xa8 | reset_all_poses | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x4`; slot order (§9) |
| +0xac | num_interpolators | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x4`; slot order (§9) |
| +0xb0 | get_interpolators | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x4`; slot order (§9); `human_track_apply_key_anim` indexes the result with a count from `num_interpolators` (§1p) |
| +0xb4 | duplicate_hierarchy | M | the table at `0x10098100` | not attributed per slot | PC `ret 0x8`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10097a48` | not attributed per slot | inherited from `I3D_frame_vtbl` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x100990f0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | get_volume_type | M | the table at `0x100990f0` | not attributed per slot | PC `ret 0x4`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x100983b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | build | M | the table at `0x100983b8` | not attributed per slot | PC `ret 0x18`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098898` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_callback_2 | H | the table at `0x10098898` | not attributed per slot | PC `ret 0xc`; (void *, int32_t): engine_init passes `engine_draw_overlay_callback` and 6; DLL body `0x10046c50`; developer name, §9 |
| +0x54 | render | H | the table at `0x10098898` | `engine_game_loop` (once per frame) | PC `ret 0x4`; DLL body: one call handing the scene to the driver's `render` (`+0x1c`, `structs/ls3d_engine.md`); developer name from §9, under the trailing-argument clause of §1l |
| +0x58 | find_frame | H | the table at `0x10098898` | not attributed per slot | PC `ret 0xc`; (char *, uint32_t) -> I3D_frame *: a frame name and a frame-type mask (48 call sites); DLL body `0x10046d50`; developer name, §9 |
| +0x5c | add_frame | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; (I3D_frame *): a frame (7 call sites); DLL body `0x10046dd0`; developer name, §9 |
| +0x60 | delete_frame | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; (I3D_frame *): a frame (2 call sites); DLL body `0x10046f40`; developer name, §9 |
| +0x64 | set_global_color | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10047070`; developer name, §9 |
| +0x68 | get_lightness | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x14`; (S_vector *, I3D_sector *, int32_t, I3D_frame *) -> float: `game_lightness_tick` passes the sample point, its sector, 1 and the shaded frame, the other four callers a point and zeros; DLL body `0x100470b0`; developer name, §9 |
| +0x6c | set_active_camera | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; (I3D_frame *): a frame (3 call sites); DLL body `0x100474f0`; developer name, §9 |
| +0x70 | unmap_screen_point | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x14`; DLL body `0x10047580`; developer name, §9 |
| +0x74 | transform_points | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x10`; DLL body `0x100479b0`; developer name, §9 |
| +0x78 | test_visibility | H | the table at `0x10098898` | not attributed per slot | PC `ret 0xc`; DLL body `0x1004bfc0`; developer name, §9 |
| +0x7c | set_animation | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x14`; DLL body `0x10048c10`; developer name, §9 |
| +0x80 | get_animation_set | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10048cd0`; developer name, §9 |
| +0x84 | stop_animation | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10048d00`; developer name, §9 |
| +0x88 | set_anim_blend | H | the table at `0x10098898` | not attributed per slot | PC `ret 0xc`; DLL body `0x10048d30`; developer name, §9 |
| +0x8c | get_anim_blend | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10048db0`; developer name, §9 |
| +0x90 | set_anim_time | H | the table at `0x10098898` | not attributed per slot | PC `ret 0xc`; DLL body `0x10048df0`; developer name, §9 |
| +0x94 | get_anim_time | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10048e30`; developer name, §9 |
| +0x98 | anim_is_on | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10048e60`; developer name, §9 |
| +0x9c | num_interpolators | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x4`; DLL body `0x10048e90`; developer name, §9 |
| +0xa0 | get_interpolators | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x4`; DLL body `0x10048eb0`; developer name, §9 |
| +0xa4 | add_tick_frame | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10047ae0`; developer name, §9 |
| +0xa8 | delete_tick_frame | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10047ba0`; developer name, §9 |
| +0xac | create_sector | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x4`; DLL body `0x10047c90`; developer name, §9 |
| +0xb0 | get_sector | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x10`; DLL body `0x10047d90`; developer name, §9 |
| +0xb4 | get_sector_2 | H | the table at `0x10098898` | not attributed per slot | PC `ret 0xc`; DLL body `0x10047d20`; developer name, §9 |
| +0xb8 | set_backdrop_range | H | the table at `0x10098898` | not attributed per slot | PC `ret 0xc`; DLL body `0x100483a0`; developer name, §9 |
| +0xbc | set_frame_sector_pos | H | the table at `0x10098898` | not attributed per slot | PC `ret 0xc`; (I3D_frame *, S_vector *): a frame and a point (10 call sites); DLL body `0x10047dd0`; developer name, §9 |
| +0xc0 | open | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x14`; (char *, uint32_t, void *, void *): mission_open: the scene name, flags, a callback, 0; DLL body `0x10047e50`; developer name, §9 |
| +0xc4 | close | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x4`; DLL body `0x10047ee0`; developer name, §9 |
| +0xc8 | test_col_geo1 | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x28`; DLL body: sets up the ray and walks the frame tree through `0x1000ea30` (§8); developer name from §9 |
| +0xcc | test_col_geo | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x2c`; DLL body: the same walk (§8); the lens flare's `draw` calls it (§1k); developer name from §9 |
| +0xd0 | test_col_hierarchy | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x24`; (S_vector *, S_vector *, I3D_frame *, void *, uint32_t, int32_t, int32_t, int32_t): a line test: two vectors, the root of the frame tree to test (NULL returns no hit), the hit record, flags (12 call sites); DLL body: the same walk (§8); developer name from §9 |
| +0xd4 | test_col_sphere | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x20`; DLL body `0x100121b0`; developer name, §9 |
| +0xd8 | test_col_sphere_hierarchy | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x24`; DLL body `0x10014c10`; developer name, §9 |
| +0xdc | test_col_sphere_visual | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x1c`; DLL body `0x10014fc0`; developer name, §9 |
| +0xe0 | sphere_to_sphere_d | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x1c`; DLL body `0x10015520`; developer name, §9 |
| +0xe4 | set_space | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10048430`; developer name, §9 |
| +0xe8 | set_weather_system_param | H | the table at `0x10098898` | not attributed per slot | PC `ret 0xc`; DLL body `0x10049800`; developer name, §9 |
| +0xec | get_weather_system_param | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; DLL body `0x10049f80`; developer name, §9 |
| +0xf0 | weather_system_reset | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x4`; DLL body `0x10048ed0`; developer name, §9 |
| +0xf4 | weather_system_add_dummy | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; (I3D_frame *): railway_set_rain_dummy passes `g_rail_rain_dummy`; DLL body `0x100496e0`; developer name, §9 |
| +0xf8 | weather_system_del_dummy | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x8`; (I3D_frame *): railway_set_rain_dummy and railway_game_done pass `g_rail_rain_dummy`; DLL body `0x10049750`; developer name, §9 |
| +0xfc | weather_system_get_dummy_cnt | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x4`; DLL body `0x100497e0`; developer name, §9 |
| +0x100 | weather_system_get_dummies | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x4`; DLL body `0x100497f0`; developer name, §9 |
| +0x104 | set_viewport | H | the table at `0x10098898` | not attributed per slot | PC `ret 0x14`; DLL body `0x10048520`; developer name, §9 |
| +0x108 | slot_66 | U | the table at `0x10098898` | not attributed per slot | PC `ret 0xc` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10097420` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | build | M | the table at `0x10097420` | not attributed per slot | PC `ret 0x18`; slot order (§9) |
| +0x54 | add_sound | M | the table at `0x10097420` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x58 | delete_sound | M | the table at `0x10097420` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x5c | check_point | M | the table at `0x10097420` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x60 | set_switch_fade_time | M | the table at `0x10097420` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x64 | get_switch_fade_time | M | the table at `0x10097420` | not attributed per slot | PC `ret 0x4`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098ae0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | open | H | the table at `0x10098ae0` | not attributed per slot | PC `ret 0x14`; DLL body `0x1004eed0`; developer name, §9 |
| +0x54 | close | M | the table at `0x10098ae0` | not attributed per slot | PC `ret 0x4`; slot order (§9) |
| +0x58 | set_texture_size | M | the table at `0x10098ae0` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0x5c | set_range | M | the table at `0x10098ae0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x60 | set_max_texture_distance | M | the table at `0x10098ae0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x64 | set_shadow_lock | M | the table at `0x10098ae0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x68 | set_reverse_factor | M | the table at `0x10098ae0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x6c | set_color | M | the table at `0x10098ae0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x70 | set_orthogonal | M | the table at `0x10098ae0` | not attributed per slot | PC `ret 0x8`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10097b88` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | init | H | the table at `0x10097b88` | not attributed per slot | PC `ret 0xc`; DLL body `0x1001fb30`: (height map or file name, bool from_file); builds the 256 patches |
| +0x54 | get_height | H | the table at `0x10097b88` | not attributed per slot | PC `ret 0xc`; DLL body `0x1001ff80`: (x, y): the height-map byte |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x100982e8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_mesh | H | the table at `0x100982e8` | `rail_window_hit`, `rail_window_restore`, `vehicle_cb_enum_deform_zones` | PC `ret 0xc`; (mesh, 0): the deform zones and the rail windows bind a `duplicate`d copy of the frame's own `mesh_object` |
| +0x74 | detach_mesh | H | the table at `0x100982e8` | not attributed per slot | PC `ret 0x4`; DLL string 'I3D_object::DetachMesh' |
| +0x78 | update_vertices | H | the table at `0x100982e8` | not attributed per slot | PC `ret 0x8`; DLL body `0x100359f0`; developer name, §9 |
| +0x7c | update_vertices_2 | H | the table at `0x100982e8` | not attributed per slot | PC `ret 0x4`; DLL body `0x100359c0`; developer name, §9 |
| +0x80 | set_lightness | H | the table at `0x100982e8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10036840`; developer name, §9 |
| +0x84 | set_transparency | H | the table at `0x100982e8` | not attributed per slot | PC `ret 0x8`; DLL body `0x100368c0`; developer name, §9 |
| +0x88 | invalidate_lighting | H | the table at `0x100982e8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10036930`: resets the light stamps of every LOD to -1; the draw code relights when the stamp differs from the sector |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_mesh | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x74 | detach_mesh | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x78 | update_vertices | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x7c | update_vertices_2 | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x80 | set_lightness | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x84 | set_transparency | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x88 | invalidate_lighting | H | the table at `0x10097d10` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x8c | construct | H | the table at `0x10097d10` | not attributed per slot | PC `ret 0x1c`; DLL body `0x100218f0`; developer name, §9 |
| +0x90 | destruct | M | the table at `0x10097d10` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x94 | load | H | the table at `0x10097d10` | not attributed per slot | PC `ret 0x8`; DLL string 'I3D_lit_object::Load' |
| +0x98 | save | M | the table at `0x10097d10` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x9c | set_mode | M | the table at `0x10097d10` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0xa0 | set_active_level | H | the table at `0x10097d10` | not attributed per slot | PC `ret 0x8`; called by `setlmlevel` (case `0x1e`) and `program_switch_light_map` |
| +0xa4 | get_total_lm_memory | M | the table at `0x10097d10` | not attributed per slot | PC `ret 0x4`; slot order (§9) |
| +0xa8 | get_num_rect_infos | M | the table at `0x10097d10` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0xac | get_rect_infos | M | the table at `0x10097d10` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0xb0 | update_lm_from_rect_infos | M | the table at `0x10097d10` | not attributed per slot | PC `ret 0xc`; slot order (§9) |
| +0xb4 | get_rect_info_flags | M | the table at `0x10097d10` | not attributed per slot | PC `ret 0x10`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_mesh | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x74 | detach_mesh | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x78 | update_vertices | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x7c | update_vertices_2 | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x80 | set_lightness | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x84 | set_transparency | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x88 | invalidate_lighting | H | the table at `0x10098c38` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x8c | get_joint_bbox | H | the table at `0x10098c38` | not attributed per slot | PC `ret 0x8`; DLL body `0x10051b90`; developer name, §9 |
| +0x90 | get_vertex_pos | H | the table at `0x10098c38` | not attributed per slot | PC `ret 0x8`; DLL body `0x10052610`; developer name, §9 |
| +0x94 | get_vertex_joint | H | the table at `0x10098c38` | not attributed per slot | PC `ret 0xc`; DLL body `0x100525b0`; developer name, §9 |
| +0x98 | transform_lod_vertices | H | the table at `0x10098c38` | not attributed per slot | PC `ret 0x4`; DLL body `0x100526a0`: recomputes one LOD when its stamp is stale; the morph override applies weights first |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_mesh | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x74 | detach_mesh | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x78 | update_vertices | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x7c | update_vertices_2 | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x80 | set_lightness | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x84 | set_transparency | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x88 | invalidate_lighting | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x8c | get_joint_bbox | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_singlemesh_vtbl` |
| +0x90 | get_vertex_pos | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_singlemesh_vtbl` |
| +0x94 | get_vertex_joint | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_singlemesh_vtbl` |
| +0x98 | transform_lod_vertices | H | the table at `0x10098d28` | not attributed per slot | inherited from `I3D_singlemesh_vtbl` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_mesh | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x74 | detach_mesh | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x78 | update_vertices | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x7c | update_vertices_2 | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x80 | set_lightness | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x84 | set_transparency | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x88 | invalidate_lighting | H | the table at `0x10098208` | not attributed per slot | inherited from `I3D_object_vtbl` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_mesh | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x74 | detach_mesh | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x78 | update_vertices | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x7c | update_vertices_2 | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x80 | set_lightness | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x84 | set_transparency | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x88 | invalidate_lighting | H | the table at `0x100974e0` | not attributed per slot | inherited from `I3D_object_vtbl` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_mesh | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_object_vtbl`: the same function as the object's slot |
| +0x74 | detach_mesh | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_object_vtbl`: the same function as the object's slot |
| +0x78 | update_vertices | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x7c | update_vertices_2 | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x80 | set_lightness | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x84 | set_transparency | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x88 | invalidate_lighting | H | the table at `0x10097588` | not attributed per slot | inherited from `I3D_object_vtbl` |
| +0x8c | draw | H | the table at `0x10097588` | not attributed per slot | PC `ret 0x8`; DLL body: the timed occlusion test through `test_col_geo` and the glow (§1k); developer name from §9 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x100987b8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_texture | M | the table at `0x100987b8` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x74 | set_material | M | the table at `0x100987b8` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x78 | set_orthogonal | M | the table at `0x100987b8` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x7c | set_alpha | M | the table at `0x100987b8` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x80 | set_reverse_factor | M | the table at `0x100987b8` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x84 | set_color | M | the table at `0x100987b8` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x88 | set_mode | M | the table at `0x100987b8` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x8c | set_projector_lock | M | the table at `0x100987b8` | not attributed per slot | PC `ret 0x8`; slot order (§9) |
| +0x90 | make_projection | M | the table at `0x100987b8` | not attributed per slot | PC `ret 0xc`; slot order (§9) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x10098040` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_view_box | H | the table at `0x10098040` | not attributed per slot | PC `ret 0xc`; DLL body `0x100323c0`; developer name, §9 |
| +0x74 | set_color | H | the table at `0x10098040` | not attributed per slot | PC `ret 0x8`; DLL body `0x10030c00`; developer name, §9 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x100984d0` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_texture | H | the table at `0x100984d0` | not attributed per slot | PC `ret 0x8`; DLL body `0x1003c430`; developer name, §9 |
| +0x54 | set_param | H | the table at `0x100984d0` | not attributed per slot | PC `ret 0xc`; DLL string 'I3D_emitor::SetParam' |
| +0x58 | get_param | H | the table at `0x100984d0` | not attributed per slot | PC `ret 0x8`; DLL string 'I3D_emitor::GetParam' |
| +0x5c | reset | H | the table at `0x100984d0` | not attributed per slot | PC `ret 0x4`; DLL body `0x1003cd40`; developer name, §9 |
| +0x60 | kill_elements | H | the table at `0x100984d0` | not attributed per slot | PC `ret 0x4`; DLL body `0x1003dcd0`; developer name, §9 |
| +0x64 | tick_elements | H | the table at `0x100984d0` | not attributed per slot | PC `ret 0x8`; DLL body `0x1003dd20`: calls tick on every element |
| +0x68 | set_elements_on | H | the table at `0x100984d0` | not attributed per slot | PC `ret 0x8`; DLL body `0x1003dd70`: calls set_on on every element |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x10098600` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_mesh | H | the table at `0x10098600` | not attributed per slot | PC `ret 0xc`; DLL body `0x10035880`; developer name, §9 |
| +0x74 | detach_mesh | H | the table at `0x10098600` | not attributed per slot | PC `ret 0x4`; DLL body `0x10035a10`; developer name, §9 |
| +0x78 | update_vertices | H | the table at `0x10098600` | not attributed per slot | PC `ret 0x8`; DLL body `0x100359f0`; developer name, §9 |
| +0x7c | update_vertices_2 | H | the table at `0x10098600` | not attributed per slot | PC `ret 0x4`; DLL body `0x100359c0`; developer name, §9 |
| +0x80 | set_lightness | H | the table at `0x10098600` | not attributed per slot | PC `ret 0x8`; DLL body `0x10036840`; developer name, §9 |
| +0x84 | set_transparency | H | the table at `0x10098600` | not attributed per slot | PC `ret 0x8`; DLL body `0x100368c0`; developer name, §9 |
| +0x88 | invalidate_lighting | H | the table at `0x10098600` | not attributed per slot | PC `ret 0x4`; DLL body `0x10036930`: resets the light stamps of every LOD to -1; the draw code relights when the stamp differs from the sector |
| +0x8c | set_sector | H | the table at `0x10098600` | not attributed per slot | PC `ret 0x8`; DLL body `0x1003fa40`: stores +0x274; the emitter passes the ancestor frame of type 5 it found |
| +0x90 | get_sector | H | the table at `0x10098600` | not attributed per slot | PC `ret 0x4`; DLL body `0x1003fa60`: returns +0x274 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | set_mesh | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_part_base_vtbl` |
| +0x74 | detach_mesh | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_part_base_vtbl` |
| +0x78 | update_vertices | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_part_base_vtbl` |
| +0x7c | update_vertices_2 | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_part_base_vtbl` |
| +0x80 | set_lightness | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_part_base_vtbl` |
| +0x84 | set_transparency | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_part_base_vtbl` |
| +0x88 | invalidate_lighting | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_part_base_vtbl` |
| +0x8c | set_sector | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_part_base_vtbl` |
| +0x90 | get_sector | H | the table at `0x10098558` | not attributed per slot | inherited from `I3D_visual_part_base_vtbl` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x04 | set_world_pos | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x08 | set_world_pos_dir | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x0c | set_dir | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x10 | set_world_dir | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x14 | tick | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x18 | update | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x1c | set_callback | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x20 | set_property | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x24 | set_on | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x28 | set_name | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x2c | link_to | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x30 | get_child | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x34 | enum_frames | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x38 | find_child_frame | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x3c | duplicate | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x40 | scalar_deleting_dtor | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x44 | update_v | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x48 | save_image | M | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x4c | load_image | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_frame_vtbl` |
| +0x50 | set_space | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x54 | set_shadow_mode | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x58 | get_shadow_mode | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x5c | set_projector_mode | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x60 | get_projector_mode | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x64 | update_bound_proc | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x68 | add_fgroups | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x6c | render_fgroup | H | the table at `0x10097ae8` | not attributed per slot | inherited from `I3D_visual_vtbl` |
| +0x70 | init | H | the table at `0x10097ae8` | not attributed per slot | PC `ret 0x14`; DLL body `0x1001f420`: landscape patch (ROAM terrain); not a shadow |
| +0x74 | reset | H | the table at `0x10097ae8` | not attributed per slot | PC `ret 0x0`; DLL body `0x1001f670`: landscape patch (ROAM terrain); not a shadow |
| +0x78 | tessellate | H | the table at `0x10097ae8` | not attributed per slot | PC `ret 0x0`; DLL body `0x1001f740`: landscape patch (ROAM terrain); not a shadow |
| +0x7c | render | H | the table at `0x10097ae8` | not attributed per slot | PC `ret 0x0`; DLL body `0x1001f850`: landscape patch (ROAM terrain); not a shadow |
| +0x80 | compute_variance | H | the table at `0x10097ae8` | not attributed per slot | PC `ret 0x0`; DLL body `0x1001f6b0`: landscape patch (ROAM terrain); not a shadow |
| +0x84 | split | H | the table at `0x10097ae8` | not attributed per slot | PC `ret 0x4`; DLL body `0x1001ed70`: landscape patch (ROAM terrain); not a shadow |
| +0x88 | recurse_tessellate | H | the table at `0x10097ae8` | not attributed per slot | PC `ret 0x20`; DLL body `0x1001eed0`: landscape patch (ROAM terrain); not a shadow |
| +0x8c | recurse_render | H | the table at `0x10097ae8` | not attributed per slot | PC `ret 0x1c`; DLL body `0x1001ef70`: landscape patch (ROAM terrain); not a shadow |
| +0x90 | recurse_compute_variance | H | the table at `0x10097ae8` | not attributed per slot | PC `ret 0x28`; DLL body `0x1001f300`: landscape patch (ROAM terrain); not a shadow |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097fd0` | not attributed per slot | PC `ret 0x4`; DLL body `0x100305b0`; developer name, §9 |
| +0x04 | get_lod | H | the table at `0x10097fd0` | not attributed per slot | PC `ret 0x8`; decoded in `i3d_frame.md` section 8 |
| +0x08 | set_lod | H | the table at `0x10097fd0` | not attributed per slot | PC `ret 0xc`; DLL string 'I3D_mesh_object::SetLOD'; the callers pass (level, index): three set a level at index 0, `vehicle_prepare_deform_zone` clears the levels above 0 with (null, index) |
| +0x0c | duplicate | H | the table at `0x10097fd0` | `rail_window_hit`, `vehicle_cb_enum_deform_zones` | PC `ret 0x8`; (source mesh object); 0 on success, the callers give up otherwise |
| +0x10 | get_info | H | the table at `0x10097fd0` | not attributed per slot | PC `ret 0x8`; DLL body `0x100309b0`: fills size, vertex and face counts and bytes |
| +0x14 | update_bound_volume | H | the table at `0x10097fd0` | not attributed per slot | PC `ret 0x4`; DLL body `0x10030610`; developer name, §9 |
| +0x18 | detach_materials | H | the table at `0x10097fd0` | not attributed per slot | PC `ret 0x4`; DLL body `0x10030910`: detach_material on every face group |
| +0x1c | has_same_vertex_counts | H | the table at `0x10097fd0` | not attributed per slot | PC `ret 0x8`; DLL body `0x10030960`: compares the vertex count of every LOD |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002fe40`; developer name, §9 |
| +0x04 | lock_vertices | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0x8`; decoded in `i3d_frame.md` section 8 |
| +0x08 | unlock_vertices | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0x4`; decoded in `i3d_frame.md` section 8 |
| +0x0c | duplicate | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0x8`; DLL body `0x10030200`; developer name, §9 |
| +0x10 | num_faces | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0x4`; DLL body `0x100303d0`; developer name, §9 |
| +0x14 | get_f_group | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0x8`; decoded in `i3d_frame.md` section 8 |
| +0x18 | get_info | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0x8`; DLL body `0x100303f0`: fills size, vertex and face counts and bytes |
| +0x1c | add_f_group | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0xc`; DLL body `0x10030430`; developer name, §9 |
| +0x20 | set_vertex_mesh | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0xc`; DLL body `0x1002ff90`; developer name, §9 |
| +0x24 | create_vertex_mesh | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0x8`; DLL body `0x100300b0`; developer name, §9 |
| +0x28 | update_bbox | H | the table at `0x10097f9c` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002fee0`; developer name, §9 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | set_material | H | the table at `0x10097f80` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002fb00`; developer name, §9 |
| +0x04 | set_faces | H | the table at `0x10097f80` | not attributed per slot | PC `ret 0xc`; DLL body `0x1002fb30`: create_faces, then copies the indices |
| +0x08 | create_faces | H | the table at `0x10097f80` | not attributed per slot | PC `ret 0x8`; DLL string 'I3D_face_group::CreateFaces' |
| +0x0c | get_faces | H | the table at `0x10097f80` | not attributed per slot | PC `ret 0x4`; DLL body: returns the index pointer (§1i); developer name from §9, under the trailing-argument clause of §1l |
| +0x10 | unlock_faces | H | the table at `0x10097f80` | not attributed per slot | PC `ret 0x4`; DLL body: unlocks the index buffer through its `+0x30` and clears the held pointer (§1i) |
| +0x14 | duplicate | H | the table at `0x10097f80` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002fc90`; developer name, §9 |
| +0x18 | detach_material | H | the table at `0x10097f80` | not attributed per slot | PC `ret 0x4`; DLL string 'I3D_face_group::DetachMaterial' |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | min | H | `actor_get_bound_points_2d` (the ten-float copy), `door_set_open_angle`, `railway_update`, `entity_process_command`, `bottle_game_init`, `detector_create_colls`, `dog_game_init`, `spike_strip_game_init`, `pumper_game_init`, `wagon_game_init` | `actor_get_bound_points_2d`, `door_set_open_angle`, `railway_update`, `entity_process_command`, `human_relocate_box_dropped_in_car`, `i3d_frame_get_bound_points_2d`, `cache_base_block_walk_block_objects`, `game_box_add`, `opponent_test_node_vs_cars`, `door_game_init`, `bottle_game_init`, `detector_update`, `detector_create_colls`, `dog_game_init`, `spike_strip_activate`, `spike_strip_game_init`, `pumper_ai`, `pumper_update`, `wagon_game_init` | the corners are inflated by 0.2 |
| +0x0c | max | H | `actor_get_bound_points_2d` (the ten-float copy), `detector_create_colls`, `spike_strip_game_init` | `actor_get_bound_points_2d`, `entity_process_command`, `human_relocate_box_dropped_in_car`, `i3d_frame_get_bound_points_2d`, `cache_base_block_walk_block_objects`, `game_box_add`, `opponent_test_node_vs_cars`, `door_game_init`, `bottle_game_init`, `detector_update`, `detector_create_colls`, `spike_strip_activate`, `spike_strip_game_init`, `pumper_game_init`, `pumper_ai`, `pumper_update`, `wagon_game_init` | - |
| +0x18 | center | H | `actor_get_bound_points_2d` (the ten-float copy) | `door_ai`, `door_save_game_load`, `door_set_open_angle`, `railway_update`, `game_box_add`, `game_box_recompile_for_car`, `door_game_init`, `spike_strip_activate`, `spike_strip_game_init`, `wagon_save_game_load`, `wagon_game_init`, `wagon_update` | - |
| +0x24 | radius | H | `actor_get_bound_points_2d` (the ten-float copy) | `game_box_add`, `door_game_init`, `dog_game_init`, `pumper_game_init`, `pumper_ai`, `wagon_game_init` | the frame's `bound_radius` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | distance | H | `ls3df.dll` (`test_col_hierarchy`, body `0x10011d30`); by address: `car_hit` (zeroes the record first), `crash_obj_create_crash_actors`, `human_can_enter_car`, `player_ai_car_fire`, `player_ai_drive`, `railway_hit` | `human_collision`, `player_start_car_break_in`, `player_ai_walk`, `game_tick_shoot` | each caller passes the stack record to the scene test |
| +0x04 | normal | H | `ls3df.dll` (`test_col_hierarchy`) | `game_tick_shoot` | normalised in the DLL body |
| +0x10 | face | H | `ls3df.dll` (`test_col_hierarchy`) | - | the hit triangle's indices; 0 for a hit that is not tested per triangle |
| +0x16 | pad_16 | U | - | - | - |
| +0x18 | unk_18 | U | `ls3df.dll` (`test_col_hierarchy`) | - | a dword of the hit face's record; 0 for a hit that is not tested per triangle |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | clear_channel | H | `ls3df.dll` | `human_track_apply_key_anim` | called with 0 or 1; the body `0x1001d0a0` stores 0 in the word at `channel * 0x1c + 0x24`, the track flags the interpolator's tick tests, for one of the 8 channels |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `ls3df.dll` | `human_track_apply_key_anim` | - |
| +0xec | target | M | `ls3df.dll` | `human_track_apply_key_anim` | the reader compares its `+0x104` string with `base` |

## 3. Method family

Coverage: no PS2 method of these classes has a PC function (§9). The tables hold the 34 header
inlines `Game.exe` carries and two free functions, one of them with a PS2 twin; the `Role` cell names the
receiver class where it is not `I3D_frame`. Every row is an out-of-line copy of a header inline,
so a `_ptr` name means the inline returns a reference. The rows from `0x005c82a0` to `0x005c8630`
sit in the `C_program` unit's tail.

### 3a. Construction & destruction

The classes are constructed and destroyed inside `ls3df.dll`; `Game.exe` holds no such code.

### 3b. Accessors

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x004251f0 | `i3d_frame_get_local_position_ptr` | - | - | - | `&position` |
| 0x00528b70 | `i3d_frame_get_parent_ptr` | - | - | - | `&parent`, 30 uses (§6) |
| 0x005c82a0 | `i3d_frame_get_type_ptr` | - | - | - | `&frame_type`, 41 callsites, the busiest in the tail |
| 0x005c8360 | `folded_get_ptr_0x90` | - | - | - | `&scale`, the `GetScale` role; the symbol is ICF-folded and also serves `C_mission` (`&settings`), so the name stays mechanical; 4 callsites in `program_process_command` |
| 0x005c8530 | `i3d_frame_get_child_count_ptr` | - | - | - | `&child_count` |
| 0x005c8560 | `i3d_mesh_level_get_face_group_count_ptr` | - | - | - | `I3D_mesh_level`: `&face_group_count` |
| 0x005c8580 | `i3d_frame_get_tag_ptr` | - | - | - | `&class_tag`, an `E_visual_type *` |
| 0x005c8590 | `i3d_frame_get_mesh_object_ptr` | - | - | - | `I3D_object`: `&mesh_object` (§1j) |
| 0x005c85a0 | `i3d_camera_get_fov_ptr` | - | - | - | `I3D_camera`: `&fov` |
| 0x005c85e0 | `i3d_scene_get_active_camera_ptr` | - | - | - | `I3D_scene`: `&active_camera` |
| 0x005c85f0 | `i3d_scene_get_primary_sector_ptr` | - | - | - | `I3D_scene`: `&primary_sector` |
| 0x005c8630 | `i3d_sound_get_volume_ptr` | - | - | - | `I3D_sound`: `&volume`, called under the frame-type-4 gate |

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x00425200 | `i3d_frame_get_world_position_ptr` | - | - | - | refreshes the world matrix, returns its translation row `+0x40` |
| 0x00425220 | `i3d_frame_get_forward_normalized` | - | - | - | normalises the world matrix's third row `+0x30..+0x38` |
| 0x00453900 | `i3d_frame_build_scaled_rot_matrix` | - | - | - | rebuilds `local_rot` from `rotation` and `scale`; the void sibling of `i3d_frame_get_scaled_rot_matrix_ptr` |
| 0x0045f000 | `i3d_frame_set_position` | - | - | - | writes `position` from one `S_vector`, gated by the write guard of §4 |
| 0x0045f040 | `i3d_frame_set_orientation` | - | - | - | copies 4 dwords into `rotation`, sets flag `0x8` |
| 0x0045f090 | `i3d_frame_get_world_scale` | - | - | - | the **WORLD** scale: `scale` when the frame has no parent, else extracted from the world matrix (§6) |
| 0x004c6b20 | `i3d_frame_set_direction` | - | - | - | `S_matrix::SetDir3` into `local_rot`, then the third rewrite of §4: the matrix is current, the quaternion is not; callers `physical_object_move_wheel`, `camera_apply_desired_pos` |
| 0x004f46c0 | `i3d_frame_get_world_matrix_ptr` | - | - | - | refreshes, returns `&world_matrix` |
| 0x005289c0 | `i3d_frame_get_local_forward_normalized` | - | - | - | the normalised local direction |
| 0x005c82b0 | `i3d_frame_set_position_xyz_ptrs` | - | - | - | writes `position` from three separate `float *` arguments |
| 0x005c8300 | `i3d_frame_set_scale` | - | - | - | writes `scale`, materialising `rotation` first |
| 0x005c8370 | `i3d_frame_get_rotation_ptr` | - | - | - | lazily `S_quat::Make(rotation, local_rot)`, returns `&rotation` |
| 0x005c83a0 | `i3d_frame_get_world_rotation_quat` | - | - | - | copies a quaternion out of the world matrix |
| 0x005c83f0 | `i3d_frame_get_scaled_rot_matrix_ptr` | - | - | - | rebuilds `local_rot` when flag `0x4` is clear, returns it |
| 0x005c8510 | `i3d_frame_is_on` | - | - | - | `flags & 1`, the frame's on state (§4) |
| 0x005c8520 | `i3d_frame_get_name` | - | - | - | `name`, or `g_empty_string` |
| 0x005c8550 | `i3d_face_group_get_material_ptr` | - | - | - | `I3D_face_group`: the material |
| 0x005c8570 | `i3d_mesh_object_get_lod_count_ptr` | - | - | - | `I3D_mesh_object`: the level-of-detail count |
| 0x005c85b0 | `i3d_lit_object_get_level_ptr` | - | - | - | `I3D_lit_object`: `levels + i * 0x38` (§7) |
| 0x005c85d0 | `i3d_frame_get_model_name` | - | - | - | `model_name`, or `g_empty_string`; its one consumer is `actor_duplicate` (case `0xda`) |
| 0x005c8600 | `i3d_scene_set_frame_sector_pos` | - | - | - | `I3D_scene`: forwards to the scene's virtual `SetFrameSectorPos` at slot `+0xbc` |
| 0x00606370 | `i3d_dummy_set_bound_box` | - | - | - | `I3D_dummy`: stores the `0x18`-byte box of scene chunk `0x4050`; its one callsite, in `mission_open_bin`, is guarded on frame type 6 |

### 3d. Free helpers

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x004029c0 | `i3d_frame_get_bound_points_2d` | `GetBoundPoints2D__FRQ23std48vector<9S_vector2,Q23std21allocator<9S_vector2>>P9I3D_frame` | 0x00357130 | CONFIRMED | the free overload: the four world-space corners of a frame's 2D bound rectangle, inflated by 0.7 at mid-height; the footprint helper of the `ai_path_find_spec_node_*` searches |
| 0x00473f90 | `i3d_frame_match_deform_roof` | - | - | - | a frame-enumeration predicate: appends each frame whose property text carries a `[DEFORM_ROOF]` tag to the caller's vector; passed by `car_set_roof_visible`; it reads `property` (§1) |

## 4. The flag word at `+0xac`

The 4-byte enum `E_frame_flags` holds the nine bits as `FRAME_FLAG_ON` … `FRAME_FLAG_TRANSFORM_CHANGED`. It types the word in every
struct that repeats the base fields (the derived frames of §1 and the scene's sector). A bit without a row has no name and is written as a number.

| Bit | Name | Meaning | Evidence |
|---|---|---|---|
| `0x1` | `FRAME_FLAG_ON` | **[H]** on (the frame is shown) | `i3d_frame_is_on` returns it; the script command `frm_ison` (case `0xf`) reports exactly this bit, and the sound-fade case calls frame slot `+0x24` (the slot `frm_seton` uses) with 1 when it is clear |
| `0x4` | `FRAME_FLAG_LOCAL_ROT_VALID` | **[H]** `local_rot` is complete: it holds the current rotation with `scale` multiplied in | `i3d_frame_get_scaled_rot_matrix_ptr` returns early when it is set (`0x005c8468`); `I3D_frame::UpdateWMatrixProc` tests it the same way (`0x1001c60b`) |
| `0x8` | `FRAME_FLAG_ROTATION_VALID` | **[H]** the quaternion `rotation` is current | `i3d_frame_get_rotation_ptr` makes it from the matrix when the bit is clear (`0x005c8379`); set there and by `i3d_frame_set_orientation` |
| `0x10` | `FRAME_FLAG_ROT_MATRIX_VALID` | **[H]** the rows of `local_rot` hold the current rotation, with or without the scale (that is `0x4`) | when it is clear the matrix is made from the quaternion: `i3d_frame_get_local_forward_normalized` (`0x005289cc`), `i3d_frame_get_scaled_rot_matrix_ptr` (`0x005c83f9`); set by `i3d_frame_set_direction`, which writes the matrix |
| `0x20` | `FRAME_FLAG_WORLD_VALID` | **[H]** the world matrix is current | the refresh is done by `I3D_frame::UpdateWMatrixProc` |
| `0x40` | `FRAME_FLAG_BOUND_VALID` | **[H]** the bound volume `+0xb0..+0xd7` is valid | the game calls `I3D_frame::UpdateHRBoundVol` whenever it is clear, at 59 sites in 40 functions |
| `0x80` | `FRAME_FLAG_WRITE_GUARD` | a write guard: the position is not written while it is set | tested by `i3d_frame_set_position` and `i3d_frame_set_position_xyz_ptrs` before writing; the compiler tests it as the sign of the low byte; no code in `Game.exe` sets it |
| `0x100` | `FRAME_FLAG_BOUND_WORLD_VALID` | **[H]** the world bound volume `+0xd8..+0xff` is valid | `I3D_frame::UpdateHRBoundVolW` sets it at its end; the scene's `test_visibility` calls that function when it is clear; the composite rewrites below clear it |
| `0x40000000` | `FRAME_FLAG_TRANSFORM_CHANGED` | **[H]** the local transform changed | every transform setter sets it, with the composite rewrites below; the `update_v` of the visual, the emitter and the mirror drops cached state when `0x40002000` is set |

**Three bits for one rotation.** The frame keeps its rotation twice, as the quaternion `rotation` and in the rows of `local_rot`, and rebuilds
one from the other on demand. The setter that writes one form clears the bit of the other form, so at least one of `0x8` and `0x10` is set.
`i3d_frame_get_scaled_rot_matrix_ptr` shows all cases, and `I3D_frame::UpdateWMatrixProc` has the same steps:

| `0x10` | `0x4` | What is done | Bits set |
|---|---|---|---|
| clear | - | `S_matrix::SetRot3` makes the matrix from the quaternion, then each row is multiplied by `scale` | `0x14` (`0x005c83fd`) |
| set | clear | the matrix is the only current form: when `0x8` is clear `S_quat::Make` first takes the quaternion from it, then each row is multiplied by `scale` | `0xc` (`0x005c848a`) |
| set | set | nothing | - |

A matrix that is current and not scaled yet (`0x10` without `0x4`) comes from `i3d_frame_set_direction` and from
`i3d_frame_get_local_forward_normalized`. `ls3df.dll` sets both bits at once where it writes a matrix with the scale in it
(`0x40000014`, at `0x10032312`, `0x1004d6af` and `0x10057037`). Its constructor (`0x1001a5b0`)
starts a frame with `0x4000003d`: on, with the identity in all forms, all of them current.

Three composite rewrites recur across the engine and are useful as **shared magic constants** when
matching functions across builds:

* `flags & ~(FRAME_FLAG_BOUND_WORLD_VALID|FRAME_FLAG_WORLD_VALID) | FRAME_FLAG_TRANSFORM_CHANGED`,
  `& 0xfffffedf | 0x40000000` — **position changed**
  (`i3d_frame_set_position_xyz_ptrs`, and the whole `C_human` weapon-effect family).
* the same with `FRAME_FLAG_ROT_MATRIX_VALID` and `FRAME_FLAG_LOCAL_ROT_VALID` cleared too and `FRAME_FLAG_ROTATION_VALID` set,
  `& 0xfffffecb | 0x40000008` — **rotation / scale changed**, the quaternion is the current form
  (`i3d_frame_set_scale`, `i3d_frame_set_orientation`, `drop_in_weapon` slot 18).
* the same with `FRAME_FLAG_ROTATION_VALID` and `FRAME_FLAG_LOCAL_ROT_VALID` cleared too and `FRAME_FLAG_ROT_MATRIX_VALID` set,
  `& 0xfffffed3 | 0x40000010` — **direction changed**, the matrix is the current form
  (`i3d_frame_set_direction`, `camera_apply_desired_pos`).

## 5. Frame type and class tag

### 5a. `E_visual_type` — `class_tag`, the class of a visual

A 4-byte enum of FourCC codes: the type of `class_tag`, of the result of `i3d_frame_get_tag_ptr` and of the
argument of the driver's `create_visual` (`structs/ls3d_engine.md`), which writes the code into the new
visual. The names are those of `ls3df.dll`: its function at `0x10019850` returns the string for a code. Only
`I3D_VISUAL_LAND_PATCH` is unknown to it (§9).

| Code | Value | Name | Class |
|---|---|---|---|
| `'SHD'` | `0x444853` | `I3D_VISUAL_SHADOW` | - (`create_visual` refuses it) |
| `'PRTB'` | `0x42545250` | `I3D_VISUAL_PART_BASE` | `I3D_visual_part_base` |
| `'BBRD'` | `0x44524242` | `I3D_VISUAL_BILLBOARD` | billboard |
| `'PRTE'` | `0x45545250` | `I3D_VISUAL_PART_ELEMENT` | `I3D_visual_part_element` |
| `'MRPH'` | `0x4850524d` | `I3D_VISUAL_MORPH` | morph |
| `'PROJ'` | `0x4a4f5250` | `I3D_VISUAL_PROJECTOR` | `I3D_projector` |
| `'SNGM'` | `0x4d474e53` | `I3D_VISUAL_SINGLEMESH` | single mesh, the body of a human |
| `'LMAP'` | `0x50414d4c` | `I3D_VISUAL_LIT_OBJECT` | `I3D_lit_object`, lightmapped (§1e, §7) |
| `'LNDP'` | `0x50444e4c` | `I3D_VISUAL_LAND_PATCH` | `I3D_visual_land_patch`, terrain |
| `'SMMR'` | `0x524d4d53` | `I3D_VISUAL_SINGLEMORPH` | single mesh with face morphs |
| `'MIRR'` | `0x5252494d` | `I3D_VISUAL_MIRROR` | mirror |
| `'LENS'` | `0x534e454c` | `I3D_VISUAL_LENSF` | lens flare |
| `'OBJ_'` | `0x5f4a424f` | `I3D_VISUAL_OBJECT` | `I3D_object`, a plain mesh |

The frame type and this code are tested **together**: `FRAME_VISUAL` and `I3D_VISUAL_OBJECT` is the standard
"is this a plain mesh?" gate (`structs/player.md`, `structs/entity.md`, `mission_open_bin`). The compiler
orders the codes as signed numbers in longer tests (`game_lightness_add`, `game_lightness_apply_recursive`).
A scene file stores the code of each visual; `mission_open_bin` hands it to `create_visual`.

### 5b. The frame types at `+0x110`

**The names come from `ls3df.dll`.** Its frame-type-name function (`0x10019760` in the DLL) is a
jump table indexed by `type − 1` whose arms return the strings `FRAME_VISUAL` … `FRAME_EMITOR`, in
this order: 1 VISUAL · 2 LIGHT · 3 CAMERA · 4 SOUND · 5 SECTOR · 6 DUMMY · 7 TARGET · 8 USER ·
9 MODEL · 10 JOINT · 11 VOLUME · 12 OCCLUDER · 13 SCENE · 14 AREA · 15 SHADOW · 16 LANDSCAPE ·
17 EMITOR.

The 4-byte enum `E_frame_type` holds the 17 values as `FRAME_VISUAL` … `FRAME_EMITOR`. It types this
field and the argument of the driver's `create_frame` (`structs/ls3d_engine.md`).

The rows below are the types the game's own code tests. Three are pinned by a script-VM dispatcher
case that REFUSES to run unless the frame carries the type, which makes the value a guard the
engine itself enforces; the scene-file arms of `mission_open_bin` (`structs/mission.md` §6a) gate
on several more.

| Value | What | How it is established |
|---:|---|---|
| `1` | **VISUAL**, a model / object frame | tested together with the `'OBJ_'` tag (§5a) |
| `2` | **LIGHT** | scene chunk `0x4040` (the light block) is applied only to a type-2 frame |
| `4` | **SOUND** | `sound_getvolume` (dispatcher case `0x13f`) bails unless the type is 4, then reads through `i3d_sound_get_volume_ptr` |
| `5` | **SECTOR** | `ispointinsector` (case `0x13c`) bails unless the type is 5, then calls the frame's own containment vtable slot `+0x68`. `frm_setpos` (case `0xf6`) tests the same value on the PARENT when deciding whether to re-home a frame |
| `6` | **DUMMY**, carries its bounding box (§1c) | `i3d_dummy_set_bound_box` stores it from scene chunk `0x4050` |
| `9` | **MODEL**, a model / driver frame | `actor_duplicate` (case `0xda`) requires it before cloning; the I3D driver is asked for type 9; `mission_actor_cache_store` parks only type-9 frames |
| `0xc` | **OCCLUDER** | scene chunk `0x4083` (a vertex and triangle list) is applied only to a type-12 frame |
| `0xe` | **AREA**, a scripted trigger volume | `ispointinarea` (case `0x13d`) bails unless the type is `0xe`, then calls containment vtable slot `+0x5c` |
| `0x11` | **EMITOR**, a particle emitter (§1k) | `car_load_particle_effects` asks the driver for type 17 for every vehicle particle record (`structs/vehicle.md` §1p) |

A sector and an area are DIFFERENT objects with different containment slots. The shipped scripts
use the area form 36 times and the sector form not at all.

### 5c. `E_sound_type` — the argument of the sound slot `set_sound_type`

A 4-byte enum. `ls3df.dll` (`0x10054e50`) stores the value in the sound at `+0x19c`. The names are this project's; only
the word "ambient" is the DLL's: its messages say that a stereo sound and one that is not opened for 3-D "can be ambient
only", and it then forces the value 3.

| Value | Name | What the DLL does | Where the game sets it |
|---|---|---|---|
| 1 | `SOUND_TYPE_POSITIONAL` | 3-D mode; silent past the range | vehicle sounds, voices: `vehicle_sound_slot_init`, `human_game_init`, `speech_channel_speak_line` |
| 2 | `SOUND_TYPE_CONE` | the same mode; the callers also set a cone (`set_cone`) | `speech_channel_speak_line`, `sound_table_construct_sound` |
| 3 | `SOUND_TYPE_AMBIENT` | no distance test | menu sounds, cutscene lines: `gui_menu_execute_modal`, `speech_channel_speak_line` |

The DLL also knows 0, which switches the sound off; the game never passes it.

## 6. `+0x120` is the PARENT frame pointer

Four readers agree, and no other reading survives all four:

1. **`i3d_frame_get_world_scale` (`0x0045f090`)**: a two-armed branch that only makes sense for a parent.
   `+0x120 == 0` returns `scale` unchanged; `+0x120 != 0` refreshes the world matrix when the `0x20`
   valid bit is clear and extracts the scale out of it. **For a root frame world scale IS local
   scale**, the identity the null arm encodes.
2. **`frm_getparent`, dispatcher case `0x13b`**: the script command the Mafia Script Data
   Reference describes as "returns the parent of child xx" clears its destination register and then
   stores exactly this pointer.
3. **`frm_setpos`, case `0xf6`**: after moving a frame it re-registers it with its sector, but skips
   that whenever `+0x120` is non-null AND the object it points at has frame type != 5. Read as a
   parent this is "a frame parented to a non-sector inherits sector membership from its parent";
   read as anything else it is unexplainable.
3. **`actor_duplicate`, case `0xda`**: passes `*(+0x120)` of the source frame as the *parent*
   argument to the new driver object's vtable slot `+0x2c`.

## 7. The lightmap levels of an `'LMAP'` frame

A type-1 frame tagged `'LMAP'` carries one `S_lmap_level` per lightmap level at `+0x220` and the
index of the active level at `+0x21c` (§1e, §1f). The level is switched through frame slot
`+0xa0`: the script command `setlmlevel` (case `0x1e`) calls it for one frame, or, when its
frame is a sector, `program_switch_light_map` for every lightmapped frame below it. Sectors nested in
that one keep their level. Both test the level's `present` byte before switching; neither tests the level
number against the size of the table.

## 8. The mesh chain reached through `+0x1e0`

`+0x1e0` does not hold a generic "visual". It holds an **`I3D_mesh_object`**, and three one-line
header inlines in the `C_program` tail walk from it down to a material:

```
I3D_object (type 1, tag 'OBJ_' or 'LMAP')
  +0x1e0 -> I3D_mesh_object
              +0x08          lod_count          i3d_mesh_object_get_lod_count_ptr
              virtual 1      GetLOD(int)     -> I3D_mesh_level
              virtual 3      duplicate(I3D_mesh_object *source)
                               +0x08        vertex_count
                               +0x18        face_group_count
                                            i3d_mesh_level_get_face_group_count_ptr
                               +0x1c        face-group list head
                               virtual 1    LockVertices(u32) -> vertex_pool->locked
                                              + vertex_size * first_vertex
                               virtual 2    UnlockVertices()
                               virtual 5    GetFGroup(int) -> I3D_face_group
                                              +0x04  I3D_material *
                                                     i3d_face_group_get_material_ptr
                                              +0x08  face count
                                              virtual 3  get_faces -> index_pool->locked
                                                         + 2 * first_index
                                              virtual 4  unlock_faces
```

**How the classes are established.** `glass_shatter_cut_mesh` walks the identical chain, and its
CONFIRMED twin names every hop (§9). The two counts fall out of `0x004fc8fd`, where each is the loop
bound of the indexed getter it guards.

**The scene's line tests walk the same chain.** `test_col_geo1`, `test_col_geo` and
`test_col_hierarchy` (scene slots `+0xc8`, `+0xcc`, `+0xd0`) store the ray and walk the frame tree
through `0x1000ea30`, which tests each frame's bounds and recurses into its children. For a visual
tagged `'OBJ_'`, `'LMAP'`, `'BBRD'`, `'MRPH'`, `'SNGM'`, `'SMMR'` or `'MIRR'` it tests every
triangle of the chosen level of detail in `0x1000ee40`. The vertices come from `lock_vertices` and
the indices from the face group's `get_faces`, and the triangle loop steps through the vertices as
0x20 bytes (0x18 for `'SNGM'` and `'SMMR'`, whose vertices come from a frame slot instead),
whatever the buffer's `vertex_size`. `lock_vertices` is paired with `unlock_vertices`; `get_faces` is
never followed by `unlock_faces`, so the index buffer stays locked and later calls reuse the held
pointer.

## 9. PC vs PS2

- **The PS2 has no DLLs**, so it compiled LS3D in and its symbol table carries the classes' methods
  in the clear. That is the ONLY place their own method names exist (`basic/artifacts/dll.md`).
- **`I3D_scene::SetFrameSectorPos` ships in two overloads on the PS2**: the 220-byte virtual
  `…FP9I3D_frameRC8S_vector`, which does `GetSector(pos)` then `frame->LinkTo(sector, 1)`, and a
  48-byte inline `…RC8S_vectorRC8S_vector`. The PC's `i3d_scene_set_frame_sector_pos` is the thin
  inline forwarding to the virtual at slot `+0xbc`.
- **`I3D_scene` has a backdrop on the PS2** (`SetBackdropRange__9I3D_sceneFff`). The symbol does
  not say which field holds it; the PC names `I3D_scene+0x214` from the DLL's `Backdrop sector` string (§1a).
- **The FourCC and the frame type are VIRTUALS on the PS2 and plain FIELDS on the PC.** The PS2
  reads them as `(**(code **)(*frame + 0xc))(frame) == 0x5f4a424f`; the PC reads
  `*(frame + 0x1d4)`. A cross-build match in this area must not expect a call on both sides.
- The PS2 pair `SetModelName__9I3D_frame` (384 B) and `ResetModelName__9I3D_frame` (188 B) agrees
  with the `model_name` reading of `+0x154`: the frame carries exactly two name strings and the PS2
  class has exactly two name setters.
- `I3D_frame::GetDir` (380 B), `GetWorldPos` (56 B), `GetWorldDir` (348 B), `UpdateMatrix` (404 B)
  and `UpdateWMatrix` (44 B) are the PS2's own out-of-lined copies of the same header inlines §3
  lists, in a different host unit; no twin is stamped on them.
- **Field deltas for the mesh chain:** PC `face_group + 0x04` is PS2 `face_group + 0x00`, and PC
  `+0x08` (face count) is PS2 `+0x04`, because those classes are non-polymorphic on the PS2 (no
  `__vt__` symbol exists for any of them) and fully virtual on the PC.
- **The PC frame base has 20 slots; `__vt__9I3D_frame` has 29 virtuals.** The PS2 virtuals
  `GetVisualType` and `NumChildren` are fields on the PC (`frame_type`, `child_count`), and
  `SetWorldPosRot`, one `SetWorldPosDir` overload, `SetHRLightness`, `SetHRTransparency`,
  `UpdateHRBoundVolW` (a DLL export on the PC) and the two `Bogus*` virtuals have no PC
  slot. The order differs too: the PC holds `set_world_pos_dir`, `set_dir`, `set_world_dir` where the
  PS2 holds `SetWorldDir`, the two `SetWorldPosDir`, `SetWorldPosRot`, `SetDir`. The `+0x90` call of
  `game_scratch_recompile` is slot 36 of a visual class whose table is that long (§1l).
- **MSVC places overloads differently.** It groups the overloads of one name at the first one's
  position in REVERSE declaration order; the comparison below applies that before comparing.
- **The `+0x140` table of every visual** is the PS2 `I3D_void_interface` (`NumLevels`,
  `NumRegions`, `SetWeight`, `GetWeight`), the same four slots in the same order. On the PS2 the
  four sit inside each visual's own table, right after the frame base.
- **`I3D_shadow` slot 15 is `Duplicate`.** The PS2 `I3D_shadow` overrides `Duplicate` (240 bytes)
  and keeps `SetTo` a non-virtual 8-byte stub; the PC override reuses the `SetTo()` error text.
- **`Open` takes four stack arguments on the PC** (`I3D_shadow`, `I3D_sound`, `I3D_model` slot
  `+0x50`) where the PS2 sound and shadow methods take two; `game_add_fake_shadow_buffer` pushes the
  path and three zeros. The slot is `open` in all three: the DLL bodies carry the strings
  `I3D_sound::Open()` and `I3D_shadow::Open()`.
- **Same-length classes are named slot by slot.** `I3D_sound`, `I3D_shadow` and `I3D_lit_object`
  have as many own slots as their PS2 classes, in the same order. A slot takes the PS2 method name
  at its position when its `ret N` arity equals the method's parameter count; where the arity
  differs, the two bodies were compared: `I3D_sound` slot 20 (`Open`) and slot 35 (`SetVelocity`, three
  floats against one `const S_vector &`) and `I3D_shadow` slot 20 (`Open`). `I3D_lit_object` slot 35
  (`Construct`) takes six arguments on both builds (PC body `0x100218f0`, `ret 0x1c`). The second `SetOn` overload of `I3D_sound` (two
  bools) is `set_on_2`, beside the base's `set_on`.
- **Classes of another length** (`I3D_light`, `I3D_scene`, `I3D_emitor`, `I3D_object` and the meshes) leave
  out PS2 methods and add a few of their own; their slots were matched body against body, not by position
  (the emitter's `kill_elements` sits at another place than the PS2's).
- **`'LNDP'` is `I3D_VISUAL_LAND_PATCH`.** The PS2 type-name lookup returns that name for `0x50444e4c`;
  the PC's lookup does not know the tag. The patch is a landscape terrain patch, not a shadow (§1l).
- `IShow` (`structs/ls3d_engine.md` §5) agrees with the PS2 in its first 21 slots, a COM-style
  interface on both builds.

| PC class | PC table | PC slots | PS2 slots | Own slots |
|---|---|---|---|---|
| `I3D_frame` | `0x10097958` | 20 | 29 | differs (see above) |
| `I3D_light` | `0x10097c28` | 27 | 42 | differs from own slot 5 |
| `I3D_camera` | `0x10097690` | 27 | 36 | own slots match |
| `I3D_sound` | `0x10098e10` | 37 | 46 | same order; arity differs at own slots 0 and 15 |
| `I3D_sector` | `0x10098a28` | 28 | 38 | differs from own slot 8 |
| `I3D_dummy` | `0x100978c0` | 21 | 30 | own slots match |
| `I3D_target` | `0x10098ef0` | 23 | 32 | own slots match |
| `I3D_user` | `0x10098f90` | 20 | 29 | PC-only |
| `I3D_model` | `0x10098100` | 46 | 55 | own slots match |
| `I3D_joint` | `0x10097a48` | 20 | 29 | PC-only |
| `I3D_volume` | `0x100990f0` | 21 | 30 | own slots match |
| `I3D_occluder` | `0x100983b8` | 21 | 30 | own slots match |
| `I3D_scene` | `0x10098898` | 67 | 83 | differs from own slot 1 |
| `I3D_area` | `0x10097420` | 26 | 35 | own slots match |
| `I3D_shadow` | `0x10098ae0` | 29 | 38 | same order; arity differs at own slot 0 |
| `I3D_landscape` | `0x10097b88` | 22 | - | PC-only |
| `I3D_emitor` | `0x100984d0` | 27 | 60 | differs from own slot 4 |
| `I3D_object` | `0x100982e8` | 35 | 51 | differs from own slot 3 |
| `I3D_lit_object` | `0x10097d10` | 46 | 62 | own slots match |
| `I3D_singlemesh` | `0x10098c38` | 39 | 56 | differs from own slot 1 |
| `I3D_singlemorph` | `0x10098d28` | 39 | 64 | differs from own slot 0 |
| `I3D_morph` | `0x10098208` | 35 | 59 | differs from own slot 0 |
| `I3D_billboard` | `0x100974e0` | 35 | 51 | PC-only |
| `I3D_lensflare` | `0x10097588` | 36 | 46 | derives from `I3D_object` on the PC; its one own slot is `Draw` |
| `I3D_projector` | `0x100987b8` | 37 | 54 | own slots match |
| `I3D_mirror` | `0x10098040` | 30 | 48 | differs from own slot 2 |
| `I3D_visual_part_base` | `0x10098600` | 37 | - | PC-only |
| `I3D_visual_part_element` | `0x10098558` | 37 | - | PC-only |
| `I3D_visual_land_patch` | `0x10097ae8` | 37 | - | not compared |
- **`I3D_camera+0x140`** is PS2 `camera+0x120`; **`I3D_sound+0x18c`** is PS2 `frame+0x16c`;
  **`I3D_scene+0x210`** is PS2 `scene+0x1d8`.
- **`I3D_scene` derives from `I3D_frame` (§1a).** The PS2 `I3D_scene` class ships **eight-byte stub
  overrides** of exactly the `I3D_frame` virtuals a scene root has no use for (`LinkTo`, `SetDir`,
  `SetName`, `SetOn`, `Update`, `SetCallback`, `Duplicate`), which is what a derived class that
  suppresses its base's API looks like.
- **Flag bit `0x1` (§4):** the PS2 class's `SetOn__9I3D_frameFb` sets and clears exactly this bit of
  its flag word (PS2 `+0xe0`, the word both builds test for bit `0x20` before `UpdateWMatrixProc`).
- **The lightmap table (§7)** is PS2 `I3D_lit_object`'s: one `0x1c`-byte record per level at
  `+0x214` (the present byte, then three per-LOD lightmap pointers at record `+0x10`), the active
  level at `+0x210`, selected by `SetActiveLevel__14I3D_lit_objectFi` (PS2 vtable slot 58, reached
  on the PC at `+0xa0`). `SwitchLightMap__Q29C_program24S_help_4741C_program_cppFP9I3D_framei` tests
  the same present byte. The PC keeps ten LOD pointers per level where the PS2 keeps three.
- **Three accessors of §3:** the PS2 reaches `i3d_frame_get_child_count_ptr`'s quantity through the
  `GetNumChilds` virtual; `i3d_camera_get_fov_ptr`'s 180/π conversion is the same on both builds;
  the pointer `i3d_scene_get_primary_sector_ptr` returns is passed to the same link virtual as the PS2's
  scene root.
- **The mesh chain (§8) is named from the PS2.** The PS2 `STREAM_CONNECT` arm is an empty stub, but
  `glass_shatter_cut_mesh` walks the identical chain and its PS2 twin `CutMesh__19C_Break_plain_glass…`
  is CONFIRMED, so laying the two side by side names every hop: `GetLOD__15I3D_mesh_objectCFi`,
  `LockVertices__14I3D_mesh_levelFUi`, `GetFGroup__14I3D_mesh_levelFi`, and `I3D_material::Duplicate`
  taking `*(u32 *)fgroup`. The PS2 hands `+0x1e0` to `GetLOD__15I3D_mesh_objectCFi` in the twins of
  `uv_scroll_channel_tick` and `glass_shatter_cut_mesh`, at the same `+0x1e0` on both builds.
- **The scene's line tests are `TestColGeo1`, `TestColGeo` and `TestColHierarchy`**, in consecutive
  slots in the same order on both builds (PC `+0xc8..+0xd0`, PS2 `__vt__9I3D_scene` `+0x104..+0x10c`),
  with the same argument counts (9, 10, 8). Each calls exactly `UpdateWMatrixProc` and the static
  `testSubtree__FP9I3D_frame`, the PC's `0x1000ea30`; both lens-flare draws call `TestColGeo` (PC
  `+0xcc`, PS2 `+0x108`).
- **Scene slot `+0x54` is `Render__9I3D_sceneFb`.** Both bodies are one call handing the scene to the
  driver's `Render__10I3D_driverFP9I3D_sceneb` (PC driver `+0x1c`, PS2 `+0x28`). Both PC slots take one
  argument fewer than the PS2 methods (no `bool`); they take the name under the trailing-argument
  clause of §1l.
- **Visual slots `+0x68` and `+0x6c` are `m_AddFGroups` and `m_RenderFGroup(RENDER_FG_HELP_STRUCT *)`.**
  The PS2 base `I3D_visual` table ends with the two. The overrides agree class by class: the object,
  the billboard and the lit object each override `m_AddFGroups` on the PS2 and `add_fgroups` on the PC;
  the object and the lit object override `m_RenderFGroup` on both, and the morph and the single mesh
  share the object's. The PC billboard carries its own copy of the object's draw where the PS2
  billboard shares it. The PC object's `add_fgroups` opens like `m_AddFGroups__10I3D_objectFv`: no
  mesh, return; flag `0x40000` clear, refresh the bound; then the distance to the camera.
- **`I3D_lensflare` derives from `I3D_object` on the PC and from `I3D_visual` on the PS2.** The PC
  table repeats the object's slots and adds `draw`; the PS2 class adds one virtual at the end of its
  table, `Draw__13I3D_lensflareFb` (one `bool`). Both draws set a visibility to 1.0 and a colour to
  (1, 1, 1), call `TestColGeo` with flags `0x21030000` (PS2) or `0x61030000` (PC) and the colour as the
  user pointer, and test the colour afterwards. PC `visibility` `+0x238` and `transmitted_color`
  `+0x248` are PS2 `+0x1fc` and `+0x210`.
- **`GetFaces__14I3D_face_groupCFUi` is face-group slot `+0x0c`.** Both return 0 for a group with no
  faces and otherwise lock the index buffer with `(0, 0, &ptr, flags)`. The PC adds the group's offset
  into the shared buffer, reuses a held lock and always locks read-only, where the PS2 takes the lock
  flags as its one argument; the PC drops that trailing argument, so the name applies under the
  trailing-argument clause of §1l. The PS2 class has no
  unlock method, so `unlock_faces` (`+0x10`) is the PC's own.
- **Lightmapped levels are rebuilt on the PS2** by `litLod::Create(I3D_mesh_level *, I3D_mesh_object *,
  uint)`, and a PS2 mesh level can carry per-vertex extra data (`GetExtraDataStride`,
  `CreateExtraData`); whether the PC's lit levels use buffers of another vertex size was not checked.

**PS2 methods with no PC function** (grouped by class; counts from the PS2 symbol table's class
column):

| PS2 VA | PS2 method | Why there is no PC function |
|---|---|---|
| - | the 48 methods of `I3D_frame` | the class body is in `ls3df.dll`; `Game.exe` holds only header inlines (§3) |
| - | the 73 methods of `I3D_scene` | the same |
| - | the 14 methods of `I3D_camera` | the same |
| - | the 27 methods of `I3D_sound` | the same |
| - | the 6 methods of `I3D_dummy` | the same |
| - | the 21 methods of `I3D_lit_object` | the same |
| - | the 7 methods of `I3D_mesh_object` | the same |
| - | the 17 methods of `I3D_mesh_level` | the same |
| - | the 6 methods of `I3D_face_group` | the same |
| - | the 14 methods of `I3D_object` | the same |

**`I3D_COLLISION`** (§1n) is the developers' name of the hit record: the PS2 symbol
`TestColHierarchy__9I3D_sceneCFRC8S_vectorRC8S_vectorP9I3D_frameR13I3D_COLLISION...` takes it by
reference as its fourth parameter.

## 10. Related

- `basic/artifacts/dll.md` — what `ls3df.dll` exports and why the class bodies are not in
  `Game.exe`.
- `structs/ls3d_engine.md` — the driver whose factory slots build these frames.
- `structs/actor.md` — `C_actor+0x68` holds the frame.
- `structs/program.md` §8 — the translation unit that hosts most of these inlines.
- `structs/mission.md` — the `I3D_scene` at `C_mission+0x10` and the scene file.
- `basic/artifacts/script-opcode-dispatch.md` — the dispatcher cases that reach these fields.

## 11. Open items

1. **Direct field accesses.** The evidence covers the accessors, the named callers and the direct
   accesses found in the `cache_base_block_*`, `i3d_cache_*` and `speech_*` bodies; a `.text` census
   of direct `I3D_frame` field accesses (they share offsets with many game classes) was not made.
2. **`model_name` and `class_tag` lie beyond the smallest frame.** `create_frame` allocates `0x144`
   bytes for a USER frame and `0x158` for a model, so `+0x154` `model_name` ends exactly at a model's
   last byte and `+0x1d4` `class_tag` lies outside every non-visual frame: both belong to derived
   classes, not to every frame (§1).
3. **Three struct names come from visual-type names**, not from a class name:
   `I3D_visual_part_base` (`'PRTB'`, `I3D_VISUAL_PART_BASE`), `I3D_visual_part_element` (`'PRTE'`,
   `I3D_VISUAL_PART_ELEMENT`) and `I3D_visual_land_patch` (`'LNDP'`, §9).
4. **Scene slot 66 (`+0x108`) has no name.** Its body is empty and takes two arguments. The base's
   `save_image` is [M]: its body is empty too, and the name rests on its place before `load_image`.
5. **`I3D_COLLISION.unk_18`.** It is stored with the hit; what the dword of the face's record means was
   not established.
6. **The vertex size the ray tests assume.** The triangle loop of the scene line tests (§8) steps
   through vertices as 0x20 bytes (0x18 for `'SNGM'` and `'SMMR'`) and never unlocks the index
   buffer; whether any shared buffer holds another vertex size was not measured. In mission
   `MISE11-VILA` a lens flare's occlusion test faulted in that loop on the vertex index 0x4D30, past
   its buffer's memory; the cause is not established.
