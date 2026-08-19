# Creating a simple jammer
If you're making a simple jammer that keeps the base functionality of the framework intact, then you are in luck. It is very easy to do and works right out of the box.

The method you're looking for is `EJF_fnc_addJammer`. Its parameters are:
1. Jammer - Object or Position - It is recommended to set this to a unit or vehicle, though any object should work. Alternatively you can use a position array to define a statically positioned jammer.
2. Inner Range - Number - The inner radius of the jammer's range. UAVs within this radius are disconnected from their controller.
3. Outer Range - Number - The outer radius of the jammer's range. UAVs within this radius have a degraded signal.
4. Detection Range - Number - The detection radius of the jammer. UAVs that enter this radius will alert the jammer owner to the UAV's presence.
5. Enabled - Boolean (default: `true`) - Whether the jammer is enabled or not.
6. Jammer Owner - Unit or Null (default: `objNull`) - Jammer owner override. Situationally useful. When `objNull`, the `jammer` parameter is used as the owner, if it has a side. If no side override (next) is present, the side of this unit is used as the jammer's side, if this is present.
7. Jammer Side - Side (default `0`) - Jammer side. When `0`, uses the owner's side. When any side, the jammer will act as if it is on that side, regardless of who carries the jammer. `sideUnknown` will treat all drones as enemies. Useful for hacking jammers. Required for jammers that are statically positioned, otherwise they will target all UAVs.
8. Jamming Logic - JammingLogic Array (default `[-1, -1, -1, -1]`) - The type of jamming logic to use when the jammer (1st param) is of a specific type. First is players, then AI (units), then vehicles, and finally static locations.
9. Has Custom Action - Number Array (default `[]`) - The types of custom actions this jammer has. When present, disables the default logic of that type. Explained in the custom actions section.

Note on ranges. These numbers are stored as squared values. This prevents an expensive square root calculation when doing the detection loop. This means that setting the value to a negative number will not do anything. If you wish to disable the range, set to 0, or use the has custom action parameter to disable the default logic without making your own. 

**IMPORTANT:** It is also expected that the detection range is bigger than the outer range, which is bigger than the inner range. Breaking this pattern will cause the logic to fail as it checks ranges in the necessary order when entering/exiting jammers.

Note on jammer owner. When the jammer owner is an AI unit, or not a unit, the best available human player will be searched for in the same group. Defaulting to the human group leader, if there is one, otherwise the first human player. If no human player is in the group and no owner override is set, the AI will be considered the owner of the jammer, meaning that no one will be alerted to drones within the detection range (AI still get some knowledge of the drone when it enters). For statically positioned jammers, they are considered ownerless when no override is provided.

Note on jamming logic parameters. Setting to `-1`, the default, will use the mission declared default from the settings. It is recommended to keep these all at `-1` to allow the mission creator to define their own default logic, but are available if you need to override (such as if you don't provide a toggle option if necessary)

This method can be called from either the client or the server. It will return its newly created jammer (which is a hash map). However, you cannot return across the network, so you will need to make a proxy function if you wish to shuttle the jammer back to the client.

### Example Usages:
```sqf
// The simplest jammer is just an inner, outer, and detection range, with a unit, in this case the player.
// Though this could also be an AI unit, or a vehicle.
[player, 75, 200, 400] call EJF_fnc_addJammer;

// A statically positioned jammer at 0, 0, 0 extending out a kilometer of inner range and 3km of outer range. 
// Since no side or owner was specified, this jammer will target all UAVs in range.
[[0, 0, 0], 1000, 3000, 0] call EJF_fnc_addJammer;
```

# More advanced jammers
You can create jammers that are more advanced than just a few numbers, mainly changing how they choose which drones to target. You have access to overriding the jammer owner and side, useful for allowing jammers to be hacked, and changing how their targeting works.

```sqf
// Making the player unit owner over a jammer an AI holds. Important: the jammer position is still determined
// from where the AI unit is, not the player. Overriding owner is mainly for setting who to notify
// when UAVs enter the detection range, or if you want to add hacking to your jammer mod.
// The owner is used to determine which side a jammer is on if no side override is added.
[_aiUnit, _innerRange, _outerRange, _detectionRange, _enabled, player] call EJF_fnc_addJammer;

// Creating a jammer on a vehicle that is always on the opfor side. By default a vehicle jammers side is
// determined by who last entered or switched seats the vehicle, preferring alive players, then alive AI.
[_vehicle, _innerRange, _outerRange, _detectionRange, _enabled, objNull, opfor] call EJF_fnc_addJammer;

// Creating a jammer which on the player which only targets enemy drones. You don't need to provide them all as
// 2's, just [2, -1, -1, -1] would theoretically work in this case, however nothing negative will happen by providing
// all of them, just in case the owner switches.
[player, _innerRange, _outerRange, _detectionRange, _enabled, objNull, 0, [2, 2, 2, 2]] call EJF_fnc_addJammer;
```

# Custom actions
By default, all jammers will do the same thing. However, if you want, you can disable the default behavior and provide your own. Using the `hasCustomAction` parameter of `addJammer`, you can disable certain types of default logic. This parameter is an array that is given numbers each number will disable a specific kind of logic:
- 0 - Disables entering detection range
- 1 - Disables entering outer range
- 2 - Disables entering inner range
- 3 - Disables exiting detection range
- 4 - Disables exiting outer range
- 5 - Disables exiting inner range

It is recommended to disable actions in pairs. For example, if you're disabling entering inner range, you should also disable exiting inner range.

```sqf
// Adds a jammer on a player with custom actions for entering and exiting detection range
[player, _innerRange, _outerRange, _detectionRange, _enabled, objNull, 0, [-1, -1, -1, -1], [0, 3]] call EJF_fnc_addJammer;
```

Now that you've got a jammer with disabled base logic, how do you actually provide your own? Using the CBA events. You have access to all of the following events:
### Entering detection range:
- `EJF_server_UavEnteredDetectionRange`
- `EJF_client_UavEnteredDetectionRange`

### Entering outer range:
- `EJF_server_UavEnteredOuterRange`
- `EJF_client_UavEnteredOuterRange`

### Entering inner range:
- `EJF_server_UavEnteredInnerRange`
- `EJF_client_UavEnteredInnerRange`

### Exiting detection range:
- `EJF_server_UavExitedDetectionRange`
- `EJF_client_UavExitedDetectionRange`

### Exiting outer range:
- `EJF_server_UavExitedOuterRange`
- `EJF_client_UavExitedOuterRange`

### Exiting inner range:
- `EJF_server_UavExitedInnerRange`
- `EJF_client_UavExitedInnerRange`

These events are only called if the jammer can target the drone. They are called regardless of whether the jammer has a custom action or not. This allows you to keep base functionality while extending it.

`_server_` variants are only executed on dedicated servers. Use `_client_` events and check `isServer && hasInterface` if necessary.

Each event is called with the same three parameters:
- 0 - UAV - The UAV that is entering or exiting the range
- 1 - Jammer - The jammer hash map containing all the jammer data
- 2 - Distance - The distance the UAV is from the jammer

You will need to check if the jammer in the event is relevant to you using the jammer parameter. EJF Simple Jammers, for example, has a drone detector which tracks drones that have entered the detection range and gives the owner updates on its position. It tracks drones using these events like so:

```sqf
["EJF_client_UavEnteredDetectionRange", {
	params ["_uav", "_jammer", "_dist"];

	private _jammerId = _jammer get "id"; // Get the jammer id from the event
	private _detectorId = EJFSJ_typesToJammerIds getOrDefault ["portableDetector", -1]; // Check if we have a detector, and get its ID if so

        // Check if the jammer in the event is our detector, important because these events fire globally
	if (_detectorId == _jammerId) then {
		EJFSJ_detectorTrackedDrones pushBack [_uav, 0]; // Add it to our tracked drones list
	};
}] call CBA_fnc_addEventHandler;

["EJF_client_UavExitedDetectionRange", {
	params ["_uav", "_jammer", "_dist"];
	private _jammerId = _jammer get "id"; // Get the jammer id from the event
	private _detectorId = EJFSJ_typesToJammerIds getOrDefault ["portableDetector", -1]; // Check if we have a detector, and get its ID if so

        // Check if the jammer in the event is our detector, important because these events fire globally
	if (_detectorId == _jammerId) then {
                // Get the drone's index in the tracked drones array
		private _index = EJFSJ_detectorTrackedDrones findIf { (_x # 0) isEqualTo _uav };

                // Ensure the drone is actually in there
		if (_index != -1) then {
                        // If it is, stop tracking it by removing it from the array
			EJFSJ_detectorTrackedDrones deleteAt _index;
		};
	};
}] call CBA_fnc_addEventHandler;
```
