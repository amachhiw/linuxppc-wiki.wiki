# Real Memory Limits

## 64-bit
### Book3S

Since v4.20:

System RAM is limited to 512TB due to limitations of the percpu allocator.

However the linear mapping can extend up to 2PB, to support nvdimm.

See commit [`4ffe713b7587 ("powerpc/mm: Increase the max addressable memory to 2PB")`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4ffe713b7587b14695c9bec26a000fc88ef54895)
for more detail.

MMU	  | Page size | RAM Limit | Limit | Notes
------|-----------|-----------|-------|------
Radix | 64K       | 512TB     |  2PB  | [`#define R_MAX_PHYSMEM_BITS	51`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/powerpc/include/asm/book3s/64/radix.h?commit=f443e374ae131c168a065ea1748feac6b2e76613#n105)
Radix | 4K        | 512TB     |  2PB  | [`#define R_MAX_PHYSMEM_BITS	51`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/powerpc/include/asm/book3s/64/radix.h?commit=f443e374ae131c168a065ea1748feac6b2e76613#n105)
Hash  | 64K       | 512TB     |  2PB  | [`#define H_MAX_PHYSMEM_BITS	51`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/powerpc/include/asm/book3s/64/hash-64k.h?commit=f443e374ae131c168a065ea1748feac6b2e76613#n19)
Hash  | 4K        | 61TB      |  61TB | See [`7746406baa3b ("powerpc/book3s64/hash/4k: Support large linear mapping range with 4K")`](https://git.kernel.org/torvalds/c/7746406baa3bc9e23fdd7b7da2f04d86e25ab837)

Note that on some systems memory on the second NUMA node will appear at a high address.

For example on Power9 memory on the second node begins at 32TB. So a system with 4GB on each node would have memory at 0-4GB and 32768GB-32772GB.

Because RAM is mapped 1:1 in the linear mapping that gap will be reflected in the linear mapping, meaning kernel code will see addresses 32TB above `PAGE_OFFSET`.

# Page Table Geometry

This defines the size of the user virtual address space.

## 64-bit
### Book3S
#### Hash
##### 64K
```
#define H_PTE_INDEX_SIZE   8  // size: 8B <<  8 = 2KB, maps 2^8  x 64KB = 16MB
#define H_PMD_INDEX_SIZE  10  // size: 8B << 10 = 8KB, maps 2^10 x 16MB = 16GB
#define H_PUD_INDEX_SIZE  10  // size: 8B << 10 = 8KB, maps 2^10 x 16GB = 16TB
#define H_PGD_INDEX_SIZE   8  // size: 8B <<  8 = 2KB, maps 2^8  x 16TB =  4PB
```
##### 4K
```
#define H_PTE_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps: 2^9 x   4KB =   2MB
#define H_PMD_INDEX_SIZE  7  // size: 8B << 7 = 1KB, maps: 2^7 x   2MB = 256MB
#define H_PUD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps: 2^9 x 256MB = 128GB
#define H_PGD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps: 2^9 x 128GB =  64TB
```
#### Radix
##### 64K
```
#define RADIX_PTE_INDEX_SIZE   5  // size: 8B <<  5 = 256B, maps 2^5  x   64K =   2MB
#define RADIX_PMD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   2MB =   1GB
#define RADIX_PUD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   1GB = 512GB
#define RADIX_PGD_INDEX_SIZE  13  // size: 8B << 13 = 64KB, maps 2^13 x 512GB =   4PB
```
##### 4K
```
#define RADIX_PTE_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x    4K =   2MB
#define RADIX_PMD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   2MB =   1GB
#define RADIX_PUD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   1GB = 512GB
#define RADIX_PGD_INDEX_SIZE  13  // size: 8B << 13 = 64KB, maps 2^13 x 512GB =   4PB
```

8xx
===

Some details from Christophe: https://lore.kernel.org/linuxppc-dev/badfcf58-9fcb-6189-c9db-e8429f88799e@c-s.fr/

Christophe on 8xx page table layout:
https://lore.kernel.org/linuxppc-dev/16ad8cab-08e2-27a7-6803-baadc6b8721b@csgroup.eu

Hash MMU voodoo
===============

See [this email from Aneesh](https://lore.kernel.org/linuxppc-dev/87y318wp9r.fsf@linux.ibm.com), which refers to [this commit](https://git.kernel.org/torvalds/c/56eecdb912b536a4fa97fb5bfe5a940a54d79be6).
