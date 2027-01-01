# J614s Arm SME and SME2 on Omarchy (Arch Linux ARM), 2026-12-31

MacBook Pro 14" M4 Pro (`j614s`, T6040). Sanitized: usernames, hostnames,
network identifiers, serial numbers and local paths are left out.

## Identity

| Item | Value |
| --- | --- |
| System | Arch Linux ARM with Omarchy Mac |
| Kernel | `linux-aurora 7.3.0.aurora24-1` = `851f20b4675bdf0f92da370c8677f3f823e43022`, `7.3.0-24-1-ARCH` |
| Aura | stage 1 `1.0.0b21`, stage 2 `1.0.0b21-gb31fa7f6` (`aura 1.0.0b21.3-1`) |
| U-Boot | `2026.07-g0a7f04607de6-dirty` |
| Firmware | OS FW 26.6.2, iBoot1 `mBoot-20457.61.4`, iBoot2 `mBoot-18000.161.10` |
| Kernel config | `CONFIG_ARM64_SME=y` |
| Compiler | `clang 23.1.7` with `-O2 -Wall -Wextra -march=armv8-a+sme+sme2` |

## Default boot: SME masked

On the default command line the kernel forced SME off:

```
CPU features: SYS_ID_AA64PFR1_EL1[27:24]: forced to 0
CPU features: SYS_ID_AA64SMFR0_EL1[...]: forced to 0
```

`/proc/cpuinfo` had no `sme`/`sme2` features, `AT_HWCAP2` was `0x3a6181` with
the SME/SME2 bits clear, and `/proc/sys/abi/sme_default_vector_length` was
absent. The masking is still present in this kernel build.

## Opt-in

The opt-in was added with `omarchy-boot-cmdline set sme id_aa64pfr1.sme=2`
followed by `omarchy-mac-boot-update` and a reboot. After the reboot
`/proc/cmdline` contains `id_aa64pfr1.sme=2` and the kernel reports:

```
CPU features: SYS_ID_AA64PFR1_EL1[27:24]: already set to 2
CPU features: detected: SME2
SME: minimum available vector length 64 bytes per vector
SME: maximum available vector length 64 bytes per vector
SME: default vector length 64 bytes per vector
```

`/proc/sys/abi/sme_default_vector_length` is `64`. `/proc/cpuinfo` Features
include `sme smei16i64 smef64f64 smei8i32 smef16i32 smeb16f32 smef32f32
sme2 smei16i32 smebi32i32`. `AT_HWCAP=0xefb3ffff` has `SVE=0`;
`AT_HWCAP2=0x1a03fba6181` has `SME=1`, `SME2=1`, `SME2P1=1`.

## Userspace verification

A C test was compiled with `clang 23.1.7 -O2 -Wall -Wextra
-march=armv8-a+sme+sme2` (using `armv9-a` is avoided because it emits
non-streaming SVE `addvl` with `SVE=0`). It uses streaming-mode
`smstart`/`smstop`, `ptrue`, `rdsvl`, `zero {za}`, `ld1w`, `fmopa`, `st1w`
tile readback, an SME2 `zero {zt0}`, and compares every floating-point result
bit-for-bit with `fmaf`.

Three runs (CPU 0 pinned, CPU 11 pinned, and unpinned) all returned exit 0
with the same result:

```
AT_HWCAP=0xefb3ffff SVE=0
AT_HWCAP2=0x1a03fba6181 SME=1 SME2=1 SME2P1=1
SVCR before=0x0
rdsvl: 64 bytes (16 fp32 lanes, 16x16 za0.s tile)
SME2 zero {zt0}: ok
single fmopa (fmaf ref): 1000 iterations x 16x16 = 256000 elements, mismatches=0
accum fmopa 2x (non-dyadic fmaf ref): 1000 iterations x 16x16 = 256000 elements, mismatches=0
ZA context-switch (50 ms nanosleep): 16x16 = 256 elements, mismatches=0
SVCR after smstop=0x0
RESULT: PASS
```

The ZA context-switch check keeps ZA enabled across the sleep
(`smstop sm`, 50 ms nanosleep, `smstart sm`) and reads the same 16x16 tile
afterwards. Two preliminary runs of the harness failed with SIGILL (exit 132)
because the first harness called libc `nanosleep` while `PSTATE.SM=1`; libc is
not streaming-compatible. That was a harness bug, not a kernel or hardware
fault. The final harness stops streaming mode around the sleep while leaving
ZA enabled; its three runs had no SIGILL or crash, and the kernel log for the
test window had no SME, SVE or trap faults and no kernel errors.

## Scope

Covered: opt-in SME/SME2 exposure, 64-byte streaming vector length,
userspace SME outer-product FMA against `fmaf` reference (single and
accumulating), ZA state across a sleep context switch, SME2 instruction
execution, SVCR clear after `smstop`, and runs on two CPU positions. Not
covered: performance benchmarking, SIMD application suites, deep sleep, and
default-on without the kernel command-line opt-in.
