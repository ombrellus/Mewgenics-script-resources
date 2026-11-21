## ELEMENTS
Bloom  
Earth  
Electric  
Explosion  
Fire  
Grass  
Gravity  
Holy  
Ice  
Lesser_Water  
Mutate  
Napalm  
Poison  
Rock  
Water  
Wind  
Quake  
Dust  
Heat  
Creep  
Conducted  
Dark  
Metal  
Musical   

## VANILLA DECISION PRESETS
default	    
default_no_revive	    
careless	    
extra_careless	    
angry	    
spawn_randomly	    
heal_others	    
always_cast	    
always_cast_careless	    
simple	    
semi_simple	    
rabies_any	    
rabies_enemy	    
prioritize_healing	    
blind	    
default_ignore_selfdamage	    
nubs_fakeblind	    
zombie	    
reaper	    
default_spawn_at_preferred_distance	    
peashy	    
peashy_rage	    
dustdevil	    
util_target_enemies	    
util_target_allies	    
cop	    
teslacoil	    
no_act	    
spawn_far	    
terminator	    
dybbuk_suicidal	    
default_t3hitler    

## VANILLA MOVE PRESETS
keep_distance	     
stay_close	    
keep_distance_always_move	    
minimum_move	    
stay_close_always_move	    
stay_far	    
stay_far_always_move	    
stay_far_move_far	    
stay_close_move_far	    
random	    
chaotic_runaway	    
chaotic	    
blind_move_far	    
keep_far_distance	    
keep_ranged_distance	    
keep_max_ranged_distance	    
rabies_any	    
rabies_enemy	    
prefer_tall_grass_always_move	    
stay_near_allies	    
stay_near_allies_always_move	    
keep_distance_popeye	    
chubs_and_nubs_blind	    
chubs_and_nubs_rage	    
gunslinger_reposition	    
stay_near_allies_siren	    
stay_near_map_center	    
bat_chaos_runaway	    
keep_distance_always_move_towards_water	    
keep_distance_always_move_prefer_water	    
zombie	    
stay_close_avoid_allies	    
keep_distance_always_move_spider	    
keep_close_distance_always_move	    
rattle_distance	    
dustdevil	    
bird	    
stay_close_lenny	    
security_bot	        
wash_johnny	    
prefer_lava_always_move	    
semi_blind	    
towards_aggro	    
util_minmove	    
stay_close_move_if_possible	    
towards_aggro_stay_close	    
keep_distance_face_camera	    
trampy_chaos	    
stay_close_ish	    
terminator_stay_close	    
terminator_keep_distance_always_move	    
run_far	    
stay_close_g3	    
drmangler	    
chaos_always_move   

## VANILLA TARGET MODES
tile       
direction       
direction8      
random_tile     
random_closest_tile     
random_farthest_tile        
random_direction        
none        

## VANILLA TARGET RANGES
standard   
square      
water_move      
groud_move      
cross       
8cross      
diagcross       
last_targetted_tile     
map_edges       
special_tagged_tiles        
custom      
none        

## VANILLA AOE MODES
standard        
line        
square      
circle      
perpline        
cross       
diagcross       
8cross      
pierce_cross        
map_edges       
all     
all_except_edges        
all_except_random_empty     
all_except_custom       
narrow_cone     
narrowest_cone      
cone8       
area_around_all_player_cats     
occupied_tiles      
hit_consumer        
custom     

## VANILLA AOE SYMMETRY
none        
four_way        
eight_way       
front_back      
left_right      

## VANILLA RANGE SYMMETRY
none        
four_way        
eight_way       
front_back      
left_right   

## VANILLA RANGE BONUSES
include_alpha       
include_all_orthogonal      
include_adjacent_to_allies      

## KNOCKBACK MODES
zero    
character_to_tile   
target_to_tile      
orientation     
back_orentation     
left_orentation     
right_orentation        
character_to_target     
target_to_character     
tile_to_character       
pull_to_character       

## CHARACTER WATER MASKS
square      
medium      
big     
medmed[^MedMedNote] 

## CHARACTER TYPE
small       
cat     
boss        
object      

## CHARACTER SIZE
1x1     
2x2     
3x3     

## CHARACTER MOVE BLOCKING
nothing     
everything_even_when_dead       

## CHARACTER RUN PRIORITY
stationary      
support     
default     

## AI BRAINS
GenericBrain    
PatternBrain    
PlayerBrain     
NoBrain     
DicerBrain      

## FIRST TURN TYPES
next_turn       
initiative      
next_round      
end_of_round        

## SPECIAL ABILITY CLASSES 
AOESpellAbility     
BounceDashAbility   
DamageConsumedCharactersAbility     
FullyAnimatedDashAttackAbility  
KaijuSpinThrowAbility   
MultiHitMeleeAttackAbility  
MultiTargetRangedAttackAbility  
MeleeEatAbility     
PierceDashAbility      
PlaceholderMeleeAttackAbility       
SuplexAbility        
TeleportEatAbility

## ABILITY TEMPLATES

template_dash_attack    
template_jump_attack    
template_jump_move      
template_laser      
template_leave      
template_lobbed_attack      
template_melee_attack       
template_melee_spell        
template_move       
template_multihit_self_buff     
template_placeholder    
template_ranged_attack      
template_return     
template_self_buff      
template_spawn      
template_spell      
template_straightshot_attack        
template_swap       
template_targeted_status        
template_teleport       
template_throw_attack       
template_tile_targeted_melee_attack     
template_trample_dash   

## RESTRICTIONS
none  
must_be_empty  
must_move  
must_be_moveable  
must_have_tag  
must_have_cat  
must_have_living_character  
aoe_must_exist  
dash_must_move  
must_have_liquid  
must_have_ally  
must_have_player_cat  
must_have_animate_character  
must_have_enemy  
aoe_must_be_displaceable  
aoe_must_be_force_displaceable  
must_have_character  
must_have_familiar  
must_fit_2x2_character  
must_be_swappable  
must_have_element  
must_have_line_of_sight_unpurgable  
must_have_line_of_sight  
must_be_moveable_ignore_wall  
must_have_destructible_corpse  
must_match_current_orientation  
must_target_cat_with_empty_or_destructible_weapon_slot  
must_target_alpha_if_exists  
must_have_buddy  
must_be_directly_in_front_of_enemy  
must_not_have_boss  
must_be_adjacent_to_enemy_fistoffate  
require_empty_tile_in_front  
must_be_movable_ignore_trample  
must_not_have_tag  
must_match_locked_orientation  
must_not_have_large_character  
cant_target_behind  
must_be_directly_behind_enemy  
must_be_adjacent_to_ally  
must_not_be_knockback_immune_animate_character  
must_be_adjacent_to_most_hurt_ally   
must_be_conductive  
diagonal_only  

## AOE RESTRICTIONS
none  
must_be_empty  
must_have_tag  
must_have_line_of_sight_unpurgable  
must_have_line_of_sight  
must_have_animate_character  
must_not_have_corpse  
must_have_low_health_character
exclude_blocking  
exclude_direct_target
familiars_only  
enemies_only  
character_must_be_affected_by_tile_with_element  
checker_parity_even  
allies_only  
exclude_allies  
must_have_corpse_or_sleeping  
must_have_cat_with_empty_weapon_slot  
must_have_special_tag  
must_backstab  
character_has_turns_left  
must_have_piercing_line_of_sight  
must_be_partially_empty  
must_have_aggro_target  
tile_must_have_element  
must_have_enemy_or_robot  

## ABILITY ICONS
movement        
spawn       
debuff      
buff        
misc        
unknown     
heal        
defense     
ranged      
magic       

## ABILITY ICON SHELLS
attack      
big_damage      
damage      

## ABILITY ICON DAMAGE TYPE
physical        
heal        
contextual      
magic       
combo[^ComboIconDamageNote]      
contextualspell

## ABILITY VARIABLE
bonus_range  
bonus_ranged_damage  
bonus_melee_range  
bonus_melee_damage  
bonus_basic_spell_damage  
level  
size   
str  
spd  
int  
cha  
con  
dex  
lck  
mov    
champion_multiplier      

## STATS
str (long: Strength)  
spd (long: Speed)   
int (long: Intelligence)  
cha (long: Charisma)  
con (long: Constitution)  
dex (long: Dexterity)  
lck (long: Luck)  

## ITEM RARITY      
common  
uncommon    
rare    
very_rare   
consumable_common       
consumable_uncommon     
consumable_rare     
consumable_very_rare    
quest   
sidequest

## ITEM SLOTS
weapon  
head  
neck  
face  
trinket  
random_empty_armor[^RandomEmptyArmorNote]

## ITEM ON STORE EFFECTS
become_aux_coins        
become_furniture        
become_rare_furniture       

## X_is
custom  
basic_attack_damage  
max_health  
is_at_max_mana  
current_health  
current_mana  
cast_count  
turn_count  
random_0_to_N  
alpha_exists  
current_shield  
storm_count  
this_ability_storm_count  
is_dead  
enable_if_has_ammo  
you_are_the_alpha   

## STR_AUX INITIALIZE
random_seed  
random_stat  
random_class_passive  
random_class_ability  
random_disorder
random_copyable_colorless_passive  
random_copyable_colorless_passive  
random_copyable_class_ability  
random_passive_trinket  

## FACTIONS
none  
enemies  
cavemen  
sabertooths  
mammoths  
allies  
third_party  
kaiju1  
kaiju2  
solitary_enemies  
self  
auto  

## LAYERS
all  
self  
characters  
pickups  
tiles  
gas  
trap  

## VANILLA TILES
BlankTile  
BrambleTile  
CreepTile  
DirtTile  
FireTile  
FlowerTile  
GlassTile  
GlitchTile  
GrassTile  
IceTile  
LavaTile  
MetalTile  
OilTile  
RoadTile  
RockTile  
ShadowTile  
SnowTile  
StalagmiteTile  
SupercooledWater  
TallFlowerTile  
TallGrassTile  
ToxicTile  
WaterTile  
WaterTile_Current 

## VANILLA NODE TYPES
any     
battle      
empty       
enter       
event       
foodbox     
hard        
home        
miniboss        
npc     
optional_event      
shop        
treasure     

## MAP NODE ALLOWED DIRECTIONS
up      
down        
left        
right       

## VANILLA POOLS 

alleyitems_!autorarity  
allsticks_0     
allsticks_1     
allsticks_2     
allsticks_3     
barbed_armor       
barbed_items    
basic_consumables   
Bird_items  
blackbird_pool  
blood_altar_items   
bloody_items    
bone_armor  
bone_equipment  
bone_weapons    
boneyarditems_!autorarity   
bombs_0     
bombs_1     
bombs_2     
bombs_3     
bunkeritems_!autorarity     
can_items_common    
can_items_rare  
cat_armor   
cavesitems_!autorarity  
cherub_pool     
chicken_pool    
class_seals     
Coin_items  
common_bones    
consumables     
consumables_!autorarity     
coreitems_!autorarity       
crateritems_!autorarity     
cursed_barbed_wire_items       
cursed_items    
deadcat_equipment   
demon_themed_items  
desertitems_!autorarity     
dimensionxitems_!autorarity     
dove_pool   
eagle_pool  
Eye_items   
eyes_nonrare    
flesh_items     
fleshhead_items     
food    
futureitems_!autorarity     
general_!autorarity     
glitched_items      
godly_items     
good_parasites      
grass_items     
grub_armor      
guts_items      
harpy_pool      
hide_items      
hummingbird_pool    
iceageitems_!autorarity     
isaac_items     
junkyard_items      
junkyarditems_!autorarity       
jurassicitems_!autorarity       
labitems_!autorarity    
meat_items  
meatworlditems_!autorarity  
mom_items   
moonitems_!autorarity   
mutant_pool 
parasites   
pelts   
pigeon_pool     
pills   
poop_items  
raptor_nest_eggs    
rat_trinkets    
raven_pool  
recycled_items  
rock_items  
rotten_armor    
seagull_pool    
seweritems_!autorarity      
sludge_armor    
stick_0     
stick_1     
stick_2     
stick_3     
tech_items      
theenditems_!autorarity     
theinfiniteitems_!autorarity      
tinkerer_0      
tinkerer_0_bombs        
tinkerer_1      
tinkerer_1_bombs    
tinkerer_2      
tinkerer_3      
turkey_pool     
unique (what does this do?)     
weapons 

## VANILLA CHAPTERS
alley   
junkyard   
sewers   
caves   
boneyard   
meatworld   
desert   
bunker   
crater   
core   
moon   
dimensionx   
lab   
iceage   
future   
jurassic   
theend   
endoftime   

## VANILLA HOUSE BOSSES
guillotina_1  
guillotina_2  
guillotina_3  
pyrophina  
zaratana  
pyrophina_vs_zaratana  
terminator_1  
terminator_2  
terminator_3  

## VANILLA WEATHER
None    
AcidRain    
AlienInvasion   
AlienOvergrowth     
Birdemic    
BirdMigration   
BlessedDay  
Blizzard    
BountyHunting   
ButterflySwarm  
CockroachSwarm  
CrazyWeather    
Drugs   
Earthquake  
Eruption    
FireflySwarm    
Firestorm   
FlashFlood  
FlySwarm    
Fog     
GeomagneticStorm    
HauntedNight    
HeavyRain   
HeatWave    
HuntingSeason   
Hurricane   
Infestation     
JudgementDay    
KaijuFirestorm         
KaijuMeteornado         
KaijuMeteornadoSolo     
LowGravity  
MeteorShower    
Meteornado      
Minesweeper     
OilSpill    
Overgrowth  
Pandemonium     
PayDay  
PipeBlockage    
Rain    
RainingFrogs    
RestlessDead    
RobotUprising   
Sandstorm   
Snow    
SolarFlare  
StealthMission  
StrangeEggs        
StrangeSpikes   
TheHollowing    
TheShimmer  
Thunderstorm    
Tornado     
TrainingDay     
TrashDay    
VisualFlySwarm  
Wildfire    
Windy   

## VANILLA CAT VOICE SOUNDS

Angry       
Death       
Happy       
Hit     
Hiss        
Normal      
Purr        
Sad         
Sing        


## VANILLA EVENT CAT ANIMATIONS

idle  
idleB  
choice_misc  
choice_coins  
choice_coins_one  
choice_coins_ten    
choice_coins_twentyfive  
choice_no_coins    
choice_int    
choice_str    
choice_lck    
choice_con    
choice_spd    
choice_dex    
choice_dex_alt    
choice_cha    
choice_lck    
choice_leave    
get_coin    
get_item    
get_weapon    
get_hit    
get_hit_big    
get_disorder    
get_mutation    
get_cursed_item    
get_cursed_weapon    
resultGood    
resultBad    
resultVeryGood    
resultVeryBad    
resultLeave    
resultTragedy    
resultTragedyIntroless    
resultBlessing    
resultBlessingIntroless    
resultWeather    
resultConfused    
resultHole    
stamp_success    
stamp_fail    
spin    
wait1    
wait2    
finishspin    
fail    
critfail    
win    
critwin    
test    

## VANILLA ACTIVE POOLS 

>[!NOTE]
>These pools appear to be exclusively for the tutorial but can be utilized.

BasicAttackPool     
CatAbilityPool    
CatGenAbilityPool    
ColorlessAbilities    

## VANILLA PASSIVE POOLS

all_disorders    
birth_defects (NOTE - THESE DO NOT HAVE TO BE DECLARED IN ALL DISORDERS)    
mental_disorders    
physical_disorders    
diseases    
magic_disorders    
forbidden_spell_consequences    
forbidden_spell_consequences_crippling    
stomach_disorders    
low_hygeine_in_house_disorders    
Steven_disorders    
Crazy_disorders    

## HOUSE UPGRADES

house_upgrade_attic     
house_upgrade_mediumhouse       
house_upgrade_largehouse        
house_upgrade_4throom       

## FURNITURE VARIABLES

Appeal    
AutoFeedCat (UNUSED - UNKNOWN IF USABLE)    
BreedSuppression    
Comfort    
Evolution    
FightBonusRewards    
FightRisk    
FoodStorage    
Health    
Stimulation    

## INPUT BINDINGS

TacticalView        
Examine     
MenuNavigation      
Select      
VMouseMove      
Inventory       
Pause       
Examine     

[^ComboIconDamageNote]: This icon represents Physical + Magic
[^MedMedNote]: Between large and medium
[^RandomEmptyArmorNote]: Only some things use this