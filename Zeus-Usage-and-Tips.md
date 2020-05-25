### EnableAttack, AutoCombat and Force Behavior

Commanding AI groups is like herding cats sometimes. Especially when combat starts. However, there is a combination of settings that can make it reasonable. I recommend the following setup;

First set AI settings using AI Settings- module like so:

![](https://i.imgur.com/BO2y0wG.png)

Then add a waypoint for the group like so:

![](https://i.imgur.com/fsAAAPy.png)

Such a waypoint and AI-setting setup makes the group move towards their objective while firing from move and keeping together. This mode can also be used to force a retreat. I usually issue this WP for groups to push to enemy positions, after reaching that, they can and should go to combat mode to wait further orders.

Waypoints have Force behavior setting added to them. Ticking this makes the unit stay in the defined [behavior mode](https://community.bistudio.com/wiki/AI_Behaviour) for the duration of the waypoint. It is like setting AUTOCOMBAT on AI to false, expect it works more reliably.

EnableAttack is pure cancer on AI, it should always be false. If enabled, it will make the group splitup into smaller teams. These small teams will then proceed to do their own little missions that can last for many minutes. During this time the group will not follow orders. Regardless of EnableAttack setting, the group can still go to this mode if set in a [Combat Mode that allows "Engage at Will".](https://community.bistudio.com/wiki/Combat_Modes) These modes also allows the split into smaller teams to happen. Those teams will also do their own thing and not follow orders for many minutes.

AUTOCOMBAT should be allowed. This means that if left without a force behavior order, the group will seek better cover from enemy fire and not stand around if forgotten somewhere.

### Quick Controls

* Unloading a group fast. You should unload a group from a vehicle using the "g" button. You need to select the group transported in the vehicle, not the vehicle crew group. You can do this by clicking the group icon above the transport vehicle when the group is inside. 

* You can also assign the vehicle a "TRANSPORT UNLOAD"-waypoint. The vehicle will then move to the waypoint and unload the group. You can even Queue multiple waypoints for the group in the vehicle. They will begin execution once unloaded.

* Queuing waypoints. You can add multiple consecutive waypoints by holding down the [Left Ctrl] and pressing [RMB]. You can change one of the waypoints to "HOLD"-type. Unit will then hold execution until that wp is removed. You can create synced movements this way for many units.
