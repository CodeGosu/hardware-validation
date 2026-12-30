# J614s security features: Passkeys, SEP-sealed LUKS2 unlock, and SEP status (2026-12-30)

MacBook Pro 14" M4 Pro (`j614s`, `apple,t6040`). Sanitized: usernames,
hostnames, serial numbers, UUIDs, and local paths are left out.

## Identity

| Item | Value |
| --- | --- |
| System | Arch Linux ARM (rolling), channel `beta` |
| Kernel | `linux-aurora 7.4.0.aurora27-1` (`7.4.0-aurora27`) |
| Firmware | `os-fw=27.2`, `system-fw=27.2` |
| Boot chain | Aura `1.0.0b23.2-2` (stage1 `1.0.0b23` `dev`, stage2 `1.0.0b23.2-2-gf9939cd4`), U-Boot `2026.07-aurora-src.20261223153824-ge42101402032` |
| Packages | `aurora-sep 1-36`, `aurora-fido 0.2.0-7`, `aurora-sep-luks 0.3.0-3`, `aurora-sep-sk 0.1.0-3`, `aurora-diag 0.6.0-6`, `libfido2 1.17.0-2`, Firefox `162.0.2` |

## Summary

| Feature | Result | Notes |
| --- | --- | --- |
| Passkeys / FIDO2 (`aurora-fido`) | pass | Registered and signed in on `webauthn.io` in Firefox `162.0.2` with Touch ID (also post-reboot); canceling the prompt failed as expected; 1-touch sign-in confirmed with no other security key attached |
| Encrypted disk unlock (`aurora-sep-cryptenroll`) | pass (post-boot data volume) | 64 MiB LUKS2 test image sealed in keyslot 1 (token 0), `--test` passed, unlocked without a passphrase before and after a reboot (`--token-only` after reboot; `boot-chain = audit`). Root disk unlock not tested |
| SEP & Touch ID (`aurora-sep status`) | pass | `pass 23 warn 0 fail 0`, live 32-byte `/dev/hwrng` read succeeded, `/dev/sep-bio` and `/dev/sep-key` present |
| Stub 27.2 (`stub-272`) | pass | `os=27.2 sys=27.2, aura-s2=1.0.0b23.2-2-gf9939cd4` |
| Hardware AES (`crypto-aes`) | pass | `cbc-aes-apple-sio`, `ctr-aes-apple-sio`, `ecb-aes-apple-sio` |
| SEP trusted key (`keyctl`) | pass | `keyctl add trusted test "new 32" @u` and unlink succeeded |
| Secure boot (`secure-boot`) | not tested | Not enforcing on this boot (`SecureBoot=0`, `SetupMode=1`, `lockdown=none`, `boot_security/state=unverified`, `stage1_flavour=dev`, `policy=u-boot off, stage2 off, stage1 off`, `advisory=1`) |
| Device security (`device-security`) | not tested | `fwupd` not installed |
| Boot attestation (`boot-attestation`) | not tested | No TPM device exposed |

## Passkeys (aurora-fido)

`aurora-fido status`:

```text
Touch ID security key: ON (service active, enabled at boot)
  device:    /dev/hidraw8
  key store: sep-key (Touch ID checked by the Secure Enclave)
  approval:  touchid-any: Touch ID only, any enrolled finger (enforced by the Secure Enclave)
```

`fido2-token -I /dev/hidraw8`:

```text
proto: 0x02
major: 0x01
minor: 0x00
build: 0x00
caps: 0x05 (wink, cbor, msg)
version strings: U2F_V2, FIDO_2_0, FIDO_2_1
extension strings: credProtect, hmac-secret
transport strings: usb
algorithms: es256 (public-key)
aaguid: a0f1d0e5aa5b4a7e9c51f1d0a0c0de01
options: rk, up, uv, noplat, credMgmt, pinUvAuthToken, makeCredUvNotRqd, credentialMgmtPreview
fwversion: 0x1
maxmsgsiz: 7609
maxcredcntlst: 16
maxcredlen: 1023
maxcredblob: 0
maxlargeblob: 0
remaining rk(s): 256
pin protocols: 2, 1
pin retries: undefined
pin change required: false
uv retries: 3
long touch for reset: false
```

On `webauthn.io` in Firefox `162.0.2`:

- Registration and authentication both succeeded with Touch ID.
- Canceling the Firefox prompt failed authentication as expected.
- With a YubiKey also connected on `/dev/hidraw7`, registration and sign-in each asked for 2 touches (consistent with CTAP2 `selection` + signing). With the YubiKey unplugged, sign-in completed with 1 touch.
- After a reboot, `webauthn.io` authentication succeeded with Touch ID (following the expected post-boot password prompt to re-enable Touch ID).

## Encrypted disk unlock (aurora-sep-luks)

The root LUKS2 partition (`/dev/nvme0n1p6`) has `0 SEP enrolment(s), 2 other keyslot(s)` (standard `sd-encrypt` passphrase unlock only; the `aurora-sep` mkinitcpio hook is not enabled). `/etc/aurora-sep/fde-volumes` is absent (`aurora-sep-fde status` reports `recovery = offline`, `boot-chain = audit`).

A throwaway 64 MiB LUKS2 test image (`sep-luks-test.img`) was formatted, enrolled, tested, and opened without a passphrase:

```text
sudo aurora-sep-cryptenroll sep-luks-test.img
Enrolled the Secure Enclave in keyslot 1 (token 0).

sudo aurora-sep-cryptenroll --status sep-luks-test.img
token 0: aurora-sep, keyslots 1
1 SEP enrolment(s), 1 other keyslot(s)

sudo aurora-sep-cryptenroll --test sep-luks-test.img
token 0: opens its keyslot

sudo cryptsetup open sep-luks-test.img sep-luks-test && sudo cryptsetup close sep-luks-test
aurora-sep: boot-chain = audit: require would refuse the Secure Enclave unlock of sep-luks-test.img (LUKS UUID <redacted>) (boot chain unverified, advisory, first unverified link: u-boot efi-image (off, measured)); unlocking anyway
```

After a reboot (re-enabling Touch ID with the account password on the first `sudo` prompt as configured by `aurora-touchid-boot.service`):

```text
sudo cryptsetup open --token-only sep-luks-test.img sep-luks-test && sudo cryptsetup close sep-luks-test
aurora-sep: boot-chain = audit: require would refuse the Secure Enclave unlock of sep-luks-test.img (LUKS UUID <redacted>) (boot chain unverified, advisory, first unverified link: u-boot efi-image (off, measured)); unlocking anyway

sudo aurora-sep-cryptenroll --test sep-luks-test.img
token 0: opens its keyslot
```

Not tested: root initrd unlock, and `aurora-sep-fde` per-user password unlock (unsupported in the initrd while `xart_guard=1`).

## SEP and diagnostic checks

`sudo aurora-sep status`:

```text
PASS driver               apple_sep bound to 406600000.sep
INFO profile              T6040/J616s  (platform profile the driver chose)
INFO bootstrap            warm  (cold: the driver boots the SEP; warm: iBoot left it running)
INFO protocol             variant5  (key-store protocol)
PASS attach               attached  (the SEP advertised its endpoints)
PASS endpoints            12: cntl sbio scrd sse hdcp xars sks xarm hibe pnon skdl stac  (all 12 expected endpoints, as macOS lists them)
INFO attach_ms            414  (probe to attach)
INFO ready_ms             623  (probe to the end of the bring-up)
PASS keystore             open  (key store open)
PASS keybag               present  (identity keybag present)
PASS xart                 enabled  (the enclave's state writes reach the disk)
PASS os-identity          chosen  (the xART exchange has an OS identity)
PASS hwrng                registered  (the enclave's random source)
PASS live                 32 bytes  (the enclave answered an entropy request now)
PASS node/sep-bio         present  (Touch ID)
PASS node/sep-key         present  (enclave keys)
PASS touchid              ready  (Touch ID activated and the sensor online)
PASS sensor               online  (fingerprint sensor on SPI)
PASS sensor-attach        attached
PASS restore              restored  (enrolled fingerprints restored)
PASS matching             unverified  (the xART guard runs and has refused nothing)
PASS xart-guard-refusals  0  (xART guard level 1)
PASS xarm-failures        0  (xART requests the driver failed (guard refusals included))
PASS unhandled-messages   0  (messages on endpoints without a handler)
PASS sleep                awake  (sleep cycles since probe: 0)
PASS aurora-sep-ready     active/success  (boot-time Touch ID activation)
PASS log-errors           0  (no apple_sep error lines this boot)
PASS log-warnings         0  (no apple_sep warning lines this boot)
aurora-sep: PASS  pass 23 warn 0 fail 0
```

`aurora-diag suite security touchid --no-api -v`:

```text
[security] Security & Firmware: PASS (2 pass, 0 warn, 3 skip, 0 fail, 0.00s)
  PASS  security.stub_fw           27.2+ stub & system firmware (os=27.2 sys=27.2, aura-s2=1.0.0b23.2-2-gf9939cd4)
  SKIP  security.secure_boot       UEFI Secure Boot disabled (lockdown=none)
  SKIP  security.device_security   fwupdmgr/fwupdtool unavailable
  SKIP  security.boot_attestation  no TPM device exposed for measured boot
  PASS  security.crypto_aes        3 Apple AES driver(s) (cbc-aes-apple-sio, ctr-aes-apple-sio, ecb-aes-apple-sio)
[touchid] Touch ID & SEP: PASS (3 pass, 0 warn, 0 skip, 0 fail, 0.17s)
  PASS  touchid.sep      SEP bound (apple_sep), 7 host state file(s)
  PASS  touchid.sensor   /dev/sep-bio present
  PASS  touchid.fprintd  fprintd active, needs root, PAM=polkit-1,sudo

RESULT: PASS (5 pass, 0 warn, 3 skip, 0 fail, 0.20s)
```

`aurora-sep-fde boot-chain`:

```text
boot chain: unverified, advisory, first unverified link: u-boot efi-image (off, measured)
boot-chain = audit: the Secure Enclave unlocks volumes; each unlock logs that require would refuse it
require can be switched on here: no (needs a boot verified from an enforcing Stage 1 on; --force for lab tests)
```

`keyctl add trusted test "new 32" @u && keyctl unlink %trusted:test @u` exited 0.
