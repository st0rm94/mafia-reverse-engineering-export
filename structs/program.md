# `C_program` — the per-entity mission-script VM

**Created** 2026-08-02 19:48 +0200 · **Modified** 2027-01-01 12:16 +0100

`C_program` is **the script virtual machine every scripted actor carries**. It compiles a script's
source text, which `program_load_source_code` reads from a `C_chunk` (the files are listed in §5g),
decodes it into instructions, executes one command per call, holds the
actor / float / frame register files, and serialises the whole thing into the savegame. It is the
class the project's script-mapping work reads.

```
  C_entity  +0xa9c            (also C_detector +0x70)
      |  DERIVES FROM  (polymorphic base sub-object - §6a)
      v
  C_program                source text + instruction stream + three register files
      |  executes
      v
  one script command per program_process_command() call        §7
```

| | |
|---|---|
| PC prefix | `program_` |
| PC kind (`+0x10`) | - |
| PC vtable | `g_program_vt` @ `0x0063eab0` standalone; `0x0063b45c` as the base of `C_entity`; `0x0063c0a4` in `C_detector` (§6) |
| PC base class | -: itself a polymorphic base of `C_entity`, and embedded in `C_detector` |
| PC instance size | `0x68`, embedded at `C_entity+0xa9c` and `C_detector+0x70` |
| PC constructor | `program_ctor` @ `0x005af2f0` |
| PC translation unit | `[0x005af290, 0x005c9720)`, guard to guard: two emission blocks and the inline tail (§4) |
| PS2 class | `C_program`, 42 methods, 36 mapped |

**Confidence tags:** **[H]** body-read + writer + reader · **[M]** inferred · **[U]** not observed.

> ## 🔑 THE ADJUSTOR-THUNK QUARTET THAT IDENTIFIES THE CLASS
> Four eleven-byte functions at `0x0043b030/b040/b050/b060` all begin `81 e9 9c 0a 00 00`
> (**`sub ecx, 0xa9c`**) and tail-jump. Each carries exactly ONE dataref, into consecutive
> slots of the vtable at `.rdata 0x0063b45c`.
>
> That is the standard C++ ABI construct for a virtual call arriving through a **secondary
> base**: the caller holds a `C_program *` (which is `C_entity * + 0xa9c`), and the C_entity
> override it must reach was compiled expecting the `C_entity` `this`. The thunk fixes the
> pointer and jumps.
>
> ⇒ **`C_program` is a polymorphic BASE of `C_entity`, embedded at `+0xa9c`.**

## 1. Base field layout

Every offset below comes from a body read on both builds. The vectors store begin / end / capacity, so no array has a set
count: the three register files are sized by `dim_flt` / `dim_frm` / `dim_act` (§5).

```c
typedef struct C_program {                 // embedded at C_entity+0xa9c, C_detector+0x70
    /* +0x00 */ void   **vtable;           // [H] g_program_vt standalone / 0x0063b45c as a base
    /* +0x04 */ char    *program_name;     // [M] the program's name: the first source string, only saved and reloaded (§2)
    /* +0x08 */ char    *source_text;      // [H] the text SetSourceCode writes and Init compiles (§2)
    /* +0x0c */ char     instr_alloc;      // [H] allocator byte; its address is the vector's receiver
    /* +0x10 */ S_instruction *instr_begin;// [H] instruction vector, stride 8 (§1a)
    /* +0x14 */ S_instruction *instr_end;  // [H] the same: end
    /* +0x18 */ S_instruction *instr_cap;  // [H] the same: capacity
    /* +0x1c */ int32_t  pc;               // [H] program counter = an index into the vector
    /* +0x20 */ int32_t  prev_pc;          // [H] write-only: NextCommand saves the pc here; Init writes -1
    /* +0x24 */ int32_t  instr_elapsed_ms; // [H] ms accumulated on the current instruction (§5)
    /* +0x28 */ int32_t  susp_elapsed_ms;  // [H] SetEvent snapshots +0x24 here at suspend
    /* +0x2c */ int32_t  susp_game_time_ms;// [H] SetEvent snapshots the game clock here at suspend (§5)
    /* +0x30 */ char     retstack_alloc;   // [H] allocator byte; its address is the stack's receiver
    /* +0x34 */ uint16_t *retstack_begin;  // [H] the return stack: 2-byte packed frames (§5)
    /* +0x38 */ uint16_t *retstack_end;    // [H] the same: end
    /* +0x3c */ uint16_t *retstack_cap;    // [H] the same: capacity
    /* +0x40 */ S_program_context *ctx_head;// [H] saved-context list, the newest frame first (§1k, §5a)
    /* +0x44 */ C_actor *act_state_owner;  // [H] the script's own actor (§2)
    /* +0x48 */ float   *float_regs;       // [H] the script `flt[]` file
    /* +0x4c */ int32_t  float_reg_count;  // [H] entries in flt[]
    /* +0x50 */ I3D_frame **frame_regs;    // [H] the script `frm[]` file; typed by PS2 SetFrameReg
    /* +0x54 */ int32_t  frame_reg_count;  // [H] entries in frm[]
    /* +0x58 */ C_actor **actor_regs;      // [H] the script `act[]` file; typed by PS2 SetActorReg
    /* +0x5c */ int32_t  actor_reg_count;  // [H] entries in act[]
    /* +0x60 */ float    ai_priority;      // [H] `setaipriority xx` stores (100 - xx) * 0.01 (§2)
    /* +0x64 */ char     running;          // [H] keep executing instructions in the same frame (§5a)
    /* +0x65 */ char     stop_on_return;   // [H] when set, RETURN clears both it and `running` (§2)
    /* +0x66 */ char     in_compact_block; // [H] LeaveCompactBlock's gate
    /* +0x67 */ E_compact_dir compact_dir; // [H] the keyword of the open { } block: the way out of it (§2q)
} C_program;
```

### 1a. `S_instruction` — one compiled script command

```c
typedef struct S_instruction {             // 8 bytes; one element of the instruction vector
    /* +0x00 */ E_script_opcode opcode;    // [H] the command number, §2k; 0 = a label
    /* +0x04 */ void    *payload;          // [H] the decoded arguments, laid out per opcode; a label's name string
} S_instruction;
```

`program_compile` builds one on its stack per source line: vtable slot 6 (`decode_instruction`, §6a)
returns the opcode, slot 5 (`decode_params`) allocates and fills the payload, and the pair is appended
to the vector. `program_decode_let` and `program_decode_if` fill the two arithmetic payloads, LET's
`S_let_payload` (§1c) and IF's `S_if_payload` (§1d), built from `S_script_operand` (§1b).
`program_done` frees every payload of the program's own instructions, also when a `call` has put them
aside (§5a).

### 1b. `S_script_operand` — one arithmetic operand

```c
typedef struct S_script_operand {          // 8 bytes; inside the LET and IF payloads
    /* +0x00 */ int32_t reg;               // [H] a flt[] register index; -1 = use value
    /* +0x04 */ float   value;             // [H] the literal; not written for a register operand
} S_script_operand;
```

`program_decode_operand_float` fills the record from one operand's text: `flt[N]` writes `reg` only,
anything else writes -1 and the literal. `N` is not checked. The two readers differ for a negative
index other than -1: `IF` takes every negative `reg` as "use the value", `LET` tests only for -1.

### 1c. `S_let_payload` — the LET payload

```c
typedef struct S_let_payload {             // 0x18 bytes; operator_new in program_decode_params
    /* +0x00 */ int32_t          dest_reg; // [H] the flt[] register assigned
    /* +0x04 */ S_script_operand a;        // [H] the left operand
    /* +0x0c */ S_script_operand b;        // [H] the right operand; reg -1 when there is no operator
    /* +0x14 */ E_let_op         op;       // [H] the operator, §2n
} S_let_payload;
```

Without an operator (`LET_OP_ASSIGN`) only `b.reg` is written; `b.value` keeps what the new block
held, and nothing uses it.

### 1d. `S_if_payload` — the IF payload

```c
typedef struct S_if_payload {              // 0x34 bytes; operator_new in program_decode_params
    /* +0x00 */ S_script_operand a;        // [H] the left operand
    /* +0x08 */ S_script_operand b;        // [H] the right operand
    /* +0x10 */ E_if_compare     compare;  // [H] the comparison, §2o
    /* +0x14 */ char             true_label[16];  // [H] the label taken when the comparison holds
    /* +0x24 */ char             false_label[16]; // [H] the label taken otherwise
} S_if_payload;
```

`program_decode_params` copies the two label strings after `program_decode_if` succeeds; each is at
most 15 characters (§5).

### 1e. `S_script_keyword` — one record of the command keyword table

```c
typedef struct S_script_keyword {          // 0x24 bytes; one record of a decoder's stack keyword table
    /* +0x00 */ char    name[30];          // [H] the command name with one space behind it, zeros up to byte 0x1d
    /* +0x1e */ uint8_t unk_1e[2];         // [U] never written, not read
    /* +0x20 */ E_script_opcode opcode;    // [H] the opcode the name maps to, §2k
} S_script_keyword;
```

`program_decode_instruction` builds `S_script_keyword keyword_table[391]` on its stack (opcodes `0` to
`0x186`), `entity_script_decode_instruction` builds `keyword_table[121]` (opcodes `0x1000` to `0x103f`,
most names twice, `structs/entity.md` §5). Each scans its table from the first record and returns the
matching record's `opcode`. The longest name has 27 characters with its space.

**The match.** The number of characters compared is the shorter one of the name (its space counted) and
the source line; `crt_strnicmp` compares them, upper and lower case being equal. A line shorter than the
name is skipped, except that a line that does not end with a space may lack the name's space. So `GOTO 101`
and a bare `GOTO` match, `GOTO101` does not, and neither does a name with a tab behind it; no shipped
script has such a line. At most one of the 391 names matches a line, so their order has no effect.

**The out value is a length, not the opcode.** Both functions write the number of characters compared
through their last parameter, for every record that passes the length test and before the comparison;
`program_compile` adds it to the line to find the arguments, and only after a match. The opcode is the
return value, `SCRIPT_NO_MATCH` (§2k) for an unknown command. An empty line matches no record and leaves the
out value unwritten.

### 1f. `S_program_play_sound_payload` — the arguments of script command `PLAYSOUND`

`program_decode_params` allocates it, 0x54 bytes, into the instruction's `payload`;
`program_process_command` runs the command from it.

```c
typedef struct S_program_play_sound_payload { // 0x54 bytes
    /* +0x00 */ char name[64];                  // [M] name, 64 bytes
    /* +0x40 */ int32_t frame_reg;              // [M] frame register index
    /* +0x44 */ float radius;                   // [M] sound radius
    /* +0x48 */ float volume;                   // [M] sound volume
    /* +0x4c */ int32_t handle_float_reg;       // [M] float register that takes the sound handle
    /* +0x50 */ float fade_rate;                // [M] fade rate
} S_program_play_sound_payload;
```

### 1g. `S_program_block_payload` — the arguments of script command `{`

`program_decode_params` allocates it, 0x4 bytes, into the instruction's `payload`; `program_process_command`
runs the command from it.

```c
typedef struct S_program_block_payload { // 0x4 bytes
    /* +0x00 */ E_compact_dir_32 compact_dir;   // [M] the keyword behind `{`, §2q
} S_program_block_payload;
```

### 1h. `S_program_enemy_change_anim_payload` — the arguments of script command `ENEMY_CHANGEANIM`

`program_decode_params` allocates it, 0x80 bytes, into the instruction's `payload`;
`program_process_command` runs the command from it.

```c
typedef struct S_program_enemy_change_anim_payload { // 0x80 bytes
    /* +0x00 */ char old_name[64];              // [M] the animation to replace
    /* +0x40 */ char new_name[64];              // [M] the animation to play instead
} S_program_enemy_change_anim_payload;
```

### 1i. `S_program_human_change_anim_payload` — the arguments of script command `HUMAN_CHANGEANIM`

`program_decode_params` allocates it, 0x84 bytes, into the instruction's `payload`;
`program_process_command` runs the command from it.

```c
typedef struct S_program_human_change_anim_payload { // 0x84 bytes
    /* +0x00 */ int32_t actor_reg;              // [M] actor register index
    /* +0x04 */ char old_name[64];              // [M] the animation to replace
    /* +0x44 */ char new_name[64];              // [M] the animation to play instead
} S_program_human_change_anim_payload;
```

### 1j. `S_program_play_anim_payload` — the arguments of script command `PERSON_PLAYANIM`

`program_decode_params` allocates it, 0x50 bytes, into the instruction's `payload`;
`program_process_command` runs the command from it.

```c
typedef struct S_program_play_anim_payload { // 0x50 bytes
    /* +0x00 */ char name[64];                  // [M] name, 64 bytes
    /* +0x40 */ int32_t length_float_reg;       // [M] float register that takes the clip length, -1 = none
    /* +0x44 */ bool simple;                    // [M] the simple flag
    /* +0x48 */ int32_t actor_reg;              // [M] actor register index
    /* +0x4c */ bool arg_4c;                    // [U] 1 from the decoder, meaning unknown
} S_program_play_anim_payload;
```

### 1k. `S_program_context` — one saved context of a script `call`

```c
typedef struct S_program_context {         // 0x18 bytes; operator_new in program_process_command
    /* +0x00 */ char     instr_alloc;      // [H] allocator byte; its address is the vector's receiver
    /* +0x04 */ S_instruction *instr_begin;// [H] the saved instruction vector: begin
    /* +0x08 */ S_instruction *instr_end;  // [H] the same: end
    /* +0x0c */ S_instruction *instr_cap;  // [H] the same: capacity
    /* +0x10 */ int32_t  saved_pc;         // [H] the pc to go on with behind the call
    /* +0x14 */ S_program_context *next;   // [H] the context saved before this one; NULL in the outermost
} S_program_context;
```

The saved instructions are `{opcode, payload}` copies that share their payloads with the program
they came from. The outermost frame, the last one of the list, holds the program's own
instructions; `program_done` frees the payloads of that frame only, the others belong to other
actors.

### 1l. `S_program_event_payload` — the arguments of script command `EVENT`

`program_decode_params` allocates it, 0x8 bytes, into the instruction's `payload`. The `event` line is
a marker: nothing executes it, the two event searches of §5 read it.

```c
typedef struct S_program_event_payload {   // 0x8 bytes
    /* +0x00 */ E_script_event_id event_id;    // [H] the id the marker answers to, §2r
    /* +0x04 */ int32_t  action_code;          // [H] the second argument of the line, 0 without one
} S_program_event_payload;
```

`action_code` matters for `use_AB` only: `entity_game_init` and `entity_add_using_object` store it as
the action code of the actor's usable-object record.

The records of §1m to §1aj are allocated and filled by `program_decode_params` like the ones above; §5h says which
command has which. A register field holds an index into `flt[]`, `frm[]` or `act[]` (§5).

### 1m. `S_program_goto_payload` — the arguments of `GOTO` and `GOSUB`

0x18 bytes. A text that starts with `flt[` leaves `label` empty: the jump then takes the number in the register
as its label (§5).

```c
typedef struct S_program_goto_payload {
    /* +0x00 */ int32_t label_reg;           // [H] the flt[] register that holds the label number, used when label is empty
    /* +0x04 */ float literal;               // [U] the literal slot of program_decode_operand_float; never written, not read
    /* +0x08 */ char label[16];              // [H] the label; "" = take the number from label_reg
} S_program_goto_payload;
```

### 1n. `S_program_find_frame_payload` — the arguments of `FINDFRAME`, `FINDACTOR` and `RECADDACTOR`

0x44 bytes.

```c
typedef struct S_program_find_frame_payload {
    /* +0x00 */ int32_t reg;                 // [H] the frm[] or act[] register that takes the result
    /* +0x04 */ char name[64];               // [H] the name to find; "" without a second argument
} S_program_find_frame_payload;
```

### 1o. `S_program_if_flt_in_range_payload` — the arguments of `IFFLTINRANGE`

0x1c bytes.

```c
typedef struct S_program_if_flt_in_range_payload {
    /* +0x00 */ float low;                   // [H] the low bound, inclusive
    /* +0x04 */ float high;                  // [H] the high bound, inclusive
    /* +0x08 */ int32_t value_reg;           // [H] the flt[] register tested
    /* +0x0c */ char label[16];              // [H] the label taken inside the range
} S_program_if_flt_in_range_payload;
```

### 1p. `S_program_play_sound_stop_payload` — the arguments of `PLAYSOUNDSTOP`

0x8 bytes.

```c
typedef struct S_program_play_sound_stop_payload {
    /* +0x00 */ int32_t handle_reg;          // [H] the flt[] register that holds the sound handle
    /* +0x04 */ float fade_rate;             // [H] 1 / x for an argument above 1; 0.0 without one
} S_program_play_sound_stop_payload;
```

### 1q. `S_program_act_set_state_payload` — the arguments of `ACT_SETSTATE`

0x8 bytes.

```c
typedef struct S_program_act_set_state_payload {
    /* +0x00 */ int32_t actor_reg;           // [H] the act[] register
    /* +0x04 */ E_act_setstate state;        // [H] the state word of the line
} S_program_act_set_state_payload;
```

### 1r. `S_program_detector_is_signal_payload` — the arguments of `DETECTOR_ISSIGNAL`

0x24 bytes.

```c
typedef struct S_program_detector_is_signal_payload {
    /* +0x00 */ int32_t actor_reg;           // [H] the act[] register of the detector
    /* +0x04 */ char set_label[16];          // [H] the label taken when the signal is set
    /* +0x14 */ char clear_label[16];        // [H] the label taken when it is not set
} S_program_detector_is_signal_payload;
```

### 1s. `S_program_detector_in_range_payload` — the arguments of `DETECTOR_INRANGE`, `DOOR_SETOPENPOSE` and `CAR_SETSPEED`

0x8 bytes.

```c
typedef struct S_program_detector_in_range_payload {
    /* +0x00 */ int32_t reg;                 // [H] a flt[] or act[] register
    /* +0x04 */ float value;                 // [H] a radius, an opening or a speed, read as a whole number
} S_program_detector_in_range_payload;
```

### 1t. `S_program_sound_fade_payload` — the arguments of `SOUNDFADE`, `STREAM_FADEVOL` and `CREATE_PHYSICALOBJECT`

0x10 bytes. The commands use the same four words for different things, so three fields carry the number of the
script argument.

```c
typedef struct S_program_sound_fade_payload {
    /* +0x00 */ float arg_3;                 // [H] the third argument: a start volume or an initial motion
    /* +0x04 */ float arg_4;                 // [H] the fourth argument: an end volume or a weight
    /* +0x08 */ int32_t reg;                 // [H] a frm[] or flt[] register, the first argument
    /* +0x0c */ int32_t arg_2;               // [H] the second argument: a duration in ms or the kick flag
} S_program_sound_fade_payload;
```

### 1u. `S_program_end_of_mission_payload` — the arguments of `ENDOFMISSION`

0x48 bytes.

```c
typedef struct S_program_end_of_mission_payload {
    /* +0x00 */ int32_t completed;           // [H] 0 = the mission has failed
    /* +0x04 */ int32_t text_id;             // [H] the text of the end screen
    /* +0x08 */ char sound_name[64];         // [H] the sound to play; "" = none
} S_program_end_of_mission_payload;
```

### 1v. `S_program_change_mission_payload` — the arguments of `CHANGE_MISSION`

0x88 bytes.

```c
typedef struct S_program_change_mission_payload {
    /* +0x00 */ char mission_name[64];       // [H] the mission to load
    /* +0x40 */ char frame_name[64];         // [H] the entry frame
    /* +0x80 */ float car_speed;             // [H] the speed carried over
    /* +0x84 */ uint8_t unk_84[4];           // [U] never written
} S_program_change_mission_payload;
```

### 1w. `S_program_camera_set_swing_payload` — the arguments of `CAMERA_SETSWING` and `POLICE_SUPPORT`

0xc bytes. The two commands use the same three words for different things, so the fields carry the number of the
script argument.

```c
typedef struct S_program_camera_set_swing_payload {
    /* +0x00 */ float arg_2;                 // [H] the second argument: a swing amount or a spawn radius
    /* +0x04 */ int32_t arg_1;               // [H] the first argument: an on / off flag or an act[] register
    /* +0x08 */ int32_t arg_3;               // [H] the third argument: a frm[] register or a squad mode
} S_program_camera_set_swing_payload;
```

### 1x. `S_program_airplane_start_payload` — the arguments of `AIRPLANE_START` and `CAR_SETDOOROPEN`

0xc bytes.

```c
typedef struct S_program_airplane_start_payload {
    /* +0x00 */ float arg_3;                 // [H] the third argument: a speed or an opening in percent
    /* +0x04 */ int32_t actor_reg;           // [H] the act[] register
    /* +0x08 */ int32_t arg_2;               // [H] the second argument: a route id or a seat index
} S_program_airplane_start_payload;
```

### 1y. `S_program_set_event_payload` — the arguments of `SETEVENT`

0x48 bytes.

```c
typedef struct S_program_set_event_payload {
    /* +0x00 */ int32_t actor_reg;           // [H] the act[] register of the target
    /* +0x04 */ E_script_event_id event_id;  // [H] the event to raise; scripts use numbers of their own
    /* +0x08 */ char refused_label[64];      // [H] the label taken when the target refuses the event
} S_program_set_event_payload;
```

### 1z. `S_program_compare_owner_with_ex_payload` — the arguments of `COMPAREOWNERWITHEX`

0x88 bytes.

```c
typedef struct S_program_compare_owner_with_ex_payload {
    /* +0x00 */ int32_t human_reg;           // [H] the act[] register of the human
    /* +0x04 */ int32_t car_reg;             // [H] the act[] register of the car
    /* +0x08 */ char in_car_label[64];       // [H] the label taken when the human is in the car
    /* +0x48 */ char other_label[64];        // [H] the label taken otherwise
} S_program_compare_owner_with_ex_payload;
```

### 1aa. `S_program_human_set_property_payload` — the arguments of `HUMAN_SETPROPERTY` and `HUMAN_GETPROPERTY`

0x10 bytes. `HUMAN_GETPROPERTY` allocates only the first 0xc bytes: its `value_reg` takes the result, and it has
no `value`. The two arms share the code that stores `property`.

```c
typedef struct S_program_human_set_property_payload {
    /* +0x00 */ int32_t actor_reg;           // [H] the act[] register
    /* +0x04 */ int32_t value_reg;           // [H] the flt[] register; -1 = use value
    /* +0x08 */ E_human_property property;   // [H] the property
    /* +0x0c */ float value;                 // [H] percent of the maximum; HUMAN_GETPROPERTY allocates only the 0xc bytes in front of it
} S_program_human_set_property_payload;
```

### 1ab. `S_program_find_near_actor_payload` — the arguments of `FINDNEARACTOR`

0xc bytes.

```c
typedef struct S_program_find_near_actor_payload {
    /* +0x00 */ int32_t actor_reg;           // [H] the act[] register searched around
    /* +0x04 */ int32_t found_reg;           // [H] the act[] register that takes the actor found
    /* +0x08 */ E_actor_kind kind;           // [H] the kind to find; -1 for an unknown name
} S_program_find_near_actor_payload;
```

### 1ac. `S_program_model_play_anim_payload` — the arguments of `MODEL_PLAYANIM`, `MODEL_CREATE`, `HUMAN_CHANGEMODEL`, `FUCKINGBOX_ADD`, `FUCKINGBOX_ADD_DEST` and `STREAM_CREATE`

0x44 bytes.

```c
typedef struct S_program_model_play_anim_payload {
    /* +0x00 */ int32_t reg;                 // [H] a frm[], act[] or flt[] register, or a box group id
    /* +0x04 */ char name[64];               // [H] the name of a file, a model or a frame
} S_program_model_play_anim_payload;
```

### 1ad. `S_program_car_set_projector_payload` — the arguments of `CAR_SETPROJECTOR` and `VECT_SET`

0x10 bytes.

```c
typedef struct S_program_car_set_projector_payload {
    /* +0x00 */ S_vector value;              // [H] the three numbers
    /* +0x0c */ int32_t reg;                 // [H] an act[] register or the first of 3 flt[] registers
} S_program_car_set_projector_payload;
```

### 1ae. `S_program_weather_set_param_payload` — the arguments of `WEATHER_SETPARAM`

0xc bytes.

```c
typedef struct S_program_weather_set_param_payload {
    /* +0x00 */ U_program_weather_value value; // [H] the literal, read as the parameter says
    /* +0x04 */ E_weather_param param;       // [H] the parameter
    /* +0x08 */ int32_t value_reg;           // [H] the flt[] register; -1 = use value
} S_program_weather_set_param_payload;
```

### 1af. `U_program_weather_value` — the literal of `WEATHER_SETPARAM`

`param` says which member is meant (§2as).

```c
typedef union U_program_weather_value {     // 0x4 bytes
    /* +0x00 */ int32_t  as_int;            // [H] the parameters 0 .. 4, 10 and 14
    /* +0x00 */ float    as_float;          // [H] the parameters 5 .. 9 and 11 .. 13
} U_program_weather_value;
```

### 1ag. `S_program_vect_mul_scl_payload` — the arguments of `VECT_MUL_SCL`, `QUAT_MUL_SCL`, `SOUND_SETVOLUME`, `CAR_SETACTLEVEL` and `FRM_GETCHILD`

0xc bytes.

```c
typedef struct S_program_vect_mul_scl_payload {
    /* +0x00 */ float value;                 // [H] the literal of the second argument
    /* +0x04 */ int32_t reg;                 // [H] the register the command works on
    /* +0x08 */ int32_t value_reg;           // [H] the flt[] register; -1 = use value
} S_program_vect_mul_scl_payload;
```

### 1ah. `S_program_set_npc_kill_event_payload` — the arguments of `SETNPCKILLEVENT`

0x48 bytes.

```c
typedef struct S_program_set_npc_kill_event_payload {
    /* +0x00 */ int32_t actor_reg;           // [H] the act[] register
    /* +0x04 */ E_script_event_id event_id;  // [H] the event to raise
    /* +0x08 */ char model_name[64];         // [H] the model name, up to 29 characters
} S_program_set_npc_kill_event_payload;
```

### 1ai. `S_program_human_throw_grenade_payload` — the arguments of `HUMAN_THROWGRENADE`

0xc bytes.

```c
typedef struct S_program_human_throw_grenade_payload {
    /* +0x00 */ float angle;                 // [H] the angle in degrees
    /* +0x04 */ float strength;              // [H] the length of the throw vector
    /* +0x08 */ int32_t actor_reg;           // [H] the act[] register
} S_program_human_throw_grenade_payload;
```

### 1aj. `S_program_group_disband_payload` — the arguments of `GROUP_DISBAND`

0xc bytes. `phase` and `car` are not arguments: the decoder sets them to 0 and the running command keeps its state
there (§5f).

```c
typedef struct S_program_group_disband_payload {
    /* +0x00 */ int32_t group_reg;           // [H] the flt[] register that holds the group number
    /* +0x04 */ int32_t phase;               // [H] state of the running command; 0 from the decoder
    /* +0x08 */ C_Vehicle *car;              // [H] state of the running command; NULL from the decoder
} S_program_group_disband_payload;
```

### 1ak. `S_program_detector_wait_for_use_payload` — the arguments of `DETECTOR_WAITFORUSE`

0x8 bytes.

```c
typedef struct S_program_detector_wait_for_use_payload {
    /* +0x00 */ int32_t text_id;             // [H] the text id the action menu shows
    /* +0x04 */ int32_t everywhere;          // [H] 0 = only an actor in the detector's own sector gets the offer
} S_program_detector_wait_for_use_payload;
```

## 2. Field evidence

Cells of the two allocator bytes and of the return stack read the address too: the vector helpers take it as their receiver.

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | vtable | H | `program_ctor`, `program_dtor` | `program_call_process`, `program_compile`, `program_process_command`, `program_set_event`, `game_clear_differences`, `mission_close` | read at the slot calls |
| +0x4 | program_name | M | `program_ctor`, `program_load_source_code` | `program_dtor`, `program_load_source_code`, `program_save_source_code`, `game_global_program_run`, `mission_global_program_run` | the first of the two source strings in the `C_chunk`; a scan of `.text` at `+0x04`, `C_entity+0xaa0` and `C_detector+0x74` finds no other access, so no PC code uses it as a name. The name comes from the PS2 build (§10e); a PC reader that compares it would make it [H] |
| +0x8 | source_text | H | `program_ctor`, `program_duplicate_from`, `program_load_source_code`, `program_set_source_code` | `program_dtor`, `program_duplicate_from`, `program_init`, `program_load_source_code`, `program_save_source_code`, `program_set_source_code` | `program_set_source_code` writes it, `program_init` compiles it, `program_duplicate_from` copies it |
| +0xc | instr_alloc | H | `program_ctor` | `program_clear_after_end`, `program_compile`, `program_instructions_clear`, `program_process_command` | `program_instructions_clear` and `vec_index_addr_stride_0x8` take this address as `this` |
| +0x10 | instr_begin | H | `program_clear_after_end` (by address, `std_vector8_insert_at`), `program_compile`, `program_ctor`, `program_dtor`, `program_process_command` (by address, `std_vector8_push_back`) | `program_call_process`, `program_clear_after_end`, `program_compile`, `program_done`, `program_dtor`, `program_init`, `program_is_event_id`, `program_leave_compact_block`, `program_next_command`, `program_process_command` (by address, `vec_count_stride_0x8`, `vec_index_addr_stride_0x8`, `std_vector8_push_back`), `program_set_event`, `detector_game_init`, `detector_ai`, `detector_hit`, `detector_use` | - |
| +0x14 | instr_end | H | `program_clear_after_end`, `program_compile`, `program_ctor`, `program_done`, `program_dtor`, `program_init`, `program_instructions_clear`, `program_process_command` (by address, `std_vector8_push_back`) | `program_call_process`, `program_compile`, `program_done`, `program_init`, `program_is_event_id`, `program_leave_compact_block`, `program_next_command`, `program_process_command` (by address, `vec_count_stride_0x8`, `std_vector8_push_back`), `program_set_event`, `detector_game_init`, `detector_ai`, `detector_hit`, `detector_use` | - |
| +0x18 | instr_cap | H | `program_clear_after_end` (by address, `std_vector8_insert_at`), `program_compile`, `program_ctor`, `program_dtor`, `program_process_command` (by address, `std_vector8_push_back`) | `program_clear_after_end` (by address, `std_vector8_insert_at`), `program_compile`, `program_process_command` (by address, `std_vector8_push_back`) | tested before each append and rewritten on growth: the `call` arm's copy into the live vector, `program_compile`'s open-coded append, `program_clear_after_end`'s re-insert |
| +0x1c | pc | H | `program_call_subroutine`, `program_clear_after_end`, `program_init`, `program_leave_compact_block`, `program_next_command`, `program_process_command`, `program_save_game_load`, `program_set_event` | `program_call_process`, `program_leave_compact_block`, `program_next_command`, `program_process_command`, `program_save_game_save`, `program_set_event`, `detector_ai`, `detector_hit`, `detector_use` | - |
| +0x20 | prev_pc | H | `program_init`, `program_next_command` | - | no reader in `.text`: a scan at `+0x20`, `C_entity+0xabc` and `C_detector+0x90` attributes none to a `C_program` |
| +0x24 | instr_elapsed_ms | H | `program_init`, `program_next_command`, `program_process_command`, `program_save_game_load`, `program_set_event` | `program_process_command`, `program_save_game_save`, `program_set_event` | `program_process_command` adds the frame delta on every entry, `WAIT` compares against it, `program_next_command` clears it on a pc move (§5) |
| +0x28 | susp_elapsed_ms | H | `program_save_game_load`, `program_set_event` | `program_process_command`, `program_save_game_save` | - |
| +0x2c | susp_game_time_ms | H | `program_save_game_load`, `program_set_event` | `program_process_command`, `program_save_game_save` | `RETURN` uses the `+0x28` / `+0x2c` pair to credit the elapsed time (§5) |
| +0x30 | retstack_alloc | H | `program_ctor` | `program_done`, `program_process_command`, `program_return_stack_back`, `program_return_stack_pop`, `program_return_stack_push`, `program_save_game_load`, `program_set_event` | the `program_return_stack_*` helpers take this address as `this` |
| +0x34 | retstack_begin | H | `program_ctor`, `program_dtor`, `program_return_stack_push` | `program_call_subroutine`, `program_done`, `program_dtor`, `program_init`, `program_process_command` (by address, `std_vector2_size`), `program_save_game_get_size`, `program_save_game_load`, `program_save_game_save`, `program_set_event` | one frame per `gosub` / raised event (§5) |
| +0x38 | retstack_end | H | `program_call_subroutine`, `program_ctor`, `program_dtor`, `program_init`, `program_return_stack_pop`, `program_return_stack_push`, `program_save_game_load` | `program_call_subroutine`, `program_done`, `program_init`, `program_process_command` (by address, `std_vector2_size`), `program_return_stack_back`, `program_save_game_get_size`, `program_save_game_load`, `program_save_game_save`, `program_set_event` | - |
| +0x3c | retstack_cap | H | `program_ctor`, `program_dtor`, `program_return_stack_push`, `program_save_game_load` and `program_set_event` (by address, `std_vector2_insert_at`) | `program_return_stack_push`, `program_save_game_load` and `program_set_event` (by address, `std_vector2_insert_at`) | - |
| +0x40 | ctx_head | H | `program_clear_after_end`, `program_done`, `program_init`, `program_process_command` | `program_clear_after_end`, `program_done`, `program_process_command`, `detector_program_process` | the frames are linked through `next` (§1k); `call` pushes, `end` pops (§5a) |
| +0x44 | act_state_owner | H | `detector_game_init`, `entity_game_init`, `program_call_subroutine` | `program_clear_after_end`, `program_process_command`, `program_set_event`, `wagon_save_game_save` | `entity_game_init` and `detector_game_init` store the owner itself; `program_clear_after_end` calls `actor_set_act_state(2)` on it |
| +0x48 | float_regs | H | `program_ctor`, `program_done`, `program_init`, `program_process_command`, `program_save_game_load` | `program_done`, `program_get_float_reg`, `program_init`, `program_process_command`, `program_save_game_load`, `program_save_game_save`, `program_set_float_reg` | - |
| +0x4c | float_reg_count | H | `program_ctor`, `program_done`, `program_init`, `program_process_command`, `program_save_game_load` | `program_get_float_reg`, `program_process_command`, `program_save_game_get_size`, `program_save_game_load`, `program_save_game_save`, `program_set_float_reg` | - |
| +0x50 | frame_regs | H | `program_ctor`, `program_done`, `program_init`, `program_process_command`, `program_save_game_load` | `program_done`, `program_get_frame_reg`, `program_init`, `program_process_command`, `program_save_game_get_size`, `program_save_game_load`, `program_save_game_save`, `program_set_frame_reg` | - |
| +0x54 | frame_reg_count | H | `program_ctor`, `program_done`, `program_init`, `program_process_command`, `program_save_game_load` | `program_get_frame_reg`, `program_process_command`, `program_save_game_get_size`, `program_save_game_load`, `program_save_game_save`, `program_set_frame_reg` | - |
| +0x58 | actor_regs | H | `program_ctor`, `program_done`, `program_init`, `program_process_command`, `program_save_game_load` | `program_done`, `program_find_actor_later`, `program_get_actor_reg`, `program_init`, `program_invalidate_actor_reg`, `program_process_command`, `program_save_game_get_size`, `program_save_game_load`, `program_save_game_save`, `program_set_actor_reg` | - |
| +0x5c | actor_reg_count | H | `program_ctor`, `program_done`, `program_init`, `program_process_command`, `program_save_game_load` | `program_find_actor_later`, `program_get_actor_reg`, `program_invalidate_actor_reg`, `program_process_command`, `program_save_game_get_size`, `program_save_game_load`, `program_save_game_save`, `program_set_actor_reg` | - |
| +0x60 | ai_priority | H | `entity_script_is_fake`, `program_ctor`, `program_init`, `program_save_game_load`, `program_set_ai_priority` | `entity_force_ai`, `entity_script_switch`, `program_save_game_save` | `program_ctor` and `program_init` seed 0.5, and `program_init` zeroes it when the program compiled to no instructions; the setter's only caller is the `setaipriority` arm; `entity_force_ai` bails at 0.75 or more; `entity_script_switch` compares it with `entity+0xf58` |
| +0x64 | running | H | `program_call_process`, `program_call_subroutine`, `program_init`, `program_process_command`, `program_save_game_load` | `program_call_process`, `program_save_game_save` | `commandblock` is a script-side write of it (§5a) |
| +0x65 | stop_on_return | H | `program_init`, `program_process_command`, `program_save_game_load` | `program_process_command`, `program_save_game_save` | when set, `RETURN` clears both it and `running`, so the next return halts the program; `program_init` clears it |
| +0x66 | in_compact_block | H | `program_init`, `program_process_command`, `program_save_game_load` | `program_leave_compact_block`, `program_save_game_save` | - |
| +0x67 | compact_dir | H | `program_init`, `program_process_command`, `program_save_game_load` | `program_leave_compact_block`, `program_save_game_save` | §2q, §5c |

**Owned by another object:** `+0x110` -> `structs/i3d_frame.md` (`frame_type`), `+0x124` ->
`structs/i3d_frame.md` (`first_child`), `+0x12c` -> `structs/i3d_frame.md` (`next_sibling`) and
`+0x1d4` -> `structs/i3d_frame.md` (`class_tag`), read by `program_switch_light_map`, whose ECX is an
`I3D_frame`. A frame of type `FRAME_VISUAL` with the tag `I3D_VISUAL_LIT_OBJECT` is an
`I3D_lit_object` there: the function tests `levels[level].present` and calls the slot `set_active_level`
(`structs/i3d_frame.md` §1e, §7).

### 2a. `S_instruction`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | opcode | H | `program_compile` | `program_decode_params`, `entity_script_decode_params`, `program_next_command`, `program_call_process`, `program_leave_compact_block`, `program_set_event`, `program_is_event_id`, `entity_script_is_fake`, `entity_script_format_command`, `detector_use`, `detector_hit`, `detector_program_process`, `program_process_command`, `entity_action_tick` | the event scans look for `SCRIPT_EVENT` (`0x48`) with a matching `event_id` (§1l) |
| +0x4 | payload | H | `program_compile` (0), `program_decode_params`, `entity_script_decode_params` | `program_decode_let`, `program_decode_if`, `program_next_command`, `program_done`, `program_set_event`, `program_is_event_id`, `entity_script_is_fake`, `entity_script_format_command`, `detector_program_process`, `program_process_command` | `program_next_command` compares a label's payload with the target name |

### 2b. `S_script_operand`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x0 | reg | H | `program_decode_operand_float`, `program_decode_if`, `program_decode_let`, `program_decode_params` (by address, `program_decode_operand_float`) | `program_process_command` (LET and IF), `entity_process_command` | - |
| +0x4 | value | H | `program_decode_operand_float`, `program_decode_if`, `program_decode_let`, `program_decode_params` (by address, `program_decode_operand_float`) | `program_process_command` (LET and IF), `entity_script_decode_params`, `entity_process_command` | - |

### 2c. `S_let_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | dest_reg | H | `program_decode_let` | `program_process_command` (LET) | - |
| +0x04 | a | H | `program_decode_let` | `program_process_command` (LET) | - |
| +0x0c | b | H | `program_decode_let` | `program_process_command` (LET) | - |
| +0x14 | op | H | `program_decode_let` | `program_process_command` (LET) | §2n |

### 2d. `S_if_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | a | H | `program_decode_if` | `program_process_command` (IF) | - |
| +0x08 | b | H | `program_decode_if` | `program_process_command` (IF) | - |
| +0x10 | compare | H | `program_decode_if` | `program_process_command` (IF) | §2o; the dispatcher's switch tests the negation of each code |
| +0x14 | true_label | H | `program_decode_params` | `program_process_command` (IF) | - |
| +0x24 | false_label | H | `program_decode_params` | `program_process_command` (IF) | - |

### 2e. `S_script_keyword`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | name | H | `entity_script_decode_instruction`, `program_decode_instruction` | `entity_script_decode_instruction`, `program_decode_instruction` | stored as immediates, zeros behind the name up to byte `0x1d`; the scan passes it to `crt_strnicmp` |
| +0x1e | unk_1e | U | - | - | the only two bytes of a record that no store of either table touches |
| +0x20 | opcode | H | `entity_script_decode_instruction`, `program_decode_instruction` | `entity_script_decode_instruction`, `program_decode_instruction` | the matched record's value is the decoded opcode |

### 2f. `S_program_play_sound_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | name | M | `program_decode_params` | `program_process_command` | - |
| +0x40 | frame_reg | M | `program_decode_params` | `program_process_command` | - |
| +0x44 | radius | M | `program_decode_params` | `program_process_command` | - |
| +0x48 | volume | M | `program_decode_params` | `program_process_command` | - |
| +0x4c | handle_float_reg | M | `program_decode_params` | `program_process_command` | 0 without a fifth argument, not "none": the dispatcher then writes the handle to `flt[0]` (static reading) |
| +0x50 | fade_rate | M | `program_decode_params` | `program_process_command` | §5b |

### 2g. `S_program_block_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | compact_dir | M | `program_decode_params` | `program_process_command` | §2q; copied into `C_program.compact_dir` as one byte |

### 2h. `S_program_enemy_change_anim_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | old_name | M | `program_decode_params` | `program_process_command` | - |
| +0x40 | new_name | M | `program_decode_params` | `program_process_command` | - |

### 2i. `S_program_human_change_anim_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | M | `program_decode_params` | `program_process_command` | - |
| +0x04 | old_name | M | `program_decode_params` | `program_process_command` | - |
| +0x44 | new_name | M | `program_decode_params` | `program_process_command` | - |

### 2j. `S_program_play_anim_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | name | M | `program_decode_params` | `program_process_command` | - |
| +0x40 | length_float_reg | M | `program_decode_params` | `program_process_command` | - |
| +0x44 | simple | M | `program_decode_params` | `program_process_command` | - |
| +0x48 | actor_reg | M | `program_decode_params` | `program_process_command` | - |
| +0x4c | arg_4c | U | `program_decode_params` | `program_process_command` | - |

### 2k. `E_script_opcode` — the values of `opcode`

A 4-byte enum of 456 values. The names are the commands' own keywords behind a prefix, except for the last one:

| Values | Name | Source of the keyword |
|---|---|---|
| `0x000` .. `0x186` | `SCRIPT_<command>`, e.g. `SCRIPT_GOTO` = 1 | `script-mapping/artifacts/opcode-table.md`, all 391 rows |
| `0x1000` .. `0x103f` | `SCRIPT_ENTITY_<command>`, e.g. `SCRIPT_ENTITY_MOVE` = `0x1000` | `structs/entity.md` §5, all 64 rows |
| `0xffffffff` | `SCRIPT_NO_MATCH` | what the two decode functions return for a line with no known command |

Two keywords are no identifiers: `{` is `SCRIPT_BLOCK_OPEN` (`0x45`) and `}` is `SCRIPT_BLOCK_CLOSE` (`0x46`). The
four keywords in square brackets lose them: `SCRIPT_BREAK`, `SCRIPT_DEBUG_ME`, `SCRIPT_DEBUG_STOP`, `SCRIPT_DAN_DEBUG`.

### 2l. `E_cb_action` — the argument of the `callback` slot

A 4-byte enum. The value names are this project's.

| Value | Name | Passed by | Meaning |
|---|---|---|---|
| 0 | `CB_ACTION_EVENT_ENTERED` | `program_set_event` | the program jumped into an event handler |
| 1 | `CB_ACTION_EVENT_LEFT` | `program_process_command` (`RETURN`) | the program left the handler |

### 2m. `S_program_context`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | instr_alloc | H | `folded_vector_ctor_at_0x04_0044a120` | `program_clear_after_end`, `program_done`, `program_process_command` | read as an address only: the frame itself is the receiver of the vector helpers |
| +0x04 | instr_begin | H | `folded_vector_ctor_at_0x04_0044a120`, `program_process_command` (by address, `std_vector8_push_back`) | `program_clear_after_end`, `program_done` | - |
| +0x08 | instr_end | H | `folded_vector_ctor_at_0x04_0044a120`, `program_process_command` (by address, `std_vector8_push_back`) | `program_clear_after_end`, `program_done` | - |
| +0x0c | instr_cap | H | `folded_vector_ctor_at_0x04_0044a120`, `program_process_command` (by address, `std_vector8_push_back`) | `program_process_command` (by address, `std_vector8_push_back`) | - |
| +0x10 | saved_pc | H | `program_process_command` | `program_clear_after_end` | `pc` + 1 at the `call` |
| +0x14 | next | H | `program_process_command` | `program_clear_after_end`, `program_done` | the `ctx_head` before the `call` |

### 2n. `E_let_op` — the values of `S_let_payload.op`

A 4-byte enum. The value names are this project's.

| Value | Name | Operator in the script |
|---|---|---|
| 0 | `LET_OP_ASSIGN` | no operator |
| 1 | `LET_OP_ADD` | `+` |
| 2 | `LET_OP_SUBTRACT` | `-` |
| 3 | `LET_OP_MULTIPLY` | `*` |
| 4 | `LET_OP_DIVIDE` | `/` |

### 2o. `E_if_compare` — the values of `S_if_payload.compare`

A 4-byte enum. The value names are this project's.

| Value | Name | Operator in the script |
|---|---|---|
| 1 | `IF_COMPARE_LESS` | `<` |
| 2 | `IF_COMPARE_GREATER` | `>` |
| 3 | `IF_COMPARE_EQUAL` | `=` |
| 4 | `IF_COMPARE_NOT_EQUAL` | `!` |

### 2p. `S_program_event_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | event_id | H | `program_decode_params` | `program_is_event_id`, `program_set_event` | - |
| +0x04 | action_code | H | `program_decode_params` | `program_is_event_id` | handed out through its last argument |

### 2q. `E_compact_dir` — which way a `{ }` block is left

The value names are this project's. `C_program.compact_dir` and the savegame record hold one byte
(`E_compact_dir`), the payload of `{` four (`E_compact_dir_32`, the same names).

| Value | Name | Written in the script | `program_leave_compact_block` goes |
|---|---|---|---|
| 0 | `COMPACT_DIR_NONE` | `{` | where its argument says; both callers say backwards |
| 1 | `COMPACT_DIR_UP` | `{ up` | backwards, to the `{` |
| 2 | `COMPACT_DIR_DOWN` | `{ down` | forwards, to the `}` |

### 2r. `E_script_event_id` — the event ids with a keyword

A 4-byte enum: the first argument of `event`, the `event_id` of `program_set_event` and
`program_is_event_id`. **It is not a closed list:** the six ids below are the ones the script language
has a keyword for, any other number is free for the scripts. The value names are this project's.

| Value | Name | Keyword | Raised by |
|---|---|---|---|
| 60000 | `EVENT_ID_USE_AB` | `use_AB` | `player_do_action_button_on_foot` |
| 60001 | `EVENT_ID_DEATH` | `death` | `entity_death` |
| 60002 | `EVENT_ID_ENEMY_TO_AI` | `enemy_to_AI` | `entity_force_ai` |
| 60003 | `EVENT_ID_ENEMY_TO_SCRIPT` | `enemy_to_Script` | `entity_force_script` |
| 60004 | `EVENT_ID_HIT_FROM_PLAYER` | `hit_from_player` | `human_hit` |
| 60005 | `EVENT_ID_DETECTOR_HIT` | `detector_hit` | `detector_hit` |

### 2s. `E_return_frame` — the parts of one return-stack frame

A 2-byte flag enum: one mask and two flags. The value names are this project's. The three
`retstack_` pointers stay `uint16_t *`, the type their vector helpers take and
`program_return_stack_back` returns.

| Value | Name | Meaning |
|---|---|---|
| `0x3fff` | `RETURN_FRAME_PC_MASK` | the instruction index to resume at |
| `0x4000` | `RETURN_FRAME_LEAVE_BLOCK` | `RETURN` leaves the `{ }` block |
| `0x8000` | `RETURN_FRAME_EVENT` | the frame of an event handler |

### 2t. `S_program_goto_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | label_reg | H | `program_decode_params` (by address, `program_decode_operand_float`) | `program_process_command` | - |
| +0x04 | literal | U | `program_decode_params` (by address, `program_decode_operand_float`) | - | the call gets its address, but writes a literal only for a text that does not start with `flt[`, and such a text is a label here |
| +0x08 | label | H | `program_decode_params` | `program_process_command` | - |

### 2u. `S_program_find_frame_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | reg | H | `program_decode_params` | `program_process_command` | a `frm[]` index for `FINDFRAME`, an `act[]` index for the other two |
| +0x04 | name | H | `program_decode_params` | `program_process_command` | `""` without a second argument; for `FINDFRAME` that is the frame of the script's own actor (§5) |

### 2v. `S_program_if_flt_in_range_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | low | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | high | H | `program_decode_params` | `program_process_command` | - |
| +0x08 | value_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x0c | label | H | `program_decode_params` | `program_process_command` | - |

### 2w. `S_program_play_sound_stop_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | handle_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | fade_rate | H | `program_decode_params` | `program_process_command` | §5b; the number is read with `crt_atoi` and converted, so a fraction is lost |

### 2x. `S_program_act_set_state_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | state | H | `program_decode_params` | `program_process_command` | §2ar; the dispatcher turns it into an `E_act_state`, whose numbers differ |

### 2y. `S_program_detector_is_signal_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | set_label | H | `program_decode_params` | `program_process_command` | - |
| +0x14 | clear_label | H | `program_decode_params` | `program_process_command` | - |

### 2z. `S_program_detector_in_range_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | reg | H | `program_decode_params` | `program_process_command`, `detector_program_process` (`DETECTOR_INRANGE`) | a `flt[]` index for `DETECTOR_INRANGE`, an `act[]` index for the other two |
| +0x04 | value | H | `program_decode_params` | `program_process_command`, `detector_program_process` (`DETECTOR_INRANGE`) | a radius in m, percent open, a speed in km/h; read with `crt_atoi` and converted, so a fraction is lost |

### 2aa. `S_program_sound_fade_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | arg_3 | H | `program_decode_params` | `program_process_command` | the start volume; for `CREATE_PHYSICALOBJECT` the initial motion |
| +0x04 | arg_4 | H | `program_decode_params` | `program_process_command` | the end volume; for `CREATE_PHYSICALOBJECT` the weight |
| +0x08 | reg | H | `program_decode_params` | `program_process_command` | a `flt[]` index for `STREAM_FADEVOL`, a `frm[]` index for the other two |
| +0x0c | arg_2 | H | `program_decode_params` | `program_process_command` | the duration in ms; for `CREATE_PHYSICALOBJECT` the kick flag |

### 2ab. `S_program_end_of_mission_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | completed | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | text_id | H | `program_decode_params` | `program_process_command` | a `textdb` id |
| +0x08 | sound_name | H | `program_decode_params` | `program_process_command` | - |

### 2ac. `S_program_change_mission_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | mission_name | H | `program_decode_params` | `program_process_command` | - |
| +0x40 | frame_name | H | `program_decode_params` | `program_process_command` | - |
| +0x80 | car_speed | H | `program_decode_params` | `program_process_command` | - |
| +0x84 | unk_84 | U | - | - | allocated, no access |

### 2ad. `S_program_camera_set_swing_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | arg_2 | H | `program_decode_params` | `program_process_command` | the swing amount, times 0.01 in the dispatcher; the spawn radius for `POLICE_SUPPORT` |
| +0x04 | arg_1 | H | `program_decode_params` | `program_process_command` | 0 = off for `CAMERA_SETSWING`, an `act[]` index for `POLICE_SUPPORT` |
| +0x08 | arg_3 | H | `program_decode_params` | `program_process_command` | a `frm[]` index; for `POLICE_SUPPORT` 0 = handcuffs, else gun |

### 2ae. `S_program_airplane_start_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | arg_3 | H | `program_decode_params` | `program_process_command` | a speed in km/h; percent open for `CAR_SETDOOROPEN` |
| +0x04 | actor_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x08 | arg_2 | H | `program_decode_params` | `program_process_command` | a route id; the seat index of the door for `CAR_SETDOOROPEN` |

### 2af. `S_program_set_event_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | event_id | H | `program_decode_params` | `program_process_command` | §2r |
| +0x08 | refused_label | H | `program_decode_params` | `program_process_command` | at most 15 characters are accepted |

### 2ag. `S_program_compare_owner_with_ex_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | human_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | car_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x08 | in_car_label | H | `program_decode_params` | `program_process_command` | at most 15 characters are accepted |
| +0x48 | other_label | H | `program_decode_params` | `program_process_command` | at most 15 characters are accepted |

### 2ah. `S_program_human_set_property_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | value_reg | H | `program_decode_params` (by address, `program_decode_operand_float`) | `program_process_command` | `HUMAN_SETPROPERTY` takes every negative index as "use `value`"; the result register of `HUMAN_GETPROPERTY` |
| +0x08 | property | H | `program_decode_params` | `program_process_command` | an index into `C_human.prop_cur` and `prop_max` (`structs/human.md` §2a); -1 until the name is found |
| +0x0c | value | H | `program_decode_params` (by address, `program_decode_operand_float`) | `program_process_command` | unwritten for a register operand |

### 2ai. `S_program_find_near_actor_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | found_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x08 | kind | H | `program_decode_params` | `program_process_command` | from `g_program_actor_kind_names`, `basic/artifacts/actor_kind.md` |

### 2aj. `S_program_model_play_anim_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | reg | H | `program_decode_params` | `program_process_command` | `frm[]` for the first two, `act[]` for `HUMAN_CHANGEMODEL`, a box group id for the box commands, `flt[]` for `STREAM_CREATE` |
| +0x04 | name | H | `program_decode_params` | `program_process_command` | an animation file, a model file, a model, a frame, a music file |

### 2ak. `S_program_car_set_projector_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | value | H | `program_decode_params` | `program_process_command` | the size of the light; the vector for `VECT_SET` |
| +0x0c | reg | H | `program_decode_params` | `program_process_command` | an `act[]` index; the first of three `flt[]` slots for `VECT_SET` |

### 2al. `S_program_weather_set_param_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | value | H | `program_decode_params` | `program_process_command` | §1af; unwritten for a register operand |
| +0x04 | param | H | `program_decode_params` | `program_process_command` | §2as; -1 until the name is found |
| +0x08 | value_reg | H | `program_decode_params` (by address, `program_decode_operand_float`) | `program_process_command` | the dispatcher tests for -1 |

### 2am. `U_program_weather_value`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | as_int | H | `program_decode_params`, `program_decode_operand_int` through a local | `program_process_command` | - |
| +0x00 | as_float | H | `program_decode_params` (by address, `program_decode_operand_float`) | `program_process_command` | - |

### 2an. `S_program_vect_mul_scl_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | value | H | `program_decode_params` (by address, `program_decode_operand_float`) | `program_process_command` | a factor, a volume, a level, a child index; unwritten for a register operand |
| +0x04 | reg | H | `program_decode_params` | `program_process_command` | the first of three or four `flt[]` slots, a `frm[]` index for `SOUND_SETVOLUME` and `FRM_GETCHILD`, an `act[]` index for `CAR_SETACTLEVEL` |
| +0x08 | value_reg | H | `program_decode_params` (by address, `program_decode_operand_float`) | `program_process_command` | the dispatcher tests for -1 |

### 2ao. `S_program_set_npc_kill_event_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | actor_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | event_id | H | `program_decode_params` | `program_process_command` | §2r |
| +0x08 | model_name | H | `program_decode_params` | `program_process_command` | 31 characters are accepted, the two quotes included |

### 2ap. `S_program_human_throw_grenade_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | angle | H | `program_decode_params` | `program_process_command` | the dispatcher sets a value below -45 to 45 and caps it at 80 |
| +0x04 | strength | H | `program_decode_params` | `program_process_command` | - |
| +0x08 | actor_reg | H | `program_decode_params` | `program_process_command` | - |

### 2aq. `S_program_group_disband_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | group_reg | H | `program_decode_params` | `program_process_command` | - |
| +0x04 | phase | H | `program_decode_params`, `program_process_command` | `program_process_command` | §5f |
| +0x08 | car | H | `program_decode_params`, `program_process_command` | `program_process_command` | the vehicle of the fight, §5f |

### 2ar. `E_act_setstate` — the state words of `ACT_SETSTATE`

A 4-byte enum. The value names are this project's. The word is compared without regard to case.

| Value | Name | Written in the script |
|---|---|---|
| 0 | `ACT_SETSTATE_OFF` | any other word |
| 1 | `ACT_SETSTATE_ACTIVE` | `ACTIVE` |
| 2 | `ACT_SETSTATE_INACTIVE` | `INACTIVE` |

### 2as. `E_weather_param` — the parameters of `WEATHER_SETPARAM`

A 4-byte enum. The value is the row in `g_program_weather_param_names` (`0x0063e498`, `char[15][16]`),
the names are `WEATHER_PARAM_` and the word of that table. The arm searches the table from its end,
without regard to case, and refuses an unknown word.

| Value | Name | Literal read as |
|---|---|---|
| 0 | `WEATHER_PARAM_ON` | whole number |
| 1 | `WEATHER_PARAM_SECTORS` | whole number |
| 2 | `WEATHER_PARAM_DUMMIES` | whole number |
| 3 | `WEATHER_PARAM_COLORH` | whole number |
| 4 | `WEATHER_PARAM_COLORL` | whole number |
| 5 | `WEATHER_PARAM_SPEED` | float |
| 6 | `WEATHER_PARAM_LEN` | float |
| 7 | `WEATHER_PARAM_WIDTH` | float |
| 8 | `WEATHER_PARAM_MAX_DIST` | float |
| 9 | `WEATHER_PARAM_MAX_HEIGHT` | float |
| 10 | `WEATHER_PARAM_MAX_CNT` | whole number |
| 11 | `WEATHER_PARAM_DIR_X` | float |
| 12 | `WEATHER_PARAM_DIR_Y` | float |
| 13 | `WEATHER_PARAM_DIR_Z` | float |
| 14 | `WEATHER_PARAM_MODE` | whole number |

### 2at. `S_program_detector_wait_for_use_payload`

| Offset | Field | Conf | Writer(s) | Reader(s) | Notes |
|---|---|---|---|---|---|
| +0x00 | text_id | H | `program_decode_params` | `detector_program_process` | 0 when the script gives none |
| +0x04 | everywhere | H | `program_decode_params` | `detector_program_process` | handed on as `everywhere == 0`; not in the savegame record of the detector |

## 3. Method family

36 of the 42 PS2 methods mapped, every one body-diffed on both builds; the other 6 are in §10e. The alignment is forced and
gapless: block A holds 37 definitions; the PS2 main cluster holds 38 methods; removing `TryChangeProgramData` and
`DecompileCommand` leaves 36, and 36 + the MSVC-only scalar deleting destructor = 37. The size ratio of
`program_decode_instruction` is explained in §10c, and `program_process_command` is graded per command arm (§10h).

### 3a. Construction & destruction

| PC VA | PC name | Object | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|---|
| 0x0043b030 | `program_base_thunk_entity_scalar_deleting_dtor` | `C_entity` base | `@3056@__dt__8C_entity` | - | CONFIRMED | slot 0: `sub ecx, 0xa9c` + jump to `entity_scalar_deleting_dtor` |
| 0x005af290 | `crt_static_init_guard_005af290` | the translation unit | - | - | - | the unit's first `.CRT$XCU` initializer |
| 0x005af2b0 | `crt_atexit_register_005af2b0` | the translation unit | - | - | - | registers the unit's static destructor |
| 0x005af2c0 | `crt_static_init_guard_005af2c0` | the translation unit | - | - | - | the unit's second `.CRT$XCU` initializer |
| 0x005af2e0 | `crt_atexit_register_005af2e0` | the translation unit | - | - | - | registers the unit's static destructor |
| 0x005af2f0 | `program_ctor` | instance | `__ct__9C_programFv` | 0x001b6450 | CONFIRMED | construct a C_program script VM |
| 0x005af340 | `program_scalar_deleting_dtor` | instance | - | - | - | MSVC-only construct |
| 0x005af360 | `program_dtor` | instance | `__dt__9C_programFv` | 0x001b6500 | CONFIRMED | destroy a C_program script VM |

### 3b. Accessors

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x005c8760 | `program_set_ai_priority` | - | - | - | one store of `+0x60`; a header inline: the PS2 build inlines it into its `Process` arm |

### 3c. Behaviour

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x0043b040 | `program_base_thunk_entity_save_game_get_size` | `@3056@SaveGameGetSize__8C_entity` | 0x0034b8c0 | CONFIRMED | slot 2: `sub ecx, 0xa9c` + jump to `entity_save_game_get_size` |
| 0x0043b050 | `program_base_thunk_entity_save_game_save` | `@3056@SaveGameSave__8C_entity` | 0x0034b8b0 | CONFIRMED | slot 3: `sub ecx, 0xa9c` + jump to `entity_save_game_save` |
| 0x0043b060 | `program_base_thunk_entity_save_game_load` | `@3056@SaveGameLoad__8C_entity` | 0x0034b8a0 | CONFIRMED | slot 4: `sub ecx, 0xa9c` + jump to `entity_save_game_load` |
| 0x005af3c0 | `program_save_source_code` | `SaveSourceCode__9C_programFP7C_chunk` | 0x001b65d0 | CONFIRMED | slot 1: write both source strings into a C_chunk |
| 0x005af4b0 | `program_load_source_code` | `LoadSourceCode__9C_programFP7C_chunk` | 0x001b6740 | CONFIRMED | read both source strings back from a C_chunk |
| 0x005af730 | `program_set_source_code` | `SetSourceCode__9C_programFPc` | 0x001b6d70 | CONFIRMED | replace the program's source text |
| 0x005af780 | `program_init` | `Init__9C_programFv` | 0x001b6df0 | CONFIRMED | reset the VM and compile the current source text; compile errors are ignored |
| 0x005af8a0 | `program_done` | `Done__9C_programFv` | 0x001b6f30 | CONFIRMED | tear the VM's runtime state down, keeping the source |
| 0x005af9d0 | `program_duplicate_from` | `DuplicateProgramFrom__9C_programFP9C_program` | 0x001b70e0 | CONFIRMED | copy another program's source text into this one |
| 0x005afa30 | `program_split_params` | `ExtrudeParams__9C_programFPcRiPPc` | 0x001b7170 | CONFIRMED | split one command's argument text on commas, at most 16 arguments; quotes do not protect a comma |
| 0x005afb00 | `program_decode_operand_float` | `DecodeOperand__9C_programFPcRiRf` | 0x001b7320 | CONFIRMED | parse one operand as a float register or a literal |
| 0x005afbb0 | `program_decode_operand_int` | `DecodeOperandInt__9C_programFPcRiRi` | 0x001b7460 | CONFIRMED | parse one operand as a float register or an int literal |
| 0x005afc60 | `program_extract_quoted_string` | `ExtrudeString__9C_programFPc` | 0x001b7590 | CONFIRMED | unwrap a double-quoted script string literal |
| 0x005afca0 | `program_decode_let` | `DecodeLet__9C_programFRQ29C_program13S_instructionPc` | 0x001b7630 | CONFIRMED | compile a LET assignment into an S_instruction |
| 0x005afdd0 | `program_decode_if` | `DecodeIf__9C_programFRQ29C_program13S_instructionPc` | 0x001b7840 | CONFIRMED | compile an IF comparison into an S_instruction |
| 0x005afe70 | `program_decode_params` | `DecodeParams__9C_programFPcRQ29C_program13S_instruction` | 0x001b7970 | CONFIRMED | decode ONE script command's arguments into its S_instruction |
| 0x005b1b60 | `program_decode_instruction` | `DecodeInstruction__9C_programFPcRi` | 0x001b9e00 | CONFIRMED | map a script command NAME to its opcode (the result); the out parameter takes the number of characters compared (§1e) |
| 0x005ba6a0 | `program_compile` | `Compile__9C_programFPcbPiPi` | 0x001b9f80 | CONFIRMED | compile the source text into the instruction stream |
| 0x005ba9a0 | `program_get_float_reg` | `GetFloatReg__9C_programFi` | 0x001ba250 | CONFIRMED | read a float register |
| 0x005ba9c0 | `program_get_frame_reg` | `GetFrameReg__9C_programFi` | 0x001ba290 | CONFIRMED | read a frame register |
| 0x005ba9e0 | `program_get_actor_reg` | `GetActorReg__9C_programFi` | 0x001ba2d0 | CONFIRMED | read an actor register |
| 0x005baa00 | `program_set_float_reg` | `SetFloatReg__9C_programFif` | 0x001ba310 | CONFIRMED | write a float register |
| 0x005baa20 | `program_set_frame_reg` | `SetFrameReg__9C_programFiP9I3D_frame` | 0x001ba340 | CONFIRMED | write a frame register |
| 0x005baa40 | `program_set_actor_reg` | `SetActorReg__9C_programFiP7C_actor` | 0x001ba370 | CONFIRMED | write an actor register |
| 0x005baa60 | `program_next_command` | `NextCommand__9C_programFPc` | 0x001ba3a0 | CONFIRMED | advance the program counter, or jump to a label |
| 0x005baae0 | `program_call_subroutine` | `CallSubroutine__9C_programFv` | 0x001ba490 | CONFIRMED | run a standalone program from its first instruction to its end inside the call |
| 0x005bab20 | `program_leave_compact_block` | `LeaveCompactBlock__9C_programFb` | 0x001ba4d0 | CONFIRMED | jump out of a compact block |
| 0x005babd0 | `program_call_process` | `CallProcess__9C_programFUi` | 0x001ba5c0 | CONFIRMED | run this script program's instruction loop |
| 0x005bac10 | `program_clear_after_end` | `ClearAfterEnd__9C_programFv` | 0x001ba650 | CONFIRMED | pop one saved-context frame and restore its instructions, then switch the owner off |
| 0x005bacb0 | `program_set_event` | `SetEvent__9C_programFi` | 0x001ba750 | CONFIRMED | raise a script event on this C_program; false only while an event handler is still running |
| 0x005bad90 | `program_is_event_id` | `IsEventID__9C_programFiPi` | 0x001ba8d0 | CONFIRMED | does this program define this event? |
| 0x005bade0 | `program_invalidate_actor_reg` | `InvalidateActorReg__9C_programFP7C_actor` | 0x001ba950 | CONFIRMED | null every actor register holding a given actor |
| 0x005bae10 | `program_save_game_get_size` | `SaveGameGetSize__9C_programFv` | 0x001ba990 | CONFIRMED | savegame byte count for this C_program |
| 0x005bae90 | `program_save_game_save` | `SaveGameSave__9C_programFPPv` | 0x001baad0 | CONFIRMED | write this C_program to the savegame |
| 0x005bb020 | `program_save_game_load` | `SaveGameLoad__9C_programFPPv` | 0x001bad40 | CONFIRMED | read this C_program back from the savegame |
| 0x005bb2a0 | `program_find_actor_later` | `FindActorLater__9C_programFiUi` | 0x001bb060 | CONFIRMED | resolve an actor GUID into an actor register; the savegame does not use it, it stores names |
| 0x005bb2d0 | `program_process_command` | `Process__9C_programFUi` | 0x001bb0d0 | CONFIRMED | `C_program::Process`, the script VM's command executor |
| 0x005c9060 | `program_switch_light_map` | `SwitchLightMap__Q29C_program24S_help$4741C_program_cppFP9I3D_framei` | 0x001d29c0 | CONFIRMED | switch every lightmapped frame below a sector to one level, nested sectors left out; a recursive walk, a method of a helper struct local to the unit, its receiver is an `I3D_frame` |
| 0x005c9290 | `program_instructions_clear` | - | - | - | `this = +0x0c` empties the instruction vector, whose header it receives; the payloads are not freed; one callsite, the dispatcher (`call`) |
| 0x005c92c0 | `program_return_stack_back` | - | - | - | `this = +0x30` the top frame's address, from the return stack's header; no test for an empty stack; three callsites, the dispatcher (`return`, `event_use_cb` twice) |
| 0x005c92d0 | `program_return_stack_push` | - | - | - | `this = +0x30` pushes a frame onto the return stack, growing the vector; one callsite, the dispatcher (`gosub`); `program_set_event` pushes with `std_vector2_insert_at` |
| 0x005c9480 | `program_return_stack_pop` | - | - | - | `this = +0x30` drops the return stack's top frame; no test for an empty stack; one callsite, the dispatcher (`return`) |

### 3d. Free helpers

The unit's helpers that fall under no other doc's prefix; every one is called by `program_process_command` (§8). The unit's other functions are inline members of other classes, each documented by its owner.

| PC VA | PC name | PS2 twin | PS2 VA | Status | Role |
|---|---|---|---|---|---|
| 0x005c8020 | `matrix4_zero` | - | - | - | zero a 4x4 matrix |
| 0x005c8030 | `matrix4_invert_in_place` | - | - | - | invert a 4x4 matrix in place |
| 0x005c8060 | `quat_add` | - | - | - | add two quaternions componentwise |
| 0x005c80b0 | `quat_sub_w_add_xyz` | - | - | - | scalar difference, vector sum of two quaternions |
| 0x005c8100 | `quat_multiply_in` | - | - | - | multiply this quaternion by another, in place |
| 0x005c81f0 | `quat_scale_to` | - | - | - | scale a quaternion by a float into an output quaternion |
| 0x005c8240 | `quat_dot` | - | - | - | dot product of two quaternions, the second one by value |
| 0x005c8360 | `folded_get_ptr_0x90` | - | - | - | `lea eax,[ecx+0x90]; ret` 🔴 FOLDED SYMBOL - ONE address, TWO source-level accessors |
| 0x005c8ad0 | `cutscene_set_active` | - | - | - | set or clear the scripted-sequence suppression latch |
| 0x005c90d0 | `std_vector8_push_back` | - | - | - | append one 8-byte element to a std::vector, growing if needed |
| 0x005c94b0 | `std_vector8_insert_at` | - | - | - | generic `std::vector::insert(pos, count, value)` implementation for a stride-8 (8-byte element) vector triple at `receiver + 0x04 / +0x08 / +0x0c` |
| 0x005c96f0 | `stl_max_float_ptr` | `Max<f>__FRCfRCf` | 0x001571d0 | CONFIRMED | return a reference to the larger of two floats |
| 0x005c9710 | `stl_max_int_ptr` | - | - | - | generic 2-arg `std::max(int*, int*)` primitive |

## 4. The translation unit — one object file, two emission blocks

`.CRT$XCU` at `.data:0x00646224..0x0064622c` (the link-order table of dynamic initializers) puts
initializers at `0x005af290` and `0x005af2c0` — both immediately **before** the range, so they open
this unit — and the next one at `0x005c9720`, after it. **There is no initializer inside the range
at all.**

| span | what | count |
|---|---|---|
| `[0x005af2f0, 0x005c76fe)` | **block A** — the class's own methods, in PS2 source order | 37 defs |
| `[0x005c76fe, 0x005c7d94)` | **data** — `program_process_command`'s switch **jump table**, sitting inside `.text` | - |
| `[0x005c7da0, 0x005c8740)` | **block B** — out-of-line COMDAT inline members of *other* classes (§8) | 51 defs |

**0 phantom definitions.** A scan for function starts that the aggressive instruction finder invents
comes back clean here, and all 88 starts are 16-aligned; the three with no padding before them
(`0x005c8010`, `0x005c8530`, `0x005c85e0`) are preceded by a `ret` that lands exactly on the
boundary.

The jump table is why Ghidra's size for `program_process_command` (50 222 B) stops short of the
`int3` padding at `0x005c7d94` — nothing is missing from the function.

`C_program` sits at `C_entity+0xa9c` and at `C_detector+0x70` (§6a, §6d); the cross-build mapping
of the offset is in §10a.

## 5. The interpreter's runtime state — timing, the return stack, the register files

Every claim here is a body read of `program_process_command` plus the matching **load-time** arm —
`program_decode_params`, `program_decode_let`, `program_decode_if`,
`program_decode_operand_float` — which is the authority on the payload layout and on every operator
code.

**Timing.** `+0x24` is the milliseconds accumulated **on the current instruction**, not on the
program. `program_process_command` adds the frame delta to it on entry to *every* instruction;
`program_next_command` clears it whenever the pc moves. That single field is the whole timing
model: `WAIT` (case `0x4`) simply returns without advancing the pc while `+0x24` is below the
requested delay, so the same instruction re-evaluates next frame.

The `+0x28` / `+0x2c` pair exists so a suspended program does not lose that accumulation.
`program_set_event` snapshots `+0x24` into `+0x28` and the global game clock
(`C_game+0x2b0c`, `game_get_frame_time_ms`) into `+0x2c`; `RETURN` (case `0x3`) restores
`+0x24 = game_get_frame_time_ms() + (+0x28 - +0x2c)`, i.e. it **credits the wall time that
passed while the event handler ran**. A `wait` interrupted by an event therefore still expires
on schedule.

**The return stack** (`+0x34`..`+0x38`) holds **2-byte** frames, not pointers. One frame is a
packed `uint16`, its parts are `E_return_frame` (§2s):

| bits | mask | meaning |
|---|---|---|
| 0..13 | `0x3fff`, `RETURN_FRAME_PC_MASK` | the instruction index to resume at — written straight back into `pc` |
| 14 | `0x4000`, `RETURN_FRAME_LEAVE_BLOCK` | "leave the `{ }` block on return"; it also stands on frames pushed outside a block. `RETURN` calls `program_leave_compact_block(0)`; when that returns 0, no block was open, and `+0x24` is rebased as above. This is the bit `event_use_cb` (case `0x4a`) sets and clears on the top frame, and `program_set_event` sets it on every event frame it pushes. |
| 15 | `0x8000`, `RETURN_FRAME_EVENT` | `RETURN` invokes virtual `+0x24` (slot 9, `CallBack`) with 1 before popping. `program_set_event` calls the same slot with 0 when it raises an event and pushes the pc with both flags set, so every event frame carries bits 14 and 15; it **refuses to raise an event while any frame carries this bit** — that is how re-entrancy is prevented. |

**`event_use_cb` in an event handler.** Every event frame is pushed with bits 14 and 15 set, so
`event_use_cb 1` there restates the default and only `event_use_cb 0` changes what `RETURN` does:

| bit 14 | interrupted inside a `{ }` block | interrupted outside a block |
|---|---|---|
| set: the default, or `event_use_cb 1` | the block is left: back to `{` (the default and `{ up`), so it runs again, or forward to `}` (`{ down`) | the interrupted instruction resumes with the handler's run time credited, so a `wait` ends on schedule |
| clear: `event_use_cb 0` | the pc returns to the interrupted line inside the block | the interrupted instruction resumes with its timer at 0, so a `wait` starts its full delay again |

Neither value lets the handler itself be interrupted: while it runs, bit 15 of its frame makes
`program_set_event` refuse every event.

⚠️ **The 14-bit pc field caps a script at 16384 instructions.** Nothing checks it: `gosub`
stores `pc + 1` as 16 bits without a mask, so in a longer program the pc would set the flag bits of its
own frame, and `return` cuts the index to 14 bits. No shipped script comes near it: the longest are the
`GameInitEnd` scripts of `MISE15-MESTO` and `MISE19-MESTO` at about 600 lines, and a script
compiles to at most one instruction per line.

`GOSUB` (case `0x2`) pushes `pc + 1` with no flags and then falls **through** into the `GOTO`
body — the two commands share one implementation from the landing pad
`jump_to_label` onward.

**The three register files** are plain `count`/`base` pairs — `flt[]` `+0x48`/`+0x4c`, `frm[]`
`+0x50`/`+0x54`, `act[]` `+0x58`/`+0x5c` — sized by `dim_flt` / `dim_frm` / `dim_act` (cases
`0x7`, `0xb`, `0xc`). All three share one implementation shape and one zeroing loop
(`zero_registers`, which masks the count with `0x3fffffff`), and all three **only grow**: the
guard is `current_count < requested || requested == 0`, so a later `dim_*` with a smaller
non-zero argument is a complete no-op and the file keeps its size *and* its contents.

Every command that touches a register bounds-checks the index against the matching count
first, so a script that forgets its `dim_*` does not crash — the commands silently do nothing.

**Two payload conventions used across the whole dispatcher**, both settled at load time:

* **register-or-immediate.** An operand is a pair `(index, immediate)`. `index == -1` (or, in
  `IF`, any negative value) means "use the immediate". `program_decode_operand_float` writes
  the immediate with `crt_atof`, so **immediates are floats** (`S_script_operand.value`, §1b).
* **the empty string as a second form.** `GOTO`/`GOSUB` and `FINDFRAME` both take a name
  string and both give an empty name a different meaning. For `GOTO` it is a **computed
  jump**: `flt[label_reg]` is rounded (0.5 is added before `__ftol`), formatted with `"%i"` (the literal at
  `0x00647794`) into a 0x400-byte stack buffer, and that decimal string becomes the label
  name — which is why shipped scripts number their jump targets (`label 101` … `goto 101`).
  For `FINDFRAME` it means "bind the owning actor's own `I3D_frame`" and requires
  `act_state_owner` (`+0x44`) to be set; shipped scripts do use it (`FINDFRAME  0`).

**Operator codes — byte-read, not inferred.**

| `IF` (`program_decode_if`, in probe order) | code | `LET` (`program_decode_let`, in code order) | code |
|---|---|---|---|
| `<` | 1 | *(no operator)* → plain assignment, right index forced to `-1` | 0 |
| `>` | 2 | `+` | 1 |
| `=` | 3 | `-` | 2 |
| `!` | 4 | `*` | 3 |
| *(none of them)* → does not compile | - | `/` | 4 |

An `IF` without one of the four characters makes `program_decode_if` return false, and
`program_decode_params` then frees the payload: the line does not compile. The default arm of the
dispatcher's switch, which takes the FALSE label, is therefore never reached from script text. There
are no two-character operators: `<=` and `>=` compare with the literal 0, because the right side
`=b` is no number, and `!=` is taken as `=`, which is searched before `!`.

`IF`'s payload is `0x34` bytes: the two operand pairs, the code at `+0x10`, then **two 16-byte
label strings** copied by the caller to `+0x14` (the TRUE target, `yy`) and `+0x24` (the FALSE
target, `zz`) — each capped at 15 characters. The dispatcher's switch is written **inverted**:
each arm tests the *negation* and jumps to `false_label`, falling through to `true_label`
otherwise. That is what makes the shipped `if flt[0]=1,SKIP,-1` idiom read correctly.

The `-1` in that idiom is **not a sentinel**: it is a label name no `label` instruction
defines, and `program_next_command` falls back to a plain pc increment when its backwards scan
misses. "Continue on the next line" is an emergent property of a failed lookup.

`LET`'s payload is `0x18` bytes (6 dwords). Its text must begin `flt[`, and the operator probe
order is `+` `/` `*` `-`, so the **first** of those characters found wins — there is no
precedence and no parenthesis handling. Division guards `|right| >= 1e-08` and writes 0 rather
than faulting.

**One undocumented arm.** `rnd xx, yy` (case `0xa`) splits on `yy < 2`: the documented form
(`yy >= 2`) is `rand_range(yy)` = `rand() % yy`, an integer in `0..yy-1` stored as a float; but
`yy < 2` calls `rand_float()` and yields a **float from 0 to 1, both
included** (`rand()` times 1/32767, `0x0063b6f4`). The Mafia Script Data
Reference describes only the integer form.

### 5a. The three ways a script leaves its own instruction stream

`ctx_head` (`+0x40`) and `running` (`+0x64`) are two *different* mechanisms that both look like
"calling something".

**1. `gosub` / `return` — the RETURN STACK (`+0x34`).** Same instruction vector, different pc.
Documented above.

**2. `call <act_reg>` (case `0x12`) / `end` (case `0x6`) — the CONTEXT LIST (`+0x40`).** This
one swaps the *instruction vector itself* for another actor's script. The callee's vector comes from the actor's virtual slot 35
(`vtable+0x8c`), called twice: once as the guard (a null result skips the case and steps to the
next instruction) and once for the copy. Two classes fill the slot: `entity_get_program` returns
`C_entity+0xaa8` and `detector_get_program` `C_detector+0x7c`, each its `C_program`'s `+0x0c`
instruction-vector header (`vector_S_instruction *`); every other actor vtable the struct docs list keeps the base
`stub_ret0_args0_00477700`, so `call` on any other actor does nothing. `call` allocates a
**0x18-byte context frame** (`S_program_context`, §1k), saves `pc + 1` in its `saved_pc` and the
previous `ctx_head` in its `next` (so the list nests), copies every instruction of the current program into the frame's
own vector, publishes the frame, resets `pc` to 0, clears the live instruction vector and
pushes the callee's instructions in. `program_clear_after_end` — which `end` calls — is the
exact inverse: restore the frame's pc, empty the live vector, re-insert the saved
instructions, unlink and free.
⇒ `end` is therefore **not** unconditionally "stop": inside a `call` it is the return.

⚠️ **That return also switches the owner off.** The last step of `program_clear_after_end` sets the act
state of `act_state_owner` to `ACT_STATE_OFF`, with or without a saved context (`0x005bac94` ..
`0x005bac9f`). So the actor whose script used `call` is off as soon as the called script ends,
although its program was just restored. This is a static reading; no shipped script uses `call`.

The Mafia Script Data Reference records `call` only as *"function call ???"*.

⚠️ `callsubroutine "name"` (case `0x22`) is a THIRD thing and shares nothing with either: it
hands a script name to `mission_global_program_run` and returns. No context frame, no pc
change, no bounds check.

**3. `commandblock nn` (case `0x21`) — `running` (`+0x64`).** The entire case body is
`running = nn != 0`. That field is the interpreter loop's continue flag, so a command
block is literally "keep executing without giving the frame back", which is the Mafia Script Data
Reference's description (*code executed at the same time, as if it were a single command*) and the
reason that reference warns that a bad jump or an endless loop **inside** a block hangs the game
rather than just misbehaving. `return` also clears `+0x64` when `stop_on_return` (`+0x65`) is set,
so a subroutine can close a block it did not open.

### 5b. The owner fallback and fade rates

* **A fallback to the script's own actor.** `frm_seton`, `act_setstate`, `detector_issignal`,
  `detector_setsignal` and `playsound` all *start* from `act_state_owner` (`+0x44`) and only
  override it when the register index is valid. In those commands a bad index does **not**
  no-op — it targets the script's own actor. `door_lock`, `frm_ison`, `frm_linkto`,
  `getsoundtime` and the rest have no such fallback and do no-op. Which behaviour a command
  has is not guessable from its name; check the case.
* **Fades are stored as a RATE, not a duration.** `playsound`'s `+0x50` and
  `playsoundstop`'s `fade_rate` are floats that the *decoder* inverts (`x > 1.0 -> 1/x`), so a
  script writes seconds and the engine stores a per-unit rate. `playsoundstop` reads its number with
  `crt_atoi` first, so a fraction is lost there. A zero is replaced at dispatch
  time by `0x3a83126f` = `1e-3f` rather than passed through.

### 5c. `compact_dir`, and two more payload conventions

**`+0x66` / `+0x67` are written by exactly two cases and nothing else.** `{` (case `0x45`) stores
`in_compact_block = 1` and `compact_dir` from the payload; `}` (case `0x46`) zeroes both. So
`compact_dir` never survives its block, and a stray `}` clears bytes that are zero.

🔑 **The `compact_dir` values are BYTE-READ from the load-time arm, not inferred.** The block may
carry one optional keyword, matched with `strnicmp`:

| written in the script | `compact_dir` |
|---|---|
| `{` (no keyword) | `COMPACT_DIR_NONE` (0) |
| `{ up` | `COMPACT_DIR_UP` (1) |
| `{ down` | `COMPACT_DIR_DOWN` (2) |
| `{ <anything else>` | `COMPACT_DIR_NONE` (0) |

These are the `up` / `down` that the Mafia Script Data Reference describes only as "adjusting where
a subprogram returns to in the main program". `program_leave_compact_block` moves the pc to the edge
of the block in that direction and stops on the edge instruction itself: back to the `{`, so the
block runs again, or forward to the `}`.

**Two further conventions, both of which change how a case must be read:**

* **An out-of-range register index can be a deliberate ARGUMENT, not a failure.** `garage_addcar`
  (`0x58`) and `garage_delcar` (`0x5a`) fall back to *the car the player is sitting in* when the
  `act[]` index is out of range, so `garage_addcar -1` is the documented way to say "this car".
  `human_looktoactor` (`0x51`) and `human_looktoframe` (`0x52`) use the same shape to mean *reset*:
  the load-time arm defaults the target to `-1`, and the dispatch arm routes an out-of-range target
  to `human_pose_null_rotate`. This is distinct from the §5b owner fallback — here the
  out-of-range value selects a **different behaviour**, not a different target.
* **Several commands take more arguments than the Mafia Script Data Reference documents.** The
  load-time arm is the authority on arity, and three cases accept arguments the reference does not
  list at all: `getactorsdist` (`0x38`) has a 4th argument that negates the distance when the second
  actor is dead; `human_unlinkfromhand` (`0x56`) takes up to five and, with a weapon id, *drops a
  pickable weapon* rather than merely unlinking; `person_playanim` (`0x5f`) takes a `SIMPLE` keyword
  and a trailing bool. Read the decoder arm before trusting an argument count.

### 5d. The payload as mutable state, and the event-target idiom

**🔑 A case may write back into its own payload, so an instruction can carry state between
executions.** Three instances:

* `human_talk` (case `0x83`) reserves `argv[3]`, initialised to `-1` by the load-time arm, and
  stores the live **speech channel** there. Its two arms are selected by that slot: `-1` means
  "start speaking and block", anything else means "check whether the channel is still busy".
  It resets the slot on the way out, so the instruction is reusable.
* `setaipriority` (case `0x47`) clamps its float argument **in place**, so a value outside
  0..100 is permanently clamped for that instruction after its first execution.
* `human_unlinkfromhand` and `createweaponfromframe` (cases `0x56`/`0x57`) read optional
  payload slots the load-time arm defaulted, which is the read-only half of the same idea.

⇒ Do not assume a case body only reads its payload. Check for writes before describing an
instruction as stateless — it changes what a second execution does.

**The event-target idiom, shared verbatim by three cases.** `settimeoutevent` (`0x6f`),
`setplayerfireevent` (`0x72`) and `setplayerhornevent` (`0x74`) all take an *actor* register and
convert it to a **`C_program` pointer** before storing it:

| the named actor's kind | what is stored |
|---|---|
| 5 (`C_detector`) | actor `+0x70` |
| 0x1b (`C_entity`) | actor `+0xa9c` |
| anything else | nothing — the case breaks |
| guard failed, or a null `act[]` slot | the pair `(0, 0)`, which **clears** a registration: the command's own one for `settimeoutevent` and `setplayerfireevent`, the FIRE one for `setplayerhornevent`, whose arm jumps into the code of `setplayerfireevent` (`0x005bf792`) |

Those are the two `C_program` sub-object offsets §1 and `structs/entity.md` §4 record. The last
row is the part worth remembering: pointing `settimeoutevent` or `setplayerfireevent` at an invalid actor does
not leave the registration alone, it **removes** it. The horn event cannot be cleared by a script.

### 5e. The math register conventions and two payload rules

The `VECT_*` / `MATRIX_*` / `QUAT_*` / `FRM_*` families are where the script language's *typed* use
of the flat `flt[]` pool becomes visible.

🔑 **THE MATH TYPES ARE RUNS OF `flt[]` SLOTS, AND THE BOUNDS CHECK STATES THE WIDTH.** Every case
in those families validates its operand as

| type | slots | the guard the case emits |
|---|---:|---|
| scalar | 1 | `idx < flt_count` |
| vector | 3 | `idx + 2 < flt_count` |
| quaternion | 4 | `idx + 3 < flt_count` |
| matrix | 16 | `idx + 0xf < flt_count` |

That is worth stating as a convention rather than per case, because it is how an operand's TYPE is
recovered for the ~20 commands the Mafia Script Data Reference marks `???` with no argument list at
all — the guard is the type declaration. It also independently confirms that reference's
"3 / 4 variables in total" wording for the commands it does document, read off the binary instead of
the reference.

🔑 **THE `-1` IMMEDIATE SENTINEL.** Seven cases accept EITHER a literal or an `flt[]` index in one
operand and mark the literal case by storing `-1` in the index slot: `vect_mul_scl` (`0x103`),
`quat_mul_scl` (`0x11b`), `weather_setparam` (`0xcf`), `sound_setvolume` (`0x140`),
`camera_setfov` (`0x160`), `car_setactlevel` (`0x165`) and `frm_getchild` (`0x16f`). It is a
decoder-wide convention, not a per-family accident. Ghidra renders the float-typed compare
against `0xffffffff` as `== -NAN`; it is the integer `-1`. Note this is a *different* sentinel from
the project-wide `666` "none/unset" value.

🔑 **THE REGISTER OPERAND CAN BE THE LAST PAYLOAD SLOT.** When a command's leading arguments are
float immediates, the load-time decoder emits the immediates first and the register index after
them. `vect_set ww, xx, yy, zz` reads its OUTPUT index from `argv[3]` and the three components
from `argv[0..2]`; `car_setprojector ww, xx, yy, zz` reads its ACTOR index from `argv[3]` the same
way; `stream_fadevol`'s index is `argv[2]`. ⇒ **Never infer payload order from the written argument
order** — read the case. It is a decoder rule, not a per-command accident.

**Two unit conventions that disagree inside one family.** `math_cos` / `math_sin` (`0xf0` / `0xf1`)
take DEGREES — they multiply by `0.017453292` = pi/180 before calling the primitive — and
`getangleactortoactor` (`0xd3`) returns degrees, so the two compose. But `vect_angleto` (`0x10d`)
calls the *same* `S_vector::AngleTo` helper as `getangleactortoactor` and does NOT convert, so it
yields RADIANS. One primitive, two units, no marker in either command name. `quat_make`, `quat_setdir`
and `quat_extract` use radians too.

**The remote-register family (`0xe2`..`0xe7`) reuses the event-target receiver idiom** of §5d:
the target actor is converted to a `C_program *` by kind — kind 5 (`C_detector`) at `+0x70`, kind
`0x1b` (`C_entity`) at `+0xa9c`. Both kind arms render identically in the decompiler because the
only difference between them is the hidden `this` adjustment. `setplayerwfallevent` (`0x128`) is the
family's fourth event registrar and clears the registration by storing `(0, 0)` on a failed guard,
exactly as the other three do.

### 5f. The two ways a case can block the script

🔑 **A CASE CAN REFUSE TO ADVANCE THE INSTRUCTION POINTER.** Almost every case ends in `break`,
which lets `program_process_command` advance the pc. Two cases instead restore the exception
list and **`return` from the dispatcher**, so the SAME instruction is re-executed next frame:

| case | command | blocks while |
|---|---|---|
| `0x170` | `human_waittoready` | `entity_is_tickable` is false for the named character |
| `0x17b` | `group_disband` | its phase counter is 0 or 1 (see below) |

This is a third control-flow mechanism alongside the return stack, the context list and
`callsubroutine` (§5a). It is also fail-safe in both cases: a guard failure `break`s normally,
so a bad argument does not hang the script — only a valid but still-busy target waits.

🥇 **`group_disband` is the most developed instance of the payload-as-mutable-state idiom**
(§5d). `argv[1]` holds a phase counter and `argv[2]` a saved vehicle handle, both written back
into the instruction's own payload, so one script instruction runs a three-phase wind-down one phase
per frame: freeze the members and record the fight vehicle, wait until every member is accounted
for, then per member clear the AI logs, re-init sensors and visibility logs, clear the action
manager, un-suspend the state switcher, leave the fight party and hand the actor back to `ai_groups`.
Disbanding is a supervised drain, not an event.

⚠️ **Two cases pass their argument in a register Ghidra does not render** — `taxidriver_enable`
(`0x16a`) and `npc_shutup` (`0x175`) both read the payload and then call a setter that appears to
take no argument. The payload IS the argument: it is passed in ECX as the `__thiscall` receiver,
which the decompiler drops from the call it renders. A third, `pumper_canwork` (`0x17a`), validates
its SECOND payload slot and never validates the first for the same reason.

All 375 case labels carry a body docblock in the decomp.

### 5g. Where the source text comes from

`program_load_source_code` is the only reader of a stored program. A stored program is one record
of a `C_chunk`: a version byte, the length-prefixed `program_name`, then the length-prefixed
`source_text`, which in the shipped records runs to the end of its chunk. Its five callers reach it
in these records:

| file | record | caller | where the program lives |
|---|---|---|---|
| `missions\<mission>\scene2.bin` | chunk `0xAE50`, one `0xAE51` per program | `mission_open_bin` | a standalone `C_program` in `C_mission.global_programs` (`structs/mission.md`) |
| `missions\<mission>\scene2.bin` | the `0xAE24` LoadData of an `0xAE21` object definition | `entity_load_data` (kind `0x1b`), `detector_load_data` (kind 5), through the actor's LoadData slot | the actor's own program, `C_entity+0xa9c` or `C_detector+0x70` |
| `diff\<name>.chg` | chunk `200`, one actor record | `entity_load_data`, `detector_load_data`, through the LoadData slot `game_load_differences` calls | the actor's own program, as above |
| `diff\<name>.chg` | chunk `500`, a run of program records | `game_load_differences` | a standalone `C_program`, compiled at once by `program_init` and kept in `C_game.global_programs` (`structs/game.md`) |
| `system\taxi_pas.dat` | the whole file, one program record | `pedestrian_wave_at_taxi` | the program of the taxi passenger it creates (`structs/pedestrian.md`) |

**`taxi_pas.dat` is a template, not a finished script.** The taxi passenger is placed in no scene:
`pedestrian_wave_at_taxi` builds a new `C_entity` from a traffic pedestrian when a cab stops for it,
in any mission with traffic. The text it loads holds `%s` / `%i` placeholders, which it fills with
`crt_sprintf` (two frame names, one of them a random entry of `C_game.taxi_points`, three float
values and the timer arguments) before it hands the result to `program_set_source_code`. A script
stored in a scene could not carry those values.

**The `.chg` files.** `game_load_differences` opens `diff\<name>` below the game directory (the
format string `diff\%s`) and requires the chunk id `0x4d2`. Two callers name the file: the
`loaddifferences` command and `race_winners_replay_begin`, with `difrace.chg` after a single race
and `difracech.chg` after a championship. A chunk-`200` record of kind 2 is created as a kind-`0x1b`
actor but read with `human_load_data`, so it carries no program. The shipped `difrace.chg` holds 53
frame records (chunk `100`, frames named `FMV...`), 14 actor records (11 of kind 2, 3 of kind 4)
and one chunk-`500` program, `LinkPohar`: inside a `commandblock` it links the trophy frames
`FMVpohar_linked` and `FMVpoharSilver` to the left hands of `FMVZavodFMV` and `FMVZavodFMV2` and
places them with `frm_setpos` / `frm_setrot`.

### 5h. The argument groups of `program_decode_params`

Commands whose arguments have the same shape share one arm. `g_program_param_group` (`0x005b19b8`, one byte
per opcode, 391 bytes) gives the group of an opcode, the jump table `0x005b18c0` the arm of the group; the
`case` numbers of `program_decode_params` are groups, not opcodes. A wrong number of arguments is refused
before the payload is allocated. The words of a payload are not always in the order of the text: where
numbers and indexes mix, the floats mostly stand first. Behind a payload the table names what a missing
argument leaves; the arms' docblocks in the decomp list the commands of every group.

| Group | Commands | Arguments | Payload |
|---|---|---|---|
| `0x00` | `LABEL` | 1 | `char[32]` |
| `0x01` | `GOTO`, `GOSUB` | 1 | `S_program_goto_payload` (§1m) |
| `0x02` | 39 commands | 0 .. any | - |
| `0x03` | `WAIT`, `SETMISSIONNUMBER`, `CAMERA_SETFOV`, `FREERIDE_SCORESET`, `FREERIDE_SCOREADD`, `POLICE_SPEED_FACTOR` | 1 | `S_script_operand` (§1b) |
| `0x04` | 99 commands | 1 | `int32_t` |
| `0x05` | `LET` | 1 | `S_let_payload` (§1c) |
| `0x06` | `IF` | 3 | `S_if_payload` (§1d) |
| `0x07` | 123 commands | 2 | `int32_t[2]` |
| `0x08` | `FINDFRAME`, `FINDACTOR`, `RECADDACTOR` | 1 .. 2 | `S_program_find_frame_payload` (§1n); `name` `""` |
| `0x09` | `IFFLTINRANGE` | 4 | `S_program_if_flt_in_range_payload` (§1o) |
| `0x0a` | `PLAYSOUND` | 4 .. 6 | `S_program_play_sound_payload` (§1f) |
| `0x0b` | `PLAYSOUNDSTOP` | 1 .. 2 | `S_program_play_sound_stop_payload` (§1p); `fade_rate` 0.0 |
| `0x0c` | `ACT_SETSTATE` | 2 | `S_program_act_set_state_payload` (§1q) |
| `0x0d` | `DETECTOR_ISSIGNAL` | 3 | `S_program_detector_is_signal_payload` (§1r) |
| `0x0e` | `DETECTOR_INRANGE`, `DOOR_SETOPENPOSE`, `CAR_SETSPEED` | 2 | `S_program_detector_in_range_payload` (§1s) |
| `0x0f` | `DETECTOR_WAITFORUSE` | 0 .. 2 | `S_program_detector_wait_for_use_payload` (§1ak); 0, 0 |
| `0x10` | `CALLSUBROUTINE`, `RECLOAD`, `RECLOADFULL`, `LOADCOLLTREE`, `PRELOADMODEL`, `LOADDIFFERENCES`, `POLICEMANAGER_ADD`, `POLICEMANAGER_DEL`, `SETTRAFFSECTORSND` | 1 | `char[48]`; `unknown` for a text without quotes |
| `0x11` | `SOUNDFADE`, `STREAM_FADEVOL`, `CREATE_PHYSICALOBJECT` | 4 | `S_program_sound_fade_payload` (§1t) |
| `0x12` | `ENDOFMISSION` | 2 .. 3 | `S_program_end_of_mission_payload` (§1u); `sound_name` `""` |
| `0x13` | `EXPLOSION`, `POLICEMANAGER_SETSPEED`, `CAMERA_SETRANGE` | 2 | `float[2]` |
| `0x14` | `TIMERON`, `HUMAN_ADDWEAPON`, `RACING_MISSION6_INIT`, `QUAT_SLERP` | 4 | `int32_t[4]` |
| `0x15` | `CHANGE_MISSION` | 3 | `S_program_change_mission_payload` (§1v) |
| `0x16` | `CAMERA_SETSWING`, `POLICE_SUPPORT` | 3 | `S_program_camera_set_swing_payload` (§1w) |
| `0x17` | `AIRPLANE_START`, `CAR_SETDOOROPEN` | 3 | `S_program_airplane_start_payload` (§1x) |
| `0x18` | `GETACTORSDIST` | 3 .. 4 | `int32_t[4]`; the 4th 0 |
| `0x19` | 25 commands | 3 | `int32_t[3]` |
| `0x1a` | `{` | 0 .. 1 | `S_program_block_payload` (§1g) |
| `0x1b` | `SETAIPRIORITY` | 1 | `float` |
| `0x1c` | `EVENT` | 1 .. 2 | `S_program_event_payload` (§1l); `action_code` 0 |
| `0x1d` | `SETEVENT` | 3 | `S_program_set_event_payload` (§1y) |
| `0x1e` | `ENEMY_CHANGEANIM` | 1 .. 2 | `S_program_enemy_change_anim_payload` (§1h); `new_name` `""` |
| `0x1f` | `HUMAN_CHANGEANIM` | 2 .. 3 | `S_program_human_change_anim_payload` (§1i); `new_name` `""` |
| `0x20` | `HUMAN_LOOKTOACTOR`, `HUMAN_LOOKTOFRAME` | 1 .. 3 | `int32_t[3]`; -1, 0 |
| `0x21` | `HUMAN_LINKTOHAND` | 2 .. 4 | `int32_t[4]`; 0, 0 |
| `0x22` | `HUMAN_UNLINKFROMHAND` | 2 .. 5 | `int32_t[5]`; 0, 0, 0 |
| `0x23` | `CREATEWEAPONFROMFRAME` | 2 .. 4 | `int32_t[4]`; 0, 0 |
| `0x24` | `GARAGE_ADDCARIDX` | 1 .. 3 | `int32_t[3]`; 0, 0 |
| `0x25` | `PERSON_PLAYANIM` | 2 .. 5 | `S_program_play_anim_payload` (§1j); -1, false, true |
| `0x26` | `COMPAREOWNERWITHEX` | 4 | `S_program_compare_owner_with_ex_payload` (§1z) |
| `0x27` | `HUMAN_SETPROPERTY` | 3 | `S_program_human_set_property_payload` (§1aa) |
| `0x28` | `HUMAN_GETPROPERTY` | 3 | the first 0xc bytes of the same record |
| `0x29` | `GARAGE_ENABLESTEAL`, `FREERIDE_ENABLECAR` | 1 | `char`, upper case |
| `0x2a` | `EMITPARTICLE` | 2 .. 3 | `int32_t[3]`; -1 |
| `0x2b` | `FINDNEARACTOR` | 3 | `S_program_find_near_actor_payload` (§1ab) |
| `0x2c` | `MODEL_PLAYANIM`, `MODEL_CREATE`, `HUMAN_CHANGEMODEL`, `FUCKINGBOX_ADD`, `FUCKINGBOX_ADD_DEST`, `STREAM_CREATE` | 2 | `S_program_model_play_anim_payload` (§1ac) |
| `0x2d` | `AUTOSAVEGAME`, `AUTOSAVEGAMEFULL` | 1 .. 2 | `int32_t[2]`; 500 |
| `0x2e` | `HUMAN_TALK` | 2 .. 3 | `int32_t[4]`; the 3rd 0; the 4th is run-time state, -1 |
| `0x2f` | `POLICEMANAGER_ON` | 0 .. 2 | `int32_t[2]`; 980000, 0 |
| `0x30` | `POLICEMANAGER_FORCEARREST` | 2 .. 3 | `int32_t[3]`; 0 |
| `0x31` | `HUMAN_SETFIRETARGET` | 1 .. 2 | `int32_t[2]`; -1 |
| `0x32` | `GET_PM_STATE` | 3 | `int32_t[3]`; the 3rd is `1 << x`, x limited to 0 .. 12 |
| `0x33` | `CAR_SETPROJECTOR`, `VECT_SET` | 4 | `S_program_car_set_projector_payload` (§1ad) |
| `0x34` | `WEATHER_SETPARAM` | 2 | `S_program_weather_set_param_payload` (§1ae) |
| `0x35` | `HUMAN_HAVEBOX` | 2 .. 3 | `int32_t[3]`; -1 |
| `0x36` | `ZATMYSE` | 1 .. 2 | `int32_t[2]`; 500 |
| `0x37` | `VECT_MUL_SCL`, `QUAT_MUL_SCL`, `SOUND_SETVOLUME`, `CAR_SETACTLEVEL`, `FRM_GETCHILD` | 2 | `S_program_vect_mul_scl_payload` (§1ag) |
| `0x38` | `COLL_TESTLINE` | 5 | `int32_t[5]` |
| `0x39` | `CTRL_READ`, `CTRL_READEX` | 2 | `int32_t[2]`; -1 for an unknown name |
| `0x3a` | `SETNPCKILLEVENT` | 3 | `S_program_set_npc_kill_event_payload` (§1ah) |
| `0x3b` | `HUMAN_THROWGRENADE` | 3 | `S_program_human_throw_grenade_payload` (§1ai) |
| `0x3c` | `GROUP_DISBAND` | 1 | `S_program_group_disband_payload` (§1aj) |
| `0x3d` | `BEEP`, `DEBUG_TEXT`, `[BREAK]`, `[DEBUG_ME]`, `[DEBUG_STOP]`, `DEBUG_GETFRAMEINFO`, `[DAN_DEBUG]` | - | no arm: the line does not compile |

Labels are refused above 15 characters. A quoted name and the name of `LABEL` are copied into their 32, 48 or 64
bytes without a length check; the longest shipped text has 48 characters in a 64-byte buffer.

## 6. The `C_program` base vtable

### 6a. Slot map — `.rdata 0x0063b45c`

Ordered by slot. A **thunk** row means the slot is a `C_entity` override reached through the
adjustor stub; a **direct** row means the target is the class's own code.

| slot | PC target | kind | what it is |
|---|---|---|---|
| 0 | `program_base_thunk_entity_scalar_deleting_dtor` → `entity_scalar_deleting_dtor` | thunk | destructor |
| 1 | **`program_save_source_code`** | **direct** | the ONE virtual `C_entity` does not override — `C_program`'s own `SaveSourceCode` |
| 2 | `program_base_thunk_entity_save_game_get_size` → `entity_save_game_get_size` | thunk | savegame sizing |
| 3 | `program_base_thunk_entity_save_game_save` → `entity_save_game_save` | thunk | savegame write |
| 4 | `program_base_thunk_entity_save_game_load` → `entity_save_game_load` | thunk | savegame read |
| 5 | `entity_script_decode_params` | override | parses a command's argument TEXT into a typed `S_instruction` |
| 6 | `entity_script_decode_instruction` | override | maps a command NAME to its opcode |
| 7 | `entity_process_command` | override | **`C_entity::Process`** — executes one command |
| 8 | `entity_script_format_command` | override | renders a command back to text |
| 9 | `entity_script_callback` | override | `CallBack`: `program_set_event` calls it with `CB_ACTION_EVENT_ENTERED` (§2l) when it raises an event, `RETURN` with `CB_ACTION_EVENT_LEFT` when it pops a frame carrying bit `0x8000` |

The table has ten slots; the dword after slot 9 is 0.

`program_compile` confirms this slot map from the other end: it calls `vtable+0x14` for the
parameters and `vtable+0x18` for the opcode — slots 5 and 6. The slot-1 pairing is corroborated
across builds in §10g.

### 6b. Why slots 0/2/3/4 are thunked and 5–9 are not

Slots 0 and 2–4 are virtuals **declared on the C_entity side**, so their implementations expect
the `C_entity` `this` and need the `−0xa9c` adjustment. Slots 5–9 are virtuals **declared on
`C_program`**, so MSVC compiled C_entity's overrides to take the `C_program` sub-object pointer
directly and adjust internally.

### 6c. The four thunks are real definitions

Each was screened the way a suspected decompiler-invented stub is screened — alignment, the padding
before the start, datarefs and direct callers: all four are 16-byte aligned, preceded by `cc`
padding, and carry one dataref each (their vtable slot) with zero direct `E8` callers.

### 6d. The standalone vtable is a DIFFERENT table

`program_ctor` installs **`g_program_vt`** (`0x0063eab0`) and `program_dtor` restores it. That is
the vtable of a *standalone* `C_program`, the kind `mission_open_bin` and `game_load_differences`
build. The table in §6a (`0x0063b45c`) is the *base sub-object* vtable inside a `C_entity`, and a
finished `C_detector` has a third one for its program at `+0x70`, `0x0063c0a4`: its slots 5 and 6
are the forwarders `detector_program_decode_params` and `detector_program_decode_instruction`, its slot 7
is `detector_program_process` (`structs/detector.md` §4a). Three tables, one class, different
embeddings. The slots of `g_program_vt`:

| slot | PC target | what it is |
|---|---|---|
| 0 | `program_scalar_deleting_dtor` | destructor |
| 1 | `program_save_source_code` | `SaveSourceCode` |
| 2 | `program_save_game_get_size` | savegame sizing |
| 3 | `program_save_game_save` | savegame write |
| 4 | `program_save_game_load` | savegame read |
| 5 | `program_decode_params` | parses a command's argument text |
| 6 | `program_decode_instruction` | maps a command name to its opcode |
| 7 | `program_process_command` | executes one command |
| 8 | `stub_noop_args8_0060b1a0` | `DecompileCommand`: `ret 8`, a shared empty stub |
| 9 | `stub_noop_args4_004776f0` | `CallBack`: `ret 4`, a shared empty stub |

In a standalone program slots 8 and 9 return at once. The table has ten slots, like §6a's.

## 7. `Process` — the one place two classes are easy to confuse

| | PC | PS2 | size | reached how |
|---|---|---|---|---|
| base | **`program_process_command`** | `Process__9C_programFUi` | PC 50 222 B / PS2 95 704 B | direct call, 2 PC callsites |
| override | `entity_process_command` | `Process__8C_entityFUi` | 22 332 B (PS2) | vtable slot 7 / `@3056@Process` |

`program_process_command` is the giant opcode `switch` the whole `script-mapping/` corpus
documents, decompiled in full with 375 command arms; its switch jump table occupies `[0x005c76fe, 0x005c7d94)` in `.text`.

🔑 **51 of the functions in block B exist because of it.** Every out-of-line inline member in §8
has `program_process_command` among its callers — that is what makes block B one object file with
block A.

The twin is graded per command arm: the two dispatchers' arms are joined by command name and
compared call by call (§10h).

## 8. Block B — the out-of-line inline tail `[0x005c7da0, 0x005c9720)`

51 tiny COMDAT inline members that belong to **other** classes and were emitted into this object
file because `program_process_command` is where they were used. They are the first block of the
tail; the band runs to `0x005c9720` (§8c).

**How ownership is established here, and why callers do not establish it.** Header inlines are
always COMDAT, so this is exactly the population that identical-COMDAT folding merges: a body that
occurs exactly once image-wide is the *signature* of a folded body, not evidence that nothing
folded. One member of this band, `folded_get_ptr_0x90`, is a proven fold, and the address
`0x004253a0` (`folded_get_dword_0x10`) serves both `C_actor::GetKind` and `C_mission::GetScene`.
A caller set confined to one translation unit therefore does not prove ownership — and in fact
**10 of the 51 have callers elsewhere**: `mission_open_bin` calls seven of them (17 of
`i3d_frame_get_type_ptr`'s 41 callsites) and `game_init` calls three. The conclusion that this is
the `C_program` object file's inline tail rests on the `.CRT$XCU` boundary (§4), not on the caller
sets.

**Census of all 51**, by disassembling each callsite's ECX receiver, scanning `.rdata`/`.data` for
each address as a pointer, and byte-searching `.text` for each body and for `E9` tail-jumps to it:
no fold beyond `folded_get_ptr_0x90`, **0 datarefs** across all 51, 0 `E9` referrers, and 49 of 51
bodies byte-unique. **17 receivers are an immediate or a global load**; the other 34 are a register,
and following each register one step further back resolves every one of them. Inside
`program_process_command` the register is loaded from one of the VM's register files — `flt[]` at
`C_program+0x48`, `frm[]` at `+0x50`, `act[]` at `+0x58` (`ebp` is the `C_program` throughout the
dispatcher) — or is the return of `folded_get_dword_0x68` (an actor's frame),
`folded_get_dword_0x10` on `g_act_mission` (the scene), `i3d_frame_get_parent_ptr`,
`operator_new` or `mission_create_actor`; in `mission_open_bin` it is a frame from the frame map
or the deferred frame list.

| receiver | basis | functions |
|---|---|---|
| `hud_state` `0x00658330` (`G_IndicatorsClass`) | byte-proven | `hud_set_element_flags`, `hud_hide_element`, `hud_element_is_visible`, `hud_push_element_flags`, `hud_pop_element_flags`, `hud_set_police_wanted_bar` |
| an `S_matrix` / `S_quat` living in the script `flt[]` register file | `lea [base + idx*4]` with `base = C_program+0x48`; `matrix4_invert_in_place` takes its matrix as a stack argument, a `flt[]` span or a stack-local matrix | `matrix4_zero`, `matrix4_invert_in_place`, `quat_add`, `quat_sub_w_add_xyz`, `quat_multiply_in`, `quat_scale_to`, `quat_dot` |
| `g_racing` `0x006f958c` (`C_racing`) | byte-proven | `racing_get_racer_array_ptr`, `racing_get_racer_count` |
| `g_cache_base_block` `0x006efd80` | byte-proven | `cache_base_block_is_loaded` |
| an `I3D_frame` from the VM's frame register file | `C_program+0x50`, `folded_get_dword_0x68`, `i3d_frame_get_parent_ptr`, the frame map of `mission_open_bin` ¹ | `i3d_frame_get_type_ptr`, `i3d_frame_set_position_xyz_ptrs`, `i3d_frame_set_scale`, `folded_get_ptr_0x90` (its `I3D_frame::GetScale` role), `i3d_frame_get_rotation_ptr`, `i3d_frame_get_world_rotation_quat`, `i3d_frame_get_scaled_rot_matrix_ptr`, `i3d_frame_is_on`, `i3d_frame_get_name`, `i3d_frame_get_tag_ptr`, `i3d_frame_get_mesh_object_ptr`, `i3d_lit_object_get_level_ptr`, `i3d_frame_get_model_name` |
| the `I3D_scene` at `*(g_act_mission + 0x10)` | the return of `folded_get_dword_0x10` on `g_act_mission` | `i3d_scene_get_active_camera_ptr`, `i3d_scene_set_frame_sector_pos` |
| a `C_actor` from the VM's actor register file | `C_program+0x58` | `actor_set_cached_world_pos` |
| `g_act_mission` `0x0065115c` (`C_mission`) | byte-proven | the seven `mission_*` accessors (§8a) |

¹ `folded_get_ptr_0x90` is the exception in that row: it is the band's one proven fold.
`i3d_frame_get_type_ptr` shares its 7 bytes (`lea eax,[ecx+0x110]; ret`) with
`net_session_settings_addr` (`0x00597710`), an unfolded surviving pair.

🔑 **The script VM keeps matrices and quaternions in the `flt[]` register file.** `matrix4_zero`'s
caller bound-checks `i + 0xf < float_reg_count` — sixteen consecutive registers — and the five
quaternion helpers take spans of four. That is what these math inlines are doing in a script VM.

### 8a. How a block-B member gets its name

Each is reached from exactly one arm of `program_process_command`'s switch. Decoding that arm names
the field, because the command's meaning is documented — `basic/artifacts/script-opcode-dispatch.md`
holds the command map and `script-mapping/artifacts/opcodes-verified.md` the per-command
documentation — and the PS2 build's inlined arm supplies the second body (§10g). A full command↔case
map is not required; only the arms that reach the member.

That is why these accessors carry FIELD names rather than offset names, among them these sixteen:
`i3d_frame_get_child_count_ptr` (`0x005c8530`),
`i3d_animation_set_set_default_options` (`0x005c8540`), `i3d_camera_get_fov_ptr` (`0x005c85a0`),
`i3d_scene_get_primary_sector_ptr` (`0x005c85f0`), `i3d_sound_get_volume_ptr` (`0x005c8630`),
`mission_get_actor_list` (`0x005c8640`), `mission_get_particle_manager` (`0x005c8650`),
`mission_set_next_mission_number` / `mission_get_mission_number` /
`mission_commit_next_mission_number` (`0x005c8660`/`0x005c8670`/`0x005c8680`),
`mission_set_frame_skip_count` / `mission_get_frame_skip_count` (`0x005c8690`/`0x005c86a0`),
`using_object_record_ctor` (`0x005c86b0`, the constructor of an `operator_new(0x38)` object; it
zeroes `+0x10` and `+0x18..+0x34`, deliberately skipping `+0x14`), `actor_get_class_id`
(`0x005c86e0`), `actor_get_direction` (`0x005c8710`) and `actor_mark_created_at_runtime`
(`0x005c8730`).

### 8b. The four members reached through the LS3D visual chain

`i3d_face_group_get_material_ptr` (`0x005c8550`, `return this+4`),
`i3d_mesh_level_get_face_group_count_ptr` (`0x005c8560`, `+0x18`) and
`i3d_mesh_object_get_lod_count_ptr` (`0x005c8570`, `+8`) have one callsite each, in the chain
`frame → visual (+0x1e0) → +8 → vtbl[1] → +0x18 → vtbl[0x11] → +4` of the `STREAM_CONNECT` arm,
which crosses two LS3D classes. Two independent levers name every hop:

1. **A second PC consumer of the identical chain.** `glass_shatter_cut_mesh` walks
   `frame+0x1e0 -> vt[1](0) -> vt[5](0) -> [+4]` exactly as the `STREAM_CONNECT` arm does,
   and its twin is CONFIRMED (§10g).
2. **The loop bounds.** At `0x004fc8fd` each of the two counts is the bound of the indexed
   getter loop it guards, which is what a count is.

`i3d_animation_set_set_default_options` (`0x005c8540`) is named from its receiver instead: its ECX
is `[esp+0x4c]`, the OUT slot of `i3d_cache_anim_create`, whose twin's mangled name spells the type
(§10g). Its single callsite is cross-block, so the receiver census alone yields nothing. The classes
are documented in `structs/i3d_frame.md` §8 and `structs/i3d_cache.md` §1b.

### 8c. Where block B ends

The next `.CRT$XCU` initializer is at **`0x005c9720`**, so `[0x005c8740, 0x005c9720)` is the rest of
this same object file — 74 more helper-tail definitions, all named, from
`actor_set_save_excluded` to `stl_max_int_ptr` — and **`0x005c9720` is where the next
translation unit starts**. `basic/artifacts/script-opcode-dispatch.md` §9 maps every definition in
`[0x005c7da0, 0x005c9740)` to the script command(s) whose arm reaches it.

## 9. `vec_index_addr_stride_0x8` — the indexer the VM shares with the mission loader

`0x006065d0` is a 13-byte generic `std::vector<8-byte>::operator[]` — `return *(this+4) + i*8`,
no bounds check — paired at nearly every callsite with `vec_count_stride_0x8` (`0x00474200`),
which reads the same header's `+0x04`/`+0x08`. Its 377 `E8` callsites are the reason it matters to
this class: 353 of them are inside `program_process_command`.

1. **Byte-unique.** `8b41048b4c24048d04c8c2` occurs exactly once image-wide; 0 datarefs, 0 `E9`
   tail-jump referrers. For a COMDAT-eligible body that is the fold signature, not evidence
   against one.
2. **Field offset.** It indexes the vector's OWN `+0x04`, never an offset inside an owner.
   🥇 **The receiver is ALWAYS a vector header and NEVER a class instance** —
   `program_process_command`'s prologue is `mov ebp, ecx` then `lea esi, [ebp + 0xc]`, so the
   script VM passes `C_program+0x0c`, whose `begin`/`end` are `program+0x10`/`+0x14`: exactly the
   instruction vector `structs/entity.md` §4 proves independently. `entity_action_tick` passes
   the same header through `C_entity+0xaa8`.
3. **Receiver census, 377 `E8` callsites, hand-disassembled:**

| container | callsites | receiver | element type |
|---|---:|---|---|
| `program_process_command` | 353 | `[ebp+0xc]` = `C_program+0x0c` | `{int opcode, int *args}` |
| `mission_open_bin` | 13 | `[esp+0x60]` and `[esp+0x84]` — two STACK LOCALS | `{I3D_frame *, int}` |
| `entity_action_tick` | 6 | `[esi+0xaa8]` = the same `C_program+0x0c` | script node |
| `entity_process_command` | 5 | `esi` | script node |

The `mission_open_bin` arm is what settles the ownership question: its loop is
`vec_count_stride_0x8` → this helper → `i3d_frame_get_type_ptr(elem[0])` → `cmp [eax], 2/4/5/0xe` →
a type-dependent virtual. That is a **deferred frame-fixup list** built on the stack during `.bin`
load, holding `{I3D_frame *, index}` pairs, not a script node array.

⇒ One address serves the script VM and the mission loader. Whether that is identical-COMDAT
folding of two element types or dedup-by-name of one declared 8-byte pair type cannot be decided:
the element types are known only from their use, and neither binary records the declarations
(§10i). Either way the name describes the operation (`vec_index_addr_stride_0x8`) and not a
subsystem. `folded_*` is
reserved for folds whose owners are CLASSES sharing a field offset; here there is no class owner at
all. The stride-4 sibling is `vec_index_addr_stride_0x4` (`0x005a17b0`).

## 10. PC vs PS2

All cross-build material of this doc is in this section.

### 10a. Base offset and the thunks

- **Base sub-object: PC `C_entity+0xa9c` / PS2 `C_entity+0xbf0`** (delta `0x154`). Byte-proven on
  both sides — PC by the `sub ecx, 0xa9c` quartet, PS2 by GCC's `@3056@` prefix (3056 = `0xBF0`).
- **The base offset is not a rebase of any other C_entity offset.** The AI sub-objects on the same
  class sit at different deltas (`ai_ghost` `0x1f8`, `ai_action_manager` `0x1e4`). The deltas are
  **band-wise, not constant** — `structs/entity.md` warns against rebasing a single offset.
- The adjustor thunks exist on both builds in the same four slots; MSVC emits them for the
  C_entity-declared virtuals, GCC for the C_program-declared ones. Different halves, same
  construct — do not read the asymmetry as a behavioural difference.

### 10b. Field-offset delta

**PC = PS2 + 0x0c** across the scalar band: PS2 `+0x14`↔PC `+0x1c` (pc), `+0x18`↔`+0x20`,
`+0x1c`↔`+0x24`, `+0x3c`↔`+0x48`, `+0x40`↔`+0x4c`, `+0x44`↔`+0x50`, `+0x48`↔`+0x54`,
`+0x4c`↔`+0x58`, `+0x50`↔`+0x5c`, `+0x54`↔`+0x60`, `+0x58`↔`+0x64`, `+0x5b`↔`+0x67`.
The two source strings are the exception: PC `+0x04`/`+0x08` ↔ PS2 `+0x00`/`+0x04`.

### 10c. 🔑 Why `DecodeInstruction` is 94× bigger on the PC

PC 35 641 B against PS2 380 B. **Both bodies do the same thing**: build the `0x24`-stride keyword
table (`S_script_keyword`, §1e: the name at `+0x00`, the opcode at `+0x20`) as a **stack local**, then linear-scan it with
`strncasecmp`, returning the matched record's `+0x20`. GCC copies the table with a loop out of
`.rodata`; MSVC materialises all ~16 KB of it with inline immediate stores. The ratio says nothing
about the function.

🔑 **And the two builds do not ship the same command set:** the PC scans indices `0..0x186`
(**391 commands**), the PS2 `0..0x19a` (**411**).

### 10d. The script-opcode numbering differs by 2

Instruction-type constants are offset by two between the builds, consistently across the class:
block markers PC `0x45`/`0x46` ↔ PS2 `0x47`/`0x48`; the event marker PC `0x48` ↔ PS2 `0x4a`.

### 10e. Six PS2 methods with no `C_program` function of their own on the PC

| PS2 VA | PS2 method | What the PC has |
|---|---|---|
| 0x001d3ca0 | `DebilitizeScripts__9C_programFv` | **PS2-PORT-ONLY, terminal**: its *only* caller is `InterCity_ChangeMission__9C_mission`, itself PS2-only; the same block also calls `VystrcPero__7C_human` and `ChangeSceneVystrc__10C_shvestky`, both PS2-only |
| 0x001d2b50 | `GetInterCityName__9C_programFPc` | **PS2-PORT-ONLY, terminal**: `InterCity_*`: 127 mentions on PS2, 0 on PC |
| 0x001b6b60 | `TryChangeProgramData__9C_programFv` | **PS2-only, terminal**: the image holds exactly one call to it (one `jal`, no pointer), the tail of PS2 `LoadSourceCode`. PC `program_load_source_code` makes the same calls in the same order — the two frees, the seek/read pairs and the two allocations — and ends exactly before that position. It applies `DAT_004e2174`/`DAT_004e2178`, a `{mission path, program name, actor name, replacement source}` table with **zero writers anywhere in the PS2 image** — a compiled-in per-mission script override list. It compares PS2 `+0x00` (PC `program_name`, §10b) case-insensitively with the table's program-name field; both null also matches |
| 0x001d2bd0 | `PreloadAnims__9C_programFv` | **PS2-only, terminal**: the image holds exactly one call to it (one `jal`, no pointer), the tail of PS2 `Init`. PC `program_init` makes the same calls in the same order — three frees, the allocation, the compile, the free — and ends exactly before that position; 4304 B could not have been spliced into its 278-byte body either. It walks the compiled instruction stream for animation opcodes (`0x1001`…) and pre-loads every clip they name — a streaming adaptation. Sits in the PS2's SECOND `C_program` emission block (`0x001d2b50…`) between the two other terminal entries |
| 0x001ba240 | `DecompileCommand__9C_programFiPc` | 8-byte PS2 base stub. The PC base implementation is slot 8 of `g_program_vt`, the shared empty `stub_noop_args8_0060b1a0` (`ret 8`, §6d); the `C_entity` override is `entity_script_format_command` (`0x00429ca0`, §6a) |
| 0x0014c700 | `CallBack__9C_programFQ29C_program11E_cb_action` | 8-byte PS2 stub outside the cluster. The PC base implementation is slot 9 of `g_program_vt`, the shared empty `stub_noop_args4_004776f0` (`ret 4`, §6d); the `C_entity` override is `entity_script_callback` (`0x0042e990`, §6a) |

Both rows carry an inline banner in the decomp at the exact statement where the PS2
makes the call — see `program_load_source_code` (`LAB_005af709`) and `program_init` (after the
`operator_delete(pcVar2)` that ends the compile step).

### 10f. Emission blocks

The PS2 splits this class over **two** source files: the main cluster `0x001b6450..0x001d2748`,
and a second block at `0x001d2b50..0x001d3e18` holding only `GetInterCityName`, `PreloadAnims` and
`DebilitizeScripts`. The PC has no second block — consistent with two of those three being
PS2-port-only.

### 10g. What the PS2 build supplies for §6 and §8

- **Vtable slot 1.** PS2 `SaveData__10C_detectorFP7C_chunk` tail-calls
  `SaveSourceCode__9C_program(this+0x80, chunk)`, exactly where PC `detector_save_data` tail-calls
  `program_save_source_code`. The pair is `SaveSourceCode` / `LoadSourceCode`; no
  `SaveData__9C_program` symbol exists in the PS2 symbol table.
- **Block B.** The PS2 build inlines every one of block B's accessors into its own
  `Process__9C_programFUi` arm, so the PS2 arm for the same command is a second body: block B's
  members are named from body diffs rather than from consumer guesses (§8).
- **The `STREAM_CONNECT` chain (§8b).** The PS2 twin of `glass_shatter_cut_mesh`,
  `CutMesh__19C_Break_plain_glass...`, is CONFIRMED. The PS2 `STREAM_CONNECT` arm (opcode 0xb8) is
  an empty stub — its entire body is `NextCommand__9C_programFPc(param_1, 0)` — so for the three
  chain members there is no second body on that arm; the levers of §8b go around it.
- **`i3d_animation_set_set_default_options` (§8b).** The PS2 twin of `i3d_cache_anim_create` spells
  the receiver type in its mangled name (`...FPCcPP17I3D_animation_set...`). The PS2
  `MODEL_PLAYANIM` counterpart is a cache-slot refcount INCREMENT where the PC assigns 2.

### 10h. The dispatcher, arm by arm

`program_process_command` and `Process__9C_programFUi` are compared one command arm at a time. The
arms are joined by command NAME through each build's own keyword table (391 records on the PC,
411 in the PS2 ELF; the opcode numbers differ, the names do not), which pairs 366 arms. For every
pair, each out-of-line call the PS2 arm makes to a method with a registered PC twin is looked up
in the PC arm. `NextCommand` is left out: every PS2 arm calls it, while the PC advances the pc
once after the switch.

| outcome | arms |
|---|---:|
| every such call has its PC twin in the PC arm | 113 |
| one to three calls differ | 12 |
| the PS2 arm could not be cut out of its if-chain cleanly | 4 |
| the PS2 arm calls no method with a registered PC twin | 237 |

The 12: `WAIT`, `HUMAN_LOOKTOFRAME`, `CAMERA_LOCK`, `AUTOSAVEGAME`, `AUTOSAVEGAMEFULL`,
`STREAM_CREATE`, `ACTOR_DELETE`, `ENEMY_BLOCK`, `CITYMUSIC_OFF`, `FREERIDE_SCORESET`,
`HUMAN_RETURNTOTRAFF`, `INVENTORY_CLEAR`. `GARAGE_GENERATECARS` and `GARAGE_RELEASECARS` call the
empty PS2 `GenerateCars` / `ReleaseCars`, which have no registered PC function: the PC arms call the
shared empty `stub_noop_args0_00574a40` (`structs/garage.md` §4a). The four:
`HUMAN_GETITEMINRHAND`, `LOADDIFFERENCES`, `MODEL_STOPANIM`, `MODEL_DESTROY`.

### 10i. The element types behind `vec_index_addr_stride_0x8`

Neither build records whether the script VM's and the mission loader's 8-byte vectors share one
declared element type (§9). The PC has no RTTI and no symbols; the PS2 `C_mission::OpenBin` calls
no helper of `vector<C_program::S_instruction>` (none of its vector helpers carries that
instantiation's length code), and the frame list it does build holds the 16-byte
`C_mission::S_frame_actor_buffer`, so it has no 8-byte frame pair to compare with.

## 11. Related

- `structs/i3d_frame.md` — the LS3D scene node §8 keeps referring to.
- `structs/entity.md` — `C_entity`'s layout; this class is a base of it.
- `structs/detector.md` — carries a `C_program` at `+0x70`, with a vtable of its own.
- `structs/i3d_cache.md` — the animation-set cache §8b reaches.
- `script-mapping/artifacts/opcodes-verified.md` · `script-mapping/artifacts/dispatcher-symbols.md`
  — the per-command documentation of `program_process_command`.
- `basic/artifacts/script-opcode-dispatch.md` — the command map.

## 12. Open items

1. `difracech.chg`, the file `race_winners_replay_begin` loads after a championship, is not in
   the extracted `diff` directory, which holds 92 `.chg` files; what the championship sequence
   shows without it has not been observed.
