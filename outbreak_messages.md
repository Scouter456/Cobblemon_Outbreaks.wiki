## Outbreak Messages

OutbreakMessageData defines various messages that are displayed to players during an outbreak event. These messages provide feedback on events such as portal spawning, gate failures, and outbreak completion.

This is an optional field and can be left blank, it will then default to the json file in this section

## Message Types

- **Unlucky Spawn:** Displayed when an outbreak fails to spawn Pokémon.
- **Biome-Specific Debug:** Debug message for biome-specific portal spawning.
- **Portal Spawn Near BlockPos:** Message shown when an outbreak portal spawns near a block position.
- **Portal Spawn Near Player:** Message shown when an outbreak portal spawns near a player.
- **Gate Failed Spawning:** Shown when an outbreak fails to generate a portal or Pokémon.
- **Gate Finished:** Displayed when an outbreak successfully completes.
- **Gate Time Finished:** Message shown when an outbreak portal expires.

## Example JSON

```
{
  "portal_spawn_near": {
    "translatable": "message.outbreak.portal.near",
    "message_formatting": [
      "yellow"
    ],
    "args_formatting": [
      "italic"
    ]
  },
  "gate_failed_spawning": {
    "translatable": "message.outbreak.gate.failed",
    "message_formatting": [
      "dark_red"
    ],
    "args_formatting": [
      "bold"
    ]
  },
  "gate_finished": {
    "translatable": "message.outbreak.gate.finished",
    "message_formatting": [
      "blue"
    ],
    "args_formatting": [
      "bold"
    ]
  },
  "gate_time_finished": {
    "translatable": "message.outbreak.gate.timefinished",
    "message_formatting": [
      "dark_purple"
    ],
    "args_formatting": [
      "italic"
    ]
  },
  "unlucky_spawn": {
    "translatable": "message.outbreak.unlucky",
    "message_formatting": [
      "red"
    ],
    "args_formatting": [
      "bold"
    ]
  },
  "portal_biome_specific_spawn_debug": {
    "translatable": "message.outbreak.debug.biome",
    "message_formatting": [
      "gray"
    ],
    "args_formatting": [
      "italic"
    ]
  },
  "portal_spawn_near_blockpos": {
    "translatable": "message.outbreak.portal.nearpos",
    "message_formatting": [
      "green"
    ],
    "args_formatting": [
      "underline"
    ]
  }
}
```

This example defines outbreak messages with various colors and styles to distinguish different types of notifications.
