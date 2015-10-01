# Some main points about the algorithm :  

* Each thread has it's own heap -- this helps reducing false sharing
* To handle producer consumer scenario, each thread also maintains a lock-free list of remotely freed objects.
* To favor locality at multiple levels  
   + Decoupling of local and remote objects promotes temporal locality
   + Removing object headers improves spatial locality in cache lines and page blocks
   + The integration with a lower level custom page manager which utilizes superpages avoids allocator-induced cache conflicts via contiguous allocation of page blocks in physical memory, and reduces the activity of the OS page manager, the number of page faults and the rate of TLB misses.
* Unlike many other high performance allocators, Streamflow allows returning memory to the OS when the footprint of the application shrinks.
* Streamflow is the first user-level memory allocator to control the layout of page blocks in physical memory, using superpages as the means to achieve contiguous allocation of each page block in physical memory. 

# How to get rid of headers :

Modern allocators tend to adopt segregated heaps because they en- able very fast allocation. Deallocation in segregated heap allocators is more intricate, because in order to comply with the semantics of free(), the allocator needs to be able to discover internally the size of each deallocated object, using the object pointer as its only input. Deallocation is simple if each object has a header pointing to the base of the heap segment from where the object was allocated. However, object headers introduce fragmentation, pollute caches, and eventually penalize codes with many small object allocations. Therefore, locality-conscious allocators such as PHKmalloc and Vam eliminate object headers entirely for small objects and use tables of free lists to manage released space in segregated heaps.

# Design of Streamflow :  

* All sorts of localities and low latency is accomplished via the use of a decoupled local heap architecture, the elimination of object headers, the careful layout of heaps in contiguously allocated physical memory and the exploitation of large pages (superpages).
* It has two components : 
  + Front end : which is a memory allocator which basically has per thread heaps to reduce thread contention.
  + Back end : which is a locality conscious page manager. What this module does is that it allocates "superpages". A superpage is large chunk of memory which ensures that the page blocks given to threads are allocated contiguously in memory. The page manager allocates pages blocks within superpages to achieve contiguous layout of each page block in physical memory, thus reducing self-interference (within page blocks) and cross-interference (between page blocks) in the cache.

# Front end : 

* Two types of objects : 
  + Small objects -- 2KB (generally half the size of the page)
  + Large objects -- handled differently

* Local heaps: (see figure 1 in [http://people.cs.vt.edu/~scschnei/papers/ismm06.pdf](http://people.cs.vt.edu/~scschnei/papers/ismm06.pdf))
  + each thread has multiple heaps (= number of the size classes) of its own.
  + no synchronisation needed (mostly). Synchronization is necessary only when the local heap does not have enough free memory available to fulfill a request, or during deallocations, when an object is freed by a thread other than the owner of the heap it was allocated from.
  + Heap has page blocks which are **contiguous** virtual memory areas (see the figure 1--  nicely shown). These page blocks form a doubly LL.
  + Size classes differ by 4 bytes. Prevents internal fragmentation.
  + When a page block becomes full, move it to the back of the list. And when an object is freed, bring its page block to the head. This improves temporal locality.

# Design considerations for page blocks : 

* 
