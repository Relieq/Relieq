# Hoàng Văn Nhân

AI & Data Science student at Hanoi University of Science and Technology (graduating 2027).
I like the layer between models and hardware: getting research code to build and run on new GPUs,
making on-device inference fast, and checking that low-level C code does what it claims.

📍 Hanoi, Vietnam · [LinkedIn](https://www.linkedin.com/in/hvnhan) · [Email](mailto:wtnbyz@gmail.com)

## Highlights

> The code for these lives in private or internal repositories. I'm happy to walk through it.

**CTRL 3D auto-labeling on Blackwell GPUs** · AI Intern, VinFast ADAS · Sep – Oct 2026
- Ported the CTRL pipeline (SST + ImmortalTracker) from PyTorch 1.8 / CUDA 11.1 to PyTorch 2.7 / CUDA 12.8
  so it runs on RTX 50xx (sm_120): built mmcv and the custom CUDA ops from source with C++17, replaced the
  removed THC API with ATen, and built the Waymo metric tools with Bazel.
- Fixed two silent failures: a model builder that grew the shared config on every build, so rebuilt models
  stopped matching their checkpoints, and a hard-coded 8-GPU device index that broke single-GPU runs.
- Reproduced the paper on 20 Waymo validation segments within 1 point of the authors
  (L1 mAP 0.862 / 0.893 / 0.917 for vehicle / pedestrian / cyclist).

**VIVI, an offline in-car voice assistant** · Team P-192, Vingroup AI20K Program at VinUniversity · Jul – Aug 2026
- Moved Qwen2.5-3B (4-bit) from CPU to GPU with llama.cpp's Vulkan backend: 9.3 → 63.0 tokens/s.
  With grammar-constrained output and prompt caching, the LLM fallback turn went from 11.2 s to 0.99 s.
- Served the reranker as GGUF Q8 on the GPU (p50 2.8 s → 333 ms), integrated offline Vietnamese speech
  recognition (sherpa-onnx) and Piper TTS, and built the confirmation flow for safety-sensitive commands.

**Interrupt-aware verification in CBMC** · Research Assistant, HUST × DENSO · 2025 – 2026
- Extended the CBMC bounded model checker (C/C++) to model interrupt interleavings, priority scheduling and
  RTOS task behaviour, with a pipeline that injects nondeterministic interrupt calls into multi-file C
  projects without manual source edits.

## Public projects

| Project | What it does | Stack |
|---|---|---|
| [fengshui-copilot](https://github.com/Relieq/fengshui-copilot) | Vietnamese RAG Q&A with a retrieve → grade → answer → rewrite graph, evaluated with Recall@k and MRR@k | LangGraph, Django, Supabase pgvector |
| [GAN-Application](https://github.com/Relieq/GAN-Application) | DCGAN and PGGAN trained from scratch; PGGAN served over FastAPI, DCGAN exported to ONNX to run offline in the app | PyTorch, ONNX, Flutter |
| [voice-of-student-mlops](https://github.com/Relieq/voice-of-student-mlops) | Canary deployment of a model service that rolls back automatically when error rate or p95 latency breaks its SLO | Docker, nginx, Gunicorn, Prometheus, Grafana |
| [kruskal-mst-visualizer](https://github.com/Relieq/kruskal-mst-visualizer) | Step-by-step Kruskal MST with DSU and DFS cycle detection ([live demo](https://kruskal-mst-visualizer.vercel.app/)) | TypeScript, Sigma.js |
| [Image-Retrieval](https://github.com/Relieq/Image-Retrieval) | Image search from pixel metrics (L1, L2, cosine) up to CLIP embeddings in a vector database | NumPy, Open-CLIP, ChromaDB |

## Tools I use

C · C++ · Python · Bash · Linux · CUDA toolchain · PyTorch · llama.cpp · Bazel · Docker · Git · LangGraph
