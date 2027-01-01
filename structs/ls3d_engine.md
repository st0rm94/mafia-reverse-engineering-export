# `I3D_driver`, `IGraph`, `ISND_driver` — the LS3D engine interfaces

**Created** 2026-12-01 15:23 +0100 · **Modified** 2027-01-01 00:04 +0100

The three engine singletons `Game.exe` talks to, and the classes their factory slots create. All of
them live in **`ls3df.dll`** (`basic/artifacts/dll.md` §4): `Game.exe` holds only a pointer to each
singleton, taken from the DLL exports `I3DGetDriver`, `GetIGraph` and `ISndGetDriver`, and reaches
everything else through their virtual tables. This doc types those tables. The frame classes the
driver creates are in `structs/i3d_frame.md`.

| | |
|---|---|
| PC prefix | - |
| PC kind (`+0x10`) | - |
| PC vtable | `I3D_driver_vtbl` `0x100977d8`, `IGraph_vtbl` `0x10099498`, `ISND_driver_vtbl` `0x10099a00`, and the 11 tables of §1d, all inside `ls3df.dll` |
| PC base class | - |
| PC instance size | - (allocated by `ls3df.dll`) |
| PC constructor | - (inside `ls3df.dll`) |
| PC translation unit | `ls3df.dll` `.text` `[0x10001000, 0x10096325)`; no function of these classes is in `Game.exe` |
| PS2 class | `I3D_driver`, `IGraph`, `ISND_driver`, `IShow`, `ISND_sound`, `ISND_3Dsound`, `ISND_3Dlistener`, `I3D_material`, `I3D_anim_material` (§5) |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

Every object here is opaque to `Game.exe`: the only field it reads is the virtual-table pointer,
except one counter of the driver (`+0x58`, §1a) and the two fields named in §1e.

### 1a. `I3D_driver` — the 3D driver, `g_i3d_driver`

```c
typedef struct I3D_driver {                  // the object I3DGetDriver returns
    /* +0x00 */ I3D_driver_vtbl *vtable;     // [H] the driver's table (§1d)
    /* +0x58 */ int16_t effect_id_counter;  // [H] the next particle-group id
} I3D_driver;
```

`g_i3d_driver` (`0x006f9520`) holds the pointer `I3DGetDriver` returns. The DLL builds the object
once and stores it for the export; its constructor stores the table `0x100977d8`.

### 1b. `IGraph` — the graphics and input system, `g_engine`

```c
typedef struct IGraph {                      // the object GetIGraph returns
    /* +0x00 */ IGraph_vtbl *vtable;         // [H] the table (§1d)
} IGraph;
```

`g_engine` (`0x006f9528`) holds the pointer `engine_init` receives from `GetIGraph`.

### 1c. `ISND_driver` — the sound driver, `g_sound_mgr`

```c
typedef struct ISND_driver {                 // the object ISndGetDriver returns
    /* +0x00 */ ISND_driver_vtbl *vtable;    // [H] the table (§1d)
} ISND_driver;
```

`g_sound_mgr` (`0x006f9524`) holds the pointer `ISndGetDriver` returns; `engine_init` creates the
driver only when sound is enabled.

### 1d. The vtables

One function-pointer struct per table, one field per slot in PC slot order. Every slot is a
`__stdcall` call with `this` pushed first (the DLL mangles its members `QAG` / `QBG`), so the
argument count is the slot body's `ret N` divided by four, minus one; a slot whose body ends in a
plain `ret` is `__thiscall` with no stack argument. A field carries a developer name only when the
class's slot order is the same in both builds (§5) or a single piece of PC evidence pins the slot
(a self-naming string inside the DLL body, the object a factory slot builds, or a `Game.exe` caller)
and the argument count agrees. A slot with no developer name takes a name for what its DLL body does;
a slot whose purpose is not settled is `slot_NN`. Named fields are written in
lower case with underscores, a second overload of one name gets `_2`.

```c
typedef struct I3D_driver_vtbl {        // 39 slots, `ls3df.dll` table `0x100977d8`
    /* +0x00 */ I3D_driver_vt_init *init;                                                 // [H] (uint32_t)
    /* +0x04 */ I3D_driver_vt_close *close;                                               // [H] no stack argument after this
    /* +0x08 */ I3D_driver_vt_tick *tick;                                                 // [H] (int32_t dt_ms)
    /* +0x0c */ I3D_driver_vt_get_tick_time *get_tick_time;                               // [H] no stack argument after this
    /* +0x10 */ I3D_driver_vt_get_stats *get_stats;                                       // [H] (int32_t, void *)
    /* +0x14 */ I3D_driver_vt_set_state *set_state;                                       // [H] (int32_t, int32_t)
    /* +0x18 */ I3D_driver_vt_get_state *get_state;                                       // [H] (int32_t)
    /* +0x1c */ I3D_driver_vt_render *render;                                             // [H] (I3D_scene *): renders a scene (`ret 0x8`)
    /* +0x20 */ I3D_driver_vt_draw_point *draw_point;                                     // [H] (S_vector *, S_vector *, uint32_t)
    /* +0x24 */ I3D_driver_vt_draw_point_2d *draw_point_2d;                               // [H] (int32_t, int32_t, S_vector *, uint32_t)
    /* +0x28 */ I3D_driver_vt_draw_line *draw_line;                                       // [H] (S_vector *, S_vector *, S_vector *, uint32_t)
    /* +0x2c */ I3D_driver_vt_draw_lines *draw_lines;                                     // [H] (S_vector *, uint32_t, uint16_t *, uint32_t, S_vector *, uint32_t, uint32_t)
    /* +0x30 */ I3D_driver_vt_draw_triangles *draw_triangles;                             // [H] (void *, uint32_t, uint16_t *, uint32_t, S_vector *, uint32_t, uint32_t, I3D_text_coor *)
    /* +0x34 */ I3D_driver_vt_draw_text *draw_text;                                       // [H] (S_vector *, char *, uint8_t, float)
    /* +0x38 */ I3D_driver_vt_draw_text_2d *draw_text_2d;                                 // [H] (int32_t, int32_t, char *, uint8_t, float)
    /* +0x3c */ I3D_driver_vt_draw_sprite *draw_sprite;                                   // [H] (S_vector *, I3D_material *, uint8_t, float)
    /* +0x40 */ I3D_driver_vt_draw_box *draw_box;                                         // [H] (I3D_bbox *, S_vector *, S_vector *, uint16_t)
    /* +0x44 */ I3D_driver_vt_draw_sphere *draw_sphere;                                   // [H] (S_matrix *, I3D_bsphere *, S_vector *, uint16_t)
    /* +0x48 */ I3D_driver_vt_create_visual *create_visual;                               // [H] (E_visual_type)
    /* +0x4c */ I3D_driver_vt_create_frame *create_frame;                                 // [H] (E_frame_type)
    /* +0x50 */ I3D_driver_vt_create_material *create_material;                           // [H] no stack argument after this
    /* +0x54 */ I3D_driver_vt_create_anim_material *create_anim_material;                 // [H] no stack argument after this
    /* +0x58 */ I3D_driver_vt_create_triface_array *create_triface_array;                 // [H] (int32_t)
    /* +0x5c */ I3D_driver_vt_create_face_group *create_face_group;                       // [H] () -> I3D_face_group *
    /* +0x60 */ I3D_driver_vt_create_mesh_level *create_mesh_level;                       // [H] no stack argument after this
    /* +0x64 */ I3D_driver_vt_create_mesh *create_mesh;                                   // [H] no stack argument after this
    /* +0x68 */ I3D_driver_vt_create_animation_set *create_animation_set;                 // [H] no stack argument after this
    /* +0x6c */ I3D_driver_vt_create_pose *create_pose;                                   // [H] no stack argument after this
    /* +0x70 */ I3D_driver_vt_create_pose_set *create_pose_set;                           // [H] no stack argument after this
    /* +0x74 */ I3D_driver_vt_frame_type_to_string *frame_type_to_string;                 // [H] (int32_t)
    /* +0x78 */ I3D_driver_vt_visual_type_to_string *visual_type_to_string;               // [H] (int32_t)
    /* +0x7c */ I3D_driver_vt_enum_visual_types *enum_visual_types;                       // [H] (void *, bool)
    /* +0x80 */ I3D_driver_vt_find_frame_fast *find_frame_fast;                           // [H] (I3D_scene *, char *)
    /* +0x84 */ I3D_driver_vt_optimalize_fast_find_data *optimalize_fast_find_data;       // [H] no stack argument after this
    /* +0x88 */ I3D_driver_vt_enum_ff_tree *enum_ff_tree;                                 // [H] (void *, uint32_t)
    /* +0x8c */ I3D_driver_vt_delete_from_scene_tick_list *delete_from_scene_tick_list;   // [H] (I3D_frame *)
    /* +0x90 */ I3D_driver_vt_delete_from_all_shadows *delete_from_all_shadows;           // [H] (I3D_frame *)
    /* +0x94 */ I3D_driver_vt_delete_from_all_targets *delete_from_all_targets;           // [H] (I3D_frame *)
    /* +0x98 */ I3D_driver_vt_slot_38 *slot_38;                                           // [U] 0 stack arguments after this (`ret 0x4`)
} I3D_driver_vtbl;
```

```c
typedef struct I3D_material_vtbl {      // 19 slots, `ls3df.dll` table `0x10097e40`
    /* +0x00 */ I3D_material_vt_release *release;                             // [H] no stack argument after this
    /* +0x04 */ I3D_material_vt_set_ambient *set_ambient;                     // [H] (S_vector *)
    /* +0x08 */ I3D_material_vt_set_diffuse *set_diffuse;                     // [H] (S_vector *)
    /* +0x0c */ I3D_material_vt_set_emissive *set_emissive;                   // [H] (S_vector *)
    /* +0x10 */ I3D_material_vt_set_alpha *set_alpha;                         // [H] (float)
    /* +0x14 */ I3D_material_vt_set_texture *set_texture;                     // [H] (ITexture *)
    /* +0x18 */ I3D_material_vt_duplicate *duplicate;                         // [H] (I3D_material *)
    /* +0x1c */ I3D_material_vt_set_two_sided *set_two_sided;                 // [H] no stack argument after this
    /* +0x20 */ I3D_material_vt_update_texture *update_texture;               // [H] no stack argument after this
    /* +0x24 */ I3D_material_vt_update_env_texture *update_env_texture;       // [H] no stack argument after this
    /* +0x28 */ I3D_material_vt_set_env_texture *set_env_texture;             // [H] (ITexture *, uint32_t, uint32_t, float)
    /* +0x2c */ I3D_material_vt_set_env_texture_2 *set_env_texture_2;         // [H] (ITexture *)
    /* +0x30 */ I3D_material_vt_is_alpha_tested *is_alpha_tested;             // [H] no stack argument after this
    /* +0x34 */ I3D_material_vt_is_animated *is_animated;                     // [H] no stack argument after this
    /* +0x38 */ I3D_material_vt_set_env_type *set_env_type;                   // [H] (uint32_t)
    /* +0x3c */ I3D_material_vt_set_env_mode *set_env_mode;                   // [H] (uint32_t)
    /* +0x40 */ I3D_material_vt_slot_16 *slot_16;                             // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x44 */ I3D_material_vt_set_env_alpha *set_env_alpha;                 // [H] (float)
    /* +0x48 */ I3D_material_vt_scalar_deleting_dtor *scalar_deleting_dtor;   // [H] no stack argument after this
} I3D_material_vtbl;
```

```c
typedef struct I3D_anim_material_vtbl { // 21 slots, `ls3df.dll` table `0x10097e90`
    /* +0x00 */ I3D_anim_material_vt_release *release;                               // [H] no stack argument after this
    /* +0x04 */ I3D_anim_material_vt_set_ambient *set_ambient;                       // [H] (S_vector *)
    /* +0x08 */ I3D_anim_material_vt_set_diffuse *set_diffuse;                       // [H] (S_vector *)
    /* +0x0c */ I3D_anim_material_vt_set_emissive *set_emissive;                     // [H] (S_vector *)
    /* +0x10 */ I3D_anim_material_vt_set_alpha *set_alpha;                           // [H] (float)
    /* +0x14 */ I3D_anim_material_vt_set_texture *set_texture;                       // [H] (ITexture *)
    /* +0x18 */ I3D_anim_material_vt_duplicate *duplicate;                           // [H] (I3D_material *)
    /* +0x1c */ I3D_anim_material_vt_set_two_sided *set_two_sided;                   // [H] no stack argument after this
    /* +0x20 */ I3D_anim_material_vt_update_texture *update_texture;                 // [H] no stack argument after this
    /* +0x24 */ I3D_anim_material_vt_update_env_texture *update_env_texture;         // [H] no stack argument after this
    /* +0x28 */ I3D_anim_material_vt_set_env_texture *set_env_texture;               // [H] 4 stack arguments after this
    /* +0x2c */ I3D_anim_material_vt_set_env_texture_2 *set_env_texture_2;           // [H] (ITexture *)
    /* +0x30 */ I3D_anim_material_vt_is_alpha_tested *is_alpha_tested;               // [H] no stack argument after this
    /* +0x34 */ I3D_anim_material_vt_is_animated *is_animated;                       // [H] no stack argument after this
    /* +0x38 */ I3D_anim_material_vt_set_env_type *set_env_type;                     // [H] (uint32_t)
    /* +0x3c */ I3D_anim_material_vt_set_env_mode *set_env_mode;                     // [H] (uint32_t)
    /* +0x40 */ I3D_anim_material_vt_slot_16 *slot_16;                               // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x44 */ I3D_anim_material_vt_set_env_alpha *set_env_alpha;                   // [H] (float)
    /* +0x48 */ I3D_anim_material_vt_scalar_deleting_dtor *scalar_deleting_dtor;     // [H] no stack argument after this
    /* +0x4c */ I3D_anim_material_vt_set_current_frame *set_current_frame;           // [H] (int32_t)
    /* +0x50 */ I3D_anim_material_vt_set_env_current_frame *set_env_current_frame;   // [H] (int32_t)
} I3D_anim_material_vtbl;
```

```c
typedef struct I3D_animation_set_vtbl { // 15 slots, `ls3df.dll` table `0x100973a0`
    /* +0x00 */ I3D_animation_set_vt_release *release;                     // [H] no stack argument after this
    /* +0x04 */ I3D_animation_set_vt_open *open;                           // [H] 4 stack arguments after this
    /* +0x08 */ I3D_animation_set_vt_get_end_time *get_end_time;           // [H] no stack argument after this
    /* +0x0c */ I3D_animation_set_vt_num_animations *num_animations;       // [H] no stack argument after this
    /* +0x10 */ I3D_animation_set_vt_get_anim_name *get_anim_name;         // [H] 1 stack argument after this
    /* +0x14 */ I3D_animation_set_vt_get_anim_index *get_anim_index;       // [H] (char *name) -> the index of a named track, or below 0
    /* +0x18 */ I3D_animation_set_vt_num_pos_keys *num_pos_keys;           // [H] 1 stack argument after this
    /* +0x1c */ I3D_animation_set_vt_get_pos_key *get_pos_key;             // [H] (uint32_t, uint32_t, int32_t *, S_vector *)
    /* +0x20 */ I3D_animation_set_vt_num_rot_keys *num_rot_keys;           // [H] 1 stack argument after this
    /* +0x24 */ I3D_animation_set_vt_get_rot_key *get_rot_key;             // [H] 4 stack arguments after this
    /* +0x28 */ I3D_animation_set_vt_num_scl_keys *num_scl_keys;           // [H] 1 stack argument after this
    /* +0x2c */ I3D_animation_set_vt_get_scl_key *get_scl_key;             // [H] 4 stack arguments after this
    /* +0x30 */ I3D_animation_set_vt_num_note_keys *num_note_keys;         // [H] (uint32_t, int32_t *)
    /* +0x34 */ I3D_animation_set_vt_get_note_key *get_note_key;           // [H] (uint32_t track, uint32_t key, int32_t *time_ms, int16_t *event_id)
    /* +0x38 */ I3D_animation_set_vt_get_note_key_str *get_note_key_str;   // [H] 4 stack arguments after this
} I3D_animation_set_vtbl;
```

```c
typedef struct I3D_pose_vtbl {          // 9 slots, `ls3df.dll` table `0x10098730`
    /* +0x00 */ I3D_pose_vt_release *release;                     // [H] no stack argument after this
    /* +0x04 */ I3D_pose_vt_reset *reset;                         // [H] no stack argument after this
    /* +0x08 */ I3D_pose_vt_set_pos *set_pos;                     // [H] 1 stack argument after this
    /* +0x0c */ I3D_pose_vt_set_scale *set_scale;                 // [H] 1 stack argument after this
    /* +0x10 */ I3D_pose_vt_set_rot *set_rot;                     // [H] 1 stack argument after this
    /* +0x14 */ I3D_pose_vt_set_rot_absolute *set_rot_absolute;   // [H] 1 stack argument after this
    /* +0x18 */ I3D_pose_vt_set_dir *set_dir;                     // [H] (S_vector *, float)
    /* +0x1c */ I3D_pose_vt_set_dir_or_clear *set_dir_or_clear;   // [H] 2 stack arguments after this
    /* +0x20 */ I3D_pose_vt_set_dir_absolute *set_dir_absolute;   // [H] 2 stack arguments after this
} I3D_pose_vtbl;
```

```c
typedef struct I3D_pose_set_vtbl {      // 4 slots, `ls3df.dll` table `0x10098754`
    /* +0x00 */ I3D_pose_set_vt_release *release;               // [H] no stack argument after this
    /* +0x04 */ I3D_pose_set_vt_add_pose *add_pose;             // [H] 2 stack arguments after this
    /* +0x08 */ I3D_pose_set_vt_delete_pose *delete_pose;       // [H] 1 stack argument after this
    /* +0x0c */ I3D_pose_set_vt_get_pose_name *get_pose_name;   // [H] 1 stack argument after this
} I3D_pose_set_vtbl;
```

```c
typedef struct IGraph_vtbl {            // 71 slots, `ls3df.dll` table `0x10099498`
    /* +0x00 */ IGraph_vt_create_i_show *create_i_show;                               // [H] no stack argument after this
    /* +0x04 */ IGraph_vt_create_i_texture_2 *create_i_texture_2;                     // [H] (char *, char *, uint32_t, ITexture **)
    /* +0x08 */ IGraph_vt_create_i_texture *create_i_texture;                         // [H] no stack argument after this
    /* +0x0c */ IGraph_vt_set_texture *set_texture;                                   // [H] (void *)
    /* +0x10 */ IGraph_vt_get_main_hwnd *get_main_hwnd;                               // [H] no stack argument after this
    /* +0x14 */ IGraph_vt_get_child_hwnd *get_child_hwnd;                             // [H] no stack argument after this
    /* +0x18 */ IGraph_vt_set_app_name *set_app_name;                                 // [H] (char *)
    /* +0x1c */ IGraph_vt_set_app_name_debug *set_app_name_debug;                     // [H] no stack argument after this
    /* +0x20 */ IGraph_vt_get_app_name *get_app_name;                                 // [H] no stack argument after this
    /* +0x24 */ IGraph_vt_add_dlg_hwnd *add_dlg_hwnd;                                 // [H] (void *)
    /* +0x28 */ IGraph_vt_delete_dlg_hwnd *delete_dlg_hwnd;                           // [H] (void *)
    /* +0x2c */ IGraph_vt_process_win_messages *process_win_messages;                 // [H] no stack argument after this
    /* +0x30 */ IGraph_vt_clear *clear;                                               // [H] (uint32_t, float, uint32_t)
    /* +0x34 */ IGraph_vt_begin_scene *begin_scene;                                   // [H] no stack argument after this
    /* +0x38 */ IGraph_vt_end_scene *end_scene;                                       // [H] no stack argument after this
    /* +0x3c */ IGraph_vt_present *present;                                           // [H] no stack argument after this
    /* +0x40 */ IGraph_vt_reset_states *reset_states;                                 // [H] no stack argument after this
    /* +0x44 */ IGraph_vt_set_state *set_state;                                       // [H] (int32_t, uint32_t)
    /* +0x48 */ IGraph_vt_get_state *get_state;                                       // [H] (int32_t)
    /* +0x4c */ IGraph_vt_set_view_port *set_view_port;                               // [H] (D3DVIEWPORT8 *): sets the viewport (§1f)
    /* +0x50 */ IGraph_vt_get_view_port *get_view_port;                               // [H] returns the current viewport (D3DVIEWPORT8 *, §1f)
    /* +0x54 */ IGraph_vt_set_world_matrix *set_world_matrix;                         // [H] (S_matrix *)
    /* +0x58 */ IGraph_vt_draw_primitive_list *draw_primitive_list;                   // [H] (int32_t, uint32_t, void *, int32_t)
    /* +0x5c */ IGraph_vt_draw_indexed_primitive_list *draw_indexed_primitive_list;   // [H] (int32_t, uint32_t, void *, uint32_t, void *, int32_t)
    /* +0x60 */ IGraph_vt_init *init;                                                 // [H] (IGRAPH_INIT_DESC *): copies the init record (§1g)
    /* +0x64 */ IGraph_vt_is_init *is_init;                                           // [H] no stack argument after this
    /* +0x68 */ IGraph_vt_close *close;                                               // [H] no stack argument after this
    /* +0x6c */ IGraph_vt_scrn_sx *scrn_sx;                                           // [H] no stack argument after this
    /* +0x70 */ IGraph_vt_scrn_sy *scrn_sy;                                           // [H] no stack argument after this
    /* +0x74 */ IGraph_vt_bpp *bpp;                                                   // [H] no stack argument after this
    /* +0x78 */ IGraph_vt_get_d3d_format *get_d3d_format;                             // [H] no stack argument after this
    /* +0x7c */ IGraph_vt_get_format_name *get_format_name;                           // [H] (int32_t)
    /* +0x80 */ IGraph_vt_get_image_info *get_image_info;                             // [H] (char *, uint16_t *, uint16_t *, uint8_t *, uint32_t, int32_t *)
    /* +0x84 */ IGraph_vt_save_shot *save_shot;                                       // [H] 3 stack arguments after this
    /* +0x88 */ IGraph_vt_keyboard_init *keyboard_init;                               // [H] (uint32_t)
    /* +0x8c */ IGraph_vt_is_keyboard_init *is_keyboard_init;                         // [H] no stack argument after this
    /* +0x90 */ IGraph_vt_keyboard_close *keyboard_close;                             // [H] no stack argument after this
    /* +0x94 */ IGraph_vt_update_keyboard_data *update_keyboard_data;                 // [H] no stack argument after this
    /* +0x98 */ IGraph_vt_read_key *read_key;                                         // [H] no stack argument after this
    /* +0x9c */ IGraph_vt_read_char *read_char;                                       // [H] no stack argument after this
    /* +0xa0 */ IGraph_vt_is_key_down *is_key_down;                                   // [M] (int32_t scancode) -> bool; `ret 0x8`
    /* +0xa4 */ IGraph_vt_define_keys *define_keys;                                   // [H] (char *, uint32_t)
    /* +0xa8 */ IGraph_vt_read_keys *read_keys;                                       // [H] no stack argument after this
    /* +0xac */ IGraph_vt_key_shift *key_shift;                                       // [H] no stack argument after this
    /* +0xb0 */ IGraph_vt_key_ctrl *key_ctrl;                                         // [H] no stack argument after this
    /* +0xb4 */ IGraph_vt_key_alt *key_alt;                                           // [H] no stack argument after this
    /* +0xb8 */ IGraph_vt_get_shift_keys *get_shift_keys;                             // [H] (bool)
    /* +0xbc */ IGraph_vt_translate_key *translate_key;                               // [H] (uint8_t, uint32_t)
    /* +0xc0 */ IGraph_vt_mouse_init *mouse_init;                                     // [H] (uint32_t)
    /* +0xc4 */ IGraph_vt_is_mouse_init *is_mouse_init;                               // [H] no stack argument after this
    /* +0xc8 */ IGraph_vt_mouse_close *mouse_close;                                   // [H] no stack argument after this
    /* +0xcc */ IGraph_vt_update_mouse_data *update_mouse_data;                       // [H] no stack argument after this
    /* +0xd0 */ IGraph_vt_mouse_rx *mouse_rx;                                         // [H] no stack argument after this
    /* +0xd4 */ IGraph_vt_mouse_ry *mouse_ry;                                         // [H] no stack argument after this
    /* +0xd8 */ IGraph_vt_mouse_rz *mouse_rz;                                         // [H] no stack argument after this
    /* +0xdc */ IGraph_vt_set_mouse_pos *set_mouse_pos;                               // [H] (int32_t, int32_t)
    /* +0xe0 */ IGraph_vt_mouse_x *mouse_x;                                           // [H] no stack argument after this
    /* +0xe4 */ IGraph_vt_mouse_y *mouse_y;                                           // [H] no stack argument after this
    /* +0xe8 */ IGraph_vt_get_mouse_buttons *get_mouse_buttons;                       // [H] no stack argument after this
    /* +0xec */ IGraph_vt_null_timer *null_timer;                                     // [H] no stack argument after this
    /* +0xf0 */ IGraph_vt_get_timer *get_timer;                                       // [H] (uint32_t, uint32_t)
    /* +0xf4 */ IGraph_vt_add_maps_dir *add_maps_dir;                                 // [H] (char *, bool)
    /* +0xf8 */ IGraph_vt_delete_maps_dir *delete_maps_dir;                           // [H] (char *)
    /* +0xfc */ IGraph_vt_clear_map_dirs *clear_map_dirs;                             // [H] no stack argument after this
    /* +0x100 */ IGraph_vt_get_cached_textures *get_cached_textures;                  // [H] no stack argument after this
    /* +0x104 */ IGraph_vt_get_cached_texture_cnt *get_cached_texture_cnt;            // [H] no stack argument after this
    /* +0x108 */ IGraph_vt_get_uncached_textures *get_uncached_textures;              // [H] no stack argument after this
    /* +0x10c */ IGraph_vt_get_uncached_texture_cnt *get_uncached_texture_cnt;        // [H] no stack argument after this
    /* +0x110 */ IGraph_vt_set_gamma_ramp *set_gamma_ramp;                            // [H] (LS3DGAMMARAMP *, uint32_t)
    /* +0x114 */ IGraph_vt_get_gamma_ramp *get_gamma_ramp;                            // [H] (LS3DGAMMARAMP *)
    /* +0x118 */ IGraph_vt_resize_image *resize_image;                                // [H] (int32_t, int32_t, uint32_t, void *, int32_t, int32_t, uint32_t, void *, uint32_t, int32_t)
} IGraph_vtbl;
```

```c
typedef struct IShow_vtbl {             // 29 slots, `ls3df.dll` table `0x100995f8`
    /* +0x00 */ IShow_vt_add_ref *add_ref;                                                           // [H] no stack argument after this
    /* +0x04 */ IShow_vt_release *release;                                                           // [H] no stack argument after this
    /* +0x08 */ IShow_vt_is_init *is_init;                                                           // [H] no stack argument after this
    /* +0x0c */ IShow_vt_open *open;                                                                 // [H] (char *, uint32_t)
    /* +0x10 */ IShow_vt_close *close;                                                               // [H] no stack argument after this
    /* +0x14 */ IShow_vt_play *play;                                                                 // [H] no stack argument after this
    /* +0x18 */ IShow_vt_stop *stop;                                                                 // [H] no stack argument after this
    /* +0x1c */ IShow_vt_pause *pause;                                                               // [H] no stack argument after this
    /* +0x20 */ IShow_vt_set_rect *set_rect;                                                         // [H] (RECT *)
    /* +0x24 */ IShow_vt_get_rect *get_rect;                                                         // [H] (RECT *)
    /* +0x28 */ IShow_vt_get_video_rect *get_video_rect;                                             // [H] (RECT *)
    /* +0x2c */ IShow_vt_get_event *get_event;                                                       // [H] no stack argument after this
    /* +0x30 */ IShow_vt_set_current_pos *set_current_pos;                                           // [H] (uint32_t)
    /* +0x34 */ IShow_vt_get_current_pos *get_current_pos;                                           // [H] (uint32_t *)
    /* +0x38 */ IShow_vt_set_volume *set_volume;                                                     // [H] (float)
    /* +0x3c */ IShow_vt_get_volume *get_volume;                                                     // [H] no stack argument after this
    /* +0x40 */ IShow_vt_get_region_cnt *get_region_cnt;                                             // [H] no stack argument after this
    /* +0x44 */ IShow_vt_get_regions *get_regions;                                                   // [H] no stack argument after this
    /* +0x48 */ IShow_vt_render_current_frame *render_current_frame;                                 // [H] no stack argument after this
    /* +0x4c */ IShow_vt_render_video_until_key_press_or_end *render_video_until_key_press_or_end;   // [H] no stack argument after this
    /* +0x50 */ IShow_vt_get_decoded_frame_num *get_decoded_frame_num;                               // [H] no stack argument after this
    /* +0x54 */ IShow_vt_slot_21 *slot_21;                                                           // [U] 2 stack arguments after this (`ret 0xc`)
    /* +0x58 */ IShow_vt_slot_22 *slot_22;                                                           // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x5c */ IShow_vt_slot_23 *slot_23;                                                           // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x60 */ IShow_vt_slot_24 *slot_24;                                                           // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x64 */ IShow_vt_slot_25 *slot_25;                                                           // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x68 */ IShow_vt_slot_26 *slot_26;                                                           // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x6c */ IShow_vt_slot_27 *slot_27;                                                           // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x70 */ IShow_vt_slot_28 *slot_28;                                                           // [U] 1 stack argument after this (`ret 0x8`)
} IShow_vtbl;
```

```c
typedef struct ITexture_vtbl {          // 15 slots, `ls3df.dll` table `0x10099854`
    /* +0x00 */ ITexture_vt_release *release;                 // [H] no stack argument after this
    /* +0x04 */ ITexture_vt_duplicate *duplicate;             // [H] 1 stack argument after this
    /* +0x08 */ ITexture_vt_create *create;                   // [H] (char *, char *, uint32_t, uint16_t, uint16_t, uint16_t)
    /* +0x0c */ ITexture_vt_is_loaded *is_loaded;             // [H] no stack argument after this
    /* +0x10 */ ITexture_vt_close *close;                     // [H] no stack argument after this
    /* +0x14 */ ITexture_vt_reload *reload;                   // [H] no stack argument after this
    /* +0x18 */ ITexture_vt_lock *lock;                       // [H] (RECT *, uint32_t *, uint16_t)
    /* +0x1c */ ITexture_vt_unlock *unlock;                   // [H] no stack argument after this
    /* +0x20 */ ITexture_vt_add_dirty_rect *add_dirty_rect;   // [H] no stack argument after this
    /* +0x24 */ ITexture_vt_preload *preload;                 // [H] no stack argument after this
    /* +0x28 */ ITexture_vt_fill *fill;                       // [H] (RECT *, uint32_t, uint16_t)
    /* +0x2c */ ITexture_vt_draw_stretched *draw_stretched;   // [H] 8 stack arguments after this
    /* +0x30 */ ITexture_vt_draw *draw;                       // [H] 2 stack arguments after this
    /* +0x34 */ ITexture_vt_save_to_tga *save_to_tga;         // [H] (int32_t)
    /* +0x38 */ ITexture_vt_slot_14 *slot_14;                 // [U] 0 stack arguments after this (`ret 0x4`)
} ITexture_vtbl;
```

```c
typedef struct ISND_driver_vtbl {       // 15 slots, `ls3df.dll` table `0x10099a00`
    /* +0x00 */ ISND_driver_vt_init *init;                           // [M] (void *)
    /* +0x04 */ ISND_driver_vt_init_2 *init_2;                       // [M] (void *, int32_t, int32_t, int32_t, uint32_t)
    /* +0x08 */ ISND_driver_vt_close *close;                         // [M] no stack argument after this
    /* +0x0c */ ISND_driver_vt_is_init *is_init;                     // [M] no stack argument after this
    /* +0x10 */ ISND_driver_vt_init_buffer *init_buffer;             // [M] (int32_t, int32_t, int32_t)
    /* +0x14 */ ISND_driver_vt_set_volume *set_volume;               // [M] (float)
    /* +0x18 */ ISND_driver_vt_get_caps *get_caps;                   // [M] (void *)
    /* +0x1c */ ISND_driver_vt_create_source *create_source;         // [M] (void *)
    /* +0x20 */ ISND_driver_vt_create_source *create_source_2;       // [H] no stack argument after this
    /* +0x24 */ ISND_driver_vt_create_sound *create_sound;           // [M] (void *)
    /* +0x28 */ ISND_driver_vt_create_sound *create_sound_2;         // [M] no stack argument after this
    /* +0x2c */ ISND_driver_vt_create_3d_sound *create_3d_sound;     // [M] (void *)
    /* +0x30 */ ISND_driver_vt_create_3d_sound *create_3d_sound_2;   // [H] no stack argument after this
    /* +0x34 */ ISND_driver_vt_create_listener *create_listener;     // [M] (void *)
    /* +0x38 */ ISND_driver_vt_create_listener *create_listener_2;   // [H] no stack argument after this
} ISND_driver_vtbl;
```

```c
typedef struct ISND_source_vtbl {       // 8 slots, `ls3df.dll` table `0x10099b08`
    /* +0x00 */ ISND_source_vt_release *release;               // [H] no stack argument after this
    /* +0x04 */ ISND_source_vt_open *open;                     // [H] (char *, uint32_t)
    /* +0x08 */ ISND_source_vt_close *close;                   // [H] no stack argument after this
    /* +0x0c */ ISND_source_vt_is_open *is_open;               // [H] no stack argument after this
    /* +0x10 */ ISND_source_vt_get_play_time *get_play_time;   // [H] no stack argument after this
    /* +0x14 */ ISND_source_vt_get_format *get_format;         // [H] (S_wave_format *)
    /* +0x18 */ ISND_source_vt_lock *lock;                     // [H] 1 stack argument after this
    /* +0x1c */ ISND_source_vt_unlock *unlock;                 // [H] no stack argument after this
} ISND_source_vtbl;
```

```c
typedef struct ISND_sound_vtbl {        // 16 slots, `ls3df.dll` table `0x10099a80`
    /* +0x00 */ ISND_sound_vt_release *release;                   // [M] no stack argument after this
    /* +0x04 */ ISND_sound_vt_open *open;                         // [M] (void *, uint32_t)
    /* +0x08 */ ISND_sound_vt_close *close;                       // [M] no stack argument after this
    /* +0x0c */ ISND_sound_vt_play *play;                         // [M] (void *, uint32_t)
    /* +0x10 */ ISND_sound_vt_play *play_2;                       // [M] (void *, uint32_t)
    /* +0x14 */ ISND_sound_vt_stop *stop;                         // [M] no stack argument after this
    /* +0x18 */ ISND_sound_vt_get_curr_time *get_curr_time;       // [M] no stack argument after this
    /* +0x1c */ ISND_sound_vt_set_curr_time *set_curr_time;       // [M] (uint32_t)
    /* +0x20 */ ISND_sound_vt_set_volume *set_volume;             // [M] (float)
    /* +0x24 */ ISND_sound_vt_set_volume_log *set_volume_log;     // [M] (float)
    /* +0x28 */ ISND_sound_vt_set_volume_log *set_volume_log_2;   // [M] (float)
    /* +0x2c */ ISND_sound_vt_set_frequency *set_frequency;       // [M] (float)
    /* +0x30 */ ISND_sound_vt_set_panning *set_panning;           // [M] (float)
    /* +0x34 */ ISND_sound_vt_is_playing *is_playing;             // [M] no stack argument after this
    /* +0x38 */ ISND_sound_vt_get_source *get_source;             // [M] no stack argument after this
    /* +0x3c */ ISND_sound_vt_dt *dt;                             // [M] no stack argument after this
} ISND_sound_vtbl;
```

```c
typedef struct ISND_3Dsound_vtbl {      // 23 slots, `ls3df.dll` table `0x10099958`
    /* +0x00 */ ISND_sound_vt_release *release;                   // [M] no stack argument after this
    /* +0x04 */ ISND_sound_vt_open *open;                         // [M] (void *, uint32_t)
    /* +0x08 */ ISND_sound_vt_close *close;                       // [M] no stack argument after this
    /* +0x0c */ ISND_sound_vt_play *play;                         // [M] (void *, uint32_t)
    /* +0x10 */ ISND_sound_vt_play *play_2;                       // [M] (void *, uint32_t)
    /* +0x14 */ ISND_sound_vt_stop *stop;                         // [M] no stack argument after this
    /* +0x18 */ ISND_sound_vt_get_curr_time *get_curr_time;       // [M] no stack argument after this
    /* +0x1c */ ISND_sound_vt_set_curr_time *set_curr_time;       // [M] (uint32_t)
    /* +0x20 */ ISND_sound_vt_set_volume *set_volume;             // [M] (float)
    /* +0x24 */ ISND_sound_vt_set_volume_log *set_volume_log;     // [M] (float)
    /* +0x28 */ ISND_sound_vt_set_volume_log *set_volume_log_2;   // [M] (float)
    /* +0x2c */ ISND_sound_vt_set_frequency *set_frequency;       // [M] (float)
    /* +0x30 */ ISND_sound_vt_set_panning *set_panning;           // [M] (float)
    /* +0x34 */ ISND_sound_vt_is_playing *is_playing;             // [M] no stack argument after this
    /* +0x38 */ ISND_sound_vt_get_source *get_source;             // [M] no stack argument after this
    /* +0x3c */ ISND_sound_vt_dt *dt;                             // [M] no stack argument after this
    /* +0x40 */ ISND_3Dsound_vt_is_3d_init *is_3d_init;           // [M] no stack argument after this
    /* +0x44 */ ISND_3Dsound_vt_set_pos *set_pos;                 // [M] (S_vector *)
    /* +0x48 */ ISND_3Dsound_vt_set_dir *set_dir;                 // [M] (S_vector *)
    /* +0x4c */ ISND_3Dsound_vt_set_velocity *set_velocity;       // [M] (S_vector *)
    /* +0x50 */ ISND_3Dsound_vt_set_distances *set_distances;     // [M] (float, float)
    /* +0x54 */ ISND_3Dsound_vt_set_cone *set_cone;               // [M] (float, float)
    /* +0x58 */ ISND_3Dsound_vt_set_out_volume *set_out_volume;   // [M] (float)
} ISND_3Dsound_vtbl;
```

```c
typedef struct ISND_3Dlistener_vtbl {   // 12 slots, `ls3df.dll` table `0x100998e8`
    /* +0x00 */ ISND_3Dlistener_vt_add_ref *add_ref;                           // [H] no stack argument after this
    /* +0x04 */ ISND_3Dlistener_vt_release *release;                           // [H] no stack argument after this
    /* +0x08 */ ISND_3Dlistener_vt_set_pos *set_pos;                           // [H] (S_vector *)
    /* +0x0c */ ISND_3Dlistener_vt_set_dir *set_dir;                           // [H] (S_vector *, S_vector *)
    /* +0x10 */ ISND_3Dlistener_vt_set_velocity *set_velocity;                 // [H] (S_vector *)
    /* +0x14 */ ISND_3Dlistener_vt_set_distance_factor *set_distance_factor;   // [H] (float)
    /* +0x18 */ ISND_3Dlistener_vt_set_doppler_factor *set_doppler_factor;     // [H] (float)
    /* +0x1c */ ISND_3Dlistener_vt_set_rolloff_factor *set_rolloff_factor;     // [H] (float)
    /* +0x20 */ ISND_3Dlistener_vt_set_eax_property *set_eax_property;         // [H] (int32_t, uint32_t)
    /* +0x24 */ ISND_3Dlistener_vt_set_eax3_property *set_eax3_property;       // [H] (uint32_t, void *, uint32_t)
    /* +0x28 */ ISND_3Dlistener_vt_get_eax3_property *get_eax3_property;       // [H] (uint32_t, void *, uint32_t, uint32_t *)
    /* +0x2c */ ISND_3Dlistener_vt_update *update;                             // [H] no stack argument after this
} ISND_3Dlistener_vtbl;
```

### 1e. `I3D_material`, `I3D_pose`, `ITexture`, `IShow`, `ISND_source` — objects of the factory slots

The DLL allocates these objects. `Game.exe` reads the rotation of an `I3D_pose`, the file name of an
`ISND_source` and the reference count and the flags of an `I3D_material`, whose typedef ends behind them
(the object is larger); of the others it reads no field but the table pointer, so their size is not known
here and each of their typedefs holds the table pointer alone. `create_pose` allocates `0x38` bytes; the fields of `I3D_pose` are read off its
constructor (`0x10043ba0`) and the setters of its table (§2) in `ls3df.dll`.

```c
typedef struct I3D_material {                // the head of the object create_material builds
    /* +0x00 */ I3D_material_vtbl *vtable;   // [H] the material's table (§1d)
    /* +0x04 */ int32_t  ref_count;          // [H] 1 at creation; release frees the object at 0
    /* +0x08 */ uint32_t flags;              // [M] 1 at creation; 0x4000000 = an I3D_anim_material
} I3D_material;
```

```c
typedef struct I3D_pose {                    // the object of the pose table (§4), 0x38 bytes
    /* +0x00 */ I3D_pose_vtbl *vtable;       // [H] the pose's table (§1d)
    /* +0x04 */ int32_t  ref_count;          // [H] 1 at creation; release frees the object at 0
    /* +0x08 */ char    *name;               // [M] owned string, freed by release
    /* +0x0c */ uint32_t flags;              // [H] parts in use: 1 position, 2 scale, 4 rotation added, 8 rotation replaced
    /* +0x10 */ S_vector position;           // [H] set_pos
    /* +0x1c */ S_vector scale;              // [H] set_scale
    /* +0x28 */ S_quat   rotation;           // [H] set_rot, set_dir
} I3D_pose;
```

```c
typedef struct ITexture {                    // the object create_i_texture builds
    /* +0x00 */ ITexture_vtbl *vtable;       // [H] the texture's table (§1d)
} ITexture;
```

```c
typedef struct IShow {                       // the object create_i_show builds
    /* +0x00 */ IShow_vtbl *vtable;          // [H] the media player's table (§1d)
} IShow;
```

```c
typedef struct ISND_source {                 // the object create_source_2 builds, 0x4c bytes
    /* +0x00 */ ISND_source_vtbl *vtable;    // [H] the source's table (§1d)
    /* +0x04 */ int32_t  refcount;           // [H] 1 at creation; release frees the object at 0
    /* +0x0c */ C_string file_name;          // [H] the file the source was opened with
} ISND_source;
```

An `ISND_source` holds the data of one opened sound file. A sound frame points to its source
(`I3D_sound.source`, `structs/i3d_frame.md` §1d), and `isnd_source_get_file_name` returns the text of
`file_name`. `create_source_2` (`0x10077610`) allocates `0x4c` bytes, the constructor is `0x10079060`; the
destructor (`0x100790b0`) drops the reference on the string's block. The other bytes are used inside
`ls3df.dll` only.

`IShow` is the media player the game opens videos and streamed music with: the entries of
`C_game`'s media vector (`S_i_show.show`, `structs/game.md`) and `g_recorder_stream`, the stream that
follows the recorder clock.

### 1f. `D3DVIEWPORT8` — the viewport record of `IGraph` slots 19 and 20

`set_view_port` (body `0x1006adf0`) copies the six dwords into the driver's cache and passes the cache to
the Direct3D 8 device's `SetViewport` (device table `+0xa0`); `get_view_port` (body `0x1006ae30`)
returns the cache's address. `Game.exe` builds the record on the stack: `gui_set_clip_rect` clamps a
rectangle to the display mode (`scrn_sx` / `scrn_sy`) and installs it, `hud_render_all` saves the
current viewport, sets the radar rectangle and restores the saved one, and `gui_menu_execute_modal`
saves and restores it around a screen's own scene.

```c
typedef struct D3DVIEWPORT8 {                // 24 bytes, the Direct3D 8 viewport record
    /* +0x00 */ uint32_t x;                  // [H] left edge in pixels
    /* +0x04 */ uint32_t y;                  // [H] top edge in pixels
    /* +0x08 */ uint32_t width;              // [H] width in pixels
    /* +0x0c */ uint32_t height;             // [H] height in pixels
    /* +0x10 */ float    min_z;              // [H] depth range start; every caller stores 0.0
    /* +0x14 */ float    max_z;              // [H] depth range end; every caller stores 1.0
} D3DVIEWPORT8;
```

### 1g. `IGRAPH_INIT_DESC` — the init record of `IGraph` slot 24

`engine_init` zeroes the record on its stack, fills it from the `g_ls3d_setup` block and passes it to
`init` (body `0x1006ae40`), which copies all 0x38 bytes into a global of the DLL before it opens
the window and the device. The DLL calls `error_callback` through the wrapper at `0x100685f0` with a
result code, a level and a text; after a level above 2 the wrapper exits the process (`exit(-1)`).

```c
typedef struct IGRAPH_INIT_DESC {                // 0x38 bytes, the record IGraph slot 24 copies
    /* +0x00 */ HINSTANCE module_instance;       // [H] the game's module instance
    /* +0x04 */ int32_t   adapter_index;         // [H] the display adapter, from g_ls3d_setup
    /* +0x08 */ RECT      window_rect;           // [H] windowed main window: left, top, width, height
    /* +0x18 */ RECT      child_window_rect;     // [H] the child render window when flags bit 0x80
    /* +0x28 */ uint8_t   bits_per_pixel;        // [H] colour depth; the DLL tests 16 and 32
    /* +0x29 */ uint8_t   refresh_rate;          // [H] display refresh rate
    /* +0x2c */ uint32_t  flags;                 // [H] mode bits from the g_ls3d_setup switches
    /* +0x30 */ void     *menu;                  // [H] HMENU of the window; the DLL loads one when NULL
    /* +0x34 */ IGraph_error_cb *error_callback; // [H] engine_igraph_error_callback
} IGRAPH_INIT_DESC;
```

## 2. Field evidence

The writer of every vtable slot is the table itself, inside the DLL; `Game.exe` calls through the
`vtable` member without naming the slot, so readers are not attributed per slot. The Notes give each
slot body's `ret N` and the evidence for its name.

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the driver's constructor in `ls3df.dll` | 222 `Game.exe` calls through `g_i3d_driver`, 149 of them `create_frame`, `mission_init`, `player_ai_walk`, `player_ai`, `player_do_action_button_on_foot`, `player_set_sniper_mode`, `player_start_car_break_in`, `speech_channel_speak_line`, `human_drop_out_items`, `using_object_save_game_load`, `program_process_command`, `i3d_anim_cache_create_new`, `i3d_model_cache_create_new`, `i3d_sound_cache_create_new`, `particle_create`, `particle_manager_create_particle_from_type`, `particle_manager_create_static_particle`, `cache_base_block_open_model`, `cache_base_block_activate_block`, `mission_update_settings`, `mission_restore_settings`, `engine_init`, `engine_shutdown`, `mission_tick`, `engine_set_wbuffer`, `game_create_easter_egg_detectors`, `game_done`, `game_init`, `game_new_explosion`, `game_new_fire`, `game_new_grenade`, `game_play_3d_sound_by_name`, `game_add_fake_shadow_buffer`, `game_add_frame_for_shadow`, `game_load_differences`, `game_add_hydrant`, `opponent_game_init`, `racing_spawn_winners_scene`, `airplane_create_sounds`, `bridge_game_init`, `bridge_set_steamboat_figures`, `dog_spawn_severed_head`, `dog_create_all_sounds`, `dog_create_sound_slot`, `dropout_init`, `grenade_ai_tick`, `bendable_plant_game_init`, `pumper_game_init`, `pumper_init_sound`, `pumper_panic`, `seagull_flock_game_init`, `railway_switch_game_init`, `wagon_game_init` | §1d |
| +0x58 | effect_id_counter | H | `particle_effect_init`, `ls3df.dll` (the emitter code) | `particle_effect_init`, `ls3df.dll` (the emitter code) | `particle_effect_init` takes the value as `C_particle_effect.engine_id` and stores it plus one (`structs/particle.md`); the DLL's emitter code post-increments the same field for its own ids; the id is the particle's `owner_guid`, by which the particle batch sorts |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the `IGraph` constructor in `ls3df.dll` | the `g_engine` calls of the input, render and texture code, `program_process_command`, `cache_base_block_open`, `sound_table_construct_sound`, `compass_activate`, `game_save_game_load`, `game_media_create`, `load_progress_callback`, `engine_init`, `engine_shutdown`, `win_message_box`, `engine_new_mission`, `engine_game_loop`, `engine_igraph_error_callback`, `engine_main`, `game_done`, `game_init`, `race_game_loop` | §1d |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the sound driver's constructor in `ls3df.dll` | the `g_sound_mgr` calls of the sound code, `engine_init`, `engine_shutdown`, `mission_open`, `mission_tick`, `game_init` | §1d |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | init | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; DLL body `0x100158d0`; developer name, §5 |
| +0x04 | close | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10015a90`; developer name, §5 |
| +0x08 | tick | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; (int32_t): mission_tick passes the frame time `dt_ms`; DLL body `0x100158a0`; developer name, §5 |
| +0x0c | get_tick_time | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; DLL body `0x100158c0`; developer name, §5 |
| +0x10 | get_stats | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0xc`; DLL body `0x10015b10`; developer name, §5 |
| +0x14 | set_state | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0xc`; DLL string `I3D_driver::SetState`; 62 state numbers, none with a name in the DLL. By the Direct3D call of its body `0x10015b80`: 2 the mip filter, 3 the depth test on or off, 4 W-buffer (1) or Z-buffer (0), 7 dithering |
| +0x18 | get_state | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; DLL string `I3D_driver::GetState` |
| +0x1c | render | H | the table at `0x100977d8` | the scene's `render` (`+0x54`, `structs/i3d_frame.md`), once per frame from `engine_game_loop` | PC `ret 0x8`; (I3D_scene *): renders a scene; developer name from `structs/i3d_frame.md` §9, under the trailing-argument clause of its §1l |
| +0x20 | draw_point | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x10`; DLL body `0x10016800`; developer name, §5 |
| +0x24 | draw_point_2d | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x14`; DLL body `0x10016a30`; developer name, §5 |
| +0x28 | draw_line | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x14`; DLL body `0x10016c60`; developer name, §5 |
| +0x2c | draw_lines | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x20`; DLL body `0x10016eb0`; developer name, §5 |
| +0x30 | draw_triangles | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x24`; DLL body `0x10017130`; developer name, §5 |
| +0x34 | draw_text | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x14`; DLL body `0x100176c0`; developer name, §5 |
| +0x38 | draw_text_2d | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x18`; DLL body `0x10017b70`; developer name, §5 |
| +0x3c | draw_sprite | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x14`; DLL body `0x10018120`; developer name, §5 |
| +0x40 | draw_box | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x14`; DLL body `0x100184d0`; developer name, §5 |
| +0x44 | draw_sphere | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x14`; DLL body `0x10018af0`; developer name, §5 |
| +0x48 | create_visual | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; DLL string `I3D_driver::CreateVisual`; its FourCC switch builds the visual classes |
| +0x4c | create_frame | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; its frame-type switch builds the frame classes (section 5b types 2-17) |
| +0x50 | create_material | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; builds the object of I3D_material table |
| +0x54 | create_anim_material | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10018f30`; developer name, §5 |
| +0x58 | create_triface_array | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10018fb0`; developer name, §5 |
| +0x5c | create_face_group | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; builds and returns the object of the table with 'I3D_face_group::' strings |
| +0x60 | create_mesh_level | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; builds the object of the `I3D_mesh_level` table |
| +0x64 | create_mesh | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; builds the object of the table with 'I3D_mesh_object::SetLOD' |
| +0x68 | create_animation_set | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; builds the object of the table with 'I3D_animation_set::' |
| +0x6c | create_pose | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10019150`; developer name, §5 |
| +0x70 | create_pose_set | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; DLL body `0x100191b0`; developer name, §5 |
| +0x74 | frame_type_to_string | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10019840`; developer name, §5 |
| +0x78 | visual_type_to_string | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10019850`; developer name, §5 |
| +0x7c | enum_visual_types | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0xc`; DLL body `0x100196b0`; developer name, §5 |
| +0x80 | find_frame_fast | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0xc`; (I3D_frame *, void *): collision_load_level passes the scene and a record pointer; DLL body `0x10019940`; developer name, §5 |
| +0x84 | optimalize_fast_find_data | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10019b60`; developer name, §5 |
| +0x88 | enum_ff_tree | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0xc`; DLL body `0x10019e00`; developer name, §5 |
| +0x8c | delete_from_scene_tick_list | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10019ed0`; developer name, §5 |
| +0x90 | delete_from_all_shadows | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10019f10`; developer name, §5 |
| +0x94 | delete_from_all_targets | H | the table at `0x100977d8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10019f20`; developer name, §5 |
| +0x98 | slot_38 | U | the table at `0x100977d8` | not attributed per slot | PC `ret 0x4` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002a460`; developer name, §5 |
| +0x04 | set_ambient | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a490`; developer name, §5 |
| +0x08 | set_diffuse | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a4b0`; developer name, §5 |
| +0x0c | set_emissive | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a4d0`; developer name, §5 |
| +0x10 | set_alpha | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a4f0`; developer name, §5 |
| +0x14 | set_texture | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a500`; developer name, §5 |
| +0x18 | duplicate | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a620`; developer name, §5 |
| +0x1c | set_two_sided | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002a690`: sets flag 0x10000000, which selects the cull mode |
| +0x20 | update_texture | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x4`; DLL body `0x1004c3e0`; developer name, §5 |
| +0x24 | update_env_texture | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x4`; DLL body `0x1004c3e0`; developer name, §5 |
| +0x28 | set_env_texture | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x14`; DLL body `0x1002a5b0`; developer name, §5 |
| +0x2c | set_env_texture_2 | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a570`; developer name, §5 |
| +0x30 | is_alpha_tested | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002c2c0`: returns flag 0x20000000; the draw code answers it with alpha test on and blending off |
| +0x34 | is_animated | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002c2d0`: returns flag 0x4000000, set by the animated material constructor |
| +0x38 | set_env_type | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a6a0`; developer name, §5 |
| +0x3c | set_env_mode | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a6c0`; developer name, §5 |
| +0x40 | slot_16 | U | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8` |
| +0x44 | set_env_alpha | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x8`; DLL body `0x10076e70`; developer name, §5 |
| +0x48 | scalar_deleting_dtor | H | the table at `0x10097e40` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002a3f0`: deleting destructor |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002a460`; developer name, §5 |
| +0x04 | set_ambient | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a490`; developer name, §5 |
| +0x08 | set_diffuse | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a4b0`; developer name, §5 |
| +0x0c | set_emissive | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a4d0`; developer name, §5 |
| +0x10 | set_alpha | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a4f0`; developer name, §5 |
| +0x14 | set_texture | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a500`; developer name, §5 |
| +0x18 | duplicate | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002ada0`; developer name, §5 |
| +0x1c | set_two_sided | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002a690`: sets flag 0x10000000, which selects the cull mode |
| +0x20 | update_texture | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002aaf0`; developer name, §5 |
| +0x24 | update_env_texture | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002ac40`; developer name, §5 |
| +0x28 | set_env_texture | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x14`; DLL body `0x1002a5b0`; developer name, §5 |
| +0x2c | set_env_texture_2 | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a570`; developer name, §5 |
| +0x30 | is_alpha_tested | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002c2c0`: returns flag 0x20000000; the draw code answers it with alpha test on and blending off |
| +0x34 | is_animated | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002c2d0`: returns flag 0x4000000, set by the animated material constructor |
| +0x38 | set_env_type | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a6a0`; developer name, §5 |
| +0x3c | set_env_mode | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002a6c0`; developer name, §5 |
| +0x40 | slot_16 | U | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8` |
| +0x44 | set_env_alpha | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x10076e70`; developer name, §5 |
| +0x48 | scalar_deleting_dtor | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x4`; DLL body `0x1002a9a0`: deleting destructor |
| +0x4c | set_current_frame | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002b1c0`; developer name, §5 |
| +0x50 | set_env_current_frame | H | the table at `0x10097e90` | not attributed per slot | PC `ret 0x8`; DLL body `0x1002b240`; developer name, §5 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x4`; DLL string 'I3D_animation_set::Release' |
| +0x04 | open | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x14`; DLL body `0x10004900`; developer name, §5 |
| +0x08 | get_end_time | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x4`; DLL body `0x10004a20`; developer name, §5 |
| +0x0c | num_animations | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x4`; DLL body `0x10004a00`; developer name, §5 |
| +0x10 | get_anim_name | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x8`; DLL body `0x10004a40`: (int): the name pointer slot 5 compares |
| +0x14 | get_anim_index | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x8`; DLL body `0x10004a80`; developer name, §5 |
| +0x18 | num_pos_keys | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x8`; DLL body `0x10004bf0`: DLL string NumPosKeys() |
| +0x1c | get_pos_key | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x14`; DLL body `0x10004c50`; developer name, §5 |
| +0x20 | num_rot_keys | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x8`; DLL body `0x10004af0`: DLL string NumRotKeys() |
| +0x24 | get_rot_key | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x14`; DLL body `0x10004b30`: DLL string GetRotKey() |
| +0x28 | num_scl_keys | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x8`; DLL body `0x10004d30`: DLL string NumSclKeys() |
| +0x2c | get_scl_key | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x14`; DLL body `0x10004db0`: DLL string GetSclKey() |
| +0x30 | num_note_keys | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0xc`; DLL body `0x10004ea0`; developer name, §5 |
| +0x34 | get_note_key | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x14`; DLL body `0x10004f50`; developer name, §5 |
| +0x38 | get_note_key_str | H | the table at `0x100973a0` | not attributed per slot | PC `ret 0x14`; DLL body `0x10005050`: DLL string GetNoteKeyStr() |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098730` | not attributed per slot | PC `ret 0x4`; DLL body `0x10043bf0`; developer name, §5 |
| +0x04 | reset | H | the table at `0x10098730` | not attributed per slot | PC `ret 0x4`; DLL body `0x10043c40`: clears the flag word |
| +0x08 | set_pos | H | the table at `0x10098730` | not attributed per slot | PC `ret 0x8`; DLL body `0x10043d80`: stores the position, flag 1; null clears it |
| +0x0c | set_scale | H | the table at `0x10098730` | not attributed per slot | PC `ret 0x8`; DLL body `0x10043dc0`: stores the scale, flag 2; null clears it |
| +0x10 | set_rot | H | the table at `0x10098730` | not attributed per slot | PC `ret 0x8`; DLL body `0x10043c50`: stores the quaternion, flag 4: the interpolator multiplies it onto the animated rotation |
| +0x14 | set_rot_absolute | H | the table at `0x10098730` | not attributed per slot | PC `ret 0x8`; DLL body `0x10043ca0`: stores the quaternion, flag 8: the interpolator replaces the animated rotation (or slerps to it) |
| +0x18 | set_dir | H | the table at `0x10098730` | not attributed per slot | PC `ret 0xc`; DLL body `0x10043d30`; developer name, §5 |
| +0x1c | set_dir_or_clear | H | the table at `0x10098730` | not attributed per slot | PC `ret 0xc`; DLL body `0x10043cf0`: as set_dir, clears flag 8; a null direction clears both rotation flags |
| +0x20 | set_dir_absolute | H | the table at `0x10098730` | not attributed per slot | PC `ret 0xc`; DLL body `0x10043d50`: quaternion from a direction and a roll, flag 8 (replaces the animated rotation) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10098754` | not attributed per slot | PC `ret 0x4`; DLL body `0x10043eb0`: body; add_pose sets the name (string I3D_pose::SetName) |
| +0x04 | add_pose | H | the table at `0x10098754` | not attributed per slot | PC `ret 0xc`; DLL body `0x10043f20`: body; add_pose sets the name (string I3D_pose::SetName) |
| +0x08 | delete_pose | H | the table at `0x10098754` | not attributed per slot | PC `ret 0x8`; DLL body `0x10043ff0`: body; add_pose sets the name (string I3D_pose::SetName) |
| +0x0c | get_pose_name | H | the table at `0x10098754` | not attributed per slot | PC `ret 0x8`; DLL body `0x10043ef0`: body; add_pose sets the name (string I3D_pose::SetName) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | create_i_show | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; builds and returns an `IShow` (§1e) |
| +0x04 | create_i_texture_2 | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x14`; (char *, char *, uint32_t, ITexture **): two names, flags, the texture it loads (34 call sites); DLL body `0x10068bc0`; developer name, §5 |
| +0x08 | create_i_texture | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; builds the object of the ITexture table |
| +0x0c | set_texture | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; (void *): a texture or 0 (54 call sites); DLL body `0x100690c0`; developer name, §5 |
| +0x10 | get_main_hwnd | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x10069100`; developer name, §5 |
| +0x14 | get_child_hwnd | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x10069110`; developer name, §5 |
| +0x18 | set_app_name | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; (char *): engine_init passes a text buffer; DLL body `0x10069120`; developer name, §5 |
| +0x1c | set_app_name_debug | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x0`; DLL body `0x100691b0`; developer name, §5 |
| +0x20 | get_app_name | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x100691f0`; developer name, §5 |
| +0x24 | add_dlg_hwnd | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; DLL body `0x10069210`; developer name, §5 |
| +0x28 | delete_dlg_hwnd | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; DLL body `0x100692a0`; developer name, §5 |
| +0x2c | process_win_messages | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x10069340`; developer name, §5 |
| +0x30 | clear | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x10`; (int32_t, float, int32_t): the second argument is 1.0f at every call site (11); DLL body `0x10069530`; developer name, §5 |
| +0x34 | begin_scene | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x10069ca0`; developer name, §5 |
| +0x38 | end_scene | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x10069cd0`; developer name, §5 |
| +0x3c | present | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x10069cf0`; developer name, §5 |
| +0x40 | reset_states | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x10069580`: applies a D3D state block and resets the state cache |
| +0x44 | set_state | H | the table at `0x10099498` | not attributed per slot | PC `ret 0xc`; DLL body `0x10069620`; developer name, §5 |
| +0x48 | get_state | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; DLL body `0x10069bc0`; developer name, §5 |
| +0x4c | set_view_port | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; (D3DVIEWPORT8 *): copies the record into the driver's cache and sets it on the device (§1f; 4 call sites); DLL body `0x1006adf0`; developer name, §5 |
| +0x50 | get_view_port | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; returns the cached D3DVIEWPORT8 (§1f; 2 call sites); DLL body `0x1006ae30`; developer name, §5 |
| +0x54 | set_world_matrix | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; (S_matrix *): line_batch_draw passes `g_line_batch_world_matrix`; DLL body `0x10069c80`; developer name, §5 |
| +0x58 | draw_primitive_list | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x14`; (int32_t, int32_t, void *, uint32_t): type, count, vertex array, flags (64 call sites); DLL body `0x10069e20`; developer name, §5 |
| +0x5c | draw_indexed_primitive_list | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x1c`; (int32_t, int32_t, void *, int32_t, void *, uint32_t): type, count, index array, count, vertex array, flags (4 call sites); DLL body `0x10069f30`; developer name, §5 |
| +0x60 | init | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; (IGRAPH_INIT_DESC *): engine_init passes the init record, which the body `0x1006ae40` copies before it opens the window (§1g); DLL body `0x1006ae40`; developer name, §5 |
| +0x64 | is_init | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006c7d0`; developer name, §5 |
| +0x68 | close | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006c7e0`; developer name, §5 |
| +0x6c | scrn_sx | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006cb20`; developer name, §5 |
| +0x70 | scrn_sy | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006cb40`; developer name, §5 |
| +0x74 | bpp | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006cb60`; developer name, §5 |
| +0x78 | get_d3d_format | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006cb70`; developer name, §5 |
| +0x7c | get_format_name | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; DLL body `0x1006a5b0`; developer name, §5 |
| +0x80 | get_image_info | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x1c`; DLL body `0x1006cb80`; developer name, §5 |
| +0x84 | save_shot | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x10`; DLL body `0x1006ced0`; developer name, §5 |
| +0x88 | keyboard_init | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; DLL body `0x1006dc00`; developer name, §5 |
| +0x8c | is_keyboard_init | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006dd00`; developer name, §5 |
| +0x90 | keyboard_close | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006dd10`; developer name, §5 |
| +0x94 | update_keyboard_data | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006dd40`; developer name, §5 |
| +0x98 | read_key | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006de40`; developer name, §5; returns the scancode (`E_dik_code`) of a key pressed in this frame, or 0 |
| +0x9c | read_char | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006def0`; developer name, §5 |
| +0xa0 | is_key_down | M | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; (int32_t scancode) -> bool: carcyclopedia_tick turns the car while a DirectInput arrow key (200, 0xd0, 0xcd, 0xcb) is held; gui_menu_execute_modal ends the key repeat when it returns 0 |
| +0xa4 | define_keys | H | the table at `0x10099498` | not attributed per slot | PC `ret 0xc`; DLL body `0x1006df30`; developer name, §5 |
| +0xa8 | read_keys | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006df80`; developer name, §5 |
| +0xac | key_shift | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006dfd0`; developer name, §5 |
| +0xb0 | key_ctrl | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006dff0`; developer name, §5 |
| +0xb4 | key_alt | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e010`; developer name, §5 |
| +0xb8 | get_shift_keys | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; DLL body `0x1006e030`; developer name, §5 |
| +0xbc | translate_key | H | the table at `0x10099498` | not attributed per slot | PC `ret 0xc`; DLL body `0x1006e0e0`; developer name, §5; scancode and shift state to a character |
| +0xc0 | mouse_init | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; DLL body `0x1006e120`; developer name, §5 |
| +0xc4 | is_mouse_init | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e240`; developer name, §5 |
| +0xc8 | mouse_close | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e250`; developer name, §5 |
| +0xcc | update_mouse_data | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e2a0`; developer name, §5 |
| +0xd0 | mouse_rx | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e410`; developer name, §5 |
| +0xd4 | mouse_ry | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e420`; developer name, §5 |
| +0xd8 | mouse_rz | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e430`; developer name, §5 |
| +0xdc | set_mouse_pos | H | the table at `0x10099498` | not attributed per slot | PC `ret 0xc`; DLL body `0x1006e440`; developer name, §5 |
| +0xe0 | mouse_x | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e520`; developer name, §5 |
| +0xe4 | mouse_y | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e530`; developer name, §5 |
| +0xe8 | get_mouse_buttons | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e540`; developer name, §5 |
| +0xec | null_timer | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006e570`; developer name, §5 |
| +0xf0 | get_timer | H | the table at `0x10099498` | not attributed per slot | PC `ret 0xc`; DLL body `0x1006e580`; developer name, §5 |
| +0xf4 | add_maps_dir | H | the table at `0x10099498` | not attributed per slot | PC `ret 0xc`; (char *, int32_t): engine_init passes a name and 0; DLL body `0x1006ea50`; developer name, §5 |
| +0xf8 | delete_maps_dir | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; DLL body `0x1006ea70`; developer name, §5 |
| +0xfc | clear_map_dirs | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006ead0`; developer name, §5 |
| +0x100 | get_cached_textures | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006eb30`; developer name, §5 |
| +0x104 | get_cached_texture_cnt | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006eb40`; developer name, §5 |
| +0x108 | get_uncached_textures | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006eb50`; developer name, §5 |
| +0x10c | get_uncached_texture_cnt | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006eb60`; developer name, §5 |
| +0x110 | set_gamma_ramp | H | the table at `0x10099498` | not attributed per slot | PC `ret 0xc`; (void *, int32_t): loadsave_apply_settings passes a gamma ramp and 0: three consecutive `ushort[256]` tables, the layout of a Direct3D gamma ramp (red, green, blue), each entry stored with the same value; DLL body `0x1006eb70`; developer name, §5 |
| +0x114 | get_gamma_ramp | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x8`; DLL body `0x1006ebb0`; developer name, §5 |
| +0x118 | resize_image | H | the table at `0x10099498` | not attributed per slot | PC `ret 0x2c`; DLL string 'IGraph::ResizeImage' |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | add_ref | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006f9b0`; developer name, §5 |
| +0x04 | release | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x1006f9c0`; developer name, §5 |
| +0x08 | is_init | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10070040`; developer name, §5 |
| +0x0c | open | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0xc`; DLL body `0x1006fb70`; developer name, §5 |
| +0x10 | close | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10070050`; developer name, §5 |
| +0x14 | play | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10070100`; developer name, §5 |
| +0x18 | stop | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10070190`; developer name, §5 |
| +0x1c | pause | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x100701f0`; developer name, §5 |
| +0x20 | set_rect | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10070430`; developer name, §5 |
| +0x24 | get_rect | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x8`; DLL body `0x100704b0`; developer name, §5 |
| +0x28 | get_video_rect | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x8`; DLL body `0x100704f0`; developer name, §5 |
| +0x2c | get_event | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10070540`; developer name, §5 |
| +0x30 | set_current_pos | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10070610`; developer name, §5 |
| +0x34 | get_current_pos | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10070710`; developer name, §5 |
| +0x38 | set_volume | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10070790`; developer name, §5 |
| +0x3c | get_volume | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10071670`; developer name, §5 |
| +0x40 | get_region_cnt | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10070820`; developer name, §5 |
| +0x44 | get_regions | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10070830`; developer name, §5 |
| +0x48 | render_current_frame | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10070850`; developer name, §5 |
| +0x4c | render_video_until_key_press_or_end | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10070a10`; developer name, §5 |
| +0x50 | get_decoded_frame_num | H | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10071680`; developer name, §5 |
| +0x54 | slot_21 | U | the table at `0x100995f8` | not attributed per slot | PC `ret 0xc` |
| +0x58 | slot_22 | U | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4` |
| +0x5c | slot_23 | U | the table at `0x100995f8` | not attributed per slot | PC `ret 0x8` |
| +0x60 | slot_24 | U | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4` |
| +0x64 | slot_25 | U | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4` |
| +0x68 | slot_26 | U | the table at `0x100995f8` | not attributed per slot | PC `ret 0x4` |
| +0x6c | slot_27 | U | the table at `0x100995f8` | not attributed per slot | PC `ret 0x8` |
| +0x70 | slot_28 | U | the table at `0x100995f8` | not attributed per slot | PC `ret 0x8` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x4`; DLL body `0x10071b20`; developer name, §5 |
| +0x04 | duplicate | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x8`; DLL body `0x10071b60`: copies a loaded source texture |
| +0x08 | create | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x1c`; DLL body `0x10071da0`; developer name, §5 |
| +0x0c | is_loaded | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x4`; DLL body `0x100744a0`: returns byte +0x10: create sets it, close clears it |
| +0x10 | close | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x4`; DLL body `0x100744b0`; developer name, §5 |
| +0x14 | reload | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x4`; DLL string 'ITexture::Reload' |
| +0x18 | lock | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x10`; DLL body `0x100745f0`; developer name, §5 |
| +0x1c | unlock | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x4`; DLL body `0x10074650`; developer name, §5 |
| +0x20 | add_dirty_rect | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x4`; DLL body `0x10074680`: IDirect3DTexture8::AddDirtyRect |
| +0x24 | preload | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x4`; DLL body `0x10074690`; developer name, §5 |
| +0x28 | fill | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x10`; DLL body `0x10074770`; developer name, §5 |
| +0x2c | draw_stretched | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x24`; DLL body `0x10074b20`: a quad with caller texture coordinates |
| +0x30 | draw | H | the table at `0x10099854` | not attributed per slot | PC `ret 0xc`; DLL body `0x100749a0`: (x, y), a quad of the texture size |
| +0x34 | save_to_tga | H | the table at `0x10099854` | not attributed per slot | PC `ret 0x8`; DLL string 'ITexture::SaveToTGA' |
| +0x38 | slot_14 | U | the table at `0x10099854` | not attributed per slot | PC `ret 0x4` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | init | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x04 | init_2 | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x18`; slot order (§5) |
| +0x08 | close | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x0c | is_init | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x10 | init_buffer | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x10`; slot order (§5) |
| +0x14 | set_volume | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x18 | get_caps | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x1c | create_source | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x20 | create_source_2 | H | the table at `0x10099a00` | not attributed per slot | PC `ret 0x4`; builds the object of 8-slot source table |
| +0x24 | create_sound | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x28 | create_sound_2 | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x2c | create_3d_sound | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x30 | create_3d_sound_2 | H | the table at `0x10099a00` | not attributed per slot | PC `ret 0x4`; builds the object of the ISND_3Dsound table |
| +0x34 | create_listener | M | the table at `0x10099a00` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x38 | create_listener_2 | H | the table at `0x10099a00` | not attributed per slot | PC `ret 0x4`; builds the object of the ISND_3Dlistener table |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | H | the table at `0x10099b08` | not attributed per slot | PC `ret 0x4`; DLL body `0x10079180`; developer name, §5 |
| +0x04 | open | H | the table at `0x10099b08` | not attributed per slot | PC `ret 0xc`; DLL body `0x100791c0`; developer name, §5 |
| +0x08 | close | H | the table at `0x10099b08` | not attributed per slot | PC `ret 0x4`; DLL body `0x100794c0`; developer name, §5 |
| +0x0c | is_open | H | the table at `0x10099b08` | not attributed per slot | PC `ret 0x4`; DLL body `0x100794f0`: +0x1c is not 0 |
| +0x10 | get_play_time | H | the table at `0x10099b08` | not attributed per slot | PC `ret 0x4`; DLL body `0x10079500`; developer name, §5 |
| +0x14 | get_format | H | the table at `0x10099b08` | not attributed per slot | PC `ret 0x8`; DLL body `0x10079540`; developer name, §5 |
| +0x18 | lock | H | the table at `0x10099b08` | not attributed per slot | PC `ret 0x8`; DLL body `0x10079570`: DirectSound buffer Lock |
| +0x1c | unlock | H | the table at `0x10099b08` | not attributed per slot | PC `ret 0x4`; DLL body `0x100795b0`: DirectSound buffer Unlock |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x04 | open | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0xc`; slot order (§5) |
| +0x08 | close | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x0c | play | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0xc`; slot order (§5) |
| +0x10 | play_2 | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0xc`; slot order (§5) |
| +0x14 | stop | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x18 | get_curr_time | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x1c | set_curr_time | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x20 | set_volume | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x24 | set_volume_log | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x28 | set_volume_log_2 | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x2c | set_frequency | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x30 | set_panning | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x34 | is_playing | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x38 | get_source | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x3c | dt | M | the table at `0x10099a80` | not attributed per slot | PC `ret 0x4`; slot order (§5) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | release | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x04 | open | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x08 | close | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x0c | play | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x10 | play_2 | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x14 | stop | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x18 | get_curr_time | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x1c | set_curr_time | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x20 | set_volume | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x24 | set_volume_log | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x28 | set_volume_log_2 | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x2c | set_frequency | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x30 | set_panning | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x34 | is_playing | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x38 | get_source | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x3c | dt | M | the table at `0x10099958` | not attributed per slot | inherited from `ISND_sound_vtbl` |
| +0x40 | is_3d_init | M | the table at `0x10099958` | not attributed per slot | PC `ret 0x4`; slot order (§5) |
| +0x44 | set_pos | M | the table at `0x10099958` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x48 | set_dir | M | the table at `0x10099958` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x4c | set_velocity | M | the table at `0x10099958` | not attributed per slot | PC `ret 0x8`; slot order (§5) |
| +0x50 | set_distances | M | the table at `0x10099958` | not attributed per slot | PC `ret 0xc`; slot order (§5) |
| +0x54 | set_cone | M | the table at `0x10099958` | not attributed per slot | PC `ret 0xc`; slot order (§5) |
| +0x58 | set_out_volume | M | the table at `0x10099958` | not attributed per slot | PC `ret 0x8`; slot order (§5) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | add_ref | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10076da0`; developer name, §5 |
| +0x04 | release | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10076db0`; developer name, §5 |
| +0x08 | set_pos | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10076df0`; developer name, §5 |
| +0x0c | set_dir | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0xc`; DLL body `0x10076e10`; developer name, §5 |
| +0x10 | set_velocity | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10076e50`; developer name, §5 |
| +0x14 | set_distance_factor | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10076e70`; developer name, §5 |
| +0x18 | set_doppler_factor | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10076e80`; developer name, §5 |
| +0x1c | set_rolloff_factor | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x8`; DLL body `0x10076e90`; developer name, §5 |
| +0x20 | set_eax_property | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0xc`; DLL body `0x10076ed0`; developer name, §5 |
| +0x24 | set_eax3_property | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x10`; DLL body `0x10076f70`; developer name, §5 |
| +0x28 | get_eax3_property | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x14`; DLL body `0x10076fc0`; developer name, §5 |
| +0x2c | update | H | the table at `0x100998e8` | not attributed per slot | PC `ret 0x4`; DLL body `0x10076ea0`; developer name, §5 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_material` in `ls3df.dll` | `rail_glass_game_done`, `rail_glass_game_init`, `rail_window_hit`, `rail_window_restore`, `game_done_intern`, `debris_prepare_object`, `glass_shatter_break_frame`, `program_process_command`, `vehicle_dtor`, `vehicle_init_deform_glass_texture`, `vehicle_prepare_deform_zone`, `particle_create`, `glass_shatter_cut_mesh`, `traffic_car_ai` | §1d |
| +0x04 | ref_count | H | the constructor (`0x1002a350`) and `release` (`0x1002a460`) in `ls3df.dll`, `rail_window_hit`, `vehicle_prepare_deform_zone` (each adds a reference) | `release` | - |
| +0x08 | flags | M | the constructor (1), the constructor of `I3D_anim_material` (`0x1002a700`, adds `0x4000000`) | `particle_create` | under `0x4000000` `particle_create` gives the particle a mesh and a material of its own and starts its animation at frame 0; the other bits are used inside `ls3df.dll` only |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the pose constructor in `ls3df.dll` | `human_pose_interpolate`, `pedestrian_activate`, `pedestrian_tick`, `human_change_model`, `human_game_done`, `pedestrian_activate_free`, `pedestrian_destroy_model` | §1d |
| +0x04 | ref_count | H | the pose constructor, `release` | `release` | - |
| +0x08 | name | M | the pose constructor (0) | `release` | the DLL has the string `I3D_pose::SetName` |
| +0x0c | flags | H | the eight setters | not attributed | `reset` clears it |
| +0x10 | position | H | `set_pos` | not attributed | - |
| +0x1c | scale | H | `set_scale` | not attributed | - |
| +0x28 | rotation | H | `set_rot`, `set_rot_absolute`, `set_dir`, `set_dir_or_clear`, `set_dir_absolute` | `human_pose_interpolate`, `pedestrian_tick` | the current direction of the bone is row 2 of its matrix |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_i_texture` in `ls3df.dll` | `gui_widget_rect_tex_alpha_set_text`, `gui_widget_rect_tex_dynamic_dtor`, `gui_widget_rect_tex_dynamic_force_update`, `gui_widget_rect_tex_dynamic_set_text`, `gui_widget_rect_tex_file_dtor`, `gui_widget_rect_tex_file_set_text`, `hud_destroy`, `hud_load_speedometer_odometer_texture`, `thunk_gui_widget_rect_tex_file_dtor`, `console_font_release`, `hud_game_done`, `hud_set_overlay_texture`, `gui_widget_save_slot_dtor`, `gui_widget_save_slot_set_text`, `hud_load_font`, `rail_glass_game_init`, `vehicle_dtor`, `vehicle_init_deform_glass_texture` | §1d |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | `create_i_show` in `ls3df.dll` | `game_media_apply_volumes`, `game_media_destroy_all`, `game_media_fade_all`, `game_pause_all_sounds`, `game_save_game_load`, `game_save_game_save`, `recorder_open_synced_stream`, `recorder_sync_stream_to_clock`, `engine_init`, `game_city_music_off`, `game_media_destroy`, `game_media_fade`, `game_media_open`, `game_play_all_sounds`, `game_tick`, `program_process_command`, `game_media_create` | §1d |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the constructor `0x10079060` in `ls3df.dll` | `ls3df.dll` | §1d |
| +0x04 | refcount | H | the constructor (1) and `release` (`0x10079180`) in `ls3df.dll` | `release` | - |
| +0x0c | file_name | H | the constructor (empty) and the destructor in `ls3df.dll` | `isnd_source_get_file_name` | a `C_string` (`structs/string.md`) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | x | H | `gui_set_clip_rect`, `hud_render_all` | `gui_set_clip_rect`, `hud_render_all` | `hud_render_all` copies the saved record dword by dword |
| +0x04 | y | H | `gui_set_clip_rect`, `hud_render_all` | `gui_set_clip_rect`, `hud_render_all` | - |
| +0x08 | width | H | `gui_set_clip_rect`, `hud_render_all` | `gui_set_clip_rect` | clamped to the mode width (`scrn_sx`) |
| +0x0c | height | H | `gui_set_clip_rect`, `hud_render_all` | `gui_set_clip_rect` | clamped to the mode height (`scrn_sy`) |
| +0x10 | min_z | H | `gui_set_clip_rect`, `hud_render_all` | - | 0.0 |
| +0x14 | max_z | H | `gui_set_clip_rect`, `hud_render_all` | - | 1.0 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | module_instance | H | `engine_init` | `init` in `ls3df.dll` | the instance of the window class the DLL registers |
| +0x04 | adapter_index | H | `engine_init` | `init` in `ls3df.dll` | `g_ls3d_setup.adapter_index` (`structs/app_bootstrap.md`); the DLL logs it as the adapter number |
| +0x08 | window_rect | H | `engine_init` | `init` in `ls3df.dll` | `SetRect(50, 50, width, height)`; in windowed mode the DLL places the main window at left, top and sizes it from right, bottom plus the frame metrics |
| +0x18 | child_window_rect | H | `engine_init` | `init` in `ls3df.dll` | `SetRect(0, 0, width, height)`; the child window is created when flags bit 0x80 is set (the constant 0x10090 always sets it); fullscreen clears the rectangle |
| +0x28 | bits_per_pixel | H | `engine_init` | `init` in `ls3df.dll` | `g_ls3d_setup.bpp`; the DLL picks a 16- or 32-bit mode from it |
| +0x29 | refresh_rate | H | `engine_init` | `init` in `ls3df.dll` | `g_ls3d_setup.refresh_rate` |
| +0x2c | flags | H | `engine_init` | `init` and other `ls3df.dll` code | fullscreen 0x2, triple buffering 0x4, hardware T&L 0x10, suspend when inactive 0x20, vsync 0x100, antialiasing 2x 0x1000 / 4x 0x2000, multipass 0x4000, clip always 0x8000, and the constant 0x10090 |
| +0x30 | menu | H | `engine_init` (zero) | `init` in `ls3df.dll` | NULL from the game; in windowed mode with flags bit 0x8 the DLL loads its own menu resource 0x7b |
| +0x34 | error_callback | H | `engine_init` | the wrapper `0x100685f0` in `ls3df.dll` | `engine_igraph_error_callback`; called with a result code, a level and a text |

## 3. Method family

Coverage: no PS2 method of these classes has a PC function; the bodies are inside `ls3df.dll`.

### 3a. Construction & destruction

The objects are constructed inside `ls3df.dll`; `Game.exe` holds no such code.

### 3b. Accessors

`Game.exe` holds no accessor of these classes.

### 3c. Behaviour

`Game.exe` reaches the behaviour only through the virtual tables of §1d.

### 3d. Free helpers

The three factories `I3DGetDriver`, `GetIGraph` and `ISndGetDriver` are DLL exports, each a single
load of the DLL global that holds the object.

## 4. How each table was identified

* **The three singletons.** Each factory export returns a DLL global; the code that stores that
  global calls a constructor, and that constructor stores the table.
* **The driver's factory slots** (`create_material` `+0x50` … `create_pose_set` `+0x70`) each allocate one
  object and call its constructor; the last table the constructor stores names the class built. The
  material table, the animation set (`I3D_animation_set::Release` string), the pose and pose-set
  tables, the face group and the mesh tables of `structs/i3d_frame.md` all come from here.
* **`IGraph`** slot 0 builds the `IShow` object and slot 2 the `ITexture` object; slots 33 and 70
  carry the DLL strings `IGraph::SaveShot` and `IGraph::ResizeImage`.
* **`ISND_driver`** slots 8, 10, 12 and 14 build the source, sound, 3-D sound and listener objects.

## 5. PC vs PS2

The PS2 build compiles LS3D in, so its symbol table names every virtual. Two rules decide whether the
PC order agrees: MSVC groups the overloads of one name at the first one's position in REVERSE
declaration order (the PS2 `ISND_driver` declares `Init(24 bytes)` then `Init(8 bytes)`; the PC table
holds them the other way round, and the four `Create*` pairs likewise), and the PC interface can drop
or add slots. The table compares each class's own slots after that reordering.

| PC class | PC table | PC slots | PS2 slots | Own slots |
|---|---|---|---|---|
| `I3D_driver` | `0x100977d8` | 39 | 46 | differs from own slot 2 |
| `I3D_material` | `0x10097e40` | 19 | 7 | differs from own slot 0 |
| `I3D_anim_material` | `0x10097e90` | 21 | 7 | differs from own slot 0 |
| `I3D_animation_set` | `0x100973a0` | 15 | - | PC-only |
| `I3D_pose` | `0x10098730` | 9 | - | PC-only |
| `I3D_pose_set` | `0x10098754` | 4 | - | PC-only |
| `IGraph` | `0x10099498` | 71 | 77 | differs from own slot 0 |
| `IShow` | `0x100995f8` | 29 | 22 | differs from own slot 21 |
| `ITexture` | `0x10099854` | 15 | - | PC-only |
| `ISND_driver` | `0x10099a00` | 15 | 15 | own slots match |
| `ISND_source` | `0x10099b08` | 8 | - | PC-only |
| `ISND_sound` | `0x10099a80` | 16 | 16 | own slots match |
| `ISND_3Dsound` | `0x10099958` | 23 | 23 | own slots match |
| `ISND_3Dlistener` | `0x100998e8` | 12 | 13 | differs from own slot 12 |

* **The PC order is the PS2 order with methods left out**, for the driver, `IShow` and the listener;
  the slots were matched body against body. The driver lacks the PS2's `DeleteReleasedObjects`,
  `DrawCircle2D` and the lightness / transparency / bound-box group.
* **`IGraph`** is the PS2 order too, except that the PC table moves its factory, texture and window
  slots to the front (`create_i_show` at slot 0, PS2 slot 13). The PC's `reset_states` has no PS2 method.
* **`I3D_material`** has 19 PC slots against 7 on the PS2, where the setters are not virtual. The classes
  marked PC-only in the table have no PS2 virtual table, but `ITexture`, `ISND_source`,
  `I3D_animation_set`, `I3D_pose` and `I3D_pose_set` have PS2 methods; a PC slot takes such a method's
  name when the two bodies agree.
* **Two PC methods drop a trailing argument:** `set_texture` (`SetTexture__6IGraphFP8ITexturei`) and
  `save_shot` (`SaveShot__6IGraphFPCcP5_RECTUiPv`).
* **`is_key_down`** (`IGraph` slot 40) is `TestKey` on the PS2.
* **`IGRAPH_INIT_DESC`** (§1g) is the type name in the PS2 symbol `Init__6IGraphFP16IGRAPH_INIT_DESC`;
  the PS2 layout was not compared.

## 6. Related

- `basic/artifacts/dll.md` — the imports, the factories and why the bodies are not in `Game.exe`.
- `structs/i3d_frame.md` — the frame classes `create_frame` and `create_visual` build.
- `structs/ijoy_inet.md` — the `ijoy.dll` and `inet.dll` interfaces.
- `structs/force_feedback.md`, `structs/input.md` — the input-side users of `g_engine`.

## 7. Open items

1. **The `slot_NN` fields.** Slot 16 of both material tables stores a low flag byte that divides the mesh
   level's environment factor. Driver slot 38 is empty. `ITexture` slot 14 stamps the cache entry, queues
   the texture for loading and returns whether it is ready. `IShow` slots 21 to 28 drive a playback back
   end through a function table at `ISND_driver+0x20`; no DLL code that installs it was found, and
   `Game.exe` never calls these slots.
