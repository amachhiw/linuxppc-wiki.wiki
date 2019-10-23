An attempt to explain some of the confusing terminology we use.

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

## powernv

The name `powernv` refers to a specific platform within the kernel tree, `arch/powerpc/platforms/powernv`. A platform is a collection of code to deal with the firmware, devices and so on found on a particular type of machine.

The name `powernv` stands for `power non-virtualised` and is meant to differentiate it from the `pseries` platform, which is always para-virtualised and assumes the presence of a hypervisor. In contrast the `powernv` platform can run "bare metal", ie. without a hypervisor. In fact when KVM is enabled a `powernv` machine can be a hypervisor for guests running Linux or other operating systems.

The `powernv` platform does more or less assume the presence of `skiboot` aka `OPAL/opal`, which is the open source low level firmware written by IBM. However both Linux and skiboot run with the same privilege, so Linux is in full control of the machine.

## PowerVM

Easily confused with `powernv` is `PowerVM`. This is the name for IBM's [proprietary hypervisor](https://en.wikipedia.org/wiki/PowerVM), which runs on some Power systems sold by IBM.

When Linux runs on `PowerVM` it uses the `pseries` platform code, which uses the `PAPR` para-virtualised kernel/hypervisor API.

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

## OpenPOWER

From [wikipedia](https://en.wikipedia.org/wiki/OpenPOWER_Foundation):

> The OpenPOWER Foundation is a collaboration around Power ISA-based products initiated by IBM and announced as the "OpenPOWER Consortium" on August 6, 2013.

`OpenPOWER` is also sometimes used to refer to `Power ISA` machines that are either not manufactured by IBM, or IBM machines that do not run `PowerVM`, however that is mostly a marketing distinction, rather than a technical one.

