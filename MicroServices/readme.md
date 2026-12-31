# System Architectures & Microservices

## Types of System Architectures

### 1) Monolithic Architecture

In this type of system design, the whole application is built as a single unit, and each functionality of the architecture shares the same resources. In this type of architecture, we have a single codebase, a single pipeline, and a single deployment.

```
   ┌──────────────────────────────────────────┐
   │           Monolithic Application         │
   │  [ Auth ]  [ Posts ]  [ Likes ]  [ Pay ] │
   ├──────────────────────────────────────────┤
   │  Single Codebase │ Single Pipeline │ DB  │
   └──────────────────────────────────────────┘
   (If 1 component fails 💥 → Whole app fails!)
```

| | |
|---|---|
| ✅ **Advantages** | • **Easy to Maintain**<br>• **Easy to Deploy** |
| ❌ **Disadvantages** | • **Hard Release Management:** When a team finishes integrating a feature into the main branch, they have to wait for the other team to finish their feature integration as well in order to release together.<br>• **Single Tech Stack:** Only one tech stack can be used to build the system.<br>• **Single Point of Failure:** If a single component of the application fails, then the whole application will fail. |

---

### 2) Microservices Architecture

In this architecture, we break down our monolith into small independent services based on functionality. Each service has its own hardware so as to minimize resource sharing.

```
   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
   │ Auth Service │   │ Post Service │   │ Like Service │
   │  (Tech A)    │   │  (Tech B)    │   │  (Tech C)    │
   │  Own HW/DB   │   │  Own HW/DB   │   │  Own HW/DB   │
   └──────────────┘   └──────────────┘   └──────────────┘
   (Each scales & deploys independently ✅)
```

| | |
|---|---|
| ✅ **Advantages** | • **High Fault Tolerance:** If one service fails, the whole application will not fail.<br>• **Independent Scaling:** Every service can be scaled independently based on its load.<br>• **Technology Diversity:** Different services can be built using different tech stacks.<br>• **Independent Deployment:** Every service can be deployed independently based on its load. |
| ❌ **Disadvantages** | • **High Latency:** Network calls are introduced to communicate between services, which in turn increases latency. |

> **Important Rule:** Always remember to split a monolithic architecture based on **functionality**, not on the **processes** followed.
>
> **Example:** An application has **Like** and **Post** features, each following the usual process of taking input from the user and updating the counter in the DB. So we do not split services based on process; instead, the split is based on the functionality of Like and Post, where each functionality follows the same process.

```
   ❌ Wrong Split (By Process):        ✅ Right Split (By Functionality):
   [Input Service] → [DB Update Svc]   [Like Service]      [Post Service]
                                       (Input + DB)        (Input + DB)
```

---

## Service Discovery & Service Registry

**Problem:** When one service wants to communicate with another, how will it know the location of the other service and how to communicate with it, since it is a distributed system and will have multiple instances of the same service running?

**Solution:** To solve this problem, we use a **Service Registry**.

- A **Service Registry** works like an **address book** where all service instances register themselves. When one service wants to communicate with another, it queries the Service Registry to get the location of the service.
- It provides a **load balancing** mechanism to distribute the load across all instances of the same service.
- It also helps with **health checks**, which remove unhealthy services from the registry.

```
                     ┌────────────────────────┐
                     │   Service Registry     │  (Address Book + Health Check)
                     │  PostSvc: [IP1, IP2]   │
                     └───────────▲────────────┘
                        1. Query │    ▲ Register & Heartbeat
                                 │    │
   ┌──────────────┐   2. Call  ┌─┴────┴─────────┐
   │ Like Service │ ─────────> │ Post Service   │ (IP1 / IP2 - Load Balanced)
   └──────────────┘            └────────────────┘
```

---

## API Gateway & Proxies

**Problem:** In the above system design, we are directly calling the Service Registry to get the location of the service and then calling the service.

**Solution:** Instead of this, we can use an **API Gateway**, which acts as a **single entry point** for all client requests and forwards the requests to the appropriate service.

```
                               ┌──> [ Auth Service ]
   Client ──> [ API Gateway ] ─┼──> [ Post Service ]
              (Single Entry /  └──> [ Like Service ]
                  Nginx)
```

### Also Known as a Proxy

A **Proxy** is nothing but a service that takes in requests from a client and forwards them to the appropriate service.

- **Reverse Proxy** — A proxy that sits **in front of a server**.
- **Forward Proxy** — A proxy that stands **in front of a client**.

> **Nginx** is used to implement an API Gateway.

```
   Forward Proxy (in front of Client):
   [ Client ] ──> [ Forward Proxy ] ──> Internet ──> [ Server ]

   Reverse Proxy (in front of Server):
   [ Client ] ──> Internet ──> [ Reverse Proxy ] ──> [ Server 1 / Server 2 ]
```
