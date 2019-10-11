Various notes on the status of kernel self protection items on powerpc.

See also the [upstream wiki](https://kernsec.org/wiki/index.php/Kernel_Self_Protection_Project/Work) and [issue tracker](/kspp/linux/issues).

## TODO
 - Make STRICT_KERNEL_RWX compatible with RELOCATABLE and always enabled (See [#223](/linuxppc/issues/issues/223))
 - KASAN (See [#106](/linuxppc/issues/issues/106))
 - Move kernel stack to vmap area (CONFIG_VMAP_STACK)
 - Implement KASLR
 - expand use of __ro_after_init
 - Add stack-frame walking to usercopy implementations
 - Support `no-map` on reserved memory ranges, so that we don't map firmware allocations that we don't need to.

## Done
 - v4.20: Stack protector with per-task canary
 - v5.1: Split thread_info off of kernel stack (CONFIG_THREAD_INFO_IN_TASK) (See [#188](/linuxppc/issues/issues/188))
 - v5.2: KUAP - access to userspace by kernel restricted to get/put_user() etc.
   - Done for Power9 w/Radix MMU (default config): [`890274c2dc4c ("powerpc/64s: Implement KUAP for Radix MMU")`](https://git.kernel.org/torvalds/c/890274c2dc4c)
   - Done for 8xx 32-bit: [`2679f9bd0aba ("powerpc/8xx: Add Kernel Userspace Access Protection")`](https://git.kernel.org/torvalds/c/2679f9bd0aba)
 - v5.2: KUEP - execute of userspace by kernel blocked.
   - Done for Power9 w/Radix MMU (default config): [`1bb2bae2e6c7 ("powerpc/mm/radix: Use KUEP API for Radix MMU")`](https://git.kernel.org/torvalds/c/1bb2bae2e6c7)
   - Done for 8xx 32-bit: [`06fbe81b5909 ("powerpc/8xx: Add Kernel Userspace Execution Prevention")`](https://git.kernel.org/torvalds/c/06fbe81b5909)


