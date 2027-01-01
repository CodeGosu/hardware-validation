# Mac Studio

[Back to the board](../README.md) · [All features](../Features.md)

Target pin (2027-01-01 release (7.4.0-aurora29 / v1.0.0b23.2)): kernel [`9a13b0f009c1`](https://github.com/aurora-silicon/linux/commit/9a13b0f009c1) · Aura [`v1.0.0b23.2`](https://github.com/aurora-silicon/aura/releases/tag/v1.0.0b23.2) · firmware `27.2` ([`pin.yml`](../pin.yml))

✅ working on target pin · ✅⏳ stale working (older/other kernel or Aura) · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

| Feature | Mac Studio M1 Max<br>`j375c` T6001 | Mac Studio M1 Ultra<br>`j375d` T6002 | Mac Studio M2 Max<br>`j475c` T6021 | Mac Studio M2 Ultra<br>`j475d` T6022 | Mac Studio M3 Ultra<br>`j575d` T6032 | Mac Studio M4 Max<br>`j575c` T6041 | Mac Studio M5 Max<br>`j775c` T6050 | Mac Studio M5 Ultra<br>`j775d` T6050 |
|---|---|---|---|---|---|---|---|---|
| Boot to desktop (default cmdline) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/4361#issuecomment-7425973448) | [⚠️](https://github.com/aurora-silicon/linux/issues/4953) |
| On the 27.2 stub (stub + system firmware upgraded) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#start) |
| External display (USB-C/TB/HDMI) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/3682#issuecomment-7326725139) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#displays-and-docks) |
| Multiple external displays at Apple's maximum count (2 / 3 / 4 / 5 / 8 at once) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI port: native output (mode set, hot-plug) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/3682#issuecomment-7326725139) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#hdmi) |
| HDMI 8K 60 Hz / 4K 240 Hz / VRR (48 Gbps HDMI 2.1) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#hdmi) |
| Audio over HDMI / DisplayPort (incl. multichannel) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDCP 2.2 on external outputs (DRM Content Protection reaches Enabled; Type 1 where the sink supports it) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| GPU full clocks + GL/Vulkan | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/4366) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#gpu) |
| GPU hardware ray tracing + mesh shading (Vulkan ray query / mesh shader) | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/4366) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#gpu) |
| GPU Neural Accelerators (per-core matrix units, compute) | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#gpu) |
| Speakers (speakerguardd v2) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Headphone jack | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/3848) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#storage-ports-and-network) |
| High-impedance headphones (auto 1.25 / 3 V RMS output) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#storage-ports-and-network) |
| Wi-Fi 6 GHz band (Wi-Fi 6E / 7) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/2884) |
| Wi-Fi 7 (320 MHz, MLO) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Bluetooth | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#storage-ports-and-network) |
| Thread radio (802.15.4) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Keyboard, trackpad, Force Touch | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Touch ID on an external Magic Keyboard with Touch ID | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Secure Enclave: mailbox, secure storage, TRNG | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20261207-sep-nfc.log) |
| Secure boot chain: signed Stage 2 + UEFI Secure Boot + signed UKI + lockdown (unsigned or tampered pieces refused) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Device Security reporting in GNOME Settings (individual fwupd checks) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Remote boot attestation on saved Linux (monitor TPM, SEP keys, measured log and verified quote) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power) |
| USB-C power delivery: charge from any USB-C port, fast charge, power to devices | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20261206-checks.log) |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/4374#issuecomment-7431026628) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power) |
| CPU frequency scaling (all clusters reach max, idle down) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/3853#issuecomment-7330907744) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power) |
| CPU idle states (deep idle, residency) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power) |
| CPU performance counters (perf on every core type) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power) |
| Arm SME matrix unit (M4 / A18 Pro and later) | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power) |
| Memory tagging (EMTE / Memory Integrity Enforcement, M5 and later) | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | [✅⏳](https://github.com/aurora-silicon/linux/pull/4361#issuecomment-7425973448) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power) |
| Sleep (s2idle) + wake | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/4361#issuecomment-7425973448) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#sleep) |
| Deep sleep (SoC off) + wake | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Reboot, power off, watchdog | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-b234-aurora27.md) |
| Boot NVRAM: set startup disk, reboot to macOS / recovery | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/linux/pull/3099) |
| Internal NVMe storage (ANS): throughput, TRIM, flush across sleep | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#storage-ports-and-network) |
| Neural Engine | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/4361#issuecomment-7425973448) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine) |
| Video decode (AVD: H.264/HEVC/VP9; AV1 on its own row) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/3832) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine) |
| AV1 hardware decode (M3 / A18 Pro and later) | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine) |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/3837) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine) |
| JPEG encode + decode (hardware) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/3832) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine) |
| ProRes encode + decode (hardware) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/3832) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine) |
| Hardware scaler / colour converter (M2M) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/4376) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine) |
| USB-C data, USB4/Thunderbolt | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/linux/pull/4267) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#storage-ports-and-network) |
| Thunderbolt / USB4 peer-to-peer networking (thunderbolt-net) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#displays-and-docks) |
| Thunderbolt / USB4 PCIe tunnelling (docks, NVMe enclosures) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| External GPU acceleration over Thunderbolt / USB4 (every Mac with Thunderbolt) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt/USB4 tunnelled displays (DP over TB docks / eGPU passthrough) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#displays-and-docks) |
| Thunderbolt 5 (80 Gb/s, 120 Gb/s Bandwidth Boost) | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#displays-and-docks) |
| USB-A ports | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20261206-checks.log) |
| HDMI-CEC (/dev/cec0) | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ |
| SDXC card reader | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#storage-ports-and-network) |
| Wired Ethernet (1 / 2.5 / 10 GbE) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#storage-ports-and-network) |
| Wake on LAN / WLAN (magic packet over Ethernet, or Wi-Fi on Macs without Ethernet) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20261207-wol.log) |
| Hardware AES crypto engine (apple-aes) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine) |
| NFC (Stockholm, Apple Pay controller on SPMI) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20261207-sep-nfc.log) |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775c/20261204-checks.log) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power) |
| Geekbench 6 CPU (single / multi) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://browser.geekbench.com/v6/cpu/19558526) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#benchmarks) |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅⏳](https://browser.geekbench.com/v6/compute/7003351) | [✅⏳](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#benchmarks) |
| Bootloader keyboard: USB (U-Boot and GRUB, direct and via dock) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Desktop frame pacing and hardware cursor (GNOME and KDE Wayland) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

0 of 455 applicable cells working on target pin (69 stale working, 0 not applicable).

## Not working / partial

- ⚠️ **j775d** Boot to desktop (default cmdline): 27.2 fw, 7.4.0-aurora29: desktop on two 4K monitors, 0 failed units, 36 of 36 CPUs, both GPU dies, distribution's own command line. Still open: tagged release loader (this was Stage 2 73757959 with Stage 1 aura#1072 6d589480), and apple-spmi fault 0x6a100f00 still appears once per start (https://github.com/aurora-silicon/linux/issues/4953)
- ⚠️ **j775d** HDMI 8K 60 Hz / 4K 240 Hz / VRR (48 Gbps HDMI 2.1): 27.2 fw, main at f76dcd0f6a29: 4K 240 Hz with DSC works. 8K and VRR not tested. On 7.4.0-aurora29 HDMI crashed, see hdmi-out (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#hdmi)
- ⚠️ **j775d** GPU hardware ray tracing + mesh shading (Vulkan ray query / mesh shader): 27.2 fw, 7.4.0-aurora29: mesh shading 2000 of 2000 (one only when repeated); ray query 1667 of 1674 supported cases, the same 7 fail when repeated (names in the evidence). 0 GPU errors (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#gpu)
- ⚠️ **j775d** USB-C power delivery: charge from any USB-C port, fast charge, power to devices: 27.2 sys / 27.2 stub: 5 SN201202x/TPS6598x Type-C controllers (/sys/class/typec/port0..4 + source_psy hwmon) active with partner detection on port0 and port2; PD power sourcing under load untested (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20261206-checks.log)
- ⚠️ **j775d** Power profiles (low power / balanced / performance, macOS-like budgets): 27.2 fw, 7.4.0-aurora29: balanced 4380/4608 MHz at 173 W and low power 2652/2880 MHz at 78 W work. A performance profile is not offered on this kernel (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power)
- ⚠️ **j775d** Arm SME matrix unit (M4 / A18 Pro and later): 27.2 fw, 7.4.0-aurora29: off by default (linux#6008), HWCAP2_SME=0. Not tried with id_aa64pfr1.sme=2 (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#cpu-and-power)
- ⚠️ **j775d** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: 27.2 fw, 7.4.0-aurora29: H.264, HEVC and 10-bit HEVC encode every frame at 32.7 to 33.3 dB, 1080p at 200 to 231 fps, 4K at 61 to 64 fps. MCTF pre-filter not tested, our script found no device for it (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine)
- ⚠️ **j775d** Hardware scaler / colour converter (M2M): 27.2 fw, 7.4.0-aurora29: NV12, P010, NV16 and NV24 on both engines, 36.7 to 41.2 dB against software. Our grey output test wrote no data and BGRA reached only 25 dB, not looked into. Both formats passed on 8ea27212acca (linux#4732) (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#media-engines-and-neural-engine)
- ⚠️ **j775d** Thunderbolt 5 (80 Gb/s, 120 Gb/s Bandwidth Boost): 27.2 fw, 7.4.0-aurora29: CalDigit TS5 linked at 80 Gb/s in both directions, and an M5 Max at 80 Gb/s. 120 Gb/s not tested (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j775d/20270101-aurora29.md#displays-and-docks)

## Versions

The table above is per model. A start counts only for the version it was made on ([all chips and variants](../Variants.md)):

| Mac | Version | Start |
|---|---|---|
| [Mac Studio (M1 Max, 2022)](../Boards/j375c.md#versions-of-this-mac) `j375c` | 10 CPU / 24 GPU cores | ❔ the model has started, this version wasn't recorded |
| [Mac Studio (M1 Max, 2022)](../Boards/j375c.md#versions-of-this-mac) `j375c` | 10 CPU / 32 GPU cores | ❔ the model has started, this version wasn't recorded |
| [Mac Studio (M1 Ultra, 2022)](../Boards/j375d.md#versions-of-this-mac) `j375d` | 20 CPU / 48 GPU cores | ⬜ no start recorded |
| [Mac Studio (M1 Ultra, 2022)](../Boards/j375d.md#versions-of-this-mac) `j375d` | 20 CPU / 64 GPU cores | ⬜ no start recorded |
| [Mac Studio (M2 Max, 2023)](../Boards/j475c.md#versions-of-this-mac) `j475c` | 12 CPU / 30 GPU cores | ❔ the model has started, this version wasn't recorded |
| [Mac Studio (M2 Max, 2023)](../Boards/j475c.md#versions-of-this-mac) `j475c` | 12 CPU / 38 GPU cores | ❔ the model has started, this version wasn't recorded |
| [Mac Studio (M2 Ultra, 2023)](../Boards/j475d.md#versions-of-this-mac) `j475d` | 24 CPU / 60 GPU cores | ❔ the model has started, this version wasn't recorded |
| [Mac Studio (M2 Ultra, 2023)](../Boards/j475d.md#versions-of-this-mac) `j475d` | 24 CPU / 76 GPU cores | ❔ the model has started, this version wasn't recorded |
| [Mac Studio (M3 Ultra, 2025)](../Boards/j575d.md#versions-of-this-mac) `j575d` | 28 CPU / 60 GPU cores | ⬜ no start recorded |
| [Mac Studio (M3 Ultra, 2025)](../Boards/j575d.md#versions-of-this-mac) `j575d` | 32 CPU / 80 GPU cores | ⬜ no start recorded |
| [Mac Studio (M4 Max, 2025)](../Boards/j575c.md#versions-of-this-mac) `j575c` | 14 CPU / 32 GPU cores | ❔ the model has started, this version wasn't recorded |
| [Mac Studio (M4 Max, 2025)](../Boards/j575c.md#versions-of-this-mac) `j575c` | 16 CPU / 40 GPU cores | ❔ the model has started, this version wasn't recorded |
| [Mac Studio (M5 Max, 2026)](../Boards/j775c.md#versions-of-this-mac) `j775c` | 18 CPU / 32 GPU cores | ❔ the model has started, this version wasn't recorded |
| [Mac Studio (M5 Max, 2026)](../Boards/j775c.md#versions-of-this-mac) `j775c` | 18 CPU / 40 GPU cores | ✅ [started (outside tester)](https://github.com/aurora-silicon/mesa/pull/1279) |
| [Mac Studio (M5 Ultra, 2026)](../Boards/j775d.md#versions-of-this-mac) `j775d` | 30 CPU / 64 GPU cores | ⚠️ [ran, start only partly shown (outside tester, kernel `bcbb6346cc04`)](../evidence/j775d/20261206-checks.log) |
| [Mac Studio (M5 Ultra, 2026)](../Boards/j775d.md#versions-of-this-mac) `j775d` | 36 CPU / 80 GPU cores | ✅ [started (outside tester, kernel `9a13b0f009c1`)](../evidence/j775d/20270101-aurora29.md) |

✅ started · ⚠️ ran, start only partly shown · ❔ the model has started, but nobody recorded which version · ⬜ no start recorded, which doesn't mean it can't work.

