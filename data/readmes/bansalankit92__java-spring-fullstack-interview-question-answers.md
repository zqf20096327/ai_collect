# Java, Spring, Microservices & System Design Interview Guide (Junior to Senior)

One place to prepare for backend and full-stack interviews: **system design (HLD and LLD), distributed systems, DSA, microservices, Java (8 to 25), OOP and design patterns, Spring Boot (2 to 4), Hibernate, SQL, Redis, MongoDB, Kafka, REST, gRPC, GraphQL, Docker, Kubernetes, cloud (AWS, GCP, Azure), React, Next.js, Node.js, testing, senior/staff leadership and AI/LLMs.**

Answers are written in **simple English**, with a real-life story first, a small example, a simple diagram where it helps, and a **"Say this in the interview"** line you can use as it is.

> 📱 **Study on your phone: [interviewprep.ankitbansal.dev](https://interviewprep.ankitbansal.dev/)** — search any topic, swipe one card at a time, follow a plan, revise with flashcards.
>
> Started in 2019, rebuilt in 2026 for modern Java and senior-level interviews.
> Want to help? Read [CONTRIBUTING.md](CONTRIBUTING.md).

**Table of contents**

- [How to use this guide](#how-to-use-this-guide)
- [What to learn first (learning order)](#what-to-learn-first-learning-order)
- [Study plans](#study-plans)
  - [2-week plan](#2-week-plan)
  - [1-month plan](#1-month-plan)
  - [2-month plan](#2-month-plan)
  - [6-week FDE plan](#6-week-fde-plan)
- [Crash course (last-minute preparation)](#crash-course-last-minute-preparation)
  - [The day before (about 6 hours)](#the-day-before-about-6-hours)
  - [The last hour](#the-last-hour)
  - [One-page sheet](#one-page-sheet)
  - [FDE interview: the day before](#fde-interview-the-day-before-about-6-hours)
  - [FDE one-page sheet](#fde-one-page-sheet)
- [Top 20 questions to master first](#top-20-questions-to-master-first)
- [Behavioral questions](#behavioral-questions)
- [System Design](#system-design)
- [General Topics](#general-topics)
  - [DS Algo](#ds-algo)
  - [OOPS](#oops)
  - [Principles](#principles)
  - [Clean Code](#clean-code)
  - [Design Patterns](#design-patterns)
  - [Object Oriented Design](#object-oriented-design)
- [Backend](#backend)
  - [Java](#java)
  - [Spring](#spring)
  - [Database Connectivity - JDBC, Spring JDBC & JPA, Hibernate](#database-connectivity---jdbc-spring-jdbc--jpa-hibernate)
  - [Unit Testing](#unit-testing)
  - [Node.js](#nodejs)
- [Web Services](#web-services)
  - [SOAP Web Services](#soap-web-services)
  - [RESTful Web Services](#restful-web-services)
- [Databases](#databases)
  - [SQL, transactions and locking](#sql-transactions-and-locking)
  - [MongoDB](#mongodb)
  - [MySQL](#mysql)
- [Microservices](#microservices)
  - [Microservices patterns](#microservices-patterns)
  - [Microservices questions](#microservices-questions)
  - [Apache Kafka](#apache-kafka)
  - [Docker](#docker)
  - [Kubernetes](#kubernetes)
  - [Redis](#redis)
  - [Akka](#akka)
- [Frontend](#frontend)
  - [General](#general)
  - [Js](#js)
  - [HTML](#html)
  - [CSS](#css)
  - [Next.js](#nextjs)
- [AI and LLMs](#ai-and-llms)
- [Forward Deployed Engineer (FDE)](#forward-deployed-engineer-fde)
- [Production-ready apps](#production-ready-apps)
- [Questions to ask the interviewer](#questions-to-ask-the-interviewer)
- [Open source contributions](#open-source-contributions)

## How to use this guide

1. **Pick a plan** below: [2 weeks](#2-week-plan), [1 month](#1-month-plan) or [2 months](#2-month-plan). Interview tomorrow? Go to the [crash course](#crash-course-last-minute-preparation).
2. **Read the question first. Try to answer it out loud** before you read the answer. Speaking is the skill you are training.
3. **Draw it.** For system design, draw boxes and arrows on paper or [Excalidraw](https://excalidraw.com).
4. **Add your own story.** For each topic, think: "Where did I use this at work? What went wrong?" Senior interviews are won with real stories.
5. **Tick the day and commit.** Each plan has one row per day. Mark it done and push. Small daily progress beats a big weekend.

Every answer follows the same shape:

| Part | Why it is there |
|---|---|
| **In one line** | Your first sentence in the interview |
| **Story** | Helps you remember and explain |
| **How it works** | The real details |
| **Diagram / Example** | Show, don't only tell |
| **Good and bad** | Seniors always talk about trade-offs |
| **Say this in the interview** | Ready-made answer in simple words |
| **They may ask next** | Follow-up questions |

## What to learn first (learning order)

Not sure what to pick? The topics build on each other. Go step by step, from the top. Inside a step, read from left to right.
The [study app](https://interviewprep.ankitbansal.dev/) has the same groups. It shows AI, system design and FDE first, then the rest in this order.

| Step | Area | Read in this order | Why it comes here |
|---|---|---|---|
| 1 | **Java and DSA** | [Java](docs/java.md) → [Core Java deep dive](docs/java-core.md) → [OOP, SOLID, design patterns](docs/oop-clean-code.md) → [Streams](docs/java-streams.md) → [Concurrency](docs/java-concurrency.md) → [DSA: the coding round](docs/dsa-coding-round.md) | The language is the base for everything else. Solve 2 DSA problems every day from day 1. |
| 2 | **Databases** | [Transactions and locking](docs/databases.md) → [SQL](docs/sql.md) → [Redis](docs/redis.md) → [MongoDB](docs/mongodb.md) | Hibernate and system design both need SQL, transactions and caching. |
| 3 | **Spring and Hibernate** | [Spring and Spring Boot](docs/spring.md) → [Spring questions](docs/spring-questions.md) → [Hibernate and JPA](docs/hibernate-jpa.md) → [Spring ecosystem](docs/spring-ecosystem.md) → [Testing](docs/spring-testing.md) → [Debugging Spring Boot](docs/spring-debugging.md) | Needs Java and SQL. Learn the core first, then the libraries on top of it. |
| 4 | **APIs and messaging** | [REST APIs and web services](docs/web-services.md) → [gRPC, GraphQL, WebSockets](docs/api-protocols.md) → [Kafka](docs/kafka.md) | How services talk to each other. Kafka comes last because the microservices patterns in step 5 use it. |
| 5 | **System design** | [Basics](docs/system-design.md) → [Case studies](docs/system-design.md#case-studies) → [Distributed systems](docs/distributed-systems.md) → [Microservices patterns](docs/microservices.md) → [Low-level design](docs/lld-case-studies.md) | Uses everything from steps 1 to 4. |
| 6 | **Production** | [Docker and Kubernetes](docs/docker-kubernetes.md) → [Cloud](docs/cloud.md) → [Production-ready apps](docs/production-ready.md) | How the system you designed is deployed, watched and fixed. |
| 7 | **Frontend and Node.js** (full-stack roles) | [JavaScript](docs/javascript.md) → [TypeScript](docs/typescript.md) → [CSS and Tailwind](docs/css-tailwind.md) → [Frontend UI and web](docs/frontend-ui.md) → [React](docs/react.md) → [Next.js](docs/nextjs.md) → [Node.js](docs/nodejs.md) → [Testing](docs/js-testing.md) | JavaScript first. React, Next.js and Node.js all stand on it. |
| 8 | **AI and LLMs** | [Basics](docs/ai-llm-basics.md) → [RAG](docs/ai-rag.md) → [Workflows and agents](docs/ai-agents-workflows.md) → [Production](docs/ai-production.md) → [AI system design](docs/ai-system-design.md) → [Inference and fine-tuning](docs/ai-inference-training.md) → [Projects](docs/ai-projects.md) → [Coding with AI assistants](docs/ai-coding-assistants.md) | Easier after system design, because the same building blocks come back. |
| 9 | **Forward Deployed Engineer** (only for that role) | [The role](docs/forward-deployed-engineer.md) → [Python](docs/python-for-java-engineers.md) → [Data engineering](docs/data-engineering.md) → [Enterprise integration](docs/enterprise-integration.md) → [Customer skills](docs/fde-customer-skills.md) | Same order as the [6-week FDE plan](#6-week-fde-plan). |
| 10 | **Interview day** | [Senior and staff engineering](docs/senior-engineering.md) → [Behavioral questions](#behavioral-questions) → [Crash course](#crash-course-last-minute-preparation) → [Questions to ask the interviewer](#questions-to-ask-the-interviewer) | The last days before the interview. |

**Interview date is close?** Use a [study plan](#study-plans) instead. The plans start with system design on purpose, because it is asked the most in senior interviews. This table is for learning from the base up and for filling gaps.

## Study plans

**Every day, in every plan:**
- **Coding:** solve 2 problems (pattern of the week below). Time-box 40 minutes each. Use the [16 patterns and 47 problems](docs/dsa-coding-round.md) and its [4-week DSA plan](docs/dsa-coding-round.md#a-4-week-dsa-plan).
- **Speak:** explain today's topic out loud for 2 minutes. Record yourself on the phone if you can.
- **Revise:** read yesterday's "Say this in the interview" lines once more (10 minutes).
- **Commit:** tick the day (✅) in the plan table and push. Commit message: `day-07: caching`.

**Coding pattern of the week** (use it for the daily 2 problems):

| Week | Pattern |
|---|---|
| 1 | Arrays, hashing, two pointers |
| 2 | Sliding window, stack, queue |
| 3 | Binary search, linked list |
| 4 | Trees, BST, recursion |
| 5 | Graphs (BFS, DFS, topological sort) |
| 6 | Heap, intervals, greedy |
| 7 | Dynamic programming |
| 8 | Mixed, timed (like a real interview) |

The 2-week plan uses weeks 1–2 only, mixed. The 1-month plan uses weeks 1–4.

**Switching to a Forward Deployed Engineer role?** Use the [6-week FDE plan](#6-week-fde-plan) instead. It adds Python, data engineering, enterprise integration and customer skills on top of this guide.

### 2-week plan

For: interviews already scheduled. About **6–8 hours a day**. Focus only on what is asked most.

| Day | Study | Practice | Done when you can... |
|---|---|---|---|
| 1 | [How to answer a system design question](docs/system-design.md#how-to-answer-a-system-design-question), [Capacity estimation](docs/system-design.md#capacity-estimation) | Estimate numbers for 3 systems (orders, chat, video) | do the "1M orders per day" math without notes |
| 2 | [Scaling](docs/system-design.md#vertical-vs-horizontal-scaling), [Stateless services](docs/system-design.md#stateless-services), [Load balancing](docs/system-design.md#load-balancing), [Caching](docs/system-design.md#caching), [CDN](docs/system-design.md#cdn) | Draw a 3-tier app with cache and CDN | explain cache-aside and 2 cache problems |
| 3 | [Replication](docs/system-design.md#database-replication-read-replicas), [Sharding](docs/system-design.md#partitioning-and-sharding), [Consistent hashing](docs/system-design.md#consistent-hashing), [Consistency](docs/system-design.md#database-consistency-strong-vs-eventual), [CAP](docs/system-design.md#cap-theorem), [Indexes](docs/system-design.md#database-indexes) | Pick a shard key for orders, chat, and users | say when you need strong vs eventual consistency |
| 4 | [Message queues](docs/system-design.md#message-queues-and-pubsub), [WebSockets vs SSE](docs/system-design.md#long-polling-vs-websockets-vs-server-sent-events), [Unique IDs](docs/system-design.md#unique-id-generation), [Rate limiting](docs/system-design.md#rate-limiting-algorithms) | Design a [rate limiter](docs/system-design/rate-limiter.md) (30 min) | draw token bucket and explain it |
| 5 | [Monolith vs microservices](docs/microservices.md#monolith-vs-microservices), [Sync vs async](docs/microservices.md#sync-vs-async-communication), [Saga](docs/microservices.md#saga-pattern), [Outbox](docs/microservices.md#transactional-outbox-pattern), [Idempotency](docs/microservices.md#idempotency) | Draw the order saga with compensations | explain the "dual write" problem |
| 6 | [Timeouts](docs/microservices.md#timeouts), [Retries + jitter](docs/microservices.md#retry-with-exponential-backoff-and-jitter), [Circuit breaker](docs/microservices.md#circuit-breaker), [Bulkhead](docs/microservices.md#bulkhead), [API gateway](docs/microservices.md#api-gateway-and-bff) | Explain what happens when payment service is slow | describe circuit breaker states |
| 7 | [Kafka basics](docs/kafka.md#kafka-basics-in-simple-words), [Partitions](docs/kafka.md#kafka-partitions-and-consumer-groups), [Ordering](docs/kafka.md#kafka-message-ordering), [Delivery](docs/kafka.md#kafka-delivery-guarantees), [Duplicates](docs/kafka.md#handling-duplicate-events) | **Mock 1:** [Amazon order processing](docs/system-design/amazon-order-processing.md) (45 min) | guarantee order per customer and handle duplicates |
| 8 | [SQL joins](docs/databases.md#sql-joins-and-self-join), [Transactions](docs/databases.md#transactions-and-isolation-levels), [Locking](docs/databases.md#optimistic-vs-pessimistic-locking) | Do 5 of the [SQL query problems](docs/sql.md#sql-query-problems-with-answers) by hand (2nd highest salary, top N per group) | explain optimistic vs pessimistic with the "last seat" story |
| 9 | [Java concurrency story](docs/java-concurrency.md), [Virtual threads](docs/java.md#virtual-threads) | Write a thread-safe counter 3 ways | explain race condition, volatile, deadlock |
| 10 | [Java 8 to 25](docs/java.md#java-8-to-17-to-21-to-25-what-changed), [JVM memory](docs/java.md#jvm-memory-basics), [G1 vs ZGC](docs/java.md#g1-vs-zgc) | Rewrite one old Java 8 class with records, switch, sealed | list 3 changes per LTS version |
| 11 | [Spring Boot 2 to 4](docs/spring.md#spring-boot-2-to-3-to-4-what-changed), [MVC vs WebFlux](docs/spring.md#spring-mvc-vs-webflux), [Spring Core](docs/spring.md#spring-core-ioc-beans-and-annotations) (DI, [scopes](docs/spring.md#bean-scopes-singleton-prototype-and-web-scopes), [AOP proxies](docs/spring.md#how-spring-aop-works-proxies)), [@Transactional](docs/spring-ecosystem.md#transactional-deep-dive) | Explain why `@Transactional` fails on self-call | explain auto-configuration and bean lifecycle |
| 12 | [Case studies](docs/system-design.md#case-studies): [news feed](docs/system-design/news-feed.md) + [WhatsApp](docs/system-design/whatsapp.md) | **Mock 2:** design WhatsApp (45 min) | handle offline users and message order |
| 13 | [Case studies](docs/system-design.md#case-studies): [BookMyShow](docs/system-design/bookmyshow-ticket-booking.md) + [YouTube](docs/system-design/youtube-video-streaming.md) | **Mock 3:** design BookMyShow (45 min) | stop double booking of the same seat |
| 14 | [Behavioral questions](#behavioral-questions), [Crash course](#crash-course-last-minute-preparation) | Say 6 STAR stories out loud | answer "tell me about yourself" in 2 minutes |

### 1-month plan

For: you have a few weeks before interviews start. About **4–5 hours a day**. Sundays are for a mock interview and revision.

| Day | Study | Practice / Mock |
|---|---|---|
| 1 | [How to answer a system design question](docs/system-design.md#how-to-answer-a-system-design-question) | Read the 60-minute plan, try it on "URL shortener" |
| 2 | [Capacity estimation](docs/system-design.md#capacity-estimation) | Do numbers for orders, chat, video |
| 3 | [Scaling](docs/system-design.md#vertical-vs-horizontal-scaling), [Stateless services](docs/system-design.md#stateless-services), [Load balancing](docs/system-design.md#load-balancing) | Draw a 3-tier app |
| 4 | [Caching](docs/system-design.md#caching), [CDN](docs/system-design.md#cdn) | List cache problems and fixes |
| 5 | [Replication](docs/system-design.md#database-replication-read-replicas), [Sharding](docs/system-design.md#partitioning-and-sharding), [Consistent hashing](docs/system-design.md#consistent-hashing) | Pick shard keys for 3 systems |
| 6 | [Consistency](docs/system-design.md#database-consistency-strong-vs-eventual), [CAP](docs/system-design.md#cap-theorem), [SQL vs NoSQL](docs/system-design.md#sql-vs-nosql), [Indexes](docs/system-design.md#database-indexes) | Choose a database for 5 use cases |
| 7 | **Mock:** [URL shortener](docs/system-design/url-shortener.md) + [rate limiter](docs/system-design/rate-limiter.md) | Revise week 1 |
| 8 | [Message queues](docs/system-design.md#message-queues-and-pubsub), [WebSockets vs SSE](docs/system-design.md#long-polling-vs-websockets-vs-server-sent-events), [Blob storage](docs/system-design.md#blob-storage-files-images-videos) | Draw file upload with pre-signed URL |
| 9 | [Unique IDs](docs/system-design.md#unique-id-generation), [Rate limiting](docs/system-design.md#rate-limiting-algorithms), [Bloom filter](docs/system-design.md#bloom-filter) | Explain Snowflake ID bits |
| 10 | [Geohash](docs/system-design.md#geohash-and-quadtree-location-search), [Inverted index](docs/system-design.md#inverted-index-how-search-works), [Video streaming](docs/system-design.md#video-streaming-basics-hls-and-adaptive-bitrate) | Explain how search is fast |
| 11 | [Monolith vs microservices](docs/microservices.md#monolith-vs-microservices), [Sync vs async](docs/microservices.md#sync-vs-async-communication), [API gateway](docs/microservices.md#api-gateway-and-bff) | Explain availability math for 5 services |
| 12 | [Saga](docs/microservices.md#saga-pattern), [Outbox](docs/microservices.md#transactional-outbox-pattern), [Idempotency](docs/microservices.md#idempotency) | Draw order saga with compensation |
| 13 | [Timeouts](docs/microservices.md#timeouts), [Retries](docs/microservices.md#retry-with-exponential-backoff-and-jitter), [Circuit breaker](docs/microservices.md#circuit-breaker), [Bulkhead](docs/microservices.md#bulkhead) | "Payment service is slow. What happens?" |
| 14 | **Mock:** [Amazon order processing](docs/system-design/amazon-order-processing.md) | Revise week 2 |
| 15 | [Kafka basics](docs/kafka.md#kafka-basics-in-simple-words), [Partitions](docs/kafka.md#kafka-partitions-and-consumer-groups), [Ordering](docs/kafka.md#kafka-message-ordering) | How many partitions for 10k msg/s? |
| 16 | [Delivery guarantees](docs/kafka.md#kafka-delivery-guarantees), [Duplicates](docs/kafka.md#handling-duplicate-events) | Write an idempotent consumer |
| 17 | [SQL joins](docs/databases.md#sql-joins-and-self-join), [Transactions](docs/databases.md#transactions-and-isolation-levels), [Locking](docs/databases.md#optimistic-vs-pessimistic-locking) | 10 [SQL query problems](docs/sql.md#sql-query-problems-with-answers) by hand |
| 18 | [Case studies](docs/system-design.md#case-studies): [news feed](docs/system-design/news-feed.md), [WhatsApp](docs/system-design/whatsapp.md) | Design both, 30 min each |
| 19 | [Case studies](docs/system-design.md#case-studies): [YouTube](docs/system-design/youtube-video-streaming.md), [YouTube search](docs/system-design/youtube-search-typeahead.md) | Design both, 30 min each |
| 20 | [Case studies](docs/system-design.md#case-studies): [BookMyShow](docs/system-design/bookmyshow-ticket-booking.md), [payments](docs/system-design/payment-gateway.md) / [banking](docs/system-design/bank-ledger-wallet.md) | Design both, 30 min each |
| 21 | **Mock:** [Uber](docs/system-design/uber-ride-hailing.md) or [Hotstar live](docs/system-design/hotstar-live-streaming.md) | Revise week 3 |
| 22 | [Java concurrency story](docs/java-concurrency.md) (eras 1–4) | Thread-safe counter 3 ways, deadlock example |
| 23 | [Java](#java) collections: HashMap, ConcurrentHashMap internals | Explain `put()` step by step |
| 24 | [Java 8 to 25](docs/java.md#java-8-to-17-to-21-to-25-what-changed), [Virtual threads](docs/java.md#virtual-threads), [Streams](docs/java-streams.md) | 10 [stream coding problems](docs/java-streams.md#stream-coding-problems-with-answers) |
| 25 | [JVM memory](docs/java.md#jvm-memory-basics), [G1 vs ZGC](docs/java.md#g1-vs-zgc) | Explain 3 kinds of OutOfMemoryError |
| 26 | [Spring Core](docs/spring.md#spring-core-ioc-beans-and-annotations): DI, [scopes](docs/spring.md#bean-scopes-singleton-prototype-and-web-scopes), [lifecycle](docs/spring.md#bean-lifecycle), [auto-configuration](docs/spring.md#auto-configuration-and-conditional), [AOP proxies](docs/spring.md#how-spring-aop-works-proxies), [@Transactional](docs/spring-ecosystem.md#transactional-deep-dive) | Explain self-invocation problem |
| 27 | [Spring Boot 2 to 4](docs/spring.md#spring-boot-2-to-3-to-4-what-changed), [MVC vs WebFlux](docs/spring.md#spring-mvc-vs-webflux), [security (OAuth2, JWT)](docs/spring-ecosystem.md#jwt-and-oauth2-resource-server) | Explain JWT flow with a diagram |
| 28 | **Mock:** Java + Spring deep dive (ask a friend or use AI as interviewer) | Revise week 4 |
| 29 | [Behavioral questions](#behavioral-questions), [Next.js](docs/nextjs.md) / [Node.js](docs/nodejs.md) if your role needs it | 6 STAR stories out loud |
| 30 | [Crash course](#crash-course-last-minute-preparation) + rest | Sleep well |

### 2-month plan

For: building strong depth while applying for jobs. About **3–4 hours a day**. This is also the **build plan for this guide**: each day, the answers for that topic are written or improved here and committed.

**Week 1: System design basics**

| Day | Topic | Commit to this guide |
|---|---|---|
| 1 | [How to answer a system design question](docs/system-design.md#how-to-answer-a-system-design-question), [Capacity estimation](docs/system-design.md#capacity-estimation) | Review answers, add your own numbers |
| 2 | [Scaling](docs/system-design.md#vertical-vs-horizontal-scaling), [Stateless services](docs/system-design.md#stateless-services), [Load balancing](docs/system-design.md#load-balancing) | Add your production story |
| 3 | [Caching](docs/system-design.md#caching), [CDN](docs/system-design.md#cdn) | Add a cache incident you saw |
| 4 | [Replication](docs/system-design.md#database-replication-read-replicas), [Sharding](docs/system-design.md#partitioning-and-sharding), [Consistent hashing](docs/system-design.md#consistent-hashing) | Review answers |
| 5 | [Consistency](docs/system-design.md#database-consistency-strong-vs-eventual), [CAP](docs/system-design.md#cap-theorem), [SQL vs NoSQL](docs/system-design.md#sql-vs-nosql), [Indexes](docs/system-design.md#database-indexes) | Review answers |
| 6 | [Message queues](docs/system-design.md#message-queues-and-pubsub), [WebSockets vs SSE](docs/system-design.md#long-polling-vs-websockets-vs-server-sent-events), [Blob storage](docs/system-design.md#blob-storage-files-images-videos), [IDs](docs/system-design.md#unique-id-generation) | Review answers |
| 7 | **Mock:** [URL shortener](docs/system-design/url-shortener.md). Revise the week. | Review answers |

**Week 2: Microservices, Kafka, databases**

| Day | Topic | Commit to this guide |
|---|---|---|
| 8 | [Monolith vs microservices](docs/microservices.md#monolith-vs-microservices), [Sync vs async](docs/microservices.md#sync-vs-async-communication), [API gateway](docs/microservices.md#api-gateway-and-bff) | Answer old [Microservices](#microservices) questions |
| 9 | [Saga](docs/microservices.md#saga-pattern), [Outbox](docs/microservices.md#transactional-outbox-pattern), [Idempotency](docs/microservices.md#idempotency) | CQRS and event sourcing answers |
| 10 | [Timeouts](docs/microservices.md#timeouts), [Retries](docs/microservices.md#retry-with-exponential-backoff-and-jitter), [Circuit breaker](docs/microservices.md#circuit-breaker), [Bulkhead](docs/microservices.md#bulkhead) | Load shedding, backpressure, graceful degradation |
| 11 | [Kafka basics](docs/kafka.md#kafka-basics-in-simple-words), [Partitions](docs/kafka.md#kafka-partitions-and-consumer-groups), [Ordering](docs/kafka.md#kafka-message-ordering) | Answer old Kafka questions |
| 12 | [Delivery guarantees](docs/kafka.md#kafka-delivery-guarantees), [Duplicates](docs/kafka.md#handling-duplicate-events) | Kafka vs RabbitMQ answer |
| 13 | [SQL joins](docs/databases.md#sql-joins-and-self-join), [Transactions](docs/databases.md#transactions-and-isolation-levels), [Locking](docs/databases.md#optimistic-vs-pessimistic-locking) | [SQL query problems](docs/sql.md#sql-query-problems-with-answers) + old [MySQL](#mysql) questions |
| 14 | **Mock:** [Amazon order processing](docs/system-design/amazon-order-processing.md). Revise. | Rate limiter case study |

**Week 3: Case studies, part 1**

| Day | Topic | Commit to this guide |
|---|---|---|
| 15 | [Rate limiting](docs/system-design.md#rate-limiting-algorithms), [Bloom filter](docs/system-design.md#bloom-filter) | Review [rate limiter](docs/system-design/rate-limiter.md) |
| 16 | [News feed (Facebook / Instagram)](docs/system-design/news-feed.md) | Case study: news feed |
| 17 | [WhatsApp](docs/system-design/whatsapp.md) (chat, groups, online status) | Case study: WhatsApp |
| 18 | [YouTube](docs/system-design/youtube-video-streaming.md) (upload and watch) | Case study: YouTube |
| 19 | [YouTube search and typeahead](docs/system-design/youtube-search-typeahead.md) | Case study: search + typeahead |
| 20 | [BookMyShow](docs/system-design/bookmyshow-ticket-booking.md) (seat booking) | Case study: BookMyShow |
| 21 | **Mock:** one of this week's systems. Revise. | Fix gaps found in the mock |

**Week 4: Case studies, part 2**

| Day | Topic | Commit to this guide |
|---|---|---|
| 22 | [Payment gateway](docs/system-design/payment-gateway.md) and [bank ledger](docs/system-design/bank-ledger-wallet.md) | Case study: payments / banking |
| 23 | [Uber / Ola](docs/system-design/uber-ride-hailing.md) (location, matching) | Case study: Uber |
| 24 | [Hotstar live](docs/system-design/hotstar-live-streaming.md) (millions join at once) | Case study: Hotstar live |
| 25 | [Notification service](docs/system-design/notification-service.md), [distributed job scheduler](docs/system-design/job-scheduler.md) | Case studies: notifications, scheduler |
| 26 | [Dropbox / Google Drive](docs/system-design/dropbox-file-storage.md) | Case study: Dropbox |
| 27 | [Flash sale](docs/system-design/flash-sale.md), [stock exchange](docs/system-design/stock-exchange.md) | Case studies: flash sale, stock exchange |
| 28 | **Mock:** random system. Revise. | Fix gaps |

**Week 5: Java**

| Day | Topic | Commit to this guide |
|---|---|---|
| 29 | [Java concurrency story](docs/java-concurrency.md) | Executors, CompletableFuture answers |
| 30 | Collections: HashMap, ConcurrentHashMap internals | Update old collection answers |
| 31 | [Java 8 to 25](docs/java.md#java-8-to-17-to-21-to-25-what-changed) | Update old [Java](#java) answers |
| 32 | [Core Java deep dive](docs/java-core.md) (HashMap, generics, JVM), [JVM memory](docs/java.md#jvm-memory-basics), [G1 vs ZGC](docs/java.md#g1-vs-zgc) | Memory leak and high GC debugging story |
| 33 | [Virtual threads](docs/java.md#virtual-threads), [streams](docs/java-streams.md) | Solve 15 [stream problems](docs/java-streams.md#stream-coding-problems-with-answers) |
| 34 | [OOP, SOLID, design patterns](docs/oop-clean-code.md) | Self-test with [OOPS](#oops) and [Design Patterns](#design-patterns) questions |
| 35 | **Mock:** Java deep dive. Revise. | Fix gaps |

**Week 6: Spring and low-level design**

| Day | Topic | Commit to this guide |
|---|---|---|
| 36 | [Spring Core](docs/spring.md#spring-core-ioc-beans-and-annotations): DI, [scopes](docs/spring.md#bean-scopes-singleton-prototype-and-web-scopes), [lifecycle](docs/spring.md#bean-lifecycle), [AOP](docs/spring.md#spring-aop), [filters vs interceptors](docs/spring.md#filters-vs-interceptors-vs-aop), [how Boot works](docs/spring.md#how-spring-boot-works) | Self-test with [Spring questions](docs/spring-questions.md) |
| 37 | [@Transactional](docs/spring-ecosystem.md#transactional-deep-dive), propagation, [Hibernate and JPA](docs/hibernate-jpa.md) | Self-test with [JPA / Hibernate](#database-connectivity---jdbc-spring-jdbc--jpa-hibernate) questions |
| 38 | [Spring Boot 2 to 4](docs/spring.md#spring-boot-2-to-3-to-4-what-changed), [observability](docs/spring-ecosystem.md#observability-with-actuator-micrometer-and-opentelemetry) | Review answers |
| 39 | [Spring Security](docs/spring-ecosystem.md#spring-security), [OAuth2](docs/spring-ecosystem.md#oauth2-login-oidc-and-spring-authorization-server), [JWT](docs/spring-ecosystem.md#jwt-and-oauth2-resource-server) | Review answers |
| 40 | [MVC vs WebFlux](docs/spring.md#spring-mvc-vs-webflux), [testing](docs/spring-testing.md) (JUnit 6, Mockito, Testcontainers) | Review answers |
| 41 | [Low-level design](docs/lld-case-studies.md): parking lot, BookMyShow, elevator, Splitwise | Design 2 case studies on paper first |
| 42 | **Mock:** low-level design. Revise. | Fix gaps |

**Week 7: Full stack and cloud**

| Day | Topic | Commit to this guide |
|---|---|---|
| 43 | [Node.js](docs/nodejs.md) event loop and scaling | Review answers |
| 44 | [React](docs/react.md) (with the [machine coding round](docs/react.md#machine-coding-round-react)), [Next.js](docs/nextjs.md) | Build 2 machine-coding problems |
| 45 | [Cloud: AWS, GCP, Azure](docs/cloud.md) | Name the service for each need on all 3 clouds |
| 46 | [Docker and Kubernetes](docs/docker-kubernetes.md) | Self-test with [Docker](#docker) / [Kubernetes](#kubernetes) questions |
| 47 | [Redis](docs/redis.md) and [MongoDB](docs/mongodb.md) | Self-test with [Redis](#redis) / [MongoDB](#mongodb) questions |
| 48 | [Production-ready apps](docs/production-ready.md): observability, incidents, disaster recovery | Review answers |
| 49 | **Mock:** full-stack system (Next.js + Spring + AWS). Revise. | Fix gaps |

**Week 8: Harder systems, behavioral, final polish**

| Day | Topic | Commit to this guide |
|---|---|---|
| 50 | Multi-tenant SaaS, multi-region | Case studies |
| 51 | Leaderboard, top-K trending, ad click counting | Case studies |
| 52 | [AI and LLMs](#ai-and-llms): [basics](docs/ai-llm-basics.md), [RAG](docs/ai-rag.md), [agents](docs/ai-agents-workflows.md), [AI system design](docs/ai-system-design.md) | Build a small RAG demo |
| 53 | [Behavioral questions](#behavioral-questions), [staff-level stories](docs/senior-engineering.md) | Write your 8 STAR stories (keep them private if you want) |
| 54 | Weak areas from your mock notes | Fix gaps |
| 55 | **Full mock loop:** coding + system design + behavioral | Fix gaps |
| 56 | [Crash course](#crash-course-last-minute-preparation) + rest | Final commit |

### 6-week FDE plan

For: a Java/Spring engineer moving to a **Forward Deployed Engineer** role at an enterprise-software company (Palantir, Databricks, Snowflake, Ramp, Scale AI). About **3–4 hours a day** for 42 days. Day 7 of each week is a mock and revision day.

The full day-by-day plan, with a link for every topic and 2 coding problems a day (in Python), is on the FDE page: **[6-week FDE plan](docs/forward-deployed-engineer.md#6-week-fde-plan)**. It is also a track in the [study app](https://interviewprep.ankitbansal.dev/), next to the 2-week, 1-month and 2-month plans.

| Week | Focus | You finish the week with |
|---|---|---|
| 1 | The FDE role + [Python for Java engineers](docs/python-for-java-engineers.md) | Your one-minute "what an FDE does" answer; a FastAPI endpoint with pandas and 3 pytest tests; a timed Python coding mock |
| 2 | [Data engineering](docs/data-engineering.md): pipelines, Airflow, Spark, dbt, star schema, CDC | An Airflow DAG with retries, a local PySpark job, a dbt model with tests, an SCD2 merge; a data design mock |
| 3 | [Enterprise integration](docs/enterprise-integration.md): legacy systems, SSO, SCIM, customer VPC, Terraform, compliance | A sync design with a reconciliation report, the SAML login drawn from memory, a Terraform plan; a HIPAA design mock |
| 4 | AI for FDEs (evals, agents, model choice) + portfolio project A | [Project A](docs/forward-deployed-engineer.md#project-a-legacy-erp-to-warehouse-integration): a messy legacy source synced into a warehouse, with dbt, reconciliation, SSO and Terraform |
| 5 | [Customer skills](docs/fde-customer-skills.md) + decomposition practice + portfolio project B | [Project B](docs/forward-deployed-engineer.md#project-b-an-ops-agent-with-rag-evals-and-traces): an ops agent with RAG, evals and traces; 2 decomposition cases and 4 client role-plays done out loud |
| 6 | Mock loops, resume, applying | A rewritten resume, 8 recorded stories, a practice take-home, 2 full mock loops, 10 applications sent |

Commit each day as `fde-day-07: mock`.

## Crash course (last-minute preparation)

You don't have time to learn new things now. Your goal is to **remember** and **speak clearly**.

### The day before (about 6 hours)

| Time | Do this |
|---|---|
| 1 hour | Read the [Top 20 questions](#top-20-questions-to-master-first). Only the **In one line** and **Say this in the interview** parts. |
| 1 hour | Read [How to answer a system design question](docs/system-design.md#how-to-answer-a-system-design-question) and [Capacity estimation](docs/system-design.md#capacity-estimation). Do one estimate on paper. |
| 1.5 hours | One full mock design out loud, with a timer: [Amazon order processing](docs/system-design/amazon-order-processing.md) or the system the company is famous for. |
| 1 hour | Java + Spring: [concurrency](docs/java.md#java-concurrency-and-shared-data), [Java 8 to 25](docs/java.md#java-8-to-17-to-21-to-25-what-changed), [virtual threads](docs/java.md#virtual-threads), [Spring Boot 2 to 4](docs/spring.md#spring-boot-2-to-3-to-4-what-changed). |
| 1 hour | 2 easy-medium [coding problems](docs/dsa-coding-round.md#problems-with-answers). Only to warm up, not to learn. |
| 30 min | Read your [STAR stories](#behavioral-questions). Practice "tell me about yourself". Read about the company. |
| Night | Stop. Sleep 7–8 hours. A tired brain cannot design systems. |

### The last hour

- Read the one-page sheet below. Nothing else.
- Keep water, paper and a pen ready. Open your drawing tool. Test camera and microphone.
- Write 3 questions for the interviewer ([ideas here](#questions-to-ask-the-interviewer)).

### One-page sheet

**System design steps (60 minutes):**
1. Clarify (5 min): who uses it, main features, scale, what is out of scope.
2. Numbers (5 min): users, requests per second, storage. 1 day ≈ 100,000 seconds.
3. APIs + data model (10 min).
4. Simple design first (10 min): client → load balancer → services → database / cache / queue.
5. Deep dive (15 min): the 2–3 hard parts.
6. Failures + trade-offs (10 min): "What if X goes down?"
7. Summary (5 min).

**Numbers to remember:**

| Thing | Number |
|---|---|
| Seconds in a day | 86,400 ≈ 100,000 |
| 1 million per day | ≈ 12 per second (peak ≈ 2–3x) |
| Read from memory (RAM) | ~100 nanoseconds |
| Read from SSD | ~100 microseconds |
| Network call in same data center | ~0.5 ms |
| Network call across continents | ~150 ms |
| One server (simple API) | ~1,000–5,000 requests/second |

**Lines that always work:**
- "Let me first clarify the requirements before I design."
- "I will start simple, then scale the parts that need it."
- "This is a trade-off. We get X, but we pay Y."
- "What happens if this service goes down? Let me walk through it."
- "For money, I choose strong consistency. For likes and views, eventual consistency is fine."
- "I will make this operation idempotent, so retries are safe."

**Useful sentences when you are stuck** (it is normal, and it is fine):
- "Let me take a minute to think about this."
- "Can I ask a question to understand this better?"
- "Let me say what I understood, so we are on the same page."
- "I have not used this directly, but here is how I would approach it."

### FDE interview: the day before (about 6 hours)

Applying for a **Forward Deployed Engineer** role? The coding and system design steps above still apply. FDE loops add three rounds most backend engineers never practise: **decomposition**, **customer-framed design** and **client simulation**. Spend the day on those.

| Time | Do this |
|---|---|
| 45 min | Read [what an FDE does](docs/forward-deployed-engineer.md#what-an-fde-does-audit-evals-deploy), [the Delta](docs/forward-deployed-engineer.md#the-delta) and [FDE vs SWE vs solutions architect](docs/forward-deployed-engineer.md#fde-vs-software-engineer-vs-solutions-architect-vs-sales-engineer). Only the **In one line** and **Say this in the interview** parts. Practise "Why FDE and not a normal SWE role?" out loud ([answer shape](docs/forward-deployed-engineer.md#behavioral-questions-for-fdes)). |
| 1.5 hours | One [decomposition round](docs/forward-deployed-engineer.md#the-decomposition-round) out loud with a 50-minute timer: [911 response times](docs/forward-deployed-engineer.md#case-1-reduce-911-emergency-response-times) or [fraud across 3 legacy banks](docs/forward-deployed-engineer.md#case-2-unify-fraud-detection-across-three-legacy-bank-systems). Read the sample answer only after you finish. |
| 1 hour | One [customer-framed design](docs/forward-deployed-engineer.md#customer-framed-system-design): the [private HIPAA RAG](docs/forward-deployed-engineer.md#design-1-private-rag-for-a-hipaa-healthcare-customer). For Palantir or Databricks, do [unify three legacy sources](docs/data-engineering.md#design-walkthrough-unify-three-legacy-sources-into-one-model) instead. |
| 45 min | Two [client simulation](docs/forward-deployed-engineer.md#client-simulation-round) calls out loud: [the deployment slipped 3 weeks](docs/forward-deployed-engineer.md#role-play-1-the-deployment-slipped-three-weeks-the-cto-is-on-the-line) and [why the RAG can't be 100% accurate](docs/forward-deployed-engineer.md#role-play-2-why-cant-your-rag-system-be-100-accurate). Ask a friend to play the customer if you can. |
| 45 min | Enterprise words they will test. Read only the **Say this** lines for [system of record](docs/enterprise-integration.md#system-of-record), [idempotent sync](docs/enterprise-integration.md#idempotent-sync-and-reconciliation), [OAuth, OIDC and SAML](docs/enterprise-integration.md#identity-oauth-20-oidc-and-saml), [SCIM](docs/enterprise-integration.md#scim-creating-and-removing-users-automatically) and [where the software runs](docs/enterprise-integration.md#where-the-software-runs-saas-customer-vpc-on-prem-air-gapped). |
| 30 min | 2 graph/BFS problems in your interview language, to warm up. Python users: read [Python for the coding round](docs/python-for-java-engineers.md#python-for-the-coding-round). |
| 30 min | Turn 3 of your STAR stories into [customer-impact stories](docs/forward-deployed-engineer.md#turning-a-backend-story-into-a-customer-impact-story). Read about the company's **customers**, not only its product. Pick 2 [questions to ask an FDE interviewer](docs/forward-deployed-engineer.md#questions-to-ask-an-fde-interviewer). |
| Night | Stop. Sleep 7–8 hours. |

### FDE one-page sheet

**Decomposition round (50 minutes):**
1. Clarify the goal (8 min): restate it, ask what "better" means in numbers, for whom, by when.
2. Stakeholders and metrics (7 min): who uses it, who pays, who can say no. One main metric and 1–2 guardrails.
3. Data (8 min): for each source, what it holds, who owns it, how fresh, how clean. Say "assumption" out loud.
4. Workstreams (12 min): 4–6 pieces, ordered by **risk**, not by fun. The riskiest unknown (often data access) goes first.
5. Walking skeleton (15 min): the thinnest end-to-end version in 2–4 weeks, how it grows, and what happens when it fails.

**A hard customer call, in order:** headline first → impact for them → honest cause (own your part) → plan with dates → 2–3 options and the decision you need → stop and listen → close with who does what, by when.

**Checklist for any customer design:** login (SSO with SAML or OIDC) and user sync (SCIM) · where it runs (SaaS, their VPC, on-prem, air-gapped) · private networking · the system of record for each piece of data · PII and compliance (SOC 2, HIPAA, GDPR) · audit logs · evals with their real questions · rollback · who runs it on day 2.

**Lines that always work in FDE rounds:**
- "Before I jump to a solution, let me ask a few questions about the goal."
- "This is an assumption. I would check it in week one."
- "Which system is the source of truth for this data?"
- "The first version only reads and suggests. Nothing writes until people trust it."
- "I won't promise a date until I check X. I will come back to you by 4 pm today."
- "Part of this is on us. Here is what we are changing."

## Top 20 questions to master first

If you only have little time, master these. Each link goes to the full answer.

| # | Question | Area |
|---|---|---|
| 1 | [Design Amazon order processing](docs/system-design/amazon-order-processing.md) | System design |
| 2 | [Estimate capacity for 1 million orders per day](docs/system-design.md#capacity-estimation) | System design |
| 3 | [How many service instances do you need, and why?](docs/system-design.md#capacity-estimation) | System design |
| 4 | [Sync vs async communication between microservices](docs/microservices.md#sync-vs-async-communication) | Microservices |
| 5 | [Saga pattern](docs/microservices.md#saga-pattern) | Microservices |
| 6 | [Kafka partitions and consumer groups](docs/kafka.md#kafka-partitions-and-consumer-groups) | Kafka |
| 7 | [How do you guarantee message ordering?](docs/kafka.md#kafka-message-ordering) | Kafka |
| 8 | [How do you handle duplicate events?](docs/kafka.md#handling-duplicate-events) | Kafka |
| 9 | [Database consistency: strong vs eventual](docs/system-design.md#database-consistency-strong-vs-eventual) | Databases |
| 10 | [SQL joins and self join](docs/databases.md#sql-joins-and-self-join) | Databases |
| 11 | [Optimistic vs pessimistic locking](docs/databases.md#optimistic-vs-pessimistic-locking) | Databases |
| 12 | [Exponential backoff with jitter](docs/microservices.md#retry-with-exponential-backoff-and-jitter) | Resilience |
| 13 | [Circuit breaker](docs/microservices.md#circuit-breaker) | Resilience |
| 14 | [Java concurrency and shared data](docs/java.md#java-concurrency-and-shared-data) | Java |
| 15 | [Java 8 → 17 → 21 → 25](docs/java.md#java-8-to-17-to-21-to-25-what-changed) | Java |
| 16 | [G1 vs ZGC](docs/java.md#g1-vs-zgc) | Java |
| 17 | [Virtual threads](docs/java.md#virtual-threads) | Java |
| 18 | [Spring Boot 2 → 3 → 4](docs/spring.md#spring-boot-2-to-3-to-4-what-changed) | Spring |
| 19 | [Spring MVC vs WebFlux](docs/spring.md#spring-mvc-vs-webflux) | Spring |
| 20 | [Next.js architecture and Server Components](docs/nextjs.md#nextjs-architecture-and-server-components) | Frontend |

## Behavioral questions

Senior interviews always have a behavioral round. Prepare **8 real stories** from your work. One story can answer many questions.

For senior and staff topics (design docs, tech debt, leading incidents, mentoring, influence) and 15 sample staff-level answers, see [Senior and staff engineering](docs/senior-engineering.md).

**Use STAR to tell a story:**

| Letter | Meaning | How long |
|---|---|---|
| **S**ituation | Where were you? What was the project? | 2 lines |
| **T**ask | What was your job or the problem? | 1 line |
| **A**ction | What did **you** do? Say "I", not "we". | Most of the story |
| **R**esult | What changed? Use numbers: "latency went from 2 s to 300 ms". | 2 lines |

**Stories to prepare:**
1. A hard technical problem you solved (production issue, performance fix).
2. A system you designed from scratch.
3. A disagreement with a teammate or manager, and how you solved it.
4. A mistake you made, and what you learned.
5. A time you helped or mentored someone.
6. A time you delivered under a tight deadline.
7. A time you changed something without being asked (ownership).
8. A time you had to say "no" or push back on a requirement.

**Common questions:**
- Tell me about yourself. (2 minutes: current role → biggest achievement → what you want next.)
- Why are you looking for a change? / Tell me about your layoff.
- Tell me about a project you are proud of.
- Tell me about a time you failed.
- How do you handle conflict in the team?
- How do you make technical decisions?
- How do you mentor juniors?
- Why this company?

**About a layoff: keep it short, honest and positive.** Layoffs are common and interviewers know it. Example:

> "My company reduced the team size in a restructuring, and my role was affected along with many others. It was not about performance. I used the time to sharpen my system design and modern Java skills, and I am excited to bring my 10+ years of backend experience to a team like yours."

Then stop. Do not over-explain.

## System Design

**Basics, all in one file: [docs/system-design.md](docs/system-design.md)**

- [How interviewers run the system design round](docs/system-design.md#how-interviewers-run-the-system-design-round) (what they score, how they push you, red flags, a sample opening)
- [How to answer a system design question](docs/system-design.md#how-to-answer-a-system-design-question) (steps, 60-minute plan, questions to ask)
- [Capacity estimation](docs/system-design.md#capacity-estimation) (1 million orders a day, how many servers)
- [Building blocks](docs/system-design.md#building-blocks): scaling, load balancing, caching, CDN, replication, sharding, consistent hashing, consistency, CAP, SQL vs NoSQL, indexes, queues, WebSockets, blob storage, IDs, rate limiting, Bloom filter, geohash, search, video streaming

**Case studies, one file each** ([full list and status](docs/system-design.md#case-studies)):

- **Reads and protection:** [URL shortener (TinyURL)](docs/system-design/url-shortener.md) · [Rate limiter](docs/system-design/rate-limiter.md)
- **Social and real time:** [News feed (Facebook, Instagram)](docs/system-design/news-feed.md) · [WhatsApp](docs/system-design/whatsapp.md)
- **Video and search:** [YouTube / Netflix](docs/system-design/youtube-video-streaming.md) · [YouTube search and typeahead](docs/system-design/youtube-search-typeahead.md) · [Hotstar live (IPL)](docs/system-design/hotstar-live-streaming.md)
- **Booking and shopping:** [BookMyShow](docs/system-design/bookmyshow-ticket-booking.md) · [Flash sale](docs/system-design/flash-sale.md) · [Amazon order processing](docs/system-design/amazon-order-processing.md)
- **Money:** [Payment gateway](docs/system-design/payment-gateway.md) · [Bank ledger and wallet](docs/system-design/bank-ledger-wallet.md) · [Stock exchange](docs/system-design/stock-exchange.md)
- **Location, files, platform:** [Uber / Ola](docs/system-design/uber-ride-hailing.md) · [Dropbox / Google Drive](docs/system-design/dropbox-file-storage.md) · [Notification service](docs/system-design/notification-service.md) · [Distributed job scheduler](docs/system-design/job-scheduler.md)
- Coming next: web crawler, key-value store, distributed cache, leaderboard, top-K trending, ad click counting, Google Docs, multi-tenant SaaS, metrics and logging.

**Distributed systems fundamentals:** [docs/distributed-systems.md](docs/distributed-systems.md): clocks, Raft, quorums, consistency models, 2PC, CRDTs, Elasticsearch and RabbitMQ.

**Low-level design (LLD / object-oriented design):** [docs/lld-case-studies.md](docs/lld-case-studies.md): UML basics, a repeatable method and 20 case studies (parking lot, BookMyShow, elevator, vending machine, Splitwise, ATM, chess…).

**Older practice list** (from 2019, still good): full-text search, elevator, coffee vending machine, parking system, Quartz scheduler, web crawler, Pastebin, push notifications, Instagram, Dropbox, Messenger, Twitter, Netflix, BookMyShow, typeahead, rate limiter, event management, Twitter search, news feed, Yelp / nearby friends, Uber, Quora, UberEats, Reddit, HackerRank.

## General Topics
### DS Algo
Answers: [dsa-coding-round.md](docs/dsa-coding-round.md#questions-from-the-readme-list)

[Codechef DS certification and preparation path with required links](https://www.codechef.com/certification/data-structures-and-algorithms/prepare#foundation) 
* [Asymptotic analysis (Big-O notation)](docs/dsa-coding-round.md#asymptotic-analysis-big-o-notation)
  Basic Data Structures: 
  * [Arrays,](docs/dsa-coding-round.md#arrays)
  * [Strings,](docs/dsa-coding-round.md#strings)
  * [Stacks,](docs/dsa-coding-round.md#stacks)
  * [Queues,](docs/dsa-coding-round.md#queues)
  * [Trees,](docs/dsa-coding-round.md#trees)
  * [Graphs](docs/dsa-coding-round.md#graphs)
* [Basic math operations (addition, subtraction, multiplication, division, exponentiation)](docs/dsa-coding-round.md#basic-math-operations-addition-subtraction-multiplication-division-exponentiation)
* [Sqrt(n) primality testing](docs/dsa-coding-round.md#sqrtn-primality-testing)
* [Euclid’s GCD Algorithm](docs/dsa-coding-round.md#euclids-gcd-algorithm)
* [Basic Recursion](docs/dsa-coding-round.md#basic-recursion)
* [Greedy Algorithms](docs/dsa-coding-round.md#greedy-algorithms)
* [Basic Dynamic Programming](docs/dsa-coding-round.md#basic-dynamic-programming)
* [Naive string searching](docs/dsa-coding-round.md#naive-string-searching)
* [O(n logn) Sorting](docs/dsa-coding-round.md#on-logn-sorting)
* [Binary Searching](docs/dsa-coding-round.md#binary-searching)
* [Divide and Conquer](docs/dsa-coding-round.md#divide-and-conquer)

[Standford Algorithms Playlist 1](https://www.youtube.com/playlist?list=PLXFMmlk03Dt7Q0xr1PIAriY5623cKiH7V)  
[Standford Algorithms Playlist 2](https://www.youtube.com/playlist?list=PLXFMmlk03Dt5EMI2s2WQBsLsZl7A5HEK6)  
[Sample DS Interview questions](https://www.toptal.com/algorithms/interview-questions)  
[Geeks for Geeks for almost all types of algorithms example in the world](https://www.geeksforgeeks.org/)  

### OOPS 
Answers: [oop-clean-code.md](docs/oop-clean-code.md#questions-from-the-readme-list)

* [Object](docs/oop-clean-code.md#object)
* [Class](docs/oop-clean-code.md#class)
* [Inheritance](docs/oop-clean-code.md#inheritance-1)
* [Polymorphism](docs/oop-clean-code.md#polymorphism-1)
* [Abstraction](docs/oop-clean-code.md#abstraction-1)
* [Encapsulation](docs/oop-clean-code.md#encapsulation-1)
* [Object-Oriented design:](docs/oop-clean-code.md#object-oriented-design)
    * [Coupling](docs/oop-clean-code.md#coupling)
    * [Cohesion](docs/oop-clean-code.md#cohesion)
    * [Association](docs/oop-clean-code.md#association)
    * [Aggregation](docs/oop-clean-code.md#aggregation)
    * [Composition](docs/oop-clean-code.md#composition)
  
[OOPs concept theory](https://www.javatpoint.com/java-oops-concepts)  
[Characteristics of good OOD ](https://www.geeksforgeeks.org/characteristics-of-good-object-oriented-design/)  

### Principles
Answers: [oop-clean-code.md](docs/oop-clean-code.md#questions-from-the-readme-list)

* [SOLID](docs/oop-clean-code.md#solid)
    1. [**S**ingle Responsibility](docs/oop-clean-code.md#single-responsibility)
    2. [**O**pen/Closed](docs/oop-clean-code.md#openclosed)
    3. [**L**iskov Substitution](docs/oop-clean-code.md#liskov-substitution)
    4. [**I**nterface Segregation](docs/oop-clean-code.md#interface-segregation)
    5. [**D**ependency Inversion](docs/oop-clean-code.md#dependency-inversion)
* [YAGNI “You Aren’t Gonna Need It”](docs/oop-clean-code.md#yagni-you-arent-gonna-need-it-1)
* [KISS “Keep It Simple, Stupid”](docs/oop-clean-code.md#kiss-keep-it-simple-stupid)
* [DRY "Dont Repeat Yourself"](docs/oop-clean-code.md#dry-dont-repeat-yourself-1)

### Clean Code
Answers: [oop-clean-code.md](docs/oop-clean-code.md#questions-from-the-readme-list)

-- **Gist link** -- https://gist.github.com/bansalankit92/6119c4f7fabe11b7a174a99f5a7bb376
* [General rules](docs/oop-clean-code.md#general-rules)
* [Names rules](docs/oop-clean-code.md#names-rules)
* [Functions rules](docs/oop-clean-code.md#functions-rules)
* [Comment rules](docs/oop-clean-code.md#comment-rules)
* [Formatting / Source code structure](docs/oop-clean-code.md#formatting--source-code-structure)
* [Classes and Objects](docs/oop-clean-code.md#classes-and-objects)
* [Objects/Data structures/POJO](docs/oop-clean-code.md#objectsdata-structurespojo)
* [Exceptions/ Error Handling](docs/oop-clean-code.md#exceptions-error-handling)
* [Tests rules](docs/oop-clean-code.md#tests-rules)
* [Design rules](docs/oop-clean-code.md#design-rules)
* [Understandability tips](docs/oop-clean-code.md#understandability-tips)
* [Refactor](docs/oop-clean-code.md#refactor)
* [Code smells](docs/oop-clean-code.md#code-smells)

### Design Patterns
Answers: [oop-clean-code.md](docs/oop-clean-code.md#questions-from-the-readme-list)

-- Design patterns are typical solutions to common problems in software design. Each pattern is like a blueprint that you can customize to solve a particular design problem in your code.

* [**Creational patterns** provide object creation mechanisms that increase flexibility and reuse of existing code.](docs/oop-clean-code.md#creational-patterns-provide-object-creation-mechanisms-that-increase-flexibility-and-reuse-of-existing-code)
  * [Factory Method](docs/oop-clean-code.md#factory-method-1)
  * [Abstract Factory Method](docs/oop-clean-code.md#abstract-factory-method)
  * [Builder](docs/oop-clean-code.md#builder-1)
  * [Prototype](docs/oop-clean-code.md#prototype-1)
  * [Singleton](docs/oop-clean-code.md#singleton-1)

* [**Structural patterns** explain how to assemble objects and classes into larger structures, while keeping the structures flexible and efficient.](docs/oop-clean-code.md#structural-patterns-explain-how-to-assemble-objects-and-classes-into-larger-structures-while-keeping-the-structures-flexible-and-efficient)
  * [Adapter](docs/oop-clean-code.md#adapter-1)
  * [Bridge](docs/oop-clean-code.md#bridge-1)
  * [Composite](docs/oop-clean-code.md#composite-1)
  * [Decorator](docs/oop-clean-code.md#decorator-1)
  * [Facade](docs/oop-clean-code.md#facade-1)
  * [Flyweight](docs/oop-clean-code.md#flyweight-1)
  * [Proxy](docs/oop-clean-code.md#proxy-1)

* [**Behavioral patterns** take care of effective communication and the assignment of responsibilities between objects.](docs/oop-clean-code.md#behavioral-patterns-take-care-of-effective-communication-and-the-assignment-of-responsibilities-between-objects)
  * [Chain Of Responsibility](docs/oop-clean-code.md#chain-of-responsibility-1)
  * [Command](docs/oop-clean-code.md#command-1)
  * [Iterator](docs/oop-clean-code.md#iterator-1)
  * [Mediator](docs/oop-clean-code.md#mediator-1)
  * [Memento](docs/oop-clean-code.md#memento-1)
  * [Observer](docs/oop-clean-code.md#observer-1)
  * [State](docs/oop-clean-code.md#state-1)
  * [Strategy](docs/oop-clean-code.md#strategy-1)
  * [Template Method](docs/oop-clean-code.md#template-method-1)
  * [Visitor](docs/oop-clean-code.md#visitor-1)

### Object Oriented Design
Answers: [lld-case-studies.md](docs/lld-case-studies.md#questions-from-the-readme-list)

**Object-Oriented Design and UML**

* [Object-Oriented Basics](docs/lld-case-studies.md#object-oriented-basics-1)
* [OO Analysis and Design](docs/lld-case-studies.md#oo-analysis-and-design-1)
* [What is UML?](docs/lld-case-studies.md#what-is-uml-1)
* [Use Case Diagrams](docs/lld-case-studies.md#use-case-diagrams-1)
* [Class Diagram](docs/lld-case-studies.md#class-diagram-21)
* [Sequence diagram](docs/lld-case-studies.md#sequence-diagram-1)
* [Activity Diagrams](docs/lld-case-studies.md#activity-diagrams-1)

**Object Oriented Design Case Studies**
* [Design a Library Management System](docs/lld-case-studies.md#design-a-library-management-system-1)
* [Design a Parking Lot](docs/lld-case-studies.md#design-a-parking-lot-1)
* [Design Amazon - Online Shopping System](docs/lld-case-studies.md#design-amazon---online-shopping-system-1)
* [Design Stack Overflow](docs/lld-case-studies.md#design-stack-overflow-1)
* [Design a Movie Ticket Booking System](docs/lld-case-studies.md#design-a-movie-ticket-booking-system-1)
* [Design an ATM](docs/lld-case-studies.md#design-an-atm-1)
* [Design an Airline Management System](docs/lld-case-studies.md#design-an-airline-management-system-1)
* [Design Blackjack and a Deck of Cards](docs/lld-case-studies.md#design-blackjack-and-a-deck-of-cards-1)
* [Design a Hotel Management System](docs/lld-case-studies.md#design-a-hotel-management-system-1)
* [Design a Restaurant Management system](docs/lld-case-studies.md#design-a-restaurant-management-system-1)
* [Design Chess](docs/lld-case-studies.md#design-chess-1)
* [Design an Online Stock Brokerage System](docs/lld-case-studies.md#design-an-online-stock-brokerage-system-1)
* [Design a Car Rental System](docs/lld-case-studies.md#design-a-car-rental-system-1)
* [Design LinkedIn](docs/lld-case-studies.md#design-linkedin-1)
* [Design Cricinfo](docs/lld-case-studies.md#design-cricinfo-1)
* [Design Facebook - a social network](docs/lld-case-studies.md#design-facebook---a-social-network-1)

## Backend

**Answers (simple English, with diagrams and code):**

| Topic | What's inside |
|---|---|
| [Java](docs/java.md) · [concurrency](docs/java-concurrency.md) · [streams](docs/java-streams.md) | Java 8 → 25, JVM memory, GC, threads to virtual threads, 65 stream problems |
| [Core Java deep dive](docs/java-core.md) | HashMap and ConcurrentHashMap internals, collections Big-O, strings, generics, exceptions, class loading, JIT, Java memory model, 15 coding questions |
| [OOP, SOLID, design patterns, clean code](docs/oop-clean-code.md) | 4 pillars, SOLID with bad/good code, all 23 GoF patterns, clean code, code smells |
| [DSA: the coding round](docs/dsa-coding-round.md) | How the round is scored, Big-O, 16 patterns, 47 problems with tested Java, a 4-week plan |
| [SQL](docs/sql.md) · [transactions and locking](docs/databases.md) | Indexes, EXPLAIN, window functions, CTEs, MVCC, partitioning, 25 query problems |
| [Redis](docs/redis.md) · [MongoDB](docs/mongodb.md) | Caching patterns, locks, rate limiting, cluster · schema design, indexes, aggregation, sharding |
| [Spring and Spring Boot](docs/spring.md) | **Spring Core** (IoC, bean scopes, lifecycle, stereotypes, annotations cheat sheet), how Boot works, **AOP proxies**, **DispatcherServlet, filters vs interceptors**, Boot 2 → 4, WebFlux |
| [Spring questions (README list)](docs/spring-questions.md) | Every Spring Core, MVC, Boot, AOP and Spring 5 question below, answered |
| [Hibernate and JPA](docs/hibernate-jpa.md) | Entity states, persistence context, dirty checking, N+1, caching, batching, locking, Hibernate 7 |
| [Spring ecosystem](docs/spring-ecosystem.md) | Security (filter chain, JWT, OAuth2), Data JPA, validation, caching, Spring Cloud, observability, Batch, Spring AI |
| [Testing Spring and Java](docs/spring-testing.md) | JUnit 6, Mockito, test slices, `@MockitoBean`, Testcontainers, flaky tests, coverage |
| [Debugging Spring Boot](docs/spring-debugging.md) | Startup errors, missing beans, breakpoints inside Spring, slow apps |
| [REST APIs and web services](docs/web-services.md) | HTTP semantics, status codes, API design, pagination, versioning, ETags, webhooks, SOAP |
| [gRPC, GraphQL and WebSockets](docs/api-protocols.md) | HTTP/2, Protobuf, streaming, deadlines, gRPC load balancing, Spring gRPC, DataLoader, federation, scaling WebSockets, choosing an API style |
| [Kafka](docs/kafka.md) · [Microservices](docs/microservices.md) | KRaft, replication, exactly-once, DLT · 12-factor, saga, outbox, CQRS, DDD, anti-patterns |
| [Distributed systems](docs/distributed-systems.md) | Clocks, Raft consensus, quorums, consistency models, 2PC and TCC, CRDTs, gossip, Elasticsearch internals, RabbitMQ vs Kafka vs SQS |
| [Node.js](docs/nodejs.md) | Event loop, libuv, streams, auth, databases, queues, WebSockets, 12 coding problems |

The older question lists below link each question to its answer.

### Java

Answers: [docs/java.md](docs/java.md)

**Modern Java (answered in simple English):**
- ⭐ [Java streams and functional programming](docs/java-streams.md): pipeline diagrams, collectors, map-reduce, gatherers, and **65 coding problems** (top 5, group by, sort a map by value, second highest, frequency count, anagrams...)
- ⭐ [Java concurrency: from threads to virtual threads](docs/java-concurrency.md): the full story in 7 eras (Thread → ExecutorService → Fork/Join → CompletableFuture → Flow → virtual threads → structured concurrency), with architecture diagrams and 44 interview questions
- [Java concurrency and shared data](docs/java.md#java-concurrency-and-shared-data) (race condition, synchronized, volatile, atomic, ConcurrentHashMap, deadlock)
- [Java 8 → 17 → 21 → 25: what changed](docs/java.md#java-8-to-17-to-21-to-25-what-changed) (records, sealed classes, pattern matching, and how to migrate)
- [JVM memory basics](docs/java.md#jvm-memory-basics) (heap, stack, metaspace, OutOfMemoryError)
- [G1 vs ZGC](docs/java.md#g1-vs-zgc)
- [Virtual threads](docs/java.md#virtual-threads)

**Core Java questions** ([2019 answers](docs/java.md#core-java-questions-2019-answers-being-updated), being updated to Java 21/25):

* [Object oriented programming basics](docs/java-core.md#object-oriented-programming-basics)
* [Advanced object oriented concepts](docs/java-core.md#advanced-object-oriented-concepts)
* [Java Platform](docs/java-core.md#java-platform)
* [Wrapper Classes](docs/java-core.md#wrapper-classes)
* [Strings](docs/java-core.md#strings-1)
* [Advanced object oriented concepts](docs/java-core.md#advanced-object-oriented-concepts)
* [Modifiers](docs/java-core.md#modifiers)
* [Exception handling](docs/java-core.md#exception-handling)
* [Miscellaneous topics](docs/java-core.md#miscellaneous-topics)
* [Collections](docs/java-core.md#collections-1)
* [Advanced collections](docs/java-core.md#advanced-collections)
* [Generics](docs/java-core.md#generics-1)
* [Multi threading](docs/java-core.md#multi-threading)
* [Functional Programming - Lamdba expressions and Streams](docs/java-core.md#functional-programming---lamdba-expressions-and-streams)
* [New Features Java 7,8,11](docs/java-core.md#new-features-java-7811)
  
[OOPs in Java](https://www.geeksforgeeks.org/object-oriented-programming-oops-concept-in-java/)  
[Solid Principles in Java](https://www.baeldung.com/solid-principles)

### Spring

Answers: [docs/spring.md](docs/spring.md)
- [Spring Boot 2 → 3 → 4: what changed](docs/spring.md#spring-boot-2-to-3-to-4-what-changed)
- [Spring MVC vs WebFlux](docs/spring.md#spring-mvc-vs-webflux)
- ⭐ [Debugging Spring Boot from the inside](docs/spring-debugging.md): startup errors, missing beans, where a property came from, breakpoints inside Spring, `@Transactional` and JPA, slow apps, a one-page checklist
- [Spring Reactive (WebFlux) in depth](docs/spring.md#spring-reactive-webflux-in-depth): reactive programming, Mono and Flux, operators, backpressure, schedulers, WebClient, R2DBC, testing, debugging, and [31 interview questions](docs/spring.md#spring-reactive-interview-questions)
- ⭐ [Spring ecosystem: the libraries companies use](docs/spring-ecosystem.md): Security (JWT, OAuth2), Data JPA (N+1, @Transactional), validation, caching, scheduling, testing (Testcontainers), Spring Cloud (Gateway, Config, OpenFeign), observability, Kafka / RabbitMQ, Batch, Modulith, Spring AI, GraphQL, native images, and 60 interview questions
- The older questions below are answered across these files.

#### Spring Core
Answers: [spring-questions.md](docs/spring-questions.md#spring-core)

- [What Is Spring Framework?](docs/spring-questions.md#what-is-spring-framework)
- [What Are the Benefits of Using Spring?](docs/spring-questions.md#what-are-the-benefits-of-using-spring)
- [What Spring Sub-Projects Do You Know? Describe Them Briefly.](docs/spring-questions.md#what-spring-sub-projects-do-you-know-describe-them-briefly)
- [What Is Dependency Injection?](docs/spring-questions.md#what-is-dependency-injection)
- [How Can We Inject Beans in Spring?](docs/spring-questions.md#how-can-we-inject-beans-in-spring)
- [Which Is the Best Way of Injecting Beans and Why](docs/spring-questions.md#which-is-the-best-way-of-injecting-beans-and-why)
- [What Is the Difference Between Beanfactory and Applicationcontext?](docs/spring-questions.md#what-is-the-difference-between-beanfactory-and-applicationcontext)
- [What Is a Spring Bean?](docs/spring-questions.md#what-is-a-spring-bean)
- [What Is the Default Bean Scope in Spring Framework?](docs/spring-questions.md#what-is-the-default-bean-scope-in-spring-framework)
- [How to Define the Scope of a Bean?](docs/spring-questions.md#how-to-define-the-scope-of-a-bean)
- [Are Singleton Beans Thread-Safe?](docs/spring-questions.md#are-singleton-beans-thread-safe)
- [What Does the Spring Bean Lifecycle Look Like?](docs/spring-questions.md#what-does-the-spring-bean-lifecycle-look-like)
- [What Is the Spring Java-Based Configuration?](docs/spring-questions.md#what-is-the-spring-java-based-configuration)
- [Can We Have Multiple Spring Configuration Files in One Project?](docs/spring-questions.md#can-we-have-multiple-spring-configuration-files-in-one-project)
- [What Is Spring Security?](docs/spring-questions.md#what-is-spring-security)
- [What Is Spring Boot?](docs/spring-questions.md#what-is-spring-boot)
- [Name Some of the Design Patterns Used in the Spring Framework?](docs/spring-questions.md#name-some-of-the-design-patterns-used-in-the-spring-framework)
- [How Does the Scope Prototype Work?](docs/spring-questions.md#how-does-the-scope-prototype-work)
- [What is Loose Coupling?](docs/spring-questions.md#what-is-loose-coupling)
- [What is a Dependency?](docs/spring-questions.md#what-is-a-dependency)
- [What is IOC (Inversion of Control)?](docs/spring-questions.md#what-is-ioc-inversion-of-control)
- [Can you give few examples of Dependency Injection?](docs/spring-questions.md#can-you-give-few-examples-of-dependency-injection)
- [What is Auto Wiring?](docs/spring-questions.md#what-is-auto-wiring)
- [What are the important roles of an IOC Container?](docs/spring-questions.md#what-are-the-important-roles-of-an-ioc-container)
- [What are Bean Factory and Application Context?](docs/spring-questions.md#what-are-bean-factory-and-application-context)
- [Can you compare Bean Factory with Application Context?](docs/spring-questions.md#can-you-compare-bean-factory-with-application-context)
- [How do you create an application context with Spring?](docs/spring-questions.md#how-do-you-create-an-application-context-with-spring)
- [How does Spring know where to search for Components or Beans?](docs/spring-questions.md#how-does-spring-know-where-to-search-for-components-or-beans)
- [What is a Component Scan?](docs/spring-questions.md#what-is-a-component-scan)
- [How do you define a component scan in XML and Java Configurations?](docs/spring-questions.md#how-do-you-define-a-component-scan-in-xml-and-java-configurations)
- [How is it done with Spring Boot?](docs/spring-questions.md#how-is-it-done-with-spring-boot)
- [What does @Component signify?](docs/spring-questions.md#what-does-component-signify)
- [What does @Autowired signify?](docs/spring-questions.md#what-does-autowired-signify)
- [What’s the difference Between @Controller, @Component, @Repository, and @Service Annotations in Spring?](docs/spring-questions.md#whats-the-difference-between-controller-component-repository-and-service-annotations-in-spring)
- [What is the default scope of a bean?](docs/spring-questions.md#what-is-the-default-scope-of-a-bean)
- [Are Spring beans thread safe?](docs/spring-questions.md#are-spring-beans-thread-safe)
- [What are the other scopes available?](docs/spring-questions.md#what-are-the-other-scopes-available)
- [How is Spring’s singleton bean different from Gang of Four Singleton Pattern?](docs/spring-questions.md#how-is-springs-singleton-bean-different-from-gang-of-four-singleton-pattern)
- [What are the different types of dependency injections?](docs/spring-questions.md#what-are-the-different-types-of-dependency-injections)
- [What is setter injection?](docs/spring-questions.md#what-is-setter-injection)
- [What is constructor injection?](docs/spring-questions.md#what-is-constructor-injection)
- [How do you choose between setter and constructor injections?](docs/spring-questions.md#how-do-you-choose-between-setter-and-constructor-injections)
- [What are the different options available to create Application Contexts for Spring?](docs/spring-questions.md#what-are-the-different-options-available-to-create-application-contexts-for-spring)
- [What is the difference between XML and Java Configurations for Spring?](docs/spring-questions.md#what-is-the-difference-between-xml-and-java-configurations-for-spring)
- [How do you choose between XML and Java Configurations for Spring?](docs/spring-questions.md#how-do-you-choose-between-xml-and-java-configurations-for-spring)
- [How does Spring do Autowiring?](docs/spring-questions.md#how-does-spring-do-autowiring)
- [What are the different kinds of matching used by Spring for Autowiring?](docs/spring-questions.md#what-are-the-different-kinds-of-matching-used-by-spring-for-autowiring)
- [How do you debug problems with Spring Framework?](docs/spring-questions.md#how-do-you-debug-problems-with-spring-framework)
- [How do you solve NoUniqueBeanDefinitionException?](docs/spring-questions.md#how-do-you-solve-nouniquebeandefinitionexception)
- [How do you solve NoSuchBeanDefinitionException?](docs/spring-questions.md#how-do-you-solve-nosuchbeandefinitionexception)
- [What is @Primary?](docs/spring-questions.md#what-is-primary)
- [What is @Qualifier?](docs/spring-questions.md#what-is-qualifier)
- [What is CDI (Contexts and Dependency Injection)?](docs/spring-questions.md#what-is-cdi-contexts-and-dependency-injection)
- [Does Spring Support CDI?](docs/spring-questions.md#does-spring-support-cdi)
- [Would you recommed to use CDI or Spring Annotations?](docs/spring-questions.md#would-you-recommed-to-use-cdi-or-spring-annotations)
- [What are the major features in different versions of Spring?](docs/spring-questions.md#what-are-the-major-features-in-different-versions-of-spring)
- [What are new features in Spring Framework 4.0?](docs/spring-questions.md#what-are-new-features-in-spring-framework-40)
- [What are new features in Spring Framework 5.0?](docs/spring-questions.md#what-are-new-features-in-spring-framework-50)
- [What are important Spring Modules?](docs/spring-questions.md#what-are-important-spring-modules)
- [What are important Spring Projects?](docs/spring-questions.md#what-are-important-spring-projects)
- [What is the simplest way of ensuring that we are using single version of all Spring related dependencies?](docs/spring-questions.md#what-is-the-simplest-way-of-ensuring-that-we-are-using-single-version-of-all-spring-related-dependencies)
- [Name some of the design patterns used in Spring Framework?](docs/spring-questions.md#name-some-of-the-design-patterns-used-in-spring-framework)
- [What do you think about Spring Framework?](docs/spring-questions.md#what-do-you-think-about-spring-framework)
- [Why is Spring Popular?](docs/spring-questions.md#why-is-spring-popular)
- [Can you give a big picture of the Spring Framework?](docs/spring-questions.md#can-you-give-a-big-picture-of-the-spring-framework)
 
#### Spring Web MVC
Answers: [spring-questions.md](docs/spring-questions.md#spring-web-mvc)

- [How to Get Servletcontext and Servletconfig Objects in a Spring Bean?](docs/spring-questions.md#how-to-get-servletcontext-and-servletconfig-objects-in-a-spring-bean)
- [What Is a Controller in Spring Mvc?](docs/spring-questions.md#what-is-a-controller-in-spring-mvc)
- [How Does the @Requestmapping Annotation Work?](docs/spring-questions.md#how-does-the-requestmapping-annotation-work)
- [What is Model 1 architecture?](docs/spring-questions.md#what-is-model-1-architecture)
- [What is Model 2 architecture?](docs/spring-questions.md#what-is-model-2-architecture)
- [What is Model 2 Front Controller architecture?](docs/spring-questions.md#what-is-model-2-front-controller-architecture)
- [Can you show an example controller method in Spring MVC?](docs/spring-questions.md#can-you-show-an-example-controller-method-in-spring-mvc)
- [Can you explain a simple flow in Spring MVC?](docs/spring-questions.md#can-you-explain-a-simple-flow-in-spring-mvc)
- [What is a ViewResolver?](docs/spring-questions.md#what-is-a-viewresolver)
- [What is Model?](docs/spring-questions.md#what-is-model)
- [What is ModelAndView?](docs/spring-questions.md#what-is-modelandview)
- [What is a RequestMapping?](docs/spring-questions.md#what-is-a-requestmapping)
- [What is Dispatcher Servlet?](docs/spring-questions.md#what-is-dispatcher-servlet)
- [How do you set up Dispatcher Servlet?](docs/spring-questions.md#how-do-you-set-up-dispatcher-servlet)
- [What is a form backing object?](docs/spring-questions.md#what-is-a-form-backing-object)
- [How is validation done using Spring MVC?](docs/spring-questions.md#how-is-validation-done-using-spring-mvc)
- [What is BindingResult?](docs/spring-questions.md#what-is-bindingresult)
- [How do you map validation results to your view?](docs/spring-questions.md#how-do-you-map-validation-results-to-your-view)
- [What are Spring Form Tags?](docs/spring-questions.md#what-are-spring-form-tags)
- [What is a Path Variable?](docs/spring-questions.md#what-is-a-path-variable)
- [What is a Model Attribute?](docs/spring-questions.md#what-is-a-model-attribute)
- [What is a Session Attribute?](docs/spring-questions.md#what-is-a-session-attribute)
- [What is a init binder?](docs/spring-questions.md#what-is-a-init-binder)
- [How do you set default date format with Spring?](docs/spring-questions.md#how-do-you-set-default-date-format-with-spring)
- [Why is Spring MVC so popular?](docs/spring-questions.md#why-is-spring-mvc-so-popular)

#### Spring Boot
Answers: [spring-questions.md](docs/spring-questions.md#spring-boot)

- [What is Spring Boot?](docs/spring-questions.md#what-is-spring-boot-1)
- [What are the important Goals of Spring Boot?](docs/spring-questions.md#what-are-the-important-goals-of-spring-boot)
- [What are the important Features of Spring Boot?](docs/spring-questions.md#what-are-the-important-features-of-spring-boot)
- [Compare Spring Boot vs Spring?](docs/spring-questions.md#compare-spring-boot-vs-spring)
- [Compare Spring Boot vs Spring MVC?](docs/spring-questions.md#compare-spring-boot-vs-spring-mvc)
- [What is the importance of @SpringBootApplication?](docs/spring-questions.md#what-is-the-importance-of-springbootapplication)
- [What is Auto Configuration?](docs/spring-questions.md#what-is-auto-configuration)
- [How can we find more information about Auto Configuration?](docs/spring-questions.md#how-can-we-find-more-information-about-auto-configuration)
- [What is an embedded server? Why is it important?](docs/spring-questions.md#what-is-an-embedded-server-why-is-it-important)
- [What is the default embedded server with Spring Boot?](docs/spring-questions.md#what-is-the-default-embedded-server-with-spring-boot)
- [What are the other embedded servers supported by Spring Boot?](docs/spring-questions.md#what-are-the-other-embedded-servers-supported-by-spring-boot)
- [What are Starter Projects?](docs/spring-questions.md#what-are-starter-projects)
- [Can you give examples of important starter projects?](docs/spring-questions.md#can-you-give-examples-of-important-starter-projects)
- [What is Starter Parent?](docs/spring-questions.md#what-is-starter-parent)
- [What are the different things that are defined in Starter Parent?](docs/spring-questions.md#what-are-the-different-things-that-are-defined-in-starter-parent)
- [How does Spring Boot enforce common dependency management for all its Starter projects?](docs/spring-questions.md#how-does-spring-boot-enforce-common-dependency-management-for-all-its-starter-projects)
- [What is Spring Initializr?](docs/spring-questions.md#what-is-spring-initializr)
- [What is application.properties?](docs/spring-questions.md#what-is-applicationproperties)
- [What are some of the important things that can customized in application.properties?](docs/spring-questions.md#what-are-some-of-the-important-things-that-can-customized-in-applicationproperties)
- [How do you externalize configuration using Spring Boot?](docs/spring-questions.md#how-do-you-externalize-configuration-using-spring-boot)
- [How can you add custom application properties using Spring Boot?](docs/spring-questions.md#how-can-you-add-custom-application-properties-using-spring-boot)
- [What is @ConfigurationProperties?](docs/spring-questions.md#what-is-configurationproperties)
- [What is a profile?](docs/spring-questions.md#what-is-a-profile)
- [How do you define beans for a specific profile?](docs/spring-questions.md#how-do-you-define-beans-for-a-specific-profile)
- [How do you create application configuration for a specific profile?](docs/spring-questions.md#how-do-you-create-application-configuration-for-a-specific-profile)
- [How do you have different configuration for different environments?](docs/spring-questions.md#how-do-you-have-different-configuration-for-different-environments)
- [What is Spring Boot Actuator?](docs/spring-questions.md#what-is-spring-boot-actuator)
- [How do you monitor web services using Spring Boot Actuator?](docs/spring-questions.md#how-do-you-monitor-web-services-using-spring-boot-actuator)
- [How do you find more information about your application envrionment using Spring Boot?](docs/spring-questions.md#how-do-you-find-more-information-about-your-application-envrionment-using-spring-boot)
- [What is a CommandLineRunner?](docs/spring-questions.md#what-is-a-commandlinerunner)
 
**Spring Data Access**
* [What Is Spring Jdbctemplate Class and How to Use It?](docs/spring-questions.md#what-is-spring-jdbctemplate-class-and-how-to-use-it)
* [How Would You Enable Transactions in Spring and What Are Their Benefits?](docs/spring-questions.md#how-would-you-enable-transactions-in-spring-and-what-are-their-benefits)
* [What Is Spring Dao?](docs/spring-questions.md#what-is-spring-dao)
- [What is Spring Data?](docs/spring-questions.md#what-is-spring-data)
- [What is the need for Spring Data?](docs/spring-questions.md#what-is-the-need-for-spring-data)
- [What is Spring Data JPA?](docs/spring-questions.md#what-is-spring-data-jpa)
- [What is a CrudRepository?](docs/spring-questions.md#what-is-a-crudrepository)
- [What is a PagingAndSortingRepository?](docs/spring-questions.md#what-is-a-pagingandsortingrepository)
 
#### Spring Aspect-Oriented Programming (AOP)
Answers: [spring-questions.md](docs/spring-questions.md#spring-aop)

* [What Is Aspect-Oriented Programming?](docs/spring-questions.md#what-is-aspect-oriented-programming)
* [What Are Aspect, Advice, Pointcut, and Joinpoint in Aop?](docs/spring-questions.md#what-are-aspect-advice-pointcut-and-joinpoint-in-aop)
* [What Is Weaving?](docs/spring-questions.md#what-is-weaving)
- [What are cross cutting concerns?](docs/spring-questions.md#what-are-cross-cutting-concerns)
- [How do you implement cross cutting concerns in a web application?](docs/spring-questions.md#how-do-you-implement-cross-cutting-concerns-in-a-web-application)
- [If you would want to log every request to a web application, what are the options you can think of?](docs/spring-questions.md#if-you-would-want-to-log-every-request-to-a-web-application-what-are-the-options-you-can-think-of)
- [If you would want to track performance of every request, what options can you think of?](docs/spring-questions.md#if-you-would-want-to-track-performance-of-every-request-what-options-can-you-think-of)
- [What is an Aspect and Pointcut in AOP?](docs/spring-questions.md#what-is-an-aspect-and-pointcut-in-aop)
- [What are the different types of AOP advices?](docs/spring-questions.md#what-are-the-different-types-of-aop-advices)
- [What is weaving?](docs/spring-questions.md#what-is-weaving)
- [Compare Spring AOP vs AspectJ?](docs/spring-questions.md#compare-spring-aop-vs-aspectj)
 
#### Spring 5
Answers: [spring-questions.md](docs/spring-questions.md#spring-5)

Answered in [Spring Reactive interview questions](docs/spring.md#spring-reactive-interview-questions).
* [What Is Reactive Programming?](docs/spring-questions.md#what-is-reactive-programming)
* [What Is Spring Webflux?](docs/spring-questions.md#what-is-spring-webflux)
* [What Are the Mono and Flux Types?](docs/spring-questions.md#what-are-the-mono-and-flux-types)
* [What Is the Use of Webclient and Webtestclient?](docs/spring-questions.md#what-is-the-use-of-webclient-and-webtestclient)
* [What Are the Disadvantages of Using Reactive Streams?](docs/spring-questions.md#what-are-the-disadvantages-of-using-reactive-streams)
* [Is Spring 5 Compatible with Older Versions of Java?](docs/spring-questions.md#is-spring-5-compatible-with-older-versions-of-java)
* [How Ow Spring 5 Integrates with Jdk 9 Modularity?](docs/spring-questions.md#how-ow-spring-5-integrates-with-jdk-9-modularity)
* [Can We Use Both Web Mvc and Webflux in the Same Application?](docs/spring-questions.md#can-we-use-both-web-mvc-and-webflux-in-the-same-application)
 
### Database Connectivity - JDBC, Spring JDBC & JPA, Hibernate
Answers: [hibernate-jpa.md](docs/hibernate-jpa.md#questions-from-the-readme-list)

- [What is Spring JDBC? How is different from JDBC?](docs/hibernate-jpa.md#what-is-spring-jdbc-how-is-different-from-jdbc)
- [What is a JdbcTemplate?](docs/hibernate-jpa.md#what-is-a-jdbctemplate)
- [What is a RowMapper?](docs/hibernate-jpa.md#what-is-a-rowmapper)
- [What is JPA?](docs/hibernate-jpa.md#what-is-jpa)
- [What is Hibernate?](docs/hibernate-jpa.md#what-is-hibernate)
- [How do you define an entity in JPA?](docs/hibernate-jpa.md#how-do-you-define-an-entity-in-jpa)
- [What is an Entity Manager?](docs/hibernate-jpa.md#what-is-an-entity-manager)
- [What is a Persistence Context?](docs/hibernate-jpa.md#what-is-a-persistence-context)
- [How do you map relationships in JPA?](docs/hibernate-jpa.md#how-do-you-map-relationships-in-jpa)
- [What are the different types of relationships in JPA?](docs/hibernate-jpa.md#what-are-the-different-types-of-relationships-in-jpa)
- [How do you define One to One Mapping in JPA?](docs/hibernate-jpa.md#how-do-you-define-one-to-one-mapping-in-jpa)
- [How do you define One to Many Mapping in JPA?](docs/hibernate-jpa.md#how-do-you-define-one-to-many-mapping-in-jpa)
- [How do you define Many to Many Mapping in JPA?](docs/hibernate-jpa.md#how-do-you-define-many-to-many-mapping-in-jpa)
- [How do you define a datasource in a Spring Context?](docs/hibernate-jpa.md#how-do-you-define-a-datasource-in-a-spring-context)
- [What is the use of persistence.xml](docs/hibernate-jpa.md#what-is-the-use-of-persistencexml)
- [How do you configure Entity Manager Factory and Transaction Manager?](docs/hibernate-jpa.md#how-do-you-configure-entity-manager-factory-and-transaction-manager)
- [How do you define transaction management for Spring – Hibernate integration?](docs/hibernate-jpa.md#how-do-you-define-transaction-management-for-spring--hibernate-integration)
- [What is Hibernate Framework?](docs/hibernate-jpa.md#what-is-hibernate-framework)
- [What is Java Persistence API (JPA)?](docs/hibernate-jpa.md#what-is-java-persistence-api-jpa)
- [What are the important benefits of using Hibernate Framework?](docs/hibernate-jpa.md#what-are-the-important-benefits-of-using-hibernate-framework)
- [What are the advantages of Hibernate over JDBC?](docs/hibernate-jpa.md#what-are-the-advantages-of-hibernate-over-jdbc)
- [Name some important interfaces of Hibernate framework?](docs/hibernate-jpa.md#name-some-important-interfaces-of-hibernate-framework)
- [What is hibernate configuration file?](docs/hibernate-jpa.md#what-is-hibernate-configuration-file)
- [What is hibernate mapping file?](docs/hibernate-jpa.md#what-is-hibernate-mapping-file)
- [Name some important annotations used for Hibernate mapping?](docs/hibernate-jpa.md#name-some-important-annotations-used-for-hibernate-mapping)
- [What is Hibernate SessionFactory and how to configure it?](docs/hibernate-jpa.md#what-is-hibernate-sessionfactory-and-how-to-configure-it)
- [Hibernate SessionFactory is thread safe?](docs/hibernate-jpa.md#hibernate-sessionfactory-is-thread-safe)
- [What is Hibernate Session and how to get it?](docs/hibernate-jpa.md#what-is-hibernate-session-and-how-to-get-it)
- [Hibernate Session is thread safe?](docs/hibernate-jpa.md#hibernate-session-is-thread-safe)
- [What is difference between openSession and getCurrentSession?](docs/hibernate-jpa.md#what-is-difference-between-opensession-and-getcurrentsession)
- [What is difference between Hibernate Session get() and load() method?](docs/hibernate-jpa.md#what-is-difference-between-hibernate-session-get-and-load-method)
- [What is hibernate caching? Explain Hibernate first level cache?](docs/hibernate-jpa.md#what-is-hibernate-caching-explain-hibernate-first-level-cache)
- [How to configure Hibernate Second Level Cache using EHCache?](docs/hibernate-jpa.md#how-to-configure-hibernate-second-level-cache-using-ehcache)
- [What are different states of an entity bean?](docs/hibernate-jpa.md#what-are-different-states-of-an-entity-bean)
- [What is use of Hibernate Session merge() call?](docs/hibernate-jpa.md#what-is-use-of-hibernate-session-merge-call)
- [What is difference between Hibernate save(), saveOrUpdate() and persist() methods?](docs/hibernate-jpa.md#what-is-difference-between-hibernate-save-saveorupdate-and-persist-methods)
- [What will happen if we don’t have no-args constructor in Entity bean?](docs/hibernate-jpa.md#what-will-happen-if-we-dont-have-no-args-constructor-in-entity-bean)
- [What is difference between sorted collection and ordered collection, which one is better?](docs/hibernate-jpa.md#what-is-difference-between-sorted-collection-and-ordered-collection-which-one-is-better)
- [What are the collection types in Hibernate?](docs/hibernate-jpa.md#what-are-the-collection-types-in-hibernate)
- [How to implement Joins in Hibernate?](docs/hibernate-jpa.md#how-to-implement-joins-in-hibernate)
- [Why we should not make Entity Class final?](docs/hibernate-jpa.md#why-we-should-not-make-entity-class-final)
- [What is HQL and what are it’s benefits?](docs/hibernate-jpa.md#what-is-hql-and-what-are-its-benefits)
- [What is Query Cache in Hibernate?](docs/hibernate-jpa.md#what-is-query-cache-in-hibernate)
- [Can we execute native sql query in hibernate?](docs/hibernate-jpa.md#can-we-execute-native-sql-query-in-hibernate)
- [What is the benefit of native sql query support in hibernate?](docs/hibernate-jpa.md#what-is-the-benefit-of-native-sql-query-support-in-hibernate)
- [What is Named SQL Query?](docs/hibernate-jpa.md#what-is-named-sql-query)
- [What are the benefits of Named SQL Query?](docs/hibernate-jpa.md#what-are-the-benefits-of-named-sql-query)
- [What is the benefit of Hibernate Criteria API?](docs/hibernate-jpa.md#what-is-the-benefit-of-hibernate-criteria-api)
- [How to log hibernate generated sql queries in log files?](docs/hibernate-jpa.md#how-to-log-hibernate-generated-sql-queries-in-log-files)
- [What is Hibernate Proxy and how it helps in lazy loading?](docs/hibernate-jpa.md#what-is-hibernate-proxy-and-how-it-helps-in-lazy-loading)
- [How to implement relationships in hibernate?](docs/hibernate-jpa.md#how-to-implement-relationships-in-hibernate)
- [How transaction management works in Hibernate?](docs/hibernate-jpa.md#how-transaction-management-works-in-hibernate)
- [What is cascading and what are different types of cascading?](docs/hibernate-jpa.md#what-is-cascading-and-what-are-different-types-of-cascading)
- [How to integrate log4j logging in hibernate application?](docs/hibernate-jpa.md#how-to-integrate-log4j-logging-in-hibernate-application)
- [How to use application server JNDI DataSource with Hibernate framework?](docs/hibernate-jpa.md#how-to-use-application-server-jndi-datasource-with-hibernate-framework)
- [How to integrate Hibernate and Spring frameworks?](docs/hibernate-jpa.md#how-to-integrate-hibernate-and-spring-frameworks)
- [What is HibernateTemplate class?](docs/hibernate-jpa.md#what-is-hibernatetemplate-class)
- [How to integrate Hibernate with Servlet or Struts2 web applications?](docs/hibernate-jpa.md#how-to-integrate-hibernate-with-servlet-or-struts2-web-applications)
- [Which design patterns are used in Hibernate framework?](docs/hibernate-jpa.md#which-design-patterns-are-used-in-hibernate-framework)
- [What are best practices to follow with Hibernate framework?](docs/hibernate-jpa.md#what-are-best-practices-to-follow-with-hibernate-framework)
- [What is Hibernate Validator Framework?](docs/hibernate-jpa.md#what-is-hibernate-validator-framework)
- [What is Spring JDBC? How is different from JDBC?](docs/hibernate-jpa.md#what-is-spring-jdbc-how-is-different-from-jdbc)
- [What is a JdbcTemplate?](docs/hibernate-jpa.md#what-is-a-jdbctemplate)
- [What is a RowMapper?](docs/hibernate-jpa.md#what-is-a-rowmapper)
- [What is JPA?](docs/hibernate-jpa.md#what-is-jpa)
- [What is Hibernate?](docs/hibernate-jpa.md#what-is-hibernate)
- [How do you define an entity in JPA?](docs/hibernate-jpa.md#how-do-you-define-an-entity-in-jpa)
- [What is an Entity Manager?](docs/hibernate-jpa.md#what-is-an-entity-manager)
- [What is a Persistence Context?](docs/hibernate-jpa.md#what-is-a-persistence-context)
- [How do you map relationships in JPA?](docs/hibernate-jpa.md#how-do-you-map-relationships-in-jpa)
- [What are the different types of relationships in JPA?](docs/hibernate-jpa.md#what-are-the-different-types-of-relationships-in-jpa)
- [How do you define One to One Mapping in JPA?](docs/hibernate-jpa.md#how-do-you-define-one-to-one-mapping-in-jpa)
- [How do you define One to Many Mapping in JPA?](docs/hibernate-jpa.md#how-do-you-define-one-to-many-mapping-in-jpa)
- [How do you define Many to Many Mapping in JPA?](docs/hibernate-jpa.md#how-do-you-define-many-to-many-mapping-in-jpa)
- [How do you define a datasource in a Spring Context?](docs/hibernate-jpa.md#how-do-you-define-a-datasource-in-a-spring-context)
- [What is the use of persistence.xml](docs/hibernate-jpa.md#what-is-the-use-of-persistencexml)
- [How do you configure Entity Manager Factory and Transaction Manager?](docs/hibernate-jpa.md#how-do-you-configure-entity-manager-factory-and-transaction-manager)
- [How do you define transaction management for Spring – Hibernate integration?](docs/hibernate-jpa.md#how-do-you-define-transaction-management-for-spring--hibernate-integration)

https://www.journaldev.com/3633/hibernate-interview-questions-and-answers

### Unit Testing
Answers: [spring-testing.md](docs/spring-testing.md#questions-from-the-readme-list)

- [How does Spring Framework Make Unit Testing Easy?](docs/spring-testing.md#how-does-spring-framework-make-unit-testing-easy)
- [What is Mockito?](docs/spring-testing.md#what-is-mockito)
- [What is your favorite mocking framework?](docs/spring-testing.md#what-is-your-favorite-mocking-framework)
- [How do you do mock data with Mockito?](docs/spring-testing.md#how-do-you-do-mock-data-with-mockito)
- [What are the different mocking annotations that you worked with?](docs/spring-testing.md#what-are-the-different-mocking-annotations-that-you-worked-with)
- [What is MockMvc?](docs/spring-testing.md#what-is-mockmvc)
- [What is @WebMvcTest?](docs/spring-testing.md#what-is-webmvctest)
- [What is @MockBean?](docs/spring-testing.md#what-is-mockbean)
- [How do you write a unit test with MockMVC?](docs/spring-testing.md#how-do-you-write-a-unit-test-with-mockmvc)
- [What is JSONAssert?](docs/spring-testing.md#what-is-jsonassert)
- [How do you write an integration test with Spring Boot?](docs/spring-testing.md#how-do-you-write-an-integration-test-with-spring-boot)
- [What is @SpringBootTest?](docs/spring-testing.md#what-is-springboottest)
- [What is @LocalServerPort?](docs/spring-testing.md#what-is-localserverport)
- [What is TestRestTemplate?](docs/spring-testing.md#what-is-testresttemplate)

### Node.js
Answers: [docs/nodejs.md](docs/nodejs.md)
- Event loop phases, `process.nextTick` vs `setImmediate`, what blocks the loop, worker threads vs cluster, streams and backpressure, Express / Fastify / NestJS, scaling, memory leaks, graceful shutdown, Node 22–26, Node vs Java/Spring

## Web Services

### SOAP Web Services
Answers: [web-services.md](docs/web-services.md#soap-questions-from-the-readme-list)

- [What is a Web Service?](docs/web-services.md#what-is-a-web-service)
- [What is SOAP Web Service?](docs/web-services.md#what-is-soap-web-service)
- [What is SOAP?](docs/web-services.md#what-is-soap)
- [Waht is a SOAP Envelope?](docs/web-services.md#waht-is-a-soap-envelope)
- [What is SOAP Header and SOAP Body?](docs/web-services.md#what-is-soap-header-and-soap-body)
- [Can you give an example of SOAP Request and SOAP Response?](docs/web-services.md#can-you-give-an-example-of-soap-request-and-soap-response)
- [What is a SOAP Header? What kind of information is sent in a SOAP Header?](docs/web-services.md#what-is-a-soap-header-what-kind-of-information-is-sent-in-a-soap-header)
- [Can you give an example of a SOAP Header with Authentication information?](docs/web-services.md#can-you-give-an-example-of-a-soap-header-with-authentication-information)
- [What is WSDL (Web Service Definition Language)?](docs/web-services.md#what-is-wsdl-web-service-definition-language)
- [What are the different parts of a WSDL?](docs/web-services.md#what-are-the-different-parts-of-a-wsdl)
- [What is Contract First Approach?](docs/web-services.md#what-is-contract-first-approach)
- [What is an XSD?](docs/web-services.md#what-is-an-xsd)
- [Can you give an example of an XSD?](docs/web-services.md#can-you-give-an-example-of-an-xsd)
- [What is JAXB?](docs/web-services.md#what-is-jaxb)
- [How do you configure a JAXB Plugin?](docs/web-services.md#how-do-you-configure-a-jaxb-plugin)
- [What is an Endpoint?](docs/web-services.md#what-is-an-endpoint)
- [Can you show an example endpoint written with Spring Web Services?](docs/web-services.md#can-you-show-an-example-endpoint-written-with-spring-web-services)
- [What is a MessageDispatcherServlet?](docs/web-services.md#what-is-a-messagedispatcherservlet)
- [How do you configure a MessageDispatcherServlet?](docs/web-services.md#how-do-you-configure-a-messagedispatcherservlet)
- [How do you generate a WSDL using Spring Web Services?](docs/web-services.md#how-do-you-generate-a-wsdl-using-spring-web-services)
- [How do you implement error handling for SOAP Web Services?](docs/web-services.md#how-do-you-implement-error-handling-for-soap-web-services)
- [What is a SOAP Fault?](docs/web-services.md#what-is-a-soap-fault)

### RESTful Web Services
Answers: [web-services.md](docs/web-services.md#rest-questions-from-the-readme-list)

- [What is REST?](docs/web-services.md#what-is-rest)
- [What are the key concepts in designing RESTful API?](docs/web-services.md#what-are-the-key-concepts-in-designing-restful-api)
- [What are the Best Practices of RESTful Services?](docs/web-services.md#what-are-the-best-practices-of-restful-services)
- [Can you show the code for an example Get Resource method with Spring REST?](docs/web-services.md#can-you-show-the-code-for-an-example-get-resource-method-with-spring-rest)
- [What happens when we return a bean from a Request Mapping Method?](docs/web-services.md#what-happens-when-we-return-a-bean-from-a-request-mapping-method)
- [What is GetMapping and what are the related methods available in Spring MVC?](docs/web-services.md#what-is-getmapping-and-what-are-the-related-methods-available-in-spring-mvc)
- [Can you show the code for an example Post Resource method with Spring REST?](docs/web-services.md#can-you-show-the-code-for-an-example-post-resource-method-with-spring-rest)
- [What is the appropriate HTTP Response Status for successful execution of a Resource Creation?](docs/web-services.md#what-is-the-appropriate-http-response-status-for-successful-execution-of-a-resource-creation)
- [Why do we use ResponseEntity in a RESTful Service?](docs/web-services.md#why-do-we-use-responseentity-in-a-restful-service)
- [What is HATEOAS?](docs/web-services.md#what-is-hateoas)
- [Can you give an Example Response for HATEOAS?](docs/web-services.md#can-you-give-an-example-response-for-hateoas)
- [How do we implement it using Spring?](docs/web-services.md#how-do-we-implement-it-using-spring)
- [How do you document RESTful web services?](docs/web-services.md#how-do-you-document-restful-web-services)
- [Can you give a brief idea about Swagger Documentation?](docs/web-services.md#can-you-give-a-brief-idea-about-swagger-documentation)
- [How do you automate generation of Swagger Documentation from RESTful Web Services?](docs/web-services.md#how-do-you-automate-generation-of-swagger-documentation-from-restful-web-services)
- [How do you add custom information to Swagger Documentation generated from RESTful Web Services?](docs/web-services.md#how-do-you-add-custom-information-to-swagger-documentation-generated-from-restful-web-services)
- [What is Swagger-UI?](docs/web-services.md#what-is-swagger-ui)
- [What is "Representation" of a Resource?](docs/web-services.md#what-is-representation-of-a-resource)
- [What is Content Negotiation?](docs/web-services.md#what-is-content-negotiation)
- [Which HTTP Header is used for Content Negotiation?](docs/web-services.md#which-http-header-is-used-for-content-negotiation)
- [How do we implement it using Spring Boot?](docs/web-services.md#how-do-we-implement-it-using-spring-boot)
- [How do you add XML support to your RESTful Services built with Spring Boot?](docs/web-services.md#how-do-you-add-xml-support-to-your-restful-services-built-with-spring-boot)
- [How do you implement Exception Handling for RESTFul Web Services?](docs/web-services.md#how-do-you-implement-exception-handling-for-restful-web-services)
- [What are the best practices related to Exception Handling with respect to RESTful Web Services?](docs/web-services.md#what-are-the-best-practices-related-to-exception-handling-with-respect-to-restful-web-services)
- [What are the different error status that you would return in RESTful Web Services?](docs/web-services.md#what-are-the-different-error-status-that-you-would-return-in-restful-web-services)
- [How would you implement them using Spring Boot?](docs/web-services.md#how-would-you-implement-them-using-spring-boot)
- [What HTTP Response Status do you return for validation errors?](docs/web-services.md#what-http-response-status-do-you-return-for-validation-errors)
- [How do you handle Validation Errors with RESTful Web Services?](docs/web-services.md#how-do-you-handle-validation-errors-with-restful-web-services)
- [Why do we need Versioning for  RESTful Web Services?](docs/web-services.md#why-do-we-need-versioning-for-restful-web-services)
- [What are the versioning options that are available?](docs/web-services.md#what-are-the-versioning-options-that-are-available)
- [How do you implement Versioning for RESTful Web Services?](docs/web-services.md#how-do-you-implement-versioning-for-restful-web-services)

https://github.com/in28minutes/in28minutes-initiatives/blob/master/The-in28Minutes-CourseGuides/spring-interview-questions.md

## Databases

### SQL, transactions and locking
Answers: [docs/databases.md](docs/databases.md)
- [SQL joins and self join](docs/databases.md#sql-joins-and-self-join) (with sample tables, second highest salary, find duplicates)
- [Transactions and isolation levels](docs/databases.md#transactions-and-isolation-levels) (ACID, dirty / non-repeatable / phantom reads, MVCC)
- [Optimistic vs pessimistic locking](docs/databases.md#optimistic-vs-pessimistic-locking) (the "last seat" story, `@Version`, `SELECT ... FOR UPDATE`, deadlocks)
- Also see: [SQL vs NoSQL](docs/system-design.md#sql-vs-nosql), [Database indexes](docs/system-design.md#database-indexes), [Replication](docs/system-design.md#database-replication-read-replicas), [Sharding](docs/system-design.md#partitioning-and-sharding)

### MongoDB
Answers: [mongodb.md](docs/mongodb.md#questions-from-the-readme-list)

* [Does Mongodb Support Foreign Key Constraints?](docs/mongodb.md#does-mongodb-support-foreign-key-constraints)
* [Which are the most important features of MongoDB?](docs/mongodb.md#which-are-the-most-important-features-of-mongodb)
* [How many indexes does MongoDB create by default for a new collection?](docs/mongodb.md#how-many-indexes-does-mongodb-create-by-default-for-a-new-collection)
* [Explain what is MongoDB?](docs/mongodb.md#explain-what-is-mongodb)
* [What is “Namespace” in MongoDB?](docs/mongodb.md#what-is-namespace-in-mongodb)
* [Why does Profiler use in MongoDB?](docs/mongodb.md#why-does-profiler-use-in-mongodb)
* [If you remove an object attribute, is it deleted from the database?](docs/mongodb.md#if-you-remove-an-object-attribute-is-it-deleted-from-the-database)
* [Does MongoDB need a lot space of Random Access Memory (RAM)?](docs/mongodb.md#does-mongodb-need-a-lot-space-of-random-access-memory-ram)
* [What is a replica set?](docs/mongodb.md#what-is-a-replica-set)
*  [What Is Replication In MongoDB?](docs/mongodb.md#what-is-replication-in-mongodb)
*  [Compare SQL databases and MongoDB at a high level.](docs/mongodb.md#compare-sql-databases-and-mongodb-at-a-high-level)
*  [What is BSON in MongoDB?](docs/mongodb.md#what-is-bson-in-mongodb)
*  [How is data stored in MongoDB?](docs/mongodb.md#how-is-data-stored-in-mongodb)
*  [Mention the command to insert a document in a database called school and collection called persons.](docs/mongodb.md#mention-the-command-to-insert-a-document-in-a-database-called-school-and-collection-called-persons)
*  [What are Indexes in MongoDB?](docs/mongodb.md#what-are-indexes-in-mongodb)
*  [Can you create an index on an array field in MongoDB? If yes, what happens in this case?](docs/mongodb.md#can-you-create-an-index-on-an-array-field-in-mongodb-if-yes-what-happens-in-this-case)
*  [When should we embed one document within another in MongoDB?](docs/mongodb.md#when-should-we-embed-one-document-within-another-in-mongodb)
*  [What do you understand by NoSQL databases? Explain.](docs/mongodb.md#what-do-you-understand-by-nosql-databases-explain)
*  [What is the difference between MongoDB and MySQL?](docs/mongodb.md#what-is-the-difference-between-mongodb-and-mysql)
*  [What is the difference b/w MongoDB and CouchDB?](docs/mongodb.md#what-is-the-difference-bw-mongodb-and-couchdb)
*  [Explain the structure of ObjectID in MongoDB](docs/mongodb.md#explain-the-structure-of-objectid-in-mongodb)
*  [What is sharding?](docs/mongodb.md#what-is-sharding)
*  [What are NoSQL databases? What are the different types of NoSQL databases?](docs/mongodb.md#what-are-nosql-databases-what-are-the-different-types-of-nosql-databases)
*  [How is MongoDB better than other SQL databases?](docs/mongodb.md#how-is-mongodb-better-than-other-sql-databases)
*  [What does MongoDB not being ACID compliant really mean?](docs/mongodb.md#what-does-mongodb-not-being-acid-compliant-really-mean)
*  [How can you achieve primary key - foreign key rel