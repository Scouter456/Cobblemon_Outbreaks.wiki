## Outbreak Rewards

OutbreakRewards defines the rewards given to players after successfully completing an outbreak. This includes experience and item rewards.

## Properties

- **Item Rewards:** A list of potential item drops, each with its own drop chance.
- **Experience Reward:** The amount of experience players receive for completing the outbreak.

## Item Stack Rewards

Each item in `ItemStackRewards` has a specific drop chance and can be configured using JSON.

## Example JSON

```
{
  "item_rewards": [
    {
      "item_reward": {
        "id": "minecraft:diamond",
        "count": 1
      },
      "chance": 0.5
    }
  ],
  "experience_reward": 100
}
```

This example gives players a 50% chance of receiving an item and awards 100 experience points.

