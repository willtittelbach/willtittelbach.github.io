---
layout: page
title: Distributed KV Cache
description: Raft-backed in-memory key-value store with snapshot compaction and metrics
img: assets/img/12.jpg
importance: 1
category: systems
---

A fault-tolerant, distributed key-value cache written in **Go**, implementing the Raft consensus protocol for strong consistency across multi-node clusters.

### Highlights

- **Consensus & Replication:** Leader election, log replication, and linearizable read-index queries.
- **Storage & Compaction:** Write-ahead log (WAL) with periodic snapshot compaction to bound memory and disk usage.
- **Observability:** Built-in Prometheus `/metrics` endpoint tracking p50/p99 read-write latencies, Raft term transitions, and cache hit ratios.

### Architecture

```text
Client ──▶ gRPC / HTTP API ──▶ Raft State Machine ──▶ Sharded In-Memory Store
                                      │
                                      ▼
                              WAL + Snapshots
```

### Stack

`Go` · `gRPC` · `Raft` · `Prometheus` · `Docker`
