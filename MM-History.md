History of some Memory Management related changes in powerpc.

Book3S 64
=========

Page table geometry evolution
-----------------------------

The [original 64-bit port](https://github.com/mpe/linux-fullhistory/commit/c3aa9878533e724f639852c3d951e6a169e04081) used 4K pages only, and three page table levels:

```
// include/asm-ppc64/pgtable.h

#define PTE_INDEX_SIZE   9  // size: 8B <<  9 = 4KB, maps 2^9  x 4KB = 2MB
#define PMD_INDEX_SIZE  10  // size: 8B << 10 = 8KB, maps 2^10 x 2MB = 2GB
#define PGD_INDEX_SIZE  10  // size: 8B << 10 = 8KB, maps 2^10 x 2GB = 2TB
```

The [four level page table conversion](https://git.kernel.org/torvalds/c/e28f7faf05159f1cfd564596f5e6178edba6bd49) `e28f7faf0515 ("[PATCH] Four level pagetables for ppc64") (Aug 2005)` switched to 4 levels:

```
// include/asm-ppc64/pgtable.h

#define PTE_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x   4KB =   2MB
#define PMD_INDEX_SIZE  7  // size: 8B << 7 = 1KB, maps 2^7 x   2MB = 256MB
#define PUD_INDEX_SIZE  7  // size: 8B << 7 = 1KB, maps 2^7 x 256MB =  32GB
#define PGD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x  32GB =  16TB
```

The [addition of 64K page size support](https://git.kernel.org/torvalds/c/3c726f8dee6f55e96475574e9f645327e461884c)
`3c726f8dee6f ("[PATCH] ppc64: support 64k pages") (Nov 2005)` left the 4K geometry unchanged:

```
// include/asm-ppc64/pgtable-4k.h

#define PTE_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x   4KB =   2MB
#define PMD_INDEX_SIZE  7  // size: 8B << 7 = 1KB, maps 2^7 x   2MB = 256MB
#define PUD_INDEX_SIZE  7  // size: 8B << 7 = 1KB, maps 2^7 x 256MB =  32GB
#define PGD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x  32GB =  16TB
```

But added different geometry for 64K pages:

```
// include/asm-ppc64/pgtable-64k.h

#define PTE_INDEX_SIZE  12  // size: 8B << 12 = 32KB, maps 2^12 x  64KB = 256MB
#define PMD_INDEX_SIZE  12  // size: 8B << 12 = 32KB, maps 2^12 x 256MB =   1TB
#define PUD_INDEX_SIZE   0
#define PGD_INDEX_SIZE   4  // size: 8B <<  4 = 128B, maps  2^4 x   1TB =  16TB
```

The headers were then moved to
`include/asm-powerpc/pgtable-4k.h`
and
`include/asm-powerpc/pgtable-64k.h`, 
by commit `047ea7846565 ("powerpc: Trivially merge several headers from asm-ppc64 to asm-powerpc") (Nov 2005)`
and then
`arch/powerpc/include/asm/pgtable-4k.h`
and
`arch/powerpc/include/asm/pgtable-64k.h`
by commit
`b8b572e1015f ("powerpc: Move include files to arch/powerpc/include/asm") (Aug 2008)`.

And then split from other MMU types into
`arch/powerpc/include/asm/pgtable-ppc64-4k.h`
and
`arch/powerpc/include/asm/pgtable-ppc64-64k.h`
by commit
`c605782b1c3f ("powerpc/mm: Split the various pgtable-* headers based on MMU type") (Mar 2009)`.

Then the [addition of 64TB support](https://git.kernel.org/torvalds/c/048ee0993ec8360abb0b51bdf8f8721e9ed62ec4)
`048ee0993ec8 ("powerpc/mm: Add 64TB support") (Sep 2012)`
changed the geometry to:

```
// arch/powerpc/include/asm/pgtable-ppc64-4k.h

#define PTE_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x   4KB =   2MB
#define PMD_INDEX_SIZE  7  // size: 8B << 7 = 1KB, maps 2^7 x   2MB = 256MB
#define PUD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x 256MB = 128GB
#define PGD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x 128GB =  64TB
```

```
// arch/powerpc/include/asm/pgtable-ppc64-64k.h

#define PTE_INDEX_SIZE  12  // size: 8B << 12 = 32KB, maps  2^12 x  64KB = 256MB
#define PMD_INDEX_SIZE  12  // size: 8B << 12 = 32KB, maps  2^12 x 256MB =   1TB
#define PUD_INDEX_SIZE   0
#define PGD_INDEX_SIZE   6  // size: 8B <<  6 = 512B, maps   2^6 x   1TB =  64TB
```

The 64K geometry [was changed](https://git.kernel.org/torvalds/c/419df06eea5bfa815e3a78e0aad6cfb320c1654f) in commit
`419df06eea5b ("powerpc: Reduce the PTE_INDEX_SIZE") (Apr 2013)` so that each PMD entry would map 16MB, and each PGD entry map 16GB:

```
// arch/powerpc/include/asm/pgtable-ppc64-64k.h

#define PTE_INDEX_SIZE   8  // size: 8B <<  8 =  2KB, maps  2^8 x 64KB = 16MB
#define PMD_INDEX_SIZE  10  // size: 8B << 10 =  8KB, maps 2^10 x 16MB = 16GB
#define PUD_INDEX_SIZE   0
#define PGD_INDEX_SIZE  12  // size: 8B << 12 = 32KB, maps 2^12 x 16GB = 64TB
```

The page table defines were [then moved](https://git.kernel.org/torvalds/c/ab537dca2f3303a6ef646c33cccf56eaa8a76f9c)
by commit
`ab537dca2f33 ("powerpc/mm: Move hash specific pte width and other defines to book3s") (Dec 2015)`
to
`arch/powerpc/include/asm/book3s/64/hash-4k.h`
and
`arch/powerpc/include/asm/book3s/64/hash-64k.h`.

The 64K geometry [was changed again](https://git.kernel.org/torvalds/c/368ced78e6ed3d72c2acc61233b58487071ec289)
by commit
`368ced78e6ed ("powerpc/mm: Switch book3s 64 with 64K page size to 4 level page table") (Mar 2016)` to harmonise it with the soon to be added Radix page table geometry:

```
// arch/powerpc/include/asm/book3s/64/hash-64k.h`.

#define PTE_INDEX_SIZE   8  // size: 8B <<  8 =  2KB, maps  2^8  x 64KB =  16MB
#define PMD_INDEX_SIZE   5  // size: 8B <<  5 = 256B, maps  2^5 x  16MB = 512MB
#define PUD_INDEX_SIZE   5  // size: 8B <<  5 = 256B, maps  2^5 x 512MB =  16GB
#define PGD_INDEX_SIZE  12  // size: 8B << 12 = 32KB, maps 2^12 x  16GB =  64TB
```

The hash geometry defines [were renamed](https://git.kernel.org/torvalds/c/dd1842a2a448bb66d74aa02a550df6be8c25f20b)
to have `H_` prefixes 
by commit
`dd1842a2a448 ("powerpc/mm: Make page table size a variable") (May 2016)`,
in preparation for
the [addition of the Radix MMU geometry](https://git.kernel.org/torvalds/c/b0b5e9b1304765d079c71373df236733765f42ac)
by commit
`b0b5e9b13047 ("powerpc/mm/radix: Add radix pte #defines") (May 2016)`:

```
// arch/powerpc/include/asm/book3s/64/radix-4k.h

#define RADIX_PTE_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x    4K =   2MB
#define RADIX_PMD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   2MB =   1GB
#define RADIX_PUD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   1GB = 512GB
#define RADIX_PGD_INDEX_SIZE  13  // size: 8B << 13 = 64KB, maps 2^13 x 512GB =   4PB
```

```
// arch/powerpc/include/asm/book3s/64/radix-64k.h

#define RADIX_PTE_INDEX_SIZE   5  // size: 8B <<  5 = 256B, maps 2^5  x   64K =   2MB
#define RADIX_PMD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   2MB =   1GB
#define RADIX_PUD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   1GB = 512GB
#define RADIX_PGD_INDEX_SIZE  13  // size: 8B << 13 = 64KB, maps 2^13 x 512GB =   4PB
```


The virtual address range [was increased to 128TB](https://git.kernel.org/torvalds/c/f6eedbba7a26fdaee9ea8121336dc86236c136c7) by commit
`f6eedbba7a26 ("powerpc/mm/hash: Increase VA range to 128TB") (Mar 2017)`
which changed the geometry to support 512TB:

```
// arch/powerpc/include/asm/book3s/64/hash-4k.h

#define H_PTE_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   4KB =   2MB
#define H_PMD_INDEX_SIZE   7  // size: 8B <<  7 =  1KB, maps 2^7  x   2MB = 256MB
#define H_PUD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x 256MB = 128GB
#define H_PGD_INDEX_SIZE  12  // size: 8B << 12 = 32KB, maps 2^32 x 128GB = 512TB
```

```
// arch/powerpc/include/asm/book3s/64/hash-64k.h

#define H_PTE_INDEX_SIZE   8  // size: 8B <<  8 =   2KB, maps  2^8 x  64KB =  16MB
#define H_PMD_INDEX_SIZE   5  // size: 8B <<  5 =  256B, maps  2^5 x  16MB = 512MB
#define H_PUD_INDEX_SIZE   5  // size: 8B <<  5 =  256B, maps  2^5 x 512MB =  16GB
#define H_PGD_INDEX_SIZE  15  // size: 8B << 15 = 256KB, maps 2^15 x  16GB = 512TB
```

The 64K hash geometry [was changed again](https://git.kernel.org/torvalds/c/ba95b5d0359609b4ec8010f77c40ab3c595a6ac6)
by commit
`ba95b5d03596 ("powerpc/mm/book3s/64: Rework page table geometry for lower memory usage") (May 2017)`
to reduce the size of the PGD allocation.
Previously a PGD entry mapped 16GB, whereas after that change a PUD entry mapped 16GB.

```
// arch/powerpc/include/asm/book3s/64/hash-64k.h

#define H_PTE_INDEX_SIZE   8  // size: 8B <<  8 = 2KB, maps 2^8  x 64KB =  16MB
#define H_PMD_INDEX_SIZE  10  // size: 8B << 10 = 8KB, maps 2^10 x 16MB =  16GB
#define H_PUD_INDEX_SIZE   7  // size: 8B <<  7 = 1KB, maps 2^7  x 16GB =   2TB
#define H_PGD_INDEX_SIZE   8  // size: 8B <<  8 = 2KB, maps 2^8  x  2TB = 512TB
```

The 4K hash virtual address range [was reduced to 64TB](https://git.kernel.org/torvalds/c/92d9dfda8b547cc292af27e11e11c9eff3bb574f)
by commit
`92d9dfda8b54 ("powerpc/mm/4k: Limit 4k page size config to 64TB virtual address space") (Jun 2017)`
to reduce the size of the PGD allocation:

```
// arch/powerpc/include/asm/book3s/64/hash-4k.h

#define H_PTE_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x   4KB =   2MB
#define H_PMD_INDEX_SIZE  7  // size: 8B << 7 = 1KB, maps 2^7 x   2MB = 256MB
#define H_PUD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x 256MB = 128GB
#define H_PGD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps 2^9 x 128GB =  64TB
```

The virtual address range with 64K pages [was increased to 4PB](https://git.kernel.org/torvalds/c/c2b4d8b7417a59b7f9a52d0d8402f5257cbbd398)
by commit
`c2b4d8b7417a ("powerpc/mm/hash64: Increase the VA range" (Mar 2018)`.

```
// arch/powerpc/include/asm/book3s/64/hash-64k.h

#define H_PTE_INDEX_SIZE   8  // size: 8B <<  8 = 2KB, maps 2^8  x 64KB = 16MB
#define H_PMD_INDEX_SIZE  10  // size: 8B << 10 = 8KB, maps 2^10 x 16MB = 16GB
#define H_PUD_INDEX_SIZE  10  // size: 8B << 10 = 8KB, maps 2^10 x 16GB = 16TB
#define H_PGD_INDEX_SIZE   8  // size: 8B <<  8 = 2KB, maps 2^8  x 16TB =  4PB
```

The end result as of v6.0-rc2 (August 2022) is:

```
// arch/powerpc/include/asm/book3s/64/hash-4k.h

#define H_PTE_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps: 2^9 x   4KB =   2MB
#define H_PMD_INDEX_SIZE  7  // size: 8B << 7 = 1KB, maps: 2^7 x   2MB = 256MB
#define H_PUD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps: 2^9 x 256MB = 128GB
#define H_PGD_INDEX_SIZE  9  // size: 8B << 9 = 4KB, maps: 2^9 x 128GB =  64TB
```

```
// arch/powerpc/include/asm/book3s/64/hash-64k.h

#define H_PTE_INDEX_SIZE   8  // size: 8B <<  8 = 2KB, maps 2^8  x 64KB = 16MB
#define H_PMD_INDEX_SIZE  10  // size: 8B << 10 = 8KB, maps 2^10 x 16MB = 16GB
#define H_PUD_INDEX_SIZE  10  // size: 8B << 10 = 8KB, maps 2^10 x 16GB = 16TB
#define H_PGD_INDEX_SIZE   8  // size: 8B <<  8 = 2KB, maps 2^8  x 16TB =  4PB
```

```
// arch/powerpc/include/asm/book3s/64/radix-4k.h

#define RADIX_PTE_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x    4K =   2MB
#define RADIX_PMD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   2MB =   1GB
#define RADIX_PUD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   1GB = 512GB
#define RADIX_PGD_INDEX_SIZE  13  // size: 8B << 13 = 64KB, maps 2^13 x 512GB =   4PB
```

```
// arch/powerpc/include/asm/book3s/64/radix-64k.h

#define RADIX_PTE_INDEX_SIZE   5  // size: 8B <<  5 = 256B, maps 2^5  x   64K =   2MB
#define RADIX_PMD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   2MB =   1GB
#define RADIX_PUD_INDEX_SIZE   9  // size: 8B <<  9 =  4KB, maps 2^9  x   1GB = 512GB
#define RADIX_PGD_INDEX_SIZE  13  // size: 8B << 13 = 64KB, maps 2^13 x 512GB =   4PB
```
