| Command                 | Permission        | Description                                                                                                                                                                      |
|-------------------------|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `/wg`                     |                   | Top command which returns plugin commands                                                                                                  |
| `/wg constructor`         | wg.command.item.constructor | Spawns a Waygate Constructor for the player using the command |
| `/wg key`                 | wg.command.item.key | Spawns a Waygate Key for the player using the command |
| `/wg list [world] [page]` | wg.command.world.list | Lists the gates in respective world, or the world the player is in; can use page to see more than chat limit |
| `/wg lock`                | wg.command.item.lock | Spawns a Waygate Key [locked](https://github.com/Jarada/WuufusWaygates/wiki/Locks) to nearby Waygate |
| `/wg delete <world>`      | wg.command.world.delete | Deletes the waygates in the specified world |
| `/wg reload`              | wg.command.reload | Reloads config; clears all players' selections                                                                                                                         |
| `/wg reset`               | wg.command.world.reset | Resets the waygates in the specified world to the nether effect                                                                                                                                   |

## Aliases

You can also replace `/wg` with either `/wayg` or `/waygates`