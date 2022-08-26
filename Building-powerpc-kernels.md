# How to build the kernel for powerpc

## Toolchain

If you're not lucky enough to have a powerpc laptop, you can build with a cross compiler.

Some distros ship a cross toolchain, otherwise you can use a tarball.

### Any distro

You can use the toolchains helpfully provided by [bootlin](https://toolchains.bootlin.com/).

    wget https://toolchains.bootlin.com/downloads/releases/toolchains/powerpc64-power8/tarballs/powerpc64-power8--glibc--stable-2021.11-1.tar.bz2
    tar -xf powerpc64-power8--glibc--stable-2021.11-1.tar.bz2

Then set `CROSS_COMPILE`:

    export CROSS_COMPILE=/tmp/powerpc64-power8--glibc--stable-2021.11-1/bin/powerpc64-linux-

### Ubuntu

Install the cross-toolchain with:

    sudo apt-get install crossbuild-essential-ppc64el

If you don't already have them installed, you also need `make gcc bc`.

Then set `CROSS_COMPILE`:

    export CROSS_COMPILE=powerpc64le-linux-gnu-

### Fedora

Install the cross-toolchain with:

    sudo dnf install gcc-c++-powerpc64-linux-gnu binutils-powerpc64-linux-gnu 
    dnf install gcc-powerpc64-linux-gnu

Then for both endians:

    export CROSS_COMPILE=powerpc64-linux-gnu-

## Building

When cross-building you need to tell the kernel build system that you want to
build for the powerpc architecture, and tell it where your toolchain is. You can
do that by setting environment variables (as we'll show here), or on the `make`
command line.

To set the architecture use:

    export ARCH=powerpc

We also need to set the cross compiler. Depending on which one you're using, and
which endian you're building for it differs slightly. If you followed the
instructions above to install a toolchain, you've already done it by setting `CROSS_COMPILE`. If you
didn't follow the instructions above then you'll have to set `CROSS_COMPILE` to
the path of your cross compiler.

Then you can build the kernel for little endian with:

    make powernv_defconfig        # or pseries_le_defconfig, or ppc64le_defconfig
    make

Or for big endian with:

    make ppc64_defconfig        # or pseries_defconfig, pmac32_defconfig etc.
    make

For a faster build use:

    make -j $(nproc)
