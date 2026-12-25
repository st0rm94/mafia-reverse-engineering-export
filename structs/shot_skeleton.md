# `C_ShotSkeleton` — the per-limb hit locator

**Created** 2026-08-26 11:13 +0200 · **Modified** 2026-12-25 02:09 +0100

`C_ShotSkeleton` answers one question: *when a shot ray passes near a person, which body part
did it hit?* It does that by wrapping the character's animated skeleton in **ten capsules**,
each stretched between a pair of named joints, and returning the **body-part id** of the
nearest capsule the ray intersects.

| | |
|---|---|
| PC prefix | `shot_skeleton_` |
| PC kind (`+0x10`) | - |
| PC vtable | - |
| PC base class | - |
| PC instance size | `0x130`, embedded in `C_human` at `+0x2dc` (§4) |
| PC constructor | -: the object holds raw `I3D_frame *` it does not own, and has no destructor either |
| PC translation unit | `[0x005922c0, 0x005929c0)`, opened by the unit's own CRT pair and closed by the next unit's `crt_static_init_event_msg`: 4 starts, all named |
| PS2 class | `C_ShotSkeleton`, 2 methods |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

```c
typedef struct C_ShotSkeleton {            /* 0x130 bytes */
    /* +0x00 */ I3D_frame *joint[16];      // [H] the joints, resolved by name at Init (§5)
    /* +0x40 */ S_bone    bone[10];        // [H] the capsules, a verbatim copy of the template (§5)
} C_ShotSkeleton;
```

**Why these counts.** `joint` has one entry per name in the 16-entry table `g_shot_skeleton_joint_names`:
each entry is the `I3D_frame *` the model's find-by-name virtual returns for that name. `bone` has one entry per
capsule of the 10-entry table `g_shot_skeleton_template_bones`: arms and legs take two capsules a side, the
torso and the head one each. Both loops in `shot_skeleton_init` run to exactly those counts. The bone table is
copied into every instance rather than shared, so an instance could be retuned per character; nothing located
does so.

### 1a. `S_bone`

```c
typedef struct S_bone {                    /* 0x18 bytes */
    /* +0x00 */ uint32_t joint_a;          // [H] index into joint[], the capsule axis's start
    /* +0x04 */ uint32_t joint_b;          // [H] index into joint[], the capsule axis's end
    /* +0x08 */ float    t_start;          // [H] parametric start along the a->b segment
    /* +0x0c */ float    t_end;            // [H] parametric end along the a->b segment
    /* +0x10 */ float    radius;           // [H] capsule radius, world units
    /* +0x14 */ E_body_part body_part;     // [H] the value shot_skeleton_test_collision returns (§2b)
} S_bone;
```

## 2. Field evidence

Both methods walk the arrays with a moving pointer, so the cells come from reading the two bodies.

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | joint | H | `shot_skeleton_init` | `shot_skeleton_test_collision` | 16 handles |
| +0x40 | bone | H | `shot_skeleton_init` | `shot_skeleton_test_collision` | 10 records of 0x18 |

### 2a. `S_bone`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | joint_a | H | `shot_skeleton_init` | `shot_skeleton_test_collision` | template value |
| +0x4 | joint_b | H | `shot_skeleton_init` | `shot_skeleton_test_collision` | template value |
| +0x8 | t_start | H | `shot_skeleton_init` | `shot_skeleton_test_collision` | may be negative: the capsule over-runs its bone |
| +0xc | t_end | H | `shot_skeleton_init` | `shot_skeleton_test_collision` | may exceed 1 |
| +0x10 | radius | H | `shot_skeleton_init` | `shot_skeleton_test_collision` | offsets the two side planes |
| +0x14 | body_part | H | `shot_skeleton_init` | `shot_skeleton_test_collision` | the return value |

### 2b. `E_body_part` — the struck part of a human

A 4-byte enum: `S_bone.body_part`, the return value of `shot_skeleton_test_collision`, the `body_part` parameter of every `*_hit` override
(slot 31) and `S_msg_hit.body_part` (`structs/net_event_msg.md` §1g). The value names are this project's.

| Value | Name | Set or passed by |
|---|---|---|
| 0 | `BODY_PART_NONE` | `shot_skeleton_test_collision` (miss); as a constant `airplane_update`, `actor_apply_explosion_damage`, `car_update`, `dog_ai`, `fire_tick`, `game_new_explosion`, `game_tick_shoot`, `human_ai`, `human_collision`, `human_shooting` |
| 1 | `BODY_PART_RIGHT_ARM` | the template; `human_hit` (a strong explosion takes 1 to 4 at random) |
| 2 | `BODY_PART_LEFT_ARM` | the same |
| 3 | `BODY_PART_RIGHT_LEG` | the same; `human_hit` (a dog bite takes 3 or 4 at random) |
| 4 | `BODY_PART_LEFT_LEG` | the same |
| 5 | `BODY_PART_TORSO` | the template; `human_hit`; `human_ai` (torso or head at random); as a constant `bridge_collision`, `car_extended_update`, `car_update`, `human_do_throw_occupant_from_car`, `human_movement_intern`, `opponent_play_death`, `pedestrian_spawn_gang_on_hit`, `program_process_command`, `railway_hit` |
| 6 | `BODY_PART_HEAD` | the template; `human_ai` |

## 3. Method family

2 of 2 PS2 methods mapped; the class is closed. The unit's CRT pair has no PS2 counterpart.

### 3a. Construction & destruction

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x005922c0 | `crt_static_init_shot_skeleton` | the translation unit | - | - | - | the unit's `.CRT$XCU` initializer |
| 0x005922e0 | `crt_atexit_register_shot_skeleton` | the translation unit | - | - | - | registers the unit's static destructor |

### 3b. Accessors

None.

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x005922f0 | `shot_skeleton_init` | `Init__14C_ShotSkeletonFP9I3D_frame` | 0x002e73e0 | CONFIRMED | resolve all 16 joints from the model, then copy the 10-capsule template in |
| 0x00592350 | `shot_skeleton_test_collision` | `TestCollision__14C_ShotSkeletonFRC8S_vectorRC8S_vectorf` | 0x002e74c0 | CONFIRMED | test a ray against all 10 entries (§6); return the `E_body_part` of the nearest hit, `BODY_PART_NONE` for a miss |

### 3d. Free helpers

None.

## 4. Where the object lives

🔑 **`C_human` EMBEDS one at `+0x2dc`.** There is no separate allocation and no pointer: the
skeleton is part of every person.

The decomp cannot show this — both methods are `__thiscall`, so the receiver travels in ECX
and Ghidra renders the calls with no receiver argument at all. The ECX load in front of each of the
six callsites of the two methods, read from the disassembly, settles it:

| callsite in | ECX form | reading |
|---|---|---|
| `human_game_init` | `lea ecx,[ebp + 0x2dc]` | EMBEDDED at `C_human+0x2dc` |
| `human_change_model` | `lea ecx,[esi + 0x2dc]` | same |
| `human_ai` | `lea ecx,[edi + 0x2dc]` | same |
| `game_tick_shoot` | `lea ecx,[edi + 0x2dc]` | same |
| `pedestrian_crowd_hit` ×2 | `lea ecx,[esp + 0x48]` / `[esp + 0x50]` | a STACK temporary — the ambient crowd builds one on the fly rather than owning one. Both forms address the same object once the pushes are counted: `shot_skeleton_init` runs on it with the struck pedestrian's model, then the test |

**Corroboration from a different direction.** The object is `0x40` (16 joint handles) +
10 × `0x18` (the capsule table) = **`0x130`** bytes, so it spans `+0x2dc..+0x40c` — and
`+0x40c` is the documented `movement_mode` field. The size and the neighbour agree without
either being derived from the other. This is the same shape of argument that pinned the
`anim_machine` at `C_human+0xbc` (`structs/anim_machine.md` §4).

## 5. The joint names and the capsule table (decoded from `Game.exe`)

`g_shot_skeleton_joint_names` (`0x0064dfc0`) is 16 `char *`, resolved at Init through the
model's `I3D_frame` find-by-name virtual with a `0xffff` search mask:

| # | name | # | name | # | name |
|---|---|---|---|---|---|
| 0 | `r_hand` | 6 | `l_hand` | 12 | `base` |
| 1 | `r_elbow` | 7 | `l_elbow` | 13 | `back1` |
| 2 | `r_arm` | 8 | `l_arm` | 14 | `back3` |
| 3 | `r_foot` | 9 | `l_foot` | 15 | `neck` |
| 4 | `r_shin` | 10 | `l_shin` | - | - |
| 5 | `r_thigh` | 11 | `l_thigh` | - | - |

`g_shot_skeleton_template_bones` (`0x0064e000`) is the ten capsules:

| # | from → to | t_start | t_end | radius | body part |
|---|---|---|---|---|---|
| 0 | `r_hand` → `r_elbow` | -0.5 | 1.2 | 0.06 | **1** right arm |
| 1 | `l_hand` → `l_elbow` | -0.5 | 1.2 | 0.06 | **2** left arm |
| 2 | `r_elbow` → `r_arm` | 0.0 | 1.3 | 0.08 | **1** right arm |
| 3 | `l_elbow` → `l_arm` | 0.0 | 1.3 | 0.08 | **2** left arm |
| 4 | `r_foot` → `r_shin` | -0.3 | 1.1 | 0.10 | **3** right leg |
| 5 | `l_foot` → `l_shin` | -0.3 | 1.1 | 0.10 | **4** left leg |
| 6 | `r_shin` → `r_thigh` | 0.1 | 1.2 | 0.12 | **3** right leg |
| 7 | `l_shin` → `l_thigh` | 0.1 | 1.2 | 0.12 | **4** left leg |
| 8 | `back1` → `back3` | -0.5 | 1.2 | 0.17 | **5** torso |
| 9 | `back3` → `neck` | 0.5 | 3.0 | 0.12 | **6** head / neck |

Two things worth noticing. The extents are deliberately **not** `[0, 1]`: a capsule usually
over-runs its bone at both ends (`-0.5 .. 1.2`) so the gaps between limbs stay covered. And
the head capsule runs `0.5 .. 3.0` along `back3 → neck`, i.e. it starts halfway up the neck
bone and extends to **three times** its length — that is how a head with no head joint gets a
hit volume.

The body-part ids are what the shooting code consumes; the class itself never interprets them
(§6a).

## 6. How the test works

`shot_skeleton_test_collision(from, dir, max_dist_sq)` tests the straight line from `from` along `dir` against the ten
entries of `bone` in order. An entry is not round for this test: it is a flat rectangle turned towards the shot. Its
middle line runs from `joint_a` to `joint_b`, cut to `t_start` .. `t_end`; its half width is `radius`; there are no round
ends. For each entry:

1. it brings the world matrices of both joints up to date (behind the `I3D_frame` `& 0x20` dirty flag) and takes the bone
   axis `joint_b.pos - joint_a.pos`;
2. `side` is the unit vector across bone and shot, times `radius`. A shot along the bone gives no such vector (`|len²| <
   1e-08`); then ±1 on one coordinate axis is used;
3. the line must pass between the two long edges and between the two ends;
4. the hit parameter is where the line meets the plane of the rectangle, in lengths of `dir`, plus `0.01 * i`. The entry
   is kept when the square of that sum is below the best square so far.

`max_dist_sq` seeds the best square, so a caller can cap the distance; `human_ai` and `pedestrian_crowd_hit` pass
`FLT_MAX`. The return is `bone[i].body_part`, or `BODY_PART_NONE` without a hit.

The `0.01 * i` is a tie-break, not a distance: at nearly the same distance the entry with the smaller index wins, arms
before legs before torso before head. That holds in front of the start. Because the parameter is squared, its sign is
lost: an entry behind the start of the shot counts as a hit too when it is near enough. No other test of the sign is in
the function (static reading, not observed in game).

### 6a. What the body part decides

| caller | what it does with the result |
|---|---|
| `game_tick_shoot` (a bullet) | passes the part to the victim's `Hit` (vtable slot 31). For a gunshot `human_hit` scales the damage by it — arms x0.3, legs x0.5, torso x1.0, head x1.5 — subtracts the scaled damage from the matching limb health (part 1 `EnergyHandR` `+0x64c`, 2 `EnergyHandL` `+0x648`, 3 `EnergyLegR` `+0x654`, 4 `EnergyLegL` `+0x650`; `structs/human.md`) and then from `cur_health` `+0x644` |
| `human_ai` (a melee strike) | uses the test only as hit or miss: the part it then passes to the victim's `Hit` is `5 + rand_range(2)`, torso or head at random |
| `pedestrian_crowd_hit` (a hit on an ambient pedestrian) | passes the part to `pedestrian_hit`, which picks the hit-reaction animation stored at `+0x164` from it, two clips per part chosen by the hit angle; the pedestrian's damage does not depend on the part |

## 7. PC vs PS2

The class name, the two method names and both data-table names come from the PS2 symbol
table; the PC decomp could not have supplied any of them. The PC prefix drops the `C_` and
lowercases the rest.

| PC name | PS2 twin | PS2 VA | Status |
|---|---|---|---|
| `shot_skeleton_init` | `Init__14C_ShotSkeletonFP9I3D_frame` | `0x002e73e0` | CONFIRMED |
| `shot_skeleton_test_collision` | `TestCollision__14C_ShotSkeletonFRC8S_vectorRC8S_vectorf` | `0x002e74c0` | CONFIRMED |
| `g_shot_skeleton_joint_names` | `jointName` | - | CONFIRMED |
| `g_shot_skeleton_template_bones` | `vzoroveKosti` | - | CONFIRMED |

**2 PS2 methods, 2 PC twins — the class is CLOSED.** The source file is `g_shot.cpp`, from the
PS2 `__sinit_` manifest. No `C_ShotSkeleton` destructor exists on either build.

`vzoroveKosti` is Czech for *"template bones"*, which is exactly what the table is — the PC
name states that rather than transliterating.

**Build differences in the bodies, all cosmetic:**
* `Init` resolves joints through `I3D_frame` vtable slot `+0x38` on PC and `+0x50` on PS2 —
  the same virtual at a different index, since the two builds' `I3D_frame` vtables do not
  slot-align.
* `TestCollision` refreshes the second joint with the flag-guarded `UpdateWMatrixProc` on PC
  and the unguarded `UpdateWMatrix` on PS2. Same effect, one redundant test.
* PS2 does the vector normalise on the VU (`vrsqrt`/`vmulq` intrinsics) where PC uses x87.
  The degenerate ladder either side of it is identical.

## 8. Related

`structs/human.md` §6 (the embedding, from the `C_human` side) ·
`structs/anim_machine.md` §4 · `ghidra/Game-ghidra.exe.functions.md` (the function registry).

## 9. Open items

Nothing is open.
