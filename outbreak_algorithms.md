## Outbreak Algorithms

OutbreakAlgorithmsData controls how Pokémon levels are determined, how they spawn, and the particles used during outbreaks.

## Algorithm Types

- **Level Algorithm:** Determines the level of spawned Pokémon.
- **Spawn Algorithm:** Controls how Pokémon appear in the outbreak area.
- **Particle Spawning Algorithm:** Handles particle effects when an outbreak occurs.

## Available Level Algorithms

<details>
<summary>Level Algorithms</summary>

- **Random Algorithm:** Generates Pokémon with completely random levels.
- **Scaled Algorithm:** Adjusts Pokémon levels based on the player's level or world difficulty.
- **Min-Max Algorithm:** Uses a predefined level range.

</details>

## Available Spawn Algorithms

<details>
<summary>Spawn Algorithms</summary>

- **Inward Spiral:** Pokémon spawn in a circular pattern moving inward.
- **Open Field:** Spawns Pokémon randomly in an open space.
- **Clustered:** Groups Pokémon into close-knit spawns.

</details>

## Available Particle Spawning Algorithms

<details>
<summary>Particle Spawning Algorithms</summary>

- **Custom Particle:** Uses custom-defined particle effects.
- **Moving Custom Particle:** Particles follow a moving animation.
- **Pokeball Particle:** Displays Pokéball effects during spawns.
- **Debug Particle:** Used for testing and debugging outbreaks.

</details>

## Example JSON

```
{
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
```

This example sets the Pokémon level to random, uses an open-field spawn pattern, and debug particles.

