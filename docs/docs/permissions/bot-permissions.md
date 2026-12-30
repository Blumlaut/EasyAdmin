# Bot Permissions

Bot permissions control which Discord users can run EasyAdmin bot commands. They use the same ACE system as in-game permissions. Grant them with `add_ace` in your `server.cfg`.

## How It Works

The bot syncs a Discord member's roles to FiveM. Each role becomes a `role:<role id>` principal, so a permission granted to a role applies to everyone who holds it.

The sync runs when a member's roles change, when a command first fails a permission check (the bot syncs and retries), and when someone runs `/refreshperms`. If a permission still does not work, ask the member to run `/refreshperms` in Discord and try again.

Discord users are matched by Discord ID. Always use the `identifier.discord:` form.

## How to Grant

Grant to a specific Discord user:

```cfg
add_ace identifier.discord:123456789012345678 easyadmin.bot.history allow
```

Grant to a Discord role:

```cfg
add_ace role:604749064436711444 easyadmin.bot.history allow
```

Grant all bot commands to a group:

```cfg
add_ace group.admin easyadmin.bot allow
```

The bot checks these permissions only. They do not give in-game permissions.

## Bot Commands

Each command needs its own permission, `easyadmin.bot.<command>`. Granting `easyadmin.bot` grants all of them.

| Permission | Command |
|------------|---------|
| `easyadmin.bot.announce` | `/announce` |
| `easyadmin.bot.ban` | `/ban` |
| `easyadmin.bot.baninfo` | `/baninfo` |
| `easyadmin.bot.cleanup` | `/cleanup` |
| `easyadmin.bot.freeze` | `/freeze` |
| `easyadmin.bot.history` | `/history` |
| `easyadmin.bot.kick` | `/kick` |
| `easyadmin.bot.mute` | `/mute` |
| `easyadmin.bot.notes` | `/notes` |
| `easyadmin.bot.playerinfo` | `/playerinfo` |
| `easyadmin.bot.playerlist` | `/playerlist` |
| `easyadmin.bot.refreshperms` | `/refreshperms` for another user |
| `easyadmin.bot.screenshot` | `/screenshot` |
| `easyadmin.bot.slap` | `/slap` |
| `easyadmin.bot.unban` | `/unban` |
| `easyadmin.bot.unfreeze` | `/unfreeze` |
| `easyadmin.bot.unmute` | `/unmute` |
| `easyadmin.bot.warn` | `/warn` |

Two commands have extra rules:

- `/ban` also needs `easyadmin.player.ban.temporary` for a timed ban, or `easyadmin.player.ban.permanent` for a permanent ban.
- `/refreshperms` with no user needs no permission. Anyone can refresh their own roles. Naming a user, even yourself, needs `easyadmin.bot.refreshperms`.

## Server Owner

The owner of the Discord server the bot runs on gets every bot permission automatically. You do not need to grant them anything.
