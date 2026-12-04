---
layout: page
title: About Me
permalink: /about/
---

I'm Antonello Fratepietro. I build open-source systems that run large language models: inference engines, serving layers, and the coding agents on top of them.

The code is on [GitHub](https://github.com/antonellof). There are engines that run a model on one machine ([Frink](https://github.com/antonellof/frink), [Saetta](https://github.com/antonellof/saetta), [GGUFC](https://github.com/antonellof/ggufc)), layers that schedule and serve models across many ([Cognitora inference](https://github.com/antonellof/cognitora-inference), [GPUlayer](https://www.gpulayer.dev/), [PeerClaw](https://github.com/antonellof/peerclaw)), and the memory and tools around them ([MARS](https://github.com/antonellof/MARS), [gitgui](https://github.com/antonellof/gitgui)). Where I've written about a project, the post is linked under it.

If you're working on LLM inference or serving infrastructure, I'm glad to compare notes.

**Website:** [fratepietro.com](https://www.fratepietro.com) · [antonello.dev](https://www.antonello.dev) · **GitHub:** [@antonellof](https://github.com/antonellof) · **X.com:** [☁️ Hack the Cloud](https://x.com/hack_the_cloud)

## Projects

### Inference engines

Running a model on one machine, from a Mac to a bare-metal board.

- **[Frink](https://github.com/antonellof/frink)** [![Crates.io](https://img.shields.io/crates/v/frink-inference.svg)](https://crates.io/crates/frink-inference) - Pure-Rust GGUF inference engine: quantized CPU, Apple Metal and CUDA kernels, mixture-of-experts support, and an OpenAI-compatible server. Every speed claim is benchmarked head-to-head against llama.cpp on the same host and file. Write-ups: *[a Rust GGUF engine, measured against llama.cpp](/2026/frink-rust-gguf-inference-engine/)* and *[Frink on Metal, at parity with llama.cpp and past it](/2026/frink-metal-parity-llama-cpp/)*.

- **[Saetta](https://github.com/antonellof/saetta)** - Local coding models at lightning speed: an LLM inference engine for Apple Silicon in C and hand-written Metal, for any Mac from M1 with 32 GB of memory, tuned on an M5 Max. It runs Qwen3.8-Flash-Next and Qwen3.8-27B with LoRA adapters and imported GGUF fine-tunes, with MTP speculative decoding. One binary picks the model that fits the Mac, downloads it, serves OpenAI and Anthropic-compatible APIs, and starts Claude Code, pi or opencode against it. Site: *[saetta.dev](https://saetta.dev)*.

- **[GGUFC](https://github.com/antonellof/ggufc)** - Ahead-of-time compiler that turns one GGUF language model into self-contained C99 for one CPU: every shape a constant, one static memory block sized at compile time, no malloc and no runtime. The same output builds as a C library or as an arm64 kernel image that QEMU or stock U-Boot boots in place of Linux, with the model answering on the serial console. Every build is checked against a pinned llama.cpp. On SmolLM2-135M Q4_K_M it reaches the first token in 136 ms against llama.cpp's 258 ms, with 119 MB peak memory against 293 MB.

- **[Rondine](https://github.com/antonellof/rondine)** 🐦 - Hardware-aware local LLM launcher. Detects the machine, picks a model that fits, and applies tuned configs for Mac, NVIDIA GPUs and DGX Spark instead of leaving you to do flag archaeology. Write-up: *[Rondine: hardware-aware local LLM serving](/2026/rondine-hardware-aware-local-llm-launcher/)*.

### Serving and orchestration

Scheduling models and jobs across many GPUs and machines.

- **[Cognitora inference](https://github.com/antonellof/cognitora-inference)** - Open-source, datacenter-scale LLM orchestration above vLLM, SGLang, TensorRT-LLM, and llama.cpp: KV-aware routing, prefill/decode disaggregation, multi-tier KV cache, static Rust binaries for bare metal, Kubernetes, or cloud. Write-ups: *[the orchestrator](/2026/cognitora-inference-llm-orchestration/)* and *[admission control for distributed LLM inference](/2026/llm-admission-control-distributed-inference/)*.

- **[GPUlayer](https://github.com/antonellof/gpulayer)** [![PyPI](https://img.shields.io/pypi/v/gpulayer.svg)](https://pypi.org/project/gpulayer/) - One layer between your code and every GPU you can reach: your laptop, servers that join with `gpulayer join`, Kubernetes pools, or cloud VMs created per job. Runs commands, Python functions, multi-node PyTorch training and long-running services on one queue, verifies each worker's CUDA/MPS/MLX stack before placing work, explains why a job can't be placed, and exposes it all to coding agents (Claude Code, Pi, MCP). Docs: *[gpulayer.dev](https://www.gpulayer.dev/)*.

- **[PeerClaw](https://github.com/antonellof/peerclaw)** - Decentralized P2P AI agent network in a single static binary. BitTorrent shape applied to inference: peers share compute, agents earn and spend tokens for it.

### Memory and retrieval

Where models and agents keep what they know.

- **[MARS](https://github.com/antonellof/MARS)** (Memory for Autonomous Real-Time Systems) - GPU-resident memory store for real-time embodied AI, with episode scope, temporal decay and cross-modal traversal in one query call. Episode-scoped retrieval runs at about 0.2 ms p99 up to a million memories on one A100. Paper: *[MARS (Memory for Autonomous Real-Time Systems): Episode-Scoped GPU Retrieval for Real-Time Embodied AI](https://www.fratepietro.com/papers/MARS/main.pdf)* ([Zenodo DOI](https://doi.org/10.5281/zenodo.24622392)). Write-up: *[the post](/2026/mars-gpu-memory-realtime-ai/)*.

- **[VittoriaDB](https://github.com/antonellof/VittoriaDB)** - Zero-configuration embedded vector database with HNSW indexing, ACID storage, and REST API. Single Go binary for local AI development.

- **[DistX](https://github.com/antonellof/DistX)** [![Crates.io](https://img.shields.io/crates/v/distx.svg)](https://crates.io/crates/distx) - High-performance vector database written in Rust. Features HNSW indexing with SIMD optimizations, Qdrant-compatible REST API, and gRPC support.

### Tools for coding agents

What I use next to the agents every day.

- **[gitgui](https://github.com/antonellof/gitgui)** - A git GUI that runs inside the terminal, next to your coding agent. One Rust binary paints an iced interface as pixels into a cmux, Ghostty or kitty pane over the kitty graphics protocol, or opens a desktop window where the terminal has no graphics: commit graph, staging by file, hunk or line, a three-way conflict resolver, history rewriting, a built-in editor, draggable panes, and a socket so agents like Pi drive it. Write-up: *[gitgui: a real git GUI inside cmux, next to Pi](/2026/gitgui-terminal-git-gui-cmux-pi/)*.

- **[s0-cli](https://github.com/antonellof/s0-cli)** - LLM-driven CLI agent that finds security vulnerabilities and AI-slop patterns: stub auth, hallucinated imports, dummy crypto, prompt-injection sinks. Hybrid of classic scanners (semgrep, bandit, gitleaks, trivy) with LLM triage on top, plus a self-optimizing meta-harness loop. Write-up: *[the meta-harness that tunes its own scanner](/2026/s0-cli-meta-harness-security-scanner/)*.

### HPC

Scientific computing, built from source and measured.

- **[puglia-wind](https://github.com/antonellof/puglia-wind)** - Wind flow over real terrain in Puglia with OpenFOAM 2506. The HPC stack is built from source with Spack for three toolchains, GCC with OpenBLAS, AMD AOCC with AOCL (BLIS, libFLAME) and Intel oneAPI with MKL, with OpenFOAM itself on GCC and AOCC, both checked against a reference run (wind fields within 0.002 m/s RMS). STREAM and HPL as the node baseline (the solver is memory-bandwidth bound), MPI with scotch domain decomposition, and every run recorded with its compiler, libraries and package hashes. A terrain-following mesh from Copernicus elevation data, twelve wind directions weighted by ten years of ERA5, and a check against the 504 wind turbines in OpenStreetMap (the median turbine sits at percentile 94 of modelled wind). Interactive [3D viewer](https://www.fratepietro.com/puglia-wind/). Write-up: *[Can a CFD model find the wind farms?](/2026/wind-over-the-monti-dauni-openfoam/)*

## Stack

**AI & inference** · ![vLLM](https://img.shields.io/badge/vLLM-394260?style=flat) ![SGLang](https://img.shields.io/badge/SGLang-000000?style=flat) ![llama.cpp](https://img.shields.io/badge/llama.cpp-222222?style=flat) ![TensorRT--LLM](https://img.shields.io/badge/TensorRT--LLM-76B900?style=flat&logo=nvidia&logoColor=white) ![MLX](https://img.shields.io/badge/MLX-000000?style=flat&logo=apple&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white) ![Frink](https://img.shields.io/badge/Frink-b4400b?style=flat&logo=rust&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat&logo=qdrant&logoColor=white) ![HNSW](https://img.shields.io/badge/HNSW-222222?style=flat) ![FAISS](https://img.shields.io/badge/FAISS-0081FB?style=flat&logo=meta&logoColor=white) ![cuVS](https://img.shields.io/badge/cuVS-76B900?style=flat&logo=nvidia&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white) ![Anthropic](https://img.shields.io/badge/Anthropic-CC7856?style=flat&logo=anthropic&logoColor=white) ![OpenRouter](https://img.shields.io/badge/OpenRouter-00A67E?style=flat&logo=openrouter&logoColor=white)<br>
**GPU & accelerators** · ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white) ![ROCm](https://img.shields.io/badge/ROCm%2FHIP-ED1C24?style=flat&logo=amd&logoColor=white) ![Metal](https://img.shields.io/badge/Metal-000000?style=flat&logo=apple&logoColor=white) ![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-000000?style=flat&logo=apple&logoColor=white) ![NEON](https://img.shields.io/badge/ARM_NEON-0091BD?style=flat&logo=arm&logoColor=white) ![AVX2](https://img.shields.io/badge/AVX2-0071C5?style=flat&logo=intel&logoColor=white) ![SIMD](https://img.shields.io/badge/SIMD-222222?style=flat) ![GGUF](https://img.shields.io/badge/GGUF-222222?style=flat)<br>
**Languages** · ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)<br>
**Infra & DevOps** · ![Neovim](https://img.shields.io/badge/Neovim-57A143?style=flat&logo=neovim&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![gitgui](https://img.shields.io/badge/gitgui-1b1b1b?style=flat&logo=git&logoColor=89b4fa) ![cmux](https://img.shields.io/badge/cmux-000000?style=flat&logo=ghostty&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white) ![Containerd](https://img.shields.io/badge/Containerd-575757?style=flat&logo=containerd&logoColor=white) ![Firecracker](https://img.shields.io/badge/Firecracker-FC5C3C?style=flat&logo=firecracker&logoColor=white) ![Cosign](https://img.shields.io/badge/Cosign-262626?style=flat&logo=sigstore&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white) ![etcd](https://img.shields.io/badge/etcd-419EDA?style=flat&logo=etcd&logoColor=white)<br>
**Backend & data** · ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![Actix](https://img.shields.io/badge/Actix-000000?style=flat&logo=rust&logoColor=white) ![Tonic](https://img.shields.io/badge/Tonic_gRPC-000000?style=flat&logo=rust&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat&logo=grpc&logoColor=white) ![QUIC](https://img.shields.io/badge/QUIC-000000?style=flat) ![libp2p](https://img.shields.io/badge/libp2p-3423A6?style=flat&logo=ipfs&logoColor=white) ![BitTorrent](https://img.shields.io/badge/BitTorrent-000000?style=flat&logo=bittorrent&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white) ![RocksDB](https://img.shields.io/badge/RocksDB-F46800?style=flat&logo=rocksdb&logoColor=white)<br>
**Cloud** · ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=google-cloud&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white) ![Fly.io](https://img.shields.io/badge/Fly.io-8B5CF6?style=flat&logo=fly.io&logoColor=white)<br>
**HPC** · ![Spack](https://img.shields.io/badge/Spack-0F3A80?style=flat) ![OpenFOAM](https://img.shields.io/badge/OpenFOAM-1E5A8C?style=flat) ![AOCC/AOCL](https://img.shields.io/badge/AOCC%2FAOCL-ED1C24?style=flat&logo=amd&logoColor=white) ![oneAPI/MKL](https://img.shields.io/badge/oneAPI%2FMKL-0071C5?style=flat&logo=intel&logoColor=white) ![GCC](https://img.shields.io/badge/GCC-A42E2B?style=flat&logo=gnu&logoColor=white) ![MPI](https://img.shields.io/badge/Open_MPI-222222?style=flat) ![STREAM/HPL](https://img.shields.io/badge/STREAM%20%C2%B7%20HPL-555555?style=flat)<br>
**Security** · ![Semgrep](https://img.shields.io/badge/Semgrep-5C3DF8?style=flat&logo=semgrep&logoColor=white) ![Bandit](https://img.shields.io/badge/Bandit-3776AB?style=flat&logo=python&logoColor=white) ![Gitleaks](https://img.shields.io/badge/Gitleaks-F05032?style=flat&logo=git&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat&logo=aquasecurity&logoColor=white)<br>
**Web** · ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white) ![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white) ![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?style=flat&logo=react&logoColor=white)

## Certifications

**AMD** · [ROCm Certified Associate](https://www.credly.com/badges/8ee4b15f-9175-4ec6-bebb-b58ab8f7cc0c)<br>
**NVIDIA** · [AI Infrastructure & Operations](https://www.credly.com/badges/6de46f95-d048-4646-9a54-f6de5866fa9a) · [Agentic AI](https://www.credly.com/badges/2d4ed5da-67fb-4393-b642-5180690dee1d) · [Gen AI LLMs](https://www.credly.com/badges/46c43b3d-05cf-43b1-93fc-60cadd397416)<br>
**AWS** · [Generative AI Developer Professional](https://www.credly.com/badges/31db5b36-c987-417e-b676-2418a398011d) · [Solutions Architect Associate](https://www.credly.com/badges/1f26ed5f-b0f5-46c8-a188-3d3772db88a7)<br>
**Google Cloud** · [Professional Cloud Developer](https://www.credly.com/badges/44f0971b-68e9-4824-872f-337112075d48) · [Associate Cloud Engineer](https://www.credly.com/badges/661f42ba-ca24-4518-9072-a13eee964d90)<br>
**Databricks** · [credentials wallet](https://credentials.databricks.com/profile/antonellofratepietro/wallet)<br>
All badges on [Credly](https://www.credly.com/users/antonello-fratepietro/badges#credly).
