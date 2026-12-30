# Basic Configuration

These settings control core behaviour: language, the ban screen, the menu key, and the connection check. Add them to your `server.cfg`.

## Language

Sets the language for the EasyAdmin menu and messages. Language files live in the `language/` folder of the resource.

```
set ea_LanguageName "en"
```

Available languages: `de` (German), `en` (English), `es` (Spanish), `fr` (French), `it` (Italian), `nl` (Dutch), `pl` (Polish).

Default: `en`

## Menu Keybind

The menu key is set in the game settings. Open the settings, go to Key Bindings, and find "Open EasyAdmin". Assign a key there. The key starts unbound.

This works on FiveM and RedM. You can also type `/easyadmin` or `/ea` in the chat to open the menu.

The `ea_defaultKey` setting does not set this key.

## Ban Screen

When a banned player tries to connect, they see a custom ban screen. Change its appearance with these settings:

| Setting | Default | What It Does |
|---------|---------|--------------|
| `ea_banMessageTitleColour` | `#354557` | Colour of the server name title |
| `ea_banMessageServerName` | The `sv_projectName` value | Server name shown on the ban screen |
| `ea_banMessageShowStaff` | `true` | Show the name of the staff member who issued the ban |
| `ea_banMessageFooter` | `You can appeal this by ban by visiting our discord.` | Footer text with appeal instructions |
| `ea_banMessageSubHeader` | `You have been banned from this server.` | Subheader message |
| `ea_banMessageWatermark` | Built-in EasyAdmin logo | URL to a logo image. A base64 data URI also works |

Example:

```
set ea_banMessageServerName "My Server"
set ea_banMessageFooter "Appeal on Discord: https://discord.gg/myserver"
set ea_banMessageWatermark "https://myserver.com/logo.png"
```

## Connection Deferral

When a player connects, EasyAdmin checks the ban list before they can enter. This check runs during the connection deferral.

```
set ea_presentDeferral "true"
```

When `true`, the check shows a progress percentage. Set it to `false` to hide the percentage.

Default: `true`

## Startup Splash

Controls whether ASCII art with the version number is printed to the server console on startup.

```
set ea_enableSplash "true"
```

Default: `true`

## Minimum Identifier Matches

When a player connects, EasyAdmin compares their identifiers with the identifiers stored in a ban. This setting sets how many identifiers must match before the player counts as banned.

```
set ea_minIdentifierMatches 2
```

Default: `2`

## See Also

- [Webhooks](../webhooks) — Set up Discord notifications
- [Commands](../commands) — Configure report and calladmin commands
- [Permissions](../../permissions) — Set up access control
- [NUI Settings](../nui-settings) — Font size, contrast, sidebar layout
