# URL Shortener – High Level Design Walkthrough

---

# 🟢 STEP 1 — Start Simple (High-Level Design)

We begin with the simplest possible system.

```mermaid
flowchart LR
    Client --> Server
    Server --> Database
```

Server responsibilities:

- Generates short code  
- Stores mapping  
- Looks up short code  
- Returns 302 redirect  

This satisfies functional requirements.

We intentionally ignore:

- Scale  
- Latency  
- Uniqueness complexity  
- Availability  

Because the goal is:

> First, make it work.

Now we evolve.

---

# 🔵 Deep Dive 1 — Ensuring Unique Short Codes

We initially black-boxed:

```
createShortCode()
```

Now we must define it.

## What do we need?

- Uniqueness  
- Short length  
- Fast generation  

---

## Option 1 — Random Number + Base62

Generate random number → encode → store.

### Problem?

Collision probability.

Even with 62⁶ space (~56B combinations),  
at 1B URLs, birthday paradox says collisions are inevitable.

So we must:

- Check DB before insert  
- Retry on collision  

This adds:

- Extra read per write  
- More latency  
- More DB pressure  

Acceptable?  
Maybe.

Optimal?  
Not really.

---

## Option 2 — Hash of Long URL

```
hash(long_url) → base62 → slice
```

### Problem?

Same collision math as random.  
Hash behaves like random output.

Still need collision check.

Also:

- Deterministic mapping  
- Hard to support multiple short URLs per long URL unless salted  

Again:  
Works.  
But not ideal.

---

## Option 3 — Counter (Sequential ID)

Now we ask:

> Why introduce randomness at all?

Instead:

```
counter++
short_code = base62(counter)
```

Now:

- Guaranteed uniqueness  
- No DB collision check  
- Fast  
- Predictable growth  

This satisfies:

- Uniqueness  
- Efficiency  
- Compactness  

---

### But… What breaks?

If we horizontally scale write servers,  
each server cannot maintain its own counter.

So the counter must move out.

We evolve:

```mermaid
flowchart LR
    WriteService --> RedisCounter
    RedisCounter --> WriteService
    WriteService --> Database
```

### Why Redis?

- Atomic INCR  
- Single-threaded  
- Extremely fast  
- Simple  

### Why not DB auto-increment?

Because:

- DB becomes bottleneck  
- Harder to scale write layer  
- We want write logic decoupled from DB scaling  

Now uniqueness is solved cleanly.

---

# 🔵 Deep Dive 2 — Low Latency Redirects

Current redirect path:

```mermaid
flowchart LR
    Client --> Server
    Server --> Database
    Database --> Server
    Server --> Client
```

Even with indexing:

- DB access is disk I/O  
- SSD ~0.1ms  
- Under load, becomes bottleneck  

Now consider scale:

- 100M DAU  
- ~500M redirects/day  
- Peak ≈ 600k RPS  

Even with indexing,  
DB becomes read bottleneck.

---

## First Improvement — Add Index

We make `short_code` primary key.

Lookup becomes O(log n) via B-tree.

This eliminates full table scan.

But we still hit disk.

---

## Next Improvement — Add Redis Cache

We introduce:

```mermaid
flowchart LR
    Client --> ReadService
    ReadService --> RedisCache
    RedisCache -- Miss --> Database
    Database --> RedisCache
    RedisCache --> ReadService
```

### Read flow:

1. Check Redis  
2. If hit → return  
3. If miss → DB → populate Redis  

### Why Redis?

Because memory is:

- ~1000x faster than SSD  
- Handles millions of ops/sec  

### Why not keep everything in Redis?

Because:

- 1B URLs × 500 bytes ≈ 500GB  
- Redis is in-memory  
- Expensive  
- Risky for durability  

So Redis is cache.  
DB is source of truth.

Now latency improves dramatically.

---

# 🔵 Deep Dive 3 — Global Latency (CDN)

Even if backend is 5ms,  
cross-continent latency dominates.

India → US RTT ≈ 200ms.

Our SLA is <100ms.

So what’s breaking now?

- Not compute  
- Not disk  
- Not cache  

Physics.

Network distance.

---

## Add CDN

New flow:

```mermaid
flowchart LR
    User --> CDN
    CDN --> Origin
    Origin --> CDN
    CDN --> User
```

Popular links get cached at edge.

Redirect handled close to user.

Now latency drops.

---

## Why NOT deploy multiple origin servers globally?

Because:

- Multi-region DB replication complexity  
- Write consistency issues  
- Conflict resolution  
- Operational overhead  

CDN is simpler:

- Stateless  
- Cache-based  
- Offloads traffic  

---

## Tradeoff Deep Thinking

What do we lose?

- Edge cache invalidation complexity  
- Expired URLs may persist briefly  
- Less visibility unless using 302  
- Higher cost  

We are trading:

Control + Simplicity  
for  
Latency + Global Performance  

This is a business decision.

---

# 🔵 Deep Dive 4 — Scaling Write and Read Separately

Traffic grows.

Reads ≫ Writes.

If single service handles both,  
we scale everything equally.

That’s wasteful.

So we split:

```mermaid
flowchart LR
    LoadBalancer --> ReadService
    LoadBalancer --> WriteService
```

### Why?

- Read heavy  
- Write light  
- Independent scaling  
- Clear responsibility boundaries  

### Why not keep monolith?

Because:

- Different scaling characteristics  
- Easier to reason about  
- Cleaner fault isolation  

---

# 🔵 Deep Dive 5 — Scaling the Counter

Problem:

Multiple write instances.  
Single Redis counter.

Redis becomes bottleneck if write traffic grows.

Even though writes are low,  
we plan ahead.

---

## Solution — Counter Batching

Write server asks:

“Give me next 1000 IDs”

Redis increments by 1000 once.  
Server uses locally.

Why?

- Reduce network calls  
- Reduce contention  
- Improve throughput  

Classic distributed optimization:
Reduce coordination frequency.

---

# 🔵 Deep Dive 6 — Availability

We choose:

Availability > Strong Consistency

Why?

If short URL takes 2 seconds to propagate,  
world doesn’t break.

But if service goes down?  
Business dies.

So we add:

- DB replication  
- Redis Sentinel  
- Auto-scaling  
- Snapshots  

We accept eventual consistency.

We reject strong consistency.

Because redirect systems are tolerant.

---

# 🟢 Final Architecture

Now system evolved organically.

Each layer added because something broke.

```mermaid
flowchart TB
    User --> CDN
    CDN --> LoadBalancer

    LoadBalancer --> ReadService
    LoadBalancer --> WriteService

    ReadService --> RedisCache
    ReadService --> DBReplica

    WriteService --> RedisCounter
    WriteService --> PrimaryDB

    PrimaryDB --> DBReplica
```

Every component exists for a reason.

Nothing added randomly.
