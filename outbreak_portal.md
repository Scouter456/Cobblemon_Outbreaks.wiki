## What is an Outbreak Portal?

An Outbreak Portal is the core feature of Cobblemon Outbreaks. These portals act as gateways for Pokémon outbreaks, spawning waves of Pokémon in an area.

Each portal has several configurable properties:

- **Species Data:** Determines which Pokémon spawn in the outbreak.
- **Rewards:** Defines the items or bonuses given after an outbreak.
- **Algorithms:** Controls the spawn behavior and conditions.
- **Spawn Settings:** Specifies the biome, location, and timing of the outbreak.
- **Sounds & Messages:** Custom notifications and effects for player immersion.
- **Gate Timer:** Controls how long the portal remains active.

## Example JSON

```
{
  "spawn_settings": {
    "outbreak_min_y": -63,
    "outbreak_max_y": 253,
    "biome_settings": {
      "biome": [
        "#minecraft:is_jungle"
      ],
      "biome_blacklist": [
        "#minecraft:is_badlands"
      ]
    }
  },
  "sounds": {
    "portal_spawn_sound": {
      "config_key": "outbreak_portal_spawn_volume",
      "volume": 1.0,
      "pitch": 1,
      "sound_choice": "config",
      "sound_to_play": "minecraft:block.portal.trigger",
      "source_source": "ambient"
    },
    "pokemon_spawn_sound": {
      "config_key": "outbreak_portal_pokemon_spawn_volume",
      "volume": 1.5,
      "pitch": 1,
      "sound_choice": "config",
      "sound_to_play": "minecraft:block.amethyst_block.chime",
      "source_source": "ambient"
    },
    "pokemon_shiny_sound": {
      "config_key": "outbreak_portal_shiny_pokemon_spawn_volume",
      "volume": 1.0,
      "pitch": 1,
      "sound_choice": "config",
      "sound_to_play": "minecraft:block.portal.travel",
      "source_source": "hostile"
    }
  },
  "messages": {
    "portal_spawn_near": {
      "translatable": "cobblemonoutbreaks.portal_spawn_near",
      "message_formatting": [
        "dark_aqua"
      ],
      "args_formatting": [
        "gold",
        "italic"
      ]
    },
    "gate_failed_spawning": {
      "translatable": "cobblemonoutbreaks.gate_failed_spawning",
      "message_formatting": [
        "dark_red"
      ],
      "args_formatting": [
        "gold",
        "italic"
      ]
    },
    "gate_finished": {
      "translatable": "cobblemonoutbreaks.gate_finished",
      "message_formatting": [
        "green"
      ],
      "args_formatting": [
        "gold",
        "italic"
      ]
    },
    "gate_time_finished": {
      "translatable": "cobblemonoutbreaks.gate_time_finished",
      "message_formatting": [
        "red"
      ],
      "args_formatting": [
        "gold",
        "italic"
      ]
    },
    "unlucky_spawn": {
      "translatable": "cobblemonoutbreaks.unlucky_spawn",
      "message_formatting": [
        "dark_aqua"
      ],
      "args_formatting": []
    },
    "portal_biome_specific_spawn_debug": {
      "translatable": "cobblemonoutbreaks.portal_biome_specific_spawn_debug",
      "message_formatting": [
        "green"
      ],
      "args_formatting": [
        "gold",
        "italic"
      ]
    },
    "portal_spawn_near_blockpos": {
      "translatable": "cobblemonoutbreaks.portal_spawn_near_blockpos",
      "message_formatting": [
        "green"
      ],
      "args_formatting": [
        "gold",
        "italic"
      ]
    }
  },
  "gate_timer": 36000,
  "species_data": {
    "pokemon": "Pikachu",
    "wave_data": {
      "waves": 3,
      "spawns_per_wave": 5
    },
    "species_shiny_data": {
      "shiny_choice": "custom",
      "shiny_chance": 0.05
    },
    "pokemon_rarity": "rare"
  },
  "rewards": {
    "item_rewards": [
      {
        "item_reward": {
          "id": "minecraft:diamond",
          "count": 5
        },
        "chance": 512
      }
    ],
    "experience_reward": 0
  },
  "algorithms": {
    "level_algorithm": {
      "type": "cobblemonoutbreaks:random"
    },
    "spawn_algorithm": {
      "type": "cobblemonoutbreaks:open_field"
    },
    "particle_spawn_algorithm": {
      "outbreak_particle_data": [
        {
          "y_offset": 1,
          "particle_count": 2,
          "particle": {
            "type": "minecraft:flame"
          },
          "offset": [
            0,
            0,
            0
          ]
        },
        {
          "y_offset": 1,
          "particle_count": 2,
          "particle": {
            "type": "minecraft:crit"
          },
          "offset": [
            0,
            0,
            0
          ],
          "random": true
        },
        {
          "y_offset": 1,
          "particle_count": 2,
          "particle": {
            "type": "minecraft:crit"
          },
          "offset": [
            0,
            0,
            0
          ],
          "random": true
        },
        {
          "y_offset": 1,
          "particle_count": 2,
          "particle": {
            "type": "minecraft:crit"
          },
          "offset": [
            0,
            0,
            0
          ],
          "random": true,
          "negative": true
        },
        {
          "y_offset": 1,
          "particle_count": 2,
          "particle": {
            "type": "minecraft:crit"
          },
          "offset": [
            0,
            0,
            0
          ],
          "random": true,
          "negative": true
        }
      ],
      "show_speed": 10,
      "type": "cobblemonoutbreaks:custom_particle"
    }
  }
}
```

This example portal spawns Pikachu in 3 waves with 5 Pokémon per wave, has a 1/512 custom shiny chance, and is classified as `RARE`.
