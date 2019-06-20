Various notes on the status of kernel self protection items on powerpc.

See also the [upstream wiki](https://kernsec.org/wiki/index.php/Kernel_Self_Protection_Project/Work).

## TODO
 - Make STRICT_KERNEL_RWX compatible with RELOCATABLE and always enabled (See [#223](/linuxppc/issues/issues/223))
 - KASAN (See [#106](/linuxppc/issues/issues/106))
 - Move kernel stack to vmap area (CONFIG_VMAP_STACK)
 - Implement KASLR
 - expand use of __ro_after_init
 - Add stack-frame walking to usercopy implementations

## Done
 - v4.20: Stack protector with per-task canary
 - v5.1: Split thread_info off of kernel stack (CONFIG_THREAD_INFO_IN_TASK) (See [#188](/linuxppc/issues/issues/188))
