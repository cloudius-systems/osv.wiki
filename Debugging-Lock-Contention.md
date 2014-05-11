The purpose of this document is to show tools to help finding unexpected lock contention which is slowing down a workload. 

When a thread needs a mutex but it's already locked, this causes a context switch which is orders of magnitude slower than an uncontended lock/unlock (ball-park figures are about 10 times slower on a single CPU, about 50 times slower when the lock is held by another CPU). Lock contention may also increase the idle time, if there are no additional threads wanting to run.

In some workloads, we can discover that one mutex is causing much of this lock contention, and perhaps it can be replaced by a lock-free algorithm or RCU (e.g., when the mutex is protecting a read-mostly data structure) which will avoid this contention. This document explains how to find these problematic mutexes.

The text below follows a real example of running "memcached" with UDP, using the image
```
make image=memcached,mgmt.shell
```

For more information, check out [Debugging OSv](Debugging OSv), [Trace analysis using trace.py](Trace analysis using trace.py).

## Counting mutex waits
The first step is to verify that we do have a problem with excessive mutex-related context switches, by counting the frequency of context switches, mutex-caused context switches, and mutex use in general.
One easy way to do this counting is with the "perf stat" command in our shell.

Our image includes both the shell and memcached, so let's just run it:
```
sudo scripts/run.py -m4G -c1 -Vnv
```
The "-nv" is needed to enable networking for the memcached server. You'll now see output like:
```
OSv v0.08-63-g7166013
eth0: 192.168.122.89
Memcached for OSV, based on Memcached 1.4.15

[/]% 
```

In the shell prompt, the `perf stat <tracepoints>` command can be used to periodically show the frequency of the given tracepoints. In the following example, 