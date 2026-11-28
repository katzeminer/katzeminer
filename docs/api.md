# Monitoring

## HTTP API

The API listens on `127.0.0.1:4068` by default. Set `--api-bind HOST:PORT` to change the address or `--api-bind 0` to turn it off.

| Request | Result |
|---|---|
| `GET /summary` | Rig and GPU stats, share counts, pool and fee. Hashrates are integers in H/s. |
| `GET /mmpos` | mmpOS stats. Hashrates are in TH/s (`"units": "ths"`). |
| `POST /control/pause` | Pause all cards or select one with `?gpu=N`. Add `free_vram=true` to release its mining memory. |
| `POST /control/resume` | Resume cards paused through the API. Use `?gpu=N` to select one. |
| `POST /control/restart` | Restart through the watchdog. Returns HTTP 409 when the watchdog is off. |

Use a `device_id` from `/summary` as `N`. Control is off by default. Enable it with `--api-token TOKEN` (at least 12 characters) and send `Authorization: Bearer TOKEN` with each control request.

Each GPU in `/summary` has `kernel`: `{"alias": "perf-4", "mode": "auto", "power_w": 575, "limit_w": 575, "point_w": 575}`. `alias` is the kernel name (`null` when the build reports none), `mode` is `auto` or `manual` (chosen with `--gpu-kernel`), `power_w` and `limit_w` are the card's power limit when the kernel was chosen (the watts the console shows), and `point_w` is the power setting of the measurement that picked the kernel (`null` when it was picked automatically without a model calibration). `point_w` can be above your limit: a kernel is picked when the power it drew in that measurement fits your limit, so a card limited to 499 W may run the kernel measured at the 575 W setting, where it drew 499 W. The miner never changes the limit for it. `kernel` is `null` until the card's kernel is loaded, and stays `null` when none could be loaded. `/mmpos` lists the same object per card in `kernel`; the HiveOS stats add the kernel name to the version field.

`/summary` has the developer fee in `devfee`: `{"percent": 1.0, "state": "idle", "window": false}`. `percent` is the fee in force, `state` what the fee is doing now (`idle` between windows, `prewarm` while the fee connection is prepared, `mining` in a window, `owed` a window whose work goes to no pool because no fee destination could be reached after the grace period, `postponed` while the miner retries an unreachable fee destination during its grace; `null` before the fee starts) and `window` is `true` while a fee window is open (`mining` or `owed`); between windows a run reads `idle`, and `prewarm` in the minute before one. The share counters of `/summary` and the console are your shares only: shares found in a fee window are not counted there, so they stay still during a window. See DEVFEE.txt in the release archive.

## Console and logs

Console event lines use UTC timestamps `[HH:MM:SSZ]`. The hashrate table shows TH/s every 30 seconds by default. Set `--report-interval` to 5–3600 seconds.

The `A/R/S` column counts accepted, rejected and stale shares. `+N?` after it counts shares the pool never answered (no reply within two minutes, a lost connection, or a stop): the pool may still have credited them. When a pool answers such a share later on the same connection, the share moves from `+N?` to its answer and its share line says `late answer`.

`--log-file FILE` copies console output to a file without colours. Set `--log-mode` to `truncate` (0, default), `append` (1) or `rotate` (2). Use `--log-file-max-size MB` to rotate at a size limit and `--log-file-keep N` to retain up to N old files (default 5, named `FILE.1` through `FILE.N`).
