# Running research on Kaggle

Kaggle gives verified accounts free weekly time on GPUs and a TPU. The quota floats with demand and sessions have time limits, so save results as you go.

## Which accelerator

- **2x T4:** the default for anything CUDA. Use it for kernel tests on a second architecture, multi-GPU experiments and generating reference outputs.
- **P100:** when T4s are unavailable.
- **TPU v5e-8:** does not run CUDA, so it cannot run this engine's kernels. Use it only for research that is about TPUs, such as roofline comparisons.

## Setup

In notebook settings, turn **Internet** on (it requires a verified phone number) and pick the accelerator.

```python
!curl https://sh.rustup.rs -sSf | sh -s -- -y --profile minimal
import os
os.environ["PATH"] += ":/root/.cargo/bin"
!nvidia-smi
!git clone https://github.com/GIKSN-RESEARCH/inference
%cd inference
!cargo test --workspace
```

## Getting results into the repo

1. Write raw results to `results.json` and environment details to `env.txt` from inside the notebook.
2. Save a notebook version and copy its URL.
3. Download the notebook, results.json and env.txt into a new folder under `research/experiments/`.
4. Open a pull request. Link the notebook version in the experiment's README.

Clear notebook outputs that are larger than 1 MB before committing. Keep the raw data in `results.json` instead.
