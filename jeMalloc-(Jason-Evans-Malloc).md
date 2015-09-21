# Performance Measure of any allocator
Allocator performance is typically measured via some combination of application **execution time** and **average or peak application memory usage**. 

# Issues to consider in any allocator
1. Fragmentation (Internal and external)
2. Cache locality (Try allocating memory together)
3. False sharing (single cache lines used by multiple processors because allocator allocated objects to different processors on the same cache line.
4. If the allocator uses locks - then try reducing lock contention (a good approach is fine grained locking instead of global locking)

We should  make a table and write in one two lines as to how different allocators handle these scenarios.

# Link to the documentation
[http://www.canonware.com/jemalloc/](http://www.canonware.com/jemalloc/)  
[https://www.facebook.com/notes/facebook-engineering/scalable-memory-allocation-using-jemalloc/480222803919](https://www.facebook.com/notes/facebook-engineering/scalable-memory-allocation-using-jemalloc/480222803919)

# Algorithm and Data Structures
They have **arenas** which _depend_ on the number of processors.  
1. **Single processor** - 1 arena  
2. **Multiple processor** - 4 x number of processors

**One thread is mapped to multiple arenas**. There is no one to one correspondence -- jemalloc uses multiple arenas, but uses a more reliable mechanism than hashing for assignment of threads to arenas. Rather than hashing the thread’s unique identifier, the arena is chosen in round-robin fashion, such that arenas. are guaranteed to all have had approximately the same number of threads assigned to them. Reliable pseudo-random hashing of thread identifiers (in practice, the identifiers are pointers) is notoriously difficult, which is what eventually motivated this approach. It is still possible for threads to contend with each other for a particular arena, but on average, it is not possible to do initial assignments any better than round-robin assignment. Dynamic re-balancing could potentially decrease contention, but the necessary bookkeeping would be costly, and would rarely be sufficiently beneficial to warrant the overhead.

- Arenas have chunks which have page runs which are generally of size of multiples of 4GiB.
- There are three **major** size classes:

1. **small** : [8], [16, 32, 48, ..., 128], [192, 256, 320, ..., 512], [768, 1024, 1280, ..., 3840] : uses binary buddy algorithm for carving blocks out of page runs. (see para after the image)
2. **large** : [4 KiB, 8 KiB, 12 KiB, ..., 4072 KiB] : also uses binary buddy algorithm for carving chunks out of the page runs.
_Runs can be repeatedly split in half to as small as one page, but can only be coalesced in ways that reverse the splitting process. Information about the states of the runs is stored as a page map at the beginning of each chunk._
3. **huge** : [4 MiB, 8 MiB, 12 MiB, ...] : if size(requested) > 1/2 size(chunk), use dedicated allocation (which means do not go to arenas and stuff). Metadata about huge allocations are stored in a single red-black tree. Since most applications create few if any huge allocations, using a single tree is not a scalability issue.

- For allocating a memory block of size x, round it up to the nearest power of size class. 

Application threads are assigned arenas in round-robin fashion upon first allocating a small/large object. Arenas are completely independent of each other. They maintain their own chunks, from which they carve page runs for small/large objects. Freed memory is always returned to the arena from which it came, regardless of which thread performs the deallocation.

![Image](https://scontent-lga1-1.xx.fbcdn.net/hphotos-xaf1/v/t1.0-9/168744_490348332199_5569868_n.jpg?oh=9d14adf02ba9f3e242f5189b7ea82b96&oe=569D5C1D)

Each arena chunk contains metadata (primarily a page map), followed by one or more page runs. Small objects are grouped together, with additional metadata at the start of each page run, whereas large objects are independent of each other, and their metadata reside entirely in the arena chunk header. Each arena tracks non-full small object page runs via red-black trees (one for each size class), and always services allocation requests using the non-full run with the lowest address for that size class. Each arena tracks available page runs via two red-black trees — one for clean/untouched page runs, and one for dirty/touched page runs. Page runs are preferentially allocated from the dirty tree, using lowest best fit.

- Each thread also maintains a cache. First check the cache and then go to the arena. Caches are thread local, thus no synchronization but arenas require either bin locking or full arena locking.
- Cached objects that go unused for one or more Garbage collection passes are progressively flushed to their respective arenas using an exponential decay approach.

![Image](https://scontent-lga1-1.xx.fbcdn.net/hphotos-ash2/v/t1.0-9/167209_490348547199_7377432_n.jpg?oh=5ef147fdb561769593fc0d717977bcaa&oe=569A5C45)

# Questions
1. When do we get more from OS
2. How do blocks know which arena to return back on deallocation
