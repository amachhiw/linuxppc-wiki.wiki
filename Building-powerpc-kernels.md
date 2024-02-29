# How to build the kernel for powerpc

## Toolchain

If you're not lucky enough to have a powerpc laptop, you can build with a cross compiler.

Some distros ship a cross toolchain, otherwise you can use a tarball.

### Any distro

You can use the toolchains helpfully provided by [bootlin](https://toolchains.bootlin.com/).

Download the tarball:

    wget https://toolchains.bootlin.com/downloads/releases/toolchains/powerpc64le-power8/tarballs/powerpc64le-power8--glibc--stable-2023.11-1.tar.bz2

Unpack it:

    tar -xf powerpc64le-power8--glibc--stable-2023.11-1.tar.bz2

Then set `CROSS_COMPILE`:

    export CROSS_COMPILE=$PWD/powerpc64le-power8--glibc--stable-2023.11-1/bin/powerpc64le-linux-

### Ubuntu

Install the cross-toolchain with:

    sudo apt-get install crossbuild-essential-ppc64el

If you don't already have them installed, you also need `make gcc bc`.

Then set `CROSS_COMPILE`:

    export CROSS_COMPILE=powerpc64le-linux-gnu-

### Fedora

Install the cross-toolchain with:

    sudo dnf install gcc-powerpc64le-linux-gnu binutils-powerpc64le-linux-gnu

If you don't already have them installed, you also need:

    sudo dnf install make gcc diffutils bc flex bison perl libmpc-devel openssl openssl-devel xz cpio

Then set `CROSS_COMPILE`:

    export CROSS_COMPILE=powerpc64le-linux-gnu-

## Building

When cross-building you need to tell the kernel build system that you want to
build for the powerpc architecture, and tell it where your toolchain is. You can
do that by setting environment variables (as we'll show here), or on the `make`
command line.

To set the architecture use:

    export ARCH=powerpc

We also need to set the cross compiler. If you followed the instructions above to install
a toolchain, you've already done it by setting `CROSS_COMPILE`. If you didn't follow the
instructions above then you'll have to set `CROSS_COMPILE` to the path of your cross
compiler.

Then you can build the kernel for ppc64le with:

    make ppc64le_defconfig
    make

For a faster build use:

    make -j $(nproc)

You can build other configurations & platforms with other defconfigs:

    make ppc64_defconfig            # PPC_BOOK3S_64
    make corenet64_smp_defconfig    # PPC_BOOK3E_64
    make pmac32_defconfig           # PPC_BOOK3S_32
    make corenet32_smp_defconfig    # PPC_85xx
    make mpc885_ads_defconfig       # PPC_8xx
    make ppc40x_defconfig           # PPC_40x
    make ppc44x_defconfig           # PPC_44x

## Building selftests

It's possible to cross-build the kernel selftests with the Bootlin or Ubuntu toolchains.

:rotating_light: This does not work with the Fedora toolchain (it doesn't have a cross libc)

Once again set the architecture:

    export ARCH=powerpc

And `CROSS_COMPILE` as above.

Then you can build the selftests with:

    make defconfig
    make headers
    make -C tools/testing/selftests/powerpc