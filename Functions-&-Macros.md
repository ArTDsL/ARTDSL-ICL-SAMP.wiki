Ⓜ️: Macro | 🇫: Function

###### What is a Macro? What is the difference between a macro and a function? [Click here](https://github.com/ArTDsL/ARTDSL-ICL-SAMP/wiki/Informations#what-is-a-macro-what-is-the-difference-between-a-macro-and-a-function) to know more...

# Custom / per-player

### RemoveVendingMachines (🇫)
`RemoveVendingMachines(playerid);`

Remove and disable all vending machines.

**Example**
```pawn
public OnPlayerSpawn(playerid){
    RemoveVendingMachines(playerid);
}
```

___

### GetXYInFrontOfPlayer (🇫)
`GetXYInFrontOfPlayer(playerid, distance, &Float:return_x, &Float:return_y);`

Get player's position and calculates based on distance a new X, Y in front of him.

**Example**
```pawn
new Float:player_ret_x, Float:player_ret_y;
GetXYInFrontOfPlayer(playerid, 2.0, player_ret_x, player_ret_y);
```

___

# Verification

### is_integer (🇫)
`is_integer(const number[]);`

Check if value is integer (work with negative numbers).

**Example**
```pawn
new num[10];
format(num, sizeof(num), "%d", is_integer("-1")); //format must be %d, since we are returning true(1)/false(0) 
print(num); // 0 - false | 1 - true
```

___

### is_float (🇫)
`is_float(const number[]);`

Check if value is float (work with negative numbers).

**Example**
```pawn
new num[10];
format(num, sizeof(num), "%d", is_integer("-37.000")); //format must be %d, since we are returning true(1)/false(0) 
print(num); // 0 - false | 1 - true
```

____


### is_null (Ⓜ️)
`is_null(var);`

Check if variable is null.

**Example**
```pawn
//...
if(is_null(receive_parameter)){
    SendClientMessage(playerid, -1, "Parameter cannot be null.");
}
```

___

# Easy-way

___

### PFWD::Public_Forward (Ⓜ️)
`PFWD::Function_Name(){ ... }`

Use PFWD(*Public Forward*) to auto public and forward a function.

**Example**
```pawn
//...
new normal_exp = 10;
new bonus_exp = 15;
new player_exp[MAX_PLAYERS] = 100;
new vip[MAX_PLAYERS];
function_timer(playerid){
    if(vip[playerid] == 1){
        SetTimerEx("receive_timer", 20000, true, "d", playerid);
    }
}
PFWD::receive_timer(playerid){
    player_exp[playerid] += (normal_xp + bonus_exp);
}
```

___


### inline_format (Ⓜ️)
`inline_format(const format[], {Float,_}:...);`

Same as `format()` function, but you can use inline (no limits :)).

**Example**
```pawn
SendRconCommand(inline_format("mapname %s", "SAN ANDREAS"));
```

___

# Get Functions

### GetVehicleSeatsInfo (🇫)
`GetVehicleSeatsInfo(vehicleid, &driver, &passager, &left_backseat, &right_backseat);`

Get information on vehicles seats, if they are occupied or not.

**Example**
```pawn
new ds, ps, lbs, rbs, playervehicle;
playervehicle = GetPlayerVehicleID(playerid);
GetVehicleSeatsInfo(playervehicle, ds, ps, lbs, rbs);
```

___

### GetXYInFrontOfCordinate (🇫)
`GetXYInFrontOfCordinate(Float:x, Float:y, Float:r, distance, &Float:return_x, &Float:return_y);`

Get a cordinate and calculates based on distance a new X, Y in front of her.

**Example**
```pawn
new Float:ret_x, Float:ret_y;
GetXYInFrontOfCordinate(1.0, 1.0, 1.0, 2.0, ret_x, ret_y);
```

___

# Synced Functions

### PlayerPlayAnimWithPlayer (🇫)
`PlayerPlayAnimWithPlayer(playerid, targetid, anim_lib, anim_name, anim_time, bool:InFront = true);`

Makes a player A animates simultaneously with player B, allow to put player A face to face with player B (facilitates with interactions, like kiss, hug, etc).

**Example**
```pawn
PlayerPlayAnimWithPlayer(playerid, targetid, "GANGS", "HNDSHKAA", 4000, true);
```

___

# Other Functions

### ClearChat (🇫)
`ClearChat();`

Clear server chat.

**Example**
```pawn
//command using Pawn.CMD example.
cmd:clearchat(playerid, params[]){
    ClearChat();
    return 1;
}
```