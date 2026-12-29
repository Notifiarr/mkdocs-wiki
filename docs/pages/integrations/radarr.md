# Radarr

!!! info
    This integration allows for notifications from Radarr using its built in Connection for **Notifiarr**. In Radarr click Settings → Connect → <kb>+</kb> → Notifiarr

---

## Current Versions

![Current Master/Stable](https://img.shields.io/badge/dynamic/json?color=526cfe&style=for-the-badge&label=Master&query=%24%5B0%5D.version&url=https://radarr.servarr.com/v1/update/master/changes){ .off-glb }
![Current Develop/Beta](https://img.shields.io/badge/dynamic/json?color=526cfe&style=for-the-badge&label=Develop&query=%24%5B0%5D.version&url=https://radarr.servarr.com/v1/update/develop/changes){ .off-glb }
![Current Nightly/Unstable](https://img.shields.io/badge/dynamic/json?color=526cfe&style=for-the-badge&label=Nightly&query=%24%5B0%5D.version&url=https://radarr.servarr.com/v1/update/nightly/changes){ .off-glb }

---

## Trigger options

![triggers-channels.png](../../assets/screenshots/integrations/radarr/triggers-channels.png)

### Triggers

- `Movie Added` - Receive a notification when media is added to Radarr
- `Grab` - Receive a notification when media is initially grabbed (RSS or manual). Can delete the grab message after import. Patrons can turn on Stop grab loops to unmonitor media stuck in a grab loop
- `Imported` - Receive a notification when media **new** is successfully imported
- `Upgrade` - Receive a notification when **upgraded** media is successfully imported
- `Deleted` - Be notified when media is deleted
- `Updates` - Receive a notification when the application updates
- `Database Backup` - Receive a notification when a backup occurs
- `Database Corrupt` - Monitor backups for corruption and size loss

!!! note "Database Corrupt requires web UI credentials"
    The corruption check downloads backup files from Radarr's web UI, so it needs a
    `username` and `password` in addition to the API key when Radarr has authentication
    enabled. See [Backup Corruption Checks](../client/afterInstall.md#backup-corruption-checks).

- `Failed` - Custom notification type based on previous grabs. If the system detects a grab for the same media at the same resolution before the previous one was imported then it will set the previous one as failed
- `Health Check` - Receive a notification when the application reports an issue
- `Health Restored` - Receive a notification when a health issue is resolved

---

### Channel

- Radarr Channel picker for each trigger

---

## Configuration

![open-configuration.png](../../assets/screenshots/integrations/radarr/open-configuration.png)

Click the **cog icon** to open the configuration options for Radarr.

![configuration.png](../../assets/screenshots/integrations/radarr/configuration.png)

1. Basic instructions on how to add Notifiarr to Radarr
2. If you have already setup the client and configured the connection you can use this to automatically add the connect
3. all available triggers
4. Trigger specific color selector in this example trigger `updates` uses the color black
5. Use this to be notified if your database is corrupted
6. Get notified of health status
7. Set a daily overview of radarr and a set time of day
8. Send notifications with selected ratings (considered 'adult') to another channel
9. Use this to remove `forced` instances.
10. `Tag exclusion` - Skip notifications for matching tags, by regex

---

### Notification Content

![configuration-2.png](../../assets/screenshots/integrations/radarr/configuration-2.png)

1. Use the `customize` toggle to drop down all available notification fields in this example we use `movie added`
2. Select if you want to know how the movie was added

---

## Examples

grabbed example             |  update example
:-------------------------:|:-------------------------:
![example-1.ping](../../assets/screenshots/integrations/radarr/example-1.png)  |  ![example-2.png](../../assets/screenshots/integrations/radarr/example-2.png)

## Errors

### No notification arrives

Check that a channel is set for that trigger. Radarr does not show an error when the channel is missing.

#### 401 Unauthorized

Your APIKey is incorrect
