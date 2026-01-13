# Understanding CUDA Shared Memory (and Why It Matters)

Source video (Packt):
- http://www.youtube.com/watch?v=_CaiES6HsMg

Core NVIDIA references:
- CUDA C++ Programming Guide (shared memory + `__syncthreads()`): https://docs.nvidia.com/cuda/cuda-c-programming-guide/  [oai_citation:0‡NVIDIA Docs](https://docs.nvidia.com/cuda/cuda-c-programming-guide/?utm_source=chatgpt.com)
- Cooperative Groups sync semantics: https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cooperative-groups.html  [oai_citation:1‡NVIDIA Docs](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cooperative-groups.html?utm_source=chatgpt.com)
- NVIDIA blog: Using Shared Memory in CUDA C/C++: https://developer.nvidia.com/blog/using-shared-memory-cuda-cc/  [oai_citation:2‡NVIDIA Developer](https://developer.nvidia.com/blog/using-shared-memory-cuda-cc/?utm_source=chatgpt.com)
- NVIDIA blog: Efficient Matrix Transpose (tiling + padding to avoid bank conflicts): https://developer.nvidia.com/blog/efficient-matrix-transpose-cuda-cc/  [oai_citation:3‡NVIDIA Developer](https://developer.nvidia.com/blog/efficient-matrix-transpose-cuda-cc/?utm_source=chatgpt.com)
- Ampere tuning guide (shared memory per SM + carveout): https://docs.nvidia.com/cuda/ampere-tuning-guide/index.html  [oai_citation:4‡NVIDIA Docs](https://docs.nvidia.com/cuda/ampere-tuning-guide/index.html?utm_source=chatgpt.com)

---
Understanding CUDA Shared Memory and Why It Matters

Sources

Video (Packt):

http://www.youtube.com/watch?v=_CaiES6HsMg

Core references:
	•	CUDA C++ Programming Guide (shared memory, __shared__, __syncthreads()).  ￼
	•	Cooperative Groups sync semantics (cg::sync barrier guarantees).  ￼
	•	NVIDIA blog: Using Shared Memory in CUDA C/C++ (mechanics + bank conflicts).  ￼
	•	NVIDIA blog: Efficient Matrix Transpose (tiling + padding to avoid bank conflicts).  ￼
	•	Ampere tuning guide (A100 shared memory = 164 KB per SM; carveout/context).  ￼

⸻


1) What is CUDA shared memory?

Shared memory is a fast, programmer-managed memory region on each Streaming Multiprocessor (SM). It is:
	•	Shared by threads within the same thread block
	•	Allocated per block (each block gets its own instance)
	•	Used for staging/reordering data and enabling cooperation across threads in a block  ￼

Speed and role in performance

Shared memory is on-chip and typically much lower latency than global memory, making it a standard tool for performance optimization when you need reuse or rearrangement of data.  

Capacity (don’t memorize a single number)

Shared memory per SM depends on architecture and configuration. For example, A100 (SM 8.0) provides 164 KB shared memory per SM, and the max per-block shared memory can be very large (architecture-dependent).  ￼

⸻

2) The strided access problem (why shared memory helps)

The issue: strided global memory access breaks efficiency

Many kernels read data in one layout and write data in another layout. A classic case is matrix transpose:
	•	Reading rows can be coalesced
	•	Writing columns often becomes strided, causing inefficient global memory transactions

The fix: tile into shared memory, then write coalesced

The core pattern:
	1.	Load a tile from global memory into shared memory (coalesced)
	2.	Synchronize
	3.	Write the tile back in transposed order (coalesced)

NVIDIA’s matrix transpose walkthrough demonstrates how shared-memory tiling converts strided accesses into coalesced accesses.  ￼

⸻

3) How shared memory is used in CUDA code

A) Declare shared memory with __shared__

Inside a kernel:
	•	__shared__ variables are shared across threads in the block
	•	Each block has its own instance  ￼

Example tile declaration (transpose-style):

__shared__ float tile[TILE_DIM][TILE_DIM];

B) Synchronize before reading what others wrote

If threads cooperate through shared memory, use a block-level barrier so nobody reads partial/stale data.

Options:
	•	__syncthreads()  ￼
	•	cg::sync(thread_block) from Cooperative Groups (equivalent guarantees to __syncthreads() for the block)  ￼

Example:

__syncthreads();

Cooperative Groups equivalent:

#include <cooperative_groups.h>
namespace cg = cooperative_groups;

cg::thread_block tb = cg::this_thread_block();
cg::sync(tb);


⸻

4) A minimal transpose pattern (conceptual)

Naive transpose (often strided writes)

__global__ void transpose_naive(const float* in, float* out, int w, int h) {
  int x = blockIdx.x * blockDim.x + threadIdx.x;
  int y = blockIdx.y * blockDim.y + threadIdx.y;

  if (x < w && y < h) {
    // out is transposed: note the indexing
    out[x * h + y] = in[y * w + x];
  }
}

Tiled transpose using shared memory (coalescing-friendly)

template<int TILE_DIM>
__global__ void transpose_tiled(const float* in, float* out, int w, int h) {
  __shared__ float tile[TILE_DIM][TILE_DIM];

  int x = blockIdx.x * TILE_DIM + threadIdx.x;
  int y = blockIdx.y * TILE_DIM + threadIdx.y;

  // Coalesced read into shared
  if (x < w && y < h) {
    tile[threadIdx.y][threadIdx.x] = in[y * w + x];
  }
  __syncthreads();

  // Swap block indices for transpose write
  int ox = blockIdx.y * TILE_DIM + threadIdx.x;
  int oy = blockIdx.x * TILE_DIM + threadIdx.y;

  // Coalesced write from shared (transposed access)
  if (ox < h && oy < w) {
    out[oy * h + ox] = tile[threadIdx.x][threadIdx.y];
  }
}

This is the canonical structure NVIDIA uses to explain why shared memory makes transpose fast.  ￼

⸻

5) Performance pitfalls (and fixes)

A) Occupancy tradeoff

Shared memory is limited per SM. If your kernel uses too much shared memory per block, fewer blocks can run concurrently on an SM, which can reduce throughput if you need more parallelism to hide latency. This tradeoff is architecture-dependent.  ￼

B) Shared memory bank conflicts (the big transpose gotcha)

Shared memory is banked. If threads in a warp access different addresses that map to the same bank, accesses serialize → slower.

NVIDIA’s transpose article shows a worst-case scenario:
	•	A 32x32 shared tile can cause 32-way bank conflicts when reading columns
	•	A simple fix is padding the tile width by 1  ￼

The padding fix (TILE_DIM + 1)

__shared__ float tile[TILE_DIM][TILE_DIM + 1];

This is the standard “transpose padding trick” used to eliminate bank conflicts for the column access pattern.  ￼

⸻

6) Checklist: when to use shared memory

Use shared memory when you need:
	•	Data reuse (load once → compute many times)
	•	Reordering / layout transforms (transpose, swizzles)
	•	Block-level cooperation (reductions, histograms, tiled GEMM patterns)

Before claiming a speedup, confirm:
	•	Global accesses are actually coalesced after tiling  ￼
	•	Shared memory doesn’t crush occupancy (blocks/SM)  ￼
	•	Bank conflicts are eliminated (padding or different indexing)  ￼
	•	Synchronization is correct (__syncthreads() / cg::sync)  ￼

⸻

7) Suggested mini-lab (how to learn this for real)

Goal

Measure performance differences between:
	1.	Naive transpose
	2.	Tiled transpose
	3.	Tiled transpose + padding (TILE_DIM + 1)

What to measure
	•	Throughput (GB/s)
	•	Kernel time (ms)
	•	Shared memory bank conflict indicators (Nsight Compute metrics)
	•	Achieved occupancy / blocks per SM

Use NVIDIA’s transpose blog as the “gold standard” reference pattern.  ￼