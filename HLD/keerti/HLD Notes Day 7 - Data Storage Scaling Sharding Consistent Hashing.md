# HLD Notes: Day 7: Intro to Data Storage, Scaling, Sharding and Consistent Hashing

## What this lesson covers

**Part 1: Data storage, scaling and sharding**
1. What data does a system like Amazon need to store?
2. How to choose a data store (the six factors)
3. Types of data stores: databases (SQL and NoSQL families) and other storage systems
4. Consistency vs availability in storage (payment example, sync vs async replication)
5. Scalability: why we need it
6. Vertical scaling vs horizontal scaling
7. SQL vs NoSQL comparison
8. Data partitioning: vertical and horizontal
9. Sharding: shards with replicas, logical vs physical sharding
10. How to find the right shard: fixed algorithm vs lookup server
11. Sharding algorithms: range-based, geography-based and hash-based

**Part 2: Consistent hashing**

12. The problem: adding a server and redistributing data
13. Consistent hashing: the idea, where it is used, and the hash range
14. The hash ring: placing servers and keys, and finding the right server
15. Adding and removing servers on the ring
16. Virtual nodes
17. Practical points: lookup, replication, limits (Extra)

---

# PART 1: Data Storage, Scaling and Sharding

## 1. Amazon: What to Store?

**In simple words:** Before you pick a database, you first list *what data* the system has. Think of opening a shop. Before you buy shelves and cupboards, you list what you will keep: products, bills, customer details, supplier details. The type of each item tells you what kind of storage it needs.

The instructor used Amazon as the example and listed five kinds of data:

| Data | What it contains |
|---|---|
| Order details / Sales | order id, products, quantity, invoice |
| User profile / Customer info | name, address, payment info |
| Products | titles, description, images, prices, inventory, reviews |
| Sellers | name, products, inventory |
| Payment | payment mode, transaction details, status |

```
                        +-----------+
                        |  Amazon   |
                        +-----+-----+
       +----------+-----------+-----------+-----------+
       |          |           |           |           |
   +---v---+  +---v----+  +---v-----+ +---v----+ +----v----+
   | Order |  |  User  |  | Product | | Seller | | Payment |
   +-------+  +--------+  +---------+ +--------+ +---------+
   id, items  name, addr  title, desc  name,     mode, txn,
   qty,       payment     images,      products, status
   invoice    info        price, inv,  inventory
                          reviews
```

Key points:
- **Products, Sellers and Payment are connected.** The instructor drew one bracket linking them. A product belongs to a seller, has inventory, and is bought through a payment. Closely related data like this is often a good fit for a relational (SQL) database.
- **Not all data is the same kind.** Product images are large files, reviews are free text, and payments are money. Each has different needs, which is why one big system often uses several data stores. (Extra) This is called **polyglot persistence**: using the right store for each type of data.
- **Inventory shows up twice** (under Products and under Sellers). The same data is read from different angles, so you must think about keeping it correct in both places.

(Extra) A typical mapping for an Amazon-like system:

| Data | Likely store | Why |
|---|---|---|
| Orders, payments | SQL (MySQL / PostgreSQL) | Needs transactions and strong correctness |
| Product catalog | Document DB (MongoDB) | Each product has different attributes (a phone vs a shirt) |
| Product images | Object storage (S3) | Large files, cheap storage, served through a CDN |
| Cart, sessions | Key-value (Redis / DynamoDB) | Very fast reads and writes by a single key |
| Reviews search | Search engine (Elasticsearch) | Full-text search |
| "Customers also bought" | Graph DB (Neptune) | Relationships between users and products |

**Interview tip:** In any design question, start the storage part by saying, "Let me first list the main entities and how they are accessed." Then choose a store for each. This shows structured thinking.

---

## 2. How to Choose a Data Store

**In simple words:** Choosing a database is like choosing a vehicle. A bike, a truck and a bus all move things, but which one you pick depends on what you carry, how much, how fast, and how safely. The instructor gave six questions to ask.

```
                  How to choose a data store?
                              |
  +----------+---------+------+-----+-----------+-------------+
  |          |         |            |           |             |
 Type of   Data      Scale /     Read vs     Consistency   Security /
 data and  model     size        write       vs            compliance
 relations (struct./ (traffic,   perf.       availability
           unstruct.) throughput,            (NFR)
                      latency)
```

1. **Type of data / relationships / how complex it is to represent.** Is the data connected to other data (orders link to users and products)? Are the relationships complex (friends of friends)? Connected tabular data points to SQL; deep relationship networks point to a graph DB.
2. **Data model: structured or unstructured.** *Structured* data fits neatly into rows and columns with a fixed format (a bank transaction). *Unstructured* or *semi-structured* data has no fixed format (product descriptions with different fields, images, logs). Structured data suits SQL; flexible data suits NoSQL.
3. **Scalability / size of data.** How much traffic and data volume do you expect? Two important words:
   - **Throughput** means how many requests the system can handle per second.
   - **Latency** means how long one request takes to get a reply.
4. **Read / write performance.** Is the system read-heavy (product pages are read millions of times, rarely changed) or write-heavy (logs, sensor data, chat messages)? (Extra) Cassandra is known for very fast writes; SQL databases with indexes and caches handle read-heavy loads well.
5. **Consistency / availability.** These are **NFRs** (non-functional requirements: *how well* the system works, not *what* it does). Must every user always see the latest correct data (consistency), or is it more important that the system always replies, even with slightly old data (availability)? Section 4 explains this.
6. **Security / compliance.** Some data must follow laws and rules: encryption, access control, keeping data inside a country. (Extra) Examples: PCI-DSS for card data, GDPR for EU users, RBI rules that require payment data to be stored in India.

**Interview tip:** When asked "Which database will you use?", do not just say a name. Say: "The data is structured and relational, payments need strong consistency, and traffic is read-heavy, so I'll pick PostgreSQL with read replicas." Always connect the choice to these factors.

---

## 3. Types of Data Stores

**In simple words:** "Data store" is the general word for anything that keeps data. A database is one kind of data store, but file storage, message queues and caches are data stores too.

```
                          Data Stores
                               |
              +----------------+-----------------+
              |                                  |
          Databases                     Other data stores
              |                         - Redis (cache)
     +--------+---------+               - Kafka (message log)
     |                  |               - AWS S3
 Relational        Non-Relational       - Google Drive
   (SQL)             (NoSQL)            - HDFS
     |                  |               - Azure Blob
 - MySQL          - Document DBs
 - PostgreSQL         MongoDB, CouchDB, RavenDB
 - Oracle DB      - Key-Value DBs
 - MariaDB            Redis, DynamoDB
 - IBM DB2        - Columnar DBs
                      Cassandra, HBase
                  - Graph DBs
                      Neo4j, Neptune
                  - Time Series DBs (TSDB)
                      InfluxDB, OpenTSDB
```

### 3.1 Relational databases (SQL)

Data is stored in **tables** (rows and columns), like an Excel sheet with strict rules. Tables are linked by keys (an `orders` table has a `user_id` that points to the `users` table). You query them with **SQL** (Structured Query Language).

Examples: MySQL, PostgreSQL, Oracle DB, MariaDB, IBM DB2.

(Extra) Their biggest strength is **ACID transactions**: a group of changes either all happen or none happen. "Deduct money from A and add money to B" will never half-complete.

### 3.2 Non-relational databases (NoSQL)

"NoSQL" means "not only SQL". These databases do not force a fixed table structure. There are several families:

| Type | How data looks | Examples | Good for (Extra) |
|---|---|---|---|
| Document DB | JSON-like documents; each can have different fields | MongoDB, CouchDB, RavenDB | Product catalogs, user profiles |
| Key-Value DB | A giant dictionary: key -> value | Redis, DynamoDB | Sessions, carts, caching, leaderboards |
| Columnar (wide-column) DB | Data grouped by column families, spread over many machines | Cassandra, HBase | Huge write-heavy data: messages, feeds, logs |
| Graph DB | Nodes (things) and edges (relationships) | Neo4j, Amazon Neptune | Social networks, recommendations, fraud detection |
| Time Series DB (TSDB) | Values tagged with a timestamp | InfluxDB, OpenTSDB | Metrics, monitoring, IoT sensors, stock ticks |

```
Document:    { "id": 1, "name": "Phone", "ram": "8GB", "colors": ["black","blue"] }

Key-Value:   "cart:user42"  ->  "[item7, item9]"

Graph:       (Asha) --friend--> (Ravi) --bought--> (Phone)

Time series: 10:00:01  cpu=45%
             10:00:02  cpu=47%
```

### 3.3 Other data stores

- **Redis**: an in-memory store mostly used as a **cache** (a fast short-term memory in front of the main DB).
- **Kafka**: a distributed **message log**. Services write events into it and other services read them. It stores data durably for a configured time.
- **AWS S3, Azure Blob, Google Drive**: **object/blob storage** for large files such as images, videos and backups. "Blob" means Binary Large Object.
- **HDFS** (Hadoop Distributed File System): stores very large files across many machines for big-data processing.

Note: Redis appears twice on the board, as a key-value DB and as an "other" store. Both are correct; it is a key-value store that is most often used as a cache.

**Interview tip:** Never store images or videos inside a database. Say: "I'll store the file in S3 and keep only the S3 URL in the database."

---

## 4. Consistency vs Availability (Payment Example)

**In simple words:** Big systems keep **copies** of the same data on several machines (called **replicas**), so that if one machine dies, the data is still there. But copies raise a question: when data changes, do we wait until every copy is updated before saying "done"?

- **Consistency** means every read returns the latest written value. Everyone sees the same, correct data.
- **Availability** means the system always replies, even if some machines are down, even if the reply is slightly old.

Note: the top of this screenshot shows part of a table with rows numbered 1 to 6 that is cut off, so that small part may need checking against the lecture. The main point (payment and bank info need strong consistency) is clear.

### 4.1 Strong consistency: bank info and payment info

For money, showing an old balance is dangerous. If you pay Rs 500 and another screen still shows the old balance, you could spend the same money twice. So payment and bank data need **strong consistency**.

This is done with **synchronous replication**: the main DB writes the change to its replicas and *waits* until they all confirm before telling the user "success".

```
Synchronous replication (strong consistency)

 User --write--> Primary DB --copy--> Replica 1  (ack)
                     |      --copy--> Replica 2  (ack)
                     |
                     +-- waits for all acks --> "Payment success"

 + Every copy is always the same
 - Slower writes; if a replica is down, the write may wait or fail
```

### 4.2 High availability and eventual consistency

For many features (likes count, reviews, profile picture), it is fine if some users see an update a second later. Here we prefer **high availability** with **eventual consistency**: copies may differ for a short time, but they all become the same *eventually*.

This uses **asynchronous replication**: the main DB replies "done" at once and copies the change in the background.

```
Asynchronous replication (eventual consistency)

 User --write--> Primary DB --> "Done" (replies at once)
                     |
                     +--later--> Replica 1
                     +--later--> Replica 2

 + Fast writes; system stays up even if a replica is slow
 - For a short time, a reader on a replica may see old data
```

| | Synchronous replication | Asynchronous replication |
|---|---|---|
| Gives | Strong consistency | High availability, eventual consistency |
| Write speed | Slower | Faster |
| Risk | Writes blocked if a replica is down | Readers may see old data; data loss if the primary dies before copying |
| Example | Bank balance, payments, inventory at checkout | Likes, views, reviews, feeds |

(Extra) **CAP theorem** in one line: in a distributed system, when a network partition happens (machines cannot talk to each other), you must choose between Consistency and Availability. Payments choose C; social feeds choose A.

**Interview tip:** You do not have to choose one for the whole system. Say: "Payments and orders will be strongly consistent; reviews and recommendations can be eventually consistent."

---

## 5. Scalability

**In simple words:** Scalability means your system can handle more work by adding resources, without being redesigned. A small restaurant serves 50 customers a day. Suddenly 5,000 come. Can it cope by adding staff and tables, or does it collapse?

The instructor's example: your database cluster handles **1 million requests**, and now traffic grows to **1 billion**. More load, more requests. What do you do?

```
   +-------------------------+
   |  [DB]   [DB]   [DB]     |  ------->  1 Billion requests ?
   +-------------------------+
              ^
              |
         1 Million requests

        More load / more requests  =>  we must scale
```

There are two ways to scale a database:

```
                    +--> [ BIGGER DB ]       Vertical scaling
                    |    more CPU / RAM /     (scale UP)
   [ DB ] ----------+    storage space
                    |
                    +--> [DB] [DB] [DB]      Horizontal scaling
                         more machines        (scale OUT)
```

---

## 6. Vertical Scaling vs Horizontal Scaling

### 6.1 Vertical scaling (scale up)

**In simple words:** Make the one machine stronger. Like replacing a small delivery van with a huge truck.

- **Increase capacity:** give the same server more power.
- **Upgrade resources:** more CPU, more RAM, more disk space.
- **Con: limited.** One machine has a maximum size, and very large servers are very expensive. (Extra) It is also a **single point of failure**: if that machine dies, everything is down.
- **Pro: simple.** No change to the application. All data is in one place, so joins and transactions work normally.

The instructor also drew **replicas** next to vertical scaling: one main DB copying its data to other copies. (Extra) Even with vertical scaling, we often add **read replicas** that handle read requests, so the main DB can focus on writes. This helps read-heavy systems but does not help when writes or total data size are too large for one machine.

```
   +---------+  copy   +---------+  copy   +---------+
   | Primary | ------> | Replica | ------> | Replica |
   | (write) |         | (read)  |         | (read)  |
   +---------+         +---------+         +---------+
```

### 6.2 Horizontal scaling (scale out)

**In simple words:** Add more machines and share the work. Instead of one huge truck, use ten normal vans.

- **Add more servers.**
- **Con: data distribution.** You must decide which data goes on which machine. The instructor's example: a user's username, profile pic link and contact info might end up on different servers, and you need to know where to find each piece.
- **Con: complex.** More machines means more to manage, monitor and keep in sync.
- **Needs load balancing:** something must spread requests across machines (a load balancer is like a receptionist sending each customer to a free counter).
- **Pro: scalable.** You can keep adding machines almost without limit.

```
                  +----------------+
   Requests ----> | Load Balancer  |
                  +-------+--------+
            +-------------+-------------+
            |             |             |
         +--v--+       +--v--+       +--v--+
         | DB1 |       | DB2 |       | DB3 |
         +-----+       +-----+       +-----+
```

| | Vertical scaling | Horizontal scaling |
|---|---|---|
| Idea | Bigger machine | More machines |
| Limit | Hardware maximum | Almost unlimited |
| Complexity | Simple | Complex (data distribution, load balancing) |
| Failure | Single point of failure | One machine fails, others continue |
| Cost (Extra) | Very expensive at the top end | Uses cheap ordinary machines |
| Typical for | SQL databases | NoSQL databases |

**Interview tip:** A good answer is: "Start with vertical scaling and read replicas because it is simple. When we hit the limits of one machine, move to horizontal scaling with sharding."

---

## 7. SQL vs NoSQL

| | SQL | NoSQL |
|---|---|---|
| **Data model** | Structured tables, fixed schema | Unstructured / semi-structured, handles complex data, flexible |
| **Consistency / Availability** | Strong consistency | High availability |
| **Retrieval** | SQL queries | Its own query language / APIs |
| **Scalability** | Vertical; prefers C > A | Horizontal; prefers A > C |

Explanation of each row:
- **Schema** means the fixed shape of the data (which columns exist and their types). In SQL every row must follow it; adding a column means changing the table. In NoSQL each record can look different, which helps when data keeps changing.
- **C > A** means SQL databases traditionally favour consistency over availability. **A > C** means many NoSQL databases favour availability over consistency.
- **Retrieval:** SQL is one standard language everywhere. Each NoSQL DB has its own way (MongoDB queries, DynamoDB API, Cassandra's CQL).

(Extra) Important nuances:
- This is the classic, simplified view. Modern SQL can scale horizontally (Vitess for MySQL, Citus for PostgreSQL, CockroachDB, Google Spanner), and many NoSQL databases let you tune consistency (Cassandra and DynamoDB can do strongly consistent reads).
- **SQL is best when** data is relational and you need joins and ACID transactions (payments, orders, inventory).
- **NoSQL is best when** data is huge, the schema changes often, access is simple (by key), and you need massive scale (chat messages, activity logs, catalogs).

**Interview tip:** Avoid "NoSQL is faster" or "SQL doesn't scale." Say: "I'll choose based on access pattern and consistency needs," then justify.

---

## 8. Data Partitioning

**In simple words:** Partitioning means breaking one big table into smaller pieces so each piece is easier and faster to handle. Like splitting a thick 1,000-page register into smaller registers. You can split by columns (vertical) or by rows (horizontal).

### 8.1 Vertical data partitioning

Split the **columns** of a table into different tables.

The instructor's example: Amazon's **Order Info** table is split into a **Delivery Info** table and a **Payment Info** table.

```
Before: one wide Order Info table
+---------+---------+---------------+-----+------+-------------+
| contact | address | delivery time | ... | mode | invoice no. |
+---------+---------+---------------+-----+------+-------------+

After: vertical partitioning (split by columns)
+-----------------------------------+    +----------------------+
|           Delivery Info           |    |     Payment Info     |
+---------+---------+---------------+    +------+---------------+
| contact | address | delivery time |    | mode | invoice no.   |
+---------+---------+---------------+    +------+---------------+
```

Why do this?
- The delivery team reads only delivery columns, so their queries become lighter.
- Payment data is sensitive and needs strong consistency and stricter security. Keeping it separate lets you protect and scale it differently (this links back to Section 4).
- (Extra) Large or rarely used columns can be moved out so the main table stays small and fast.
- (Extra) Downside: if you need delivery and payment data together, you must join them, which is slower, especially across machines.

### 8.2 Horizontal data partitioning

Split the **rows** of a table into different tables.

The instructor's example: a table of **10k users** is split into 5 pieces of **2k users** each.

```
      Users table (10k rows)                 After horizontal partitioning
   +---------------------------+
   | rows 1     - 2,000        | --------->  [ Table 1 : 2k users ]
   | rows 2,001 - 4,000        | --------->  [ Table 2 : 2k users ]
   | rows 4,001 - 6,000        | --------->  [ Table 3 : 2k users ]
   | rows 6,001 - 8,000        | --------->  [ Table 4 : 2k users ]
   | rows 8,001 - 10,000       | --------->  [ Table 5 : 2k users ]
   +---------------------------+
   Every piece has the SAME columns but DIFFERENT rows.
```

### 8.3 Comparison

| | Horizontal partitioning | Vertical partitioning |
|---|---|---|
| Splits by | Rows into different tables | Columns into different tables |
| Each piece has | Same columns, different rows | Different columns, same rows (linked by id) |
| Solves | Too many rows / too much data | Too many columns, different access needs |
| Leads to | **Sharding** | Separating data by service or sensitivity |

Key point from the board: **horizontal data partitioning is the basis of sharding.**

---

## 9. Sharding

**In simple words:** Sharding is horizontal partitioning where the pieces are spread across **different database servers**. Each piece is a **shard**. Think of a library with so many books that one building cannot hold them, so you open branches: books A-H in branch 1, I-P in branch 2, Q-Z in branch 3. Each branch is a shard.

(Extra) Partitioning vs sharding in one line: partitions can sit inside one database server; sharding usually means the pieces live on separate machines.

### 9.1 Shards with replicas

The instructor combined sharding with replicas:
- Requests come in and go to the correct shard (users 1-100, 101-200, 201-300).
- Each shard has its own **replicas**, so if a shard's main machine fails, a copy takes over.

```
                         +--> [Shard A: ids 1-100]   --copy--> [R] [R]
                         |
  Requests ---(router)---+--> [Shard B: ids 101-200] --copy--> [R] [R]
                         |
                         +--> [Shard C: ids 201-300] --copy--> [R] [R]

  Sharding    = split data, so each machine holds LESS data  (scales writes + storage)
  Replication = copy data, so each piece exists in MANY places (availability + reads)
```

(Extra) Do not confuse the two. Sharding divides the data; replication duplicates it. Real systems use both.

### 9.2 Logical vs physical sharding

```
Logical sharding (several shards on ONE server)

   +-------------- Server 1 ----------+   +-------------- Server 2 ----------+
   |  shard: 1 - 2k                   |   |  shard: 6k - 8k                  |
   |  shard: 2k - 4k                  |   |  shard: 8k - 10k                 |
   |                                  |   |  shard: 10k - 12k                |
   +----------------------------------+   +----------------------------------+

Physical sharding (each shard on its OWN machine)

     [ DB ]          [ DB ]          [ DB ]
       |               |               |
    Shard 1         Shard 2         Shard 3
```

- **Logical shard:** a piece of the data (a range like 1-2k). Many logical shards can live on one physical server.
- **Physical shard:** an actual database machine holding one or more logical shards.
- (Extra) Why it matters: if you create many small logical shards from the start, then when a server fills up you can simply **move** some logical shards to a new machine instead of re-splitting all the data.

### 9.3 Challenges of sharding (Extra)

| Problem | What happens |
|---|---|
| Hotspot / uneven load | One shard gets far more traffic than others (a celebrity's data) |
| Cross-shard queries | Joins or reports across many shards are slow and complex |
| Cross-shard transactions | Keeping a transaction correct across two shards is hard |
| Resharding | Adding a shard means moving lots of data (Part 2 solves this) |
| Choosing the shard key | A bad key (the field that decides the shard) causes uneven data forever |

**Interview tip:** Always state your **shard key** and why. Example: "I'll shard orders by `user_id`, so all orders of one user are on one shard and 'show my orders' hits only one shard."

---

## 10. How to Find the Right Shard

When a request comes in for "user 1500", the system must know which shard holds it. The instructor showed two approaches.

### 10.1 Pre-defined / fixed algorithm (in the app server)

The routing logic is written into the **app server**. It runs a fixed formula and knows the shard directly.

```
   App Server ---> ( Algo ) ---+--> Shard 1
                               |
                               +--> Shard 2
```

- Pro: very fast, no extra network call.
- Con: the rule is hard-coded. Changing it or adding shards means updating and redeploying the app and moving data.

### 10.2 Real-time / flexible: lookup server

For **flexibility** (switching from Algo 1 to Algo 2 later, or moving one customer to another shard), use a **lookup server** (also called directory-based sharding). It keeps a table of which data lives in which shard.

```
   App Server ---> [ Lookup Server ] ---> correct shard
                   +---------+---------+
                   |  Data   |  Shard  |
                   +---------+---------+
                   |  Data1  |  Shard1 |
                   |  Data2  |  Shard2 |
                   +---------+---------+

   Algo 1 ---> Algo 2 : only the lookup table changes, not the app.
```

| | Fixed algorithm | Lookup server |
|---|---|---|
| Speed | Fast (computed in the app) | Extra hop to the lookup (usually cached) |
| Flexibility | Low | High; any data can be remapped any time |
| Risk (Extra) | Hard to change | Lookup server can become a bottleneck or single point of failure, so replicate and cache it |

---

## 11. Algorithms for Sharding

### 11.1 Range-based sharding

Data is split by ranges of the shard key.

```
   ids    0 - 1k   --->  DB1
   ids   1k - 2k   --->  DB2
   ids   2k - 3k   --->  DB3
```

- Pro: simple, and range queries ("all orders from 1 Jan to 31 Jan") are efficient because nearby keys sit together.
- (Extra) Con: uneven load. New users get the newest ids, so the last shard receives all new traffic (a hotspot). Dates used as keys have the same problem.

### 11.2 Geographical / location-based sharding

Data is split by the user's location. The instructor's example: separate DBs for **Mumbai, Bangalore, Delhi, Bhopal**.

```
   +----------+   +-----------+   +---------+   +---------+
   |  Mumbai  |   | Bangalore |   |  Delhi  |   |  Bhopal |
   |   [DB]   |   |   [DB]    |   |  [DB]   |   |  [DB]   |
   +----------+   +-----------+   +---------+   +---------+
```

- Pro: low latency because data sits close to users, and it helps with data-location laws.
- (Extra) Con: uneven sizes. Mumbai may have far more users than Bhopal. Users who travel or move cities need extra handling.

### 11.3 Hash-based sharding

**In simple words:** A **hash function** is a formula that turns any input (a user ID, an email) into a number. The same input always gives the same number, and different inputs give numbers that look random and spread out evenly. We then take the remainder after dividing by the number of servers.

```
   user ID ---> hash(ID) ---> big number ---> % n ---> server number
                                                |
                                       n = number of servers

   Example with n = 4:
     hash(ID) = 22  ->  22 % 4 = 2  ->  Server 2
     hash(ID) = 37  ->  37 % 4 = 1  ->  Server 1
```

`%` is the **modulo** operator; it gives the remainder after division. `x % n` always gives a value from `0` to `n-1`, so every key lands on one of the `n` servers. On the board, `hash(ID)` maps into a **range of values**, and each server owns a part of that range.

- **Pro: even spread.** A good hash scatters keys evenly, so there are no range-style hotspots.
- **Pro: no lookup table.** The app server computes the shard directly.
- **Con: the formula depends on `n`.** When you add or remove a server, `n` changes and almost every key gets a different result, so almost all data must move. Part 2 is about this problem.
- **Con (Extra): range queries are slow.** Neighbouring IDs (100, 101, 102) land on different servers.

| Algorithm | Even distribution | Range queries | Adding shards |
|---|---|---|---|
| Range-based | Poor (hotspots) | Good | Data must move |
| Geography-based | Depends on region | Not applicable | Add a region |
| Hash-based (`% n`) | Good | Poor | Painful: almost all data moves |
| Directory / lookup | You control it | Depends | Easy: update the table |

---

# PART 2: Consistent Hashing

## 12. The Problem: Adding a Server

### 12.1 Problem statement

The instructor used a simple example. The key space runs from 0 to 400, and there are 4 databases, each owning an equal range:

```
 Before: 4 databases

   [A]        [B]         [C]         [D]
  0-100     101-200     201-300     301-400
```

Traffic grows, so we add a fifth database, **E**. To keep the load equal, each DB should now own 80 values (400 / 5):

```
 After: 5 databases

   [A]       [B]        [C]        [D]        [E]
  0-80     81-160    161-240    241-320    321-400
```

That looks simple, but the real question is: **which data has to physically move between machines?**

### 12.2 Redistribution of data

The instructor worked out what each DB loses and gains:

| DB | Old range | New range | What changes |
|---|---|---|---|
| A | 0-100 | 0-80 | Loses 20 (81-100) to B |
| B | 101-200 | 81-160 | Gains 20 from A, loses 40 (161-200) to C |
| C | 201-300 | 161-240 | Gains 40 from B, loses 60 (241-300) to D |
| D | 301-400 | 241-320 | Gains 60 from C, loses 80 (321-400) to E |
| E | (new) | 321-400 | Gains 80 from D |

```
   A --20--> B --40--> C --60--> D --80--> E

   Total moved = 20 + 40 + 60 + 80 = 200 out of 400 values = 50%
```

### 12.3 Seeing it as a picture

The instructor drew this on two circles (the key range bent into a circle, with shaded parts showing data that moved). Here is the same idea drawn as two bars, which is easier to read. **Each letter stands for 10 values.** A `^` marks values that changed owner.

```
 value:  0         100       200       300       400
         |         |         |         |         |
 4 DBs:  AAAAAAAAAABBBBBBBBBBCCCCCCCCCCDDDDDDDDDD
 5 DBs:  AAAAAAAABBBBBBBBCCCCCCCCDDDDDDDDEEEEEEEE
 moved:          ^^      ^^^^    ^^^^^^  ^^^^^^^^
                 20       40       60       80      = 200 of 400 = 50%
```

Reading the picture: every boundary shifted left, so every old DB lost something. Adding one server disturbed all of them.

Key points:
- **Every database is affected.** We added only one server, yet all four old servers had to send data, and three also had to receive data. This chain reaction is the core problem.
- **Moving data is expensive.** While data is copied, the network is busy, databases are slower, and the system must still serve correct reads and writes. Moving half of several terabytes is a major operation.
- **(Extra) With `hash(ID) % n` it is even worse.** A key stays on the same server only if `k % 4` equals `k % 5`. Only about 1 key in 5 stays, so roughly **80% of the data moves**:

```
   key:    0  1  2  3  4  5  6  7  8  9  10 11
   % 4:    0  1  2  3  0  1  2  3  0  1  2  3
   % 5:    0  1  2  3  4  0  1  2  3  4  0  1
   same?   Y  Y  Y  Y  .  .  .  .  .  .  .  .     -> most keys move
```

**The goal:** when a server is added or removed, only a **small** part of the data should move, and only a **neighbouring** server should be affected. Consistent hashing does exactly this.

---

## 13. Consistent Hashing: The Idea

**In simple words:** Consistent hashing is a way of assigning data to servers so that when servers are added or removed, **only a small amount of data moves**: on average about `1/N` of the keys, where N is the number of servers.

The board lists the two problems it solves:
- **Sharding:** deciding which server stores which data.
- **Redistribution of data:** keeping data movement small when servers change.

**Where it is used (from the lecture):**

| System | How it uses consistent hashing (Extra detail) |
|---|---|
| Cassandra | Places data on nodes in a token ring |
| DynamoDB | Spreads partitions across storage nodes (it grew out of Amazon's Dynamo design) |
| CloudFront (AWS CDN) | Decides which cache server holds which content |
| CDNs such as Akamai | Akamai's founders co-wrote the original consistent hashing paper to spread web content across cache servers |

(Extra) It is also used in sticky load balancers (keeping a user on the same server), in distributed cache clients such as Memcached libraries, and in chat systems to route users to servers.

### 13.1 The hash range

The hash function maps every key into a **fixed range of values**, and this range does **not** depend on the number of servers. This is the key difference from `hash(ID) % n`.

```
   Hash func  ->  range of values

     % 10   ->  0 - 9
     % 20   ->  0 - 19
     % 100  ->  0 - 99
     % 38   ->  0 - 37     <- the range used in the class example
```

The instructor used `% 38`, so every key gets a position from **0 to 37**. (Extra) Real systems use a huge range, such as 0 to 2^32 - 1, so there are billions of positions.

Why does a fixed range help? Because the range never changes when you add a server. A key's position never changes. Only the **owner** of a few positions changes.

---

## 14. The Hash Ring

**In simple words:** Take the range 0 to 37 and bend it into a circle, so that after 37 it comes back to 0. This circle is the **hash ring**. Both **servers** and **keys** are placed on the same ring using hashing.

Think of a round table with 38 numbered seats. Servers sit in a few of the seats. Each guest (a piece of data) goes to their numbered seat, then walks **clockwise** until they meet the first server, and that server looks after them.

### 14.1 The ring as a circle

```
                       position 0 / 37
                              |
               D (30) .-------+-------. A (5)
                     /                 \
                    |    keys walk      |
                    |    CLOCKWISE      |
                    |  0 -> 37 -> 0     |
                     \                 /
               C (22) '---------------' B (14)
```

### 14.2 The same ring, opened into a straight line

Circles are hard to draw in text, so here the ring is cut open at 0 and laid flat. **Remember that position 37 joins back to position 0.** The numbers in this example are simplified for clarity.

**Step 1: place the servers.** Hash each server's name: `hash("DB A") % 38 = 5`, `hash("DB B") % 38 = 14`, and so on.

**Step 2: place the key.** `hash(user ID) % 38 = 9` (the value used in class).

**Step 3: walk clockwise (to the right) to the first server.** That server owns the key.

```
 tens:      0         1         2         3
 units:     01234567890123456789012345678901234567
 servers:        A        B       C       D
 key:                ^ key = 9  ->  walks right  ->  first server = B
 owner:     AAAAAABBBBBBBBBCCCCCCCCDDDDDDDDAAAAAAA
                                           ^^^^^^^
                         positions 31-37 wrap around to A (A is first after 0)
```

How to read the "owner" row: each position belongs to the first server found by moving right. Positions 6 to 14 belong to B, 15 to 22 to C, 23 to 30 to D. Positions 31 to 37 find no server before the end, so they wrap around to position 0 and continue to A at 5. Positions 0 to 5 also belong to A.

### 14.3 What the board showed

On the board, the ring has positions 0 to 37, and DB A, B, C, D and E each appear **several times** around the ring (DB A, for example, appears in about five places). The key `hash(user ID) = 9` walks clockwise and reaches the nearest server marker, which appears to be **DB E** (just after 9). The handwriting is small, so the exact positions are approximate. Showing each DB at many positions is the idea of **virtual nodes**, covered in Section 16.

---

## 15. Adding and Removing Servers on the Ring

### 15.1 Adding a server

Now add **DB E** at position 10, between A (5) and B (14). Compare the owner rows before and after:

```
 units:     01234567890123456789012345678901234567
 before:    AAAAAABBBBBBBBBCCCCCCCCDDDDDDDDAAAAAAA
 servers:        A    E   B       C       D
 after:     AAAAAAEEEEEBBBBCCCCCCCCDDDDDDDDAAAAAAA
 moved:           ^^^^^
                  positions 6-10 move from B to E. Nothing else changes.
```

- Only the keys between **A and E** (positions 6 to 10) change owner, and they all come from **one** server, B.
- **A, C and D are not touched at all.** There is no chain reaction.
- The key 9 now belongs to **E**, the same result the instructor showed on the board.
- On average only about `1/N` of the data moves. With 5 servers that is about 20%, compared with 50% for re-dividing ranges and about 80% for `% n`.

### 15.2 Removing a server (or a server crashes)

If B is removed, its keys keep walking clockwise to the next server, C. Only B's keys move.

```
 units:     01234567890123456789012345678901234567
 before:    AAAAAABBBBBBBBBCCCCCCCCDDDDDDDDAAAAAAA
 B removed: AAAAAACCCCCCCCCCCCCCCCCDDDDDDDDAAAAAAA
 moved:           ^^^^^^^^^
                  B's keys (6-14) go to C. A and D are untouched.
```

### 15.3 Comparison of the three methods

| Method | Data moved when going from 4 to 5 servers | Servers affected |
|---|---|---|
| Re-divide ranges equally (class example) | About 50% | All |
| `hash(key) % n` | About 80% | All |
| Consistent hashing | About 20% (`1/N`) | Only one neighbour |

---

## 16. Virtual Nodes

**In simple words:** On the board, the same database appears at **many places** on the ring. These extra positions are called **virtual nodes** (vnodes). One physical server is given several positions instead of one.

### 16.1 The problem with one position per server

Look again at the ring in Section 14.2. A owns 13 positions (31-37 and 0-5), B owns 9, C owns 8 and D owns 8. The shares are already unequal, and with random hash positions the gaps can be much worse. The server with the biggest arc gets the most data and traffic (a hotspot).

There is a second problem. In Section 15.2, when B was removed, **all** of B's load landed on **one** server, C. C may then overload and fail too, which pushes even more load onto D. This is called a **cascading failure**.

### 16.2 The fix: many positions per server

Each server is hashed several times (for example `hash("A-1")`, `hash("A-2")`, `hash("A-3")`) and appears at several points. In this example A appears 3 times, and B, C and D twice each:

```
 units:     01234567890123456789012345678901234567
 servers:      A   B   C   A   D   B   A   C   D
 owner:     AAAABBBBCCCCAAAADDDDBBBBAAAACCCCDDDDAA
```

The arcs are now small and mixed. Each server's total share is the sum of several small pieces, so the shares come out close to equal.

Now see what happens when **A fails**:

```
 units:     01234567890123456789012345678901234567
 before:    AAAABBBBCCCCAAAADDDDBBBBAAAACCCCDDDDAA
 A fails:   BBBBBBBBCCCCDDDDDDDDBBBBCCCCCCCCDDDDBB
 moved:     ^^^^        ^^^^        ^^^^        ^^
            to B        to D        to C        to B
```

A's load is shared by **B, C and D** instead of falling on one neighbour.

Key points:
- **Better balance:** many small arcs average out, so each server gets roughly an equal share.
- **Smoother failure and recovery:** a dead server's data spreads across many servers, and a new server takes small pieces from many servers.
- **(Extra) Handles different machine sizes:** a powerful server gets more virtual nodes, so it takes more data. A machine with twice the capacity gets twice the vnodes.
- **(Extra) Cost:** more ring entries to store and search, but this cost is small. Cassandra used 256 vnodes per node by default for many years; newer versions use fewer.

---

## 17. Practical Points (Extra)

These were not on the board but are commonly asked in interviews.

### 17.1 How the lookup is done fast

Server positions are kept in a **sorted list**. To find the owner of a key, compute its hash and **binary search** for the first position greater than or equal to it. If none exists, wrap around to the first entry. This takes `O(log N)` time.

```
   sorted ring positions: [5:A, 10:E, 14:B, 22:C, 30:D]
   key hash = 9   ->  first position >= 9 is 10  ->  E
   key hash = 33  ->  none >= 33, wrap around    ->  5  ->  A
```

### 17.2 Replication on the ring

To keep data safe, a key is stored on its owner **plus the next R-1 different physical servers clockwise**. With a replication factor of 3, a key owned by E is also copied to the next two different servers after E. Cassandra and DynamoDB work this way. When walking the ring, skip virtual nodes of a server that already holds a copy, so the copies sit on different machines.

### 17.3 Limits of consistent hashing

- **It does not fix a hot key.** If one celebrity's ID gets millions of requests, that key still lives on one server. Use caching or split the key.
- **Data still moves**, just much less. The move must be done carefully: copy the data first, then switch ownership.
- **Range queries are still slow**, because hashing scatters neighbouring keys.

**Interview tip:** When you shard in a design, say: "I'll use consistent hashing with virtual nodes on `user_id`, so adding a node moves only about 1/N of the data, and I'll replicate each key to the next two nodes on the ring."

---

## Quick Revision Cheat Sheet

```
PART 1
WHAT TO STORE (Amazon): orders, users, products, sellers, payments
  -> list entities first, then pick a store per entity

CHOOSE A STORE BY: data type/relations, structured vs unstructured,
  scale (traffic, throughput, latency), read vs write, C vs A (NFR),
  security/compliance

DATA STORES:
  SQL:   MySQL, PostgreSQL, Oracle, MariaDB, DB2
  NoSQL: Document (MongoDB, CouchDB, RavenDB), Key-Value (Redis, DynamoDB),
         Columnar (Cassandra, HBase), Graph (Neo4j, Neptune),
         Time-series (InfluxDB, OpenTSDB)
  Other: Redis, Kafka, S3, Google Drive, HDFS, Azure Blob

CONSISTENCY:  payments   -> strong   -> synchronous replication
AVAILABILITY: likes/feed -> eventual -> asynchronous replication

SCALING: vertical   = bigger machine (simple, limited)
         horizontal = more machines (scalable, complex, needs LB)
SQL:   fixed schema, strong C, SQL queries, vertical, C > A
NoSQL: flexible schema, high A, own APIs, horizontal, A > C

PARTITIONING: vertical = split columns | horizontal = split rows
SHARDING = horizontal partitioning across machines (+ replicas per shard)
  logical shard = piece of data | physical shard = machine
FIND SHARD: fixed algo in app (fast, rigid) | lookup server (flexible)
ALGOS: range (hotspots) | geo (Mumbai/Blr/Delhi/Bhopal) | hash(ID) % n

PART 2
PROBLEM (range 0-400): 4 DBs -> add E -> 80 each
  A-20->B-40->C-60->D-80->E = 200/400 = 50% moved, ALL DBs affected
  hash % n: ~80% moved when n changes

CONSISTENT HASHING: solves sharding + redistribution of data
  used in: Cassandra, DynamoDB, CloudFront, CDNs (Akamai)
  fixed hash range (class: %38 -> 0..37), bent into a RING
  servers and keys both hashed onto the ring
  key -> walk CLOCKWISE -> first server owns it (class: 9 -> DB E)
  add server    -> takes keys from ONE neighbour (~1/N moves)
  remove server -> its keys go to the next server clockwise

VIRTUAL NODES: each server at many positions
  -> even load; failed server's load spreads to many; big machine = more vnodes

EXTRA: sorted list + binary search O(log N); replicate to next R-1
       servers clockwise; does not fix hot keys
```

---

## Likely Interview Questions

1. **How do you decide between SQL and NoSQL?**
   Hint: look at relationships, schema flexibility, consistency needs, scale and access patterns. SQL for payments and orders; NoSQL for huge, flexible, key-based data.

2. **Where would you store product images in an e-commerce system?**
   Hint: in object storage like S3, served through a CDN; keep only the URL in the database.

3. **What is the difference between vertical and horizontal scaling? Which would you start with?**
   Hint: bigger machine vs more machines. Start vertical with read replicas; move to horizontal when you hit the limits.

4. **What is the difference between replication and sharding?**
   Hint: replication copies the same data for availability and read scaling; sharding splits data so each machine holds less, scaling writes and storage.

5. **Why do payments need synchronous replication?**
   Hint: money data must never be stale or lost; sync replication confirms all copies before saying success, at the cost of slower writes.

6. **What is vertical vs horizontal partitioning? Give an example.**
   Hint: columns vs rows. Order table split into delivery info and payment info (vertical); 10k users split into five 2k tables (horizontal).

7. **How do you choose a shard key?**
   Hint: it should spread data evenly and keep commonly accessed data together (for example `user_id` for orders). Avoid keys that create hotspots, like timestamps.

8. **How does the system know which shard has the data?**
   Hint: a fixed algorithm in the app server (fast but rigid) or a lookup server (flexible, but it must be cached and replicated).

9. **What is wrong with `hash(key) % n` sharding?**
   Hint: when `n` changes, most keys (about 80% going from 4 to 5) get a new server, and every server is affected.

10. **Explain consistent hashing in simple terms.**
    Hint: hash servers and keys onto the same fixed ring; each key belongs to the first server clockwise; adding or removing a server affects only its neighbour, so only about `1/N` of the data moves.

11. **What happens when a node on the ring crashes?**
    Hint: its keys go to the next server clockwise. With replication, copies already exist there, so no data is lost.

12. **What are virtual nodes and why do we need them?**
    Hint: each server gets many positions on the ring. This balances load, spreads a failed server's load across many servers, and lets bigger machines take more data.

13. **Which real systems use consistent hashing?**
    Hint: Cassandra, DynamoDB, CDNs like Akamai and CloudFront, distributed caches, sticky load balancers.

14. **How is replication done with consistent hashing?**
    Hint: store the key on its owner and the next R-1 different physical servers clockwise.

15. **Does consistent hashing solve hotspots?**
    Hint: it fixes uneven ranges, especially with virtual nodes, but not a single hot key. Use caching or split the hot key.
