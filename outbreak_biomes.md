# Outbreak Biomes

## Outbreak Portal Biomes

OutbreakPortalSpawnBiomes determines where Pokémon outbreaks occur by defining allowed and blacklisted biomes.

## Properties

- **Allowed Biomes:** List of biomes where outbreaks can spawn.
- **Biome Blacklist:** Biomes where outbreaks are prevented.

## Example JSON

```
{
  "biome": [
    "#minecraft:is_jungle"
  ],
  "biome_blacklist": [
    "#minecraft:is_badlands"
  ]
}
```

This example allows outbreaks in **Plains** biomes but blocks them in **Deserts**.

