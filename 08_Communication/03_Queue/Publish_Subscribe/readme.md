# Publish-Subscribe Model

- In queues, we have only one sender and one receiver, which is a slow process. To overcome this, the **Publish-Subscribe** model arose.
- In this model, we have a **Publisher**, a **Subscriber**, and a **Topic** in between.
- The **Publisher** publishes the message to the topic.
- The **Subscriber** subscribes to the topic.
- The **Topic** delivers the message to the subscriber.
- There can be multiple subscribers to a topic, and all will get data at once.

```
                                ┌──> [ Subscriber 1 ]
   [ Publisher ] ──> [ Topic ] ─┼──> [ Subscriber 2 ]
                                └──> [ Subscriber 3 ]
```

---

## Problems

- It is not scalable because adding a new subscriber service creates a new queue.
- A new subscriber will not have any context of past data published by the publisher.
- Every subscriber will fetch, make its own copy, and process it.

```
   [ Publisher ] ──> [ Queue 1 ] ──> [ Subscriber 1 ]
                 ──> [ Queue 2 ] ──> [ Subscriber 2 ]
                 ──> [ Queue 3 ] ──> [ New Subscriber ❌ No past data! ]
```

---

## Solution — Kafka

The solution to the given problems is **Kafka**.

- It is a queue based on **event-driven architecture**.
- It maintains a **single queue**, and all the subscribers get data from the queue.
- It is scalable because adding a new subscriber service does not create a new queue; instead, it creates a new **offset**.
- Every subscriber (with multiple workers) maintains its own **offset**, and an offset is nothing but a pointer to the last processed message.

```
   Single Queue: [ Msg 0 ] [ Msg 1 ] [ Msg 2 ] [ Msg 3 ] [ Msg 4 ]
                                          ▲                   ▲
                             Subscriber B (Offset 2)     Subscriber A (Offset 4)
```

---

## Problems in Kafka & Solutions

### 1) Multiple Workers & Uneven Load / Duplicate Processing
If there are too many workers, there are chances of workers processing the same task twice. If we assign a specific offset to workers to work with, there will be chances of one worker finishing tasks earlier while another is still struggling to keep up.

**Solution:**
- Kafka maintains **partitions** of tasks — e.g., `t1, t2, t3` in one partition and `t4, t5, t6` in another — and assigns each partition to a separate worker.
- The number of workers should always be **less than or equal to** the number of partitions (`Workers ≤ Partitions`).

```
   Partition 1: [ t1 ] [ t2 ] [ t3 ]  ──> Worker 1
   Partition 2: [ t4 ] [ t5 ] [ t6 ]  ──> Worker 2

   Rule: Number of Workers ≤ Number of Partitions ✅
```

---

### 2) Delivery At Most Once on Failure
When one of the workers fails on a task and takes up a new task, this technique is called **delivery at most once**.

**Solution:**
- To ensure it works reliably, we first **complete the task** and then **move to the next offset**. This guarantees **delivery at least once**, and we can use an **idempotency key** to keep processing to **only once**.

```
   Delivery At Most Once (Problem):
   Read Offset 2 ──> Move to Offset 3 ──> Task 2 Fails ❌ (Lost!)

   Delivery At Least Once + Idempotency (Solution):
   Read Offset 2 ──> Complete Task 2 ✅ ──> Move to Offset 3
   (+ Idempotency Key ensures Task 2 is processed only once 🎯)
```

---

## Comparison: Queue vs Publish-Subscribe vs Kafka

| Queue | Publish-Subscribe | Kafka |
|---|---|---|
| Single task at once | Stream of data at once | Upgraded version of Publish-Subscribe model |
| Single worker | Multiple workers | Multiple workers |
