# Multi-Instance GPU (MIG): From Compute Partitioning to “Universal MIG” on Blackwell

Sources:
- NVIDIA MIG User Guide / docs: https://docs.nvidia.com/datacenter/tesla/mig-user-guide/  [oai_citation:0‡NVIDIA Docs](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/?utm_source=chatgpt.com)
- DGX A100 guide (clear explanation of spatial partitioning + up to 7 instances): https://docs.nvidia.com/dgx/dgxa100-user-guide/using-mig.html  [oai_citation:1‡NVIDIA Docs](https://docs.nvidia.com/dgx/dgxa100-user-guide/using-mig.html?utm_source=chatgpt.com)
- NVIDIA MIG technology overview: https://www.nvidia.com/en-us/technologies/multi-instance-gpu/  [oai_citation:2‡NVIDIA](https://www.nvidia.com/en-us/technologies/multi-instance-gpu/?utm_source=chatgpt.com)
- RTX PRO 6000 Blackwell Server Edition (Universal MIG, up to 4 instances, 96GB): https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/  [oai_citation:3‡NVIDIA](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/?utm_source=chatgpt.com)
- vGPU + MIG on VMware (MIG-backed vGPU): https://docs.nvidia.com/vgpu/deployment/vmware/latest/mig.html  [oai_citation:4‡NVIDIA Docs](https://docs.nvidia.com/vgpu/deployment/vmware/latest/mig.html?utm_source=chatgpt.com)
- NVIDIA vGPU 19.0 blog (Blackwell + MIG + virtualization positioning): https://developer.nvidia.com/blog/nvidia-vgpu-19-0-enables-graphics-and-ai-virtualization-on-nvidia-blackwell-gpus/  [oai_citation:5‡NVIDIA Developer](https://developer.nvidia.com/blog/nvidia-vgpu-19-0-enables-graphics-and-ai-virtualization-on-nvidia-blackwell-gpus/?utm_source=chatgpt.com)

---

## Why MIG exists (the real problem)
GPU sharing breaks down when:
- multiple tenants fight for the same SMs / cache / memory bandwidth (“noisy neighbor”)
- performance becomes unpredictable, making SLOs hard
- a single large GPU can’t be efficiently right-sized for many smaller workloads

**MIG addresses this by partitioning a GPU into multiple hardware-isolated instances** with dedicated slices of compute + memory resources, delivering predictable QoS. 

---

## 1) What is MIG?

**Multi-Instance GPU (MIG)** partitions one physical GPU into multiple isolated GPU instances (GI), each with its own compute + memory resources. 

### Spatial partitioning (key concept)
MIG is **spatial** partitioning (not time sharing):
- each instance gets “a slice of the GPU all the time”
- isolation improves predictability and reduces cross-tenant interference  

### How many instances?
- On A100 (and similar MIG-capable data center GPUs), MIG can carve into **up to 7** instances.  
- NVIDIA’s general MIG overview also describes **up to 7** instances for Blackwell/Hopper generation GPUs (device-dependent). 

---

## 2) MIG vs Time-Slicing (don’t confuse them)

### Time-slicing
- Multiple tenants share the GPU cores by scheduling time slices.
- Great for bursty or interactive workloads, but **less predictable** under contention.

### MIG
- Dedicated hardware slices → **strong isolation and predictable performance**. 

### Important nuance: they can be combined
In virtualization stacks, you can combine MIG’s spatial partitioning with vGPU’s scheduling model to pack more VMs/users while keeping isolation boundaries.  

---

## 3) “Universal MIG” on Blackwell: graphics + compute partitioning

Historically, MIG was discussed mostly in data center compute contexts (A100/H100, CUDA workloads).
With **RTX PRO 6000 Blackwell Server Edition**, NVIDIA positions MIG as supporting both **AI + visual/graphics workloads**.

### RTX PRO 6000 Blackwell Server Edition highlights
- **96GB GDDR7** memory  
- NVIDIA states “mulfifold” performance gains vs L40S in several workloads (marketing claims; validate for your workload).  
- **Universal MIG**: product documentation states **up to four (4) fully isolated MIG instances** on this GPU. 

**Why only 4 here?** It’s product-specific: NVIDIA’s RTX PRO 6000 pages explicitly call out **4 instances** for that part, even though other GPUs support up to 7. 

---

## 4) Virtualization & management: bare metal vs hypervisor

### Bare metal (Linux / Kubernetes)
You can enable and manage MIG directly on the host and expose MIG devices to containers/pods using NVIDIA’s Kubernetes stack.

### Hypervisor (VMware / KVM)
If you’re assigning MIG-backed resources to VMs, NVIDIA positions this through **NVIDIA vGPU software** and MIG-backed vGPU configurations. 

A concrete VMware statement from NVIDIA docs:
- “Starting with vGPU 19.0, MIG-backed vGPU is supported on VMware vSphere 9.0…” 

---

## 5) Time-sliced vGPUs *within* a MIG slice (the “nested sharing” idea)

NVIDIA AI Enterprise documentation explicitly describes:
- Up to **4 MIG slices** on RTX PRO 6000 Blackwell Server Edition
- Within each MIG slice, **1 to 3 time-sliced vGPUs** (example: 8GB frame buffer each) can be created, enabling up to **12 VMs per physical GPU** in that described configuration.  

This is the practical interpretation of “time-slicing inside a MIG partition”:
- MIG gives hard isolation boundaries
- vGPU scheduling can increase density inside those boundaries 

---

## 6) Kubernetes: exposing MIG as schedulable resources

### The canonical components
- NVIDIA device plugin for Kubernetes exposes GPU/MIG resources to the scheduler. 
- NVIDIA docs describe the MIG enablement workflow for Kubernetes (drivers + container toolkit + plugin).
- NVIDIA’s own blog shows MIG devices can appear as schedulable resources (example: MIG devices counted as `nvidia.com/gpu` resources depending on configuration). 

### What you actually do in practice
1. Enable MIG mode + create MIG instances on the node
2. Deploy GPU Operator or device plugin stack
3. Schedule pods using the MIG resource types your cluster exposes (exact resource naming depends on your setup/operator mode)

References for starting points:
- MIG support in Kubernetes (NVIDIA docs):  [oai_citation:25‡NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/kubernetes/latest/index.html?utm_source=chatgpt.com)
- GPU Operator with MIG (MIG Manager):  [oai_citation:26‡NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html?utm_source=chatgpt.com)
- NVIDIA k8s device plugin repo:  [oai_citation:27‡GitHub](https://github.com/NVIDIA/k8s-device-plugin?utm_source=chatgpt.com)

---

## 7) Practical selection guide (MIG vs time-slicing vs both)

### Use MIG when
- you need predictable latency/throughput under multi-tenancy
- you run sustained workloads (inference, training, HPC-style jobs)
- you want failure/isolation boundaries between tenants

### Use time-slicing when
- workloads are bursty/spiky
- interactive graphics sessions need “good enough” performance without strict QoS
- you’re maximizing density and can tolerate variance

### Combine MIG + time-slicing (vGPU) when
- you want strict isolation between groups (departments/tenants)
- but still want high consolidation within each isolated slice 
---

## 8) Common mistakes (and what to do instead)

1) **Assuming “MIG always = 7 partitions.”**  
False. The max partition count is GPU-specific; RTX PRO 6000 Blackwell Server Edition explicitly states **up to 4**. 
2) **Using time-slicing expecting hard isolation.**  
Time-slicing helps utilization, but it’s not the same isolation model as MIG. If you need QoS, start with MIG.

3) **Treating “marketing speedups” as guaranteed.**  
NVIDIA’s blog claims up to ~5x gains vs L40S for some workloads, but your actual gains depend on model, batch size, precision, IO, and kernels. Benchmark your real stack.

---

## 9) Next hands-on steps (if you want to learn by doing)

### A) Bare metal MIG (single node)
- Enable MIG mode, create instances, run multiple containers pinned to separate MIG devices (then compare tail latency vs time-slicing).

### B) Kubernetes MIG
- Install GPU Operator with MIG support and schedule:
  - 1 pod per MIG slice
  - then mix “small inference pods” to validate isolation + utilization

### C) vSphere MIG-backed vGPU
- Use the NVIDIA vGPU VMware guide to configure MIG-backed vGPUs on vSphere 9.0+ (vGPU 19.0+).

---

![GPU SM](GPU1.jpg)
