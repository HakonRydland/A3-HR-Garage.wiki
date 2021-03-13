This handles preserving the state of vehicles that are stored in the garage, this includes damage, fuel, ammo, and pylons (incl. ACE for all)

-----------
Files:
-----------
***
**[defines.inc](https://github.com/HakonRydland/A3-HR-Garage/wiki/Garage#files)**<br/><br/>
Just includes the file of the same name from the folder above it.

***
**fn_getAmmoData.sqf**<br/><br/>
Gets the weapon, pylon, and ammo for them, and also the ammo cargo (incl. ACE) of the vehicle.
```
    Author: [Håkon]
    Description:
        Returns Ammo data for a vehicle

    Arguments:
    0. <Object> Vehicle

    Return Value:
    <Array>
        <Struct>[
            <Bool> if is pylon

            <Struct> [ //if not pylon
                <String> Magazine name
                <Array> Turret path
                <Int> Ammo count
            ] Weapon Data

            or

            <Struct> [ //if pylon
                <Int> pylon index
                <String> pylon name
                <Array> Turret path
                <String> Magazine name
                <Int> Magazine ammo count
            ] Pylon data
        ]
    ] Ammo Data

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies:

    Example: [_veh] call HR_GRG_fnc_getAmmoData;

    License: MIT License
```

***
**fn_getDamage.sqf**<br/><br/>
Gets the overall damage and hit point damage of the vehicle, as well as its repair cargo.
```
    Author: [Håkon]
    [Description]
        

    Arguments:
        0. <Object> Vehicle to get damage state from

    Return Value:
        <Array> [
            <Int> Overall damage
            <Array> Hitpoint damage
            <Int> Repair cargo
        ] Damage state

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies:

    Example:

    License: MIT License
```

***
**fn_getFuel.sqf**<br/><br/>
Gets the fuel and fuel cargo (incl. ACE).
```
    Author: [Håkon]
    [Description]
        gets the fuel state of a vehicle

    Arguments:
        0. <Objet> Vehicle

    Return Value:
        <Array> [
            <Int> Fuel
            <Int> Fuel cargo
            <Int> Ace Fuel cargo
        ] Fuel state

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies:

    Example:

    License: MIT License
```

***
**fn_getState.sqf**<br/><br/>
A middleman function that calls: ``HR_GRG_fnc_getFuel``, ``HR_GRG_fnc_getDamage``, and ``HR_GRG_fnc_getAmmoData`` in that order.
```
    Author: [Håkon]
    [Description]
        gets the fuel, damage, and ammo state of a vehicle

    Arguments:
        0. <Objet> Vehicle

    Return Value:
        <Array> [

            <Array> [
                <Int> Fuel
                <Int> Fuel cargo
                <Int> Ace Fuel cargo
            ] Fuel state

            <Array> [
                <Int> Overall damage
                <Array> Hitpoint damage
                <Int> Repair cargo
            ] Damage state

            <Array> [
                <Struct> [
                    <Bool> if is pylon

                    <Struct> [ //if not pylon
                        <String> Magazine name
                        <Array> Turret path
                        <Int> Ammo count
                    ] Weapon Data

                    or

                    <Struct> [ //if pylon
                        <Int> pylon index
                        <String> pylon name
                        <Array> Turret path
                        <String> Magazine name
                        <Int> Magazine ammo count
                    ] Pylon data
                ]
            ] Ammo Data
            
        ] State Data

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies:

    Example:

    License: MIT License
```

***
**fn_prepPylons.sqf**<br/><br/>
Prepares the pylons of a vehicle for getting new pylons set(restored on ungaraged).
```
    Author: [Håkon]
    Description:
        strips pylon weapons to avoid unusable dry weapons in the vehicle on use

        note: needs to be called on vehicle before state restoration or pylon modifications

    Arguments:
    0. <Object> Vehicle to clean up weapons from vehicle

    Return Value:
    <nil>

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies:

    Example: [_veh] call HR_GRG_fnc_prepPylons;

    License: MIT License
```

***
**fn_setAmmoData.sqf**<br/><br/>
Sets the weapon, pylon, and ammo for them, and also the ammo cargo (incl. ACE) of the vehicle.
```
    Author: [Håkon]
    Description:
        Sets restores the ammo state of a vehicle based on its ammo data

    Arguments:
    0. <Object> Vehicle to restore ammo state
    1. <Array>
        <Struct>[
            <Bool> if is pylon

            <Struct> [ //if not pylon
                <String> Magazine name
                <Array> Turret path
                <Int> Ammo count
            ] Weapon Data

            or

            <Struct> [ //if pylon
                <Int> pylon index
                <String> pylon name
                <Array> Turret path
                <String> Magazine name
                <Int> Magazine ammo count
            ] Pylon data
        ]
    ] Ammo Data

    Return Value:
    <Nil>

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies:

    Example: [_vehicle, _ammoData] call HR_GRG_fnc_setAmmoData;

    License: MIT License
```

***
**fn_setDamage.sqf**<br/><br/>
Sets the overall damage and hit point damage of the vehicle, as well as its repair cargo.
```
    Author: [Håkon]
    [Description]
        

    Arguments:
        0. <Object> Vehicle to set damage state off
        1. <Array> [
            <Int> Overall damage
            <Array> Hitpoint damage
            <Int> Repair cargo
        ] Damage state

    Return Value: <nil>

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies:

    Example:

    License: MIT License
```

***
**fn_setFuel.sqf**<br/><br/>
Sets the fuel and fuel cargo (incl. ACE).
```
    Author: [Håkon]
    [Description]
        Sets the fuel state of a vehicle

    Arguments:
        0. <Objet> Vehicle
        1. <Array> [
            <Int> Fuel
            <Int> Fuel cargo
            <Int> Ace Fuel cargo
        ] Fuel state

    Return Value: <nil>

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies:

    Example:

    License: MIT License
```

***
**fn_setState.sqf**<br/><br/>
A middleman function that calls: ``HR_GRG_fnc_setFuel``, ``HR_GRG_fnc_setDamage``, and ``HR_GRG_fnc_setAmmoData`` in that order.
```
    Author: [Håkon]
    [Description]
        sets the fuel, damage, and ammo state of a vehicle

    Arguments:
        0. <Object> Vehicle
        1. <Array> [

            <Array> [
                <Int> Fuel
                <Int> Fuel cargo
                <Int> Ace Fuel cargo
            ] Fuel state

            <Array> [
                <Int> Overall damage
                <Array> Hitpoint damage
                <Int> Repair cargo
            ] Damage state

            <Array> [
                <Struct> [
                    <Bool> if is pylon

                    <Struct> [ //if not pylon
                        <String> Magazine name
                        <Array> Turret path
                        <Int> Ammo count
                    ] Weapon Data

                    or

                    <Struct> [ //if pylon
                        <Int> pylon index
                        <String> pylon name
                        <Array> Turret path
                        <String> Magazine name
                        <Int> Magazine ammo count
                    ] Pylon data
                ]
            ] Ammo Data
            
        ] State Data

    Return Value: <ni>

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies:

    Example:

    License: MIT License
```

***