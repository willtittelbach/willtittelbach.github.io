---
layout: page
title: CLI Build Profiler
description: Cross-platform developer tool for diagnosing slow builds and CI bottlenecks
img: assets/img/5.jpg
importance: 3
category: tools
---

A lightweight command-line profiler that wraps local and CI build invocations, captures per-step timings and resource utilization, and outputs interactive flamegraphs.

### Highlights

- **Zero-Config Tracing:** Wraps `make`, `cargo`, `go build`, or `npm` commands without modifying project build scripts.
- **Bottleneck Detection:** Highlights critical-path tasks, cache misses, and CPU/I/O contention across parallel workers.
- **CI Integration:** Generates compact Markdown summaries for GitHub Actions pull requests.

### Stack

`Python` · `Go` · `Linux /proc & eBPF` · `GitHub Actions`
