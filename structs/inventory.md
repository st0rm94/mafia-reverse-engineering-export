# `G_Inventory` — the per-person item and weapon inventory

**Created** 2026-07-26 21:35 +0200 · **Modified** 2026-12-29 12:12 +0100

The item and weapon store every person carries: cops, gangsters, pedestrians and the player alike.
It is not a heap object of its own but a `0xe4`-byte member **embedded at `C_human+0x480`**: six
independent callsites in two methods (`inventory_holster` ×2, `inventory_has_item_with_property`
×4) pass `lea ecx,[reg+0x480]`, and a `lea` is an embedded member, never a pointer. The class has
no vtable and no constructor; `human_ctor` runs `inventory_reset` in the constructor's place.

| | |
|---|---|
| PC prefix | `inventory_` |
| PC kind (`+0x10`) | - |
| PC vtable | - |
| PC base class | - |
| PC instance size | `0xe4` (`game_inventory_stack_push` allocates `operator_new(0xe4)` for a heap copy, §5) |
| PC constructor | - |
| PC translation unit | `[0x00559ba0, 0x0055c270)`, a band inside the `g_loadsave` unit (`structs/loadsave.md`); the next function is `enabled_cars_have_car`. Three inline members sit in `C_human`'s unit (§3a, §3c) |
| PS2 class | `G_Inventory` (tag `11G_Inventory`), 33 methods, all placed (§3, §7) |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

```c
typedef struct G_Inventory {                        // 0xe4 bytes, embedded at C_human+0x480
    /* +0x00 */ uint32_t   can_carry_big_weapon;    // [H] permits the big-weapon slot +0x80
    /* +0x04 */ uint32_t   in_car;                  // [H] 1 while the owner sits in a car
    /* +0x08 */ uint32_t   extra_count;             // [H] live entries of extra[], 0..4
    /* +0x0c */ std::vector<uint32_t> cycle_order;  // [H] {alloc, begin, end, cap}: the weapon-cycle order, item ids
    /* +0x1c */ uint32_t   cycle_current_id;        // [H] the id the cycle stands on; 0xffffff = none
    /* +0x20 */ S_GameItem in_hand;                 // [H] band 0: the item held ("Hands")
    /* +0x30 */ S_GameItem belt[5];                 // [H] band 1: the five weapon slots
    /* +0x80 */ S_GameItem big_weapon;              // [H] band 2: one big-weapon slot ("Coat")
    /* +0x90 */ S_GameItem extra[4];                // [H] band 3: up to four further items
    /* +0xd0 */ S_GameItem car_slot;                // [H] the item put away while the owner is in a car ("Car")
    /* +0xe0 */ uint8_t    report_to_console;       // [H] 1 on the player's inventory only
} G_Inventory;
```

**The four storage bands.** Every slot holds one `S_GameItem` (§1a), and every method that looks
for an item walks the bands in the same order: `in_hand`, `belt`, `big_weapon`, `extra`, and
`car_slot` where the method cares about the car.

* **`belt[5]` — why five.** The bands mirror the inventory screen's permanent rows: component ids
  `0x102`..`0x106` are the five weapon slots (§6), and every belt loop runs exactly five iterations
  with a `0x10` stride (`inventory_place_in_free_slot`, `inventory_select_by_id`, both scanners).
  Entry *i* is weapon slot *i*; `inventory_compact_slots` closes gaps, so occupied entries come
  first.
* **`extra[4]` — why four.** `inventory_can_accept_item` refuses a fourth-band item once
  `extra_count` reaches 4 and `inventory_place_in_free_slot` refuses at `3 < count`; entry *i* is
  the *i*-th non-weapon item in pickup order, and only the first `extra_count` entries are live.
  On screen they are the cloned rows from component `0x200` (§6).

`big_weapon` takes an item with flag `0x200000` only while `can_carry_big_weapon` is set or the
item has flag `0x40000` (the sawed-off shotgun alone).

### 1a. `S_GameItem` — one carried item, 0x10 bytes

```c
typedef struct S_GameItem {                   // 0x10 bytes
    /* +0x00 */ uint16_t item_id;             // [H] index into g_game_item_table; 0 = empty slot
    /* +0x02 */ uint16_t magazine_out;        // [H] the spent magazine or clip has been dropped
    /* +0x04 */ uint32_t clip_ammo;           // [H] rounds in the weapon
    /* +0x08 */ uint32_t reserve_ammo;        // [H] spare rounds
    /* +0x0c */ S_using_object *source_record; // [H] the world record the item came from
} S_GameItem;
```

`S_GameItem` is what an inventory *holds*. Its definition is the `g_game_item_table` record loaded
from `tables/predmety.def`, stride **`0xbc`**, property flag word at **`+0x20`** (§1b,
`def-files-docs/predmety.md`). A membership query of the class is

```
id != 0 && id < g_num_game_items && (g_game_item_table[id * 0xbc + 0x20] & mask) != 0
```

`inventory_has_item_with_property` leaves out `id != 0`, and `inventory_have_items` leaves out the
bound.

`source_record` is the pointer the world copy of the item carries back to its own
`S_using_object` record (`structs/using_object.md` §1a, the record's `+0x34`): the action-menu list
copies the whole 16 bytes, and the inventory keeps them as they arrive. No `inventory_*` method
reads it. `player_do_action_button_on_foot` follows the menu and taken copies back to the record, and
`human_drop_out_items` copies a dropped slot's 16 bytes into the new `C_drop_in_weapon`.

### 1b. `S_GameItemTable` — one item definition, 0xbc bytes

```c
typedef struct S_GameItemTable {             // 0xbc bytes, one per predmety.def record
    /* +0x20 */ E_item_property flags;       // [H] property flag word (def-files-docs/predmety.md)
    /* +0x24 */ char     model_name[32];      // [M] file name of the item's model
    /* +0x4c */ uint32_t reload_clip_family; // [M] the gun number in the names of the reload clips
    /* +0x50 */ uint32_t fire_clip_family;   // [M] the gun number in the names of the fire clips
    /* +0x54 */ uint32_t fire_sound_id;      // [M] the sound id of the weapon's fire sound
    /* +0x58 */ uint32_t reload_sound_id;    // [M] the sound id of the weapon's reload sound
    /* +0x5c */ E_weapon_class weapon_class; // [H] copied to `C_human` `weapon_class` (`structs/human.md` §2b)
    /* +0x60 */ uint32_t clip_capacity;      // [H] the rounds a full magazine holds
    /* +0x64 */ uint32_t reserve_capacity;   // [H] the most rounds in reserve
    /* +0x6c */ float    unk_6c;             // [U] 2 for melee items, 3, 4 or 5 for guns; meaning unknown
    /* +0x70 */ float    best_range;         // [M] the preferred range of the weapon
    /* +0x74 */ float    shot_range;         // [M] the length of a shot ray
    /* +0x78 */ float    shot_damage;        // [M] the per-shot value handed to game_new_shoot
    /* +0x84 */ float    accuracy_penalty;   // [M] the player's accuracy loss per shot
    /* +0x88 */ float    spread;             // [H] works as an accuracy: 1 = no scatter
    /* +0x8c */ S_weapon_phase fire_phases[6]; // [M] the fire cycle, ended by type 3 (§1c)
} S_GameItemTable;
```

`g_game_item_table` points at `g_num_game_items` of these records. Only the fields above are typed,
the other bytes are not (Open item 3). In the shipped file `+0x44` to `+0x50` hold the same gun number: 1 Colt
1911, 2 the revolvers, 3 the rifles, 4 the Thompson, 7 the sawn-off, 8 the pump shotgun, 0 everything else.

### 1c. `S_weapon_phase` — one phase of a weapon's fire cycle, 8 bytes

```c
typedef struct S_weapon_phase {              // 8 bytes; S_GameItemTable + 0x8c
    /* +0x00 */ E_weapon_phase_type type;    // [H] what the phase does (§2b); type 3 ends the list, type 1 does not count toward the cycle
    /* +0x04 */ uint16_t duration_ms;        // [M] the length of the phase
} S_weapon_phase;
```

`actor_shot_update` re-arms its shot interval with the sum of `duration_ms` over the phases before the
first type 3, skipping type 1, so the interval is the weapon's own fire cycle
(`structs/actor_shot.md`). Six records fit between `+0x8c` and the record end.

## 2. Field evidence

Measured by a census of every `this+N` access in the `inventory_*` functions, by body reads of
every method that reaches a band through an alias, and by a census of `C_human+0x480..+0x563`
accesses outside the class (its users go through `lea ecx,[reg+0x480]`, which the census counts
as a call, not a field access).

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | can_carry_big_weapon | H | `inventory_reset` (1), `inventory_set_can_carry_big_weapon`, `inventory_savegame_load`, `human_game_init` (1), `human_activate` (1), `engine_new_mission`, `game_inventory_stack_push`, `game_inventory_stack_pop` | `inventory_can_accept_item`, `inventory_place_in_free_slot`, `inventory_insert_item`, `inventory_select_slot`, `inventory_savegame_save`, `engine_new_mission`, `game_inventory_stack_pop` | withdrawing it spills `big_weapon` (§4) |
| +0x04 | in_car | H | `inventory_reset` (0), `inventory_set_in_car`, `inventory_savegame_load`, `engine_new_mission`, `game_inventory_stack_push`, `game_inventory_stack_pop` | `inventory_set_in_car`, `inventory_build_cycle_list`, `inventory_select_slot`, `inventory_select_by_id`, `inventory_holster`, `inventory_savegame_save`, `engine_new_mission`, `game_inventory_stack_pop` | saved as bit `0x80` of the record's flag byte |
| +0x08 | extra_count | H | `inventory_reset` (0), `inventory_place_in_free_slot` (+1), `inventory_insert_item` (+1), `inventory_remove_item_by_id` (−1), `inventory_compact_slots`, `inventory_savegame_load`, `engine_new_mission`, `game_inventory_stack_push`, `game_inventory_stack_pop` | `inventory_select_by_id`, `inventory_has_item_with_property`, `inventory_have_items`, `inventory_contains_item`, `inventory_can_accept_item`, `inventory_remove_slot`, `inventory_collect_items_to_list`, `inventory_remove_item_by_ptr`, `inventory_get_ammo_by_id`, `inventory_insert_item`, `inventory_place_in_free_slot`, `inventory_remove_item_by_id`, `inventory_compact_slots`, `inventory_savegame_save`, `engine_new_mission`, `game_inventory_stack_pop` | every `extra[]` loop is bounded by it |
| +0x0c | cycle_order | H | `inventory_build_cycle_list` (erases the ids no longer carried, appends new ones); `end = begin` in `inventory_reset`, `human_game_init`, `human_activate`; freed by `inventory_dtor` and inline in `human_dtor`; copy-assigned in `engine_new_mission`, `game_save_game_load`, `game_inventory_stack_pop`; left empty in the copy of `game_inventory_stack_push` | `inventory_build_cycle_list`, `inventory_cycle_to_prev`, `inventory_cycle_to_next`, `game_inventory_stack_pop`, `game_inventory_stack_push` | ¹ |
| +0x1c | cycle_current_id | H | `inventory_reset` (`0xffffff`), `inventory_cycle_to_prev`, `inventory_cycle_to_next`, `engine_new_mission`, `game_inventory_stack_push`, `game_inventory_stack_pop` | `inventory_build_cycle_list`, `inventory_cycle_to_prev`, `inventory_cycle_to_next`, `engine_new_mission`, `game_inventory_stack_pop` | the in-hand id, then the id stepped to |
| +0x20 | in_hand | H | `inventory_reset`, `inventory_select_slot`, `inventory_insert_new_item`, `inventory_insert_item`, `inventory_remove_slot`, `inventory_remove_item_by_id`, `inventory_remove_item_by_ptr`, `inventory_holster`, `inventory_consume_round`, `inventory_reload_magazine`, `inventory_reload_one_round`, `inventory_savegame_load`, `human_inventory_truncate` (the ammo pair), `human_start_weapon_effect` / `human_ai` (`magazine_out`), `engine_new_mission`, `game_inventory_stack_push`, `game_inventory_stack_pop` | `inventory_get_in_hand_item`, `inventory_get_in_hand_item_def`, every band walker, `inventory_get_active_weapon_ammo`, `inventory_can_reload_one_round`, `inventory_savegame_save`, `entity_process_command` (`clip_ammo`), `human_change_weapon_model` (`magazine_out`), `police_manager_tick`, `engine_new_mission`, `game_inventory_stack_pop`, `inventory_build_cycle_list`, `inventory_can_accept_item`, `inventory_contains_item`, `inventory_cycle_to_next`, `inventory_cycle_to_prev`, `inventory_has_item_with_property`, `inventory_have_items`, `inventory_select_by_id`, `inventory_collect_items_to_list`, `inventory_get_ammo_by_id`, `player_ai_walk`, `player_show_weapon_name`, `human_shooting` | an `S_GameItem` (§1a) |
| +0x30 | belt | H | `inventory_reset`, `inventory_place_in_free_slot`, `inventory_select_slot`, `inventory_insert_item`, `inventory_remove_slot`, `inventory_remove_item_by_id`, `inventory_remove_item_by_ptr`, `inventory_compact_slots`, `inventory_savegame_load`, `game_inventory_stack_push` | every band walker, `inventory_savegame_save`, `engine_new_mission`, `inventory_build_cycle_list`, `inventory_can_accept_item`, `inventory_contains_item`, `inventory_has_item_with_property`, `inventory_have_items`, `inventory_insert_new_item`, `inventory_select_by_id`, `inventory_collect_items_to_list`, `inventory_get_ammo_by_id`, `game_inventory_stack_pop` | five `S_GameItem`, stride `0x10` |
| +0x80 | big_weapon | H | `inventory_reset`, `inventory_place_in_free_slot`, `inventory_select_slot`, `inventory_insert_item`, `inventory_insert_new_item`, `inventory_remove_slot`, `inventory_remove_item_by_id`, `inventory_remove_item_by_ptr`, `inventory_set_can_carry_big_weapon` (spills it), `inventory_savegame_load`, `engine_new_mission`, `game_inventory_stack_pop`, `game_inventory_stack_push` | every band walker, `inventory_can_accept_item`, `inventory_set_can_carry_big_weapon`, `inventory_savegame_save`, `engine_new_mission`, `game_inventory_stack_pop`, `inventory_build_cycle_list`, `inventory_contains_item`, `inventory_has_item_with_property`, `inventory_have_items`, `inventory_select_by_id`, `inventory_collect_items_to_list`, `inventory_get_ammo_by_id`, `game_inventory_stack_push` | the one slot for flag `0x200000` |
| +0x90 | extra | H | `inventory_reset`, `inventory_place_in_free_slot`, `inventory_select_slot`, `inventory_insert_item`, `inventory_remove_slot`, `inventory_remove_item_by_id`, `inventory_remove_item_by_ptr`, `inventory_compact_slots`, `inventory_savegame_load`, `game_inventory_stack_push` | every band walker, `inventory_savegame_save`, `engine_new_mission`, `inventory_contains_item`, `inventory_has_item_with_property`, `inventory_have_items`, `inventory_select_by_id`, `inventory_get_ammo_by_id`, `game_inventory_stack_pop` | stride `0x10`, live length `+0x08` |
| +0xd0 | car_slot | H | `inventory_reset`, `inventory_holster` (stores the held item), `inventory_set_in_car` (empties it on entering a car), `inventory_select_slot`, `inventory_savegame_load`, `engine_new_mission`, `game_inventory_stack_pop`, `game_inventory_stack_push` | `inventory_set_in_car` (re-inserts its item on leaving), `inventory_build_cycle_list` (counted only while `+0x04` is set), `inventory_select_slot`, `inventory_select_by_id`, `inventory_holster`, `inventory_savegame_save`, `engine_new_mission`, `game_inventory_stack_pop`, `player_show_weapon_name`, `game_inventory_stack_push` | an `S_GameItem` |
| +0xe0 | report_to_console | H | `inventory_reset` (0), `human_game_init` (0), `human_activate` (0), `player_game_init` (1), `engine_new_mission` (carries it across), `game_inventory_stack_push`, `game_inventory_stack_pop` | `inventory_holster`, `inventory_merge_ammo_into_slot`, `game_inventory_stack_pop` | gates the console lines textdb `0xd70`, `0xd6f` and `0xd6e`, so only the player is told |

¹ The elements are dwords: `vector_erase_range_dwords` indexes `+0x08` of the vector header as its
end. A carried id keeps its place, so the cycle order is stable.

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | item_id | H | the band writers of §2 (each copies or clears the whole record); `police_manager_deploy_npc_from_pool`, `police_manager_try_dispatch_pursuit_for_target`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `inventory_savegame_save`, `player_do_action_button_in_car`, `game_inventory_stack_push`, `human_do_throw_occupant_from_car`, `inventory_holster`, `inventory_insert_new_item`, `inventory_remove_item_by_id`, `inventory_remove_slot`, `inventory_reset`, `inventory_select_slot`, `inventory_compact_slots`, `inventory_remove_item_by_ptr`, `inventory_set_can_carry_big_weapon`, `inventory_set_in_car`, `program_process_command`, `engine_new_mission`, `game_inventory_stack_pop`, `game_save_game_load` | every band walker; `inventory_get_in_hand_item_def` (`g_game_item_table + id * 0xbc`), `police_manager_tick`, `gui_gun_shop_format_slot_row`, `gui_inventory_format_slot_row`, `human_drop_out_items`, `engine_new_mission`, `game_inventory_stack_pop`, `inventory_savegame_save`, `entity_weapon_choose`, `player_do_action_button_in_car`, `player_do_action_button_on_foot`, `game_inventory_stack_push`, `using_object_find_near_objects`, `inventory_build_cycle_list`, `inventory_can_accept_item`, `inventory_contains_item`, `inventory_cycle_to_next`, `inventory_cycle_to_prev`, `inventory_get_in_hand_item`, `inventory_has_item_with_property`, `inventory_have_items`, `inventory_holster`, `inventory_insert_item`, `inventory_insert_new_item`, `inventory_merge_ammo_into_slot`, `inventory_place_in_free_slot`, `inventory_remove_item_by_id`, `inventory_select_by_id`, `inventory_select_slot`, `inventory_can_reload_one_round`, `inventory_collect_items_to_list`, `inventory_compact_slots`, `inventory_consume_round`, `inventory_get_active_weapon_ammo`, `inventory_get_ammo_by_id`, `inventory_reload_magazine`, `inventory_reload_one_round`, `inventory_savegame_load`, `inventory_set_can_carry_big_weapon`, `player_ai_walk`, `player_show_weapon_name`, `human_shooting` | 0 = the slot is empty |
| +0x02 | magazine_out | H | `human_start_weapon_effect` (1), `human_ai` (0, the reload animation event); `police_manager_deploy_npc_from_pool`, `police_manager_try_dispatch_pursuit_for_target`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `inventory_set_can_carry_big_weapon`, `inventory_savegame_save`, `player_do_action_button_in_car`, `game_inventory_stack_push`, `human_do_throw_occupant_from_car`, `inventory_reset`, `engine_new_mission`, `game_inventory_stack_pop`, `game_save_game_load` | `human_start_weapon_effect`, `human_change_weapon_model`, `human_drop_out_items`, `inventory_set_can_carry_big_weapon`, `engine_new_mission`, `game_inventory_stack_pop`, `inventory_savegame_load`, `inventory_savegame_save`, `game_inventory_stack_push` | ² |
| +0x04 | clip_ammo | H | `inventory_consume_round` (−1), `inventory_reload_magazine`, `inventory_reload_one_round` (+1), `inventory_merge_ammo_into_slot` (the pickup's to 0), `human_inventory_truncate`; `police_manager_deploy_npc_from_pool`, `police_manager_try_dispatch_pursuit_for_target`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `inventory_set_can_carry_big_weapon`, `inventory_savegame_save`, `player_do_action_button_in_car`, `game_inventory_stack_push`, `inventory_reset`, `program_process_command`, `engine_new_mission`, `game_inventory_stack_pop`, `game_save_game_load` | `inventory_get_active_weapon_ammo` (return value), `inventory_get_ammo_by_id`, `inventory_can_reload_one_round`, `inventory_merge_ammo_into_slot`, `entity_process_command`, `human_drop_out_items`, `gui_gun_shop_format_slot_row`, `gui_inventory_format_slot_row`, `game_inventory_stack_pop`, `inventory_savegame_load`, `player_do_action_button_in_car`, `player_do_action_button_on_foot`, `human_shooting`, `engine_new_mission` | capped at `predmety.def +0x60` |
| +0x08 | reserve_ammo | H | `inventory_reload_magazine`, `inventory_reload_one_round` (−1), `inventory_merge_ammo_into_slot`, `human_inventory_truncate`; `police_manager_deploy_npc_from_pool`, `police_manager_try_dispatch_pursuit_for_target`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `inventory_set_can_carry_big_weapon`, `inventory_savegame_save`, `player_do_action_button_in_car`, `game_inventory_stack_push`, `inventory_reset`, `program_process_command`, `engine_new_mission`, `game_inventory_stack_pop`, `game_save_game_load` | `inventory_get_active_weapon_ammo` (out-parameter), `inventory_reload_magazine`, `inventory_can_reload_one_round`, `inventory_merge_ammo_into_slot`, `gui_gun_shop_format_slot_row`, `gui_inventory_format_slot_row`, `game_inventory_stack_pop`, `inventory_savegame_load`, `human_drop_out_items`, `inventory_get_ammo_by_id`, `human_shooting`, `engine_new_mission` | capped at `predmety.def +0x64` |
| +0x0c | source_record | H | the band writers of §2, as part of the record; the value is the world record's own address (`structs/using_object.md` §1a), `inventory_reset` | `player_do_action_button_on_foot` (the menu and taken copies), `human_drop_out_items` (a block copy); `police_manager_deploy_npc_from_pool`, `police_manager_try_dispatch_pursuit_for_target`, `police_manager_spawn_patrol_car_reinforcements_at_radius`, `player_do_action_button_in_car`, `engine_new_mission`, `game_inventory_stack_push`, `game_inventory_stack_pop` | §1a; no `inventory_*` method reads it (Open item 2) |

² `human_start_weapon_effect` sets the latch when it drops the spent magazine or clip of the
in-hand gun as a physics prop and drops no second one while it is set; the reload animation event
in `human_ai` clears it.

`S_GameItemTable` and `S_weapon_phase`: `data_load_def_tables` reads `predmety.def` into the table
whole, so it writes every field; the readers are the functions named.

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x20 | flags | H | `data_load_def_tables` | `inventory_has_item_with_property`, `inventory_can_accept_item`, `inventory_insert_new_item`, `actor_shot_update`, `gui_inventory_ctor`, `human_ai`, `human_change_weapon_model`, `human_hit`, `human_shooting`, `entity_equip_weapon_by_id`, `inventory_build_cycle_list`, `inventory_have_items`, `inventory_insert_item`, `inventory_place_in_free_slot`, `inventory_select_slot`, `inventory_reload_magazine`, `player_ai_walk`, `player_set_sniper_mode` | the bit table of `def-files-docs/predmety.md` |
| +0x24 | model_name | M | `data_load_def_tables` | `human_change_weapon_model`, `human_drop_out_items`, `using_object_save_game_load` | - |
| +0x4c | reload_clip_family | M | `data_load_def_tables` | `human_ai` | the number in the reload clip's file name |
| +0x50 | fire_clip_family | M | `data_load_def_tables` | `human_do_corner_fire`, `human_do_corner_fire_aimed`, `human_shooting` | the number in the fire clip's file name; the corner fire functions test it for 4, the Thompson; `human_shooting` has a strafe clip for 3, 4 and 7, standing also for 8 |
| +0x54 | fire_sound_id | M | `data_load_def_tables` | `actor_shot_set_weapon`, `human_change_weapon_model`, `human_notify_callback` | passed to `sound_table_construct_sound` |
| +0x58 | reload_sound_id | M | `data_load_def_tables` | `human_change_weapon_model` | passed to `sound_table_construct_sound` |
| +0x5c | weapon_class | H | `data_load_def_tables` | `human_ai`, `human_change_weapon_model` | - |
| +0x60 | clip_capacity | H | `data_load_def_tables` | `gui_gun_shop_tick`, `gui_inventory_on_close_child`, `human_drop_out_items`, `human_inventory_truncate`, `inventory_can_reload_one_round`, `inventory_reload_magazine`, `inventory_reload_one_round` | - |
| +0x64 | reserve_capacity | H | `data_load_def_tables` | `gui_gun_shop_tick`, `gui_inventory_on_close_child`, `human_drop_out_items`, `human_inventory_truncate`, `inventory_merge_ammo_into_slot` | - |
| +0x6c | unk_6c | U | `data_load_def_tables` | `entity_weapon_choose`, `entity_weapon_get_info` | copied to the write-only `C_entity` `weapon_def_param` |
| +0x70 | best_range | M | `data_load_def_tables` | `entity_weapon_get_info`, `entity_weapon_choose` | `C_entity` `weapon_best_range` copies it |
| +0x74 | shot_range | M | `data_load_def_tables` | `actor_shot_update`, `entity_get_player_fire_metrics`, `entity_weapon_get_info`, `entity_weapon_choose`, `human_shooting` | scales the unit shot direction handed to `game_new_shoot`; from a car seat `human_shooting` passes its address to `vec3_scale_in_place`, which only reads it |
| +0x78 | shot_damage | M | `data_load_def_tables` | `actor_shot_update`, `human_shooting` | `game_new_shoot`'s per-shot value, divided per pellet |
| +0x84 | accuracy_penalty | M | `data_load_def_tables` | `player_add_shot_accuracy_penalty` | a tenth of it in the sniper view |
| +0x88 | spread | H | `data_load_def_tables` | `entity_get_player_fire_metrics`, `entity_weapon_get_info`, `entity_weapon_choose`, `human_shooting` | 1 = no scatter: `human_shooting` turns the shot by up to 1 - `spread` * the Shooting property; `C_entity` `weapon_spread` copies it; the fire cones are cos(spread x 0.0002546479 + 0.17) and cos(spread x 0.0005092958 + 0.17) (`structs/entity.md` §1a) |
| +0x8c | fire_phases | M | `data_load_def_tables` | `actor_shot_update`, `entity_weapon_choose`, `human_do_reload`, `human_shooting` (its address becomes the human's `fire_action`) | §1c |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | type | H | `data_load_def_tables` | `actor_shot_update`, `entity_weapon_choose`, `entity_do_shoot_timed`, `human_ai`, `human_do_reload`, `human_repair_weapon_position`, `human_shooting`, `player_ai_car_fire`, `player_ai_drive`, `player_ai_walk` | 3 ends the walk, 1 is skipped |
| +0x04 | duration_ms | M | `data_load_def_tables` | `actor_shot_update`, `entity_weapon_choose`, `human_ai`, `human_do_reload` | summed into the shot interval |

### 2b. `E_weapon_phase_type` — the values of `S_weapon_phase.type` (`+0x00`)

A 4-byte enum. The names are this project's. The shipped rows start with type 0; then come type 2 and 4 (guns with a cartridge), type 1 and the end mark.

| Value | Name | Writer(s) | Meaning |
|---|---|---|---|
| 0 | `WEAPON_PHASE_SHOT` | `data_load_def_tables` | the shot's own time, 0 to 1200 ms; `human_ai` has no action for it |
| 1 | `WEAPON_PHASE_RELOAD` | `data_load_def_tables` | reload, 400 to 4200 ms; not part of the fire cycle |
| 2 | `WEAPON_PHASE_EJECT` | `data_load_def_tables` | eject the cartridge, 100 to 1000 ms |
| 3 | `WEAPON_PHASE_END` | `data_load_def_tables` | ready again; ends the list |
| 4 | `WEAPON_PHASE_RESTART` | `data_load_def_tables` | restart the clock of the step, 100 ms |

### 2c. `E_inventory_band` — the band argument of `inventory_select_slot` and `inventory_remove_slot`

A 4-byte enum, a closed `switch` in both functions. The names are this project's.

| Value | Name | Band | `inventory_select_slot` | `inventory_remove_slot` |
|---|---|---|---|---|
| 0 | `INVENTORY_BAND_HAND` | `in_hand` | nothing to do | empties it |
| 1 | `INVENTORY_BAND_BELT` | `belt[index]` | takes it | empties it, index below 5 |
| 2 | `INVENTORY_BAND_BIG_WEAPON` | `big_weapon` | takes it | empties it |
| 3 | `INVENTORY_BAND_EXTRA` | `extra[index]` | takes it | empties it, index below `extra_count` |
| 4 | `INVENTORY_BAND_CAR_SLOT` | `car_slot` | takes it | does nothing |

`inventory_select_by_id` passes the values 1 to 4, `gui_inventory_tick` all five, `gui_gun_shop_tick` 0 to 3, `human_notify_callback` 0.

## 3. Method family

Coverage: all **33** PS2 `G_Inventory` methods are placed — **31 twins** in the tables below
(28 CONFIRMED, 3 STRUCTURAL) and **2** realised inline in callers outside this doc
(`RemoveInHand`, `ItemPickUp`; PS2-only table in §7). Four PC functions have no PS2 symbol: the
three inline members `inventory_dtor`, `inventory_reset`, `inventory_get_in_hand_item`, and the
band router `inventory_place_in_free_slot`.

### 3a. Construction & destruction

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0048f790 | `inventory_dtor` | instance | - | - | - | an inline member emitted into `C_human`'s unit: frees `cycle_order`, the only heap member, and nulls its triple. Receiver proof: an unwind funclet `add ecx, 0x480`, a second funclet on a stack `G_Inventory`, and the `p->~G_Inventory(); operator delete(p);` pair in `game_inventory_stack_clear` |

### 3b. Accessors

The class has no accessor of its own: `inventory_get_in_hand_item` also stores the slot address,
and the two `*_item_def` readers index the item table.

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x00498970 | `inventory_reset` | - | - | - | an inline member in `C_human`'s unit (`add ecx, 0x480`): clears every band in §1 order, sets `+0x00` = 1 and `+0x1c` = `0xffffff`. Its four callers: `human_ctor` (the constructor position), `game_save_game_load`, `engine_new_mission`, `program_process_command` |
| 0x004a6090 | `inventory_get_in_hand_item` | - | - | - | an inline member in `C_human`'s unit (`+0x480`): returns the in-hand id and, when asked, the slot's address |
| 0x00559ba0 | `inventory_get_in_hand_item_def` | `GetWeaponInRightHand__11G_InventoryFv` | 0x0047b250 | CONFIRMED | the in-hand id's `g_game_item_table` record, clamped to `g_num_game_items` with the table base as the miss value; 9 of 27 callsites pass `lea ecx,[esi+0x480]` |
| 0x00559bd0 | `inventory_get_left_hand_item_def` | `GetWeaponInLeftHand__11G_InventoryFv` | 0x0047b2a0 | CONFIRMED | `return g_game_item_table;` on both builds (8 bytes on the PS2): no left-hand slot exists, so the answer is always the table's first record. Its one caller, `human_change_weapon_model`, passes the human's inventory |
| 0x00559be0 | `inventory_select_slot` | `Select__11G_InventoryFUiUiPQ23gif22vector<10S_GameItem,8>` | 0x0047b2b0 | CONFIRMED | `(index, band, dropped_items)`: takes the item of one slot into the hand. The held item first goes to a free slot, else it changes places with the chosen one where its kind allows that, else into an empty `car_slot` while in a car, else to the end of `dropped_items`; with a NULL vector it is lost |
| 0x0055a1f0 | `inventory_select_by_id` | `SelectByID__11G_InventoryFUiPQ23gif22vector<10S_GameItem,8>` | 0x0047b2f0 | CONFIRMED | finds the id in the order `belt`, `big_weapon`, `extra`, `car_slot` (only in a car) and selects it through `inventory_select_slot`; true at once when it is in hand |
| 0x0055a2c0 | `inventory_holster` | `Holster__11G_InventoryFPQ23gif22vector<10S_GameItem,8>bb` | 0x0047b370 | CONFIRMED | puts the held item away: into a free slot, else into an empty `car_slot` while in a car; without a place it stays in the hand when one of the two flags `(keep_in_hand, report_failure)` is set, else it goes to the end of `dropped_items` |
| 0x0055a540 | `inventory_has_item_with_property` | `HaveSomeWeapon__11G_InventoryFbUi` | 0x0047b5e0 | CONFIRMED | `(in_hand_only, mask)`: any carried item with a flag of the mask (§4); `car_slot` is not looked at |
| 0x0055a610 | `inventory_have_items` | `HaveItems__11G_InventoryFPQ23std52vector<10S_GameItem,Q23std23allocator<10S_GameItem>>Ui` | 0x0047b6d0 | CONFIRMED | empties the caller's vector and collects a copy of each carried item matching a mask; `car_slot` is not looked at |
| 0x0055a790 | `inventory_build_cycle_list` | `CyclePrepare__11G_InventoryFv` | 0x0047b7c0 | CONFIRMED | reconciles `cycle_order` with the cyclable ids (§4) |
| 0x0055a910 | `inventory_cycle_to_prev` | `CycleUp__11G_InventoryFPQ23gif22vector<10S_GameItem,8>` | 0x0047ba00 | CONFIRMED | one step back with wrap, then `inventory_select_by_id` |
| 0x0055a9b0 | `inventory_cycle_to_next` | `CycleDown__11G_InventoryFPQ23gif22vector<10S_GameItem,8>` | 0x0047bdb0 | CONFIRMED | one step forward with wrap, then `inventory_select_by_id` |
| 0x0055aa40 | `inventory_contains_item` | `IsIn__11G_InventoryFUib` | 0x0047c140 | CONFIRMED | `(id, in_hand_only)`: membership by id; `car_slot` is not looked at |
| 0x0055aac0 | `inventory_can_accept_item` | `HaveSpaceFor__11G_InventoryFUib` | 0x0047c1e0 | STRUCTURAL | `(id, hand_too)`: is there room for one more; the flag says that the hand counts as a free place. Routes on flags `0x24` / `0x200000` / `0x2000` / `0x40000` and caps band 3 at 4; the PS2 body is a constant yes (§7) |
| 0x0055ac60 | `inventory_merge_ammo_into_slot` | `DobijNaboje__11G_InventoryFP10S_GameItemP10S_GameItem` | 0x0047c1f0 | CONFIRMED | moves a pickup's rounds, clip and reserve, into a carried weapon's reserve, capped at `reserve_capacity`; the rounds above the cap stay in the pickup's reserve. True when none is left |
| 0x0055ad00 | `inventory_place_in_free_slot` | - | - | - | the PC-only band router: small weapon → first free belt slot, big weapon → `big_weapon`, a big item that is no weapon → refused, anything else → `extra[count++]`. Copies the record and leaves the source as it is |
| 0x0055ae40 | `inventory_insert_new_item` | `InsertNew__11G_InventoryFP10S_GameItemPQ23gif22vector<10S_GameItem,8>` | 0x0047c2b0 | CONFIRMED | a weapon with flag `0x2000` always goes into the hand; another weapon merges its ammunition into the same weapon, else goes to an empty hand, a big one into the hand anyway, a small one to the belt; an item that is no weapon into an empty hand or `extra`. Displaced items go to the caller's out-vector |
| 0x0055b2d0 | `inventory_insert_item` | `Insert__11G_InventoryFP10S_GameItemb` | 0x0047cad0 | CONFIRMED | `(item, no_merge)`: merges the ammunition into a carried copy, else stores the item in an empty hand, the belt, `big_weapon` or `extra`, else refuses it. Nothing is thrown out |
| 0x0055b580 | `inventory_remove_slot` | `RemoveByIdx__11G_InventoryFUiUi` | 0x0047cf90 | CONFIRMED | `(index, band)`: empties one slot (§2c), then `inventory_compact_slots`; the item is not handed out |
| 0x0055b600 | `inventory_remove_item_by_id` | `Remove__11G_InventoryFP10S_GameItemPQ23gif22vector<10S_GameItem,8>` | 0x0047d070 | CONFIRMED | finds the first match by id, appends it to the out-vector when there is one and closes the gap; `car_slot` is not looked at |
| 0x0055b940 | `inventory_set_can_carry_big_weapon` | `SetCanHaveBigWeapon__11G_InventoryFbPQ23gif22vector<10S_GameItem,8>` | 0x0047d2c0 | STRUCTURAL | `(can_carry, dropped_items)`: writes `+0x00`. On withdrawal the item of `big_weapon` goes through `inventory_can_accept_item` and `inventory_insert_item`; only when one of them refuses it does it go to the end of `dropped_items`, and only then is the slot emptied. The hand is not checked. The PS2 body is empty (§7) |
| 0x0055bb80 | `inventory_set_in_car` | `SetInCar__11G_InventoryFbPQ23gif22vector<10S_GameItem,8>` | 0x0047d2d0 | CONFIRMED | `(in_car, dropped_items)`: writes `+0x04`; empties `car_slot` on entering, hands its item to `inventory_insert_new_item` on leaving. The same state again moves nothing. The PS2 body is empty; the grade rests on the callers (§7) |
| 0x0055bbd0 | `inventory_collect_items_to_list` | `EnemyToList__11G_InventoryFPQ23gif23vector<P10S_GameItem,8>` | 0x0047d2e0 | CONFIRMED | clears the caller's vector and appends the address of each slot in use, in the order `in_hand`, `belt`, `big_weapon`, `extra` (all live entries, without a test for an empty one); `car_slot` is not looked at. Textdb `0xd48` ("Nothing found") when the list stays empty |
| 0x0055bcd0 | `inventory_remove_item_by_ptr` | `RemoveByPtr__11G_InventoryFP10S_GameItem` | 0x0047d4a0 | CONFIRMED | zeroes the id of the slot at that address, then `inventory_compact_slots`, so pointers to later slots of `belt` and `extra` are out of date; `car_slot` is not looked at |
| 0x0055bd40 | `inventory_get_active_weapon_ammo` | `GetAmmo__11G_InventoryFPi` | 0x0047d5a0 | CONFIRMED | returns the in-hand clip, writes the reserve to the out-parameter |
| 0x0055bd80 | `inventory_get_ammo_by_id` | `GetAmmoByID__11G_InventoryFUiPi` | 0x0047d620 | CONFIRMED | the same for a carried item found by its id; 0 for an item that is not carried; `car_slot` is not looked at |
| 0x0055be70 | `inventory_consume_round` | `Vystrel__11G_InventoryFv` | 0x0047d6d0 | CONFIRMED | in-hand clip −1 |
| 0x0055be90 | `inventory_reload_magazine` | `Nabij__11G_InventoryFv` | 0x0047d730 | CONFIRMED | by the item flag `0x2000000`: set, a new magazine from the reserve alone, the loaded rounds are lost (§4); clear, clip and reserve are added and the clip is filled from the sum, capped at `clip_capacity`. False only with an empty hand |
| 0x0055bf20 | `inventory_reload_one_round` | `NabijJeden__11G_InventoryFv` | 0x0047d840 | CONFIRMED | clip +1, reserve −1, below capacity |
| 0x0055bf60 | `inventory_can_reload_one_round` | `MuzeNabitJeden__11G_InventoryFv` | 0x0047d8e0 | CONFIRMED | the same test without the write |
| 0x0055bfa0 | `inventory_compact_slots` | `_Sesyp__11G_InventoryFv` | 0x0047d950 | STRUCTURAL | moves the slots behind an empty one up, in `belt` and in `extra` (`extra_count` −1); of two empty slots side by side one call closes only the first. The PS2 body is empty (§7) |
| 0x0055c020 | `inventory_savegame_get_size` | `SaveGameGetSize__11G_InventoryFv` | 0x0047d960 | CONFIRMED | returns `0xc4`, the size of `S_inventory_save_record`; the inventory is not read |
| 0x0055c030 | `inventory_savegame_save` | `SaveGameSave__11G_InventoryFPPv` | 0x0047d970 | CONFIRMED | the `0xc4`-byte record of §4 |
| 0x0055c150 | `inventory_savegame_load` | `SaveGameLoad__11G_InventoryFPPv` | 0x0047da50 | CONFIRMED | reads the record of `inventory_savegame_save`, all four `extra` slots included; `extra_count` is recounted from the loaded slots |

### 3d. Free helpers

The class's range holds no free helper. `vector_dispose_at_0x24` (`0x0048f7b0`), next to
`inventory_dtor`, is not a member: its unwind funclets are `add ecx, 0x724` (`ai_loc`) and
`add ecx, 0xe88` (`ai_logs`), an ICF fold that neither owns.

## 4. Behaviour

- **Bands.** `inventory_select_slot` and `inventory_remove_slot` name a slot by an `E_inventory_band`
  (§2c) and an index. Both close the gaps in the belt and in `extra` with `inventory_compact_slots`
  (the first only when it emptied a slot of those two bands).
- **Selection.** The held item has to go before the chosen one is taken. It changes places with the
  chosen one when it is a small weapon (`belt`), a big item the owner may carry (`big_weapon`, tried
  before a free slot), no weapon (`extra`), or in any case (`car_slot`). So with a full
  belt a pistol in the hand and the chosen belt weapon change places, while a rifle goes to `big_weapon`
  and is given up when that slot is taken.
- **Weapon cycling.** `inventory_build_cycle_list` collects the cyclable ids (in-hand gated on flag
  mask `0x24`, the five belt slots, `big_weapon`, and `car_slot` while in a car) and reconciles
  `cycle_order` with them; `inventory_cycle_to_prev` / `_next` step −1 / +1 with wrap and
  tail-call `inventory_select_by_id`.
- **Insertion.** Two functions with different aims. `inventory_insert_new_item` prefers the hand: a new
  big weapon or one with flag `0x2000` pushes the held item into a free slot
  (`inventory_place_in_free_slot`) or into the caller's out-vector. `inventory_insert_item` never throws
  anything out: an item without a place is refused. In both, flag `0x2000` only switches off the merge
  of ammunition, and in the first it also forces the hand. `inventory_can_accept_item` routes on flag
  bits `0x24` / `0x200000` / `0x2000` / `0x40000` and caps `extra` at 4; the last belt slot stands for
  the whole belt, because the free slots are kept at its end.
- **Ammo.** `inventory_merge_ammo_into_slot` adds the pickup's clip and reserve to the carried
  weapon's reserve, capped at `reserve_capacity`, and on the player's inventory prints textdb
  `0xd6f` ("The weapon is fully loaded") while the carried reserve is below the cap, else `0xd6e`
  (the weapon is carried). `inventory_consume_round` decrements `clip_ammo`;
  `inventory_reload_magazine` moves `reserve_ammo` into `clip_ammo` up to `clip_capacity`;
  `inventory_reload_one_round` moves one round below capacity.
- **A full reload throws rounds away.** For an item with `ITEM_RESERVE_ONLY_RELOAD` (every firearm but the
  two pump shotguns) the new magazine is filled from the reserve alone and the rounds still loaded are
  lost. Observed in game: reloading a full magazine loses it. The pump shotguns keep their rounds.
- **Removal.** `inventory_remove_item_by_id` locates by id; `inventory_remove_item_by_ptr` by
  address. `inventory_collect_items_to_list` lists the slots in use of the hand, `belt`, `big_weapon` and
  `extra` by address, printing textdb `0xd48` ("Nothing found") when there is none.
- **The big-weapon permission.** `inventory_set_can_carry_big_weapon` looks at `big_weapon` alone when the
  permission goes. `inventory_can_accept_item` finds a weapon with ammunition in that very slot and
  accepts it, and `inventory_insert_item` then merges it with itself: the weapon stays in the slot
  without its rounds, or it is dropped when the sum is above the cap (static reading, not seen in game).
- **Save record, `0xc4` bytes.** A flag dword (`can_carry_big_weapon`, with bit `0x80` added while
  `in_car`; the loader splits it as `& 0x7f` and `& 0x80`), then `0xc0` bytes cleared and filled
  with `in_hand`, `car_slot`, the five `belt` slots, `big_weapon` and the `extra_count` live
  `extra` entries.
- **The armed query.** `ai_logs_tick` calls `inventory_has_item_with_property(true, 0x20)` twice
  to decide whether a target is aiming (`ai_logs_get_aiming_weight`); a script predicate passes
  `0x20` as well, and every located caller uses `0x20`. Bit `0x20` of the item flag word marks a
  ranged weapon (the firearms and the two throwables), bit `0x04` a melee weapon, so `0x24` is any
  weapon (`def-files-docs/predmety.md`).

## 5. The scene's list of heap inventories

`C_game.inventory_stack` is a `std::vector<G_Inventory *>` (`structs/game.md` §4f). `game_inventory_stack_push` allocates
`0xe4` bytes, runs the constructor and the clear sequence of `inventory_reset`, then copies a `C_human`'s inventory member by
member: every item with its `source_record`, the flags and `extra_count`. `cycle_order` and `cycle_current_id` are left
out, so the copy shares no buffer with the human. `game_inventory_stack_pop` copies all members back, those two with their
empty values, and frees the snapshot; `game_inventory_stack_clear` frees every snapshot that is left.

`engine_new_mission` carries the player's inventory across a mission change by hand: it copies every field
into a `G_Inventory` on the stack, empties the member, and writes every field back after the `game_init` of
the new scene (`structs/mission.md` §7b). `source_record` goes along as a plain pointer.

## 6. The three GUI screens that drive `G_Inventory`

All three take a `G_Inventory *` and are the only UI that changes one directly. Full write-ups:
`structs/game_menus.md` §7c, §7d, §7e.

| Screen | Design | Prefix | How it reaches the inventory | Opened by |
|---|---|---|---|---|
| inventory list | `0xf` | `gui_inventory_` | `G_Inventory` at screen `+0x848`, the caller's removed-items vector at `+0x84c` | the inventory key, from `player_ai_walk` / `_drive` / `_car_fire` |
| action menu | `0x10` | `gui_action_menu_` | `G_Inventory` at screen `+0x1048`, NPC vector at `+0x104c` | `player_do_action_button_on_foot` / `_in_car` |
| gun shop | `0x14` | `gui_gun_shop_` | `G_Inventory` at screen `+0x848` | script command `gunshop_menu`, dispatcher case `0x61` |

The bands are visible in the UI component ids: `0x100` Hands, `0x102`..`0x106` the five weapon
slots, `0x107` Coat, `0x108` Car, and a cloned row per item from `0x200`. Selecting a row calls
`inventory_select_slot(index, band, removed_items)` with an `E_inventory_band` (§2c). Item labels are textdb
`item_id + 0xdac`; the console pickup line is textdb `item_id + 0xd48`.

Item flags read from `g_game_item_table+0x20`:

| Flag | Effect |
|---|---|
| `0x800000` | excluded from the gun shop's catalogue |
| `0x2000` | the row shows a bare name instead of `"%s - %d/%d"` (no ammo counts) |
| `0x100` | the inventory list disables the row (present but not selectable) |

- `gui_action_menu_pick_up` treats the two sources differently: an option from the WORLD moves
  into the screen's taken-lists; an option from an NPC's inventory is removed from every NPC in the
  actor vector via `inventory_remove_item_by_ptr`.
- The gun shop's left band calls `inventory_remove_slot(index, band)`, its right band
  `inventory_insert_item`. On failure it shows textdb `0x528` / `0x529` ("You do not have enough
  room." / "You must drop an item.") or `0x52b` when the item is carried; these strings belong to
  the gun shop, not to the inventory screen.

## 7. PC vs PS2

- **Owner offset:** PS2 `C_human+0x5cc` (93 receiver-adjust sites) ↔ PC `C_human+0x480`, delta
  `0x14c`, the same delta the `ai_sensors` sub-object shows in that band (`structs/entity.md`).
  PS2 `SaveGameGetSize__7C_human` serializes `G_Inventory::SaveGameGetSize(this+0x5cc)`, which is
  what places the inventory in the person body.
- **The storage model differs.** The PS2 keeps items in one `gif::vector<S_GameItem,8>` (begin,
  end, and an in-hand *index* at `+0xc`); the PC uses the four bands of §1. Loops therefore do not
  resemble each other, and matching on loop shape or callee set grades true twins as non-matches.
  What survives: the membership predicate, the flag offset, the signature and the emission order;
  `inventory_has_item_with_property` was identified on exactly those. The same divergence explains
  `inventory_select_slot` (size ratio 23.9), `inventory_insert_new_item` (0.56),
  `inventory_remove_item_by_ptr` (2.29, the PS2's in-hand-index fixup and tail shift are absent),
  `inventory_select_by_id` (the PS2 walks one vector, the PC four bands), the PS2's second `Ui` of
  `RemoveByIdx` being inert, `GetWeaponInRightHand` indexing the vector by the in-hand index where
  the PC reads `+0x20`, and the absence of a PS2 constructor: there is nothing for one to clear.
- **`S_GameItem` fields** were named from `GetAmmo__11G_InventoryFPi`, which runs the same
  four-way test but reads `slot+4` / `slot+8` of the indexed vector element. The PS2
  `DobijNaboje` also writes the leftover ammo back through `slot+0xc` into the world object's
  `+0x34` / `+0x38`, which names `source_record`; the PC merge leaves the world record alone.
- **PS2 stubs:** `SetCanHaveBigWeapon`, `_Sesyp` and `SetInCar` are empty (`jr ra; nop`), and
  `HaveSpaceFor` is `jr ra; li v0, 1`, a constant yes that the decompiler shows as `{ return; }`.
  The three STRUCTURAL rows are graded on field + rank + arity: `inventory_can_accept_item` on
  arity 3↔3 and its rank between `IsIn` and `DobijNaboje`; `inventory_set_can_carry_big_weapon`
  because it writes field `[0]`, `inventory_set_in_car` writes `[1]`, and the PS2 emits
  `SetCanHaveBigWeapon` immediately before `SetInCar`; `inventory_compact_slots` because it sits
  immediately before `SaveGameGetSize` on both builds. `inventory_set_in_car` stays CONFIRMED on
  its callers: 9 callsites on each build, with the same two argument shapes, `(1, 0)` and
  `(0, &dropped)`, and the same non-empty guard on the out-vector in the statement-aligned
  `human_intern_use_car` pair.
- **Emission order is monotone:** `SelectByID < Holster < HaveSomeWeapon < HaveItems < Insert <
  SetInCar < GetAmmoByID` ↔ `0x0055a1f0 < 0x0055a2c0 < 0x0055a540 < 0x0055a610 < 0x0055b2d0 <
  0x0055bb80 < 0x0055bd80`.
- **Definition-table stride:** PC `0xbc`, PS2 `0xf0`; the flag word is at `+0x20` on both.
- **Translation unit:** the PC emits the class inside `g_loadsave` (`structs/loadsave.md`); the
  PS2 keeps `G_Inventory` in a different file.
- **No `G_Inventory` method is port-only.** All 33 have PC code. The one inventory-related PS2
  function inside a port-only subsystem is the free function
  `InternMissionInit_InterCity__FR11G_Inventory`, part of the city-part streaming code
  (`structs/mission.md` §8f).
- `gui_action_menu_pick_up` is `GM_ItemPickUp::PickUp`; the world-versus-NPC asymmetry of §6 is
  identical statement for statement.
- **The developers' method names** are partly Czech: `Vystrel` = a shot, `Nabij` = reload,
  `NabijJeden` = reload one, `MuzeNabitJeden` = can reload one, `DobijNaboje` = top up ammo,
  `_Sesyp` = (slang) collapse. `EnemyToList` has nothing to do with enemies, and `CycleUp` steps to
  the previous index. The PC names follow behaviour.

**PS2 methods realised inline in callers outside this doc:**

| PS2 VA | PS2 method | Why there is no PC function |
|---|---|---|
| 0x0047cf60 | `RemoveInHand__11G_InventoryFv` | at its one call position, the throw event of the human animation callback, `human_notify_callback` calls `inventory_remove_slot(0, 0)`: in the band layout the in-hand slot is always band 0, so the method reduces to that one call |
| 0x0047dc30 | `ItemPickUp__11G_InventoryFP11G_InventoryPQ23gif22vector<10S_GameItem,8>PQ23gif22vector<10S_GameItem,8>PQ23gif22vector<10S_GameItem,8>PQ23std56vector<P11G_Inventory,Q23std25allocator<P11G_Inventory>>` | both PC callers, `player_do_action_button_on_foot` and `player_do_action_button_in_car`, build the action-menu screen (`gui_action_menu_ctor`) at the call position, run it with `gui_menu_execute_modal` and post-process the result as the PS2 does after `ItemPickUp` returns (close code `0xa8` on the PC, `0xb3` on the PS2). The PS2 inserts a single item without the menu; the PC always shows it. The method's `std::vector<G_Inventory*>` parameter predicted the scene list of §5 |

## 8. Related

- `def-files-docs/predmety.md` — the item table.
- `structs/human.md` — the owner.
- `structs/using_object.md` — the world record behind `source_record`.
- `structs/ai_logs.md` — `ai_logs_tick`'s armed query.
- `structs/game_menus.md` — the three screens.
- `structs/loadsave.md` — the host unit.
- `basic/artifacts/player-interactions.md` — the action menu.

## 9. Open items

1. **In game: can a fifth `extra` item be picked up?** `inventory_can_accept_item` caps band 3 at
   four entries (§1). With an empty hand it still accepts a fifth non-weapon item, which then goes into
   the hand; with something in the hand a fifth one should be refused.
2. **Whether the copy inside a slot is ever followed.** The menu and taken copies are (§1a). Searched
   for a slot's copy: every `inventory_*` body, `human_drop_out_items` and `gui_action_menu_pick_up`
   show block copies only. Other users reach the member through `lea reg,[this+0x480]` and a small
   displacement, which a scan of the outer offsets `+0x4ac` and up cannot see.
3. **The rest of `S_GameItemTable`.** Only the fields of §1b are typed, and the other bytes are not decoded.
