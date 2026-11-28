# Install on Linux

## Requirements

- Linux x86_64 with glibc 2.31 or newer (Ubuntu 20.04 and later, HiveOS 0.6 and later).
- An NVIDIA driver of the 580 branch or newer. The miner checks it at start and names the update command if it is too old.
- A PRL wallet address and a [pool](pools.md).

## Install

```sh
tar xf katzeminer-*-linux-x86_64.tar.gz
cd katzeminer
```

Keep the whole folder together: the kernels sit beside the executable. [Verify the download](faq.md#verify-downloads) first.

## Start

Run from the extracted folder. Replace `YOUR_WALLET` with your address and `rig1` with a worker name:

```sh
./katzeminer -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET/rig1
```

Or edit `WALLET=` and `WORKER=` in a start file and run it. Start files are in the `pearl/` folder, one per launch pool, for example:

```sh
./pearl/start-pearl-kryptex.sh
```

Start files work from any directory. They leave overclocking off until you put `--oc auto` on the `OC=""` line.

Look for pool authorization, then accepted shares and a hashrate table in TH/s. Press Ctrl+C to stop cleanly.

## Check your cards first

```sh
./katzeminer devices
```

lists the cards with their indices and PCI bus IDs; select some with `-d`.

## Overclocking

Changing clocks needs root. Without it the miner still tries power and fan settings, and the `tuning:` line at start says what is available. See [Overclocking](overclocking.md).

## Run as a service

Use a systemd unit with the same command line and `Restart=on-failure`. Exit code 0 is a normal stop, 2 a wrong option, 43 a used-up restart budget; the full list is in the [user guide](guide.md#watchdog-and-restarts). Keep the state directory (`--state-dir`) on a local disk and keep it across upgrades: the [devfee](devfee.md) accounting lives there.

## Next

[Pools](pools.md) · [Options](options.md) · [API](api.md) · [FAQ](faq.md)
