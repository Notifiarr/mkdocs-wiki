# Crowdsec

!!! note
    This integration allows webhook notifications for crowdsec

---

## Trigger options

![channel-triggers.png](../../assets/screenshots/integrations/crowdsec/channel-triggers.png)

- `Ban` - Be notified of any bans that occur

Click the cog icon to open the configuration settings

![open-configuration.png](../../assets/screenshots/integrations/crowdsec/open-configuration.png)

---

## Instructions

- you will need to edit your `/etc/crowdsec/notifications/http.yaml` file to look like this

```yaml
type: http          # Don't change
name: notifiarr  # Must match the registered plugin in the profile
log_level: info # One of "trace", "debug", "info", "warn", "error", "off"
format: |
  {{ .|toJson }}
url: https://notifiarr.com/api/v1/notification/crowdsec
method: POST # Any of the http verbs: "POST", "GET", "PUT"...
headers:
  Content-Type: application/json
  x-api-key: YOUR_APIKEY_HERE
```

make sure to replace `YOUR_APIKEY_HERE` with either your `global` API KEY or, as recommended, an API KEY created specifically for Crowdsec.

you will register notifiarr in the `profiles.yaml` in your crowdsec directory

```yaml
name: default_ip_remediation
filters:
 - Alert.Remediation == true && Alert.GetScope() == "Ip"
decisions:
 - type: ban
   duration: 4h
notifications:
  - notifiarr
on_success: break
```

!!! info "Crowdsec Notifications"
    - Please refer to [Crowdsec-Notifications](https://docs.crowdsec.net/docs/notification_plugins/intro/) for issues with setup

---

## Configuration

![configuration-options.png](../../assets/screenshots/integrations/crowdsec/configuration-options.png)

1. Click the `Customize` toggle to show all available options for the `Ban` trigger
2. All available `notification fields`, such as `Target domain`
3. Use this to ping a role/user when a ban occurs
4. `Show a map for the IP` - include a geo-located map image of the offending IP in the notification

---

## Examples

appsec example             |  http example
:-------------------------:|:-------------------------:
![example-1.ping](../../assets/screenshots/integrations/crowdsec/example-1.png)  |  ![example-2.png](../../assets/screenshots/integrations/crowdsec/example-2.png)
