BML
---

Bare Metal Linux.

Originally and still the name for the internal project to run Linux on bare metal, ie. without using a hypervisor of any kind.

Also used to refer to Linux running on bare metal in the general sense, ie. on OpenPower machines.

KVM
---

Kernel Virtual Machine.

Code in the Linux kernel that allows Linux to act as a hypervisor, ie. run guest virtual machines.

https://www.kernel.org/doc/html/latest/virt/kvm/api.html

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

PowerVM
-------

The product name for IBM's proprietary hypervisor for Power systems.

https://en.wikipedia.org/wiki/PowerVM

The actual hypervisor component is commonly referred to as "phyp".

SLOF
----

Slimline Open Firmware, or Segher's Lame Open Firmware.

https://github.com/aik/SLOF
