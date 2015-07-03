# Server-side API v1.0
### DotaKillStreak.PlayerDeath(victim, inflictor, attacker)
#### Description
Triggers **GM:PlayerDeath** hook if your gamemode have overridden hook functions with the same args as **GM:PlayerDeath**
#### Arguments
1.  **Player** victim  
The player who died
2. **Entity** inflictor  
Item used to kill the person
3. **Entity** attacker
Player or entity that killed the victim

#### Returns
This function does not return anything.

### DotaKillStreak.ResetAll()
#### Description
Reset all kill counts on anyone
#### Arguments
This function does not accept arguments

#### Returns
This function does not return anything.

### DotaKillStreak.GetKill(ply)
#### Description
Get Current Killstreak on selected player
#### Arguments
1. **Player** ply  
Player to get killstreak from

#### Returns
1. Number  
Killstreak of that player

### DotaKillStreak.SetKill(ply,newvalue)
#### Description
Set Killstreak on selected player
#### Arguments
1. **Player** ply  
Player to set killstreak to
2. **Number** newvalue  
Killstreak value

#### Returns
This function does not return anything.
