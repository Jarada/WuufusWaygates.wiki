Locks are special Waygate Keys generated through commands that allow players to access only a specific gate. This is useful in instances where, for example, a server has a dungeon with a set of rooms, with access to each room restricted to players performing certain actions first, like completing a puzzle or defeating a boss. The loot can include a Waygate Key which activates a nearby gate, giving players access to the next area of the dungeon only after finishing the outstanding tasks in the area.

## Generating a Waygate Key Lock

Stand in front of the Waygate you wish to generate the key for and use the command: `/wg lock`. You must have the permission `wg.command.item.lock`, or one that includes this permission as a child. If you use the [NBT API](https://www.spigotmc.org/resources/7939), the UUID of the Gate will be included as a NBT tag, otherwise it will be included in the item's lore.

## Configuring the Waygate

Ensure the Waygate is set to private. This prevents accessing the gate using a normal Waygate Key. Then, here are some config options you can setup.

* `WG_PRIVATE_GATES_ALLOW_TRAVEL` can be set to `true` to allow for those without a key to pass through the gate once activated.
* `WG_KEY_CONSUMES` can be set to `true` if you'd like the key to be consumed as part of activating the gate.
* `WG_GATE_ACTIVATION_TIME` can be set to the time in seconds you wish the gate to remain open.

## Configuring the Players

Players should be set with the permissions `wg.key.use` and `wg.travel` to ensure that they can activate the gate with the key and travel through it.