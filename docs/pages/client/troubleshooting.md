---
# When this page gets too long, set this to 1.
toc_depth: 2
---
# Client Troubleshooting

- Find help on [Notifiarr's Discord](http://notifiarr.com/discord) (preferred).
- Or [Go Lift](https://golift.io/discord) if you want to chat about the client *code*.

Find tips for common problems on this page.

## Tmp not found

<a id="tmp-folder-not-found"></a>

Corruption checks require a temp folder to write the db file. This may be a couple hundred megabytes or more.
Set the `TMPDIR` environment variable to a writable path, or mount `/tmp` to resolve the error.

## Unraid: Execution error / Bad parameter

Starting the container on Unraid shows an **Execution error** dialog that says **Bad parameter**.
That dialog is generic and does not name the cause. Get the real error first:

1. Open the *Docker* tab, click the container, and choose *Edit*. Click *Apply* and read the output.
   Unraid prints the full `docker run` command and Docker's error text there.
1. Or run `docker start Notifiarr` in the Unraid terminal. Use your container's name.

Then match the error:

| Error text | Fix |
| --- | --- |
| `exec: "/init": permission denied` (or any `permission denied`) | Someone ran *New Permissions* on `appdata` instead of *Docker Safe New Perms*. Stop Docker, rebuild the Docker directory or restore `appdata` from backup, then reinstall from *Apps > Previous Apps*. |
| Same dialog, no `docker run` error, and other containers fail too | Docker's state or `docker.img` is damaged. Delete `/mnt/user/system/docker/installed/` or recreate `docker.img` (*Settings > Docker*), then reinstall from *Apps > Previous Apps*. |

Template items to check while you are in the editor:

- *Extra Parameters* should only hold `-h notifiarr`. Any other value is passed straight to `docker run`, and its error shows in the output above.
- Keep the `/config` path and `/etc/machine-id` mappings from the template. See [Install](install.md).

Sources: [Unraid Docker troubleshooting](https://docs.unraid.net/unraid-os/troubleshooting/common-issues/docker-troubleshooting/),
Unraid forum threads [177037](https://forums.unraid.net/topic/177037-completely-screwed-up-ran-new-permissions-on-every-share-including-appdata-now-no-containers-work-with-execution-error-bad-parameter-message/)
and [131566](https://forums.unraid.net/topic/131566-docker-container-starting-problem-error-execution-error-bad-parameter/).

## Docker will not start: `/var/run/utmp`

<a id="docker-will-not-start-varrunutmp"></a>

Ubuntu 25.04 and later, including 26.04 LTS, and Debian 13 no longer create `/run/utmp`.
Older Notifiarr Docker examples bind-mount `/var/run/utmp` so snapshots can count logged-in users.
When that host path is missing, Docker creates a directory in its place. The container then fails with a file or directory mount error. Creating the file by hand works until the next reboot, because `/run` is a temporary filesystem.

1. Remove the `/var/run/utmp` volume mapping from the container or compose file.
1. Stop the container. If Docker already created a directory at `/run/utmp` or `/var/run/utmp`, remove that directory:

    ```bash
    ls -ld /run/utmp /var/run/utmp
    # If the path is a directory:
    sudo rmdir /run/utmp
    ```

1. Recreate the container.

Snapshots hide the user count when neither utmp nor logind session files are available.
On Ubuntu 25.04 and later, including 26.04 LTS, and Debian 13, mount `/run/systemd/sessions` read-only to restore Docker user counts. This needs a client newer than v0.11.0.
On Ubuntu 24.04 LTS and earlier, Unraid, and other hosts where `/var/run/utmp` is still a file, that mapping restores the count.

## Duplicate Clients

If you have duplicate clients on the website:

1. Make sure your client has a [static hostname](afterInstall.md#hostname).
1. Then [see these instructions](../website/clientConfig.md#resolving-duplicate-clients)
    to remove the duplicates.

## Gibberish Config File

Once you click save in the Web UI, the config file is compressed.
It will look like gibberish when you try to edit it.
In the rare case the UI is not accessible and the conf file must be edited,
you will need to decompress the file with `bzcat` prior to making your edits.
Example:

```bash
bzcat /path/to/notifiarr.conf > /output/path/to/notifiarr_decomp.conf
# or
mv /path/to/notifiarr.conf /path/to/notifiarr.conf.bz
bunzip2 /path/to/notifiarr.conf.bz
```

## Clearing Logs

- To `clear` logs to make troubleshooting easier: stop the client
  and rename/remove the log file(s), then restart the client.
- If you have not previously enabled debug logs you do not need to clear anything.

## Forgotten Passwords

!!! warning "Resetting replaces your local password"
    `--reset` generates a new random password for the `admin` user and saves it, encrypted, as `ui_password` in the config file. It makes a backup of the config file first.
    It also blanks the `ssl_cert_file` and `ssl_key_file` settings, so re-add them afterward if you use built-in SSL.
    You only need a reset if you cannot log in with your Notifiarr.com email and password.

!!! tip "Try your Notifiarr.com login first"
    The Web UI also accepts your **Notifiarr.com email address and password**.
    If that works, skip the reset and set a local password on the *Trust Profile* page.

### Fresh Installs

!!! note "No local password on a new install"
    A new config file leaves `ui_password` empty. When it is unset, log in with your **Notifiarr.com username or email address, and your Notifiarr.com password**.

### Reset the Password

!!! danger "Run the reset as the user that owns the config file"
    The reset rewrites the config file. Add `-c /path/to/notifiarr.conf` if the file is not in the default location.

!!! info "Reset on Linux & FreeBSD"
    1. Run `notifiarr --reset`.
    1. Find the line `New 'admin' user password: <password>` in the output and copy the password.
    1. Restart the client: `systemctl restart notifiarr`.
    1. Open the Web UI and log in with username `admin` and the copied password.

!!! info "Reset on Windows"
    1. Open a terminal in the install folder and run `notifiarr.exe --reset`.
    1. Find the line `New 'admin' user password: <password>` in the output and copy the password.
    1. Restart the application.
    1. Open the Web UI and log in with username `admin` and the copied password.

!!! info "Reset on Docker & Unraid"
    1. In your host terminal (console or ssh), with the container running, run `docker exec Notifiarr /notifiarr --reset`.
       If your container is named `notifiarr`, use the lowercase name.
    1. Find the line `New 'admin' user password: <password>` in the output and copy the password.
    1. Reload the client: `docker kill --signal=HUP Notifiarr`.
    1. Open the Web UI and log in with username `admin` and the copied password.

After a successful reset the command prints `Writing Config File: <path>` and exits.
The Web UI shows no message about the reset.
If you still cannot log in, restart the client (or the container).
The reload (restart, or `HUP` on Docker) is what makes the client read the new password from the config file.

### Change the Reset Password

The generated `admin` password is random. Once you're logged in, change it to something you'll remember so you don't have to reset again:

1. Click your username in the bottom-left of the Web UI menu.
1. Open the *Trust Profile* page.
1. Enter the current (reset) password, set a new password of at least 9 characters, and save. You can also configure an auth proxy header here instead.

See [Set a password](afterInstall.md#set-a-password) for more detail.

## Useful CLI Flags

The Notifiarr client binary accepts several command-line flags useful for debugging:

- `--ps`: Print the system process list. Helpful when creating Process health checks to see exact process names.
- `--curl <url>`: GET a URL and display response headers and payload. Useful for testing connectivity to app instances. Use `--header "Key: Value"` to add request headers.
- `--fortune`: Print a random fortune and exit. It does not read your config file.
- `--version`: Print the full version string and exit.
- `-v`: Print the short version string and exit.
- `--write <path>` / `-w <path>`: Write a config file to the specified path. Pass `example` or `---` to write a fresh default-template config to `<config path>.new` next to your existing config. The client never overwrites an existing config file.
- `--config <path>` / `-c <path>`: Specify the config file path. Can also be set with the `DN_CONFIG_FILE` environment variable.
- `--extraconfig <path>` / `-e <path>`: Load additional config files. Can be specified multiple times.
- `--prefix <prefix>` / `-p <prefix>`: Change the environment variable prefix (default: `DN`).
- `--apthook`: Process a payload from a dpkg pre-install hook (Linux only). The deb package installs an apt hook that calls this flag; it does nothing unless `apt = true` is set in the config file. You do not run it by hand.

## Config File Compression

When you save the configuration from the Web UI, the config file is bzip2 compressed.
Set the `DN_ENCODE_CONFIG_FILE` environment variable to `false` to keep the config file
in plain text. See the [Gibberish Config File](#gibberish-config-file) section for
decompression instructions.
