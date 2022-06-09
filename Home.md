[ConVars](#convars)  
[Hooks](#hooks)    
[MetaMethods](#metamethods)   
# ConVars
## Client ConVars
**sitting_use_alt**: (Default: 1)
> Use the Walk key to sit, disable this to sit without using Walk 

**sitting_ground_sit**: (Default: 1)
> Enable the Ground Sit feature

**sitting_disallow_on_me**: (Default: 0)
> Disable people from sitting on you (Default: 0)

**sitting_force_binds**: (Default: 0)
> Makes the code check for straight left alt instead of walk 

## Server ConVars
**sitting_ent_mode**: (Default: 3)
> Changes what entities you can sit on (1&2 will act like 3 without a CPPI compatible Prop Protection)

| Value |                                           Effect                                       |
| ----- |:--------------------------------------------------------------------------------------:|
|   0   | Cannot sit on ANY entity                                                               |
|   1   | Cannot sit on any PLAYER owned entities                                                |
|   2   | Can only sit on your own entities, world entities, or entities that are not owned      |
|   3   | Can sit on any entity                                                                  |

**sitting_can_sit_on_players**: (Default: 1)
> Allow sitting on other players that are sitting down

**sitting_can_sit_on_player_ent**: (Default: 1)
> Allows sitting on the player entity itself 

**sitting_can_damage_players_sitting**: (Default: 0)
> Incredibly hacky way to enable damage on player sitting, this isn't at all perfect

**sitting_allow_weapons_in_seat**: (Default: 0)
> Enables the use of sweps in sit any where seats

**sitting_admin_only**: (Default: 0)
> Lock Sit Anywhere to admins (uses PLAYER:IsAdmin)

**sitting_anti_prop_surf**: (Default: 1)
> Disables using physgun on sit anywhere props

**sitting_anti_tool_abuse**: (Default: 1)
> Disables using tools on any entity with someone sitting on it

**sitting_allow_ground_sit**: (Default: 1)
> Allows ground sitting on your server

**sitting_allow_tight_places**: (Default: 0)
> Allows sitting in places where a player cannot physically stand
> 
> Enabling this will enable a ceiling clipping exploit!

# Hooks 
## Client Hooks 
**ShouldSit**    (Player ply)
> return true to disable needing walk to sit

## Server Hooks
**OnPlayerSit**  (Player ply, Vector pos, Angle ang, Entity parent, Number parentbone, Entity vehicle)
> Called whenever a player sits down
> return false to cancel sit
      
**OnGroundSit**  (Player ply, Table EyeTrace)
> Called whenever a player sits down
> return false to cancel ground sit

**CheckValidSit**  (Player ply, Table EyeTrace)
> Checks if a sit is valid before sitting, takes priority over ConVars.
> 
> DONT RETURN ANYTHING UNLESS YOU WANT TO DISABLE THE ABOVE CONVARS!

| Return value |                                           Effect                                       |
| ------------ |:--------------------------------------------------------------------------------------:|
|    true      | The seat position is valid                                                             |
|    false     | The seat position isn't valid                                                          |
|    none      | Default behavior                                                                       |


**ShouldAllowSit** (Player ply)
> Return false to disable sitting for a player, takes priority over admin only convar.

| Return value |                                           Effect                                       |
| ------------ |:--------------------------------------------------------------------------------------:|
|    true      | Allows sit even when not admin                                                         |
|    false     | Denies sitting under any circumstance                                                  |
|    none      | Default behavior                                                                       |

**HandleSit** (Player ply, Table dist_profile, TraceResult eyeTrace)
> Bit of an internal function that allows you to define your own behavior for when someone presses ALT+E (look at ground_sit for an example)

| Return value | Return value 2 |                          Effect                                       |
| ------------ |----------------|:---------------------------------------------------------------------:|
|    true      |   Vehicle veh  |         Stop sit processing and return vehicle if created             |
|    any       |      any       |                     Continue sit processing                           |

# MetaMethods
## Player 
**GetSitters** ()
> returns a list of seats and holders that are attached to this player

**IsPlayerSittingOn** (ply)
> returns true if the player is sitting on the provided player

**GetSitting** ()
> returns sit anywhere seat or false

**ExitSit** ()
> exit sit anywhere

## Entity
**IsSitAnywhereSeat** ()
> returns if entity is a sitanywhere seat