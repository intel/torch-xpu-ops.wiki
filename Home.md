# torch-xpu-ops Wiki

> **Using PyTorch on Intel GPUs?** See [Getting Started on Intel GPU](https://docs.pytorch.org/docs/stable/notes/get_start_xpu.html). This wiki is for developing torch-xpu-ops itself.

Developer documentation for [intel/torch-xpu-ops](https://github.com/intel/torch-xpu-ops) — the SYCL/XPU ATen operator implementations consumed by PyTorch as a submodule.

New here? Start with the repo [README](https://github.com/intel/torch-xpu-ops/blob/main/README.md) and [CONTRIBUTING](https://github.com/intel/torch-xpu-ops/blob/main/CONTRIBUTING.md), then use the pages below.

## Build & Environment

| Page | What it covers |
|---|---|
| [Windows build cmd](Windows-build-cmd) | Windows `set` flags for a source build; oneAPI toolkit download; nightly XPU wheel install |

## Operator Development

| Page | What it covers |
|---|---|
| [Guide for XPU native functions registration using Codegen](Guide-for-XPU-native-functions-registration-using-Codegen) | Source/generated file layout, `native_functions.yaml` reference decls, adding and modifying kernels, `yaml/xpu_functions.yaml` registration |
| [Best Practice in development](Best-Practice-in-development) | `rebase` over `merge`; mixed Python/C++ debugging in VS Code over remote SSH (`DEBUG=1`, `BUILD_SEPARATE_OPS=ON`, ptrace_scope fix) |

## Performance

| Page | What it covers |
|---|---|
| [Guide for operator level performance debugging](Guide-for-operator-level-performance-debugging) | Setting up torchvision/torchaudio, Triton for XPU, and pytorch/benchmark from source |

## Status & Coverage

| Page | What it covers |
|---|---|
| [ATen Operator Coverage Report](ATen-Operator-Coverage-Report) | Running `tools/check_ops.py` to report XPU ATen op coverage and gaps (basic / sparse / sparse_csr / nested_tensor) |

## Automation & Agentic Workflows

| Page | What it covers |
|---|---|
| [torchxpubot User Guide](torchxpubot-User-Guide) | Bot commands on PRs and issues (`fix`, `review`, `item=`, `run=`), runner limits, rules before triggering a fix, end-to-end worked examples |
| [Agentic Skills User Guide](Agentic-Skills-User-Guide) | OpenCode setup, repo/`gh` permissions, and the skills for nightly CI triage, single-issue UT fixes, roofline perf analysis, and operator alignment |

## Elsewhere

- [Issues](https://github.com/intel/torch-xpu-ops/issues) · [Pull requests](https://github.com/intel/torch-xpu-ops/pulls) · [Discussions](https://github.com/intel/torch-xpu-ops/discussions)
- [AGENTS.md](https://github.com/intel/torch-xpu-ops/blob/main/AGENTS.md) — in-repo instructions for coding agents

---
When adding a page, put it under one of the sections above and keep the one-line description in the table.
