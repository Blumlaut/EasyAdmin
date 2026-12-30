# Installation

## Requirements

- A FiveM or RedM server on build 12913 or higher.
- OneSync turned on. Add `set onesync on` to your `server.cfg`.

## Install

1. Download the latest release from [GitHub](https://github.com/Blumlaut/EasyAdmin/releases/latest).
2. Unpack the download into your server's `resources` folder.
3. Rename the unpacked folder to `EasyAdmin`.

The release is ready to run. If you use the source code instead, you must build it once before you start the server:

```
npm run install:all
npm run build
```

Without the build, the menu and the Discord bot will not work. The console will show an error that says the build files are missing.

## Start EasyAdmin

Add this line to your `server.cfg`:

```
ensure EasyAdmin
```

Add these two permission lines too:

```
add_ace group.admin easyadmin allow
add_ace resource.EasyAdmin command allow
```

The first line gives the `group.admin` group all EasyAdmin permissions. The second line lets the resource run commands.

On GTA V Enhanced, the server may block EasyAdmin from saving its own files. If the console says EasyAdmin could not save a file, add this line:

```
add_filesystem_permission EasyAdmin write EasyAdmin
```

Restart the server after you add these lines.

## Add an Admin

Connect to the server first. Then run this in the server console to see your identifiers:

```
ea_printIdentifiers 1
```

Replace `1` with your player ID. The console prints your identifiers as a list, for example:

```
["steam:1100001018c7433","license:ABCD1234EFGH5678","discord:123456789012345678","live:9f2c8a1b..."]
```

Pick one and add it to the `group.admin` group in your `server.cfg`, with an `identifier.` prefix:

```
add_principal identifier.steam:1100001018c7433 group.admin
```

Change `steam` to the type you picked, for example `discord`, `license`, or `xbl`. Use your own identifier value.

## Open the Menu

Type `/easyadmin` or `/ea` in the chat. This works on FiveM and RedM.

You can also bind a key. Open the game settings, go to Key Bindings, and find "Open EasyAdmin". Assign a key there. The key starts unbound.

The `ea_defaultKey` setting does not set this key. The key only changes when a player assigns it in Key Bindings.

## See Also

- [Basic Configuration](../configuration/basic) — Webhooks, ban screen, and other options.
- [Permissions](../permissions) — Set up permissions for moderators and admins.
- [Troubleshooting](../troubleshooting) — Common problems and fixes.
- [Updating](../updates/updating) — How to update EasyAdmin.
