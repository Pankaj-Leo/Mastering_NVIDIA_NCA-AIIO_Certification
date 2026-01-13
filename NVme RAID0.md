# NVMe RAID-0 for “Hot Cache” / Scratch Storage: Practical Notes

Sources (high-signal references):
- RAID 0 definition + “one drive fails → array data lost”: https://www.techtarget.com/searchstorage/definition/RAID-0-disk-striping  [oai_citation:0‡TechTarget](https://www.techtarget.com/searchstorage/definition/RAID-0-disk-striping?utm_source=chatgpt.com)
- Dell PERC 13 (PERC13 / H975i) AI storage pipeline acceleration + ~56 GB/s peak reads (example benchmarks): https://infohub.delltechnologies.com/en-sg/p/ai-storage-pipeline-acceleration-with-dell-perc-h975i-perc13/  [oai_citation:1‡InfoHub](https://infohub.delltechnologies.com/en-sg/p/ai-storage-pipeline-acceleration-with-dell-perc-h975i-perc13/?utm_source=chatgpt.com)
- StorageReview PERC13 review (NVMe RAID scaling + supercap-based cache protection): https://www.storagereview.com/review/dell-perc13  [oai_citation:2‡StorageReview.com](https://www.storagereview.com/review/dell-perc13?utm_source=chatgpt.com)
- Broadcom CacheVault (why supercaps/energy modules matter for write cache): https://www.broadcom.com/products/storage/raid-controllers/cache-protection  [oai_citation:3‡Broadcom](https://www.broadcom.com/products/storage/raid-controllers/cache-protection?utm_source=chatgpt.com)
- U.2 NVMe hot-plug / serviceability in servers (Dell): https://infohub.delltechnologies.com/p/nvme-hot-plug-and-industry-adoption/  [oai_citation:4‡InfoHub](https://infohub.delltechnologies.com/p/nvme-hot-plug-and-industry-adoption/?utm_source=chatgpt.com)
- U.2 “hot swap” statement in an enterprise NVMe datasheet (Kingston DC1000M): https://www.kingston.com/datasheets/SEDC1000M_en.pdf  [oai_citation:5‡Kingston Technology Company](https://www.kingston.com/datasheets/SEDC1000M_en.pdf?utm_source=chatgpt.com)
- U.3 tri-mode (NVMe/SAS/SATA) + SFF-TA-1001 context: https://www.storagereview.com/news/evolving-storage-with-sff-ta-1001-u-3-universal-drive-bays  [oai_citation:6‡StorageReview.com](https://www.storagereview.com/news/evolving-storage-with-sff-ta-1001-u-3-universal-drive-bays?utm_source=chatgpt.com)
- QLC vs TLC endurance/performance tradeoff (vendor-neutral-ish): https://www.ibm.com/think/insights/qlc-vs-tlc  [oai_citation:7‡IBM](https://www.ibm.com/think/insights/qlc-vs-tlc?utm_source=chatgpt.com)

---

## What this is
A concise guide to using **NVMe RAID-0** as high-speed **scratch / hot cache** storage (common in AI training, video, indexing, and any pipeline where storage can starve CPUs/GPUs).

Scratch/hot cache means:
- data is **temporary** OR
- data is **re-creatable** OR
- data is **persisted elsewhere** (object store / parallel FS / redundant tier)

If you don’t meet one of those conditions, RAID-0 is the wrong default.

---

## 1) RAID-0 in one paragraph (striping)
**RAID-0 = striping.**
- Data is split across 2+ drives → **higher bandwidth** (parallel reads/writes).
- You keep **full combined capacity**.
- **Zero redundancy**: if a single drive fails, you can lose the whole array’s data.  [oai_citation:8‡TechTarget](https://www.techtarget.com/searchstorage/definition/RAID-0-disk-striping?utm_source=chatgpt.com)

---

## 2) Why NVMe RAID-0 is used for hot cache/scratch
The point is not “storage for everything.” It’s “storage fast enough that compute doesn’t idle.”

Typical scratch patterns:
- streaming batches + shuffling files
- writing/reading frequent checkpoints
- staging datasets locally from S3/parallel FS
- building large indexes (vector / search / DB compaction)

RAID-0 is acceptable here because failure = “rebuild cache,” not “lose the business.”

---

## 3) NVMe form factors: M.2 vs U.2/U.3 (server reality)

### M.2 (common, but not ideal for servers)
- Great for laptops/desktop/workstations.
- Less aligned with front-serviceable server bays and large hot-swap pools.

### U.2 (2.5" NVMe) / U.3 (tri-mode)
- Designed around server backplanes and serviceability.
- U.2 NVMe in servers is commonly deployed in front bays and supports hot-plug/service workflows.  
- U.3 is positioned as “universal”/tri-mode (NVMe + SAS + SATA) via SFF-TA-1001 ecosystems. 

**Practical takeaway:** If you’re building a scratch tier in a server, U.2/U.3-class bays are the normal path because they’re designed for density + maintenance.

---

## 4) Hardware RAID vs Software RAID (what matters in scratch)

### Software RAID (mdadm / Storage Spaces / ZFS stripe)
Pros:
- simple, cheap, flexible
- fewer proprietary dependencies

Cons:
- can consume CPU (especially parity RAIDs; RAID-0 is lighter but still not “free”)
- performance depends on kernel stack + tuning

### Hardware RAID controllers (NVMe RAID on dedicated silicon)
Pros:
- offloads management to the controller
- can include protected write-back cache via energy modules/supercaps

Cons:
- cost + vendor lock-in + firmware lifecycle

**Write-cache protection matters** when you use write-back caching:
- Controllers use energy modules (battery/supercap) to preserve “writes in flight” and prevent corruption on power loss.

---

## 5) Example: “NVMe RAID actually scales now” (PERC 13 class)
Older mental models assume RAID controllers bottleneck NVMe. Modern designs show otherwise.

Dell’s PERC13 guidance reports sequential read peaks around **56 GB/s** (example workload/config) and positions NVMe RAID as viable for AI pipelines.
Independent testing/reviews also emphasize major throughput gains and supercap-based cache protection in PERC13.

**Important:** treat any single benchmark as directional. Your result depends on:
- SSD model + PCIe gen + lane layout
- queue depth + IO sizes
- CPU/platform PCIe topology
- RAID level, stripe size, caching policy

---

## 6) Bandwidth vs IOPS: pick metrics based on your workload
You must match the array design to the IO pattern:

### Sequential throughput (bandwidth)
Best for:
- large files, streaming reads/writes (big checkpoint files, big shards, video, bulk copy)

### Random IOPS
Best for:
- many small files, metadata-heavy loads, DB-like access, some training pipelines with lots of tiny objects

Rule of thumb:
- If your job is “move huge blobs fast,” optimize for **throughput**.
- If your job is “lots of tiny reads/writes,” optimize for **IOPS + latency**.

---

## 7) NAND choice: TLC vs QLC (scratch isn’t automatically “QLC-safe”)
- QLC usually has **lower endurance** and often worse sustained write behavior than TLC. 
- TLC is the safer default for **write-heavy scratch** (checkpoints, heavy shuffle, compaction).

When QLC can make sense:
- read-heavy cache tiers
- warm datasets that are staged once and read many times
- capacity-dense caches where rebuild is acceptable and writes are limited

---

## 8) Design pattern: “scratch RAID-0 + durable master copy”
A sane architecture looks like:

1. Durable store (object storage / parallel FS / RAID10) holds the source-of-truth dataset/checkpoints.
2. Node-local NVMe RAID-0 acts as a **hot cache**:
   - pre-stage data
   - run training
   - write ephemeral intermediates
3. Periodically flush essential artifacts back to durable storage.

This pattern explicitly accepts RAID-0 failure and turns it into an automation problem.

---

## 9) Failure modes & guardrails (don’t skip this)

### What RAID-0 failure means
If any member drive dies, you can lose the whole stripe set. 
So you must have:
- re-stage automation
- monitoring + alerting
- clear separation between “scratch” and “durable”

### Operational guardrails
- Put scratch arrays on nodes where “rebuild is cheaper than reliability engineering.”
- Don’t store the *only* copy of:
  - training data
  - model artifacts
  - checkpoints you can’t regenerate

---
