Commits that are related to mitigations for spectre and meltdown. If you notice any missing please add them or let us know.

These are ordered oldest to newest.

* [`87590ce6e373`](https://git.kernel.org/torvalds/c/87590ce6e373) `sysfs/cpu: Add vulnerability folder`
* [`9ecccfaa7cb5`](https://git.kernel.org/torvalds/c/9ecccfaa7cb5) `sysfs/cpu: Fix typos in vulnerability documentation`
* [`c456442cd3a5`](https://git.kernel.org/torvalds/c/c456442cd3a5) `x86/bugs: Expose /sys/../spec_store_bypass` (non-x86 portions only)
* [`191eccb15809`](https://git.kernel.org/torvalds/c/191eccb15809) `powerpc/pseries: Add H_GET_CPU_CHARACTERISTICS flags & wrapper`
* [`50e51c13b382`](https://git.kernel.org/torvalds/c/50e51c13b382) `powerpc/64: Add macros for annotating the destination of rfid/hrfid`
* [`222f20f14062`](https://git.kernel.org/torvalds/c/222f20f14062) `powerpc/64s: Simple RFI macro conversions`
* [`b8e90cb7bc04`](https://git.kernel.org/torvalds/c/b8e90cb7bc04) `powerpc/64: Convert the syscall exit path to use RFI_TO_USER/KERNEL`
* [`a08f828cf47e`](https://git.kernel.org/torvalds/c/a08f828cf47e) `powerpc/64: Convert fast_exception_return to use RFI_TO_USER/KERNEL`
* [`aa8a5e0062ac`](https://git.kernel.org/torvalds/c/aa8a5e0062ac) `powerpc/64s: Add support for RFI flush of L1-D cache`
* [`bc9c9304a454`](https://git.kernel.org/torvalds/c/bc9c9304a454) `powerpc/64s: Support disabling RFI flush with no_rfi_flush and nopti`
* [`8989d56878a7`](https://git.kernel.org/torvalds/c/8989d56878a7) `powerpc/pseries: Query hypervisor for RFI flush settings`
* [`6e032b350cd1`](https://git.kernel.org/torvalds/c/6e032b350cd1) `powerpc/powernv: Check device-tree for RFI flush settings`
* [`fd6e440f20b1`](https://git.kernel.org/torvalds/c/fd6e440f20b1) `powerpc/64s: Wire up cpu_show_meltdown()`
* [`236003e6b544`](https://git.kernel.org/torvalds/c/236003e6b544) `powerpc/64s: Allow control of RFI flush via debugfs`
* [`1b689a95ce74`](https://git.kernel.org/torvalds/c/1b689a95ce74) `powerpc/pseries: include linux/types.h in asm/hvcall.h`
* [`252eb55816a6`](https://git.kernel.org/torvalds/c/252eb55816a6) `powerpc: Fix boot on BOOK3S_32 with CONFIG_STRICT_KERNEL_RWX` (not required on v4.14 or earlier unless `95902e6c8864` is present)
* [`8cf4c05712f0`](https://git.kernel.org/torvalds/c/8cf4c05712f0) `powerpc/lib/code-patching: refactor patch_instruction()` (as above)
* [`8183d99f4a22`](https://git.kernel.org/torvalds/c/8183d99f4a22) `powerpc/lib/feature-fixups: use raw_patch_instruction()` (as above)
* [`274920a3ecd5`](https://git.kernel.org/torvalds/c/274920a3ecd5) `powerpc/xmon: Add RFI flush related fields to paca dump`
* [`bdcb1aefc5b3`](https://git.kernel.org/torvalds/c/bdcb1aefc5b3) `powerpc/64s: Improve RFI L1-D cache flush fallback`
* [`582605a429e2`](https://git.kernel.org/torvalds/c/582605a429e2) `powerpc/pseries: Support firmware disable of RFI flush`
* [`eb0a2d2620ae`](https://git.kernel.org/torvalds/c/eb0a2d2620ae) `powerpc/powernv: Support firmware disable of RFI flush`
* [`1e2a9fc74969`](https://git.kernel.org/torvalds/c/1e2a9fc74969) `powerpc/rfi-flush: Move the logic to avoid a redo into the debugfs code`
* [`abf110f3e1ce`](https://git.kernel.org/torvalds/c/abf110f3e1ce) `powerpc/rfi-flush: Make it possible to call setup_rfi_flush() again`
* [`84749a58b6e3`](https://git.kernel.org/torvalds/c/84749a58b6e3) `powerpc/rfi-flush: Always enable fallback flush on pseries`
* [`0063d61ccfc0`](https://git.kernel.org/torvalds/c/0063d61ccfc0) `powerpc/rfi-flush: Differentiate enabled and patched flush types`
* [`c4bc36628d7f`](https://git.kernel.org/torvalds/c/c4bc36628d7f) `powerpc/pseries: Add new H_GET_CPU_CHARACTERISTICS flags`
* [`921bc6cf807c`](https://git.kernel.org/torvalds/c/921bc6cf807c) `powerpc/rfi-flush: Call setup_rfi_flush() after LPM migration`
* [`9a868f634349`](https://git.kernel.org/torvalds/c/9a868f634349) `powerpc: Add security feature flags for Spectre/Meltdown`
* [`f636c14790ea`](https://git.kernel.org/torvalds/c/f636c14790ea) `powerpc/pseries: Set or clear security feature flags`
* [`77addf6e95c8`](https://git.kernel.org/torvalds/c/77addf6e95c8) `powerpc/powernv: Set or clear security feature flags`
* [`8ad33041563a`](https://git.kernel.org/torvalds/c/8ad33041563a) `powerpc/64s: Move cpu_show_meltdown()`
* [`ff348355e9c7`](https://git.kernel.org/torvalds/c/ff348355e9c7) `powerpc/64s: Enhance the information in cpu_show_meltdown()`
* [`37c0bdd00d3a`](https://git.kernel.org/torvalds/c/37c0bdd00d3a) `powerpc/powernv: Use the security flags in pnv_setup_rfi_flush()`
* [`2e4a16161fcd`](https://git.kernel.org/torvalds/c/2e4a16161fcd) `powerpc/pseries: Use the security flags in pseries_setup_rfi_flush()`
* [`56986016cb8c`](https://git.kernel.org/torvalds/c/56986016cb8c) `powerpc/64s: Wire up cpu_show_spectre_v1()`
* [`d6fbe1c55c55`](https://git.kernel.org/torvalds/c/d6fbe1c55c55) `powerpc/64s: Wire up cpu_show_spectre_v2()`
* [`0f9bdfe3c770`](https://git.kernel.org/torvalds/c/0f9bdfe3c770) `powerpc/pseries: Fix clearing of security feature flags`
* [`e7347a86830f`](https://git.kernel.org/torvalds/c/e7347a86830f) `powerpc: Move default security feature flags`
* [`6232774f1599`](https://git.kernel.org/torvalds/c/6232774f1599) `powerpc/pseries: Restore default security feature flags on setup`
* [`501a78cbc17c`](https://git.kernel.org/torvalds/c/501a78cbc17c) `powerpc/64s: Fix section mismatch warnings from setup_rfi_flush()`
* [`a048a07d7f45`](https://git.kernel.org/torvalds/c/a048a07d7f45) `powerpc/64s: Add support for a store forwarding barrier at kernel entry/exit`
* [`a6b3964ad71a`](https://git.kernel.org/torvalds/c/a6b3964ad71a) `powerpc/64s: Add barrier_nospec`
* [`2eea7f067f49`](https://git.kernel.org/torvalds/c/2eea7f067f49) `powerpc/64s: Add support for ori barrier_nospec patching`
* [`815069ca57c1`](https://git.kernel.org/torvalds/c/815069ca57c1) `powerpc/64s: Patch barrier_nospec in modules`
* [`cb3d6759a93c`](https://git.kernel.org/torvalds/c/cb3d6759a93c) `powerpc/64s: Enable barrier_nospec based on firmware settings`
* [`ddf35cf3764b`](https://git.kernel.org/torvalds/c/ddf35cf3764b) `powerpc: Use barrier_nospec in copy_from_user()`
* [`51973a815c6b`](https://git.kernel.org/torvalds/c/51973a815c6b) `powerpc/64: Use barrier_nospec in syscall entry`
* [`a377514519b9`](https://git.kernel.org/torvalds/c/a377514519b9) `powerpc/64s: Enhance the information in cpu_show_spectre_v1()`
* [`6d44acae1937`](https://git.kernel.org/torvalds/c/6d44acae1937) `powerpc64s: Show ori31 availability in spectre_v1 sysfs file not v2`
* [`cf175dc315f9`](https://git.kernel.org/torvalds/c/cf175dc315f9) `powerpc/64: Disable the speculation barrier from the command line`
* [`6453b532f2c8`](https://git.kernel.org/torvalds/c/6453b532f2c8) `powerpc/64: Make stf barrier PPC_BOOK3S_64 specific.`
* [`179ab1cbf883`](https://git.kernel.org/torvalds/c/179ab1cbf883) `powerpc/64: Add CONFIG_PPC_BARRIER_NOSPEC`
* [`af375eefbfb2`](https://git.kernel.org/torvalds/c/af375eefbfb2) `powerpc/64: Call setup_barrier_nospec() from setup_arch()`
* [`406d2b6ae342`](https://git.kernel.org/torvalds/c/406d2b6ae342) `powerpc/64: Make meltdown reporting Book3S 64 specific`
* [`ebcd1bfc33c7`](https://git.kernel.org/torvalds/c/ebcd1bfc33c7) `powerpc/fsl: Add barrier_nospec implementation for NXP PowerPC Book3E`
* [`c28218d4abbf`](https://git.kernel.org/torvalds/c/c28218d4abbf) `powerpc/fsl: Sanitize the syscall table for NXP PowerPC 32 bit platforms`
* [`26cb1f36c43e`](https://git.kernel.org/torvalds/c/26cb1f36c43e) `Documentation: Add nospectre_v1 parameter`
* [`06d0bbc6d0f5`](https://git.kernel.org/torvalds/c/06d0bbc6d0f5) `powerpc/asm: Add a patch_site macro & helpers for patching instructions`
* [`dc8c6cce9a26`](https://git.kernel.org/torvalds/c/dc8c6cce9a26) `powerpc/64s: Add new security feature flags for count cache flush`
* [`ee13cb249fab`](https://git.kernel.org/torvalds/c/ee13cb249fab) `powerpc/64s: Add support for software count cache flush`
* [`ba72dc171954`](https://git.kernel.org/torvalds/c/ba72dc171954) `powerpc/pseries: Query hypervisor for count cache flush settings`
* [`99d54754d3d5`](https://git.kernel.org/torvalds/c/99d54754d3d5) `powerpc/powernv: Query firmware for count cache flush settings`
* [`51c3c62b58b3`](https://git.kernel.org/torvalds/c/51c3c62b58b3) `powerpc: Avoid code patching freed init sections`
* [`b45ba4a51cde`](https://git.kernel.org/torvalds/c/b45ba4a51cde) `powerpc/lib: fix book3s/32 boot failure due to code patching`
* [`76a5eaa38b15`](https://git.kernel.org/torvalds/c/76a5eaa38b15) `powerpc/fsl: Add infrastructure to fixup branch predictor flush`
* [`1cbf8990d79f`](https://git.kernel.org/torvalds/c/1cbf8990d79f) `powerpc/fsl: Add macro to flush the branch predictor`
* [`7d8bad99ba5a`](https://git.kernel.org/torvalds/c/7d8bad99ba5a) `powerpc/fsl: Fix spectre_v2 mitigations reporting`
* [`f633a8ad636e`](https://git.kernel.org/torvalds/c/f633a8ad636e) `powerpc/fsl: Add nospectre_v2 command line argument`
* [`10c5e83afd4a`](https://git.kernel.org/torvalds/c/10c5e83afd4a) `powerpc/fsl: Flush the branch predictor at each kernel entry (64bit)`
* [`dfa88658fb05`](https://git.kernel.org/torvalds/c/dfa88658fb05) `powerpc/fsl: Update Spectre v2 reporting`
* [`e59f5bd759b7`](https://git.kernel.org/torvalds/c/e59f5bd759b7) `powerpc/fsl: Add FSL_PPC_BOOK3E as supported arch for nospectre_v2 boot arg`
* [`27da80719ef1`](https://git.kernel.org/torvalds/c/27da80719ef1) `powerpc/fsl: Fix the flush of branch predictor.`
* [`92edf8df0ff2`](https://git.kernel.org/torvalds/c/92edf8df0ff2) `powerpc/security: Fix spectre_v2 reporting`

The files touched are:

```
arch/powerpc/include/asm/asm-prototypes.h
arch/powerpc/include/asm/barrier.h
arch/powerpc/include/asm/code-patching-asm.h
arch/powerpc/include/asm/code-patching.h
arch/powerpc/include/asm/exception-64e.h
arch/powerpc/include/asm/exception-64s.h
arch/powerpc/include/asm/feature-fixups.h
arch/powerpc/include/asm/hvcall.h
arch/powerpc/include/asm/paca.h
arch/powerpc/include/asm/plpar_wrappers.h
arch/powerpc/include/asm/ppc_asm.h
arch/powerpc/include/asm/security_features.h
arch/powerpc/include/asm/setup.h
arch/powerpc/Kconfig
arch/powerpc/kernel/asm-offsets.c
arch/powerpc/kernel/entry_32.S
arch/powerpc/kernel/entry_64.S
arch/powerpc/kernel/exceptions-64e.S
arch/powerpc/kernel/exceptions-64s.S
arch/powerpc/kernel/Makefile
arch/powerpc/kernel/module.c
arch/powerpc/kernel/security.c
arch/powerpc/kernel/setup_64.c
arch/powerpc/kernel/setup-common.c
arch/powerpc/kernel/vmlinux.lds.S
arch/powerpc/kvm/book3s_hv_rmhandlers.S
arch/powerpc/kvm/book3s_rmhandlers.S
arch/powerpc/kvm/book3s_segment.S
arch/powerpc/lib/code-patching.c
arch/powerpc/lib/feature-fixups.c
arch/powerpc/lib/feature-fixups-test.S
arch/powerpc/mm/mem.c
arch/powerpc/mm/tlb_low_64e.S
arch/powerpc/platforms/powernv/setup.c
arch/powerpc/platforms/pseries/mobility.c
arch/powerpc/platforms/pseries/pseries.h
arch/powerpc/platforms/pseries/setup.c
arch/powerpc/xmon/xmon.c
Documentation/admin-guide/kernel-parameters.txt
Documentation/ABI/testing/sysfs-devices-system-cpu
drivers/base/cpu.c
drivers/base/Kconfig
include/linux/cpu.h
```
