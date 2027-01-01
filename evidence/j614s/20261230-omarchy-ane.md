# J614s Neural Engine inference on Omarchy (Arch Linux ARM), 2026-12-30

MacBook Pro 14" M4 Pro (`j614s`, T6040). Sanitized: usernames, hostnames,
network identifiers, serial numbers and local paths are left out. No camera
frames or user images were used or published.

## Identity

| Item | Value |
| --- | --- |
| System | Arch Linux ARM with Omarchy Mac |
| Kernel | `linux-aurora 7.3.0.aurora22-1` = `06e433eff82483c8dfcc2b41e2780637d8b3050c`, `7.3.0-22-1-ARCH` |
| Aura | stage 1 `1.0.0b21`, stage 2 `1.0.0b21-gb31fa7f6` (`aura 1.0.0b21.3-1`), U-Boot `2026.07-g84382f65f672-dirty` |
| Firmware | OS FW 26.6.2 |
| ANE | `ane_t6021` bound to `484000000.ane`; `/dev/accel/accel0` present; kernel `H16 accel node ready (ABI 3, programs switch within one firmware boot)` |
| Inference runtime | Installed `aurora-camera-denoise` 0.1.0 (`aurora-silicon/camera-denoise` `07fa4a6ec7157779cbabc6d592ad676bc485305c`), `cdn-backend-ane.so` and H16G programs `h16g-320x240`, `h16g-640x360`, `h16g-960x540` |

Before the run `ane_stats` reported `jobs 0`, `busy_ns 0`, `wedged 0` and the
ANE runtime status was `suspended`. The installed H16G programs are the
Vane-compiled packages shipped by the public camera-denoise package; no Vane
rebuild or `sim-hwx` simulator run was performed.

## Synthetic input

Inputs were deterministic synthetic `ffmpeg` `testsrc2` frames converted to
NV12; no camera was opened and no real-world images were stored.

| Input | Frames | Bytes | SHA-256 |
| --- | --- | --- | --- |
| 640x480 NV12 | 30 | 13,824,000 | `5a9990d87727f53f1de8fc9283d4235ed7f717091fd0f3c7eadba0ff58be745a` |
| 1280x720 NV12 | 12 | 16,588,800 | `008a8b3ceb8f1cb33651db1c7727d038c011a08d18b679174bc49f140ed2fe0e` |
| 1920x1080 NV12 | 12 | 37,324,800 | `4c6d2ff10604c495fcf885c97056e2090c3b99baef4aaddf7830f9ce65d5c3ee` |

## Inference runs

`aurora-camera-denoise-bench -b ane -l 10 -o <out> W H <input>` was used for
each size. The tool opens `/dev/accel/accel0`, loads the matching H16G program
through ABI v3 and submits one inference per looped frame. The output file
contains the first pass (30 or 12 frames); latency is over all 300 or 120
calls.

| Input | Program | Calls | Output bytes | Latency p50 / p95 / max (ms) | Luma changed | Mean abs / max luma delta | Output SHA-256 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 640x480 | `h16g-320x240` | 300 | 13,824,000 | 0.96 / 1.00 / 1.11 | 3,200,508 / 9,216,000 (34.7%) | 1.70 / 80 | `c18a894e4a102040c1a62691e930580c94bf78e833cd920fe7225c2718359d28` |
| 1280x720 | `h16g-640x360` | 120 | 16,588,800 | 2.56 / 2.92 / 2.99 | 3,231,134 / 11,059,200 (29.2%) | 1.19 / 81 | `ce8bd8367fee77f7c7c903f504722e334faf5d24f9fa3fb6d78920dcf988e1eb` |
| 1920x1080 | `h16g-960x540` | 120 | 37,324,800 | 6.45 / 6.54 / 7.09 | 6,651,249 / 24,883,200 (26.7%) | 0.98 / 83 | `654ed02218d32fb66e20b72cf99cb3839fe2785b31a5c8d24541e78b9458b812` |

The luma output differed from the input on every run, so the model performed
real work rather than passing frames through. Chroma was unchanged in all
three runs, as expected for this backend.

A fourth run forced the copy path with `CDN_ANE_COPY=1` on 1920x1080 (120
calls, 12x10 loops): latency p50 9.11 ms (p95 9.28, max 9.38), and its output
SHA-256 was also `654ed02218d32fb66e20b72cf99cb3839fe2785b31a5c8d24541e78b9458b812`,
bit-identical to the mapped-surface run.

## ANE counters and kernel state

`/sys/devices/platform/484000000.ane/ane_stats` went from `jobs 0` /
`busy_ns 0` to `jobs 660` / `busy_ns 1272762736` after the 540 mapped calls
plus the 120 copy-path calls. The copy-path delta was 452,203,162 ns over 120
calls, or 3.768 ms of ANE busy time per 1080p inference. `wedged` remained 0
and the runtime returned to `suspended` after the runs. The kernel logged the
H16 runtime wake and preload (`H16 ANE: booted again from the preload on
runtime wake`, `up for a request in 9 ms, 0 programs replayed, 0 restarts`) and
program mappings; there were no ANE or DART errors in the test window.

## Scope

Covered: live H16 ANE execution of all three shipped H16G programs through the
in-tree ABI v3 driver, mapped-surface and copy paths, 660 submits, latency and
ANE counters, output changes against synthetic input, deterministic output and
zero faults. Not covered: bit-exact comparison against Vane's `sim-hwx`
simulator (Vane was not rebuilt), the H17 programs (this SoC is H16), and live
camera capture (covered separately by the camera row). No camera or user
images were retained or published.
