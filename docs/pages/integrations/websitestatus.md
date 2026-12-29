# Website Status

!!! info
    This integration allows for notifications based on website status.

## Trigger options

The following triggers are available:

- `Started` - When a monitored website goes down or becomes unreachable.
- `Acknowledged` - When you acknowledge the incident.
- `Resolved` - When the monitored website returns a successful response.

![trigger-channels.png](../../assets/screenshots/integrations/websitestatus/trigger-channels.png)

1. Toggle on/off for each website being monitored
1. List of websites being monitored (Click the information icon for some simple stats)
1. Uptime percentage since monitoring started
1. Channel to post notifications to

---

## Configuration

![open-configuration.png](../../assets/screenshots/integrations/websitestatus/open-configuration.png)

Click the **cog icon** to open the configuration options for website monitoring.

![configuration.png](../../assets/screenshots/integrations/websitestatus/configuration.png)

1. Colors for notifications based on status
2. Select pre-defined websites to monitor
3. Update the selected website
4. Toggle active state on/off
5. URL of the desired website
6. Delete toggle "browser popup to confirm action"
7. Clear the form. Saved websites do not change

`Notify Time` sets how often to notify you until an incident is acknowledged or resolved. The default and the minimum are 5 minutes.
