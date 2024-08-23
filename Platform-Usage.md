The arch/powerpc code base supports many different platforms, and CPUs. This page tries to
gather notes on which platforms are still in use, available, etc. and which are becoming
obsolete.

# 64-bit

## Book3S

### pseries / powernv

Still developed & sold by IBM.

IBM LPARs use the `pseries` platform, as does the QEMU `pseries` machine type.

[Raptor Computing](https://www.raptorcs.com/) "Talos II" and "Blackbird" machines are `powernv`.

Various other OpenPower branded machines also boot `powernv`.

QEMU also has support for a `powernv` machine type.

### powermac

Bugs semi-regularly reported by Erhard F. on his G5 (2023).

Testable in qemu with `qemu-system-ppc64 -M mac99`.

### PS3

Maintained by Geoff Levand.

Still some active users, "more users now than a few years ago" [according to Geoff](https://lore.kernel.org/linuxppc-dev/a449698b-93f5-0742-77fe-5699544eab5c@infradead.org/) (2023).

No qemu support.

### Cell

Shares the base Cell CPU enablement and `spufs` code with PS3.

OzLabs still has one hooked up for automated boot testing, which helps ensure that PS3 doesn't regress.

Latest hardware (QS22) released in 2008 and withdrawn from marketing in 2012.

No qemu support.

### pasemi

Used in the [AmigaOne X1000](https://en.wikipedia.org/wiki/AmigaOne_X1000), which still has
[active users](https://forum.hyperion-entertainment.com/viewforum.php?f=35&sid=d499a872768d6d7023fc2e8fa2edaf6e),
and some users testing [upstream kernels](https://forum.hyperion-entertainment.com/viewtopic.php?f=35&t=4738&start=270).

Bugs semi-regularly reported by Christian Zigotzky, eg.
[December 2022](https://lore.kernel.org/all/747e3240-bb3f-3a0c-e998-02f3b4826704@xenosoft.de/).

Orphan [since 2016](https://git.kernel.org/torvalds/c/56a5b8da29fb72816b8b6b0ae97985ac28d09c79).

Less than 3K SLOC in total, and removing the platform wouldn't free up much other code.

No qemu support.

### Maple

Used by the "Bimini" machine, aka. ["YDL Powerstation"](https://lwn.net/Articles/285538/),
hardware was [similar to a Quad G5](https://web.archive.org/web/20081108004452/http://www.terrasoftsolutions.com/products/powerstation/breakdown.shtml),
but different firmware.

The Terra Soft product page has been 404 since ~2011.

Even amongst PPC enthusiasists these machines were rare [see comments](https://www.talospace.com/2019/01/ibms-power9-retrospective-is-little-one.html).

Also used in IBM JS20/JS21 blades.

Less than 2K SLOC in total, and removing the platform wouldn't free up much other code.

No qemu support.

## Book3E

### 85xx (64-bit)

Bug reported by [David Engraf](https://lore.kernel.org/linuxppc-dev/20240207092758.1058893-1-david.engraf@sysgo.com/) (2024).

In use by Christian Zigotzky on [A-EON AmigaOne X5000](https://lore.kernel.org/all/fc43f9eb-a60f-5c4a-a694-83029234a9c4@xenosoft.de) (based on NXP P5020 or P5040)(2023).

PowerPC Laptop folks are [still interested](https://marc.info/?l=qemu-ppc&m=167010779223370) (2023).
<!-- Message-Id: RMC7QB$5B0997B51DD0E517FD172ABA608D6B34@locati.it -->

Supported in [OpenWRT](https://github.com/openwrt/openwrt/tree/master/target/linux/qoriq) with v5.15 (2023).

Chris Packham has a [T2081RDB](https://lore.kernel.org/all/2ea08951-3613-4ed5-a2b2-dd4887105ac3@alliedtelesis.co.nz) (e6500?) that boots.

Testable in qemu with `qemu-system-ppc64 -M ppce500 -cpu e6500`.

# 32-bit

## Book3S

### powermac

Bugs semi-regularly reported by Erhard F. on his PowerMac G4 (2023).

G4 Mac-mini (PowerMac10,1) breakage reported by [Kolbjørn Barmen](https://lore.kernel.org/linuxppc-dev/62d248bb-e97a-25d2-bcf2-9160c518cae5@kolla.no/) and G4 (PowerMac3,6) [Jonáš Vidra](https://lore.kernel.org/linuxppc-dev/3b6441b8-06e6-45da-9e55-f92f2c86933e@ufal.mff.cuni.cz/) (2024).

Testable in qemu with `qemu-system-ppc -M mac99`.

### 512x

Freescale/NXP e300 CPUs.

NXP Documentation, [MPC5121e](https://www.nxp.com/products/processors-and-microcontrollers/legacy-mpu-mcus/mobilegt-51xx-52xx/32-bit-power-architecture-microcontrollers:MPC5121e),
[MPC5125](https://www.nxp.com/products/processors-and-microcontrollers/legacy-mpu-mcus/mobilegt-51xx-52xx/32-bit-microprocessor:MPC5125).

Last kernel activity `1a4bb93f7955 ("powerpc/512x: add LocalPlus Bus FIFO device driver")` (2015).

NXP [not maintaining Linux for MPC5125](https://community.nxp.com/t5/MPC5xxx/Hi-Linux-version-4-x/m-p/674834).

### 52xx

Freescale/NXP 603e CPUs.

NXP Documentation, [MPC5200](https://www.nxp.com/products/processors-and-microcontrollers/legacy-mpu-mcus/mobilegt-51xx-52xx/32-bit-microcontrollers:MPC5200),
[MPC5200B](https://www.nxp.com/products/processors-and-microcontrollers/legacy-mpu-mcus/mobilegt-51xx-52xx/32-bit-mcu-for-automotive-consumer-industrial-applications:MPC5200B).

https://en.wikipedia.org/wiki/PowerPC_5000#MPC52xx

Notably used by the [Genesi Efika](https://genesi.company/products/openclient/5200b),
which was sold as a consumer device [until 2007](https://en.wikipedia.org/wiki/Efika).

Last kernel activity `2bf75084f6d9 ("powerpc/52xx: fix build breakage for MPC5200 LPBFIFO module")` (2013).

### 82xx

[NXP Documentation](https://www.nxp.com/products/processors-and-microcontrollers/legacy-mpu-mcus/powerquicc-processors:POWERQUICC_HOME#powerquicc-ii-mpc82xx).

Last kernel activity `5d1d67e361ea ("powerpc/82xx: add SPI support for mgcoge")` (2012).

### 83xx

[NXP Documentation](https://www.nxp.com/products/processors-and-microcontrollers/legacy-mpu-mcus/powerquicc-processors:POWERQUICC_HOME#powerquicc-ii-pro-mpc83xx).

Still in use by [Christophe](https://lore.kernel.org/all/a1e955cb-f48d-4630-6c9d-2fb3e2212aff@csgroup.eu/) (2023).

Still used by [Joakim Tjernlund](https://lore.kernel.org/all/1b9d4d586ae7bb5cddbb97fbc9ec7de1c475afee.camel@infinera.com/) (2023).

### 86xx

[e600 CPUs](https://en.wikipedia.org/wiki/PowerPC_e600), formerly [74xx](https://en.wikipedia.org/wiki/PowerPC_G4) aka G4.

Last kernel activity `97493e2e9eed ("powerpc/86xx: Add support for Emerson/Artesyn MVME7100")` (2016).

### amigaone

Last kernel activity `54b318aa5211 ("powerpc/amigaone: Add platform support for AmigaOne")` (2009).

### chrp

[Pegasos / Pegasos II machines](https://en.wikipedia.org/wiki/Pegasos).

Boot failure on Pegaos II [reported with no details](https://lore.kernel.org/all/1309126453.3093.1555.camel@localhost/) in 2011.

Boot failure on qemu pegasos2 model [reported](https://lore.kernel.org/all/20210716221159.3587039-1-linux@roeck-us.net/) in 2021.

### embedded6xx

Boot regression on Wii [reported](https://lore.kernel.org/all/YIWNZI4YhFuRZwHg@latitude/) by Jonathan Neuschäfer (2021).

New [RTC driver](https://git.kernel.org/torvalds/c/c636783d594f6cfc95db51c796761719317ce5eb) for Wii & Wii-U added by Emmanuel Gil Peyrot (2021).

Wii-U support [in development](https://patchwork.ozlabs.org/project/linuxppc-dev/list/?series=329083) (2023).

## 85xx (32-bit)

[NXP Documentation](https://www.nxp.com/products/processors-and-microcontrollers/legacy-mpu-mcus/powerquicc-processors:POWERQUICC_HOME#powerquicc-iii-mpc85xx).

Active work being done by Pali Rohár for P2020 (2023).

Support for [new boards added to OpenWRT](https://github.com/openwrt/openwrt/commit/765f66810a3324cc35fa6471ee8eeee335ba8c2b) with v5.15 (2023), [latest state](https://github.com/openwrt/openwrt/tree/main/target/linux/mpc85xx).

Some development boards [proposed for removal](https://lore.kernel.org/linuxppc-dev/20230221194637.28436-1-paul.gortmaker@windriver.com/) (2023).

Testable in qemu with `qemu-system-ppc -M ppce500 -cpu e500mc`.

## 8xx

[NXP Documentation](https://www.nxp.com/products/processors-and-microcontrollers/legacy-mpu-mcus/powerquicc-processors:POWERQUICC_HOME#powerquicc-i-mpc8xx).

Actively maintained by Christophe.

No qemu support.

### MPC885

Still in use in by [Christophe](https://lore.kernel.org/all/a1e955cb-f48d-4630-6c9d-2fb3e2212aff@csgroup.eu/) (2023).

### MPC866

Was used by [Christophe](https://lore.kernel.org/all/a1e955cb-f48d-4630-6c9d-2fb3e2212aff@csgroup.eu/).

## 40x

Proposed for removal in
[March 2020](https://lore.kernel.org/linuxppc-dev/40899eb1b8f10da3706acd06c3d46d2418c8886e.1585635837.git.christophe.leroy@c-s.fr/) and
[December 2020](https://lore.kernel.org/linuxppc-dev/8f378fb93b8b180501443056a4d791b8d8335339.1607519069.git.christophe.leroy@csgroup.eu/),
no replies from any users.

There was a
[long thread](https://lore.kernel.org/qemu-devel/20210927044808.73391-1-david@gibson.dropbear.id.au/)
on the qemu list, which also didn't surface any actual users (2021).

OpenWRT [dropped support in 2019](https://github.com/openwrt/openwrt/commit/406a3826dcbb48b5ea42f2d9e96ff92721a6440a).

## 44x

PPC47x used in some IBM FSPs (2023).

Testable in qemu with `qemu-system-ppc -M bamboo`
