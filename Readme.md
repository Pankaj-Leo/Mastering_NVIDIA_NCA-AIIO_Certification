# Mastering NVIDIA NCA-AIIO (2025): AI Infrastructure & Operations — Study Notes

Source video:
- https://www.youtube.com/watch?v=AtIPjzfX_p4

## What this README is
Condensed, ops-first notes on GPU infrastructure for AI: GPU partitioning, networking, storage, Kubernetes orchestration, inference optimization, deployment safety, security, and monitoring—plus corrections that prevent common misconceptions.

---

## 1) Hardware & Data Center Architecture

### Multi-Instance GPU (MIG)
- **What it is:** Partition one A100/H100 GPU into **up to 7 isolated instances** (compute + memory slices).
- **Why it matters:** Prevents the **“noisy neighbor”** problem by enforcing QoS isolation for multi-tenant workloads.

### Networking: InfiniBand vs Ethernet (RoCE)
- **Core point:** InfiniBand is often preferred for large-scale training because it tends to deliver **more deterministic latency/jitter** and mature congestion handling in HPC-style deployments.
- **Important nuance:** Avoid “microseconds vs milliseconds.” With correct engineering, **RoCEv2 on Ethernet can be single-digit to ~10µs** too. Differences are typically **jitter, congestion control, and ops complexity**, not a unit-scale latency gap.
- **Bandwidth note:** “Up to 400 Gbps” is reasonable as a **per-port/link** figure for common modern fabrics; end-to-end throughput depends on topology and generation.

### Storage: NVMe RAID-0 (for hot cache/scratch)
- **Best use:** Extremely fast local storage for **hot training data caches** to keep GPUs fed.
- **Non-negotiable caveat:** RAID-0 has **no fault tolerance**—keep a redundant master copy elsewhere.

### Power redundancy (tied to job failure economics)
- **Concept:** Redundant PSUs/feeds reduce single points of failure.
- **Nuance:** For DGX-class racks, redundancy requirements can differ from “traditional 2N.” The real driver is that **one node failure can kill a distributed job**, so power design must reflect checkpoint/restart cost.

### Thermal management
- Start: hot/cold aisle containment + prevent recirculation
- Higher density: direct-to-chip liquid cooling

---

## 2) Software Stack & Kubernetes Orchestration

### NVIDIA NGC Containers
- Curated, optimized containers bundling frameworks + CUDA/cuDNN stacks to reduce environment drift and “dependency hell.”

### NVIDIA GPU Operator (Kubernetes)
Automates GPU enablement across a cluster:
- Driver installation
- Container toolkit/runtime wiring
- Device plugin
- GPU feature discovery / labeling
- DCGM monitoring integration

### Kubernetes GPU resource requests
You must request GPUs explicitly, e.g.:
- `nvidia.com/gpu: 1`

### CUDA shared memory
- **What it is:** Fast on-chip scratchpad memory visible to threads within a block.
- **Why it matters:** Reduces expensive global memory traffic.

### MatMul tiling (why it’s faster)
- Load tiles into shared memory/registers once → reuse many times.
- Reality check: **large speedups are possible**, but not guaranteed; depends on tensor cores, memory access patterns, occupancy, and bandwidth.

### TensorRT (inference optimization)
- Improves inference throughput/latency via:
  - precision changes (FP16 / INT8 where supported)
  - layer fusion and graph/kernels optimizations
  - calibration/quantization workflows (trade accuracy vs speed)

---

## 3) Data Pipeline & Throughput (common bottleneck)

### Distributed/parallel file systems
- At scale (many nodes / many GPUs), you often need storage designed for concurrent throughput (e.g., Lustre/GPFS or equivalent scalable architectures).

### Asynchronous loading and overlap
Goal: CPU prepares **Batch N+1** while GPU runs **Batch N**.

Common PyTorch levers:
- `num_workers > 0`
- `pin_memory=True`
- prefetching / caching strategies

---

## 4) Deployment, Reliability, and Security

### Heterogeneous clusters: node affinity
- Use labels/affinity so heavy training lands on H100-class nodes while inference/utility jobs land on smaller GPUs (e.g., T4/L4-class).

### Blue-green deployments
- Run old and new environments concurrently.
- Switch traffic atomically.
- Benefit: **instant rollback** and avoids mixing incompatible model versions.

### RBAC (least privilege)
- Separate roles (data scientists vs MLOps vs admins).
- Grant only what is needed.

### Encryption in three states
- **At rest:** disk encryption
- **In transit:** TLS / secure transport
- **In use:** confidential computing / protected memory

---

## 5) Monitoring & Troubleshooting

### DCGM (GPU fleet telemetry)
- Health + metrics (ECC, utilization, thermals, power)
- Often exported to **Prometheus/Grafana** via DCGM exporter

### Fast heuristic: low GPU util + high CPU util
- Usually indicates **input pipeline / preprocessing bottleneck**, not faulty hardware.
- Fixes: optimize transforms, raise dataloader workers, use pinned memory, cache preprocessed data, improve storage throughput.


---

## What to add (high-frequency AI infra topics)
- **NCCL + collectives:** ring/tree all-reduce behavior, topology impact
- **NVLink/NVSwitch vs PCIe:** intra-node topology changes performance + scheduling
- **GPU sharing modes:** MIG vs time-slicing vs MPS (isolation vs throughput vs fairness)
- **RoCE details:** PFC/ECN, congestion management (if networking-heavy)
- **Failure/restart economics:** checkpoint frequency and bandwidth planning

---

## Practical “Diagnose → Fix” Playbook

### GPU underutilized
1. Check dataloader overlap (`num_workers`, `pin_memory`, prefetch)
2. Check storage throughput / cache hit rate
3. Check CPU saturation and preprocessing hotspots
4. For distributed jobs: check network fabric + collective comms

### Multi-tenant contention
- Need strong isolation: **MIG**
- Need more throughput with weaker isolation: **MPS**
- Need coarse sharing without hard QoS: **time-slicing**

### Scaling stalls at N nodes
- Inspect NCCL behavior + collective patterns
- Validate fabric/topology and congestion controls
- Confirm intra-node topology (NVLink vs PCIe paths)

### Production rollout risk
- Prefer **blue/green** + quick rollback
- Enforce **RBAC + encryption posture** aligned to threat model/compliance

---
![GPU Architecture](GPU2.jpg)