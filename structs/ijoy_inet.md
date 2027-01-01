# `IJoy_base`, `INet_driver` — the `ijoy.dll` and `inet.dll` interfaces

**Created** 2026-12-01 15:23 +0100 · **Modified** 2026-12-27 20:18 +0100

The two single-factory DLLs of `Game.exe` (`basic/artifacts/dll.md` §3): `_CreateJoyBase@20` fills
`g_joy_base` with the input base object, and `_CreateINetBase@4` fills `C_net_session+0x10c` with
the network driver. Both are COM-style objects reached only through their virtual tables; neither DLL
has a PS2 counterpart, so every slot keeps a `slot_NN` name and the uses `Game.exe` makes of them are
described in the Notes.

| | |
|---|---|
| PC prefix | - |
| PC kind (`+0x10`) | - |
| PC vtable | `IJoy_base_vtbl` `0x1000d100` and `IJoy_device_vtbl` `0x1000d134` in `ijoy.dll`, `INet_driver_vtbl` `0x1000a218` and `INet_connection_vtbl` `0x1000a128` in `inet.dll`, `ILSIInputEffect_vtbl` `0x1000d278` in `ijoy.dll` |
| PC base class | - |
| PC instance size | - (allocated by the DLLs) |
| PC constructor | - (inside the DLLs) |
| PC translation unit | `ijoy.dll` `.text` `[0x10001000, 0x1000c042)`, `inet.dll` `.text` `[0x10001000, 0x10009bf5)`; no function of these classes is in `Game.exe` |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

## 1. Base field layout

### 1a. `IJoy_base` — the input base, `g_joy_base`

```c
typedef struct IJoy_base {                   // the object _CreateJoyBase@20 stores
    /* +0x00 */ IJoy_base_vtbl *vtable;      // [H] the table (§1c)
} IJoy_base;
```

### 1b. `INet_driver` — the network driver, `C_net_session+0x10c`

```c
typedef struct INet_driver {                 // the object _CreateINetBase@4 stores
    /* +0x00 */ INet_driver_vtbl *vtable;    // [H] the table (§1c)
} INet_driver;
```

### 1c. The vtables

One field per slot, `__stdcall` with `this` first when the slot body ends in `ret N`, `__thiscall`
when it ends in a plain `ret`. No slot has a developer name.

```c
typedef struct IJoy_base_vtbl {         // 12 slots, `ijoy.dll` table `0x1000d100`
    /* +0x00 */ IJoy_base_vt_slot_00 *slot_00;   // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x04 */ IJoy_base_vt_slot_01 *slot_01;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x08 */ IJoy_base_vt_slot_02 *slot_02;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x0c */ IJoy_base_vt_slot_03 *slot_03;   // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x10 */ IJoy_base_vt_slot_04 *slot_04;   // [U] 2 stack arguments after this (`ret 0xc`)
    /* +0x14 */ IJoy_base_vt_slot_05 *slot_05;   // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x18 */ IJoy_base_vt_slot_06 *slot_06;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x1c */ IJoy_base_vt_slot_07 *slot_07;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x20 */ IJoy_base_vt_slot_08 *slot_08;   // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x24 */ IJoy_base_vt_slot_09 *slot_09;   // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x28 */ IJoy_base_vt_slot_10 *slot_10;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x2c */ IJoy_base_vt_slot_11 *slot_11;   // [U] 2 stack arguments after this (`ret 0xc`)
} IJoy_base_vtbl;
```

```c
typedef struct INet_driver_vtbl {       // 21 slots, `inet.dll` table `0x1000a218`
    /* +0x00 */ INet_driver_vt_slot_00 *slot_00;   // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x04 */ INet_driver_vt_slot_01 *slot_01;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x08 */ INet_driver_vt_slot_02 *slot_02;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x0c */ INet_driver_vt_slot_03 *slot_03;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x10 */ INet_driver_vt_slot_04 *slot_04;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x14 */ INet_driver_vt_slot_05 *slot_05;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x18 */ INet_driver_vt_slot_06 *slot_06;   // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x1c */ INet_driver_vt_slot_07 *slot_07;   // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x20 */ INet_driver_vt_slot_08 *slot_08;   // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x24 */ INet_driver_vt_slot_09 *slot_09;   // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x28 */ INet_driver_vt_slot_10 *slot_10;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x2c */ INet_driver_vt_slot_11 *slot_11;   // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x30 */ INet_driver_vt_slot_12 *slot_12;   // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x34 */ INet_driver_vt_slot_13 *slot_13;   // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x38 */ INet_driver_vt_slot_14 *slot_14;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x3c */ INet_driver_vt_slot_15 *slot_15;   // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x40 */ INet_driver_vt_slot_16 *slot_16;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x44 */ INet_driver_vt_slot_17 *slot_17;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x48 */ INet_driver_vt_slot_18 *slot_18;   // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x4c */ INet_driver_vt_slot_19 *slot_19;   // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x50 */ INet_driver_vt_slot_20 *slot_20;   // [U] 3 stack arguments after this (`ret 0x10`)
} INet_driver_vtbl;
```

### 1d. `IJoy_device` — one input device

```c
typedef struct IJoy_device {                 // one element of the device list input_init_devices receives
    /* +0x00 */ IJoy_device_vtbl *vtable;    // [H] the device's table (below)
} IJoy_device;
```

`input_init_devices` receives the devices as an array with its count and stores each one into a
`S_input_joy_state` (`structs/input.md`), calling its `+0x04` slot first. The table is `0x1000d134`, the
only `ijoy.dll` table long enough for the device slots `+0x58`, `+0x68` and `+0x88` that the
force-feedback code calls (`basic/artifacts/dll.md` §3); its slot 1 has a plain `ret`, as the
no-argument `+0x04` call expects.

```c
typedef struct IJoy_device_vtbl {           // 35 slots, `ijoy.dll` table `0x1000d134`
    /* +0x00 */ IJoy_device_vt_slot_00 *slot_00; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x04 */ IJoy_device_vt_slot_01 *slot_01; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x08 */ IJoy_device_vt_slot_02 *slot_02; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x0c */ IJoy_device_vt_slot_03 *slot_03; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x10 */ IJoy_device_vt_slot_04 *slot_04; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x14 */ IJoy_device_vt_slot_05 *slot_05; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x18 */ IJoy_device_vt_slot_06 *slot_06; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x1c */ IJoy_device_vt_slot_07 *slot_07; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x20 */ IJoy_device_vt_slot_08 *slot_08; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x24 */ IJoy_device_vt_slot_09 *slot_09; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x28 */ IJoy_device_vt_slot_10 *slot_10; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x2c */ IJoy_device_vt_slot_11 *slot_11; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x30 */ IJoy_device_vt_slot_12 *slot_12; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x34 */ IJoy_device_vt_slot_13 *slot_13; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x38 */ IJoy_device_vt_slot_14 *slot_14; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x3c */ IJoy_device_vt_slot_15 *slot_15; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x40 */ IJoy_device_vt_slot_16 *slot_16; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x44 */ IJoy_device_vt_slot_17 *slot_17; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x48 */ IJoy_device_vt_slot_18 *slot_18; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x4c */ IJoy_device_vt_slot_19 *slot_19; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x50 */ IJoy_device_vt_slot_20 *slot_20; // [H] __thiscall (S_joy_block *): copies the state at +0x130
    /* +0x54 */ IJoy_device_vt_slot_21 *slot_21; // [M] __thiscall (S_joy_block *), reads the state at +0x130
    /* +0x58 */ IJoy_device_vt_slot_22 *poll; // [H] __thiscall (uint flags); every caller passes 1
    /* +0x5c */ IJoy_device_vt_slot_23 *slot_23; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x60 */ IJoy_device_vt_slot_24 *slot_24; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x64 */ IJoy_device_vt_slot_25 *slot_25; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x68 */ IJoy_device_vt_slot_26 *slot_26; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x6c */ IJoy_device_vt_slot_27 *slot_27; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x70 */ IJoy_device_vt_slot_28 *slot_28; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x74 */ IJoy_device_vt_slot_29 *slot_29; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x78 */ IJoy_device_vt_slot_30 *slot_30; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x7c */ IJoy_device_vt_slot_31 *slot_31; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x80 */ IJoy_device_vt_slot_32 *slot_32; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x84 */ IJoy_device_vt_slot_33 *slot_33; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x88 */ IJoy_device_vt_slot_34 *slot_34; // [U] 0 stack arguments after this (`ret 0x4`)
} IJoy_device_vtbl;
```

### 1e. `INet_connection` — the network connection, `S_net_session.connection`

`net_session_create_connection` passes `&S_net_session.connection` to `INet_driver` slot 20
(`+0x50`), which allocates the object and runs the `inet.dll` constructor at `0x10001000`; that
constructor stores the table `0x1000a128`. The next table a constructor stores starts at
`0x1000a1a0`, which bounds this one at 30 slots; `Game.exe` calls up to `+0x6c`.

```c
typedef struct INet_connection {             // the object INet_driver slot 20 builds
    /* +0x00 */ INet_connection_vtbl *vtable; // [H] the table (below)
} INet_connection;
```

```c
typedef struct INet_connection_vtbl {    // 30 slots, `inet.dll` table `0x1000a128`
    /* +0x00 */ INet_connection_vt_slot_00 *slot_00; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x04 */ INet_connection_vt_slot_01 *slot_01; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x08 */ INet_connection_vt_slot_02 *slot_02; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x0c */ INet_connection_vt_slot_03 *slot_03; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x10 */ INet_connection_vt_slot_04 *slot_04; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x14 */ INet_connection_vt_slot_05 *slot_05; // [U] 4 stack arguments after this (`ret 0x14`)
    /* +0x18 */ INet_connection_vt_slot_06 *slot_06; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x1c */ INet_connection_vt_slot_07 *slot_07; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x20 */ INet_connection_vt_slot_08 *slot_08; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x24 */ INet_connection_vt_slot_09 *slot_09; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x28 */ INet_connection_vt_slot_10 *slot_10; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x2c */ INet_connection_vt_slot_11 *slot_11; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x30 */ INet_connection_vt_slot_12 *slot_12; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x34 */ INet_connection_vt_slot_13 *slot_13; // [U] 4 stack arguments after this (`ret 0x14`)
    /* +0x38 */ INet_connection_vt_slot_14 *slot_14; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x3c */ INet_connection_vt_slot_15 *slot_15; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x40 */ INet_connection_vt_slot_16 *slot_16; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x44 */ INet_connection_vt_slot_17 *slot_17; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x48 */ INet_connection_vt_slot_18 *slot_18; // [U] 2 stack arguments after this (`ret 0xc`)
    /* +0x4c */ INet_connection_vt_slot_19 *slot_19; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x50 */ INet_connection_vt_slot_20 *slot_20; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x54 */ INet_connection_vt_slot_21 *slot_21; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x58 */ INet_connection_vt_slot_22 *slot_22; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x5c */ INet_connection_vt_slot_23 *slot_23; // [U] 6 stack arguments after this (`ret 0x1c`)
    /* +0x60 */ INet_connection_vt_slot_24 *slot_24; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x64 */ INet_connection_vt_slot_25 *slot_25; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x68 */ INet_connection_vt_slot_26 *slot_26; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x6c */ INet_connection_vt_slot_27 *slot_27; // [U] 3 stack arguments after this (`ret 0x10`)
    /* +0x70 */ INet_connection_vt_slot_28 *slot_28; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x74 */ INet_connection_vt_slot_29 *slot_29; // [U] 0 stack arguments after this (`ret 0x4`)
} INet_connection_vtbl;
```

### 1f. `ILSIInputEffect` — a force-feedback effect, `S_ff_effect.device_effect`

`force_feedback_manager_create_effect` passes `&device_effect` to `IJoy_device` slot 34
(`+0x88`), which builds the object with the `ijoy.dll` constructor at `0x100044e0`; that
constructor stores the table `0x1000d278`. Slots 0..23 have their own bodies; every word after slot
23 points to one shared stub (`0x10006bfc`), so the table has 24 slots; `Game.exe` calls up to
`+0x58`.

```c
typedef struct ILSIInputEffect {             // the object IJoy_device slot 34 builds
    /* +0x00 */ ILSIInputEffect_vtbl *vtable; // [H] the table (below)
} ILSIInputEffect;
```

```c
typedef struct ILSIInputEffect_vtbl {    // 24 slots, `ijoy.dll` table `0x1000d278`
    /* +0x00 */ ILSIInputEffect_vt_slot_00 *slot_00; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x04 */ ILSIInputEffect_vt_slot_01 *slot_01; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x08 */ ILSIInputEffect_vt_slot_02 *slot_02; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x0c */ ILSIInputEffect_vt_slot_03 *slot_03; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x10 */ ILSIInputEffect_vt_slot_04 *slot_04; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x14 */ ILSIInputEffect_vt_slot_05 *slot_05; // [U] 5 stack arguments after this (`ret 0x18`)
    /* +0x18 */ ILSIInputEffect_vt_slot_06 *slot_06; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x1c */ ILSIInputEffect_vt_slot_07 *slot_07; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x20 */ ILSIInputEffect_vt_slot_08 *slot_08; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x24 */ ILSIInputEffect_vt_slot_09 *slot_09; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x28 */ ILSIInputEffect_vt_slot_10 *slot_10; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x2c */ ILSIInputEffect_vt_slot_11 *slot_11; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x30 */ ILSIInputEffect_vt_slot_12 *slot_12; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x34 */ ILSIInputEffect_vt_slot_13 *slot_13; // [U] 4 stack arguments after this (`ret 0x14`)
    /* +0x38 */ ILSIInputEffect_vt_slot_14 *slot_14; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x3c */ ILSIInputEffect_vt_slot_15 *slot_15; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x40 */ ILSIInputEffect_vt_slot_16 *slot_16; // [U] 2 stack arguments after this (`ret 0xc`)
    /* +0x44 */ ILSIInputEffect_vt_slot_17 *slot_17; // [U] 4 stack arguments after this (`ret 0x14`)
    /* +0x48 */ ILSIInputEffect_vt_slot_18 *slot_18; // [U] 2 stack arguments after this (`ret 0xc`)
    /* +0x4c */ ILSIInputEffect_vt_slot_19 *slot_19; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x50 */ ILSIInputEffect_vt_slot_20 *slot_20; // [U] 1 stack argument after this (`ret 0x8`)
    /* +0x54 */ ILSIInputEffect_vt_slot_21 *slot_21; // [U] __thiscall, no stack argument (`ret 0x0`)
    /* +0x58 */ ILSIInputEffect_vt_slot_22 *slot_22; // [U] 0 stack arguments after this (`ret 0x4`)
    /* +0x5c */ ILSIInputEffect_vt_slot_23 *slot_23; // [U] 0 stack arguments after this (`ret 0x4`)
} ILSIInputEffect_vtbl;
```

## 2. Field evidence

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the object `_CreateJoyBase@20` builds | `joy_devices_init` | slot `+0x18` returns the device count, `+0x2c` enumerates the devices, `+0x08` releases the base (`basic/artifacts/dll.md` §3) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the object `_CreateINetBase@4` builds | the `net_session_*` provider and session code | slots `+0x14` / `+0x18` / `+0x1c` enumerate providers, `+0x20` / `+0x24` sessions (`structs/net_session.md`) |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | slot_00 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x4` |
| +0x04 | slot_01 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x0` |
| +0x08 | slot_02 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x0` |
| +0x0c | slot_03 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x8` |
| +0x10 | slot_04 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0xc` |
| +0x14 | slot_05 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x8` |
| +0x18 | slot_06 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x0` |
| +0x1c | slot_07 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x0` |
| +0x20 | slot_08 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x8` |
| +0x24 | slot_09 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x8` |
| +0x28 | slot_10 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0x0` |
| +0x2c | slot_11 | U | the table at `0x1000d100` | not attributed per slot | PC `ret 0xc` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | slot_00 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x4` |
| +0x04 | slot_01 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x08 | slot_02 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x0c | slot_03 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x10 | slot_04 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x14 | slot_05 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x18 | slot_06 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x8` |
| +0x1c | slot_07 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x4` |
| +0x20 | slot_08 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x4` |
| +0x24 | slot_09 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x8` |
| +0x28 | slot_10 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x2c | slot_11 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x8` |
| +0x30 | slot_12 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x4` |
| +0x34 | slot_13 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x4` |
| +0x38 | slot_14 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x3c | slot_15 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x4` |
| +0x40 | slot_16 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x44 | slot_17 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x48 | slot_18 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x4` |
| +0x4c | slot_19 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x0` |
| +0x50 | slot_20 | U | the table at `0x1000a218` | not attributed per slot | PC `ret 0x10` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the device object `ijoy.dll` builds | `input_init_devices`, `joy_devices_init`, the force-feedback code, `engine_game_loop`, `force_feedback_manager_create_effect`, `force_feedback_manager_game_init`, `gui_menu_execute_modal`, `joy_devices_done`, `race_game_loop`, `race_game_loop_net`, `input_release_all`, `input_capture_binding`, `input_poll_joysticks`, `input_update` | slots `+0x58` (poll), `+0x68` (capabilities), `+0x88` (create effect) per `basic/artifacts/dll.md` §3 |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | slot_00 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x04 | slot_01 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x0`; `input_init_devices` calls it with no argument when it stores the device |
| +0x08 | slot_02 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x0` |
| +0x0c | slot_03 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x10 | slot_04 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x8` |
| +0x14 | slot_05 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x18 | slot_06 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x8` |
| +0x1c | slot_07 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x20 | slot_08 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x8` |
| +0x24 | slot_09 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x28 | slot_10 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x8` |
| +0x2c | slot_11 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x30 | slot_12 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x8` |
| +0x34 | slot_13 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x38 | slot_14 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x3c | slot_15 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x40 | slot_16 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x44 | slot_17 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x48 | slot_18 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x8` |
| +0x4c | slot_19 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x8` |
| +0x50 | slot_20 | H | the table at `0x1000d134` | `input_update`, `input_poll_joysticks`, `input_capture_binding` | `this` in ECX, one stack argument (`ret 0x4`): `rep movsd` of `0x11` dwords from device `+0x130` into it |
| +0x54 | slot_21 | M | the table at `0x1000d134` | `input_update` | `this` in ECX, one stack argument (`ret 0x4`): `input_update` passes the `prev` state |
| +0x58 | poll | H | the table at `0x1000d134` | `input_update`, `input_poll_joysticks`, `input_capture_binding`, `engine_game_loop`, `race_game_loop`, `race_game_loop_net`, `gui_menu_execute_modal` | `this` in ECX, one stack argument (`ret 0x4`), of which only bit 0 is seen; the DLL body `0x10002c90` polls the DirectInput device and reads its state |
| +0x5c | slot_23 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x60 | slot_24 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x8` |
| +0x64 | slot_25 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x68 | slot_26 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x6c | slot_27 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x70 | slot_28 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x0` |
| +0x74 | slot_29 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x78 | slot_30 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x0` |
| +0x7c | slot_31 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x80 | slot_32 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x84 | slot_33 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |
| +0x88 | slot_34 | U | the table at `0x1000d134` | not attributed per slot | PC `ret 0x4` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the `inet.dll` constructor at `0x10001000` | `net_session_create_as_host`, `net_session_join`, `net_session_leave`, `net_session_list_available`, `net_session_peer_flush_send_buffer`, `net_session_receive_messages`, `net_session_return_to_lobby`, `net_session_send_event_msg_direct`, `net_session_send_queued_messages`, `net_session_set_name`, `net_session_set_password`, `net_session_start` | §1e |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | slot_00 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x04 | slot_01 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x08 | slot_02 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x0c | slot_03 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x10 | slot_04 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x14 | slot_05 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x14` |
| +0x18 | slot_06 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x1c | slot_07 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x8` |
| +0x20 | slot_08 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x24 | slot_09 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x28 | slot_10 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x2c | slot_11 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x30 | slot_12 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x34 | slot_13 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x14` |
| +0x38 | slot_14 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x8` |
| +0x3c | slot_15 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x40 | slot_16 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x44 | slot_17 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x48 | slot_18 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0xc` |
| +0x4c | slot_19 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x50 | slot_20 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x54 | slot_21 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x58 | slot_22 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x5c | slot_23 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x1c` |
| +0x60 | slot_24 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x64 | slot_25 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x8` |
| +0x68 | slot_26 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |
| +0x6c | slot_27 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x10` |
| +0x70 | slot_28 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x0` |
| +0x74 | slot_29 | U | the table at `0x1000a128` | not attributed per slot | PC `ret 0x4` |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | vtable | H | the `ijoy.dll` constructor at `0x100044e0` | `force_feedback_effect_condition_upload_params`, `force_feedback_effect_constant_upload_params`, `force_feedback_effect_create_on_device`, `force_feedback_effect_is_playing`, `force_feedback_effect_periodic_upload_params`, `force_feedback_effect_ramp_upload_params`, `force_feedback_effect_upload_common_params`, `force_feedback_manager_create_effect`, `force_feedback_manager_set_direction`, `force_feedback_manager_set_duration`, `force_feedback_manager_set_gain`, `force_feedback_manager_game_done`, `force_feedback_manager_release_effect`, `force_feedback_manager_stop_effect`, `force_feedback_manager_play_effect` | §1f |

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | slot_00 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x4` |
| +0x04 | slot_01 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x0` |
| +0x08 | slot_02 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x0` |
| +0x0c | slot_03 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x8` |
| +0x10 | slot_04 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x4` |
| +0x14 | slot_05 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x18` |
| +0x18 | slot_06 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x8` |
| +0x1c | slot_07 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x8` |
| +0x20 | slot_08 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x0` |
| +0x24 | slot_09 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x8` |
| +0x28 | slot_10 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x0` |
| +0x2c | slot_11 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x8` |
| +0x30 | slot_12 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x0` |
| +0x34 | slot_13 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x14` |
| +0x38 | slot_14 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x0` |
| +0x3c | slot_15 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x8` |
| +0x40 | slot_16 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0xc` |
| +0x44 | slot_17 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x14` |
| +0x48 | slot_18 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0xc` |
| +0x4c | slot_19 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x0` |
| +0x50 | slot_20 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x8` |
| +0x54 | slot_21 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x0` |
| +0x58 | slot_22 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x4` |
| +0x5c | slot_23 | U | the table at `0x1000d278` | not attributed per slot | PC `ret 0x4` |

## 3. Method family

Coverage: these are PC-only classes; their bodies are inside the two DLLs.

### 3a. Construction & destruction

The objects are built inside the DLLs by their factory exports.

### 3b. Accessors

`Game.exe` holds no accessor of these classes.

### 3c. Behaviour

`Game.exe` reaches the behaviour only through the virtual tables of §1c.

### 3d. Free helpers

The factories `_CreateJoyBase@20` and `_CreateINetBase@4` are the DLLs' only exports.

## 4. PC vs PS2

The PS2 build has neither DLL and no counterpart of these interfaces.

## 5. Related

- `basic/artifacts/dll.md` §3 — the `ijoy.dll` import and the device and effect slots.
- `structs/input.md`, `structs/force_feedback.md` — the input users.
- `structs/net_session.md` — the owner of the network driver.

## 6. Open items

1. **Every slot is `slot_NN`.** Names need the DLL bodies read slot by slot; the uses listed in §2 say
   what four of the input slots and five of the network slots do.
