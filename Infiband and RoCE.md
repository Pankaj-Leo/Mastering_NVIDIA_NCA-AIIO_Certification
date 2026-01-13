# InfiniBand vs RoCE (RDMA over Converged Ethernet): Practical Notes for AI Data Centers

Video (FiberMall):
- https://www.youtube.com/watch?v=eGoP2wPoaEM

## What this is
A field-oriented comparison of **InfiniBand (IB)** and **RoCEv2 (RDMA over Ethernet)** for AI training/inference clusters—focused on what changes in performance, operations, and failure modes once you scale to many GPUs/nodes.

---

## 1) Why RDMA exists (what it improves)
Distributed AI workloads (e.g., large all-reduces) are sensitive to:
- **CPU overhead** from network processing
- **latency + tail latency** under contention
- **extra copies / kernel involvement** in traditional stacks

**RDMA** reduces CPU involvement and supports low-latency, high-throughput transfers by letting the NIC move data directly between memory regions (with the OS largely out of the datapath).

---

## 2) Two ways to run RDMA in a data center
RDMA is not “a network.” It’s a capability provided over different fabrics:

### A) InfiniBand (IB)
**IB** is a purpose-built networking architecture (hardware + protocol stack) used heavily in HPC and large AI training.
- Strengths: very mature at scale, strong performance/determinism, deep ecosystem for HPC/AI fabrics
- Reality: it is a separate fabric from Ethernet (you don’t reuse Ethernet switching gear for an IB fabric)

### B) RoCEv2 (Ethernet RDMA)
**RoCEv2** runs RDMA over Ethernet/IP.
- Strengths: Ethernet ecosystem + skill availability; can be cost-attractive and operationally familiar
- Reality: “it works on existing Ethernet” is only true if your network is engineered for it (see next section)

---

## 3) The RoCE detail people skip: you must engineer for losslessness + congestion
RoCEv2 performance depends heavily on data-center Ethernet features and tuning. Two recurring requirements:

### Priority Flow Control (PFC): “drop-free” behavior for RDMA traffic class
RoCEv2 commonly relies on **PFC** to create a no-drop class of service for RDMA, because drops can crush RDMA performance and job completion time.

### ECN + DCQCN: prevent PFC from melting your fabric
PFC alone can create head-of-line blocking and congestion spreading. A common practice is combining:
- **ECN marking** + end-to-end congestion control such as **DCQCN**

**Bottom line:** if someone says “RoCE is just Ethernet so it’s easy,” push back. RoCE can be excellent, but only if you treat it as a system: NICs + switches + buffers + QoS + congestion control + validation.

---

## 4) Bandwidth/latency: what to say without exaggerating
- Modern AI fabrics run at very high line rates (e.g., **400G** class links are widely deployed).
- IB is often chosen when you want maximum determinism and an “HPC-native” fabric.
- RoCE can also hit very strong performance, but tends to be more sensitive to network configuration, especially at scale.

Do not repeat “Ethernet is milliseconds, IB is microseconds.” With correct engineering, Ethernet fabrics can also operate in low microseconds; the practical differentiators become **jitter, congestion behavior, and ops complexity**.

---

## 5) Cost & compatibility (the honest version)
### InfiniBand
- New fabric: dedicated NICs, switches, cables, management
- Great when you can justify specialized infrastructure for large training clusters

### RoCE (Ethernet)
- You may reuse some Ethernet physical components, but:
  - you still need **RoCE-capable NICs**
  - and often need **switch features** (DCB/PFC/ECN) + correct buffering and tuning
- It’s “Ethernet compatible,” but not “plug-and-play on any existing Ethernet.”

---

## 6) When to choose what (decision guide)
### Prefer InfiniBand when
- you’re building large-scale training clusters where predictable scaling is priority
- you want a mature HPC/AI fabric with strong determinism
- you can operate a dedicated fabric


### Mixed reality
Many orgs run both:
- IB for the most performance-sensitive training domains
- Ethernet/RoCE for broader data center connectivity, storage, or smaller clusters

---

## 7) Operational checklist (what to validate in labs)
### For RoCE
- QoS design: which traffic class gets PFC?
- ECN thresholds + DCQCN behavior under load
- Buffer behavior and microburst handling
- Failure tests: link flaps, congestion hot spots, incast patterns
- Observability: per-queue drops/marks, pause frames, NIC counters

### For InfiniBand
- Fabric topology + oversubscription
- Subnet manager health and configuration
- Link error rates, retransmissions, and performance counters
- NCCL collective performance scaling tests

---

## 8) Emerging trend: Ultra Ethernet Consortium (UEC)
UEC was formed to improve Ethernet for AI/HPC communication stacks and address modern AI traffic patterns.
This is part of a broader push to make Ethernet more competitive for massive-scale AI fabrics.

---

## 9) Common mistakes (avoid these)
1. **Assuming RoCE is easy because it’s Ethernet**
   - It isn’t. It’s Ethernet *plus* strict QoS + congestion engineering.

2. **Using PFC without end-to-end congestion control**
   - You can create congestion spreading and unstable behavior.

3. **Comparing IB vs RoCE without measuring job-level outcomes**
   - The metric that matters is not just bandwidth—it’s **job completion time**, tail latency, and failure recovery.

---

## Glossary (minimal)
- **RDMA:** Remote Direct Memory Access (NIC-driven memory-to-memory transfers)
- **RoCEv2:** RDMA over Ethernet/IP
- **PFC:** Priority Flow Control (lossless traffic class)
- **ECN:** Explicit Congestion Notification (marks packets instead of dropping)
