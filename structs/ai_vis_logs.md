# `ai_vis_logs` — the NPC's sight log: eight seen actors, re-tested bone by bone

**Created** 2026-11-25 17:33 +0100 · **Modified** 2026-12-22 13:11 +0100

`ai_vis_logs` is a **sub-object EMBEDDED in `C_entity` at `+0xb04`** (`structs/entity.md` §7). It
is the first stage of NPC sight: a table of up to eight actors the NPC has in view, each re-tested
by a line of sight to one of six body bones per check. `ai_vis_logs_tick` turns a passing test into
a visual contact in the `ai_sensors` sub-object (`structs/ai_sensors.md` §1a) and a failing one into
a cancel, so `ai_sensors` holds what is SEEN and this table holds what is being LOOKED AT.

| | |
|---|---|
| PC prefix | `ai_vis_logs_` |
| PC kind (`+0x10`) | - |
| PC vtable | - |
| PC base class | - |
| PC instance size | `0xb0` — the owner pointer ends at `+0xb0`, and the next `C_entity` member, `ai_sensors`, starts at `C_entity+0xbb4` = `0xb04 + 0xb0` |
| PC constructor | - |
| PC translation unit | `[0x0040f700, 0x0043b000)`, the `C_entity` unit (`structs/entity.md` §8); this class is `[0x00410670, 0x004114d0)` inside it, with no foreign function |
| PS2 class | `ai_vis_logs` (tag `11ai_vis_logs`), 5 methods: 4 CONFIRMED twins, `TickCorpses` inlined into `ai_vis_logs_tick` (§3) |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

PC offsets, relative to the `ai_vis_logs` base. `ai_vis_logs_init` writes every field, so the
layout is closed: eight slots of `0x14` bytes, then four dwords.

```c
typedef struct ai_vis_logs {                // 0xb0 bytes, embedded at C_entity+0xb04
    /* +0x00 */ S_vis_log slot[8];             // [H] the seen-actor table, stride 0x14 (§1a)
    /* +0xa0 */ uint32_t  next_scan_ms;        // [H] mission clock of the next actor scan, every 1000 ms
    /* +0xa4 */ uint32_t  next_corpse_scan_ms; // [H] mission clock of the next corpse scan, every 2000 ms
    /* +0xa8 */ uint32_t  player_slot;         // [H] the slot holding the player, 666 = none
    /* +0xac */ C_entity *owner;               // [H] the owning entity; stored by ai_vis_logs_init
} ai_vis_logs;
```

The time stamps are the mission clock (`*(g_act_mission+0x24)+0x2b0c`), in milliseconds. 666 is
the project-wide "none" value, written in both forms here: `0x29a` in `player_slot` and
`666.0f` (`0x44268000`) in an empty slot's `distance`.

### 1a. `S_vis_log`

```c
typedef struct S_vis_log {                  // 0x14 bytes; ai_vis_logs.slot
    /* +0x00 */ uint32_t next_check_ms;        // [H] mission clock of the next line-of-sight check
    /* +0x04 */ float    distance;             // [H] head-to-actor distance; 666.0 = empty slot
    /* +0x08 */ uint32_t bone_mask;            // [H] bit i = bone i of the six was in sight at its last check
    /* +0x0c */ uint32_t bone_cursor;          // [H] the bone probed last, 0..5; seeded 5 so the first check probes bone 0
    /* +0x10 */ C_actor *actor;                // [H] the seen actor; the slot's key, NULL = empty
} S_vis_log;
```

The record has no developer name: the PS2 signatures pass only the actor (`AddEntity__11ai_vis_logsFPvfb`).

## 2. Field evidence

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | slot | H | per field, §2a | per field, §2a | 8 slots; `ai_vis_logs_init`, `ai_vis_logs_add_entity`, `ai_vis_logs_del_entity` and the check loop of `ai_vis_logs_tick` walk all eight |
| +0xa0 | next_scan_ms | H | `ai_vis_logs_init` (= 0), `ai_vis_logs_tick` (= now + 1000), `entity_load_vis_logs` | `ai_vis_logs_tick` (the scan runs when it is below now), `entity_save_vis_logs` | the only scalar the savegame block carries (§4c) |
| +0xa4 | next_corpse_scan_ms | H | `ai_vis_logs_init` (= 0), `ai_vis_logs_tick` (= now + 2000) | `ai_vis_logs_tick` | gates the corpse scan of §4b |
| +0xa8 | player_slot | H | `ai_vis_logs_init` (= 666), `ai_vis_logs_add_entity` (the slot a player add takes), `ai_vis_logs_del_entity` (= 666 when the removed actor is the player) | `ai_vis_logs_add_entity` | no add evicts the slot it names unless the newcomer is the player (§4a) |
| +0xac | owner | H | `ai_vis_logs_init` | `ai_vis_logs_tick` | the owning `C_entity`: skipped in the scan; the tick reads its vehicle, its AI state and writes its threat ramp (paragraph below) |

**Owned by another object:** through `owner`, `+0x98` -> `structs/human.md` (`vehicle_link`),
`+0xf34` -> `structs/entity.md` (`threat`), `+0xf40` -> `structs/entity.md` (`ai_state`); on the
seen actor, `+0x5d` -> `structs/actor.md` (`alive`), `+0x5e` -> `structs/actor.md`
(`death_processed`), `+0x98` -> `structs/human.md` (`vehicle_link`), `+0xa74` -> `structs/human.md`
(`last_attacker`).

### 2a. `S_vis_log`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | next_check_ms | H | `ai_vis_logs_init`, `ai_vis_logs_add_entity` (= 0), `ai_vis_logs_tick` (now + 167, or now + 367 when the owner's log of the actor has relation 3; + 334 by the bone rule of §4a), `entity_load_vis_logs` | `ai_vis_logs_tick` (a slot is checked when it is below now), `entity_save_vis_logs` | - |
| +0x04 | distance | H | `ai_vis_logs_init` (= 666.0), `ai_vis_logs_add_entity` (the caller's distance), `ai_vis_logs_del_entity` (= 666.0), `ai_vis_logs_tick` (the measured head-to-actor distance), `entity_load_vis_logs` | `ai_vis_logs_add_entity` (the eviction order), `ai_vis_logs_tick` (against `entity_get_sight_range`, and the distance falloff of §4a), `entity_save_vis_logs` | 666.0 marks an empty slot |
| +0x08 | bone_mask | H | `ai_vis_logs_init`, `ai_vis_logs_add_entity`, `ai_vis_logs_del_entity` (= 0), `ai_vis_logs_tick`, `entity_load_vis_logs` | `ai_vis_logs_tick` (sums `g_ai_vis_bone_weights` over the set bits), `entity_save_vis_logs` | six bits, one per bone of `Back2`..`Back7` |
| +0x0c | bone_cursor | H | `ai_vis_logs_init`, `ai_vis_logs_del_entity` (= 5), `ai_vis_logs_tick` (= (cursor + 1) % 6), `entity_load_vis_logs` | `ai_vis_logs_tick`, `entity_save_vis_logs` | `ai_vis_logs_add_entity` keeps the cursor of the actor the slot held before |
| +0x10 | actor | H | `ai_vis_logs_init`, `ai_vis_logs_del_entity` (= NULL), `ai_vis_logs_add_entity`, `entity_load_vis_logs` (the actor found by its saved frame name) | `ai_vis_logs_add_entity`, `ai_vis_logs_del_entity` (the key), `ai_vis_logs_tick`, `entity_save_vis_logs` (saves the actor's frame name, or `none`), `entity_can_safe_shoot` | the key every slot scan compares |

## 3. Method family

Coverage: 5 PS2 `11ai_vis_logs` methods, 4 CONFIRMED twins; `TickCorpses` has no PC function of its
own: `ai_vis_logs_tick` carries both PS2 bodies. The class has no PC-only function.

### 3a. Construction & destruction

The class has no constructor or destructor of its own: `ai_vis_logs_init` (§3c) is the named
`Init` the owner calls from `entity_game_init`, `entity_reset` and `entity_reset_state`, and the
script processor `program_process_command` calls it through `entity_get_ai_vis_logs`.

### 3b. Accessors

None.

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x00410670 | `ai_vis_logs_init` | `Init__11ai_vis_logsFPv` | 0x0030fa80 | CONFIRMED | stores `owner`, seeds each slot `{0, 666.0f, 0, 5, NULL}`, `player_slot` 666, both scan stamps 0; the same seed and `owner` at `+0xac` on both builds |
| 0x004106c0 | `ai_vis_logs_add_entity` | `AddEntity__11ai_vis_logsFPvfb` | 0x0030fb50 | CONFIRMED | refreshes the distance of a slot that holds the actor, else takes a victim slot (§4a); returns true when it wrote a slot. Sole caller `ai_vis_logs_tick` |
| 0x00410770 | `ai_vis_logs_del_entity` | `DelEntity__11ai_vis_logsFPvb` | 0x0030fc50 | CONFIRMED | resets the actor's slot to the init seed; the bool also resets `player_slot`. Callers `ai_vis_logs_tick`, `entity_invalidate_actor` |
| 0x004107d0 | `ai_vis_logs_tick` | `Tick__11ai_vis_logsFv` | 0x0030fce0 | CONFIRMED | the actor scan, the per-slot check and the corpse scan (§4); called by `entity_ai` at all 19 of its branches (`lea ecx, [esi+0xb04]`) and by `entity_action_tick` (through `entity_get_ai_vis_logs`) |
| - | - | `TickCorpses__11ai_vis_logsFv` | 0x00310c90 | inlined | the corpse scan of §4b, inside `ai_vis_logs_tick` |

### 3d. Free helpers

None.

## 4. What one tick does

`ai_vis_logs_tick` runs three passes, each from the owner's head position (`entity_get_head_pos`)
and head direction (`entity_get_head_dir`).

### 4a. The actor scan and the per-slot check

**The scan** (when `next_scan_ms` is below now; it then sets it to now + 1000) walks the mission's
actor list and takes every NPC (kind `0x1b`) or the player (kind 2) except the owner. A dead actor
(`alive` clear), one beyond `entity_get_sight_range`, or one behind the head (the cosine to the head
direction at most -0.26) is cancelled in `ai_sensors` and removed from the table; any other is added
with its distance. **The add** refreshes the slot that holds the actor; otherwise its victim is the
slot with the smallest distance that is still greater than the newcomer's (an empty slot holds
666.0), with `player_slot` protected unless the newcomer is the player, who then claims the slot.
When no slot qualifies the add fails and the actor is cancelled.

**The check** walks the eight slots. A slot whose actor is set and whose `next_check_ms` is below
now is checked unless the owner holds an `ai_logs` record of the actor with relation 0
(`structs/ai_logs.md`): it stores the distance and the next check time, and, inside sight range,
advances `bone_cursor` and casts a line from the head to that bone of `Back2`..`Back7` (the bone
name table at `0x00646408`) through the static and dynamic collision. A hit on anything but the
actor, the owner's vehicle or (for a human) the actor's own vehicle blocks the line; a car, door or
railway (kind 4, 6 or 8) blocks only when the engine's mesh test along the line also hits it. A clear line
sets the bone's bit and adds 334 ms when the bit was set before the check; a blocked line clears it and adds
334 ms only when the whole mask is 0 and the bone is bit 0 (the source tests `bit & mask == 0`).
The visibility is the sum of `g_ai_vis_bone_weights` (`{0.5, 0.15, 0.15, 0.1, 0.05, 0.05}`) over the
set bits, scaled by a distance falloff (2.0 - d/4 below 4 units, then 1 - (d - 4)/100), by the
actor's speed (vtable slot 28, `get_actor_speed`: a factor from 1 at rest to 3 from 2 units up) and
by the cosine to the head direction, clamped to 0..1. When it exceeds 1.05 minus
the owner's sight stat (`ai_character_get_sight`) the tick builds an `ai_visual_contact` and calls
`ai_sensors_new_visual_contact`; otherwise `ai_sensors_cancel_visual_contact`.

### 4b. The corpse scan

When `next_corpse_scan_ms` is below now (then now + 2000) the tick walks the display layer
(`g_act_mission+0x34`) for dead NPCs (kind `0x1b`, `death_processed` set) inside sight range, in
front of the head (cosine at least 0.18) and in clear line of sight. For a corpse whose `ai_logs`
record is missing or not the death record (`+0x04` != 666) it says talk group 3 (`ai_talkman_say`)
unless the owner's AI state is 3 or 4; when
the owner holds no log of the corpse at all it sets the owner's threat ramp (`+0xf3c` = 10000,
`+0xf34` = 2.0, `+0xf38` = -0.0001) and sends entity event `0x16`; and when the corpse's
`last_attacker` has a non-zero relation in the owner's logs, seen in the last 3000 ms or heard in the
last 2000 ms, it adds 50.0 to that log's `+0x14`.

### 4c. The savegame block

`entity_save_vis_logs` writes `next_scan_ms`, then per slot the actor's frame name (32 bytes, `none`
for an empty or save-excluded actor) and the four dwords `next_check_ms`, `distance`, `bone_mask`,
`bone_cursor`: `4 + 8 x 48 = 0x184` bytes, the constant `entity_get_vis_logs_size` returns.
`entity_load_vis_logs` reads the same and resolves each name with `mission_find_actor_by_name`.
`next_corpse_scan_ms`, `player_slot` and `owner` are not saved.

## 5. PC vs PS2

- **Location:** PS2 `C_entity + 0xc50`, delta **0x14c** from PC `+0xb04` (`structs/entity.md` §9).
  Inside the class `owner` is at `+0xac` on both builds.
- **Slot count:** PC 8, PS2 6: `DelEntity__11ai_vis_logsFPvb` and `AddEntity__11ai_vis_logsFPvfb`
  stop at six, so the PC tracks two more seen actors per NPC.
- **Reset value:** PS2's `DelEntity` sets `bone_cursor` to 0; PC sets it to 5, the init seed.
- **One function for two:** the PC `ai_vis_logs_tick` calls the callees of both PS2 bodies, and the
  union of the counts matches (`GetVisibleRange` 2 + 2 = 4, `GetLog` 1 + 2 = 3, the line test 1 + 1
  = 2): `TickCorpses` is inlined (§3c).
- **Who ticks it:** PC `entity_ai` ticks every entity's table each frame; on PS2 a central
  `ai_sight_manager` ticks one entity per frame (`structs/entity.md` §9).

## 6. Related

- `structs/entity.md` §7 — the `C_entity` AI sub-objects and the per-frame perception chain
  (`ai_logs_tick`, `ai_vis_logs_tick`, the sound-contact update); §8 — the shared translation unit.
- `structs/ai_sensors.md` — the visual contacts this tick creates and cancels (§1a there).
- `structs/ai_logs.md` — the per-actor records the check and the corpse scan consult.
- `structs/ai_character.md` — the sight stat behind `entity_get_sight_range` and the visibility
  threshold.
- `structs/ai_talkman.md` — talk group 3, said on a seen corpse.

## 7. Open items

1. **The scan's add order.** The victim rule of §4a lets a newcomer take an occupied slot while
   empty ones exist (an occupied slot nearer than 666.0 but farther than the newcomer wins). Read
   from both builds' bodies; whether the game shows it (an NPC losing track of one actor while
   another walks into view) is not observed.
