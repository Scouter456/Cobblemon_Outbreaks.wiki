## Outbreak Sounds

OutbreakSoundsData configures the sounds that play during various outbreak events.

This is an optional field and can be left blank, it will then default to the json file in this section

## Sound Events

- **Portal Spawn Sound:** Plays when an outbreak portal appears.
- **Pokémon Spawn Sound:** Plays when Pokémon emerge from the portal.
- **Shiny Spawn Sound:** Plays when a shiny Pokémon spawns.

## Sound Configuration

Each sound has configurable options including volume, pitch, and playback source.

## Example JSON

```
{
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
}
```

This example uses the default outbreaks sounds for the spawning

