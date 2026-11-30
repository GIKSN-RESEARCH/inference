# RFP 0001: Engine architecture

- Status: Draft
- Author: @SiddharthManjul
- Created: 2026-11-27
- Discussion: (link to pull request)
- Decision: (filled in by a maintainer)

## Summary

The engine will be a Cargo workspace with one crate per concern. Its first target will be one consumer GPU with 8 GB of memory.

| Crate | Package | Planned responsibility |
| --- | --- | --- |
| `model` | `giksn-model` | Model configs, safetensors loading, tokenizer and the CPU reference forward pass |
| `kernels` | `giksn-kernels` | GPU kernels: CUDA C++ sources and their Rust-native ports |
| `gpu` | `giksn-gpu` | Device and stream management, memory allocation and safe launch wrappers |
| `engine` | `giksn-engine` | KV cache, scheduler, sequences and the request lifecycle |
| `server` | `giksn-server` | OpenAI-compatible HTTP API, streaming, metrics and health checks |
| `bench` | `giksn-bench` | Memory calculator, load generator and benchmark runner |

## Motivation

A shared design will define ownership of model execution, device resources and request scheduling before implementation begins. A CPU reference will let each GPU component be checked on its own.

## Design

### Request lifecycle

A request will arrive at the server and pass through tokenization. Its sequence will enter `waiting`. The engine will admit it when KV blocks are free, run prefill and decode, stream tokens and finish. A sequence that runs out of memory will move to `preempted`.

### Threads

The server will run on tokio. One dedicated thread will own the GPU and run the step loop. The server and GPU thread will communicate through channels.

### KV cache

The first cache will use contiguous memory. A later design will use pages of 16 tokens, block tables and reference counts. Property tests will check that allocation and release cannot leak blocks or free one twice.

### Scheduling

Continuous batching will admit requests by priority, then arrival time. Experiments will compare preemption by recompute with swap. Chunked prefill will share a per-step token budget with decode work.

### Kernels

The first kernels will use CUDA C++ through cudarc and will be tested against the CPU reference before being ported to cuTile Rust. Attention will have three versions: naive attention, fused prefill and paged decode.

### Sampling

Greedy sampling will come first to keep comparisons deterministic. Temperature, top-k, top-p, min-p and repetition penalty will follow.

### API

The server will expose `/v1/completions` and `/v1/chat/completions` with server-sent events. Prometheus metrics will report time to first token (TTFT), time per output token (TPOT), queue depth and KV usage.

## Alternatives

The first implementation will favor a contiguous cache and a single GPU thread to keep correctness checks small. Measurements will guide the later choice of paging details, preemption policy and Rust-native kernel support.

## How it will be verified

| Layer | Verification |
| --- | --- |
| CPU forward | Each layer will match outputs from a reference implementation within stated tolerances |
| Kernels | Every kernel will match the CPU version across boundary shapes and supported dtypes |
| Paged attention | Outputs will match contiguous attention for the same inputs |
| Scheduler | Deterministic and property tests will check that admitted work completes without request starvation |
| Server | OpenAI clients will complete ordinary and streaming requests without client changes |

## Open questions

- Which model will be the first target? See the target-model research issue.
- Is a 16-token KV block the right size?
- When will recompute beat swap for preemption?
- Will cuTile Rust be usable on the reference hardware?
