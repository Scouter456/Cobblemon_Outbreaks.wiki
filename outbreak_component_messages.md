## Outbreak Component Messages

OutbreakComponentMessages provides a structure for formatting and sending localized outbreak messages to players. It includes translatable messages, message formatting, and argument formatting.

## Properties

- **Translatable Key:** The key for the localized message (e.g., `message.outbreak.unlucky`).
- **Message Formatting:** Defines the text style for the entire message (e.g., bold, italic, colored).
- **Argument Formatting:** Defines the text style for any dynamic arguments included in the message.

## Message Formatting Options

Messages can be styled using `ChatFormatting`, which supports colors and text styles.

<details>
<summary>Available Formatting Options</summary>

- **Colors:** `RED`, `GREEN`, `BLUE`, `YELLOW`, `DARK_PURPLE`.
- **Styles:** `BOLD`, `ITALIC`, `UNDERLINE`, `STRIKETHROUGH`.

</details>

## Sending Messages

Messages can be sent to a specific player or to all players in a level.

```
    // Send a formatted message to a specific player
    outbreakMessage.sendPlayerMessage(player, Component.literal("Outbreak has started!"));

    // Send a formatted message to a player by UUID
    outbreakMessage.sendPlayerMessage(level, playerUUID, "Outbreak has ended.");

```

## Example JSON

```
{
  "translatable": "message.outbreak.portal.spawn",
  "message_formatting": [
    "gold"
  ],
  "args_formatting": [
    "bold",
    "underline"
  ]
}
```

This example configures a message that appears in **gold, bold, and underlined** when an outbreak portal spawns.

