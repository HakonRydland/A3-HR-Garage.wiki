This handles all the extra bits and things, including ***Logistics*** integration.
Other things handled by extras are: ***Animations*** and ***Textures***.

---
Files:
---

***
**[defines.inc](https://github.com/HakonRydland/A3-HR-Garage/wiki/Garage#files)**<br/><br/>
includes the Defines.inc file from the folder above for ease of use in this folder.

***
**fn_findMount.sqf**<br/><br/>
Checkout's or release a checkout on a specified mount from a client
```
    Author: [Håkon]
    [Description]
        Trys to find a static of a kind to accomodate a request/release from client

    Arguments:
    0. <String> Player UID
    1. <String> Class name of static
    2. <Int>    Requesting or releasing
    3. <Int>    ClientID

    Return Value:
    <Bool> Request granted

    Scope: Server
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [getPlayerUID player, _index, _newIconIndex, clientOwner, player] remoteExecCall ["HR_GRG_fnc_findMount",2];

    License: MIT License
```

***
**fn_isAmmoSource.sqf**<br/><br/>
Checks if vehicle can act as an ammo source (incl. ACE)
```
    Author: [Håkon]
    Description:
        Checks if vehicle is a ammo source, ace compatible

    Arguments:
    0. <Object> Vehicle your checking if is source

    Return Value:
    <Bool> is ammo source

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies: <Bool>hasAce

    Example: [_veh] call HR_GRG_fnc_isAmmoSource;

    License: MIT License
```

***
**fn_isFuelSource.sqf**<br/><br/>
Checks if vehicle can act as an fuel source (incl. ACE)
```
    Author: [Håkon]
    Description:
        Checks if vehicle is a fuel source, ace compatible

    Arguments:
    0. <Object> Vehicle your checking if is source

    Return Value:
    <Bool> is fuel source

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies: <Bool>hasAce

    Example: [_veh] call HR_GRG_fnc_isFuelSource;

    License: MIT License
```

***
**fn_isRepairSource.sqf**<br/><br/>
Checks if vehicle can act as an repair source (incl. ACE)
```
    Author: [Håkon]
    Description:
        Checks if vehicle is a repair source, ace compatible

    Arguments:
    0. <Object> Vehicle your checking if is source

    Return Value:
    <Bool> is repair source

    Scope: Any
    Environment: Any
    Public: Yes
    Dependencies: <Bool>hasAce

    Example: [_veh] call HR_GRG_fnc_isRepairSource;

    License: MIT License
```

***
**fn_reloadExtras.sqf**<br/><br/>
Reloads the extras lists
```
    Author: [Håkon]
    [Description]
        Rebuilds the extras lists base on local garage pool data

    Arguments:
    0. <String> Selected vehicle class

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [true] call HR_GRG_fnc_reloadExtras;

    License: MIT License
```

***
**fn_reloadMounts.sqf**<br/><br/>
Reloads the mounts loaded with the ***logistics*** system, based on the ticked mounts in the mounts list
```
    Author: [Håkon]
    [Description]
        Reloads mounted statics

    Arguments:
    0. <nil>

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [] call HR_GRG_fnc_reloadMounts

    License: MIT License
```

***
**fn_requestMount.sqf**<br/><br/>
Sends a request to the server to checkout or release a mount
```
    Author: [Håkon]
    [Description]
        Request reservation/release of a type of static from the server

    Arguments:
    0. <Control> ExtrasMounts control from EH

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: _this call HR_GRG_fnc_requestMount;

    License: MIT License
```

***
**fn_switchExtrasMenu.sqf**<br/><br/>
Switches the displayed extras menu
```
    Author: [Håkon]
    [Description]
        Switch active extras menu, can deselect all menus with index -1

    Arguments:
    0. <Control>    ExtrasList control
    1. <Int>        Index of new extras menu

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: _this call HR_GRG_fnc_switchExtrasMenu;

    License: MIT License
```

***
**fn_switchTexture.sqf**<br/><br/>
Switches the selected texture
```
    Author: [Håkon]
    [Description]
        Switches current vehicle texture with selected in list

    Arguments:
    0. <Control> ExtrasTexture control

    Return Value:
    <Bool> Succesful texture change

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: _this call HR_GRG_fnc_switchTexture;

    License: MIT License
```

***
**fn_toggleAnim.sqf**<br/><br/>
Toggles a animation on/off
```
    Author: [Håkon]
    [Description]
        Toggles animation on/off from ExtrasAnim list

    Arguments:
    0. <Control> ExtrasAnim control

    Return Value:
    <Bool> Successful animation change

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: _this call HR_GRG_fnc_toggleAnim;

    License: MIT License
```

***