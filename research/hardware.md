# Reference hardware

Every published number names its hardware. These are the machines the project uses today.

| Name | GPU | Memory | Compute capability | Notes |
| --- | --- | --- | --- | --- |
| Maintainer laptop | NVIDIA RTX 5060 Laptop | 8 GB GDDR7 | 12.0 | Primary development and first target |
| Kaggle T4 | 2x NVIDIA T4 | 16 GB each | 7.5 | Free. Second architecture and multi-GPU tests. No bf16 tensor cores |
| Kaggle P100 | NVIDIA P100 | 16 GB | 6.0 | Free. Older architecture, no tensor cores |
| Kaggle TPU | TPU v5e-8 | 16 GB per chip | n/a | Free. Does not run CUDA. Research and reference runs only |

Peak bandwidth and compute will be measured with our own microbenchmarks rather than taken from spec sheets. Results go in `research/experiments/`.
