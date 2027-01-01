# J614s internal storage and memory parts, 2027-01-01

Read on a MacBook Pro 14-inch M4 Pro (`apple,j614s`, `apple,t6040`) running
Arch Linux ARM with Omarchy (`4.6.0.r10198.g655b135-1`, kernel
`7.3.0-24-1-ARCH`).

Linux reports 12 CPUs online (`0-11`, 8 performance and 4 efficiency cores)
and DMI reports a 24 GiB memory device; this identifies the `m4-pro-12c16g`
variant.

## Internal storage

`/sys/class/nvme/nvme0/` reports:

```text
model=APPLE SSD AP0512Z
firmware_rev=241.60.3
transport=apple-nvme
```

The controller exposes three namespaces: `nvme0n1` (977105064 sectors),
`nvme0n2` (6144 sectors) and `nvme0n3` (262144 sectors).

## Memory

`udevadm info -q property -p /sys/devices/virtual/dmi/id` reports one memory
device:

```text
MEMORY_ARRAY_NUM_DEVICES=1
MEMORY_DEVICE_0_MANUFACTURER=Micron
MEMORY_DEVICE_0_SIZE=25769803776
MEMORY_DEVICE_0_TYPE=LPDDR5
MEMORY_DEVICE_0_SPEED_MTS=8533
MEMORY_DEVICE_0_CONFIGURED_SPEED_MTS=8533
MEMORY_DEVICE_0_FORM_FACTOR=Row Of Chips
```

`25769803776` bytes is 24 GiB. Serial numbers and other per-machine
identifiers were omitted.
