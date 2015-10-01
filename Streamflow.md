## Some main points about the algorithm :  

* Each thread has it's own heap -- this helps reducing false sharing
* To handle producer consumer scenario, each thread also maintains a lock-free list of remotely freed objects.
* To favor locality at multiple levels  
   + Decoupling of local and remote objects promotes temporal locality
   + Removing object headers improves spatial locality in cache lines and page blocks
   + The integration with a lower level custom page manager which utilizes superpages avoids allocator-induced cache conflicts via contiguous allocation of page blocks in physical memory, and reduces the activity of the OS page manager, the number of page faults and the rate of TLB misses.
* Unlike many other high performance allocators, Streamflow allows returning memory to the OS when the footprint of the application shrinks.
* Streamflow is the first user-level memory allocator to control the layout of page blocks in physical memory, using superpages as the means to achieve contiguous allocation of each page block in physical memory. 

## Design of Streamflow :  

* All sorts of localities and low latency is accomplished via the use of a decoupled local heap architecture, the elimination of object headers, the careful layout of heaps in contiguously allocated physical memory and the exploitation of large pages (superpages).
* It has two components : 
  + Front end : which is a memory allocator which basically has per thread heaps to reduce thread contention. Each thread also maintains **thread local caches**.
  + Back end : which is a locality conscious page manager. What this module does is that it allocates "superpages". A superpage is large chunk of memory which ensures that the page blocks given to threads are allocated contiguously in memory. The page manager allocates pages blocks within superpages to achieve contiguous layout of each page block in physical memory, thus reducing self-interference (within page blocks) and cross-interference (between page blocks) in the cache.

## Front end : 

* Two types of objects : 
  + Small objects -- 2KB (generally half the size of the page)
  + Large objects -- handled differently

* Local heaps: (see figure 1 in [http://people.cs.vt.edu/~scschnei/papers/ismm06.pdf](http://people.cs.vt.edu/~scschnei/papers/ismm06.pdf))
  + each thread has multiple heaps (= number of the size classes) of its own.
  + no synchronisation needed (mostly). Synchronization is necessary only when the local heap does not have enough free memory available to fulfill a request, or during deallocations, when an object is freed by a thread other than the owner of the heap it was allocated from.
  + Heap has page blocks which are **contiguous** virtual memory areas (see the figure 1--  nicely shown). These page blocks form a doubly LL.
  + Size classes differ by 4 bytes. Prevents internal fragmentation.
  + When a page block becomes full, move it to the back of the list. And when an object is freed, bring its page block to the head. This improves temporal locality.

## Design considerations for page blocks : 

* each page block in Streamflow is large enough to accommodate 1024 objects, however minimum/maximum page block size limitations also apply.
* Min page block size = 16KB
* Max page block size = 256KB
* Each page block has a **header** which is used for bookkeeping:
  + Pointers for maintaing DLL
  + Other pointers like pointer to list of free memory iside the page block (freed and unallocated), pointer to "remotely-freed" list
  + owner thread id
  + other book-keeping info such as the number of free blocks
  + see fig 1.b

 
## Headerless objects

Object headers (to probably store number of bytes in the object -- to be used during free) introduce fragmentation, pollute caches, and eventually penalize codes with many small object allocations. Therefore, locality-conscious allocators such as PHKmalloc and Vam eliminate object headers entirely for small objects and use tables of free lists to manage released space in segregated heaps.  
Streamflow eliminates headers from small objects using the BIBOP technique. We introduce a global table with one byte for each virtual memory page in the system. Accesses to the table can simply be indexed by the page starting address. A single bit of each table cell characterizes objects allocated in the specific page as small or large. If the object is small, the remaining 7 bits are used to encode the disposition—in pages—of the header of the parent page block. This encoding is sufficient for realistic page block sizes (up to 512 KB, considering a page size of 4 KB). As soon as the header of the parent page block is available, the memory manager has all the necessary information to proceed with the deallocation. In a 32- bit address space 1 MB is enough for the BIBOP table (768 KB in Linux, since 25% of the virtual address space is reserved for kernel memory). In 64-bit address spaces, multilevel trees or tries can be used instead, to encode information only for the segments of the address space that are actually used by the application. 

## Object allocation : 
* it's simple. Get the block from corresponding size class.
* If no space, look in the thread-local cache to get the page block.
* If cache is also full, go to page manager.

## Object deallocation :
* Get the correct page block from the object pointer.
* If the page owned by freeing thread, put the block in the "free" list (using no synchronisation) or else in the "remotely-freed" list (using CAS).


## Thread Termination : 
* The page block owned by the terminating thread can not be returned to the OS (or else seg fault might occur) since some threads might still be holding references to some of the blocks inside those page blocks (due to producer consumer). Thus, somehow ensure that those page blocks are adopted by other threads.
* One policy of adoption can be -- The first thread to add the block to the remotely-free list can adopt it (by setting the id in the page block header to its own id).

## Page block caching : 
* Each thread maintains a cache.
* When the allocator needs a new page block, it first checks a thread-local cache, then the global caches, and if no cached page blocks of the correct size are found, it passes a request on to the page manager. The local caches are synchronization-free LIFO lists, and the global cache is a lock-free LIFO list. The caching layer is the last level at which Streamflow applies lock-free, non-blocking synchronization.
* Orphaned page blocks go to global lists from where they are adopted. 
* Completely free page blocks on thread termination go to global lists.
* Completely free page blocks from thread local caches go to global lists on overpopulation of local caches.
* In implementations --
  + number of page blocks in local cache = 1
  + number of page blocks (other than orphans) in global cache = 0

## Large object management : 
* Size > 2MB
* directly go to OS
* BIBOP table is updated to indicate that the corresponding virtual pages accommodate a large object.
* Object has header to indicate its size.

## Page Manager : 
 
