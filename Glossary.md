BML
---

Bare Metal Linux.

Originally and still the name for the internal project to run Linux on bare metal, ie. without using a hypervisor of any kind.

Also used to refer to Linux running on bare metal in the general sense, ie. on OpenPower machines.

DD
--

A processor level.

The first version of a processor is DD1, the second is DD2 etc. Sometimes there are point releases with minor changes, eg. DD2.1 DD2.2 etc.

iSeries
-------

Used to refer to platform code in Linux that allowed Linux to run on [PowerPC-AS](https://en.wikipedia.org/wiki/IBM_RS64) processors under [OS/400](https://en.wikipedia.org/wiki/IBM_i). Originally it was a marketing name at some point in time for those systems.

iSeries was an evolution of the [AS/400](https://en.wikipedia.org/wiki/IBM_AS/400), which in turn evolved out of System/38. Since the mid 2000's they are officially referred to as "System i" which is often abreviated just to "i", as compared to "Z" (s390) and "P" (Power).

Later the iSeries and pSeries systems converged and Linux [dropped support](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=8ee3e0d69623cd74f626cbd2b9f237ad45519e3f) for running under OS/400.

The operating system on these systems, now called "IBM i", runs the CPU in a different mode called "tags active". IBM does not publish much on tags active mode, but there are some public details [here](https://web.archive.org/web/20210723021907/http://mrfunk.info/?page_id=5).

FSP
---

Flexible Service Processor.

Similar to a BMC, small processor that powers on and manages the system. Used in all older Power systems and some newer ones.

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

OpenBMC
-------

An open source Linux distribution for BMCs.

https://en.wikipedia.org/wiki/OpenBMC

Used on some OpenPower and Power machines.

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

pSeries
-------

Refers to [platform code](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/powerpc/platforms/pseries) in Linux that allows Linux to run para-virtualised on Power processors.

Originally it was a marketing name for Power processors based systems, later changed to "System p" and then ["Power Systems"](https://en.wikipedia.org/wiki/IBM_Power_Systems).

It's also used in Qemu to refer to the machine type that emulates a para-virtualised Power system.

Contrast with the `powernv` platform which allows Linux to run on bare metal Power systems.

SLOF
----

Slimline Open Firmware, or Segher's Lame Open Firmware.

https://github.com/aik/SLOF
