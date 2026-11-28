# Reliability

## Watchdog and restarts

The watchdog is on by default. Failed cards can restart individually. The watchdog restarts a crashed or unresponsive miner and exits with code **43** when its restart budget is exhausted (five restarts in ten minutes). Use `--watchdog exit` to return code **42** when a stuck driver needs a reboot, or `--watchdog off` to disable the watchdog.

A planned restart asked with `POST /control/restart` (code 76) is not a failure and uses no restart budget.

Exit codes of `katzeminer` (what a mining OS or a service manager sees):

| Code | Meaning |
|---|---|
| 0 | Stopped normally (Ctrl+C or a stop signal) |
| 1 | Stopped by an error the console names (no restart could help) |
| 2 | A command-line or configuration value is wrong; nothing was started |
| 3 | Every card stopped because its results were rejected by the verifier (a card stops alone after a few, the others keep mining); try another kernel with `--gpu-kernel`, check the overclock, or report it |
| 42 | `--watchdog exit`: a card or driver is stuck and the machine needs a reboot |
| 43 | The watchdog's restart budget is used up (five restarts in ten minutes) |

Codes 75 and 76 pass between the watchdog and the miner process it runs (a stall-guard restart or a restart over the API): the watchdog starts the miner again and never exits with them. With `--watchdog off` neither happens.

Use `--startup-script FILE` to run a script once before mining on each start, including after a restart. The script receives `KATZEMINER_ALGO=pearl` and `KATZEMINER_GPUS`, a comma-separated list of selected GPU indices in `nvidia-smi` numbering.

## Temperature pause

Set `--temp-stop` in °C to pause a GPU after five seconds at the threshold or above. It resumes after ten seconds at or below `--temp-resume` (default 15°C below the stop threshold). With `--no-sensors` the thermal rules are off.

## Kernel per card

KatzeMiner picks each card's kernel by itself: the kernel measured for the card and its active power limit when calibrated, otherwise an automatic selection for the card's architecture and power budget. It prints it at start, for example `[GPU0]   RTX 5090: kernel perf-4 (auto, 575 W)` (the watts are the card's active power limit). Before that, each card says `preparing kernel …`: a Pearl kernel checks itself on the card before it mines, which takes up to about 30 s (15 s on an RTX 5080, about 25 s on an RTX 5060 Ti); all cards of a rig do this at the same time, so a rig with many cards does not take longer. Shares start after that; the miner's watchdog does not count this time as a stall. `katzeminer kernels` lists the semantic kernel profiles and specific variants each card can use. To choose one, pass `--gpu-kernel` with one value per card in device order: `auto` (default), `perf` (performance), `eff` (efficiency), `compat` (compatibility fallback), or an exact variant name from `katzeminer kernels` (such as `perf-2` or `eff-2`). Cards in the same process can run different kernels (for example on a mixed rig with Ada and Blackwell GPUs). A value a card cannot use stops the start with exit code 2.
