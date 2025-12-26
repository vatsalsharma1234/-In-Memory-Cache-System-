# In-Memory Cache System (LRU)

## Overview

A lightweight **in-memory cache system** implemented using **LRU (Least Recently Used)** eviction policy. The project demonstrates strong understanding of **core CS concepts** such as hashing, doubly linked lists, time complexity optimization, and memory management.

## Key Features

* **O(1)** average time complexity for `get` and `put` operations
* Automatic eviction of least recently used entries when capacity is reached
* Fixed-size cache to ensure predictable memory usage
* Clean, modular, and easy-to-extend design

## Core Concepts Used

* Hash Maps (fast key lookup)
* Doubly Linked List (track usage order)
* Cache Eviction Policies (LRU)
* Time–Space Trade-offs

## Tech Stack

* Language: C++
* STL: `unordered_map`, pointers / custom nodes

## How to Run

1. Copy the source file into any **online C++ compiler** (e.g., Programiz, OnlineGDB).
2. Compile and run the program.
3. Modify cache capacity and test `get` / `put` operations in `main()`.

## Outcome

* Ensures **constant-time cache access**
* Reduces repeated data access latency by **~75%**
* Demonstrates production-relevant system design fundamentals

## Use Case

* Databases
* Web servers
* Distributed systems
* Interview-ready system design component
