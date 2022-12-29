# Low-level Layer
Upon boot time on `x86_64`, in [`arch_setup_free_memory()`](https://github.com/cloudius-systems/osv/blob/bae4381d1d0558b7a684294e9203864f9652395c/arch/x64/arch-setup.cc#L95-L202), OSv discovers how much physical memory is available by reading _ent820_ entries and then linearly maps the identified memory ranges by calling [`memory::free_initial_memory_range()`](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L1627-L1650). On `aarch64`, the available physical memory information is retrieved from DTB as coded in `dtb_setup()` in `arch/aarch64/arch-dtb.cc`. Once the memory is discovered, all corresponding memory ranges are ultimately registered in [`memory::free_page_ranges`](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L658) of type [`page_range_allocator`](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L542-L656) that effectively tracks all used/free physical memory and implements lowest level memory allocation logic. The key fields of `page_range_allocator` are [`_free_huge`](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L630-L634) and [`_free`](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L635-L639). The first one is an _intrusive_ multiset of page ranges of size >= 256 MB, the latter is an array of 16 _intrusive_ lists where each stores page ranges of corresponding logarithmic size. At this level, memory is tracked/allocated/freed in 4K chunks (pages) aligned at 0x...000 addresses, which means that individual [page range](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/include/osv/mempool.hh#L100-L108) is a contiguous area of physical memory N-pages long. 

So for example, given 100MB from the host on QEMU on x86_64, OSv would find 3 memory ranges - smaller ~640KB in lower memory, medium 1MB located in the 2nd MB, and the largest one starting at wherever `loader.elf` ends - roughly 9.5MB offset and ending at 100MB. With OSv running with 100MB of RAM and gdb paused right after `arch_setup_free_memory()`, the `free_page_ranges` looks like this:
```
(gdb) osv heap
0x0000400000001000 0x000000000009e000 // Lower RAM < 640KB 
0x0000400000100000 0x0000000000100000 // 2nd MB - ends right below the kernel
0x000040000094d000 0x0000000005a90000 // Starts right above the kernel
```

For more details on how memory is managed and set up at the lowest level, please read [Managing Memory Pages](https://github.com/cloudius-systems/osv/wiki/Managing-Memory-Pages).

# High-level layer
From this point on, OSv is ready to handle "malloc/free" family and `memory::alloc_page()/free_page()` calls by drawing/releasing memory from/to `free_page_ranges` in form of `page_range` objects (see methods `page_range_allocator::alloc()`, `alloc_aligned()` and `free()`) and mapping to virtual address ranges. However until much later when SMP is enabled (multiple vCPUs are fully activated), the allocations would be handled at a different granularity than after SMP is on. In addition in the first phase (pre-SMP enabled) the allocations draw pages directly from the `free_page_ranges` object, whereas after SMP is enabled they draw memory from L1/L2 pools.

There are as many [**L1** pools](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L1239) as vCPUs (`per-cpu` construct) and a [**single global L2** pool - `global_l2`](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L1253). The [L1 pools](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L1079-L1143) draw pages in form of [`page_batch`](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L1139-L1143) from the [global L2 pool](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L1145-L1237) which in turn draws page ranges from `free_page_ranges`. Both L1 and L2 pools operate at page size level and implement _low/high watermark algorithm_ (for example L1 pools keep at least 128 pages of memory available). The high-level memory allocation functions (like `malloc`) draw memory from L1 pool using [`untracked_alloc_page `](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L1561-L1572) and [`untracked_free_page `](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L1581-L1588).

TODO: Describe L1 and L2 in more detail

It is also worth noting that most malloc functions (except for `malloc_large`) end up calling [`std_malloc()`](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L1665-L1696) that allocates virtual memory in different ways depending on whether we are in pre/post-SMP enabled mode and depending on the size of the memory request. The sizes ranges are:
* x <= 1024 (page size/4)
* 1024 < x <= 4096
* x > 4096

If we are in _SMP-enabled_ mode and the requested size is less or equal to 1024 bytes, the allocation is going to be delegated to [malloc pools](https://github.com/cloudius-systems/osv/blob/69ea10059c579ccdfbcd154c13a466e18fd81a38/core/mempool.cc#L176-L352). Malloc pools are setup per-CPU and dedicated to specific size range (2^(k-1) < x <=2^k where k is less or equal 10). The way `std_malloc()` handles <= 4K allocations directly impacts varying degrees of underlying physical memory utilization. For example,  any request above 1024 bytes will use the whole page and in the worst-case scenario waste 3K of physical memory. Similarly, malloc pool allocations in worst-case scenarios may waste up to half of the 2^k-1 segment size. 

TODO: Describe how exactly pre-SMP and post-SMP memory allocation differs.

The `malloc_large/free_large()` functions draw/release memory directly from/to `free_page_ranges` in both pre-and post-SMP-enabled phases. 

# Mapping
* Page tables
* Code in mmu.cc

```
 ------  0x 0000 0000 0000 0000
 |    | 
 ------  0x 0000 0040 0020 0000  elf_start     --\ 
 |    |                                          |- Kernel (Core ELF) - < 8MB 
 ------  0x 0000 0040 00a0 0000  elf_start + elf_size 
 |    | 
 |-----  0x 0000 1000 0000 0000  program_base  - 16 T --\  
 |    |                                          |- s_program - 8G 
 |----|  0x 0000 1002 0000 0000  --\           --X 
 |    |                             |- Program   | 
 |----|  0x 0000 1004 0000 0000  --/             | 
 |    |                                          |- ELF Namespaces(max: 32) - 256G 
 |    |  ......................                  | 
 |    |                                          | 
 |----|  0x 0000 1042 0000 0000                --/ 
 |    |
 |----|  0x 0000 2000 0000 0000  VMAs start    --\
 |    |                                          | - VMAs (mmap)  
 |-----  0x 0000 8000 0000 0000  VMAs end      --/
 |    | 
 ------  0x ffff 8000 0000 0000  phys_mem      --\ 
 |    |                                          |- Main Area - 16T 
 ------  0x ffff 9000 0000 0000                --X 
 |    |                                          |- Page Area - 16T 
 ------  0x ffff a000 0000 0000                --X 
 |    |                                          |- Mempool Area - 16T 
 ------  0x ffff b000 0000 0000                --X 
 |    |                                          |- Debug Area - 80T 
 ------  0x ffff ffff ffff ffff                --/
``` 