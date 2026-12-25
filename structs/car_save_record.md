# `S_CARINIT` — the car's tuning record, packed (`vehicles.bin`, save) and unpacked

**Created** 2026-12-06 11:34 +0100 · **Modified** 2026-12-25 17:48 +0100

`S_CARINIT` is **one level of a car's tuning data**: engine, gears, axles, damage pools, smoke,
lamps and every engine and effect sound. It exists in two layouts. `S_CARINIT_packed` is the
`0x111d`-byte form without alignment that `tables\vehicles.bin` stores per level
(`def-files-docs/vehicles-bin.md` §3-§4) and that the car's data chunk saves; `S_CARINIT` is the
`0x1124`-byte aligned form in memory, where every repeated record is turned into one array per
field. `car_unpack_save_record` converts the packed form into the unpacked one,
`car_pack_save_record` the other way, and `vehicle_apply_carinit_params` applies an unpacked record
to a `C_Vehicle`. The `C_car` level vector holds one `S_car_level` per level: the unpacked record
and a copy of the car's six-dword CARINIT block.

| | |
|---|---|
| PC prefix | - |
| PC kind (`+0x10`) | - |
| PC vtable | - |
| PC base class | - |
| PC instance size | `S_CARINIT_packed` `0x111d`; `S_CARINIT` `0x1124`; `S_car_level` `0x113c` |
| PC constructor | - |
| PC translation unit | `[0x00462a90, 0x00474cc0)`, the `C_car` unit (`structs/car.md`) |
| PS2 class | `STCars` (tag `6STCars`) and `S_CARINIT` (tag `9S_CARINIT`), records with no methods |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

Offsets of the packed record are those of `def-files-docs/vehicles-bin.md` §4, which names every
field from the shipped file; a field in that map with a `C_Vehicle` destination carries the
destination field's name here. The unpacked offsets come from the copies in
`car_unpack_save_record`.

### 1a. `S_CARINIT_packed` — the packed record

```c
typedef struct S_CARINIT_packed { // 0x111d bytes, no alignment; one vehicles.bin level
    /* +0x000 */ float weight;                      // [H] the body mass
    /* +0x004 */ float power;                       // [H] engine power
    /* +0x008 */ float gear_speed_factor;           // [H] GearSpeedFactor
    /* +0x00c */ float redline_rpm;                 // [H] RedLineRPM
    /* +0x010 */ float max_rpm;                     // [H] maximum rpm
    /* +0x014 */ float idle_rpm;                    // [H] idling rpm
    /* +0x018 */ float power_at_idle_rpm;           // [H] max power at idling rpm
    /* +0x01c */ float power_at_redline_rpm;        // [H] min power at redline rpm
    /* +0x020 */ float power_band_kw_max;           // [H] PowerBandKwMax
    /* +0x024 */ float power_band_rpm_lo;           // [H] PowerBandRPMlo
    /* +0x028 */ float power_band_rpm_hi;           // [H] PowerBandRPMhi
    /* +0x02c */ float hit_points;                  // [H] Hit Points
    /* +0x030 */ float motor_time;                  // [H] Motor time
    /* +0x034 */ float skid_factor;                 // [H] SkidFactor
    /* +0x038 */ float shift_time;                  // [H] Shift time
    /* +0x03c */ float motor_speed;                 // [H] Motor speed
    /* +0x040 */ float down_force_front;            // [H] Down Force Front
    /* +0x044 */ float down_force_rear;             // [H] Down Force Rear
    /* +0x048 */ float gear1_on;                    // [H] GEAR 1 ON
    /* +0x04c */ float gear_count;                  // [H] GEARS
    /* +0x050 */ S_CARINIT_gear gears[11];          // [H] reverse, then gears 1-10
    /* +0x0d4 */ float unk_0d4;                     // [U] the editor's row 54, unlabelled
    /* +0x0d8 */ float windage;                     // [H] Windage
    /* +0x0dc */ float front_down_speed;            // [H] Front down speed
    /* +0x0e0 */ float front_down;                  // [H] Front down
    /* +0x0e4 */ float rear_down_speed;             // [H] Rear down speed
    /* +0x0e8 */ float rear_down;                   // [H] Rear down
    /* +0x0ec */ float steer_lock_standstill;       // [H] degrees, at most 50
    /* +0x0f0 */ float steer_lock_top_speed;        // [H] degrees, at most 50
    /* +0x0f4 */ float steer_split;                 // [H] degrees between the two steered wheels at full lock
    /* +0x0f8 */ float turn_in_rate_standstill;     // [H] degrees per second
    /* +0x0fc */ float return_rate_standstill;      // [H] degrees per second
    /* +0x100 */ float turn_in_rate_top_speed;      // [H] degrees per second
    /* +0x104 */ float return_rate_top_speed;       // [H] degrees per second
    /* +0x108 */ float axis_z_rotate;               // [H] Axis Z rotate
    /* +0x10c */ float center_mass;                 // [H] Center mass
    /* +0x110 */ float axis_x_rotate;               // [H] Axis X rotate
    /* +0x114 */ float road_cohesion;               // [H] Cohesion with road
    /* +0x118 */ float petrol_tank;                 // [H] Petrol tank
    /* +0x11c */ float fuel_consumption;            // [H] Fuel consumption
    /* +0x120 */ S_CARINIT_axle_packed axles[10];   // [H] one record per axle, 0x77 bytes each
    /* +0x5c6 */ float unk_5c6[3];                  // [U] read through an array loop
    /* +0x5d2 */ float wheel_force_base;            // [H] C_Vehicle wheel_force_base, times 1000 on load
    /* +0x5d6 */ float pedal_ramp_max;              // [H] C_Vehicle pedal_ramp_max
    /* +0x5da */ float handbrake_force;             // [H] C_Vehicle handbrake_force, times 1000 on load
    /* +0x5de */ float handbrake_ramp_max;          // [H] C_Vehicle handbrake_ramp_max
    /* +0x5e2 */ uint8_t own_body_friction;         // [H] C_Vehicle own_body_friction
    /* +0x5e3 */ float own_friction;                // [H] C_Vehicle own_friction
    /* +0x5e7 */ float own_impulse_factor;          // [H] C_Vehicle own_impulse_factor
    /* +0x5eb */ int32_t traction_cap_gear;         // [H] C_Vehicle traction_cap_gear
    /* +0x5ef */ uint8_t brake_grip_cap;            // [H] C_Vehicle brake_grip_cap
    /* +0x5f0 */ uint8_t yaw_stability_brake;       // [H] C_Vehicle yaw_stability_brake
    /* +0x5f1 */ uint8_t drive_state_two;           // [H] set: C_Vehicle drive_kind = 2, else 0
    /* +0x5f2 */ float strip_scroll_rate;           // [H] C_Vehicle strip_scroll_rate
    /* +0x5f6 */ uint8_t has_roof;                  // [H] C_Vehicle has_roof
    /* +0x5f7 */ int32_t exhaust_particle;          // [H] C_Vehicle exhaust_particle
    /* +0x5fb */ float exhaust_speed_max;           // [H] C_Vehicle exhaust_speed_max, km/h
    /* +0x5ff */ float exhaust_exit_speed_min;      // [H] C_Vehicle exhaust_exit_speed_min
    /* +0x603 */ float exhaust_exit_speed_max;      // [H] C_Vehicle exhaust_exit_speed_max
    /* +0x607 */ float unk_607[4];                  // [U] C_Vehicle unread_344[4]
    /* +0x617 */ uint8_t own_bump_ranges;           // [H] C_Vehicle own_bump_ranges
    /* +0x618 */ float own_bump[5];                 // [H] every wheel's own bump range
    /* +0x62c */ float engine_damage_divisor;       // [H] C_Vehicle engine_damage_divisor, km/h
    /* +0x630 */ float engine_damage_threshold;     // [H] C_Vehicle engine_damage_threshold, km/h
    /* +0x634 */ float engine_damage_max;           // [H] C_Vehicle engine_damage_max
    /* +0x638 */ float engine_damage_resist;        // [H] C_Vehicle engine_damage_resist
    /* +0x63c */ float engine_damage_floor;         // [H] C_Vehicle engine_damage_floor
    /* +0x640 */ float smoke_damage_light;          // [H] C_Vehicle smoke_damage_light
    /* +0x644 */ float smoke_damage_heavy;          // [H] C_Vehicle smoke_damage_heavy
    /* +0x648 */ float smoke_speed_max;             // [H] C_Vehicle smoke_speed_max, km/h
    /* +0x64c */ int32_t smoke_particle_light;      // [H] C_Vehicle smoke_particle_light
    /* +0x650 */ int32_t smoke_particle_heavy;      // [H] C_Vehicle smoke_particle_heavy
    /* +0x654 */ float gearbox_damage_divisor;      // [H] C_Vehicle gearbox_damage_divisor, km/h
    /* +0x658 */ float gearbox_damage_threshold;    // [H] C_Vehicle gearbox_damage_threshold, km/h
    /* +0x65c */ float gearbox_damage_max;          // [H] C_Vehicle gearbox_damage_max
    /* +0x660 */ float gearbox_damage_resist;       // [H] C_Vehicle gearbox_damage_resist
    /* +0x664 */ float unk_664[6];                  // [U] read through an array loop
    /* +0x67c */ float damage2_full_impulse;        // [H] C_car damage2_full_impulse, km/h
    /* +0x680 */ float damage2_min_impulse;         // [H] C_car damage2_min_impulse, km/h
    /* +0x684 */ float damage2_max;                 // [H] C_car damage2_max
    /* +0x688 */ float damage2_resistance;          // [H] C_car damage2_resistance
    /* +0x68c */ float unk_68c[21];                 // [U] read through an array loop
    /* +0x6e0 */ char file_6e0[16];                 // [U] a file name; no reader located
    /* +0x6f0 */ char file_6f0[16];                 // [U] a file name; no reader located
    /* +0x700 */ float lamp_damage_divisor;         // [H] C_Vehicle lamp_damage_divisor, km/h
    /* +0x704 */ float lamp_damage_threshold;       // [H] C_Vehicle lamp_damage_threshold, km/h
    /* +0x708 */ float lamp_health_init;            // [H] C_Vehicle lamp_health_init
    /* +0x70c */ float lamp_break_health;           // [H] C_Vehicle lamp_break_health
    /* +0x710 */ float lamp_damage_resist;          // [H] C_Vehicle lamp_damage_resist
    /* +0x714 */ float unk_714[38];                 // [U] read through an array loop
    /* +0x7ac */ float skid_spin_speed_min;         // [H] C_Vehicle skid_spin_speed_min, km/h
    /* +0x7b0 */ float skid_spin_speed_range;       // [H] C_Vehicle skid_spin_speed_range, km/h
    /* +0x7b4 */ float skid_volume_rate;            // [H] C_Vehicle skid_volume_rate
    /* +0x7b8 */ float load_torque_min;             // [H] C_Vehicle load_torque_min
    /* +0x7bc */ float load_torque_max;             // [H] C_Vehicle load_torque_max
    /* +0x7c0 */ float load_rise_rate;              // [H] C_Vehicle load_rise_rate
    /* +0x7c4 */ float load_fall_rate;              // [H] C_Vehicle load_fall_rate
    /* +0x7c8 */ uint8_t no_feature_bit5;           // [M] the inverse of C_Vehicle feature_flags bit 5
    /* +0x7c9 */ char engine_files[3][16];          // [H] engine on, engine off, engine on without fade
    /* +0x7f9 */ S_engine_sound_packed interior_engine_a[5]; // [H] interior engine sounds, set A
    /* +0x8ee */ S_engine_sound_packed interior_engine_b[5]; // [H] interior engine sounds, set B
    /* +0x9e3 */ S_engine_sound_short_packed interior_engine_c[5]; // [H] interior engine sounds, set C
    /* +0xad3 */ S_sound_2params_packed interior_sound_a; // [H] an interior sound and two parameters
    /* +0xaeb */ S_sound_5params_packed interior_sound_b; // [H] an interior sound and five parameters
    /* +0xb0f */ char interior_files[10][16];       // [H] the interior effect sounds
    /* +0xbaf */ S_crash_sound_packed interior_crashes[4]; // [H] the interior crash pairs
    /* +0xc43 */ char exterior_engine_files[6][16]; // [M] the exterior engine on / off, bad start and NPC sounds
    /* +0xca3 */ float params_ca3[4];               // [U] not traced field by field
    /* +0xcb3 */ S_engine_sound_packed exterior_engine_d[5]; // [H] exterior engine sounds, set D
    /* +0xda8 */ S_engine_sound_packed exterior_engine_e[5]; // [H] exterior engine sounds, set E
    /* +0xe9d */ S_engine_sound_short_packed exterior_engine_f[5]; // [H] exterior engine sounds, set F
    /* +0xf8d */ S_sound_2params_packed exterior_sound_a; // [H] an exterior sound and two parameters
    /* +0xfa5 */ S_sound_5params_packed exterior_sound_b; // [H] an exterior sound and five parameters
    /* +0xfc9 */ char exterior_files[10][16];       // [H] horn, siren, handbrake, two gears, skid, brake loop, thump, burst, glass
    /* +0x1069 */ S_crash_sound_packed exterior_crashes[4]; // [H] the exterior crash pairs
    /* +0x10fd */ char door_files[2][16];            // [H] door open, door close
} S_CARINIT_packed;
```

The four `damage2_*` fields are the `C_car` damage pool 2 (`structs/car.md` §1, the CARINIT
block): `car_unpack_save_record` writes them straight into the car and the unpacked record has no
place for them. `file_6e0` and `file_6f0` are a texture and its alpha map (`2ft19r.bmp` and
`2ft19r+.bmp` in 72 of the 103 shipped blocks, empty in the rest); no reader of them is located.

### 1b. `S_CARINIT_gear`

```c
typedef struct S_CARINIT_gear {   // 12 bytes; one gear of the packed record
    /* +0x000 */ float ratio;                       // [H] the gear ratio
    /* +0x004 */ float shift_up;                    // [H] shift-up point
    /* +0x008 */ float shift_down;                  // [H] shift-down point
} S_CARINIT_gear;
```

### 1c. `S_CARINIT_axle_packed`

```c
typedef struct S_CARINIT_axle_packed { // 0x77 bytes; one axle of the packed record
    /* +0x000 */ float spring_rate;                 // [H] S_WHEEL spring_rate, times 1000 on load
    /* +0x004 */ float spring_length;               // [H] S_WHEEL spring_length, at least 0.009
    /* +0x008 */ float damping_compress;            // [H] S_WHEEL damping_compress
    /* +0x00c */ float damping_extend;              // [H] S_WHEEL damping_extend
    /* +0x010 */ int32_t tyre_id;                   // [H] a tyres.bin id (section 4b)
    /* +0x014 */ float own_grip_cap;                // [H] own grip set, times 1000 on load
    /* +0x018 */ float slip_limit;                  // [H] own grip set, degrees
    /* +0x01c */ float own_slide_grip_factor;       // [H] own grip set
    /* +0x020 */ float own_spin_speed_range;        // [H] own grip set, km/h
    /* +0x024 */ float own_forward_grip_spin_drop;  // [H] own grip set
    /* +0x028 */ float own_forward_grip;            // [H] own grip set
    /* +0x02c */ float own_side_grip_spin_drop;     // [H] own grip set
    /* +0x030 */ float own_side_grip;               // [H] own grip set
    /* +0x034 */ float own_rolling_resistance;      // [H] own grip set
    /* +0x038 */ float burst_grip_cap;              // [H] burst set, times 1000 on load
    /* +0x03c */ float burst_slip_limit;            // [H] burst set, degrees
    /* +0x040 */ float burst_slide_grip_factor;     // [H] burst set
    /* +0x044 */ float burst_spin_speed_range;      // [H] burst set, km/h
    /* +0x048 */ float burst_forward_grip_spin_drop; // [H] burst set
    /* +0x04c */ float burst_forward_grip;          // [H] burst set
    /* +0x050 */ float burst_side_grip_spin_drop;   // [H] burst set
    /* +0x054 */ float burst_side_grip;             // [H] burst set
    /* +0x058 */ float burst_rolling_resistance;    // [H] burst set
    /* +0x05c */ float unk_5c;                      // [U] percent 0..100, to S_WHEEL unk_11c
    /* +0x060 */ uint8_t driven;                    // [H] the axle's wheels are driven
    /* +0x061 */ uint8_t steered;                   // [H] the axle's wheels are steered
    /* +0x062 */ uint8_t handbrake;                 // [H] the handbrake acts on the axle
    /* +0x063 */ float force_cap_even;              // [H] S_WHEEL forward_force_cap of the even wheel, percent
    /* +0x067 */ float force_cap_odd;               // [H] S_WHEEL forward_force_cap of the odd wheel, percent
    /* +0x06b */ float skid_slip_limit;             // [H] S_WHEEL skid_slip_limit, degrees
    /* +0x06f */ float unk_6f;                      // [U] degrees 1..90, at most unk_73
    /* +0x073 */ float unk_73;                      // [U] degrees 1..90
} S_CARINIT_axle_packed;
```

### 1d. `S_engine_sound_packed`

```c
typedef struct S_engine_sound_packed { // 0x31 bytes; an engine sound with its neutral-mute flag
    /* +0x000 */ char file[16];                     // [H] the sound file
    /* +0x010 */ float pitch_low;                   // [H] pitch at rpm_low
    /* +0x014 */ float pitch_high;                  // [H] pitch at rpm_high
    /* +0x018 */ float rpm_low;                     // [H] lowest audible rpm, percent
    /* +0x01c */ float rpm_high;                    // [H] highest audible rpm, percent
    /* +0x020 */ float fade_in_end;                 // [H] rpm where the fade-in ends, percent
    /* +0x024 */ float fade_out_start;              // [H] rpm where the fade-out starts, percent
    /* +0x028 */ float volume_full;                 // [H] volume at full weight
    /* +0x02c */ float volume_zero;                 // [H] volume at zero weight
    /* +0x030 */ uint8_t mute_in_neutral;           // [H] muted while the effective gear is 0
} S_engine_sound_packed;
```

### 1e. `S_engine_sound_short_packed`

```c
typedef struct S_engine_sound_short_packed { // 0x30 bytes; an engine sound without the flag
    /* +0x000 */ char file[16];                     // [H] the sound file
    /* +0x010 */ float pitch_low;                   // [H] pitch at rpm_low
    /* +0x014 */ float pitch_high;                  // [H] pitch at rpm_high
    /* +0x018 */ float rpm_low;                     // [H] lowest audible rpm, percent
    /* +0x01c */ float rpm_high;                    // [H] highest audible rpm, percent
    /* +0x020 */ float fade_in_end;                 // [H] rpm where the fade-in ends, percent
    /* +0x024 */ float fade_out_start;              // [H] rpm where the fade-out starts, percent
    /* +0x028 */ float volume_full;                 // [H] volume at full weight
    /* +0x02c */ float volume_zero;                 // [H] volume at zero weight
} S_engine_sound_short_packed;
```

### 1f. `S_sound_2params_packed`

```c
typedef struct S_sound_2params_packed { // 0x18 bytes; a sound file and two parameters
    /* +0x000 */ char file[16];                     // [H] the sound file
    /* +0x010 */ float param[2];                    // [U] not traced field by field
} S_sound_2params_packed;
```

### 1g. `S_sound_5params_packed`

```c
typedef struct S_sound_5params_packed { // 0x24 bytes; a sound file and five parameters
    /* +0x000 */ char file[16];                     // [H] the sound file
    /* +0x010 */ float param[5];                    // [U] not traced field by field
} S_sound_5params_packed;
```

### 1h. `S_crash_sound_packed`

```c
typedef struct S_crash_sound_packed { // 0x25 bytes; one crash sound pair
    /* +0x000 */ char file_a[16];                   // [H] the first sound file
    /* +0x010 */ char file_b[16];                   // [H] the second sound file
    /* +0x020 */ float param;                       // [U] 1.5 / 2.5 / 9 / 35 in the shipped blocks
    /* +0x024 */ uint8_t mute;                      // [M] the exterior set fills the unpacked crash mute bytes
} S_crash_sound_packed;
```

### 1i. `S_CARINIT` — the unpacked record

```c
typedef struct S_CARINIT {        // 0x1124 bytes, aligned; one level in memory
    /* +0x000 */ float weight;                      // [H] the body mass
    /* +0x004 */ float power;                       // [H] engine power
    /* +0x008 */ float gear_speed_factor;           // [H] GearSpeedFactor
    /* +0x00c */ float redline_rpm;                 // [H] RedLineRPM
    /* +0x010 */ float max_rpm;                     // [H] maximum rpm
    /* +0x014 */ float idle_rpm;                    // [H] idling rpm
    /* +0x018 */ float power_at_idle_rpm;           // [H] max power at idling rpm
    /* +0x01c */ float power_at_redline_rpm;        // [H] min power at redline rpm
    /* +0x020 */ float power_band_kw_max;           // [H] PowerBandKwMax
    /* +0x024 */ float power_band_rpm_lo;           // [H] PowerBandRPMlo
    /* +0x028 */ float power_band_rpm_hi;           // [H] PowerBandRPMhi
    /* +0x02c */ float hit_points;                  // [H] Hit Points
    /* +0x030 */ float motor_time;                  // [H] Motor time
    /* +0x034 */ float skid_factor;                 // [H] SkidFactor
    /* +0x038 */ float shift_time;                  // [H] Shift time
    /* +0x03c */ float motor_speed;                 // [H] Motor speed
    /* +0x040 */ float down_force_front;            // [H] Down Force Front
    /* +0x044 */ float down_force_rear;             // [H] Down Force Rear
    /* +0x048 */ float gear1_on;                    // [H] GEAR 1 ON
    /* +0x04c */ float gear_count;                  // [H] GEARS
    /* +0x050 */ float gear_ratio[11];              // [H] reverse, then gears 1-10
    /* +0x07c */ float gear_shift_up[11];           // [H] the same order
    /* +0x0a8 */ float gear_shift_down[11];         // [H] the same order
    /* +0x0d4 */ float unk_0d4;                     // [U] the editor's row 54, unlabelled
    /* +0x0d8 */ float windage;                     // [H] Windage
    /* +0x0dc */ float front_down_speed;            // [H] Front down speed
    /* +0x0e0 */ float front_down;                  // [H] Front down
    /* +0x0e4 */ float rear_down_speed;             // [H] Rear down speed
    /* +0x0e8 */ float rear_down;                   // [H] Rear down
    /* +0x0ec */ float steer_lock_standstill;       // [H] degrees, at most 50
    /* +0x0f0 */ float steer_lock_top_speed;        // [H] degrees, at most 50
    /* +0x0f4 */ float steer_split;                 // [H] degrees between the two steered wheels at full lock
    /* +0x0f8 */ float turn_in_rate_standstill;     // [H] degrees per second
    /* +0x0fc */ float return_rate_standstill;      // [H] degrees per second
    /* +0x100 */ float turn_in_rate_top_speed;      // [H] degrees per second
    /* +0x104 */ float return_rate_top_speed;       // [H] degrees per second
    /* +0x108 */ float axis_z_rotate;               // [H] Axis Z rotate
    /* +0x10c */ float center_mass;                 // [H] Center mass
    /* +0x110 */ float axis_x_rotate;               // [H] Axis X rotate
    /* +0x114 */ float road_cohesion;               // [H] Cohesion with road
    /* +0x118 */ float petrol_tank;                 // [H] Petrol tank
    /* +0x11c */ float fuel_consumption;            // [H] Fuel consumption
    /* +0x120 */ S_CARINIT_axles axles;             // [H] the axle records, one array per field (1j)
    /* +0x5c8 */ float unk_5c6[3];                  // [U] read through an array loop
    /* +0x5d4 */ float wheel_force_base;            // [H] C_Vehicle wheel_force_base, times 1000 on load
    /* +0x5d8 */ float pedal_ramp_max;              // [H] C_Vehicle pedal_ramp_max
    /* +0x5dc */ float handbrake_force;             // [H] C_Vehicle handbrake_force, times 1000 on load
    /* +0x5e0 */ float handbrake_ramp_max;          // [H] C_Vehicle handbrake_ramp_max
    /* +0x5e4 */ uint8_t own_body_friction;         // [H] C_Vehicle own_body_friction
    /* +0x5e8 */ float own_friction;                // [H] C_Vehicle own_friction
    /* +0x5ec */ float own_impulse_factor;          // [H] C_Vehicle own_impulse_factor
    /* +0x5f0 */ int32_t traction_cap_gear;         // [H] C_Vehicle traction_cap_gear
    /* +0x5f4 */ uint8_t brake_grip_cap;            // [H] C_Vehicle brake_grip_cap
    /* +0x5f5 */ uint8_t yaw_stability_brake;       // [H] C_Vehicle yaw_stability_brake
    /* +0x5f6 */ uint8_t drive_state_two;           // [H] set: C_Vehicle drive_kind = 2, else 0
    /* +0x5f8 */ float strip_scroll_rate;           // [H] C_Vehicle strip_scroll_rate
    /* +0x5fc */ uint8_t has_roof;                  // [H] C_Vehicle has_roof
    /* +0x600 */ int32_t exhaust_particle;          // [H] C_Vehicle exhaust_particle
    /* +0x604 */ float exhaust_speed_max;           // [H] C_Vehicle exhaust_speed_max, km/h
    /* +0x608 */ float exhaust_exit_speed_min;      // [H] C_Vehicle exhaust_exit_speed_min
    /* +0x60c */ float exhaust_exit_speed_max;      // [H] C_Vehicle exhaust_exit_speed_max
    /* +0x610 */ float unk_607[4];                  // [U] C_Vehicle unread_344[4]
    /* +0x620 */ uint8_t own_bump_ranges;           // [H] C_Vehicle own_bump_ranges
    /* +0x624 */ float own_bump[5];                 // [H] every wheel's own bump range
    /* +0x638 */ float engine_damage_divisor;       // [H] C_Vehicle engine_damage_divisor, km/h
    /* +0x63c */ float engine_damage_threshold;     // [H] C_Vehicle engine_damage_threshold, km/h
    /* +0x640 */ float engine_damage_max;           // [H] C_Vehicle engine_damage_max
    /* +0x644 */ float engine_damage_resist;        // [H] C_Vehicle engine_damage_resist
    /* +0x648 */ float engine_damage_floor;         // [H] C_Vehicle engine_damage_floor
    /* +0x64c */ float smoke_damage_light;          // [H] C_Vehicle smoke_damage_light
    /* +0x650 */ float smoke_damage_heavy;          // [H] C_Vehicle smoke_damage_heavy
    /* +0x654 */ float smoke_speed_max;             // [H] C_Vehicle smoke_speed_max, km/h
    /* +0x658 */ int32_t smoke_particle_light;      // [H] C_Vehicle smoke_particle_light
    /* +0x65c */ int32_t smoke_particle_heavy;      // [H] C_Vehicle smoke_particle_heavy
    /* +0x660 */ float gearbox_damage_divisor;      // [H] C_Vehicle gearbox_damage_divisor, km/h
    /* +0x664 */ float gearbox_damage_threshold;    // [H] C_Vehicle gearbox_damage_threshold, km/h
    /* +0x668 */ float gearbox_damage_max;          // [H] C_Vehicle gearbox_damage_max
    /* +0x66c */ float gearbox_damage_resist;       // [H] C_Vehicle gearbox_damage_resist
    /* +0x670 */ float unk_664[6];                  // [U] read through an array loop
    /* +0x688 */ float unk_68c[21];                 // [U] read through an array loop
    /* +0x6dc */ char file_6e0[16];                 // [U] a file name; no reader located
    /* +0x6ec */ char file_6f0[16];                 // [U] a file name; no reader located
    /* +0x6fc */ float lamp_damage_divisor;         // [H] C_Vehicle lamp_damage_divisor, km/h
    /* +0x700 */ float lamp_damage_threshold;       // [H] C_Vehicle lamp_damage_threshold, km/h
    /* +0x704 */ float lamp_health_init;            // [H] C_Vehicle lamp_health_init
    /* +0x708 */ float lamp_break_health;           // [H] C_Vehicle lamp_break_health
    /* +0x70c */ float lamp_damage_resist;          // [H] C_Vehicle lamp_damage_resist
    /* +0x710 */ float unk_714[38];                 // [U] read through an array loop
    /* +0x7a8 */ float skid_spin_speed_min;         // [H] C_Vehicle skid_spin_speed_min, km/h
    /* +0x7ac */ float skid_spin_speed_range;       // [H] C_Vehicle skid_spin_speed_range, km/h
    /* +0x7b0 */ float skid_volume_rate;            // [H] C_Vehicle skid_volume_rate
    /* +0x7b4 */ float load_torque_min;             // [H] C_Vehicle load_torque_min
    /* +0x7b8 */ float load_torque_max;             // [H] C_Vehicle load_torque_max
    /* +0x7bc */ float load_rise_rate;              // [H] C_Vehicle load_rise_rate
    /* +0x7c0 */ float load_fall_rate;              // [H] C_Vehicle load_fall_rate
    /* +0x7c4 */ char engine_files[3][16];          // [H] engine on, engine off, engine on without fade
    /* +0x7f4 */ char interior_engine_a_files[5][16]; // [H] set A file names
    /* +0x844 */ char interior_engine_b_files[5][16]; // [H] set B file names
    /* +0x894 */ char interior_engine_c_files[5][16]; // [H] set C file names
    /* +0x8e4 */ char interior_sound_a_file[16];    // [H] the two-parameter interior sound
    /* +0x8f4 */ char interior_sound_b_file[16];    // [H] the five-parameter interior sound
    /* +0x904 */ char interior_files[10][16];       // [H] the interior effect sounds
    /* +0x9a4 */ char interior_crash_files_a[4][16]; // [H] first file of each interior crash pair
    /* +0x9e4 */ char interior_crash_files_b[4][16]; // [H] second file of each interior crash pair
    /* +0xa24 */ char exterior_engine_files_ab[2][16]; // [M] the first two exterior engine file slots
    /* +0xa44 */ S_engine_sound_set interior_engine_a; // [H] set A parameters
    /* +0xae4 */ uint8_t interior_engine_a_mute[5]; // [H] set A neutral-mute flags
    /* +0xaec */ S_engine_sound_set interior_engine_b; // [H] set B parameters
    /* +0xb8c */ uint8_t interior_engine_b_mute[5]; // [H] set B neutral-mute flags
    /* +0xb94 */ S_engine_sound_set interior_engine_c; // [H] set C parameters
    /* +0xc34 */ float interior_sound_a_param[2];   // [U] not traced field by field
    /* +0xc3c */ float interior_sound_b_param[5];   // [U] not traced field by field
    /* +0xc50 */ float interior_crash_param[4];     // [U] not traced field by field
    /* +0xc60 */ uint8_t interior_crash_mute[4];    // [M] the byte of each interior crash record
    /* +0xc64 */ char exterior_engine_files_cf[4][16]; // [M] the last four exterior engine file slots
    /* +0xca4 */ char exterior_engine_d_files[5][16]; // [H] set D file names
    /* +0xcf4 */ char exterior_engine_e_files[5][16]; // [H] set E file names
    /* +0xd44 */ char exterior_engine_f_files[5][16]; // [H] set F file names
    /* +0xd94 */ char exterior_sound_a_file[16];    // [H] the two-parameter exterior sound
    /* +0xda4 */ char exterior_sound_b_file[16];    // [H] the five-parameter exterior sound
    /* +0xdb4 */ char exterior_files[10][16];       // [H] horn, siren, handbrake, two gears, skid, brake loop, thump, burst, glass
    /* +0xe54 */ char exterior_crash_files_a[4][16]; // [H] first file of each exterior crash pair
    /* +0xe94 */ char exterior_crash_files_b[4][16]; // [H] second file of each exterior crash pair
    /* +0xed4 */ char door_files[2][16];            // [H] door open, door close
    /* +0xef4 */ float params_ca3[4];               // [U] not traced field by field
    /* +0xf04 */ S_engine_sound_set exterior_engine_d; // [H] set D parameters
    /* +0xfa4 */ uint8_t exterior_engine_d_mute[5]; // [H] set D neutral-mute flags
    /* +0xfac */ S_engine_sound_set exterior_engine_e; // [H] set E parameters
    /* +0x104c */ uint8_t exterior_engine_e_mute[5]; // [H] set E neutral-mute flags
    /* +0x1054 */ S_engine_sound_set exterior_engine_f; // [H] set F parameters
    /* +0x10f4 */ float exterior_sound_a_param[2];   // [U] not traced field by field
    /* +0x10fc */ float exterior_sound_b_param[5];   // [U] not traced field by field
    /* +0x1110 */ float exterior_crash_param[4];     // [U] not traced field by field
    /* +0x1120 */ uint8_t exterior_crash_mute[4];    // [H] C_Vehicle's four exterior crash mute bytes
} S_CARINIT;
```

The gears, the axles and the engine-sound sets are stored as one array per field: the packed
gear `n`'s `ratio` is `gear_ratio[n]`, axle `n`'s `spring_rate` is `axles.spring_rate[n]`, and
sound `n` of a set is index `n` of each of its `S_engine_sound_set` arrays. The six exterior engine
file slots of the packed record are split over `exterior_engine_files_ab` and
`exterior_engine_files_cf`.

### 1j. `S_CARINIT_axles`

```c
typedef struct S_CARINIT_axles {  // 0x4a8 bytes; the ten axles in the unpacked record, one array per field
    /* +0x000 */ float spring_rate[10];             // [H] S_WHEEL spring_rate, times 1000 on load
    /* +0x028 */ float spring_length[10];           // [H] S_WHEEL spring_length, at least 0.009
    /* +0x050 */ float damping_compress[10];        // [H] S_WHEEL damping_compress
    /* +0x078 */ float damping_extend[10];          // [H] S_WHEEL damping_extend
    /* +0x0a0 */ int32_t tyre_id[10];               // [H] a tyres.bin id (section 4b)
    /* +0x0c8 */ float own_grip_cap[10];            // [H] own grip set, times 1000 on load
    /* +0x0f0 */ float slip_limit[10];              // [H] own grip set, degrees
    /* +0x118 */ float own_slide_grip_factor[10];   // [H] own grip set
    /* +0x140 */ float own_spin_speed_range[10];    // [H] own grip set, km/h
    /* +0x168 */ float own_forward_grip_spin_drop[10]; // [H] own grip set
    /* +0x190 */ float own_forward_grip[10];        // [H] own grip set
    /* +0x1b8 */ float own_side_grip_spin_drop[10]; // [H] own grip set
    /* +0x1e0 */ float own_side_grip[10];           // [H] own grip set
    /* +0x208 */ float own_rolling_resistance[10];  // [H] own grip set
    /* +0x230 */ float burst_grip_cap[10];          // [H] burst set, times 1000 on load
    /* +0x258 */ float burst_slip_limit[10];        // [H] burst set, degrees
    /* +0x280 */ float burst_slide_grip_factor[10]; // [H] burst set
    /* +0x2a8 */ float burst_spin_speed_range[10];  // [H] burst set, km/h
    /* +0x2d0 */ float burst_forward_grip_spin_drop[10]; // [H] burst set
    /* +0x2f8 */ float burst_forward_grip[10];      // [H] burst set
    /* +0x320 */ float burst_side_grip_spin_drop[10]; // [H] burst set
    /* +0x348 */ float burst_side_grip[10];         // [H] burst set
    /* +0x370 */ float burst_rolling_resistance[10]; // [H] burst set
    /* +0x398 */ float unk_5c[10];                  // [U] percent 0..100, to S_WHEEL unk_11c
    /* +0x3c0 */ uint8_t driven[10];                // [H] per axle
    /* +0x3ca */ uint8_t steered[10];               // [H] per axle
    /* +0x3d4 */ uint8_t handbrake[10];             // [H] per axle
    /* +0x3e0 */ float force_cap_even[10];          // [H] S_WHEEL forward_force_cap of the even wheel, percent
    /* +0x408 */ float force_cap_odd[10];           // [H] S_WHEEL forward_force_cap of the odd wheel, percent
    /* +0x430 */ float skid_slip_limit[10];         // [H] S_WHEEL skid_slip_limit, degrees
    /* +0x458 */ float unk_6f[10];                  // [U] degrees 1..90, at most unk_73
    /* +0x480 */ float unk_73[10];                  // [U] degrees 1..90
} S_CARINIT_axles;
```

### 1k. `S_engine_sound_set`

```c
typedef struct S_engine_sound_set { // 0xa0 bytes; one engine-sound set in the unpacked record, one array per parameter
    /* +0x000 */ float pitch_low[5];                // [H] per sound: pitch at rpm_low
    /* +0x014 */ float pitch_high[5];               // [H] pitch at rpm_high
    /* +0x028 */ float rpm_low[5];                  // [H] lowest audible rpm, percent
    /* +0x03c */ float rpm_high[5];                 // [H] highest audible rpm, percent
    /* +0x050 */ float fade_in_end[5];              // [H] rpm where the fade-in ends
    /* +0x064 */ float fade_out_start[5];           // [H] rpm where the fade-out starts
    /* +0x078 */ float volume_full[5];              // [H] volume at full weight
    /* +0x08c */ float volume_zero[5];              // [H] volume at zero weight
} S_engine_sound_set;
```

### 1l. `S_car_level`

```c
typedef struct S_car_level {      // 0x113c bytes; one element of the C_car level vector
    /* +0x000 */ S_CARINIT carinit;                 // [H] the level's tuning record
    /* +0x1124 */ float damage2_full_impulse;        // [H] the car's C_car damage2_full_impulse
    /* +0x1128 */ float damage2_min_impulse;         // [H] the car's damage2_min_impulse
    /* +0x112c */ float damage2_max;                 // [H] the car's damage2_max
    /* +0x1130 */ float damage2_resistance;          // [H] the car's damage2_resistance
    /* +0x1134 */ float damage2;                     // [H] the car's damage2
    /* +0x1138 */ uint8_t damage2_hit_latch;         // [H] the car's damage2_hit_latch
} S_car_level;
```

## 2. Field evidence

Every packed field is written by `car_pack_save_record` and read by `car_unpack_save_record`;
every unpacked field is written by `car_unpack_save_record` and read by `car_pack_save_record`.
The `C_Vehicle` and `C_car` destinations are in `def-files-docs/vehicles-bin.md` §4.

### 2a. `S_CARINIT_packed`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | weight | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x4 | power | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x8 | gear_speed_factor | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xc | redline_rpm | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x10 | max_rpm | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x14 | idle_rpm | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x18 | power_at_idle_rpm | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x1c | power_at_redline_rpm | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x20 | power_band_kw_max | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x24 | power_band_rpm_lo | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x28 | power_band_rpm_hi | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x2c | hit_points | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x30 | motor_time | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x34 | skid_factor | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x38 | shift_time | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x3c | motor_speed | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x40 | down_force_front | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x44 | down_force_rear | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x48 | gear1_on | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x4c | gear_count | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x50 | gears | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xd4 | unk_0d4 | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xd8 | windage | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xdc | front_down_speed | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xe0 | front_down | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xe4 | rear_down_speed | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xe8 | rear_down | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xec | steer_lock_standstill | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xf0 | steer_lock_top_speed | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xf4 | steer_split | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xf8 | turn_in_rate_standstill | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xfc | return_rate_standstill | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x100 | turn_in_rate_top_speed | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x104 | return_rate_top_speed | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x108 | axis_z_rotate | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x10c | center_mass | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x110 | axis_x_rotate | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x114 | road_cohesion | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x118 | petrol_tank | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x11c | fuel_consumption | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x120 | axles | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5c6 | unk_5c6 | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5d2 | wheel_force_base | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5d6 | pedal_ramp_max | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5da | handbrake_force | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5de | handbrake_ramp_max | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5e2 | own_body_friction | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5e3 | own_friction | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5e7 | own_impulse_factor | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5eb | traction_cap_gear | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5ef | brake_grip_cap | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5f0 | yaw_stability_brake | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5f1 | drive_state_two | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5f2 | strip_scroll_rate | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5f6 | has_roof | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5f7 | exhaust_particle | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5fb | exhaust_speed_max | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5ff | exhaust_exit_speed_min | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x603 | exhaust_exit_speed_max | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x607 | unk_607 | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x617 | own_bump_ranges | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x618 | own_bump | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x62c | engine_damage_divisor | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x630 | engine_damage_threshold | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x634 | engine_damage_max | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x638 | engine_damage_resist | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x63c | engine_damage_floor | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x640 | smoke_damage_light | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x644 | smoke_damage_heavy | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x648 | smoke_speed_max | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x64c | smoke_particle_light | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x650 | smoke_particle_heavy | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x654 | gearbox_damage_divisor | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x658 | gearbox_damage_threshold | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x65c | gearbox_damage_max | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x660 | gearbox_damage_resist | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x664 | unk_664 | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x67c | damage2_full_impulse | H | `car_pack_save_record` | `car_unpack_save_record` | `car_unpack_save_record` stores it into the car times the mass term / 3.6; not in the unpacked record |
| +0x680 | damage2_min_impulse | H | `car_pack_save_record` | `car_unpack_save_record` | the same conversion as damage2_full_impulse |
| +0x684 | damage2_max | H | `car_pack_save_record` | `car_unpack_save_record` | stored into the car as read |
| +0x688 | damage2_resistance | H | `car_pack_save_record` | `car_unpack_save_record` | stored into the car as read |
| +0x68c | unk_68c | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x6e0 | file_6e0 | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x6f0 | file_6f0 | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x700 | lamp_damage_divisor | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x704 | lamp_damage_threshold | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x708 | lamp_health_init | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x70c | lamp_break_health | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x710 | lamp_damage_resist | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x714 | unk_714 | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x7ac | skid_spin_speed_min | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x7b0 | skid_spin_speed_range | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x7b4 | skid_volume_rate | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x7b8 | load_torque_min | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x7bc | load_torque_max | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x7c0 | load_rise_rate | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x7c4 | load_fall_rate | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x7c8 | no_feature_bit5 | M | `car_pack_save_record` | - | `car_pack_save_record` stores `~(feature_flags >> 5) & 1`; 0 in every shipped block |
| +0x7c9 | engine_files | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x7f9 | interior_engine_a | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x8ee | interior_engine_b | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x9e3 | interior_engine_c | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xad3 | interior_sound_a | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xaeb | interior_sound_b | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xb0f | interior_files | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xbaf | interior_crashes | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xc43 | exterior_engine_files | M | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xca3 | params_ca3 | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xcb3 | exterior_engine_d | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xda8 | exterior_engine_e | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xe9d | exterior_engine_f | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xf8d | exterior_sound_a | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xfa5 | exterior_sound_b | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xfc9 | exterior_files | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x1069 | exterior_crashes | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x10fd | door_files | H | `car_pack_save_record` | `car_unpack_save_record` | - |

### 2b. `S_CARINIT_gear`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | ratio | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x4 | shift_up | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x8 | shift_down | H | `car_pack_save_record` | `car_unpack_save_record` | - |

### 2c. `S_CARINIT_axle_packed`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | spring_rate | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x4 | spring_length | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x8 | damping_compress | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0xc | damping_extend | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x10 | tyre_id | H | `car_pack_save_record` | `car_unpack_save_record` | with the mode flag set the record holds the position in the tyre list and the unpack resolves it to the id |
| +0x14 | own_grip_cap | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x18 | slip_limit | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x1c | own_slide_grip_factor | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x20 | own_spin_speed_range | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x24 | own_forward_grip_spin_drop | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x28 | own_forward_grip | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x2c | own_side_grip_spin_drop | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x30 | own_side_grip | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x34 | own_rolling_resistance | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x38 | burst_grip_cap | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x3c | burst_slip_limit | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x40 | burst_slide_grip_factor | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x44 | burst_spin_speed_range | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x48 | burst_forward_grip_spin_drop | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x4c | burst_forward_grip | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x50 | burst_side_grip_spin_drop | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x54 | burst_side_grip | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x58 | burst_rolling_resistance | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x5c | unk_5c | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x60 | driven | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x61 | steered | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x62 | handbrake | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x63 | force_cap_even | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x67 | force_cap_odd | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x6b | skid_slip_limit | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x6f | unk_6f | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x73 | unk_73 | U | `car_pack_save_record` | `car_unpack_save_record` | - |

### 2d. `S_engine_sound_packed`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | file | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x10 | pitch_low | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x14 | pitch_high | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x18 | rpm_low | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x1c | rpm_high | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x20 | fade_in_end | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x24 | fade_out_start | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x28 | volume_full | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x2c | volume_zero | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x30 | mute_in_neutral | H | `car_pack_save_record` | `car_unpack_save_record` | - |

### 2e. `S_engine_sound_short_packed`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | file | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x10 | pitch_low | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x14 | pitch_high | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x18 | rpm_low | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x1c | rpm_high | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x20 | fade_in_end | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x24 | fade_out_start | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x28 | volume_full | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x2c | volume_zero | H | `car_pack_save_record` | `car_unpack_save_record` | - |

### 2f. `S_sound_2params_packed`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | file | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x10 | param | U | `car_pack_save_record` | `car_unpack_save_record` | - |

### 2g. `S_sound_5params_packed`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | file | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x10 | param | U | `car_pack_save_record` | `car_unpack_save_record` | - |

### 2h. `S_crash_sound_packed`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | file_a | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x10 | file_b | H | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x20 | param | U | `car_pack_save_record` | `car_unpack_save_record` | - |
| +0x24 | mute | M | `car_pack_save_record` | `car_unpack_save_record` | - |

### 2i. `S_CARINIT`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | weight | H | `car_load_model_level_tables`, `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults`, `vehicle_get_carinit_params` | `car_load_model_level_tables`, `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x4 | power | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x8 | gear_speed_factor | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xc | redline_rpm | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x10 | max_rpm | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x14 | idle_rpm | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x18 | power_at_idle_rpm | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x1c | power_at_redline_rpm | H | `car_set_model_level`, `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x20 | power_band_kw_max | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x24 | power_band_rpm_lo | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x28 | power_band_rpm_hi | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x2c | hit_points | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x30 | motor_time | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x34 | skid_factor | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x38 | shift_time | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x3c | motor_speed | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x40 | down_force_front | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x44 | down_force_rear | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x48 | gear1_on | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x4c | gear_count | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record` | `vehicle_apply_carinit_params` writes the clamped gear count back |
| +0x50 | gear_ratio | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x7c | gear_shift_up | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xa8 | gear_shift_down | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xd4 | unk_0d4 | U | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xd8 | windage | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xdc | front_down_speed | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xe0 | front_down | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xe4 | rear_down_speed | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xe8 | rear_down | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xec | steer_lock_standstill | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xf0 | steer_lock_top_speed | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xf4 | steer_split | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xf8 | turn_in_rate_standstill | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xfc | return_rate_standstill | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x100 | turn_in_rate_top_speed | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x104 | return_rate_top_speed | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x108 | axis_z_rotate | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x10c | center_mass | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x110 | axis_x_rotate | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x114 | road_cohesion | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x118 | petrol_tank | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x11c | fuel_consumption | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x120 | axles | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5c8 | unk_5c6 | U | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5d4 | wheel_force_base | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5d8 | pedal_ramp_max | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5dc | handbrake_force | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5e0 | handbrake_ramp_max | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5e4 | own_body_friction | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5e8 | own_friction | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5ec | own_impulse_factor | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5f0 | traction_cap_gear | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5f4 | brake_grip_cap | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5f5 | yaw_stability_brake | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5f6 | drive_state_two | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5f8 | strip_scroll_rate | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x5fc | has_roof | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x600 | exhaust_particle | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x604 | exhaust_speed_max | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x608 | exhaust_exit_speed_min | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x60c | exhaust_exit_speed_max | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x610 | unk_607 | U | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x620 | own_bump_ranges | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x624 | own_bump | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x638 | engine_damage_divisor | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x63c | engine_damage_threshold | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x640 | engine_damage_max | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x644 | engine_damage_resist | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x648 | engine_damage_floor | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x64c | smoke_damage_light | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x650 | smoke_damage_heavy | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x654 | smoke_speed_max | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x658 | smoke_particle_light | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x65c | smoke_particle_heavy | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x660 | gearbox_damage_divisor | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x664 | gearbox_damage_threshold | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x668 | gearbox_damage_max | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x66c | gearbox_damage_resist | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x670 | unk_664 | U | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x688 | unk_68c | U | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x6dc | file_6e0 | U | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0x6ec | file_6f0 | U | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0x6fc | lamp_damage_divisor | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x700 | lamp_damage_threshold | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x704 | lamp_health_init | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x708 | lamp_break_health | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x70c | lamp_damage_resist | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x710 | unk_714 | U | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x7a8 | skid_spin_speed_min | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x7ac | skid_spin_speed_range | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x7b0 | skid_volume_rate | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x7b4 | load_torque_min | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x7b8 | load_torque_max | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x7bc | load_rise_rate | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x7c0 | load_fall_rate | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x7c4 | engine_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0x7f4 | interior_engine_a_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0x844 | interior_engine_b_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0x894 | interior_engine_c_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0x8e4 | interior_sound_a_file | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x8f4 | interior_sound_b_file | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x904 | interior_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0x9a4 | interior_crash_files_a | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0x9e4 | interior_crash_files_b | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xa24 | exterior_engine_files_ab | M | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xa44 | interior_engine_a | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xae4 | interior_engine_a_mute | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xaec | interior_engine_b | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xb8c | interior_engine_b_mute | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xb94 | interior_engine_c | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xc34 | interior_sound_a_param | U | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xc3c | interior_sound_b_param | U | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xc50 | interior_crash_param | U | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xc60 | interior_crash_mute | M | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xc64 | exterior_engine_files_cf | M | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xca4 | exterior_engine_d_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xcf4 | exterior_engine_e_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xd44 | exterior_engine_f_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xd94 | exterior_sound_a_file | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xda4 | exterior_sound_b_file | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xdb4 | exterior_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xe54 | exterior_crash_files_a | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xe94 | exterior_crash_files_b | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xed4 | door_files | H | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0xef4 | params_ca3 | U | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xf04 | exterior_engine_d | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xfa4 | exterior_engine_d_mute | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xfac | exterior_engine_e | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x104c | exterior_engine_e_mute | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x1054 | exterior_engine_f | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x10f4 | exterior_sound_a_param | U | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x10fc | exterior_sound_b_param | U | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x1110 | exterior_crash_param | U | `car_unpack_save_record` | `car_pack_save_record` | - |
| +0x1120 | exterior_crash_mute | H | `car_unpack_save_record` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |

### 2j. `S_CARINIT_axles`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | spring_rate | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x28 | spring_length | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x50 | damping_compress | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x78 | damping_extend | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xa0 | tyre_id | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | with the mode flag set the unpack resolves the record's list position to the id |
| +0xc8 | own_grip_cap | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0xf0 | slip_limit | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x118 | own_slide_grip_factor | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x140 | own_spin_speed_range | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x168 | own_forward_grip_spin_drop | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x190 | own_forward_grip | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x1b8 | own_side_grip_spin_drop | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x1e0 | own_side_grip | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x208 | own_rolling_resistance | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x230 | burst_grip_cap | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x258 | burst_slip_limit | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x280 | burst_slide_grip_factor | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x2a8 | burst_spin_speed_range | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x2d0 | burst_forward_grip_spin_drop | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x2f8 | burst_forward_grip | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x320 | burst_side_grip_spin_drop | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x348 | burst_side_grip | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x370 | burst_rolling_resistance | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x398 | unk_5c | U | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x3c0 | driven | H | `car_unpack_save_record`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x3ca | steered | H | `car_unpack_save_record`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x3d4 | handbrake | H | `car_unpack_save_record`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x3e0 | force_cap_even | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x408 | force_cap_odd | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x430 | skid_slip_limit | H | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x458 | unk_6f | U | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x480 | unk_73 | U | `car_unpack_save_record`, `vehicle_apply_carinit_params`, `vehicle_init_parts_and_defaults` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |

### 2k. `S_engine_sound_set`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | pitch_low | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x14 | pitch_high | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x28 | rpm_low | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x3c | rpm_high | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x50 | fade_in_end | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x64 | fade_out_start | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x78 | volume_full | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |
| +0x8c | volume_zero | H | `car_unpack_save_record`, `vehicle_apply_carinit_params` | `car_pack_save_record`, `vehicle_apply_carinit_params` | - |

### 2l. `S_car_level`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | carinit | H | `car_load_model_level_tables`, `car_set_model_level` | `car_set_model_level` | one unpacked record per vehicles.bin level |
| +0x1124 | damage2_full_impulse | H | `car_load_model_level_tables` | `car_set_model_level` | - |
| +0x1128 | damage2_min_impulse | H | `car_load_model_level_tables` | `car_set_model_level` | - |
| +0x112c | damage2_max | H | `car_load_model_level_tables` | `car_set_model_level` | - |
| +0x1130 | damage2_resistance | H | `car_load_model_level_tables` | `car_set_model_level` | - |
| +0x1134 | damage2 | H | `car_load_model_level_tables` | `car_set_model_level` | - |
| +0x1138 | damage2_hit_latch | H | `car_load_model_level_tables` | `car_set_model_level` | - |

## 3. Method family

The records have no methods; the `C_car` methods that convert them are documented in
`structs/car.md` and listed here.

### 3a. Construction & destruction

None.

### 3b. Accessors

None.

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x0046e660 | `car_pack_save_record` | `WriteSaveStruct__5C_carFP6STCarsP9S_CARINITb` | 0x0013bc40 | CONFIRMED | unpacked to packed; called by `car_save_data_chunk` |
| 0x0046f6f0 | `car_unpack_save_record` | `ReadSaveStruct__5C_carFP6STCarsP9S_CARINITb` | 0x0013cbc0 | CONFIRMED | packed to unpacked; called by `car_load_data_chunk` |

### 3d. Free helpers

None.

## 4. PC vs PS2

The PS2 symbol table names both records: `STCars` is the packed one (PC name `S_CARINIT_packed`)
and `S_CARINIT` the unpacked one. The PS2 packed record is `0x124b` bytes against the PC's
`0x111d` (`structs/car.md`, `car_save_data_chunk`).

## 5. Related

- `def-files-docs/vehicles-bin.md` — the packed layout in the shipped file, with values.
- `structs/car.md` — `C_car`, its level vector and the damage pool 2.
- `structs/vehicle.md` — `C_Vehicle` and `S_WHEEL`, where the values are applied.

## 6. Open items

1. **The `unk_` and `file_` fields.** They are copied by both conversions; their consumers are not
   traced.
