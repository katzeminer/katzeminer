# Options

## Essential

`run` is the default command. `devices` lists GPUs, `algorithms` lists algorithms and fees, `kernels` lists per GPU the semantic kernel profiles (`perf`, `eff`, `compat`) and variants `--gpu-kernel` can choose with the power range they were measured at (or `any limit` when uncalibrated for that card) and marks the one `auto` uses, `auto-benchmark` benchmarks OC profiles and kernels offline on your cards without a pool or wallet (`--duration`, `--warmup`, `--modes`, `--no-oc`, `--json`), and `setup` writes a configuration file interactively. Their SRBMiner-Multi spellings are `--list-devices`, `--list-algorithms` and `--setup`; `kernels` is also `--list-kernels` and `auto-benchmark` is also `--auto-benchmark`. The listing and benchmark commands accept `--json`.

Pearl SRBMiner-Multi command lines can use the same option names. Recognized options that do not apply, such as CPU options, are accepted with a warning. Flags that disable NVIDIA mining are rejected.

| Option | Aliases | Purpose |
|---|---|---|
| `-a, --algo <ALGO>` | `--algorithm`, `--algorithm-gpu`, `-ag` | Select `pearl` (also `pearlhash`, `prl`). |
| `-o, --url <URL>` | `--pool` | Use `host:port` (TLS detected), `stratum+tcp://` or `stratum+ssl://` (optional `?pin=SHA256`). Repeat or separate with `,` or `!` for failover. First is primary. |
| `-u, --user <LOGIN>` | `--wallet` | Wallet or full pool login. Separate per-pool values with `,` or `!`. |
| `-w, --worker <NAME>` | | Add a worker unless the login already contains `.` or `/`. Separate per-pool values with `,` or `!`. |
| `-p, --pass <PASS>` | `--password` | Pool password (default `x`). Separate per-pool values with `!` and escape literal `!` as `#!`. |
| `-c, --config <FILE>` | | Config file (default `katzeminer.conf` beside the executable). |
| `-h, --help` | | Show help (`-h` gives a summary). |
| `-V, --version` | | Print the version. |

### Configuration

Use command-line syntax in `katzeminer.conf`. Command-line values take precedence over environment variables, which take precedence over the file. The environment names use `KATZEMINER_` and uppercase option names with underscores (e.g. `KATZEMINER_WORKER`). Use `KATZEMINER_POOL` for the pool list.

## Pools and network

| Option | Aliases | Purpose |
|---|---|---|
| `--tls <LIST>` | | Force TLS per pool with comma-separated `true` or `false`. Default from the URL or detection. |
| `--job-timeout <SECS>` | | Reconnect after this long without a new job (default 1800 s, 0 off). |
| `--keepalive [<BOOL>]` | | Send a Pearl `mining.ping` after 20 s idle. Values `true` or `false` (default off, on when given without a value). |
| `--retries <N>` | `--give-up-limit` | Failed connection attempts per pool before switching (default 3). |
| `--retry-time <SECS>` | | Reconnect delay on the same pool (default 1 s, doubling up to 15 s). |
| `--failover-return <SECS>` | `--main-pool-reconnect` | Time on a backup before trying the primary (default 600 s, minimum 60 s, 0 to stay). |
| `--proxy <URL>` | | SOCKS5 proxy for all pools. Form `[socks5://][user:pass@]host:port`. |
| `--doh <MODE>` | `--dns-over-https` | DNS over HTTPS for pools. Values `off` (default), `on`, `strict`, `google` (0), `cloudflare` (1). |

## Devices and performance

| Option | Aliases | Purpose |
|---|---|---|
| `-d, --devices <LIST>` | `--device`, `--gpu-id` | Select `all`, indices such as `0,2`, PCI IDs such as `01:00.0`, or UUID prefixes such as `GPU-5f1c`. `!1` excludes GPU 1. Default is every supported GPU. |
| `-i, --intensity <LIST>` | `--gpu-intensity` | Intensity 1–100 per card in device order (0 default). Pearl slows down only below about 45. |
| `--gpu-kernel <LIST>` | | Kernel per card in device order: `auto` (default: calibrated kernel for the card model and active power limit, or automatic selection for the card's architecture and power budget), `perf` (high-performance kernel), `eff` (efficiency kernel), `compat` (compatibility fallback), or an exact variant name from `katzeminer kernels` (e.g. `perf-2,,auto`). Cards in one process can run different kernels (including mixed rigs). A value a card cannot use stops the start with exit code 2. The console shows each card's kernel at start, e.g. `[GPU0]   RTX 5090: kernel perf-4 (auto, 575 W)`. |
| `--yield-to-apps [<MODE>]` | | Pause when another app computes on a card. `off` (default), `auto` (default when given without a value, keeps VRAM), `auto-freevram` (frees and reloads VRAM). |
| `--yield-after <SECS>` | | Time another app must compute before yielding (default 0 s, immediately). |
| `--yield-hold <SECS>` | | Idle time before resuming after yielding (default 10 s). |
| `--yield-busy-pct <PCT>` | | Other app's SM load threshold for yielding, 1–100% (default 5%). |
| `--priority <N>` | `--miner-priority` | Process priority from 1 (lowest) to 5 (highest), default 3 (normal). |

## Reliability and logs

| Option | Aliases | Purpose |
|---|---|---|
| `--watchdog <MODE>` | `--disable-worker-watchdog`, `--disable-gpu-watchdog` for `off` | `on` (default) restarts failed cards and crashed miners. `exit` returns 42 when a reboot is needed. `off` disables the watchdog. |
| `--reboot-script <FILE>` | `--reboot-script-gpu-watchdog` | Run this script in place of a miner restart when a card or the miner fails. |
| `--startup-script <FILE>` | `--a0-oc-script` | Run a script once before mining starts. |
| `--max-rejects <N>` | `--max-rejected-shares` | Consecutive rejected shares before leaving the pool (default 50, or 15 with `--restart-on-rejects`, 0 off). |
| `--restart-on-rejects` | `--enable-restart-on-rejected` | Restart the miner when the `--max-rejects` threshold is reached. |
| `--max-no-response <N>` | `--max-no-submit-responses` | Consecutive unanswered share submissions before reconnecting (default 10, 0 off). |
| `--no-share-restart <SECS>` | `--max-no-share-sent` | Restart after this long without an accepted share (default 0, off). |
| `--temp-stop <LIST>` | `--gpu-off-temperature` | Pause at this core temperature in °C per card. |
| `--temp-resume <LIST>` | | Resume at this temperature in °C per card (default stop minus 15). |
| `--shutdown-temp <LIST>` | `--shutdown-temperature` | Shut down the computer when any card reaches its configured temperature in °C. |
| `--errors-alert <N>` | `--gpu-errors-alert` | Warn after this many invalid results on a card (default 0, off). |
| `--no-sensors` | `--gpu-sensors-disable` | Disable temperature, fan and power readings and thermal rules. |
| `--state-dir <DIR>` | | Directory for `state.json` (default beside the binary or in the per-user data directory). |
| `--log-file <FILE>` | | Also write console output to a file without colours. |
| `--log-mode <MODE>` | `--log-file-mode` | Handle an existing log with `truncate` (0, default), `append` (1) or `rotate` (2). |
| `--log-file-max-size <MB>` | | Rotate the log when it reaches this size in MB (minimum 1). The old file becomes `FILE.1`. |
| `--log-file-keep <N>` | | Keep 1–100 old files on rotation (default 5), named `FILE.1` through `FILE.N`. |
| `--verbose` | `--extended-log` | Log every job, connection step and share with latency, plus card state changes. |
| `--report-interval <SECS>` | | Seconds between console hashrate tables, 5–3600 (default 30). |
| `--title <TEXT>` | `--set-console-title` | Set the console window title. |
| `--background` | | Run without a console. Use `--log-file` for output. |
| `--forced-shutdown` | | Exit immediately on stop, skipping OC restore and pending shares. |

## API

| Option | Aliases | Purpose |
|---|---|---|
| `--api-bind <ADDR>` | `--api` | API address in `host:port` form (default `127.0.0.1:4068`, 0 off). |
| `--api-enable` | | Enable the read-only API (on by default). |
| `--api-port <PORT>` | | Set the API port on the `--api-bind` host. |
| `--api-token <TOKEN>` | | Enable `POST /control/*`. Use at least 12 characters and send `Authorization: Bearer TOKEN` on every control call. |
| `--api-allow-host <NAMES>` | | Host names the API answers besides IP addresses and `localhost`, comma-separated (e.g. `rig1.lan`). A request naming any other host gets HTTP 403, so a web page cannot read the API through its own DNS name. |
| `--rig-name <NAME>` | `--api-rig-name` | Name the rig in the API and console. |

## Overclocking

| Option | Aliases | Purpose |
|---|---|---|
| `--oc <LIST>` | | Per-card profile `auto`, `eco`, `max` or `stock` (default). |
| `--pl <LIST>` | `--gpu-plimit0` | Power limit per card in watts (e.g. `250`) or percent (e.g. `80%`). |
| `--core-offset <LIST>` | `--cclk`, `--gpu-coffset0` | Core clock offset per card in MHz. |
| `--mem-offset <LIST>` | `--mclk`, `--gpu-moffset0` | Memory clock offset per card in MHz. |
| `--lock-core <LIST>` | `--lock-cclk`, `--gpu-cclock0` | Fixed core clock per card in MHz (0 unlocks). |
| `--lock-mem <LIST>` | `--lock-mclk`, `--gpu-mclock0` | Fixed memory clock per card in MHz (0 unlocks). |
| `--fan <LIST>` | `--gpu-fan0` | Fixed fan speed per card, 0–100% (e.g. `70` or `70%`). |
| `--no-oc` | `--gpu-disable-oc` | Ignore all OC options and leave clocks, power and fans alone. |
| `--oc-reset` | `--gpu-reset-oc` | Reset clocks, power limit and automatic fans at start and exit. |
| `--oc-delay <SECS>` | | Wait 0–120 s after applying OC before mining (default 0). |
| `--oc-core-delayed` | `--oc-coffset-delayed` | Apply the core lock and offset after mining starts, waiting `--oc-delay` (default 3 s in this mode). |
| `--default-oc <stock>` | | Apply pre-miner settings while paused. The other `--default-*` options override those settings. Without any `--default-*` option, a pause keeps the mining settings. |
| `--default-pl <LIST>` | | Paused power limit per card in watts or percent. |
| `--default-core-offset <LIST>` | | Paused core clock offset per card in MHz. |
| `--default-mem-offset <LIST>` | | Paused memory clock offset per card in MHz. |
| `--default-lock-core <LIST>` | | Paused fixed core clock per card in MHz (0 unlocks). |
| `--default-lock-mem <LIST>` | | Paused fixed memory clock per card in MHz (0 unlocks). |
| `--default-fan <LIST>` | | Paused fixed fan speed per card, 0–100%. |
| `--pause-tune <SECS>` | | Wait 0–120 s before resuming after restoring mining settings (default 0). |
