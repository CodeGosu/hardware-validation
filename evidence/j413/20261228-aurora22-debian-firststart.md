# J413 (MacBook Air 13-inch, M2) — 7.4.0-aurora22 (de3d42b76e4f) Debian First-Start Row

- **Date:** 2026-12-28
- **Hardware:** MacBook Air (13-inch, M2, 2022, `j413`, `T8112`)
- **OS:** Debian GNU/Linux (`linux-image-7.4.0-aurora22`)
- **Firmware:** `system-fw-version=27.2`, `os-fw-version=27.2`, `iboot1-version=mBoot-20457.41.3`
- **Kernel:** `7.4.0-aurora22` (`de3d42b76e4f3aaf6b47159955504a79853859b9`)
- **Loader:** Aura Stage 1 `1.0.0b23` / Stage 2 `1.0.0b23.2-2-gf9939cd4`

## Verified results
- **Boot:** Clean first start (`state: running`, `failed: 0`, `aurora-early-kms` active).
- **Wi-Fi:** `wld0` UP with IPv4/IPv6, DNS resolution (`deb.debian.org`), and `NTPSynchronized=yes`.
- **NVMe:** `APPLE SSD AP0256Z` mounted cleanly for root, `/boot`, and `/boot/efi`.
- **SEP:** `apple_sep` ready in `1022 ms` with 12 endpoints (`cntl sbio scrd sse hdcp xars sks xarm hibe pnon skdl stac`) and key store open.
