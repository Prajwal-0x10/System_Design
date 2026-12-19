# APIs & HTTP Communication

## How Can Two Software Applications / Apps Talk to Each Other?

**APIs** are used to help two software applications communicate.

---

## What Is an API?

**API** stands for **Application Programming Interface**, which is a set of protocols followed by software applications / apps to exchange data and talk to each other.

> **Example:** During a live cricket match, we see a live feed of scores updated in real time using an API, where the frontend continuously requests scores from the backend server.

**HTTP** is the medium that helps APIs communicate.

```
   ┌──────────────┐       HTTP Request       ┌────────────────┐
   │   Frontend   │ ───────────────────────> │    Backend     │
   │   (Client)   │ <─────────────────────── │    (Server)    │
   └──────────────┘       HTTP Response      └────────────────┘
                          (via API)
```

---

## What Is HTTP?

**HTTP** stands for **HyperText Transfer Protocol** (nowadays we use **HTTPS** — *HyperText Transfer Protocol Secure*), which is a set of protocols followed by software applications / apps to exchange data and talk to each other.

---

## Basic Terminologies

| Term | Description |
|---|---|
| **Client** | App that requests data |
| **Server** | App that serves the data to the client |
| **Request** | A request sent to the server from the client |
| **Response** | Data served by the server to the client |

---

## HTTP Request

When a client makes a request to a server, it sends an **HTTP Request** to the server. The client has to make sure that the HTTP request is in the proper format and follows the rules; otherwise, the request will be discarded.

```
   ┌──────────────────────────────────────────┐
   │              HTTP REQUEST                │
   ├──────────────┬───────────────────────────┤
   │ Method       │ GET / POST / PUT / ...    │
   │ Endpoint     │ /images                   │
   │ Headers      │ Authorization, Metadata   │
   │ Body         │ Payload (POST / PUT)      │
   └──────────────┴───────────────────────────┘
```

### Parameters in a Request

#### 1) Methods
Defines what action the client wants to perform. There are a few pre-built methods that can be used:

| Method | Description |
|---|---|
| **GET** | Used to read data from the server |
| **POST** | Create new data on the server |
| **PUT** | Replace existing data as a whole on the server |
| **PATCH** | Update part of specific data |
| **DELETE** | Delete data from the server |

#### 2) Endpoints
The place where the action has to be performed — usually the path to a resource.
> **Example:** `google.com/images`

**REST APIs** are the best examples:
- **REST** stands for **Representational State Transfer**. It is a tidy way of creating APIs that follows a set of rules; when satisfied, it is called a **REST API**.
- **Rules:** The API endpoint should be named as a noun representing what it contains, and a parent-child relationship is needed.
  > **Example:** `google.com/images` clearly tells us what the endpoint contains.

#### 3) Headers
Since HTTP requests are **stateless**, they do not have the context of the previous request. Hence, every request should contain information about itself, including **authorization** and **metadata**.

#### 4) Body
The body contains all the data that needs to be sent to the server. This is only included in **POST** and **PUT** requests.

---

## HTTP Response

When the server receives a request, it first validates it and then processes it. The server sends back a response to the client. This response also follows a set of rules.

```
   ┌──────────────────────────────────────────┐
   │              HTTP RESPONSE               │
   ├──────────────┬───────────────────────────┤
   │ Status Code  │ 200 / 301 / 404 / 500     │
   │ Content-Type │ application/json          │
   │ Body         │ Response Data             │
   └──────────────┴───────────────────────────┘
```

### Parameters in a Response

#### 1) Status Code
A 3-digit code used to indicate the status of the response:

| Code | Meaning | Description |
|---|---|---|
| **2xx** | OK | Request was successful |
| **3xx** | Redirection | Request needs to be redirected to another resource |
| **4xx** | Client Error | Request was not successful due to an error in the client's request |
| **5xx** | Server Error | Request was not successful due to an error in the server |

#### 2) Content-Type
Indicates what type of data the server is sending in response to the client's request. Usually, it is in **JSON** format.

#### 3) Body
Contains all the data that the server wants to send back to the client.

---

## Idempotency

**Idempotency** means *"same power"*.

Idempotency is a property that ensures that when an action is performed multiple times, it generates the same result as performing it once.

| Method | Idempotent? | Behavior |
|---|---|---|
| **GET** | ✅ Yes | Reading data gives the same output when performed multiple times |
| **PUT** | ✅ Yes | Updating the whole data gives the same output when performed multiple times |
| **PATCH** | ✅ Yes | Updating part of data generates the same output even when performed multiple times |
| **DELETE** | ✅ Yes | Deleting data results in the same output even if done multiple times |
| **POST** | ❌ No | Creates new data every time this method is called |

> For **POST**, we send an **idempotency key** with the request to mark the uniqueness of the operation — even calling it multiple times with the same idempotency key will result in the same output.

```
   Without Idempotency Key:
   POST /pay  ──> Creates Payment #1
   POST /pay  ──> Creates Payment #2 (Duplicate! ❌)

   With Idempotency Key (key=abc123):
   POST /pay (key=abc123) ──> Creates Payment #1 ✅
   POST /pay (key=abc123) ──> Returns Payment #1 (No duplicate! ✅)
```

---

## Pagination

Pagination is a functionality the server provides for a user to retrieve data in chunks or pages. Without it, loading a page with tons of images (e.g., Google Images) causes a **thundering herd problem** — multiple responses are sent to the client at once, choking the client.

```
   Without Pagination:
   Client ──> Fetch Images ──> Server sends 10,000 images at once ──> Client Choked! 🔥

   With Pagination:
   Client ──> Fetch Page (10 images) ──> Server sends 10 images ✅
```

To solve this problem, we only send the responses that are needed using the methods below:

### 1) LIMIT-OFFSET

- **Limit** tells us how many records to send.
- **Offset** tells us what the last checkpoint was.

> **Example:** Google Images — if we have already seen images ranked from 1 to 100 and at max we can load 10 images at once, then for the next request we use `Limit = 10` and `Offset = 100`.

```
   Records: [1 ... 100] [101 ... 110] [111 ... 120]
                         ▲
                         └── Offset = 100, Limit = 10
```

> ❌ **Problem:** It considers updates in data as well, which can sometimes cause overlapping of the loaded data.

---

### 2) LIMIT-AFTER

To overcome the problem caused by `LIMIT-OFFSET`, we use **LIMIT-AFTER**. It is similar to `LIMIT-OFFSET`, but instead it provides an **after checkpoint index**.

> **Example:** Google Images — if we have already seen images ranked from 1 to 100 and at max we can load 10 images at once, then for the next request we use `Limit = 10` and `After = 100`.

```
   Records: [... ID: 100] ──> [ID: 101 ... ID: 110]
                     ▲
                     └── After = 100, Limit = 10 (No overlap! ✅)
```
