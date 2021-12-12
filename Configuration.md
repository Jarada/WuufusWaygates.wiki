## config.yml
```
Waygates:
  # Max Area for Gate Construction
  MAX_AREA: 200

  # Max Length for Gate Names
  WG_NAME_MAX_LENGTH: 18

  # Max Length for Gate Descriptions
  WG_DESC_MAX_LENGTH: 100

  # Max Length for Network Names
  WG_NETWORK_NAME_MAX_LENGTH: 18

  # Time that Timed Waygates remain open in seconds (min 5, max 300)
  WG_GATE_ACTIVATION_TIME: 20

  # The number of particles spawned for Magic and Water gate activation effects (see below for options)
  WG_GATE_EFFECT_PARTICLES: normal

  # The minimal distance in blocks around a gate a player can't build another gate (min 1, max 50)
  WG_GATE_MINIMAL_DISTANCE: 1

  # Whether or not the item used to change a gate's icon is consumed on use
  WG_GATE_ICON_CHANGE_CONSUMES: false

  # Whether or not the Waygate Constructor is consumed on use
  WG_CONSTRUCTOR_CONSUMES: true

  # Whether or not the Waygate Key is consumed on gate activation while using a key; will not consume if key is permanent
  WG_KEY_CONSUMES: false

  # Whether or not players will be automatically provided with a Waygate Key and it is kept in their inventory
  WG_KEY_PERMANENT: false

  # Whether or not zombie pigmen are allowed to spawn around Waygates
  WG_ZOMBIE_PIGMAN_ALLOWED: false

  # The blocks required for building Waygates
  BLOCKS_REQUIRED:
    '1':
      EMERALD_BLOCK: 2
```

### Blocks Required

Blocks Required allows you to modify the key blocks required when building Waygates. By default, this is two emerald blocks, but you can change this and add additional options. You will need to provide the matched [material:data](https://minecraftitemids.com/) in each case. 

Below is an example where not only have we changed two emerald blocks to four diamond blocks, but we also provide an option for players to instead build with two obsidian blocks and one gold block, so they can use either method. The combinations are endless.

```
  BLOCKS_REQUIRED:
    '1':
      DIAMOND_BLOCK: 4
    '2':
      OBSIDIAN: 2
      GOLD_BLOCK: 1
```

### Gate Activation Effects

Other than Nether gates, which use the default setup, the plugin allows for Magic and Water type gates. These gates produce custom particule effects which can be modified using the available configuration option, as so:

- `heavy` 10 ticks per particle generation (the original from 1.3)
- `normal` 20 ticks per particle generation (the default)
- `light` 30 ticks per particle generation
- `pulse` 60 ticks per particle generation
- `none` No particle generation

### Messages

Underneath the base config in config.yml there is a Messages section not shown here. Every bit of static text this plugin has is stored there for easy translation or to give a unique spin on your server.