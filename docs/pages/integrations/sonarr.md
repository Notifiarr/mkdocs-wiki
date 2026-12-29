# Sonarr

!!! info
    This integration allows for notifications from Sonarr using its built in Connection for **Notifiarr**. In Sonarr click Settings → Connect → <kb>+</kb> → Notifiarr

## Current Versions

![Current Master/Stable](https://img.shields.io/badge/dynamic/json?color=526cfe&style=for-the-badge&label=Main&query=%24%5B%27v4-stable%27%5D.version&url=https%3A%2F%2Fservices.sonarr.tv%2Fv1%2Freleases){ .off-glb }
![Current Develop/Nightly](https://img.shields.io/badge/dynamic/json?color=526cfe&style=for-the-badge&label=Develop&query=%24%5B%27v4-nightly%27%5D.version&url=https%3A%2F%2Fservices.sonarr.tv%2Fv1%2Freleases){ .off-glb }

## Trigger options

![triggers-channels.png](../../assets/screenshots/integrations/sonarr/triggers-channels.png)

### 1. Triggers

- `Grab` - Receive a notification when media is initially grabbed (RSS or manual). Can delete the grab message after import. Patrons can turn on Stop grab loops to unmonitor media stuck in a grab loop
- `Imported` - Receive a notification when media **new** is successfully imported
- `Upgrade` - Receive a notification when **upgraded** media is successfully imported
- `Series Added` - Receive a notification when a series is added
- `Deleted` - Be notified when media is deleted
- `Updates` - Receive a notification when the application updates
- `Database Backup` - Receive a notification when a backup occurs
- `Database Corrupt` - Monitor backups for corruption and size loss

!!! note "Database Corrupt requires web UI credentials"
    The corruption check downloads backup files from Sonarr's web UI, so it needs a
    `username` and `password` in addition to the API key when Sonarr has authentication
    enabled. See [Backup Corruption Checks](../client/afterInstall.md#backup-corruption-checks).

- `Failed` - Custom notification type based on previous grabs. If the system detects a grab for the same media at the same resolution before the previous one was imported then it will set the previous one as failed
- `Health Check` - Receive a notification when the application reports an issue. You can exclude messages with a regex
- `Health Restored` - Receive a notification when a health issue is resolved

### 2. Channels

- Sonarr channel picker for each trigger

## Configuration

![open-configuration.png](../../assets/screenshots/integrations/sonarr/open-configuration.png)

Click the **cog icon** to open the configuration options for Sonarr.

### Instructions

![layout-editor.png](../../assets/screenshots/integrations/sonarr/instructions.png)

1. In Sonarr navigate to Connect => Add New (Plus Button) => Notifiarr
2. Enter the webhook URL in the URL field
Enter a name for the Notification in Sonarr `Notifiarr` is suggested, but use what you like
Enable the notification triggers you wish to have sent from Sonarr to the Notifiarr Site
Hit test - you should receive a notification on discord with the test message from Sonarr
Save

## Integration instructions

![configuration.png](../../assets/screenshots/integrations/sonarr/configuration.png)

1. Notification color selector
2. all `notification fields` available under `grabbed` trigger
3. Notification for corrupted database
4. Sends an overview once a day of your Sonarr history at your specified time
5. Send notifications with selected ratings (considered 'adult') to another channel
6. Options to remove `forced` from instances/indexer name
7. `Tag exclusion` - Skip notifications for matching tags, by regex

## Examples

grabbed example             |  update example
:-------------------------:|:-------------------------:
![example-1.ping](../../assets/screenshots/integrations/sonarr/example-1.png)  |  ![example-2.png](../../assets/screenshots/integrations/sonarr/example-2.png)

### Errors

#### No notification arrives

- Check that a channel is set for that trigger. Sonarr does not show an error when the channel is missing. Test notifications use the Grab channel, then the Imported channel.
- Ensure the webhook URL is accurate

#### 401 Unauthorized

Your APIKey is incorrect
