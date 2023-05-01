# Booting a powerpc kernel with Qemu

## Installing Qemu

    sudo apt-get install qemu-system-ppc

Or on Fedora:

    sudo dnf install qemu-system-ppc-core

## Getting a rootdisk

There are root disks built by Guenter Roeck available here:

https://github.com/groeck/linux-build-test/tree/master/rootfs

 - [64-bit Little Endian (ppc64le)](https://github.com/groeck/linux-build-test/raw/master/rootfs/ppc64/rootfs-el.cpio.gz)
 - [64-bit Big Endian (ppc64)](https://github.com/groeck/linux-build-test/raw/master/rootfs/ppc64/rootfs.cpio.gz)
 - [32-bit Big Endian (ppc)](https://github.com/groeck/linux-build-test/raw/master/rootfs/ppc/rootfs.cpio.gz)

## Running

    qemu-system-ppc64 -M pseries -m 1G -nographic -vga none -kernel vmlinux -initrd rootfs-el.cpio.gz -append noreboot 

The system will boot to a shell.

````
# cat /proc/cpuinfo 
processor       : 0
cpu             : POWER9 (architected), altivec supported
clock           : 1000.000000MHz
revision        : 2.0 (pvr 004e 1200)

timebase        : 512000000
platform        : pSeries
model           : IBM pSeries (emulated by qemu)
machine         : CHRP IBM pSeries (emulated by qemu)
MMU             : Radix
````

Shutdown with `halt`.

## Faster boot

Qemu 7.0 was released with a replacement for SLOF called VOF that is much quicker. SLOF is still the default, so VOF must be enabled on the command line:

```
qemu-system-ppc64 -M pseries,x-vof=on -m 1G -nographic -vga none -kernel vmlinux -initrd rootfs-el.cpio.gz -append noreboot
```

It can be used with both KVM and TCG.

## PowerNV

Qemu can also run a powernv machine (simulation of bare metal):

https://qemu.readthedocs.io/en/latest/system/ppc/powernv.html

## Network

`-device e1000e,netdev=nic -netdev user,id=nic`

## KVM issues

If you're using KVM, and see:

```
ioctl(KVM_CREATE_VM) failed: 22 Invalid argument
qemu-system-ppc64: failed to initialize KVM: Invalid argument
```

then you're probably missing the correct KVM backend (`kvm_hv`/`kvm_pr`).

If you get ENODEV when trying to load the KVM backend:

```
modprobe: ERROR: could not insert 'kvm_hv': No such device
```

then your CPU isn't supported by your current kernel. (Note that POWER9 is currently only supported as a KVM host when running in radix mode.)
