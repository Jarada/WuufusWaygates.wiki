## New to Permissions?

If you're new to permissions and have no idea what they are, check out the [Permissions Setup](https://github.com/Jarada/WuufusWaygates/wiki/Permissions-Setup) guide.

## Permission Sets

Wuufu's Waygates has a wide arrange of permissions allowing for extensive versatility. Before we go too deep, here are a few quick permission sets to get you off the ground running.

### Players should be able to build public, invite and private networks of gates and join system networks

Add `wg.player.global`

### Players should be able to build just private and invite networks of gates

Add `wg.player`

### Players should be able to build public, invite and private networks of gates, but only be able to access certain system networks in certain worlds

Add `wg.player` and `wg.create.network.global`. 

Then the following is a good example of system gate setup using context (example in [LuckPerms documentation](https://github.com/lucko/LuckPerms/wiki/Context)). Here I setup the Overworld and Ocean for the main world, the Nether and The End networks for their respective worlds, and the Underworld to run through them all, but you can make it as you desire!

```
wg.network.overworld world=world
wg.network.ocean world=world
wg.network.nether world=world_nether
wg.network.the_end world=world_the_end
wg.network.underworld
```

### Players should only be able to add gates to certain global networks, and not create global networks

Use `wg.player`, then add the networks you want (for system networks see previous permission set).

For custom global networks, you just find the network key (which is the network name removing color codes and replacing spaces with underscores). For example, "&aMy Network Name" would have the key `my_network_name`. Then add the permission `wg.network.my_network_name` and you're sorted!

### Players should only be able to build 15 Waygates that they own

Add `wg.create.gate.amount.15`.

You can set the amount from anywhere between 1 and 100.

### Permission to give to users who need to access private/hidden gates

`wg.admin` does this, but will also lump in other permissions (like being a global player), `wg.bypass` is the singular permission.

## Permissions

Permissions listed under each permission are the children of that permission.

### Admin Permissions

`wg.*` / `wg.all` | Grants all plugin permissions (aliased to offset issues with WorldGuard using same permission structure)
* `wg.admin`
* `wg.command.*`

`wg.admin` | Grants ability to access/modify any gate and avoid constructor and/or key consumption
* `wg.player.global`
* `wg.create.network.fixed`
* `wg.bypass` | Bypass private/hidden gates (so you can use/see them)

`wg.command.*` | Grants ability to use every command
* `wg.command.item.*`
* `wg.command.reload` | Reload config
* `wg.command.world.*`

`wg.command.item.*` | Grants ability to spawn items
* `wg.command.item.constructor` | spawn Waygate Constructors
* `wg.command.item.key` | spawn Waygate Keys
* `wg.command.item.lock` | spawn Waygate Keys [locked](https://github.com/Jarada/WuufusWaygates/wiki/Locks) to a specific Waygate

`wg.command.world.*` | Grants ability to view/modify gates in worlds
* `wg.command.world.list` | list gates in world
* `wg.command.world.delete` | delete gates in world
* `wg.command.world.reset` | reset gates in world to nether effect

### Player Permissions

`wg.player.global` | Ability to travel through gates, create gates, assign gates as private/hidden/fixed destination/always on, join gates to all networks, and create global/private/invite networks
* `wg.player`
* `wg.create.network.global`
* `wg.network.*`

`wg.player` | Ability to travel through gates, create gates, assign gates as private/hidden/fixed destination/always on, join gates to private/invite networks, and create private/invite networks
* `wg.travel` | Travel through gates
* `wg.craft.*`
* `wg.key.use` | Use Waygate Keys to activate gates
* `wg.assign.*` | Assign gates as private, hidden, fixed destination, and/or always on
* `wg.create.control` | Create controllers
* `wg.create.gate` | Create gates
* `wg.create.network.private` | Create private networks
* `wg.create.network.invite` | Create invite networks
* `wg.icon.change` | Change icons on gates
* `wg.view.*`

`wg.craft.*` | Craft Waygate Control Creators, Constructors and Waygate Keys
* `wg.craft.control.creator`
* `wg.craft.constructor`
* `wg.craft.key`

`wg.keep.*` | Avoid Consumption of Control Creators, Constructors and Waygate Keys
* `wg.keep.control.creator`
* `wg.keep.constructor`
* `wg.keep.key`

`wg.view.*` | View Restricted information about gates
* `wg.view.coords` | View gate coordinates

### Gate Permissions

`wg.assign.*` | Assign flags to gates
* `wg.assign.alwayson` | Always On flag
* `wg.assign.destination` | Fixed destination flag
* `wg.assign.effect` | Gate activation effect flag
* `wg.assign.effect.magic` | Can select magic effect for gate
* `wg.assign.effect.water` | Can select water effect for gate
* `wg.assign.private` | Private gate flag
* `wg.assign.hidden` | Hidden gate flag

`wg.create.gate` | Create gates

`wg.create.gate.amount.X` | Allow creation of X number of gates, where X is between 1 and 100

### Network Permissions

`wg.create.network.*` | Create networks of any type
* `wg.create.network.global` | Create global networks
* `wg.create.network.invite` | Create invite networks
* `wg.create.network.fixed` | Create fixed networks
* `wg.create.network.private` | Create private networks

`wg.network.*` | Add gates you create to any fixed/global/system network
* `wg.network.overworld` 
* `wg.network.nether`
* `wg.network.underworld`
* `wg.network.the_end`
* `wg.network.ocean`
* `wg.network.global` | All Custom Global networks
* `wg.network.fixed` | All Custom Fixed networks
* `wg.network.[name]` | Networks that are named as [name]. _For access permissions, strip case and color, and replace spaces with underscores. Example: A network titled "&aMy Network Name" would have an access permission of "wg.network.my_network_name"_

### Create Permission

This is a catch all for creating everything, if you are using custom permission groups

`wg.create.*`
* `wg.create.control`
* `wg.create.gate`
* `wg.create.network.*`