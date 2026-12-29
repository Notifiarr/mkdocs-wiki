# Readarr

!!! info
    This integration allows for notifications from Readarr using its built in Connection for **Notifiarr**. In Readarr click Settings → Connect → <kb>+</kb> → Notifiarr

---

## Trigger options

![trigger-channels.png](../../assets/screenshots/integrations/readarr/trigger-channels.png)

### Triggers

- `Grab` - Receive a notification when media is initially grabbed (RSS or manual). Can delete the grab message after import
- `Imported` - Receive a notification when media **new** is successfully imported
- `Updates` - Receive a notification when the application updates
- `Upgrade` - Receive a notification when **upgraded** media is successfully imported
- `Author Added` - Receive a notification when an author is added
- `Health Check` - Receive a notification when the application reports an issue. You can exclude messages with a regex
- `Database Backup` - Receive a notification when a backup occurs
- `Database Corrupt` - Monitor backups for corruption and size loss
- `Deleted` - Be notified when media is deleted

---

### Channel

- Readarr shares the *arr channel unless Granular Setup is used, clicking the link on the site will move to the channel setup location.

---

## Configuration

![open-configuration.png](../../assets/screenshots/integrations/readarr/open-configuration.png)

Click the **cog icon** to open the configuration options for Readarr.

---

### Instructions

![instructions.png](../../assets/screenshots/integrations/readarr/instructions.png)

1. How to enable notifications from within Readarr
2. Automatically add the connect if the client is setup

---

## Integration Instructions

![configuration.png](../../assets/screenshots/integrations/readarr/configuration.png)

1. Use the `Customize` toggle to expand the trigger settings
2. Set the color of the notification
3. All available `notification fields` in this case we used the `grab` trigger

---

### Errors

#### No notification arrives

Check that a channel is set for that trigger. Readarr does not show an error when the channel is missing.

#### 401 Unauthorized

Your APIKey is incorrect
