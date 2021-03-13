The core functionalities of the garage.

-----------
Files:
-----------

***
**[defines.inc](https://github.com/HakonRydland/A3-HR-Garage/wiki/Garage#files)**<br/><br/>
includes the defines.inc file from the folder above.

***
**fn_addUser.sqf**<br/><br/>
Registers a client to receive broadcast from the server regarding garage events.
```
    Author: [Håkon]
    [Description]
        add user to recipient list of vehicle pool updates from the garage, also sends current garage pool to the user

    Arguments:
    0. <Int> clientID of user to keep updated on garage pool changes

    Return Value:
    <Bool> succeded

    Scope: Server
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [clientOwner] remoteExecCall ["HR_GRG_fnc_addUser",2];

    License: MIT License
```

***
**fn_broadcast.sqf**<br/><br/>
Broadcast a garage event to registered clients.
```
    Author: [Håkon]
    [Description]
        Update veh pool on all clients in garage

    Arguments:
    0. <String> Lock UID, (nil if to not change)
    1. <String> Checkout UID
    2. <Int>    Categroy index
    3. <Int>    Vehicle UID
    4. <Object> Player whom made the request
    5. <Bool>   Switch selected vehicle to this for player

    Return Value:
    <Bool> succeded

    Scope: Server
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [nil, _UID, _catIndex, _vehUID, _player, true] call HR_GRG_fnc_broadcast;

    License: MIT License
```

***
**fn_confirm.sqf**<br/><br/>
Intermediary between dialog button event and action execution.
```
    Author: [Håkon]
    [Description]
        intermidiary between dialog EH and confim placement
        gathers and formats data used in vehicle placement

    Arguments: <nil>

    Return Value: <nil>

    Scope: Clients
    Environment: Any
    Public: No
    Dependencies:

    Example: [] call HR_GRG_fnc_confirm;

    License: MIT License
```

***
**fn_confirmPlacement.sqf**<br/><br/>
Handles placement from garage and restoring state of the vehicle.  
Can be used to place other objects (adv. users only).
```
    Author: [Håkon]
    [Description]
        Handles placement attempt of a vehicle

    Arguments:
    0. <String> className of vehicle
    1. <Array>  Arrays of [className of Mount, Index of mount in garage]
    2. <Array>  Pylons
    2. <Struct/nil> Vehicle state (optional)
    3. <Bool>   use garage vehicle pool for placement (optional: default true)

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [Yes]
    Dependencies:

    Example: [_class, [], [], nil, false] call HR_GRG_fnc_confirmPlacement;

    License: MIT License
```

***
**fn_declairSources.sqf**<br/><br/>
Broadcast flags about the current availability of sources (ammo, fuel, repair).
```
    Author: [Håkon]
    Description:
        Broadcast source availability in garage to all clients

    Arguments:
    0. <Index> Source type to check and broadcast

    Return Value:
    <nil>

    Scope: Server
    Environment: Any
    Public: No
    Dependencies: HR_GRG_Sources

    Example: [0] call HR_GRG_fnc_declairSources;

    License: MIT License
```

***
**fn_genVehUID.sqf**<br/><br/>
Generates a unique ID to identify vehicles in the garage, circles back after 10 million ids generated.
```
    Author: [Håkon]
    [Description]
        Generates a vehicle UID for the garage, up to 10 mil before looping back to 0.
        returns copy so nothing else modifies the UID count

    Arguments:
    0. <nil>

    Return Value:
    <Int> vehicle UID

    Scope: Server
    Environment: unscheduled
    Public: [No]
    Dependencies: HR_GRG_UID

    Example: [] call HR_GRG_fnc_genVehUID;

    License: MIT License
```

***
**fn_getCatIndex.sqf**<br/><br/>
Gets the index of the correct category for the vehicle, ``0-4`` valid ``-1`` invalid.
```
    Author: [Håkon]
    [Description]
        Returns the category index of a class

    Arguments:
    0. <String> Class you want to know the category index of

    Return Value:
    <Int> category index or -1 if it has no category

    Scope: Any
    Environment: unscheduled
    Public: [Yes]
    Dependencies:

    Example: [_class] call HR_GRG_fnc_getCatIndex;

    License: MIT License
```

***
**fn_onLoad.sqf**<br/><br/>
handles the opening of the garage.
```
    Author: [Håkon]
    [Description]
        Handels opening the garage
        setting up controls and EH for the garage to function

        Note: Should only be called from display onLoad EH

    Arguments:
        <Nil>

    Return Value:
        <Nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [] call HR_GRG_fnc_onLoad;

    License: MIT License
```

***
**fn_onUnload.sqf**<br/><br/>
Handels closing the garage.
```
    Author: [Håkon]
    [Description]
        Handles the closing of the garage interface

        Note: Should only be called from display onUnload EH

    Arguments:
    0. <nil>

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [] call HR_GRG_fnc_onUnload

    License: MIT License
```

***
**fn_reciveBroadcast.sqf**<br/><br/>
Handels client reciving broadcast of garage event from server.
```
    Author: [Håkon]
    [Description]
        Client side handling of server broadcast, keeps client in synch with server data

    Arguments:
        0. <String> Lock UID
        1. <String> Checkout UID
        2. <Int>    Category index
        3. <Int>    Vehicle UID
        4. <Object> Player who made the request
        5. <Bool>   Switch vehicle

    Return Value:
        <Nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: (_this#1) call HR_GRG_fnc_reciveBroadcast;

    License: MIT License
```

***
**fn_releaseAllVehicles.sqf**<br/><br/>
Releases the checkout on all vehicles for a player UID.
```
    Author: [Håkon]
    [Description]
        releases all claims on vehicles

    Arguments:
    0. <String> Player UID

    Return Value:
    <Bool> Success

    Scope: Any
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [_UID] remoteExecCall ["HR_GRG_fnc_releaseAllVehicles",_recipients];

    License: MIT License
```

***
**fn_reloadCategory.sqf**<br/><br/>
Reloads the vehicle list the client is looking at.
```
    Author: [Håkon]
    [Description]
        Rebuilds category list from local garage pool data

    Arguments:
    0. <Control>    List control
    1. <Int>        Index of list to rebuild (same as control IDD last number)

    Return Value:
    <nil>

    Scope: Any
    Environment: Any
    Public: [No]
    Dependencies: [_ctrl, _index] call HR_GRG_fnc_reloadCategory;

    Example:

    License: MIT License
```

***
**reloadPreview.sqf**<br/><br/>
Reloads the preview vehicle
```
    Author: [Håkon]
    [Description]
        Reloads preview vehicle with its mounts, textures and animations

    Arguments:
    0. <nil>

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example:

    License: MIT License
```

***
**fn_removeFromPool.sqf**<br/><br/>
Removes all vehicles currently checked out by a certain player UID
```
    Author: [Håkon]
    [Description]
        removes all checked out vehicles from the vehicle pool

    Arguments:
    0. <Int> Client UID

    Return Value:
    <Bool> succesfull

    Scope: Any
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [HR_GRG_PlayerUID] remoteExecCall ["HR_GRG_fnc_removeFromPool",_recipients];

    License: MIT License
```

***
**fn_removeUser.sqf**<br/><br/>
Removes a user from the registre of garage event broadcasts recipients.
```
    Author: [Håkon]
    [Description]
        Removes client from recipient list of garage pool updates

    Arguments:
    0. <Int> ClientID of user to remove from list

    Return Value:
    <Bool> succeded

    Scope: Server
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [clientOwner] remoteExecCall ["HR_GRG_fnc_removeUser",2];

    License: MIT License
```

***
**fn_requestSelectionChange.sqf**<br/><br/>
Handels vehicle requests from clients.
```
    Author: [Håkon]
    [Description]
        Handles vehicle selection change requests from clients

    Arguments:
    0. <String> Player UID
    1. <Int>    Category index
    2. <Int>    Index

    Return Value:
    <Bool> Success

    Scope: Server
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [HR_GRG_PlayerUID, _newCat, _newIndex] remoteExecCall ["HR_GRG_fnc_requestSelectionChange",2];

    License: MIT License
```

***
**fn_requestVehicle.sqf**<br/><br/>
Request a vehicle from the server.
```
    Author: [Håkon]
    [Description]
        request checking out of vehicle

    Arguments:
    0. <String> Player UID
    1. <Int>    Category of vehicle
    2. <Int>    Index of vehicle

    Return Value:
    <Bool> Vehicle checked out

    Scope: Server
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [_UID, _cat, _index] call HR_GRG_fnc_requestVehicle;

    License: MIT License
```

***
**fn_selectionChange.sqf**<br/><br/>
Handles player input on vehicle list box
```
    Author: [Håkon]
    [Description]
        Handles client selection change attempt

    Arguments:
    0. <Control> Control to try and change selection of

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: _this call HR_GRG_fnc_selectionChange;

    License: MIT License
```

***
**fn_switchCategory.sqf**<br/><br/>
Switches the viewed vehicle category.
```
    Author: [Håkon]
    [Description]
        Switches the current selected vehicle category

    Arguments:
    0. <Control>    Category list control
    1. <Int>        Index of new active category

    Return Value:
    <>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: _this call HR_GRG_fnc_switchCategory;

    License: MIT License
```

***
**fn_toggleConfirmBttn.sqf**<br/><br/>
Enable/Disables the confirm and lock buttons during requests
```
    Author: [Håkon]
    [Description]
        Toggles the buttons Confirm and [Un]Lock on/off

    Arguments:
    0. <Bool> Enable controls

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [false] call HR_GRG_fnc_toggleConfirmBttn;

    License: MIT License
```

***
**fn_toggleLock.sqf**<br/><br/>
Tries to toggle the lock of the currently selected vehicle.
```
    Author: [Håkon]
    [Description]
        Toggles lock of current vehicle

    Arguments:
    0. <String> player UID
    1. <Object> Player
    2. <Array>  vehicle to lock [Category, Index] (intended use with HR_GRG_SelectedVehicles)

    Return Value:
    <>

    Scope: Server,Server/HC,Clients,Any
    Environment: Scheduled/unscheduled/Any
    Public: [Yes/No]
    Dependencies:

    Example: [HR_GRG_PlayerUID, player, HR_GRG_SelectedVehicles] remoteExecCall ["HR_GRG_fnc_toggleLock",2];

    License: MIT License
```

***
**fn_updateCamPos.sqf**<br/><br/>
Handels updating the preview camera movement.
```
    Author: [Håkon]
    [Description]
        Updates the camera position

    Arguments:
    0. <Control>    Unused (passed from EH)
    1. <Int>        Change in X position
    2. <Int>        Change in Y position

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [nil,0,0] call HR_GRG_fnc_updateCamPos;

    License: MIT License
```

***
**fn_validateGarage.sqf**<br/><br/>
Validates that the vehicles in the garage are valid, and remove invalid ones.
```
    Author: [Håkon]
    Description:
        Validates the vehicle entries in the garage

    Arguments: <nil>

    Return Value: <nil>

    Scope: Server
    Environment: Any
    Public: Yes
    Dependencies: HR_GRG_Vehicles, HR_GRG_Sources

    Example: [] call HR_GRG_fnc_validateGarage;

    License: MIT License
```

***