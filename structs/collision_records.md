# The collision records — `tCLineParam`, `tCSphereParam`, `tCBoxParam`, `tgcDummy2`, `tDynamicCollObject`, `tCollTreeLevel`, `g_volume_triface`, `I3D_bbox`

**Created** 2026-11-23 12:18 +0100 · **Modified** 2027-01-01 00:04 +0100

The records the collision system passes between its query entry points and its workers, and the
records it stores in its two worlds. Three are **query parameter blocks** that a public entry
point (`collision_test_*`) fills on its stack and hands to the workers by reference: `tCLineParam`
(a ray), `tCSphereParam` (a swept sphere) and `tCBoxParam` (an oriented box swept between two
transforms). `tgcDummy2` is the caller-filled block of the three-sphere person proxy. The other
four are the stored geometry: `tDynamicCollObject` is one object of the dynamic grid, embedded in
the actor that owns it; `tCollTreeLevel` is one cell of the static tree, a list of
`g_volume_triface` entries; `I3D_bbox` is the engine's axis-aligned box. None of them has a method:
every function that reads them is a `g_collision` method (`structs/collision.md`).

| | |
|---|---|
| PC prefix | - |
| PC kind (`+0x10`) | - |
| PC vtable | - |
| PC base class | - |
| PC instance size | `tCLineParam` `0x5c`; `tCSphereParam` `0x88`; `tCBoxParam` `0x7c`; `tgcDummy2` `0x8c`; `tDynamicCollObject` `0x48`; `tCollTreeLevel` `0x10` plus its two arrays; `g_volume_triface` `0x20`; `I3D_bbox` `0x18`; `S_volume_oriented_box` `0xb8`; `S_volume_rectangle` `0xa0` |
| PC constructor | - |
| PC translation unit | `[0x0057d970, 0x00591f20)`, the five collision units (`structs/collision.md` §8) |
| PS2 class | `tCLineParam`, `tCSphereParam`, `tCBoxParam`, `tgcPanak2`, `tDynamicCollObject`, `tCollTreeLevel`, `g_volume_triface`, `I3D_bbox`: parameter types of the `g_collision` signatures, 0 methods (§6) |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

The three parameter blocks share one shape: the query geometry first, then the x / z bounds that
the cell walks clip against, the end point, the two masks, the best hit so far, and the hit
result last. A static mask always carries `0x20` (the entry point ORs it in), so a static entry
with bit `0x20` set is never hit by a line or sphere query. The workers skip a dynamic object when
`dynamic_mask & obj->mask` is non-zero, and a static entry when `static_mask & entry->flags` is
non-zero.

### 1a. `tCLineParam` — the ray query

```c
typedef struct tCLineParam {                  // 0x5c bytes
    /* +0x00 */ S_vector            start;        // [H] ray start
    /* +0x0c */ S_vector            delta;        // [H] end minus start
    /* +0x18 */ uint32_t            unread_18;    // [U] never written or read
    /* +0x1c */ float               min_x;        // [H] x / z bounds of the segment
    /* +0x20 */ float               min_z;        // [H] see min_x
    /* +0x24 */ float               max_x;        // [H] see min_x
    /* +0x28 */ float               max_z;        // [H] see min_x
    /* +0x2c */ S_vector            end;          // [M] start + delta; no reader in the workers
    /* +0x38 */ uint32_t            static_mask;  // [H] the caller's static mask | 0x20
    /* +0x3c */ uint32_t            dynamic_mask; // [H] the caller's dynamic mask
    /* +0x40 */ float               best_t;       // [H] parameter of the nearest hit, 1.0 at entry
    /* +0x44 */ float               delta_len_sq; // [H] |delta| squared
    /* +0x48 */ S_vector            hit_normal;   // [H] normal of the nearest hit
    /* +0x54 */ void               *hit_entry;    // [H] the hit object or static entry, 0 if none
    /* +0x58 */ uint8_t             walk_flags;   // [M] cell-walk flags; no reader
} tCLineParam;
```

### 1b. `tCSphereParam` — the swept-sphere query

```c
typedef struct tCSphereParam {                // 0x88 bytes
    /* +0x00 */ S_vector            centre;       // [H] sphere centre at the start of the sweep
    /* +0x0c */ S_vector            delta;        // [H] the sweep, end minus start
    /* +0x18 */ float               radius;       // [H] sphere radius
    /* +0x1c */ float               min_x;        // [H] x / z bounds of the sweep, grown by the radius
    /* +0x20 */ float               min_z;        // [H] see min_x
    /* +0x24 */ float               max_x;        // [H] see min_x
    /* +0x28 */ float               max_z;        // [H] see min_x
    /* +0x2c */ S_vector            end;          // [M] centre + delta; no reader in the workers
    /* +0x38 */ S_vector            direction;    // [H] the sweep normalised
    /* +0x44 */ uint32_t            static_mask;  // [H] the caller's static mask | 0x20
    /* +0x48 */ uint32_t            dynamic_mask; // [H] the caller's dynamic mask
    /* +0x4c */ uint32_t            unread_4c;    // [U] never written or read
    /* +0x50 */ float               best_dist_sq; // [H] squared travel to the nearest hit, |delta| squared at entry
    /* +0x54 */ uint32_t            unread_54[5]; // [U] never written or read
    /* +0x68 */ S_vector            hit_pos;      // [H] sphere centre at the nearest hit
    /* +0x74 */ S_vector            hit_normal;   // [H] normal of the nearest hit
    /* +0x80 */ void               *hit_entry;    // [H] the hit object or static entry, 0 if none
    /* +0x84 */ uint8_t             unread_84;    // [U] set to 0 by the entry points; no reader
} tCSphereParam;
```

### 1c. `tCBoxParam` — the swept-box query

```c
typedef struct tCBoxParam {                   // 0x7c bytes
    /* +0x00 */ S_vector            min;          // [H] world AABB of the box over the sweep
    /* +0x0c */ S_vector            max;          // [H] see min
    /* +0x18 */ uint32_t            unread_18[9]; // [U] no access through the record
    /* +0x3c */ S_vector            centre;       // [H] world centre the sphere tests measure from
    /* +0x48 */ S_vector            plane_point;  // [M] point the triangle-plane test projects
    /* +0x54 */ float               bound_radius; // [M] radius added to a dynamic sphere's radius
    /* +0x58 */ float               plane_dist_sq; // [M] limit of the squared triangle-plane distance
    /* +0x5c */ uint32_t            unread_5c[6]; // [U] never written or read
    /* +0x74 */ uint32_t            dynamic_mask; // [H] the caller's dynamic mask
    /* +0x78 */ uint32_t            static_mask;  // [M] the caller's static mask; no reader
} tCBoxParam;
```

### 1d. `tgcDummy2` — the three-sphere person proxy

```c
typedef struct tgcDummy2 {                    // 0x8c bytes
    /* +0x00 */ float               radius[3];    // [H] the three sphere radii
    /* +0x0c */ S_vector            centre[3];    // [H] the three sphere centres
    /* +0x30 */ S_vector            motion;       // [H] the requested move
    /* +0x3c */ uint32_t            static_mask;  // [H] static mask for every sphere
    /* +0x40 */ uint32_t            dynamic_mask; // [H] dynamic mask for every sphere
    /* +0x44 */ S_vector            result_pos;   // [H] first sphere's centre after the slide
    /* +0x50 */ S_vector            hit_normal;   // [M] normal of the last nearest hit; no reader
    /* +0x5c */ uint32_t            unread_5c;    // [U] never written or read
    /* +0x60 */ tDynamicCollObject *hit_obj[10];  // [M] the hit object of each iteration; no reader
    /* +0x88 */ int32_t             last_iteration; // [M] iterations run minus 1; no reader
} tgcDummy2;
```

### 1e. `tDynamicCollObject` — one object of the dynamic grid

```c
typedef struct tDynamicCollObject {           // 0x48 bytes
    /* +0x00 */ uint32_t            type;         // [H] low byte = the shape, 0x40..0x48 (§5)
    /* +0x04 */ I3D_frame          *frame;        // [M] the frame the object follows
    /* +0x08 */ uint32_t            mask;         // [H] category bits a query's dynamic mask excludes
    /* +0x0c */ S_dyn_cell         *bucket;       // [H] the grid bucket holding it, 0 when not inserted
    /* +0x10 */ S_vector            centre;       // [H] bounding-sphere centre, world space
    /* +0x1c */ float               radius;       // [H] bounding-sphere radius
    /* +0x20 */ float               cylinder_radius; // [M] horizontal radius of a type-0x43 cylinder
    /* +0x24 */ S_vector            box_min;      // [H] box corner, object space for type 0x40
    /* +0x30 */ S_vector            box_max;      // [H] the opposite corner
    /* +0x3c */ S_matrix           *world;        // [H] matrix that rotates a hit normal back to world
    /* +0x40 */ S_matrix           *inv_world;    // [H] matrix that takes a query into object space
    /* +0x44 */ C_actor            *owner;        // [H] the actor the object belongs to
} tDynamicCollObject;
```

### 1f. `tCollTreeLevel` — one cell of the static tree

```c
typedef struct tCollTreeLevel {               // 0x10 bytes, then the two arrays
    /* +0x00 */ uint32_t            count;        // [H] number of entries
    /* +0x04 */ g_volume_triface   **entries;     // [H] count entry pointers, right after the header
    /* +0x08 */ uint8_t            *entry_bytes;  // [U] count bytes after the pointer array; no reader
    /* +0x0c */ float               top;          // [H] highest point of the cell's geometry
} tCollTreeLevel;
```

### 1g. `g_volume_triface` — one static triangle

```c
typedef struct g_volume_triface {             // 0x20 bytes
    /* +0x00 */ uint32_t            flags;        // [H] low byte = the solve code or primitive kind; the rest = category bits
    /* +0x04 */ S_vector           *v0;           // [H] first vertex
    /* +0x08 */ S_vector           *v1;           // [H] second vertex
    /* +0x0c */ S_vector           *v2;           // [H] third vertex
    /* +0x10 */ S_vector            normal;       // [H] plane normal
    /* +0x1c */ float               plane_d;      // [H] plane constant, dot(normal, p) + plane_d = 0
} g_volume_triface;
```

### 1h. `I3D_bbox` — the engine's axis-aligned box

```c
typedef struct I3D_bbox {                     // 0x18 bytes
    /* +0x00 */ S_vector            min;          // [H] minimum corner
    /* +0x0c */ S_vector            max;          // [H] maximum corner
} I3D_bbox;
```

### 1i. `S_volume_head` — what every static entry begins with

A static query returns a triangle or a primitive. Both begin with the flags word of §5a; behind it a primitive has
its owning frame and a triangle its first vertex. `S_shoot.hit_face` (`structs/game.md` §1g) is typed with this head,
because its readers take only the material, the flags and the frame of a primitive. The names are this project's.

```c
typedef struct S_volume_tag_bytes {           // 4 bytes
    /* +0x00 */ uint8_t             kind;         // [H] solve code 1 to 7 of a triangle, or 0x80 to 0x84 of a primitive
    /* +0x01 */ uint8_t             category_08;  // [H] category bits 8 to 15
    /* +0x02 */ uint8_t             category_10;  // [H] category bits 16 to 23
    /* +0x03 */ surface_material    material;     // [H] the surface material id
} S_volume_tag_bytes;
```

```c
typedef union U_volume_tag {                  // 4 bytes
    /* +0x00 */ uint32_t            flags;        // [H] the whole word (§5a)
    /* +0x00 */ S_volume_tag_bytes  bytes;        // [H] the same word by byte
} U_volume_tag;
```

```c
typedef struct S_volume_head {                // the first 8 bytes of an entry
    /* +0x00 */ U_volume_tag        tag;          // [H] kind, category bits and material
    /* +0x04 */ I3D_frame          *frame;        // [H] the owning frame of a primitive; a triangle has its first vertex here
} S_volume_head;
```

### 1j. `S_volume_oriented_box` — a primitive of kind `0x80`

The line and sphere workers move the query into the box's own space with `inv_world`. The box worker tests only the
world-aligned box around it. The names are this project's.

```c
typedef struct S_volume_oriented_box {        // 0xb8 bytes, VOLUME_KIND_ORIENTED_BOX
    /* +0x00 */ U_volume_tag        tag;          // [H] the flags word (§5a)
    /* +0x04 */ I3D_frame          *frame;        // [H] the owning frame
    /* +0x08 */ S_vector            aligned_min;  // [H] the world-aligned box around it, minimum corner
    /* +0x14 */ S_vector            aligned_max;  // [H] the same, maximum corner
    /* +0x20 */ S_vector            box_min;      // [H] the box in its own space, minimum corner
    /* +0x2c */ S_vector            box_max;      // [H] the same, maximum corner
    /* +0x38 */ S_matrix            world;        // [H] own space to world
    /* +0x78 */ S_matrix            inv_world;    // [H] world to own space
} S_volume_oriented_box;
```

### 1k. `S_volume_rectangle` — a primitive of kind `0x83`

A flat rectangle in the plane y = 0 of its own space: the line worker cuts that plane and compares x and z only.

```c
typedef struct S_volume_rectangle {           // 0xa0 bytes, VOLUME_KIND_RECTANGLE
    /* +0x00 */ U_volume_tag        tag;          // [H] the flags word (§5a)
    /* +0x04 */ I3D_frame          *frame;        // [H] the owning frame
    /* +0x08 */ S_vector            box_min;      // [H] minimum corner in its own space
    /* +0x14 */ S_vector            box_max;      // [H] maximum corner in its own space
    /* +0x20 */ S_matrix            world;        // [H] own space to world
    /* +0x60 */ S_matrix            inv_world;    // [H] world to own space
} S_volume_rectangle;
```

### 1l. `U_volume_primitive` — a primitive by its kind

What `S_BridgeCol.record` points to (`structs/bridge.md` §1a). The kinds without a matrix have no member.

```c
typedef union U_volume_primitive {            // 0xb8 bytes
    /* +0x00 */ S_volume_head       head;         // [H] what every kind begins with
    /* +0x00 */ S_volume_oriented_box oriented_box; // [H] kind 0x80
    /* +0x00 */ S_volume_rectangle  rectangle;    // [H] kind 0x83
} U_volume_primitive;
```

## 2. Field evidence

Measured by a census of every access through each record parameter in the decompiled collision
functions, by the stores of the entry points that fill the blocks on their stack, by the
disassembly where the decompiler hides a store (the type-`0x40` transform, the box entry point),
and by a scan of the five units' code for register-based accesses at the offsets that the
census found unused.

### 2a. `tCLineParam`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | start | H | `collision_test_line_vertical`, `collision_test_line_vertical_inner_dyn`, `collision_test_line_horizontal_static`, `collision_test_line_horizontal_dynamic`, `collision_test_line_horizontal`, `collision_test_line_in_vehicle`, `collision_find_dynamic_line_hits`, `collision_line_in_primitive_volume`, `collision_line_in_dynamics` (a local copy), `collision_line_in_dynamics_inner` (a local copy), `collision_line_in_vehicle` (a local copy) | `collision_line_in_tree_level`, `collision_line_in_primitive_volume`, `collision_line_vs_aabb`, `collision_line_vs_aabb_from_inside`, `collision_line_in_dynamics`, `collision_line_in_dynamics_inner`, `collision_line_in_vehicle` | the type-`0x40` arms copy the whole block and transform it ¹ |
| +0x0c | delta | H | the seven entry points, `collision_line_in_dynamics_inner` (a local copy) | the same workers, `bendable_plant_push_element` | - |
| +0x18 | unread_18 | U | - | - | no store by the entry points, no read in the workers |
| +0x1c | min_x | H | the seven entry points | `collision_line_in_tree_level`, `collision_line_in_dynamics`, `collision_line_in_dynamics_inner`, `collision_test_line_horizontal`, `collision_test_line_horizontal_static`, `thunk_collision_test_line_horizontal` | min / max of start and end |
| +0x20 | min_z | H | the seven entry points | the same three, `collision_test_line_horizontal`, `collision_test_line_horizontal_static`, `thunk_collision_test_line_horizontal` | - |
| +0x24 | max_x | H | the seven entry points | the same three, `collision_test_line_horizontal`, `collision_test_line_horizontal_static`, `thunk_collision_test_line_horizontal` | - |
| +0x28 | max_z | H | the seven entry points | the same three, `collision_test_line_horizontal`, `collision_test_line_horizontal_static`, `thunk_collision_test_line_horizontal` | - |
| +0x2c | end | M | the seven entry points, `collision_line_in_dynamics_inner` (by address: a local copy, transformed in place by `S_vector::operator*=`) | - | start + delta; the workers use start and delta |
| +0x38 | static_mask | H | the entry points that test the static tree (caller's mask \| `0x20`) | `collision_line_in_tree_level` | the dynamic-only entry points leave it unset |
| +0x3c | dynamic_mask | H | the seven entry points | `collision_line_in_dynamics`, `collision_line_in_dynamics_inner`, `collision_line_in_vehicle` | - |
| +0x40 | best_t | H | the entry points (1.0), every worker on a hit | every worker (a hit must be nearer) | the entry point multiplies delta by it for the hit position |
| +0x44 | delta_len_sq | H | the seven entry points | `collision_line_in_dynamics`, `collision_line_in_dynamics_inner`, `collision_line_in_primitive_volume` | the quadratic of the sphere arms |
| +0x48 | hit_normal | H | every worker on a hit: `collision_line_in_dynamics`, `collision_line_in_dynamics_inner`, `collision_line_in_primitive_volume`, `collision_line_in_tree_level`, `collision_line_in_vehicle`, `collision_line_vs_aabb`, `collision_line_vs_aabb_from_inside` | the entry points (copy out, normalised) | the type-`0x40` arm rotates it back by `world` |
| +0x54 | hit_entry | H | the entry points (0), every worker on a hit | the entry points (the return value) | a `tDynamicCollObject *` or a `g_volume_triface *` |
| +0x58 | walk_flags | M | `collision_test_line_vertical`, `collision_test_line_vertical_inner_dyn`, `collision_test_line_horizontal` (row and cell bits of the static walk) | - | no read in the five units |

¹ The type-`0x40` arm of `collision_line_in_dynamics` copies the first `0x5c` bytes, transforms
the start and the end by the object's `inv_world`, recomputes the delta, runs
`collision_line_vs_aabb` against the object's box, and on a hit stores `best_t` and the normal
rotated by `world` into the caller's block.

### 2b. `tCSphereParam`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | centre | H | `collision_test_sphere_swept`, `collision_test_sphere_in_vehicle`, `collision_sphere_in_dynamics` (a local copy), `collision_sphere_in_primitive_volume` (a local copy), `collision_sphere_in_vehicle` (a local copy) | `collision_sphere_in_dynamics`, `collision_sphere_vs_triangle`, `collision_sphere_vs_edge`, `collision_sphere_vs_aabb`, `collision_sphere_in_primitive_volume`, `collision_sphere_in_vehicle` | - |
| +0x0c | delta | H | the two entry points, `collision_sphere_in_dynamics` (a local copy), `collision_sphere_in_primitive_volume` (a local copy) | `collision_sphere_vs_aabb`, `collision_sphere_vs_triangle`, `collision_sphere_in_dynamics` | - |
| +0x18 | radius | H | the two entry points | every sphere worker | - |
| +0x1c | min_x | H | the two entry points | `collision_sphere_in_tree_level`, `collision_sphere_in_dynamics` | min / max of centre and end, minus / plus the radius |
| +0x20 | min_z | H | the two entry points | the same two | - |
| +0x24 | max_x | H | the two entry points | the same two | - |
| +0x28 | max_z | H | the two entry points | the same two | - |
| +0x2c | end | M | the two entry points, `collision_sphere_in_dynamics` (by address: a local copy, transformed in place by `S_vector::operator*=`), `collision_sphere_in_primitive_volume` (by address: a local copy, transformed in place by `S_vector::operator*=`) | - | centre + delta |
| +0x38 | direction | H | the two entry points, `collision_sphere_in_dynamics` (a local copy), `collision_sphere_in_primitive_volume` (a local copy) | `collision_sphere_vs_triangle`, `collision_sphere_vs_edge`, `collision_sphere_in_dynamics`, `collision_sphere_vs_aabb` | normalised with the unit-axis fallback for a zero sweep |
| +0x44 | static_mask | H | the two entry points (caller's mask \| `0x20`) | `collision_sphere_in_tree_level` | - |
| +0x48 | dynamic_mask | H | the two entry points | `collision_sphere_in_dynamics`, `collision_sphere_in_vehicle` | - |
| +0x4c | unread_4c | U | - | - | no store by the entry points, no register access in the five units |
| +0x50 | best_dist_sq | H | the entry points (\|delta\| squared), every worker on a hit | every worker (a hit must be nearer) | - |
| +0x54 | unread_54 | U | - | - | as `+0x4c` |
| +0x68 | hit_pos | H | every worker on a hit: `collision_sphere_in_dynamics`, `collision_sphere_in_primitive_volume`, `collision_sphere_in_vehicle`, `collision_sphere_vs_aabb`, `collision_sphere_vs_edge`, `collision_sphere_vs_triangle` | the entry points (copied out) | `collision_test_sphere_in_vehicle` also copies it to `g_collision.last_vehicle_hit_pos` |
| +0x74 | hit_normal | H | every worker on a hit: `collision_sphere_in_dynamics`, `collision_sphere_in_primitive_volume`, `collision_sphere_in_vehicle`, `collision_sphere_vs_aabb`, `collision_sphere_vs_edge`, `collision_sphere_vs_triangle` | the entry points (copied out) | - |
| +0x80 | hit_entry | H | the entry points (0), every worker on a hit | `collision_test_sphere_swept` (its return value) | the type-`0x40` and `0x46` arms copy the first `0x88` bytes |
| +0x84 | unread_84 | U | the two entry points (0) | - | no register access in the five units |

### 2c. `tCBoxParam`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | min | H | `collision_test_moving_box` | `collision_box_in_tree_level`, `collision_box_in_primitive_volume`, `collision_box_in_dynamics` (type `0x41`) | the min / max over the box's eight corners under both transforms |
| +0x0c | max | H | `collision_test_moving_box` | the same three | - |
| +0x18 | unread_18 | U | - | - | no access through the record in the three box workers |
| +0x3c | centre | H | `collision_test_moving_box` | `collision_box_in_dynamics` (types `0x40`, `0x42`, `0x44`), `collision_box_in_primitive_volume` | the box centre under the matrix |
| +0x48 | plane_point | M | `collision_test_moving_box` | `collision_box_in_tree_level` | its distance to a triangle's plane is tested |
| +0x54 | bound_radius | M | `collision_test_moving_box` | `collision_box_in_dynamics`, `collision_box_in_primitive_volume` | added to the object's `radius`; how the entry point computes it is open (§8) |
| +0x58 | plane_dist_sq | M | `collision_test_moving_box` | `collision_box_in_tree_level` | compared with the squared plane distance |
| +0x5c | unread_5c | U | - | - | no store, no access |
| +0x74 | dynamic_mask | H | `collision_test_moving_box` (its seventh argument) | `collision_box_in_dynamics` | `-1` skips the dynamic pass |
| +0x78 | static_mask | M | `collision_test_moving_box` (its eighth argument) | - | `-1` skips the static pass; the tree walk tests no mask |

### 2d. `tgcDummy2`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | radius | H | `human_test_move_coll` (0.4, 0.35, 0.35), `human_test_move_coll_in_owner` | `collision_test_character_proxy`, `collision_test_character_proxy_in_vehicle` | one swept-sphere test per radius |
| +0x0c | centre | H | the two callers | the two tests | - |
| +0x30 | motion | H | the two callers | the two tests | - |
| +0x3c | static_mask | H | `human_test_move_coll` (`0x800000`, `0x880000` for a human that is not the player); `human_test_move_coll_in_owner` leaves it unset | the two tests (passed as the swept test's static mask) | - |
| +0x40 | dynamic_mask | H | the two callers | the two tests | - |
| +0x44 | result_pos | H | the two tests: `collision_test_character_proxy`, `collision_test_character_proxy_in_vehicle` | the two callers | - |
| +0x50 | hit_normal | M | `collision_test_character_proxy` (the in-vehicle test stores only `result_pos`) | - | no read in the two callers |
| +0x5c | unread_5c | U | - | - | no access in the two tests |
| +0x60 | hit_obj | M | `collision_test_character_proxy` | - | at most ten iterations; the vehicle form writes none; no read in the two callers |
| +0x88 | last_iteration | M | the two tests | - | at most 9; at most 3 in the vehicle form; no read in the two callers |

### 2e. `tDynamicCollObject`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | type | H | every inserter (`structs/collision.md` §5c), `pedestrian_set_model`, `pedestrian_create_model`, `box_build_dyn_collision_from_frame`, `detector_create_dynb_coll`, `human_ai` (bit `0x20` of a pane it breaks), `game_create_track_effect`, `game_create_track_effect_with_up`, `game_box_add`, `door_game_init`, `airplane_game_init`, `bottle_ctor`, `bottle_game_init`, `bridge_game_init`, `detector_create_colls`, `dog_game_init`, `spike_strip_ctor`, `spike_strip_game_init`, `bendable_plant_game_init`, `pumper_game_init`, `pumper_ai`, `seagull_flock_ctor`, `seagull_flock_game_init`, `railway_switch_ctor`, `railway_switch_game_init`, `wagon_ctor`, `wagon_game_init` | `human_ai`, `collision_line_in_dynamics`, `collision_line_in_dynamics_inner`, `collision_sphere_in_dynamics`, `collision_box_in_dynamics`, `collision_line_in_vehicle`, `collision_sphere_in_vehicle`; `vehicle_body_coll_resolve`, `police_manager_register_collision_offence_for_target`, `car_react_to_collision`, `ai_path_revalidate_for_actor`, `entity_action_tick`, `human_do_climb`, `player_ai_walk`, `player_ai_car_fire`, `player_ai_drive`, `airplane_fly_along_route`, `railway_collide`, `wagon_ai`, `bottle_ai_tick` | §5 |
| +0x04 | frame | M | `physical_object_game_init`, `vehicle_game_init`, `box_build_dyn_collision_from_frame`, `detector_create_dynb_coll`, `door_game_init`, `airplane_game_init` | `car_react_to_collision`, `human_ai`, `player_ai_walk`, `player_ai_car_fire`, `player_ai_drive`, `game_tick_shoot`, `railway_collide` | no read in the five units |
| +0x08 | mask | H | the inserters (pedestrian `0x100`, physical object `0x800`, blood decal `0x200001`, vehicle `0x201` / `0x202`), `box_build_dyn_collision_from_frame`, `detector_create_dynb_coll`, `game_create_track_effect`, `game_create_track_effect_with_up`, `game_box_add`, `door_game_init`, `airplane_game_init`, `bottle_game_init`, `bridge_game_init`, `detector_create_colls`, `dog_game_init`, `drop_in_weapon_game_init`, `spike_strip_game_init`, `pumper_game_init`, `pumper_ai`, `seagull_flock_game_init`, `railway_switch_game_init`, `wagon_game_init` | every dynamic query, `collision_sphere_in_dynamics` | - |
| +0x0c | bucket | H | `collision_dyn_insert`, `collision_dyn_erase`, `collision_dyn_update` | the same three | `collision_dyn_insert` requires 0 |
| +0x10 | centre | H | the inserters, the owners' per-tick updates (the vehicle's `vehicle_reset`, `vehicle_reset_from_frame`, `vehicle_update_visuals`, `vehicle_set_special_dynamic_colls`), `airplane_game_init`, `airplane_update`, `car_extended_scan_frame_tags`, `detector_create_colls`, `detector_update`, `dog_game_init`, `dog_update`, `human_create_dyn_colls`, `human_update_dyn_coll`, `pumper_ai`, `pumper_game_init`, `pumper_update`, `rail_passenger_create_coll`, `rail_passenger_update_coll`, `railway_add_person`, `railway_update`, `box_build_dyn_collision_from_frame`, `detector_create_dynb_coll`, `railway_game_init`, `game_create_track_effect`, `game_create_track_effect_with_up`, `game_box_add`, `game_box_recompile_for_car`, `door_ai`, `door_game_init`, `door_save_game_load`, `door_set_open_angle`, `bottle_update`, `bottle_game_init`, `bridge_game_init`, `spike_strip_game_init`, `spike_strip_activate`, `bendable_plant_game_init`, `seagull_flock_game_init`, `railway_switch_set_coll_pos`, `wagon_save_game_load`, `wagon_update`, `wagon_game_init` | `collision_dyn_insert`, `collision_dyn_update`, every dynamic query, `collision_sphere_in_dynamics`, `game_create_track_effect`, `game_create_track_effect_with_up`, `spike_strip_game_init`, `spike_strip_activate` | the cell is computed from x and z |
| +0x1c | radius | H | the inserters, `box_build_dyn_collision_from_frame`, `detector_create_dynb_coll`, `game_create_track_effect`, `game_create_track_effect_with_up`, `game_box_add`, `door_game_init`, `airplane_game_init`, `bottle_game_init`, `bridge_game_init`, `detector_update`, `detector_create_colls`, `dog_game_init`, `spike_strip_game_init`, `bendable_plant_game_init`, `pumper_game_init`, `pumper_ai`, `seagull_flock_game_init`, `railway_switch_game_init`, `wagon_game_init` | every dynamic query (broad phase); `vehicle_body_coll_resolve`; `ai_path_find_spec_node_from_coll_list`, `ai_path_find_spec_node_from_plane`, `ai_path_find_spec_node_from_positions` (a car blocker's bounding radius), `collision_line_in_dynamics_inner`, `collision_sphere_in_dynamics` | - |
| +0x20 | cylinder_radius | M | - | `collision_sphere_in_dynamics` (type `0x43`) | no PC code builds a type-`0x43` object |
| +0x24 | box_min | H | the inserters (a pedestrian `(-0.5, 0, -0.5)`), `car_extended_scan_frame_tags`, `box_build_dyn_collision_from_frame`, `detector_create_dynb_coll`, `game_box_add`, `door_game_init`, `airplane_game_init`, `spike_strip_game_init`, `seagull_flock_game_init` | the type-`0x40`, `0x41`, `0x46` arms, `box_build_dyn_collision_from_frame`, `collision_line_in_dynamics_inner`, `collision_sphere_in_dynamics`, `game_box_add`, `bridge_game_init`, `detector_create_colls`, `dog_game_init`, `spike_strip_game_init`, `bendable_plant_game_init`, `pumper_game_init`, `pumper_ai`, `wagon_game_init` | - |
| +0x30 | box_max | H | the inserters (a pedestrian `(0.5, 1.8, 0.5)`), `car_extended_scan_frame_tags`, `box_build_dyn_collision_from_frame`, `game_box_add`, `door_game_init`, `airplane_game_init`, `spike_strip_game_init`, `seagull_flock_game_init` | the same arms, `box_build_dyn_collision_from_frame`, `collision_line_in_dynamics_inner`, `collision_sphere_in_dynamics`, `bridge_game_init` | - |
| +0x3c | world | H | `pedestrian_set_model`, `physical_object_game_init`, `vehicle_game_init`, `box_build_dyn_collision_from_frame`, `detector_create_dynb_coll`, `door_game_init`, `airplane_game_init` | `collision_line_in_dynamics`, `collision_sphere_in_dynamics` (types `0x40`, `0x46`), `collision_line_in_vehicle`, `collision_sphere_in_vehicle`, `collision_line_in_dynamics_inner`, `dog_update`, `spike_strip_activate` | a pointer into the frame's matrix |
| +0x40 | inv_world | H | `pedestrian_set_model`, `pedestrian_create_model`, `vehicle_game_init`, `box_build_dyn_collision_from_frame`, `detector_create_dynb_coll`, `door_game_init`, `airplane_game_init` | the same two, `collision_find_dynamic_line_hits` (passed as the matrix of `S_vector::operator*=`), `collision_line_in_dynamics` (passed as the matrix of `S_vector::operator*=`), `collision_line_in_vehicle` (passed as the matrix of `S_vector::operator*=`), `collision_sphere_in_vehicle` (passed as the matrix of `S_vector::operator*=`), `collision_line_in_dynamics_inner`, `collision_sphere_in_dynamics`, `dog_update` | the pedestrian points it at its own copy |
| +0x44 | owner | H | the inserters (a physical object stores itself, a vehicle its `C_car`), `box_build_dyn_collision_from_frame`, `detector_create_dynb_coll`, `door_game_init`, `airplane_game_init`, `bendable_plant_game_init` | `bendable_plant_push_element` (owner kind `0x1d`), `box_ai_tick` (passes it to `box_contact_slot_acquire`); `vehicle_body_coll_resolve`, `police_manager_register_collision_offence_for_target`, `ai_vis_logs_tick` (the owner of each dynamic hit on a line of sight), `car_react_to_collision`, `collision_line_in_dynamics_inner`, `collision_sphere_in_dynamics`, `entity_process_command`, `human_ai`, `human_movement_intern`, `entity_action_tick`, `human_do_climb`, `player_ai_walk`, `player_ai_car_fire`, `player_ai_drive`, `game_tick`, `game_tick_shoot`, `airplane_fly_along_route`, `railway_collide`, `wagon_ai`, `bottle_ai_tick` | - |

### 2f. `tCollTreeLevel`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | count | H | `collision_load_level` (from the file) | `collision_line_in_tree_level`, `collision_sphere_in_tree_level`, `collision_box_in_tree_level`, `collision_collect_tree_level_in_sphere`, `collision_classify_static_primitives` | - |
| +0x04 | entries | H | `collision_load_level` (points at the dword after the header) | the same five, `collision_classify_static_primitives` | each entry is relocated from a file index to a pointer by its kind byte ² |
| +0x08 | entry_bytes | U | `collision_load_level` (points after the entries) | - | count bytes, padded to 4; no read in the five units |
| +0x0c | top | H | `collision_load_level` (from the file) | `collision_test_line_vertical`, `collision_test_moving_box`, `collision_collect_static_hits_in_sphere` | a cell is walked only when the query reaches below its top |

² A file entry's high byte is its kind: `0x00` a triangle (offset into the triangle array), `0x80`
.. `0x84` a primitive of that kind (offset into that kind's array, `structs/collision.md` §7).

### 2g. `g_volume_triface`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | the level file, `collision_classify_static_primitives` (low byte) | every static walker (the masks, `& 0xa0`), `collision_line_in_tree_level` (the solve code), `human_game_init`, `human_activate` | §5a |
| +0x04 | v0 | H | `collision_load_level` (vertex index to pointer) | `collision_line_in_tree_level`, `collision_box_in_tree_level`, `collision_sphere_vs_triangle`, `collision_classify_static_primitives` | in the file: vertex index in the low word, frame index in the high word ³ |
| +0x08 | v1 | H | `collision_load_level` | the same, `collision_classify_static_primitives` | - |
| +0x0c | v2 | H | `collision_load_level` | the same | - |
| +0x10 | normal | H | the level file | the triangle tests, `collision_classify_static_primitives`, `collision_line_in_primitive_volume` (by address), `collision_sphere_in_primitive_volume` (by address) | - |
| +0x1c | plane_d | H | the level file | `collision_line_in_tree_level`, `collision_sphere_vs_triangle` | - |

³ Frame index `0x7fff` means the vertices are in the level's own vertex array; any other index
takes them from that frame's mesh.

### 2h. `I3D_bbox`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | min | H | the engine (`vehicle_body_coll_resolve` passes a model's box at its `+0x5c`), `vehicle_colbody_head_copy`, `vehicle_colbody_head_vector_insert_n`, `vehicle_colbody_sphere_vector_copy_assign`, `vehicle_prepare_body_colls`, `airplane_game_init`, `detector_create_dynb_coll` | `collision_test_moving_box`, `vehicle_colbody_sphere_vector_copy_assign`, `vehicle_prepare_body_colls`, `i3d_dummy_set_bound_box`, `airplane_game_init`, `detector_create_dynb_coll` | `mission_open_bin` reads one from the scene file (chunk `0x4050`) |
| +0x0c | max | H | the engine, `vehicle_prepare_body_colls`, `airplane_game_init`, `detector_create_dynb_coll` | `collision_test_moving_box`, `vehicle_prepare_body_colls`, `i3d_dummy_set_bound_box`, `airplane_game_init`, `detector_create_dynb_coll` | - |

### 2i. `S_volume_tag_bytes`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | kind | H | the level file, `collision_classify_static_primitives` | `game_new_shoot`, `game_new_explosion`, `game_tick_shoot` | bits `0xc0` set = a primitive with a frame; the other readers take the word (§2g) |
| +0x01 | category_08 | H | the level file | - | part of the word a query's static mask is compared with (§2g) |
| +0x02 | category_10 | H | the level file | - | part of the same word; `0x20000` = control sign |
| +0x03 | material | H | the level file | `game_new_shoot`, `game_tick_shoot` | the index into `g_surface_material_table` |

### 2j. `U_volume_tag`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | flags | H | the level file, `game_new_explosion`, `game_tick_shoot`, `bridge_game_init` | `game_tick_shoot`, `game_new_explosion`, `bridge_game_init`, `bridge_update` | §5a |
| +0x00 | bytes | H | the level file | `game_new_shoot`, `game_tick_shoot`, `game_new_explosion` | - |

### 2k. `S_volume_head`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | tag | H | the level file, `bridge_game_init` | `game_new_shoot`, `game_tick_shoot`, `game_new_explosion`, `bridge_game_init`, `bridge_update` | through `S_shoot.hit_face` |
| +0x04 | frame | H | the level file | `game_new_shoot`, `game_tick_shoot`, `game_new_explosion` | read only behind the test of `0xc0` |

### 2l. `S_volume_oriented_box`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | tag | H | the level file, `bridge_game_init` | `bridge_game_init`, `bridge_update`, the `*_in_primitive_volume` workers | `bridge_game_init` sets `0x10000` |
| +0x04 | frame | H | the level file | `collision_find_hits_for_frame` | - |
| +0x08 | aligned_min | H | the level file | `collision_box_in_primitive_volume` | compared with the query's world bounds; no writer in the bridge |
| +0x14 | aligned_max | H | the level file | `collision_box_in_primitive_volume` | the same |
| +0x20 | box_min | H | the level file | `collision_line_in_primitive_volume`, `collision_sphere_in_primitive_volume`, `collision_collect_primitive_volume_in_sphere` | - |
| +0x2c | box_max | H | the level file | the same three | - |
| +0x38 | world | H | the level file, `bridge_update` | the same three, `bridge_game_init` | turns the hit back into the world |
| +0x78 | inv_world | H | the level file, `bridge_update` | `collision_line_in_primitive_volume`, `collision_sphere_in_primitive_volume`, `bridge_game_init` | moves the query into the box's space |

### 2m. `S_volume_rectangle`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | tag | H | the level file, `bridge_game_init` | `bridge_game_init`, `bridge_update`, the `*_in_primitive_volume` workers | as §2l |
| +0x04 | frame | H | the level file | `collision_find_hits_for_frame` | - |
| +0x08 | box_min | H | the level file | the `*_in_primitive_volume` workers, `collision_collect_primitive_volume_in_sphere` | x and z; y is read by the collector only |
| +0x14 | box_max | H | the level file | the same | the same |
| +0x20 | world | H | the level file, `bridge_update` | `collision_line_in_primitive_volume`, `collision_sphere_in_primitive_volume`, `collision_collect_primitive_volume_in_sphere`, `bridge_game_init` | - |
| +0x60 | inv_world | H | the level file, `bridge_update` | the `*_in_primitive_volume` workers, `bridge_game_init` | - |

### 2n. `U_volume_primitive`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | head | H | `bridge_game_init` | `bridge_game_init`, `bridge_update` | the kind, and the flag `0x10000` |
| +0x00 | oriented_box | H | `bridge_update` | `bridge_game_init`, `bridge_update` | its fields are §2l's |
| +0x00 | rectangle | H | `bridge_update` | `bridge_game_init`, `bridge_update` | its fields are §2m's |

## 3. Method family

None of the records is the receiver of a function. Every function that takes one is a
method of `g_collision`, listed in `structs/collision.md` §3; §4 maps each record to them.

### 3a. Construction & destruction

No constructor or destructor: the parameter blocks are filled on the entry points' stacks, and the
stored records come from the level file or from their owners' code.

### 3b. Accessors

No accessor.

### 3c. Behaviour

No method.

### 3d. Free helpers

No free helper.

## 4. Where each record is used

| Record | Filled by | Read by |
|---|---|---|
| `tCLineParam` | `collision_test_line_vertical`, `collision_test_line_vertical_inner_dyn`, `collision_test_line_horizontal_static`, `collision_test_line_horizontal_dynamic`, `collision_test_line_horizontal`, `collision_test_line_in_vehicle`, `collision_find_dynamic_line_hits` | `collision_line_in_dynamics`, `collision_line_in_dynamics_inner`, `collision_line_vs_aabb`, `collision_line_vs_aabb_from_inside`, `collision_line_in_primitive_volume`, `collision_line_in_tree_level`, `collision_line_in_vehicle` |
| `tCSphereParam` | `collision_test_sphere_swept`, `collision_test_sphere_in_vehicle` | `collision_sphere_in_dynamics`, `collision_sphere_vs_edge`, `collision_sphere_vs_triangle`, `collision_sphere_vs_aabb`, `collision_sphere_in_primitive_volume`, `collision_sphere_in_tree_level`, `collision_sphere_in_vehicle`, the hit callback `g_collision.next_owner_callback` |
| `tCBoxParam` | `collision_test_moving_box` | `collision_box_in_dynamics`, `collision_box_in_primitive_volume`, `collision_box_in_tree_level` |
| `tgcDummy2` | `human_test_move_coll`, `human_test_move_coll_in_owner` | `collision_test_character_proxy`, `collision_test_character_proxy_in_vehicle` |
| `tDynamicCollObject` | its owner (embedded in the actor; `structs/collision.md` §5c lists the inserters) | the `collision_dyn_*` family, every dynamic query, `collision_line_in_vehicle`, `collision_sphere_in_vehicle` (through a caller's `std::vector<tDynamicCollObject *>`) |
| `tCollTreeLevel` | `collision_load_level` | the `*_in_tree_level` walkers, `collision_collect_tree_level_in_sphere`, `collision_classify_static_primitives`, the cell walks of the entry points |
| `g_volume_triface` | `collision_load_level`, `collision_classify_static_primitives` | the tree-level walkers, `collision_sphere_vs_triangle`, the `*_in_primitive_volume` workers and `collision_collect_primitive_volume_in_sphere` (for a primitive entry), `collision_find_hits_for_frame` |
| `I3D_bbox` | the engine; `vehicle_body_coll_resolve` passes one to `thunk_collision_test_moving_box` | `collision_test_moving_box` |

## 5. The type and flag bytes

### 5a. `g_volume_triface.flags`

| Value | Meaning | Evidence |
|---|---|---|
| low byte `1`..`7` | a triangle's solve code: which two coordinates the inside test divides by, from the dominant normal axis and two degenerate-edge checks | `collision_classify_static_primitives` writes it, the switch of `collision_line_in_tree_level` reads it |
| low byte `0x80`..`0x84` | the entry is a primitive of that kind, not a triangle (`structs/collision.md` §7) | the walkers send any entry with `flags & 0xa0` to the `*_in_primitive_volume` workers |
| bit `0x20` | never hit by a line or sphere query | the entry points OR `0x20` into the static mask |
| bits 8..31 | category bits a query's static mask excludes | `static_mask & flags` skips the entry |
| byte `+0x03` | the surface material id (`def-files-docs/materialy.md`), part of the same word | `game_new_shoot`, `game_tick_shoot` |

Each primitive kind has its own record, whose first word is the same flags word and whose `+0x04` is its owning
`I3D_frame`. The low byte is the enum `E_volume_kind`; its names are this project's, from what the line worker does:

| Value | Meaning | Evidence |
|---|---|---|
| `0x80` `VOLUME_KIND_ORIENTED_BOX` | a box with a matrix, `0xb8` bytes (§1j) | the query goes through the inverse at `+0x78` into `collision_line_vs_aabb` |
| `0x81` `VOLUME_KIND_ALIGNED_BOX` | a world-aligned box, `0x20` bytes: minimum corner `+0x08`, maximum corner `+0x14` | `collision_line_vs_aabb` with the query as it is |
| `0x82` `VOLUME_KIND_SPHERE` | a sphere, `0x18` bytes: centre `+0x08`, radius `+0x14` | the root of the distance on x, y and z |
| `0x83` `VOLUME_KIND_RECTANGLE` | a flat rectangle with a matrix, `0xa0` bytes (§1k) | the cut with y = 0, then x and z against the corners |
| `0x84` `VOLUME_KIND_CYLINDER` | an upright cylinder without ends, `0x14` bytes: centre x `+0x08`, centre z `+0x0c`, radius `+0x10` | the root of the distance on x and z only, the normal has y 0 |

The workers receive every kind as `g_volume_triface *`.

### 5b. `tDynamicCollObject.type`

The shape the dynamic queries dispatch on (`(type & 0xff) - 0x40`), and which fields it uses:

| Value | Meaning | Evidence |
|---|---|---|
| `0x40` | oriented box: `box_min` / `box_max` in object space, tested after the query is moved by `inv_world` | the `0x40` arms of the line, sphere and box dispatchers |
| `0x41` | axis-aligned box: `box_min` / `box_max` in world space | the `0x41` arms |
| `0x42` | sphere: `centre`, `radius` | the `0x42` arms |
| `0x43` | vertical cylinder: `centre`, `cylinder_radius`, tested on x and z | the `0x43` arm of `collision_sphere_in_dynamics` |
| `0x44` | sphere: `centre`, `radius`; the sphere arm also tests the query direction against the centre offset | the `0x44` arms |
| `0x46` | as `0x40`, with the matrix's uniform scale applied to the query radius | the `0x46` arm of `collision_sphere_in_dynamics` |
| `0x47` | a bendable plant clone, pushed and never hit | `bendable_plant_push_element` |
| `0x48` | a blood decal sphere, never hit | the querying actor's collision-tester callback |

The per-type behaviour, the inserters and the reachable set are in `structs/collision.md` §5c.

## 6. PC vs PS2

* **Type names.** All eight names are the PS2 build's parameter types of the `g_collision`
  methods (`LineInTreeLevel__11g_collisionFP14tCollTreeLevelR11tCLineParam`,
  `SphereInFace__11g_collisionFP16g_volume_trifaceR13tCSphereParamRi`,
  `BoxInTreeLevel__11g_collisionFP14tCollTreeLevelR10tCBoxParam`,
  `TestPanak2__11g_collisionFP9tgcPanak2`, `DynInsert__11g_collisionFP18tDynamicCollObject`,
  `_TestDBox__11g_collisionFRC8I3D_bboxRC8S_matrixRC8S_matrixRC8S_vectorRC8S_vectorRC8S_vectorUiUi`).
  `tgcDummy2` translates `tgcPanak2` ("panak" = dummy, the user's choice of word).
* **`tCBoxParam` rebase.** PC `+0x00` maps to PS2 `+0x50`, proven on `BoxInTreeLevel` and
  `BoxInNonFace`; the PS2 entry point also ORs `0x08` into the dynamic mask and `0x20` into the
  static mask, where the PC passes the caller's values. The sphere block's fields sit at different
  offsets entirely.
* **The convex records** `tDynamicCollObjectConvex` and `g_volume_convex` are PS2-only
  (`structs/collision.md` §9b).

## 7. Related

`structs/collision.md` (the `g_collision` methods, the grid, the static level, the type table) ·
`structs/pedestrian.md`, `structs/physical_object.md`, `structs/box.md`, `structs/door.md`,
`structs/human.md`, `structs/blood.md`, `structs/bendable_plant.md` (owners of embedded
`tDynamicCollObject`s) · `structs/mission.md` (`I3D_bbox` in the scene file) ·
`Game-ghidra.exe.functions.md` (the `collision_*` rows).

## 8. Open items

1. **`tCBoxParam` middle.** How `collision_test_moving_box` computes `plane_point`,
   `bound_radius` and `plane_dist_sq` is not decoded: the decompiler hides the destinations of its
   vector-helper calls, and the disassembly shows temporaries copied into the block. `+0x18..+0x3b`
   and `+0x5c..+0x73` have no access.
2. **The primitive records.** The five primitive kinds `0x80`..`0x84` have known sizes and a known
   `+0x04` frame; `0x80` and `0x83` are typed (§1j, §1k), the other three by offset only (§5a), and the workers' parameter still
   has the triangle's type.
3. **`tCollTreeLevel.entry_bytes`.** The loader lays out one byte per entry after the pointer
   array; nothing in the five units reads it.
