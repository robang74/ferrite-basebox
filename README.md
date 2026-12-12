## Ferrite basebox

`(c)` 2026, Roberto A. Foglietta <roberto.foglietta@gmail.com>, text published under CC BY-NC-ND 4.0

- &nbsp;Click on the button to know how to &nbsp;[![Sponsor me](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ff69b4?style=flat&logo=github)](https://github.com/sponsors/robang74)&nbsp; this project and get in touch with me.

- Ferrite **basebox** distribution artifacts and sources are available in [Releases](https://github.com/robang74/ferrite-basebox/releases) for download.

---

### Introduction

**Ferrite** is a standalone `#![no_std]` x86_64 operating system kernel written in Rust (which includes UEFI loader and vDSO) that implements the Linux userspace ABI directly.

Ferrite **basebox** aims to build a basic system on it. This project started after the [attempt](https://github.com/lxe/ferrite/pull/9) of integrating a build procedure in the original project, and it is based on the related [fork](https://github.com/robang74/ferrite/tree/merged)'s `merged` branch.

![schematic](docs/what-ferrite-basebox-provides.png)

> [!NOTE]
> 
> **Note**: building YML, sources, documentation and various components are distributed under different licensing terms, as usual for a distribution, even those which are minimalistic. Who are concerned or interested in, are invited to check the [Licensing](#licensing) section.

---

### Quick Boot Test

Fork the repository, activate the GitHub Actions, and build your own basebox. Download and extract the artifact package, in that directory in Linux console, command:

- `sh README.txt`

Alternatively, create a directory, browse this GitHub repoistory to the [Releases](https://github.com/robang74/ferrite-basebox/releases) section, download the pre-built files from the last release available in that directory and execute as above.

```text
# Extraction for modifications:
#
  mkdir -p cpio && cd cpio && cpio -idmv < ../initramfs.cpio
#
# make your changes and repackaging
#
  find . -print0 | cpio --null -o -H newc --owner=0:0 --quiet > ../initramfs.cpio
  cd ..
#
# Run with QEMU (requires qemu-system-x86_64):
#
  qemu-system-x86_64 -enable-kvm -machine q35 -m 64M -smp 2 \
    -kernel ferrite -initrd initramfs.cpio -cpu host,+invtsc \
    -nographic -display none -monitor none -serial mon:stdio -no-reboot \
    -append 'mitigations=off nokaslr audit=0 console=ttyS0 quiet panic=-1'
#
# The kernel targets x86-64-v3 hardware. Exit with `CTRL-C` or `halt -f`.
# This is an experimental research operating system, not intended for production.
```

The following is an example of the expected result :

```console
Booting from ROM..ram: 0x100000-0x200000
ram: 0x502000-0x3d82000
ram: 0x3fd8000-0x3fdf000
ferrite: smp: 2/2 CPUs online (0 P-core, 0 E-core, 2 uniform, mwait=false)
pci: 0000:00:00.0 8086:29c0 class 060000
pci: 0000:00:01.0 1234:1111 class 030000
pci: 0000:00:02.0 8086:10d3 class 020000
pci: 0000:00:1f.0 8086:2918 class 060100
pci: 0000:00:1f.2 8086:2922 class 010601
pci: 0000:00:1f.3 8086:2930 class 0c0500
pci: 6 devices enumerated (ECAM 0xb0000000)
ferrite: 63 MiB RAM (56 MiB free), TSC 1895 MHz, 2 CPU(s)
cmdline: mitigations=off nokaslr audit=0 quiet panic=-1 wakawaka console=ttyS0
fb0: bochs-vbe 1280x800x32 stride=5120 at 0xfd000000 (3 MiB)
ferrite: [1/5] DISPLAY & HARDWARE PROBE
drm: /dev/dri/card0 -> simpledrm 1280x800@120Hz (6 modes) on 0000:00:01.0
ferrite: [2/5] STORAGE, USB, NETWORK & AUDIO
ferrite: [3/5] ROOT FILESYSTEM
ferrite: initramfs: decompressed gzip 2446926 -> 5485056 bytes
ferrite: initramfs: 31 entries
ferrite: [5/5] USERSPACE

       ___  ___  __   __  . ___  ___
      |__  |__  |__) |__) |  |  |__
_____ |    |___ |  \ |  \ |  |  |___ _____

From kernel start to now at 73 ms, on:
1: Intel(R) Core(TM) i5-8365U CPU @ 1.60GHz
2: Intel(R) Core(TM) i5-8365U CPU @ 1.60GHz

Linux 7.3.6-ferrite #1 SMP PREEMPT_DYNAMIC 0b77457
Run /init exec /linuxrc, 'halt -f' or 'qq' to exit

BusyBox v1.36.1 (Ubuntu 1:1.36.1-6ubuntu3.1) built-in shell (ash)
Enter 'help' for a list of built-in commands.

root@rafbox:~# free
              total        used        free      shared  buff/cache   available
Mem:          65404       14116       51288           0           0       51284
-/+ buffers/cache:        14116       51288
Swap:             0           0           0
root@rafbox:~# 
```

---

### Simple comparison

Despite current Ferrite kernel supports compression for `initramfs.cpio`, it slowdown the boot time (as expected) compared using the plain files (easier and faster to edit), the new readings are between 60-70 ms (adequate for that file sizes) from the initial 40-50 ms. Also RAM consumption increases using compression.

The whole system `ferrite` + `initramfs.cpio` size is 4MB and 2MB compressed. Despite the size is comparable with a `virtio` minimal Linux embedded system (e.g. [uChaoSys](https://github.com/robang74/uchaosys) Linux 5.15.2xx LTS), it takes between 2x and 3x times the memory, at boot completion. Anyway, since Ferrite (derived from Linux 7.3.6) is still under early and heavy development, a more precise comparison is premature, and a rough one, sufficient.

---

### Licensing

The licensing policy isn't specifically oriented in favor of a license rather than others. In fact, documentation is shared under Creative Commons terms, the building system under GPLv3, while the initramfs is a composition of components each of them with its own license varying from MIT to GPLv2. Which should not surprise because many integration projects are facing the same variety and even more.

The GPLv3 has been [chose](https://github.com/lxe/ferrite/issues/6#issuecomment-7556201847) to protect the building system because it is the most restrictive of all those included. Therefore, whoever complies with GPLv3 is granted to be fine with all the others. Conversely, whoever prefers not to comply, they have to investigate each single component licensing terms. GitHub supports GPLv3 over GPLv2, for example.
