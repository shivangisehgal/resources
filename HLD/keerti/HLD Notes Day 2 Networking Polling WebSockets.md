# HLD Notes: Day 2: Networking, Polling & Introduction to WebSockets

## What this lesson covers

1. HTTP and client–server communication (HTTP methods, request examples)
2. TCP, HTTP and HTTPS
3. SSL/TLS: symmetric vs asymmetric encryption and the TLS handshake
4. Polling: short polling and long polling
5. WebSockets (handshake, `101 Switching Protocols`, Binance demo, basic code)
6. Server-Sent Events (SSE)
7. Overall comparison: Polling vs WebSockets vs SSE, and how to choose

Anything marked **(Extra)** was added for interviews and was not in the lecture.

---

## 1. HTTP and Client–Server Communication

### In simple words
Think of a restaurant. You (the **client**) call the waiter and place an order (the **request**). The kitchen (the **server**) prepares the food and the waiter brings it back (the **response**). The kitchen never sends you food you did not order. In the same way, with plain HTTP the server only speaks when the client asks.

This is called the **request–response model**. HTTP (HyperText Transfer Protocol) is the set of rules that browsers, mobile apps and servers use to talk in this way.

```
 +--------------------+    HTTP Request     +--------------------+
 |      CLIENT        | ------------------> |      SERVER        |
 | (Browser / App)    |                     | (processes request)|
 |                    | <------------------ |                    |
 | receives response  |    HTTP Response    |                    |
 +--------------------+                     +--------------------+

 Rule: the CLIENT always starts the conversation.
```

### Key points
- The client always starts the communication by sending a request, and the server cannot send anything on its own.
- The server receives the request, does the work (reads a database, runs some logic) and sends back a response.
- This "client must ask first" rule is the main reason polling and WebSockets exist, which we will see later in this lesson.

### 1.1 HTTP Methods
An HTTP method tells the server *what kind of action* the client wants to perform on a **resource**. A resource is simply a thing the server manages, such as a user, an order or a file.

| Method | Purpose | Example |
|---|---|---|
| GET | Read data | Fetch user details |
| POST | Create a new resource | Create a user |
| PUT | Update or replace a whole resource | Update all user details |
| PATCH | Partially change a resource | Update only the user's email |
| DELETE | Remove a resource | Delete a user |

Here are the important differences, each in one sentence:
- **GET** only reads data and should never change anything on the server.
- **POST** creates something new, or starts a server-side action (for example, "place this order").
- **PUT** replaces the whole resource at that URL with the new version you send.
- **PATCH** changes only the fields you send and leaves the rest untouched.
- **DELETE** removes the resource.

**(Extra) Idempotency.** Interviewers often ask this. An operation is **idempotent** if doing it once or doing it ten times leaves the server in the same final state.
- GET, PUT and DELETE are idempotent. If you delete user 5 twice, user 5 is still just deleted.
- POST is **not** idempotent. If you send "create order" twice, you may get two orders. This is why payment systems use an *idempotency key*, so a retried request is not charged twice.
- PATCH *can* be idempotent (for example "set email = x") but is not guaranteed to be (for example "add 1 to counter").

### Example: HTTP GET request
```
GET /path-to-resource HTTP/1.1
Host: www.educosys.com
User-Agent: Mozilla/5.0
```
The client asks the server for a resource. A GET has no body, because it is only asking to read something.

### Example: HTTP POST request
```
POST /submit-form HTTP/1.1
Host: www.educosys.com
Content-Type: application/json
Content-Length: 50

{
    "name": "Shivangi",
    "role": "Software Engineer"
}
```
Let us read it line by line:
- `POST` is the operation, which here means "create or submit something".
- `/submit-form` is the endpoint, which is the address of the resource on the server.
- `Content-Type: application/json` tells the server the body is in JSON format, so it knows how to read it.
- `Content-Length: 50` tells the server how big the body is in bytes.
- The blank line separates the **headers** (information about the request) from the **body** (the actual data).

**(Extra) Common status codes** to know for interviews: `200 OK`, `201 Created`, `204 No Content`, `301/302 Redirect`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests`, `500 Internal Server Error`, `503 Service Unavailable`. We will meet `101 Switching Protocols` in the WebSockets section.

### Interview tip
When you design APIs in an interview, name the method and the endpoint together, for example `POST /orders` or `GET /users/{id}`. This shows you understand REST style without needing a long explanation.

---

## 2. TCP, HTTP and HTTPS

### 2.1 TCP

#### In simple words
TCP (Transmission Control Protocol) is like a reliable courier service. It makes sure every packet reaches you, in the right order, and undamaged. If a packet is lost on the way, the courier sends it again. HTTP runs *on top of* TCP, so HTTP does not have to worry about lost data.

TCP is a **transport-layer** protocol, which means its job is to carry data reliably between two machines. It does not care what the data means.

Its four main properties:
1. **Reliable delivery:** The receiver sends acknowledgements ("I got it"), and the sender retransmits anything that was not acknowledged.
2. **Ordered delivery:** Even if packets arrive out of order, TCP puts them back in the correct sequence before giving them to the application.
3. **Error detection:** A checksum (a small calculated number) is attached to the data, so the receiver can detect if anything was corrupted.
4. **Connection-oriented:** A connection is set up first, before any real data is sent.

**(Extra) The TCP 3-way handshake.** This is how the connection from point 4 is created:
```
 CLIENT                           SERVER
   |  ---------- SYN ---------->    |   "Can we talk?"
   |  <-------- SYN-ACK --------    |   "Yes, can you hear me?"
   |  ---------- ACK ---------->    |   "Yes. Let's start."
   |                                |
   |  ===== connection open =====   |
```
This costs one network round trip before any data flows. It is one reason why opening a new connection for every small message (as in polling) is wasteful.

**The problem with TCP alone:** TCP does **not** encrypt the data. If you send a username and password over plain TCP (plain HTTP), anyone who can see the traffic on the way (for example, someone on the same public Wi-Fi) may be able to read it. This is where HTTPS comes in.

### 2.2 HTTP vs HTTPS

HTTPS is simply **HTTP + TLS**. TLS is a security layer that sits between HTTP and TCP and encrypts everything.

| HTTP | HTTPS |
|---|---|
| Data is not encrypted | Data is encrypted using TLS |
| An attacker on the path can read or change the data | Provides confidentiality (cannot read) and integrity (cannot change without being noticed) |
| URL starts with `http://` | URL starts with `https://` |
| No TLS handshake | TLS handshake happens before data is sent |
| (Extra) Default port 80 | (Extra) Default port 443 |

### The protocol stack
Each layer does one job and relies on the layer below it, a bit like a letter inside a locked box inside a courier package.

```
 +---------------------------------------------+
 |  HTTP   - Application layer                 |  "What to say"  (GET /users)
 +---------------------------------------------+
 |  TLS    - Security and encryption           |  "Lock it"      (encrypt)
 +---------------------------------------------+
 |  TCP    - Reliable transport                |  "Deliver it reliably, in order"
 +---------------------------------------------+
 |  IP     - Network addressing and routing    |  "Find the address"
 +---------------------------------------------+

   HTTP  over TCP          = plain HTTP
   HTTP  over TLS over TCP = HTTPS
```

### Interview tip
If asked "Is TCP secure?", the answer is no. TCP gives reliability, not security. Security (encryption) comes from TLS, which is why we use HTTPS.

---

## 3. SSL/TLS: Secure Communication

### In simple words
SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are protocols that make communication private and tamper-proof. SSL is the old version and is no longer considered safe. TLS is its modern successor. People still say "SSL certificate" out of habit, but today it is actually TLS. HTTPS uses TLS.

The goal is simple: nobody in the middle should be able to **read** or **change** the data travelling between client and server.

### 3.1 Encryption techniques
The lecture introduced two types.

#### A. Symmetric encryption
**One shared secret key** is used to both lock (encrypt) and unlock (decrypt) the data.

Analogy: you and your friend both have copies of the same house key. Either of you can lock or unlock the door.

```
          Secret key K                         Same key K
               |                                    |
               v                                    v
 +-----------+   encrypt   +----------------+   decrypt   +-----------+
 | Plaintext | ----------> | Encrypted data | ----------> | Plaintext |
 | (client)  |             |  (on network)  |             | (server)  |
 +-----------+             +----------------+             +-----------+
```

- **Advantages:** It is very fast and cheap for the computer, so it works well for large amounts of data.
- **Limitation:** Both sides must already have the same secret key. The hard question is how to share that key safely over an insecure network. If you just send the key, an attacker can grab it too.
- (Extra) Common example: AES.

#### B. Asymmetric encryption
Uses **a pair of keys** that are mathematically linked:
1. A **public key**, which you can give to anyone.
2. A **private key**, which you keep secret and never share.

Analogy: a post-office letterbox. Anyone can drop a letter in through the slot (encrypt with the public key), but only the owner with the private key can open the box and read the letters.

```
 SENDER                                                     RECEIVER
 (has receiver's                                            (has own
  public key)                                                private key)
    |                                                            ^
    |  encrypt with          +----------------+   decrypt with   |
    +----- PUBLIC key -----> | Encrypted data | -- PRIVATE key --+
                             +----------------+
```

- Data encrypted with the public key can only be decrypted with the matching private key.
- It also works the other way for **digital signatures**: the owner "signs" something with the private key, and anyone can verify the signature with the public key. This proves who sent it.
- **Advantages:** It helps build trust and safely set up shared keys, and the private key never has to be shared.
- **Limitation:** It is much slower and more expensive for the computer than symmetric encryption.
- (Extra) Common examples: RSA, Elliptic Curve (ECC).

### 3.2 Why does TLS use both?
This is a very common interview question.

- Asymmetric encryption solves the "how do we share a key safely?" problem, but it is slow.
- Symmetric encryption is fast, but it needs a shared key first.

So TLS uses the strengths of both:

| Operation | Mechanism used |
|---|---|
| Authentication (proving the server is real) and secure key establishment | Asymmetric cryptography |
| Actual data transfer | Symmetric encryption |

In simple words: use the slow but safe method **once** to agree on a secret key, then use the fast method with that key for all the actual data.

### 3.3 TLS Handshake
Before any secure data is sent, the client and server do a "handshake" to agree on settings and create the shared keys.

```
 CLIENT                                                SERVER
   |                                                      |
   | 1. Client Hello                                      |
   |    (supported TLS versions, cipher options) ------>  |
   |                                                      |
   | 2. Server Hello + Certificate                        |
   |  <------ (chosen settings, certificate with          |
   |           server's public key)                       |
   |                                                      |
   |   [Client verifies certificate]  (Extra)             |
   |                                                      |
   | 3. Key Establishment  <======================>       |
   |    (both sides create the same shared secret)        |
   |                                                      |
   | 4. Handshake Finished  <====================>        |
   |    (both derive symmetric session keys)              |
   |                                                      |
   | 5. Secure Data Transfer  <==================>        |
   |    (encrypted with SYMMETRIC session keys)           |
```

Step by step:
1. **Client Hello:** The client says "Here are the TLS versions and encryption methods I support."
2. **Server Hello and Certificate:** The server picks the settings and sends its **digital certificate**. The certificate is like an ID card. It proves the server's identity and contains its public key.
3. **Key Establishment:** Both sides use asymmetric cryptography to agree on a shared secret, without ever sending that secret openly.
4. **Handshake Completion:** Both sides confirm everything matched and create the same symmetric **session keys** from the shared secret.
5. **Secure Data Transfer:** All HTTP data is now encrypted with the fast symmetric session keys.

**The lecture's key takeaway:**
- Key exchange and authentication use **asymmetric** cryptography.
- Actual data transfer uses **symmetric** encryption.

**(Extra) How does the client trust the certificate?** The certificate is signed by a **Certificate Authority (CA)**, a trusted organization such as Let's Encrypt or DigiCert. Your browser or operating system already contains a list of trusted CAs. The client checks the CA's signature, the domain name and the expiry date. If anything is wrong, the browser shows a "Your connection is not private" warning. This check is what stops an attacker from pretending to be the real server (a **man-in-the-middle attack**).

**(Extra) Technical clarification.** In modern TLS (especially TLS 1.3), the client usually does **not** encrypt a session key with the server's public key. Instead, both sides use **ephemeral Diffie–Hellman**, a method where each side contributes a temporary value and both compute the same secret without ever sending it. The server's certificate and private key are used to *prove its identity* (sign the handshake). The high-level idea "asymmetric for setup, symmetric for data" stays exactly the same. TLS 1.3 also reduced the handshake to one round trip, which makes HTTPS faster.

**(Extra) Where TLS ends in a real system.** In most large systems, TLS is "terminated" at the **load balancer** or API gateway. This means the load balancer decrypts the traffic, and traffic inside the private data-centre network may be plain HTTP (or re-encrypted for stricter security). This is called **TLS termination** and is a useful phrase in HLD interviews.

### Interview tip
If asked "Why not use only asymmetric encryption?", say: "It is too slow for bulk data. So TLS uses asymmetric crypto only during the handshake to authenticate the server and agree on keys, then switches to fast symmetric encryption for the actual traffic."

---

## 4. Polling

### The problem
Imagine a user watching a **stock-price dashboard** (like Zerodha or Binance). The price changes every second, and the screen must show the latest price.

But remember the rule from Section 1: with HTTP, **the server cannot speak first**. The server knows the price changed, but it has no way to tell the client. So how does the client find out?

The simplest answer: the client keeps asking the server, "Anything new?" again and again. This is called **polling**.

> **Polling** is a technique where the client sends requests to the server periodically to check for new data.

There are two kinds:
1. Short polling
2. Long polling

### 4.1 Short Polling

#### In simple words
Short polling is like a child in the back seat of a car asking "Are we there yet?" every 5 minutes. The parent answers immediately every time, usually with "No."

The client sends an HTTP request at a **fixed interval** (for example, every 5 seconds). The server **answers immediately**, whether or not there is new data.

```
 CLIENT                                   SERVER
   |  --- Request 1 (t=0s) ------------->   |
   |  <-- "No new data" -----------------   |   immediate reply
   |                                        |
   |      ... wait 5 seconds ...            |
   |                                        |
   |  --- Request 2 (t=5s) ------------->   |
   |  <-- "No new data" -----------------   |
   |                                        |
   |      ... wait 5 seconds ...            |
   |                                        |
   |  --- Request 3 (t=10s) ------------>   |
   |  <-- "New notification!" -----------   |
   |                                        |
   |      ... and the cycle continues ...   |
```

Steps:
1. The client sends an HTTP request.
2. The server immediately responds with the current data, or says "no update".
3. The client waits for the fixed interval (for example, 5 seconds).
4. The client sends the next request, and the cycle repeats.

#### Example: checking for notifications every 5 seconds

| Time | Client request | Server response |
|---|---|---|
| 0 sec | Request 1 | No new data |
| 5 sec | Request 2 | No new data |
| 10 sec | Request 3 | New notification |
| 15 sec | Request 4 | No new data |
| 20 sec | Request 5 | No new data |

Out of 5 requests, only 1 was useful. The other 4 were wasted work for both the client and the server.

#### Short polling pseudocode
```
void fetchDataFromServer() {
    Response response = makeHTTPRequest();
    if (response.status == 200) processData(response.body);
    else handleError(response.status);
}

void initiateShortPolling() {
    while (true) {
        fetchDataFromServer();
        wait(5 seconds);          // fixed interval
    }
}
```
The client simply fetches, waits a fixed time, and fetches again.

#### Disadvantages of short polling
1. **High server load:** The server must handle a request every few seconds from every client, even when there is nothing new. (Extra) With 1 million users polling every 5 seconds, that is about 200,000 requests per second, mostly useless.
2. **Unnecessary network traffic:** Most responses carry the same old data or just "nothing changed", and each one also carries HTTP headers.
3. **Not real-time:** The server cannot push an update the moment it happens. It must wait for the client to ask.
4. **Latency depends on the interval:** If an event happens just after a request finishes, the client only finds out at the next request, nearly 5 seconds later. In the worst case, the delay is about one full interval.

**The trade-off you cannot escape:** a shorter interval means fresher data but more load, and a longer interval means less load but staler data.

**Key takeaway:** Short polling is simple to build, but frequent requests create unnecessary traffic and server load, and the client only learns about updates at its next scheduled request.

### 4.2 Long Polling

#### In simple words
Long polling is like calling a shop and asking, "Tell me when the new phone arrives." Instead of saying "no" and hanging up, the shopkeeper says, "Stay on the line," and only speaks when the phone arrives (or when they finally have to hang up after a while). Then you immediately call again.

The client sends a request, and the server **holds it open** (does not reply) until:
- new data becomes available, **or**
- a timeout is reached (for example, 30 seconds).

When the server responds, the client processes the data and **immediately sends a new request**.

```
 CLIENT                                   SERVER
   |  --- Request 1 ------------------->    |
   |                                        |  holds request open...
   |                                        |  (waiting for an event)
   |                                        |  ... event happens!
   |  <-- Response: new data -----------    |
   |                                        |
   |  --- Request 2 (immediately) ----->    |
   |                                        |  holds request open...
   |                                        |  ... timeout, no event
   |  <-- Response: timeout / empty ----    |
   |                                        |
   |  --- Request 3 (immediately) ----->    |
   |                 ...                    |

   Result: near-real-time updates
```

Steps:
1. The client sends an HTTP request.
2. The server does not respond immediately. It keeps the request waiting.
3. When an event happens, the server sends the response right away.
4. The client receives and processes the data.
5. The client immediately sends another long-polling request.

#### Example: a chat application
- The client asks, "Any new messages?"
- The server holds the request open.
- A friend sends a message, so the server replies immediately with it.
- The client shows the message and immediately sends a new "any new messages?" request.

The client does not need to keep asking every few seconds. It waits efficiently.

#### Long polling pseudocode
```
void initiateLongPolling() {
    while (true) {
        Response response = makeHTTPRequest();     // may wait a long time
        if (response.status == 200)    processData(response.body);
        else if (response.isTimeout()) { /* no update, just ask again */ }
        else                           handleError(response.status);
    }
}
```
The key difference from short polling: there is **no `wait(5 seconds)`**. The next request starts as soon as the previous one completes.

#### Advantages of long polling
1. **Fewer wasted requests:** The server does not send empty answers every few seconds; it waits until it has something useful.
2. **Lower latency:** The server replies the moment new data appears, instead of waiting for the next scheduled request.
3. **Near-real-time:** It feels almost live to the user, and it works with normal HTTP everywhere.

#### Limitations of long polling
1. **Pending requests use resources:** The server must keep many requests open while waiting. (Extra) Old thread-per-request servers struggle with this; event-driven servers (like Node.js or Netty) handle it much better.
2. **Long-lived connections cost memory:** Each waiting request uses some memory and a connection.
3. **A new request after every response:** Each time, the client must send a new request with full HTTP headers. If updates are very frequent, this becomes almost as wasteful as short polling.
4. **Edge cases must be handled:** Timeouts, reconnections, and messages that arrive in the small gap *between* one response and the next request can be missed unless the client sends "give me everything after message ID X". (Extra) Load balancers and proxies may also cut idle connections, so the timeout must be shorter than theirs.

### 4.3 Short Polling vs Long Polling

| Parameter | Short Polling | Long Polling |
|---|---|---|
| When the request is sent | At fixed intervals | Immediately after the previous response |
| Server response | Immediate | Delayed until an event or a timeout |
| Connection | Normal request-response | Request held open while waiting |
| Empty responses | Frequent | Fewer |
| Network traffic | Generally higher | Generally lower when updates are rare |
| Latency | Depends on interval | Usually lower |
| Server resource usage | Processing many repeated requests | Holding many pending requests |
| Real-time suitability | Limited | Better, near-real-time |

**The fundamental difference:**
- **Short polling:** The client asks again and again at regular intervals.
- **Long polling:** The client asks once and waits until the server has something to say.

### Interview tip
Do not dismiss short polling. It is a perfectly good choice when updates are rare and a few seconds of delay is fine (for example, checking a food order's status every 30 seconds, or a background job's progress). Say this in the interview; it shows good judgment instead of always choosing the "fanciest" option.

---

## 5. WebSockets

### The problem
Even long polling still follows the "client asks, server answers" model. After every single answer, the client must open a new request. Now think of apps where data flows **constantly and in both directions**:
- Chat applications (WhatsApp Web, Slack)
- Live stock-market dashboards (Zerodha, Binance)
- Online multiplayer games
- Real-time notifications
- Collaborative apps (Google Docs)

Here, the server needs to send data **at any moment**, without waiting for a request. WebSockets solve this.

### 5.1 What are WebSockets?

#### In simple words
HTTP is like sending letters: every message needs a new envelope, and you only get a reply after you write. A WebSocket is like a **phone call**: you dial once, the line stays open, and both people can talk whenever they want, even at the same time.

> **WebSocket** is a protocol that allows **full-duplex, bidirectional communication over a single, persistent TCP connection.**

Let us break down the terms:
- **Bidirectional:** Both the client and the server can send messages to each other. The server no longer needs to wait to be asked.
- **Full-duplex:** Both sides can send and receive **at the same time**, like a phone call, not like a walkie-talkie where only one person can talk at a time.
- **Single persistent TCP connection:** The connection is opened once and stays open, so many messages can flow without creating a new HTTP request for each one.

```
 +----------+                                     +----------+
 |          |  ======= persistent connection ===  |          |
 |  CLIENT  |  ---- message ---------------->     |  SERVER  |
 |          |  <------------------ message ----   |          |
 |          |  <------------------ message ----   |          |
 |          |  ---- message ---------------->     |          |
 +----------+                                     +----------+

  Both sides send independently, any time, over ONE open connection.
```

Unlike polling, the server never has to wait for the client's next request before delivering an update.

### 5.2 How is a WebSocket connection established?

An important point: **a WebSocket connection starts as a normal HTTP request.** The client asks the server, "Can we upgrade this connection to WebSocket?" If the server agrees, it replies with:

> **HTTP status code `101 Switching Protocols`**

This means: "Yes, I agree. From now on we stop speaking HTTP on this connection and speak WebSocket."

#### Step 1: The client sends an HTTP upgrade request
```
GET /stream HTTP/1.1
Host: stream.example.com
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: <random-value>
```

| Header | Purpose |
|---|---|
| `Connection: Upgrade` | Tells the server the client wants to change (upgrade) the connection |
| `Upgrade: websocket` | Says which protocol to switch to |
| `Sec-WebSocket-Version` | The WebSocket protocol version (13 is the standard) |
| `Sec-WebSocket-Key` | A random value used in the handshake |

#### Step 2: The server accepts the upgrade
```
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Accept: <computed-value>
```
The `101` status confirms the switch.

(Extra) The `Sec-WebSocket-Accept` value is calculated by the server from the client's `Sec-WebSocket-Key`. This proves the server really understands WebSocket and is not some old server or cache accidentally replying. It is **not** a security or authentication feature. Authentication is usually done with a token or cookie sent during this handshake.

#### Step 3: WebSocket communication begins
After the handshake:
- The connection stays open.
- The client can send messages to the server at any time.
- The server can send messages to the client at any time.
- No new HTTP requests are needed for each message.

```
 CLIENT                                         SERVER
   |                                              |
   |  ---- HTTP GET + Upgrade: websocket ----->   |   (1) normal HTTP
   |  <--- HTTP 101 Switching Protocols ------    |   (2) server agrees
   |                                              |
   |  ========= WebSocket established =========   |
   |                                              |
   |  <========= bidirectional messages ======>   |   (3) free two-way talk
   |  <=========================================> |
```

(Extra) Why start with HTTP at all? Because it lets WebSockets use the same ports (80 and 443) as normal web traffic, so they pass through firewalls and proxies that already allow HTTP.

### 5.3 Practical example: Binance WebSocket

The instructor showed WebSockets live on **Binance** (a crypto exchange, where prices change every moment).

How to see it yourself in Chrome Developer Tools:
1. Open the **Network** tab.
2. Select the **WS** filter (shows only WebSocket connections).
3. Click the WebSocket request.
4. Look at the **Headers** section.

The screenshot showed:
```
Request URL:    wss://stream.binance.com/stream
Request Method: GET
Status Code:    101 Switching Protocols
```

Some response headers:
```
Connection: upgrade
Upgrade: websocket
Sec-WebSocket-Accept: ...
Sec-WebSocket-Extensions: ...
```

What this proves: Binance first sends a normal HTTP `GET`, the server replies `101 Switching Protocols`, and from then on live prices stream over the WebSocket. (Extra) If you click the **Messages** tab next to Headers, you can see the price updates arriving continuously.

**Remember:**
- `ws://` is a WebSocket connection **without** encryption (like `http://`).
- `wss://` is a WebSocket connection **secured with TLS** (like `https://`). Production systems should always use `wss://`.

### 5.4 Basic WebSocket implementation (JavaScript)
```
const socket = new WebSocket("wss://example.com/stream");

socket.onopen    = () => { console.log("Connected"); socket.send("Hello Server"); };
socket.onmessage = (event) => { console.log(event.data); };   // server pushed data
socket.onclose   = () => { console.log("Connection closed"); };
socket.onerror   = (error) => { console.log("WebSocket error", error); };
```
Notice that there is no loop and no repeated request. The client opens the connection once, and `onmessage` simply runs whenever the server decides to send something.

### 5.5 Advantages of WebSockets
1. **Bidirectional:** Both client and server can start communication at any time.
2. **Full-duplex:** Both can send and receive at the same moment.
3. **Low latency:** No new HTTP request or connection setup per message, so messages arrive almost instantly.
4. **Persistent connection:** One connection carries many messages, and each message has a tiny frame header instead of full HTTP headers.
5. **Great for real-time apps:** It is ideal when updates must flow continuously.

### (Extra) Disadvantages and challenges of WebSockets
These are very commonly asked in HLD interviews, because WebSockets are easy to use but hard to **scale**.

1. **Stateful connections:** Each client is attached to **one specific server** for a long time. Normal HTTP servers are stateless (any server can handle any request), but WebSocket servers are not. This makes scaling and deployments harder.
2. **Many open connections:** One server may need to hold tens or hundreds of thousands of open connections, which uses memory and file descriptors.
3. **Cross-server messaging:** If user A is connected to Server 1 and user B to Server 2, how does A's chat message reach B? You need a shared messaging layer, usually a **pub/sub system** such as Redis Pub/Sub or Kafka.

```
  User A                                                 User B
    |                                                      ^
    | ws                                                ws |
    v                                                      |
 +----------+    publish     +-------------+   deliver  +----------+
 | WS Server| -------------> |  Pub/Sub    | ---------> | WS Server|
 |    1     |                | (Redis /    |            |    2     |
 +----------+                |  Kafka)     |            +----------+
                             +-------------+
   + a "connection registry" (which user is on which server), often in Redis
```

4. **Load balancing:** The load balancer must support WebSocket upgrades and long-lived connections. Since connections last a long time, the load can become uneven across servers.
5. **Reconnection logic:** Mobile networks drop often. The client must reconnect (with **exponential backoff**, meaning it waits longer after each failed try) and fetch any messages it missed.
6. **Heartbeats:** Idle connections can be silently killed by proxies. Ping/pong messages every few seconds keep the connection alive and detect dead clients.
7. **No built-in HTTP features:** Things like caching, simple retries and standard status codes do not apply to individual WebSocket messages.

### When should we use WebSockets?
Use WebSockets when the app needs **frequent, low-latency, two-way** communication:
- **Chat apps:** users continuously send and receive messages.
- **Stock trading platforms:** prices are pushed to clients the moment they change.
- **Multiplayer games:** players exchange actions in real time.
- **Collaborative editors:** one user's change must instantly appear for others.

### Interview tip
When you choose WebSockets in a design (for example, "Design WhatsApp"), immediately mention how you will scale them: "WebSocket servers behind a load balancer, a connection registry to know which server each user is on, and Redis Pub/Sub or Kafka to route messages between servers, plus heartbeats and reconnect with backoff." This one sentence covers most follow-up questions.

---

## 6. Server-Sent Events (SSE)

### In simple words
SSE is like subscribing to a radio station. You tune in once, and the station keeps sending you news. You can listen, but you cannot talk back through the radio. If you want to say something, you must call the station separately (send a normal HTTP request).

> **SSE** is a technique for real-time **one-way** communication: from the **server to the client** only.

This means:
- The client opens the connection.
- The server keeps sending events through it whenever it has new information.
- The client receives the updates on that same open connection.
- The client **cannot** send messages back over the SSE connection. For client-to-server messages, it uses normal HTTP requests (for example, a `POST`).

### 6.1 How does SSE work?

The client sends a normal HTTP request with a special header:
```
GET /events HTTP/1.1
Host: example.com
Accept: text/event-stream
```
`Accept: text/event-stream` means "I want to receive a continuous stream of events, not a single response."

The server then **keeps the response open** and writes new events into it whenever something happens.

```
 CLIENT                                         SERVER
   |                                              |
   |  --- GET /events                             |
   |      Accept: text/event-stream ---------->   |   (1) client asks for stream
   |                                              |
   |  <== event stream established ============   |   (2) response stays open
   |                                              |
   |  <--------- event: new notification ------   |   (3) server pushes
   |  <--------- event: price update ----------   |       whenever it wants
   |  <--------- event: progress 80% ----------   |   (4) client keeps receiving
   |                                              |
           Direction: SERVER --> CLIENT only
```

(Extra) Useful details:
- The server replies with the header `Content-Type: text/event-stream`, and each event is plain text, for example `data: {"price": 101.5}` followed by a blank line.
- In the browser, the built-in `EventSource` API handles SSE and **automatically reconnects** if the connection drops. It also sends a `Last-Event-ID` header, so the server can resend events the client missed. With WebSockets, you would have to build this yourself.
- SSE is plain HTTP, so it works through most proxies, load balancers and firewalls without special setup.
- Limitation: SSE only sends **text** (not binary). Over old HTTP/1.1, browsers allow only about 6 connections per domain, so many tabs can hit that limit; HTTP/2 removes this problem.
- Real-world example: AI chat apps stream the answer word by word to the browser using SSE-style streaming.

### 6.2 SSE vs WebSockets

| Parameter | SSE | WebSockets |
|---|---|---|
| Communication | Unidirectional | Bidirectional |
| Direction | Server to Client | Client and Server, both ways |
| Protocol | HTTP streaming | WebSocket protocol (after HTTP handshake) |
| Connection | Persistent HTTP response | Persistent WebSocket connection |
| Full-duplex | No | Yes |
| (Extra) Data type | Text only | Text and binary |
| (Extra) Auto-reconnect | Built into browser (`EventSource`) | Must build yourself |
| Typical use | Notifications, live feeds | Chat, games, trading |

### When should we use SSE?
Use SSE when the **server mainly pushes** updates and the client does not need to talk back on the same connection:
- Live notifications
- Server status updates
- Live news feeds or sports scores
- Progress updates for long-running tasks (for example, "your video is 60% processed")

### Interview tip
Many candidates jump to WebSockets for everything. If the data only flows from server to client (live scores, notifications, a stock ticker the user only watches), say: "SSE is simpler here. It is plain HTTP, has automatic reconnection, and I do not need two-way communication." This shows you pick the simplest tool that fits.

---

## 7. Overall Comparison: Polling vs WebSockets vs SSE

This is the most important revision table from this lecture.

| Feature | Short Polling | Long Polling | WebSockets | SSE |
|---|---|---|---|---|
| Communication | Request-response | Request-response | Full-duplex | Unidirectional |
| Direction | Client starts each request | Client starts each request | Both directions | Server to client |
| Persistent connection | No | Request held open | Yes | Yes |
| Server push | No | Only through the waiting request | Yes | Yes |
| Update latency | Depends on interval | Low | Very low | Low |
| HTTP-based | Yes | Yes | HTTP handshake, then WebSocket | Yes |
| (Extra) Complexity to scale | Low | Medium | High (stateful) | Medium |
| Best suited for | Simple periodic updates | Near-real-time updates | Interactive real-time systems | Server-to-client updates |

```
                     How fresh and how two-way does it need to be?

  Short Polling  -->  Long Polling  -->  SSE  -------------->  WebSockets
  (simplest,         (near real-time,   (real-time push,      (real-time,
   most wasteful)     still HTTP)        server to client)     both directions,
                                                               hardest to scale)
```

### 7.1 Which approach should we choose?

```
                    Do you need real-time updates?
                       /                    \
                     No                      Yes
                     |                        |
              SHORT POLLING        Does the CLIENT also send frequent
       (rare updates, a few         real-time messages back?
        seconds' delay is OK)         /                   \
                                    Yes                    No
                                     |                      |
                                WEBSOCKETS          SSE (preferred)
                           (chat, games, trading)   or LONG POLLING
                                                    (if SSE / WebSockets
                                                     are not possible)
```

- **Short Polling:** Use it when updates are rare and simplicity matters more than instant delivery.
- **Long Polling:** Use it when you need near-real-time updates but WebSockets are not needed or not possible. (Extra) It is also a common **fallback** when a network blocks WebSockets; libraries like Socket.IO do this automatically.
- **WebSockets:** Use them when you need continuous, two-way, low-latency communication.
- **SSE:** Use it when the server needs to keep pushing updates, but the client does not need to send messages back on the same connection.

(Extra) A small correction to the lecture's progression `HTTP -> Short Polling -> Long Polling -> WebSockets -> SSE`: SSE is not an "upgrade" after WebSockets. It is a **simpler alternative** for the one-way case. Think of the progression as "how we solved the server-cannot-speak-first problem", with WebSockets and SSE as two different modern answers.

### (Extra) Real-world examples of what companies use

| App feature | Usual choice | Why |
|---|---|---|
| WhatsApp / Slack chat | WebSockets (or similar persistent connections) | Two-way, instant messages |
| Zerodha / Binance live prices | WebSockets | Very frequent updates, low latency |
| Swiggy / Zomato order status | Polling, SSE or push notifications | Updates are occasional |
| AI chat streaming the answer | SSE-style streaming | Only server to client |
| Live cricket score widget | SSE or polling | Server pushes, user only reads |

---

## Quick Revision Cheat Sheet

```
HTTP      : client asks, server answers. Server cannot speak first.
Methods   : GET read | POST create | PUT replace | PATCH partial | DELETE remove
            Idempotent: GET, PUT, DELETE. Not idempotent: POST.   (Extra)
TCP       : reliable, ordered, error-checked, connection-oriented. NOT encrypted.
HTTPS     : HTTP + TLS + TCP + IP. Port 443. SSL = old, TLS = modern.
Symmetric : one shared key, fast, used for bulk data (AES).
Asymmetric: public + private key, slow, used for auth + key setup (RSA/ECC).
TLS flow  : Client Hello -> Server Hello + Certificate -> key exchange
            -> session keys -> symmetric encrypted data.
Certificate: server's ID card, signed by a trusted CA.            (Extra)

Short poll: ask every N sec, instant reply. Simple, wasteful, delay up to N sec.
Long poll : server holds request until data or timeout, client re-asks at once.
            Near real-time, holds pending requests.
WebSocket : HTTP GET + Upgrade: websocket -> 101 Switching Protocols
            -> one persistent, full-duplex, bidirectional TCP connection.
            ws:// plain, wss:// TLS. Hard part: scaling (stateful, pub/sub,
            heartbeats, reconnect).                                (Extra)
SSE       : Accept: text/event-stream. Server -> client only. Plain HTTP,
            auto-reconnect with EventSource, text only.
Choose    : rare updates -> short poll | one-way push -> SSE
            two-way real-time -> WebSocket | fallback -> long poll
```

---

## Self-Test (from the lecture, with answers)

1. **Which HTTP status code indicates a successful WebSocket upgrade?** `101 Switching Protocols`.
2. **Which technique holds an HTTP request open until an update is available?** Long polling.
3. **Which communication mechanism is full-duplex?** WebSockets.
4. **Which header is used by an SSE client?** `Accept: text/event-stream`.
5. **Which encryption is generally used for bulk data transfer in TLS?** Symmetric encryption.
6. **What is the main drawback of short polling?** Frequent unnecessary requests.

---

## Likely Interview Questions

1. **What is the difference between short polling and long polling?**
   Hint: Short polling asks at fixed intervals and always gets an immediate reply. Long polling sends a request that the server holds until there is data or a timeout, and then the client immediately asks again.

2. **Why is long polling better than short polling?**
   Hint: Fewer empty responses and lower latency, because the server answers the moment data arrives. But the server still holds pending requests, and the client must send a new request after every response.

3. **Why do we need WebSockets when we already have long polling?**
   Hint: Long polling is still request-response and pays full HTTP overhead per message. WebSockets keep one persistent, full-duplex connection where both sides send freely with tiny per-message overhead.

4. **What does HTTP 101 Switching Protocols mean?**
   Hint: The server accepted the client's request to switch this connection from HTTP to another protocol, such as WebSocket.

5. **Is WebSocket communication bidirectional? Is SSE?**
   Hint: WebSocket yes, both sides send over the same connection. SSE no, only server to client; the client uses separate HTTP requests to send data.

6. **Why does HTTPS use both asymmetric and symmetric encryption?**
   Hint: Asymmetric is safe for authentication and key setup but slow. Symmetric is fast for bulk data. So use asymmetric once in the handshake, then symmetric for the data.

7. **What is the difference between TCP and WebSockets?**
   Hint: TCP is a transport-layer protocol for reliable delivery of bytes. WebSocket is an application-level protocol that runs on top of TCP and adds persistent, message-based, two-way communication.

8. **(Extra) How do you scale WebSockets to millions of users?**
   Hint: Many WebSocket servers behind a load balancer that supports upgrades, a connection registry (user to server) in Redis, Pub/Sub or Kafka to route messages across servers, heartbeats to detect dead connections, and client reconnection with exponential backoff.

9. **(Extra) When would you choose SSE over WebSockets?**
   Hint: When data only flows server to client (notifications, live scores, AI response streaming). SSE is simpler, plain HTTP, and has automatic reconnection built in.

10. **(Extra) How does a browser know it is talking to the real server and not an attacker?**
    Hint: The server's TLS certificate is signed by a trusted Certificate Authority. The browser checks the signature, domain name and expiry date. This prevents man-in-the-middle attacks.

11. **(Extra) What happens if a WebSocket connection drops? How do you avoid losing messages?**
    Hint: The client reconnects with backoff and sends the ID of the last message it received; the server (or a message store) resends everything after that ID.

12. **(Extra) What is idempotency, and which HTTP methods are idempotent?**
    Hint: Repeating the request gives the same final state. GET, PUT and DELETE are idempotent; POST is not, which is why payment APIs use idempotency keys.

13. **(Extra) Design question: you are building a live cricket score page for 10 million viewers. Which approach?**
    Hint: Viewers only receive data, so SSE (or even short polling every few seconds through a CDN) is simpler and cheaper than WebSockets. Explain the trade-off between freshness and load.
