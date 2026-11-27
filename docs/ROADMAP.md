# Roadmap

All phases below are planned. There is no working engine yet.

## 1. Research

We will measure the hardware, choose the first target model, survey Rust CUDA bindings and generate golden reference outputs.

Exit criterion: A reviewed model note, bindings survey and reproducible measurements and reference outputs will be committed.

## 2. CPU reference

We will implement weight loading, tokenization, the forward pass and greedy decoding.

Exit criterion: A fixed prompt set will match reference tokens, per-layer values and logits within documented tolerances.

## 3. GPU forward

We will implement kernels one at a time and check each against the CPU reference.

Exit criterion: Every required kernel and a full forward pass will match CPU results on the reference GPU.

## 4. Serving core

We will add the KV cache, request scheduler and OpenAI-compatible server.

Exit criterion: Ordinary and streaming client requests will complete with bounded memory and pass lifecycle tests.

## 5. Paged memory and batching

We will add a paged KV cache, continuous batching and chunked prefill.

Exit criterion: Property tests will show no leaked or double-freed blocks, and concurrent request tests will match contiguous outputs.

## 6. Performance

We will evaluate quantization, CUDA graphs and speculative decoding.

Exit criterion: Reproducible before-and-after benchmarks will report latency, throughput and correctness for each retained optimisation.

## 7. Multi-GPU

We will design and implement execution across more than one GPU.

Exit criterion: A reproducible two-GPU run will match single-GPU outputs and report communication overhead and throughput.
