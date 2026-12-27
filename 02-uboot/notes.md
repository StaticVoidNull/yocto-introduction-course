# HW02 — U-Boot Build from Source

## 1. Environment

- **Target board:** Raspberry Pi 4 Model B
- **Architecture:** ARM64 (AArch64)
- **U-Boot version:** v2026.10
- **Defconfig:** `rpi_arm64_defconfig`
- **Cross-compiler:** `aarch64-linux-gnu-`
- **Build environment:** Ubuntu 26.04 in Docker
- **Emulator:** QEMU

## 2. Source code

U-Boot source code was obtained from the upstream repository:

```bash
git clone --depth=1 --branch v2026.10 \
  https://source.denx.de/u-boot/u-boot.git
```

A shallow clone downloads only the selected revision instead of the complete Git history. It is faster and requires less disk space, making it suitable for building a specific release.

A full clone includes the entire Git history. It is useful when inspecting previous commits, comparing versions, or contributing to development.

## 3. Board configuration

Raspberry Pi 4 Model B uses the ARM64 architecture.

The selected U-Boot configuration:

```text
rpi_arm64_defconfig
```

The corresponding device tree:

```text
bcm2711-rpi-4-b.dtb
```

For Raspberry Pi 2 Model B, the corresponding DTB is:

```text
bcm2836-rpi-2-b.dtb
```

## 4. Build process

The cross-compilation environment was configured using:

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64
```

U-Boot was configured and built in a separate output directory:

```bash
make O=build rpi_arm64_defconfig
cd build
make -j"$(nproc)"
```

The following build artifacts were generated:

- `build/u-boot.bin`
- `build/arch/arm/dts/bcm2711-rpi-4-b.dtb`

## 5. Problems encountered and solutions

### Missing GnuTLS headers

During compilation, the following error occurred:

```text
fatal error: gnutls/gnutls.h: No such file or directory
```

**Solution:** installed the missing development package:

```bash
apt-get install libgnutls28-dev
```

### Unsupported QEMU machine model

The initial QEMU version did not support the `raspi4b` machine model.

**Solution:** updated the Docker environment to use a QEMU version supporting Raspberry Pi 4B emulation.

### QEMU hardware emulation warnings

QEMU reported that some BCM2711 devices were disabled:

```text
bcm2711 dtc: brcm,bcm2711-pcie has been disabled!
bcm2711 dtc: brcm,bcm2711-rng200 has been disabled!
```

These warnings are related to incomplete hardware emulation in QEMU. They did not prevent U-Boot from starting.

## 6. QEMU testing

U-Boot was launched using the Raspberry Pi 4B machine model:

```bash
qemu-system-aarch64 \
  -M raspi4b \
  -kernel u-boot.bin \
  -dtb arch/arm/dts/bcm2711-rpi-4-b.dtb \
  -display none \
  -serial null \
  -serial mon:stdio
```

### Test result

U-Boot started successfully and identified the emulated board:

```text
U-Boot 2026.10
DRAM: 960 MiB
RPI 4 Model B (0xb03115)
Core: 174 devices, 15 uclasses, devicetree: board
MMC: mmc@7e300000: 0, mmc@7e340000: 1
...
U-Boot>
```

The `U-Boot>` prompt confirms successful startup in QEMU.

Some hardware-related features, including SD card access, Ethernet, and RNG, were not fully functional because of QEMU emulation limitations.

## 7. Limitations

The assignment was completed using QEMU because physical Raspberry Pi hardware was unavailable.

Therefore, the following tasks were not performed:

- Preparing and flashing a physical SD card.
- Copying Raspberry Pi firmware blobs to the SD card.
- Connecting a physical UART adapter.
- Verifying U-Boot startup on a real Raspberry Pi 4B.

QEMU testing confirms that the compiled U-Boot binary starts in the emulated Raspberry Pi 4B environment, but it does not replace physical hardware verification.
