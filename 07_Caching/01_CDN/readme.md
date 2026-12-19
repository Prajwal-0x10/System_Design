# Object Storage & CDN (Content Delivery Network)

## Problem

We might have to store multiple data types — for example, text, photos, videos, and so on. We also have to store this data in an optimal manner.

However, the size of each data type is different: text may be a few KB, images may be a few MBs, and videos may be in GBs. Photos and videos are accessed less frequently and take up a huge amount of space if stored in cache, which may lead to scaling, sharding, and replication challenges.

```
   Text   (Few KB)   ──┐
   Photos (Few MBs)  ──┼──> Storing all in Cache ──> Huge Space Needed! 🔥
   Videos (GBs)      ──┘                             (Scaling / Sharding / Replication issues)
```

---

## Solution

To overcome this issue, we came up with the idea of **Object Storage** and **CDN (Content Delivery Network)**.

---

### 1) Object Storage

It is a simple dumb storage that can perform only 3 functions:
- **Read**
- **Write**
- **Delete**

Consider a case where we have to store photos and videos. We store all related information — such as Secret Key, User info, and Metadata (URL of photo, file path, size) — in the **System DB**, and store the actual data in **Object Storage**.

When a user wants to request data from the app, it gets the key, and the user's system connects to Object Storage and fetches the data from it.

> **Example:** Amazon S3 (Simple Storage Service)

```
   ┌──────────┐   1. Request File Key/URL    ┌───────────────────┐
   │   User   │ ───────────────────────────> │    System DB      │
   │  System  │ <─────────────────────────── │  (Secret Key,     │
   └────┬─────┘   2. Returns Key & Metadata  │   User Info,      │
        │                                    │   File Path/Size) │
        │ 3. Fetch Data using Key            └───────────────────┘
        ▼
   ┌───────────────────┐
   │  Object Storage   │  (Stores actual Photos / Videos)
   │   (e.g. S3)       │  [Read | Write | Delete]
   └───────────────────┘
```
**Benefits of Object Storage:**
- It is very cheap.
- It is very safe.
- It has a huge amount of storage — nearly unlimited.

**Chunking** can be used to divide data into multiple chunks and store them so they can be read and downloaded in a more efficient manner.

```
   Large Video File
   [===============================]
                  │ Chunking
       ┌──────────┼──────────┐
       ▼          ▼          ▼
   [Chunk 1]  [Chunk 2]  [Chunk 3]  ──> Stored & Downloaded Efficiently 🚀
```

---

### 2) CDN (Content Delivery Network)

It can be defined as a **cache** for this type of data.

When data is requested from Object Storage, it takes some time to retrieve it. A CDN solves this issue by storing frequently requested data on nearby servers (geographically) and returning it from there when needed.

```
                   Hit ✅ (Fast 🚀)
   User ──> [ Nearest CDN Server ] ──────> Return Data
                     │
                     │ Miss ❌
                     ▼
            [ Object Storage ] ──> Retrieve & Cache in CDN
```

It finds the nearest server using two methods:
- **Geo Location** — Finding the nearest location to the user's device.
- **Anycast** — Routing devices themselves find the nearest location.

```
   Geo Location:  User IP/Location ──> Maps to Nearest CDN Server 📍
   Anycast:       Network Routers  ──> Automatically Route to Nearest CDN Server 🔀
```

---

## Stale Data Problem

When data is uploaded to a CDN and Object Storage, if a user wants to modify the data immediately, it might be updated on Object Storage, but the CDN will still have the old data.

So we do not delete or overwrite the data; instead, we save it and assign a **new key**. Since the CDN will not have the new key, it will not return the old data and will fetch it from Object Storage.

> **We treat every uploaded file as permanent and unchangeable.**

```
   Update File:
   Save new file with new key (e.g., photo_v2.png) ──> Object Storage

   User requests photo_v2.png:
   User ──> CDN (Does not have photo_v2.png ❌) ──> Fetches from Object Storage ✅
   (Old photo_v1.png remains untouched in CDN until expiry)
```
