# Benchmark

Performance and correctness benchmarks comparing the CPU-based `DiGi.Communication` scattering solver against the GPU-accelerated `DiGi.Communication.ComputeSharp` equivalent solver.

All benchmarks live as `[Fact]` tests in the `DiGi.Communication.xUnit` test project (`DiGi.Test/DiGi.Communication.xUnit/Facts/`), so they can be re-run and re-verified at any time.

---

## Test machine spec

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 9 9950X, 16 cores / 32 threads (`Environment.ProcessorCount = 32`) |
| GPU | NVIDIA GeForce RTX 5090 |
| RAM | 61.4 GB |
| OS | Windows 11 Pro (10.0.26200) |
| .NET SDK | 10.0.301 |
| Build config | Release (unless noted) |

Numbers are machine- and driver-specific — re-run the benchmarks on your own hardware before drawing conclusions for a different environment.

---

## CPU vs. GPU Scattering Solver Performance — `ScatteringSolver_CPU_vs_GPU_Comparison`

**File:** `Facts/ScatteringSolver.cs`

Benchmarks and compares the execution times of both solvers when calculating scattering profiles between a transmitter and a receiver antenna around a grid dome surface mesh of varying complexity.

### Methods compared
- **CPU (Optimized)** — `DiGi.Communication.Classes.ScatteringSolver.Solve()`
- **GPU (ComputeSharp)** — `DiGi.Communication.ComputeSharp.Classes.ScatteringSolver.Solve()`

### Workload & Description
The solvers calculate ray/segment visibility, ellipsoid generation, and face-face intersections across three delay points.
The dome surface mesh is scaled to sweep across multiple triangle counts: ~100, ~500, ~1000, and ~10000 triangles.
A warm-up run is performed before timing to exclude JIT compiler compilation and HLSL shader loading overhead.

### Results (Release Build)

| Triangles Count | CPU Solver (Optimized) | GPU Solver (ComputeSharp) | Speedup Ratio (GPU vs CPU) |
|---:|---:|---:|---:|
| **98** | 5.44 ms | 5.08 ms | 1.07x (GPU is 7% faster) |
| **512** | 4.83 ms | 6.81 ms | 0.71x (CPU is 41% faster) |
| **968** | 11.22 ms | 8.85 ms | 1.27x (GPU is 27% faster) |
| **10,082** | 136.37 ms | 79.38 ms | 1.72x (GPU is 72% faster) |

### Analysis
* **Low/Medium Complexity (< 1,000 triangles)**:
  - The optimized CPU solver performs exceptionally well due to pre-cached bounding box pruning, which eliminates over 95% of face-face and segment-face intersection checks.
  - At these scales, the CPU solver is comparable to or faster than the GPU because it avoids the GPU driver's command queue submission, buffer allocation/upload, and readback overhead.
* **High Complexity (10,000+ triangles)**:
  - As the geometry complexity scales, the massive parallel computing power of the GPU shines. The GPU solver outperforms the optimized CPU solver by 72% (79 ms vs 136 ms) since the thousands of intersection tests are executed concurrently on the shader cores.

---

## Adding a new benchmark

1. Add a `[Fact]` under `Facts/` in the repo's `*.xUnit` project, following the repo's test conventions (`partial class Facts`, XML `<summary>`, explicit types, warm-up-then-`Stopwatch`).
2. Expose the sweep size(s) as a single `const`/`static readonly` field at the top of the class so it can scale up for a stress run and down for fast everyday runs.
3. Warm up (small input) before timing to exclude JIT / shader-compilation cost.
4. Assert cross-implementation agreement (result values / counts) so timing covers equivalent work.
5. Run in **Release** to capture representative numbers; capture the current machine spec.
6. Add/refresh the `##` section: title + test name, file, fully-qualified methods, description, knobs, result table(s), analysis.
7. Commit and `git push origin HEAD` from the `<repo>.wiki` clone. Ensure `Home.md` links the page.
