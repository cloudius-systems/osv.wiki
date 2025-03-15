This page explains the basic mechanics of the OSv thread scheduler in terms of what happens in which parts of the code. Before reading this page, one should familiarize oneself with the "The Thread Scheduler" section of [the OSv Usenix paper](https://www.usenix.org/system/files/conference/atc14/atc14-paper-kivity.pdf).
# Introduction
The core part of the scheduler implementation is the [`cpu::reschedule_from_interrupt()`](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/core/sched.cc#L245-L427). At a high level, this method determines if the current thread `p` running on this CPU should switch to a new thread `n` or if `p` should continue running. The key observation is that every kernel or application thread at some point will invoke `reschedule_from_interrupt()` either **involuntarily** (aka preemption) or **voluntarily** - waiting for some condition to occur, sleeping, or yielding. And this method would be called many times during the thread's lifetime from the moment it starts until it is terminated.
# Incoming wakeups
Each [sched::cpu](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/include/osv/sched.hh#L992-L1056) holds an array of incoming wakeup queues - `incoming_wakeups`. The length of the `incoming_wakeups` array is equal to the [number of cpus](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/arch/x64/smp.cc#L217), and each entry of the `incoming_wakeup_queue` type is a lock-less single-producer single-consumer queue ([spsc](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/include/osv/lockless-queue.hh#L22)) that holds a list of threads in the **waking** state to be woken up on this cpu.

A queue at the given index `c` is typically populated by the `sched::wakeup_impl()` executed on the same or different originating cpu `c` when [waking a thread](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/core/sched.cc#L1329) `t`. Before a thread `t` is _woken up_ and appended to its cpu's incoming wakeup queue, it changes its typical state of **waiting** (or **sending_lock**) to the one of **waking**.

The incoming wakup queues are consumed by the [`cpu::handle_incoming_wakeups()`](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/core/sched.cc#L521C6-L559) method that iterates over all cpu queues to [enqueue](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/core/sched.cc#L561-L565) the **waking** threads onto this cpu `runqueue` (see below). The threads placed on the cpu `runqueue` are changed from **waking** to **queued**. In the rare case when the dequeued thread is the current running one, its state is changed to **running** and skips runqueue. The `handle_incoming_wakeups()` is called by the _idle_ thread (see the [`do_idle()`](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/core/sched.cc#L470-L496)), `reschedule_from_interrupt()` and [`thread::yield()`](https://github.com/cloudius-systems/osv/blob/2a8035a19395e64c1ba831dbca081bfd45c9b5b4/core/sched.cc#L871C6-L901).

In summary, the `incoming_wakeups` queues serve as an intermediary step for threads between **waiting** and **queued**, and `handle_incoming_wakeups()` processes those queues to populate the given cpu's runqueue.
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