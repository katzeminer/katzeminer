# Docker

## Requirements

- Linux with Docker and the NVIDIA Container Toolkit (`--gpus all` must work).
- An NVIDIA driver of the 580 branch or newer on the host.

## Run

```sh
docker run --gpus all -p 127.0.0.1:4068:4068 -v katzeminer-state:/var/lib/katzeminer \
  ghcr.io/katzeminer/katzeminer:VERSION \
  -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET/rig1
```

Replace `VERSION` with a release number, `YOUR_WALLET` with your address and `rig1` with a worker name. The arguments after the image are the miner's own [options](options.md).

## What the image does

- Runs as a normal user (UID 10001), not root.
- Listens for the [API](api.md) on port 4068 inside the container; publish it on `127.0.0.1` as above unless you mean to expose it.
- Keeps the state file in `/var/lib/katzeminer`. Use a named volume as above and keep it across upgrades: the [devfee](devfee.md) accounting lives there. For a bind mount, make it writable by UID 10001 (`chown 10001 DIR`).
- Has a health check (`katzeminer health`), so `docker ps` shows whether the miner is up.

## Overclocking and other options

| You want | Add |
|---|---|
| Overclocking (`--oc`, `--pl`, clock locks) | `--privileged --user 0` |
| `--yield-to-apps` | `--pid=host` |

Without them the miner cannot change clocks; the `tuning:` line at start reports what it can do.

## Stop and update

`docker stop` sends a stop signal and the miner exits cleanly. To update, pull the new tag and start the container again with the same volume.
