# HLD Notes: Day 5: CDN, Caching, Proxies, Service Discovery and Load Balancing

**Note on screenshots:** I received whiteboard pages 98, 101, 102, 103 and 109, plus several pages without numbers. Some pages are missing: around 99–100 (probably cache invalidation, TTL and cache coherence), 104–108 (between Redis and Proxy) and 110–111 (the end of load balancing). I filled those topics with standard content and marked them **(Check against lecture)**.

---

## What this lesson covers

1. CDN (Content Delivery Network)
2. Static data, and why we cache it
3. Cache vs Database
4. Cache hit, cache miss and cache eviction
5. Cache eviction policies (LRU, LFU, FIFO, LIFO, MRU, MFU, RR)
6. Where to put the cache (client, app server, DB side, global cache)
7. Write strategies: write-through, write-back, write-around
8. Cache concepts summary: invalidation, coherence, TTL, global cache
9. Redis vs Memcached
10. Proxy: forward proxy and reverse proxy
11. Service routing, service discovery and service registration
12. Load balancing strategies

---

## 1. CDN (Content Delivery Network)

**In simple words:**
Imagine a popular bakery in Mumbai. Customers in Delhi, Chennai and Kolkata all want its bread, and sending every order from Mumbai would be slow. So the bakery opens small branch shops in every city, and each branch keeps copies of the most popular items. A customer goes to the nearest branch and gets the bread quickly.

A **CDN** works the same way for websites. It is a network of servers spread across the world. Each server keeps copies of your static content (images, videos, CSS, JavaScript files). A user gets the content from the server closest to them, not from your main server far away.

```
                    +---------------------+
                    |   Origin Server     |
                    |  (your main server, |
                    |   e.g. in the US)   |
                    +----------+----------+
                               |
            copies content to edge servers
         +---------------------+---------------------+
         |                     |                     |
  +------v-------+      +------v-------+      +------v-------+
  |  PoP Mumbai  |      |  PoP London  |      |  PoP Tokyo   |
  | (edge server)|      | (edge server)|      | (edge server)|
  +------^-------+      +------^-------+      +------^-------+
         |                     |                     |
    User in India         User in UK           User in Japan
   (short distance =    (short distance =     (short distance =
    low latency)          low latency)          low latency)
```

**Key points from the lecture:**

- **Geographical distribution:** CDN servers sit in many locations around the world, so the data travels a short distance to reach each user. A shorter distance means lower **latency** (the delay between asking for something and getting it).
- **A CDN is a cache, and it uses disk heavily:** A CDN is a cache because it keeps copies of your content close to users. It is a distributed cache spread across many locations. A cache does not have to live only in RAM, though. It can use RAM, disk (SSD), or both. CDN edge servers keep the hottest, most-requested files in RAM. Everything else, like large videos and images, goes on SSDs, because RAM is too small and too expensive for that much data. That is why the instructor ticked "Disk". The CDN still counts as a cache, but much of its storage is on disk, not only RAM.
- **Points of Presence (PoP):** A PoP is one CDN location, a data center in a city that holds edge servers. "Edge" means close to the user, at the edge of the network.
- **Popular CDN providers:** Akamai, Amazon CloudFront, Google Cloud CDN.

**(Extra) Push CDN vs Pull CDN:**

| Type | How it works | Good for |
|---|---|---|
| Pull CDN | On the first request, the CDN fetches the file from your origin server and keeps a copy. Later requests are served from the CDN. | Websites with a lot of content and normal traffic. Simple to set up. |
| Push CDN | You upload files to the CDN yourself, before anyone asks for them. | Content that changes rarely, or a big launch where you expect a huge spike (for example, a new movie trailer). |

**(Extra) What should and should not go on a CDN:**
- Good: images, videos, CSS, JS, fonts and downloadable files. These are the same for every user.
- Not good: personalized data (your bank balance, your cart), because it is different for each user and changes often.

**Interview tip:** Whenever a design serves media (YouTube, Instagram, Netflix), mention a CDN early. Say: "Static assets and video chunks will be served from a CDN, so users get low latency and our origin servers are protected from most of the read traffic."

---

## 2. Static data, and why we cache it

**In simple words:**
**Static data** is data that changes rarely. If many people read the same thing again and again and it almost never changes, there is no point fetching it from the database every time. We keep a ready copy close by. A restaurant does the same with its printed menu: it does not write a new menu for every customer.

**Examples from the lecture:**

| App | Static data | Why it is a good cache candidate |
|---|---|---|
| YouTube | Trending page: title, thumbnail, tags, duration of videos | Millions of users see the same trending list, and it changes only a few times a day. |
| Amazon | Product page: description, name, price, image, category | Product details are read millions of times but are edited rarely. |
| Zerodha | Last week report, last month report (analytics); watchlists (favourite stocks) | Old reports never change once they are made, and a watchlist changes only when the user edits it. |
| Swiggy / Zomato | Restaurant menu | Menus are viewed constantly but updated rarely. |

**Key rule:** *Static data = data that is going to change rarely.* This is the best data to cache.

**(Extra)** Not all cached data has to be fully static. Data that changes a little but is read very often, like a like-count or a live score, can also be cached with a short expiry time. In that case the app accepts that the number may be a few seconds old.

---

## 3. Cache vs Database

**In simple words:**
A **cache** is like the small notepad on your desk where you write down phone numbers you use often. It is fast to look at, but it has little space, and if you throw it away the numbers are gone. A **database** is like a big filing cabinet: slower to search, but it holds everything and keeps it safely.

```
   +-------------------------+        +---------------------------+
   |         CACHE           |        |         DATABASE          |
   |   (usually in RAM)      |        |   (stored on Disk)        |
   |   Fast, low latency     |        |   Slower, higher latency  |
   |   Expensive, small      |        |   Cheaper, large disks    |
   |   Volatile / temporary  |        |   Persistent, reliable    |
   +-------------------------+        +---------------------------+
```

| Point | Cache | Database |
|---|---|---|
| Where data lives | RAM (main memory) | Disk (SSD/HDD) |
| Speed | Faster | Slower |
| Latency | Low latency | High latency |
| Cost | Costly / expensive | Cheaper |
| Size | Limited in space | Large disks |
| Durability | Volatile / temporary storage (lost on restart or crash) | Persistence and reliability (data stays safe) |

- **Note:** The table compares a typical in-memory application cache (like Redis or Memcached) with a database. In general, a cache is any fast, temporary layer that keeps copies of data. It can be in RAM (Redis, Memcached), on disk (a CDN's SSDs, your browser's disk cache), or in both. A cache is usually faster than the original source because it is in faster storage, closer to the user, or both.

**Why this matters:** Because the cache is small and expensive, we cannot store everything in it. We must choose **what** to keep (only hot or frequently used data) and **what to remove** when it is full. Section 4 covers how to choose.

**(Extra) Rough numbers to remember:** Reading from RAM takes about 100 nanoseconds. A random read from an SSD takes about 100 microseconds, which is roughly 1000 times slower. A database query over the network often takes a few milliseconds. That gap is why a cache helps so much.

---

## 4. Cache hit, cache miss and cache eviction

**In simple words:**
Say 1000 requests arrive, but many of them ask for the same data. Among those 1000, there may be only 100 different items people want. If we keep those 100 items in the cache, most requests can be answered from it.

```
   1000 requests
        |
        v
   only ~100 unique items requested again and again
        |
        v
   +------------------+
   | CACHE (size 100) |
   |  100             |   <- most recently used on top
   |  ...             |
   |  5               |
   |  4               |
   |  3               |
   |  2               |
   |  1               |   <- least recently used at bottom
   +------------------+
        ^
        |
   New item "101" arrives, but the cache is full.
   Who should leave?  -> Cache Eviction Policy (an algorithm)
```

**Key terms:**

- **Cache hit:** The requested data is found in the cache, so the response is fast. This is what we want.
- **Cache miss:** The data is not in the cache, so we go to the database (slow), return the data and usually store it in the cache for next time.
- **Cache eviction:** The cache is full and a new item must be added, so we remove an old one. "Evict" means "throw out", like a landlord evicting a tenant.
- **Cache eviction policy:** The rule (algorithm) that decides which item to throw out. In the example, item 101 arrives and the cache is full. With **LRU (Least Recently Used)**, item 1, the one not used for the longest time, is removed.

**(Extra) Cache hit ratio:**
```
Hit ratio = cache hits / (cache hits + cache misses)
```
A good cache often has a hit ratio of 80–99%. In an interview you can say: "We will monitor the hit ratio. If it drops, our cache is too small or our eviction policy is wrong."

---

## 5. Cache eviction policies

**In simple words:**
When your fridge is full and you buy new food, you must decide what to take out. Do you remove the item you have not touched in weeks? The one you rarely eat? The oldest one? Each choice is a different eviction policy.

| Policy | Full form | What it removes | When it is useful |
|---|---|---|---|
| **LRU** | Least Recently Used | The item that has not been used for the longest time | The most common default. Recently used data is likely to be used again (for example, recently viewed products). |
| **LFU** | Least Frequently Used | The item used the fewest times | When some items stay popular for a long time (for example, a top song that is played every day). |
| **FIFO** | First In First Out | The oldest item added, like a queue | Simple. Works when older data becomes less useful over time. |
| **LIFO** | Last In First Out | The newest item added, like a stack | Rare. Useful when old items are known to be the important ones. |
| **MRU** | Most Recently Used | The item used most recently | When something just used is unlikely to be needed again soon (for example, a movie you just finished watching). |
| **MFU** | Most Frequently Used | The item used the most times | Rare. Based on the idea that an item used heavily has "had its turn". |
| **RR** | Written as "Round Robin" on the board | Picks items in rotation | See the note below. |

**Note on RR:** The board says "RR → Round Robin". In most caching textbooks, "RR" stands for **Random Replacement**, which removes a random item. It is simple and cheap and works surprisingly well. Either way, it is rarely asked in interviews. Know LRU and LFU well.

**How the cache sits in the system (diagram from the lecture):**

```
   User ---> App Server ---(1) check cache---> Cache (RAM)
                 |                                 |
                 |<---(2a) HIT: return data--------+
                 |
                 |---(2b) MISS: go to DB---------> DB (Disk)
                 |<---------- data -----------------+
                 |
                 +---(3) store the result in the cache for next time
```

**(Extra)** The pattern above is called **cache-aside** (or **lazy loading**): the application itself checks the cache, goes to the DB on a miss, and fills the cache. It is the most common pattern in real systems. Another pattern is **read-through**, where the cache library talks to the DB for you on a miss.

**(Extra) How LRU is built (one line only):** A hash map plus a doubly linked list, so get and put both run in O(1) time. Interviewers sometimes ask this.

**Interview tip:** Say "LRU eviction" by default, and give a reason if you choose something else. For example: "For a music app's top charts, LFU fits better, because popular songs stay popular for weeks."

---

## 6. Where to put the cache

**In simple words:**
A cache can live at many places along the path of a request. The closer it is to the user, the faster it is, but the harder it becomes to keep it up to date.

```
  [Cache]                 [Cache]                      [Cache]
     |                       |                            |
  User / Web Browser ---> App Server ---------------> DB (disk)
                                                  (DB has its own RAM
                                                   cache in front of disk)
```

**Places to cache (from the lecture):**

1. **Client side (web browser):** The browser saves images, CSS and some API responses on the user's own device. This is the fastest option, because no network trip is needed.
2. **App server:** The application keeps data in its own memory (an in-memory or local cache).
3. **Database side:** Databases keep frequently read data in RAM, so they do not have to read from disk every time.

**(Extra)** Other cache layers: the **CDN** (section 1), the DNS cache, and the **load balancer / API gateway** cache.

### The problem with a local cache in each microservice: stale data

The lecture shows three instances of one service (MS1, MS2, MS3) behind a load balancer. Each has its **own local cache** of about 100 items.

```
                          +--------------------------+
   User A (updates) ----> |                          | ---> MS1 [local cache]  --+
                          |      Load Balancer       |                           |
   User B (reads)   ----> |                          | ---> MS2 [local cache]  --+--> DB
                          |                          |                           |
                          +--------------------------+ ---> MS3 [local cache]  --+

   1. User A's update goes to MS2. MS2 updates the DB and its own cache.
   2. User B's read goes to MS3. MS3's cache still holds the OLD value.
   3. User B sees STALE DATA (old, out-of-date data).
```

- **Stale data** means old data that no longer matches the truth in the database. It happens because each instance's cache knows nothing about changes made through other instances.

### The solution: a global (centralized) cache

The ticked option on the board is one **shared cache** that all instances use.

```
   MS1 --+
         |
   MS2 --+-----> [ GLOBAL / CENTRALIZED CACHE ] -----> DB
         |          (e.g. Redis cluster)
   MS3 --+

   All instances read from and write to the SAME cache,
   so an update made through MS2 is visible to MS3 at once.
```

| | Local cache (inside each server) | Global / centralized cache |
|---|---|---|
| Speed | Fastest (no network call) | Slightly slower (one network hop) |
| Consistency | Poor: each server can hold different data | Good: one copy shared by everyone |
| Memory use | The same data is duplicated in every server | Stored once |
| Failure | Lost when that server restarts | The cache is a shared dependency, so it needs replicas |

**Interview tip:** If you have many app servers, say: "I will use a distributed cache like Redis that all instances share. Local caches would give stale data across instances." Use a local cache only for data that almost never changes (for example, config or country lists).

---

## 7. Write strategies: write-through, write-back, write-around

**In simple words:**
Reading is simple. The real question is what to do when data is **written** (created or updated). Should the write go to the cache, the DB, or both, and in what order?

### 7.1 Write-through cache

```
   User --write--> Cache --write (same time, synchronously)--> DB
   User <--ack---- Cache <-------------- ack ------------------ DB
   (the user gets "success" only after BOTH are updated)
```

Every write goes to the cache **and** the database together. The user gets a success reply only after both are done.

- **Advantages:**
  - **Strong data consistency:** The cache and DB always hold the same data.
  - **Reliable:** The data is safely on disk before we say "done".
- **Disadvantages:**
  - **High latency:** Every write must wait for the slow DB.
  - **Performance impact on writes:** Write-heavy systems become slow.

**Analogy:** A shopkeeper who writes every sale in the rough notebook and the official ledger before handing over the receipt. It is safe but slow.

### 7.2 Write-back cache (also called write-behind)

```
   User --write--> Cache
   User <--ack---- Cache        (the user gets "success" immediately)
                     |
                     +---- later, in the background ----> DB
```

The write goes **only to the cache**, and the user gets success right away. The cache sends the data to the DB later, in the background (for example, every few seconds or in batches).

- **Advantages:**
  - **Lower latency:** Users do not wait for the DB.
  - **Better write performance:** Many writes can be combined into one DB write.
- **Disadvantages:**
  - **Consistency:** For some time, the DB holds old data.
  - **Reliability is lost:** If the cache crashes before flushing, those writes are **lost forever**, because RAM is volatile.
  - **Integrity is lost:** The data may end up wrong or incomplete.

**Analogy:** The shopkeeper writes sales in the rough notebook and copies them into the ledger at the end of the day. It is fast, but if the notebook is lost, the day's sales are gone.

**(Extra) Use cases:** Like counts, view counts, analytics events and game scores, where losing a few updates is acceptable. **Never** use it for payments or orders.

### 7.3 Write-around cache

```
   User ----------- write directly -------------> DB
                                                  |
                     Cache  <---- filled only on a later READ (cache miss)
                     (old entries expire by TTL)
```

The write goes **straight to the DB** and skips the cache. The cache is filled only when someone **reads** the data later and gets a cache miss. The board also shows **TTL** next to the cache. Because writes skip the cache, an old cached copy can sit there, so each entry gets a time-to-live, after which it expires and is fetched fresh.

- **(Extra) Advantages:** The cache is not filled with data that is written once and never read (for example, log entries or old chat messages).
- **(Extra) Disadvantages:** The first read after a write is always a cache miss, so it is slower. Stale data can be served until the TTL expires, unless the app deletes the cache key on every write.

### Comparison table

| Strategy | Write goes to | Latency | Consistency | Data-loss risk | Best for |
|---|---|---|---|---|---|
| Write-through | Cache + DB together | High | Strong | Low | Banking, user profiles, where data must be correct |
| Write-back | Cache first, DB later | Low | Weak (eventual) | High (cache crash) | Counters, analytics, write-heavy non-critical data |
| Write-around | DB only | Medium (read after write is slow) | Good if keys expire or are deleted | Low | Data written often but read rarely |

**(Extra) Common real-world pattern:** Cache-aside for reads, and on writes, **update the DB, then delete the cache key**. The next read loads fresh data. Deleting is safer than updating the cache, because two updates at the same time can arrive in the wrong order.

**Interview tip:** Always connect the choice to the requirement. "Payments need strong consistency, so I would use write-through or DB-first plus invalidation. For view counts, write-back is fine, because losing a few counts is acceptable."

---

## 8. Cache concepts summary (the instructor's checklist)

The instructor listed all the caching keywords to know. Main rule at the top: **use a cache when Reads >>> Writes** (reads are much more frequent than writes). If data changes on almost every request, a cache will mostly hold stale data and will not help.

```
Cache
 -> Cache Hit
 -> Cache Miss
 -> Cache Eviction Policy
 -> Cache Invalidation
 -> Cache Coherence
 -> Write Through, Back, Around Cache
 -> Time To Live (TTL)
 -> Global / Centralized Cache
```

Hit, miss, eviction, write strategies and the global cache are covered above. The remaining three are explained below **(Check against lecture: pages 99–100 were not shared)**.

### 8.1 Cache invalidation

**In simple words:** When the data in the DB changes, the old copy in the cache becomes wrong. **Invalidation** means removing or marking that old copy, so nobody reads it again. It is like taking down an old notice from a notice board when the event date changes.

Common ways:
- **Delete on write:** When the DB is updated, delete that key from the cache.
- **TTL-based expiry:** Let the entry expire automatically after some time.
- **Event-based:** The DB or service publishes a "data changed" event, and caches listen and delete their copies (Redis Pub/Sub can do this).

(Extra) There is a famous saying: "There are only two hard things in computer science: cache invalidation and naming things."

### 8.2 Cache coherence

**In simple words:** When there are **many copies** of the same data in different caches (for example, a local cache in each microservice, as in section 6), **coherence** means all those copies agree with each other. The stale-data problem in section 6 is a coherence problem. Common solutions are a single global cache, or telling all caches to invalidate when data changes.

### 8.3 Time To Live (TTL)

**In simple words:** TTL is an expiry timer on each cache entry, like the "best before" date on milk. After the TTL passes, the entry is removed automatically, and the next read loads fresh data from the DB.

- A short TTL (seconds) means fresher data but more DB load.
- A long TTL (hours) means less DB load but data can be stale for longer.
- For example: a stock price might get 1 second, a product description 1 hour, a trending page 5–10 minutes.

### 8.4 (Extra) Cache failure problems interviewers like to ask about

| Problem | What happens | Fix |
|---|---|---|
| **Cache stampede (thundering herd)** | A popular key expires, and thousands of requests hit the DB at the same moment. | Let only one request rebuild the key (a lock), or refresh it early. |
| **Cache penetration** | Requests for keys that do not exist (for example, fake IDs) always miss and always hit the DB. | Cache "not found" results with a short TTL, or use a Bloom filter. |
| **Cache avalanche** | Many keys expire at the same time, or the cache server goes down, and the DB is flooded. | Add random jitter to TTLs, and run cache replicas. |
| **Hot key** | One key (for example, a celebrity's post) gets huge traffic on one cache node. | Copy that key to several nodes, or keep it in a small local cache too. |

---

## 9. Redis vs Memcached

**In simple words:** Both are popular **in-memory caches**, meaning stores that keep data in RAM. Memcached is a simple, fast key-value store. Redis is like a Swiss Army knife: a cache plus many extra features.

| Point | Redis | Memcached |
|---|---|---|
| Overall | **A lot of features** | **Simpler** |
| Can act as a DB | Yes, it can be used as a primary database for some use cases | No, cache only |
| Persistence (saving to disk) | Yes: snapshotting and append-only file | No, all data is lost on restart |
| Pub/Sub (messaging) | Yes | No |
| (Extra) Data types | Strings, lists, sets, sorted sets, hashes, streams and more | Strings only (key → value) |
| (Extra) Replication | Yes (primary-replica) | Not built in |
| (Extra) Threading | Mostly single-threaded for commands | Multi-threaded |
| (Extra) Use it when | You need rich data structures (leaderboards with sorted sets), persistence or pub/sub | You need a plain, very fast key-value cache |

### Redis as a distributed cache

```
            Redis Cluster (many nodes working as one cache)
   +------------------------------------------------+
   |   [Node 1]        [Node 2]        [Node 3]     |
   |   [Node 4]        [Node 5]        [Node 6]     |
   +------------------------------------------------+
         Data is split (sharded) across nodes,
         so the cache can grow beyond one machine's RAM.
```

- A **distributed cache** spreads data across many machines (a **cluster**). One machine's RAM is limited, so more machines give more total memory and more throughput.
- **(Extra)** Redis Cluster splits keys into 16,384 "hash slots" and spreads the slots across the nodes. Many other systems use **consistent hashing**, so adding or removing a node moves only a small part of the data.

### Redis persistence to disk (two ways)

Redis lives in RAM, but it can save data to **disk**, so the data survives a restart.

1. **Snapshotting (RDB):** Every so often (for example, every 5 minutes), Redis saves a full photo of all data to disk.
   - (Extra) Fast to restart from and compact, but writes made after the last snapshot are lost if Redis crashes.
2. **Append-only file (AOF):** Every write command is added to the end of a log file. On restart, Redis replays the log.
   - (Extra) Much less data loss (as little as 1 second), but the file is larger and restart is slower.
   - (Extra) Many teams use both together.

**Interview tip:** The default answer is "Redis", because it covers caching, rate limiting (counters with TTL), leaderboards (sorted sets), sessions and pub/sub. Mention Memcached only if the need is a pure, simple cache.

---

## 10. Proxy: forward proxy and reverse proxy

**Definition from the lecture:** A proxy is an **intermediary component that acts on behalf of another entity**.

**In simple words:** A proxy is a middleman. Think of a travel agent: you do not call the airline yourself, the agent does it for you. The key question is always **whose side the middleman is on**.

### 10.1 Forward proxy (on behalf of the client)

```
   +----------------------+
   |   Client(s)          |
   |  +----------------+  |
   |  | Forward Proxy  |  |   <- sits on the CLIENT side
   |  +-------+--------+  |
   +----------|-----------+
              |
              v
        +-----------+
        |  Server   |     The server sees only the proxy,
        +-----------+     not the real client.
```

- It works **on behalf of the client**. It hides the client's identity (IP address) from the server.
- **(Extra) Uses:**
  - VPNs and privacy tools that hide your real IP.
  - Company or school networks that block some websites (content filtering).
  - Caching common web pages for everyone inside an office.

### 10.2 Reverse proxy (on behalf of the server)

```
        +-----------+
        |  Client   |     The client sees only the proxy,
        +-----+-----+     not the real servers.
              |
              v
   +----------------------+
   |  +----------------+  |
   |  | Reverse Proxy  |  |   <- sits on the SERVER side
   |  +-------+--------+  |
   |          |           |
   |       Server(s)      |
   +----------------------+
```

- It works **on behalf of the server**. It hides the real servers from the client.
- **Examples from the lecture: Load Balancer / API Gateway.** Both are types of reverse proxy.
- **(Extra) What a reverse proxy can do:** load balancing, SSL/TLS termination (it handles HTTPS encryption so the servers do not have to), caching, compression, rate limiting, and protection against attacks such as DDoS.
- **(Extra) Common tools:** Nginx, HAProxy, Envoy, AWS ALB, Cloudflare.

| | Forward proxy | Reverse proxy |
|---|---|---|
| Acts on behalf of | Client | Server |
| Hides | The client from the server | The servers from the client |
| Who sets it up | Client side (user or company network) | Server side (the website owner) |
| Examples | VPN, office web filter | Load balancer, API gateway, Nginx |

**Interview tip:** A one-line way to remember it: "A forward proxy protects the client. A reverse proxy protects the server." In almost every HLD diagram, the load balancer or API gateway in front of your services is a reverse proxy.

---

## 11. Service routing, service discovery and service registration

**In simple words:** In a microservices system, service instances start and stop all the time: servers crash, new ones are added when traffic grows. Their IP addresses keep changing. The load balancer needs a **live phone book** that says which instances exist right now and where they are. That phone book is the **service directory** (also called the **service registry**).

```
  +------------------------------------------------------------------+
  |                                                                  |
  |                        +--> [OMS 1]  X (died, removed)           |
  |   +-----------+        +--> [OMS 2]     Order Management         |
User->|    LB /   |--------+--> [OMS 3]  ^  Service (new instance    |
  |   |  Reverse  |                       |  registers itself)       |
  |   |  Proxy    |        +--> [DS 1]  X                            |
  |   +-----------+--------+--> [DS 2]      Delivery Service         |
  |        |               +--> [DS 3]                               |
  |        | looks up                                                |
  |        v                                                         |
  |   +-------------------------+                                    |
  |   |    SERVICE DIRECTORY    |                                    |
  |   |  OMS 1  | IP, Port      |                                    |
  |   |  OMS 2  | IP, Port      |                                    |
  |   |  DS 1   | IP, Port      |                                    |
  |   |  DS 2   | IP, Port      |                                    |
  |   |  DS 3   | IP, Port      |                                    |
  |   |  OMS 3  | IP, Port  <-- new entry added                      |
  |   +-------------------------+                                    |
  +------------------------------------------------------------------+
```

**The three terms:**

1. **Service registration:** When a new instance starts (like OMS 3 in the diagram), it **registers** itself by adding its IP and port to the service directory. When an instance dies, it is removed.
2. **Service discovery:** When a request needs the Order Management Service, the LB (or another service) **looks up** the directory to find which instances are alive and where they are.
3. **Service routing:** Using that list, the LB **sends** the request to one healthy instance.

**(Extra) How does the directory know an instance has died?** Through **health checks and heartbeats**. Each instance sends a small "I am alive" message every few seconds, or the registry pings it. If no heartbeat arrives for some time, the instance is removed from the list, so no traffic goes to a dead server.

**(Extra) Two styles of discovery:**

| Style | How it works | Example |
|---|---|---|
| Server-side discovery | The client calls the LB, and the LB checks the registry and routes the request. | AWS ALB, Kubernetes Services |
| Client-side discovery | The client service asks the registry itself and picks an instance. | Netflix Eureka with Ribbon |

**(Extra) Common tools:** Consul, Netflix Eureka, Apache ZooKeeper, etcd, and Kubernetes (which has built-in service discovery through DNS).

**Interview tip:** When you draw many microservices, add one line: "Instances register with a service registry such as Consul or Kubernetes DNS, and the LB uses health checks so traffic only goes to healthy instances." This shows you have thought about failures.

---

## 12. Load balancing strategies

**In simple words:** A **load balancer (LB)** spreads incoming requests across many servers, so no single server is overloaded. A supermarket manager does the same when sending customers to different billing counters. **How** the manager picks a counter is the strategy.

```
                       +--> [OMS 1]   gets X% of traffic
                       |
   Requests --> ( LB ) +--> [OMS 2]   gets Y% of traffic
                       |
                       +--> [OMS 3]   gets Z% of traffic
```

| Strategy | How it chooses a server | Good for | Weakness |
|---|---|---|---|
| **Round Robin** | One by one in rotation: 1, 2, 3, 1, 2, 3 | Servers of equal power and requests of similar size | Ignores how busy each server actually is |
| **Least Connection** (based on load) | Sends to the server with the fewest active connections right now | Requests that take very different amounts of time (for example, video uploads mixed with small API calls) | The LB must track connection counts |
| **Weighted Round Robin** (based on resource usage / capacity) | Rotation, but stronger servers get more turns (for example, a server with weight 3 gets 3 requests for every 1 that a weight-1 server gets) | Servers of different sizes (some with 8 CPUs, some with 32) | Weights must be set and updated by someone |
| **Weighted Least Connection** | Least connection, but adjusted for each server's capacity | Mixed server sizes and mixed request sizes | More complex |
| **Geographical** | Sends the user to the nearest data center or region | Global apps, to reduce latency (India users go to the Mumbai region) | One region can get overloaded at its peak time |
| **IP Hash** | hash(client IP) % number of servers, so the same user always goes to the same server | **Sticky sessions**, when a server keeps session data in memory | Uneven load if many users share an IP; when servers are added or removed, many users get moved (consistent hashing reduces this) |

**(Extra) More strategies you may hear about:** Least Response Time (pick the fastest-responding server) and Random.

**(Extra) L4 vs L7 load balancers:**

| | L4 (Transport layer) | L7 (Application layer) |
|---|---|---|
| Looks at | Only IP address and port | The full HTTP request: URL, headers, cookies |
| Speed | Faster | Slightly slower |
| Can route `/orders` to the Order service and `/payments` to the Payment service? | No | Yes |
| Examples | AWS NLB | AWS ALB, Nginx, Envoy |

**(Extra) The load balancer itself must not be a single point of failure.** Run LBs in pairs (active-passive or active-active), and use DNS or a floating IP to switch if one fails.

**(Extra) Remaining load balancing content (Check against lecture: pages 110–111 were not shared):** It may cover health checks, sticky sessions or L4/L7, which are covered above.

**Interview tip:** Round robin is the default answer. Switch to least connections when request durations vary a lot, and mention IP hash only when you need stickiness. Say that you prefer **stateless** servers, with sessions stored in Redis, so any server can handle any request and sticky sessions are not needed.

---

## Quick Revision Cheat Sheet

```
CDN        = distributed cache: servers spread worldwide (PoPs) holding static content.
             Stored on RAM (hot files) + DISK/SSD (bulk). Low latency via geographical distribution.
             Akamai, CloudFront, Google Cloud CDN.
             (Extra) Pull CDN = fetch on first request; Push CDN = upload in advance.

Static     = data that changes rarely -> best to cache.
             YouTube trending, Amazon product page, Zerodha reports/watchlists, Swiggy menu.

Cache vs DB: Cache (typical in-memory) = RAM, fast, low latency, costly, small, volatile.
             DB = Disk, slower, cheap, large, persistent, reliable.
             A cache can be RAM, disk or both (Redis = RAM, CDN/browser = disk too).

Use cache when READS >>> WRITES.
Hit = found in cache. Miss = go to DB. Eviction = remove an item when full.
Eviction policies: LRU (default), LFU, FIFO, LIFO, MRU, MFU, RR.

Where to cache: browser, app server, DB side (+ CDN, LB).
Local cache per microservice -> STALE DATA -> fix: GLOBAL/CENTRALIZED cache (Redis).

Write-through: cache + DB together -> strong consistency, reliable | slow writes.
Write-back   : cache now, DB later -> fast writes | may lose data, weak consistency.
Write-around : DB only, cache filled on read (+TTL) -> no write pollution | first read misses.

Invalidation = remove old copies on change. Coherence = all copies agree.
TTL = expiry timer on each entry.
(Extra) Stampede, penetration, avalanche, hot key.

Redis = many features (DB, persistence, Pub/Sub, data types, cluster).
        Persistence: Snapshot (RDB) + Append-only (AOF).
Memcached = simple, multi-threaded, strings only, no persistence.

Proxy = middleman acting on behalf of another.
  Forward proxy -> on behalf of CLIENT (VPN, office filter).
  Reverse proxy -> on behalf of SERVER (LB, API Gateway, Nginx).

Service registration = instance adds its IP:Port to the service directory.
Service discovery    = look up live instances. Routing = send to one of them.
Heartbeats/health checks remove dead instances. (Consul, Eureka, ZooKeeper, K8s)

LB strategies: Round Robin, Least Connection (load), Weighted RR (capacity),
               Weighted Least Connection, Geographical, IP Hash (sticky).
(Extra) L4 = IP/port, L7 = HTTP-aware routing. Keep the LB redundant.
```

---

## Likely Interview Questions

1. **What is a CDN and when would you use one?**
   Hint: A geographically distributed cache of edge servers (PoPs) that serve static content near users, using RAM for hot files and SSDs for the rest. Use it for images, videos, JS and CSS in apps like YouTube or Instagram. Mention pull vs push.

2. **What is the difference between a cache and a database?**
   Hint: A typical cache is in RAM, small, expensive and temporary; a DB is on disk, large, cheap and durable. A cache can also use disk (CDN, browser cache). The DB is the source of truth.

3. **When should you NOT use a cache?**
   Hint: When writes are as frequent as reads, when data must always be 100% fresh (for example, an account balance during a payment), or when every request is unique, so the hit ratio would be low.

4. **Explain LRU. How would you implement it?**
   Hint: Evict the item not used for the longest time. Use a hash map plus a doubly linked list for O(1) get and put.

5. **LRU vs LFU: which one, and when?**
   Hint: LRU for recency-based access (recently viewed items). LFU when popularity is long-lasting (top songs). LRU is the default.

6. **You have 10 app servers, each with a local cache. A user updates their profile but still sees old data. Why, and how do you fix it?**
   Hint: Stale data, because the local caches are not coherent. Fix it with a centralized cache (Redis), or by invalidating all caches through pub/sub. Short TTLs also help.

7. **Compare write-through, write-back and write-around.**
   Hint: Use the comparison table: consistency vs latency vs data-loss risk. Payments → write-through. View counts → write-back. Logs → write-around.

8. **What is cache invalidation and why is it hard?**
   Hint: Removing stale copies when data changes. It is hard because of many copies, race conditions and timing. Strategies: delete on write, TTL, events.

9. **What is a cache stampede and how do you prevent it?**
   Hint: A hot key expires and many requests hit the DB together. Use a lock so only one request rebuilds the key, refresh early, or add TTL jitter.

10. **Redis vs Memcached?**
    Hint: Redis has rich data types, persistence (RDB/AOF), pub/sub, replication and clustering. Memcached is simple, multi-threaded and has strings only. Redis is the usual choice.

11. **How does Redis persist data if it is in-memory?**
    Hint: RDB snapshots taken periodically, and an AOF log of every write. Explain the trade-off between data-loss window and restart speed.

12. **What is the difference between a forward proxy and a reverse proxy?**
    Hint: A forward proxy acts for the client (VPN). A reverse proxy acts for the server (LB, API gateway, Nginx).

13. **What is service discovery? How does the system know an instance has died?**
    Hint: A registry of live instances (IP:port). Instances register on start, and heartbeats or health checks remove dead ones. Tools: Consul, Eureka, Kubernetes.

14. **Which load balancing algorithm would you pick and why?**
    Hint: Round robin for equal servers and similar requests. Least connections for variable request times. Weighted for servers of different sizes. IP hash for sticky sessions. Geographical for global users.

15. **What problems does IP-hash load balancing have?**
    Hint: Uneven load, and adding or removing servers reshuffles users. Consistent hashing helps. Better to make servers stateless and keep sessions in Redis.

16. **L4 vs L7 load balancer?**
    Hint: L4 routes by IP and port and is fast. L7 reads HTTP, so it can route by URL path or headers. That makes L7 the usual choice for microservices and API gateways.

17. **How do you avoid the load balancer becoming a single point of failure?**
    Hint: Run redundant LBs (active-passive or active-active) with a floating IP or DNS failover. Managed cloud LBs already do this.
