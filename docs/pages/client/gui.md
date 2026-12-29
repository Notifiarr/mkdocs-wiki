# Notifiarr Client Web UI

The client's Web UI is the preferred and recommended method of modifying
the Notifiarr configuration. The Web UI provides an easy and intuitive
interface to configure Integrations for use with Notifiarr.

## Forgotten Passwords

Head back to [After Install](afterInstall.md#web-ui) or
[Troubleshooting](troubleshooting.md#forgotten-passwords) for help getting logged in.

![Login Form](./images/login.png)

## Landing Page

Once logged in you will be taken to the Landing page.
From here you are free to navigate the Client and have the power to
update settings, configure and trigger integrations and much, much more.

![Landing Page](./images/landing.png)

The Web UI is full of documentation. **It's even available in multiple languages.**
If you have suggestions where the UI can be improved, or documentation added,
please reach out on [Discord](https://notifiarr.com/discord), or
[open a new Issue](https://github.com/Notifiarr/notifiarr/issues/new) on GitHub.
We encourage and appreciate your feedback!

!!! warning "Client Configuration"
    Find the primary configuration documentation in the Web UI.

## Navigation

The Web UI sidebar is organized into two main sections:

### Settings

- **Configuration** - General settings including API key, bind address, URL base, SSL, logging, and system options. See [Configuration settings](#configuration-settings).
- **Site Tunnel** - Manage the persistent websocket tunnel to notifiarr.com. Select primary and backup tunnels.
- **Starr Apps** - Configure Radarr, Sonarr, Lidarr, Readarr, Prowlarr, and Sportarr instances.
- **Download Apps** - Configure Deluge, qBittorrent, rTorrent, SABnzbd, NZBGet, and Transmission.
- **Media Apps** - Configure Plex and Tautulli.
- **Snapshot Apps** - Configure MySQL and Nvidia GPU monitoring for snapshots.
- **File Watcher** - Watch log files for lines matching regular expressions.
- **Endpoints** - Configure scheduled URL polling.
- **Commands** - Set up custom commands and scripts.
- **Services** - Configure custom health checks (HTTP, TCP, Process, ICMP Ping, UDP Ping).

#### Configuration settings

Set each setting below in the Web UI under **Settings** > **Configuration**, in the config file, or as an environment variable.
Environment variables start with `DN_` unless you change the prefix with `--prefix`.
For `urlbase` and `upstreams`, see [Reverse Proxy](reverseProxy.md). For `ui_password`, see [Set a password](afterInstall.md#set-a-password). For log file paths, see [Setup Log Files](afterInstall.md#setup-log-files).

##### Network

| Config key | Environment variable | Default | Description |
| :- | :- | :- | :- |
| `bind_addr` | `DN_BIND_ADDR` | `0.0.0.0:5454` | The IP and port the client listens on. Use `0.0.0.0` for all interfaces, or `127.0.0.1:5454` to listen only on localhost, for example behind a local proxy. The client uses this address to receive Plex webhooks and Media Request commands |
| `timeout` | `DN_TIMEOUT` | `1m` | Timeout for the web server and for requests to Notifiarr.com |
| `retries` | `DN_RETRIES` | `4` | How many times to retry a failed request to Notifiarr.com. Cloudflare sometimes returns a 521 and a retry fixes it. `0` uses the default of 4. Use `1` for a single retry. The client makes the first try plus this many retries |
| `no_compress` | `DN_NO_COMPRESS` | `false` | Turn off compression of payloads sent to the website |
| `ssl_key_file` | `DN_SSL_KEY_FILE` | empty | Path to the SSL key file in PEM format |
| `ssl_cert_file` | `DN_SSL_CERT_FILE` | empty | Path to the SSL certificate file in PEM format |

Set both `ssl_key_file` and `ssl_cert_file` to make the client listen with HTTPS. The client must be able to read both files.

##### API keys

| Config key | Environment variable | Description |
| :- | :- | :- |
| `extra_keys` | `DN_EXTRA_KEYS` | More API keys for third-party tools. The client [HTTP API](endpoints.md#client-http-api) accepts them in the `X-API-Key` header, the same as the main `api_key`. The Web UI takes one key per line |

##### Logging

| Config key | Environment variable | Default | Description |
| :- | :- | :- | :- |
| `debug` | `DN_DEBUG` | `false` | Write debug messages to the log |
| `quiet` | `DN_QUIET` | `false` | Print nothing to the console. Always on for Windows |
| `trace` | `DN_TRACE` | `false` | Log function entry and exit with request IDs. Use it for deep debugging. It is very verbose |
| `max_body` | `DN_MAX_BODY` | `102400` | The most payload data, in bytes, that debug logging writes for a request. `0` means no limit |
| `log_file_mb` | `DN_LOG_FILE_MB` | `5` | The size in megabytes at which a log file rotates |
| `log_files` | `DN_LOG_FILES` | `10` | How many files to keep for each log |
| `file_mode` | `DN_FILE_MODE` | `0600` | The Unix file mode for new log files, such as `0600`, `0640`, or `0644`. Ignored on Windows |
| `no_uploads` | `DN_NO_UPLOADS` | `false` | Set to `true` to stop Notifiarr.com from asking the client to upload its log files |

##### System

| Config key | Environment variable | Default | Description |
| :- | :- | :- | :- |
| `client_name` | `DN_CLIENT_NAME` | System hostname | The name the client reports to Notifiarr.com as its hostname. Set it so a container rebuild does not create a new client. The client saves the system hostname here the first time it writes the config file |
| `serial` | `DN_SERIAL` | `false` | Set to `true` to use fewer threads when polling apps. It spreads CPU use out and lowers memory use |
| `apt` | `DN_APT` | `false` | Turn on the APT hook in the Debian and Ubuntu packages. It also needs the [Package Manager integration](../integrations/packagemanager.md) on Notifiarr.com |

### Insights

- **Actions** - View and manually trigger internal client actions, timers, and schedules.
- **Integrations** - View cached integration data from configured apps.
- **Monitoring** - View real-time health check results in table or card view.
- **Metrics** - View metric totals for client configurations.
- **Log Files** - View, follow, download, and upload client log files.
- **System** - View system info, build details, storage, network, and startup parameters.

### Trust Profile

Accessed by clicking your username in the menu. Configure authentication type
(password, website credentials, auth proxy header, or no password), upstreams, and user credentials.
