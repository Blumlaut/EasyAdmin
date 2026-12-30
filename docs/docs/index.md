# EasyAdmin Documentation

EasyAdmin is an admin tool for FiveM and RedM servers. It gives admins a menu in the game to manage players, bans, reports, and server settings.

<div class="ea-gallery">

<figure>
<img src="assets/screenshots/dashboard.png" alt="Dashboard" loading="lazy">
</figure>

<figure>
<img src="assets/screenshots/players.png" alt="Player management" loading="lazy">
</figure>

<figure>
<img src="assets/screenshots/reports.png" alt="Reports" loading="lazy">
</figure>

<figure>
<img src="assets/screenshots/bans.png" alt="Ban list" loading="lazy">
</figure>

<figure>
<img src="assets/screenshots/server.png" alt="Server management" loading="lazy">
</figure>

<figure>
<img src="assets/screenshots/resources.png" alt="Resource management" loading="lazy">
</figure>

<figure>
<img src="assets/screenshots/profiler.png" alt="Profiler" loading="lazy">
</figure>

<figure>
<img src="assets/screenshots/player-statistics.png" alt="Player statistics" loading="lazy">
</figure>

<figure>
<img src="assets/screenshots/map.png" alt="Map" loading="lazy">
</figure>

</div>

## Quick Start

New to EasyAdmin? Do these steps in order:

1. [Install EasyAdmin](install). Download it, unpack it, and start the resource.
2. [Add yourself as an admin](install#adding-an-admin). Give your identifier admin access.
3. [Set your keybind](configuration/basic#menu-keybind). Pick a key to open the menu.
4. [Configure webhooks](configuration/webhooks). Set up Discord notifications.
5. [Set up the Discord bot](discord/bot-setup). This is optional. It lets you manage the server from Discord.

Each step links to a guide with more detail.

## Find a Guide by Job

### Server owner

You run the server. You need setup, permissions, and server settings.

<div class="card-grid">

<a class="card" href="install">
<div class="card-title">Installation</div>
<div class="card-desc">Set up EasyAdmin on your server.</div>
</a>

<a class="card" href="permissions">
<div class="card-title">Permissions</div>
<div class="card-desc">Set up admin roles and access levels.</div>
</a>

<a class="card" href="configuration/basic">
<div class="card-title">Configuration</div>
<div class="card-desc">Set up webhooks, the ban screen, and core options.</div>
</a>

<a class="card" href="updates/updating">
<div class="card-title">Updating</div>
<div class="card-desc">Update EasyAdmin to a newer version.</div>
</a>

</div>

### Moderator

You watch the server. You handle players, reports, and bans.

<div class="card-grid">

<a class="card" href="nui/pages">
<div class="card-title">Player Management</div>
<div class="card-desc">Kick, ban, mute, freeze, and spectate players.</div>
</a>

<a class="card" href="features/ban-list">
<div class="card-title">Ban List</div>
<div class="card-desc">Search, edit, and remove bans.</div>
</a>

<a class="card" href="features/reports">
<div class="card-title">Reports</div>
<div class="card-desc">Read and handle player reports.</div>
</a>

<a class="card" href="features/action-history">
<div class="card-title">Action History</div>
<div class="card-desc">See past moderation actions for a player.</div>
</a>

</div>

### Developer

You want to add features. You use plugins, exports, and the NUI.

<div class="card-grid">

<a class="card" href="plugins/plugin-api">
<div class="card-title">Plugin API</div>
<div class="card-desc">Build plugins that add pages and actions to the menu.</div>
</a>

<a class="card" href="nui/design-system">
<div class="card-title">NUI Guide</div>
<div class="card-desc">How the menu is built, and how it talks to Lua.</div>
</a>

<a class="card" href="reference/convar-reference">
<div class="card-title">Convar Reference</div>
<div class="card-desc">Every setting, with its default value and type.</div>
</a>

<a class="card" href="i18n/translating">
<div class="card-title">Translating</div>
<div class="card-desc">Add or update a language file.</div>
</a>

</div>

## Common Tasks

| Task | Guide |
|------|-------|
| Ban a player | [Ban List](features/ban-list) |
| Set up Discord notifications | [Webhooks](configuration/webhooks) |
| Add the Discord bot | [Bot Setup](discord/bot-setup) |
| Configure permissions | [Permissions Overview](permissions) |
| Edit a ban | [Editing Bans](features/ban-list#editing-bans) |
| Remove a ban | [Unbanning](features/ban-list#unbanning) |
| Handle player reports | [Reports](features/reports) |
| Set up chat reminders | [Reminders](features/reminders-and-shortcuts#chat-reminders) |
| Add reason shortcuts | [Shortcuts](features/reminders-and-shortcuts#reason-shortcuts) |
| Enable the allowlist | [Allowlist](features/allowlist) |
| Change the menu key | [Keybind](configuration/basic#menu-keybind) |
| Monitor server resources | [Resource Monitor](features/resource-monitor) |
| View player statistics | [Player Statistics](features/player-statistics) |
| Check network stats | [Network Monitor](features/network-monitor) |
| See players on the world map | [Map](features/map) |
| Update EasyAdmin | [Updating](updates/updating) |

## Documentation Structure

| Section | Contents |
|---------|----------|
| Home, Installation, Permissions | Installation, admin access, and permissions |
| Discord Integration | Bot setup, commands, logging, chat bridge, and server status |
| Configuration | Webhooks, commands, action history, backups, shortcuts, and advanced options |
| Features | Ban list, reports, screenshots, reminders, statistics, and monitoring tools |
| NUI | Design system, page list, and known issues |
| Plugins | How to build plugins for the menu |
| Reference | Complete lists of convars, permissions, and commands |
| Updates | How to update EasyAdmin and handle breaking changes |
| Troubleshooting | Common problems and fixes |

## Need Help?

- [GitHub Issues](https://github.com/Blumlaut/EasyAdmin/issues) for bug reports and feature requests.
- [Troubleshooting](troubleshooting) for common problems and fixes.
- [Discord Community](https://discord.gg/easyadmin) for help from other users.
