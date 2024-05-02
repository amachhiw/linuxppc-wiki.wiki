 Vulnerability | CPU             | Mitigation                              | Kernel control? |
 --------------|-----------------|-----------------------------------------|-----------------|
 Spectre v1    | Power8 / Power9 | No-speculation barrier<sup>1</sup>      | Yes             |
 Spectre v2    | Power8 / Power9 | Indirect branch cache disabled          | No              | 
 Spectre v2    | Power8 / Power9 | bcctrl serialisation<sup>2</sup>        | No              |
 Spectre v2    | Power9N DD2.3   | Count cache flush                       | Yes             |
 Meltdown      | Power8 / Power9 | RFI Flush, L1D private per thread       | Yes             |
 Spectre v4    | Power8 / Power9 | Store-to-load flush barrier<sup>3</sup> | Yes             |
 CVE-2020-4788 | Power9          | Flush after user access                 | Yes             |

**1**: Only mitigates code that has been patched to use the barrier.

**2**: Only protects against the vulnerability inside the kernel.

**3**: Only protects the kernel entry/exit paths that use the barrier.

## Displaying the state of mitigations

To show the state of mitigations run the following command:
```
grep . /sys/devices/system/cpu/vulnerabilities/*
```

The output will be *something* like:

```
/sys/devices/system/cpu/vulnerabilities/l1tf:Mitigation: RFI Flush, L1D private per thread
/sys/devices/system/cpu/vulnerabilities/meltdown:Mitigation: RFI Flush, L1D private per thread
/sys/devices/system/cpu/vulnerabilities/spec_store_bypass:Mitigation: Kernel entry/exit barrier (eieio)
/sys/devices/system/cpu/vulnerabilities/spectre_v1:Mitigation: __user pointer sanitization, ori31 speculation barrier enabled
/sys/devices/system/cpu/vulnerabilities/spectre_v2:Mitigation: Indirect branch cache disabled, Software link stack flush
```

The exact values depend on *exact* CPU revision, firmware level, and kernel command line arguments.

## Firmware information

### powernv

On powernv (bare metal) systems you can see the state of mitigations that the firmware has communicated to the OS by looking in `/proc`:

```
ls /proc/device-tree/ibm,opal/fw-features/*/enabled
```

Output will be *something* like:
```
/proc/device-tree/ibm,opal/fw-features/fw-branch-hints-honored/enabled
/proc/device-tree/ibm,opal/fw-features/fw-count-cache-disabled/enabled
/proc/device-tree/ibm,opal/fw-features/fw-l1d-thread-split/enabled
/proc/device-tree/ibm,opal/fw-features/inst-l1d-flush-trig2/enabled
/proc/device-tree/ibm,opal/fw-features/inst-spec-barrier-ori31,31,0/enabled
/proc/device-tree/ibm,opal/fw-features/needs-l1d-flush-msr-hv-1-to-0/enabled
/proc/device-tree/ibm,opal/fw-features/needs-l1d-flush-msr-pr-0-to-1/enabled
/proc/device-tree/ibm,opal/fw-features/needs-spec-barrier-for-bound-checks/enabled
/proc/device-tree/ibm,opal/fw-features/speculation-policy-favor-security/enabled
/proc/device-tree/ibm,opal/fw-features/tm-suspend-mode/enabled
```

The system needs a hostboot containing at least commit [`fcf7d0e3f5 ("Large update for security")`](https://github.com/open-power/hostboot/commit/fcf7d0e3f5fe8013b8f88a70a4f69cb5c0efc38b).

## pseries

On pseries (KVM guest or PowerVM LPAR), you can't directly observe the values passed by firmware, as they are communicated via an hcall. However you can dump the set of flags the kernel has established based on the result of the hcall.

```
sudo cat /sys/kernel/debug/powerpc/security_features
```

Output will be *something* like:
```
0x00000000000013a5
```

Refer to the `SEC_FTR` flags in [arch/powerpc/include/asm/security_features.h](https://git.kernel.org/pub/scm/linux/kernel/git/powerpc/linux.git/tree/arch/powerpc/include/asm/security_features.h) to decode the value.

The value above decodes as:

```
0x13a5 = 0x1000 | 0x200 | 0x100 | 0x20 | 0x80 | 0x1 | 0x4

// Software required to flush link stack on context switch
#define SEC_FTR_FLUSH_LINK_STACK	0x0000000000001000ull

// Firmware configuration indicates user favours security over performance
#define SEC_FTR_FAVOUR_SECURITY		0x0000000000000200ull

// A speculation barrier should be used for bounds checks (Spectre variant 1)
#define SEC_FTR_BNDS_CHK_SPEC_BAR	0x0000000000000100ull

// Indirect branch prediction cache disabled
#define SEC_FTR_COUNT_CACHE_DISABLED	0x0000000000000020ull

// The L1-D cache should be flushed on MSR[PR] 0->1 transition (kernel to userspace)
#define SEC_FTR_L1D_FLUSH_PR		0x0000000000000080ull

// The L1-D cache can be flushed with ori r30,r30,0
#define SEC_FTR_L1D_FLUSH_ORI30		0x0000000000000001ull

// ori r31,r31,0 acts as a speculation barrier
#define SEC_FTR_SPEC_BAR_ORI31		0x0000000000000004ull
```

## Disabling mitigations

Some mitigations can be controlled by the kernel at boottime/runtime.

They can be disabled by booting with `mitigations=off` on the kernel command line.

Or individual mitigations can be controlled using `no_rfi_flush`/`nopti`,
`nospectre_v1`, `nospectre_v2`, `no_stf_barrier`, `nospec_store_bypass_disable`,
`no_uaccess_flush`.

Some can be controlled at runtime via debugfs, as a group:

```
# cd /sys/kernel/debug/powerpc
# echo 0 | tee rfi_flush stf_barrier count_cache_flush barrier_nospec uaccess_flush
```

Or individually:
```
# cd /sys/kernel/debug/powerpc
# echo 0 > rfi_flush
```

And/or they can be (re)enabled by echoing `1` instead of `0`.

## Firmware mitigation control

The mitigations that can't be controlled by the kernel may be controllable via
firmare settings at IPL time.

On FSP systems these are available via the ASMI menus, under `System Configuration -> Speculative Execution Control`. Note that when the system is set to `Speculative execution fully enabled` firmware tells the kernel that the vulnerabilities are not present, so reporting such as the `sysfs` files and `lscpu` will show `Not affected`, which is misleading.

On BMC systems they may be controllable via the BMC.

Create the file `/var/lib/obmc/cfam_overrides` on the BMC, with the following contents:
```
# Control speculative execution mode
0 0x283a 0x00000000  # 0 = kernel & user protection (safest), 1 (kernel only), 2 (no protection)
0 0x283F 0x20000000  # Indicate override register is valid
```

Power off/on the host system for the changes to take effect.

[More details here](https://wiki.raptorcs.com/wiki/Configuring_Spectre_Protection_Level).

# Power 9 firmware feature flags

Extracted from [the hostboot source](https://raw.githubusercontent.com/open-power/hostboot/master/src/usr/hdat/hdatiplparms.H)

Feature                                   | DD ⩽ 2.1  |       |       | DD 2.2  |       |       | DD 2.3 |       |       |       |       | 
------------------------------------------|-----------|-------|-------|---------|-------|-------|--------|-------|-------|-------|-------|
**Risk level →**                          | **0**     | **1** | **2** | **0**   | **1** | **2** | **0**  | **1** | **2** | **4** | **5** | 
fw-bcctrl-serialized                      | -         | on    | -     | -       | on    | -     | -      | on    | -     | -     | -     | 
fw-branch-hints-honored                   | on        | on    | -     | on      | on    | -     | on     | on    | -     | -     | -     | 
fw-count-cache-disabled                   | on        | -     | -     | on      | -     | -     | on     | -     | -     | -     | -     | 
fw-count-cache-flush-bcctr2,0,0           | -         | -     | -     | -       | -     | -     | -      | -     | -     | on    | -     | 
fw-l1d-thread-split                       | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
fw-ltptr-serialized                       | -         | -     | -     | -       | -     | -     | -      | -     | -     | -     | -     | 
inst-l1d-flush-ori30,30,0                 | -         | -     | -     | -       | -     | -     | -      | -     | -     | -     | -     | 
inst-l1d-flush-trig2                      | -         | -     | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
inst-spec-barrier-ori31,31,0              | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
inst-thread-reconfig-control-trig0-1      | -         | -     | -     | -       | -     | -     | -      | -     | -     | -     | -     | 
needs-count-cache-flush-on-context-switch | -         | -     | -     | -       | -     | -     | -      | -     | -     | on    | -     | 
needs-l1d-flush-msr-hv-1-to-0             | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
needs-l1d-flush-msr-pr-0-to-1             | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
needs-pmu-restricted                      | -         | -     | -     | -       | -     | -     | -      | -     | -     | -     | -     | 
needs-spec-barrier-for-bound-checks       | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
speculation-policy-favor-security         | on        | on    | -     | on      | on    | -     | on     | on    | -     | on    | -     | 
tm-suspend-mode                           | -         | -     | -     | on      | on    | on    | on     | on    | on    | on    | on    | 
user-mode-branch-speculation              | on        | -     | -     | -       | on    | -     | -      | on    | -     | -     | -     | 

Risk level | Description
-----------|-------------
0          | Full security
1          | User to kernel mitigations
2          | Performance (no security)
4          | Native DD2.3
5          | ????

There is some documentation on changing the risk level (aka. init level) on [the Raptor wiki](https://wiki.raptorcs.com/wiki/Configuring_Spectre_Protection_Level).

# Power 10 firmware feature flags

Extracted from [the hostboot source](https://raw.githubusercontent.com/open-power/hostboot/master-p10/src/usr/hdat/hdatiplparms.H)

Feature                                   | DD 1.0 |
------------------------------------------|--------|
fw-bcctrl-serialized                      | -      |
fw-branch-hints-honored                   | -      |
fw-count-cache-disabled                   | -      |
fw-count-cache-flush-bcctr2,0,0           | on     |
fw-l1d-thread-split                       | -      |
fw-link-stack-disabled                    | -      |
fw-link-stack-flush-bcctr2,0,0            | -      |
inst-l1d-flush-ori30,30,0                 | -      |
inst-l1d-flush-trig2                      | -      |
inst-spec-barrier-ori31,31,0              | on     |
inst-thread-reconfig-control-trig0-1      | -      |
needs-count-cache-flush-on-context-switch | on     |
needs-l1d-flush-msr-hv-1-to-0             | -      |
needs-l1d-flush-msr-pr-0-to-1             | -      |
needs-link-stack-flush-on-context-switch  | on     |
needs-spec-barrier-for-bound-checks       | on     |
no-need-l1d-flush-kernel-on-user-access   | on     |
no-need-l1d-flush-msr-pr-1-to-0           | on     |
no-need-store-drain-on-priv-state-switch  | on     |
speculation-policy-favor-security         | on     |
user-mode-branch-speculation              | -      |


