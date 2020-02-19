# Why SolidRed?
The purpose of the solidred project is threefold:
* to provide a hack that provides the original gen 1 experience without any game breaking bugs.
* to provide a solid baserom, free of vanilla bugs, to make future gen 1 hacks from.
* to provide a central repository of documented fixes for vanilla bugs to be applied to existing gen 1 hacks.

This repository does not add any quality of life changes, nor insert future generation additions, nor change any design choices made in the original game. It's purpose is simply to fix bugs and glitches.

## Things Fixed in this ROM
Note: The bug is currently fixed only if it is checked off. 

### Big and Well Known

* [X] **Encounter tile glitch** [[G]](https://glitchcity.info/wiki/2x2_block_encounter_glitches) [[Commit]](https://github.com/tustin2121/solidred/commit/dd24eeb13d16490d47cedc9d119bb007939d1715) [[Documented]](https://github.com/tustin2121/solidred/wiki/Fix:-Encounter-Tile-Check-Discrepancy)
	* [X] **Cinnabar Coast tiles** (The ability to run into unintended pokemon on Cinnabar Coast).
	* [X] **Old Man Glitch** [[B]](https://bulbapedia.bulbagarden.net/wiki/Old_man_glitch)
	* [X] **Fight Safari Zone Pokémon trick** [[B]](https://bulbapedia.bulbagarden.net/wiki/Fight_Safari_Zone_Pok%C3%A9mon_trick)
	* [X] **Viridian Forest flower tiles** (they give no encounters)
* [ ] **Glitch City** [[B]](https://bulbapedia.bulbagarden.net/wiki/Glitch_City) (Default to a valid city where possible)
* [ ] **Glitch Mons** (Provide proper error handling pokemon for undefined/glitch mons).
* [ ] **Super Glitch** [[B]](https://bulbapedia.bulbagarden.net/wiki/Super_Glitch_(move)) (provide proper redirect to a move like Splash as error handling)
* [ ] **Brock Through Walls** [[B]](https://bulbapedia.bulbagarden.net/wiki/Pewter_Gym_skip_glitch#.22Brock_Through_Walls.22) [[G]](https://glitchcity.info/wiki/Brock_Through_Walls) (Fill in missing direction(s))

### Overworld / Story Related

* [ ] **One-Frame Control Glitch** (Fix ability to control for a frame before forced movement).
	* [ ] **Interacting while facing wrong direction** [[G]](https://glitchcity.info/wiki/Activating_events_while_facing_the_wrong_way)
	* [ ] **Trainer-Fly** [[G]](https://glitchcity.info/wiki/Trainer_escape_glitch) (ability to pause the frame before a trainer spots you).
	* [ ] **Pewter Gym Skip** [[B]](https://bulbapedia.bulbagarden.net/wiki/Pewter_Gym_skip_glitch)
	* [ ] **Cycling Road Access without Bike** [[G]](https://glitchcity.info/wiki/Go_on_Cycling_Road_without_a_Bicycle)
* [ ] **Cable Club Escape Glitch** [[G]](https://glitchcity.info/wiki/Cable_Club_escape_glitch)
* [ ] **Save-Surf Exploit** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Save_Surf_exploit) [[G]](https://glitchcity.info/wiki/Surf_down_glitch)
* [ ] **Oak gets player stuck in a wall** [[G]](https://glitchcity.info/wiki/Get_stuck_in_a_wall)
* [ ] **Broken hidden items** [[B]](https://bulbapedia.bulbagarden.net/wiki/Broken_hidden_items) [[G]](https://glitchcity.info/wiki/Broken_hidden_items_glitch)
* [ ] **Safari Zone Timer Glitch** (The safari timer flag not being saved, allowing the timer to go off outside the zone.)
* [ ] **Glitch City via Safari Zone** (The bug where leaving the safari zone building may cause a load into Glitch City if entered via timer expiration.)
* [ ] **Bike Shop Instant Text glitch** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Instant_Text_trick) [[G]](https://glitchcity.info/wiki/Bike_Shop_instant_text_glitch) (reset instant text bit on b)
* [X] **Oak's pokeball delivery text overlap** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Oak_Pok.C3.A9_Ball_delivery_text_overlapping) [[Commit]](https://github.com/tustin2121/solidred/commit/6d59fec155fbfc4f867572bec0bf0f6d226a5892)
* [ ] **Walk over Walls via Safari Zone** (Timer expiration during jumping, step counter should not be decremented mid-jump).
* [X] **Biking Reset Oversight** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Save_reset_oversight) [[G]](https://glitchcity.info/wiki/WRAM_clear_oversight_(Generation_I)) [[Commit]](https://github.com/tustin2121/solidred/commit/612d9ff32f5ad7c9f84f19faa97365bed027a73b)
* [ ] **Cinnabar Door Freeze** [[G]](https://glitchcity.info/wiki/Infinite_Blaine_Door)
* [ ] **Invisible PCs** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Invisible_PC_access) [[G]](https://glitchcity.info/wiki/Invisible_PCs) (Either remove access or add PC to tile)
* [ ] **Overworld sprite misplacement (aka "Amazing Man")** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Overworld_sprite_misplacement) [[G]](https://glitchcity.info/wiki/Amazing_Man) (Port yellow fix)
* [ ] **Lift Key overworld misplacement** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Lift_Key_overworld_misplacement) (Port Yellow fix of dropping immedeately)
* [ ] **Musical Hole glitch** [[G]](https://glitchcity.info/wiki/Bicycle_music_hole_glitch) (Port yellow fix)
* [ ] **New Game Pokemon Cry Mismatch** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#New-game_Nidorino_cry_oversight) [[G]](https://glitchcity.info/wiki/Introduction_Nidorino_glitch)

### Pokemon / Menu Related

* [ ] **Item Stack Glitch** [[G]](https://glitchcity.info/wiki/99_item_stack_glitch)
* [ ] **Evolutionary stone bypass** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Evolutionary_stone_bypassing) [[G]](https://glitchcity.info/wiki/Evolve_without_an_evolutionary_stone) (Port yellow fix)
* [ ] **Damage Misinformation** [[G]](https://glitchcity.info/wiki/Dual-type_damage_misinformation)
* [ ] **Item Underflow Glitch** [[B]](https://bulbapedia.bulbagarden.net/wiki/Item_underflow) (Disallow save game to be loaded when there are -1 items in bag, or prevent item underflow glitch some other way).
* [ ] **Levelling Past 100 oversight** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Leveling_past_100)


### Battle Related

* [X] **Ghost Marowak Bypass Glitch** [[G]](https://glitchcity.info/wiki/Go_past_the_Marowak_ghost_without_a_Silph_Scope) [[Commit]](https://github.com/tustin2121/solidred/commit/ceffb7f38668387d14d4eb4b3a87488d37942467) [[Documented]](https://github.com/tustin2121/solidred/wiki/Fix:-Ghost-Marowak-Skip)
* [ ] **Ghost Identity Unveiling Glitch** (The ability to see a wild ghost without the Silph Scope via viewing the stats menu.)
* [ ] **Cooltrainer Glitch** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#--) [[B]](https://bulbapedia.bulbagarden.net/wiki/--_(move)) [[G]](https://glitchcity.info/wiki/Move_0x00_corruption_(Generation_I))
	* [ ] **Empty Move Swapping during Transform** (Port yellow fix, which disallows transform to be swapped down.)
	* [ ] **Empty Move Default Name** (Default name is some random part of memory, prevent this.)
	* [ ] **Empty Moveset allows Access** (If the pokemon knows no moves, force pokemon to use Struggle instead.)
* [X] **Ditto Assumption Glitch** [[G]](https://glitchcity.info/wiki/Transform_assumption_glitch) [[Commit]](https://github.com/tustin2121/solidred/commit/a7131b477c19b68d67d9f7a1501dbfa8ff9c23ff) [[Documented]](https://github.com/tustin2121/solidred/wiki/Fix:-The-Ditto-Assumption-Glitch)
* [ ] **Invulnerability glitch** [[G]](https://glitchcity.info/wiki/Invulnerability_glitch)
* [ ] **HP Recovery Move Failure** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#HP_recovery_move_failure)
* [ ] **Catch rate errors** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Catch_rate_errors)
* [X] **Psywave Desync Bug** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Psywave_desynchronization) [[Commit]](https://github.com/tustin2121/solidred/commit/a39c719d9bb11d9d1aeabc7b2c872fe9637fed5e) (Psywave always does at least 1 damage now.)
* [ ] **Leech Seed / Toxic Stacking** [[G]](https://glitchcity.info/wiki/Leech_Seed_and_Toxic_stacking)
* [ ] **Rage accuracy softlock** [[B]](https://bulbapedia.bulbagarden.net/wiki/Rage_(move)#Generation_I)
* [ ] **Haze-Freeze Glitch** [[G]](https://glitchcity.info/wiki/Haze_glitch)
* [ ] **Hyper Beam Sleep Glitch** [[G]](https://glitchcity.info/wiki/Hyper_Beam_sleep_move_glitch)
* [ ] **Critical hit ratio error** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Critical_hit_ratio_error)
* [ ] **PP Underflow Glitches**
	* [ ] **Freeze Move Selection** [[G]](https://glitchcity.info/wiki/Freeze_top_move_selection_glitch)
	* [ ] **Switch PP underflow** [[G]](https://glitchcity.info/wiki/Switch_PP_underflow_glitch)
	* [ ] **Hyper Beam Auto Select** [[G]](https://glitchcity.info/wiki/Hyper_Beam_automatic_selection_glitch)
	* [ ] **Transform + Mirror Move/Metronome PP error** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Transform_.2B_Mirror_Move.2FMetronome_PP_error)
* [ ] **Division by 0 errors** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Division_by_0)
* [ ] **Blane using Super Potions on healthy Pokemon** [[G]](https://glitchcity.info/wiki/Blaine_Super_Potion_glitch) (Port yellow fix)
* [ ] **Confusion and Substitute Glitch** [[G]](https://glitchcity.info/wiki/Confusion_and_Substitute_glitch)
* [ ] **Various Counter Glitches** [[G]](https://glitchcity.info/wiki/Counter_glitches_(Generation_I))
* [ ] **EXP ALL Experience Loss** [[G]](https://glitchcity.info/wiki/Exp._All_glitch)


...anything else found [here](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I) or [here](https://glitchcity.info/wiki/List_of_natural_glitches_in_Generation_I).


## Things possibly fixed (need to test)
* [ ] **Mirror Move glitch** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Mirror_Move_glitch)


## Things that Won't be Fixed
Some bugs are beyond the scope of this project. This can involve things which aren't game breaking, are visual only, were deliberate design choices (even if those choices were changed in later generations), or that would require major changes to the gameplay engine (which is much further than the scope of this project). These include:

* The behavior of moves like **Bind and Wrap** (Design choice; beyond project scope)
* **The Red Bar glitch** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Red_Bar_Glitch) (Not really detrimental, used often in speedrunning)
* **Freezing in Oak's Lab** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Freezing_the_game_in_Oak.27s_Laboratory) (Doesn't affect anything, just pauses the game momentarily)
* **Fishing Indoors** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Indoors_fishing_oversight) (Design choice)
* **Lift to Same Floor** [[B]](https://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_I#Lift_goes_to_the_same_floor) (Doesn't affect anything, just pauses the game momentarily)
* **SS Anne Truck** [[G]](https://glitchcity.info/wiki/S.S._Anne_Ship_Truck) (Will not fix methods of leaving the ship without it setting sail: beyond project scope)
* **Coastal Flooding** [[G]](https://glitchcity.info/wiki/Coastal_Flooding) (Engine limitation: beyond project scope; visual only)
* **Disappearing NPCs**[[G]](https://glitchcity.info/wiki/Disappearing_NPC_glitch) (Engine limitation: beyond project scope)
* **Cross-Route Sign Posts** [[G]](https://glitchcity.info/wiki/Cycling_Road_sign_glitch) (Engine limitation)
* **Invisible Tree Glitch** [[G]](https://glitchcity.info/wiki/Invisible_tree_glitch) (Engine limitation)
* **Jump and Land on NPC** [[G]](https://glitchcity.info/wiki/Landing_on_an_NPC) (Engine limitation: beyond project scope)
