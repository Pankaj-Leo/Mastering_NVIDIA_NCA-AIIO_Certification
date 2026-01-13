# Optimization: Data Pipeline & Throughput (GPU-Starvation Fixes)

These notes focus on a common deep-learning failure mode: **GPUs are fast enough to become idle while waiting for input data**. If your training loop is I/O bound, the best model code in the world won’t save you—your **data pipeline** becomes the bottleneck.

---

## What this README is

A practical guide to maximizing training throughput by treating the input pipeline like a high-performance assembly line:

- storage choices at scale (why local/NAS breaks)
- overlapping CPU preprocessing with GPU compute
- PyTorch `DataLoader` knobs that actually matter
- quick diagnosis patterns to identify the real bottleneck

---

## 1) The core problem: GPU starvation (I/O bound training)

**GPU starvation** happens when:
- the GPU finishes compute for batch **N**
- but batch **N+1** is not ready (still being read/decoded/augmented)

Symptoms:
- GPU utilization is low or spiky
- step time is inconsistent
- CPU usage may be high (or storage latency dominates)

Your goal: **keep the GPU fed continuously**.

---

## 2) Storage at scale: why distributed file systems matter

When training on dozens/hundreds of GPUs, storage becomes a concurrency problem.

### Why basic NAS / single-node storage fails
- Thousands of workers may call `open()` / `stat()` / metadata operations at the same moment.
- Metadata servers and controllers can become the bottleneck even if raw disk bandwidth seems “high enough.”

### The scalable fix: Parallel File Systems (PFS)
Parallel file systems are designed for high-concurrency + high aggregate throughput:

Examples:
- **Lustre**
- **GPFS (IBM Spectrum Scale)**
- **WekaIO**

Key ideas:
- **Data striping**: files are chunked and spread across multiple storage targets
- **Concurrent access**: many clients read from many disks in parallel
- Designed for massive throughput (GB/s to TB/s depending on deployment)

---

## 3) Asynchronous loading: overlap CPU prep with GPU compute

### Producer–consumer pipeline
Think of training as two pipelines running in parallel:

- **CPU = Producer**
  - reads from storage
  - decodes/decompresses
  - applies transforms (resize/crop/flip/normalize)
  - stages batch in host memory
- **GPU = Consumer**
  - forward pass
  - backward pass
  - optimizer step

Goal:
- CPU prepares **Batch N+1**
- while GPU processes **Batch N**

If this overlap is working, GPU utilization rises and step time stabilizes.

---

## 4) PyTorch levers for throughput (`DataLoader`)

These settings control how well your pipeline overlaps.

### A) `num_workers`
Spawns subprocess workers to load/transform data in parallel.

- **Rule of thumb**: start near *CPU cores per GPU* and tune.
- Too low → GPU waits.
- Too high → overhead, memory pressure, context switching (“thrash”), slower overall.

Typical tuning loop:
1. pick a batch size
2. sweep `num_workers` (e.g., 2, 4, 8, 12, 16)
3. record GPU util + step time + CPU util + RAM

---

### B) `pin_memory=True`
Moves host batches into **pinned (page-locked) memory**, enabling faster asynchronous H2D copies.

Why this matters:
- pageable memory transfers are slower and more synchronous
- pinned memory allows better DMA behavior for GPU transfers

Usually paired with:
- `.to(device, non_blocking=True)` for inputs (when appropriate)

---

### C) Prefetching (`prefetch_factor`)
Controls how many batches each worker prepares ahead of time.

- Higher values can hide heavy preprocessing latency
- Too high can increase RAM usage and pressure

Useful when:
- decode/augment is expensive
- storage latency is bursty

---

### D) Caching (RAM / `/dev/shm`)
If your dataset or preprocessed outputs can fit in memory:
- caching removes disk I/O from the critical path

Options:
- keep decoded tensors in a RAM cache
- use shared memory constructs
- use a RAM disk like `/dev/shm` (Linux) for temporary high-speed staging

---

## 5) Diagnosing bottlenecks (fast triage table)

| Symptom | Probable Bottleneck | Highest-leverage fix |
|---|---|---|
| GPU util < 50% (steady) | I/O / dataloader not feeding GPU | Increase `num_workers`, enable `pin_memory`, add prefetch |
| CPU pegged, GPU low | preprocessing heavy | optimize transforms, reduce CPU-side work, consider GPU decode (DALI/NVJPEG) |
| First batch slow, later batches fast | storage latency / warmup | prefetch more, stage to local SSD/RAM, persistent workers |
| Step time jittery | storage + contention / stragglers | prefetch, caching, better sharding, reduce sync points |

---

## 6) Minimal reference configuration (starting point)

```python
from torch.utils.data import DataLoader

loader = DataLoader(
    dataset,
    batch_size=bs,
    shuffle=True,
    num_workers=8,          # tune
    pin_memory=True,
    prefetch_factor=2,      # tune
    persistent_workers=True # reduces worker startup overhead
)