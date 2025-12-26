# -In-Memory-Cache-System-
This project implements an in-memory cache using a HashMap for constant-time key lookup and a doubly linked list to track access order, enabling an LRU (Least Recently Used) eviction policy. On each get or put, the accessed entry is moved to the front, and when capacity is exceeded, the least recently used entry is evicted in O (1) time.
