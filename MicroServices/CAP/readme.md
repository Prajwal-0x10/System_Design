# CAP Theorem

**CAP** stands for:

- **C — Consistency:** How consistent and reliable the data is across all the nodes.
- **A — Availability:** How available the system is when requested.
- **P — Partition Tolerance:** How fail-safe a system is.

This theorem suggests that out of these properties in a system, we can only achieve **2 properties at a time**.

- In a **Monolithic Architecture**, Partition Tolerance is traded off, and we can achieve **Availability** and **Consistency**.
- In a **Distributed System**, we only have a choice between **Consistency** and **Availability**, while **Partition Tolerance** is always achieved.

```
                  [ Consistency (C) ]
                        /     \
                       /       \
       Monolithic (AC)/         \ Distributed (CP)
                     /           \
                    /             \
   [ Availability (A) ] ─────── [ Partition Tolerance (P) ]
                     Distributed (AP)
```

> Anything that can go wrong will go wrong in a system.  
> The network communication channel is the most unreliable part of systems.

---

## Example

Consider two servers of the same instance (`S1` and `S2`) in a distributed system. When a user sends a request to `S1`, and there is a sync between `S1` and `S2`, if somehow the channel is broken, we are left with the following cases:

```
   User ──Write──> [ S1 ] ──── X (Broken Channel) ──── [ S2 ] <──Query── User
```

1. While querying `S2`, if relevant data is provided after some time → **Consistency** is achieved.
2. If data is not provided → **Availability** is achieved.
3. **Partition Tolerance** is achieved by default in a distributed system.

---

## PACELC

**PACELC** stands for:

- **P** — Partition Tolerance
- **A** — Availability
- **C** — Consistency
- **E** — Else
- **L** — Latency
- **C** — Consistency

If Partition Tolerance fails (a partition occurs), we choose between **Availability** and **Consistency**.  
It ensures that when Partition Tolerance is achieved (healthy state), we have to choose between **Latency** and **Consistency**.

```
   If Partition Occurs (P):          Else (Healthy Network):
   Choose [ Availability (A) ]       Choose [ Latency (L) ]
     OR   [ Consistency  (C) ]         OR   [ Consistency (C) ]
```

### Example

| Use Case | Fail (Partition) | Healthy |
|---|---|---|
| **Like Count** | Availability | Less Latency |
| **Payment** | Consistency | Consistency |

---

## Types of Consistency

### 1) Strong Consistency
- It ensures the user gets an acknowledgment (`ACK`) only when all copies of the data are successfully reflected in the distributed system.

```
   User ──Write──> Node 1 ──> Sync Node 2 ✅ ──> Sync Node 3 ✅ ──> ACK to User
```

### 2) Eventual Consistency
- It first sends the user an acknowledgment (`ACK`) and takes some time to update all copies of the data in the system.
- Sometimes updates may be out of sync.

```
   User ──Write──> Node 1 ──> ACK to User ✅
                     │
                     └──(later, may be out of sync)──> Node 2, Node 3
```

### 3) Causal Consistency
- Same as Eventual Consistency, except updates are **never out of sync**.

```
   User ──Write (1, then 2)──> Node 1 ──> ACK to User ✅
                                 │
                                 └──(later, always in order: 1 → 2)──> Node 2, Node 3
```
