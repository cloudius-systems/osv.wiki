This page explains the basic mechanics of the OSv thread scheduler in terms of what happens in which parts of the code. Before reading this page, one should familiarize oneself with the "The Thread Scheduler" section of [the OSv Usenix paper](https://www.usenix.org/system/files/conference/atc14/atc14-paper-kivity.pdf).
# Introduction
The core part of the scheduler implementation is the [`cpu::reschedule_from_interrupt()`](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/core/sched.cc#L245-L427). At a high level, this method determines if the current thread `p` running on this CPU should switch to a new thread `n` or if `p` should continue running. The key observation is that every kernel or application thread at some point will invoke `reschedule_from_interrupt()` either **involuntarily** (aka preemption) or **voluntarily** - waiting for some condition to occur, sleeping, or yielding. And this method would be called many times during the thread's lifetime from the moment it starts until it is terminated.
# Incoming wakeups
Each [sched::cpu](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/include/osv/sched.hh#L992-L1056) holds an array ... queue of so-called incoming wakeups - `incoming_wakeups`. The `incoming_wakeups` of the `incoming_wakeup_queue` type is a lock-less single-producer single-consumer queue ([spsc](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/include/osv/lockless-queue.hh#L22)) that holds a list of threads to be woken up on this cpu.
It is populated ..
It is consumed ..
# Runqueue
# Timers
# Idle thread
# Rescheduling
## Preemption
### Preemption lock
## Voluntary switch
# Waiting
# Waking
# Load balancing
# Real-time scheduling