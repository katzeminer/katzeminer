# Install on Windows

## Requirements

- Windows 10 or 11, x86_64.
- An NVIDIA driver of the 580 branch or newer. The miner checks it at start and says what to update.
- A PRL wallet address and a [pool](pools.md).

## Install

1. [Verify the download](faq.md#verify-downloads), then unzip `katzeminer-VERSION-windows-x86_64.zip` into a folder of your own, for example `C:\katzeminer`. Keep the whole folder together: the kernels sit beside `katzeminer.exe`.
2. If your antivirus quarantines the files, add the folder to its exclusions. Miners are often flagged by default.

## Start

Open `pearl\start-pearl-kryptex.bat` in Notepad, set `WALLET=` and `WORKER=`, save it and double-click it. The batch file refuses an empty or placeholder wallet and keeps the window open when the miner exits, so you can read the message.

Files for the other launch pools are in the same folder. Or use PowerShell from the extracted folder:

```powershell
.\katzeminer.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Look for pool authorization, then accepted shares and a hashrate table in TH/s. Press Ctrl+C to stop cleanly.

## Check your cards first

```powershell
.\katzeminer.exe devices
```

lists the cards with their indices and PCI bus IDs; select some with `-d`.

## Overclocking

Run the start file as Administrator to let the miner change clocks. Without it the miner still tries power and fan settings. `--oc auto` goes on the `set "OC="` line of the start file. Calibrated settings per card are in `pearl\OVERCLOCKING.txt`. See [Overclocking](overclocking.md).

## Start with Windows

Create a Task Scheduler task that runs the start file at logon with highest privileges. Keep the state directory (`--state-dir`) on a local disk and keep it across upgrades: the [devfee](devfee.md) accounting lives there.

## Next

[Pools](pools.md) · [Options](options.md) · [API](api.md) · [FAQ](faq.md)
