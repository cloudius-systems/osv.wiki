The AArch64 Port of OSv has been started, initially targeting the QEMU [Mach-virt](http://git.qemu.org/?p=qemu.git;a=blob;f=hw/arm/virt.c) platform, running on the [ARM Foundation Model v8](http://www.arm.com/products/tools/models/fast-models/foundation-model.php).

## Functional Status

Only the main() function of the loader is reached, prints the args and halts.

## Component Status

* **external dependencies**: mostly **done**, some surprises might come from the Java part (we are far from there)
[https://github.com/hw-claudio/osv_external_aarch64](https://github.com/hw-claudio/osv_external_aarch64)
* **libc**: pthread.cc _pthread::allocate_stack_ and _pthread::free_stack_ are implemented with malloc and free, while we should use _mmu::map_anon_. This is not done yet because of missing page fault handling.
Also, we need to implement setjmp, longjmp and signal variants.
* **hardware information passing** from the host to the guest is not available yet, addresses, interrupts, etc are hard-coded based on the QEMU Mach-virt platform. **Need: ACPI from QEMU**. Alternative: devicetree.
* **ELF64**: only the initial relocations for get_init() are supported. Much more work is required later to be able to actually run applications.
* **memcpy_decode, memcpy_fixup**: not a priority atm, still not implemented. Trivial memcpy and memcpy_backwards functions are used on AArch64.
* **console**: only basic pl011 UART output for the debug_console is available, no input.
* **backtrace**: currently only abort()s, for the implementation we need the **fault fixup** to be able to implement the **safe_ptr** which are needed for the backtrace.
* **power**: currently stubbed, needs **ACPI** - alternative PSCI? Would prefer to avoid both PSCI and DeviceTree and just use ACPI on the server as it should be in the long term.
* **exception handling**: currently only puts debugging info into registers and halts. Work in progress.
* **page fault and VMA handling**: work in progress.
* **interrupts**: Nothing there, but work in progress on this.
* **GIC**: Nothing there, but a model of GICv2 is being worked on.
* **Generic Timers**: Nothing there, but some code is being worked on.
* **scheduling**: Nothing there yet, will come.
* **signals**: Nothing there yet, will come.

## Build instructions

These are some brief instructions about how to cross-compile OSv's loader.img (very incomplete still) on an X86-64 build host machine.

At the time of writing this, the available functionality is minimal: the loader image boots, minimal exception vectors are installed, the minimal kernel ELF dynamic relocations needed are done, tls is set up and the many constructors required to initialize the machine, the kernel, and the C++ runtime are run.
Command line arguments are passed to main, a welcome string is displayed, and the system halts.

## Crosscompiler Tools and Host Image from Linaro

You can find a 32bit (needs multilib :worried:) crosscompiler from Linaro, in particular the package

**gcc-linaro-aarch64-linux-gnu-4.8-2013.12_linux**, which is not distro-specific :smiley:, and includes all tools needed for building.

[http://releases.linaro.org/13.12/components/toolchain/binaries](http://releases.linaro.org/13.12/components/toolchain/binaries)

For the host root filesystem for AArch64, a good option is the Linaro LEG Image

**linaro-image-leg-java-genericarmv8-20131215-598.rootfs.tar.gz**

[http://releases.linaro.org/13.12/openembedded/aarch64/](http://releases.linaro.org/13.12/openembedded/aarch64/)

## Crosscompiler Tools for Ubuntu

For Ubuntu there are AArch64 crosscompilers available in the official
repositories as well. Packages are named **g++-4.8-aarch64-linux-gnu** and **gcc-4.8-aarch64-linux-gnu**.

## Preparing the AArch64 Host

You will need to have or build an AArch64 linux kernel for the Host, which will be run on top of the Foundation v8 Model.
In addition to that, you will need the bootwrapper, which you can get from:

[http://git.kernel.org/pub/scm/linux/kernel/git/cmarinas/boot-wrapper-aarch64.git](http://git.kernel.org/pub/scm/linux/kernel/git/cmarinas/boot-wrapper-aarch64.git)

Use the **foundation-v8.dts**, and my suggestion is to use nfsroot to mount the root filesystem (the linaro LEG image). The boot wrapper takes as input the linux kernel **Image** and produces **linux-system.axf**, which will be the input for the Foundation Model.

## Running ARMv8 Foundation Model

Start the Foundation model:

```
./Foundation_v8 --image=linux-system.axf --cores=1 --network=nat --network-nat-ports=1234=1234
```

The latter option will expose the 1234 port on the host side to the same port number in the guest running inside the model. You can add additional mappings as desired/needed.

If you are skipping the user space initialization via something like init=/bin/sh for speedup (edit the bootwrapper Makefile), in Foundation model you might need to run:

```
/sbin/udhcpc eth0
```

## Preparing the guest: External dependencies

The external dependencies are still not bolted in as a git submodule.
Therefore you will need to manually fetch:

[https://github.com/hw-claudio/osv_external_aarch64](https://github.com/hw-claudio/osv_external_aarch64)

and for example symlink to that material from the external directory as **aarch64**. For example:

```
cd ~/osv/external
ln -s ~/osv_external_aarch64 aarch64
```

## Preparing the guest: Environment Variables for make

In addition to the general requirements for building OSv (see [README.md](https://github.com/cloudius-systems/osv/blob/master/README.md)),

note that the simple build system recognizes the **CROSS_PREFIX**
environment variable, and looks for the following build tools:

```
CXX=$(CROSS_PREFIX)g++
CC=$(CROSS_PREFIX)gcc
LD=$(CROSS_PREFIX)ld
STRIP=$(CROSS_PREFIX)strip
OBJCOPY=$(CROSS_PREFIX)objcopy
HOST_CXX=g++
```

At the beginning of the build process, look for this message:

```
build.mk:
build.mk: building arch=aarch64, override with ARCH env
build.mk:
```

If the message does not say **arch=aarch64**, the crosscompiler could not be found or run correctly.
In this case, check the **CROSS_PREFIX** variable,
or the compiler binary name if it's not canonical (do you need to add a symlink for example from g++-4.8.3 to g++ ?).
As a last resort, you can manually override all the tools using environment variables for each one of them.

```
Jani Kokkonen <jani.kokkonen@huawei.com>
Claudio Fontana <claudio.fontana@huawei.com>
```