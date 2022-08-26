Matrix of notable Power9-related features and which kernel version they were introduced in.

***This does not take into account backports to stable branches.***

| Kernel Version | Host                         | Guest
|----------------|------------------------------|--------
| 4.6            |  [Raw CPU table entry](https://git.kernel.org/torvalds/c/c3ab300ea555)  |
| 4.7            |  [Radix MMU](https://git.kernel.org/torvalds/c/69dfbaeb657bad13dddb3204603490206b859a7e) |
| 4.8            |  PMU Support                 |
| 4.9            |                              |
| 4.10           |  [KVM Support](https://git.kernel.org/torvalds/c/ffcb09f27f46ea21305c7846de1fd3b76e4e6a6f)                          |
| 4.11           |                              | P9 mode (non-compat), Architected CPU table entry<sup>1</sup>
| 4.12           |                              | PMU fixes. DD1 idle fixes.
| 4.13           |                              | 
| 4.14           | IMC PMU. Page fault rework. Idle in virtual mode. VAS. P9 scheduler topology.                          | 
| 4.15           | Vector CI workarounds. TM no suspend. | 
| 4.16           |                              |
| 4.17           | DAWR disabled. Emulated TM (CPU_FTR_P9_TM_HV_ASSIST)  | DAWR disabled.
| 4.18           |                              |
| 4.19           | [DD1 Support Removed](https://git.kernel.org/torvalds/c/2bf1071a8d50928a4ae366bb3108833166c2b70c) | [DD1 Support Removed](https://git.kernel.org/torvalds/c/2bf1071a8d50928a4ae366bb3108833166c2b70c)                      


[1]: Boot properly on PowerVM.