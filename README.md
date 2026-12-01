# Hi3D 1024 on AMD Radeon RX 6800

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

### Overview

This experiment investigates whether Hi3D v1.0, with its NVIDIA/CUDA-oriented dependencies, can run locally on an AMD Radeon RX 6800. The official learned weights were retained. Experimental PyTorch replacements were used for sparse convolutions and attention, together with a CPU voxelizer. No paid API or external generation service was used.

### Environment and approach

- AMD Radeon RX 6800 (16 GB VRAM), Windows.
- Existing PyTorch ROCm environment, as recorded in the experimental reports.
- ZLUDA was also used according to my recollection; its exact version and role in these runs remain unverified.
- Sparse submanifold convolutions and exact attention computed in bounded blocks.
- CPU voxelization and local mesh repair.
- Isolated environment, offline inference, no changes to existing installations.
- Independent watchdog, two CPU threads, low process priority, 14 GiB process RAM ceiling and at least 8 GiB available system RAM; 6 GiB PyTorch GPU allocator ceiling for the 1024 tests.

### Initial 512 experiment

The full image-and-initial-mesh refinement pipeline completed on a simple cube: DINOv2/CLIP conditioning, voxelization, official transformer, VAE decoding, FlexiCubes and OBJ/GLB export. The transformer contained 1,805,497,888 parameters. The initial smoke test used only two scheduler steps and 56 effective support points.

- Total process time: 52.66 s.
- PyTorch peak allocated/reserved GPU memory: 3.63/3.87 GiB.
- Peak process RAM: 7.68 GiB.
- Output: 3,201 vertices, 6,398 triangles, watertight according to Trimesh.

### 1024 benchmarks

Official `transformer_1024`, direct `refine_voxels` pass, structure resolution 128, 25 steps, seed 261026. The input was a vase mesh and its reference image.

| Support budget | Effective points | Supervised generation time (s) | Peak PyTorch reserved VRAM (GiB) | Repaired triangles | Silhouette IoU (two views) |
|---:|---:|---:|---:|---:|---:|
| 3072 | 2756 | 155.78 | 3.990 | 389288 | 0.98657 / 0.98632 |
| 4096 | 3708 | 160.28 | 4.066 | 503352 | 0.98132 / 0.98001 |
| 5120 | 4748 | 180.62 | 4.125 | 635436 | 0.97718 / 0.97877 |
| 6144 | 5312 | 226.71* | — | 705806 | 0.988806 / 0.988578 |
| 8192 | 7892 | 283.92 | 4.391 | 1000006 | 0.977151 / 0.979799 |

*6144: sum of initial process and resumed decoding, excluding repair and comparison. The resumed decoder alone reserved 1.328 GiB. At 5120 the watchdog stopped the process during shutdown after export; exported files were checked and repaired on CPU. Other timings also exclude separate CPU repair and comparison.

The 6144 support budget produced the best measured silhouette agreement. The 8192 run produced 500,005 vertices and 1,000,006 triangles after repair, but worse silhouette agreement. Peak allocated VRAM was 3.871 GiB and peak process RAM was 9.017 GiB in that run.

### Limitations and reproducibility

- Nominal 1024 resolution is not equivalent to a full standard 1024 pipeline: support was reduced relative to the standard 90,000-point budget, and the complete 512-to-1024 chain was not validated.
- Hi3D v1.0 refines an existing mesh conditioned on an image; this is not image-only 3D generation.
- Silhouette IoU measures two views, not overall 3D quality. Watertightness and consistent orientation were checked after repair, but printability and self-intersections were not certified.
- PyTorch memory counters exclude additional driver/context memory. Desktop responsiveness was not measured.
- No NVIDIA performance or numerical parity claim is made for the full pipeline. Training was not tested.
- Exact dependency versions, logs, source modifications and output meshes are not included in this initial report. This is a documented experimental result, not a reproducible installation guide or an official Hi3D release.

Potential supporting files for a future release: `amd_reference.py`, `cpu_voxel.py`, `test_complete.py`, `test_decode.py`, `supervise_decode.py`, `Objet-execution.log`, `Objet-resultats.json`, `Supervision-objet.json`, and the OBJ/GLB outputs. Upstream licenses and notices must be retained if source code is published.
