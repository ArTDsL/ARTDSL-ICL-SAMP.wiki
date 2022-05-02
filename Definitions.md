# Easy-way Definitions

### PFWD::Public_Forward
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

# Check Definitions

### is_null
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

# Defined Parameters

### INFINITY_LIFE
`INFINITY_LIFE`

Give infinity life (Use only on **player → health** functions).

**Example**
```pawn
SetPlayerHealth(playerid, INFINITY_LIFE);
```