# Quickstart

## Download

Choose `katzeminer-VERSION-linux-x86_64.tar.gz` or `katzeminer-VERSION-windows-x86_64.zip` from [Releases](https://github.com/katzeminer/katzeminer/releases). Check the release notes for your NVIDIA driver and GPU, then [verify the download](docs/faq.md#verify-downloads). Extract the whole archive and keep the kernels beside the executable.

## Start file

Edit `WALLET` with your PRL address and `WORKER` with your rig name in the start file for your [pool](docs/pools.md).

- **Linux** — from the extracted folder, run `./pearl/start-pearl-kryptex.sh` for Kryptex.
- **Windows** — edit `pearl\start-pearl-kryptex.bat` in a text editor, save it, then double-click it. The batch file keeps the window open when the miner exits.

## Command line

Replace `YOUR_PRL_WALLET` with your address and `rig1` with your worker name. Run from the extracted folder.

Linux:

```sh
./katzeminer -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_PRL_WALLET -w rig1
```

Windows PowerShell:

```powershell
.\katzeminer.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_PRL_WALLET -w rig1
```

## While it runs

Look for pool authorization, then accepted shares and a hashrate table in TH/s. Press Ctrl+C to stop cleanly. See [monitoring and logs](docs/api.md) or [troubleshooting](docs/faq.md).
