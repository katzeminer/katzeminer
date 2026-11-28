# HiveOS and mmpOS

Use the custom miner archive `katzeminer-VERSION.tar.gz` from [Releases](https://github.com/katzeminer/katzeminer/releases). The installation URL is `https://github.com/katzeminer/katzeminer/releases/download/vVERSION/katzeminer-VERSION.tar.gz` with `VERSION` replaced by the release number.

## HiveOS

Create a flight sheet with your PRL wallet and select **Custom** as the miner. Enter the installation URL, miner name `katzeminer`, algorithm `pearl` and a full [pool URL](pools.md). Use `%WAL%/%WORKER_NAME%` for Kryptex or `%WAL%.%WORKER_NAME%` for the other launch pools. The password defaults to `x`.

Apply the flight sheet. Add miner options in **Extra config**. The launcher rewrites `katzeminer.conf` from the flight sheet at each start. Keep the API on port 4068 for HiveOS stats.

## mmpOS

Create a **Custom** miner profile with the same installation URL. Select PRL, enter your pool and use the wallet/worker separator from the [pool table](pools.md). The profile arguments are:

```text
--coin %coin% %pool_protocol% --pool %pool_server%:%pool_port% --user %user% --password %password% --api-port %api_port%
```

The launcher accepts `tcp` or `tls` for the protocol. The default API port is 4068. Put extra miner arguments after the profile arguments and make changes in the profile.

For tuning, use either the dashboard or [KatzeMiner's overclocking options](overclocking.md) for each card.
