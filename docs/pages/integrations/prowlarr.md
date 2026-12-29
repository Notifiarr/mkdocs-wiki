# Prowlarr

!!! info
    This integration is for setting up discord notifications for Prowlarr

## Trigger options

![trigger-channels.png](../../assets/screenshots/integrations/prowlarr/trigger-channels.png)

- `Update Notifications` - Notification for prowlarr updates available
- `Health Notifications` - Notification for health errors. You can exclude messages with a regex
- `Health Restored` - Notification for health status restored to normal
- `Grab Notifications` - Notification for grabs. You can choose API grabs, manual grabs, or both
- `Database Backup` - Notification for when backups occur
- `Database Corrupt` - Notification for corrupted database

---

## Instructions

- Click the cog icon to open the settings

![open-configuration.png](../../assets/screenshots/integrations/prowlarr/open-configuration.png)

![instructions.png](../../assets/screenshots/integrations/prowlarr/instructions.png)

1. Instructions on how to setup the notifiarr connect in prowlarr
2. If you already have the client setup and configured use the `Add Notifiarr Connect` to automatically add the connect to prowlarr.

!!! info
    We can see the connect has been added via Prowlarr &rarr; Settings &rarr; Notifications &rarr; Connections,
    You should also have received a test notification.

Prowlarr Connect            |  Test Notification
:-------------------------:|:-------------------------:
![prowlarr.connect](../../assets/screenshots/integrations/prowlarr/prowlarr-connect.png)  |  ![test-notification](../../assets/screenshots/integrations/prowlarr/test-notification.png)

---

## Configuration

![configuration-1.png](../../assets/screenshots/integrations/prowlarr/configuration-1.png)

1. Click the `Customize` toggle to open the trigger settings.
2. Choose the color of your notification

- here are all the available `Notification Fields` under the `Grab` trigger as you can see there is a lot of customization for your specific needs :smile:

![configuration-2.png](../../assets/screenshots/integrations/prowlarr/configuration-2.png)

---

### Examples

Prowlarr Grab          |  Prowlarr Corruption
:-------------------------:|:-------------------------:
![prowlarr.connect](../../assets/screenshots/integrations/prowlarr/example-1.png)  |  ![test-notification](../../assets/screenshots/integrations/prowlarr/example-2.png)
