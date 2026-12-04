# Clients Setup

The client is used to do all local communication between the site and your system. This allows all urls, apikeys, etc to stay local and requires apikey validation between the site and the client before any actions can be taken.

You may run more than 1 client, and it is recommended if you have more than 1 system to monitor.

Depending on your layout (Grid or List) you will see:

![client-config-card.png](../../assets/screenshots/website/client-config-card.png) ![client-config-list.png](../../assets/screenshots/website/client-config-list.png)

## Keywords

At the top of the client configuration is a Keywords section. These are Discord keywords that the bot will respond to in the configured keyword channels.

| Keyword | Description |
| --------- | ------------- |
| `triggers` | The bot replies with all available triggers that can be run from Discord |
| `clients` | The bot replies with each client's details: online status, version, uptime, platform, and last config change/sync |
| `commands` | The bot replies with local commands the client can execute |
| `timers` | The bot replies with the last timer runtimes on all clients |
| `status` | The bot replies with the online status of all clients and their connected apps |

Each keyword is customizable and requires a corresponding Discord channel to be configured via the `Keyword Channels` link.

## Client Settings

When you open the client settings you will see:

![client_config_settings2.jpg](../../assets/screenshots/website/client_config_settings2.jpg)

1. Client list: Each client you have configured will show up as a tab so its settings can be modified
2. This section is information about the local client and its host environment
3. This is the automatically configured `Tunnel URL` to the client so the site can communicate with the locally installed client
4. This is the connection status, if it isn't green then the site can not reach the client. See [Errors](#errors) below.
5. Use this client for timers that are not part of a specific integration (non client integrated timers, daily overview posts for example)
6. Client triggers: If the URL is provided, you can trigger the client to run any of these actions by clicking the cloud icon
7. Save button: Once done, click this and it will update all your settings. If a URL is provided it will trigger the client to fetch the new settings right then. If no URL is provided then you can restart the client manually to pull the changed settings or wait about 4 minutes for the client poller to request any changed settings and update
8. If a duplicate client appears (user change, hostname change, etc.), merge the new client into the old one — all settings copy over and the old entry is removed
9. If you no longer have the client installed on a specific hostname, you can remove it

### Client Info

The info section at the top of each client tab displays:

- `Tunnel SHA` - The tunnel hash for the client connection
- `Host ID` - Unique host identifier
- `UUID` - Client unique identifier
- `Version` - Client version
- `Branch` - Client branch (stable/unstable)
- `Client UI` - Link to the local client web interface
- `Uptime` - How long the client has been running
- `Platform` - Operating system the client is running on
- `Last conf change` - When the configuration was last modified
- `Last conf sync` - When the client last synced its configuration

### Connection Options

- `Tunnel` - Select which tunnel endpoint the site uses to communicate with the client
- `Disabled` - Disables the client without removing it
- `Mute client down alerts` - Suppresses notifications when this client goes offline
- `Use this client for custom timers` - Designates this client for non-integration timers (daily overview posts, etc.)

## Commands

!!! info "Subscribers Only"
     This is a **subscriber** feature. Non-subscribers can add and run commands from the local client. Site-side automation (auto-trigger on notifications) is a subscriber feature.

### Client

First thing is to add a command in the local client. Commands are basically custom scripts you want to trigger. Read below to understand how they work and then add them to the client.

 ![commands-4.png](../../assets/screenshots/website/commands-4.png)

 1. Open the Commands section in the local client UI
 2. Name of the command

 Click the (?) icons for more information on each box

### Website

At the bottom of the client configuration is a `Commands` section

 ![commands-1.png](../../assets/screenshots/website/commands-1.png)

 1. Click the `+` to expand the command settings

 ![commands-2.png](../../assets/screenshots/website/commands-2.png)

1. This table will allow running any client configured commands by clicking the cloud icon
2. This will allow adding commands to be automatically triggered based on options (image and info below)
3. This table is a list of automated commands

![commands-3.png](../../assets/screenshots/website/commands-3.png)

1. Pick which command (must be added to the client already) to configure automation for
2. What type of command
3. Which channel
4. Role

Each automation has an **Enabled** checkbox, so you can turn it off without deleting it. The **Channels** and **Roles** options only apply to the keyword type.

#### Command types

- **Auto Triggered** - Runs the command when an event happens. Pick the event from the list:
    - Notifications: `Kometa run finished`, `Kometa update`, and `TRaSH update`
    - Services: `<service name> down`, one entry for each service on your network integration
- **Keyword** - Runs the command when someone posts a keyword, such as `!plexRestart`, in a Discord channel the bot reads. Set the keyword and the number of arguments it takes. The Channels option sets the Discord channels where the keyword works.
- **Timer** - Runs the command every set number of minutes. The minimum is 10.

### Command Example

The network integration is enabled and Plex is being monitored so when Plex goes down a notification is sent to Discord. With that in mind we want Plex to automatically restart its self at that point so a command is used.

plexRestart.ps1

```powershell
$ErrorActionPreference = 'Stop'

taskkill /IM "Plex Media Server.exe" /F
# 128 = the process was not running; still try to start Plex.
if ($LASTEXITCODE -notin 0, 128) {
    throw "taskkill failed with exit code $LASTEXITCODE"
}

$plex = @(
    "$env:ProgramFiles\Plex\Plex Media Server\Plex Media Server.exe",
    "${env:ProgramFiles(x86)}\Plex\Plex Media Server\Plex Media Server.exe"
) | Where-Object { Test-Path -LiteralPath $_ } | Select-Object -First 1

if (-not $plex) {
    throw "Plex Media Server.exe not found under Program Files"
}

Start-Process -FilePath $plex
```

This script is on the computer and the command to run `plexRestart.ps1` is added in the client. With that done, we can now set it up to trigger this command when the network notification comes in that it is down. As seen above there is also a keyword configured with `!plexRestart` so if we want to restart it on demand (maybe it is slow or acting up) we can do that as well.

## Errors

- If the icon does not turn green, you can see the error and details in the **Console** via the Browser's DevTools (F12 in most browsers). Some common issues are listed below.
- App in the client is taking too long to respond causing timeouts. Disable all apps and re-enable 1x1 to identify the culprit

## Duplicate Clients

- This typically occurs in Docker or containerized environments when a [hostname is not configured](../../pages/client/afterInstall.md#hostname) every time the container is restarted.
- For other installations this would occur if the unique attributes of your host system and installation change.

### Resolving Duplicate Clients

1. Configure/Set a hostname for the client if applicable or resolve the changing attributes
1. Restart the client
1. On the Website in Client Configuration, Delete all client entries between the first and last client
1. On the Website in Client Configuration, Merge the remaining two client entries
