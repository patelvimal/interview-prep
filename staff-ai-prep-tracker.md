# Staff-Level Interview + AI Skillset: 13-Week Daily Tracker (Hybrid DSA Edition)

**Start date:** ________  **Target interview window:** ________  **Target companies (3-5):** ________  
**Companion handbook:** `dsa-pattern-handbook.md` (14 pattern families, invariants, Python templates, problem ladders)  
**Interactive version:** `staff-ai-prep-tracker.html` (open in any browser; saves all ticks & logs to `localStorage`)

---

## 1. Inputs this plan is built on

| Item | Your answer |
|---|---|
| Outcome | Job switch / interviews |
| Target level | Staff / Principal / Architect |
| Company type | Big Tech + AI-first companies |
| Timeline | 3 months (13 weeks incl. taper) |
| Time | 2-3 h weekdays, 5-6 h weekends (2.5 h / 6 h / 5 h = 23.5 h/week, ~305 h total) |
| Background | Full-stack |
| DSA level & method | Beginner -> **Hybrid** (foundations -> 14 pattern modules -> blind interleaved sets -> spaced retrieval) |
| System design (LLD/HLD) | Limited |
| AI focus | Applied LLM / GenAI + AI system design |
| Language | Python |
| Extras | Mocks + revision, portfolio AI projects, behavioral prep, Python & AI fundamentals |

---

## 2. Architect's assessment & Hybrid DSA fix

1. **DSA is now paced for real learning, not solution-reading.** Instead of 150 rushed problems, you master **~115 curated problems** across **14 pattern families**, solved **2-3 times each** via spaced retrieval (+1, +3, +7, +21 days). Weekdays are 1-2 problems in 75 min, preceded by a 10-min template/pattern recall drill.
2. **Hard topics get real room:** Recursion & call stack upfront (Week 1), Binary Search incl. Binary Search on Answer (3+ days, Week 3), Graphs (2 weeks, Weeks 6-7), and Dynamic Programming (3 weeks, Weeks 8-10).
3. **Blind recognition prevents recipe memorization:** Saturday DSA blocks are **interleaved sets with no topic tags**—you must name the pattern and invariant before coding.
4. **Rebalanced within 13 weeks:** +2.5 h/week moved into DSA (mainly from AI project polish time) so total stays 23.5 h/week. AI projects stay practical and shippable without bloating.
5. **Staff signal still leads:** Design (HLD + LLD + AI design) + Staff behavioral narrative remain core pillars.

### Time budget (per week — 23.5 h total)

| Track | Hours | Schedule |
|---|---|---|
| DSA (Hybrid) | 9.0 | 5 x 75m weekdays (6.25h) + 120m Sat blind set (2.0h) + 45m Sun retrieval/build (0.75h) |
| HLD (incl. AI design) | 4.0 | Mon & Fri 60m blocks (2.0h) + 120m Sat deep dive (2.0h) |
| AI build | 5.5 | Tue & Thu 60m blocks (2.0h) + 120m Sat (2.0h) + 90m Sun (1.5h) |
| LLD | 1.5 | Wed 60m block (1.0h) + 30m Sun implementation (0.5h) |
| Mock interview | 1.5 | Sunday 90m (from Week 4) |
| Behavioral / Staff narrative | 0.5 | Sunday 30m |
| Close-out / revision | 1.25 | 15m x 5 weekdays |
| Weekly review | 0.25 | Sunday 15m |

### Daily templates

**Weekday (150 min):** DSA 75m (10m recall drill + 65m pattern module) -> Focus block 60m -> Close-out 15m  
Focus rotation: **Mon** HLD · **Tue** AI · **Wed** LLD · **Thu** AI build · **Fri** HLD

**Saturday (360 min):** DSA blind interleaved set & post-mortem 120m -> HLD deep-dive case 120m -> AI project 120m

**Sunday (300 min):** DSA retrieval / build-from-scratch 45m -> AI project 90m -> Mock 90m -> LLD code 30m -> Behavioral 30m -> Weekly review 15m

---

## 3. Phase map and gates

| Phase | Weeks | Focus | Exit gate |
|---|---|---|---|
| 0. Setup | Day 0 | Baseline, tooling, mistake log | Baseline recorded |
| 1. Foundations | 1-4 | Meta-skills, Recursion, Hashing, Scanning, Stack, Binary Search, LL, Trees/Tries; HLD blocks; OOP; RAG v2 | **Gate 1** (end W4) |
| 2. Core build | 5-8 | Heaps, Intervals, Backtracking, Graphs (2w), DP Part 1; Classic HLD; LLD classics; Agent + Evals + Guardrails | **Gate 2** (end W8) |
| 3. Advanced + AI design | 9-11 | DP Parts 2-3, Greedy, Bits, Design DS; AI system design; Capstone; Applications start | **Gate 3** (end W11) |
| 4. Simulation | 12-13 | Full-loop mocks, weak-area repair, taper | Interview-ready |

---

## 4. Operating rules

- **DSA Hybrid Protocol (per pattern):**
  1. **Prerequisite:** build the underlying structure from scratch if listed.
  2. **Pattern card:** read triggers, invariant, template, pitfalls in `dsa-pattern-handbook.md`.
  3. **Ladder:** Worked example (study, then re-code blank) -> Guided -> Independent Medium -> Disguised/Variation.
  4. **Attempt rule:** 25 min solo -> small hint -> 10 min -> solution -> close tab & re-code from scratch.
  5. **Spaced retrieval:** write template from memory next day (10m drill); re-solve missed problems at +1, +3, +7, +21 days.
  6. **Always think aloud:** state pattern, invariant, complexity, edge cases, dry run.
- **Design loop:** timer on; write a 1-page doc per design (requirements, estimates, API, data model, diagram, trade-offs, failure modes, evolution).
- **Missed day rule:** never double up. Drop in order: extra reading -> second DSA problem -> AI project polish. Keep the core focus task.
- **Tuning knobs at gates:**
  - *DSA gate missed:* shift 1.5 h/week from AI project to DSA until next gate.
  - *HLD mocks low:* turn Thu AI build into HLD for 2 weeks.
  - *Behind on hours (< 80%):* trim LLD to top 5 classics; keep AI projects at MVP scope.

---

## Day 0: Setup and baseline (2-3 h, before Week 1)

- [ ] Fill in start date, target interview window, and 3-5 target companies.
- [ ] Create GitHub repo `ai-portfolio` and private `prep-notes` folder (design 1-pagers + mistake log).
- [ ] Set up LeetCode, LLM provider API key, Python 3.11+ environment, and open `dsa-pattern-handbook.md`.
- [ ] **Baseline diagnostic (record scores to compare at Gates 1-3):**
  - [ ] 1 Easy + 1 Medium DSA problem, timed (45 min total). Note time and hints needed.
  - [ ] Design "URL shortener" on paper in 30 min. Note gaps.
  - [ ] Design a parking lot class model in 20 min. Note gaps.
  - [ ] Write 5-min explanations: what is RAG, and what is a token?
- [ ] Initialize the mistake log and spaced-repetition schedule (+1/+3/+7/+21 days).

---

# PHASE 1: FOUNDATIONS (Weeks 1-4)

## Week 1: Meta-skills, Recursion, Family 1 (Hashing) | HLD basics | LLM API

**DSA focus:** Constraints->Complexity, Python stdlib, Recursion & Call Stack, Family 1: Hashing (~8 problems)  
**Deliverables:** CLI streaming chat with token/cost log · URL shortener 1-pager · project inventory

**Mon**
- [ ] DSA 75m: Meta-skills (constraints->complexity table, BUD framework, Python list/dict/set/deque/heapq/Counter complexities). Worked: Two Sum -> Independent: Contains Duplicate, Valid Anagram
- [ ] HLD 60m: Interview framework + latency numbers + back-of-envelope math. 3 estimation drills (Twitter, YouTube, WhatsApp)
- [ ] Close-out 15m: log mistakes, write 3 takeaways, schedule +1/+3/+7/+21 re-solves

**Tue**
- [ ] DSA 75m: 10m recall + Family 1 (Canonical Key & Frequency): Group Anagrams (worked -> re-code), Top K Frequent Elements
- [ ] AI 60m: Python-for-AI refresher (typing, dataclasses, pydantic, asyncio, httpx) 25m + Karpathy "Intro to LLMs" 35m
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 1 (Prefix Sum + Hash Map): Subarray Sum Equals K (worked -> re-code), Longest Consecutive Sequence
- [ ] LLD 60m: OOP in Python (ABC/Protocol, dataclasses), composition vs inheritance, SOLID. Refactor a messy 100-line script
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + **Recursion Foundation:** draw call-stack frames, base case, recurrence. Implement factorial, power `Pow(x, n)`, reverse string recursively, and Product of Array Except Self
- [ ] AI build 60m: LLM API call: chat, system prompt, streaming, structured output (pydantic), retries, token counting. Start CLI chat
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Family 1 Disguised/Variation: Valid Sudoku, Encode and Decode Strings (or Isomorphic Strings)
- [ ] HLD 60m: DNS, TCP/HTTP, L4 vs L7 load balancers, reverse proxy, CDN + 25m first-draft URL shortener
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #1** (3 unseen Easy/Medium hashing/array problems, 25m each, name pattern first) + 45m post-mortem & mistake log
- [ ] HLD 120m: URL shortener deep dive (base62/Snowflake IDs, DB, cache, redirect latency, analytics). Write 1-pager
- [ ] AI project 120m: Finish CLI chat (streaming, memory, token/cost log, unit tests with mocked API)

**Sun (5h)**
- [ ] DSA 45m: **Build from scratch:** Simple HashMap with chaining in Python + re-solve 1 missed problem
- [ ] AI project 90m: Add structured extraction (messy text -> pydantic model); test on 10 samples
- [ ] Catch-up / Math buffer 90m: finish any unfinished items
- [ ] LLD 30m: Finish refactor + draw class diagram
- [ ] Behavioral 30m: Inventory 10-12 biggest projects (problem, scale, role, decisions, metric)
- [ ] Weekly review 15m

---

## Week 2: Family 2 (Scanning: Two Pointers & Sliding Window) + Family 3 (Stack) | Storage | Embeddings

**DSA focus:** Two Pointers, Sliding Window (fixed/variable/at-most-K), Stack & Monotonic Stack (~10 problems)  
**Deliverables:** Semantic search CLI (500+ docs) · Distributed KV store 1-pager · 2 behavioral stories

**Mon**
- [ ] DSA 75m: 10m recall + Family 2 (Opposite-end Two Pointers): Valid Palindrome, Two Sum II, 3Sum (worked -> re-code)
- [ ] HLD 60m: SQL vs NoSQL, ACID, isolation levels, B-tree vs LSM indexing
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 2 (Two Pointers variation): Container With Most Water, Trapping Rain Water (study invariant carefully)
- [ ] AI 60m: Prompt engineering (roles, few-shot, CoT, structured outputs, injection basics). Test 3 prompt variants on 15 cases
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 2 (Sliding Window — fixed & variable): Best Time to Buy and Sell Stock, Longest Substring Without Repeating Characters
- [ ] LLD 60m: Factory, Builder, Adapter, Decorator, Facade (and Singleton pitfalls). Design notification system
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + Family 2 (Sliding Window — frequency & disguised): Longest Repeating Character Replacement, Permutation in String
- [ ] AI build 60m: Embeddings, cosine similarity, flat vs ANN (HNSW/IVF). Embed 500+ docs into FAISS or pgvector
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Family 3 (Stack & Monotonic Stack): Valid Parentheses, Min Stack, Daily Temperatures (worked -> re-code)
- [ ] HLD 60m: Replication (leader-follower/multi-leader/leaderless), sharding, consistent hashing, CAP/PACELC
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #2** (3 mixed problems across Families 1-3, no tags: e.g., Fruit Into Baskets, Evaluate RPN, Car Fleet / Largest Rectangle stretch) + post-mortem
- [ ] HLD 120m: Distributed key-value store (Dynamo-style: partitioning, quorum, hinted handoff, anti-entropy). 1-pager
- [ ] AI project 120m: Semantic search CLI + 10 queries with expected docs, measure hit@k

**Sun (5h)**
- [ ] DSA 45m: Spaced retrieval (+3/+7 re-solves) + write Sliding Window & Monotonic Stack templates from memory
- [ ] AI project 90m: Metadata filtering + `/search` FastAPI endpoint
- [ ] Math for ML 90m: Vectors, dot product/cosine, matrices, softmax, probability, gradient intuition (3Blue1Brown selected)
- [ ] LLD 30m: Implement notification system (Strategy/Factory/Decorator) with tests
- [ ] Behavioral 30m: STAR/SBI format; write 2 technical-leadership stories
- [ ] Weekly review 15m

---

## Week 3: Family 4 (Binary Search — 3 days!) + Family 5 (Linked List) | Caching & Queues | RAG v1

**DSA focus:** Standard/Rotated Binary Search, **Binary Search on Answer**, Linked List patterns (~10 problems)  
**Deliverables:** RAG v1 with 30-question eval set · Rate limiter 1-pager · Parking lot in Python

**Mon**
- [ ] DSA 75m: 10m recall + Family 4 (Binary Search invariants: lo <= hi vs lo < hi): Binary Search, Search a 2D Matrix, Find First and Last Position
- [ ] HLD 60m: Caching (cache-aside/write-through/write-back, LRU/LFU, invalidation, stampede, hot keys, CDN)
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 4 (Rotated arrays): Find Minimum in Rotated Sorted Array, Search in Rotated Sorted Array
- [ ] AI 60m: RAG pipeline (ingest -> chunk -> embed -> retrieve -> augment -> generate), chunking strategies, citations; skim RAG paper
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 4 (**Binary Search on the Answer**): Koko Eating Bananas (worked -> re-code), Capacity To Ship Packages Within D Days
- [ ] LLD 60m: Strategy, Observer, State, Command, Chain of Responsibility. Exercise: vending machine (State)
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + Family 5 (Linked List — dummy node & reversal): Reverse Linked List (iter + rec), Merge Two Sorted Lists, Remove Nth Node From End
- [ ] AI build 60m: Build RAG v1 over a doc corpus: ingest, chunk, embed, retrieve, answer with citations
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Family 5 (Fast-slow & complex pointers): Linked List Cycle II, Reorder List, Copy List with Random Pointer
- [ ] HLD 60m: Messaging (queues vs logs, partitions, consumer groups, delivery semantics, idempotency, DLQ, outbox)
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #3** (3 mixed problems across Families 1-5, no tags) + post-mortem
- [ ] HLD 120m: Rate limiter (token/leaky bucket, sliding window, Redis) + notification service. 1-pagers
- [ ] AI project 120m: Build 30-pair eval set (question, expected answer, source doc). Measure recall@k & grade answers

**Sun (5h)**
- [ ] DSA 45m: **Build from scratch:** Doubly Linked List in Python + spaced retrieval re-solves
- [ ] AI project 90m: Improve grounding ("I don't know", citation format) and re-run eval
- [ ] Catch-up buffer 90m
- [ ] LLD 30m: Parking lot in Python (Strategy + Factory) with tests
- [ ] Behavioral 30m: 2 conflict/disagreement stories
- [ ] Weekly review 15m

---

## Week 4: Family 6 (Trees & Tries) | Distributed Fundamentals | Advanced RAG (Gate 1)

**DSA focus:** Tree DFS (top-down vs bottom-up), BFS levels, BST, LCA, Construction, Trie (~10 problems)  
**Deliverables:** RAG v2 with ablation table · News feed 1-pager · First DSA mock

**Mon**
- [ ] DSA 75m: 10m recall + Family 6 (DFS top-down vs bottom-up): Maximum Depth, Invert Binary Tree, Diameter of Binary Tree (worked -> re-code)
- [ ] HLD 60m: Consistency models (strong, eventual, causal), Raft overview, leader election, quorum, split-brain
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 6 (BFS levels & tree views): Binary Tree Level Order Traversal, Binary Tree Right Side View, Balanced Binary Tree
- [ ] AI 60m: Advanced RAG: hybrid search (BM25 + vector RRF), cross-encoder reranking, query rewriting/HyDE, parent-child chunks
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 6 (BST & LCA): Validate BST, Kth Smallest Element in a BST, Lowest Common Ancestor of a Binary Tree
- [ ] LLD 60m: LRU cache class design with pluggable eviction; elevator system (State + scheduling strategy)
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + Family 6 (Construction & Serialization): Construct Binary Tree from Preorder and Inorder, Serialize and Deserialize Binary Tree
- [ ] AI build 60m: Add hybrid search + reranker to RAG as switchable flags for ablation
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Family 6 (**Tries** — build from scratch): Implement Trie, Design Add and Search Words Data Structure
- [ ] HLD 60m: Reliability patterns: timeouts, retries + backoff/jitter, circuit breaker, bulkhead, idempotency keys, Snowflake IDs
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #4** (3 mixed problems across Families 1-6, no tags) + post-mortem
- [ ] HLD 120m: News feed (fan-out on write vs read, celebrity problem, ranking, caching). 1-pager
- [ ] AI project 120m: Ablation table (naive vs hybrid vs rerank: recall@k, accuracy, latency, cost) + README diagram

**Sun (5h)**
- [ ] DSA 45m: Spaced retrieval (+7/+21 re-solves) + write Binary Search & Tree DFS/BFS templates from memory
- [ ] AI project 90m: Polish RAG v2, publish to GitHub
- [ ] **Mock 90m: DSA mock #1** (2 unseen Mediums in 45m, think aloud, record) + rubric self-score
- [ ] LLD 30m: Code elevator system
- [ ] Behavioral 30m: Failure / mistake story
- [ ] Weekly review 15m + **Gate 1 check**

### Gate 1 (end of Week 4)
- [ ] ~38-40 curated DSA problems mastered (Families 1-6); templates written from memory in < 5m; unseen Mediums in <= 35m at >= 60%
- [ ] Can deliver URL shortener or rate limiter HLD in 35-40m
- [ ] 3+ design patterns coded with trade-offs explained
- [ ] RAG v2 published with ablation table; 4 behavioral stories drafted
- [ ] Compare vs Day 0 baseline; apply tuning knobs if needed

---

# PHASE 2: CORE BUILD (Weeks 5-8)

## Week 5: Family 7 (Heaps) + Family 8 (Intervals/Sorting) + Family 14 Pt 1 | Classic HLD 1 | Agent v1

**DSA focus:** Min/Max Heap, Two Heaps, K-Way Merge, Intervals & Sweep Line, LRU Cache (~10 problems)  
**Deliverables:** Agent v1 (tool-calling loop, no framework) + MCP server · Web crawler 1-pager · HLD mock #1

**Mon**
- [ ] DSA 75m: 10m recall + Family 7 (Top-K & Scheduling): Kth Largest Element in an Array (heap + quickselect), K Closest Points to Origin, Task Scheduler
- [ ] HLD 60m: Chat system (WhatsApp): WebSockets, presence, ordering, delivery receipts, storage, group fan-out
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 7 (Two Heaps & K-Way Merge): Find Median from Data Stream (worked -> re-code), Merge k Sorted Lists
- [ ] AI 60m: Tool use / function calling: schema design, tool descriptions, parallel calls, error handling, ReAct loop
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 8 (Intervals — merge & greedy): Merge Intervals, Insert Interval, Non-overlapping Intervals
- [ ] LLD 60m: Library management + BookMyShow (seat locking, concurrency, state transitions)
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + Family 8 (Sweep Line): Meeting Rooms II (or Car Pooling), Minimum Number of Arrows to Burst Balloons
- [ ] AI build 60m: Agent v1: 3 tools, loop with max steps, tool-error recovery, step-by-step logging (from scratch)
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Family 14 Pt 1 (Design DS): LRU Cache (DLL + HashMap), Time Based Key-Value Store
- [ ] HLD 60m: Typeahead/autocomplete (trie, top-k, caching, offline pipeline)
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #5** (3 mixed problems across Families 1-8, no tags) + post-mortem
- [ ] HLD 120m: Web crawler + inverted-index search (URL frontier, politeness, Bloom filter dedupe, ranking). 1-pager
- [ ] AI project 120m: MCP spec basics; build an MCP server exposing agent tools; connect to a client

**Sun (5h)**
- [ ] DSA 45m: **Build from scratch:** Min-Heap (`push`, `pop`, `heapify`) in Python + 1 spaced re-solve
- [ ] AI project 90m: Agent v1 README + 10-task pass/fail test set
- [ ] **Mock 90m: HLD mock #1** (chat system or rate limiter, 45m, no notes) + self-score
- [ ] LLD 30m: Splitwise (split strategies, balance simplification)
- [ ] Behavioral 30m: Mentoring / growing others story
- [ ] Weekly review 15m

---

## Week 6: Family 10 (Backtracking) + Family 9 Pt 1 (Graphs: Grid & BFS/DFS) | Classic HLD 2 | Agent v2

**DSA focus:** Backtracking decision trees + pruning, Graph representation, Grid DFS/BFS, Multi-source BFS (~10 problems)  
**Deliverables:** Agent v2 (workflows + memory + human approval) · Proximity/ride-hailing 1-pager · LLD mock #1

**Mon**
- [ ] DSA 75m: 10m recall + Family 10 (Subsets & Combinations): Subsets, Subsets II (dedupe invariant), Combination Sum
- [ ] HLD 60m: Media streaming (YouTube/Netflix): upload pipeline, transcoding, CDN, adaptive bitrate, metadata
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 10 (Permutations & Constraint Search): Permutations, Letter Combinations of a Phone Number, Word Search
- [ ] AI 60m: Agent patterns (Anthropic "Building effective agents"): chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer; when NOT to use an agent
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 9 Pt 1 (Graph basics & Grid DFS): Number of Islands, Max Area of Island, Clone Graph
- [ ] LLD 60m: Python concurrency (threads vs asyncio vs multiprocessing, GIL, locks, queues). Build thread-safe LRU
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + Family 9 Pt 1 (Multi-source BFS): Rotting Oranges (worked -> re-code), 01 Matrix
- [ ] AI build 60m: Agent v2: refactor v1 into workflow (routing + orchestrator-worker), conversation state, human approval for risky tool
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Family 9 Pt 1 (Boundary & Shortest-path BFS): Pacific Atlantic Water Flow, Word Ladder
- [ ] HLD 60m: File storage & sync (Dropbox): chunking, dedupe, delta sync, metadata service, conflict resolution
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #6** (3 mixed problems across Families 1-10, no tags) + post-mortem
- [ ] HLD 120m: Proximity service / ride hailing (geohash vs quadtree vs S2, matching, location throughput). 1-pager
- [ ] AI project 120m: Long-term memory (vector/KV store) + long-context summarization

**Sun (5h)**
- [ ] DSA 45m: Spaced retrieval (+3/+7/+21) + write Backtracking & BFS/DFS templates from memory
- [ ] AI project 90m: Expand agent test set to 25 tasks; categorize failure modes
- [ ] **Mock 90m: LLD mock #1** (parking lot or Splitwise cold, 45m in Python) + self-score
- [ ] LLD 30m: Thread-safe delayed job scheduler
- [ ] Behavioral 30m: Ambiguity / driving strategy story
- [ ] Weekly review 15m

---

## Week 7: Family 9 Pt 2 (Graphs: Topo Sort, Union-Find, Shortest Path, MST) | Classic HLD 3 | Evals

**DSA focus:** Topological Sort (Kahn's & DFS), Union-Find, Bipartite, Dijkstra, MST (~10 problems)  
**Deliverables:** Eval harness in CI · Tracing dashboard · Payment/booking 1-pager · DSA mock #2

**Mon**
- [ ] DSA 75m: 10m recall + Family 9 Pt 2 (Topological Sort): Course Schedule, Course Schedule II (Kahn's BFS + 3-color DFS)
- [ ] HLD 60m: Payments / ticket booking: sagas vs 2PC, idempotency, double-spend, pessimistic vs optimistic locking, reconciliation
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 9 Pt 2 (Union-Find): Number of Connected Components, Redundant Connection, Accounts Merge
- [ ] AI 60m: Evals deep dive: golden sets, rubric LLM-as-judge & biases, pairwise comparison, regression gating, trajectory vs outcome evals
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 9 Pt 2 (Bipartite & Graph properties): Is Graph Bipartite, Graph Valid Tree
- [ ] LLD 60m: Hexagonal/clean architecture, DDD basics, REST API design (pagination, idempotency, versioning, errors)
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + Family 9 Pt 2 (**Dijkstra**): Network Delay Time (worked -> re-code), Cheapest Flights Within K Stops (or Path With Minimum Effort)
- [ ] AI build 60m: Eval harness for agent v2: dataset runner, programmatic + LLM-judge graders, cost/latency report, CI gate
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Family 9 Pt 2 (MST & Weighted Grid): Min Cost to Connect All Points (Prim/Kruskal), Swim in Rising Water
- [ ] HLD 60m: Distributed job scheduler / workflow engine (Temporal-style): durable execution, retries, leader/worker, time wheel
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #7** (3 mixed problems incl. 2 graphs, no tags) + post-mortem
- [ ] HLD 120m: Observability pipeline (agents -> Kafka -> TSDB, alerting, cardinality, sampling) + SLI/SLO/error budgets. 1-pager
- [ ] AI project 120m: Add tracing (spans per LLM & tool call) + latency/tokens/cost/error dashboard

**Sun (5h)**
- [ ] DSA 45m: **Build from scratch:** Union-Find (path compression + union by rank) + Dijkstra template from memory
- [ ] AI project 90m: Failure analysis: fix top 3 eval failures, measure delta
- [ ] **Mock 90m: DSA mock #2** (2 unseen Mediums in 45m, 1 graph/heap, think aloud) + self-score
- [ ] LLD 30m: Payment service skeleton in FastAPI with domain model & tests
- [ ] Behavioral 30m: Cross-team project / prioritization story
- [ ] Weekly review 15m

---

## Week 8: Family 11 Pt 1 (Dynamic Programming Foundations & Knapsack) | Staff Platform HLD | Guardrails (Gate 2)

**DSA focus:** DP 4-step ladder (Recursion -> Memo -> Tabulation -> Space Opt), 1-D DP, 0/1 & Unbounded Knapsack (~9 problems)  
**Deliverables:** Project 2 shipped (agent + evals + guardrails + tracing) · 1 ADR · Staff resume · HLD mock #2

**Mon**
- [ ] DSA 75m: 10m recall + **DP Mental Model** (state definition, recurrence, base case, order): Climbing Stairs, Min Cost Climbing Stairs, House Robber (all 4 stages!)
- [ ] HLD 60m: Platform & multi-tenancy: tenant isolation (pool/silo/bridge), noisy neighbor, quotas, API gateway, OAuth2/OIDC, RBAC/ABAC
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 11 (1-D DP variations): House Robber II, Decode Ways
- [ ] AI 60m: LLM safety: direct/indirect prompt injection, tool least-privilege, sandboxing, PII redaction, output validation, OWASP LLM Top 10
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 11 (Unbounded Knapsack): Coin Change (worked -> re-code), Coin Change II (combination vs permutation order!)
- [ ] LLD 60m: State-machine designs: food delivery order lifecycle, stock exchange order book; DI & mocking
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + Family 11 (0/1 Knapsack): Partition Equal Subset Sum (worked -> re-code), Target Sum
- [ ] AI build 60m: Harden agent: input/output guards, tool allow-lists, token/step/time budgets, retries/fallback, caching, chaos tests
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Family 11 (1-D Subarray DP): Maximum Product Subarray, Maximum Subarray (Kadane)
- [ ] HLD 60m: Architecture decisions: monolith vs microservices, strangler-fig, build vs buy, canary/feature flags, cost planning. **Write 1 ADR**
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #8** (3 mixed problems across Families 1-11, no tags) + post-mortem
- [ ] HLD 120m: Multi-region design (active-active vs active-passive, replication, failover, RTO/RPO, GLB). 1-pager
- [ ] AI project 120m: Finish Project 2 (README, architecture diagram, eval results, lessons learned)

**Sun (5h)**
- [ ] DSA 45m: Spaced retrieval (+7/+21) + re-derive 0/1 vs Unbounded Knapsack from scratch
- [ ] AI project 90m: Record 5-min demo; clean repo
- [ ] **Mock 90m: HLD mock #2** (new problem, 45m) + self-score
- [ ] LLD 30m: Code stock order book
- [ ] Career 30m: Rewrite resume for Staff scope (impact, scope, metrics, leadership)
- [ ] Weekly review 15m + **Gate 2 check**

### Gate 2 (end of Week 8)
- [ ] ~78-80 curated DSA problems mastered; unseen Mediums <= 30m at >= 65%; Graphs & 1-D/Knapsack DP solid
- [ ] 6+ classic HLD 1-pagers deliverable in 40m
- [ ] 5+ LLD problems coded in Python
- [ ] Project 2 published; 8 behavioral stories drafted; resume updated
- [ ] Compare vs Gate 1; apply tuning knobs if needed

---

# PHASE 3: ADVANCED + AI SYSTEM DESIGN (Weeks 9-11)

## Week 9: Family 11 Pt 2 (2-D, String, LIS & State-Machine DP) | RAG Platform & Serving | Capstone Design

**DSA focus:** LIS, Grid DP, String DP (LCS, Edit Distance, Palindromes), State-Machine DP (~9 problems)  
**Deliverables:** Capstone design doc v1 + 3 ADRs · Local-model benchmark · LLM gateway 1-pager · AI design mock #1

**Mon**
- [ ] DSA 75m: 10m recall + Family 11 (LIS): Longest Increasing Subsequence (O(n^2) DP + O(n log n) patience-sorting binary search), Number of LIS (or Russian Doll Envelopes concept)
- [ ] HLD (AI) 60m: RAG platform at scale: ingestion, embedding batching/versioning, vector DB sharding/HNSW vs IVF-PQ, freshness, ACL-aware retrieval, caching, eval loop
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 11 (2-D Grid DP): Unique Paths, Minimum Path Sum (or Longest Increasing Path in a Matrix)
- [ ] AI 60m: Inference & serving: prefill vs decode, TTFT/TPOT, KV cache, continuous batching, PagedAttention (vLLM), quantization, GPU memory sizing
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 11 (String DP): Longest Common Subsequence (worked -> re-code), Edit Distance
- [ ] LLD 60m: LLM client abstraction (provider interface, retries, timeouts, streaming, rate limits, cost tracking) + prompt registry
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + Family 11 (Palindrome DP): Longest Palindromic Substring, Palindromic Substrings
- [ ] AI build 60m: Run a small open model locally (Ollama/llama.cpp/vLLM); benchmark TTFT & tokens/s across concurrency/quantizations
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Family 11 (State-Machine DP): Best Time to Buy and Sell Stock with Cooldown, Best Time to Buy and Sell Stock with Transaction Fee
- [ ] HLD (AI) 60m: 40m timed drill "Enterprise Q&A over company docs" + 20m review. Start capstone design doc outline
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #9** (3 mixed problems incl. DP vs Greedy vs Graph recognition) + post-mortem
- [ ] HLD (AI) 120m: LLM gateway (unified API, auth, per-tenant token quotas, routing/fallback, semantic cache, PII redaction, cost attribution). 1-pager
- [ ] AI project 120m: Capstone design doc v1 (requirements, NFRs, architecture, data model, API, eval plan, cost model) + 3 ADRs

**Sun (5h)**
- [ ] DSA 45m: Spaced retrieval + DP state-transition cheat sheet from memory
- [ ] AI project 90m: Capstone repo skeleton + CI + docker-compose (API, DB/vector store, worker)
- [ ] **Mock 90m: AI design mock #1** (RAG platform, 45m) + self-score
- [ ] LLD 30m: Agent tool registry (schema validation, permissions)
- [ ] Career 30m: Research 3-5 target companies' loops & rubrics; map stories; start referral outreach list
- [ ] Weekly review 15m

---

## Week 10: Family 11 Pt 3 (Partition DP) + Family 12 (Greedy) + Family 13 (Bits) | Agent & Eval Platforms | Capstone Build

**DSA focus:** Word Break/Partition DP, Greedy (exchange argument, jumps, gas station), Bit Manipulation (~10 problems)  
**Deliverables:** Capstone ingestion + query path + tool layer · 50+ eval set in CI · Copilot 1-pager · DSA mock #3

**Mon**
- [ ] DSA 75m: 10m recall + Family 11 Pt 3 (Partition/Word DP): Word Break, Interleaving String (or Burst Balloons concept)
- [ ] HLD (AI) 60m: Agent platform: orchestration, durable execution (Temporal-like), memory store, tool sandbox, multi-tenant isolation, approvals, cost controls
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 12 (Greedy — reachability & exchange): Jump Game, Jump Game II, Gas Station
- [ ] AI 60m: Capstone ingestion pipeline (async worker + queue), chunking, embeddings, vector store with tenant/ACL metadata
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: 10m recall + Family 12 (Greedy — grouping & partitioning): Hand of Straights, Partition Labels
- [ ] LLD 60m: Agent orchestrator LLD (planner/executor, state machine, memory) + eval framework LLD (datasets, graders, runners)
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: 10m recall + Family 13 (Bit Manipulation): Single Number, Number of 1 Bits, Counting Bits, Missing Number, Reverse Bits
- [ ] AI build 60m: Capstone query path: auth -> hybrid retrieval + rerank -> streaming SSE -> citations (async FastAPI)
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: 10m recall + Hard-but-famous Pattern Capstone: Sliding Window Maximum (monotonic deque), Minimum Window Substring
- [ ] HLD (AI) 60m: Eval platform & LLMOps: offline/online evals, A/B tests, shadow traffic, feedback loops, prompt/model versioning, canary
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #10** (two timed double-Medium sets: 45m each, no tags) + 30m post-mortem
- [ ] HLD (AI) 120m: Coding assistant (Copilot-style): latency budget, context assembly, caching, privacy, telemetry. 1-pager
- [ ] AI project 120m: Capstone tool layer (2+ tools) + guardrails + budgets + tracing

**Sun (5h)**
- [ ] DSA 45m: Spaced retrieval from mistake log (weakest DP/Graph problems)
- [ ] AI project 90m: Capstone eval set (50+ cases) and CI regression gate
- [ ] **Mock 90m: DSA mock #3** (2 unseen Mediums in 45m, think aloud) + self-score
- [ ] LLD 30m: Workflow engine (DAG executor) in Python
- [ ] Career 30m: AI-specific stories; send referrals; submit 2-3 warm-up applications to lower-priority companies
- [ ] Weekly review 15m

---

## Week 11: Family 14 Pt 2 (Design DS) + Weak-Family Repair | Conversational AI | Capstone Ship (Gate 3)

**DSA focus:** Design-a-Data-Structure classics + targeted mistake-log repair (~8-10 problems; cumulative ~115 unique, ~280+ total solves)  
**Deliverables:** Capstone deployed + load test + cost model + demo · AI/HLD mock #2 · Negotiation notes

**Mon**
- [ ] DSA 75m: 10m recall + Family 14 Pt 2: Insert Delete GetRandom O(1), Design Twitter, Snapshot Array
- [ ] HLD (AI) 60m: Conversational assistant at scale: sessions, context summarization, SSE/WS streaming, memory, rate limits, abuse
- [ ] Close-out 15m

**Tue**
- [ ] DSA 75m: 10m recall + Family 14 Pt 2: LFU Cache (or Design Underground System), Design Browser History, Number of Recent Calls
- [ ] AI 60m: Fine-tune vs RAG vs prompting decision framework; LoRA/PEFT, distillation, data flywheel, small-model routing; summarize 2 blogs/papers
- [ ] Close-out 15m

**Wed**
- [ ] DSA 75m: Mistake-log repair day #1: re-solve 3 problems from your weakest pattern family (timed, blank editor)
- [ ] LLD 60m: Guardrail pipeline (Chain of Responsibility), token-budget rate limiter, plugin architecture. Implement 2
- [ ] Close-out 15m

**Thu**
- [ ] DSA 75m: Mistake-log repair day #2: re-solve 3 problems from your second-weakest pattern family
- [ ] AI build 60m: Capstone load test (Locust/k6); find bottleneck; optimize (caching/batching/concurrency); cost per 1k requests
- [ ] Close-out 15m

**Fri**
- [ ] DSA 75m: Matrix/Math sweep: Rotate Image, Spiral Matrix, Set Matrix Zeroes
- [ ] HLD (AI) 60m: Content moderation/guardrail pipeline, LLM recommendation re-ranking, privacy/compliance (data residency, PII)
- [ ] Close-out 15m

**Sat (6h)**
- [ ] DSA 120m: **Blind set #11** (two timed double-Medium sets: 45m each) + 30m post-mortem
- [ ] HLD (AI) 120m: **60m Staff-style ambiguous mock** ("Design an AI customer-support platform for 10k enterprise tenants") + 60m recording review
- [ ] AI project 120m: Deploy capstone + failure injection (kill worker, provider outage -> fallback) + final design doc

**Sun (5h)**
- [ ] DSA 45m: Final template speed-run (write 5 core templates from memory in 25m) + review mistake log
- [ ] AI project 90m: 3-minute demo video; add capstone to portfolio index
- [ ] **Mock 90m: AI/HLD mock #2** (new problem, 45m) + self-score
- [ ] LLD 30m: Finish guardrail pipeline / plugin architecture
- [ ] Career 30m: Leveling & negotiation research; list 8 Staff-level questions for interviewers
- [ ] Weekly review 15m + **Gate 3 check**

### Gate 3 (end of Week 11)
- [ ] ~115 unique DSA problems mastered across all 14 families; two blind double-Medium sets passed
- [ ] 10+ HLD designs incl. 4+ AI system designs, deliverable in 40-45m
- [ ] 8+ LLD problems coded in Python
- [ ] Capstone shipped (deployed, CI evals, tracing, load-test report, cost model, design doc, demo)
- [ ] 10 behavioral stories mapped; resume final; warm-up interviews scheduled

---

# PHASE 4: SIMULATION (Weeks 12-13)

## Week 12: Full-loop mocks and weak-area repair

Weekday format: DSA 45m (1 timed mistake-log redo + 1 unseen Medium) + 90m focus mock/repair + 15m close-out.

**Mon**
- [ ] DSA 45m
- [ ] HLD mock 45m (new problem) + feedback 30m + redo weakest section 15m
- [ ] Close-out 15m

**Tue**
- [ ] DSA 45m
- [ ] AI system design mock 45m + feedback 30m + redo weakest section 15m
- [ ] Close-out 15m

**Wed**
- [ ] DSA 45m
- [ ] LLD mock 45m (Python, working code) + feedback 30m + refactor 15m
- [ ] Close-out 15m

**Thu**
- [ ] DSA 45m
- [ ] Behavioral mock 45m with hard Staff follow-ups + refine stories 45m
- [ ] Close-out 15m

**Fri**
- [ ] DSA 45m
- [ ] Weak-area day 90m: targeted study + extra drill on lowest-scoring rubric area
- [ ] Close-out 15m

**Sat (6h)**
- [ ] **Full-loop simulation (~5h with breaks):** DSA 45m -> HLD 60m -> LLD 45m -> AI design 45m -> Behavioral 30m (record it)
- [ ] Self-score every round with rubrics (45m)

**Sun (5h)**
- [ ] Review Saturday loop; list top 5 gaps and fix each (3h)
- [ ] One-page cheat sheets: complexity, pattern recognition, HLD checklist, AI design checklist (1h)
- [ ] Debrief live interviews; update story bank (45m)
- [ ] Weekly review 15m

---

## Week 13: Taper and readiness

No new topics. Weekday: 30-40m DSA warm-up + 60-90m review/drills (~2h total).

**Mon**
- [ ] DSA warm-up: 1 timed Medium + review 3 old mistakes
- [ ] HLD: re-deliver 2 best designs out loud (40m each)
- [ ] Close-out 15m

**Tue**
- [ ] DSA warm-up: 1 timed Medium
- [ ] AI: re-deliver RAG platform + agent platform designs; review eval & safety checklists
- [ ] Close-out 15m

**Wed**
- [ ] DSA warm-up: 1 timed Medium
- [ ] LLD: code 1 classic from scratch in 40m; review pattern cheat sheet
- [ ] Close-out 15m

**Thu**
- [ ] DSA warm-up: 1 timed Medium
- [ ] Behavioral: rehearse top 6 stories aloud (3m each); polish intro & "why Staff / why this company"
- [ ] Close-out 15m

**Fri**
- [ ] DSA: light skim of mistake log & pattern cards only
- [ ] Final mock: weakest round type (45m) + fix
- [ ] Close-out 15m

**Sat**
- [ ] Final dress rehearsal (3 rounds, 3h)
- [ ] Logistics check: camera, mic, editor, whiteboard tool, recruiter schedules (45m)

**Sun**
- [ ] Rest; light skim of cheat sheets only (<= 1h)
- [ ] Weekly review 15m & switch to post-plan cadence (1 DSA/day, 1 design/week, 1 story rehearsal/week, 24h debrief after every interview)
