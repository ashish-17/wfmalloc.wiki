#Analysis of malloc()
##What is expected of a memory allocator?

**Minimizing Space:** The allocator should not waste space: It should obtain as little memory from the system as possible, and should maintain memory in ways that minimize fragmentation.

**Minimizing Time:** The malloc(), free() and realloc routines should be as fast as possible in the average case.

**Maximizing Locality:** Allocating chunks of memory that are typically used together near each other. This helps minimize page and cache misses during program execution.

**Maximizing Error Detection:** Allocators should provide some means for detecting corruption due to overwriting memory, multiple frees, and so on.

##Some trade-offs and compromises

1. Accommodating worst-case alignment requirements increases wastage by forcing the allocator to skip over bytes in order to align chunks.

2. Most provisions for dynamic tunability (such as setting a debug mode) can seriously impact time efficiency by adding levels of indirection and increasing numbers of branches.

##Algorithms

###Boundary Tags

Chunks of memory carry around with them size information fields both before and after the chunk. This allows for two important capabilities:

1. Two bordering unused chunks can be coalesced into one larger chunk. This minimizes the number of unusable small chunks.

2. All chunks can be traversed starting from any known chunk in either a forward or backward direction.

![](http://g.oswego.edu/dl/html/malloc1.gif)

###Binning

Available chunks are maintained in bins, grouped by size. There are a surprisingly large number (128) of fixed-width bins, approximately logarithmically spaced in size. Bins for sizes less than 512 bytes each hold only exactly one size (spaced 8 bytes apart, simplifying enforcement of 8-byte alignment). Searches for available chunks are processed in smallest-first, best-fit order. As, best-fit schemes (of various kinds and approximations) tend to produce the least fragmentation on real loads compared to other general approaches such as first-fit. More recent versions of malloc also sort chunks by size within bins, with ties broken by an oldest-first rule

![](http://g.oswego.edu/dl/html/malloc2.gif)

>Thus, the general categorization of this algorithm is best-first with coalescing: Freed chunks are coalesced with neighboring ones, and held in bins that are searched in size order.

##Other important factors

###Locality preservation

Chunks allocated at about the same time by a program tend to have similar reference patterns and coexistent lifetimes. Maintaining locality minimizes page faults and cache misses, which can have a dramatic effect on performance on modern processors. If locality were the only goal, an allocator might always allocate each successive chunk as close to the previous one as possible. However, this nearest-fit (often approximated by next-fit) strategy can lead to very bad fragmentation. In the current version of malloc, a version of next-fit is used only in a restricted context that maintains locality in those cases where it conflicts the least with other goals: If a chunk of the exact desired size is not available, the most recently split-off space is used (and resplit) if it is big enough; otherwise best-fit is used. This restricted use eliminates cases where a perfectly usable existing chunk fails to be allocated; thus eliminating at least this form of fragmentation. And, because this form of next-fit is faster than best-fit bin-search, it speeds up the average malloc.

###Memory Mapping

In addition to extending general-purpose allocation regions via sbrk, most versions of Unix support system calls such as mmap that allocate a separate non-contiguous region of memory for use by a program. This provides a second option within malloc for satisfying a memory request. Requesting and returning a mmaped chunk can further reduce downstream fragmentation, since a released memory map does not create a ``hole'' that would need to be managed. However, because of built-in limitations and overheads associated with mmap, it is only worth doing this in very restricted situations. For example, in all current systems, mapped regions must be page-aligned. Also, invoking mmap and mfree is much slower than carving out an existing chunk of memory. For these reasons, the current version of malloc relies on mmap only if 

1. The request is greater than a (dynamically adjustable) threshold size (currently by default 1MB) and 

2. The space requested is not already available in the existing arena so would have to be obtained via sbrk.

###Caching

In the most straightforward version of the basic algorithm, each freed chunk is immediately coalesced with neighbors to form the largest possible unused chunk. Similarly, chunks are created (by splitting larger chunks) only when explicitly requested.

Operations to split and to coalesce chunks take time. This time overhead can sometimes be avoided by using either of both of two caching strategies:

**Deferred Coalescing**

Rather than coalescing freed chunks, leave them at their current sizes in hopes that another request for the same size will come along soon. This saves a coalesce, a later split, and the time it would take to find a non-exactly-matching chunk to split.

**Preallocation**

Rather than splitting out new chunks one-by one, pre-split many at once. This is normally faster than doing it one-at-a-time.

**Resources:**

1. <http://g.oswego.edu/dl/html/malloc.html>