# K114s (MacBook Pro 14" M5 Pro OLED) — `7.4.0-aurora29` Board-Gap Sweep (`9a13b0f009c1`)

- **Date:** 2027-01-01 11:17–11:19 AEDT
- **Hardware:** `apple,k114s` (T6050 / M5 Pro 14-inch OLED XDR), `system firmware: 27.2 (mBoot-20457.41.3)`
- **OS / Kernel / Loader:** Ubuntu 26.04.1 LTS (GNOME Wayland), `7.4.0-aurora29` (`9a13b0f009c1`, `#1 SMP PREEMPT_DYNAMIC Thu, 31 Dec 2026 21:13:07 +1100`), `aura` `1.0.0b23.2` (`1.0.0b23.2-2-gf9939cd4`)

## Verified Results (`0` failed units, `0` kernel warnings/faults)

1. **`refresh` (working):** Built-in `card1-eDP-1` (`Apple Panel 0072e01a`) `connected`/`enabled`; GNOME Mutter `DisplayConfig.GetCurrentState` reports active & preferred mode `3024x1986@120.000` (120 / 60 / 59.94 / 50 / 48 / 47.95 Hz).
2. **`vrr` (working):** GNOME Mutter `DisplayConfig.GetCurrentState` reports `3024x1986@120.000+vrr` (`refresh-rate-mode: 'variable'`) and `min-refresh-rate: 24` (24–120 Hz ProMotion VRR).
3. **`hdr` (working):** GNOME Mutter `DisplayConfig.GetCurrentState` reports `supported-color-modes: [uint32 0, 2]` (SDR + BT2100/HDR) on built-in `eDP-1` OLED XDR panel.
4. **`perf-pmu` (working):** `/sys/bus/event_source/devices/` exposes `apple_t6050_pmu` (`type=10`) and `apple_mcc` (`type=11`); live `perf_event_open` verified non-zero counters during a memory/CPU workload:
   - `HW_CPU_CYCLES`: `7,672,980`
   - `HW_INSTRUCTIONS`: `48,897,624`
   - `apple_mcc` `read_bytes`: `212,992`
   - `apple_mcc` `write_bytes`: `4,124,672`
5. **`mics` (working):** Silent 3 s PipeWire capture (`pw-record`, zero playback) on `MacBook Pro Microphone raw array (internal)`: `142,336` frames at 48 kHz mono, `131,761` non-zero samples, `peak=454`, `rms=114.40`.
