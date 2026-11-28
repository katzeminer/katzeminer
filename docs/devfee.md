# Developer fee

KatzeMiner allocates **1%** of Pearl mining work to the developer fee. Short windows switch work to a separate connection while your pool session stays open.

Normal windows occur about once an hour. On a new installation, the first window waits for at least ten minutes of mining. Short runs can end before a fee window. Unpaid work is saved in `state.json` and settled in later runs. Keep the state directory writable, on a local disk (one directory shared by several machines over the network is not supported for the fee state), and preserve it across upgrades. Catch-up is capped at 3% of any hour. The fee is a ceiling: over the life of an installation it never takes more than 1% of the mining work; a debt too small for a window carries to a later run, and a window that settles fee time carried from earlier runs says so in its log line.

If fee destinations are unreachable, installations that paid within the last seven days get a grace period of up to 24 hours, as long as the unpaid fee stays below one day's worth. Outside that grace period the cards keep computing during the scheduled window and work from the window is withheld from your pool.

Look for `[devfee]` in the console or the fee percentage in [`/summary`](api.md).

The hashrate shown includes the time spent in fee windows (the cards keep hashing); share counts show your shares only. Every release archive carries `DEVFEE.txt` with these rules and what the miner sends for the fee.
