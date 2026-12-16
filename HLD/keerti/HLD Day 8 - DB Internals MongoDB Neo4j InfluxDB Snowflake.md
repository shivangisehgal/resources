# HLD Notes: Day 8: Database Internals, MongoDB, Neo4j, InfluxDB and Snowflake

## What this lesson covers
1. How data is physically stored on a hard disk (tracks, sectors, blocks)
2. Row-oriented (SQL) storage vs column-oriented (columnar) storage
3. Why searching without an index is slow
4. Indexing: the index table, and when indexing helps or hurts
5. Multi-level indexing and B-Trees (built for read-heavy work)
6. MongoDB
7. The write-heavy problem and LSM Trees (WAL, MemTable, SSTable)
8. B-Tree vs LSM Tree, and which databases use which
9. InfluxDB (time series database)
10. Graph databases (Neo4j)
11. Snowflake and why columnar data compresses so well
12. (Extra) Choosing the right database in an interview

Anything marked **(Extra)** was not on the instructor's whiteboard. I added it because it often comes up in HLD interviews. Your own notes from the lecture are included in the sections where they fit, marked **(Your note)**.

---

## 1. How Data Is Stored on a Hard Disk

### In simple words
A database has to keep data somewhere permanent. **RAM** (memory) is very fast but is wiped when the machine restarts. The **hard disk** keeps data safely, but it is much slower. So the database keeps the real data on disk and brings small pieces into RAM when it needs them.

To understand why databases are designed the way they are, we first need to see how a disk is organised.

```
   RAM (fast, temporary)                  HARD DISK (slow, permanent)
 ┌────────────────────┐                        Track (a ring)
 │  [ block copy ]  <─┼──── read one block ──┐      |
 │                    │                      │   .--v-------------.
 └────────────────────┘                      │ .'  .----------.    '.     Sector = one
                                             └>|  /  .----.    \    |<--  "pizza slice"
                                               | |  ( (  ) )    |   |     of the disk
                                               |  \  '----'    /    |
                                                '. '----------'   .'
                                                  '-------------'
                      Block = the small piece where one track and one sector meet
```

- **Track:** one ring on the disk, like one lane on a running track.
- **Sector:** one "pizza slice" of the disk. The slices are numbered (1, 2, 3, 4, ...).
- **Block:** the small piece where a track and a sector cross. **This is the smallest unit the disk reads or writes.** Even if you need one tiny row, the disk reads the whole block that contains it.

### The instructor's example numbers
- 1 block = **512 KB**
- 1 row of an employee table = **128 KB**
- So **1 block holds 512 / 128 = 4 rows**.

```
 SQL -> Table                         Designation
 ┌──────┬──────┬──────┬─────────────┬──────┐
 │      │      │      │ SDE         │      │  <- one row = 128 KB
 ├──────┼──────┼──────┼─────────────┼──────┤
 │      │      │      │ Manager     │      │
 ├──────┼──────┼──────┼─────────────┼──────┤      4 rows = 512 KB
 │      │      │      │ CTO         │      │      = exactly 1 block
 ├──────┼──────┼──────┼─────────────┼──────┤
 │      │      │      │ CEO         │      │
 └──────┴──────┴──────┴─────────────┴──────┘
```

(Extra) These sizes are made large to keep the maths easy. In real life, disk sectors are usually 512 bytes or 4 KB, and database pages are usually 4 to 16 KB. The idea is what matters: **the database reads whole blocks, and the fewer blocks it reads, the faster the query.**

**The key idea for the whole lesson:** disk reads are slow, so every database design trick is really about **reducing the number of blocks read from disk** (for reads) or **making disk writes cheaper** (for writes).

---

## 2. Row-Oriented (SQL) vs Column-Oriented (Columnar) Storage

### 2.1 SQL / Relational DBs store data row by row
A relational database (MySQL, PostgreSQL) stores **each complete row together** on disk. All the columns of employee 1 sit next to each other, then all the columns of employee 2, and so on.

```
 Row-wise storage on disk:
 Block 1: [Emp1: id, name, location, designation, salary][Emp2: ...][Emp3: ...][Emp4: ...]
 Block 2: [Emp5: ...][Emp6: ...][Emp7: ...][Emp8: ...]
```

- **Queries that need a full row are fast.** For example, "show me the full profile of employee 42" finds one block and gets everything at once.
- **Queries that need one column across all rows are slow.** To read only the `salary` column, the database must still read every block, because each salary sits inside a full row.

```
  Row query (good):        --> --> --> -->      read across one row
  Column query (bad):      |  read down one column, but must touch EVERY block
```

### 2.2 Queries that only need one column
The instructor gave these examples. Each one looks at just **one column across many rows**:
- Orders where `status == cancelled`
- Logs where `type == error` in a given time frame
- Employees where `salary > 50k`

### 2.3 Columnar databases store data column by column
A **columnar database** stores **all values of one column together**. All salaries are side by side, all types are side by side, and so on.

```
 Column-wise storage on disk:
 "type" column:    [error, info, error, warn, info, ...]     <- one place
 "salary" column:  [40k, 75k, 52k, 30k, 90k, ...]            <- another place
 "status" column:  [done, cancelled, done, ...]              <- another place
```

Now "salary > 50k" reads **only the salary column**, which is a tiny fraction of the table.

**Examples of columnar databases:** Snowflake, Amazon Redshift, Google BigQuery, ClickHouse.

### 2.4 Why do we need columnar DBs when we already have relational DBs? (Your note)
- **Reading over rows** makes **transactional (Tx) queries** efficient.
- **Reading over columns** makes **analytical queries** efficient.

```
 Relational / SQL  -->  Transactional queries   (OLTP)
                        "Place this order", "Update this user's address"
                        Touch a FEW full rows, many times per second

 Columnar DB       -->  Analytical queries      (OLAP)
                        "Total revenue per city last year", "Average salary by role"
                        Touch a FEW columns across MILLIONS of rows
```

(Extra) Interviewers often use the terms **OLTP** (Online Transaction Processing) and **OLAP** (Online Analytical Processing). OLTP is the app's day-to-day work. OLAP is reporting and business analysis. A common real setup is: the app writes to MySQL/PostgreSQL (OLTP), and data is copied every hour or day into Snowflake/BigQuery (OLAP) for reports.

| | Row-oriented (SQL) | Column-oriented (Columnar) |
|---|---|---|
| Stores together | All columns of one row | All values of one column |
| Best for | Transactional queries (read/write full rows) | Analytical queries (aggregate a few columns) |
| Insert/update one row | Fast | Slower (the row is spread across many columns) |
| Compression | Lower | Much higher (see section 11) |
| Examples | MySQL, PostgreSQL | Snowflake, Redshift, BigQuery, ClickHouse |

---

## 3. Why Searching Without an Index Is Slow

### The example
- **10,000 users** (rows) in the table.
- 1 block holds 4 rows.
- So the table takes **10,000 / 4 = 2,500 blocks** on disk.

```
 find user "Emp 9732"  (no index)

 Disk: [B1][B2][B3][B4] ........................... [B2500]
        ^    ^    ^    ^                                ^
        read read read read  ......................... read
```

The rows are not in any helpful order for the search, so the database has to read block after block until it finds the user. In the worst case, it reads **all 2,500 blocks**. This is called a **full table scan**, and it is very slow on large tables.

---

## 4. Indexing

### In simple words
An **index** is like the index at the back of a textbook. Instead of reading every page to find "B-Tree," you look in the small index, which says "page 214," and you jump straight there.

A database index is a **small, separate, sorted table** that stores a key (like the employee ID) and a pointer to the block where that row lives.

### 4.1 The index table
```
   INDEX TABLE (small, sorted)                 HARD DISK (2,500 data blocks)
 ┌──────────┬─────────────────┐
 │ Emp 1    │ -> Block 1      │ ───────────────> [Block 1: Emp1..Emp4]
 │ Emp 5    │ -> Block 2      │ ───────────────> [Block 2: Emp5..Emp8]
 │ Emp 9    │ -> Block 3      │ ───────────────> [Block 3: Emp9..Emp12]
 │ Emp 13   │ -> Block 4      │ ───────────────> [Block 4: Emp13..Emp16]
 │ ...      │ ...             │
 └──────────┴─────────────────┘
   one entry per data block = 2,500 entries
```

Notice that the index has **one entry per block** (Emp1, Emp5, Emp9, Emp13...), not one per row, because each block holds 4 rows.

### 4.2 How many blocks does a search read now?
Using the instructor's numbers:
- Each index entry = **10 KB** (exaggerated to keep the maths simple).
- 2,500 entries x 10 KB = **25,000 KB**.
- 25,000 KB / 512 KB per block = about **50 blocks** for the whole index.
- To find one user: read the index (up to 50 blocks) + read 1 data block = **51 blocks**.

```
 Without index:  up to 2,500 blocks read
 With index:     50 (index) + 1 (data) = 51 blocks read      ~50x fewer
```

### 4.3 Indexing helps reads but hurts writes (Your note)
- **Indexing is only beneficial when reads are much more than writes (R >>> W).**
- **For writes, you get extra overhead.** When you insert a new row, the database must add the row to a data block **and** also update the index. If a table has 5 indexes, one insert means 1 data write plus 5 index updates.

```
 INSERT new employee
      |
      ├──> write row into a data block          (1 write)
      └──> update index table(s), keep sorted   (+1 write per index)
```

(Extra) Indexes also use extra disk space. So in an interview, never say "just add an index on every column." Add indexes on the columns you **search, filter, join or sort by often**.

### 4.4 Caching vs Indexing (Your note)
These two are often confused, because both make reads faster, but they work at different places.

| | Caching | Indexing |
|---|---|---|
| Where it lives | Usually outside the DB, in memory (for example Redis) | Inside the database |
| What it stores | A **precomputed result**, ready to return | A sorted map from key to location on disk |
| Best for | **Static data** that **changes rarely**, read again and again | **Query optimisation** for any query on that column |
| Freshness | Can become stale, so needs expiry or invalidation | Always up to date (the DB updates it on every write) |
| Analogy | Keeping today's popular dish already cooked at the counter | A well-organised recipe book with a good index |

**Interview tip:** say *"Indexing makes the database itself find data faster. Caching avoids going to the database at all for hot, rarely changing data. I would usually use both."*

---

## 5. Multi-Level Indexing and B-Trees

### 5.1 The problem: the index itself got big
In section 4, the index was 50 blocks. With millions of rows, the index can be thousands of blocks, and scanning it becomes slow too.

### 5.2 The solution: an index on top of the index
Create a **smaller, second-level index** that points into the first-level index. This is **multi-level indexing**.

```
  LEVEL 2 INDEX         LEVEL 1 INDEX TABLE             HARD DISK
  (very small)          (one entry per data block)
 ┌───────┬────┐        ┌────────────┐
 │  1    │  ──┼──────> │ 1 ... 50   │ ──────────────> [data blocks]
 ├───────┼────┤        ├────────────┤
 │  51   │  ──┼──────> │ 51 ... 100 │ ──────────────> [data blocks]
 ├───────┼────┤        ├────────────┤
 │  101  │  ──┼──────> │ 101 ... 150│ ──────────────> [data blocks]
 └───────┴────┘        ├────────────┤
                       │ 151 ... 200│
                       └────────────┘
```

To find employee 57: look at the small level-2 index ("51 to 100 is over there"), jump to that one block of the level-1 index, then jump to the one data block.

(Extra) Using the lecture's numbers: the 50 index blocks need only 50 entries x 10 KB = 500 KB on top, which fits in **1 block**. So the search becomes **1 + 1 + 1 = 3 block reads** instead of 51, or 2,500 without any index.

### 5.3 Keep stacking levels: this is a B-Tree
If you keep adding levels until the top level is just one block, you get a tree shape. This is the idea behind the **B-Tree**.

```
                         [  root node  ]                  <- 1 block (often kept in RAM)
                        /       |       \
             [  node  ]     [  node  ]     [  node  ]     <- each node = 1 disk block
            /  |   |  \    ...
     [leaf][leaf][leaf][leaf] ............................ <- leaves point to data on disk
         |
         v
     the actual row
```

- **Each node fits in one disk block**, and each node has **many children** (often hundreds), not just two like a normal binary tree. That makes the tree very short and wide.
- A search starts at the top and goes down one level at a time, reading **one block per level**.
- Even with millions or billions of rows, the tree is usually only **3 to 4 levels deep**, so a search needs only about 3 to 4 disk reads.

(Extra) Most real databases (MySQL InnoDB, PostgreSQL) use a variant called the **B+ Tree**. In a B+ Tree, all the real data pointers are kept in the leaves, and the leaves are linked to each other in order. This makes **range queries** (for example "salary between 40k and 60k") very fast, because you find the start and then walk along the linked leaves.

### 5.4 B-Trees are made for read-heavy work
- B-Trees are used for **indexing** in databases like **MongoDB** and **SQLite** (and MySQL, PostgreSQL).
- They shine in **read-heavy operations**, where data is read far more often than it is written.

**Interview tip:** *"A B-Tree index turns a full scan of thousands of blocks into a few block reads, because each level reads one block and the tree stays only 3 to 4 levels deep."*

---

## 6. MongoDB

### In simple words
MongoDB is a popular **NoSQL document database**. Instead of tables with fixed columns, it stores **documents**, which look like JSON objects. Each document can have its own shape.

```json
{
  "_id": 101,
  "name": "Rahul",
  "skills": ["Java", "Go"],
  "address": { "city": "Bangalore", "pin": 560001 }
}
```

### Key properties (from the whiteboard)

| Property | MongoDB |
|---|---|
| **Indexing** | Uses **B-Trees** |
| **Good at** | **Read-heavy operations** |
| **Data model** | **BSON**: a **binary encoded serialisation of JSON**. Data is stored as `{ key: value }` pairs |
| **Schema flexibility** | **Flexible.** Documents in the same collection can have different fields |
| **Scalability** | **Horizontal scaling** using **sharding** |
| **Availability / Consistency** | Instructor wrote: **Availability (AP)**. See the note below |

### BSON, explained
- **JSON** is text, easy for humans to read but larger and slower to process.
- **BSON** ("Binary JSON") stores the same `{key: value}` data in a **binary** form. This is the same idea we saw with gRPC and Protobuf: binary is more compact and quicker for the machine to read. BSON also supports extra data types, such as dates and binary data, that plain JSON does not have.

### Schema flexibility
In SQL, adding a new column means changing the table for every row (a "migration"). In MongoDB, you just start saving documents with the new field. This is very useful when your data shape changes often, such as product catalogues where a phone and a shirt have completely different attributes.

### Horizontal scaling and sharding
**Horizontal scaling** means adding **more machines**, instead of buying one bigger machine (vertical scaling). MongoDB does this with **sharding**: the data is split by a **shard key** (for example `userId`), and each shard holds only part of the data.

```
                    ┌──────────────────┐
  App ────────────> │  Router (mongos) │   decides which shard has the data
                    └───┬──────┬──────┬┘
                        v      v      v
                  [Shard 1] [Shard 2] [Shard 3]
                  users     users     users
                  A - H     I - P     Q - Z
```

**Your notes on sharding:**
- **The sole purpose of shards is efficient queries.** Each shard holds less data, so a query that goes to one shard searches a much smaller set of data and finishes faster.
- **It's just that sharding leads to scalability.** Because the data and the work are spread out, the system as a whole can grow.
- **Physical sharding is on multiple instances.** The shards live on separate machines (database instances). (Extra) This is different from **logical partitioning**, where a table is split into parts but all parts still sit on the same machine.

(Extra) In interviews, sharding is usually described as a way to **scale storage and write throughput beyond one machine**, and faster queries is part of that same benefit. A good one-liner that combines both views: *"Sharding splits data across machines, so each machine handles less data and fewer requests, which makes queries faster and lets the system scale horizontally."* Also mention that choosing a **bad shard key** (for example one that sends all new data to one shard) creates a "hot shard" and ruins the benefit.

### A note on MongoDB and CAP (Extra, please check)
The instructor wrote **AP** (availability over consistency). Be careful in interviews: many references and MongoDB's own default setup lean towards **CP**. Each replica set has **one primary** that accepts writes. If the primary fails, writes stop for a few seconds while a new primary is elected, which means it gives up availability to stay consistent. You can tune MongoDB towards availability (for example reading from secondaries, which may return slightly old data). A safe interview answer: *"MongoDB is tunable. By default it behaves closer to CP, but reads can be relaxed for higher availability."*

---

## 7. The Write-Heavy Problem and LSM Trees

### 7.1 Why B-Trees struggle with writes
- **B-Tree is great for read-heavy work and indexing.**
- **But writes are a challenge.** Every new write has to find the right place in the tree and update blocks at **every level** that changes, and those blocks are in random places on the disk. Random disk writes are slow.

```
   [ root ]      <- may need update
   [ node ]      <- may need update
   [ node ]      <- may need update
   [ leaf ]      <- needs update
   ( data )      <- needs update
   Many scattered disk writes for ONE insert
```

### 7.2 Systems where writes are much more than reads (Write >> Read)
- **Real-time analytics** (for example counting clicks or views every second)
- **IoT devices** (thousands of sensors sending readings constantly)
- **Logging** (every server writes log lines all the time)

For these, we need **super fast writes**.

### 7.3 Idea 1: write to RAM first, flush to disk later
```
 User ──write──> RAM ──(flush in batches)──> Hard Disk
          ^
          └── "done!" reply comes back fast, because RAM is fast
```
Writing to RAM is extremely fast, and later the database **flushes** (saves) a big batch to disk in one go.

**The problem:** RAM is lost if the machine crashes. Any writes that were only in RAM would disappear.

### 7.4 Idea 2: WAL (Write-Ahead Log) to stay safe
Before (or while) writing to RAM, the database also **appends** the write to a log file on disk, called the **WAL (Write-Ahead Log)**.

```
                ┌──────> RAM (MemTable)  ── fast, for serving data
 User ──write ──┤
                └──────> WAL on disk     ── APPEND only, for crash safety
```

- **Append** means "add to the end of the file." The disk never has to jump around; it just keeps writing at the end, like writing in a diary line after line. This **sequential** writing is very fast, even on a hard disk.
- If the machine crashes, on restart the database **replays the WAL** to rebuild what was in RAM. Nothing is lost.

### 7.5 Putting it together: the LSM Tree (Log-Structured Merge Tree)
```
                         WRITE PATH
 User ──> ┌─────────────────────────┐
          │ 1. Append to log file   │  (WAL on disk, for safety)
          │ 2. Insert into MemTable │  (in RAM, kept sorted)
          └────────────┬────────────┘
                       │ when MemTable is full: flush as a batch
                       v
          ┌─────────────────────────┐
          │ SSTable  (newest)       │  sorted, written once, never changed
          │ SSTable                 │
          │ SSTable  (oldest)       │  on hard disk
          └────────────┬────────────┘
                       │ in the background
                       v
             MERGE (compaction): combine small SSTables into bigger ones
```

Here are the parts, explained one by one:
- **MemTable:** an in-memory (RAM) table that collects incoming writes as a **batch** and keeps them **sorted** by key.
- **Log file (WAL):** the append-only file on disk that protects the MemTable from crashes.
- **SSTable (Sorted String Table):** when the MemTable is full, it is written to disk **in one go** as a sorted, read-only file called an SSTable. Because it is written as one big sequential chunk, it is fast.
- **Merge:** over time there are many SSTables. In the background, the database **merges** them into fewer, bigger sorted files. This is the "Merge" in Log-Structured **Merge** Tree.

### 7.6 (Extra) How reads work in an LSM Tree
Reads are the weak point, so interviewers like to ask about them.
1. Check the **MemTable** first (newest data).
2. If not found, check the **SSTables from newest to oldest**.
3. To avoid opening every SSTable, each one has a **Bloom filter**, a tiny structure that can say "this key is **definitely not** in this file," so most files are skipped.

Other things worth knowing:
- **Compaction** (the merge step) also throws away old versions of a key and deleted data, which keeps reads from slowing down.
- **Deletes** are written as a special marker called a **tombstone**, which is cleaned up later during compaction.
- **Trade-off:** compaction uses CPU and disk in the background, and the same data gets rewritten several times (called **write amplification**).

---

## 8. B-Tree vs LSM Tree

```
 B-Trees    ──>  READS   ──>  Indexing, read-heavy operations
 ─────────────────────────────────────────────────────────────
 LSM Trees  ──>  WRITES  ──>  Write-heavy operations
```

| | B-Tree | LSM Tree |
|---|---|---|
| Optimised for | **Reads** | **Writes** |
| How writes happen | Update the tree in place (random disk writes) | Append to log + RAM, flush in sorted batches (sequential writes) |
| Read cost | Low and predictable (3 to 4 block reads) | Higher (may check MemTable and several SSTables) |
| Background work | Little | Compaction (merging SSTables) |
| Good for | User profiles, orders, banking, general apps | Logging, IoT, metrics, real-time analytics, messaging |
| Example databases | MongoDB, SQLite, MySQL, PostgreSQL | Cassandra, HBase, ScyllaDB, InfluxDB |

### Databases using LSM Trees (from the whiteboard)
**Cassandra, HBase, ScyllaDB, InfluxDB, DynamoDB**, all chosen for **write-heavy operations**.

(Extra, small correction) Cassandra, HBase, ScyllaDB and InfluxDB do use LSM-style storage (InfluxDB uses its own variant called **TSM**, the Time-Structured Merge tree). DynamoDB is built for very high write throughput, but according to Amazon's own 2022 paper about it, each storage node uses a **B-tree plus a write-ahead log**. Its write scalability mainly comes from splitting data across many partitions. If an interviewer asks, it is safer to list Cassandra, HBase or ScyllaDB as LSM examples.

**Interview tip:** *"If my system is write-heavy, like logging or IoT, I would pick an LSM-based store such as Cassandra, because it turns random writes into fast sequential appends. If it is read-heavy with many lookups, a B-Tree-based database like PostgreSQL or MongoDB fits better."*

---

## 9. InfluxDB: Time Series Database

### In simple words
**InfluxDB** is a **TSDB (Time Series Database)**. A time series is a list of measurements recorded **over time**, like a heart-rate monitor that writes a value every second. In a TSDB, **time is the key dimension**: almost every record has a timestamp, and almost every query asks about time.

```
 time                 | device  | temperature
 ---------------------+---------+------------
 2026-12-16 10:00:00  | sensor1 | 24.1
 2026-12-16 10:00:01  | sensor1 | 24.2
 2026-12-16 10:00:02  | sensor1 | 24.2
 ...                     new rows arrive every second, always at the END
```

### Data model
- **Time is the key dimension.**
- Typical queries are:
  - **In a time range:** "show CPU usage between 2 PM and 3 PM."
  - **Per unit of time:** "average temperature per minute" or "orders per hour."

### Use cases
**Stock trading** (prices every millisecond), **monitoring systems** (CPU, memory, request rates), **logging**, and **IoT** (sensor readings).

### Properties

| Property | InfluxDB |
|---|---|
| Read / write performance | **Very good at writes**, organised around **time** |
| Availability / Consistency | **AP**, availability is more important than consistency (**A > C**) |
| Scalability | **Horizontal** (this line was cut off in the screenshot, please check against the lecture) |

**Why AP makes sense here:** if one sensor reading arrives a little late or a dashboard shows data that is a second old, that is fine. What matters is that the system **never stops accepting new data**.

(Extra) Why a special database for time? New data almost always arrives in time order (appending at the end), old data is rarely changed, and old data is often deleted automatically after some days (**retention policies**) or summarised into hourly or daily averages (**downsampling**). TSDBs are designed around exactly these patterns. Other TSDBs: TimescaleDB, Prometheus.

---

## 10. Graph Databases: Neo4j

### In simple words
Some data is mostly about **relationships**: who follows whom, who is friends with whom, which product was bought together with which. A **graph database** stores this data as a graph, like a map of dots and lines.
- **Nodes** = **entities** (a person, a product, a city).
- **Edges** = **relationships** between them (FOLLOWS, BOUGHT, LIVES_IN).

```
   (Asha) ──FOLLOWS──> (Ravi) <──FOLLOWS── (Meera)
                         ^
                         │ FRIEND_OF
                         │
   (Karan) ──FOLLOWS──> (Neha) <──FOLLOWS── (Ali)
```

### When to use it
- When **relationships are complex**.
- When you need to **traverse paths**, meaning follow a chain of links, such as "friends of my friends who live in Delhi" or "shortest connection between two people" (like LinkedIn's 2nd and 3rd degree connections).

(Extra) Why not just use SQL? In SQL, every "hop" in a relationship becomes a `JOIN`. Three or four hops means several expensive joins over big tables. A graph database stores direct links from each node to its neighbours, so following a link is very cheap, no matter how big the whole graph is.

### Properties

| Property | Graph DB (Neo4j) |
|---|---|
| Consistency vs Availability | **C > A**, it is **CP** |
| Transactions | **ACID** (Atomic, Consistent, Isolated, Durable, the same safety guarantees as SQL databases) |
| Data model | Nodes (entities) and edges (relationships) |
| Examples | **Neo4j**, Amazon **Neptune**, **Dgraph**, **OrientDB** |

(Extra) Common use cases: social networks, recommendation engines ("people who bought this also bought"), fraud detection (spotting rings of linked accounts), and knowledge graphs.

---

## 11. Snowflake and Columnar Compression

### In simple words
**Snowflake** is a cloud **data warehouse**, a database built for **analytics** over huge amounts of data. It is a **columnar** database, so it stores each column separately (as we saw in section 2).

```
 Snowflake stores each column on its own:

   empid      location      designation
   ┌────┐     ┌────────┐    ┌──────────┐
   │ 1  │     │ Blore  │    │ SDE-1    │
   │ 2  │     │ Blore  │    │ SDE-1    │
   │ 3  │     │ Blore  │    │ SDE-2    │
   │ 4  │     │ Delhi  │    │ ...      │
   │ 5  │     │ Delhi  │    │          │
   └────┘     └────────┘    └──────────┘
                   |
                   v
             COMPRESSION
```

### Why columnar data compresses so well (Your note)
**A column often has only a small set of possible values, so there is much less variation inside one column than inside one row.**

A row mixes very different things (a number, a name, a city, a salary), so there is little repetition to squeeze out. A column holds the **same kind** of value again and again, such as the same few cities or the same few job titles, and repetition is exactly what compression loves.

(Extra) Two common tricks, which are probably what "DDDDD" on the whiteboard was showing:
- **Run-length encoding:** instead of storing `Delhi, Delhi, Delhi, Delhi, Delhi`, store `Delhi x 5`.
- **Dictionary encoding:** give each unique value a small number (`Blore = 1`, `Delhi = 2`), then store the small numbers instead of the full text.

```
 Before:  Blore, Blore, Blore, Delhi, Delhi
 RLE:     (Blore x 3), (Delhi x 2)
 Dict:    {1: Blore, 2: Delhi}  ->  1, 1, 1, 2, 2
```

**Why this matters:** smaller data means fewer blocks to read from disk, which means faster analytical queries **and** lower storage cost.

(Extra) Other things worth knowing about Snowflake for interviews: it **separates storage from compute**, so you can scale up the query machines for a heavy report without touching storage, and pay only for the time they run.

---

## 12. (Extra) Choosing the Right Database: Summary

This table pulls the whole lesson together. In an HLD interview, picking a database and **explaining why** is one of the most common steps.

| Need | Good choice | Why |
|---|---|---|
| Transactions, strong consistency, structured data (orders, payments) | MySQL / PostgreSQL | Row storage, B+ Tree indexes, ACID |
| Flexible, changing document shapes, read-heavy (catalogues, profiles) | MongoDB | BSON documents, B-Tree indexes, sharding |
| Very high write volume, always available (messages, activity feeds) | Cassandra / ScyllaDB / HBase | LSM Tree, horizontal scaling, AP |
| Metrics, monitoring, IoT, stock ticks | InfluxDB / TimescaleDB | Time-series model, fast appends, retention |
| Complex relationships, multi-hop traversal | Neo4j / Neptune | Nodes and edges, cheap traversal, ACID |
| Analytics and reports over huge data | Snowflake / BigQuery / Redshift | Columnar storage, compression |
| Hot data read again and again, rarely changes | Redis (cache) | In-memory, precomputed results |

**Interview tip:** start from the **access pattern**: *Is it read-heavy or write-heavy? Do I need full rows or aggregates over columns? Do I need strong consistency or high availability? Is time or relationships the main dimension?* The answers point to the database.

---

## Quick Revision Cheat Sheet
```
DISK           = track (ring) x sector (slice) -> block = smallest read/write unit
                 goal: read FEWER blocks (reads) or write SEQUENTIALLY (writes)
EXAMPLE        = block 512KB, row 128KB -> 4 rows/block; 10k rows -> 2,500 blocks
NO INDEX       = full table scan, up to 2,500 block reads
INDEX TABLE    = sorted key -> block pointer; ~50 index blocks + 1 data = 51 reads
INDEX TRADE    = great when R >>> W; every write also updates the index (overhead)
CACHE vs INDEX = cache: precomputed result, static data, outside DB
                 index: inside DB, query optimisation, always fresh
MULTI-LEVEL    = index on the index -> B-Tree; node = 1 block; 3-4 levels deep
B-TREE         = read-heavy, indexing (MongoDB, SQLite, MySQL, Postgres); writes are costly
ROW vs COLUMN  = row (SQL) -> transactional (OLTP); columnar -> analytical (OLAP)
MONGODB        = BSON (binary JSON), {key:value}, flexible schema, B-Tree,
                 horizontal scaling via sharding; lecture: AP (default is closer to CP, tunable)
SHARDING       = split data across instances -> each query searches less -> scalability
WRITE >> READ  = real-time analytics, IoT, logging
LSM TREE       = write to WAL (append, disk) + MemTable (RAM) -> flush to SSTable
                 (sorted, immutable) -> background merge/compaction
                 reads: MemTable -> SSTables newest->oldest, Bloom filters skip files
LSM DBs        = Cassandra, HBase, ScyllaDB, InfluxDB (DynamoDB: B-tree+WAL per its paper)
INFLUXDB       = time series DB; time is key; ranges & per-unit-time; AP (A > C)
GRAPH DB       = nodes = entities, edges = relationships; traversal; CP, ACID
                 Neo4j, Neptune, Dgraph, OrientDB
SNOWFLAKE      = columnar warehouse; columns have few distinct values -> compress well
                 (run-length, dictionary encoding); storage separate from compute
```

## Likely Interview Questions
1. **Why are database reads from disk slow, and how do databases reduce the cost?**
   The disk reads whole blocks and random access is slow. Indexes (B-Trees) reduce how many blocks are read; caching avoids the disk entirely for hot data.
2. **How does an index speed up a query, and what does it cost?**
   It maps keys to block locations so you read a few blocks instead of scanning all of them. It costs extra storage and extra work on every insert, update and delete.
3. **Why is a B-Tree only 3 to 4 levels deep even for huge tables?**
   Each node fits one disk block and has hundreds of children, so each level multiplies the reach by hundreds.
4. **B-Tree vs LSM Tree: when would you use each?**
   B-Tree for read-heavy workloads with many lookups; LSM Tree for write-heavy workloads like logging, IoT and metrics.
5. **Walk me through a write in an LSM Tree. What happens if the machine crashes?**
   Append to WAL, insert into MemTable, flush to SSTable when full, compact in the background. After a crash, replay the WAL to rebuild the MemTable.
6. **Why are reads slower in an LSM Tree, and how is that improved?**
   A key may be in the MemTable or any SSTable. Bloom filters skip files that cannot contain the key, and compaction reduces the number of files.
7. **Why would you use a columnar database instead of PostgreSQL for analytics?**
   Analytical queries touch a few columns across many rows; columnar storage reads only those columns and compresses them well.
8. **Why does columnar data compress better than row data?**
   Values within one column are similar and repeat often, so run-length and dictionary encoding work very well.
9. **What is the difference between caching and indexing?**
   Caching stores precomputed results (often outside the DB) for rarely changing data; indexing is a DB-level structure for faster queries that stays up to date.
10. **What is sharding and what can go wrong?**
    Splitting data across machines by a shard key, so each machine handles less data and fewer queries. A bad shard key causes hot shards, and queries that span shards become expensive.
11. **Is MongoDB AP or CP?**
    Tunable. With a single primary and majority writes it behaves closer to CP; relaxing read settings trades consistency for availability.
12. **When would you choose a time series database?**
    When data is timestamped and arrives continuously (metrics, IoT, stock prices) and queries are about time ranges and per-minute or per-hour aggregates.
13. **When would you pick a graph database over SQL?**
    When the main questions are about relationships and multi-hop paths (friends of friends, recommendations, fraud rings), which would need many expensive joins in SQL.

---

*Notes on gaps: the InfluxDB "scalability: horizontal" line was cut off at the bottom of the screenshot, and only the end of the Snowflake page was visible, so section 11's opening and the "DDDDD" compression example are my most likely reading and may need a quick check against the lecture. Two places add a correction to what was on the whiteboard: MongoDB's CAP category (section 6) and DynamoDB's storage engine (section 8).*
