## BML

Bare Metal Linux.

Originally and still the name for the internal IBM project to run Linux on bare metal, ie. without using a hypervisor of any kind.

Also used to refer to Linux running on bare metal in the general sense, ie. on OpenPower machines.

## CHRP

[Common Hardware Reference Platform](https://en.wikipedia.org/wiki/Common_Hardware_Reference_Platform).

A mid-1990's specification developed by Apple, IBM, and Motorola after PReP. It specified the use of Open Firmware and RTAS.

The spec allows 64-bit CPUs, but in Linux it is a 32-bit only platform. 64-bit machines with OF/RTAS are pseries.

Example machine is the [IBM B50](https://t2sde.org/hardware/server/IBM/7046-B50/?hardware/server/IBM/7046-B50).

https://web.archive.org/web/20110326120213/http://penguinppc.org/otherhw/
 
## DD

A processor level.

The first version of a processor is DD1, the second is DD2 etc. Sometimes there are point releases with minor changes, eg. DD2.1 DD2.2 etc.

## Device Tree

The device tree concept originates from Open Firmware. In that context it as a data structure owned by Open Firmware which describes the hardware in the system as a tree structure.

When running as a client of Open Firmware, Linux can inspect the device tree via Open Firmware calls. However during boot Linux takes over from Open Firmware, so to retain access to the information in the device tree Linux "flattens" the contents of the device tree into an in-memory data structure that Linux owns. This is referred to as a "flattened device tree" or "FDT".

The flattened device tree was adopted by parts of the ARM ecosystem to pass information from firmware to Linux, which lead to the creation of the [devicetree.org](https://www.devicetree.org/) specification.

Linux running as a pseries guest uses Open Firmware and flattens the device tree itself during boot. On powernv systems a flattened device tree is passed to Linux by skiboot.

## iSeries

Used to refer to platform code in Linux that allowed Linux to run on [PowerPC-AS](https://en.wikipedia.org/wiki/IBM_RS64) processors under [OS/400](https://en.wikipedia.org/wiki/IBM_i). Originally it was a marketing name at some point in time for those systems.

iSeries was an evolution of the [AS/400](https://en.wikipedia.org/wiki/IBM_AS/400), which in turn evolved out of System/38. Since the mid 2000's they are officially referred to as "System i" which is often abreviated just to "i", as compared to "Z" (s390) and "P" (Power).

Later the iSeries and pSeries systems converged and Linux [dropped support](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=8ee3e0d69623cd74f626cbd2b9f237ad45519e3f) for running under OS/400.

The operating system on these systems, now called "IBM i", runs the CPU in a different mode called "tags active". IBM does not publish much on tags active mode, but there are some public details [here](https://web.archive.org/web/20210723021907/http://mrfunk.info/?page_id=5).

## FSP

Flexible Service Processor.

Similar to a BMC, small processor that powers on and manages the system. Used in all older Power systems and some newer ones.

## GA

General Availability. ie. something is released as a product.

## KVM

Kernel Virtual Machine.

Code in the Linux kernel that allows Linux to act as a hypervisor, ie. run guest virtual machines.

Some of the code is generic, ie. works across architectures, but there is also a significant amount of architecture specific code.

https://www.kernel.org/doc/html/latest/virt/kvm/api.html

## KVM HV

The mode of KVM where Linux runs as the true hypervisor, ie. in hypervisor mode, and guests run in supervisor mode. This is only possible when Linux is running bare metal.

## KVM PR

The mode of KVM where Linux runs in supervisor mode (not hypervisor mode), and guests run in PR mode, ie. userspace, and trap into the kernel for any privileged behaviour. Can run on top of PowerVM.

## LPAR

Logical Partitions.

https://en.wikipedia.org/wiki/Logical_partition

Similar to guests or virtual machines, often used interchangably.

## OpenBMC

An open source Linux distribution for BMCs.

https://en.wikipedia.org/wiki/OpenBMC

Used on some OpenPower and Power machines.

## Open Firmware

The [standard](https://en.wikipedia.org/wiki/Open_Firmware) that defines the firmware interface used for pseries LPARs/guests at boot. Also used on some older 64-bit bare metal machines, and some 32-bit machines.

Specified in [IEEE 1275](https://www.openfirmware.info/data/docs/of1275.pdf).

Open Firmware is where the "device tree" concept originates.

## Partition Firmware (PFW)

Common name for the firmware component of PowerVM, provides SMS and Open Firmware to guests running under phyp.

## phyp

The hypervisor component of PowerVM. It runs bare metal and configures the machine to run guests, aka. LPARs.

## powernv

The name `powernv` refers to a specific platform within the kernel tree, `arch/powerpc/platforms/powernv`. A platform is a collection of code to deal with the firmware, devices and so on found on a particular type of machine.

The name `powernv` stands for `power non-virtualised` and is meant to differentiate it from the `pseries` platform, which is always para-virtualised and assumes the presence of a hypervisor. In contrast the `powernv` platform can run "bare metal", ie. without a hypervisor. In fact when KVM is enabled a `powernv` machine can be a hypervisor for guests running Linux or other operating systems.

The `powernv` platform does more or less assume the presence of `skiboot` aka `OPAL/opal`, which is the open source low level firmware written by IBM. However both Linux and skiboot run with the same privilege, so Linux is in full control of the machine.

## Power

The ISA (Instruction Set Architecture) is called the `Power ISA`, since version 2.03 in 2006.

People also use `Power` as a general term for the architecture, the CPUs (`Power9`) and so on.

## POWER

The name `POWER` refers to several things. It's the name of the [original instruction set architecture](https://en.wikipedia.org/wiki/IBM_POWER_instruction_set_architecture) (ISA) which was implemented by the [POWER and POWER2](https://en.wikipedia.org/wiki/IBM_POWER_microprocessors) CPUs.

It's also still the name used to refer to IBM CPUs, eg. POWER8, POWER9. Although those are sometimes also spelled Power8, Power9 when less shouting is desirable.

## PowerPC

The name [`PowerPC`](https://en.wikipedia.org/wiki/PowerPC) refers to the ISA created by Apple, IBM and Motorola which succeeded the `POWER ISA`, up until it was renamed the `Power ISA` in 2006.

`PowerPC` is also used as a general or marketing term for systems using `PowerPC` or `Power ISA` CPUs, from many companies, including Apple, IBM, Motorola, P.A. Semi, Sony (PS3), Microsoft (xbox360) etc.

## Power.org

From [wikipedia](https://en.wikipedia.org/wiki/Power.org):

> Power.org was an organization whose purpose was to develop, enable and promote Power Architecture technology. Its objective was to establish open standards, guidelines, best practices and certifications for Power Architecture, and to drive adoption of the platform.

## PowerVM

Easily confused with `powernv` is `PowerVM`. This is the name for IBM's [proprietary hypervisor](https://en.wikipedia.org/wiki/PowerVM), which runs on some Power systems sold by IBM.

The actual hypervisor component is commonly referred to as "phyp".

When Linux runs on `PowerVM` it uses the `pseries` platform code, which uses the `PAPR` para-virtualised kernel/hypervisor API.

## powerpc

We use `powerpc` to refer to the name of the kernel architecture, ie. `arch/powerpc`. This encompasses the 32-bit and 64-bit code bases that used to live in `arch/ppc` and `arch/ppc64`.

## ppc

Written in lowercase, `ppc` refers to the 32-bit kernel architecture, `arch/ppc`, that was merged into `arch/powerpc`.

It was and remains the value returned by `uname -m` for 32-bit machines.

Note that it's pronounced pee-pee-cee. We also use `ppc` in various places in the code as a shortened version of `powerpc`, because it's good for keeping identifiers shorter.

## ppc64

Again in lowercase, `ppc64` refers to the 64-bit kernel architecture `arch/ppc64` that was merged into `arch/powerpc`.

It was and remains the value returned by `uname -m` for 64-bit **big endian** machines.

## ppc64le

`ppc64le` is the value returned by `uname -m` for 64-bit **little endian** machines. The code that supports that exists in `arch/powerpc` and is largely the same as the `ppc64` code, with some changes to support little endian.

## PReP

[PowerPC Reference Platform](https://en.wikipedia.org/wiki/PowerPC_Reference_Platform)

An early 90's specification developed originally by IBM & Apple, though Apple pulled out at some point. Superseded by CHRP. Not a platform in Linux.

## pSeries

Refers to [platform code](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/powerpc/platforms/pseries) in Linux that allows Linux to run para-virtualised on Power processors.

Originally it was a marketing name for Power processors based systems, later changed to "System p" and then ["Power Systems"](https://en.wikipedia.org/wiki/IBM_Power_Systems).

It's also used in Qemu to refer to the machine type that emulates a para-virtualised Power system.

Contrast with the `powernv` platform which allows Linux to run on bare metal Power systems.

## OpenPOWER

From [wikipedia](https://en.wikipedia.org/wiki/OpenPOWER_Foundation):

> The OpenPOWER Foundation is a collaboration around Power ISA-based products initiated by IBM and announced as the "OpenPOWER Consortium" on August 6, 2013.

`OpenPOWER` is also sometimes used to refer to `Power ISA` machines that are either not manufactured by IBM, or IBM machines that do not run `PowerVM`, however that is mostly a marketing distinction, rather than a technical one.

## skiboot

Part of the firmware used on OpenPOWER systems. Also used as part of BML since Power9.

skiboot implements the OPAL API, and is the only functional implementation of the OPAL API, so "skiboot" and "OPAL" are sometimes used interchangably.

https://github.com/open-power/skiboot

## SLOF

Slimline Open Firmware, or Segher's Lame Open Firmware.

An open source Open Firmware implementation. Used by qemu for pseries guests, as well as
on some old bare metal machines.

https://github.com/aik/SLOF
