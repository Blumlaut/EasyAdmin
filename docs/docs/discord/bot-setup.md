# Discord Bot Setup

EasyAdmin includes a Discord bot. You can manage the server from Discord. The bot is bundled with EasyAdmin, so you do not need to host anything extra.

## Before You Start

- A Discord bot token
- A Discord server to add the bot to
- The bot's **Privileged Gateway Intents** turned on. The bot will not connect without them.

## Create the Bot

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications).
2. Click **New Application** and give it a name.
3. Go to the **Bot** tab.
4. Click **Add Bot** if you are asked to.
5. Under **Privileged Gateway Intents**, turn on:
   - **Guild Members Intent**
   - **Message Content Intent**

   Without these, the bot fails to connect with an error about privileged intents.
6. Copy the bot token. Use **Reset Token** if you need a new one.

## Invite the Bot

1. In the Developer Portal, open **OAuth2** and use the **URL Generator**.
2. Select the `bot` and `applications.commands` scopes.
3. Under **Bot Permissions**, turn on:
   - **View Channels**
   - **Send Messages**
   - **Embed Links**
   - **Attach Files**
   - **Read Message History**
   - **Manage Messages**
   - **Use Application Commands**
4. Open the generated URL and pick your server.

The bot needs these permissions to post status updates, delete messages in the status channel, and read chat for the chat bridge.

## Configure the Bot

Add the bot token to your `server.cfg`:

```
set ea_botToken "your-bot-token-here"
```

Restart the server. If the bot connects, the console shows a line like this:

```
Logged in as BotName!
```

The bot then appears online in your Discord server.

Upgrading from EasyAdmin 7.x? If your `server.cfg` sets `ea_botGuild`, you can keep it. EasyAdmin uses it to remove the old server-specific copy of its commands. A fresh install does not need it. Bot commands now work in every server the bot is in.

## See Also

- [Bot Commands](../bot-commands) — List of all bot commands
- [Logging](../logging) — Configure the bot log channel
- [Chat Bridge](../chat-bridge) — Sync chat between Discord and FiveM
- [Server Status](../server-status) — Live server status display
- [Discord ACE Permissions](../discord-ace) — Map Discord roles to FiveM permissions
- [Webhooks](../../configuration/webhooks) — Set up moderation notifications
