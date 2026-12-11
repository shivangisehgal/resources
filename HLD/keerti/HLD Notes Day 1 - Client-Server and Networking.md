# HLD Notes: Day 1: Client-Server Architecture, OSI and TCP/IP Models, TCP vs UDP, TCP Handshakes, HTTP and Its Versions, QUIC, DNS

> A note before we start: these notes are rebuilt from the text notes you shared, not from the original whiteboard screenshots. I have marked content as "(Extra)" where it looks like it was added for interviews and not taught in the lecture. That split is my best guess, so if something marked "(Extra)" was on the whiteboard, or the other way round, please trust the video.

---

## What this lesson covers

1. Client-Server Architecture
2. Network protocols, the OSI model and the TCP/IP model
3. Transport layer: UDP and TCP
4. TCP connection setup: the three-way handshake
5. Reliable data transfer: segments, sequence numbers, ACKs, retransmission
6. Sliding window and flow control
7. Checksums
8. TCP connection termination: the four-way handshake
9. How client-server communication works in code (sockets, IP and port)
10. HTTP: request structure, methods, headers, status codes
11. HTTP versions: 0.9, 1.0, 1.1, 2
12. HTTP/3 and QUIC
13. DNS
14. End-to-end example: what happens when you open a web page

---

## 1. Client-Server Architecture

### In simple words

Think of a restaurant. You (the **client**) ask the waiter for food. The kitchen (the **server**) prepares the food and sends it back. The client asks; the server does the work and replies.

In computing, a **client** is any program that sends a request for something (a web page, some data, a file). A **server** is a program that receives that request, processes it, and sends back a response.

### Example from the lecture: opening Instagram in a browser

```
+-----------+     1. Request homepage      +-------------------+
|  Browser  | ---------------------------> | Instagram Server  |
| (Client)  |                              |                   |
|           | <--------------------------- | 2. Processes the  |
+-----------+     3. Sends back data       |    request        |
     |                                     +-------------------+
     v
4. Browser renders (draws) the page on your screen
```

### Client and server are roles, not machine types

This was an important point in the lecture. A machine is not born a "client" or a "server". Its role depends on which conversation it is in at that moment.

```
+-----------+          +--------------------+          +------------+
|  Browser  | -------> | Application Server | -------> |  Database  |
+-----------+          +--------------------+          +------------+
   Client                    Server
                             Client                       Server
```

- The application server is a **server** when it answers the browser's request.
- The same application server is a **client** when it asks the database for data.

### Interview tip

In a microservices design, say clearly that each service can be both a server and a client. For example, the Order Service is a server for the mobile app, but it is a client of the Payment Service. This shows you understand that "client" and "server" describe the direction of a request, not a fixed type of machine.

---

## 2. Network Protocols, the OSI Model and the TCP/IP Model

### 2.1 What is a protocol?

**In simple words:** a protocol is an agreed set of rules for how two systems talk. It is like the rules of sending a letter through the post office: you write the address in a fixed format, put a stamp in a fixed place, and the post office knows what to do.

Different protocols solve different problems:

- How applications exchange messages (for example HTTP).
- How data travels between two programs on two machines (for example TCP, UDP).
- How packets find their way across many networks (for example IP).
- How bits physically move through cables or radio waves (for example Ethernet, Wi-Fi).

### 2.2 The OSI model (7 layers)

**In simple words:** the OSI model splits the job of networking into 7 layers. Each layer does one job and relies on the layer below it. Think of sending a parcel: you pack the item (top layers), the courier decides the route (middle layers), and the truck physically carries it (bottom layer).

```
+-----+---------------+-------------------------------------+------------------------+
| No. | Layer         | What it does                        | Examples               |
+-----+---------------+-------------------------------------+------------------------+
|  7  | Application   | Defines how apps communicate        | HTTP, DNS, SMTP        |
|  6  | Presentation  | Data format, encoding, encryption   | JSON, TLS (concept)    |
|  5  | Session       | Starts and manages logical sessions | Session management     |
|  4  | Transport     | End-to-end delivery between         | TCP, UDP               |
|     |               | processes (programs)                |                        |
|  3  | Network       | IP addresses and routing            | IP                     |
|  2  | Data Link     | Delivery over one local link        | Ethernet, Wi-Fi frames |
|  1  | Physical      | Actual bits as signals              | Cables, radio          |
+-----+---------------+-------------------------------------+------------------------+
```

A simple way to remember the order from layer 7 down to 1: **"All People Seem To Need Data Processing."**

The OSI model is mainly a **learning model**. The real internet follows the simpler TCP/IP model.

### 2.3 The TCP/IP model (4 layers)

```
        OSI model                     TCP/IP model
+----------------------+
| 7 Application        |
| 6 Presentation       |  ------>  +----------------------+
| 5 Session            |           | Application          |  HTTP, DNS, SMTP
+----------------------+           +----------------------+
| 4 Transport          |  ------>  | Transport            |  TCP, UDP
+----------------------+           +----------------------+
| 3 Network            |  ------>  | Internet             |  IPv4, IPv6
+----------------------+           +----------------------+
| 2 Data Link          |  ------>  | Link                 |  Ethernet, Wi-Fi
| 1 Physical           |           +----------------------+
+----------------------+
```

### 2.4 Application layer vs transport layer (emphasised in the lecture)

- **Application layer** decides **what** is being said. HTTP, for example, defines requests, responses, methods (GET, POST), status codes and headers.
- **Transport layer** decides **how** the bytes get from one program to another. TCP handles reliability, ordering, acknowledgements, resending and speed control. UDP just sends packets with no connection setup.

Analogy: the application layer is the letter you write. The transport layer is the courier service you choose: registered post with tracking (TCP), or a simple postcard with no tracking (UDP).

### Interview tip

Remember this one line: **"HTTP defines what the application says; TCP, UDP or QUIC define how the bytes are carried."** Many interview questions about protocols become easy once you place each protocol in the right layer.

---

## 3. Transport Layer: UDP and TCP

The lecture focused on two transport protocols:

- **TCP**: Transmission Control Protocol
- **UDP**: User Datagram Protocol

### 3.1 UDP (User Datagram Protocol)

**In simple words:** UDP is like throwing postcards into a post box. You do not call the other person first, you do not get a confirmation, and postcards may arrive in a different order or not at all. But it is quick and has very little overhead.

A **datagram** is one independent packet of data sent by UDP.

```
Sender                                   Receiver
  |  Datagram 1  ----------------------->  |
  |  Datagram 2  -------------X  (lost)    |
  |  Datagram 3  ----------------------->  |   No handshake,
  |  Datagram 4  ----------------------->  |   no ACK, no resend
```

**Properties**

- **Connectionless:** UDP does not set up a connection before sending data, so there is no handshake delay.
- **No delivery guarantee:** if a packet is lost, UDP itself does not notice or care.
- **No ordering guarantee:** packets can arrive in any order.
- **No automatic retransmission:** UDP never resends lost data on its own.
- **Low overhead:** the UDP header is only 8 bytes, so very little extra data travels with each packet.
- **Supports broadcast and multicast:** UDP can send one packet to many receivers at once, which TCP cannot do.

**Where UDP is used**

1. **Live audio and video calls:** in a video call, a frame from half a second ago is useless. It is better to show the newest frame than to wait for an old lost one.
2. **Online gaming:** the game needs the latest player position quickly; waiting for every old update would make the game feel laggy.
3. **DNS:** most DNS lookups are one small question and one small answer, so a full connection setup would be wasteful.
4. **Custom real-time protocols:** some apps build their own reliability on top of UDP, choosing only the features they need (QUIC is the famous example, covered in section 12).

**Important nuances**

- UDP is not "always faster". It simply does less work, which gives the application freedom to optimise for low latency.
- Streaming is not the same as UDP. YouTube and Netflix mostly use HTTP over TCP or QUIC, because a few seconds of buffering is fine for recorded video. UDP matters most for **live, two-way** communication.

### 3.2 TCP (Transmission Control Protocol)

**In simple words:** TCP is like a phone call with a careful friend. First you both say "hello" to confirm you can hear each other. Then every sentence is confirmed ("got it"), and if something is missed, it is repeated. Everything arrives, and in the right order.

TCP is a **connection-oriented, reliable, ordered, byte-stream** protocol. "Byte-stream" means TCP sees your data as one long continuous flow of bytes, not as separate messages.

**Properties**

1. **Connection-oriented:** a connection must be set up (the handshake) before any data is sent.
2. **Reliable:** TCP uses acknowledgements (ACKs) and resends data that was lost.
3. **Ordered delivery:** the receiving program always gets the bytes in the same order they were sent.
4. **Error detection:** TCP uses checksums to notice data that was corrupted on the way.
5. **Flow control:** TCP slows down if the receiver cannot keep up.
6. **Congestion control:** TCP slows down if the network itself is overloaded.

**Where TCP is used**

- **Email** (SMTP, IMAP, POP3): a missing or jumbled byte in an email is not acceptable.
- **Web traffic** over HTTP/1.1 and HTTP/2.
- **Database connections** such as MySQL and PostgreSQL.
- **SSH and file transfer**, where every byte must be correct.

### 3.3 TCP vs UDP comparison

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (handshake first) | Connectionless |
| Reliability | Lost data is resent | No built-in guarantee |
| Ordering | Guaranteed | Not guaranteed |
| Retransmission | Yes | No |
| Flow control | Yes | No |
| Congestion control | Yes | Not built in |
| Header size | 20 bytes minimum | 8 bytes |
| Overhead | Higher | Lower |
| Broadcast / multicast | No | Yes |
| Typical uses | Web APIs, email, databases | DNS, gaming, live calls |

### Interview tip

Never say "UDP is faster, so use UDP". Instead, say: "I choose based on what the app needs. If losing data is unacceptable (payments, chat messages, files), I use TCP. If fresh data matters more than complete data (live video, game state), UDP fits better, often with some app-level reliability on top."

---

## 4. TCP Connection Setup: The Three-Way Handshake

### 4.1 Why is a handshake needed?

**The problem:** before sending important data, both sides need to be sure the other side is ready and reachable.

**In simple words:** it is like a phone call opening:
- You: "Hello, can you hear me?"
- Friend: "Yes, I can hear you. Can you hear me?"
- You: "Yes, I can."

Now both people know the line works in **both directions**.

The handshake makes sure that:

1. Both machines agree to open a connection.
2. The path works in both directions.
3. Both sides share their **initial sequence numbers**. A sequence number is a counter that labels each byte, so data can be tracked and put in order later (section 5).

### 4.2 The three steps

```
     Client                                         Server
       |                                              |
       |  1. SYN  (SYN=1, Seq=x)                      |
       | -------------------------------------------> |
       |     "I want to connect. My starting          |
       |      number is x."                           |
       |                                              |
       |  2. SYN-ACK  (SYN=1, ACK=1, Seq=y, Ack=x+1)  |
       | <------------------------------------------- |
       |     "Got your request. I agree. My           |
       |      starting number is y."                  |
       |                                              |
       |  3. ACK  (ACK=1, Seq=x+1, Ack=y+1)           |
       | -------------------------------------------> |
       |     "Got your number too."                   |
       |                                              |
       |========= Connection ESTABLISHED =============|
       |       Application data can now flow          |
```

- **Step 1, SYN (synchronize):** the client starts the conversation and proposes its starting sequence number `x`.
- **Step 2, SYN-ACK:** the server confirms it received the request (`Ack = x+1` means "I got x, I expect x+1 next") and sends its own starting number `y`.
- **Step 3, ACK:** the client confirms it received the server's number (`Ack = y+1`).

### 4.3 Common questions

**What are SYN and ACK?**
They are **flags** (on/off bits) inside the TCP header, not separate application messages.
- `SYN` means "let us synchronize our starting sequence numbers".
- `ACK` means "the acknowledgement number in this packet is valid".

**Why three steps and not two?**
With only two steps, the server would send its starting number but never know if the client received it. The third step confirms that the server's number arrived, so **both** directions are confirmed.

**Is a TCP connection the same as an HTTP request?**
No. The TCP connection is the "phone line". HTTP requests are the "conversations" that happen over that line. One TCP connection can carry many HTTP requests.

### Interview tip (Extra)

Each new TCP connection costs at least one network round trip before any data moves (and more with HTTPS, because TLS encryption setup is added). That is why real systems use **connection pooling** (keeping a set of open connections ready to reuse, for example between an app server and a database) and **keep-alive** connections. Mention this whenever latency comes up.

---

## 5. Reliable Data Transfer in TCP

After the handshake, TCP's job is to make sure the data arrives **complete, correct and in order**.

### 5.1 Breaking data into segments

**The problem:** an application may want to send a very large amount of data. Sending it as one giant block is not practical on a network.

**The solution:** TCP cuts the byte stream into smaller pieces called **segments**.

```
Original data from the application
+-------------------------------------------------------+
|                 one long stream of bytes              |
+-------------------------------------------------------+
                          |
                          v   TCP splits it
+---------+---------+---------+---------+---------+
|    A    |    B    |    C    |    D    |    E    |
+---------+---------+---------+---------+---------+
  Each segment = TCP header + a piece of data

TCP header contains: sequence number, acknowledgement number,
                     flags (SYN, ACK, FIN...), checksum, window size
```

### 5.2 Sequence numbers and ordering

Packets can take different paths through the internet, so they can arrive out of order:

```
Sent:       1 --> 2 --> 3 --> 4 --> 5
Received:   1 --> 3 --> 2 --> 5 --> 4
                    |
                    v   TCP uses sequence numbers to re-order
Delivered to app:   1 --> 2 --> 3 --> 4 --> 5
```

Analogy: it is like numbering the pages of a long letter before posting them in separate envelopes. Even if page 3 arrives before page 2, the reader can put them back in order.

**Important:** TCP sequence numbers count **bytes**, not segments. If a segment carries bytes 1 to 1000, the next segment starts at byte 1001.

### 5.3 Acknowledgements (ACKs)

An **ACK** is the receiver's way of saying "I have received your data up to here".

```
Sender                         Receiver
  | Segment (bytes 1-1000) -----> |
  | <----------------- ACK = 1001 |   "I have everything up to 1000.
  |                               |    Send me byte 1001 next."
  | Segment (bytes 1001-2000) --> |
  | <----------------- ACK = 2001 |
```

TCP ACKs are **cumulative**: the ACK number means "I have received every byte before this number, and this is the next byte I expect."

### 5.4 What happens when data is lost?

```
Sender                         Receiver
  | Segment 1  -----------------> |   received
  | Segment 2  ---------X         |   LOST
  | Segment 3  -----------------> |   received, but cannot be given
  |                               |   to the app yet (gap at 2)
  | <---------- ACK (still asking for Segment 2)
  | <---------- ACK (still asking for Segment 2)   duplicate ACKs
  |                               |
  | Segment 2 (resent) ---------> |   gap filled
  |                               |   now 1, 2, 3 go to the app in order
```

- The receiver cannot hand segment 3 to the application until segment 2 arrives, because order must be kept.
- TCP notices loss in two main ways **(Extra detail)**:
  - **Duplicate ACKs:** the receiver keeps asking for the same missing byte. Several repeated ACKs tell the sender "something is missing", and it resends quickly.
  - **Timeout:** if no ACK arrives within a certain time, the sender assumes the data was lost and resends it.

**Important note:** TCP guarantees reliable, in-order delivery **only while the connection is alive**. If the network cable is cut or the server crashes, TCP cannot magically deliver the data. It will eventually report an error to the application.

### Interview tip (Extra)

When asked "Does TCP guarantee no data loss?", answer carefully: "TCP guarantees that the bytes it delivers are complete and in order, but it cannot guarantee delivery if the connection fails. That is why distributed systems still need application-level retries, acknowledgements and idempotency." This shows maturity.

---

## 6. Sliding Window and Flow Control

### 6.1 The problem: stop-and-wait

Imagine sending 100 segments, and waiting for an ACK after **each one** before sending the next:

```
Sender                       Receiver
  | Send 1 ------------------> |
  |        (waiting...)        |
  | <------------------- ACK 1 |
  | Send 2 ------------------> |
  |        (waiting...)        |
  | <------------------- ACK 2 |
  |  ... and so on 100 times   |
```

The sender spends most of its time **waiting** instead of sending. On long-distance networks (high **RTT**, round-trip time, meaning the time for a packet to go and its reply to come back), this becomes very slow.

Analogy: a shopkeeper who serves one customer, then waits for that customer to walk home and call back to say "I got it", before serving the next person.

### 6.2 The solution: sliding window

The sender is allowed to have **several segments "in flight"** (sent but not yet acknowledged) at the same time. The **window** is how much data can be in flight.

```
Window size = 4 segments

Step 1:
 [ 1 ][ 2 ][ 3 ][ 4 ] 5   6   7   8
 |<---- window ---->|
 Sent, waiting for ACK      Not sent yet

Step 2: ACK for 1 and 2 arrives, window slides forward
  1   2 [ 3 ][ 4 ][ 5 ][ 6 ] 7   8
 ACKed |<---- window ---->|
       now 5 and 6 can be sent

Legend:
  1 2        = acknowledged
  [3][4]...  = inside the window (sent or allowed to send)
  7 8        = waiting, not allowed yet
```

**How it works:**

1. The sender sends every segment inside the window without waiting.
2. The receiver sends ACKs as data arrives.
3. Each ACK frees space in the window.
4. The window "slides" forward, and the sender sends more data.

### 6.3 Flow control vs congestion control

These two are often confused, so learn them as a pair.

**In simple words:**
- **Flow control** protects the **receiver**. If you pour water into a glass faster than someone can drink it, it overflows. The receiver tells the sender how much space it has left in its buffer (memory area for incoming data). This value is called the **receive window (`rwnd`)**.
- **Congestion control (Extra detail)** protects the **network**. It is like traffic on a road: even if the destination is ready, if the road is jammed, sending more cars makes it worse. The sender keeps its own estimate of what the network can handle, called the **congestion window (`cwnd`)**.

```
              Sender
                |
   How much can I send right now?
                |
     min( rwnd , cwnd )
         |         |
   receiver's   network's
   capacity     capacity
```

| | Flow control | Congestion control |
|---|---|---|
| Protects | The receiver | The network |
| Problem it prevents | Receiver's buffer overflowing | Routers and links getting overloaded |
| Uses | Receive window (`rwnd`), sent by receiver | Congestion window (`cwnd`), estimated by sender |
| Depends on | How fast the receiver processes data | Network conditions (loss, delay) |

### Interview tip

A useful HLD point: "A system can have a very fast network and still have poor throughput if the receiver is slow." This is the same idea as **backpressure** in system design: a slow consumer must be able to tell a fast producer to slow down (for example, a slow worker reading from a message queue).

---

## 7. Checksums: Detecting Corrupted Data

### In simple words

A **checksum** is a small number calculated from the data. The sender calculates it and sends it along with the data. The receiver calculates it again from the data it received. If the two numbers do not match, the data was changed (corrupted) on the way.

Analogy: when you send a box of 20 items, you write "20 items" on the outside. The receiver counts the items. If they count 19, they know something went wrong.

### The lecture's two operations: generate and verify

```
SENDER
  Data
   |
   v
  Calculate checksum
   |
   v
  Send [ data + checksum ]
   |
   v
=========== NETWORK (a bit may flip by accident) ===========
   |
   v
RECEIVER
  Receive [ data + checksum ]
   |
   v
  Recalculate checksum from the data
   |
   v
  Does it match?
   |-- Yes --> accept the data
   |-- No  --> data is corrupted --> discard it
```

### Key points

- In **TCP**, a corrupted segment is thrown away. Because no ACK is sent for it, the sender will eventually resend it. So TCP both **detects** and **recovers**.
- **UDP** also has a checksum, so it can **detect** corruption, but it does not resend anything. The bad packet is simply dropped.

### Checksum vs cryptographic hash (Extra)

| | Checksum | Cryptographic hash (e.g. SHA-256) |
|---|---|---|
| Purpose | Catch **accidental** errors | Catch **deliberate** tampering too |
| Speed | Very fast | Slower |
| Security | None; an attacker can easily fake it | Very hard to fake |
| Used in | TCP, UDP headers | File verification, passwords, signatures |

### Interview tip

If someone asks "Does TCP's checksum protect against hackers?", the answer is no. It only detects random errors. Protection against tampering comes from **TLS** (the encryption layer behind HTTPS).

---

## 8. TCP Connection Termination: The Four-Way Handshake

### 8.1 Why four steps?

TCP is **full-duplex**, meaning both sides can send data at the same time, like a phone call where both people can talk. When one side finishes talking, the other side may still have something to say. So each direction is closed **separately**.

Analogy: ending a phone call politely.
- You: "I have nothing more to say." (FIN)
- Friend: "Okay, noted." (ACK)
- Friend finishes their last sentence, then: "I am also done." (FIN)
- You: "Okay, bye." (ACK)

### 8.2 The four steps

```
     Client                                        Server
       |                                             |
       |  1. FIN  "I have finished sending."         |
       | ------------------------------------------> |
       |                                             |
       |  2. ACK  "Got it."                          |
       | <------------------------------------------ |
       |                                             |
       |   (Client -> Server direction is closed.    |
       |    Server may still send remaining data.)   |
       | <----------- remaining data --------------- |
       |                                             |
       |  3. FIN  "I have also finished."            |
       | <------------------------------------------ |
       |                                             |
       |  4. ACK  "Got it."                          |
       | ------------------------------------------> |
       |                                             |
   TIME_WAIT                                      CLOSED
   (waits a short time, then CLOSED)
```

- **FIN** (finish) is another TCP flag meaning "I am done sending data".
- Either side, client or server, can start the closing.

### 8.3 TIME_WAIT (Extra)

The side that sends the first FIN (the "active closer") waits for a while in a state called `TIME_WAIT` before fully closing. This wait (based on 2 x MSL, where MSL is the Maximum Segment Lifetime, the longest time a packet may wander in the network) exists for two reasons:

1. If the last ACK is lost, the other side will resend its FIN, and this side must still be around to reply.
2. Old, delayed packets from this connection must die out so they do not confuse a **new** connection that reuses the same IP addresses and ports.

### 8.4 More points (Extra)

- The four logical steps can sometimes be combined into three packets (the server's ACK and FIN sent together).
- A connection can also be closed **abruptly** using an **RST** (reset) flag, for example when a process crashes. There is no polite goodbye in that case.
- **HLD relevance:** a busy server that opens and closes many short connections can collect thousands of sockets in `TIME_WAIT`, which wastes resources. Reusing connections (keep-alive, pooling) avoids this.

---

## 9. How Client-Server Communication Works in Code

### 9.1 Who does what

```
        CLIENT                                    SERVER
+------------------------+               +------------------------+
| Application layer      |               | Application layer      |
| (browser / client code)|               | (server code)          |
+------------------------+               +------------------------+
| Transport layer        |               | Transport layer        |
| (TCP / UDP, in the OS) |               | (TCP / UDP, in the OS) |
+------------------------+               +------------------------+
            \                                       /
             \_______ communication over network __/
```

Your application code does **not** write the handshake, retransmission or sequence-number logic. The **operating system's networking stack** does all of that. Your code just asks the OS to "open a connection", "send these bytes" or "give me the bytes that arrived".

### 9.2 Sockets

**In simple words:** a **socket** is like a phone handset that the operating system gives your program. Your program speaks into it and listens from it; the OS handles the actual phone network.

Socket functions from the lecture:

| Client operations | Server operations |
|---|---|
| `connect()` | `listen()` |
| `send()` | `accept()` |
| `recv()` | `recv()` |
| `close()` | `send()` |
| | `close()` |

Typical TCP flow:

```
        SERVER                                CLIENT

  socket()   create a socket                socket()
  bind()     attach to IP + port
  listen()   wait for callers
                                            connect()  start handshake
  accept()  <------ 3-way handshake ------>
            returns a new socket just
            for this client

  recv()    <------------------------------ send()
  send()    ------------------------------> recv()

  close()   <------ 4-way termination ----> close()
```

- `bind()` (Extra explanation): tells the OS "this server lives at this IP address and port".
- `listen()`: tells the OS "start accepting connection requests here".
- `accept()`: picks up one waiting caller and returns a **new socket dedicated to that client**, so the original listening socket can keep accepting others. This is how one server talks to many clients.

### 9.3 IP address and port

**In simple words:** the **IP address** is like the address of an apartment building (which machine). The **port** is like the apartment number (which program on that machine).

```
192.168.1.10 : 8080
     |           |
 IP address    Port
 (which        (which program,
  machine)      e.g. the web server)
```

A TCP connection is uniquely identified by four values, called the **4-tuple (Extra term)**:

```
( Source IP, Source Port, Destination IP, Destination Port )
```

### Interview tip

A common confusion: "If a server listens on port 443, can it only handle one connection?" No. Thousands of clients can connect to the same server port, because each connection has a different source IP and source port, so every 4-tuple is unique.

---

## 10. HTTP (Hypertext Transfer Protocol)

### In simple words

HTTP is the **language** browsers and servers use to talk to each other. It is an application-layer protocol: it defines what a request and a response look like, but it relies on TCP (or QUIC) underneath to actually carry the bytes reliably.

### 10.1 Basic request-response flow

```
+--------+                                   +--------+
| Client |  ---- HTTP Request ------------>  | Server |
|        |       GET /users/123              |        |
|        |                                   | processes the request
|        |  <--- HTTP Response ------------  |        |
|        |       200 OK  + user data         |        |
+--------+                                   +--------+
```

### 10.2 Structure of an HTTP request

A request has these parts:

- **Method:** what action you want (GET, POST, PUT, DELETE...).
- **Path / URL:** which resource (thing) you want, e.g. `/users`.
- **HTTP version:** e.g. `HTTP/1.1`.
- **Headers:** extra information as `Name: value` pairs.
- **Body (optional):** the actual data you are sending.

```
POST /users HTTP/1.1                  <-- method, path, version
Host: api.example.com                 <-- headers
Content-Type: application/json
Authorization: Bearer <token>
                                      <-- empty line separates headers from body
{                                     <-- body
  "name": "Alex",
  "age": 25
}
```

### 10.3 HTTP methods

| Method | Typical purpose | Example |
|---|---|---|
| GET | Read a resource | Fetch a user profile |
| POST | Create something or trigger an action | Create a new user |
| PUT | Create or fully replace a resource | Replace the whole user profile |
| PATCH | Partly change a resource | Update only the user's email |
| DELETE | Remove a resource | Remove a user |

#### Idempotency (Extra, but very important for HLD)

**In simple words:** an operation is **idempotent** if doing it once or doing it ten times leaves the system in the same state. Pressing a lift's "floor 5" button many times still takes you to floor 5 only once.

| Method | Idempotent? |
|---|---|
| GET | Yes (and also "safe": it does not change data) |
| PUT | Yes (replacing with the same value again changes nothing) |
| DELETE | Yes (deleting twice still leaves it deleted) |
| POST | No (creating twice may create two records) |
| PATCH | Not necessarily |

**Why it matters:** in distributed systems, requests are often **retried** after timeouts. If a "create payment" POST is retried, the customer might be charged twice. The fix is an **idempotency key**: the client sends a unique ID with the request, and the server remembers it. If the same ID arrives again, the server returns the earlier result instead of charging again.

```
Client --- POST /payments (Idempotency-Key: abc123) ---> Server  charges once, stores abc123
   (timeout, client retries)
Client --- POST /payments (Idempotency-Key: abc123) ---> Server  sees abc123 again,
                                                                 returns same result,
                                                                 no second charge
```

### 10.4 Headers

Headers carry **metadata** (information about the data), while the body carries the **data itself**.

```
Content-Type: application/json     <-- what format the body is in
Authorization: Bearer <token>      <-- who is making the request
Accept: application/json           <-- what format the client wants back
Cache-Control: max-age=3600        <-- how long the response may be cached
```

- **Headers:** authentication, caching rules, content type, and similar details.
- **Body:** the actual payload, like the JSON for a new user.

### 10.5 Status codes

The server's response always starts with a **status code**, a 3-digit number that says how things went.

| Range | Meaning | Common examples |
|---|---|---|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created |
| 3xx | Redirection (go somewhere else) | 301, 302, 304 |
| 4xx | Client made a mistake | 400, 401, 403, 404, 429 |
| 5xx | Server had a problem | 500, 502, 503, 504 |

Codes worth remembering for interviews:

- **200 OK:** the request worked.
- **201 Created:** a new resource was created (typical reply to POST).
- **400 Bad Request:** the request is invalid (wrong format, missing field).
- **401 Unauthorized:** you are not logged in, or your credentials are wrong.
- **403 Forbidden:** you are logged in, but not allowed to do this.
- **404 Not Found:** the resource does not exist.
- **409 Conflict:** the request clashes with the current state (e.g. username already taken).
- **429 Too Many Requests:** rate limit exceeded.
- **500 Internal Server Error:** the server crashed or hit an unexpected bug.
- **503 Service Unavailable:** the server is overloaded or down for maintenance.

### Interview tip

When designing an API in an interview, name the method and status code for each endpoint, e.g. "`POST /orders` returns `201 Created`; if the same idempotency key is reused, it returns the original response." It shows you think about real-world retries and errors.

---

## 11. HTTP Versions: How HTTP Evolved

Each new version fixed a performance or feature problem of the previous one.

### 11.1 HTTP/0.9: the very first version

- Only the **GET** method.
- Response was only plain HTML text.
- **No status codes** and **no headers**.
- Built just to fetch simple documents.

### 11.2 HTTP/1.0

**What it added:**
- More methods (like POST).
- **Status codes.**
- **Headers.**
- Support for other content types such as images and binary files.

**Problem:** connections were short-lived. Usually **every request opened a new TCP connection** and closed it after one response. A page with 30 images meant 30 handshakes.

```
HTTP/1.0
Request 1: [handshake][request][response][close]
Request 2:                                      [handshake][request][response][close]
Request 3:                                                                         [handshake]...
```

### 11.3 HTTP/1.1

**The main fix: persistent connections.** One TCP connection is kept open and reused for many requests (this became the default).

```
HTTP/1.1
[handshake][req 1][resp 1][req 2][resp 2][req 3][resp 3] ... (same connection)
```

Other features:
- **Host header:** lets many websites share one IP address (virtual hosting).
- **Chunked transfer encoding:** the server can send a response in pieces when it does not know the total size in advance.
- **Pipelining:** the client may send several requests without waiting for each reply.

**Problem: head-of-line (HOL) blocking.** Even with pipelining, responses must come back **in the same order** as requests. If the first response is slow, all later ones wait behind it, like a queue at a shop where the first customer takes forever and blocks everyone behind them. Because of this, pipelining was rarely used in practice, and browsers instead opened about 6 parallel connections per site.

### 11.4 HTTP/2

**The main fix: multiplexing.** Many requests and responses travel **at the same time** over a **single** TCP connection. Each request-response pair is a separate **stream**, broken into small **frames** that are mixed together and reassembled at the other end.

```
HTTP/1.1 (one at a time per connection)
Connection: [ req A ---- resp A ][ req B -- resp B ][ req C - resp C ]

HTTP/2 (multiplexed over one connection)
Connection: [A1][B1][C1][A2][C2][B2][A3][C3] ...
             frames of streams A, B, C interleaved
             and reassembled at the other side
```

Other improvements:
- **Binary framing:** messages are sent in a compact binary format, not plain text, which is faster to parse.
- **Header compression (HPACK):** repeated headers (like long cookies) are not sent again and again in full.
- More efficient handling of many parallel requests.

**Does HTTP/2 remove head-of-line blocking completely? No.**

HTTP/2 fixes the HTTP-level queue, but it still runs on **TCP**. TCP delivers bytes strictly in order. If **one** TCP packet is lost, TCP holds back **all** the bytes after it, even if those bytes belong to completely different streams.

```
One TCP connection carrying streams A, B, C:

  [A1][B1][C1][A2 LOST][B2][C2]
                  |
                  v
  TCP waits for A2 to be resent.
  B2 and C2 have arrived, but TCP will not hand them
  to the application until A2 arrives.
  --> Streams B and C are blocked by a problem in stream A.
```

This is called **TCP-level head-of-line blocking**, and it is the reason HTTP/3 was created.

---

## 12. HTTP/3 and QUIC

### 12.1 Why HTTP/3?

**The problem:** HTTP/2 multiplexing is great, but TCP's strict ordering means one lost packet blocks all streams.

**The solution:** HTTP/3 stops using TCP. It runs on **QUIC**, a newer transport protocol built on top of **UDP**.

```
HTTP/1.1  -->  TCP          (+ TLS for HTTPS)
HTTP/2    -->  TCP          (+ TLS for HTTPS)
HTTP/3    -->  QUIC  -->  UDP   (TLS 1.3 built into QUIC)
```

### 12.2 What is QUIC?

QUIC is a transport protocol that runs over UDP but adds its own smart features:

- **Reliable delivery:** it resends lost data, just like TCP.
- **Built-in security:** encryption with **TLS 1.3** is part of QUIC itself.
- **Multiple independent streams:** each stream has its own ordering.
- **Congestion control.**
- **Connection migration:** the connection can survive a change of network.
- **Faster connection setup.**

### 12.3 Why build QUIC on UDP?

TCP is built into every operating system and every network device. Changing TCP would take many years. UDP is a simple, "empty" base that the internet already allows through, so QUIC builds its own advanced features on top of it, inside the application or library, without needing OS changes.

**Important clarification:** HTTP/3 is **not unreliable** just because it uses UDP. QUIC itself provides reliability on top of UDP.

### 12.4 Advantages of HTTP/3

**1. No cross-stream head-of-line blocking**

```
QUIC connection with independent streams:

Stream A: [A1][A2 LOST]...waiting for A2 resend
Stream B: [B1][B2] --> delivered immediately
Stream C: [C1][C2] --> delivered immediately

A lost packet only delays its own stream.
```

**2. Faster connection setup**

```
TCP + TLS 1.3:  TCP handshake (1 round trip) + TLS handshake (1 round trip)
                --> about 2 round trips before the first request

QUIC:           transport + encryption handshake combined
                --> about 1 round trip
                --> 0 round trips when resuming a recent session (0-RTT)
```

(Extra) 0-RTT data can be **replayed** by an attacker, so it should only be used for safe, idempotent requests like GET.

**3. Connection migration**

A TCP connection is tied to its 4-tuple (IPs and ports). If your phone switches from Wi-Fi to mobile data, your IP changes and TCP connections break. QUIC identifies connections with a **connection ID** instead, so the connection can continue.

```
Phone on Wi-Fi  (IP 1)  ----- QUIC connection ID: 7f3a -----> Server
        |
        | you walk out of the house
        v
Phone on 4G/5G  (IP 2)  ----- same connection ID: 7f3a -----> Server
                              connection continues
```

### 12.5 HTTP versions comparison

| Version | Transport | Main improvement | Main remaining problem |
|---|---|---|---|
| HTTP/0.9 | TCP | Simple document fetching | No headers, no status codes |
| HTTP/1.0 | TCP | Headers, status codes, more content types | New connection per request |
| HTTP/1.1 | TCP | Persistent connections, Host header | HTTP-level head-of-line blocking |
| HTTP/2 | TCP | Multiplexing, binary framing, HPACK | TCP-level head-of-line blocking |
| HTTP/3 | QUIC over UDP | Independent streams, faster setup, connection migration | Some networks block or slow UDP (Extra) |

### Interview tip

A strong answer to "Why HTTP/3?" goes like this: "HTTP/2 solved the HTTP-level queueing problem with multiplexing, but because it uses one TCP connection, a single lost packet stalls every stream. HTTP/3 moves to QUIC, which gives each stream its own ordering, combines the transport and TLS handshakes, and supports connection migration for mobile users."

---

## 13. DNS (Domain Name System)

This topic appeared in the handwritten notes.

### In simple words

DNS is the **phone book of the internet**. Humans remember names like `www.example.com`, but computers need IP addresses to connect. DNS translates the name into the IP address.

```
Browser: "Where is www.example.com?"
            |
            v
         +-----+
         | DNS |
         +-----+
            |
            v
   "It is at 93.184.215.14"   (example IP, for illustration only)
            |
            v
Browser connects to that IP
```

### 13.1 Why DNS commonly uses UDP

- A normal DNS query is **small**: one short question, one short answer.
- With UDP, there is **no handshake**, so the answer comes back in a single round trip.
- DNS servers handle huge numbers of queries, and skipping connection setup makes them much more efficient.

If the answer does not come back, the client simply asks again. This is a nice example of the **application handling reliability itself** by retrying, instead of relying on TCP.

### 13.2 When DNS uses TCP

```
Client ---- DNS query (UDP) ----------------> DNS server
Client <--- response marked "truncated" ----- DNS server   (answer too big)
Client ---- same query again (TCP) ---------> DNS server
Client <--- full response (TCP) ------------- DNS server
```

DNS switches to TCP when:
- The response is **too large** for UDP and comes back truncated (cut short).
- **Zone transfers** (Extra): copying a full set of DNS records between DNS servers.

(Extra) Modern DNS also supports **EDNS(0)**, which allows larger UDP responses, and encrypted options like **DNS-over-HTTPS** and **DNS-over-TLS**.

**Correction to the lecture shorthand:** DNS does not switch to TCP simply because a response is "bigger than one packet". It depends on the UDP size limit agreed through EDNS(0), whether the response was truncated, and network behaviour. The simple version ("big response, use TCP") is fine for interviews as long as you mention truncation.

### Interview tip (Extra)

In system design, DNS results are **cached** at many levels (browser, OS, ISP), each for a time called **TTL** (time to live). This makes lookups fast, but it also means that if you change your server's IP, some users will keep going to the old IP until their cache expires. Mention this when discussing failover or migrations.

---

## 14. End-to-End Example: What Happens When You Open a Web Page

This brings the whole lecture together. Scenario: a user opens `https://example.com/profile`.

```
 User types https://example.com/profile
              |
              v
 +--------------------------+
 | 1. DNS lookup            |  example.com --> IP address
 |    (usually UDP, often   |  (may come from cache)
 |     cached)              |
 +--------------------------+
              |
              v
 +--------------------------+
 | 2. Connection setup      |  HTTP/1.1 or HTTP/2: TCP 3-way handshake + TLS
 |                          |  HTTP/3: QUIC handshake (transport + TLS together)
 +--------------------------+
              |
              v
 +--------------------------+
 | 3. HTTP request          |  GET /profile HTTP/1.1
 |                          |  Host: example.com
 +--------------------------+
              |
              v
 +--------------------------+        +----------+
 | 4. App server processes  | -----> | Database |   app server is now a CLIENT
 |    business logic        | <----- |          |
 +--------------------------+        +----------+
              |
              v
 +--------------------------+
 | 5. HTTP response         |  200 OK + page data
 |    TCP/QUIC handles      |  (reliable, ordered delivery)
 |    reliable delivery     |
 +--------------------------+
              |
              v
 +--------------------------+
 | 6. Browser renders page  |  connection stays open for the next requests
 +--------------------------+
```

1. **DNS resolution:** the browser finds the server's IP address.
2. **Connection setup:** TCP handshake plus TLS (for HTTPS), or a QUIC handshake for HTTP/3.
3. **HTTP request:** the browser sends `GET /profile`.
4. **Server processing:** the app server runs the business logic and may query the database. Here the app server acts as a **client** to the database.
5. **HTTP response:** the server sends the result back. TCP or QUIC makes sure it arrives completely and in order.
6. **Rendering:** the browser shows the page. The connection usually stays open (keep-alive) for later requests.

### Interview tip

"What happens when you type a URL into a browser?" is one of the most common interview questions. Walk through these six steps in order and name the protocol and layer at each step.

---

## HLD Connections at a Glance

| Concept | Why it matters in system design |
|---|---|
| Client-server roles | Every service-to-service call has a client and a server side |
| Application vs transport layer | Helps you pick the right protocol for each need |
| TCP reliability | Safe choice for APIs, databases, payments |
| UDP | Live media, gaming, DNS, custom protocols |
| TCP handshake cost | Reason for connection pooling and keep-alive |
| Sliding window | Higher throughput by keeping data in flight |
| Flow control | Same idea as backpressure for slow consumers |
| Congestion control | Prevents overloading the network |
| Sequence numbers and ACKs | Ordered, reliable delivery |
| Checksum | Detects accidental corruption only |
| Four-way termination, TIME_WAIT | Connection cleanup and its cost at scale |
| Sockets, IP and port | How servers accept many clients on one port |
| HTTP methods and status codes | Designing clean REST APIs |
| Idempotency | Safe retries in distributed systems |
| HTTP/2 multiplexing | Many requests over one connection |
| HTTP/3 and QUIC | Faster setup, no cross-stream blocking, mobile-friendly |
| DNS and caching | Name resolution, TTL, failover delays |

---

## Quick Revision Cheat Sheet

```
CLIENT-SERVER : client requests, server responds; roles are relative
                (app server = server to browser, client to DB)

OSI (7)       : Application, Presentation, Session, Transport,
                Network, Data Link, Physical  (learning model)
TCP/IP (4)    : Application, Transport, Internet, Link  (real internet)
HTTP = WHAT is said;  TCP/UDP/QUIC = HOW bytes are carried

UDP  : connectionless, no ACK, no order, no resend, 8-byte header,
       broadcast/multicast; DNS, gaming, live calls
TCP  : connection-oriented, reliable, ordered byte stream, 20-byte header,
       ACKs + resend + checksum + flow control + congestion control;
       web, email, databases, SSH

3-WAY HANDSHAKE : SYN -> SYN-ACK -> ACK  (sync sequence numbers, both directions)
SEGMENTS        : TCP splits stream; sequence numbers count BYTES
ACK             : cumulative, "next byte I expect"
LOSS            : detected by duplicate ACKs or timeout -> resend
STOP-AND-WAIT   : slow, wastes RTT
SLIDING WINDOW  : many segments in flight; window slides as ACKs arrive
FLOW CONTROL    : protects receiver (rwnd)
CONGESTION CTRL : protects network (cwnd);  send <= min(rwnd, cwnd)
CHECKSUM        : detects accidental corruption; TCP discards + resends,
                  UDP just drops; NOT security
4-WAY CLOSE     : FIN -> ACK -> FIN -> ACK (full-duplex, each side closes alone)
                  active closer waits in TIME_WAIT (2 x MSL); RST = abrupt close

SOCKETS  : server socket-bind-listen-accept-recv/send-close
           client socket-connect-send/recv-close
4-TUPLE  : src IP, src port, dst IP, dst port -> many clients on one port

HTTP     : method + path + version + headers + body
METHODS  : GET, POST, PUT, PATCH, DELETE
IDEMPOTENT: GET, PUT, DELETE yes; POST no -> use idempotency key
STATUS   : 2xx ok, 3xx redirect, 4xx client error, 5xx server error

HTTP/0.9 : GET only, no headers, no status codes
HTTP/1.0 : headers, status codes; new TCP connection per request
HTTP/1.1 : persistent connections, Host header; HTTP-level HOL blocking
HTTP/2   : multiplexing, binary frames, HPACK; still TCP-level HOL blocking
HTTP/3   : QUIC over UDP; independent streams, 1-RTT/0-RTT, connection migration

DNS      : name -> IP; usually UDP (small, fast); TCP if truncated / zone transfer
```

---

## Likely Interview Questions

1. **Can a microservice be both a client and a server?**
   Hint: Yes. It is a server for whoever calls it and a client of whatever it calls (e.g. a database or another service).

2. **What is the difference between the OSI and TCP/IP models?**
   Hint: OSI has 7 layers and is mainly for learning; TCP/IP has 4 layers and is what the internet actually uses. Application, presentation and session merge into one application layer.

3. **When would you choose UDP over TCP?**
   Hint: When fresh data matters more than complete data and low latency is key: live video calls, gaming, DNS. Mention that apps can add their own reliability.

4. **Why does TCP use a three-way handshake and not two?**
   Hint: Both sides must share and confirm their starting sequence numbers. The third step confirms the server's number reached the client, proving both directions work.

5. **How does TCP keep data in the correct order?**
   Hint: Sequence numbers label every byte; the receiver buffers out-of-order segments and hands bytes to the app only in order.

6. **How does TCP detect and recover from lost packets?**
   Hint: Missing ACKs lead to a timeout, or duplicate ACKs signal a gap; the sender resends the missing data.

7. **Why is stop-and-wait inefficient, and what fixes it?**
   Hint: The sender idles for a full round trip after every segment. The sliding window lets many segments be in flight at once.

8. **What is the difference between flow control and congestion control?**
   Hint: Flow control protects the receiver using `rwnd`; congestion control protects the network using `cwnd`. The sender is limited by the smaller one.

9. **Is a checksum enough to protect data from attackers?**
   Hint: No. It catches accidental errors only. Use TLS or cryptographic hashes and signatures for tampering.

10. **Why does closing a TCP connection need four steps?**
    Hint: TCP is full-duplex; each direction is closed separately with its own FIN and ACK.

11. **What is TIME_WAIT and why does it exist?**
    Hint: The active closer waits about 2 x MSL so it can resend the last ACK if needed and so old packets do not confuse a new connection on the same ports.

12. **Does TCP guarantee that data can never be lost?**
    Hint: No. It guarantees complete, ordered delivery while the connection is alive. If the connection fails, the app must retry, so idempotency still matters.

13. **How can one server port handle thousands of clients?**
    Hint: Each connection is identified by the 4-tuple; different clients have different source IPs or ports. `accept()` gives a new socket per client.

14. **What is idempotency, and why use an idempotency key in a payment API?**
    Hint: Repeating an idempotent request has the same effect as doing it once. A key lets the server detect a retried POST and avoid charging twice.

15. **What is the difference between 401 and 403?**
    Hint: 401 means "who are you?" (not authenticated); 403 means "I know who you are, but you are not allowed" (not authorised).

16. **What problem did HTTP/1.1 solve compared to HTTP/1.0?**
    Hint: Persistent connections, so one TCP connection serves many requests instead of a new handshake each time.

17. **What does HTTP/2 improve, and what problem remains?**
    Hint: Multiplexing many streams over one connection, binary framing, header compression. TCP-level head-of-line blocking remains because one lost packet stalls all streams.

18. **Why does HTTP/3 use QUIC over UDP? Does that make it unreliable?**
    Hint: To give each stream independent ordering, faster setup and connection migration without changing OS TCP stacks. It is still reliable, because QUIC adds reliability itself.

19. **Why can DNS use UDP if it needs correct answers?**
    Hint: Queries are small and single round-trip; if a reply is lost, the client simply retries. It falls back to TCP for truncated large responses and zone transfers.

20. **What happens when you type a URL in the browser and press Enter?**
    Hint: DNS lookup, TCP + TLS (or QUIC) handshake, HTTP request, server logic (possibly calling a database), HTTP response, browser rendering, connection kept alive.
