## Improve AArch64 support
* Get to the point where most unit tests including Java pass
* Improve tooling around building and testing on AArch64
   * Issue [1106](https://github.com/cloudius-systems/osv/issues/1106) - enhance main makefile to support building from host for aarch64
   * Fix various [bugs/limitations](https://github.com/cloudius-systems/osv/wiki/AArch64#bugslimitations)
   * Implement [gaps in respect to x86_64](https://github.com/cloudius-systems/osv/wiki/AArch64#gaps-with-respect-to-x64)
## Modularization/"Librarization"
* Hide most symbols and C++ standard library
   * Issue [97](https://github.com/cloudius-systems/osv/issues/97#issuecomment-643833296) - Be more selective on symbols exported from the kernel
   * The research results with numbers described in [this discussion](https://groups.google.com/d/msg/osv-dev/fs-jmyaXY_E/vWUk-wDDAAAJ) and [the older one](https://groups.google.com/d/msg/osv-dev/JsJfnhTX_EY/PKUvYm9-AQAJ) seem to indicate that both C++ standard library and other non-public symbols should be hidden in kernel to make this goal achievable
* [Create toolchain to optionally build custom kernel tailored to specific hypervisor or app](https://github.com/cloudius-systems/osv/issues/1110)
   * See this [original discussion](https://groups.google.com/d/msg/osv-dev/BHwN6Stm3n4/arvdOwl3AAAJ)
* Reduce kernel size
   * Shrinking kernel described in this early [discussion](https://groups.google.com/d/msg/osv-dev/hCYGRzytaJ4/D23S_ibNAgAJ) would really be a result of hiding C++ library and most symbols (see above) but also conditionally compiling in/out various modules (see the first bullet in the Modularization/"Librarization")
* Expose C++ APIs as C to hide C++ completely 
## Merge ipv6 branch into master
* Also, reach out to Spirent to see if any more networking related bugs fixed can be brought over from the https://github.com/SpirentOrion/osv fork
## Improve tooling
* Improve capstan
   * Better support QEMU on OSX (new accelerators)
   * Support pulling artifacts from GitHub nightly releases repo
   * Support running Firecracker, QEMU microvm
   * Support Virtio-FS
* Create IntelliJ, Maven and or Gradle plugins to deploy Java, Node, etc apps
* Run Docker images on OSv (possibly musl-based like Alpine are better)
   * There is already an existing example - https://github.com/cloudius-systems/osv-apps/tree/master/openjdk12-jre-from-docker
## Other finer-level improvements
* Help review and merge the ["lazy-allocated stack" patch](https://groups.google.com/g/osv-dev/c/tZnwiScmjZY/m/GkY0hV9EAwAJ) 
* [#1069](https://github.com/cloudius-systems/osv/issues/1069) - Add vsock support
* Test newer runtimes
   * Golang >= 1.13
   * Java > 12
   * DENO 1.0
* Support .NET Core executables
   * See what needs to be finished in [this thread](https://groups.google.com/d/msg/osv-dev/k69cHw7qvTg/9NqPq70IAwAJ)
* Refresh look and feel of http://osv.io
* Optimize memory allocator to better deal with "small" amount of memory - https://github.com/cloudius-systems/osv/issues/1013
* [#28](https://github.com/cloudius-systems/osv/issues/28) - Optimize atomic operations on UP (single-VCPU)
* [#1016](https://github.com/cloudius-systems/osv/issues/1016) - Add support for smb2/3 (samba) file system T
   * There is already a [patch sent to the list](https://groups.google.com/d/msg/osv-dev/QToC22-QHiA/ejSOMGe7BwAJ)
* [#1009](https://github.com/cloudius-systems/osv/issues/1009) - Make ZFS optional as a shared library
* [#212](https://github.com/cloudius-systems/osv/issues/212) - Support static executables
* [#1041](https://github.com/cloudius-systems/osv/issues/1041) - Idea for easily creating OSv images from a list of Ubuntu packages
* Fix networking bugs
   * https://github.com/cloudius-systems/osv/issues/420
   * https://github.com/cloudius-systems/osv/issues/454
* Speedup VFS - https://github.com/cloudius-systems/osv/issues/450
* Improve XEN support
   * https://github.com/cloudius-systems/osv/issues/498
   * https://github.com/cloudius-systems/osv/issues/345
* Speed-up realloc() by mremap() - https://github.com/cloudius-systems/osv/issues/184
* Investigate virtio-net “slow path” - https://github.com/cloudius-systems/osv/issues/177