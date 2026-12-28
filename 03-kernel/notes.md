# HW03 — Linux Kernel

## Kernel source

- **Repository:** `/workspace/workdir/linux`
- **Branch:** `rpi-6.18.y`
- **Commit:** `ba32401d1a428be5a16e4900d03ec8334f8e5a42`
- **Git working tree:** clean
- **Kernel version:** `6.18.70-v8-oleh+`
- **Configuration:** `bcm2711_defconfig`
- **Architecture:** ARM64

## Build

Built the kernel using:

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2711_defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)
```

The resulting kernel image is:

`arch/arm64/boot/Image`

## Personal version marker

The kernel version contains the personal marker `-oleh`, resulting in:

`6.18.70-v8-oleh+`

## Boot and testing

Since a physical Raspberry Pi 4 was not available, QEMU was used with the `virt` machine, as permitted by the assignment.

The kernel was booted with an Alpine initramfs using:

```text
console=ttyAMA0,115200 rdinit=/bin/sh
```

An interactive shell was successfully started.

Verified:

- `uname -a`
- `cat /proc/version`
- `cat /proc/cmdline`

## Issues encountered and solutions

1. **QEMU Raspberry Pi 4 serial input:** The `raspi4b` machine did not accept interactive serial input. Switched to QEMU `virt`, as recommended in the assignment.
2. **Missing `/dev/console` and `/dev/tty`:** Created the required character devices in the initramfs.
3. **Missing `/proc` filesystem:** Mounted procfs manually using `mount -t proc proc /proc`.
4. **Missing QEMU firmware ROM:** QEMU initially failed to find `efi-virtio.rom`. Using `-nodefaults` resolved the issue.

## Kernel image checksum

SHA256:

```text
a204bf081b18f39c9e29f66a1239c6be9e83612844ed08bfd85d8c47ba439493
```
