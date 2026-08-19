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