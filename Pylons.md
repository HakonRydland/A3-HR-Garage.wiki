This handles the internal manipulations of pylons in the garage

-----------
Files:
-----------
***
**[defines.inc](https://github.com/HakonRydland/A3-HR-Garage/wiki/Garage#files)**<br/><br/>
Just includes the file of the same name from the folder above it.

***
**fn_getPylonTurret.sqf**<br/><br/>
Modified from ace to not require ace and ensure ace compat.<br/>
Retrieves the turret path the pylon belongs to.
```
    Author: PabstMirror (striped of any ace dependancy by Håkon)
    Finds turret owner of a pylon.

    Arguments:
    0: Vehicle <OBJECT>
    1: Pylon Index (starting at 0) <NUMBER>

    Return Value:
    Turret index (either [-1] or [0]) <ARRAY>

    Example:
    [cursorObject, 0] call HR_GRG_fnc_getPylonTurret;

    Public: No
```

***
**fn_pylonsChanged.sqf**<br/><br/>
Handles new selection in the pylon combo box.
```
    Author: [654wak654, Håkon]
    [Description]
        Handles chage of selection in pylons magazine combo box

        modified from ace pylons by: 654wak654

    Arguments:
    0. <Control> Pylon mag combo control
    1. <Int>     Index of selected mag

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: _this call HR_GRG_fnc_PylonsChanged;

    License: GNU General Public License
```

***
**fn_pylonsPresetChanged.sqf**<br/><br/>
Handles new selection in the preset combo box.
```
    Author: [Håkon]
    [Description]
        Handles the change in the pylon preset combo box

    Arguments:
    0. <Control> unused
    1. <Int>     new index of the preset combo box
    2. <Bool>    Block this function from altering the pylons (update selected from changeing pylons)

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [controlNull, -1, true] call HR_GRG_fnc_PylonsPresetChanged;

    License: MIT License
```

***
**fn_pylonsTurretToggle.sqf**<br/><br/>
handles toggling the turret the pylon belongs to.
```
    Author: [654wak654, Håkon]
    [Description]
        Toggles which turret controls the pylon associated with the button

        modified from ace pylons by: 654wak654

    Arguments:
    0. <Control> Turret button
    1. <Bool>    Switch Turret
    2. <Array>   Turret path, for if not switching (used to set icon)

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [_button, false, _turret] call HR_GRG_fnc_PylonsTurretToggle;

    License: GNU General Public License
```

***
**fn_pylonsToggleMirror.sqf**<br/><br/>
Handles toggling on/off the mirror functionality.
```
    Author: [654wak654, Håkon]
    [Description]
        Toggles mirroring of pylons

        modified from ace pylons by: 654wak654

    Arguments:
    0. <Bool> Enable mirroring of pylons

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [(_this select 1) == 1] call HR_GRG_fnc_pylonToggleMirror;

    License: GNU General Public License
```

***
**fn_reloadPylons.sqf**<br/><br/>
Handles building the list displayed to the users.
```
    Author: [Håkon, DoomMetal]
    [Description]
        Reloads the pylons menu for a new vehicle selection

    Arguments:
    0. <nil>

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [] call HR_GRG_fnc_reloadPylons;

    License: MIT License
```

***
**fn_updatePylons.sqf**<br/><br/>
Handles equipping the preview vehicle with the correct pylon from the selection.
```
    Author: [Håkon]
    [Description]
        Updates registred pylon loadout and aplies it to the preview vehicle

    Arguments:
    0. <nil>

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [] call HR_GRG_fnc_updatePylons;

    License: MIT License
```

***