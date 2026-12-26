# bromject-chopin-el2

`bromject` module that enables EL2 and `/dev/kvm` on Poco X3 GT (`chopin`, MT6891) MIUI 14 in RAM, without flashing an older `preloader`.

[![License: GPL v3](https://img.shields.io/badge/License-GPL_3.0-0060DF?style=flat&logo=gnu&logoColor=white&labelColor=202124)](https://www.gnu.org/licenses/gpl-3.0)

## Quickstart

Requires `bromject`, `mtkclient`, and a kernel with `CONFIG_VIRTUALIZATION=y` and `CONFIG_KVM=y`.

1. Copy `40-el2-nogz/` into your `bromject` modules directory (default: `./modules`), or point to a standalone directory with `--modules`.
2. Dump the active MIUI 14 preloader (example from rooted `adb` on slot `_b`):

```sh
adb root
adb exec-out 'dd if=/dev/block/by-name/preloader_raw_b bs=4096 2>/dev/null' > preloader_raw_b.bin
```

3. Verify the patch without touching the device:

```sh
python3 bromject.py --modules ./mods dry-run --preloader preloader_raw_b.bin
```

Expect `+ 40-el2-nogz:pl[0]@0x280be(2B)` on MIUI 14 build `1781761276`.

4. Boot the patched preloader in RAM from BROM:

```sh
python3 bromject.py --modules ./mods boot --preloader preloader_raw_b.bin
```

5. Confirm EL2 and `/dev/kvm` after Android boots:

```sh
adb root
adb shell 'dmesg | grep -iE "started at EL|kvm"; ls -la /dev/kvm'
```

A normal reboot returns to stock EL1/GenieZone boot.

## Patch

In `gz_pre_init`, replaces the `beq.n` (`1ad0`) after the 512-byte `gz` partition read check with `nop` (`00bf`), matched via a unique 22-byte pattern (`delta = 12`).

- Target build offset: `fileOffset = 0x280be`, `memAddr = 0x228fce`.
- Enters MediaTek's existing fallback path: writes `0x4e6f475a` (`NoGZ`) to the flag read by `is_booting_el2()` (`0x228f78`), clears GenieZone mblock reservations, and skips loading `gz`.
- Stock MIUI 14 BL31 defaults `gz_configs` (`0x38090`) to `1` and enters Linux64 with `SPSR = 0x3c9` (`EL2h`) when `id_aa64pfr0_el1` reports EL2 support.

## Verified State

Tested on `chopin` (slot `_b`), MIUI 14 (`1781761276`), kernel `4.14.357-openela` (`nVHE`; `CONFIG_ARM64_VHE` disabled):

- `CPU: All CPU(s) started at EL2`
- `kvm [1]: Hyp mode initialized successfully` (16-bit VMID, GICv3 sysreg interface, vgic IRQ1)
- `/dev/kvm` present (`10, 232`, `crw-rw-rw-`)
- KVM ioctl smoke test passed: `KVM_GET_API_VERSION=12`, `KVM_CREATE_VM=OK`, `KVM_ARM_PREFERRED_TARGET target=5`, `KVM_CREATE_VCPU=OK`, `KVM_ARM_VCPU_INIT=OK`

## Notes

- RAM-boot only; nothing is written to `preloader` on flash.
- `trusty` and `nebula` exit cleanly during probe (`Failed to init smc number table`).
- `teei_daemon` (Microtrust TEE, S-EL1) remains functional (`ret = 0x0`).
- `KREE` and `cmdq_mtee` paths that require GenieZone are unavailable (`composer@2.3-se` logs `KREE_OpenFd` `-2`; `cmdq_mtee:0 not support`).
- Android `zRAM` under heavy memory pressure can trigger KVM `Bad Address` errors during guest workloads.
- `bromject` matches `pattern` with an exact count of 1; if another MIUI build differs, inspect `gz_pre_init` before adjusting the entry.