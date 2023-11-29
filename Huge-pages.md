Various powerpc platforms use non-standard page sizes, aka. huge pages.

Details TBD :smiley_cat: 

# Book3s64
**hash 64k**
```mermaid
graph LR
    A[Full table covering 4PB]
    B[pgd entry covering 16TB]
    C[pud entry covering 16GB]
    D[pmd entry covering 16M]
    E[pte entry covering 64K]

A --> B -->C --> D --> E
```
```
**Direct Map**
No linux kernel page table. Hash page table entries are directly created with 16M page size if available.

**VMAP**
64K page size as show above with Linux page table

**IOMAP**
64K page size as shown above with Linux page table

**VMEMMAP**
No Linux kernel page table. Hash page table entries are directly created with 16M page size if available

**64K Linux page size with 4K hash pte page size**
We support that by having a large pte_page or level 0 page table.Some portion of the level 0 table is used to store the slot information of the 4k hash page table entry currently inserted into the hash page table. (for more details hash_64k.c:__hash_page_4k())
```
**hash 64k hugepage 16M/16G**
```mermaid
graph LR
    A[Full table covering 4PB]
    B[pgd entry covering 16TB]
    C[pud entry covering 16GB]
    D[hugepte entry covering 16M]

A --> B -->C --> D
```
**hash 4k**
```mermaid
graph LR
    A[Full table covering 64TB]
    B[pgd covering 128GB]
    C[pud covering 256M]
    D[pmd covering  2M]
    E[pte covering 4K]

A --> B -->C --> D --> E
```

**hash 4k hugepage 16M/16G**
```mermaid
graph LR
    A[Full table covering 64TB]
    B[pgd covering 128GB]
    C[hugepd covering 256M]
    D[hugepte covering  16M]

A --> B -->C --> D
```
**radix 64k/radix hugepage 2M/1G**
```mermaid
graph LR
    A[Full table covering 4PB]
    B[pgd covering 512GB]
    C[pud covering 1GB]
    D[pmd/hugepte covering 2M]
    E[pte covering 64K]

A --> B -->C --> D --> E
```
```
**Direct Map**
Linux page table is created with a page size limited by memory block size (unit of memory hotplug). ie, if memory block size is 256MB,
then direct map will be created in the above format with a page size of 2M.

**VMAP**
We support 2M/64K mapping 

**IOMAP**
We support 2M/64K mapping

**VMEMMAP**
Can be mapped using 2M or 64K page size. Altmap needs to ensure that the vmemmap area falls within the altmap region. 
```
**radix 4k/radix hugepage 2M/1G**

```mermaid
graph LR
    A[Full table covering 4PB]
    B[pgd covering 512GB]
    C[pud covering 1GB]
    D[pmd/hugepte covering 2M]
    E[pte covering 4K]

A --> B -->C --> D --> E
```
# Book3s32
**hash 4K**
```mermaid
graph LR
    A[Full table covering 4G]
    B[pgd covering 4M]
    C[pte covering 4K]
    

A --> B -->C
```
```
**No HugeTLBFS/THP/sparse vmemmap and memory hotplug support**

**DirectMAP using Block Address Translation (BAT) (from 128KB -> 256MB)**
Details of BAT can be found in https://github.com/linuxppc/public-docs/blob/main/ISA/PowerPC_Assembly_IBM_Programming_Environment_2.3.pdf  section 7.4

**memmap is also mapped via BAT (only supports FLATMEM)**

**vmap/iomap are mapped like the page table above and use size 4K.

```

# nohash 64
**e500 4K**
```mermaid
graph LR
    A[Full table covering 64T]
    B[pgd covering 128GB]
    C[pud covering 256M]
    D[pmd covering  2M]
    E[pte covering 4K]

A --> B -->C --> D --> E
```
**e500 hugepage 4M**
```mermaid
graph LR
    A[Full table covering 64T]
    B[pgd covering 128GB]
    C[hugepd covering 256M]
    D[hugepte covering 4M]

A --> B -->C --> D
```
# nohash 32
## e500
**e500 4K**

**e500 hugepage**

## 8xx
```
**Linear RAM Map**
8M complemented by 512k pages.

**VMAP/IOMAP**
512K page size

8xx uses a two-level tree. TLB Misses are handled through HW pagewalk assistance, leading to the following constraints:
- Level 1 table (PGD) always has 1024 entries each covering 4M, regardless of regular page size
- Level 2 table (PTE) always has 1024 entries each covering 4K, regardless of page size

The mapping of these hugepage sizes are shown below.
```

**8xx 4K**
```mermaid
graph LR
    A[Full table covering 4G]
    B[pgd entry covering 4M]
    C[pte covering one 4K page]
    D[4 consecutive pte covering one 16K hugepage]
    E[128 consecutive pte covering one 512K hugepage]
    F[pgd entry covering 4M]
    G[pgd entry covering 4M]
    H[hugepd with one hugepte covering one 8M hugepage]

A --> B --> C & D & E
A --> F & G --> H
```

**8xx 16K**
```mermaid
graph LR
    A[Full table covering 4G]
    B[pgd entry covering 4M]
    C[pte covering one 16K page]
    E[32 consecutive pte covering one 512K hugepage]
    F[pgd entry covering 4M]
    G[pgd entry covering 4M]
    H[hugepd with one hugepte covering one 8M hugepage]

A --> B --> C & E
A --> F & G --> H
```

## 4xx
```
**No HugeTLBFS support**

```

**40x**
** DirectMap** 

```mermaid
graph LR
    A[Full table covering 4G]
    B[4 consecutive 4M pte covering with 16M Largepage]
     
A --> B
```
or
```mermaid
graph LR
    A[Full table covering 4G]
    B[huge pte entry covering 4M]
     
A --> B
```

**memap is flatmem**
**vmap/iomap**
```mermaid
graph LR
    A[Full table covering 4G]
    B[pgd covering 4M]
    C[pte covering 4K]
    

A --> B -->C
```

**44x**
```
**DirectMap** 
No Linux page table 256MB TLB entries bolted.
No hugetlbfs
```
**memap is flatmem**
**vmap/iomap**
```mermaid
graph LR
    A[Full table covering 4G]
    B[pgd covering 4M]
    C[pte covering 4K]
    

A --> B -->C
```

**4xx 4K**

```mermaid
graph LR
    A[Full table covering 4G]
    B[pgd covering 4M]
    C[pte covering 4K]
    

A --> B -->C
```

**44x 16K**

```mermaid
graph LR
    A[Full table covering 4G]
    B[pgd covering 64M]
    C[pte covering 16K]
    

A --> B -->C
```

**44x 64K**

```mermaid
graph LR
    A[Full table covering 4G]
    B[pgd covering 1G]
    C[pte covering 64K]
    

A --> B -->C
```

**44x 256K**
```mermaid
graph LR
    A[Full table covering 4G]
    B[pgd covering 4G]
    C[pte covering 256K]
    

A --> B -->C
```

**4xx with 64bit PTE**