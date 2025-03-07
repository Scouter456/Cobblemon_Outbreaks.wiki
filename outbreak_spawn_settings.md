## Outbreak Portal Spawn Settings

OutbreakPortalSpawnSettings controls where and how outbreaks spawn in the world. This includes height levels and biome-specific settings.

## Properties

- **Outbreak Min Y:** The minimum height (Y-level) at which an outbreak can spawn.
- **Outbreak Max Y:** The maximum height (Y-level) at which an outbreak can spawn.
- **Biome Settings:** Defines valid biomes where outbreaks can appear.

## Biome Settings

OutbreakPortalSpawnBiomes determines which biomes allow or restrict outbreaks.

## Example JSON

```
{
  "outbreak_min_y": -10,
  "outbreak_max_y": 200,
  "biome_settings": {
    "biome": [
      "#minecraft:is_jungle"
    ],
    "biome_blacklist": [
      "#minecraft:is_badlands"
    ]
  }
}
```

This example allows outbreaks to spawn between Y-level -10 and 200.

