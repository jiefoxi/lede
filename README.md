# lede

GitHub Actions build of [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede)
for **armsr/armv8** (generic EFI device), publishing the rootfs to GHCR.

## GHCR image

The rootfs tarball is pushed as a `FROM scratch` container image for
`linux/arm64`:

```text
ghcr.io/jiefoxi/lede:latest
ghcr.io/jiefoxi/lede:<YYYYMMDD>-<run_number>
ghcr.io/jiefoxi/lede:sha-<lede-short-sha>
```

```bash
docker pull ghcr.io/jiefoxi/lede:latest
```

The exact `openwrt-armsr-armv8-generic-rootfs.tar.gz` file is attached to
each workflow run as the `lede-armsr-armv8-rootfs` artifact.
