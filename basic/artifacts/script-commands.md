# Script commands

**Created** 2026-12-24 14:41 +0100 · **Modified** 2027-01-01 00:04 +0100

This document describes version 1.0 of *Mafia: The City of Lost Heaven* (`Game.exe`). Other versions can differ.

Every command of the mission script language, grouped by the method that processes it when the script
runs. A script belongs to an actor or to the mission, and the class of its owner decides which method
gets the command first:

| Section | Processed by | Works in | Commands |
|---|---|---|---:|
| 1 | `program_process_command` (`C_program`) | every script | 375 |
| 2 | `detector_program_process` (`C_detector`) | scripts of detectors | 6 |
| 3 | `entity_process_command` (`C_entity`) | scripts of non-player characters (NPCs) | 64 |
| 4 | no method | - | 10 |

The methods of sections 2 and 3 pass every command they do not know to `program_process_command`, so
section 1 works in detector and NPC scripts too.

## Index

Commands marked with * are never used in unmodified game scripts. Commands of section 3 are listed under the
spelling with `enemy_` where both exist.

**A:** [`act_setstate`](#act_setstate-xx-yy) · [`actor_adddorici`](#actor_adddorici-xx)\* · [`actor_delete`](#actor_delete-xx) · [`actor_duplicate`](#actor_duplicate-xx-yy-zz) · [`actor_setdir`](#actor_setdir-xx-yy) · [`actor_setplacement`](#actor_setplacement-xx-yy) · [`actor_setpos`](#actor_setpos-xx-yy) · [`actorlightnesson`](#actorlightnesson)\* · [`actorupdateplacement`](#actorupdateplacement-xx) · [`airplane_isdestroyed`](#airplane_isdestroyed-xx-yy) · [`airplane_start`](#airplane_start-xx-yy-zz) · [`airplane_start2`](#airplane_start2-xx) · [`airplaneshowdamage`](#airplaneshowdamage-xx-yy) · [`autosavegame`](#autosavegame-xx--yy) · [`autosavegamefull`](#autosavegamefull-xx--yy)

**B:** [`beep`](#beep) · [`bridge_shutdown`](#bridge_shutdown-xx-yy)

**C:** [`call`](#call-xx)\* · [`callsubroutine`](#callsubroutine-ssss) · [`camera_getfov`](#camera_getfov-xx)\* · [`camera_lock`](#camera_lock-xx) · [`camera_setfov`](#camera_setfov-xx) · [`camera_setrange`](#camera_setrange-xx-yy)\* · [`camera_setswing`](#camera_setswing-xx-yy-zz) · [`camera_unlock`](#camera_unlock) · [`car_breakmotor`](#car_breakmotor-xx-yy) · [`car_calm`](#car_calm-xx) · [`car_disable_uo`](#car_disable_uo-xx-yy-zz) · [`car_enableus`](#car_enableus-xx-yy) · [`car_explosion`](#car_explosion-xx) · [`car_forcestop`](#car_forcestop-xx) · [`car_getactlevel`](#car_getactlevel-xx-yy)\* · [`car_getmaxlevels`](#car_getmaxlevels-xx-yy)\* · [`car_getseatcount`](#car_getseatcount-xx-yy) · [`car_getspeccoll`](#car_getspeccoll-xx-yy)\* · [`car_getspeed`](#car_getspeed-xx-yy) · [`car_invisible`](#car_invisible-xx-yy) · [`car_inwater`](#car_inwater-xx-yy) · [`car_lock`](#car_lock-xx-yy) · [`car_lock_all`](#car_lock_all-xx-yy) · [`car_muststeal`](#car_muststeal-xx-yy) · [`car_remove_driver`](#car_remove_driver-xx) · [`car_repair`](#car_repair-xx) · [`car_setactlevel`](#car_setactlevel-xx-yy) · [`car_setaxis`](#car_setaxis-xx) · [`car_setdestroymotor`](#car_setdestroymotor-xx-yy) · [`car_setdooropen`](#car_setdooropen-xx-yy-zz) · [`car_setprojector`](#car_setprojector-ww-xx-yy-zz) · [`car_setspeccoll`](#car_setspeccoll-xx-yy) · [`car_setspeed`](#car_setspeed-xx-yy) · [`car_switchshowenergy`](#car_switchshowenergy-xx-yy) · [`car_unbreakable`](#car_unbreakable-xx-yy) · [`cardamagevisible`](#cardamagevisible-xx) · [`carlight_indic_l`](#carlight_indic_l-xx-yy) · [`carlight_indic_off`](#carlight_indic_off-xx-yy) · [`carlight_indic_r`](#carlight_indic_r-xx-yy) · [`carlight_light`](#carlight_light-xx-yy) · [`carlight_main`](#carlight_main-xx-yy) · [`cartridge_invalidate`](#cartridge_invalidate)\* · [`change_mission`](#change_mission-ssss-tttt-nn) · [`character_pop`](#character_pop-xx) · [`character_push`](#character_push-xx) · [`citycaching_tick`](#citycaching_tick) · [`citymusic_off`](#citymusic_off) · [`citymusic_on`](#citymusic_on) · [`cleardifferences`](#cleardifferences) · [`coll_testline`](#coll_testline-vv-ww-xx-yy-zz) · [`commandblock`](#commandblock-nn) · [`compareactors`](#compareactors-xx-yy-zz) · [`compareframes`](#compareframes-xx-yy-zz)\* · [`compareownerwith`](#compareownerwith-xx-yy-zz) · [`compareownerwithex`](#compareownerwithex-ww-xx-yy-zz) · [`console_addtext`](#console_addtext-xx) · [`create_physicalobject`](#create_physicalobject-ww-xx-yy-zz) · [`createweaponfromframe`](#createweaponfromframe-ww-xx--yy-zz) · [`ctrl_read`](#ctrl_read-xx-yy)\* · [`ctrl_readex`](#ctrl_readex-xx-yy)

**D:** [`dan_internal_1`](#dan_internal_1)\* · [`dan_internal_2`](#dan_internal_2)\* · [`debug_getframeinfo`](#debug_getframeinfo)\* · [`debug_text`](#debug_text-ssss) · [`destroy_physicalobject`](#destroy_physicalobject-xx) · [`detector_createdyncoll`](#detector_createdyncoll)\* · [`detector_erasedyncoll`](#detector_erasedyncoll)\* · [`detector_inrange`](#detector_inrange-xx-yy) · [`detector_issignal`](#detector_issignal-xx-yy-zz) · [`detector_setsignal`](#detector_setsignal-xx-yy) · [`detector_waitforhit`](#detector_waitforhit) · [`detector_waitforuse`](#detector_waitforuse-nnnn--yy) · [`dialog_begin`](#dialog_begin-xx-yy) · [`dialog_camswitch`](#dialog_camswitch-xx-yy) · [`dialog_end`](#dialog_end) · [`dim_act`](#dim_act-nn) · [`dim_flt`](#dim_flt-nn) · [`dim_frm`](#dim_frm-nn) · [`disablecolls`](#disablecolls-xx) · [`door_enableus`](#door_enableus-xx-yy) · [`door_getstate`](#door_getstate-xx-yy) · [`door_lock`](#door_lock-xx-yy) · [`door_open`](#door_open-xx-yy) · [`door_setopenpose`](#door_setopenpose-xx-yy)

**E:** [`emitparticle`](#emitparticle-xx-yy--zz) · [`enablemap`](#enablemap-nn) · [`end`](#end) · [`endofmission`](#endofmission-xx-nnnn--ssss) · [`enemy_action_backlook`](#enemy_action_backlook-xx) · [`enemy_action_fire`](#enemy_action_fire-xx--yy) · [`enemy_action_follow`](#enemy_action_follow-ww-xx--yy) · [`enemy_action_jump`](#enemy_action_jump-xx)\* · [`enemy_action_phonecall`](#enemy_action_phonecall-xx)\* · [`enemy_action_runaway`](#enemy_action_runaway-xx-yy--return) · [`enemy_action_runcloserto`](#enemy_action_runcloserto-xx-yy-zz)\* · [`enemy_action_sidelook`](#enemy_action_sidelook-xx-yy) · [`enemy_action_stepaway`](#enemy_action_stepaway-xx)\* · [`enemy_action_strafe`](#enemy_action_strafe-xx-yy)\* · [`enemy_actionsclear`](#enemy_actionsclear) · [`enemy_arrest_player`](#enemy_arrest_player) · [`enemy_az_po_panice_hovno`](#enemy_az_po_panice_hovno) · [`enemy_blastfire`](#enemy_blastfire) · [`enemy_block`](#enemy_block) · [`enemy_block_checkpoint`](#enemy_block_checkpoint-nn) · [`enemy_box_goto`](#enemy_box_goto-xx--yy) · [`enemy_box_put`](#enemy_box_put) · [`enemy_box_take`](#enemy_box_take-xx) · [`enemy_brainwash`](#enemy_brainwash) · [`enemy_car_escape`](#enemy_car_escape-uu-vv-ww--stop--xx-yy-zz) · [`enemy_car_hunt`](#enemy_car_hunt-vv-ww--xx) · [`enemy_car_moveto`](#enemy_car_moveto-xx-yy--zz) · [`enemy_changeanim`](#enemy_changeanim-ssss--tttt) · [`enemy_enter_door`](#enemy_enter_door-xx--close)\* · [`enemy_exit_railway`](#enemy_exit_railway) · [`enemy_followplayer`](#enemy_followplayer-xx) · [`enemy_forcescript`](#enemy_forcescript-xx) · [`enemy_gethostilestate`](#enemy_gethostilestate-xx-yy) · [`enemy_getstate`](#enemy_getstate-xx) · [`enemy_group_add`](#enemy_group_add-xx-yy--zz) · [`enemy_group_addcar`](#enemy_group_addcar-xx-yy--zz) · [`enemy_group_chcipni_hajzle`](#enemy_group_chcipni_hajzle-xx-yy) · [`enemy_group_del`](#enemy_group_del-xx-yy) · [`enemy_group_new`](#enemy_group_new-xx) · [`enemy_ignore_corpse`](#enemy_ignore_corpse) · [`enemy_kickdriver`](#enemy_kickdriver-xx)\* · [`enemy_lockstate`](#enemy_lockstate-xx--yy--zz) · [`enemy_look`](#enemy_look-xx) · [`enemy_lookto`](#enemy_lookto-xx) · [`enemy_move`](#enemy_move-xx--yy) · [`enemy_move_to_car`](#enemy_move_to_car-xx-yy--zz) · [`enemy_move_to_frame`](#enemy_move_to_frame-xx-yy--zz) · [`enemy_naprdelivaute`](#enemy_naprdelivaute-xx) · [`enemy_narohysevyser`](#enemy_narohysevyser) · [`enemy_naserse`](#enemy_naserse-xx--yy) · [`enemy_nevyhazuj`](#enemy_nevyhazuj) · [`enemy_playanim`](#enemy_playanim-ssss--xx--simple) · [`enemy_podvadim_jak`](#enemy_podvadim_jak-xx) · [`enemy_setstate`](#enemy_setstate-xx--yy) · [`enemy_shut_up`](#enemy_shut_up-xx) · [`enemy_stop`](#enemy_stop) · [`enemy_stopanim`](#enemy_stopanim) · [`enemy_talk`](#enemy_talk-xx-yyyy--zz) · [`enemy_turnback`](#enemy_turnback-xx)\* · [`enemy_unblock`](#enemy_unblock) · [`enemy_use_detector`](#enemy_use_detector-xx) · [`enemy_use_railway`](#enemy_use_railway-xx) · [`enemy_usecar`](#enemy_usecar-xx-yy) · [`enemy_vidim`](#enemy_vidim-nn) · [`enemy_wait`](#enemy_wait) · [`enemy_watch`](#enemy_watch-vv-ww-xx-yy-zz)\* · [`entity_action_carjump`](#entity_action_carjump-repeat)\* · [`entity_action_move`](#entity_action_move-xx--yy)\* · [`entity_bluescreen`](#entity_bluescreen)\* · [`entity_debug_graphs`](#entity_debug_graphs-xx-yy)\* · [`entity_findcorner`](#entity_findcorner-xx)\* · [`entity_text`](#entity_text-ssss)\* · [`event`](#event-xx--yy) · [`event_use_cb`](#event_use_cb-nn) · [`explosion`](#explosion-xx-yy)

**F:** [`findactor`](#findactor-xx--ssss) · [`findframe`](#findframe-xx--ssss) · [`findnearactor`](#findnearactor-xx-yy-zz) · [`floatreg_pop`](#floatreg_pop-xx) · [`floatreg_push`](#floatreg_push-xx) · [`frameistelephone`](#frameistelephone-xx-yy) · [`freeride_enablecar`](#freeride_enablecar-xx) · [`freeride_scoreadd`](#freeride_scoreadd-xx) · [`freeride_scoreget`](#freeride_scoreget-xx) · [`freeride_scoreon`](#freeride_scoreon-xx) · [`freeride_scoreset`](#freeride_scoreset-xx) · [`freeride_traffsetup`](#freeride_traffsetup) · [`frm_getchild`](#frm_getchild-xx-yy)\* · [`frm_getdir`](#frm_getdir-xx-yy)\* · [`frm_getlocalmatrix`](#frm_getlocalmatrix-xx-yy)\* · [`frm_getnumchildren`](#frm_getnumchildren-xx-yy)\* · [`frm_getparent`](#frm_getparent-xx-yy)\* · [`frm_getpos`](#frm_getpos-xx-yy) · [`frm_getrot`](#frm_getrot-xx-yy)\* · [`frm_getscale`](#frm_getscale-xx-yy)\* · [`frm_getworlddir`](#frm_getworlddir-xx-yy)\* · [`frm_getworldmatrix`](#frm_getworldmatrix-xx-yy)\* · [`frm_getworldpos`](#frm_getworldpos-xx-yy) · [`frm_getworldrot`](#frm_getworldrot-xx-yy)\* · [`frm_getworldscale`](#frm_getworldscale-xx-yy)\* · [`frm_ison`](#frm_ison-xx-yy) · [`frm_linkto`](#frm_linkto-xx-yy) · [`frm_setalpha`](#frm_setalpha-xx-yy)\* · [`frm_setdir`](#frm_setdir-xx-yy)\* · [`frm_seton`](#frm_seton-xx-yy) · [`frm_setpos`](#frm_setpos-xx-yy) · [`frm_setrot`](#frm_setrot-xx-yy)\* · [`frm_setscale`](#frm_setscale-xx-yy)\* · [`fuckingbox_add`](#fuckingbox_add-xx-ssss) · [`fuckingbox_add_dest`](#fuckingbox_add_dest-xx-ssss) · [`fuckingbox_getnumbox`](#fuckingbox_getnumbox-xx-yy) · [`fuckingbox_getnumdest`](#fuckingbox_getnumdest-xx-yy) · [`fuckingbox_move`](#fuckingbox_move-xx) · [`fuckingbox_recompile`](#fuckingbox_recompile)

**G:** [`game_nightmission`](#game_nightmission-nn) · [`garage_addcar`](#garage_addcar-xx) · [`garage_addcaridx`](#garage_addcaridx-xx--yy-zz)\* · [`garage_addlaststolen`](#garage_addlaststolen)\* · [`garage_cansteal`](#garage_cansteal-xx-yy) · [`garage_carmanager`](#garage_carmanager) · [`garage_delcar`](#garage_delcar-xx)\* · [`garage_enablesteal`](#garage_enablesteal-nn) · [`garage_generatecars`](#garage_generatecars) · [`garage_nezahazuj`](#garage_nezahazuj-xx) · [`garage_releasecars`](#garage_releasecars)\* · [`garage_show`](#garage_show) · [`get_pm_crashtime`](#get_pm_crashtime-xx-yy) · [`get_pm_firetime`](#get_pm_firetime-xx-yy) · [`get_pm_humanstate`](#get_pm_humanstate-xx-yy) · [`get_pm_numpredators`](#get_pm_numpredators-xx-yy) · [`get_pm_state`](#get_pm_state-xx-yy-zz) · [`get_remote_actor`](#get_remote_actor-xx-yy-zz) · [`get_remote_float`](#get_remote_float-xx-yy-zz) · [`get_remote_frame`](#get_remote_frame-xx-yy-zz)\* · [`getactivecamera`](#getactivecamera-xx) · [`getactiveplayer`](#getactiveplayer-xx) · [`getactorframe`](#getactorframe-xx-yy) · [`getactorsdist`](#getactorsdist-xx-yy-zz--ww) · [`getangleactortoactor`](#getangleactortoactor-xx-yy-zz) · [`getcardamage`](#getcardamage-xx-yy) · [`getcarlinenumfromtable`](#getcarlinenumfromtable-xx-yy) · [`getenemyaistate`](#getenemyaistate-xx-yy) · [`getfilmmusic`](#getfilmmusic-xx-yy) · [`getframefromactor`](#getframefromactor-xx-yy) · [`getgametime`](#getgametime-xx) · [`getlastsavenum`](#getlastsavenum-xx)\* · [`getmissionnumber`](#getmissionnumber-xx) · [`getsoundtime`](#getsoundtime-xx-yy)\* · [`getticktime`](#getticktime-xx) · [`gosub`](#gosub-xx) · [`goto`](#goto-xx) · [`group_disband`](#group_disband-xx) · [`gunshop_menu`](#gunshop_menu)

**H:** [`human_activateweapon`](#human_activateweapon-xx-yy) · [`human_addweapon`](#human_addweapon-ww-xx-yy-zz) · [`human_anyweaponinhand`](#human_anyweaponinhand-xx-yy) · [`human_anyweaponininventory`](#human_anyweaponininventory-xx-yy) · [`human_canaddweapon`](#human_canaddweapon-xx-yy-zz) · [`human_candie`](#human_candie-xx) · [`human_changeanim`](#human_changeanim-xx-ssss--tttt) · [`human_changemodel`](#human_changemodel-xx-ssss) · [`human_createab`](#human_createab-xx) · [`human_death`](#human_death-xx) · [`human_delweapon`](#human_delweapon-xx-yy) · [`human_entertotruck`](#human_entertotruck-xx-yy-zz)\* · [`human_eraseab`](#human_eraseab-xx) · [`human_force_settocar`](#human_force_settocar-xx-yy-zz) · [`human_forcefall`](#human_forcefall-xx) · [`human_fromcar`](#human_fromcar-xx-yy) · [`human_getactanimid`](#human_getactanimid-xx-yy)\* · [`human_getiteminrhand`](#human_getiteminrhand-xx-yy) · [`human_getowner`](#human_getowner-xx-yy) · [`human_getproperty`](#human_getproperty-xx-yy-zz) · [`human_getseatidx`](#human_getseatidx-xx-yy) · [`human_havebody`](#human_havebody-xx-yy)\* · [`human_havebox`](#human_havebox-xx-yy--zz) · [`human_holster`](#human_holster-xx) · [`human_isweapon`](#human_isweapon-xx-yy-zz) · [`human_linktohand`](#human_linktohand-xx-yy--zz--dont_move) · [`human_looktoactor`](#human_looktoactor-xx--yy-zz) · [`human_looktoframe`](#human_looktoframe-xx--yy-zz) · [`human_reset`](#human_reset-xx) · [`human_returnfrompanic`](#human_returnfrompanic-xx-yy) · [`human_returntotraff`](#human_returntotraff-xx)\* · [`human_set8slot`](#human_set8slot-xx-yy) · [`human_setfiretarget`](#human_setfiretarget-xx--yy)\* · [`human_setproperty`](#human_setproperty-xx-yy-zz) · [`human_shutup`](#human_shutup-xx-yy) · [`human_stoptalk`](#human_stoptalk-xx) · [`human_talk`](#human_talk-xx-yyyy--zz) · [`human_throwgrenade`](#human_throwgrenade-xx-yy-zz) · [`human_throwitem`](#human_throwitem-xx-yy) · [`human_unlinkfromhand`](#human_unlinkfromhand-xx-yy--ww-zz-vv) · [`human_waittoready`](#human_waittoready-xx)\*

**I:** [`if`](#if-fltww-op-xx-yy-zz) · [`iffltinrange`](#iffltinrange-ww-xx-yy-zz) · [`ifplayerstealcar`](#ifplayerstealcar-xx-yy) · [`intro_subtitle_add`](#intro_subtitle_add-nnnn-mmmm)\* · [`inventory_clear`](#inventory_clear-xx) · [`inventory_pop`](#inventory_pop-xx) · [`inventory_push`](#inventory_push-xx) · [`iscarusable`](#iscarusable-xx-yy) · [`ispointinarea`](#ispointinarea-xx-yy-zz) · [`ispointinsector`](#ispointinsector-xx-yy-zz)\* · [`isvalidtaxipassenger`](#isvalidtaxipassenger-xx)

**L:** [`label`](#label-xx) · [`let`](#let-fltxx--aa-op-bb) · [`loadcolltree`](#loadcolltree-ssss)\* · [`loaddifferences`](#loaddifferences-ssss)

**M:** [`m7_zastavzkurvenepolise`](#m7_zastavzkurvenepolise) · [`math_abs`](#math_abs-xx)\* · [`math_cos`](#math_cos-xx) · [`math_sin`](#math_sin-xx)\* · [`matrix_copy`](#matrix_copy-xx-yy)\* · [`matrix_identity`](#matrix_identity-xx)\* · [`matrix_inverse`](#matrix_inverse-xx)\* · [`matrix_mul`](#matrix_mul-xx-yy)\* · [`matrix_zero`](#matrix_zero-xx)\* · [`mission_objectives`](#mission_objectives-nnnn) · [`mission_objectivesclear`](#mission_objectivesclear) · [`mission_objectivesremove`](#mission_objectivesremove-nnnn) · [`model_create`](#model_create-xx-ssss)\* · [`model_destroy`](#model_destroy-xx)\* · [`model_playanim`](#model_playanim-xx-ssss) · [`model_stopanim`](#model_stopanim-xx)

**N:** [`noanimpreload`](#noanimpreload) · [`npc_shutup`](#npc_shutup-xx)

**P:** [`person_playanim`](#person_playanim-xx-ssss--yy--simple--zz) · [`person_stopanim`](#person_stopanim-xx) · [`phobj_impuls`](#phobj_impuls-xx-yy-zz) · [`play_avi_intro`](#play_avi_intro) · [`player_lockcontrols`](#player_lockcontrols-nn) · [`playsound`](#playsound-ssss-ww-xx-yy--zz--vv) · [`playsoundex`](#playsoundex-xx-yy) · [`playsoundstop`](#playsoundstop-xx--yy) · [`pm_setprogress`](#pm_setprogress-nn)\* · [`pm_showprogress`](#pm_showprogress-nn)\* · [`pm_showsymbol`](#pm_showsymbol-nn) · [`poczkurvenychbedencar`](#poczkurvenychbedencar-xx-yy-zz) · [`police_speed_factor`](#police_speed_factor-nn) · [`police_support`](#police_support-xx-yy-zz)\* · [`policeitchforplayer`](#policeitchforplayer-xx) · [`policemanager_add`](#policemanager_add-ssss) · [`policemanager_del`](#policemanager_del-ssss) · [`policemanager_forcearrest`](#policemanager_forcearrest-xx-yy--zz) · [`policemanager_on`](#policemanager_on-xx-yy) · [`policemanager_setspeed`](#policemanager_setspeed-xx-yy)\* · [`preloadmodel`](#preloadmodel-ssss)\* · [`program_storage`](#program_storage)\* · [`pumper_canwork`](#pumper_canwork-xx-yy)

**Q:** [`quat_add`](#quat_add-xx-yy)\* · [`quat_copy`](#quat_copy-xx-yy)\* · [`quat_dot`](#quat_dot-xx-yy-zz)\* · [`quat_extract`](#quat_extract-xx-yy-zz)\* · [`quat_getrotmatrix`](#quat_getrotmatrix-xx-yy)\* · [`quat_inverse`](#quat_inverse-xx)\* · [`quat_make`](#quat_make-xx-yy-zz)\* · [`quat_mul_quat`](#quat_mul_quat-xx-yy)\* · [`quat_mul_scl`](#quat_mul_scl-xx-yy)\* · [`quat_normalize`](#quat_normalize-xx)\* · [`quat_rotbymatrix`](#quat_rotbymatrix-xx-yy)\* · [`quat_setdir`](#quat_setdir-xx-yy-zz)\* · [`quat_slerp`](#quat_slerp-ww-xx-yy-zz)\* · [`quat_sub`](#quat_sub-xx-yy)\*

**R:** [`racing_autoinvisible`](#racing_autoinvisible)\* · [`racing_change_model`](#racing_change_model-xx-yy)\* · [`racing_mission6_init`](#racing_mission6_init-ww-xx-yy-zz) · [`racing_mission6_start`](#racing_mission6_start-xx) · [`recaddactor`](#recaddactor-xx--ssss) · [`recclear`](#recclear) · [`recload`](#recload-ssss) · [`recloadfull`](#recloadfull-ssss) · [`recunload`](#recunload) · [`recwaitforend`](#recwaitforend) · [`return`](#return) · [`rnd`](#rnd-xx-yy)

**S:** [`set_remote_actor`](#set_remote_actor-xx-yy-zz) · [`set_remote_float`](#set_remote_float-xx-yy-zz) · [`set_remote_frame`](#set_remote_frame-xx-yy-zz)\* · [`setaipriority`](#setaipriority-xx) · [`setcitytrafficvisible`](#setcitytrafficvisible-nn) · [`setcompass`](#setcompass-xx) · [`setevent`](#setevent-xx-yy-zz) · [`setfilmmusic`](#setfilmmusic-xx) · [`setfreeride`](#setfreeride-nn) · [`setlmlevel`](#setlmlevel-xx-yy) · [`setmissionnameid`](#setmissionnameid-nnnn)\* · [`setmissionnumber`](#setmissionnumber-xx) · [`setmodeltocar`](#setmodeltocar-xx) · [`setnoanimhit`](#setnoanimhit-xx-yy) · [`setnpckillevent`](#setnpckillevent-xx-yy-ssss) · [`setnullactor`](#setnullactor-xx) · [`setnullframe`](#setnullframe-xx)\* · [`setplayerfireevent`](#setplayerfireevent-xx-yy) · [`setplayerhornevent`](#setplayerhornevent-xx-yy) · [`setplayerwfallevent`](#setplayerwfallevent-xx-yy) · [`settankhitcount`](#settankhitcount-xx-yy) · [`settimeoutevent`](#settimeoutevent-xx-yy) · [`settraffsectorsnd`](#settraffsectorsnd-ssss) · [`showcardamage`](#showcardamage-xx-yy) · [`sound_getvolume`](#sound_getvolume-xx-yy) · [`sound_setvolume`](#sound_setvolume-xx-yy) · [`soundfade`](#soundfade-ww-xx-yy-zz) · [`stopparticle`](#stopparticle-xx) · [`stopsound`](#stopsound-xx)\* · [`stream_connect`](#stream_connect-xx-yy)\* · [`stream_create`](#stream_create-xx-ssss) · [`stream_destroy`](#stream_destroy-xx) · [`stream_fadevol`](#stream_fadevol-ww-xx-yy-zz) · [`stream_getpos`](#stream_getpos-xx-yy)\* · [`stream_pause`](#stream_pause-xx) · [`stream_play`](#stream_play-xx) · [`stream_setloop`](#stream_setloop-xx-yy) · [`stream_setpos`](#stream_setpos-xx-yy)\* · [`stream_stop`](#stream_stop-xx) · [`subtitle`](#subtitle)\* · [`subtitle_add`](#subtitle_add-nnnn)

**T:** [`taxidriver_enable`](#taxidriver_enable-nn) · [`timer_getinterval`](#timer_getinterval-xx)\* · [`timer_setinterval`](#timer_setinterval-xx) · [`timeroff`](#timeroff) · [`timeron`](#timeron-ww-xx-yy-zz)

**U:** [`use_lightcache`](#use_lightcache)

**V:** [`vect_add_vect`](#vect_add_vect-xx-yy)\* · [`vect_angleto`](#vect_angleto-xx-yy-zz)\* · [`vect_copy`](#vect_copy-xx-yy) · [`vect_cross`](#vect_cross-xx-yy)\* · [`vect_inverse`](#vect_inverse-xx)\* · [`vect_magnitude`](#vect_magnitude-xx-yy) · [`vect_mul_matrix`](#vect_mul_matrix-xx-yy)\* · [`vect_mul_quat`](#vect_mul_quat-xx-yy)\* · [`vect_mul_scl`](#vect_mul_scl-xx-yy) · [`vect_mul_vect`](#vect_mul_vect-xx-yy)\* · [`vect_normalize`](#vect_normalize-xx)\* · [`vect_set`](#vect_set-ww-xx-yy-zz) · [`vect_sub_vect`](#vect_sub_vect-xx-yy) · [`version_is_editor`](#version_is_editor-xx)\* · [`version_is_germany`](#version_is_germany-xx) · [`vlvp`](#vlvp-xx)

**W:** [`wagon_getlastnode`](#wagon_getlastnode-xx-yy) · [`wagon_setevent`](#wagon_setevent-xx-yy) · [`wait`](#wait-nn) · [`weather_preparebuffer`](#weather_preparebuffer-nn) · [`weather_reset`](#weather_reset) · [`weather_setparam`](#weather_setparam-xx-yy) · [`wingman_delindicator`](#wingman_delindicator-xx-yy) · [`wingman_setindicator`](#wingman_setindicator-xx-yy-zz)

**Z:** [`zatmyse`](#zatmyse-xx--yy)

**Other:** [`{`](#block-start) · [`}`](#block-end) · [`[break]`](#break) · [`[dan_debug]`](#dan_debug)\* · [`[debug_me]`](#debug_me) · [`[debug_stop]`](#debug_stop)\*

## How to read the entries

- `xx`, `yy`, ... = parameters in the order they are written, separated by commas. `[...]` = optional parameter
- `"ssss"` = text in quotation marks. Commands and keywords are not case-sensitive
- **ID of actor** = slot filled by [`findactor`](#findactor-xx--ssss) (or a similar command), after [`dim_act`](#dim_act-nn) made room for it
- **ID of frame** = slot filled by [`findframe`](#findframe-xx--ssss), after [`dim_frm`](#dim_frm-nn)
- **ID of variable** = `n` of `flt[n]`, after [`dim_flt`](#dim_flt-nn). Every variable is a float
- **vector** = 3 consecutive variables (x, y, z), **quaternion** = 4 (w, x, y, z), **matrix** = 16. The parameter is the ID of the first one
- **value** = a number, or `flt[n]` to read a variable. Only parameters described as a value accept `flt[n]`. In any other numeric parameter such text is read as `0`
- **person** = the player or an NPC
- **label** = name of a [`label`](#label-xx) line, at most 15 characters. A label that does not exist, usually written `-1`, means "continue on the next line"
- **text ID** = number of a string in `textdb`
- Names of models and animations are written with the extension `.i3d`, although the files are `.4ds` and `.5ds`

Rules that hold unless an entry says otherwise:

- The name of a command must be followed by a space. With a tab behind the name the line does not compile (read in the code, not tried in the game)
- A line with a wrong number of parameters does not compile. It is left out and the rest of the script runs. Commands without parameters ignore anything written after them
- A command that gets an ID which is out of range, empty, or of the wrong kind of actor or frame does nothing, and the script continues on the next line
- A command that **waits** keeps the script on its line until it is finished
- "Never used" = the command is not in any script of the unmodified game
- **Returns** lists the numbers a command stores in the variable. **Source** names what was taken from the Mafia Script Data Reference and is not confirmed in the code

Seat and door numbers of a car:

| Number | Place |
|---:|---|
| `0` | front left (driver) |
| `1` | front right |
| `2` | rear left |
| `3` | rear right |

## 1. Commands processed by `program_process_command`

### 1.1 Script flow

#### **goto xx**

Jumps to label `xx`.

**Parameters**

- `xx` = label, or `flt[n]`: the number in the variable is then the name of the label, which is why labels are often numbers

**Notes**

- When the label does not exist, the script continues on the next line

**Example:** `goto RET`

---

#### **gosub xx**

Jumps to label `xx` as a subroutine. [`return`](#return) brings the script back to the line after `gosub`.

**Parameters**

- `xx` = label or `flt[n]`, same as in [`goto`](#goto-xx)

**Example:** `gosub 50`

---

#### **return**

Ends a subroutine started by [`gosub`](#gosub-xx) or an event handler started by an event.

**Notes**

- Does nothing when neither is running
- After an event handler the script returns according to [`event_use_cb`](#event_use_cb-nn) and [`{`](#block-start)

---

#### **wait nn**

Waits `nn` milliseconds.

**Parameters**

- `nn` = value

**Example:** `wait 5000`

---

#### **end**

Ends the script. In a script started by [`call`](#call-xx) it returns to the script that called it.

**Notes**

- Lines after `end` are still reachable through [`event`](#event-xx--yy) and [`label`](#label-xx)

---

#### **dim_flt nn**

Makes room for `nn` variables, all set to `0`.

**Notes**

- A second call can only make the room bigger: a smaller number changes nothing, `0` removes all variables

**Example:** `dim_flt 1`

---

#### **dim_frm nn**

Makes room for `nn` frames. Must be called before [`findframe`](#findframe-xx--ssss).

**Notes**

- A second call behaves as in [`dim_flt`](#dim_flt-nn)

**Example:** `dim_frm 4`

---

#### **dim_act nn**

Makes room for `nn` actors. Must be called before [`findactor`](#findactor-xx--ssss).

**Notes**

- Without it every command that needs an ID of actor does nothing
- A second call behaves as in [`dim_flt`](#dim_flt-nn)

**Example:** `dim_act 1`

---

#### **let flt[xx] = aa [op bb]**

Stores a number in variable `xx`.

**Parameters**

- `aa`, `bb` = value
- `op` = `+`, `-`, `*` or `/`. Only one operation per line, no brackets

**Notes**

- Division by zero gives `0`

**Example:** `let flt[0] = flt[0] - 323`

---

#### **if flt[ww] op xx, yy, zz**

Compares two numbers and jumps.

**Parameters**

- `flt[ww]`, `xx` = value
- `op` = `=` (equal), `!` (not equal), `<` or `>`
- `yy` = label when the condition is true
- `zz` = label when it is false

**Example:** `if flt[0] = 1, -1, 2`

---

#### **iffltinrange ww, xx, yy, zz**

Jumps when a variable lies in a range, otherwise the script continues on the next line.

**Parameters**

- `ww` = ID of variable
- `xx` = lowest number, included
- `yy` = highest number, included
- `zz` = label

**Example:** `iffltinrange 0, 2, 3, WAIT2`

---

#### **rnd xx, yy**

Stores a random number in variable `xx`.

**Parameters**

- `xx` = ID of variable
- `yy` = `2` or more: whole number from `0` to `yy - 1`. `1` or less: decimal number from `0` to `1`

**Example:** `rnd 0, 3`

---

#### **call xx**

Runs the script of actor `xx` in place of the current one. Its [`end`](#end) returns to the line after `call`.

**Parameters**

- `xx` = ID of actor

**Notes**

- According to the game code that `end` also switches off the actor whose script used `call`. This was not tried in the game

**Never used in unmodified game scripts**

---

#### **callsubroutine "ssss"**

Runs the init script `ssss` of the mission.

**Parameters**

- `ssss` = name of the script

**Example:** `callsubroutine "TraffSndSect"`

---

#### **commandblock nn**

The commands inside the block run in one frame, as if they were one command.

**Parameters**

- `nn` = `1` = start of the block, `0` = end of the block

**Notes**

- An endless loop inside the block freezes the game

**Example:** `commandblock 1`

---

#### **Block start**

Written as `{ [xx]`. Starts a block that decides where the script returns after an event interrupted it inside the block.

**Parameters**

- `xx` = `up` or omitted = back to the start of the block, `down` = to the end of the block

**Notes**

- Has an effect only when the event handler keeps [`event_use_cb 1`](#event_use_cb-nn)

**Example:** `{ UP`

---

#### **Block end**

Written as `}`. Ends the block started by [`{`](#block-start).

---

#### **event_use_cb nn**

Used inside an event handler. Chooses where [`return`](#return) goes.

**Parameters**

- `nn`
  - `1` = according to the block [`{ }`](#block-start) the event interrupted. Outside a block the interrupted command continues and the time spent in the handler counts for it. This is the default
  - `0` = back to the interrupted line, which starts again from the beginning

**Example:** `event_use_cb 1`

---

#### **setevent xx, yy, zz**

Starts event `yy` in the script of actor `xx`.

**Parameters**

- `xx` = ID of actor, a detector or an NPC
- `yy` = number of the event, see [`event`](#event-xx--yy) in section 4
- `zz` = label to jump to when the event was refused because actor `xx` is still inside an event handler. The game scripts use it to try again

**Notes**

- When the other script does not have the event, nothing happens and the script continues on the next line

**Example:** `setevent 1, 1, 3`

---

#### **setaipriority xx**

Sets how strongly the script holds its NPC against the artificial intelligence.

**Parameters**

- `xx` = `0` to `100`, lower or higher values are sanitized
  - `100` lets the artificial intelligence take over freely. With `25` or less it can never take over

**Example:** `setaipriority 100`

---

#### **detector_issignal xx, yy, zz**

Jumps according to the signal of detector `xx`.

**Parameters**

- `xx` = ID of actor. With an invalid ID the detector of the current script is used
- `yy` = label when the signal is `1`
- `zz` = label when the signal is `0`

**Example:** `detector_issignal 2, 2, -1`

---

#### **detector_setsignal xx, yy**

Sets the signal of detector `xx`. The signal does nothing by itself, scripts use it to agree with each other.

**Parameters**

- `xx` = ID of actor. With an invalid ID the detector of the current script is used
- `yy` = `0` or `1`. Every signal starts at `0`

**Example:** `detector_setsignal 5, 0`

---

#### **get_remote_float xx, yy, zz**

Copies variable `zz` of another script into variable `xx` of this script.

**Parameters**

- `xx` = ID of variable in this script
- `yy` = ID of actor that owns the other script, a detector or an NPC
- `zz` = ID of variable in the other script

**Example:** `get_remote_float 0, 2, 6`

---

#### **get_remote_frame xx, yy, zz**

Copies frame `zz` of another script into frame `xx` of this script.

**Notes**

- Parameters as in [`get_remote_float`](#get_remote_float-xx-yy-zz), with IDs of frames

**Never used in unmodified game scripts**

---

#### **get_remote_actor xx, yy, zz**

Copies actor `zz` of another script into actor `xx` of this script.

**Notes**

- Parameters as in [`get_remote_float`](#get_remote_float-xx-yy-zz), with IDs of actors

**Example:** `get_remote_actor 1, 4, 1`

---

#### **set_remote_float xx, yy, zz**

Copies variable `xx` of this script into variable `zz` of another script.

**Parameters**

- `xx` = ID of variable in this script
- `yy` = ID of actor that owns the other script, a detector or an NPC
- `zz` = ID of variable in the other script

**Example:** `set_remote_float 0, 5, 8`

---

#### **set_remote_frame xx, yy, zz**

Copies frame `xx` of this script into frame `zz` of another script.

**Notes**

- Parameters as in [`set_remote_float`](#set_remote_float-xx-yy-zz), with IDs of frames

**Never used in unmodified game scripts**

---

#### **set_remote_actor xx, yy, zz**

Copies actor `xx` of this script into actor `zz` of another script.

**Notes**

- Parameters as in [`set_remote_float`](#set_remote_float-xx-yy-zz), with IDs of actors

**Example:** `set_remote_actor 2, 4,3`

---

#### **getticktime xx**

Returns to variable `xx` the length of the current frame in milliseconds.

**Example:** `getticktime 4`

---

#### **getgametime xx**

Returns to variable `xx` the time since the start of the game in milliseconds.

**Example:** `getgametime flt[0]`

---

#### **ctrl_read xx, yy**

Returns to variable `xx` whether control `yy` is held down.

**Parameters**

- `xx` = ID of variable
- `yy` = name of the control: `UP`, `DOWN`, `LEFT`, `RIGHT`, `RUN`, `ACTION`, `FIRE`, `CROUCH`, `JUMP`, `DRVUP`, `DRVDOWN`, `DRVLEFT`, `DRVRIGHT`, `HANDBRAKE`, `MOTORSWITCH`, `GEARUP`, `GEARDOWN`, `HORN`, `CLUTCH`, `INVENTORY`, `HOLSTER`, `WEAPONDROP`, `RUNSWITCH`, `RELOAD`, `SNIPERMODE`, `OBJECTIVES`, `MAP`, `SPEEDLIMIT`

**Returns**

- `0` = not pressed
- `1` = pressed

**Notes**

- The second key of a control has `1` at the end, for example `CROUCH1`. `MOTORSWITCH` and the names from `INVENTORY` to `MAP` have no second key

**Never used in unmodified game scripts**

---

#### **ctrl_readex xx, yy**

Same parameters as [`ctrl_read`](#ctrl_read-xx-yy), but reports a new press instead of holding.

**Notes**

- A held key is reported again only at its repeat rate, a mouse button only once. An axis of a controller gives the same number as in [`ctrl_read`](#ctrl_read-xx-yy)

**Example:** `ctrl_readex 0,CROUCH`

---

#### **version_is_germany xx**

Returns to variable `xx` whether the game is the German version, which is a separate executable.

**Returns**

- `0` = not German. This executable always returns `0`
- `1` = German

**Example:** `version_is_germany 1`

---

#### **version_is_editor xx**

Returns to variable `xx` whether the script runs in the editor.

**Returns**

- `0` = not the editor. This executable always returns `0`

**Never used in unmodified game scripts**

---

### 1.2 Actors

#### **findactor xx [, "ssss"]**

Finds the actor named `ssss` and stores it as actor `xx`.

**Parameters**

- `xx` = new ID of actor
- `ssss` = name of the actor. Without it the actor that owns the script is stored

**Notes**

- When no such actor exists, ID `xx` keeps what it held before

**Example:** `findactor 0, "UfoTalir"`

---

#### **findnearactor xx, yy, zz**

Finds the actor of type `zz` nearest to actor `xx` and stores it as actor `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = new ID of actor, empty when nothing was found
- `zz` = `Player`, `Enemy`, `Car`, `Detector`, `Door`, `Railway`, `Box`, `Bottle`, `Traffic_person`, `Traffic_car`, `Bridge`, `Dog`, `Airplane`, `Turnout`, `Pumper` or `Race camera`. Any other text finds nothing

**Notes**

- Never finds the actor that owns the script

**Example:** `findnearactor 0, 7, car`

---

#### **getactiveplayer xx**

Stores the player as actor `xx`.

**Example:** `getactiveplayer 0`

---

#### **setnullactor xx**

Empties actor ID `xx`.

**Example:** `setnullactor 3`

---

#### **compareactors xx, yy, zz**

Returns to variable `zz` whether `xx` and `yy` are the same actor.

**Parameters**

- `xx`, `yy` = ID of actor

**Returns**

- `0` = different actors
- `1` = same actor, or both IDs are empty

**Example:** `compareactors 2, 3, 0`

---

#### **act_setstate xx, yy**

Sets the state of actor `xx`.

**Parameters**

- `xx` = ID of actor. With an invalid ID the actor of the current script is used
- `yy`
  - `active` = the actor works normally
  - `inactive` = the actor is not active
  - `off` = the actor is switched off. Any other text means the same

**Example:** `act_setstate 5, active`

---

#### **actor_setpos xx, yy**

Moves actor `xx` to the position of frame `yy`. The actor keeps the direction it faces.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of frame

**Notes**

- A car is also stopped and loses its route

**Example:** `actor_setpos 1, 1`

---

#### **actor_setdir xx, yy**

Turns actor `xx` to face frame `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of frame

**Notes**

- A car is also stopped and loses its route

**Example:** `actor_setdir 1, 0`

---

#### **actor_setplacement xx, yy**

Moves actor `xx` to the position of frame `yy` and turns it the way the frame faces.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of frame

**Notes**

- A person sitting in a car is taken out of it and placed at the frame
- A car is also stopped and loses its route. Use [`car_calm`](#car_calm-xx) after it

**Example:** `actor_setplacement 0, 2`

---

#### **actorupdateplacement xx**

Updates the stored position and direction of actor `xx` after its frame was moved directly, for example by [`frm_setpos`](#frm_setpos-xx-yy).

**Parameters**

- `xx` = ID of actor

**Example:** `actorupdateplacement 2`

---

#### **actor_duplicate xx, yy, zz**

Creates a copy of actor `xx` and stores it as actor `yy`.

**Parameters**

- `xx` = ID of actor whose frame is a model
- `yy` = new ID of actor, empty when the copy failed
- `zz` = `0` = the copy is an actor of the same type, any other number = it is a plain actor without the behaviour of that type

**Example:** `actor_duplicate 0, 2, 0`

---

#### **actor_delete xx**

Removes actor `xx` from the mission. The body of a dead person stays.

**Parameters**

- `xx` = ID of actor

**Source:** Mafia Script Data Reference – the body stays

**Example:** `actor_delete 2`

---

#### **getactorframe xx, yy**

Stores the frame of actor `xx` as frame `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = new ID of frame

**Example:** `getactorframe 6, 2`

---

#### **getframefromactor xx, yy**

Same as [`getactorframe`](#getactorframe-xx-yy) with the parameters swapped.

**Parameters**

- `xx` = new ID of frame
- `yy` = ID of actor

**Example:** `getframefromactor 0, 1`

---

#### **getactorsdist xx, yy, zz [, ww]**

Returns to variable `zz` the distance between actors `xx` and `yy` in metres.

**Parameters**

- `xx`, `yy` = ID of actor
- `zz` = ID of variable, set to `0` when one of the actors is not valid
- `ww` = nonzero: the distance is returned as a negative number when actor `yy` is dead

**Example:** `getactorsdist 0, 1, 0`

---

#### **getangleactortoactor xx, yy, zz**

Returns to variable `zz` the angle between the direction actor `xx` faces and actor `yy`, in degrees.

**Parameters**

- `xx`, `yy` = ID of actor
- `zz` = ID of variable

**Example:** `getangleactortoactor 0, 1, 0`

---

#### **actorlightnesson**

Turns on the adjusting of the brightness of actors to the light around them. There is no command that turns it off.

**Notes**

- Works only with the highest setting of effects in the game options
- The Mafia Script Data Reference describes it differently: "no light will affect the player"

**Never used in unmodified game scripts**

---

### 1.3 Frames and models

#### **findframe xx [, "ssss"]**

Finds the frame named `ssss` and stores it as frame `xx`.

**Parameters**

- `xx` = new ID of frame
- `ssss` = name of an item or object of the mission. `item.object` finds an object inside the model of an item. Without it the frame of the actor that owns the script is stored

**Example:** `findframe 0, "PortGuard19.back1"`

---

#### **setnullframe xx**

Empties frame ID `xx`.

**Never used in unmodified game scripts**

---

#### **compareframes xx, yy, zz**

Returns to variable `zz` whether `xx` and `yy` are the same frame.

**Parameters**

- `xx`, `yy` = ID of frame

**Returns**

- `0` = different frames
- `1` = same frame, or both IDs are empty

**Never used in unmodified game scripts**

---

#### **frm_seton xx, yy**

Shows or hides frame `xx`. A sound frame is started or stopped.

**Parameters**

- `xx` = ID of frame. With an invalid ID the frame of the actor that owns the script is used
- `yy` = `0` = off, `1` = on

**Example:** `frm_seton 25, 1`

---

#### **frm_ison xx, yy**

Returns to variable `yy` whether frame `xx` is on.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of variable

**Returns**

- `0` = off
- `1` = on

**Example:** `frm_ison 0, 0`

---

#### **frm_linkto xx, yy**

Links frame `xx` to frame `yy`, so that it moves with it.

**Parameters**

- `xx` = ID of frame to link
- `yy` = ID of the new parent frame. An invalid ID, usually `-1`, links the frame back to the scene

**Example:** `frm_linkto 1,3`

---

#### **frm_getparent xx, yy**

Stores the parent of frame `xx` as frame `yy`.

**Parameters**

- `xx` = ID of frame
- `yy` = new ID of frame, empty when there is no parent

**Never used in unmodified game scripts**

---

#### **frm_getnumchildren xx, yy**

Returns to variable `yy` the number of frames linked to frame `xx`.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of variable

**Never used in unmodified game scripts**

---

#### **frm_getchild xx, yy**

Replaces frame `xx` with its child number `yy`.

**Parameters**

- `xx` = ID of frame. After the command it holds the child, or is empty when there is no such child
- `yy` = value, the first child is `0`

**Never used in unmodified game scripts**

---

#### **frm_getpos xx, yy**

Returns to vector `yy` the position of frame `xx` relative to its parent.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 3 variables

**Example:** `frm_getpos 1, 0`

---

#### **frm_setpos xx, yy**

Moves frame `xx` to the position in vector `yy`, relative to its parent.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 3 variables

**Example:** `frm_setpos 2,1`

---

#### **frm_getdir xx, yy**

Returns to vector `yy` the direction of frame `xx` relative to its parent.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 3 variables

**Never used in unmodified game scripts**

---

#### **frm_setdir xx, yy**

Turns frame `xx` in the direction of vector `yy`, relative to its parent.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 3 variables. The length of the vector should be `1`

**Never used in unmodified game scripts**

---

#### **frm_getrot xx, yy**

Returns to quaternion `yy` the rotation of frame `xx` relative to its parent.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 4 variables

**Never used in unmodified game scripts**

---

#### **frm_setrot xx, yy**

Sets the rotation of frame `xx`, relative to its parent, from quaternion `yy`.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 4 variables

**Never used in unmodified game scripts**

---

#### **frm_getscale xx, yy**

Returns to vector `yy` the scale of frame `xx` relative to its parent.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 3 variables

**Never used in unmodified game scripts**

---

#### **frm_setscale xx, yy**

Sets the scale of frame `xx`, relative to its parent, from vector `yy`.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 3 variables

**Never used in unmodified game scripts**

---

#### **frm_getlocalmatrix xx, yy**

Returns to matrix `yy` the rotation and scale of frame `xx` relative to its parent.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 16 variables

**Never used in unmodified game scripts**

---

#### **frm_getworldpos xx, yy**

Returns to vector `yy` the position of frame `xx` in the mission.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 3 variables

**Example:** `frm_getworldpos 1, 0`

---

#### **frm_getworlddir xx, yy**

Returns to vector `yy` the direction of frame `xx` in the mission.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 3 variables

**Never used in unmodified game scripts**

---

#### **frm_getworldrot xx, yy**

Returns to quaternion `yy` the rotation of frame `xx` in the mission.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 4 variables

**Never used in unmodified game scripts**

---

#### **frm_getworldscale xx, yy**

Returns to vector `yy` the scale of frame `xx` in the mission.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 3 variables

**Never used in unmodified game scripts**

---

#### **frm_getworldmatrix xx, yy**

Returns to matrix `yy` the position, rotation and scale of frame `xx` in the mission.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of the first of 16 variables

**Never used in unmodified game scripts**

---

#### **frm_setalpha xx, yy**

Sets the transparency of frame `xx`.

**Parameters**

- `xx` = ID of frame, a visible object
- `yy` = ID of variable with a number `<0.0, 1.0>` — lower or higher values are sanitized

**Never used in unmodified game scripts**

---

#### **setlmlevel xx, yy**

Switches the lightmap of frame `xx` to layer `yy`, for example when a lamp is turned off.

**Parameters**

- `xx` = ID of frame, an object with several lightmap layers or a whole sector
- `yy` = number of the layer, `0` is the default one

**Example:** `SETLMLEVEL 2, 0`

---

#### **ispointinsector xx, yy, zz**

Returns to variable `zz` whether a point lies in sector `yy`.

**Parameters**

- `xx` = vector with the point, ID of the first of 3 variables
- `yy` = ID of frame, must be a sector

**Returns**

- `0` = outside
- `1` = inside

**Never used in unmodified game scripts**

---

#### **ispointinarea xx, yy, zz**

Returns to variable `zz` whether a point lies in area `yy`.

**Parameters**

- `xx` = vector with the point, ID of the first of 3 variables
- `yy` = ID of frame, must be an area

**Returns**

- `0` = outside
- `1` = inside

**Example:** `ispointinarea 1, 0, 0`

---

#### **frameistelephone xx, yy**

Returns to variable `yy` whether frame `xx` is a telephone.

**Parameters**

- `xx` = ID of frame
- `yy` = ID of variable

**Returns**

- `0` = not a telephone
- `1` = telephone booth or wall alarm box

**Example:** `frameistelephone 0,0`

---

#### **preloadmodel "ssss"**

Loads model `ssss` into memory in advance, so that its later use does not slow the game down.

**Never used in unmodified game scripts**

---

#### **model_create xx, "ssss"**

Creates a model and stores it as frame `xx`.

**Parameters**

- `xx` = new ID of frame, empty when the model could not be loaded
- `ssss` = name of the model

**Never used in unmodified game scripts**

---

#### **model_destroy xx**

Removes a model created by [`model_create`](#model_create-xx-ssss). Other frames are left alone.

**Parameters**

- `xx` = ID of frame

**Never used in unmodified game scripts**

---

#### **model_playanim xx, "ssss"**

Plays animation `ssss` on model `xx`.

**Parameters**

- `xx` = ID of frame, must be a model
- `ssss` = name of the animation

**Example:** `model_playanim 0,"SLEPchuz1.I3D"`

---

#### **model_stopanim xx**

Stops the animation of model `xx`.

**Parameters**

- `xx` = ID of frame, must be a model

**Example:** `model_stopanim 2`

---

#### **disablecolls xx**

Removes the collisions of frame `xx`. They cannot be switched back on by a command.

**Parameters**

- `xx` = ID of frame

**Example:** `disablecolls 40`

---

#### **loadcolltree "ssss"**

Replaces the collisions of the mission with file `ssss` from the folder of the mission.

**Never used in unmodified game scripts**

---

#### **coll_testline vv, ww, xx, yy, zz**

Returns to variable `vv` whether something stands on a line.

**Parameters**

- `vv` = ID of variable
- `ww` = vector with the point where the line starts
- `xx` = vector with the direction and length of the line, not its second point. A script with two points subtracts the first from the second
- `yy` = vector that receives the point of the hit, unchanged without a hit
- `zz` = vector that receives the direction of the surface that was hit, unchanged without a hit

**Returns**

- `0` = nothing in the way
- `1` = hit

**Example:** `coll_testline 11, 2, 8, 12, 15`

---

#### **emitparticle xx, yy [, zz]**

Starts particle effect `yy` at frame `xx`.

**Parameters**

- `xx` = ID of frame
- `yy` = number of the effect in `tables\effects.txt`
- `zz` = ID of variable that receives the handle for [`stopparticle`](#stopparticle-xx)

**Notes**

- With particle effects turned off in the game options only effect `90` is created

**Example:** `emitparticle 3,25`

---

#### **stopparticle xx**

Stops a particle effect.

**Parameters**

- `xx` = ID of variable with the handle from [`emitparticle`](#emitparticle-xx-yy--zz)

**Example:** `stopparticle 1`

---

#### **explosion xx, yy**

Creates an explosion at the position of the actor that owns the script.

**Parameters**

- `xx` = radius in metres
- `yy` = strength. The Mafia Script Data Reference gives `400` for a grenade

**Example:** `explosion 10,100`

---

#### **create_physicalobject ww, xx, yy, zz**

Turns frame `ww` into an object that falls and can be pushed.

**Parameters**

- `ww` = ID of frame. Its position and rotation should be zero and its scale `1`
- `xx` = `1` = additional small push, `0` = no push
- `yy` = speed at the start: above `0` = down, `0` = none, below `0` = up. With `0` for `xx` and `yy` the object starts to move after something hits it
- `zz` = weight in kg, at least `1`

**Notes**

- At most 30 such objects exist at once, a new one replaces the oldest

**Source:** Mafia Script Data Reference – the advice on position, rotation and scale

**Example:** `create_physicalobject 0,1,1,5`

---

#### **destroy_physicalobject xx**

Removes an object created by [`create_physicalobject`](#create_physicalobject-ww-xx-yy-zz).

**Parameters**

- `xx` = ID of frame it was created from

**Example:** `destroy_physicalobject 1`

---

#### **phobj_impuls xx, yy, zz**

Pushes physical object `xx`.

**Parameters**

- `xx` = ID of actor, a physical object placed in the mission. Objects from [`create_physicalobject`](#create_physicalobject-ww-xx-yy-zz) do not react
- `yy` = vector with the point in the mission where the push acts
- `zz` = vector with the direction and strength of the push

**Example:** `phobj_impuls 2, 0, 3`

---

### 1.4 Characters

#### **human_talk xx, yyyy [, zz]**

Person `xx` says line `yyyy`.

**Parameters**

- `xx` = ID of actor. A dead person says nothing
- `yyyy` = text ID. The sound has the same number
- `zz` = playback options, `0` when omitted. `4` = the sound is not placed at the person

**Notes**

- Waits until the line is finished

**Example:** `human_talk 0, 2950263, 1`

---

#### **human_stoptalk xx**

Person `xx` stops talking at once.

**Parameters**

- `xx` = ID of actor

**Example:** `human_stoptalk 0`

---

#### **human_shutup xx, yy**

Turns the shouts of person `xx` off or on.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = shouts, `1` = silent

**Example:** `human_shutup 0, 1`

---

#### **npc_shutup xx**

Turns the shouts of pedestrians off or on.

**Parameters**

- `xx` = `0` = shout, `1` = silent

**Example:** `npc_shutup 1`

---

#### **human_looktoactor xx [, yy, zz]**

Person `xx` turns the head to actor `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of actor. When omitted, the head returns to normal
- `zz` = `1` = the head follows the actor, `0` or omitted = the head stays turned to where the actor was

**Example:** `human_looktoactor 0, 1, 1`

---

#### **human_looktoframe xx [, yy, zz]**

Person `xx` turns the head to frame `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of frame. When omitted, the head returns to normal
- `zz` = `1` = the head follows the frame, `0` or omitted = the head stays turned to where the frame was

**Example:** `human_looktoframe 0, 0, 1`

---

#### **person_playanim xx, "ssss" [, yy] [, SIMPLE] [, zz]**

Person `xx` plays animation `ssss`. The script does not wait for its end.

**Parameters**

- `xx` = ID of actor
- `ssss` = name of the animation
- `yy` = ID of variable that receives the length of the animation in milliseconds
- `SIMPLE` = the animation is played only once, otherwise it repeats
- `zz` = `0` = the movement file of the animation (`.tck`) is not loaded, `1` or omitted = it is loaded when needed

**Example:** `person_playanim 1, "gesto2 nogun1a.I3D"`

---

#### **person_stopanim xx**

Person `xx` stops the animation and returns to the default pose.

**Parameters**

- `xx` = ID of actor

**Example:** `person_stopanim 0`

---

#### **human_changeanim xx, "ssss" [, "tttt"]**

Replaces a system animation of person `xx`, for example the walk.

**Parameters**

- `xx` = ID of actor
- `ssss` = name of the animation to replace
- `tttt` = name of the new animation. When omitted, the original one is restored

**Example:** `human_changeanim 1,"walk1.i3d","ChuzeRuceZaZady1.I3D"`

---

#### **enemy_changeanim "ssss" [, "tttt"]**

Same as [`human_changeanim`](#human_changeanim-xx-ssss--tttt) for the NPC that owns the script.

**Example:** `enemy_changeanim "walk1.I3D", "walk woman1.I3D"`

---

#### **human_getactanimid xx, yy**

Returns to variable `yy` the number of the current animation of person `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Never used in unmodified game scripts**

---

#### **human_changemodel xx, "ssss"**

Changes the model of person `xx`.

**Parameters**

- `xx` = ID of actor
- `ssss` = name of the model

**Example:** `human_changemodel 1,"ohorelec01.I3D"`

---

#### **human_getproperty xx, yy, zz**

Returns to variable `yy` property `zz` of person `xx` in percent of its maximum.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable
- `zz` = `Strenght` (spelled this way), `Energy`, `EnergyHandL`, `EnergyHandR`, `EnergyLegL`, `EnergyLegR`, `Reactions`, `Speed`, `Aggresivity`, `Intelligence`, `Shooting`, `Sight`, `Hearing`, `Driving` or `Mass`. A line with any other name does not compile

**Notes**

- `Energy` of a dead person is `0`

**Example:** `human_getproperty 7, 1, energy`

---

#### **human_setproperty xx, yy, zz**

Sets property `zz` of person `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = value in percent of the maximum
- `zz` = name of the property, see [`human_getproperty`](#human_getproperty-xx-yy-zz)

**Notes**

- Setting `Energy` to `0` kills the person

**Example:** `human_setproperty 0,100,Energy`

---

#### **human_death xx**

Kills person `xx`.

**Parameters**

- `xx` = ID of actor

**Example:** `human_death 1`

---

#### **human_reset xx**

Person `xx` stops crouching, aiming and shooting. Carried things and position stay.

**Parameters**

- `xx` = ID of actor

**Example:** `human_reset 3`

---

#### **human_waittoready xx**

Waits until person `xx` finishes the current action.

**Parameters**

- `xx` = ID of actor

**Never used in unmodified game scripts**

---

#### **human_forcefall xx**

Person `xx` starts to fall: the command adds a small falling speed (`0.1` m/s).

**Parameters**

- `xx` = ID of actor

**Example:** `human_forcefall 0`

---

#### **setnoanimhit xx, yy**

Turns off the animation person `xx` plays when hit. The damage stays.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = animations on, `1` = animations off

**Example:** `setnoanimhit 1, 1`

---

#### **human_createab xx**

NPC `xx` can be used with the Action Button, which starts its event `use_ab`.

**Parameters**

- `xx` = ID of actor, not the player

**Example:** `human_createab 0`

---

#### **human_eraseab xx**

NPC `xx` can no longer be used with the Action Button.

**Parameters**

- `xx` = ID of actor, not the player

**Example:** `human_eraseab 0`

---

#### **human_returnfrompanic xx, yy**

Sets whether a script can take a panicking NPC back under control, see [`enemy_forcescript`](#enemy_forcescript-xx).

**Parameters**

- `xx` = ID of actor, not the player
- `yy` = `0` = it cannot, `1` = it can

**Example:** `human_returnfrompanic 1,1`

---

#### **human_returntotraff xx**

Turns NPC `xx` into an ordinary pedestrian at the same place. The original actor is removed.

**Parameters**

- `xx` = ID of actor, not the player

**Never used in unmodified game scripts**

---

#### **enemy_forcescript xx**

NPC `xx` stops acting on its own and continues its script. Starts its event `enemy_to_Script`.

**Parameters**

- `xx` = ID of actor, not the player

**Example:** `enemy_forcescript 0`

---

#### **enemy_block**

Pauses the actions of the artificial intelligence. Applies to all NPCs, not to one actor.

---

#### **enemy_unblock**

Resumes the actions paused by [`enemy_block`](#enemy_block).

---

#### **getenemyaistate xx, yy**

Returns to variable `yy` the behaviour of NPC `xx`.

**Parameters**

- `xx` = ID of actor, not the player
- `yy` = ID of variable

**Returns**

- `0` = passive, the script is in control
- `2` = hostile or searching
- `3` = fighting
- `4` = panicking
- `6` = arresting

**Source:** Mafia Script Data Reference – the meaning of the returned numbers

**Example:** `getenemyaistate 0, 0`

---

#### **enemy_gethostilestate xx, yy**

Returns to variable `yy` whether NPC `xx` is in a fight and has lost its enemy.

**Parameters**

- `xx` = ID of actor, not the player
- `yy` = ID of variable

**Returns**

- `0` = no
- `1` = yes

**Example:** `enemy_gethostilestate 10, 0`

---

#### **group_disband xx**

Disbands a group of NPCs created by [`enemy_group_new`](#enemy_group_new-xx). The members stop fighting and forget their enemies.

**Parameters**

- `xx` = ID of variable with the number of the group

**Notes**

- Waits until all members are out of cars, or dead

**Example:** `group_disband 0`

---

#### **pumper_canwork xx, yy**

Returns to variable `yy` whether petrol station attendant `xx` can work.

**Parameters**

- `xx` = number of the attendant
- `yy` = ID of variable

**Returns**

- `-1` = no attendant with this number
- `0` = dead or panicking
- `1` = can work

**Source:** Mafia Script Data Reference – `0` for a dead attendant

**Example:** `pumper_canwork 0,1`

---

#### **player_lockcontrols nn**

Locks the controls of the player.

**Parameters**

- `nn` = `0` = unlocked, `1` = locked

**Example:** `player_lockcontrols 1`

---

#### **character_push xx**

Saves the properties of person `xx` before a change of mission. The inventory is saved by [`inventory_push`](#inventory_push-xx).

**Parameters**

- `xx` = ID of actor

**Example:** `character_push 4`

---

#### **character_pop xx**

Restores the properties saved by [`character_push`](#character_push-xx) to person `xx`.

**Parameters**

- `xx` = ID of actor

**Example:** `character_pop 1`

---

#### **floatreg_push xx**

Saves variable `xx` before a change of mission.

**Parameters**

- `xx` = ID of variable

**Example:** `floatreg_push 0`

---

#### **floatreg_pop xx**

Restores the last number saved by [`floatreg_push`](#floatreg_push-xx) into variable `xx`.

**Parameters**

- `xx` = ID of variable

**Example:** `floatreg_pop 0`

---

### 1.5 Weapons, items and inventory

Numbers of weapons and items are in `tables\predmety.def`.

#### **human_addweapon ww, xx, yy, zz**

Gives weapon `xx` to person `ww`. An NPC also takes it into the hand.

**Parameters**

- `ww` = ID of actor
- `xx` = number of the weapon
- `yy` = rounds in the weapon
- `zz` = rounds in reserve

**Example:** `human_addweapon 0,5,0,0`

---

#### **human_canaddweapon xx, yy, zz**

Returns to variable `zz` whether person `xx` has room for weapon `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the weapon
- `zz` = ID of variable

**Returns**

- `0` = no room
- `1` = there is room

**Example:** `human_canaddweapon 0,4,0`

---

#### **human_delweapon xx, yy**

Takes weapon `yy` away from person `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the weapon

**Example:** `human_delweapon 6, 9`

---

#### **human_isweapon xx, yy, zz**

Returns to variable `yy` whether person `xx` has weapon `zz`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable
- `zz` = number of the weapon

**Returns**

- `0` = does not have it
- `1` = has it

**Example:** `human_isweapon 1, 3, 10`

---

#### **human_activateweapon xx, yy**

Person `xx` takes weapon `yy` from the inventory into the hand. What no longer fits falls to the ground.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the weapon

**Example:** `human_activateweapon 0, 9`

---

#### **human_anyweaponinhand xx, yy**

Returns to variable `yy` whether person `xx` holds a firearm, a grenade or a molotov. A melee weapon does not count.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no such weapon in the hand
- `1` = holds one

**Example:** `human_anyweaponinhand 0, 0`

---

#### **human_anyweaponininventory xx, yy**

Returns to variable `yy` whether person `xx` has any weapon.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no weapon
- `1` = has a weapon

**Example:** `human_anyweaponininventory 0, 10`

---

#### **human_getiteminrhand xx, yy**

Returns to variable `yy` the number of the item in the right hand of person `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = empty hand

**Example:** `human_getiteminrhand 17, 7`

---

#### **human_holster xx**

Person `xx` hides the weapon. A person without a weapon in the hand does nothing.

**Parameters**

- `xx` = ID of actor

**Example:** `human_holster 0`

---

#### **human_set8slot xx, yy**

Turns the inventory with eight slots on or off for person `xx`. What no longer fits falls to the ground.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = off, `1` = on

**Example:** `human_set8slot 0,1`

---

#### **human_setfiretarget xx [, yy]**

Person `xx` aims at frame `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of frame. When omitted, the target is cleared

**Never used in unmodified game scripts**

---

#### **human_throwgrenade xx, yy, zz**

Person `xx` throws the grenade or Molotov cocktail held in the hand. The script does not wait for the end of the throw.

**Parameters**

- `xx` = ID of actor
- `yy` = angle in degrees above the direction the person faces. Values above `80` are lowered to `80`, values below `-45` are changed to `45`
- `zz` = speed of the throw

**Example:** `human_throwgrenade 0, 10, 13`

---

#### **human_throwitem xx, yy**

Person `xx` throws item `yy` on the ground.

**Parameters**

- `xx` = ID of actor who has the item
- `yy` = number of the item

**Example:** `human_throwitem 0, 10`

---

#### **human_linktohand xx, yy [, zz] [, DONT_MOVE]**

Puts frame `yy` into the hand of person `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of frame, must be a model
- `zz` = `left` = left hand. Any other text or none = right hand
- `DONT_MOVE` = the frame stays where it is and only moves with the hand

**Example:** `human_linktohand 1,1,left`

---

#### **human_unlinkfromhand xx, yy [, ww, zz, vv]**

Drops frame `yy` from the hand of person `xx` on the ground.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of frame held in the hand, must be a model
- `ww` = number of the weapon the dropped frame turns into, so that it can be picked up
- `zz` = rounds in the weapon
- `vv` = rounds in reserve

**Example:** `human_unlinkfromhand 0, 3, 6, 6, 0`

---

#### **createweaponfromframe ww, xx [, yy, zz]**

Turns frame `ww` into a weapon that can be picked up.

**Parameters**

- `ww` = ID of frame, must be a model
- `xx` = number of the weapon
- `yy` = rounds in the weapon
- `zz` = rounds in reserve

**Example:** `createweaponfromframe 0,7,6,0`

---

#### **inventory_push xx**

Saves the inventory of person `xx` before a change of mission.

**Parameters**

- `xx` = ID of actor

**Example:** `inventory_push 0`

---

#### **inventory_pop xx**

Restores the inventory saved by [`inventory_push`](#inventory_push-xx) to person `xx`.

**Parameters**

- `xx` = ID of actor

**Example:** `inventory_pop 0`

---

#### **inventory_clear xx**

Removes everything from the inventory of person `xx`.

**Parameters**

- `xx` = ID of actor

**Example:** `inventory_clear 0`

---

#### **gunshop_menu**

Opens the screen where the player picks weapons.

**Notes**

- Waits until the player closes it

---

#### **cartridge_invalidate**

Removes the empty shells lying on the ground.

**Never used in unmodified game scripts**

---

### 1.6 Boxes

#### **fuckingbox_add xx, "ssss"**

Adds box `ssss` to group `xx` and gives it a collision. Belongs to an init script.

**Parameters**

- `xx` = number of the group
- `ssss` = name of the frame of the box

**Source:** Mafia Script Data Reference – the place in an init script

**Example:** `fuckingbox_add 0,"bednakl"`

---

#### **fuckingbox_recompile**

Prepares the added boxes so that they can be picked up. Belongs between [`fuckingbox_add`](#fuckingbox_add-xx-ssss) and [`fuckingbox_add_dest`](#fuckingbox_add_dest-xx-ssss).

**Source:** Mafia Script Data Reference – the order of the commands

---

#### **fuckingbox_add_dest xx, "ssss"**

Adds a place where a box of group `xx` can be put. A group needs as many places as boxes.

**Parameters**

- `xx` = number of the group
- `ssss` = name of the frame of the place

**Source:** Mafia Script Data Reference – the same number of places and boxes

**Example:** `fuckingbox_add_dest 0,"misto_pro_bednu"`

---

#### **fuckingbox_getnumbox xx, yy**

Returns to variable `yy` the number of boxes of group `xx` that wait to be carried.

**Parameters**

- `xx` = number of the group
- `yy` = ID of variable

**Example:** `fuckingbox_getnumbox 1, 0`

---

#### **fuckingbox_getnumdest xx, yy**

Returns to variable `yy` the number of free places of group `xx`.

**Parameters**

- `xx` = number of the group
- `yy` = ID of variable

**Example:** `fuckingbox_getnumdest 1, 0`

---

#### **fuckingbox_move xx**

Moves one box of group `xx` to its place at once.

**Parameters**

- `xx` = number of the group

**Example:** `fuckingbox_move 0`

---

#### **poczkurvenychbedencar xx, yy, zz**

Returns to variable `yy` the number of boxes of group `zz` loaded on car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable
- `zz` = number of the group

**Example:** `poczkurvenychbedencar 11, 0, 1`

---

#### **human_havebox xx, yy [, zz]**

Returns to variable `yy` whether person `xx` carries a box.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable
- `zz` = its number has no effect, but writing it changes the result

**Returns**

- With two parameters:
  - `0` = no box
  - `1` = carries a box
- With three parameters:
  - `-1` = no box
  - `x` = number of the group of the carried box

**Example:** `human_havebox 1, 0, 1`

---

#### **human_havebody xx, yy**

Returns to variable `yy` whether person `xx` carries a body.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no body
- `1` = carries a body

**Never used in unmodified game scripts**

---

### 1.7 Cars

#### **car_enableus xx, yy**

Sets whether car `xx` can be entered.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = cannot be used, no Action Button is shown, `1` = can be used

**Example:** `car_enableus 1,0`

---

#### **car_disable_uo xx, yy, zz**

Blocks one seat of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the seat
- `zz` = `0` = blocked, `1` = not blocked

**Example:** `car_disable_uo 2, 3, 0`

---

#### **car_muststeal xx, yy**

Locks car `xx`, so that the player must break in.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = unlocked, `1` = locked

**Example:** `car_muststeal 40, 1`

---

#### **ifplayerstealcar xx, yy**

Returns to variable `yy` whether the player is breaking into car `xx` right now.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no
- `1` = yes

**Example:** `ifplayerstealcar 3,0`

---

#### **iscarusable xx, yy**

Returns to variable `yy` whether car `xx` can still drive.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = wrecked
- `1` = can drive

**Example:** `iscarusable 0, 0`

---

#### **car_getspeed xx, yy**

Returns to variable `yy` the speed of car `xx` in km/h.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Example:** `car_getspeed 17, 0`

---

#### **car_setspeed xx, yy**

Sets the speed of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = speed in km/h, a whole number

**Example:** `car_setspeed 1,40`

---

#### **car_forcestop xx**

Stops car `xx` at once and turns the engine off.

**Parameters**

- `xx` = ID of actor

**Example:** `car_forcestop 0`

---

#### **car_lock xx, yy**

Holds the brakes of car `xx`. The engine can still be started.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = released, `1` = held

**Notes**

- The holds are counted: a car held twice must be released twice

**Example:** `car_lock 2, 1`

---

#### **car_lock_all xx, yy**

Freezes car `xx`, it behaves as a solid obstacle. The engine can still be started.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = released, `1` = frozen

**Example:** `car_lock_all 0, 1`

---

#### **car_setspeccoll xx, yy**

Freezes car `xx` as [`car_lock_all`](#car_lock_all-xx-yy) does and also changes its collision to that of a solid object. A released car stands still.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = released, `1` = frozen

**Example:** `car_setspeccoll 0, 0`

---

#### **car_getspeccoll xx, yy**

Returns to variable `yy` whether car `xx` was frozen by [`car_setspeccoll`](#car_setspeccoll-xx-yy).

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no
- `1` = yes

**Never used in unmodified game scripts**

---

#### **car_calm xx**

Settles car `xx` on its wheels after it was moved by [`actor_setplacement`](#actor_setplacement-xx-yy).

**Parameters**

- `xx` = ID of actor. A wrecked car is ignored

**Example:** `car_calm 1`

---

#### **car_invisible xx, yy**

Turns off the collisions of car `xx`. The car stays visible and cannot be entered.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = collisions on, `1` = collisions off

**Example:** `car_invisible 40, 1`

---

#### **car_repair xx**

Stops and repairs car `xx` and puts it on the ground.

**Parameters**

- `xx` = ID of actor

**Example:** `car_repair 1`

---

#### **car_breakmotor xx, yy**

Breaks the engine of car `xx`. It cannot be started and a moving car slowly stops.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = engine works, `1` = engine is broken

**Source:** Mafia Script Data Reference – the behaviour of the car

**Example:** `car_breakmotor 9,1`

---

#### **car_setdestroymotor xx, yy**

The engine of car `xx` keeps stalling while driving. It can be started again.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = engine works, `1` = engine stalls

**Source:** Mafia Script Data Reference – the behaviour of the car

**Example:** `car_setdestroymotor 2, 1`

---

#### **car_unbreakable xx, yy**

Protects car `xx` against bullets: windows, tyres, tank, lights and bumpers. Crashes and explosions still damage it.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = not protected, `1` = protected

**Source:** Mafia Script Data Reference – what is protected and what is not

**Example:** `car_unbreakable 3,1`

---

#### **settankhitcount xx, yy**

Sets how many hits the tank of car `xx` takes before it explodes.

**Parameters**

- `xx` = ID of actor
- `yy` = number of hits

**Example:** `settankhitcount 10,1000`

---

#### **car_explosion xx**

Blows up car `xx`.

**Parameters**

- `xx` = ID of actor

**Example:** `car_explosion 0`

---

#### **car_inwater xx, yy**

Returns to variable `yy` whether car `xx` fell into water.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no
- `1` = yes

**Example:** `car_inwater 0,0`

---

#### **getcardamage xx, yy**

Returns to variable `yy` the condition of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable, receives a number from `1` (undamaged) to `0` (destroyed)

**Notes**

- What is measured is chosen by [`car_switchshowenergy`](#car_switchshowenergy-xx-yy)

**Example:** `getcardamage 1,0`

---

#### **car_switchshowenergy xx, yy**

Chooses which damage of car `xx` is measured by [`getcardamage`](#getcardamage-xx-yy) and shown by the damage bar.

**Parameters**

- `xx` = ID of actor
- `yy`
  - `0` = gearbox
  - `1` = engine
  - `2` = overall damage from hits and crashes
  - `3` = deformation of the body, the default

**Example:** `car_switchshowenergy 3,2`

---

#### **showcardamage xx, yy**

Shows the damage bar of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = off, `1` = on

**Example:** `showcardamage 0,1`

---

#### **cardamagevisible xx**

Shows the damage bar of the car the player sits in.

**Parameters**

- `xx` = `0` = off, `1` = on

**Example:** `cardamagevisible 1`

---

#### **car_setdooropen xx, yy, zz**

Opens door `yy` of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the door
- `zz` = how far in percent, `0` = closed, `100` = fully open

**Example:** `car_setdooropen 5, 2, 100`

---

#### **car_getseatcount xx, yy**

Returns to variable `yy` the number of seats of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Example:** `car_getseatcount 1, 2`

---

#### **human_getseatidx xx, yy**

Returns to variable `yy` the number of the seat person `xx` sits on.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `-1` = not in a car

**Example:** `human_getseatidx 1, 0`

---

#### **human_getowner xx, yy**

Stores the car person `xx` sits in as actor `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = new ID of actor, empty when the person is not in a car

**Example:** `human_getowner 8,9`

---

#### **compareownerwithex ww, xx, yy, zz**

Jumps according to whether person `ww` sits in car `xx`.

**Parameters**

- `ww` = ID of actor
- `xx` = ID of actor. With an empty ID the command asks whether the person is on foot
- `yy` = label when it is true
- `zz` = label when it is false

**Example:** `compareownerwithex 0, 1, BEGIN, -1`

---

#### **human_force_settocar xx, yy, zz**

Puts person `xx` into car `yy` at once, without the animation of entering.

**Parameters**

- `xx`, `yy` = ID of actor
- `zz` = number of the seat

**Example:** `human_force_settocar 6, 13, 0`

---

#### **human_fromcar xx, yy**

Takes person `xx` out of the car and places the person at frame `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of frame

**Example:** `human_fromcar 0,0`

---

#### **human_entertotruck xx, yy, zz**

Puts person `xx` on the cargo bed of truck `yy`, or takes the person down.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of actor, must be a truck with room for a rider
- `zz` = `0` = down, `1` = on the cargo bed

**Never used in unmodified game scripts**

---

#### **setmodeltocar xx**

Attaches frame `xx` to the car model it belongs to and removes its box collision.

**Parameters**

- `xx` = ID of frame, must be a model

**Notes**

- The Mafia Script Data Reference describes it as placing the frame into the car the player sits in

**Example:** `SETMODELTOCAR 0`

---

#### **car_remove_driver xx**

Cancels the driving task of car `xx`, for example from [`enemy_car_moveto`](#enemy_car_moveto-xx-yy--zz). The driver stays in the car.

**Parameters**

- `xx` = ID of actor

**Example:** `car_remove_driver 4`

---

#### **getcarlinenumfromtable xx, yy**

Returns to variable `yy` the number of the line of car `xx` in `tables\carindex.def`. It tells the type of the car, not its colour.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Example:** `getcarlinenumfromtable 6, 2`

---

#### **car_setactlevel xx, yy**

Sets the performance level of car `xx`. Higher levels are the faster versions of the car.

**Parameters**

- `xx` = ID of actor
- `yy` = value, number of the level

**Example:** `car_setactlevel 2,flt[0]`

---

#### **car_getactlevel xx, yy**

Meant to return the performance level of car `xx` to variable `yy`.

**Notes**

- Does nothing: the command accepts only doors, not cars

**Never used in unmodified game scripts**

---

#### **car_getmaxlevels xx, yy**

Meant to return the number of performance levels of car `xx` to variable `yy`.

**Notes**

- Does nothing: the command accepts only doors, not cars

**Never used in unmodified game scripts**

---

#### **car_setaxis xx**

Shows the axles of car `xx` and moves them with the wheels. The game scripts use it on formula cars.

**Parameters**

- `xx` = ID of actor

**Example:** `car_setaxis 1`

---

#### **car_setprojector ww, xx, yy, zz**

Sets the size of the light cone of car `ww`.

**Parameters**

- `ww` = ID of actor
- `xx` = width, `yy` = height, `zz` = length

**Example:** `car_setprojector 0, 15, 15, 15`

---

#### **carlight_main xx, yy**

Turns on the headlights of car `xx`. Works only in a night mission, see [`game_nightmission`](#game_nightmission-nn).

**Parameters**

- `xx` = ID of actor
- `yy`
  - `0` = off
  - `1` = on, only the lamps shine
  - `2` = on, the lamps also light the surroundings

**Example:** `carlight_main 1, 2`

---

#### **carlight_light xx, yy**

Turns on the emergency lights of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0`, `1` or `2`, same as in [`carlight_main`](#carlight_main-xx-yy)

**Example:** `carlight_light 1, 0`

---

#### **carlight_indic_l xx, yy**

Turns on the left indicator of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0`, `1` or `2`, same as in [`carlight_main`](#carlight_main-xx-yy). With `0` the indicators follow the steering again

**Example:** `carlight_indic_l 0, 0`

---

#### **carlight_indic_r xx, yy**

Turns on the right indicator of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0`, `1` or `2`, same as in [`carlight_main`](#carlight_main-xx-yy). With `0` the indicators follow the steering again

**Example:** `carlight_indic_r 0, 0`

---

#### **carlight_indic_off xx, yy**

Turns off both indicators of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = both are off, `1` = the indicators follow the steering again

**Example:** `carlight_indic_off 4, 0`

---

### 1.8 Garage and car thefts

#### **garage_addcar xx**

Adds car `xx` to the garage of the player.

**Parameters**

- `xx` = ID of actor. With an invalid ID the car the player sits in is added

**Example:** `garage_addcar 2`

---

#### **garage_addcaridx xx [, yy, zz]**

Adds a car to the garage by its number in the table of cars.

**Parameters**

- `xx` = number of the car
- `yy` = colour, `0` when omitted
- `zz` = has no effect

**Never used in unmodified game scripts**

---

#### **garage_delcar xx**

Removes from the garage a car of the same model as car `xx`.

**Parameters**

- `xx` = ID of actor. With an invalid ID the model of the car the player sits in is used

**Never used in unmodified game scripts**

---

#### **garage_nezahazuj xx**

Car `xx` will not be removed when the garage is full.

**Parameters**

- `xx` = ID of actor

**Example:** `garage_nezahazuj 4`

---

#### **garage_carmanager**

Opens the screen where cars are removed from the garage.

---

#### **garage_show**

At the end of the mission the car of the player is added to the garage and the window with the results is shown.

**Notes**

- Police cars and wrecked cars are not added

---

#### **garage_addlaststolen**

At the end of the mission the car of the player is added to the garage, as with [`garage_show`](#garage_show), but without the window.

**Never used in unmodified game scripts**

---

#### **garage_generatecars**

Does nothing.

---

#### **garage_releasecars**

Does nothing.

**Never used in unmodified game scripts**

---

#### **garage_cansteal xx, yy**

Returns to variable `yy` whether the player knows how to steal cars of the type of car `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = does not know
- `1` = knows

**Example:** `garage_cansteal 1,0`

---

#### **garage_enablesteal nn**

The player learns to steal a group of production cars.

**Parameters**

- `nn` = letter of the group
  - `A` – Bolt Ace and other Bolts
  - `B` – Bolt B
  - `C` – Bolt V8
  - `D` – Schubert Six
  - `E` – Schubert Extra Six
  - `F` – Falconer
  - `G` – Crusader Chromium
  - `H` – Guardian Terraplane
  - `I` – Lassiter V16 Phaeton
  - `J` – Thor 810
  - `K` – Wright
  - `L` – Silver Fletcher
  - `M` – Lassiter V16 Roadster
  - `O` – Bruno Speedster 851
  - `P` – Celeste Marque 500
  - `Q` – Ulver Airstream
  - `R` – Thor 812
  - `S` – Lassiter V16 Fordor
  - `T` – Lassiter V16 Appolyon
  - `U` – Trautenberg Model J

**Source:** Mafia Script Data Reference – the cars behind the letters

**Example:** `garage_enablesteal O`

---

#### **freeride_enablecar xx**

Unlocks a bonus car.

**Parameters**

- `xx` = letter of the car
  - `A` – Bolt-Thrower
  - `B` – HotRod
  - `C` – Black Dragon 4WD
  - `D` – Mutagen FWD
  - `E` – Flamer
  - `F` – Masseur
  - `G` – Masseur Taxi
  - `H` – Demoniac
  - `I` – Crazy Horse
  - `J` – Bob Mylan 4WD
  - `K` – Disorder 4WD
  - `L` – Speedee 4WD
  - `M` – Luciferion FWD
  - `N` – Black Metal 4WD
  - `O` – Hillbilly 5.1 FWD
  - `P` – Flower Power
  - `Q` – Flame Spear 4WD
  - `R` – Manta Prototype
  - `S` – Caesar 8C Mostro
  - `T` – Manta Taxi FWD

**Source:** Mafia Script Data Reference – the cars behind the letters

**Example:** `freeride_enablecar O`

---

### 1.9 Police

The police notice only the player in the unmodified game. [`policemanager_forcearrest`](#policemanager_forcearrest-xx-yy--zz),
[`policemanager_add`](#policemanager_add-ssss) and [`policemanager_del`](#policemanager_del-ssss) are buggy even when used for the player, mainly when used
repeatedly during a mission: cops that were there before the change still chase the player although no
police icon is shown.

#### **policemanager_on [xx, yy]**

Enables the police system and registers the player, so [`policemanager_add`](#policemanager_add-ssss) is not needed for the player.

**Parameters**

- `xx` = text ID shown on the end screen after the player is arrested. `980000` ("You've been arrested") when omitted
- `yy` = cars used as backup, for roadblocks and for [`police_support`](#police_support-xx-yy-zz)
  - `0` or omitted = `poli00` 60%, `polimFor00` 20%, `polimTud00` 20%
  - nonzero = `polimFor00` 40%, `polimTud00` 40%, `polCad00` 20%
    - `poli00` - Schubert Six Police
    - `polimFor00` - Schubert Extra Six Fordor Police
    - `polimTud00` - Schubert Extra Six Tudor Police
    - `polCad00` - Lassiter V16 Police

**Notes**

- Has no effect when the police system is on: the parameters of a second call are ignored

**Example:** `policemanager_on 980000, 2`

---

#### **policemanager_add "ssss"**

Police will start reacting to the behavior of actor `ssss`.

**Parameters**

- `ssss` = name of the actor (not ID)

**Example:** `policemanager_add "Tommy"`

---

#### **policemanager_del "ssss"**

Police will stop reacting to the behavior of actor `ssss`.

**Parameters**

- `ssss` = name of the actor (not ID)

**Notes**

- During an active police state the icon disappears, but cops that were there before still chase the player

**Example:** `policemanager_del "Tommy"`

---

#### **policemanager_setspeed xx, yy**

Sets the speed limits of the police.

**Parameters**

- `xx` = speed in km/h above which the police give a fine. `61` by default
- `yy` = speed in km/h above which the police arrest the player. `101` by default

**Never used in unmodified game scripts**

---

#### **policemanager_forcearrest xx, yy [, zz]**

Police will attempt to arrest actor `xx`. The handcuffs icon appears after a cop sees the actor.

**Parameters**

- `xx` = ID of actor. An actor other than the player must be registered by [`policemanager_add`](#policemanager_add-ssss)
- `yy` = `1` = activate the handcuffs state, `0` = deactivate it
- `zz` = works only when `yy` is not `0`: `1` = also start the wanted substate, `0` or omitted = do not start it

**Example:** `policemanager_forcearrest 1, 1`

---

#### **police_speed_factor nn**

Speed coefficient of police cars during a chase.

**Parameters**

- `nn` = value `<0.0, 1.0>` — lower or higher values are sanitized

**Example:** `police_speed_factor 0.6`

---

#### **police_support xx, yy, zz**

Sends one police car with two cops after actor `xx`.

**Parameters**

- `xx` = ID of actor to chase. It must be a valid ID: one out of range is not always rejected and reads invalid memory
- `yy` = distance in metres. The car appears at least two thirds of it away from the actor
- `zz` = state the cops start with: `0` = handcuffs, nonzero = gun

**Notes**

- Gives the player no police state by itself. Without one the car appears and drives off, until the cops notice an offence
- Does nothing when the actor is not registered, when there are not two free cops or when no suitable place is found

**Never used in unmodified game scripts**

---

#### **policeitchforplayer xx**

Returns to variable `xx` whether the police are after the player and know who the player is.

**Returns**

- `0` = no police state, or the identity is not known
- `1` = the identity is known. Also returned during the arrest cutscene

**Example:** `policeitchforplayer 2`

---

#### **vlvp xx**

Returns to variable `xx` whether the police can see the player during an active police state.

**Returns**

- `0` = no police state, or no cop saw the player in the last 2 seconds
- `1` = the police see the player

**Example:** `vlvp 0`

---

#### **get_pm_state xx, yy, zz**

Returns to variable `yy` whether actor `xx` recently committed offence `zz`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable
- `zz` = type of offence
  - `0` - weapon seen
  - `1` - shooting
  - `2` - speeding
  - `3` - car contact
  - `4` - car crash
  - `5` - run over pedestrian
  - `6` - driving on sidewalk
  - `7` - unused
  - `8` - unused
  - `9` - violence
  - `10` - running a red light
  - `11` - car theft
  - `12` - traffic sign damaged
  - A number above `12` is read as `12`, a negative one as `0`

**Returns**

- `0` = not committed
- `1` = committed

**Example:** `get_pm_state 1, 0, 5`

---

#### **get_pm_humanstate xx, yy**

Returns to variable `yy` the police state of actor `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no police
- `1` = fine
- `2` = handcuffs
- `3` = gun

**Example:** `get_pm_humanstate 0, 0`

---

#### **get_pm_numpredators xx, yy**

Returns to variable `yy` the number of cops chasing actor `xx`, whether they see the actor or not.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Example:** `get_pm_numpredators 0, 0`

---

#### **get_pm_crashtime xx, yy**

Returns to variable `yy` how much is left of the countdown started by the last car crash of actor `xx`, in milliseconds.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no recent crash

**Notes**

- A crash sets the countdown to at most `20000`. A number higher than the one read before means a new crash

**Example:** `get_pm_crashtime 1, 0`

---

#### **get_pm_firetime xx, yy**

Returns to variable `yy` how much is left of the countdown started by the shooting of actor `xx`, in milliseconds.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no recent shooting

**Notes**

- Each shot adds `5000`, up to `60000`. A number higher than the one read before means new shots

**Example:** `get_pm_firetime 8,3`

---

#### **pm_showsymbol nn**

Shows a police icon without an offence. Works only when [`policemanager_on`](#policemanager_on-xx-yy) was not used in the mission.

**Parameters**

- `nn`
  - `0` – no icon
  - `1` – fine
  - `2` – handcuffs
  - `3` – gun
  - `4` – searching
  - `5` – transparent fine
  - `6` – transparent handcuffs
  - `7` – transparent gun
  - `8` – transparent searching

**Example:** `pm_showsymbol 3`

---

#### **pm_showprogress nn**

Shows the wanted bar under the police icon. Works only when [`policemanager_on`](#policemanager_on-xx-yy) was not used in the mission.

**Parameters**

- `nn` = `0` = hidden, nonzero = shown

**Never used in unmodified game scripts**

---

#### **pm_setprogress nn**

Sets how full the wanted bar is. Works only when [`policemanager_on`](#policemanager_on-xx-yy) was not used in the mission, together with [`pm_showsymbol`](#pm_showsymbol-nn) and [`pm_showprogress`](#pm_showprogress-nn).

**Parameters**

- `nn` = ID of variable with a number `<0.0, 1.0>` — lower or higher values are sanitized

**Example** (half full bar): `let flt[0] = 0.5` and then `pm_setprogress 0`

**Never used in unmodified game scripts**

---

#### **m7_zastavzkurvenepolise**

Removes the police cars that chase the player. In the game they appear again at the same positions.

**Notes**

- Works in every mission where [`policemanager_on`](#policemanager_on-xx-yy) was used

---

#### **actor_adddorici xx**

Hands actor `xx` over for removal: a car or an NPC is deleted as soon as it is more than 150 metres away from the camera.

**Parameters**

- `xx` = ID of actor

**Never used in unmodified game scripts**

---

### 1.10 Traffic, trains, bridges, planes and doors

#### **setcitytrafficvisible nn**

Shows or hides city traffic. Hidden cars keep driving, but have no collisions.

**Parameters**

- `nn` = `0` = hidden, `1` = visible

**Example:** `setcitytrafficvisible 1`

---

#### **settraffsectorsnd "ssss"**

Turns on the sounds of traffic cars in sector `ssss`. Belongs to the init script `TraffSndSect`.

**Parameters**

- `ssss` = name of the sector

**Source:** Mafia Script Data Reference – the place in `TraffSndSect`

**Example:** `SetTraffSectorSnd "Primary sector"`

---

#### **freeride_traffsetup**

Sets the density of traffic, pedestrians and police to what the player chose in the menu of Free Ride.

---

#### **taxidriver_enable nn**

Turns the work of a taxi driver on or off.

**Parameters**

- `nn` = `0` = off, `1` = the player can carry passengers

**Example:** `taxidriver_enable 1`

---

#### **isvalidtaxipassenger xx**

Returns to variable `xx` whether the player carries a taxi passenger.

**Returns**

- `0` = no
- `1` = yes

**Example:** `isvalidtaxipassenger 0`

---

#### **wagon_setevent xx, yy**

Event `yy` starts in this script when the way of wagon `xx` ends, and the wagon is switched off: at the end of the track, at an object without an owner, or at another wagon that is switched off.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the event

**Example:** `wagon_setevent 0, 1`

---

#### **wagon_getlastnode xx, yy**

Returns to variable `yy` the id of the web node that wagon `xx` drives to. At the end of the track that is the last node. The result is `0` while the wagon has no path yet.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Example:** `wagon_getlastnode 0, 0`

---

#### **bridge_shutdown xx, yy**

Stops the opening and closing of bridge `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = the bridge works, `1` = the bridge is stopped

**Example:** `bridge_shutdown 14, 1`

---

#### **airplane_start xx, yy, zz**

Plane `xx` starts to move on the ground along route `yy`.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the navigation point in `check.bin` of the mission
- `zz` = speed in km/h

**Example:** `airplane_start 0,10,40`

---

#### **airplane_start2 xx**

Plane `xx`, started by [`airplane_start`](#airplane_start-xx-yy-zz), takes off.

**Parameters**

- `xx` = ID of actor

**Example:** `airplane_start2 0`

---

#### **airplane_isdestroyed xx, yy**

Returns to variable `yy` whether both engines of plane `xx` are destroyed.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = no
- `1` = yes

**Example:** `airplane_isdestroyed 0, 0`

---

#### **airplaneshowdamage xx, yy**

Shows the damage bar of plane `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = hidden, `1` = shown

**Example:** `airplaneshowdamage 0, 1`

---

#### **door_open xx, yy**

Opens or closes door `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = close, `1` = open

**Notes**

- Does nothing while the door moves. A locked door does not open, but it can be closed

**Example:** `door_open 0,0`

---

#### **door_lock xx, yy**

Locks door `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = unlocked, `1` = locked

**Notes**

- Nobody opens a locked door, not even an NPC or [`door_open`](#door_open-xx-yy)

**Example:** `door_lock 0, 0`

---

#### **door_enableus xx, yy**

Sets whether the player can use door `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = `0` = no Action Button is shown, `1` = can be used

**Notes**

- NPCs and [`door_open`](#door_open-xx-yy) can open the door in both cases

**Example:** `door_enableus 4, 0`

---

#### **door_setopenpose xx, yy**

Puts door `xx` into an open position at once, without sound.

**Parameters**

- `xx` = ID of actor
- `yy` = how far in percent, a whole number: `0` = closed, `100` = fully open

**Example:** `door_setopenpose 1,80`

---

#### **door_getstate xx, yy**

Returns to variable `yy` the state of door `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = ID of variable

**Returns**

- `0` = open
- `1` = closed
- `2` = opening
- `3` = closing

**Example:** `door_getstate 0, 0`

---

### 1.11 Mission, saving and Free Ride

#### **change_mission "ssss", "tttt", nn**

Ends the current mission and loads mission `ssss`.

**Parameters**

- `ssss` = name of the mission folder
- `tttt` = name of the frame where the player appears in the new mission. The car the player sits in comes along. Can be empty
- `nn` = speed of the car in the new mission, `-1` = same speed

**Notes**

- Waits while the player is being arrested

**Example:** `change_mission "mise04-mesto", "start" , 4`

---

#### **endofmission xx, nnnn [, "ssss"]**

Fades the screen out and ends the mission.

**Parameters**

- `xx` = `0` = game over, `1` = return to the main menu
- `nnnn` = text ID shown on the end screen
- `ssss` = name of a sound to play

**Example:** `endofmission 0,22980001`

---

#### **getmissionnumber xx**

Returns to variable `xx` the number of the mission set by [`setmissionnumber`](#setmissionnumber-xx).

**Example:** `getmissionnumber 0`

---

#### **setmissionnumber xx**

Sets the number of the mission. It becomes valid after the next [`change_mission`](#change_mission-ssss-tttt-nn).

**Parameters**

- `xx` = value

**Example:** `setmissionnumber flt[0]`

---

#### **setmissionnameid nnnn**

Sets the name of the mission shown for the saved game.

**Parameters**

- `nnnn` = text ID

**Never used in unmodified game scripts**

---

#### **mission_objectives nnnn**

Adds an objective.

**Parameters**

- `nnnn` = text ID

**Example:** `mission_objectives 9960007`

---

#### **mission_objectivesremove nnnn**

Removes an objective.

**Parameters**

- `nnnn` = text ID

**Example:** `mission_objectivesremove 01960001`

---

#### **mission_objectivesclear**

Removes all objectives.

---

#### **autosavegame xx [, yy]**

Saves the game.

**Parameters**

- `xx` = number of the save, for example `5000`
- `yy` = `0` = no message. Any other number or omitted = "The game was saved" is shown

**Example:** `autosavegame 5580,0`

---

#### **autosavegamefull xx [, yy]**

Same as [`autosavegame`](#autosavegame-xx--yy), but saves all actors of the mission, not only the active ones.

**Example:** `autosavegamefull 5590`

---

#### **getlastsavenum xx**

Returns to variable `xx` the number of the last used save.

**Never used in unmodified game scripts**

---

#### **setfreeride nn**

Unlocks parts of Free Ride. Stays unlocked in the profile of the player.

**Parameters**

- `nn`
  - `1` – night city and night countryside
  - `2` – day city and day countryside
  - `3` – settings of traffic, pedestrian and police density, Free Ride Extreme

**Source:** Mafia Script Data Reference – what each level unlocks

**Example:** `setfreeride 1`

---

#### **freeride_scoreon xx**

Shows the score of Free Ride.

**Parameters**

- `xx` = `0` = hidden, `1` = shown

**Example:** `freeride_scoreon 1`

---

#### **freeride_scoreset xx**

Sets the score.

**Parameters**

- `xx` = value

**Example:** `freeride_scoreset flt[0]`

---

#### **freeride_scoreadd xx**

Adds to the score.

**Parameters**

- `xx` = value

**Example:** `freeride_scoreadd 100`

---

#### **freeride_scoreget xx**

Returns to variable `xx` the current score.

**Example:** `freeride_scoreget 0`

---

#### **racing_mission6_init ww, xx, yy, zz**

Prepares the race of mission 6.

**Parameters**

- `ww` = number of laps
- `xx` = number of opponents
- `yy` = number of the circuit
- `zz` = number of the car of the player

**Example:** `racing_mission6_init 5, 12, 0, 44`

---

#### **racing_mission6_start xx**

Starts the race of mission 6.

**Parameters**

- `xx` = ID of variable that receives the state of the race
  - `0` – failure
  - `1` – race completed
  - `2` – failure
  - `3` – no race was prepared by [`racing_mission6_init`](#racing_mission6_init-ww-xx-yy-zz)

**Notes**

- Waits until the race is finished

**Example:** `racing_mission6_start 0`

---

#### **racing_change_model xx, yy**

Changes the model of person `xx` to the driver who finished the race in place `yy`. Does nothing outside a race.

**Parameters**

- `xx` = ID of actor, a person
- `yy` = place in the race

**Never used in unmodified game scripts**

---

#### **racing_autoinvisible**

Adds the actor that owns the script to the list of cars hidden during a race.

**Never used in unmodified game scripts**

---

#### **noanimpreload**

Animations are not loaded in advance for the rest of the mission. Loading is faster, but the first use of an animation can slow the game down.

---

#### **use_lightcache**

Turns on the night models of the mission stored in `cache.bin`. Belongs to `GameInitStart` after [`game_nightmission`](#game_nightmission-nn).

**Source:** Mafia Script Data Reference – the night models and the place in `GameInitStart`

---

#### **game_nightmission nn**

Sets the mission as a night mission. It affects the lights of cars. Belongs to `GameInitStart`.

**Parameters**

- `nn` = `0` = day, `1` = night

**Source:** Mafia Script Data Reference – the place in `GameInitStart`

**Example:** `game_nightmission 1`

---

#### **citycaching_tick**

Loads the parts of the city around the camera at once. Used after the camera moved a long way.

**Source:** Mafia Script Data Reference – when to use the command

---

### 1.12 Events

The events are numbers of [`event`](#event-xx--yy) lines, see section 4. The commands with `xx, yy` accept a detector or
an NPC as `xx`. An invalid ID, usually `-1`, turns the event off.

#### **settimeoutevent xx, yy**

When the stopwatch of [`timeron`](#timeron-ww-xx-yy-zz) runs out, event `yy` starts in the script of actor `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the event

**Example:** `settimeoutevent -1,201`

---

#### **setplayerfireevent xx, yy**

When the player fires, event `yy` starts in the script of actor `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the event

**Example:** `setplayerfireevent 1,201`

---

#### **setplayerhornevent xx, yy**

When the player sounds the horn, event `yy` starts in the script of actor `xx`.

**Parameters**

- `xx` = ID of actor. An invalid ID turns off the event of [`setplayerfireevent`](#setplayerfireevent-xx-yy) instead of this one
- `yy` = number of the event

**Example:** `setplayerhornevent 1, 1`

---

#### **setplayerwfallevent xx, yy**

When the player falls into water, event `yy` starts in the script of actor `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the event

**Example:** `setplayerwfallevent 0, 1`

---

#### **setnpckillevent xx, yy, "ssss"**

When the player kills a pedestrian with model `ssss`, by hand or with a car, event `yy` starts in the script of actor `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the event
- `ssss` = name of the model

**Example:** `setnpckillevent 15, 100, "civil31.I3d"`

---

### 1.13 Screen, HUD and camera

#### **setcompass xx**

Sets the compass to point at frame `xx`.

**Parameters**

- `xx` = ID of frame, `-1` = the compass is hidden

**Example:** `setcompass 15`

---

#### **enablemap nn**

Sets whether the map can be shown.

**Parameters**

- `nn` = `0` = off, `1` = on

**Example:** `enablemap 1`

---

#### **timeron ww, xx, yy, zz**

Shows the stopwatch and starts the countdown.

**Parameters**

- `ww` = position of the hour hand (`1` to `12`)
- `xx` = position of the minute hand (`0` to `59`)
- `yy` = position of the second hand (`0` to `59`)
- `zz` = time left in seconds

**Notes**

- What happens at the end is set by [`settimeoutevent`](#settimeoutevent-xx-yy)

**Source:** Mafia Script Data Reference – the ranges of the hands

**Example:** `timeron 0,0,45,15`

---

#### **timeroff**

Hides the stopwatch and stops the countdown.

---

#### **timer_getinterval xx**

Returns to variable `xx` the time left on the stopwatch, in whole seconds.

**Returns**

- `0` = the stopwatch is not shown

**Never used in unmodified game scripts**

---

#### **timer_setinterval xx**

Sets the time left on the stopwatch. Does nothing when the stopwatch is not shown.

**Parameters**

- `xx` = ID of variable with the time in seconds

**Example:** `timer_setinterval 0`

---

#### **console_addtext xx**

Shows a white text in the lower left corner.

**Parameters**

- `xx` = text ID

**Example:** `console_addtext 3471`

---

#### **subtitle_add nnnn**

Shows a white text in the middle of the screen.

**Parameters**

- `nnnn` = text ID

**Example:** `subtitle_add 7201`

---

#### **intro_subtitle_add nnnn, mmmm**

Shows a series of white texts in the middle of the screen, one after another.

**Parameters**

- `nnnn` = first text ID
- `mmmm` = last text ID

**Never used in unmodified game scripts**

---

#### **subtitle**

Starts the end credits.

**Never used in unmodified game scripts**

---

#### **zatmyse xx [, yy]**

Fades the screen to black or back.

**Parameters**

- `xx` = `0` = from black, `1` = to black
- `yy` = duration in milliseconds, `500` when omitted

**Example:** `zatmyse 0`

---

#### **wingman_setindicator xx, yy, zz**

Shows the health of person `xx` with a portrait.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the portrait, `0` to `7`
- `zz` = position on the screen, `0` to `3`

**Example:** `wingman_setindicator 27, 1, 0`

---

#### **wingman_delindicator xx, yy**

Hides the health of person `xx`.

**Parameters**

- `xx` = ID of actor
- `yy` = position on the screen, `0` to `3`

**Example:** `wingman_delindicator 2, 0`

---

#### **dialog_begin xx, yy**

Starts the camera of a conversation.

**Parameters**

- `xx` = ID of the first actor
- `yy` = number of people in the conversation. Their IDs must follow each other: `dialog_begin 0, 2` = actors `0` and `1`

**Example:** `dialog_begin 0, 2`

---

#### **dialog_camswitch xx, yy**

Moves the camera behind the shoulder of person `xx`, looking at person `yy`. Works only between [`dialog_begin`](#dialog_begin-xx-yy) and [`dialog_end`](#dialog_end).

**Parameters**

- `xx`, `yy` = ID of actor

**Example:** `dialog_camswitch 0, 1`

---

#### **dialog_end**

Ends the conversation and returns the camera to the player.

---

#### **camera_lock xx**

Places the camera at frame `xx`, looking the way the frame faces, until [`camera_unlock`](#camera_unlock).

**Parameters**

- `xx` = ID of frame

**Example:** `camera_lock 0`

---

#### **camera_unlock**

Returns the camera to the player.

---

#### **getactivecamera xx**

Stores the camera as frame `xx`.

**Parameters**

- `xx` = new ID of frame

**Example:** `getactivecamera 0`

---

#### **camera_setfov xx**

Sets the field of view of the camera.

**Parameters**

- `xx` = value in degrees. The Mafia Script Data Reference gives the range `0` to `170` and `70` as the normal one

**Example:** `camera_setfov 70`

---

#### **camera_getfov xx**

Returns to variable `xx` the field of view of the camera in degrees.

**Never used in unmodified game scripts**

---

#### **camera_setrange xx, yy**

Sets the distance from the camera in which the scene is drawn.

**Parameters**

- `xx` = nearest distance in metres
- `yy` = farthest distance in metres

**Never used in unmodified game scripts**

---

#### **camera_setswing xx, yy, zz**

The scene sways from side to side, as on a ship.

**Parameters**

- `xx` = `1` = on, `0` = off
- `yy` = strength of the sway. The Mafia Script Data Reference gives degrees
- `zz` = ID of frame that does not sway

**Example:** `camera_setswing 1, 3, 59`

---

### 1.14 Film sequences

#### **loaddifferences "ssss"**

Loads the scene changes for a film sequence. Belongs before [`recload`](#recload-ssss) or [`recloadfull`](#recloadfull-ssss).

**Parameters**

- `ssss` = name of the file in the folder `diff`, with the extension `.chg`

**Source:** Mafia Script Data Reference – the order of the commands

**Example:** `loaddifferences "dif20x.chg"`

---

#### **cleardifferences**

Releases the data loaded by [`loaddifferences`](#loaddifferences-ssss).

---

#### **recloadfull "ssss"**

Starts film sequence `ssss`: takes the camera, hides the HUD and shows the black bars.

**Parameters**

- `ssss` = name of the file in the folder `records`. The extension `.rep` can be left out

**Example:** `recloadfull "record20x"`

---

#### **recload "ssss"**

Loads only which actors belong to film sequence `ssss`.

**Parameters**

- `ssss` = name of the file, same as in [`recloadfull`](#recloadfull-ssss)

**Example:** `recload "record04d.rep"`

---

#### **recaddactor xx [, "ssss"]**

Sets which actor plays the role of `ssss` in the film sequence.

**Parameters**

- `xx` = ID of actor
- `ssss` = name used in the recording

**Example:** `recaddactor 1,"car0"`

---

#### **recclear**

Clears the roles set by [`recaddactor`](#recaddactor-xx--ssss).

---

#### **recwaitforend**

Waits until the film sequence is finished.

---

#### **recunload**

Ends the film sequence started by [`recloadfull`](#recloadfull-ssss) and returns the camera and the HUD.

---

#### **setfilmmusic xx**

Adds a music track to the film sequence.

**Parameters**

- `xx` = ID of variable with the handle from [`stream_create`](#stream_create-xx-ssss)

**Example:** `setfilmmusic 0`

---

#### **getfilmmusic xx, yy**

Returns to variable `xx` the handle of a music track added by [`setfilmmusic`](#setfilmmusic-xx).

**Parameters**

- `xx` = ID of variable
- `yy` = position of the track in the list, the first one is `0`

**Returns**

- `-1` = no such track

**Example:** `getfilmmusic 0,0`

---

#### **play_avi_intro**

Plays the video `intro.avi`.

---

### 1.15 Sound and music

#### **playsound "ssss", ww, xx, yy [, zz] [, vv]**

Plays a sound at frame `ww`.

**Parameters**

- `ssss` = name of the file in the folder `sounds`, with the extension `.wav`
- `ww` = ID of frame. With an invalid ID the sound is played at the actor that owns the script
- `xx` = radius in metres
- `yy` = volume `<0.0, 1.0>`
- `zz` = ID of variable that receives the handle for [`playsoundstop`](#playsoundstop-xx--yy). When omitted, variable `0` receives it
- `vv` = fade in

**Example:** `PLAYSOUND "switch1.wav", -1, 15, 1`

---

#### **playsoundstop xx [, yy]**

Stops a sound started by [`playsound`](#playsound-ssss-ww-xx-yy--zz--vv).

**Parameters**

- `xx` = ID of variable with the handle
- `yy` = fade out, a whole number

**Example:** `playsoundstop 2`

---

#### **playsoundex xx, yy**

Plays a sound of the sound table on sound frame `xx`.

**Parameters**

- `xx` = ID of frame, must be a sound
- `yy` = number of the sound in `tables\sounds.dat`

**Example:** `playsoundex 3, 119`

---

#### **stopsound xx**

Stops sound frame `xx`.

**Parameters**

- `xx` = ID of frame, must be a sound

**Never used in unmodified game scripts**

---

#### **getsoundtime xx, yy**

Returns to variable `yy` the length of sound frame `xx` in milliseconds.

**Parameters**

- `xx` = ID of frame, must be a sound
- `yy` = ID of variable

**Never used in unmodified game scripts**

---

#### **sound_getvolume xx, yy**

Returns to variable `yy` the volume of sound frame `xx`, from `0` to `1`.

**Parameters**

- `xx` = ID of frame, must be a sound
- `yy` = ID of variable

**Example:** `sound_getvolume 0, 0`

---

#### **sound_setvolume xx, yy**

Sets the volume of sound frame `xx`.

**Parameters**

- `xx` = ID of frame, must be a sound
- `yy` = value `<0.0, 1.0>` — lower or higher values are sanitized

**Example:** `sound_setvolume 0, 0.55`

---

#### **soundfade ww, xx, yy, zz**

Changes the volume of sound frame `ww` smoothly.

**Parameters**

- `ww` = ID of frame, must be a sound
- `xx` = duration in milliseconds
- `yy` = volume at the start `<0.0, 1.0>`
- `zz` = volume at the end `<0.0, 1.0>`

**Notes**

- Waits until the change is finished

**Example:** `soundfade 0, 2000, 0, 1`

---

#### **stream_create xx, "ssss"**

Loads music track `ssss`.

**Parameters**

- `xx` = ID of variable that receives the handle for the other `stream_` commands
- `ssss` = path to the file

**Example:** `stream_create 0, "sounds\music\17 - Saras Theme.ogg"`

---

#### **stream_play xx**

Plays a music track and turns off the city music.

**Parameters**

- `xx` = ID of variable with the handle

**Example:** `stream_play 2`

---

#### **stream_pause xx**

Pauses a music track.

**Parameters**

- `xx` = ID of variable with the handle

**Example:** `stream_pause 0`

---

#### **stream_stop xx**

Stops a music track. It stays loaded and can be played again.

**Parameters**

- `xx` = ID of variable with the handle

**Example:** `stream_stop 2`

---

#### **stream_destroy xx**

Releases a music track from memory.

**Parameters**

- `xx` = ID of variable with the handle

**Example:** `stream_destroy 2`

---

#### **stream_fadevol ww, xx, yy, zz**

Changes the volume of a music track smoothly. The script does not wait.

**Parameters**

- `ww` = ID of variable with the handle
- `xx` = duration in milliseconds
- `yy` = volume at the start `<0.0, 1.0>`
- `zz` = volume at the end `<0.0, 1.0>`

**Example:** `stream_fadevol 2, 1, 0, 0.7`

---

#### **stream_setloop xx, yy**

Sets whether a music track repeats.

**Parameters**

- `xx` = ID of variable with the handle
- `yy` = `0` = played once, `1` = repeats

**Example:** `stream_setloop 1, 1`

---

#### **stream_getpos xx, yy**

Returns to variable `yy` the position in a music track in milliseconds.

**Parameters**

- `xx` = ID of variable with the handle
- `yy` = ID of variable. It is not changed when the track does not exist

**Never used in unmodified game scripts**

---

#### **stream_setpos xx, yy**

Moves a music track to another position.

**Parameters**

- `xx` = ID of variable with the handle
- `yy` = ID of variable with the position in milliseconds

**Never used in unmodified game scripts**

---

#### **stream_connect xx, yy**

Shows the picture of video `xx` on the surface of frame `yy`. Does nothing for a track without a picture.

**Parameters**

- `xx` = ID of variable with the handle
- `yy` = ID of frame, an ordinary object

**Never used in unmodified game scripts**

---

#### **citymusic_on**

Turns on the music of the city and countryside.

---

#### **citymusic_off**

Turns off the music of the city and countryside. A track that plays fades out in 5 seconds.

---

### 1.16 Weather

#### **weather_preparebuffer nn**

Reserves memory for rain. Belongs to `GameInitEnd`.

**Parameters**

- `nn` = size, the game uses `3900`

**Source:** Mafia Script Data Reference – the place in `GameInitEnd`

**Example:** `weather_preparebuffer 3900`

---

#### **weather_setparam xx, yy**

Sets one property of rain.

**Parameters**

- `xx` = name of the property. The ranges come from the Mafia Script Data Reference
  - `ON` = `0` = no rain, `1` = rain
  - `MAX_CNT` = number of drops, `100` to `50000`
  - `SPEED` = speed, `20` to `40`
  - `LEN` = length of drops, `0.5` to `1`
  - `WIDTH` = width of drops, `0.02` to `0.05`
  - `MAX_DIST` = how far the rain is visible, `20` to `40`
  - `MAX_HEIGHT` = how high the rain is visible, `10` to `30`
  - `DIR_X`, `DIR_Y`, `DIR_Z` = direction
  - `COLORH`, `COLORL` = colours
  - `SECTORS` = `1` = no rain inside other sectors, for example in buildings, `0` = rain everywhere. `1` by default
  - `DUMMIES` = `1` = no rain inside the boxes the mission marks for it, `0` = rain also there. `1` by default
  - `MODE` = `1` = snow, any other number = rain
- `yy` = value

**Notes**

- The graphics settings of the player still limit `ON` and `MAX_CNT`

**Example:** `weather_setparam MAX_CNT, 0`

---

#### **weather_reset**

Sets the properties of rain to default. `ON` and `MODE` stay as they are.

---

### 1.17 Mathematics

#### **math_cos xx**

Replaces the angle in variable `xx` with its cosine. The angle is in degrees.

**Example:** `math_cos 3`

---

#### **math_sin xx**

Replaces the angle in variable `xx` with its sine. The angle is in degrees.

**Never used in unmodified game scripts**

---

#### **math_abs xx**

Removes the minus sign from variable `xx`.

**Never used in unmodified game scripts**

---

#### **vect_set ww, xx, yy, zz**

Sets vector `ww` to the numbers `xx`, `yy`, `zz`.

**Example:** `vect_set 0, 20.580, 16.400, -16.115`

---

#### **vect_copy xx, yy**

Copies vector `yy` to vector `xx`. The two should not overlap.

**Example:** `vect_copy 8, 2`

---

#### **vect_add_vect xx, yy**

Adds vector `yy` to vector `xx`.

**Never used in unmodified game scripts**

---

#### **vect_sub_vect xx, yy**

Subtracts vector `yy` from vector `xx`.

**Example:** `vect_sub_vect 8, 5`

---

#### **vect_mul_scl xx, yy**

Multiplies vector `xx` by a number.

**Parameters**

- `yy` = value

**Example:** `vect_mul_scl 8, -1`

---

#### **vect_mul_vect xx, yy**

Multiplies each part of vector `xx` by the same part of vector `yy`.

**Never used in unmodified game scripts**

---

#### **vect_mul_quat xx, yy**

Rotates vector `xx` by quaternion `yy`.

**Never used in unmodified game scripts**

---

#### **vect_mul_matrix xx, yy**

Transforms vector `xx` by matrix `yy`, including its position.

**Never used in unmodified game scripts**

---

#### **vect_cross xx, yy**

Replaces vector `xx` with the cross product of vectors `xx` and `yy`.

**Never used in unmodified game scripts**

---

#### **vect_normalize xx**

Changes the length of vector `xx` to `1`. A zero vector becomes `0, 1, 0`.

**Never used in unmodified game scripts**

---

#### **vect_inverse xx**

Reverses the direction of vector `xx`.

**Never used in unmodified game scripts**

---

#### **vect_magnitude xx, yy**

Returns to variable `yy` the length of vector `xx`.

**Example:** `vect_magnitude 12, 18`

---

#### **vect_angleto xx, yy, zz**

Returns to variable `zz` the angle between vectors `xx` and `yy`. The angle is in radians, not in degrees.

**Never used in unmodified game scripts**

---

#### **matrix_zero xx**

Sets matrix `xx` to zeros.

**Never used in unmodified game scripts**

---

#### **matrix_identity xx**

Sets matrix `xx` to the identity matrix, which changes nothing when used.

**Never used in unmodified game scripts**

---

#### **matrix_copy xx, yy**

Copies matrix `yy` to matrix `xx`.

**Never used in unmodified game scripts**

---

#### **matrix_inverse xx**

Inverts matrix `xx`.

**Never used in unmodified game scripts**

---

#### **matrix_mul xx, yy**

Multiplies matrix `xx` by matrix `yy`.

**Never used in unmodified game scripts**

---

#### **quat_copy xx, yy**

Copies quaternion `yy` to quaternion `xx`.

**Never used in unmodified game scripts**

---

#### **quat_make xx, yy, zz**

Sets quaternion `xx` to a rotation around an axis.

**Parameters**

- `yy` = vector with the axis
- `zz` = ID of variable with the angle in radians

**Never used in unmodified game scripts**

---

#### **quat_setdir xx, yy, zz**

Sets quaternion `xx` to a rotation that faces a direction.

**Parameters**

- `yy` = vector with the direction
- `zz` = ID of variable with the turn around that direction

**Never used in unmodified game scripts**

---

#### **quat_extract xx, yy, zz**

Splits quaternion `xx` into an axis and an angle, the opposite of [`quat_make`](#quat_make-xx-yy-zz).

**Parameters**

- `yy` = vector that receives the axis
- `zz` = ID of variable that receives the angle

**Never used in unmodified game scripts**

---

#### **quat_inverse xx**

Changes the sign of all four parts of quaternion `xx`. It is not the opposite rotation.

**Never used in unmodified game scripts**

---

#### **quat_normalize xx**

Changes the length of quaternion `xx` to `1`.

**Never used in unmodified game scripts**

---

#### **quat_getrotmatrix xx, yy**

Converts quaternion `xx` to rotation matrix `yy`.

**Never used in unmodified game scripts**

---

#### **quat_rotbymatrix xx, yy**

Meant to rotate quaternion `xx` by matrix `yy`.

**Notes**

- Has no effect: the result is computed and not stored

**Never used in unmodified game scripts**

---

#### **quat_add xx, yy**

Adds quaternion `yy` to quaternion `xx`.

**Never used in unmodified game scripts**

---

#### **quat_sub xx, yy**

Subtracts only the first part (w) of quaternion `yy` from quaternion `xx`. The other three parts are added.

**Never used in unmodified game scripts**

---

#### **quat_mul_scl xx, yy**

Multiplies quaternion `xx` by a number.

**Parameters**

- `yy` = value

**Never used in unmodified game scripts**

---

#### **quat_mul_quat xx, yy**

Joins the rotation of quaternion `yy` to quaternion `xx`.

**Never used in unmodified game scripts**

---

#### **quat_dot xx, yy, zz**

Returns to variable `zz` the dot product of quaternions `xx` and `yy`.

**Never used in unmodified game scripts**

---

#### **quat_slerp ww, xx, yy, zz**

Sets quaternion `ww` to a rotation between quaternions `xx` and `yy`.

**Parameters**

- `zz` = ID of variable with the position between them, `0` to `1`

**Never used in unmodified game scripts**

---

### 1.18 Developer commands

#### **dan_internal_1**

Creates a Thunderbird next to the East Marshall Bridge. It is not saved with the game.

**Never used in unmodified game scripts**

---

#### **dan_internal_2**

Plays the sound `system\m_pravda.wav`.

**Never used in unmodified game scripts**

---

## 2. Commands processed by `detector_program_process`

These commands work only in the script of a detector. In any other script they do nothing.

**Who the detector reacts to**

Each detector has a number that says which kinds of people [`detector_inrange`](#detector_inrange-xx-yy) counts. The number is
stored with the detector in `scene2.bin` of the mission. No script command changes it, so it must be set
in the mission file, for example with a mission editor. To count more kinds, add their numbers together:

| Number | Who is counted |
|---:|---|
| `1` | the player |
| `2` | NPCs that follow the player, for example Paulie and Sam |
| `4` | police that the game creates during the mission |
| `8` | other NPCs that do not follow the player, for example guards |
| `16` | enemies |
| `32` | four NPCs in `MISE07-SARA` and `MISE10-LETISTE`, their common role is not known |
| `64` | an aggressive driver thrown out of a stolen car |
| `128` | civilians |
| `256` | one helper NPC in `EXTREME` |

- `1` = only the player. Most detectors that use the command have this number
- `3` = the player and the followers (`1` + `2`). With it `detector_konec` in `MISE01` waits until more than one of them is near
- `129` = the player and civilians (`1` + `128`)
- `0` = nobody, the command always returns `0`
- The kind belongs to the NPC in the given mission, not to the character: Paulie is a follower in most missions, but not in all

The number has no effect on the other commands:

- [`detector_waitforuse`](#detector_waitforuse-nnnn--yy) waits for the player. An NPC can use the detector only by [`enemy_use_detector`](#enemy_use_detector-xx)
- [`detector_waitforhit`](#detector_waitforhit) and [`detector_createdyncoll`](#detector_createdyncoll) react to a hit from anybody

#### **detector_inrange xx, yy**

Returns to variable `xx` the number of people near the detector. Only the kinds of people the detector is set to react to are counted.

**Parameters**

- `xx` = ID of variable
- `yy` = distance in metres, a whole number

**Returns**

- `0` = nobody
- `x` = number of people

**Example:** `detector_inrange 0,3`

---

#### **detector_waitforuse [nnnn] [, yy]**

Shows the Action Button at the detector and waits until somebody uses it.

**Parameters**

- `nnnn` = text ID shown when there are more actions in one place
- `yy` = `0` or omitted = usable only from the sector the detector belongs to, `1` = usable from any sector

**Source:** Mafia Script Data Reference – when the text is shown

**Example:** `detector_waitforuse 10970001`

---

#### **detector_waitforhit**

Waits until the object is hit by a shot or an explosion.

---

#### **detector_createdyncoll**

Gives the detector collisions that react to hits, without waiting. A hit starts the event `detector_hit`.

**Never used in unmodified game scripts**

---

#### **detector_erasedyncoll**

Removes the collisions created by [`detector_createdyncoll`](#detector_createdyncoll).

**Never used in unmodified game scripts**

---

#### **program_storage**

Switches the detector off. The script stays on this line.

**Notes**

- In a script started by [`call`](#call-xx) it is skipped

**Never used in unmodified game scripts**

---

## 3. Commands processed by `entity_process_command`

These commands work only in the script of an NPC and always control that NPC. A script of a detector or
of the mission does not compile them. Every command that starts with `enemy_` can also be written with
`entity_`, for example `entity_move`, except [`enemy_nevyhazuj`](#enemy_nevyhazuj). The headings show the only spelling
where there is just one.

Commands marked "**AI**" hand the NPC over to the artificial intelligence for the action. The script
waits until the action is finished.

### 3.1 Movement

#### **enemy_move xx [, yy]**

The NPC goes to navigation point `xx`. **AI**

**Parameters**

- `xx` = value, number of the point in `check.bin` of the mission
- `yy` = `run` = runs. Any other text or none = walks

**Example:** `enemy_move 24`

---

#### **enemy_move_to_frame xx, yy [, zz]**

The NPC goes to frame `xx`. **AI**

**Parameters**

- `xx` = ID of frame
- `yy` = how close in metres
- `zz` = `run` = runs. Any other text or none = walks

**Example:** `enemy_move_to_frame 0, 1, run`

---

#### **enemy_move_to_car xx, yy [, zz]**

The NPC goes to a door of car `xx`, but does not get in. **AI**

**Parameters**

- `xx` = ID of actor
- `yy` = number of the seat
- `zz` = `run` = runs. Any other text or none = walks

**Example:** `enemy_move_to_car 12, 0`

---

#### **entity_action_move xx [, yy]**

The NPC goes to navigation point `xx`. **AI**

**Parameters**

- `xx` = number of the point
- `yy` = `AI_FINDFX_SHORTEST` or omitted = shortest way, `AI_FINDFX_CORNERNEAR` = way along corners

**Never used in unmodified game scripts**

---

#### **enemy_action_follow ww, xx [, yy...]**

The NPC follows actor `ww`. **AI**

**Parameters**

- `ww` = ID of actor
- `xx` = distance to keep in metres
- `yy`, ... = any of these words
  - `return` = ends when the NPC gets close enough
  - `nolink` = does not get into cars
  - `nonext` = the script stays on this line even after the action ends
  - `crouch` = crouches when the followed actor crouches
  - `target, nn` = the group walks to frame `nn`

**Example:** `enemy_action_follow 0,3,nonext`

---

#### **enemy_action_runaway xx, yy [, return]**

The NPC runs away from actor `xx`. **AI**

**Parameters**

- `xx` = ID of actor
- `yy` = distance in metres. `1` or less means `20`
- `return` = ends when the NPC is safe

**Example:** `enemy_action_runaway 0, 150, return`

---

#### **enemy_action_runcloserto xx, yy, zz**

The NPC runs closer to actor `xx`. **AI**

**Parameters**

- `xx` = ID of actor
- `yy` = distance to reach in metres
- `zz` = allowed difference in metres

**Never used in unmodified game scripts**

---

#### **enemy_action_stepaway xx**

The NPC steps out of the way of actor `xx`. **AI**

**Parameters**

- `xx` = ID of actor

**Never used in unmodified game scripts**

---

#### **enemy_action_strafe xx, yy...**

The NPC moves sideways. **AI**

**Parameters**

- `xx` = duration in milliseconds, or the distance with the word `distance`
- `yy`, ... = any of the words `distance`, `run`, `crouch`, `left`, `right`, `testcol`, `standup`. At least one is needed

**Never used in unmodified game scripts**

---

#### **enemy_action_jump [xx...]**

The NPC jumps, or climbs when no direction is given. **AI**

**Parameters**

- `xx`, ... = any of the words `left`, `right`, `front`, `testcol`, `standup`

**Never used in unmodified game scripts**

---

#### **entity_action_carjump [repeat]**

The NPC jumps out of the way of a car. The script does not wait.

**Parameters**

- `repeat` = the NPC keeps watching for cars, otherwise it looks only once

**Never used in unmodified game scripts**

---

#### **entity_findcorner [xx]**

The NPC walks to cover behind a corner. The script does not wait, use [`enemy_wait`](#enemy_wait).

**Parameters**

- `xx` = ID of actor to hide from

**Never used in unmodified game scripts**

---

#### **enemy_enter_door xx [, close]**

The NPC walks through door `xx` and opens it when needed. Waits until it is done.

**Parameters**

- `xx` = ID of actor
- `close` = also closes the door behind

**Never used in unmodified game scripts**

---

#### **enemy_use_railway xx**

The NPC waits for a tram or elevated train standing in a station and boards it. Waits until it is done.

**Parameters**

- `xx` = how far the train can be, in metres

**Example:** `enemy_use_railway 10`

---

#### **enemy_exit_railway**

The NPC gets off at the next station. Waits until it is done.

---

#### **enemy_block_checkpoint nn**

Closes navigation point `nn` for all NPCs.

**Parameters**

- `nn` = number of the point

**Example:** `enemy_block_checkpoint 20`

---

#### **enemy_narohysevyser**

The NPC no longer hides behind corners in a fight.

---

#### **enemy_stop**

Stops the walking, looking and animation of the NPC started by the script.

---

#### **enemy_wait**

Waits until the NPC finishes talking, turning or walking started by the script.

---

### 3.2 Looking, talking and animations

#### **enemy_look xx**

The NPC turns to actor `xx`. The script does not wait, use [`enemy_wait`](#enemy_wait).

**Parameters**

- `xx` = ID of actor

**Example:** `enemy_look 1`

---

#### **enemy_lookto xx**

The NPC turns to navigation point `xx`. The script does not wait, use [`enemy_wait`](#enemy_wait).

**Parameters**

- `xx` = number of the point in `check.bin` of the mission, not an ID of actor

**Example:** `enemy_lookto 5`

---

#### **enemy_turnback xx**

The NPC turns its back on actor `xx`. Waits until it is done.

**Parameters**

- `xx` = ID of actor

**Never used in unmodified game scripts**

---

#### **enemy_action_sidelook xx, yy**

The NPC turns the head to actor `xx` for a while. **AI**

**Parameters**

- `xx` = ID of actor
- `yy` = time in milliseconds

**Example:** `enemy_action_sidelook 1, 2000`

---

#### **enemy_action_backlook xx**

The NPC looks around for 2 seconds. **AI**

**Parameters**

- `xx` = has no effect, but must be written

**Example:** `enemy_action_backlook 5000`

---

#### **enemy_watch vv, ww, xx, yy, zz**

Returns to variable `xx` whether person `vv` can see actor `ww`.

**Parameters**

- `vv` = ID of actor, a person
- `ww` = ID of actor
- `xx` = ID of variable
- `yy` = how directly the person must look, a higher number is stricter
- `zz` = highest distance in metres

**Returns**

- `0` = does not see
- `1` = sees

**Never used in unmodified game scripts**

---

#### **enemy_talk [xx,] yyyy [, zz]**

Person `xx` says line `yyyy`. The script does not wait, use [`enemy_wait`](#enemy_wait).

**Parameters**

- `xx` = ID of actor. When only `yyyy` is written, the NPC that owns the script speaks
- `yyyy` = text ID. The sound has the same number
- `zz` = playback options, same as in [`human_talk`](#human_talk-xx-yyyy--zz). Can be written only together with `xx`

**Example:** `enemy_talk 0, 02950215, 2`

---

#### **enemy_shut_up xx**

Turns the comments of the NPC off or on.

**Parameters**

- `xx` = `yes` = silent, `no` = talks

**Example:** `enemy_shut_up no`

---

#### **enemy_playanim "ssss" [, xx] [, simple]**

The NPC plays animation `ssss`. The script does not wait for its end.

**Parameters**

- `ssss` = name of the animation
- `xx` = ID of variable that receives the length of the animation in milliseconds
- `simple` = the animation is played only once, otherwise it repeats

**Example:** `enemy_playanim "x barman umyvani.i3d"`

---

#### **enemy_stopanim**

Ends the animation started by [`enemy_playanim`](#enemy_playanim-ssss--xx--simple).

---

#### **enemy_action_phonecall xx**

The NPC goes to a telephone and calls the police. Gives up after 40 seconds. **AI**

**Parameters**

- `xx` = number of the telephone in the mission

**Never used in unmodified game scripts**

---

### 3.3 Cars

#### **enemy_usecar [xx, yy]**

The NPC gets into car `xx`. Without parameters it gets out.

**Parameters**

- `xx` = ID of actor
- `yy` = number of the seat

**Notes**

- The NPC must stand within 3 metres of the car and the seat must be free, otherwise the command is skipped. It waits until the car stops

---

#### **enemy_kickdriver xx**

The NPC pulls person `xx` out of the car. **AI**

**Parameters**

- `xx` = ID of actor

**Never used in unmodified game scripts**

---

#### **enemy_nevyhazuj**

The NPC never pulls anybody out of a car.

---

#### **compareownerwith xx, yy, zz**

Jumps according to whether the NPC sits in car `xx`.

**Parameters**

- `xx` = ID of actor. With an empty ID the command asks whether the NPC is on foot
- `yy` = label when it is true
- `zz` = label when it is false

**Notes**

- Both labels must be numbers: any other text is read as `0`

**Example:** `compareownerwith 2,-1,102`

---

#### **enemy_car_moveto xx, yy [, zz]**

The NPC drives car `xx` to frame `yy`. Waits until the car arrives.

**Parameters**

- `xx` = ID of actor, the NPC must sit in it
- `yy` = ID of frame
- `zz`
  - omitted = drives through the goal by road
  - `stop` = stops at the goal
  - `natvrdo` = drives through the goal and does not brake before it
  - `vzad` = drives there directly in reverse
  - `stopvzad` = drives there directly in reverse and stops

**Notes**

- When four parameters are written, the word is read from the fourth

**Source:** Mafia Script Data Reference – the meaning of `natvrdo`

**Example:** `enemy_car_moveto 1,0`

---

#### **enemy_car_hunt vv, ww [, xx]**

The NPC chases actor `ww` in car `vv`. Waits until the chase ends.

**Parameters**

- `vv` = ID of actor, the car
- `ww` = ID of actor
- `xx`
  - `sledovani` or omitted = keeps a distance
  - `robertek` = hits the rear of the car
  - `bokovka` = hits the side of the car
  - `zpet ni krok` = overtakes the car and blocks it

**Notes**

- More parameters can be written, but have no effect

**Source:** Mafia Script Data Reference – the meaning of the words

**Example:** `enemy_car_hunt 0,1,robertek`

---

#### **enemy_car_escape uu, vv, ww [, stop] [, xx, yy, zz]**

The NPC drives car `uu` away from actor `vv` to frame `ww`. Waits until the escape ends.

**Parameters**

- `uu`, `vv` = ID of actor
- `ww` = ID of frame
- `stop` = stops at the goal. Any other text, for example `-1`, means not to stop
- `xx` = speed in km/h, `30` when omitted
- `yy` = distance to keep from actor `vv`, `1000` when omitted
- `zz` = strength of acceleration, `1` when omitted

**Example:** `enemy_car_escape 0, 1, 0, -1, 40, 70, 1`

---

### 3.4 Behaviour and fighting

#### **enemy_vidim nn**

Sets whether the NPC reacts to what it sees and hears.

**Parameters**

- `nn` = `0` = does not react, `1` or omitted = reacts

**Example:** `enemy_vidim 0`

---

#### **enemy_action_fire xx [, yy]**

The NPC attacks actor `xx`. **AI**

**Parameters**

- `xx` = ID of actor
- `yy` = distance from which it shoots, in metres. When omitted, it depends on the weapon

**Example:** `enemy_action_fire 3`

---

#### **enemy_naserse xx [, yy]**

Makes the NPC angry at actor `xx`, as if the actor hit its friend.

**Parameters**

- `xx` = ID of actor
- `yy` = strength, `50` when omitted

**Example:** `enemy_naserse 3`

---

#### **enemy_actionsclear**

Cancels all actions of the artificial intelligence of the NPC.

---

#### **enemy_brainwash**

The NPC forgets its enemies and what it saw. Also cancels [`enemy_lockstate`](#enemy_lockstate-xx--yy--zz).

---

#### **enemy_getstate xx**

Returns to variable `xx` the behaviour of the NPC. The numbers are the same as in [`getenemyaistate`](#getenemyaistate-xx-yy).

**Example:** `enemy_getstate 0`

---

#### **enemy_setstate xx [, yy]**

Puts the NPC into a behaviour at once and turns off its reactions, as [`enemy_vidim 0`](#enemy_vidim-nn) does.

**Parameters**

- `xx` = `sleep`, `freeze`, `runaway`, `hostile` or `search`
- `yy` = distance used by the behaviour, `0` when omitted

**Example:** `enemy_setstate freeze`

---

#### **enemy_lockstate xx [, yy] [, zz]**

Sets how the NPC behaves once the artificial intelligence takes over. The rest of its behaviour is not changed.

**Parameters**

- `xx`
  - `fight_dogfight` = fights and goes after the enemy
  - `fight_guard` = fights from one place, crouches
  - `fight_guard_stand` = fights from one place, stands
  - `fight_guard_nohostile` = guards one place, is not hostile
  - `panic_freeze` = panics and stays in place
  - `panic_runaway` = panics and runs away
  - `hostile_hostile` = is hostile
  - `hostile_search` = is hostile and searches for the enemy
- `yy` = distance used by the behaviour, `0` when omitted
- `zz` = `now` = also cancels the current actions, `unlock` = cancels the setting

**Source:** Mafia Script Data Reference – the meaning of the words for `xx`

**Example:** `enemy_lockstate fight_guard, 1`

---

#### **enemy_blastfire**

When the enemy sits in a car, the NPC aims at its tank.

---

#### **enemy_ignore_corpse**

The NPC does not react to dead bodies.

---

#### **enemy_az_po_panice_hovno**

When the NPC panics, nothing changes its behaviour any more.

---

#### **enemy_followplayer xx**

Turns on the following of the player in and out of cars.

**Parameters**

- `xx` = `yes` = follows, `no` = does not follow

**Example:** `enemy_followplayer yes`

---

#### **enemy_naprdelivaute xx**

The NPC stays sitting in the car while it shoots.

**Parameters**

- `xx` = `yes` = stays in the car, `no` = gets out when needed

**Example:** `enemy_naprdelivaute yes`

---

#### **enemy_podvadim_jak xx**

Sets whether the NPC cheats when it looks for the enemy.

**Parameters**

- `xx` = `tretera` = always knows where the enemy is, `slusny_clovek` = does not cheat

**Example:** `enemy_podvadim_jak tretera`

---

#### **enemy_arrest_player**

The NPC starts to arrest the player as a cop. The handcuffs icon is shown.

---

#### **enemy_use_detector xx**

The NPC uses detector `xx`, which waits on [`detector_waitforuse`](#detector_waitforuse-nnnn--yy).

**Parameters**

- `xx` = ID of actor

**Example:** `enemy_use_detector 1`

---

### 3.5 Groups

#### **enemy_group_new xx**

Creates an empty group of NPCs. Members of a group help each other.

**Parameters**

- `xx` = ID of variable that receives the number of the group

**Example:** `enemy_group_new 0`

---

#### **enemy_group_add xx, yy [, zz]**

Adds NPC `yy` to a group.

**Parameters**

- `xx` = ID of variable with the number of the group
- `yy` = ID of actor, not the player
- `zz` = `receive` = only learns about attacks on others, `cast` = only tells others about attacks on itself. When omitted, both

**Example:** `enemy_group_add 0, 5`

---

#### **enemy_group_del xx, yy**

Removes NPC `yy` from a group.

**Parameters**

- `xx` = ID of variable with the number of the group
- `yy` = ID of actor

**Example:** `enemy_group_del 0, 5`

---

#### **enemy_group_addcar xx, yy [, zz]**

Adds car `yy` to a group. The members use it to chase the enemy.

**Parameters**

- `xx` = ID of variable with the number of the group
- `yy` = ID of actor
- `zz` = strength of acceleration in the chase, `1` when omitted

**Example:** `enemy_group_addcar 0, 0, 0.53`

---

#### **enemy_group_chcipni_hajzle xx, yy**

The whole group attacks actor `yy`.

**Parameters**

- `xx` = ID of variable with the number of the group
- `yy` = ID of actor

**Example:** `enemy_group_chcipni_hajzle 0, 4`

---

### 3.6 Boxes

#### **enemy_box_goto xx [, yy]**

The NPC goes to the nearest box of group `xx`. With a box in the hands it goes to the place where the box belongs. **AI**

**Parameters**

- `xx` = number of the group from [`fuckingbox_add`](#fuckingbox_add-xx-ssss)
- `yy` = how close in metres, `2` when omitted

**Example:** `enemy_box_goto 0`

---

#### **enemy_box_take xx**

The NPC picks up the nearest box of group `xx`.

**Parameters**

- `xx` = number of the group

**Example:** `enemy_box_take 1`

---

#### **enemy_box_put**

The NPC puts the carried box to its place.

---

### 3.7 Developer commands

#### **entity_text ssss**

Opens a window with text `ssss`. Waits until it is closed.

**Parameters**

- `ssss` = text without quotation marks, at most 31 characters

**Never used in unmodified game scripts**

---

#### **entity_bluescreen**

Opens a window with a built-in text. Waits until it is closed.

**Never used in unmodified game scripts**

---

#### **entity_debug_graphs xx, yy**

Does nothing.

**Parameters**

- `xx` = `preffers`, `corners`, `crouch` or `hitstat`
- `yy` = `y` or `n`

**Never used in unmodified game scripts**

---

## 4. Commands without a processing method

### 4.1 Marks in a script

These lines are only places other commands jump to. When the script reaches them, it continues on the
next line.

#### **label xx**

Place for [`goto`](#goto-xx), [`gosub`](#gosub-xx) and the commands with a label.

**Parameters**

- `xx` = name of the label. When a name is used more than once, the last one in the script is used

**Example:** `label 333`

---

#### **event xx [, yy]**

Start of an event handler. It interrupts the script when the event happens and must end with [`return`](#return).

**Parameters**

- `xx` = number of the event for [`setevent`](#setevent-xx-yy-zz) and the commands of section 1.12, or one of these names
  - `use_ab` – the player uses the Action Button on the NPC, see [`human_createab`](#human_createab-xx)
  - `death` – the NPC died
  - `enemy_to_AI` – the artificial intelligence takes over the NPC
  - `enemy_to_Script` – the script takes over the NPC again
  - `hit_from_player` – the player hit the NPC
  - `detector_hit` – the detector was hit, see [`detector_createdyncoll`](#detector_createdyncoll)
  - Any other text is read as `0`
- `yy` = text ID shown with the Action Button of `use_ab`

**Notes**

- An event cannot interrupt another event handler

**Example:** `event use_ab,10970007`

---

### 4.2 Commands that are ignored

#### **human_candie xx**

Compiles, but does nothing. The game scripts still use it.

**Example:** `human_candie 3`

---

### 4.3 Commands that do not compile

The game knows the names of these commands, but not their parameters. The line is left out and the rest
of the script runs.

#### **beep**

Developer command.

---

#### **debug_text "ssss"**

Developer command. The Mafia Script Data Reference describes it as showing text `ssss` during debugging.

---

#### **debug_getframeinfo**

Developer command.

**Never used in unmodified game scripts**

---

#### **[break]**

Developer command.

---

#### **[debug_me]**

Developer command.

---

#### **[debug_stop]**

Developer command.

**Never used in unmodified game scripts**

---

#### **[dan_debug]**

Developer command.

**Never used in unmodified game scripts**

---

## Open items

| Command | What is not known |
|---|---|
| [`m7_zastavzkurvenepolise`](#m7_zastavzkurvenepolise) | the code that brings the police cars back |
