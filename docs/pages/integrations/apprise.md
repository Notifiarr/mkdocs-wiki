# Apprise

!!! info
    [Apprise](https://github.com/caronc/apprise) allows you to send notifications from Notifiarr to hundreds of notification services. This page covers how Apprise connects to Notifiarr — for the full list of Apprise notification services, see [appriseit.com](https://appriseit.com/).

---

## How It Works

Apprise can send notifications **to** Notifiarr using the Notifiarr notification service plugin. This lets you route alerts from any Apprise-compatible source into your Notifiarr Discord channels.

For full setup instructions, see [Apprise's Notifiarr documentation](https://appriseit.com/services/notifiarr/).

---

## URL Format

```text
notifiarr://{api_key}/{channel_id}
notifiarr://{api_key}/{channel1_id}/{channel2_id}/{channelN_id}
```

---

## Requirements

| Parameter | Required | Description |
|-----------|----------|-------------|
| `api_key` | Yes | Your Notifiarr API key — either a global key or an integration-specific key. An **Apprise integration key** generated on your [Notifiarr profile page](https://notifiarr.com) is recommended. |
| `channel_id` | Yes | Numeric Discord channel ID (enable Developer Mode in Discord to find this) |

---

## Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `source` / `from` | Label describing the notification origin |
| `event` | Event label. The site appends it to the notification author line after the app name |

!!! warning
    As of this writing, the upstream Apprise webhook to Notifiarr only supports one user/role mention per payload.

---

## App History

![integration-settings.png](../../assets/screenshots/integrations/apprise/integration-settings.png)

The Notifiarr Apprise integration page tracks notification history from all connected Apprise apps. Each row in the **App History** table represents an application that has sent at least one notification through Apprise to Notifiarr.

| Column | Description |
| -------- | ------------- |
| **App** | The name of the application |
| **First** | When the first notification was received |
| **Last** | When the most recent notification was received |
| **Total** | Total number of notifications received |
| **Delete** | Remove the app from the history |
