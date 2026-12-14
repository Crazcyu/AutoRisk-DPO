# LLaVA-1.5 environment record

This document accompanies `environment.llava15.snapshot.yml`, the author-provided installed-package snapshot for the LLaVA-1.5 experiments.

## Provenance

- Original command: `conda env export -n zdj > env_full.txt`.
- Original environment name: `zdj`.
- The YAML preserves the supplied Conda/Pip dependency entries and channels.
- Only the machine-specific `prefix` line has been removed, and explanatory comments added.
- It is a **full environment snapshot**, not a minimal requirements file or independently validated lockfile.
- No algorithm implementation, model weights, data, local credentials, or private machine path is included in this release.

## Recorded stack

| Package / component | Exported version |
| :--- | :--- |
| Python | 3.10.19 |
| PyTorch | 2.4.0+cu121 |
| torchvision | 0.19.0+cu121 |
| torchaudio | 2.4.0+cu121 |
| Transformers | 5.1.0 |
| Tokenizers | 0.22.2 |
| Accelerate | 1.12.0 |
| PEFT | 0.18.1 |
| TRL | 0.27.2 |
| FlashAttention | 2.6.3 |
| xFormers | 0.0.27 |
| NumPy | 1.24.3 |
| spaCy / en-core-web-sm | 3.8.11 / 3.8.0 |
| pycocotools | 2.0.11 |

These values are transcribed from the export; listing them does not certify mutual compatibility.

## Before treating this as an installation recipe

1. **System requirements are not fully captured.** Conda build strings indicate a Linux x86-64 environment. The GPU model, driver version, system CUDA toolkit, C/C++ compiler, and GPU memory requirement are not supplied. `+cu121` identifies the recorded PyTorch build, not the installed driver or local compiler version.
2. **Package sources may need explicit setup.** The export retains the original Tsinghua mirror channels. CUDA-tagged PyTorch wheels may need an appropriate official PyTorch package index; spaCy language-model packages may require their own distribution source. FlashAttention and xFormers must match the actual Python/PyTorch/CUDA toolchain. The export alone does not encode all installation steps.
3. **An export is an inventory, not a dependency resolution check.** It includes many tools beyond the core method and may reflect packages installed or changed over time. No clean resolver run, import check, GPU check, or end-to-end reproduction has been performed as part of preparing this repository.
4. **Project source metadata are incomplete.** The supplied export has no named LLaVA package entry and no source checkout commit. This does not prove the source was absent: it may have been used directly from a checkout. The exact LLaVA revision, attention-extraction changes, installation order, and runnable configurations must accompany the code release.
5. **Scope is LLaVA-1.5 only.** This export is not presented as a shared environment for Qwen3-VL-8B or InternVL3.5-8B.

For these reasons, a one-command installation is not advertised in this presentation release. A smaller, tested environment definition should be published after validating the released implementation in a fresh environment.

## Reproduction details to include with the implementation

- Exact source revisions and any local modifications.
- Confirmed GPU, operating system, driver, toolkit, and compiler versions.
- Tested installation order and model-language resource downloads.
- Detector training, preference construction, and stage-specific DPO configurations.
- Dataset acquisition instructions, splits, image IDs, prompts, and seeds.
- Checkpoint loading and benchmark commands, including judge settings.
- A clean-environment installation and a small end-to-end smoke run.

## 中文说明

本文件记录作者提供的 LLaVA-1.5 环境，而不是承诺可一键复现的安装教程。完整快照保留了原始版本与镜像 channel，仅移除机器专用路径。GPU/驱动/编译器信息、LLaVA 源码提交、注意力提取修改及干净安装验证仍需在代码发布时补充。请勿将此快照当作 Qwen3-VL 或 InternVL 的通用环境。

## Camera-ready protocol update

The camera-ready specifies frozen reference M₀ in the coarse stage and frozen reference M₁ in the fine stage. It also gives the 10,000-image construction set, 9,600 selected pairs, 2,538 coarse pairs, 4,320 fine pairs, and image-disjoint 8k/1k/1k detector split. See [EXPERIMENTS.md](EXPERIMENTS.md) for the complete reported settings. These manuscript additions do not change the supplied installed-package snapshot or establish a validated installation recipe.
