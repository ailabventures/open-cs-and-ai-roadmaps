# Open CS, AI Systems & Infrastructure Roadmaps (2026 Edition)

A practitioner-curated index mapping **real engineering job descriptions** and **classic university CS curricula** to free, browser-native interactive simulations on [iLearn by AI Lab Ventures](https://ilearn.ailabventures.com/). Every course starts with open Level 1 readings and labs you can run directly in your browser with zero setup.

> **Browse the full catalog:** [All 70 Courses & 1,050+ Chapters](https://ilearn.ailabventures.com/learn/) · [Plans & Academic Teams](https://ilearn.ailabventures.com/pricing/)

---

## 1. AI & Machine Learning Engineer

**Typical Job Description:** Design, train, adapt, evaluate, and serve large language and multimodal models in production. Responsible for latency/cost ceilings, RAG pipelines, agent reliability, and automated evaluation gates.

| Core Competency | Recommended Interactive Course | Key Topics & Entry Lab |
| :--- | :--- | :--- |
| LLM Internals | [Inside Language Models](https://ilearn.ailabventures.com/learn/language-models/) | Tokens, attention, sampling, KV cache, CPU SLM build |
| Model Adaptation | [LoRA, QLoRA & Distillation](https://ilearn.ailabventures.com/learn/lora-distillation/) | Rank selection, memory math, dataset curation, forgetting |
| Budget Post-Training | [Budget Chat Model](https://ilearn.ailabventures.com/learn/budget-chat-model/) | Compute-optimal scaling, SFT, DPO/GRPO on a budget |
| Production Serving | [Serving Models at Scale](https://ilearn.ailabventures.com/learn/model-serving/) | vLLM, prefix caching, MoE parallelism, prefill/decode split |
| RL Post-Training | [RL Pipelines at Scale](https://ilearn.ailabventures.com/learn/rl-pipelines/) | GRPO groups, reward hacking, weight sync, eval gates |
| Retrieval & RAG | [Production RAG](https://ilearn.ailabventures.com/learn/production-rag/) | Chunking, hybrid search, reranking, freshness, caching |
| Evaluation & Guardrails | [LLM Evaluation & Gatekeeping](https://ilearn.ailabventures.com/learn/llm-evaluation/) | Pass rates, judges, prompt injection, red-teaming |
| Tool-Use Agents | [Tool-Use & Agentic Workflows](https://ilearn.ailabventures.com/learn/tool-use-agents/) | Function calling, sandboxes, compaction, fan-out |
| Durable Agents | [Durable Agents](https://ilearn.ailabventures.com/learn/durable-agents/) | Idempotency keys, outbox pattern, sagas, leases & fencing |
| Research Agents | [Autonomous Research Agents](https://ilearn.ailabventures.com/learn/autonomous-research-agents/) | Fixed-budget loops, Goodhart pressure, rollback ledgers |
| Vision & Multimodal | [Vision Transformers](https://ilearn.ailabventures.com/learn/vision-transformer/) | Patches, multi-head attention, contrastive alignment |
| Multimodal Forensics | [Multimodal Content Forensics](https://ilearn.ailabventures.com/learn/multimodal-forensics/) | Spectrograms, frame sampling, fusion, chain of custody |
| Neural Architectures | [Neural Network Architectures](https://ilearn.ailabventures.com/learn/nn-architectures/) | Convolutions, receptive fields, GAN / WGAN training |
| Closed-Loop Discovery | [The Discovery Regime](https://ilearn.ailabventures.com/learn/discovery-regime/) | Scaling laws, Bayesian loops, agent swarms |

---

## 2. Distributed Systems, Backend & Infrastructure Engineer

**Typical Job Description:** Architect low-latency, fault-tolerant backend services, storage engines, caching layers, and global control planes. Lead capacity planning, multi-datacenter rollouts, and root-cause performance investigations.

| Core Competency | Recommended Interactive Course | Key Topics & Entry Lab |
| :--- | :--- | :--- |
| Storage Internals | [Storage Engines & Consensus](https://ilearn.ailabventures.com/learn/storage-engines/) | B-trees, LSM-trees, WAL recovery, Raft, vector indexes |
| Distributed KV | [Distributed KV Stores](https://ilearn.ailabventures.com/learn/kv-stores/) | Consistent-hash ring, quorums, hinted handoff, erasure coding |
| Caching at Scale | [Sharded Caching Engines](https://ilearn.ailabventures.com/learn/sharded-cache/) | Hit ratios, hot keys, stampedes, Facebook Memcache case |
| Event Streaming | [Streaming Systems](https://ilearn.ailabventures.com/learn/streaming-systems/) | Watermarks, triggers, snapshots, exactly-once sinks |
| Batch Data | [Batch Data Pipelines](https://ilearn.ailabventures.com/learn/data-pipelines/) | DAG scheduling, columnar files, backfills, shuffle skew |
| Data Modeling | [Single-Table Modeling](https://ilearn.ailabventures.com/learn/single-table-modeling/) | PK/SK keys, hot partitions, sparse GSIs, write sharding |
| Data Reconciliation | [Enterprise Data Reconciliation](https://ilearn.ailabventures.com/learn/enterprise-data-reconciliation/) | Drift, entity matching, survivorship, audit ledgers |
| Wire & Protocols | [Wire Protocols](https://ilearn.ailabventures.com/learn/wire-protocols/) | Length prefixes, varints, CRC strength, resync |
| Concurrency | [Bounded Pipelines](https://ilearn.ailabventures.com/learn/bounded-pipelines/) | Mesa/Hoare monitors, ring buffers, deadlock, memory order |
| Event Loops | [Event-Loop Latency](https://ilearn.ailabventures.com/learn/event-loop-latency/) | Little's law, blocking, flamegraphs, Uber/WhatsApp case |
| Routing & Queues | [Session Routing & Matchmaking](https://ilearn.ailabventures.com/learn/session-routing/) | Geohash, stale load, tail latency, failover |
| Global Control | [Global Control Planes](https://ilearn.ailabventures.com/learn/global-control-planes/) | Fault domains, traffic engineering, config rollout safety |
| Multi-DC Runtimes | [Runtime & Multi-DC Scaling](https://ilearn.ailabventures.com/learn/runtime-and-multidc/) | N+1, GIL/prefork, GC pauses, zero-downtime migrations |
| IDs & Aggregation | [Distributed IDs & Aggregation](https://ilearn.ailabventures.com/learn/distributed-ids-agg/) | Snowflake IDs, clock skew, Count-Min sketch, late data |
| Feeds & Search | [Autocomplete, Crawler & Feed](https://ilearn.ailabventures.com/learn/autocomplete-crawler-feed/) | Trie top-k, SimHash dedup, fan-out queues, timeline cache |
| Capacity Sizing | [Capacity Estimation](https://ilearn.ailabventures.com/learn/capacity-estimation/) | Traffic, storage, servers, cache math, bottlenecks |
| Rollouts & SRE | [Fleet Rollouts](https://ilearn.ailabventures.com/learn/fleet-rollouts/) | Rings, canary stats, circuit breakers, domino outages |
| Observability | [Observability & SLOs](https://ilearn.ailabventures.com/learn/observability-slos/) | Burn-rate alerts, cardinality, tail sampling, incidents |
| Artifact Delivery | [Artifact Distribution](https://ilearn.ailabventures.com/learn/artifact-distribution/) | Content addressing, coalescing, thundering herds, lazy pull |
| Rate Limiting | [Token Rate Limiting](https://ilearn.ailabventures.com/learn/token-rate-limiting/) | Token buckets, GCRA, fairness, distributed Redis gateway |
| Test & CI | [Test Orchestration](https://ilearn.ailabventures.com/learn/test-orchestration/) | Impact analysis, SPRT, flake quarantine, merge queues |
| Crash Triage | [Crash Clustering](https://ilearn.ailabventures.com/learn/crash-clustering/) | Shingles, MinHash, LSH banding, spike alerts |

---

## 3. GPU, Hardware & Performance Engineering

**Typical Job Description:** Optimize AI training/inference kernels, squeeze maximum utilization out of GPU clusters, debug kernel/NUMA/network bottlenecks from a single server up to spine-leaf data center fabrics.

| Core Competency | Recommended Interactive Course | Key Topics & Entry Lab |
| :--- | :--- | :--- |
| Architecture | [Computer Architecture (8086 to GB200)](https://ilearn.ailabventures.com/learn/computer-architecture/) | Pipelines, branch prediction, caches, GPU warps, roofline |
| GPU Kernels | [GPU Kernel Bring-Up & Debug](https://ilearn.ailabventures.com/learn/gpu-kernels/) | CuTeDSL, roofline, shared-memory banks, precision |
| Training in C/CUDA | [LLM Training in Raw C & CUDA](https://ilearn.ailabventures.com/learn/llm-c-cuda/) | GEMM tiling, FlashAttention, kernel fusion, AdamW, multi-GPU |
| K8s GPU Ops | [Kubernetes GPU Cluster Operations](https://ilearn.ailabventures.com/learn/k8s-gpu-ops/) | GPU bin-packing, gang scheduling, spot recovery, autoscaling |
| Linux & DC Ops | [Linux & DC Performance Ops](https://ilearn.ailabventures.com/learn/linux-dc-ops/) | eBPF one-liners, NUMA/IRQs, continuous profiling, Day 0–2 |
| Congestion & RDMA | [Congestion Control & Collectives](https://ilearn.ailabventures.com/learn/congestion-control/) | CUBIC/BBR, QUIC, RDMA, AllReduce, topology overlap |
| DC Fabric | [Data Center Networking](https://ilearn.ailabventures.com/learn/datacenter-networking/) | Clos topologies, ECMP, BGP, overlays, anycast, gray failures |

---

## 4. Security, Cryptography & Quantum Computing

**Typical Job Description:** Harden cloud and AI applications against prompt injection, privilege escalation, and stale access controls; plan post-quantum cryptography (PQC) migrations and evaluate quantum readiness.

| Core Competency | Recommended Interactive Course | Key Topics & Entry Lab |
| :--- | :--- | :--- |
| App & AI Security | [Cloud & AI Application Security](https://ilearn.ailabventures.com/learn/app-ai-security/) | Attack trees, least privilege, agent blast radius, zero trust |
| RAG Access Control | [RAG Security & ACLs](https://ilearn.ailabventures.com/learn/rag-security-acl/) | Pre-query filtering, stale ACLs, ReBAC, tenant isolation |
| Differential Privacy | [Differential Privacy & Federated Learning](https://ilearn.ailabventures.com/learn/differential-privacy/) | Laplace/Gaussian mechanisms, DP-SGD, membership inference |
| PQC Signatures | [Post-Quantum Signatures Lab](https://ilearn.ailabventures.com/learn/pq-signatures/) | RSA/DSA to Shor, ML-DSA, Falcon, SLH-DSA, TLS agility |
| Quantum Systems | [Quantum Computing](https://ilearn.ailabventures.com/learn/quantum-computing/) | Qubits, Grover/AES, error correction, CRQC estimator |
| Qubit Control | [Tracking a Drifting Qubit](https://ilearn.ailabventures.com/learn/qubit-tracking/) | Dephasing, Bayesian narrowing, drift, error budgets |

---

## 5. Computer Science Fundamentals & Algorithms

**Typical Job Description:** Technical interview readiness, core CS foundations, cache-aware data structures, and algorithmic problem solving.

| Core Competency | Recommended Interactive Course | Key Topics & Entry Lab |
| :--- | :--- | :--- |
| Advanced DSA | [Advanced Data Structures & Algorithms](https://ilearn.ailabventures.com/learn/advanced-dsa/) | Amortized analysis, cache-oblivious trees, HLL/Bloom, LSM |
| Data Structures | [Data Structures Under the Hood](https://ilearn.ailabventures.com/learn/data-structures-hood/) | AVL/Red-Black, d-ary heaps, LRU/LFU, graph storage |
| Algorithm Patterns | [Algorithm Patterns](https://ilearn.ailabventures.com/learn/algorithm-patterns/) | Sliding windows, monotonic queues, DP tables, union-find |
| Hash Tables | [Hash Tables with Incremental Resizing](https://ilearn.ailabventures.com/learn/hash-tables/) | Robin Hood hashing, incremental migration, flooding |
| Pathfinding | [HexMesh Search](https://ilearn.ailabventures.com/learn/hexmesh-search/) | A\*, Dijkstra, jump-point search, moving obstacles |

---

## 6. Quantitative Research, Mathematics & Product Leadership

**Typical Job Description:** Build risk models, backtest trading strategies with real execution drag, apply linear algebra/calculus/probability to ML and physics, or lead technical teams and startup unit economics.

| Core Competency | Recommended Interactive Course | Key Topics & Entry Lab |
| :--- | :--- | :--- |
| Equity Quant | [Equity Quant Lab](https://ilearn.ailabventures.com/learn/equity-quant/) | DCF, volatility, tail risk, overfitting, execution |
| Market Microstructure | [Market Microstructure](https://ilearn.ailabventures.com/learn/market-microstructure/) | Order books, TWAP/VWAP, Almgren-Chriss, market making |
| Quant Linear Algebra | [Linear Algebra for Quant Finance](https://ilearn.ailabventures.com/learn/linear-algebra-finance/) | Covariance shrinkage, PCA factors, QP, risk parity |
| Game Theory | [Herd Behavior & Game Theory](https://ilearn.ailabventures.com/learn/herding-games/) | Cascades, auctions, matching, prospect theory |
| Economic Networks | [Economic Networks](https://ilearn.ailabventures.com/learn/economic-networks/) | Trade matrices, input-output multipliers, diffusion |
| Linear Algebra for AI | [Linear Algebra Cheat Sheet for AI](https://ilearn.ailabventures.com/learn/linalg-ai/) | Eigen/SVD, attention math, low-rank, conditioning |
| Calculus | [Calculus & Engineering Mathematics](https://ilearn.ailabventures.com/learn/calculus/) | Limits, derivatives, vector calculus, ODEs, Laplace |
| Gradients | [Gradients & Optimization](https://ilearn.ailabventures.com/learn/gradients/) | Jacobians, Hessians, autodiff, momentum/Adam |
| Tensors | [Tensors](https://ilearn.ailabventures.com/learn/tensors/) | Index notation, basis changes, stress, einsum |
| Fourier Analysis | [Fourier Analysis](https://ilearn.ailabventures.com/learn/fourier/) | DFT/FFT, sampling, windows, spectral PDEs |
| Probability | [Probability & Stochastic Processes](https://ilearn.ailabventures.com/learn/probability/) | Bayes, Markov chains, martingales, concentration, MCMC |
| Distance Metrics | [Distance Metrics](https://ilearn.ailabventures.com/learn/distance/) | Cosine, Minkowski, high dimensions, KNN, MinHash |
| Number Theory | [Points on Curves](https://ilearn.ailabventures.com/learn/points-on-curves/) | Elliptic curves, Mordell, Hasse, heights, rho |
| Analytic NT | [GRH for Practitioners](https://ilearn.ailabventures.com/learn/grh-practitioners/) | Primality, least primes, class groups, explicit formula |
| Founder Finance | [Unit Economics & Runway](https://ilearn.ailabventures.com/learn/unit-economics-runway/) | CAC/LTV, cohort decay, payback, dilution cap table |
| Product Strategy | [Product Strategy & Metrics](https://ilearn.ailabventures.com/learn/product-strategy-metrics/) | North star trees, A/B power, AI product economics |
| Engineering Mgmt | [Org Design & Management](https://ilearn.ailabventures.com/learn/org-design-management/) | 1:1s, Conway's law, span of control, hiring funnels |

