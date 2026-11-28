# Pools and connections

## Launch pools

| Pool | URL (`-o`) | Login sent to pool |
|---|---|---|
| Kryptex | `stratum+ssl://prl.kryptex.network:8048` | `wallet/worker` |
| HeroMiners | `stratum+ssl://de.pearl.herominers.com:1200` | `wallet.worker` |
| LuckyPool | `stratum+tcp://pearl-eu1.luckypool.io:3360` | `wallet.worker` |
| Suprnova | `stratum+ssl://prl.suprnova.cc:3374` | `wallet.worker` |

Give the wallet to `-u` and the rig name to `-w`. The miner selects the separator for each pool. A login that already contains `.` or `/` is sent as given. The password defaults to `x`.

## Failover

Repeat `-o` or give it one quoted list separated by `,` or `!`. The first pool is primary. Wallets and workers can be single values shared by all pools or lists in the same order. Use `!` for password lists and `#!` for a literal `!` in a password.

After `--retries` failed connection attempts, the miner moves to the next pool. Each failed visit starts a separate cooldown for that pool. Its base wait starts at 5 s and doubles to a 600 s cap, with jitter applied. The first accepted share or three minutes of a working session resets the cooldown. On a backup, the miner tries the primary again after `--failover-return` seconds (600 by default, 0 to stay).

## Network options

- Use the full URL to select TCP or TLS. For a bare `host:port`, the miner detects TLS. Use `--tls` to override it per pool.
- `--proxy` uses a SOCKS5 proxy for pool connections. A failed proxy leaves the connection down.
- `--doh` enables DNS over HTTPS for pool names. Use `strict` to require it and prevent fallback to system DNS.
- `--keepalive` sends `mining.ping` after 20 seconds without traffic. It is off by default.
