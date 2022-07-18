OSv supports a variety of filesystems which are described in the below paragraphs. Layers-wise, it comes with the VFS layer (see `fs/vfs/*`) and particular filesystem implementations found under `fs/**/*` with the exception of ZFS. 
# Root Filesystem
During boot time, OSv initially mounts the BootFS filesystem (see [`vfs_init()`](https://github.com/cloudius-systems/osv/blob/fd716a7723fb36a66ab29df56137179b0eb2bdb5/fs/vfs/main.cc#L2702-L2735) and [`mount_rootfs()`](https://github.com/cloudius-systems/osv/blob/fd716a7723fb36a66ab29df56137179b0eb2bdb5/fs/vfs/main.cc#L2429-L2443)) and then proceeds to mount and pivot to a 'real' filesystem like RoFS, ZFS or VirtioFS (for details see this code in [`loader.cc`](https://github.com/cloudius-systems/osv/blob/fd716a7723fb36a66ab29df56137179b0eb2bdb5/loader.cc#L463-L507)) unless the `--nomount` kernel option was specified. The root filesystem can be explicitly selected using the `--rootfs` option, otherwise, the loader will try to discover it by trying RoFS, then Virtio-FS, and eventually ZFS.

Please note that OSv also supports the `/etc/fstab` file where one could add an extra filesystem mount point. In addition, one can mount an extra filesystem by supplementing appropriate options to the command line like so:
```
scripts/run.py --execute='--rootfs=rofs --mount-fs=zfs,/dev/vblk0.2,/data /hello
```
# RamFS
# RoFS
# ZFS
# VirtioFS
# NFS