<<div align="center">

![AutoRisk-DPO — risk-calibrated hallucination mitigation](hero.svg?v=20261206)

<h1 align="center"><sup><img src="auto.png" alt="AutoRisk Logo" height="50" align="middle"></sup>&#8201;AutoRisk-DPO</h1>

### From Hallucination Detection to Risk-Calibrated Mitigation

**Fan Liu · Daojie Zhou · Chuanyi Zhang · Yi Xu · Yuhui Zheng**

**Accepted at AAAI 2027**

[![Paper](https://img.shields.io/badge/Paper-OpenReview-4f46e5?style=flat-square)](https://openreview.net/pdf?id=2iK94fCnoQ)
[![Project](https://img.shields.io/badge/Project-Page-0891b2?style=flat-square)](https://crazcyu.github.io/AutoRisk-DPO/)
![Status](https://img.shields.io/badge/Code-release_in_preparation-d97706?style=flat-square)
![Environment](https://img.shields.io/badge/Environment-LLaVA_1.5_snapshot-475569?style=flat-square)

**Teach a vision-language model which responses are unreliable, then where to correct them.**

[Overview](#overview) · [Method](#method) · [Results](#results) · [Environment](#environment) · [Citation](#citation) · [中文](README_zh-CN.md)

</div>

> [!IMPORTANT]
> This is the official project repository for AutoRisk DPO. The current version includes project presentations, paper report results, citation metadata, and environment snapshots of llava-1.5-7B. We will open-source the full codebase and related supporting resources in the near future.

## Overview

Large vision-language models can describe objects that are absent from an image. AutoRisk-DPO converts **detector-estimated hallucination risk** into preference-learning signals and follows a **coarse-to-fine curriculum** to reduce these errors while preserving grounded details.

| LLaVA-1.5-7B highlight | Base model | AutoRisk-DPO | Change |
| :--- | ---: | ---: | ---: |
| CHAIRs ↓ | 54.7% | **8.0%** | **85.4% relative reduction** |
| CHAIRi ↓ | 16.32% | **1.83%** | 14.49 percentage points lower |
| Set-level object precision ↑ | 73.92% | **95.54%** | **+21.62 percentage points** |

*CHAIRs: paper Table 1. Detailed CHAIRi and set-level object precision: Table 4 under the fixed COCO2014 val500 CHAIR protocol. Set-level precision follows PAS and differs from 1 − CHAIRi. These are paper-reported results, not new runs from this repository.*

## Method

![Original AutoRisk-DPO pipeline from Figure 2 of the paper](pipeline.png)

*Figure 2 from the paper. The detector and preference construction run offline; inference uses only the final model.*

1. **Estimate object-level risk.** A lightweight hybrid-attention detector combines attention to image, instruction, and preceding caption regions to score recognized object mentions.
2. **Construct informative preferences.** Compare captions of compatible lengths, choose the largest risk-gap pair per image, and use data-derived Otsu boundaries to form the coarse set.
3. **Learn response-level reliability.** Coarse Preference Learning applies standard DPO to pairs with a clear hallucination-risk gap.
4. **Refine hallucinated spans.** Localized Hallucination Refinement combines DPO with a span penalty on high-risk object tokens. ECDF-based risk-gap weights adapt the correction strength.

The detector uses **COCO object annotations** for training labels. Automated preference construction does not mean the entire pipeline is annotation-free. Each target architecture requires its own construction pass.

## Results

![CHAIRs comparison across three architectures and object precision on LLaVA-1.5-7B](results.png)

### Main results on LLaVA-1.5-7B

| Method | CHAIRs ↓ | CHAIRi ↓ | AMBER Score ↑ | POPE Adv. ↑ | HallusionBench aAcc. ↑ | MMHal Hal. ↓ | MMBench ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| LLaVA-1.5 | 54.7 | 16.3 | 84.3 | 80.49 | 47.58 | 0.65 | 74.2 |
| +RLHF | 45.3 | 14.0 | 85.7 | 81.43 | 48.65 | 0.61 | 74.1 |
| +RLHF-V | 44.6 | 12.5 | 86.2 | 82.10 | 50.94 | 0.58 | 74.4 |
| +CSR | 22.7 | 5.2 | 86.8 | 81.53 | 47.86 | 0.60 | **75.2** |
| +VCD | 59.0 | 17.5 | 85.1 | 78.92 | 47.65 | 0.59 | 74.3 |
| +POVID | 39.4 | 9.0 | 85.4 | 81.43 | 47.93 | 0.57 | 74.7 |
| +V-DPO | 19.3 | 4.8 | 88.0 | 82.37 | 52.03 | 0.57 | 74.8 |
| +HA-DPO | 45.9 | 14.4 | 84.8 | 82.21 | 49.12 | 0.58 | 74.5 |
| <strong>+<small>AutoRisk&#8209;DPO</small></strong> | **8.0** | **1.8** | **92.0** | **83.47** | **54.92** | **0.42** | 75.1 |

*Selected metrics from camera-ready Table 1, including the added RLHF-V baseline. Table 1 rounds AutoRisk-DPO's CHAIRi to 1.8%; the main text and Table 4 report 1.83%. ↓ lower is better; ↑ higher is better. MMHal-Bench uses GPT-4.1 as the judge for all methods in the paper; its absolute scores should not be compared directly with scores using the original judge.*

### Generalization across architectures

| Model | Method | CHAIRs ↓ | CHAIRi ↓ | AMBER Score ↑ | HallusionBench aAcc. ↑ |
| :--- | :--- | ---: | ---: | ---: | ---: |
| Qwen3-VL-8B | Base | 56.6 | 10.2 | 91.8 | 72.98 |
| Qwen3-VL-8B | +RLHF-V | 48.2 | 8.9 | 92.1 | 75.38 |
| Qwen3-VL-8B | **+AutoRisk-DPO** | **18.2** | **3.8** | **94.9** | **79.84** |
| InternVL3.5-8B | Base | 42.4 | 10.3 | 91.6 | 70.42 |
| InternVL3.5-8B | +RLHF-V | 35.3 | 8.7 | 91.8 | 73.87 |
| InternVL3.5-8B | **+AutoRisk-DPO** | **14.1** | **4.0** | **94.3** | **77.68** |

*Selected metrics from Table 2. Construction is rerun on each model's own outputs; transfer does not mean reusing one detector, dataset, or set of thresholds across architectures.*

<details>
<summary><b>Reported training settings</b></summary>

| Component | Setting in the paper |
| :--- | :--- |
| Candidate generation | K = 3; temperature 0.8; top-p 0.9; up to 512 new tokens |
| Coarse Preference Learning | DPO β = 0.3; learning rate 2 × 10⁻⁵; 2 epochs; LoRA rank 16 |
| Frozen reference policy | Coarse stage: initial model M₀; fine stage: coarse-trained model M₁ |
| Localized Hallucination Refinement | Learning rate 2 × 10⁻⁶; 1 epoch |
| High-risk mention boundary | Predicted hallucination probability ≥ 0.5 |
| Length/risk-gap boundaries | Computed from each model's construction data using Otsu's rule |
| Local correction weights | ECDF ranks of risk gaps, normalized over the fine set |

These settings summarize the manuscript. Complete runnable configurations will accompany the implementation.

</details>

## Environment

The supplied `zdj` Conda export records the authors' **LLaVA-1.5 environment**:

| Component | Recorded version |
| :--- | :--- |
| Python | 3.10.19 |
| PyTorch / torchvision / torchaudio | 2.4.0+cu121 / 0.19.0+cu121 / 2.4.0+cu121 |
| Transformers / Tokenizers | 5.1.0 / 0.22.2 |
| Accelerate / PEFT / TRL | 1.12.0 / 0.18.1 / 0.27.2 |
| FlashAttention / xFormers | 2.6.3 / 0.0.27 |

See **[ENVIRONMENT.md](ENVIRONMENT.md)** for provenance, portability notes, and the distinction between an installed-package snapshot and a validated installation recipe. The [full YAML snapshot](environment.llava15.snapshot.yml) preserves the exported package versions and channels, with the machine-specific `prefix` removed. It is not a minimal dependency list and has not been independently recreated here. Qwen3-VL and InternVL environments are not included.

## Release status

| Item | Status |
| :--- | :--- |
| Paper link, method overview, and result visualizations | Available |
| English / Chinese documentation | Available |
| LLaVA-1.5 installed-package snapshot | Available; clean installation not yet validated |
| Training and inference implementation | In preparation |
| Preference construction and data | In preparation |
| Evaluation scripts and runnable configurations | In preparation |
| Checkpoints and code license | To be announced with the implementation release |

Use GitHub **Watch → Custom → Releases** to follow future releases. For questions about the paper or release, please use [Issues](https://github.com/Crazcyu/AutoRisk-DPO/issues). Please do not attach credentials, private data, or large model files.

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{liu2027autoriskdpo,
  title     = {{AutoRisk-DPO}: From Hallucination Detection to Risk-Calibrated Mitigation},
  author    = {Liu, Fan and Zhou, Daojie and Zhang, Chuanyi and Xu, Yi and Zheng, Yuhui},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027},
  url       = {https://openreview.net/pdf?id=2iK94fCnoQ},
  note      = {Accepted; proceedings metadata to be updated}
}
```

[BibTeX file](paper.bib) · [Machine-readable citation](CITATION.cff)

Author order and AAAI 2027 acceptance are confirmed by the authors. The linked manuscript is the available OpenReview version. No arXiv identifier, DOI, page range, or proceedings volume is asserted here.

## Acknowledgments and scope

This work builds on LLaVA, Qwen3-VL, InternVL, DPO, and the evaluation resources discussed in the paper. Models, datasets, and third-party software retain their respective licenses. AutoRisk-DPO targets object hallucination; a COCO-trained detector may be less reliable outside that domain, and mitigation remains dependent on preference-data quality and coverage.
