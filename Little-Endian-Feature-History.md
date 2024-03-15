Matrix of notable little endian-related features and which kernel version they were introduced in.

***This does not take into account backports to stable branches.***

| Kernel Version | Feature                  
|----------------|--------
| 3.13           | `FIXUP_ENDIAN`<sup>1</sup>
| 3.13           | `CONFIG_CPU_LITTLE_ENDIAN`<sup>2</sup>
| 3.16           | ELFv2 kernel
| 3.16           | ppc64le zImage
| 4.10           | Bi-endian build w/out clean <sup>3</sup> |
| v6.2           | [Big endian ELFv2 kernel](https://git.kernel.org/torvalds/c/5017b45946722bdd20ac255c9ae7273b78d1f12e)
| v6.5           | [Big endian ELFv2 kernel by default](https://git.kernel.org/torvalds/c/8c5fa3b5c4df3d071dab42b04b971df370d99354)

1. Kernel is able to switch to the endian it is compiled for on entry.
2. The ability to configure the kernel to be built little endian - this essentially the epoch for LE. Commit 7c105b63bd98 `powerpc: Add CONFIG_CPU_LITTLE_ENDIAN kernel config option.`

3. Ability to switch the endian of the build (via .config), without needing to `make clean`.