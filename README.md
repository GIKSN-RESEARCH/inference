# inference

An LLM inference engine in Rust, built from GPU kernels up, in public. Part of [Open Build AI](https://www.giksn.com) by GIKSN Research.

> **Status: research phase.** There is no working engine yet. This repository holds the research, the designs and the plan. Code lands as each design is accepted.

## What it will be

- **Kernels** for matrix multiply, normalization, rotary embeddings, attention and sampling. Written first in CUDA C++, tested against a CPU reference, then ported to Rust-native kernels.
- **A model runtime** that loads safetensors weights and runs a transformer forward pass.
- **A paged KV cache** that hands out memory in fixed-size blocks.
- **A continuous-batching scheduler** that decides on every step which requests run together.
- **An OpenAI-compatible server** with streaming, metrics, health checks and graceful shutdown.
- **Tools around it:** a correctness suite that checks every layer against a reference implementation, a benchmark harness and a memory and cost calculator.

The first target is a single consumer GPU with 8 GB of memory.

## Layout

| Path | Contents |
| --- | --- |
| `research/` | Research notes, experiments and how to run them on Kaggle |
| `rfps/` | Design proposals and decisions |
| `crates/` | The engine, one crate per concern. Empty until designs are accepted |
| `docs/ROADMAP.md` | The planned order of work |

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and the pinned **Start here** issue. Most of the research work needs no GPU, and free Kaggle GPUs cover much of the rest.

## Licence

Dual licensed under MIT or Apache-2.0, at your option.
