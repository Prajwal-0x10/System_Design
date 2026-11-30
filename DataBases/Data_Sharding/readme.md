# Sharding

Sharding is a powerful technique for handling large datasets by splitting data across multiple data servers.

---

## When Is It Used?

When a system's data has grown so much that it no longer fits on a single server and needs to be split for storage and performance.

> **Example:** A social media application can initially work on 1 server when the user base is small. As the user base grows, the data stored in the database also grows — and it must be split across multiple servers to maintain availability and performance.

```
       Small Scale                     Large Scale
   ┌───────────────┐              ┌──────┐ ┌──────┐ ┌──────┐
   │               │              │  DB  │ │  DB  │ │  DB  │
   │  All Data     │  ──────>     │  #1  │ │  #2  │ │  #3  │
   │  (1 Server)   │              │      │ │      │ │      │
   └───────────────┘              └──────┘ └──────┘ └──────┘
```

---

## Types of Sharding

### 1) Vertical Sharding

The process of splitting data based on the **type** of data, resulting in a separate server for each data type.

```
   ┌───────────────────────────────────┐
   │          All Data (1 Server)      │
   │  [Users] [Posts/Media] [Relations]│
   └────────────────┬──────────────────┘
                    │  Vertical Split
       ┌────────────┼─────────────┐
       ▼            ▼             ▼
  ┌─────────┐  ┌──────────┐  ┌──────────────┐
  │  Users  │  │  Posts & │  │ Relationships│
  │  Server │  │  Media   │  │   Server     │
  └─────────┘  └──────────┘  └──────────────┘
```

> Always focus on vertical sharding first until it is no longer possible, then move to horizontal sharding — which adds more complexity to the system.

**Problem:** As data grows, a specific data type may grow more than expected, flooding a single server.
> Example: Media data can grow too large to fit on a single server.

---

### 2) Horizontal Sharding

To overcome the problem caused by vertical sharding, horizontal sharding splits data of a **specific type** into multiple chunks and stores them across multiple servers.

```
   ┌──────────────────────┐
   │   Media Server       │   ──> too large!
   └──────────────────────┘

                    │  Horizontal Split
       ┌────────────┼─────────────┐
       ▼            ▼             ▼
  ┌─────────┐  ┌─────────┐  ┌─────────┐
  │ Media 1 │  │ Media 2 │  │ Media 3 │
  │(Shard 1)│  │(Shard 2)│  │(Shard 3)│
  └─────────┘  └─────────┘  └─────────┘
```

**Challenge:** We need to decide the criteria for splitting data — also known as a **shard key**.

> **Example:** In a social media application, if we choose user ID as the shard key, all data related to that user ID will be stored on the same server.

#### Criteria to Select a Shard Key

| Criteria | Description |
|---|---|
| **Evenly Distributed** | A shard key should be chosen such that data is evenly distributed across all servers |
| **Immutable** | A shard key should never change over time |

---

## Data Routing Techniques

### 1) Range Based

Data is split based on a range of values.

```
   Users 1–250    ──> Shard 1
   Users 251–500  ──> Shard 2
   Users 501–750  ──> Shard 3
   Users 751–1000 ──> Shard 4
```

> **Problem:** New users always go to the last shard — data becomes unevenly distributed over time. ❌

---

### 2) Hash Based

A hash function is used to distribute data across multiple servers.

```
   User ID ──> hash(UserID) % N ──> Shard #
   
   hash(101) % 3 = 0 ──> Shard 1
   hash(202) % 3 = 1 ──> Shard 2
   hash(303) % 3 = 2 ──> Shard 3
```

> **Problem:** If the number of servers changes, data has to be moved across servers — breaking the purpose of the shard key. ❌

---

### 3) Consistent Hashing

To overcome the problems of both range-based and hash-based sharding, **Consistent Hashing** was introduced.

Servers are evenly distributed across a **hash ring**. Each piece of data is stored on the server that appears next in the **clockwise direction** on the ring.

```
              0°
              │
        S3 ───┼─── S1
              │
             S2
            180°

Data D1 → goes clockwise → lands on nearest server ✅
```

- **New data added** → stored on the nearest server clockwise on the ring.
- **Server added** → only some data moves to the new server. ✅
- **Server removed** → its data moves to the next nearest server. ✅

---

## Remaining Problems

Even with consistent hashing, some problems persist:

| Problem | Description |
|---|---|
| **Hotspot / Celebrity Problem** | If one user's data grows significantly larger than others, that shard becomes overloaded |
| **Data Searching** | To find specific data, the entire database may need to be searched |

---

## Recommended Process

```
Step 1 → Vertical Sharding   (until ceiling is reached)
Step 2 → Horizontal Sharding (until ceiling is reached)
Step 3 → Use Consistent Hashing for routing
Step 4 → Accept: celebrity problem & data searching remain challenges
```
