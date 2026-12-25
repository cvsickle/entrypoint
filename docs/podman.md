# Podman: Rootless and Rootful

Entrypoint ships Podman in both modes. Most hosts use rootless Podman. Some hosts need rootful Podman, usually for containers that need privileged access, host networking, or ports below 1024. This document covers how the two modes differ and how to switch a host from rootless to rootful.

## Rootless vs. Rootful

| | Rootless (default) | Rootful |
| --- | --- | --- |
| Runs as | Your user | `root` |
| Container storage | `~/.local/share/containers/` | `/var/lib/containers/` |
| Restart at boot | User `podman-restart.service` (needs linger) | System `podman-restart.service` |
| API socket | `$XDG_RUNTIME_DIR/podman/podman.sock` (user `podman.socket`) | `/run/podman/podman.sock` (system `podman.socket`) |
| Lists containers with | `podman ps` | `sudo podman ps` |

Rootless and rootful containers are completely separate. A container created with one mode is not visible to the other, and it is not migrated when you switch.

## How Restart at Boot Works

`podman-restart.service` starts every container whose restart policy is `always` or `unless-stopped`. Containers with `no` or `on-failure` are not started by this service.

- For rootless containers, the **user** unit is used. It only runs for a user whose lingering is enabled, which Entrypoint does through `entrypoint-enable-linger.service`.
- For rootful containers, the **system** unit is used. It must be enabled under the system scope.

Both scopes are enabled on every Entrypoint host, so either mode restarts its own containers. A unit with no matching containers does nothing.

## Check the Current Mode

```bash
# Rootless containers (run as your user)
podman ps -a

# Rootful containers (run as root)
sudo podman ps -a

# Restart policy for each container
sudo podman inspect -f '{{.Name}} {{.HostConfig.RestartPolicy.Name}}' $(sudo podman ps -aq)

# Is the boot service enabled for each scope?
systemctl is-enabled podman-restart.service
sudo systemctl is-enabled podman-restart.service
```

## Switch from Rootless to Rootful

Containers are not moved between modes. You recreate them under root. Keep the same images, volumes, and compose files.

1. **Record the existing setup.** Save each container's configuration before you change anything:

   ```bash
   podman ps -a --format '{{.Names}} {{.Image}}'
   podman inspect $(podman ps -aq) > ~/podman-rootless-backup.json
   ```

   Keep any `compose.yml` or `docker-compose.yml` files in a known location.

2. **Stop the rootless containers:**

   ```bash
   podman stop -a
   ```

3. **Recreate the containers as root.** Either run `sudo podman compose up -d` from the directory that holds your compose file, or recreate each container with `sudo podman run`. Set a restart policy on every container so it comes back after a reboot:

   ```bash
   sudo podman run -d --name example --restart=unless-stopped <image>
   ```

   Use `unless-stopped` or `always`. Containers with `no` or `on-failure` will not start at boot.

4. **Confirm the rootful boot service is enabled.** Entrypoint enables it on every host, so this should already report `enabled`. If it does not, the image may not have been updated yet:

   ```bash
   sudo systemctl is-enabled podman-restart.service
   sudo systemctl is-enabled podman.socket
   ```

   To enable them manually on this host:

   ```bash
   sudo systemctl enable --now podman-restart.service podman.socket
   ```

5. **Docker-compatible tools** (`docker`, `docker-compose`) installed by `podman-docker` use the rootful socket at `/run/podman/podman.sock` when run with `sudo`.

6. **Optional: remove the rootless containers and their storage** once the rootful containers are confirmed working:

   ```bash
   podman rm -a
   podman rmi -a
   ```

7. **Reboot and verify:**

   ```bash
   sudo systemctl reboot
   # After the reboot
   sudo podman ps
   ```

   Every container with a restart policy should be running.

## Disable Rootful Podman on a Running System

Use these steps to move a host back to rootless Podman. Rootful containers are not moved, so recreate them as your user afterward. Rootless containers are not affected by these steps.

1. **Record the rootful containers.** Save their configuration before removing anything:

   ```bash
   sudo podman ps -a --format '{{.Names}} {{.Image}}'
   sudo podman inspect $(sudo podman ps -aq) > ~/podman-rootful-backup.json
   ```

2. **Disable the system units.** Disabling them first keeps the boot service from starting containers again:

   ```bash
   sudo systemctl disable --now podman-restart.service podman.socket
   ```

   This does not change the user units, so rootless containers still restart at boot.

3. **Stop the rootful containers:**

   ```bash
   sudo podman stop -a
   ```

4. **Optional: remove the rootful containers and their storage** once the rootless containers are confirmed working:

   ```bash
   sudo podman rm -a
   sudo podman rmi -a
   ```

5. **Recreate the containers as your user,** using the same images, volumes, and compose files. Set `--restart=unless-stopped` or `--restart=always` on each container:

   ```bash
   podman run -d --name example --restart=unless-stopped <image>
   ```

6. **Reboot and verify:**

   ```bash
   sudo systemctl reboot
   # After the reboot
   podman ps
   systemctl --user is-enabled podman-restart.service
   ```

Notes:

- The disable is stored in `/etc`, so it survives image updates. The system units stay disabled until you enable them again.
- Once disabled, `sudo docker` and other tools that use `/run/podman/podman.sock` stop working. Use the rootless socket instead.
- To return to rootful later, follow [Switch from Rootless to Rootful](#switch-from-rootless-to-rootful).

## Troubleshooting

- **Containers are missing after a reboot.** Check that the restart policy is `always` or `unless-stopped`, and that `sudo systemctl is-enabled podman-restart.service` reports `enabled`. Read the boot logs with `sudo journalctl -b -u podman-restart.service`.
- **`podman ps` shows nothing, but containers are running.** They are rootful. Use `sudo podman ps`.
- **A rootless container fails with `setrlimit RLIMIT_NPROC: Operation not permitted`.** The container saved a process limit higher than your user's current one. Entrypoint pins the user limit to 1048576 to prevent this. Check it with `systemd-run --user --wait --pipe -q grep processes /proc/self/limits`.
- **The user `podman-restart.service` is active, but a container is stopped.** The unit does not fail when a container fails to start. Read the errors with `journalctl --user -b -u podman-restart.service`.
- **`docker` commands fail.** For rootful Podman, the socket is `/run/podman/podman.sock`, and `podman.socket` must be enabled under the system scope. Run Docker-compatible commands with `sudo`. The `DOCKER_HOST` value set by `files/system/etc/profile.d/entrypoint-podman.sh` only points at the rootless socket and is not used by root.
- **`ls: cannot access '/run/podman/podman.sock': Permission denied`.** This is expected for a non-root user. The rootful socket is owned by `root:root` with mode `660`. Use `sudo` to inspect it.

### Verify Rootful Podman

Run these after a reboot. Expected results are listed under each command.

```bash
# Units enabled and running
systemctl is-enabled podman-restart.service podman.socket
systemctl is-active podman-restart.service podman.socket

# Socket exists (requires sudo)
sudo ls -l /run/podman/podman.sock

# Containers and their state
sudo podman ps -a --format '{{.Names}}\t{{.Status}}\t{{.Image}}'

# Restart policy of each container
sudo podman inspect -f '{{.Name}} {{.HostConfig.RestartPolicy.Name}}' $(sudo podman ps -aq)

# Boot service log for this boot
sudo journalctl -b -u podman-restart.service --no-pager

# When each service and container last started
sudo systemctl show podman-restart.service -p ActiveEnterTimestamp -p InactiveEnterTimestamp
sudo podman inspect -f '{{.Name}} {{.State.StartedAt}}' $(sudo podman ps -aq)
uptime -s
```

Expected results:

- `is-enabled` prints `enabled` for both units. `is-active` prints `active` for both.
- The socket is `srw-rw----` owned by `root root`.
- Containers with a restart policy show `Up`.
- Each restart policy is `always` or `unless-stopped`.
- `podman-restart.service` is a oneshot, so it shows `active (exited)`, not `active (running)`.
- The journal may be empty. Use `ActiveEnterTimestamp` instead. It should fall shortly after the boot time from `uptime -s`.
- Containers started after the boot time have a `StartedAt` close to `uptime -s`. A container that started before the boot time was not restarted by the boot service.

### Verify Rootless Podman

Run these as your user after a reboot.

```bash
# Linger must be enabled so user units run at boot without a login
loginctl show-user "$USER" -p Linger

# Units enabled and running
systemctl --user is-enabled podman-restart.service podman.socket
systemctl --user is-active podman-restart.service podman.socket

# Socket exists
ls -l "$XDG_RUNTIME_DIR/podman/podman.sock"

# Containers and their state
podman ps -a --format '{{.Names}}\t{{.Status}}\t{{.Image}}'

# Restart policy of each container
podman inspect -f '{{.Name}} {{.HostConfig.RestartPolicy.Name}}' $(podman ps -aq)

# Boot service log for this boot
journalctl --user -b -u podman-restart.service --no-pager
```

Expected results:

- `Linger=yes`.
- `is-enabled` prints `enabled` for both units. `is-active` prints `active` for both.
- The socket is `srw-rw----` owned by your user.
- Rootless containers with a restart policy show `Up`.
- If there are no rootless containers, `podman ps -a` prints nothing and `podman inspect` reports `no names or ids specified`. This is expected when all containers are rootful.

If `Linger=no`, run `sudo loginctl enable-linger $USER`, or check `systemctl status entrypoint-enable-linger.service`.
