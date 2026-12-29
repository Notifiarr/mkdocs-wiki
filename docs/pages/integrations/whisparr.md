# Whisparr

!!! info
    This integration is for setting up discord notifications for Whisparr

!!! warning "Whisparr"
    **NSFW content will not be shown**

## Trigger options

![trigger-channels.png](../../assets/screenshots/integrations/whisparr/trigger-channels.png)

- `Grab` - Notifications for grabs that occur. Can delete the grab message after import
- `Import` - Notifications for when media is imported
- `Upgrade` - Notifications for media upgrades
- `Site added` - Notifications for when something new is added to the database that was not there before, so it can be searched for and grabbed
- `Site deleted` - Notifications for when media is deleted
- `Updates` - Notifications for system updates
- `Health Check` - Notifications for health checks. You can exclude messages with a regex
- `Health Restored` - Notifications for health restored to normal

---

## Instructions

- Click the cog icon to open the settings

![open-configuration.png](../../assets/screenshots/integrations/whisparr/open-configuration.png)

![instructions.png](../../assets/screenshots/integrations/whisparr/instructions.png)

1. Instructions on how to setup the notifiarr connect in Whisparr

!!! info
    Add the Connect using its built in Connection for **Notifiarr**. In Whisparr click Settings → Connect → <kb>+</kb> → Notifiarr, once done correctly you will receive a test notification :smile:

Whisparr Connect            |  Test Notification
:-------------------------:|:-------------------------:
![whisparr.connect](../../assets/screenshots/integrations/whisparr/whisparr-connect.png)  |  ![whisparr-test-notification](../../assets/screenshots/integrations/whisparr/test-notification.png)

---

## Configuration

![configuration-1.png](../../assets/screenshots/integrations/whisparr/configuration-1.png)

1. click the `Customize` toggle to open the trigger settings.
2. Choose the color of your notification.

- here are all the available `Notification Fields` under the `Grab` trigger as you can see there is a lot of customization for your specific needs :smile:

![configuration-2.png](../../assets/screenshots/integrations/whisparr/configuration-2.png)

---

### Examples

Whisparr Imported         |  Whisparr Grabbed
:-------------------------:|:-------------------------:
![whisparr.connect](../../assets/screenshots/integrations/whisparr/example-1.png)  |  ![whisparr-test-notification](../../assets/screenshots/integrations/whisparr/example-2.png)
