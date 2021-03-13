# A3 Håkon Rydland Garage and Logistics Wiki
This wiki is generally used as a functions table, mostly just the headers of the functions with a short description of what it does and potentially why and where
---------------------------------
- [How to use](https://github.com/HakonRydland/A3-HR-Garage/blob/main/README.md)
- [Functions](https://github.com/HakonRydland/A3-HR-Garage/wiki/Functions)
- [Garage](https://github.com/HakonRydland/A3-HR-Garage/wiki/Garage)

---
# Convenient tricks
- Easy way to be able to garage all vehicles with CBA enabled (spawned post init)

```sqf
["allVehicles", "init", {
    private _vehicle = param [0, objNull, [objNull]];
    private _type = typeOf _vehicle;
    if( ( [_type] call HR_GRG_fnc_getCatIndex ) isEqualTo -1 ) exitWith {};
    _vehicle addAction [
        format [localize "STR_HR_GRG_addVehicle_Action", getText(configfile >> "CfgVehicles" >> _type >> "displayName")]
        , "[_this#0, clientOwner, call HR_GRG_dLock, player] remoteExecCall ['HR_GRG_fnc_addVehicle',2]", nil, 1.5, false, true, ""
        , "(vehicle player isEqualTo player) && {(isNil {HR_GRG_Placing}) || {!HR_GRG_Placing}}", 20
    ];
}] call CBA_fnc_addClassEventHandler;
```
Put this in init.sqf in the root of the mission, and it will add a garaging action to all vehicles placed post init.

---
- Easy way to be able to garage vehicles placed pre init (in editor)
```sqf
[] spawn {sleep 1;
    {
        private _type = typeOf _x;
        if( ( [_type] call HR_GRG_fnc_getCatIndex ) isEqualTo -1 ) then {continue};
        _x addAction [
            format [localize "STR_HR_GRG_addVehicle_Action", getText(configfile >> "CfgVehicles" >> _type >> "displayName")]
            , "[_this#0, clientOwner, call HR_GRG_dLock, player] remoteExecCall ['HR_GRG_fnc_addVehicle',2]", nil, 1.5, false, true, ""
            , "(vehicle player isEqualTo player) && (isNil {HR_GRG_Placing}) || {!HR_GRG_Placing}", 20
        ];
    } forEach vehicles;
};
```
Put this in init.sqf in the root of the mission, and it will add a garaging action to all vehicles placed pre init.