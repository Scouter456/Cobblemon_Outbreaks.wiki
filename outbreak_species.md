## Outbreak Species

OutbreakSpecies defines which Pokémon spawn in an outbreak and contains additional data such as wave behavior and shiny chances.

## Properties

- **Pokémon Name:** Defines the species that will appear in the outbreak.
- **Wave Data:** Controls the number of waves and spawns per wave.
- **Shiny Data:** Configurable shiny rates for the Pokémon.
- **Rarity:** Determines how common or rare this outbreak is.

## Example JSON

```
{
  "pokemon": "charizard",
  "wave_data": {
    "waves": 2,
    "spawns_per_wave": 4
  },
  "species_shiny_data": {
    "shiny_choice": "config",
    "shiny_chance": 0.01
  },
  "pokemon_rarity": "epic"
}
```

This example defines an outbreak for **charizard**, with **2 waves of 4 Pokémon each**, using the **default shiny chance from config**, and classified as `EPIC` rarity.

