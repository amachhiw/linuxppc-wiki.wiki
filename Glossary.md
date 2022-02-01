BML
---

Bare Metal Linux.

Originally and still the name for the internal project to run Linux on bare metal, ie. without using a hypervisor of any kind.

Also used to refer to Linux running on bare metal in the general sense, ie. on OpenPower machines.

GA
--

General Availability. ie. something is released as a product.

KVM
---

Kernel Virtual Machine.

Code in the Linux kernel that allows Linux to act as a hypervisor, ie. run guest virtual machines.

Some of the code is generic, ie. works across architectures, but there is also a significant amount of architecture specific code.

https://www.kernel.org/doc/html/latest/virt/kvm/api.html

KVM PR
------

The mode of KVM where Linux runs in supervisor mode (not hypervisor mode), and guests run in PR mode, ie. userspace, and trap into the kernel for any privileged behaviour. Can run on top of PowerVM.

KVM HV
------

The mode of KVM where Linux runs as the true hypervisor, ie. in hypervisor mode, and guests run in supervisor mode. This is only possible when Linux is running bare metal.

LPAR
----

Logical Partitions.

https://en.wikipedia.org/wiki/Logical_partition

Similar to guests or virtual machines, often used interchangably.

phyp
----

The hypervisor component of PowerVM. It runs bare metal and configures the machine to run guests, aka. LPARs.

Platform Firmware
-----------------

Common name for the firmware component of PowerVM, provides SMS and Open Firmware to guests running under phyp.

powerpc, ppc, ppc64, ppc64le, powernv, Power, POWER, PowerPC, Power.org, OpenPower
----------------------------------------------------------------------------------

See [Terminology: powerpc, POWER etc](https://github.com/linuxppc/wiki/wiki/Terminology:-powerpc,-POWER-etc)

PowerVM
-------

The product name for IBM's proprietary hypervisor for Power systems.

https://en.wikipedia.org/wiki/PowerVM

The actual hypervisor component is commonly referred to as "phyp".

See also [Terminology: powerpc, POWER etc](https://github.com/linuxppc/wiki/wiki/Terminology:-powerpc,-POWER-etc)

SLOF
----

Slimline Open Firmware, or Segher's Lame Open Firmware.

https://github.com/aik/SLOF
