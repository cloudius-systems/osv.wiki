
The purpose of the script is to display trace data, possibly applying various transformations to make the data more digestable. It operates on a trace file, which needs to be obtained beforehand.

See [Tracepoints](Debugging-OSv#tracepoints) page to learn more about tracing OSv, how to enable it, etc.

# Obtaining trace file

Currently the trace file can be obtained only via GDB. Support for direct download from OSv instance is planned.

To save the trace data into a file (named `trace_file`) connect with GDB to OSv and execute:

```text
gdb$ osv trace save trace_file
```

Alternatively, you can use this shell one-liner to automate the whole process including starting gdb:
```sh
gdb build/release/loader.elf -batch -ex conn -ex  "osv trace save trace_file"
```

# Example

This section will show how to collect and list some trace.

First, start run some OSv test:
```
scripts/run.py -H -e "--trace=sched_wait* --trace-backtrace /tests/misc-fs-stress.so file"
```

Explanation of parameters:
* `-H` means the OSv instance should not terminate on poweroff, we use it because we need to get the trace before it powers off
* `--trace=memory_malloc` enables `memory_malloc` tracepoint which we are interested in collecting
* `--trace-backtrace` enables collecting of call backtrace at tracepoints; we want to know where the tracepoints are called from

Let the test run for a while, then collect the trace: 

```sh
gdb build/release/loader.elf -batch -ex conn -ex  "osv trace save trace"
```

Then you can list the samples (it's good to use `less` because typically there will be a lot of samples):

```sh
scripts/trace.py list trace | less
```

The output will look like this:
```text
0xffffc0003e990010  0 1389705265.413128853 memory_malloc        buf=0xffffc0003cb73500, len=152
0xffffc0003e990010  0 1389705265.413129568 memory_malloc        buf=0xffffc00036677980, len=80
0xffffc0003e990010  0 1389705265.413130045 memory_malloc        buf=0xffffc0003cb44b80, len=80
...
```
Meaning of the columns is:
```text
Thread ID         CPU            TIMESTAMP TRACEPOINT           ARGUMENTS                   
0xffffc0003e990010  0 1389705265.413128853 memory_malloc        buf=0xffffc0003cb73500, len=152
```

If backtrace was collected you can show it by passing `-b` option to `trace.py list`:

```sh
scripts/trace.py list -b trace
0x0000000000d0ee58  0 1389705320.885835886 memory_malloc        buf=0xffffc00035f47800, len=192   [log, operator(), zfs_kmem_alloc, zfs_range_lock, zfs_get_data, zil_lwb_commit, zil_close, zfsvfs_teardown, sys_umount2, unmount_rootfs]
0x0000000000d0ee58  0 1389705320.885836601 memory_malloc        buf=0xffffc0003fe1f158, len=8   [log, operator(), zfs_kmem_alloc, dmu_buf_hold_array_by_dnode, zfs_get_data, zil_lwb_commit, zil_close, zfsvfs_teardown, sys_umount2, unmount_rootfs]
```

