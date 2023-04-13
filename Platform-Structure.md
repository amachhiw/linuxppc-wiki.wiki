The arch/powerpc code base supports many different platforms, this page tries
to provide an overview of how they are structured.

Note that some platforms support 64-bit and 32-bit, or big and little endian,
so some platforms appear twice in the tree below.

Some platforms can be built together into a single kernel image. Platforms
marked with a :green_circle: can be built with other platforms at the same
level of the tree.

- 64-bit
  - Book3S
    - Little Endian
      - pseries (`CONFIG_PPC_PSERIES`) :green_circle:
      - powernv (`CONFIG_PPC_POWERNV`) :green_circle:
      - microwatt (`CONFIG_PPC_MICROWATT`) :green_circle: `SMP=n` only
    - Big Endian
      - pseries (`CONFIG_PPC_PSERIES`) :green_circle:
      - powernv (`CONFIG_PPC_POWERNV`) :green_circle:
      - microwatt (`CONFIG_PPC_MICROWATT`) :green_circle: `SMP=n` only
      - powermac (`PPC_PMAC64`) :green_circle:
      - PS3 (`CONFIG_PPC_PS3`) :green_circle:
      - Cell (`CONFIG_PPC_CELL`) :green_circle:
      - pasemi (`CONFIG_PPC_PASEMI`) :green_circle:
      - Maple (`CONFIG_PPC_MAPLE`) :green_circle:
  - Book3E
    - 85xx (`CONFIG_FSL_SOC_BOOKE`)
- 32-bit
  - Book3S
    - 512x (`CONFIG_PPC_MPC512x`) :green_circle:
    - 52xx (`CONFIG_PPC_MPC52xx`) :green_circle:
    - 82xx (`CONFIG_PPC_82xx`) :green_circle:
    - 83xx (`CONFIG_PPC_83xx`) :green_circle:
    - 86xx (`CONFIG_PPC_86xx`) :green_circle:
    - amigaone (`CONFIG_AMIGAONE`) :green_circle: `SMP=n` only
    - chrp (`CONFIG_PPC_CHRP`) :green_circle:
    - embedded6xx (`CONFIG_EMBEDDED6xx`) :green_circle: `SMP=n` only
    - powermac (`CONFIG_PPC_PMAC`) :green_circle:
  - 85xx (`CONFIG_PPC_85xx`)
  - 8xx (`CONFIG_PPC_8xx`)
  - 40x (`CONFIG_40x`)
  - 44x (`CONFIG_4xx`)


Because there are so many build-time decision points, getting build coverage
for the entire architecture is non-trivial.

To get at least some build coverage for each of the platforms above, the
following set of defconfigs should be built:

 - `ppc64_allmodconfig`
 - `ppc64le_allmodconfig`
 - `microwatt_defconfig`
 - `corenet64_smp_defconfig`
 - `corenet32_smp_defconfig`
 - `ppc32_allmodconfig`
 - `amigaone_defconfig`
 - `wii_defconfig`
 - `ppc40x_defconfig`
 - `ppc44x_defconfig`
