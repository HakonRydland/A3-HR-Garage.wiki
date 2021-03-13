This is general utility functions.

---
Files:
---

***
**fn_canFight.sqf**<br/><br/>
Checks if a unit is able to fight (ripped from [A3A canFight]())
```sqf
private _unit = _this select 0;

if (isNull _unit) exitWith {false};
if (!alive _unit) exitWith {false};
if (captive _unit) exitWith {false};
if (_unit getVariable ["incapacitated",false]) exitWith {false};
if (_unit getVariable ["surrendered",false]) exitWith {false};
true
```

***
**[Filename]**<br/><br/>
Retrieves the model path of a class, returns ``N/A`` on invalid class, used for 3d-party contributors for mod integration.
```
    Author: [Håkon]
    Description:
        gets the model from a class

        exist soley to make it easier for inexperienced users to manually add entries to the logistics system

    Arguments:
    0. <String> Classname

    Return Value:
    <String> Model path

    Scope: Any
    Environment: Any
    Public: Yes

    Example: [typeOf _vehicle] call HR_fnc_classNameToModel

    License: MIT License
```