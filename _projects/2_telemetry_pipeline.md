---
layout: page
title: Telemetry Stream Pipeline
description: High-throughput OpenTelemetry collector and Parquet sink in Rust
img: assets/img/3.jpg
importance: 2
category: systems
---

A low-overhead observability ingestion service built in **Rust** that receives OpenTelemetry spans/metrics over OTLP, applies schema normalization, and batches records into partitioned Apache Parquet files.

### Highlights

- **Backpressure-Aware Batching:** Bounded async channels with adaptive flush intervals to protect downstream object storage.
- **Zero-Copy Parsing:** Minimized heap allocations on hot paths using `bytes` and `prost` protobuf decoding.
- **Cloud-Native Deployment:** Ships as a distroless container image with Kubernetes readiness/liveness probes and Helm charts.

### Stack

`Rust` · `Tokio` · `OpenTelemetry` · `Apache Arrow / Parquet` · `Kubernetes`
