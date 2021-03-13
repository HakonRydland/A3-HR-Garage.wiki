# A3 Håkon Rydland Garage and Logistics Wiki
This wiki is generally used as a functions table, mostly just the headers of the functions with a short description of what it does and potentially why and where
---------------------------------
- [How to use](https://github.com/HakonRydland/A3-HR-Garage/blob/main/README.md)
- [Functions](https://github.com/HakonRydland/A3-HR-Garage/wiki/Functions)
- [Garage](https://github.com/HakonRydland/A3-HR-Garage/wiki/Garage)

---
# Convenient tricks
- Easy way to be able to garage all vehicles with CBA enables

```sqf
["allVehicles", "init", {
    if( ( [typeOf (_this#0)] call RB_fnc_GRG_getCatIndex ) isEqualTo -1 ) exitWith {};
    if !(vehicle player isEqualTo player) exitWith {};
    (_this#0) addAction [
        format [localize "STR_RB_GRG_addVehicle_Action", cfgDispName(typeOf (_this#0))]
        , "[_this#0, clientOwner, call RB_GRG_dLock, player] remoteExecCall ['RB_fnc_GRG_addVehicle',2]", nil, 1.5, false, true, ""
        , "(isNil {RB_GRG_Placing}) || {!RB_GRG_Placing}"
    ];
}] call CBA_fnc_addClassEventHandler;
```
Put this in init.sqf in the root of the mission, and it will add a garaging action to all vehicles