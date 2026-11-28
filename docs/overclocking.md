# Overclocking

KatzeMiner leaves GPU settings alone by default. Tuning requires root on Linux. Run as Administrator on Windows to change clocks. Without Administrator access the miner can still try power and fan settings. The startup `tuning:` line reports available access.

- Use `--oc auto` for a balanced profile, `eco` for efficiency, `max` for speed or `stock` for the default. Calibrated settings for tested GPUs are in `pearl/OVERCLOCKING.md` (Windows: `pearl\OVERCLOCKING.txt`); uncalibrated GPUs use a conservative automatic profile derived from the card's own NVML power and offset limits (without guessing clock locks). Run `katzeminer auto-benchmark` to compare profiles and kernels offline on your cards.
- Set `--pl`, `--core-offset`, `--mem-offset`, `--lock-core`, `--lock-mem` or `--fan` to override individual settings. Manual settings outside the card's supported range are checked read-only before applying and refused rather than silently clamped. See [all tuning options](options.md#overclocking).
- Pearl's `perf` and `eff` kernels are core-bound and benefit from memory clock locks (such as `7001` or `810` MHz) to free power budget for the GPU core. The `compat` kernel needs memory bandwidth and prefers unlocked memory — avoid a low `--lock-mem` when using `--gpu-kernel compat`.
- Press Ctrl+C to restore saved settings on clean exit. `--oc-reset` applies defaults at startup and exit. `--forced-shutdown` skips restoration.
