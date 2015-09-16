##What is expected of a memory allocator?

**Minimizing Space:** The allocator should not waste space: It should obtain as little memory from the system as possible, and should maintain memory in ways that minimize fragmentation.

**Minimizing Time:** The malloc(), free() and realloc routines should be as fast as possible in the average case.

**Maximizing Locality:** Allocating chunks of memory that are typically used together near each other. This helps minimize page and cache misses during program execution.

**Maximizing Error Detection:** Allocators should provide some means for detecting corruption due to overwriting memory, multiple frees, and so on.

###Some trade-offs and compromises

1. Accommodating worst-case alignment requirements increases wastage by forcing the allocator to skip over bytes in order to align chunks.

2. Most provisions for dynamic tunability (such as setting a debug mode) can seriously impact time efficiency by adding levels of indirection and increasing numbers of branches.
