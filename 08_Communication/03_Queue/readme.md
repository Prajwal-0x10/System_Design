# Message Queues

## Problem Statement

When a client and server work at different paces, the question arises as to how the processing of requests will happen. Each request takes some time to process and should receive a response.

> **Example:** Consider a user who wants to upload a video, which has 4 steps:
> 1. Uploading (`1 min`)
> 2. Processing (`2 min`)
> 3. Check Copyright (`20 min`)
> 4. Notification (`2 min`)
>
> Now, if the video is uploaded and processed, but the copyright check takes 20 minutes to finish, this will block the user from moving to the next steps, and the user has to wait 20 minutes for this step to finish before moving on.

```
   Without Queue (Blocking):
   User ──> Upload (1m) ──> Process (2m) ──> Copyright Check (20m ⏳) ──> Notify (2m)
            ▲
            └── User is blocked waiting for 20+ minutes! ❌
```

---

## Solution

To solve this problem, we introduce **Queues** between the client and the server so the client can send requests at its own pace and the server can process requests at its own pace. It helps the client and server communicate **asynchronously** so each can work at its own pace.

It also helps the client move on to another task immediately after submitting a request to the queue without worrying about server processing. It is especially useful for long-running operations.

> **Example:** We put the upload request into the queue and send a response to the client immediately. All tasks are completed asynchronously — the video is placed in the copyright queue, and the user is notified of the status once the copyright check is done.

```
   With Queue (Asynchronous):
   User ──> Submit Request ──> [ Upload Queue ] ──> Workers Process (1m + 2m)
     │                                                    │
     └── Immediate Response ✅ (User moves on!)           ▼
                                               [ Copyright Queue ] ──> Check (20m) ──> Notify User 🔔
```

---

## Advantages

### 1) Decoupling
- It makes sure that the client and the server are independent of each other. The client can submit a request and move on to another task. Similarly, the server can process requests at its own pace.
- Even when the server is down, the client can submit requests to the queue, and the server can process them once it is back up.

> **Example:** If a user wants to upload multiple videos, they send multiple requests, and the server takes inputs from the queue and processes them at its own pace.

```
   Client ──> [ Req 1 | Req 2 | Req 3 ] ──> Server (Down ❌ → Up ✅ → Processes at own pace)
```

---

### 2) Speed
- The client can submit a request immediately and move on to another task.

> **Example:** The server immediately confirms to the user that the immediate tasks (uploading, processing, and notification) have been handled, while in the background it processes the tasks that take time.

---

### 3) Delivery Is Guaranteed

Queues guarantee the processing of a request in every case using the techniques below:

> **Example:** They ensure an upload request is processed according to the following rules:

#### a) At Max Once
The message is delivered and can be processed at most once or not at all.

> **Example:** When working with queues, there may be multiple worker processes working together to handle a video upload request. When the request is in the queue, `W1` takes the request to process it. If it succeeds, the request is completed — but if it fails, the client will have no clue whether the process completed.

```
   Queue [Msg] ──> W1 picks up ──> Success ✅ (Done)
                               ──> Fails ❌   (Lost! No retry)
```

| | |
|---|---|
| ✅ **Advantage** | Avoids duplicate processing |
| ❌ **Disadvantage** | Not reliable; no guarantee of processing |

---

#### b) At Least Once
- The message is delivered and processed **at least once**.
- **Acknowledgment-based** processing.

> **Example:** When `W1` takes the upload request, if it succeeds, `W1` acknowledges it and the request is removed from the queue. If it fails, `W2` takes the upload request and processes it.

```
   Queue [Msg] ──> W1 picks up ──> Fails ❌ (No ACK → stays in queue)
               ──> W2 picks up ──> Success ✅ ──> ACK ──> Removed from queue
```

| | |
|---|---|
| ✅ **Advantage** | Guaranteed processing |
| ❌ **Disadvantage** | Duplicate processing |

---

#### c) Exactly Once
- Makes sure a request is processed **exactly once**.
- Achieved using an **idempotency key**.

> **Example:** It uses an idempotency key for each upload request and checks that key to see if the request has already been processed.

```
   Queue [Msg (key=xyz)] ──> Check DB/Cache: Already processed?
                               ├── No  ──> Process & Mark key=xyz ✅
                               └── Yes ──> Skip (No duplicate! ✅)
```

---

### 4) Queue Publish/Subscribe (Pub/Sub) Model
- In a standard queue, one message goes to **one consumer**.
- In the **Publish/Subscribe** model, the queue makes sure that every subscribed server gets a request to process using **publish**.
- With **subscribe**, a copy of the message is received by every server and can be processed independently.

```
   Standard Queue:
   Producer ──> [ Msg ] ──> Consumer 1 (only 1 consumer gets it)

   Publish / Subscribe:
                        ┌──> Server 1 (receives copy)
   Publisher ──> Topic ─┼──> Server 2 (receives copy)
                        └──> Server 3 (receives copy)
```

---

## Disadvantages

### 1) Poison Message
- A type of request a user deliberately sends to crash the server.

> **Example:** A user deliberately uploads a video that is corrupted and can crash the server. In this case, every worker that picks up this request will crash.

> **Solution:** **Retry and Dead Letter Queue (DLQ)** ensure that any request is retried `n` times and moved to a **Dead Letter Queue** if it still cannot be processed.

```
   Queue [Corrupted Msg] ──> W1 crashes 💥 (Retry 1)
                         ──> W2 crashes 💥 (Retry 2)
                         ──> W3 crashes 💥 (Retry N)
                         ──> Moved to [ Dead Letter Queue (DLQ) ] ☠️
```

---

### 2) Ordering and Partitions / Lanes
- Requests from one client may change order and produce the wrong output when processed.

> **Example:** When a user wants to upload a video and later wants to delete the same video, the delete request may arrive before the upload is processed. Hence, **partitions (lanes)** are used to maintain the order of processing for requests from the same user.

```
   Without Partitions:
   User: [1. Upload] [2. Delete] ──> W1 gets Upload (slow)
                                 ──> W2 gets Delete (runs first! ❌)

   With Partitions (by User ID):
   User A: [1. Upload] ─┐
           [2. Delete] ─┴──> Partition 1 ──> Processed in exact order ✅
```
