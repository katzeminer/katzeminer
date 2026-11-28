# FAQ

## No shares yet

Check that the pool authorized your login and sent a job. If the hashrate is above zero, it can take time to find a share at the pool's difficulty. If the pool refuses your login, check the PRL address and [worker separator](pools.md).

## GPU numbers look wrong

KatzeMiner uses `nvidia-smi` GPU indices. Run `katzeminer devices` to see the indices and PCI bus IDs. Use `-d` to select cards by index or PCI bus ID.

## The pool reports a ban

Read the pool's reason in the log. Check your login and share errors, then follow the pool's instructions. A configured backup lets the miner switch pools after repeated connection failures.

## An option was ignored or rejected

Recognized SRBMiner-Multi options that do not apply produce an `ignored` warning. An unknown flag produces an argument error. Check the spelling and aliases in [Options](options.md).

## Verify downloads

Use the release's public minisign key to verify the signature `SHA256SUMS.minisig` on `SHA256SUMS`. Compare your archive's SHA-256 hash with its entry in the verified file. The key is:

```text
RWSVT6EwaDgfXaS0RgkPvpb8wcDdpeWPQD26CmUA6nubG7st1fRdgUyy
```

For example: `minisign -Vm SHA256SUMS -P RWSVT6EwaDgfXaS0RgkPvpb8wcDdpeWPQD26CmUA6nubG7st1fRdgUyy`.

## Which kernel does my card use?

The console prints it per card at start, for example `[GPU0]   RTX 5090: kernel perf-4 (auto, 575 W)`; `/summary` has it as `kernel` per GPU. `katzeminer kernels` lists the profiles (`perf`, `eff`, `compat`) and variants `--gpu-kernel` can choose for each card. Leave `--gpu-kernel` at `auto` unless you want to pin a specific profile or variant, or run `katzeminer auto-benchmark` to compare them on your cards.
