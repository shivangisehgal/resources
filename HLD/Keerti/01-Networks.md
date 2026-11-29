# HLD Day 1: Client-Server Architecture & Networking

> **Legend:** 📝 = from the instructor's board · 🗒️ = from my own lecture notes · ➕ = added for completeness · ⚠️ = cut off or missing in the screenshots

---

## 1. Client-Server Architecture

- **Client** = whoever sends a **request** (e.g. a web browser).
- **Server** = whoever sends back a **response**. In practice a "server" is usually many machines working together.
- **Client and server are relative roles.** The same machine can be both. A browser is the client of the app server, and the app server is the client of the database.

```mermaid
flowchart LR
    B["Client<br/>(Web Browser)"] -- "Request" --> A["App Server"]
    A -- "Response" --> B
    A -- "Request" --> D[("Database")]
    D -- "Response" --> A
```

In the diagram above the **App Server is a server for the browser** and a **client for the DB**.

➕ **Interview line:** "Client and server are roles in one interaction, not types of machine."

---

## 2. Networking Layers (conceptual view)

Networking is split into layers. Each layer solves one problem and talks to the layers next to it.

```mermaid
flowchart LR
    subgraph TCPIP["TCP/IP model - 4 layers (used in practice)"]
        direction TB
        T1["Application<br/>HTTP, SMTP, DNS"]
        T2["Transport<br/>TCP / UDP"]
        T3["Internet<br/>Routing, IP"]
        T4["Link<br/>Physical connection"]
        T1 --> T2 --> T3 --> T4
    end
    subgraph OSI["OSI model - 7 layers (theoretical)"]
        direction TB
        O1["Application"]
        O2["Presentation"]
        O3["Session"]
        O4["Transport"]
        O5["Network"]
        O6["Data Link"]
        O7["Physical"]
        O1 --> O2 --> O3 --> O4 --> O5 --> O6 --> O7
    end
    T1 -.- O1
    T1 -.- O2
    T1 -.- O3
    T2 -.- O4
    T3 -.- O5
    T4 -.- O6
    T4 -.- O7
```

| TCP/IP layer | Job | OSI equivalent |
|---|---|---|
| **Application** | How apps handle communication | Application, Presentation, Session |
| **Transport** | *How* data is transmitted (TCP/UDP) | Transport |
| **Internet** | Routing across networks | Network |
| **Link** | Physical connection | Data Link, Physical |

- 📝 The instructor circled **Application** and **Transport** as the layers that matter for HLD.
- ➕ OSI is a teaching model, TCP/IP is what is actually implemented. Say "TCP/IP" in interviews unless OSI is asked for.

---

## 3. Transport Layer: UDP vs TCP

A **protocol** is a set of rules both sides agree on.

- **UDP (User Datagram Protocol)**: built for **speed**.
- **TCP (Transmission Control Protocol)**: **safe, secure, reliable**.

```mermaid
flowchart LR
    A1["A"] -- "UDP: Speed, fire and forget" --> B1["B"]
    A2["A"] -- "TCP: Safe, secure, reliable" --> B2["B"]
```

### Comparison

| | **TCP** | **UDP** |
|---|---|---|
| Reliability | Reliable, guaranteed delivery | Unreliable, not guaranteed |
| Connection | Connection-oriented | Connectionless |
| Speed | Slower | Faster |
| Overhead | Connection overhead (establish, maintain, terminate) | No connection overhead |
| Sequencing | Yes | No |
| Lost packets | Retransmitted | No retransmission |
| Broadcasting | Not possible (1-to-1) | Possible (one-to-many) |
| Use cases | Email, web surfing, anything needing safety | Games, video streaming, quick and fast things |

### Broadcasting (one-to-many)

```mermaid
flowchart LR
    subgraph TCPB["TCP: strictly 1-to-1"]
        direction LR
        S1["Sender"] --> R1["Receiver"]
        S1 -. "x" .-> R2["Receiver"]
        S1 -. "x" .-> R3["Receiver"]
    end
    subgraph UDPB["UDP: one-to-many OK"]
        direction LR
        S2["Sender"] --> R4["Receiver"]
        S2 --> R5["Receiver"]
        S2 --> R6["Receiver"]
    end
```

🗒️ Mail uses TCP (needs to be reliable). Streaming uses UDP.

➕ **Rule of thumb:** use TCP when losing data is worse than waiting, UDP when waiting is worse than losing a bit of data. A dropped video frame is fine, a dropped byte of an email is not.

---

## 4. TCP in Depth

TCP has **3 phases**:

```mermaid
flowchart LR
    P1["1. Connection establishment<br/>3-way handshake"] --> P2["2. Data transfer<br/>sequence numbers, segmentation,<br/>flow control, checksum"] --> P3["3. Graceful termination<br/>4-way handshake"]
```

### 4.1 Connection Establishment: 3-Way Handshake

**Analogy from the lecture (phone call):** "Hello?" → "Hi, is this Keerti?" → "Yes, hi…" → only now do you **start talking**.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: SYN
    R->>S: SYN-ACK
    S->>R: ACK
    Note over S,R: Connection established, data can flow
```

- 🗒️ A SYN is a packet with some specific bytes (a flag set in the header).
- ➕ SYN and SYN-ACK also exchange **initial sequence numbers**, so both sides agree where counting starts for the data transfer.
- ➕ Cost: about **1.5 round trips** before any data moves, which is why connection reuse matters.

### 4.2 Reliable Data Transfer

What TCP promises:

- 📝 Data is transferred **for sure**
- 📝 **Order** of data is correct
- 📝 **No data is lost**
- 📝 Safe, secure, reliable
- 📝 **Integrity** (data is not corrupted)

#### (a) Segmentation and ordering

Data is broken into parts called **chunks / packets / segments**. This is **segmentation**. Each segment gets a **sequence number**, which gives **ordering**.

```mermaid
flowchart LR
    D["Large data"] --> S1["Segment 1"]
    D --> S2["Segment 2"]
    D --> S3["Segment 3"]
    D --> S4["Segment 4"]
    D --> S5["Segment 5"]
    D --> S6["Segment 6 ..."]
    S1 & S2 & S3 & S4 & S5 & S6 --> RE["Receiver reassembles<br/>using sequence numbers"]
```

#### (b) ACK, timeout and retransmission

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Segment 1
    S->>C: ACK 1
    C->>S: Segment 2
    S->>C: ACK 2
    C->>S: Segment 3
    S->>C: ACK 3
    C->>S: Segment 4
    S->>C: ACK 4
    C-xS: Segment 5 (lost)
    Note over C: No ACK within timeout
    C->>S: Resend Segment 5
    S->>C: ACK 5
```

- If an ACK does not arrive within a time limit (**timeout**), the sender **resends** the segment.
- 🗒️ **Problem:** an ACK for *every single segment* is **load-heavy**.
- 🗒️ **Fix:** the **sliding window**, which is **flow control**.

#### (c) Sliding window (flow control)

The sender can have several unacknowledged segments **in flight**, up to the window size. The window **slides forward** as ACKs arrive.

```mermaid
sequenceDiagram
    participant C as Sender
    participant S as Receiver
    Note over C: Window size = 3
    C->>S: Segment 1
    C->>S: Segment 2
    C->>S: Segment 3
    S->>C: ACK 3 (cumulative)
    Note over C: Window slides forward
    C->>S: Segment 4
    C->>S: Segment 5
    C->>S: Segment 6
```

- ➕ The receiver advertises its window size, so a fast sender cannot overwhelm a slow receiver. That is the real purpose of **flow control**.
- ➕ **Congestion control** is different: it protects the *network*, not the receiver (slow start, etc.).
- ➕ 📝 The instructor labelled the ACK/timeout diagram "Flow control". Strictly, ACK + timeout = reliability, and the window = flow control.

#### (d) Checksum (error detection / integrity)

A checksum is a **hash of the data**, used for **error handling**.

```mermaid
flowchart LR
    subgraph SND["Sender"]
        direction TB
        SD["Data"] --> SH["hash(Data)"] --> SC["Checksum 1"]
    end
    subgraph RCV["Receiver"]
        direction TB
        RD["Data received"] --> RH["hash(Data)"] --> RC["Checksum 2"]
    end
    SND -- "Data + Checksum 1" --> RCV
    RC --> CMP{"Checksum 1<br/>equals<br/>Checksum 2?"}
    CMP -- "Yes" --> OK["Accept data"]
    CMP -- "No" --> BAD["Corrupted: discard and retransmit"]
```

➕ The TCP checksum is a light 16-bit check against **accidental corruption**, not a cryptographic hash. It does not stop tampering. Security comes from TLS on top.

### 4.3 Graceful Connection Termination: 4-Way Handshake

**Either side can terminate** (client or server). The side that starts is the **initiator**.

```mermaid
sequenceDiagram
    participant I as Initiator
    participant R as Receiver
    I->>R: FIN
    R->>I: ACK
    Note over I,R: Time-wait (receiver may still send remaining data)
    R->>I: FIN
    I->>R: ACK
    Note over I: TIME-WAIT before closing
    Note over R: CLOSE
    Note over I: CLOSE
```

- **TIME-WAIT:** the initiator waits for a while after its final ACK before closing.
- ➕ Why: the last ACK might get lost, so the receiver would resend its FIN and the initiator must still be around to ACK it. It also lets stray old packets die out.
- ➕ It is **4 steps, not 3**, because each direction is closed **independently** (each side sends its own FIN and gets its own ACK).

---

## 5. DNS: Special Case 🗒️

DNS needs reliability but **uses UDP first**.

1. DNS traffic is **huge**, so TCP's connection overhead would be too heavy.
2. A typical query and answer **fits in a single packet**, so UDP is enough.
3. If the response **does not fit** in one packet, it **switches to TCP**.

```mermaid
flowchart TD
    Q["DNS query"] --> U["Send over UDP"]
    U --> F{"Response fits in<br/>one packet?"}
    F -- "Yes" --> DONE["Use the UDP response"]
    F -- "No" --> T["Switch to TCP"]
    T --> DONE2["Get the full response over TCP"]
```

➕ Port **53** for both. The server sets a "truncated" flag in the UDP reply, telling the client to retry over TCP. Zone transfers always use TCP. If a UDP query is lost, the client simply retries.

---

## 6. Sockets: How Apps Use the Transport Layer

Apps use the transport layer (TCP/UDP) through **sockets**. An endpoint's address is **(IP, Port)**. The IP finds the machine, the port finds the application on it.

```mermaid
flowchart LR
    subgraph CL["Client (Web Browser)"]
        direction TB
        CA["Application layer<br/>connect, send, receive, close"]
        CT["Transport layer<br/>TCP / UDP"]
        CA --> CT
    end
    subgraph SV["Server (App Server)"]
        direction TB
        ST["Transport layer<br/>TCP / UDP"]
        SA["Application layer<br/>listen, accept, receive, send, close"]
        ST --> SA
    end
    CT -- "to (IP, Port)" --> ST
```

The call order for TCP:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    S->>S: listen()
    C->>S: connect()
    S->>S: accept()
    Note over C,S: TCP handshake completes
    C->>S: send()
    S->>S: receive()
    S->>C: send()
    C->>C: receive()
    C->>S: close()
    S->>S: close()
```

- **Client calls:** `connect()`, `send()`, `receive()`, `close()`
- **Server calls:** `listen()`, `accept()` (TCP only), `receive()`, `send()`, `close()`

---

## 7. Stateless vs Stateful

- **UDP** means speed and fire-and-forget, which gives **stateless communication**. Each message is independent and nothing is remembered between messages.
- **Stateless:** every request is handled on its own. The server keeps no memory of earlier requests.
- **Stateful:** the server **remembers info about the client** (e.g. **login info**), so requests are linked together.

```mermaid
flowchart LR
    subgraph SL["Stateless"]
        direction LR
        C1["Client"] -- "Req 1" --> S1["App Server"]
        S1 -- "Resp 1" --> C1
        C1 -- "Req 2" --> S1
        S1 -- "Resp 2" --> C1
    end
    subgraph SF["Stateful"]
        direction LR
        C2["Client"] -- "Req 1 (login)" --> S2["App Server"]
        S2 -- "Remembers login info" --> M[("Session state")]
        C2 -- "Req 2" --> S2
        M -- "Knows who you are" --> S2
    end
```

- ⚠️ The end of the board example (the server keeping info about a user's visit to educosys.com) was cut off in the screenshot.
- ➕ **HLD relevance:** stateless servers scale horizontally easily, because any server can serve any request and a load balancer can send traffic anywhere. Stateful servers need sticky sessions or an external session store (Redis, DB).
- ➕ Don't mix up the two meanings. "UDP is stateless" is about the transport (no connection state). "HTTP is stateless" is about the application (no memory across requests, hence cookies, sessions, tokens). HTTP itself usually runs on stateful TCP.

---

## 8. Application Layer Protocols

Each application protocol defines a **message format**. The receiver does **parsing** to read it.

| Protocol | Message format |
|---|---|
| **HTTP** | Headers + Payload (body) |
| **SMTP** (email) | `To:`, `From:`, … |

### Choosing a transport

| | Reliability | Speed |
|---|---|---|
| **TCP** | ✔ | ✘ |
| **UDP** | ✘ | ✔ |

### Google QUIC

**QUIC** = "**Quick UDP Internet Connection**". It works at the **transport layer**, built on **UDP**.

```mermaid
flowchart TD
    A["Application layer<br/>HTTP/3"] --> Q["Transport layer<br/>QUIC"]
    Q --> U["UDP"]
    U --> I["Internet layer: IP"]
```

- 📝 Goal: **speed**. It is connectionless underneath and lightweight.
- ⚠️ The rest of the QUIC list was cut off in the screenshot.
- ➕ Idea: UDP's speed plus TCP-like reliability, done in user space. It adds reliability, per-stream ordering, **built-in TLS 1.3 encryption**, faster connection setup (often 0-1 RTT), and avoids TCP's head-of-line blocking.

---

## 9. HTTP

### 9.1 Structure of an HTTP message

```mermaid
flowchart LR
    subgraph REQ["HTTP Request"]
        direction TB
        RM["Method: GET, POST, PUT, DELETE"]
        RH["Headers: key : value"]
        RB["Body / Payload"]
    end
    subgraph RES["HTTP Response"]
        direction TB
        SC["Status code: 2xx, 3xx, 4xx, 5xx"]
        SH["Headers: key : value"]
        SB["Body / Payload"]
    end
    REQ --> RES
```

| Part | Details |
|---|---|
| **Headers** | `key : value` pairs (metadata) |
| **Body / Payload** | The actual data |
| **Method** | `GET`, `POST`, `PUT`, `DELETE`, … |
| **Status code** | `2xx`, `3xx`, `4xx`, `5xx` |
| **HTTP version** | See 9.2 |

➕ **Status code groups:** **2xx** success (200 OK, 201 Created) · **3xx** redirect (301, 302) · **4xx** client error (400, 401, 403, 404) · **5xx** server error (500, 502, 503)

➕ **Methods:** **GET** read (safe, idempotent) · **POST** create · **PUT** replace/update (idempotent) · **DELETE** remove (idempotent). *Idempotent* means repeating the call has the same effect as doing it once, which matters for retries.

### 9.2 HTTP Versions (evolution)

```mermaid
flowchart LR
    V09["HTTP/0.9<br/>GET only<br/>Plain text<br/>No status code"] --> V10["HTTP/1.0<br/>Status codes<br/>Headers<br/>Images, sound<br/>Performance limitations"]
    V10 --> V11["HTTP/1.1<br/>(not in screenshots)<br/>Persistent connections"]
    V11 --> V2["HTTP/2.0<br/>Over TCP<br/>Multiplexing over one<br/>TCP connection"]
    V2 --> V3["HTTP/3 (2020 in notes)<br/>Over QUIC / UDP"]
```

| Version | Features / problems |
|---|---|
| **HTTP/0.9** | Only **GET** requests, **plain text**, **no status code** |
| **HTTP/1.0** | Added **status codes**, **headers**, support for **images, sound**. Had **performance limitations** |
| **HTTP/1.1** | ⚠️ not in screenshots. ➕ Persistent connections (keep-alive): one TCP connection serves multiple requests, but still one at a time per connection |
| **HTTP/2.0** | Over **TCP**. **Multiplexing**: many requests/responses **concurrently over a single TCP connection** |
| **HTTP/3** | Over **QUIC**, which is built on **UDP** |

```mermaid
flowchart TB
    subgraph H2["HTTP/2"]
        direction TB
        H2A["HTTP/2"] --> H2B["TCP"] --> H2C["IP"]
    end
    subgraph H3["HTTP/3"]
        direction TB
        H3A["HTTP/3"] --> H3B["QUIC"] --> H3C["UDP"] --> H3D["IP"]
    end
```

➕ **Why HTTP/3 moved to UDP:** HTTP/2 multiplexes streams, but they all share one TCP connection. If one TCP packet is lost, **all** streams stall until it is retransmitted (**TCP head-of-line blocking**). QUIC handles streams independently, so a loss only affects its own stream.

➕ HTTP/3 became a standard (RFC 9114) in 2022, after drafts around 2020.

---

## 10. Quick Revision Sheet

- **Client-server:** req/resp, roles are *relative*.
- **Layers that matter:** Application + Transport (TCP/IP has 4 layers, OSI has 7).
- **TCP:** reliable, ordered, connection-oriented, slower. **UDP:** fast, connectionless, fire-and-forget, supports broadcast.
- **TCP lifecycle:** 3-way handshake (SYN, SYN-ACK, ACK) → data transfer → 4-way termination (FIN, ACK, FIN, ACK) with TIME-WAIT.
- **Data transfer tools:** segmentation, sequence numbers, ACK + timeout + retransmit, sliding window (flow control), checksum (integrity).
- **DNS:** UDP first, TCP if the answer is too big.
- **Sockets:** `(IP, Port)`, with `listen / accept / connect / send / receive / close`.
- **Stateless** scales easily, **stateful** needs session handling.
- **HTTP:** headers + body, methods, status codes. 0.9 → 1.0 → 1.1 → 2 (TCP, multiplexing) → 3 (QUIC/UDP).

---

## 11. Likely Interview Questions

1. TCP vs UDP: when would you choose each?
2. Walk through the TCP 3-way handshake. Why three steps, not two?
3. How does TCP guarantee reliability and ordering?
4. What is flow control, and how is it different from congestion control?
5. Why is connection termination 4 steps? What is TIME-WAIT for?
6. Why does DNS use UDP?
7. What is the difference between stateless and stateful? Why do we prefer stateless servers?
8. How did HTTP/2 improve on HTTP/1.1, and why did HTTP/3 move to QUIC/UDP?
9. What is idempotency, and which HTTP methods are idempotent?

---

### Gaps in the source screenshots

- HTTP/1.1 (not visible)
- End of the QUIC list (cut off)
- End of the stateless example (cut off)
