# HLD Notes: Day 5: Messaging Queues, PubSub, Kafka

## What this lesson covers

1. Why services need to talk to each other (microservices recap)
2. Synchronous vs asynchronous work
3. Async communication and message queues (including buffering vs throttling vs rate limiting, reliability vs fault tolerance, load balancing vs scalability)
4. Point-to-point (one-to-one) vs Publish-Subscribe (one-to-many)
5. Kafka: what it is and what it is used for
6. Topics
7. Partitions and brokers
8. Replicas
9. Consumer groups
10. Offsets, ordering and persistence
11. How Kafka gets high throughput (zero copy)
12. RabbitMQ, and when to choose it over Kafka
13. Reliability topics for interviews (Extra)

---

## 1. Microservices recap: one request, many services

**In simple words:** In a *microservices* design, a big application is split into small services, and each one does one job. When you place an order on a shopping app, several services have to cooperate, like the billing counter, kitchen and delivery person in a restaurant.

```
                     New Order      +--------------------+
  User ---> | API  | -------------> | Order Mgmt Service |  --> verification
            |Gateway|               +--------------------+      (3 replicas)
                                              |
                                              v
                                    +--------------------+
                                    |  Delivery Service  |  (5 replicas)
                                    +--------------------+
                                      -> Assign delivery partner
                                      -> Manage inventory
```

- The **Order Management Service** receives the new order and verifies it.
- The **Delivery Service** assigns a delivery partner. The instructor also lists managing inventory here.
- A **replica** is an identical copy of a service. More copies let it handle more requests, and if one crashes the others continue.
- Each service can be scaled separately. In the example, Order Management has 3 replicas and Delivery has 5.
- The entry box between the user and the services is unlabelled on the board. I have read it as an API gateway or load balancer, which is the single front door that forwards requests.

The question for this lesson is: **how should the Order service tell the Delivery service about a new order?**

---

## 2. Not everything needs to happen right now

**In simple words:** Some work must finish while the user is waiting. Other work can happen a little later, and the user will not mind.

| System | Must be fast (ASAP) | Can happen later (asynchronously) |
|---|---|---|
| Bank | Transaction | Statement, emailed within 1 hour or a day |
| Uber | Booking and riding | Invoice sent by email |
| Amazon | Placing the order | Delivery |
| YouTube | Watching a video | Uploading and processing a video |

- **Synchronous** means the caller sends a request and waits for the answer. It is like a phone call.
- **Asynchronous** means the caller hands over the work and moves on. It is like sending a letter or a text message.

```
Synchronous:   A --request--> B        A waits ........ B replies

Asynchronous:  A --message--> [ queue ] ......> B picks it up when ready
               A continues immediately
```

**Interview tip:** For each step in your design, ask aloud, "Does the user need this result before we reply?" If the answer is no, make it asynchronous.

---

## 3. Async communication and message queues

### The problem

```
  >>> requests          send msg / request         >>>> too many
  >>> +--------------------+ -----------------> +------------------+
      | Order Mgmt Service |                    | Delivery Service |
      +--------------------+                    +------------------+
```

If the Order service calls the Delivery service directly, three things can go wrong. The Order service has to wait for a reply. A sudden rush of orders can overload the Delivery service. And if the Delivery service is down, the request may be lost.

### The solution: put a message queue in between

```
+--------------------+      +----------------------+      +------------------+
| Order Mgmt Service | ---> |    MESSAGE QUEUE     | ---> | Delivery Service |
+--------------------+      | [m5][m4][m3][m2][m1] |      +------------------+
                            +----------------------+
```

**In simple words:** A *message queue* is like the order-slip rail in a restaurant kitchen. The waiter clips the slip and goes back to customers. The cook picks up slips at a speed they can manage.

### What a message queue gives you

The instructor lists these six benefits. Three of them are easy to mix up in pairs, so each pair is explained separately below.

- **Async communication:** the sender does not wait for the receiver to finish the work.
- **Rate limiting, throttling, buffering:** the queue protects the receiver from being flooded (explained in 3.1).
- **Load balancing:** several copies of a service can share the messages, so no single copy does all the work.
- **Decoupled:** the two services do not need to know each other's address or be online at the same time.
- **Scaling:** you can add more consumers when the queue grows, without changing the producer.
- **Reliability and fault tolerance:** messages are not lost, and the system keeps running when a part fails (explained in 3.2).

### 3.1 Buffering vs Throttling vs Rate Limiting

These three words sound similar, but they do three different jobs. Think of a restaurant on a busy evening.

| Term | Plain meaning | What it does | Example |
|---|---|---|---|
| **Buffering** | Collect and store | If there is more work than the receiver can handle right now, keep the extra work waiting in the queue | 10,000 orders arrive in one minute, and the queue holds them |
| **Throttling** | Control the speed | Ask the worker to process more slowly, so it is not overloaded | The Delivery service takes only 50 messages per second from the queue |
| **Rate limiting** | Put a maximum limit | Do not allow more than a fixed number of requests in a given time; extra requests are rejected or delayed | No more than 100 requests in 1 second |

```
  Many orders arrive                 Buffering: queue stores the extra
  >>>>>>>>>>>>>>>>>>>   --->   [ m9 m8 m7 m6 m5 m4 m3 m2 m1 ]
                                                |
                                  Throttling: worker takes them slowly
                                                v
                                        [ Delivery Service ]

  Rate limiting sits at the entrance:
  Client --> [ max 100 requests / second ] --> over the limit? reject (HTTP 429)
```

**In simple words:**

- **Buffering** is a waiting room. If the doctor is busy, patients sit and wait.
- **Throttling** is the doctor deciding to see patients at a calm, steady speed.
- **Rate limiting** is the clinic saying, "We will only give 100 tokens per day."

How they fit together: the queue provides buffering, the consumer's pace provides throttling, and rate limiting is usually applied at the front door (for example, the API gateway) to stop one user or service from sending too much.

**Interview tip:** Do not use these three words as if they mean the same thing. Say: "The queue buffers the spike, the consumer is throttled to a safe speed, and the API gateway rate limits abusive clients."

### 3.2 Reliability vs Fault Tolerance

| Term | The question it answers | Plain meaning |
|---|---|---|
| **Reliability** | "Will my message be lost?" | Messages must not be lost. Once accepted, a message is kept safely (for example, saved on disk) until it has been processed |
| **Fault tolerance** | "What if something breaks?" | The system keeps working even when a component fails, such as a server or a consumer crashing |

```
  Reliability:        Producer --> [ Queue (stored on disk) ] --> Consumer
                      Consumer is down? The message waits safely. Nothing is lost.

  Fault tolerance:    Consumer 1  X (crashed)
                      Consumer 2  works  --> takes over, system keeps running
                      Consumer 3  works
```

**In simple words:** Reliability is like a post office that never loses your letter. Fault tolerance is like a post office that keeps working even when one counter closes, because other counters take over.

They are related but not identical. A system can be reliable (no message loss) yet stop for a while, and a system can keep running yet drop some messages. A good messaging system aims for both.

### 3.3 Load Balancing vs Scalability

| Term | Plain meaning | When you use it |
|---|---|---|
| **Load balancing** | Share the work fairly among the workers you **already have** | Three Delivery workers exist, and the queue gives each one a fair share of messages |
| **Scalability** | **Add more** workers when you need them | The queue keeps growing, so you start two more Delivery workers |

```
  Load balancing (same workers, fair split)
  [ Queue ] --> Worker 1
            --> Worker 2
            --> Worker 3

  Scalability (add more workers when load grows)
  [ Queue ] --> Worker 1
            --> Worker 2
            --> Worker 3
            --> Worker 4   <-- new
            --> Worker 5   <-- new
```

**In simple words:** Load balancing is the manager dividing today's orders evenly among the cooks on duty. Scalability is the manager calling extra cooks to come in when the restaurant gets very busy.

**Interview tip:** Load balancing makes good use of what you have. Scalability increases how much you can handle. A queue helps with both, because consumers simply pull messages, and adding a consumer needs no change to the producer.

### Trade-offs of using a queue (Extra)

- The queue is one more system to run and monitor.
- Results arrive later, so the data is *eventually consistent*, which means different parts agree after a short delay.
- Messages can be delivered twice or out of order, so consumers must be written to cope with this.
- Debugging is harder because one request now travels through several steps.

**Interview tip:** Do not just say "I will add a queue". Say which problem it solves, for example "to absorb traffic spikes during a sale", and mention the delay it introduces.

---

## 4. Two styles: one-to-one and one-to-many

### Point-to-point (Producer and Consumer): one-to-one

- A **producer** is the service that sends messages.
- A **consumer** is the service that receives and processes them.

```
   Producer                                          Consumer
 (Order Mgmt)  --->  [        Msg Queue        ]  --->  (Delivery Service)
```

Each message is meant to be processed by **one** consumer.

### Publish-Subscribe (PubSub): one-to-many

- A **publisher** announces that something happened.
- **Subscribers** are all the services interested in that announcement.

```
                                              +--> Delivery Service
                                              |
  Order Mgmt    "Order placed"                +--> Notification Service
  Service    ------------------> [ Msg Queue ]|
  (Publisher)                                 +--> Inventory Service
                                              |
                                              +--> Receipt Processor Service
                                                        (Subscribers)
```

**In simple words:** Point-to-point is a letter addressed to one person. PubSub is a newspaper, where every subscriber gets their own copy.

| Point | Point-to-point queue | PubSub |
|---|---|---|
| Communication | One-to-one | One-to-many |
| Who gets a message | One consumer | Every subscriber |
| Adding a new service | Producer may need another queue | New service just subscribes |
| Typical use | Tasks and jobs | Events that many services care about |

(Extra) The board draws "Msg Queue" in both pictures. In real products, the one-to-many behaviour usually has its own name, such as a *topic* or *exchange*.

**Interview tip:** Use a queue for a **command** ("resize this image") and PubSub for an **event** ("order was placed").

---

## 5. Kafka

**In simple words:** Kafka is a very large, durable post office for messages. It runs on many machines, accepts huge volumes of data, stores it on disk, and lets many services read it.

- Kafka is a **distributed messaging system**, also called a **distributed event streaming platform**.
- **Distributed** means it runs on several machines that work together.
- An **event** is a record that something happened. **Streaming** means these events keep flowing continuously.

### What data goes into it

```
  Logs         \       Examples:
  Sensor data   >        - Stock market data
  Events       /         - Social media feed data
                         - IoT device sensor data
```

*IoT* (Internet of Things) means physical devices connected to the internet, such as smart meters.

### Why people choose it

- **High throughput:** *throughput* is how much data is handled per second, and Kafka handles a very large amount.
- **Scalable:** you can add more machines as the load grows.

---

## 6. Topics

### The problem

One application produces very different kinds of messages. If they all go into one queue, every consumer has to dig through messages it does not care about.

```
YouTube upload -> Encode: 1080p, 720p, 480p
               -> Notification
               -> Verification

Amazon         -> Order placed
               -> Notification
               -> Cancellation
```

### The solution

A **topic** is a tag or category of messages. It is like a labelled folder, or a section in a newspaper.

```
  Topic: Encode                    Topic: Notifications
     +--> 1080p                       +--> Sale
     +--> 720p                        +--> Order placed
     +--> 480p                        +--> ...
```

- Producers write a message to a particular topic.
- Consumers subscribe only to the topics they need.
- Even **within one topic** there can be a lot of work that should happen **in parallel** (at the same time), such as encoding 1080p, 720p and 480p together. This leads to partitions.

---

## 7. Partitions and brokers

**In simple words:** A supermarket with one billing counter has one long line. Opening more counters lets many customers be served together. Partitions are those extra counters.

- A **partition** is one slice of a topic. The messages of a topic are divided among its partitions.
- Partitions give **parallelism**, because different consumers can read different partitions at the same time.
- A **broker** is a Kafka server.
- The partitions of a topic are placed on **different brokers**, so the load is spread out.
- A group of brokers working together is called a **cluster** (Extra).

```
                    Topic: Orders
        +---------------+---------------+---------------+
        | Partition 1   | Partition 2   | Partition 3   |
        +---------------+---------------+---------------+
               |               |               |
            Broker 1        Broker 2        Broker 3
```

### How a message chooses its partition (Extra)

- If the message has a **key** (for example `order_id`), Kafka hashes the key to pick the partition. The same key goes to the same partition, as long as the number of partitions does not change.
- If there is no key, messages are spread across partitions.
- A bad key creates a **hot partition**, where one partition gets most of the traffic. For example, using `country` as the key when most users are in one country.

**Interview tip:** Always name your partition key and justify it. A good key spreads load evenly and keeps related messages together.

---

## 8. Replicas

### The problem

If a partition exists on only one broker and that broker dies, the data becomes unavailable or is lost. That broker is a **single point of failure**.

### The solution

Keep **replicas** (copies) of each partition on **different brokers**.

### The instructor's cluster diagram

T means Topic, P means Partition, R means Replica. So "TA P3 R1" is replica 1 of Topic A, Partition 3.

```
                       KAFKA (Distributed Messaging System)
            +--------------------------------------------------------+
            |  Broker 1                     Broker 2                 |
            |  [Topic A Part 1]             [Topic A Part 3]         |
            |  [Topic B Part 3]             [Topic C Part 1]         |
            |  [TA P3 R1]                   [TA P1 R1]               |
            |                                                        |
Producer -> |  Broker 3                     Broker 4                 | -> Consumer
            |  [Topic A Part 2]             [Topic B Part 2]         |
            |  [TB P3 R1]                   [TB P3 R2]               |
            |  [TA P1 R2]                   [TA P3 R2]               |
            |                                                        |
            |  Broker 5                                              |
            |  [Topic B Part 1]   [TB P3 R3]                         |
            +--------------------------------------------------------+
```

Things to notice:

- Partitions of one topic are on different brokers (Topic A is on brokers 1, 3 and 2).
- A replica is never on the same broker as its original.
- Only some replicas are drawn, to keep the picture readable. In practice, the replication factor is set per topic and applies to all its partitions.

### Summary written by the instructor

```
  Categories  ->  Topics
  Servers     ->  Brokers
  Topic       ->  Partitions  ->  Parallelism          (on different brokers)
                      |
                      v
                  Replicas    ->  Avoid single point of failure
                                                       (on different brokers)
```

### Leader and follower (Extra)

```
  Producer --write--> [ Leader copy ]  (Broker 1)
                           |  followers copy from the leader
                  +--------+--------+
                  v                 v
            [ Follower ]      [ Follower ]
             (Broker 2)        (Broker 3)

  Broker 1 dies -> one up-to-date follower becomes the new leader
```

- Each partition has one **leader** that handles writes, and **followers** that copy it. Reads normally go to the leader too.
- **Replication factor** is the total number of copies, including the leader. A value of 3 is common.
- **ISR (in-sync replicas)** are the copies that are caught up with the leader.
- The producer chooses how much confirmation it wants, using `acks`:

| Setting | Meaning | Trade-off |
|---|---|---|
| `acks=0` | Do not wait for any confirmation | Fastest, can lose data |
| `acks=1` | Leader has written it | Loses data if leader dies before followers copy |
| `acks=all` | All in-sync replicas have it | Safest, a bit slower |

- For important data such as payments, a common setup is replication factor 3, `acks=all` and `min.insync.replicas=2`.
- Older Kafka used **ZooKeeper** to manage the cluster. Newer Kafka (4.0 onwards) uses its own built-in method called **KRaft**.

---

## 9. Consumer groups

### The problem

The topic "Delivery" receives many messages (Deliver A, Deliver B, Deliver C). Two kinds of services listen to it, and each service runs several copies. Who should process what?

```
                Topic: Delivery
            +-------------------+       +--> Delivery Service     [1][2][3]
  msgs ---> | Deliver A         |       |
  msgs ---> | Deliver B         | ------+--> Notification Service [1][2][3]
  msgs ---> | Deliver C         |       |
            +-------------------+       +--> ...
```

We do **not** want all 3 copies of the Delivery Service to deliver the same order. But we **do** want both the Delivery Service and the Notification Service to hear about it.

### The solution: consumer group

```
   +---------- Delivery Service (one Consumer Group) ----------+
   |           +--> [instance 1]  gets Deliver A               |
   |  topic ---+--> [instance 2]  gets Deliver B               |
   |           +--> [instance 3]  gets Deliver C               |
   +-----------------------------------------------------------+
```

- A **consumer group** is a set of consumers listening to the same topic and sharing the work. Here, they are the copies of one service.
- **Inside a group**, each message is handled by one consumer. This behaves like a queue.
- **Across groups**, every group receives all the messages. This behaves like PubSub.

### Partitions and consumers (Extra, very commonly asked)

Kafka shares work by giving each **partition** to exactly one consumer in a group.

```
3 partitions, 2 consumers      3 partitions, 3 consumers    3 partitions, 4 consumers
  P1 --> C1                      P1 --> C1                    P1 --> C1
  P2 --> C1                      P2 --> C2                    P2 --> C2
  P3 --> C2                      P3 --> C3                    P3 --> C3
                                                              C4 is idle
```

- The number of partitions is therefore the **maximum parallelism** of a group.
- When a consumer joins or leaves, partitions are reassigned. This is called **rebalancing**, and it can briefly pause processing.
- **Consumer lag** is how far consumers are behind the newest message. It is the main health signal to monitor.
- Newer Kafka versions also offer *share groups*, which allow several consumers to share one partition. The classic rule above is what interviewers usually expect.

**Interview tip:** If asked "consumers are too slow, what do you do?", say: add consumers up to the number of partitions, then increase partitions, then make each consumer's processing faster.

---

## 10. Offsets, ordering and persistence

```
   Partition (new messages are added at the end)

   ---> [ 1 ][ 2 ][ 3 ][ 4 ][ 5 ][ 6 ][ 7 ][ 8 ] --->
                          ^
                       offset 4          Order: FIFO
```

- An **offset** is the position number of a message inside a partition. It is like a page number used as a bookmark.
- **FIFO** (First In, First Out) means messages are read in the order they were written.
- Ordering is guaranteed **only within one partition**, not across the whole topic. (Extra)
- The consumer group saves (**commits**) its offset. After a crash, it continues from the last saved position. (Extra)
- (Extra) Real Kafka offsets start at 0. The board starts from 1 to keep it simple.

### Persistence: stored on disk

- **Persistence** means messages are written to **disk**, so they survive a restart.
- (Extra) Reading a message does not delete it. Kafka keeps it for a set *retention* period (7 days by default), or up to a size limit.
- (Extra) Because messages stay, a consumer can move its offset back and **replay** old messages, for example after fixing a bug.

**Interview tip:** If you need order for one user or one order, use its ID as the partition key.

---

## 11. How is Kafka fast if it uses disk?

The instructor highlights **high throughput**, **scalable** and **zero copy transfer**.

### Normal transfer

To send data, an application usually reads it from disk into the operating system's memory (**kernel buffer**), copies it into the application's own memory (**user buffer**), and then copies it back to the operating system to send it.

```
  Disk --> Kernel Buffer --> User Buffer --> Kernel (socket) Buffer --> Network
                             (extra trip)
```

### Zero copy transfer

Kafka does not need to change the message, so it asks the operating system to send it straight to the network and **skips the user buffer**.

```
  Disk --> Kernel Buffer ------------------------------------------> Network
                              (user buffer skipped)
```

**In simple words:** Instead of carrying a parcel from the warehouse to your office and then to the courier, you ask the warehouse to hand it to the courier directly.

"Zero copy" does not mean no copying at all. It means no unnecessary copies through the application.

### Other reasons (Extra)

- **Sequential writes:** messages are only added at the end of a file, which is much faster than jumping around the disk.
- **Page cache:** the operating system keeps recent data in memory, so many reads never touch the disk.
- **Batching:** many messages are sent together, like one truck carrying many parcels.
- **Compression:** batches are made smaller before sending.
- **Partitions:** work is spread across many brokers and consumers.
- When network encryption (TLS) is turned on, the zero copy shortcut generally cannot be used.

**Interview tip:** The expected answer to "why is Kafka fast?" is: sequential disk writes, page cache, zero copy, batching and partitioning.

---

## 12. RabbitMQ, and how it compares with Kafka

The instructor notes that RabbitMQ is suited for:

- **One-to-one communication**
- Cases where **messages need complex routing** (the board says "msgs are complex, routing", which I have read this way)

(Extra) **Routing** means deciding which queue a message should go to, based on rules. RabbitMQ does this with an **exchange**, which works like a sorting desk at a post office.

```
                              +--> [ Queue: email ] --> Consumer
  Producer --> [ Exchange ] --+--> [ Queue: sms   ] --> Consumer
               (routing rules)+--> [ Queue: audit ] --> Consumer
```

RabbitMQ can also do one-to-many (using a *fanout* exchange), so it is not limited to one-to-one.

### Comparison (Extra)

| Point | Kafka | RabbitMQ (classic queues) |
|---|---|---|
| Main idea | Stored log of events | Smart message broker with queues |
| How consumers get data | Consumer pulls | Broker usually pushes |
| After consumption | Message stays until retention ends | Removed once acknowledged |
| Replay old messages | Yes | No (RabbitMQ "streams" can) |
| Throughput | Very high | Good, usually lower |
| Routing | Simple (topic and key) | Rich and flexible |
| Ordering | Within a partition | Within a queue, can break with many consumers or retries |
| Typical use | Logs, analytics, event streaming | Background tasks, complex routing |

(Extra) **Amazon SQS** is a fully managed queue and **Amazon SNS** is a managed PubSub service. They are good choices when you do not want to run servers yourself.

**Interview tip:** Choose Kafka for huge event streams that many services read or replay. Choose RabbitMQ or SQS for task queues where each job is done once and then forgotten.

---

## 13. Reliability topics interviewers ask about (Extra)

This whole section is not from the screenshots.

### Delivery guarantees

| Guarantee | Meaning | Risk |
|---|---|---|
| At most once | Commit first, then process | Message can be lost |
| At least once | Process first, then commit | Message can be repeated |
| Exactly once | Effect happens one time | Harder; Kafka supports it with idempotent producers and transactions, mainly within Kafka |

### Idempotency

*Idempotent* means doing something twice has the same result as doing it once. With "at least once" delivery, consumers should be idempotent.

```
  msg (payment_id = 77) --> Consumer --> already processed 77?
                                          yes -> skip
                                          no  -> charge, then record 77
```

### Retries and Dead Letter Queue

A **Dead Letter Queue (DLQ)** is a separate place for messages that keep failing, so that one bad message does not block the others.

```
  [Main queue] --> Consumer --fails--> retry (with increasing delay)
                                          |
                                          | still failing after N tries
                                          v
                                   [Dead Letter Queue] --> inspect and fix
```

### Backpressure

If producers are faster than consumers for a long time, the queue keeps growing. A queue handles short spikes, not a permanent shortage of capacity. Add consumers or slow the producers.

---

## Quick Revision Cheat Sheet

```
SYNC        : caller waits. ASYNC: caller hands over work and moves on.
QUEUE       : async, buffering/throttling, load balancing, decoupling,
              scaling, reliability and fault tolerance.
BUFFERING   : store extra work in the queue (jama karna).
THROTTLING  : control the speed of the worker (slow it down).
RATE LIMIT  : hard maximum, e.g. 100 requests per second.
RELIABILITY : messages must not be lost.
FAULT TOL.  : system keeps running when a component fails.
LOAD BAL.   : share work among existing workers.
SCALABILITY : add more workers when needed.
P2P         : one-to-one. Producer -> Queue -> Consumer.
PUBSUB      : one-to-many. Publisher -> many Subscribers.
KAFKA       : distributed messaging / event streaming platform.
              Logs, sensor data, events. High throughput, scalable.
TOPIC       : category of messages.
PARTITION   : slice of a topic; gives parallelism.
BROKER      : Kafka server.
REPLICA     : copy on a different broker; no single point of failure.
LEADER      : handles writes; followers copy it.
CONS. GROUP : shares work. One partition -> one consumer in a group.
              Different groups each get all messages.
OFFSET      : position in a partition. Order only within a partition.
PERSISTENCE : on disk; kept for retention period; can replay.
WHY FAST    : sequential writes, page cache, zero copy, batching, partitions.
ZERO COPY   : Disk -> Kernel buffer -> Network (skip user buffer).
RABBITMQ    : one-to-one, complex routing, task queues.
SAFETY      : at-least-once + idempotent consumer + retries + DLQ.
```

---

## Likely Interview Questions

1. **Why use a message queue instead of a direct call?** To decouple services, absorb spikes and avoid losing work when the receiver is down.
2. **When should you not use a queue?** When the user needs the answer immediately, such as checking a password.
3. **Buffering vs throttling vs rate limiting?** Buffering stores extra work in the queue, throttling slows the worker to a safe speed, and rate limiting sets a hard maximum (for example 100 requests per second) and rejects the rest.
4. **Reliability vs fault tolerance?** Reliability means messages are not lost; fault tolerance means the system keeps running when a component fails.
5. **Load balancing vs scalability?** Load balancing shares work among the existing workers; scalability adds more workers when the load grows.
6. **Queue vs PubSub?** In a queue one consumer handles each message; in PubSub every subscriber gets it.
7. **What are a topic, partition and broker?** A category, a slice of that category, and a Kafka server.
8. **How does Kafka scale?** Add partitions and brokers, and add consumers to the group.
9. **How do you keep messages in order?** Use the same partition key, since order holds only within a partition.
10. **What if there are more consumers than partitions?** In a classic consumer group, the extra consumers stay idle.
11. **What happens when a broker fails?** An in-sync follower becomes leader for the affected partitions.
12. **How do you avoid losing messages?** Replication factor 3, `acks=all`, `min.insync.replicas=2`, and commit offsets after processing.
13. **How do you handle duplicate messages?** Make consumers idempotent using a unique message ID.
14. **Why is Kafka fast despite using disk?** Sequential writes, page cache, zero copy, batching and partitions.
15. **Kafka or RabbitMQ?** Kafka for high-volume, replayable event streams; RabbitMQ for task queues and complex routing.
16. **What is consumer lag and how do you fix it?** The backlog of unread messages; add consumers or partitions, or speed up processing.
17. **What is a hot partition?** One partition receiving most of the traffic because of a poor key; choose a key with more variety.
18. **Design order placement for an e-commerce site.** Save the order, publish "order placed", and let delivery, notification, inventory and receipt services consume it in separate groups.

---

**To check against the video:** the screenshots appear to skip page 85 (likely the introduction to topics) and possibly the last page, 92. I covered those parts from the neighbouring screenshots and standard Kafka concepts.
