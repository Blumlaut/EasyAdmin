# Setting Up Admin Roles

EasyAdmin uses FiveM's ACE permission system. You decide who can do what by granting permissions in your `server.cfg`.

## Give Full Admin Access

The fastest way to make someone an admin is to grant them all permissions:

```cfg
# Grant all EasyAdmin permissions to a group
add_ace group.admin easyadmin allow

# Assign a player to the group
add_principal identifier.steam:1100001018c7433 group.admin
```

Replace the identifier with your own. See [Installation](../install#adding-an-admin) for how to find it.

Granting `easyadmin` without a suffix grants everything under it. That includes `easyadmin.immune` and any permissions a plugin adds later. Keep full access for the server owner only.

## Create a Moderator Role

Most servers need a role with limited permissions. This template gives player management only:

```cfg
# Moderator group — player management only
add_ace group.moderator easyadmin.player.kick allow
add_ace group.moderator easyadmin.player.spectate allow
add_ace group.moderator easyadmin.player.freeze allow
add_ace group.moderator easyadmin.player.mute allow
add_ace group.moderator easyadmin.player.ban.temporary allow
add_ace group.moderator easyadmin.player.ban.view allow
add_ace group.moderator easyadmin.player.warn allow
add_ace group.moderator easyadmin.player.reports.view allow
add_ace group.moderator easyadmin.player.reports.claim allow
add_ace group.moderator easyadmin.player.reports.process allow

# Assign moderators
add_principal identifier.steam:2200002029d8544 group.moderator
```

Copy this into your `server.cfg` and replace the identifiers with your moderators.

## How Permissions Work

- Grant permissions with `add_ace` in your `server.cfg`.
- Anything you do not grant is denied.
- Granting a parent permission also grants everything below it. So `easyadmin.player` covers `easyadmin.player.kick` and the other player permissions.
- Grant permissions to groups or directly to players. Groups are easier to manage, because you set the permissions once and add many players to the group.
- Plugins can add their own permissions. Grant them the same way, using the name the plugin documents. See [Custom Permissions](../plugins/custom-permissions).

### Grant to a Group

```cfg
# Define what the group can do
add_ace group.moderator easyadmin.player.kick allow

# Add players to the group
add_principal identifier.steam:1100001018c7433 group.moderator
```

### Grant Directly to a Player

```cfg
add_ace identifier.steam:1100001018c7433 easyadmin.player.kick allow
```

This works, but it is harder to manage when you have many staff members. Use groups instead.

### Refresh Permission Changes

Server actions check permissions at the moment you use them, so a change applies right away. The menu loads its own copy of your permissions when it opens. An admin who is already connected will not see a new page or button until they refresh that copy: open the menu, go to **Settings**, and click **Refresh permissions** in the **Data** section. A player who has never been an admin picks up their new permissions the next time they open the menu.

## Permission Categories

Permissions are grouped by what they control. Open a sub-page to see what each permission does:

| Category | What It Controls |
|----------|-----------------|
| [Player Permissions](player-permissions) | Actions against players: kicking, banning, muting, spectating, teleporting, warning, action history, and notes |
| [Server Permissions](server-permissions) | Server management: resources, announcements, cleanup, statistics, monitoring, and chat |
| [Bot Permissions](bot-permissions) | Discord bot commands for remote management |

## Special Permissions

### Immunity

`easyadmin.immune` stops other admins from taking moderation action against that player. An immune player cannot be kicked, banned, warned, slapped, frozen, muted, teleported, screenshotted, force-moved into another routing bucket, or watched through the live stream viewer. The admin who tries gets a message that the target is immune.

Full `easyadmin` access includes immunity. Immunity is read when a player is added to the player cache, so a player who is already connected must reconnect after you grant or remove it.

If `ea_dangerousDevMode` is enabled, admins can ignore immunity and act on themselves. Only enable that on a test server, never in production.

To grant immunity without other permissions:

```cfg
add_ace identifier.steam:1100001018c7433 easyadmin.immune allow
```

### Anonymity

`easyadmin.anon` lets an admin hide their name in moderation actions and webhook notifications. The admin turns it on or off in the menu, under **Settings** in the **Privacy** section.

```cfg
add_ace group.admin easyadmin.anon allow
```

## Discord Role Mapping

You can map Discord roles to FiveM permissions, so staff get access automatically when they join. See [Discord ACE](../discord/discord-ace) for details.

## See Also

- [Player Permissions](player-permissions) — Detailed list of player action permissions
- [Server Permissions](server-permissions) — Detailed list of server management permissions
- [Bot Permissions](bot-permissions) — Discord bot command permissions
- [Installation](../install) — Set up admin access during installation
- [Discord ACE](../discord/discord-ace) — Map Discord roles to ACE permissions
- [Permission Reference](../reference/permission-reference) — Complete alphabetical listing of all permissions
