# Caching

## Problem

When multiple users try to read a data item frequently, it might choke the database with a huge amount of requests since reading from a database is a slow process.

> **Example:** During a cricket match, users constantly check for scores.

```
   User 1 ──┐
   User 2 ──┼──> Huge Read Requests ──> [ Database ] 🐢 (Choked!)
   User N ──┘
```

---

## Solution

To overcome this problem, we use **Caching**.

Caching is the process of storing frequently used data in temporary storage so as to access it faster. **RAM** is used to store cache because it is faster than disk.

| | |
|---|---|
| ✅ **Advantage** | Faster reads and writes than a database |
| ❌ **Disadvantage** | Memory to store cache is expensive |

---

## Process

When a user tries to fetch some data, the system first checks the cache. If the data is present in the cache, it returns it; otherwise, it sends a query to the database to retrieve the data.

```
                   ┌──────────────┐   Hit ✅
              ┌──> │    Cache     │ ─────────> Return Data 🚀
              │    │    (RAM)     │
   User ──────┤    └──────┬───────┘
              │           │ Miss ❌
              │           ▼
              │    ┌──────────────┐
              └─── │   Database   │ ──> Retrieve & Return 🐢
                   └──────────────┘
```

---

## Parameters

### 1) Time To Live (TTL)

TTL is the time duration for which the data is stored in the cache. Once the TTL expires, the data is removed from the cache.

> **What if a user tries to read data that is not present in the cache, and how do we update the data in the cache?**
> We retrieve the data from the database and send it to the user, while also updating the data in the cache after removing a data item using the following techniques:

- **LRU (Least Recently Used)** — Using this technique, we first find which data was least recently used and remove it to make space for new incoming items.
- **LFU (Least Frequently Used)** — Using this technique, we first find which data is least frequently used in numbers and remove it to make space for new incoming items.

```
Cache Full [ A | B | C ]  ──> New Item D arrives:

  LRU: Remove item unused for the longest time ──> [ B | C | D ]
  LFU: Remove item with lowest access count    ──> [ A | C | D ]
```

### 2) Hit
When requested data is found in the cache, it is called a **Hit**.

### 3) Miss
When requested data is not found in the cache, it is called a **Miss**.

### 4) Hit Ratio
It is counted as the percentage of total hits with respect to the total number of requests.

```
Hit Ratio = (Total Cache Hits / Total Number of Requests) × 100%
```

---

## Read / Write Techniques

### 1) Cache-Aside

- **Reading:** When a request is made to fetch data, the system first checks with the cache. If it is a hit, it returns the data immediately; else, it retrieves the data from the database and updates it into the cache using LRU or LFU.
- **Writing:** When a request is made to update data, the system first updates the data in the database and then removes the data from the cache. When the data is requested again, the system checks with the cache, finds the data missing, retrieves it from the database, and updates it into the cache.

```
Read:   App ──1. Check──> Cache  ──(Miss)──> 2. Fetch ──> DB
                            ▲                               │
                            └─────── 3. Populate ───────────┘

Write:  App ──1. Update──> DB
         └─── 2. Invalidate (Delete) ──> Cache
```

### 2) Read-Through

It is a reading technique where, when data is requested and not found in the cache, the cache retrieves the data from the database on behalf of the user.

> However, it causes an issue when the cache server is down, which increases waiting time for the user.

```
   App ──> Cache ──(Miss)──> Cache fetches from DB ──> Returns to App
```

### 3) Write-Through

In this technique, when writing data, it updates both the cache and the database, and then confirms to the user that the operation is completed.

```
   App ──> Cache ──> Database ──> Confirm to User ✅
```

### 4) Write-Back

In this technique, only the cache is updated first, and the database is updated later.

```
   App ──> Cache (Updated ✅) ──> Confirm to User
              │
              └──(later)──> Database
```

> **Why should we always use the Cache-Aside technique to read from and write into a DB?**
> Because when we receive multiple requests for updating the same data, modifying the cache directly might lead to inconsistency due to delays in requests arriving — some prior packets will arrive after the latest packet and update the cache with outdated data.

---

## Problems

### 1) Thundering Herd
When data with an expired TTL is accessed by multiple users at the same time, all requests retrieve data from the DB simultaneously, causing an overload.

```
   User 1 ──┐
   User 2 ──┼──> Cache (TTL Expired ❌) ──> All hit DB at once! 🔥
   User N ──┘
```

### 2) Cache Penetration
When multiple requests are sent for data that is not present in the cache, all requests go directly to the database, causing an overload (also used in DoS attacks).

```
   Attacker / Users ──> Request non-existent key ──> Cache (Miss) ──> DB Overloaded 🔥
```

### 3) Hot Keys
When there are multiple cache servers and users try to access data from a single server, it might lead to overloading that server.

> **Solution:** This can be solved by replicating and load balancing across multiple cache servers.

```
   Problem:                           Solution:
   Users ──> [ Cache 1 🔥 ]           Users ──> Load Balancer ──> [ Cache 1 Replica ]
             [ Cache 2    ]                                   ──> [ Cache 1 Replica ]
             [ Cache 3    ]                                   ──> [ Cache 1 Replica ]
```

---

## Types of Cache Servers

| Feature | Redis | Memcache |
|---|---|---|
| **Data Types** | Strings, Hashes, Lists, Sets, Sorted Sets, Bitmaps, HyperLogLogs, etc. | Only text |
| **Disk Persistence** | Can save on disk | Does not support saving on disk |
| **Replication** | Built-in support for replication | Does not support replication |
| **Threading** | Can work on a single thread | Needs multiple processing threads to run |
| **Speed** | heavily optimized across complex operations | Optimized for speed |
