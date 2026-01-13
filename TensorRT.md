# Learning NVIDIA TensorRT: High-Performance Inference

## References (kept only here)
- NVIDIA TensorRT overview (what it is / ecosystem):  [oai_citation:0‡NVIDIA Developer](https://developer.nvidia.com/tensorrt?utm_source=chatgpt.com)
- TensorRT Quick Start Guide (end-to-end flow):  [oai_citation:1‡NVIDIA Docs](https://docs.nvidia.com/deeplearning/tensorrt/latest/getting-started/quick-start-guide.html?utm_source=chatgpt.com)
- Command-line programs (`trtexec` purposes):  [oai_citation:2‡NVIDIA Docs](https://docs.nvidia.com/deeplearning/tensorrt/latest/reference/command-line-programs.html?utm_source=chatgpt.com)
- Performance best practices (`trtexec` benchmarking guidance):  [oai_citation:3‡NVIDIA Docs](https://docs.nvidia.com/deeplearning/tensorrt/latest/performance/best-practices.html?utm_source=chatgpt.com)
- Installing TensorRT (installation methods + requirements):  [oai_citation:4‡NVIDIA Docs](https://docs.nvidia.com/deeplearning/tensorrt/latest/installing-tensorrt/installing.html?utm_source=chatgpt.com)
- TensorRT documentation index (navigation hub):  [oai_citation:5‡NVIDIA Docs](https://docs.nvidia.com/deeplearning/tensorrt/latest/index.html?utm_source=chatgpt.com)

**Videos (as provided):**
- https://www.youtube.com/watch?v=UnIuMXGylfY
- https://www.youtube.com/watch?v=cWFOKWIDFJ4

---

![TensorRT](TensorRT.jpg)

## 1) What is TensorRT?

TensorRT is an SDK that:
- **optimizes trained models**, and
- provides a **runtime** to execute them efficiently on NVIDIA GPUs.

It is typically used **after training** (PyTorch/TensorFlow/etc.) when you need production-grade inference performance.

---

## 2) Why use TensorRT?

### Speed (latency / throughput)
TensorRT is designed for production inference and can improve latency/throughput depending on:
- model architecture (CNN / Transformer / etc.)
- batch size and shape regime (static vs dynamic)
- precision choice (FP16 / INT8)
- GPU generation and kernel availability

**Reality check:** speedups like “4–5×” can happen, but they are not guaranteed. Benchmark your exact model on your target GPU.

### Efficiency (memory + execution)
TensorRT can improve efficiency via optimized execution and memory planning, often reducing overhead compared to framework-only inference paths.

### Real-time readiness
TensorRT targets predictable inference performance for serving, streaming, and edge-style workloads.

---

## 3) Key optimizations (what TensorRT does under the hood)

TensorRT performance usually comes from combining multiple techniques:

### A) Layer / tensor fusion
Fuses compatible operations to reduce kernel launches and memory traffic.

### B) Kernel auto-selection (“tactics”)
During engine build, TensorRT evaluates multiple kernel implementations and selects fast tactics for your GPU and shape profile.

### C) Precision calibration / quantization (FP16 / INT8)
TensorRT supports reduced precision (commonly FP16 and INT8) to improve speed and reduce memory bandwidth pressure (use accuracy validation when changing precision).

### D) Memory planning
TensorRT plans execution and manages buffers efficiently, reusing memory where tensor lifetimes don’t overlap.

---

## 4) Typical workflow (Train → ONNX → Engine → Deploy)

### Step 1: Train (PyTorch / TensorFlow / etc.)
Train your model normally in your framework of choice.

### Step 2: Export to ONNX
Export to ONNX as a common interchange format. This keeps your serving path framework-agnostic.

### Step 3: Build a TensorRT engine (`.engine` / `.plan`)
Use TensorRT builder tooling to convert ONNX into a serialized engine optimized for your target environment.

Using `trtexec` (basic):
```bash
trtexec --onnx=model.onnx --saveEngine=model.engine

Dynamic shapes (example pattern):

trtexec --onnx=fcn-resnet101.onnx \
        --saveEngine=fcn-resnet101.engine \
        --optShapes=input:1x3x1026x1282

FP16 build/benchmark (example pattern):

trtexec --onnx=model.onnx \
        --saveEngine=model_fp16.engine \
        --fp16

Step 4: Deploy

Load the engine in your inference application and execute it via TensorRT runtime APIs.

⸻

5) trtexec in practice (the tool you’ll use constantly)

trtexec is useful for:
	1.	Benchmarking networks on random or user-provided input data
	2.	Generating serialized engines from models
	3.	Generating a serialized timing cache from the builder

Benchmark example:

trtexec --onnx=resnet50-v1-12.onnx \
        --shapes=data:4x3x224x224 \
        --fp16

Tips for trustworthy benchmarking:
	•	Run warmup iterations before measuring.
	•	Fix shapes and batch sizes for apples-to-apples comparisons.
	•	Decide whether you measure “engine-only” time or include host↔device transfers (and be consistent).

⸻

6) Implementation tips (what changes vs model.predict())

TensorRT is closer to “systems programming” than typical frameworks.

A typical inference loop looks like:
	1.	Deserialize engine
	2.	Create execution context
	3.	Allocate buffers on Host (CPU) and Device (GPU)
	4.	Copy input Host → Device
	5.	Execute
	6.	Copy output Device → Host

This is why many production stacks wrap TensorRT inside a higher-level serving framework—but the underlying model remains “bind buffers + enqueue”.

⸻

7) Installation notes (practical)

TensorRT requires:
	•	compatible NVIDIA GPU + driver
	•	compatible CUDA stack (varies by platform / packaging)
	•	TensorRT installed via one of the supported methods (packages, tar/zip, Python wheels, containers)

Common patterns:
	•	Containers for reproducible deployments
	•	System packages for managed servers
	•	Python wheels for Python-only prototyping

⸻

8) Engine portability (“hardware lock”) — what to assume by default

By default, treat TensorRT engines as deployment artifacts tied to:
	•	GPU architecture/features
	•	TensorRT version
	•	build settings (precision, tactics, shape profiles)

Practical rule:
	•	Rebuild engines per target environment (CI/CD) unless you intentionally use a compatibility strategy and validate it.

⸻

9) Performance example (how to report without misleading readers)

If a demo shows:
	•	PyTorch: ~9.1 ms
	•	TensorRT: ~3.3 ms
	•	~2.7× speedup

That’s a valid datapoint for that setup. The correct framing is:

“On this GPU, for this model, at these shapes/batch size and precision, TensorRT reduced latency.”

When publishing numbers, always include:
	•	GPU model + driver
	•	TensorRT version
	•	precision (FP32/FP16/INT8)
	•	batch size + input shapes
	•	whether H2D/D2H transfers are included
	•	warmup + iteration count
	•	the exact trtexec command or script

⸻

10) Quick checklist before you ship
	•	ONNX export is correct; outputs match framework baseline
	•	Engine built with intended precision (FP16/INT8 only after accuracy validation)
	•	Benchmarked with consistent methodology (trtexec, warmup, stable runs)
	•	Engine rebuilt per target GPU + TensorRT version (unless compatibility is validated)
	•	Monitoring in place for latency, throughput, GPU memory, and errors

