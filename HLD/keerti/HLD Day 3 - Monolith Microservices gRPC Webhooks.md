# HLD Notes: Day 3: Monolith, Microservices, gRPC and Webhooks

## What this lesson covers
1. Monolith architecture: building the whole app as one piece
2. Microservices architecture: building the app as many small pieces
3. Monolith vs microservices: how to compare them, and why it is always a trade-off
4. Moving from a monolith to microservices (the Strangler Fig and Branch by Abstraction patterns)
5. How microservices talk to each other: RPC and gRPC
6. Webhooks: letting other systems tell you when something happens
7. (Extra) Other microservices topics that interviewers often ask about

A small note before we start: anything marked **(Extra)** was not on the instructor's whiteboard. I added it because it often comes up in HLD interviews.

---

## 1. Monolith Architecture

### In simple words
A monolith is an application where **every feature is written in one codebase, built into one program, and run together as one unit**. The word "monolith" means "one big stone", and that is a good picture to keep in mind.

Think of a small restaurant where one person takes orders, cooks, serves and handles the bill. Everything happens in one place, which is simple and works well while the restaurant is small.

### Example: a food delivery app (like Swiggy or Zomato)

```
┌──────────────────────────────────────┐
│          FOOD DELIVERY APP           │
│          (one single codebase)       │
│                                      │
│   - Sign up                          │
│   - Order management                 │
│   - Users                            │
│   - Restaurants                      │
│   - Delivery                         │
│   - ...                              │
└──────────────────────────────────────┘
        |  built into ONE executable (one program)
        v  which runs on ONE machine (or identical copies of it)
```

### The four things that make an app a monolith
- **Single codebase.** All the code lives in one repository, so every developer works in the same project.
- **One executable.** When you build the project, you get one output (for example a single `.jar` file or a single binary), and that one output is the whole application.
- **One project.** Sign up, orders, delivery and everything else are just folders or modules inside the same project.
- **The entire code runs on one machine.** Because all the modules sit in the same running program, one module talks to another with an ordinary **function call**. Function calls happen in memory, so they are very fast.

```
 Request --> [Module A] --> [Module B] --> [Module C] --> [Module D]
             |___________ all inside ONE running program ___________|
                     (plain function calls, no network involved)
```

### Advantages of a monolith
When the team and the product are still small, a monolith makes life easy in many ways:

| Area | Why it is easy in a monolith |
|---|---|
| **Development** | There is only one project to set up and understand, so a new developer can get started quickly and see how all the parts connect. |
| **Testing** | You can test a full user journey (sign up, then order, then delivery) in one place, without starting many separate systems. |
| **Deployment** | You release one program, one time. There is no need to coordinate many releases. |
| **Debugging** | A request stays inside one program and writes to one set of logs, so following it step by step is simple. |
| **Tracking performance** | It is easy to see which part is slow. Calls between modules are fast function calls, so there is no network delay. |
| **Infra cost** | You need fewer servers and less setup, so it usually **costs less**, especially for small apps. |

### Disadvantages of a monolith
As the app and the team grow, some problems start to appear:
- **You are locked into one technology.** The whole app has to use one language and framework. If the payments module would work better in Go but the app is written in Java, you can't easily mix them.
- **Single point of failure (SPOF).** A "single point of failure" is one part whose failure brings down everything. In a monolith, a serious bug in one module (for example a memory leak in Delivery) can crash the whole app, including Sign up and Orders.
- **(Extra) Scaling is all or nothing.** "Scaling" means adding more capacity to handle more users. If only the Orders feature is busy, you still have to make copies of the **entire** app, which wastes resources.
- **(Extra) Releases slow down as the team grows.** Even a tiny change means rebuilding and redeploying everything. When many teams edit the same codebase, they also run into each other's changes (merge conflicts) more often.

---

## 2. Microservices Architecture

### In simple words
In a microservices architecture, the app is split into a **collection of small, self-contained services**. Each service looks after one business feature, runs as its own program, and is deployed on its own. Services talk to each other over the **network**.

Going back to the restaurant: imagine it grows into a large restaurant with separate counters for orders, cooking, billing and delivery, each with its own staff. Each counter can work, grow or be replaced without stopping the others. They do have to keep passing messages to each other, though.

```
        ┌──────────┐          ┌─────────────┐
        │ Sign up  │          │  User Mgmt  │
        │ service  │          │  service    │
        └──────────┘          └─────────────┘

   ┌──────────┐      ┌──────────────┐
   │ Delivery │      │  Restaurant  │
   │ service  │      │  service     │
   └──────────┘      └──────────────┘

 Each box has its own code, its own deployment, and usually its own database.
 The boxes talk to each other over the NETWORK (HTTP, gRPC or message queues).
```

### Advantages of microservices
- **Scaling one part at a time.** If Orders is very busy at dinner time, you can run 10 copies of the Order service while Sign up runs only 2. You pay only for what each part really needs.
- **Freedom to choose technology.** Each team can pick the language and database that suit its service best. For example, analysis could use Python while payments uses Java.
- **No single point of failure.** If the Delivery service crashes, people can still sign up and browse restaurants. The problem stays inside one service instead of taking down the whole app.
- **Agile teams.** Each small team owns its service and can build, test and release it on its own schedule, without waiting for everyone else.

### Disadvantages of microservices
These benefits come with real costs, and it helps to be honest about them:
- **More services to build.** Every service needs its own repository, setup, configuration and boilerplate code, which adds up to more work overall.
- **Harder to debug.** One user request may pass through five services. When something breaks, the first question is "which service failed?", and that takes effort to answer. (Extra: special tools called distributed tracing help here. See section 7.)
- **Many deployments.** Every service has its own release pipeline, so there are many deployments to manage and keep in sync.
- **Higher infra cost.** More services means more servers, containers, load balancers and monitoring tools.
- **More management work.** Someone has to watch, maintain and keep healthy all of these moving parts.
- **Communication overhead and higher latency.** "Latency" means the delay before you get a response. In a monolith, modules use fast in-memory function calls. Microservices have to send requests over the network, which is slower and can sometimes fail.
- **No standardisation.** When every team makes its own choices, you can end up with different languages, styles and tools across the company, and the system becomes harder to understand as a whole.

---

## 3. Monolith vs Microservices: Side by Side

| Point | Monolith | Microservices |
|---|---|---|
| Structure | One codebase, one executable | Many small, self-contained services |
| Development | Easy to start | More work, because there are many services |
| Testing and debugging | Easy | Harder to find which service failed |
| Deployment | One deployment | Many separate deployments |
| Speed of internal calls | Fast function calls | Slower network calls |
| Infra cost | Lower | Higher |
| Scaling | Must scale the whole app | Can scale each service on its own |
| Technology choice | One tech stack for everything | Each service can use different tech |
| Failure | One bug can crash everything | Failures usually stay inside one service |
| Speed of large teams | Slows down as teams grow | Teams can work and release independently |

### It is always a trade-off: the Prime Video story
It is easy to assume that microservices are always the "modern" and better choice, but that is not true. Amazon **Prime Video** had a system for checking video quality that was built as microservices. Those services were sending huge amounts of data to each other all the time, so the network communication and the infrastructure bill became very expensive. The team moved that system **back to a monolith** and reported cutting its infrastructure cost by about **90%**.

The lesson is that neither style always wins. The right choice depends on the problem you are solving.

**Interview tip:** avoid saying "microservices are better." A balanced answer sounds like this: *"I would start with a monolith while the product and team are small, because it is simpler and cheaper. I would move to microservices when scaling, team size or release speed starts to become a real problem."*

---

## 4. Migration: Moving from a Monolith to Microservices

Many real companies start with a monolith and later break it into microservices. The instructor used **Zerodha**, a stock broker, as the example.

### The example: Zerodha

```
              ┌──────────────────────────────┐        ┌───────────┐
   User ----> │           ZERODHA            │ -----> │  BSE/NSE  │
              │        (Stock Broker)        │        │ (Exchange)│
              │                              │        └───────────┘
              │      Buy / Sell stocks       │
              └──────────────────────────────┘
```
A user opens Zerodha to buy or sell stocks. Zerodha then sends those orders to the stock exchange (BSE or NSE), where the actual trade happens.

### Step A: Break the app into domains, subdomains and modules
Before splitting anything, we first need a clear picture of what the app does. We group the work into **domains** (big business areas), then split each domain into **subdomains** or **modules** (smaller jobs inside that area).

| Domain (big area) | Subdomains / Modules (smaller jobs) |
|---|---|
| **Buy / Sell** | Buy, Sell |
| **Auth** (login and identity) | Registration, Sign in |
| **Payments** | Receive payments |
| **Reports** | Weekly and monthly reports |
| **Analysis** | Stock analysis, User profit and loss (P&L), Stock data |
| **Order Management** | Order placement, Order trading, Order cancellation |

```
 Domain  -->  Subdomain  -->  Module  -->  possible Microservice
```

### "How micro should a microservice be?"
This is a very common question, and the honest answer is "not too big and not too small."
- If each service is **too big**, you have really just built several smaller monoliths and kept most of the old problems.
- If each service is **too small** (for example, one service for every tiny function), you end up with a huge number of network calls, deployments and servers, and the cost and complexity explode.
- **A good rule of thumb** is to split by **business capability**, which means one service for each meaningful area of the business, such as Auth, Payments or Orders.

### Which parts should become separate services?

```
┌───────────────────────────────────────────┐
│           PROJECT EXECUTABLE              │
│   [ ] [ ] [ ] [ ]                         │
│      [ ] [ ] [ ]     (many modules)       │
└───────────────────────────────────────────┘

   Pulled out as separate executables (microservices):
   [Sign up]    [Payment]    [Order Mgmt]    [Logging & Monitoring]  (crossed out)
```
- **Sign up, Payment and Order Management** are good candidates, because each one is a clear, self-contained business feature.
- **Logging and monitoring** was crossed out. It is not a business feature. It is something **every** service needs, and that kind of shared need is called a **cross-cutting concern**. Instead of making it a separate business service, it is usually handled with shared libraries and tools (for example the ELK stack, Prometheus or Grafana) that every service plugs into.

Once we know what to move, we need a safe way to move it. Switching everything off and rewriting the whole app in one go is very risky, so engineers use gradual patterns instead. The instructor covered two of them.

---

### 4.1 The Strangler Fig Pattern

**Where the name comes from:** a strangler fig is a plant that grows around an old tree. Over many years it slowly covers the tree until the fig stands on its own and the old tree is gone. We do the same thing with software: new services slowly grow around the old monolith and take over its work, one feature at a time.

**The three steps**
1. **Identify** the feature you want to move out first (in the lecture, this was Payments).
2. **Build** a new microservice that does the same job.
3. **Redirect requests** so that they go to the new microservice instead of the monolith.

```
                ┌──────────────────────────────┐
                │           MONOLITH           │
                │  [Sign in]  [Order Mgmt]     │
                │  [Analysis] [Payments] (X)   │  <- old payments code removed later
                └──────────────^───────────────┘
                               |  all other requests
                               |
   Client --> ┌────────────────┴──────────────┐
              │  Reverse Proxy / API Gateway  │   <- the EXTRA component
              └────────────────┬──────────────┘
                               |  /payments requests
                               v
                     ┌──────────────────┐
                     │ Payments Service │   (the new microservice)
                     └──────────────────┘
```

**How it works in practice**
- We place a **reverse proxy** or **API gateway** in front of everything. You can think of it as a receptionist who looks at each visitor and points them to the right room. (API gateways are explained in more detail in section 7.)
- At first, the gateway sends **every** request to the monolith. Once the new Payments service is ready, we tell the gateway to send `/payments` requests to the new service. Everything else still goes to the monolith.
- When the new service has been running smoothly for a while, we **delete the old payments code** from the monolith (the red circle on the whiteboard).
- We repeat this, feature by feature, until the monolith is either gone or very small.

**The trade-off**
- **Downside:** adding an extra component means adding extra latency. Every request now makes one more stop at the gateway before reaching the real service.
- **Upside:** the move is gradual and safe. (Extra: if the new service has problems, you can quickly send traffic back to the old monolith code while you fix them.)

Strangler Fig works best when the feature is reached **from outside**, meaning requests come into the system from users or clients.

---

### 4.2 Branch by Abstraction

Sometimes the feature you want to move isn't called from outside. Other modules **inside** the monolith call it directly in code. A gateway at the front door never sees those internal calls, so the Strangler Fig approach can't redirect them. Branch by Abstraction solves that case.

An **abstraction** here simply means a middle layer, like a common doorway. Instead of every module reaching directly into the notification code, they all go through this one doorway. Later, we can quietly change what is behind the doorway without the callers noticing.

**Example from the lecture:** both Order Management and Payments send notifications (SMS, email) using code inside the monolith.

```
BEFORE and DURING the move:
┌───────────────────────── MONOLITH ──────────────────────────┐
│                                                             │
│   [Order Mgmt]              [Payments]                      │
│        |  (direct call X)        |  (direct call X)         │
│        v                         v                          │
│   ┌──────────────────────────────────────────┐              │
│   │     Notification Abstraction Layer       │  <- the      │
│   └────────────────────┬─────────────────────┘     doorway  │
│                        |                                    │
│                        v  (old code)                        │
│               [Notification Sender]                         │
└────────────────────────┼────────────────────────────────────┘
                         |
                         |  AFTER: the layer sends calls here instead
                         v
              ┌───────────────────────┐
              │ Notification Service  │  (the new microservice)
              └───────────────────────┘
```

**The three steps**
1. **Build an abstraction layer** for the feature, and change all the callers so that they use this layer instead of calling the old code directly. (On the whiteboard, the direct arrows from Order Mgmt and Payments are crossed out.)
2. **Create the new microservice** for that feature (here, the Notification Service).
3. **Redirect requests** from the abstraction layer to the new microservice. The callers don't change at all, because they still talk to the same layer.

(Extra) Teams often put a **feature flag** inside the abstraction layer. A feature flag is a simple on/off switch in configuration. It lets you move traffic to the new service slowly, and switch back to the old code immediately if something goes wrong.

**Strangler Fig vs Branch by Abstraction**

| | Strangler Fig | Branch by Abstraction |
|---|---|---|
| Where the calls come from | Outside the app (client requests) | Inside the app (other modules) |
| What does the redirecting | A reverse proxy or API gateway | An abstraction layer inside the code |
| What gets added | A gateway, which adds an extra network hop | A layer in the code |

---

## 5. How Microservices Talk to Each Other: RPC and gRPC

### The problem we are solving
In a monolith, when Order Management wants to take a payment, it just calls a function:

```java
// inside Order Management
{
    paymentObj.makePayment();   // a simple, fast, in-memory function call
}
```

After moving to microservices, Payment lives in a **different program, often on a different machine**. That simple function call now has to travel across the network. In other words, **the function call becomes a network call.**

```
 [Order Service] ------ network ------> [Payment Service]

 In a real system, many services call each other, so there are LOTS of network calls:
          ┌──> [S2] ──> [S3]
 --> [S1]       |         |
                v         v
              [S4]      [S5]
```

Because there are so many of these calls, we want them to be **as fast as possible** and **as easy to write as a normal function call**. That is exactly the goal of RPC.

### 5.1 RPC (Remote Procedure Call)
A **procedure** is just another word for a function, such as `sort()`. **Remote** means "somewhere else," usually another machine.

So **RPC** means: *calling a function that is running in a different program or process (often on another machine), as quickly as possible, in a way that feels just like calling a local function in your own program.*

```
  Service A                                  Service B
  ─────────                                  ─────────
  result = payment.makePayment(order)  ---->  makePayment(order) { ... }
         ^                                             |
         └─────────────────── result <─────────────────┘

  In the code it looks like a normal function call,
  but behind the scenes it travels over the network.
```

The nice part is that the developer doesn't have to write networking code by hand. The RPC framework handles sending the request and bringing back the answer.

### 5.2 gRPC
**gRPC** is a popular RPC framework that **Google** created and released as **open source**, so anyone can use it for free.
- It is mainly used for communication **between microservices**, inside a company's own internal network.
- It runs on top of **HTTP/2**, which in turn runs on top of **TCP** (the basic protocol that makes sure data arrives reliably and in order).

```
┌──────────────── Internal Network (inside the company) ────────────────┐
│                                                                       │
│           [Service A] ───────> [Service B]                            │
│                 |                   |                                 │
│                 └────> [Service C] <┘                                 │
│                                                                       │
│           These are gRPC calls, sent over HTTP/2 and TCP              │
└───────────────────────────────────────────────────────────────────────┘
```

To see why gRPC is fast, it helps to first look at how a normal web request works.

### 5.3 First, a normal HTTP (REST) call
When one service calls another using regular HTTP, the message has two parts:
- **Headers:** information *about* the message, such as what type of data it contains (`content-type`) and how big it is (`content-length`).
- **Payload (body):** the actual data, usually written in **JSON** format.

```
 ┌───────────────┐                         ┌───────────────┐
 │ App layer     │   Headers + Payload     │ App layer   ^ │
 │      |        │                         │             | │
 │      v        │                         │             | │
 │ Transport     │ ─────── network ──────> │ Transport     │
 └───────────────┘                         └───────────────┘

 Headers:  content-type: application/json
           content-length: 123
 Payload:  { "name": "Rahul", "orderId": 42 }     <- JSON, which is plain text
```

JSON is easy for humans to read, which is great. But because it is plain text, it is **larger** than it needs to be. It also takes extra time to convert (**encode**) your data into JSON before sending, and to convert (**decode**) it back on the other side.

### 5.4 Why gRPC is faster
gRPC improves on this in two main ways.

**Reason 1: it uses HTTP/2, which supports multiplexing.**
"Multiplexing" means sending many requests and responses **at the same time over one connection**, instead of one after another.

```
 HTTP/1.1: one request at a time on a connection (like a single-lane road)
   req1 --> <-- res1     req2 --> <-- res2       (each one waits its turn)

 HTTP/2: many requests at once on ONE connection (like a multi-lane highway)
   req1 -->
   req2 -->            <-- res2
   req3 -->   <-- res1        <-- res3            (no waiting in line)
```
(Extra) HTTP/2 also compresses the headers and keeps the connection open for reuse, which saves even more time.

**Reason 2: it sends data in binary using Protocol Buffers, instead of JSON text.**

```
   JSON (text, larger, slower)   ---->   BINARY (compact, faster)
```
- **Protocol Buffers** (often called **Protobuf**) is Google's format for turning data into compact binary bytes. Turning data into bytes like this is called **serialization**.
- Protobuf is **language agnostic** (also called **language neutral**). That means a service written in Java and a service written in Go can talk to each other without any trouble. You describe your data once in a `.proto` file, and tools automatically generate the matching code for each language.

(Extra) Here is a small example of a `.proto` file, just so you know what it looks like:
```proto
service PaymentService {
  rpc MakePayment (PaymentRequest) returns (PaymentResponse);
}
message PaymentRequest {
  int64 order_id = 1;
  double amount  = 2;
}
message PaymentResponse {
  bool success = 1;
}
```

**Why binary makes such a difference:** imagine sending a big order with many items, like this:
```json
{ "order": [ { "itemId": 1, ... }, { "itemId": 2, ... }, ... ] }
```
In JSON, the field names (like `"itemId"`), quotes and brackets are repeated as text for every single item. Binary skips most of that repetition, so the message is much smaller. Smaller messages travel faster and are quicker to decode, which gives **lower latency and higher performance**.

### 5.5 The full gRPC flow, step by step

```
         ORDER SERVICE                                PAYMENT SERVICE
   ┌──────────────────────┐                     ┌──────────────────────┐
   │     gRPC Client      │                     │     gRPC Server      │
   └─────────┬──^─────────┘                     └─────────^──┬─────────┘
             v  |                                         |  v
   ┌──────────────────────┐                     ┌──────────────────────┐
   │  Encoding / Decoding │  (Protobuf)         │  Encoding / Decoding │
   └─────────┬──^─────────┘                     └─────────^──┬─────────┘
             v  |                                         |  v
   ┌──────────────────────┐   HTTP/2 over TCP   ┌──────────────────────┐
   │      Transport       │ <─────────────────> │      Transport       │
   └──────────────────────┘                     └──────────────────────┘
```
1. Order Service calls `makePayment()` on its **gRPC client**. To the developer, this looks like an ordinary function call.
2. The request data is **encoded** into compact binary using Protobuf.
3. The binary message travels over **HTTP/2 and TCP** to the Payment Service.
4. Payment Service **decodes** the message back into normal data, and its **gRPC server** runs the real `makePayment()` function.
5. The answer travels back along the same path in reverse, and Order Service receives the result.

### 5.6 (Extra) REST vs gRPC: when to use which
This comparison comes up often in interviews.

| Point | REST (HTTP/1.1 + JSON) | gRPC (HTTP/2 + Protobuf) |
|---|---|---|
| Data format | JSON text, easy for humans to read | Binary, compact and fast |
| Speed | Slower | Faster, with lower latency |
| Contract (the agreed message format) | Loose, described in documentation | Strict, defined in a `.proto` file |
| Works in web browsers | Yes, directly | Only partly (needs an add-on called gRPC-Web) |
| Streaming (sending a continuous flow of data) | Limited | Built in, in both directions |
| Best used for | Public APIs, browsers and mobile apps | **Internal service-to-service** communication |

**Interview tip:** a good, simple answer is: *"I would use REST for public-facing APIs because it is simple and works everywhere, and gRPC for internal calls between microservices because it is faster and has a strict contract."*

---

## 6. Webhooks

### The problem (Zerodha example)
Let's go back to Zerodha. Zerodha needs to know when something changes on another system that it doesn't control. That could be the stock exchange (BSE/NSE) or another partner (a "2nd party" or "3rd party"). For example, a stock price might move from **99 to 100**, or an order might get executed.

```
 ┌─────────────┐                             ┌───────────┐
 │  2nd Party  │                             │           │
 └─────────────┘    ┌──────────────────┐     │  BSE/NSE  │
                    │     ZERODHA      │ <── │           │   price: 99 -> 100
                    │                  │ <── │           │
                    └──────────────────┘     └───────────┘

 How does Zerodha find out that something changed?
   Option 1 - Polling    (crossed out): keep asking "anything new?" again and again
   Option 2 - WebSocket  (crossed out): keep a connection open all the time
   Better   - Event      : the other side TELLS Zerodha when something happens -> WEBHOOK
```

Let's look at why the first two options were crossed out:
- **Polling** is like calling a shop every five minutes to ask, "Has my parcel arrived yet?" Most of the time the answer is "no," so most of those calls are wasted effort for both sides.
- **WebSocket** keeps a connection permanently open between the two systems. That is great for constant, real-time, two-way chatter, but it is heavy and unnecessary when updates come only now and then.
- **An event-based approach** is like the shop saying, "Leave your number and we'll call you when the parcel arrives." Nobody wastes effort, and you hear about it right away. That is what a webhook does.

### In simple words
A **webhook** is an automatic message that one system sends to another **when a particular event happens**. You give the other system a URL (a web address on your server). Whenever the event happens, that system sends an HTTP request (usually a **POST**) with the event details to your URL.

An easy way to remember it: **"Don't call us, we'll call you."**

### Example: GitHub
```
 A developer pushes code
          |
          v
 ┌──────────────┐   event: "push"       ┌──────────────────────┐
 │    GitHub    │ ─── HTTP POST ──────> │  Your server's URL   │ ──> send an email
 └──────────────┘   (JSON with details) │  /webhooks/github    │     or start a build
                                        └──────────────────────┘
```
On the whiteboard, GitHub receives a push, and that event triggers an email being sent. Many companies use this exact setup to run their tests or deploy their code automatically every time someone pushes.

### (Extra) How a webhook works, step by step
1. **Register.** You tell the provider (for example GitHub, Razorpay or Stripe) which URL to call, for example `https://myapp.com/webhooks/payment`.
2. **An event happens.** For example, someone pushes code, a payment succeeds, or an order is filled.
3. **The provider sends a POST request** to your URL with the event details, usually as JSON.
4. **Your server handles it** and quickly replies with `200 OK` to say "got it."

### What webhooks are used for
- **Event-driven architecture.** This is a style of design where systems *react to events* as they happen, instead of repeatedly asking whether something has changed.
- **Automation.** Examples include starting a build when code is pushed, emailing a receipt when a payment succeeds, or posting an alert to Slack.

### (Extra) Polling vs WebSocket vs Webhook

| | Polling | WebSocket | Webhook |
|---|---|---|---|
| Who starts the communication | The client keeps asking | Either side, over an always-open connection | The server sends a message when the event happens |
| Connection | A new request each time | One long-lasting connection | A new HTTP request for each event |
| Best for | Simple cases, or checks that happen rarely | Real-time, two-way updates for users (chat apps, live stock prices on screen) | **Server-to-server** event notifications |
| Wasted effort | High, because many replies say "nothing new" | The connection uses resources even when idle | Low, because messages are sent only when something happens |

### (Extra) Things to take care of when receiving webhooks
These are good points to mention in an interview, because they show you have thought about what happens in real life:
- **Security.** Anyone could try sending fake requests to your webhook URL. Providers usually sign each request with a secret key (often using a method called **HMAC**), and your server should check that signature before trusting the message.
- **Retries and duplicates.** If your server is down or slow, the provider will usually **retry** and send the same event again. Your code must be **idempotent**, which means handling the same event twice has the same result as handling it once. For example, a payment event received twice must not credit money twice. A common fix is to store each event's ID and ignore any ID you have already processed.
- **Respond quickly.** Reply with `200 OK` right away, and do any slow work in the background (for example by putting it in a queue). If you take too long, the provider may think the delivery failed and send it again.

---

## 7. (Extra) Other Microservices Topics Interviewers Often Ask About

The instructor's notes didn't cover these, but they come up very often once you say "microservices" in an interview. Knowing them at a basic level will help you answer follow-up questions with confidence.

### 7.1 API Gateway
**In simple words:** an API gateway is the **single front door** of your system. Every request from outside comes through it, and it decides which microservice should handle that request. It is the same component we saw in the Strangler Fig pattern.

```
                         ┌──> [User Service]
Client ──> [API Gateway] ┼──> [Order Service]
                         └──> [Payment Service]
```
Its common jobs are:
- **Routing:** sending `/orders` to the Order Service and `/pay` to the Payment Service.
- **Authentication:** checking the user's login token once at the door, so every service doesn't have to repeat that work.
- **Rate limiting:** stopping a single client from sending too many requests and overloading the system.
- **Load balancing:** spreading requests evenly across several copies of the same service.

One thing to be careful about: the gateway is itself a possible single point of failure, so in real systems you run several copies of it behind a load balancer.

### 7.2 Service Discovery
**The problem:** in microservices, copies of a service are started and stopped all the time, so their network addresses (IP addresses) keep changing. How does the Order Service know where to find the Payment Service right now?

**The solution:** every service registers its current address in a shared "phone book" called a **service registry**. When one service wants to call another, it looks up the address there instead of using a fixed, hard-coded address. Common tools include Consul, Eureka and the built-in DNS in Kubernetes.

```
[Payment Service #1] ──register──> ┌───────────────────┐
[Payment Service #2] ──register──> │ Service Registry  │
                                   └─────────^─────────┘
[Order Service] ── "Where is Payment?" ──────┘
```

### 7.3 Synchronous vs Asynchronous Communication
Services can talk to each other in two styles, and choosing the right one matters a lot.

- **Synchronous (sync):** the caller sends a request and **waits** for the answer before moving on, like a phone call. REST and gRPC are usually used this way.
- **Asynchronous (async):** the caller drops a message into a **message queue** and carries on with its work. The receiver picks up the message whenever it is ready, like leaving a letter in a post box. Common tools are Kafka and RabbitMQ.

```
Sync:   [Order] ──request──> [Payment] ──reply──> [Order]    (Order waits)

Async:  [Order] ──message──> [ Queue ] ──message──> [Notification]
                                                    (Order does not wait)
```

| | Synchronous | Asynchronous |
|---|---|---|
| Does the caller wait? | Yes | No |
| If the receiver is down | The call fails | The message waits safely in the queue until the receiver is back |
| Use it when | You need the answer immediately (for example, checking an account balance) | The work can happen a little later (for example, sending an email or updating reports) |

### 7.4 Database per Service
In a good microservices design, **each service owns its own data and its own database**. If another service needs that data, it asks the owning service through its API instead of reading the database directly.

The reason is independence. If many services share one database, a small change to a table for one service can break the others, and the services are no longer truly separate. The cost of this approach is that you can no longer run one simple SQL query (a `JOIN`) or one database transaction across data owned by different services. That leads to the next topic.

### 7.5 Distributed Transactions and the Saga Pattern
**The problem:** placing an order may need three services, Order, Payment and Stock, and each has its own database. In a monolith, one database transaction would make sure that either all three steps succeed or none do. Across separate databases, that simple guarantee is gone.

**The Saga solution:** split the work into a chain of smaller local steps. If any step fails, run **compensating actions**, which are "undo" steps that reverse the work already done.

```
Create Order ──> Take Payment ──> Reserve Stock   (this step FAILS)
                       |
                       v
                Refund Payment ──> Cancel Order    (compensating "undo" actions)
```
There are two common ways to run a saga:
- **Choreography:** there is no central controller. Each service listens for events and reacts on its own, like dancers who each know their part.
- **Orchestration:** one coordinator service tells each step what to do and when, like a conductor leading an orchestra.

### 7.6 Handling Failures Between Services
In microservices, network calls will sometimes fail, so the system needs to expect this and handle it gracefully.
- **Timeouts.** Never wait forever for a reply. Set a time limit, and treat the call as failed if it takes longer.
- **Retries with backoff.** If a call fails, try again, but wait a little longer each time (for example 1 second, then 2, then 4), so you don't overwhelm a service that is already struggling. Only retry actions that are **idempotent** (safe to repeat).
- **Circuit breaker.** If a service keeps failing, stop calling it for a short while and return a fallback response instead. This prevents one broken service from slowing down or crashing all the services that depend on it, a problem known as a **cascading failure**. The name comes from the electrical circuit breaker in your home, which cuts the power when something goes wrong.

```
CLOSED (calls go through normally) ──too many failures──> OPEN (calls blocked, use fallback)
        ^                                                         |
        └──── a test call succeeds ──── HALF-OPEN <──── wait a bit┘
```

### 7.7 Observability: seeing what is going on inside
Because debugging is harder in microservices (as we saw in section 2), teams rely on three kinds of tools:
- **Centralized logging:** collect the logs from every service in one place so you can search them together (for example, the ELK stack).
- **Metrics:** track numbers such as response time and error rate over time, and show them on dashboards (for example, Prometheus with Grafana).
- **Distributed tracing:** attach one ID to each request and follow it across every service it passes through, so you can see exactly where it slowed down or failed (for example, Jaeger or Zipkin).

---

## Quick Revision Cheat Sheet
```
MONOLITH          = one codebase, one executable, one machine
                    easy and cheap to start, but one tech stack and a single point of failure
MICROSERVICES     = many small, self-contained services
                    scale separately, flexible tech, failures stay contained, agile teams
                    but harder debugging, many deployments, higher cost, network latency
TRADE-OFF         = Prime Video moved one system from microservices back to a monolith (~90% cheaper)
HOW TO SPLIT      = Domain -> Subdomain -> Module, split by business capability
                    logging/monitoring is a cross-cutting concern, not a business service
STRANGLER FIG     = identify -> build new service -> redirect via API gateway (extra hop = extra latency)
BRANCH BY ABSTR.  = build abstraction layer -> build service -> redirect from the layer (for internal calls)
RPC               = call a function on another machine as if it were local
gRPC              = by Google, open source; HTTP/2 (multiplexing) + Protobuf (binary) = fast; for internal calls
WEBHOOK           = automatic HTTP POST to your URL when an event happens ("we'll call you")
                    secure with signatures, make handlers idempotent, reply fast
(Extra) GATEWAY   = single front door: routing, auth, rate limiting, load balancing
(Extra) DISCOVERY = registry ("phone book") to find services' current addresses
(Extra) SYNC/ASYNC= wait for a reply (REST/gRPC) vs drop a message in a queue (Kafka/RabbitMQ)
(Extra) DATA      = database per service; Saga with compensating "undo" steps for multi-service work
(Extra) FAILURES  = timeouts, retries with backoff, circuit breaker
(Extra) OBSERVE   = central logs, metrics, distributed tracing
```

## Likely Interview Questions
1. **When would you choose a monolith over microservices?**
   When the team and product are small. A monolith is simpler to build, test and deploy, and cheaper to run.
2. **What new problems do microservices bring?**
   Network latency, harder debugging, many deployments, higher cost, and keeping data consistent across services.
3. **How would you move a monolith to microservices without downtime?**
   Move one feature at a time. Use the Strangler Fig pattern with an API gateway for requests that come from outside, and Branch by Abstraction for calls made inside the code.
4. **How do you decide how big a microservice should be?**
   Split by business capability or domain (Auth, Payments, Orders), not by every small function.
5. **Why is gRPC faster than REST?**
   HTTP/2 multiplexing lets many requests share one connection at the same time, and Protobuf sends compact binary data instead of JSON text.
6. **Why not use gRPC for a public API used by web browsers?**
   Browsers don't support gRPC fully, and REST with JSON is simpler for outside developers to use.
7. **When would you use a webhook, polling or a WebSocket?**
   A webhook for server-to-server event notifications, polling for simple or rare checks, and a WebSocket for real-time two-way updates shown to users.
8. **How do you make a webhook receiver reliable?**
   Verify the signature, make the handler idempotent so duplicate events are safe, and reply quickly while doing heavy work in the background.
9. **How do you keep data consistent across microservices?**
   Give each service its own database and use the Saga pattern, with compensating actions if a step fails.
10. **What happens if the Payment Service is down when someone places an order?**
    Use timeouts and retries with backoff, add a circuit breaker so the failure doesn't spread, or put the payment request in a queue to process once the service is back.

---

*Note: two screenshots of this lecture could not be attached (probably about webhooks). Section 6 uses standard webhook concepts and may need to be checked against the lecture.*
