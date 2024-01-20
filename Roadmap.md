## Improve tooling
* Improve capstan (see [Capstan "2.0" Wiki](https://github.com/cloudius-systems/capstan/wiki/Capstan-2.0))
* Create IntelliJ, Maven and or Gradle plugins to deploy Java, Node, etc apps
* Run Docker images on OSv (possibly musl-based like Alpine are better)
   * There is already an existing example - https://github.com/cloudius-systems/osv-apps/tree/master/openjdk12-jre-from-docker

## Others
* Consider read-write filesystem alternative to ZFS - [ext2/3/4 ?](https://github.com/cloudius-systems/osv/issues/1179)
* Support other booting methods [UEFI](https://github.com/cloudius-systems/osv/issues/1098)
* Improve [gdb support](https://github.com/cloudius-systems/osv/issues/1167)
* [#1069](https://github.com/cloudius-systems/osv/issues/1069) - Add vsock support
* Support other hypervisors
   * Support new KVM-bases AWS instances (see https://github.com/cloudius-systems/osv/issues/924)
   * Support AWS Graviton (see https://github.com/cloudius-systems/osv/issues/1295)
   * Support Hyper-V (see https://github.com/cloudius-systems/osv/issues/735)
* Support .NET Core executables
   * See what needs to be finished in [this thread](https://groups.google.com/d/msg/osv-dev/k69cHw7qvTg/9NqPq70IAwAJ)
* Refresh the look and feel of http://osv.io
* [RISC-V port](https://github.com/cloudius-systems/osv/issues/1171)

## Various finer-level improvements
* Optimize futex - see https://github.com/cloudius-systems/osv/issues/853
* Add some spinning to `mutex_lock` - see #28 (there is already some patch by Nadav on the mailing list) 
* [#28](https://github.com/cloudius-systems/osv/issues/28) - Optimize atomic operations on UP (single-VCPU)
* [#1016](https://github.com/cloudius-systems/osv/issues/1016) - Add support for smb2/3 (samba) file system T
   * There is already a [patch sent to the list](https://groups.google.com/d/msg/osv-dev/QToC22-QHiA/ejSOMGe7BwAJ)
* Speedup VFS - https://github.com/cloudius-systems/osv/issues/450
* [#1041](https://github.com/cloudius-systems/osv/issues/1041) - Idea for easily creating OSv images from a list of Ubuntu packages
* Fix networking bugs
   * https://github.com/cloudius-systems/osv/issues/420
   * https://github.com/cloudius-systems/osv/issues/454
* Optimize memory allocator to better deal with "small" amount of memory - https://github.com/cloudius-systems/osv/issues/1013
* Improve XEN support
   * https://github.com/cloudius-systems/osv/issues/498
   * https://github.com/cloudius-systems/osv/issues/345
* Speed-up realloc() by mremap() - https://github.com/cloudius-systems/osv/issues/184
* Investigate virtio-net “slow path” - https://github.com/cloudius-systems/osv/issues/177