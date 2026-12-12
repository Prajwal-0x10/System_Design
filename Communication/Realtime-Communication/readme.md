# Real-Time Communication

Before starting, we should know about the types of connection protocols.

We can divide connection types into 2 parts:

---

## Connection Protocols

### 1) TCP (Transmission Control Protocol)

A type of connection where a connection is established before sending any data over it.

The client sets up a connection with the server using a **3-way handshake**:
1. Client sends a connection request first, called **SYN**.
2. Server responds to the client with **SYN** and **ACK** to start a connection.
3. Client sends an **ACK** response to the server, and the connection is established.

```
   Client                       Server
     │  ─────── 1. SYN ─────────> │
     │  <──── 2. SYN + ACK ────── │
     │  ─────── 3. ACK ─────────> │
     │                            │
     │  ═══ Connection Open ════  │
```

- **Slow**
- **Reliable**
- **Example:** Messaging Application

---

### 2) UDP (User Datagram Protocol)

In this type of connection, the client sends data to the server without caring if the data is received by the server or not.

```
   Client                       Server
     │  ────── Data Packet ─────> │
     │  ────── Data Packet ─────> │  (No handshake, no ACK)
     │  ────── Data Packet ──X    │  (Lost packet ignored)
```

- **Fast**
- **Not Reliable**
- **Example:** Video Conferencing Application, Live Streaming, Gaming Application

---

## Problem Statement

When the server tries to connect to the client and wants to send a request to the user, it will not be able to do so because HTTP is **stateless** — and even if it tries to connect, this violates the principles of HTTP.

```
   Server ──── X (Cannot initiate request!) ────> Client
```

To solve this problem, we came up with **Polling** and other real-time communication techniques:

---

## Real-Time Communication Techniques

### 1) Polling

#### a) Short-Term Polling

In this functionality, the client continuously pings the server for any response. If the server has a response, it returns the response data; otherwise, it returns nothing.

> **Example:** Consider sending a message to a friend where your message first goes to the server and then from the server to the destination. However, the server does not have the context of the destination client; hence, the destination client keeps pinging the server for any response for it.

```
   Client                         Server
     │  ── Any message? ────────> │
     │  <─ No ─────────────────── │
     │  ── Any message? ────────> │
     │  <─ No ─────────────────── │
     │  ── Any message? ────────> │
     │  <─ Yes! Here is data ──── │
```

| | |
|---|---|
| ✅ **Advantage** | Simple |
| ❌ **Disadvantage** | Not efficient, because most of the time the client is just pinging the server for no reason |

---

#### b) Long-Term Polling

To solve the disadvantage of short-term polling, we came up with **long-term polling**.

Here, we add a delay to the polling response from the server. When a request is received by the server from the client, it will not return immediately; rather, it will make the request wait and then send the response.

```
   Client                         Server
     │  ── Any message? ────────> │
     │                            │ ⏳ (Waits until data arrives)
     │  <─ Here is data! ──────── │
     │  ── Any message? ────────> │ (Immediately opens next wait)
```

| | |
|---|---|
| ✅ **Advantage** | Less load on the server |
| ❌ **Disadvantage** | Delay in response; high memory consumption due to multiple requests waiting |

---

### 2) WebSocket

To overcome the disadvantages caused by polling, we came up with the idea of **WebSocket**.

In this functionality, we start the connection and maintain it until the time is over. It is a **two-way (bi-directional)** connection.

```
   Client                         Server
     │  ──── Handshake ─────────> │
     │  <─── Connected ────────── │
     │                            │
     │  <═══ Two-Way Stream ════> │  (Persistent connection)
```

| | |
|---|---|
| ✅ **Advantage** | No delay |
| ❌ **Disadvantages** | • Implementing a shared cache, since each client is connected to a different server and each server needs the context of the client it needs to respond to<br>• High memory usage for maintaining tons of connections simultaneously<br>• **Thundering Herd Issue:** When one server with tons of established connections fails, all clients get disconnected and try to reconnect simultaneously, causing an overload on the server |

---

### 3) Server-Sent Events (SSE)

In this, when requested by the client, the server does not end the response until the client wants it to.

> **Example:** While watching a live cricket match, the user doesn't need to send a request each time — the server sends the live score automatically each time.

```
   Client                         Server
     │  ── Subscribe (1 Request)─>│
     │  <─ Score Update 1 ─────── │
     │  <─ Score Update 2 ─────── │  (One-way open stream)
     │  <─ Score Update 3 ─────── │
```

---

### 4) Webhooks

Often called a **Reverse API**, which means the server sends a response to the client indicating that a task has been completed.

> **Example:** Consider a **Payment Gateway**, which is a 3rd-party API. If a user wants to buy something and has to make a payment, they go to the payment gateway and pay the amount. Then, the payment gateway tells the app that the payment has been completed successfully by sending a response to the URL provided.

It follows **"Reply Fast, Work Later"** — in the above context, tell the user that the payment is completed and later deliver the product in the background.

```
   User ──1. Pay──> Payment Gateway
                          │
                          │ 2. Callback to App URL (Webhook)
                          ▼
   User <──3. Reply Fast── App Server ──4. Work Later (Deliver Product)──> Background
```
