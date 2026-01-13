# Getting Started with NVIDIA GPU Operator on Kubernetes

Source video (NVIDIA Developer):
- http://www.youtube.com/watch?v=KER0dbfmAqQ

Official references (primary):
- GPU Operator overview + docs: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html  [oai_citation:0‡NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html?utm_source=chatgpt.com)
- Getting started / installation: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/getting-started.html  [oai_citation:1‡NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/getting-started.html?utm_source=chatgpt.com)
- Helm install recipes: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/install-gpu-operator.html  [oai_citation:2‡NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/install-gpu-operator.html?utm_source=chatgpt.com)
- Platform support: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/platform-support.html  [oai_citation:3‡NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/platform-support.html?utm_source=chatgpt.com)
- MIG with GPU Operator: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html  [oai_citation:4‡NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html?utm_source=chatgpt.com)
- GPUDirect RDMA/GDS with GPU Operator: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-rdma.html  [oai_citation:5‡NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-rdma.html?utm_source=chatgpt.com)
- Upstream NFD note (Kubernetes docs): https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/  [oai_citation:6‡Kubernetes](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/?utm_source=chatgpt.com)
- GPU Operator GitHub repo (component list): https://github.com/NVIDIA/gpu-operator  [oai_citation:7‡GitHub](https://github.com/NVIDIA/gpu-operator?utm_source=chatgpt.com)

---

## What this repo is
Blog-style notes on the **NVIDIA GPU Operator**: what it installs, why it matters for clusters, and how to do a basic Helm install + validation.

---

## The problem: GPUs + Kubernetes are not “just another node”
Kubernetes can schedule GPUs, but it does *not* magically install and maintain the GPU software stack across nodes.

Common failure modes at scale:
- **Manual node setup doesn’t scale** (drivers, runtimes, plugins per node).
- **Version compatibility traps** (kernel ↔ driver ↔ container runtime/toolkit).
- **Upgrades cause downtime** if you don’t automate rollout and node draining.

The GPU Operator exists to turn this into a standard cluster lifecycle problem.

---

## What is the NVIDIA GPU Operator?
The **NVIDIA GPU Operator** automates management of the NVIDIA software components needed to run GPU workloads on Kubernetes. 

Conceptually: it makes GPU nodes behave more like “normal” Kubernetes nodes by installing and reconciling the GPU stack continuously.

---

## What the GPU Operator deploys (the “stack”)
Per NVIDIA’s repo/docs, GPU Operator manages components such as:  

- **NVIDIA GPU Driver** (enables CUDA on the node)
- **NVIDIA Container Toolkit** (GPU support for container runtimes)
- **Kubernetes Device Plugin** (exposes GPUs as schedulable resources)
- **GPU Feature Discovery (GFD)** (labels GPU capabilities on nodes)
- **Node Feature Discovery (NFD)** (general hardware discovery/labels; often used in GPU scheduling setups)  
- **DCGM + DCGM Exporter** (GPU health + metrics for Prometheus/Grafana)  

---

## Key features you actually care about

### One-command installation (Helm)
NVIDIA provides Helm-based installation recipes for common scenarios.  

### Hybrid clusters: GPU nodes only
GPU Operator does **not** manage CPU-only worker nodes; you can run mixed pools safely. 

### Rolling upgrades (cluster availability)
Operator-driven installs/updates allow rolling behavior (you still need correct node maintenance practices: drain/cordon where appropriate). 

### MIG support (Ampere+)
GPU Operator can deploy **MIG Manager** to manage MIG configuration on nodes that support MIG. 

### GPUDirect RDMA / GPUDirect Storage (GDS)
GPU Operator includes a documented path for enabling GPUDirect RDMA/GDS (useful for high-performance multi-node GPU workloads with compatible NICs/DPUs).

### Observability via DCGM Exporter
DCGM Exporter exposes GPU metrics; NVIDIA includes it as a standard component versioned in release notes. 

---


![GPU Architecture](GPU operator1.jpg)

![GPU Architecture](GPU Operator 2.jpg)

## Quickstart: install GPU Operator with Helm

> Use NVIDIA’s docs as the source of truth for your cluster + OS + runtime combination. 

### Prerequisites (don’t skip)
- GPU nodes need a supported OS/driver strategy.
- If you use the **driver container**, NVIDIA notes GPU worker nodes must run the **same OS version** within that node group; alternatively you can **pre-install** drivers to allow mixed OS. 
- Ensure your container runtime is compatible with NVIDIA Container Toolkit requirements (varies by distro/runtime). 

### 1) Add the Helm repo
```bash
helm repo add nvidia https://nvidia.github.io/gpu-operator
helm repo update