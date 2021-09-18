# Configurating HR Garage for mission makers
HR Garage allows for some customisation for mission makers.  
To do this simply fun a function whit these function definitions in them.  
This needs to be done for each client so `init.sqf` is the best place for it.  
and we recommend doing it by and including a config file into init.sqf.  
this can look something like this.
```sqf
#include "HRConfig.inc"
```
and then you create and `add the functions definitions` to a new file called `HRConfig.inc` thats placed in the `mission root` folder along with `init.sqf`

# The function definitions

## to alter who has lock overwrite access change this function
##### passed `player` as `_this`
```sqf
HR_Garage_cmdClient = {
    if ((isServer && hasInterface) || {admin owner _this > 0}) then {_this} else {objNull}; //LAN Host or admin on DS
};
```

## if you want to modify when it should stop players from using the garage (change with causion)
```sqf
HR_Garage_CP_closeCnd = {
    (!([player] call HR_fnc_canFight))
    || {(!isNull HR_Garage_accessPoint)
        && {player distance HR_Garage_accessPoint > 25}
    }
};
```
## Want to block air access then youd want to add your condition for when air can be garaged/ungaraged here
```sqf
HR_Garage_Cnd_canAccessAir = {
    true
};
```

## Change the pool with outside influence by modifying this formula
```sqf
HR_Garage_VehCap = { HR_Garage_PoolBase * HR_Garage_PoolIncr };
```

## camo blacklist uses displaynames of the textures (case sensetive)
```sqf
HR_Garage_blackListCamo = ["IDAP", "African Desert Extremists", "African Desert Extremists 01", "African Desert Extremists 02", "African Desert Extremists Alt"];
```
## if you want to swap out the hint modyfy this one
##### passed a `localisation key` and `formating arguments` as `_this`
```sqf
HR_Garage_fnc_Hint = {
    params ["_key", ["_arguments", []]];
    hintSilent (if (_arguments isEqualTo []) then {localize _key} else {format ( [localize _key] + _arguments )});
};
```

## Garage events can be added with these
triggers on vehicle placement
##### passed `vehicle` as `_this`
```sqf
HR_Garage_fnc_vehInit = {};
```
triggers when garage is opened or closed respectivly
```sqf
HR_Garage_onOpenEvent = {};
```
```sqf
HR_Garage_onCloseEvent = {};
```