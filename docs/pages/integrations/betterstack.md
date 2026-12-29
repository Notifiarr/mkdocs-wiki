# Better Stack

!!! info
    This integration allows for notifications from Better stack utilizing their webhook system

---

## Trigger options

![triggers-channels.png](../../assets/screenshots/integrations/betterstack/triggers-channels.png)

1. Triggers
    - `Started` - Sent when Better Stack detects an issue with a site you are monitoring
    - `Ack` (Acknowledged) - Sent when you mark the issue as acknowledged through Better Stack
    - `Resolved` - Sent when the site you are monitoring returns a successful response
    - `Monitor changes` - Sent when a monitor is created, deleted, updated, paused, or unpaused
1. Channel
    - Pick a channel from your server to send these notifications

---

## Configuration

![open-configuration.png](../../assets/screenshots/integrations/betterstack/open-configuration.png)

Click the **cog icon** to open the configuration options for Better Stack.

![configuration.png](../../assets/screenshots/integrations/betterstack/configuration.png)

1. Notification colors for each trigger type
1. Notification content options that you can turn on/off to show in the notifications
1. Better Stack team id that is used to link the Incident in the notification

!!! note
    Started, Ack, and Resolved share one notification. After the first one is sent, the rest update it. Monitor changes always sends a new notification. Turn on **1:1 notifications (no updating)** to send a new notification for every trigger.
