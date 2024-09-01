## config.yml
```
Waygates:
  # Max Area for Gate Construction
  MAX_AREA: 200

  # Menu Size (see below for options)
  MENU_SIZE: compact

  # Max Length for Gate Names
  WG_NAME_MAX_LENGTH: 18

  # Max Length for Gate Descriptions
  WG_DESC_MAX_LENGTH: 100

  # Max Length for Network Names
  WG_NETWORK_NAME_MAX_LENGTH: 18

  # Max Distance the Waygate Controller can connect to gate from (min 1, max 50)
  WG_CONTROLLER_DISTANCE: 50

  # Time that Timed Waygates remain open in seconds (min 5, max 300)
  WG_GATE_ACTIVATION_TIME: 20

  # Whether gates created default to Always On mode
  WG_GATE_DEFAULT_ALWAYS_ON: false

  # The number of particles spawned for Magic and Water gate activation effects (see below for options)
  WG_GATE_EFFECT_PARTICLES: normal

  # The minimal distance in blocks around a gate a player can't build another gate (min 1, max 50)
  WG_GATE_MINIMAL_DISTANCE: 1

  # Whether or not the item used to change a gate's icon is consumed on use
  WG_GATE_ICON_CHANGE_CONSUMES: false

  # Whether or not the Waygate Control Creator is consumed on use
  WG_CONTROL_CREATOR_CONSUMES: true

  # Whether or not the Waygate Constructor is consumed on use
  WG_CONSTRUCTOR_CONSUMES: true

  # Whether or not the Waygate Key is consumed on gate activation while using a key; will not consume if key is permanent
  WG_KEY_CONSUMES: false

  # Whether or not players will be automatically provided with a Waygate Key and it is kept in their inventory
  WG_KEY_PERMANENT: false

  # Whether or not zombie pigmen are allowed to spawn around Waygates
  WG_ZOMBIE_PIGMAN_ALLOWED: false
  
  # Whether players can discover recipes based upon their permissions to craft those items
  WG_GIVE_PLAYERS_RECIPES: false

  # The blocks required for building Waygates
  BLOCKS_REQUIRED:
    '1':
      EMERALD_BLOCK: 2

  # The Recipe Materials used in the Recipes below
  RECIPE_MATERIALS:
    R: REDSTONE
    K: FEATHER
    G: GOLD_NUGGET
  # +: WAYGATE_KEY         - Not configurable. Can be used in either the constructor or control recipe.
  # $: WAYGATE_CONSTRUCTOR - Not configurable. Can be used in only the control recipe.

  # The Recipe Definitions, and Items Produced, for the Key, Constructor and Controller
  RECIPE_DEFINITIONS:
    WAYGATE_KEY_ITEM: FEATHER
    WAYGATE_KEY_RECIPE:
      - RRR
      - RKR
      - RRR
    WAYGATE_CONSTRUCTOR_ITEM: GOLD_NUGGET
    WAYGATE_CONSTRUCTOR_RECIPE:
      - RRR
      - RGR
      - RRR
    WAYGATE_CONTROL_ITEM: IRON_NUGGET
    WAYGATE_CONTROL_RECIPE:
      - $+$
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

### Recipes

The Recipe Materials and Recipe Definitions allow you to customise the recipes and items for the key components (the Key, Constructor and Controller) of Waygates. You setup the items used in the Recipes in the Recipe Materials section, assigning each a specific letter. You can then setup the Recipe using the Recipe Definitions section, in a 3x3 grid, and the eventual item produced from the Recipe.

You are advised to use items that do not place blocks and do not otherwise interact with the world around you. Support for issues encountered when using invalid items shall not be provided, so use this feature with care!

The following example changes the Key to an Amethyst Shard, and has the recipe have you place the shard on a bed of feathers.

```
  RECIPE_MATERIALS:
    S: AMETHYST_SHARD
    R: REDSTONE
    K: FEATHER
    G: GOLD_NUGGET

  # The Recipe Definitions, and Items Produced, for the Key, Constructor and Controller
  RECIPE_DEFINITIONS:
    WAYGATE_KEY_ITEM: AMETHYST_SHARD
    WAYGATE_KEY_RECIPE:
      - RRR
      - RSR
      - KKK
```

### Gate Activation Effects

Other than Nether gates, which use the default setup, the plugin allows for Magic and Water type gates. These gates produce custom particule effects which can be modified using the available configuration option, as so:

- `heavy` 10 ticks per particle generation
- `normal` 20 ticks per particle generation (the default)
- `light` 30 ticks per particle generation
- `pulse` 60 ticks per particle generation
- `none` No particle generation

### Menu Size

There are six different possible menu sizes. Note that most menu sizes simply reconfigure the menu inside the current size, but the resize mode will instead rebuild the entire menu at the appropriate size each time.

- `compact` 2 rows
- `small` 3 rows
- `medium` 4 rows
- `large` 5 rows
- `max` 6 rows
- `resize` closes and reopens menu to appropriate size

### Messages

Underneath the base config in config.yml there is a Messages section not shown here. Every bit of static text this plugin has is stored there for easy translation or to give a unique spin on your server.