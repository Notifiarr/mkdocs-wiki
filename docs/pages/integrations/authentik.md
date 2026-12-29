# Authentik

!!! info
    This integration is for setting up discord notifications for Authentik

---

## Trigger options

![trigger-channels.png](../../assets/screenshots/integrations/authentik/triggers-channels.png)

- `Authorize apps` - when applications are authorized with the correct login credentials
- `Model created` - when new models are created in the admin interface
- `Model updated` - when models are updated/changed in the admin interface
- `Login` - when successful logins occur
- `Login failed` - when login attempts fail
- `Logout` - when logouts occur

---

## Instructions

!!! info "Authentik Notifications"
    Detailed wiki for [Authentik Notifications](https://docs.goauthentik.io/docs/sys-mgmt/events/notifications)

![instructions.png](../../assets/screenshots/integrations/authentik/instructions.png)

1. Instructions on how to set webhook notifications in Authentik
2. The webhook URL you will use in Authentik

---

## Configuration

![open-configuration.png](../../assets/screenshots/integrations/authentik/open-configuration.png)

Click the cog icon to open the configuration settings

![configuration.png](../../assets/screenshots/integrations/authentik/configuration.png)

1. Enabling each `trigger field`, and using the `customize toggle` to drop down the `notification fields` for each trigger
2. Choosing the color of the notification and who it pings

---

### Example Notifications

Here is an example with all `notification fields` enabled for the `Login` and `Authorize apps` triggers

![example.png](../../assets/screenshots/integrations/authentik/example.png)
