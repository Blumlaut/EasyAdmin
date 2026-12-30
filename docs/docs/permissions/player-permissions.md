# Player Permissions

These permissions control what staff can do to players.

## How to Grant

Add permissions to a group in your `server.cfg`:

```cfg
add_ace group.moderator easyadmin.player.kick allow
```

Leaving off the last part grants a whole group at once:

```cfg
# Grants every easyadmin.player.* permission
add_ace group.moderator easyadmin.player allow
```

That also grants powerful permissions, such as `easyadmin.player.ban.permanent`, `easyadmin.player.ban.edit`, `easyadmin.player.ban.remove`, `easyadmin.player.teleport.everyone`, and `easyadmin.player.bucket.force`. List permissions one by one if you want a limited role.

## Ban Management

| Permission | What It Does |
|------------|-------------|
| `easyadmin.player.ban.temporary` | Ban a player for a set time |
| `easyadmin.player.ban.permanent` | Ban a player permanently |
| `easyadmin.player.ban.view` | View the ban list |
| `easyadmin.player.ban.edit` | Edit a ban's reason, name, banner, and expiry |
| `easyadmin.player.ban.remove` | Remove a ban |

The ban list page is disabled for admins without `easyadmin.player.ban.view`.

## Player Actions

| Permission | What It Does |
|------------|-------------|
| `easyadmin.player.kick` | Kick a player from the server |
| `easyadmin.player.spectate` | Spectate a player |
| `easyadmin.player.teleport.single` | Teleport yourself to a player, or move a player |
| `easyadmin.player.teleport.everyone` | Teleport all players to you. This also needs `easyadmin.player.teleport.single` |
| `easyadmin.player.slap` | Slap a player and remove health |
| `easyadmin.player.freeze` | Freeze or unfreeze a player in place |
| `easyadmin.player.mute` | Mute or unmute a player in chat and voice |
| `easyadmin.player.warn` | Warn a player |
| `easyadmin.player.screenshot` | Take screenshots of a player's screen and watch their screen live |

## Routing Buckets

Routing buckets control which players can see each other in OneSync.

| Permission | What It Does |
|------------|-------------|
| `easyadmin.player.bucket.join` | Move yourself into another player's routing bucket |
| `easyadmin.player.bucket.force` | Move a player into your routing bucket |

## Reports

| Permission | What It Does |
|------------|-------------|
| `easyadmin.player.reports.view` | View player reports |
| `easyadmin.player.reports.claim` | Claim an unclaimed report |
| `easyadmin.player.reports.process` | Close a report |

## Action History

| Permission | What It Does |
|------------|-------------|
| `easyadmin.player.actionhistory.view` | View a player's action history |
| `easyadmin.player.actionhistory.add` | Defined in the permission list, but not used yet. It has no effect |
| `easyadmin.player.actionhistory.delete` | Delete entries from a player's action history |

## Admin Notes

| Permission | What It Does |
|------------|-------------|
| `easyadmin.player.adminnotes.view` | View admin notes on a player |
| `easyadmin.player.adminnotes.add` | Add a note to a player |
| `easyadmin.player.adminnotes.delete` | Delete notes from a player |

## Name History

| Permission | What It Does |
|------------|-------------|
| `easyadmin.player.namehistory.view` | View the names a player has used |

## Allowlist

| Permission | What It Does |
|------------|-------------|
| `easyadmin.player.allowlist` | Let a player join while the allowlist is enabled |
