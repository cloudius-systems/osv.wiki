The AArch64 Port of OSv has been started, initially targeting the QEMU [Mach-virt](http://git.qemu.org/?p=qemu.git;a=blob;f=hw/arm/virt.c) platform, running on the [ARM Foundation Model v8](http://www.arm.com/products/tools/models/fast-models/foundation-model.php).

These are some brief instructions about how to cross-compile OSv's loader.img (very incomplete still) on an X86-64 build host machine.

At the time of writing this, the available functionality is minimal: the loader image boots, minimal exception vectors are installed, the minimal kernel ELF dynamic relocations needed are done, tls is set up and the many constructors required to initialize the machine, the kernel, and the C++ runtime are run.
Command line arguments are passed to main, a welcome string is displayed, and the system halts.

## Crosscompiler Tools and Host Image from Linaro

You can find a 32bit [ :-( needs multilib ] crosscompiler from Linaro, in particular the package

gcc-linaro-aarch64-linux-gnu-4.8-2013.12_linux, which is not distro-specific [ :-) ], and includes all tools needed for building.

[http://releases.linaro.org/13.12/components/toolchain/binaries](http://releases.linaro.org/13.12/components/toolchain/binaries)

For the host root filesystem for AArch64, a good option is the Linaro LEG Image

linaro-image-leg-java-genericarmv8-20131215-598.rootfs.tar.gz

[http://releases.linaro.org/13.12/openembedded/aarch64/](http://releases.linaro.org/13.12/openembedded/aarch64/)


------------------------------
Crosscompiler Tools for Ubuntu
------------------------------

For Ubuntu there are AArch64 crosscompilers available in the official
repositories as well e..g packages

g++-4.8-aarch64-linux-gnu
gcc-4.8-aarch64-linux-gnu



## Environment Variables for make

In addition to the general requirements (see [README.md](https://github.com/cloudius-systems/osv/blob/master/README.md)),

note that the simple build system recognizes the **CROSS_PREFIX**
environment variable, and looks for the following build tools:

CXX=$(CROSS_PREFIX)g++
CC=$(CROSS_PREFIX)gcc
LD=$(CROSS_PREFIX)ld
STRIP=$(CROSS_PREFIX)strip
OBJCOPY=$(CROSS_PREFIX)objcopy
HOST_CXX=g++

At the beginning of the build process, look for this message:

build.mk:
build.mk: building arch=aarch64, override with ARCH env
build.mk:

If the message does not say arch=aarch64, the crosscompiler could not be found or run correctly.
In this case, check the **CROSS_PREFIX** variable,
or the compiler binary name if it's not canonical (do you need to add a symlink for example from aarch64-linux-gnu-g++-4.8.3 to aarch64-linux-gnu-g++ ?).
As a last resort, you can manually override all the tools using environment variables for each one of them.

## Crosscompiler Tools & Image from Linaro

You can find a [ 32bit :-( needs multilib] crosscompiler from Linaro,
in particular the package

gcc-linaro-aarch64-linux-gnu-4.8-2013.12_linux,

which is not distro-specific [ :-) ], and includes all tools needed.

For debugging purposes, a standalone gdb package for target AAarch64
can be also downloaded from the Linaro web site.

For the root filesystem for AArch64, a good option is the Linaro LEG Image

linaro-image-leg-java-genericarmv8-20131215-598.rootfs.tar.gz

http://www.linaro.org/downloads/

------------------------------
Crosscompiler Tools for Ubuntu
------------------------------

For Ubuntu there are AArch64 crosscompilers available in the official
repositories as well e..g packages

g++-4.8-aarch64-linux-gnu
gcc-4.8-aarch64-linux-gnu


--------------------------------------
ARMv8 Foundation Model guest debugging
--------------------------------------

In ARMv8 Foundation model it would be possible to debug the guest kernel
via the following setup:

1. Start Foundation model with options

--network=nat --network-nat-ports=1234=1234

The latter option will expose the gdb port used by QEMU on the host side
(default port 1234) to the same port number in the guest running inside
the model.

2. If you are skipping the user space initialization via something like
init=/bin/sh for speedup, in Foundation model you will need to run at least:

/sbin/udhcpc eth0

3. In Foundation model start qemu-system-aarch64 with the -s -S options

4. On the host side, open gdb in a new terminal window and attach to the
guest kernel with the command:

target remote :1234

This is not currently functional due to unimplemented support in
KVM/QEMU.

---
Jani Kokkonen <jani.kokkonen@huawei.com>
Claudio Fontana <claudio.fontana@huawei.com>