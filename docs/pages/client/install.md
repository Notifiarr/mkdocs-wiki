---
toc_depth: 1
---

# Notifiarr Client Installation

Click your OS in the table of contents and follow the provided directions to get the client installed.

!!! warning "First run: finish setup"
    Installing is not enough. Until you enter a valid API key, the Web UI only lets you enter the key, and each client is identified by its hostname.
    After the client starts for the first time, do the steps on the [After Install](afterInstall.md) page:

    1. Enter your API key.
    1. Log in to the Web UI.
    1. Set a static hostname.

## Config File Location

The client uses the first config file it finds. It checks the `--config` flag first, then the paths below in order.
If it finds none, it writes a new file at a default location: `/config/notifiarr.conf` on Docker with a `/config` folder, `/etc/notifiarr/notifiarr.conf` on Synology, `~/.config/notifiarr/notifiarr.conf` on desktop Linux, `.\notifiarr.conf` on Windows, and `~/.notifiarr/notifiarr.conf` on macOS.

| OS | Search order |
| :- | :- |
| Linux and other Unix | `./notifiarr.conf`, `~/.config/notifiarr/notifiarr.conf`, `~/.notifiarr/notifiarr.conf`, `~/.dnclient/dnclient.conf`, `/etc/notifiarr/notifiarr.conf`, `/etc/discordnotifier-client/dnclient.conf`, `/config/notifiarr.conf`, `/config/dnclient.conf`, `/usr/local/etc/notifiarr/notifiarr.conf`, `/usr/local/etc/discordnotifier-client/dnclient.conf` |
| FreeBSD, NetBSD, OpenBSD | `/usr/local/etc/notifiarr/notifiarr.conf`, `/usr/local/etc/discordnotifier-client/dnclient.conf`, `/etc/notifiarr/notifiarr.conf`, `/etc/discordnotifier-client/dnclient.conf`, `~/.dnotifiarr/notifiarr.conf`, `~/.dnclient/dnclient.conf`, `./notifiarr.conf` |
| macOS | `/usr/local/etc/notifiarr/notifiarr.conf`, `/usr/local/etc/discordnotifier-client/dnclient.conf`, `/etc/notifiarr/notifiarr.conf`, `/etc/discordnotifier-client/dnclient.conf`, `~/.notifiarr/notifiarr.conf`, `~/.dnclient/dnclient.conf`, `./notifiarr.conf` |
| Windows | `~\.notifiarr\notifiarr.conf`, `C:\ProgramData\notifiarr\notifiarr.conf`, `.\notifiarr.conf` |

## Linux

- Linux repository hosting provided by
[![packagecloud](https://docs.golift.io/integrations/packagecloud-full.png "PackageCloud.io")](http://packagecloud.io)

This works on any system with `apt` or `yum`. **If your system does not use APT or YUM**,
download a binary from the [Releases](https://github.com/Notifiarr/notifiarr/releases) page and install it.

!!! important
    When you install from a deb or apt package, the logs folder `/var/log/notifiarr` and config
    folder `/etc/notifiarr` are automatically created. The `notifiarr` user and group are also
    created; the application runs as `notifiarr:notifiarr`. If you remove the package, these things
    will not be fully removed. If you do not install from a package, they will not be created
    automatically either.

1. Install the Go Lift package repo and Notifiarr with this command:

    ```bash
    curl -sSL https://raw.githubusercontent.com/Notifiarr/notifiarr/main/userscripts/install.sh | sudo bash
    ```

1. After install, edit the config, set your apikey, and restart the service:

    ```bash
    sudo nano /etc/notifiarr/notifiarr.conf
    sudo systemctl restart notifiarr
    ```

## Arch Linux

- This one is special; hope you know what you're doing.
- Build a package with `makepkg` using the [`aur` source](https://github.com/golift/aur)

## FreeBSD

1. Download a `txz` package from the [Releases](https://github.com/Notifiarr/notifiarr/releases) page.
1. Install it, edit config, start it.
1. On FreeBSD, Notifiarr runs as `user:group` of `notifiarr:notifiarr`.

Example of the above in shell form:

```shell
wget -qO- https://raw.githubusercontent.com/Notifiarr/notifiarr/main/userscripts/install.sh | sudo bash
vi /usr/local/etc/notifiarr/notifiarr.conf
service notifiarr start
```

## TrueNAS Community (formerly Scale)

Current as of Version 25.10.1.

1. Install the notifiarr app from the "Apps" menu category.
1. Set your timezone, config directory UID, GID, etc. as normal.
1. Assign a hostname to the container under the "Hostname" field. This field is required, but something simple like "notifiarr" works.
1. Copy either your global API key (or a client-specific API key you generate) from the "API Keys" section of your Profile menu on the notifiarr.com.
1. Create a new environment variable under the "Additional Environment Variables" section. This will be the password for the web UI.

    For whatever reason on TrueNAS, the container does not assign the API key you specify as the web UI password,
    nor does it log the password correctly. We can fix this by manually setting a password with an environment variable.

    1. Name: `DN_UI_PASSWORD`
    1. Value: `your_password`

## macOS

1. Download the signed `dmg` file from the [Releases](https://github.com/Notifiarr/notifiarr/releases) page.
1. Mount it and copy *Notifiarr.app* to */Applications* then double-click it there.
1. When you open it for the first time it will create a config file and log file:
    - `~/.notifiarr/notifiarr.conf`
    - `~/.notifiarr/Notifiarr.log`
1. Use the menu bar icon to access the WebUI.
1. Head on over to [After Install](afterInstall.md).

## Windows

!!! info
    Suggested location and structure based on experience with permissions.

### Desired Outcome

- `C:\ProgramData\notifiarr\notifiarr.amd64.exe` - The Application.
- `C:\ProgramData\notifiarr\notifiarr.conf` - The config file. Just add the API key.
- `C:\ProgramData\notifiarr\logs` - Folder for log files.

### Create the folders

1. Open C:\ProgramData and create a folder `notifiarr`
1. Create a new folder named `logs`, so you now have `C:\ProgramData\notifiarr\logs`
    - When you add the log paths in the client UI (later steps), make sure you point them to a file such as:
      - `C:\ProgramData\notifiarr\logs\app.log`
      - `C:\ProgramData\notifiarr\logs\debug.log`
      - `C:\ProgramData\notifiarr\logs\http.log`

### New Install

1. Download `notifiarr.amd64.exe.zip` from [the Releases page](https://github.com/Notifiarr/notifiarr/releases)
1. Save it in `C:\ProgramData\notifiarr`
1. Open the folder that was created from extracting and copy the `.exe` + example `.conf` files up one directory so it is located at:
    - `C:\ProgramData\notifiarr\notifiarr.amd64.exe`
    - `C:\ProgramData\notifiarr\notifiarr.conf.example`
1. You can now delete the `.zip` file that was downloaded and the folder that was extracted
1. Rename `notifiarr.conf.example` to `notifiarr.conf`
1. Continue to [First Run](#first-run) below to launch the client and log in.

### Fix Existing Install

1. Stop the client
1. Copy the existing `.exe` to `C:\ProgramData\notifiarr\notifiarr.amd64.exe`
1. Copy the existing conf file to `C:\ProgramData\notifiarr\notifiarr.conf`
1. If the `C:\users\<your home folder>\.notifiarr` folder exists, delete it

- At this point, the structure should look like the [Desired Outcome mentioned above](#desired-outcome).

### First Run

1. Double-click `notifiarr.amd64.exe` to launch
1. Enter your API key when prompted
1. Access the Web UI at `http://127.0.0.1:5454`
    - Username: email address you login to notifiarr.com with
    - Password: password for notifiarr.com
1. You may set a local password after you login.

### Autostart

1. Right-click on `notifiarr.amd64.exe` and create a shortcut.
1. Press Windows key + R, type `shell:startup`, then select OK
1. Copy the shortcut to the opened Startup folder

### Setting a Local Password

- **Option A:** In the Web UI, click your username → Trust Profile
- **Option B:** Right-click the notifiarr tray icon → Config → Password - and set a new password.

### Auto update

The Windows client can download and install its own updates. Auto update is off by default and only works on Windows.

Set **Auto Update** in the Web UI under **Settings** > **Configuration**, or use the `auto_update` config key or the `DN_AUTO_UPDATE` environment variable.

| Value | Check interval |
| ----- | -------------- |
| `off` (default) | Never |
| `hourly` | Every hour |
| `daily` | Every 24 hours |
| A duration such as `3h`, `6h`, or `12h` | That duration. Values under one hour are raised to one hour |

The Web UI offers Disabled, Daily, 12 hours, 6 hours, and 3 hours.

- The client checks for an update about 6 minutes after it starts, then on the chosen interval.
- By default the client checks [GitHub releases](https://github.com/Notifiarr/notifiarr/releases).
- Users with developer access also see an **Unstable Channel** option (`unstable_ch` or `DN_UNSTABLE_CH`). It checks the unstable website instead of GitHub.

When an update is found, the client:

1. Downloads the new `.exe` to a temporary name in the same folder as the running file.
1. Renames the running file to `notifiarr.amd64.backup.<timestamp>.exe` in the same folder. The client keeps the three newest backups and deletes older ones.
1. Moves the new file to the original name.
1. Starts the new file with `--restart` and exits. The new file waits for the old process to exit, then starts the client again. A notification shows the new version.

The new file starts with two flags that exist on Windows only. Do not run them by hand.

- `--restart`: Waits for the old process to exit, then starts the client again with `--updated`. Used by auto update.
- `--updated`: Shows the "updated" notification on startup.

#### Update from the tray

The tray menu has an **Update** item. It checks GitHub and asks "Upgrade Now?" when a newer version exists. If you answer yes, the update installs the same way as auto update. The **Unstable** item does the same check against the unstable website. It only shows when you run an unstable build or have developer access.

## Synology

1. Run the below command while ssh'd in to the NAS.
    It will run the [Syno Install Script located on the Notifiarr Repository](https://github.com/Notifiarr/notifiarr/blob/main/userscripts/install-synology.sh)

```bash
curl -sSL https://raw.githubusercontent.com/Notifiarr/notifiarr/main/userscripts/install-synology.sh | sudo bash
```

## Docker

This project builds automatically in [Docker Cloud](https://hub.docker.com/r/golift/notifiarr)
and creates [ready-to-use multi-architecture images](https://hub.docker.com/r/golift/notifiarr/tags).
The `latest` tag is always a tagged release in GitHub.
It also builds in a GitHub Action and publishes to GHCR (`ghcr.io/notifiarr/notifiarr`).
A CUDA-tagged image is available for Nvidia GPU monitoring: `ghcr.io/notifiarr/notifiarr:cuda` (Ubuntu base with NVIDIA Container Toolkit env; not `nvidia/cuda`).

### Compose

A sample docker compose file may be found
[in the Github repo here](https://github.com/Notifiarr/notifiarr/blob/main/examples/compose.yml).

### `docker run`

1. Mount an empty `/config` folder and the application will automatically write the config file there.
1. Pull the image from docker hub or ghcr and run it.
1. You must enable `privileged` to use `smartctl` (`monitor_drives`) and/or `MegaCli` (`monitor_raid`).
1. Map `/etc/machine-id` so the client can keep a stable host ID.
1. Mount any volumes you want to report storage space for.
    1. Where you mount it sets the 'name'. e.g. `/mnt/nas/data:/synonas`

Logged-in user counts need host session data. Use one of these mappings:

- Ubuntu 24.04 LTS and earlier, Unraid, and other hosts where `/var/run/utmp` is a file: `-v /var/run/utmp:/var/run/utmp`
- Ubuntu 25.04 and later, including 26.04 LTS, and Debian 13: `-v /run/systemd/sessions:/run/systemd/sessions:ro` (needs a client newer than v0.11.0)

Those newer releases do not create `/run/utmp`. If a missing host path is mapped, Docker creates a directory there and the container can fail to start. See [troubleshooting](troubleshooting.md#docker-will-not-start-varrunutmp).

!!! warning "Static Hostname"
    Why `-h notifiarr` ?
    You MUST [set a static hostname](afterInstall.md#hostname).
    Each client is identified by hostname.

Ubuntu 24.04 LTS and earlier, Unraid, and other hosts with `/var/run/utmp`:

```bash
docker pull golift/notifiarr
docker run --name Notifiarr -h notifiarr --restart unless-stopped \
    --privileged -p 5454:5454 -v /path/to/notifiarrconfig/:/config \
    -v /etc/machine-id:/etc/machine-id \
    -v /var/run/utmp:/var/run/utmp golift/notifiarr
docker logs Notifiarr
```

Ubuntu 25.04 and later, including 26.04 LTS, and Debian 13:

```bash
docker pull golift/notifiarr
docker run --name Notifiarr -h notifiarr --restart unless-stopped \
    --privileged -p 5454:5454 -v /path/to/notifiarrconfig/:/config \
    -v /etc/machine-id:/etc/machine-id \
    -v /run/systemd/sessions:/run/systemd/sessions:ro golift/notifiarr
docker logs Notifiarr
```

### Docker Environment Variables

You can find all the environment variables in the client's Web UI.
You can run the app without a config file like this,
but it's not recommended and only for advanced-needs.

Ubuntu 24.04 LTS and earlier, Unraid, and other hosts with `/var/run/utmp`:

```shell
docker pull golift/notifiarr
docker run --hostname $(hostname) -d --privileged \
  -v /etc/machine-id:/etc/machine-id \
  -v /var/run/utmp:/var/run/utmp \
  -e "DN_API_KEY=abcdef-12345-bcfead-43312-bbbaaa-123" \
  -e "DN_SONARR_0_URL=http://localhost:8989" \
  -e "DN_SONARR_0_API_KEY=kjsdkasjdaksdj" \
  golift/notifiarr
docker logs <container id from docker run>
```

Ubuntu 25.04 and later, including 26.04 LTS, and Debian 13:

```shell
docker pull golift/notifiarr
docker run --hostname $(hostname) -d --privileged \
  -v /etc/machine-id:/etc/machine-id \
  -v /run/systemd/sessions:/run/systemd/sessions:ro \
  -e "DN_API_KEY=abcdef-12345-bcfead-43312-bbbaaa-123" \
  -e "DN_SONARR_0_URL=http://localhost:8989" \
  -e "DN_SONARR_0_API_KEY=kjsdkasjdaksdj" \
  golift/notifiarr
docker logs <container id from docker run>
```

### Nvidia GPU snapshots

GPU snapshots run `nvidia-smi` on the host. The client does **not** use the CUDA toolkit, so you do not install a CUDA toolkit version in the container.

1. Install NVIDIA drivers and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) on the **host**.
1. Use the CUDA image: `golift/notifiarr:cuda` (same on `ghcr.io/notifiarr/notifiarr`). Alpine `latest` is not recommended (`nvidia-smi` is a glibc binary). The plain `:ubuntu` image does not set `NVIDIA_VISIBLE_DEVICES`.
1. Pass the GPU into the container. Do not install CUDA inside the image.

Ubuntu 24.04 LTS and earlier, Unraid, and other hosts with `/var/run/utmp`:

```bash
docker run --name Notifiarr -h notifiarr --restart unless-stopped \
    --gpus all --privileged -p 5454:5454 \
    -v /path/to/notifiarrconfig/:/config \
    -v /etc/machine-id:/etc/machine-id \
    -v /var/run/utmp:/var/run/utmp \
    golift/notifiarr:cuda
```

Ubuntu 25.04 and later, including 26.04 LTS, and Debian 13:

```bash
docker run --name Notifiarr -h notifiarr --restart unless-stopped \
    --gpus all --privileged -p 5454:5454 \
    -v /path/to/notifiarrconfig/:/config \
    -v /etc/machine-id:/etc/machine-id \
    -v /run/systemd/sessions:/run/systemd/sessions:ro \
    golift/notifiarr:cuda
```

Compose equivalent: set `image: golift/notifiarr:cuda` and `gpus: all`. See the commented example in [`examples/compose.yml`](https://github.com/Notifiarr/notifiarr/blob/main/examples/compose.yml).

If an older `:cuda` image fails with `nvidia-container-cli: requirement error: unsatisfied condition: cuda>=...`, the host driver is older than that image's CUDA base. Current `:cuda` images are Ubuntu-based and do not set that constraint. Pull a new image.

## Home Assistant OS

!!! warning "Home Assistant OS Users"
    This is community provided. The Notifiarr developers have very little experience with Home Assistant OS.

[Home Assistant Addon](https://github.com/zanyraspi/home-assistant-addons),
the person to ask for help is `@ZanY` on the Notifiarr discord.
If they are no longer a member, try their Github.

## Proxmox

!!! warning "Proxmox Users"
    This is community provided. The Notifiarr developers have very little experience with Proxmox.

- [Proxmox Helper script](https://community-scripts.github.io/ProxmoxVE/scripts?id=notifiarr)

## UltraCC Seedbox

You can use the [install-local.sh](https://github.com/Notifiarr/notifiarr/blob/main/userscripts/install-local.sh)
script to install the Notifiarr client in your home folder on Linux. This works for seed boxes where you don't have root.

Have your Notifiarr API key ready and run this while SSH'd into your seed box.

```shell
curl -sSL https://raw.githubusercontent.com/Notifiarr/notifiarr/main/userscripts/install-local.sh | bash
```

- **Now you should be able to browse to `https://your-ultraseedbox-url/notifiarr`**
- Head to the [After Install](./afterInstall.md) page for next steps.

??? abstract "Manual installation instructions."
    <!-- markdownlint-disable MD046 -->
    **These are the instructions we had before the script above was created. Recommend using the script.**

    ### Install Client

    The outcome of these steps is that you make a new folder named `notifiarr` in your home folder,
    and it contains the `notifiarr` binary and `notifiarr.conf` config file. We're also adding a user-level
    systemd service unit file to your home folder, enabling it (so it starts when the server boots).

    When you finish here, head on over to the [After Install](./afterInstall.md) page for next steps.

    1. SSH into your Ultra Seedbox.
    1. In your home folder type `mkdir notifiarr`
    1. Type `cd notifiarr`
    1. On [Github](https://github.com/Notifiarr/notifiarr/releases) find the latest release asset labeled `notifiarr.amd64.linux.gz`,
        right click on that and click copy link.
    1. Download it; Back on your terminal type `wget '<paste link>'`
    1. Decompress it; Type `gzip -d notifiarr.amd64.linux.gz`
    1. Rename it; Type `mv notifiarr.amd64.linux notifiarr`
    1. Make it executable; Type `chmod +x notifiarr`
    1. Download config file; Type `wget -O notifiarr.conf https://raw.githubusercontent.com/Notifiarr/notifiarr/refs/heads/main/examples/notifiarr.conf.example`

    ### Install Service Unit

    1. Type `mkdir -p /home/$USER/.config/systemd/user`
    1. Type `cd /home/$USER/.config/systemd/user`
    1. Type `id` to see your username.
    1. Type `nano notifiarr.service`
        1. Copy and paste the following content.
        1. Replace `YOUR-API-KEY-FROM-NOTIFIARR.COM` with your API key.
        1. **Replace `$USER` with your username.**
        1. Press `ctrl+x` and then `y` to save the file and close the editor.
        [Nano cheatsheet](https://www.nano-editor.org/dist/latest/cheatsheet.html).

    ```ini
    # Systemd service unit for notifiarr.

    [Unit]
    Description=notifiarr - Official chat integration client for Notifiarr.com

    [Service]
    ExecStart=/home/$USER/notifiarr/notifiarr
    Restart=always
    RestartSec=10
    Type=simple
    WorkingDirectory=/home/$USER/notifiarr
    Environment=DN_API_KEY=YOUR-API-KEY-FROM-NOTIFIARR.COM
    Environment=DN_LOG_FILE=/home/$USER/notifiarr/app.log
    Environment=DN_HTTP_LOG=/home/$USER/notifiarr/http.log
    Environment=DN_DEBUG_LOG=/home/$USER/notifiarr/debug.log
    Environment=DN_SERVICES_LOG_FILE=/home/$USER/notifiarr/services.log
    Environment=DN_QUIET=true

    [Install]
    WantedBy=default.target
    ```

    ### Start Client

    Use these commands to control systemd. Systemd is what launches apps like notifiarr client.
    The `stop` and `restart` commands are not listed below, but you can use those too if you need them.

    1. Type `systemctl --user enable notifiarr` to make notifiarr auto-start.
    1. Type `systemctl --user start notifiarr` to start notifiarr now.
    1. Type `systemctl --user status notifiarr` to check if there are any errors.
    1. Type `systemctl --user daemon-reload` if you make changes to the above file (to re-load it).
    1. On your browser go to `http://your-ultraseedbox-url:5454`

    ### Configure Proxy

    Setting up the proxy is optional, but recommended so you can access the client like your other apps.

    1. Log into your Notifiarr client and change the base url to `/notifiarr` and save changes
    1. Go back to your ssh console
    1. Type `cd /home/$USER/.apps/nginx/proxy.d`
    1. Type `nano notifiarr.conf`
    1. Paste the following content without changing it.
        1. Press `ctrl+x` and then `y` to save the file and close the editor.
            [Nano cheatsheet](https://www.nano-editor.org/dist/latest/cheatsheet.html).

    ```nginx
    location /notifiarr {
        # <put proxy auth directives here> Optional:
        # proxy_set_header X-WebAuth-User $auth_user;
        proxy_set_header X-Forwarded-For $remote_addr;
        set $notifiarr http://127.0.0.1:5454;
        proxy_pass $notifiarr$request_uri;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
        proxy_set_header Host $host;
    }
    # Notifiarr Client
    location /notifiarr/api {
        proxy_set_header X-Forwarded-For $remote_addr;
        set $notifiarr http://127.0.0.1:5454;
        proxy_pass $notifiarr$request_uri;
    }
    ```

    1. Type `systemctl --user restart nginx`
    1. Now you should be able to browse to `https://your-ultraseedbox-url/notifiarr`
