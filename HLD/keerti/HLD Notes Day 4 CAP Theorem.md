# HLD Notes: Day 4: Replication, Consistency, Availability and CAP Theorem

## What this lesson covers

1. Distributed architecture
2. Redundancy and replication
3. Data inconsistency and synchronization
4. Strong, eventual and Read-Your-Write consistency
5. Functional and non-functional requirements
6. Availability, SLA and the "nines"
7. How to increase availability
8. Network partition
9. CAP theorem
10. Choosing consistency or availability in real systems
11. Latency, throughput and bandwidth
12. Fault, failure, fault tolerance and resiliency

---

## 1. Distributed Architecture

**In simple words:** A **distributed system** is a group of separate machines, connected by a network, that work together and look like one system to the user. Think of a restaurant chain: there are many branches, but the customer sees one brand.

The lecture's examples are:

- **Distributed databases:** data is stored across many machines.
- **Distributed file systems:** files are stored across many machines.
- **Distributed messaging systems:** messages between services are handled by many machines.

```
                    User
                      |
                      v
        +-------- One "system" --------+
        |                              |
        |  [Machine 1]---[Machine 2]   |
        |         \         /          |
        |          [Machine 3]         |
        +------------------------------+
```

**Monolith on many machines.** A **monolith** is one application that holds all features together, such as reports, order management and authentication (login). You can still run copies of it on several machines. Each machine runs the same code.

```
        +------------------------------------+
        | [Reports] [Order Mgmt] [Auth]      |
        |              MONOLITH              |
        +------------------------------------+
              | same code copied to each
       +------+---------+---------+
       v                v         v
   [Server 1]      [Server 2]  [Server 3]
     Code 1          Code 1      Code 1
```

- **Why distribute (Extra):** to handle more traffic, to survive machine failures, and to serve users from nearby locations.
- **The price (Extra):** machines must talk over a network, and networks can be slow or can break. Most of this lesson comes from that fact.

---

## 2. Redundancy and Replication

**In simple words:** **Redundancy** means duplication, that is, keeping an extra copy. Each copy is called a **replica**. It is like keeping a spare key: if you lose one, you can still open the door.

You can replicate **services** (Auth1, Auth2, Auth3) and also **databases**.

```
                      +----- write + read ----> [(DB Replica 1)]
        [Server] -----+----------- read ------> [(DB Replica 2)]
                      +----------- read ------> [(DB Replica 3)]

        Services:  [Auth 1]  [Auth 2]  [Auth 3]
```

- **Reads are usually far more than writes** (Read > Write). The lecture's example is 1 million reads against 10k writes.
- Since reads are heavy, we can **spread reads across replicas**, so no single database is overloaded.
- If one replica fails, the others can still serve requests.

**(Extra) Replication styles**

| Style | How it works | Good | Bad |
|---|---|---|---|
| Single leader | One replica takes all writes and copies them to followers | Simple, no write conflicts | The leader limits write capacity |
| Multi leader | Several replicas take writes | Good for many regions | Two writes can conflict |
| Leaderless | Any replica can take reads and writes | Very available | Needs quorums and conflict handling |

**Interview tip:** Say "The system is read-heavy, so I will add read replicas." Then immediately mention the cost: replicas can lag behind.

---

## 3. Data Inconsistency and Synchronization

**The problem.** All replicas hold `100`. A write changes one replica to `200`. If someone reads from another replica now, they still get `100`.

```
   Before write              After write, before sync

   [(R1)] 100                [(R1)] 200   <- new value
   [(R2)] 100                [(R2)] 100   <- old value
   [(R3)] 100                [(R3)] 100   <- old value
```

The lecture's words for this:

- **Data inconsistency:** different copies show different values.
- **Stale data:** old data that has not been updated yet.
- **Dirty read:** the lecture uses this for reading a wrong or old value.

(Extra) In database theory, "dirty read" has a stricter meaning: reading data written by a transaction that has **not yet committed** (not yet been finally saved). For replica lag, "stale read" is the safer term in an interview.

**The solution is synchronization**, which means copying the new value to all replicas.

```
   write 200 --> [(R1)] 100 -> 200
                    |-------> [(R2)] 100 -> 200
                    +-------> [(R3)] 100 -> 200
```

The big question is **when** to synchronize. The answer gives us the types of consistency.

---

## 4. Types of Consistency

**In simple words:** **Consistency** (here) means that everyone who reads the data sees the same, latest value.

### The bank example

You and Amit share one account with `200 Rs`. The bank keeps the balance on several replicas.

```
              Balance = 200 Rs on every replica

   Me   --- withdraw 200 ---> [(Replica 1)]  says 200, OK
   Amit --- withdraw 200 ---> [(Replica 2)]  still says 200, OK

   Money given out = 400 Rs, money in account = 200 Rs
   Result: the bank loses 200 Rs
```

For money, a stale value is dangerous, so we need strong consistency.

### 4.1 Strong consistency

Data is synchronized to the replicas **before the write is reported as finished**. After that, every read gets the new value.

```
   Client --write--> [(R1)] --sync--> [(R2)], [(R3)]
                       |      <--ack-----------+
   Client <---"done"---+   (only after replicas confirm)
```

The **trade-off is speed**: the user has to wait longer.

### 4.2 Eventual consistency

The write is reported as finished at once, and replicas are updated **asynchronously** (in the background). For a short time they differ, but they **eventually** become the same.

```
   Client --write--> [(R1)]
   Client <--"done"--  |
                       +....later, in background....> [(R2)], [(R3)]
```

Here **speed is more important than consistency**.

### 4.3 Read-Your-Write (RYW) consistency

The user who made a change always sees that change immediately. Other users may see it a little later. For example, after you change your profile photo, you should see the new one even if your friend still sees the old one.

```
   You    --update photo--> [(Leader)] ....later....> [(Follower)]
   You    --read----------> [(Leader)]     sees NEW photo
   Friend --read----------> [(Follower)]   may see OLD photo for a while
```

(Extra) A common way to do this is to send a user's reads to the leader for a short time after that user writes.

| | Strong | Eventual | Read-Your-Write |
|---|---|---|---|
| Who sees the latest value at once | Everyone | No guarantee | The writer |
| Write speed | Slower | Fast | Usually fast |
| Example | Bank balance, payments | Likes, view counts | Editing your own profile |

**(Extra) Quorum.** With `N` replicas, suppose a write must be confirmed by `W` of them and a read asks `R` of them. If `R + W > N`, every read touches at least one replica that has the latest successful write. Example: `N = 3, W = 2, R = 2`. This is the usual way to tune consistency against speed, although edge cases mean it is not a complete guarantee of strong consistency on its own.

```
   N = 3          [R1]    [R2]    [R3]
   Write to 2:     W       W
   Read from 2:            R       R
                           ^ overlap has the new value
```

**Interview tip:** Do not pick one consistency level for the whole system. Pick it per feature.

---

## 5. Functional and Non-Functional Requirements

**In simple words:** **Functional requirements (FR)** are *what* the system does. **Non-functional requirements (NFR)** are *how well* it does it. In a restaurant, serving food is functional; serving it quickly and hygienically is non-functional.

```
                       YouTube
            +-------------+--------------+
            v                            v
   Functional (FR)             Non-Functional (NFR)
   - Upload                    - Consistency (strong / eventual)
   - Download                  - Availability   (Extra)
   - Comment                   - Latency        (Extra)
   - Like                      - Scalability    (Extra)
```

**Interview tip:** Start every design question by listing 3 to 4 FRs and 3 to 4 NFRs, and confirm them with the interviewer. NFRs drive most of your architecture choices.

---

## 6. Availability, SLA and the Nines

**In simple words:** **Availability** means the system is **operational and accessible** when you try to use it. A shop is "available" if its door is open.

As the lecture notes, availability **does not care whether the data or behaviour is correct**. It only cares that you get a response.

**SLA (Service Level Agreement)** is a promise in the contract between a provider and a customer about the level of service. Availability in an SLA is written in **"nines" notation**. (The board also shows "Zoom X" next to the agreement drawing. I read it as a service like Zoom not working, but please check this in the video.)

```
   +-------------+
   |  Agreement  |----> "service must be up 99.9% of the time"  (SLA)
   +-------------+
```

| Name | Uptime | Downtime per year (365 days) |
|---|---|---|
| Two nines | 99% | 87.6 hours |
| Three nines | 99.9% | 8.76 hours |
| Four nines | 99.99% | 52.6 minutes |
| Five nines | 99.999% | 5.26 minutes |
| Six nines | 99.9999% | about 31.5 seconds (Extra) |

Each extra nine cuts downtime by 10 times, and it usually costs much more to achieve.

**(Extra) SLI, SLO, SLA**

- **SLI** (indicator): what you actually measure, for example 99.95% of requests succeeded.
- **SLO** (objective): your internal target, for example 99.9%.
- **SLA** (agreement): the promise to the customer, often with a penalty such as a refund.

**(Extra) Combining components**

```
   In series (all must work):   [A 99.9%] --> [B 99.9%]
   Total = 0.999 x 0.999 = about 99.8%        (gets worse)

   In parallel (one is enough):  +-> [A 99%] -+
                                 +-> [B 99%] -+
   Total = 1 - (0.01 x 0.01) = 99.99%         (gets better)
```

The parallel calculation assumes that the two copies fail independently.

---

## 7. How to Increase Availability

```
                         Users
                           |
                [CDN / nearby locations]      <- geographical distribution
                           |
                    [Load Balancer]           <- spreads traffic
                   /       |       \
              [App 1]   [App 2]   [App 3]     <- redundancy
                           |
                  [(Primary DB)] --> [(Standby DB)]   <- failover

        Around everything: monitoring, testing, maintenance
```

- **Redundancy at various levels:** keep extra copies of servers, databases and other parts, so there is no **single point of failure** (one part whose failure stops everything).
- **Prevention:** use **monitoring** to notice problems early, and **testing and simulation** to find weaknesses before users do. (Extra) Deliberately causing failures to test the system is called **chaos engineering**; Netflix's Chaos Monkey is a well-known tool.
- **Failover mechanisms:** when one component fails, a backup automatically takes over.
- **Scheduled maintenance:** update and repair in a planned way, so problems do not appear suddenly. (Extra) **Rolling updates** change one server at a time, so the system stays up.
- **Load balancing:** a **load balancer** is like a receptionist who sends each customer to a free counter.
- **Geographical distribution:** run in several regions. A **CDN (Content Delivery Network)** keeps copies of content on servers close to users.

**(Extra) Failover types**

| | Active-Passive | Active-Active |
|---|---|---|
| Backup | Waits idle or only syncs | Also serves traffic |
| Switch time | Short gap | Very small gap |
| Complexity | Simpler | Harder, may have data conflicts |

**Interview tip:** Walk through your diagram and ask at each box, "What happens if this dies?" Include the load balancer itself.

---

## 8. Network Partition

**In simple words:** A **network partition** means the machines are alive but **cannot talk to each other**. Two shop branches are open, but the phone line between them is cut.

```
   write 200          link BROKEN
   ------->  [(DB 1)] -----X-----> [(DB 2)]
             100 -> 200            100 (cannot get 200)
                |                    |
              read: 200            read: 100
```

We now have only two choices.

| | Option 1: keep reading from both DBs | Option 2: stop reading from DB 2 |
|---|---|---|
| What users see | DB 2 gives old data | Only the correct data |
| Consistency | No | Yes (strong) |
| Availability | Yes | No (part of the system refuses requests) |

---

## 9. CAP Theorem

**The three properties**

- **C, Consistency:** every read gets the latest write (or an error).
- **A, Availability:** every request to a working node gets a response, though it may not be the latest data.
- **P, Partition tolerance:** the system keeps working even when the network between nodes breaks.

**The popular statement:** in a distributed system you can have **at most 2 of these 3**; all 3 together is impossible. The lecture warns that this is an **oversimplification**.

```
                 Consistency (C)
                      /\
                     /  \
                CA  /    \  CP
                   /      \
   Availability (A)--------Partition tolerance (P)
                       AP
```

**Why CA is not possible in real systems:** network failures will happen, and you cannot choose to switch them off. So a distributed system has to tolerate partitions, and the real question is **"Consistency or Availability?"**

```
              Is there a network partition?
                 /                    \
               No                      Yes
               |                    /       \
        You can have both         CP          AP
              C and A        reject some   answer anyway,
                             requests      maybe stale
```

| Type | Consistency | Availability | Partition tolerance |
|---|---|---|---|
| CP | Yes | No | Yes |
| AP | No | Yes | Yes |
| CA | Yes | Yes | No (not realistic when distributed) |

**You cannot get 100% of both during a partition.** If you keep availability at 100%, consistency is not 100%. If you keep consistency at 100%, availability is not 100%.

```
   Choose AP:  Availability 100%     Consistency  less than 100%
   Choose CP:  Consistency  100%     Availability less than 100%
```

**(Extra) Points that impress interviewers**

- The choice between C and A is forced **only during a partition**.
- Choosing AP does not mean "never consistent". Such systems usually become consistent after the network heals.
- Choosing CP does not mean the whole system goes down. Often only the cut-off part stops answering.
- The "C" in CAP is not the same as the "C" in **ACID** (database transaction rules). In ACID it means the data always follows the database's rules.
- **PACELC** extends CAP: if there is a **P**artition, choose **A** or **C**; **E**lse (normal time), choose **L**atency or **C**onsistency.
- Typical examples: ZooKeeper and etcd lean CP; Cassandra and DynamoDB are commonly described as AP by default. Many databases let you tune this, so say "depending on configuration".

---

## 10. Choosing in Real Systems

| Feature | Consistency | Availability | Choice | Why |
|---|---|---|---|---|
| YouTube comments | No | Yes | AP | A comment appearing a few seconds late is fine |
| Subscription payment | Yes | No | CP | Wrong payment data costs money and trust |
| Instagram feed | No | Yes | AP | A slightly old feed is better than an error |
| ATM | Yes | No | CP | The balance must be correct (see bank example) |
| Google file sharing | Yes | No | CP | Access rights should be correct, so a removed person cannot still open a file (reason is Extra) |

"No" here means "we are ready to give up some of it during a partition", not that it does not matter.

```
   Does stale data cause real harm (money, security, double booking)?
          |                               |
         Yes                             No
          v                               v
         CP                              AP
```

(Extra) Real ATMs sometimes allow small withdrawals while offline, accepting some risk to stay available. In an interview, this shows that the choice is a business decision.

**Interview tip:** Say "For payments I choose consistency, and for comments in the same product I choose availability."

---

## 11. Latency, Throughput and Bandwidth

**Please check this part against the video.** The latency definition is mostly cut off in the screenshot (only "Req" and "Resp" are visible), so I have used the standard definition.

**In simple words:** Think of a highway. **Latency** is how long one car takes to reach the end. **Throughput** is how many cars pass per minute. **Bandwidth** is the maximum number of cars the road can carry.

```
   Client ------- request ------> Server
          <------ response ------
   |<--------- latency --------->|   (total time for the round trip)
```

- **Latency:** the time between sending a request and getting the response, usually in milliseconds.
- **Throughput:** the rate of work done in a given time, for example **Mbps** (megabits per second) or **requests per second**.
- **Bandwidth:** the **maximum possible throughput**.

```
   Pipe capacity  = bandwidth    [==============================]
   Actual flow    = throughput   [==================            ]
```

(Extra) Latency is often reported as **percentiles**. "p99 = 200 ms" means 99% of requests finished within 200 ms. This is more useful than the average, which can hide slow requests.

---

## 12. Fault, Failure, Fault Tolerance and Resiliency

- **Fault:** an error or abnormal behaviour in one part.
- **Failure:** the system stops doing its job. A **fault leads to (causes) a failure**.
- **Fault tolerance:** the system keeps working even when a fault occurs.
- **Resiliency:** the ability to **recover** after something goes wrong.

```
   Fault (one disk breaks)
       |
       +-- not handled --> Failure (users get errors)
       |                        |
       |                        +--> recovery = Resiliency
       |
       +-- handled ------> Fault tolerance (users notice nothing)
```

Analogy: a flat tyre is a fault. A car that cannot move is a failure. Tyres that run even when punctured give fault tolerance. Quickly fitting the spare is resiliency.

(Extra) **Reliability** means the system works **correctly** over time. A system can be available (it replies) but unreliable (the replies are wrong).

---

## Quick Revision Cheat Sheet

```
Distributed system : many machines, one system (DB, file system, messaging)
Redundancy         : duplicate = copy = replica
Why replicas       : reads >> writes, and survive failures
Problem            : stale data / inconsistency  -> synchronize
Strong             : sync BEFORE write finishes; costs speed
Eventual           : sync in background; speed > consistency
RYW                : you always see your own writes
FR / NFR           : what it does / how well it does it
Availability       : up and accessible (not necessarily correct)
SLA                : promised service level, written in nines
Downtime per year  : 99% 87.6h | 99.9% 8.76h | 99.99% 52.6m | 99.999% 5.26m
Raise availability : redundancy, monitoring, testing, failover,
                     maintenance, load balancing, geo distribution/CDN
Partition          : nodes alive but cannot talk
CAP                : during a partition choose C or A
CP                 : payments, ATM, file sharing
AP                 : comments, Instagram feed
Latency            : time per request
Throughput         : work per unit time
Bandwidth          : maximum throughput
Fault -> Failure   : tolerance = keep working; resiliency = recover
```

---

## Likely Interview Questions

1. **Explain CAP theorem.** In a distributed system, when a network partition happens you must choose between consistency and availability.
2. **Why not choose CA?** Partitions cannot be avoided on a real network. CA only makes sense if there is no network split to handle, such as a single node.
3. **Strong vs eventual consistency?** Strong waits for synchronization and is slower; eventual replies first and syncs later.
4. **How would you give Read-Your-Write consistency?** Route the writer's reads to the leader for a while, or only to replicas that have caught up.
5. **Does adding replicas increase write capacity?** Not with a single leader. It mainly scales reads; scaling writes usually needs sharding (splitting data across machines).
6. **How much downtime does 99.99% allow?** About 52.6 minutes per year.
7. **How do you improve availability?** Remove single points of failure with redundancy, failover, load balancing, monitoring and multiple regions.
8. **CP or AP for a ticket booking system?** CP for confirming a seat, to avoid double booking; AP is fine for browsing shows.
9. **Latency vs throughput?** Time for one request against the number of requests handled per second.
10. **Fault vs failure?** A fault is a problem in a part; a failure is the system not delivering its service.
11. **Availability vs reliability?** Available means it responds; reliable means it keeps behaving correctly.
12. **What does `R + W > N` give you?** The read and write sets overlap, so a read reaches at least one replica with the latest successful write.
