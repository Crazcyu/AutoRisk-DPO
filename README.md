<div align="center">

![AutoRisk-DPO — detector-guided coarse-to-fine preference learning](hero.svg?v=20261214)

# AutoRisk-DPO
### From Hallucination Detection to Risk-Calibrated Mitigation

**Fan Liu<sup>1,2</sup> · Daojie Zhou<sup>1</sup> · Chuanyi Zhang<sup>1</sup> · Yi Xu<sup>1</sup> · Yuhui Zheng<sup>3,*</sup>**

¹ Hohai University  
² Key Laboratory of Water Big Data Technology of Ministry of Water Resources  
³ Nanjing University of Posts and Telecommunications  
Corresponding author: [Yuhui Zheng](mailto:zhengyh@vip.126.com)

**AAAI 2027 · Camera-ready**

[![Camera-ready paper](https://img.shields.io/badge/Paper-Camera--ready-6554c0?style=flat-square)](AutoRisk-DPO_AAAI2027_CameraReady.pdf)
[![Project page](https://img.shields.io/badge/Explore-Project_page-087f85?style=flat-square)](https://crazcyu.github.io/AutoRisk-DPO/)
![Code status](https://img.shields.io/badge/Code-In_preparation-c28a36?style=flat-square)

**Detect risk. Learn reliable preferences. Correct the hallucinated spans.**

[Method](#method) · [Results](#results) · [Analysis](#analysis) · [Environment](#environment-and-release) · [Citation](#citation) · [中文](README_zh-CN.md)

</div>

> [!NOTE]
> **Updated for the AAAI 2027 camera-ready manuscript.** The final PDF, all six paper figures, corrected metric definitions, and expanded experiment tables are available here. Implementation, training/evaluation scripts, preference data, and checkpoints remain in preparation.

## Overview

AutoRisk-DPO turns object-level hallucination risk into supervision for large vision-language models. A lightweight **Hybrid-Attention Hallucination Detector** supports both informative preference construction and targeted token-level correction. A **coarse-to-fine curriculum** first learns which responses are unreliable, then where and how strongly to correct them.

| LLaVA-1.5-7B highlight | Base | AutoRisk-DPO | Change |
| :--- | ---: | ---: | ---: |
| CHAIRs ↓ | 54.7% | **8.0%** | **85.4% relative reduction** |
| Set-level object precision ↑ | 73.92% | **95.54%** | **+21.62 percentage points** |
| HallusionBench aAcc. ↑ | 47.58% | **54.92%** | +7.34 percentage points |

*Paper-reported results: Tables 1 and 4. Set-level object precision follows PAS; it is not 1 − CHAIRi. All displayed results come from the manuscript, not new runs made during this update.*

[**Read the final camera-ready PDF**](AutoRisk-DPO_AAAI2027_CameraReady.pdf) · [Explore all five experiment tables](EXPERIMENTS.md) · [Download transcribed results](research-data.json)

## Method

![Camera-ready Figure 2: AutoRisk-DPO pipeline](pipeline.png?v=20261214)

*Figure 2 · Camera-ready, page 3. The detector and preference construction run offline; inference uses only the final model M₂.*

1. **Detect object-level risk.** Average attention over mention tokens and heads. The Hybrid representation concatenates visual, instruction, and preceding-text features across all 32 layers. COCO object annotations provide detector training labels.
2. **Build reliable preferences.** Compare candidates of compatible lengths, select the largest risk-gap pair per image, and use Otsu's rule to determine data-derived boundaries.
3. **Learn coarse preferences: M₀ → M₁.** Apply standard DPO to clear-gap pairs, with frozen reference **M₀**.
4. **Refine locally: M₁ → M₂.** Use frozen reference **M₁** and combine DPO with a penalty on detected hallucinated object spans. ECDF-based risk-gap ranks calibrate each pair's correction weight.

| Construction resource | Reported count |
| :--- | ---: |
| COCO train2014 construction images | 10,000 |
| Selected pairs after length filtering | 9,600 |
| Coarse preference pairs | 2,538 |
| Fine preference pairs | 4,320 |

*The coarse and fine sets are formed separately from the selected set. Their sizes should not be added as disjoint partitions. Each target LVLM requires its own construction pass.*

<details>
<summary><b>Motivation: retain the grounded details</b></summary>

![Camera-ready Figure 1: motivation](figure-1-motivation.png)

*Figure 1 · Page 1. Whole-response correction can suppress grounded objects along with hallucinated ones. Risk-guided local correction targets the responsible spans.*

</details>

<details>
<summary><b>Training settings from the final manuscript</b></summary>

| Stage / component | Camera-ready specification |
| :--- | :--- |
| Construction images | 10,000 COCO train2014 images |
| Candidate sampling | K = 3; temperature 0.8; top-p 0.9; maximum 512 new tokens; distinct reproducible seeds |
| Selected / coarse / fine pairs | 9,600 / 2,538 / 4,320; coarse and fine sets are formed separately from the selected set |
| Detector split | Image-disjoint 8k / 1k / 1k train / validation / test |
| Hybrid features | Average over mention tokens and heads; concatenate visual, instruction, and preceding-text attention features across all 32 layers |
| Coarse Preference Learning | Standard DPO; β = 0.3; learning rate 2 × 10⁻⁵; 2 epochs; LoRA rank 16; frozen reference **M₀** |
| Localized Hallucination Refinement | Initialize from M₁; frozen reference **M₁**; learning rate 2 × 10⁻⁶; 1 epoch |
| Span selection | Mention hallucination risk ≥ 0.5 |
| Adaptive weight | ECDF rank of each pair's risk gap, mean-normalized over the fine set |
| Inference | Final model M₂ only; detector and construction remain offline |

</details>

## Results

![Camera-ready results: CHAIRs across models and set-level precision](results.png?v=20261214)

### LLaVA-1.5-7B

| Method | CHAIRs ↓ | CHAIRi ↓ | AMBER Score ↑ | POPE Adv. ↑ | HallusionBench aAcc. ↑ | MMHal Hal. ↓ | MMBench ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base model | 54.7 | 16.3 | 84.3 | 80.49 | 47.58 | 0.65 | 74.2 |
| +RLHF | 45.3 | 14.0 | 85.7 | 81.43 | 48.65 | 0.61 | 74.1 |
| +RLHF-V | 44.6 | 12.5 | 86.2 | 82.10 | 50.94 | 0.58 | 74.4 |
| +CSR | 22.7 | 5.2 | 86.8 | 81.53 | 47.86 | 0.60 | 75.2 |
| +VCD | 59.0 | 17.5 | 85.1 | 78.92 | 47.65 | 0.59 | 74.3 |
| +POVID | 39.4 | 9.0 | 85.4 | 81.43 | 47.93 | 0.57 | 74.7 |
| +V-DPO | 19.3 | 4.8 | 88.0 | 82.37 | 52.03 | 0.57 | 74.8 |
| +HA-DPO | 45.9 | 14.4 | 84.8 | 82.21 | 49.12 | 0.58 | 74.5 |
| +AutoRisk-DPO | 8.0 | 1.8 | 92.0 | 83.47 | 54.92 | 0.42 | 75.1 |

*Selected metrics from camera-ready Table 1, including the added **RLHF-V** comparison. ↓ lower is better; ↑ higher is better. Table 1 rounds AutoRisk-DPO's CHAIRi to **1.8%**; the main text and Table 4 report **1.83%**. MMBench is 75.1, compared with CSR's 75.2.*

### Cross-architecture evaluation

| Model | Base CHAIRs ↓ | +RLHF-V | +AutoRisk-DPO | AMBER Score: base → ours ↑ |
| :--- | ---: | ---: | ---: | :---: |
| Qwen3-VL-8B | 56.6 | 48.2 | **18.2** | 91.8 → **94.9** |
| InternVL3.5-8B | 42.4 | 35.3 | **14.1** | 91.6 → **94.3** |

*Table 2. Model-specific construction is rerun on each architecture's outputs; these results do not mean one detector, dataset, or threshold is reused unchanged.*

**Metric notes.** Set-level precision is 95.54%; mention-level precision is 98.17% (1 − 1.83%). MMHal-Bench uses **GPT-4.1** for all compared methods, so its absolute scores should not be compared with scores from the original judge. [Full metrics and protocols →](EXPERIMENTS.md)

## Analysis

### Localized correction preserves useful objects

![Camera-ready Figure 6: qualitative comparison on COCO2014](figure-6-examples.png)

*Figure 6 · Page 7. AutoRisk-DPO removes the hallucinated bench/table while retaining the dog/blue bag omitted by Coarse Preference Learning. These are the paper's two qualitative examples.*

### What contributes to the result?

![Camera-ready Table 4: ablation summary](ablation.png)

The final manuscript adds controls for **span loss alone**, **reversed curriculum**, **continued DPO (w=0)**, **uniform weights (w=1)**, **gradient-matched fixed weights**, and **all-token masking**. AutoRisk-DPO reaches 8.0% CHAIRs and 95.54% set-level precision; the gradient-matched variant reaches 8.4% and the all-token variant 8.5% CHAIRs. See [complete Table 4](EXPERIMENTS.md#table-4--components-weighting-and-localization--page-6).

<details>
<summary><b>Detector quality, calibration, and risk distributions · Figures 3–5</b></summary>

![Camera-ready Figure 3: detector ROC and precision-recall curves](figure-3-detector.png)

*Figure 3 · Page 6. 33,303 aligned object mentions; Hybrid detector AUROC **0.883**, AP **0.670** (chance AP 0.243).*

![Camera-ready Figure 4: risk-gap reliability and weight calibration](figure-4-calibration.png)

*Figure 4 · Page 7. Predicted risk gaps follow annotated gaps; calibrated span weights increase with annotated risk gaps.*

![Camera-ready Figure 5: risk distributions](figure-5-risk.png)

*Figure 5 · Page 7. The span boundary is 0.5; Otsu's response-risk boundary τᵣ = 0.261 selects 2,538 coarse pairs, 26.4% of the selected set.*

</details>

**Length matching matters.** Without it, DPO reaches 1.8% CHAIRs but shortens average output length from 103.7 to 11.2. AutoRisk-DPO's length is 135.6, so CHAIR scores must be read together with detail preservation. [Table 5 →](EXPERIMENTS.md#table-5--length-matching--page-7)

## Environment and release

The author-provided `zdj` export records the LLaVA-1.5 installed environment. Its package versions are preserved in [environment.llava15.snapshot.yml](environment.llava15.snapshot.yml); the machine-specific prefix has been removed. See [ENVIRONMENT.md](ENVIRONMENT.md) for portability and validation notes.

| Recorded stack | Version |
| :--- | :--- |
| Python | 3.10.19 |
| PyTorch / torchvision / torchaudio | 2.4.0+cu121 / 0.19.0+cu121 / 2.4.0+cu121 |
| Transformers / Tokenizers | 5.1.0 / 0.22.2 |
| Accelerate / PEFT / TRL | 1.12.0 / 0.18.1 / 0.27.2 |
| FlashAttention / xFormers | 2.6.3 / 0.0.27 |

| Resource | Status |
| :--- | :--- |
| Camera-ready PDF, all paper figures, project page, bilingual documentation | Available |
| Transcribed tables and metric definitions | Available |
| LLaVA-1.5 environment snapshot | Available; clean installation not independently validated |
| Algorithm, training and evaluation scripts, preference construction | In preparation |
| Preference data, checkpoints, and code license | To be announced |

Follow **Watch → Custom → Releases** for implementation updates. Paper and release questions are welcome in [Issues](https://github.com/Crazcyu/AutoRisk-DPO/issues).

## Citation

```bibtex
@inproceedings{liu2027autoriskdpo,
  title     = {{AutoRisk-DPO}: From Hallucination Detection to Risk-Calibrated Mitigation},
  author    = {Liu, Fan and Zhou, Daojie and Zhang, Chuanyi and Xu, Yi and Zheng, Yuhui},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027},
  url       = {https://crazcyu.github.io/AutoRisk-DPO/AutoRisk-DPO_AAAI2027_CameraReady.pdf},
  note      = {AAAI 2027 camera-ready manuscript; proceedings metadata pending}
}
```

[paper.bib](paper.bib) · [CITATION.cff](CITATION.cff) · [Earlier OpenReview version](https://openreview.net/pdf?id=2iK94fCnoQ)

The primary paper link now points to the author-provided AAAI 2027 camera-ready PDF. Proceedings volume, pages, and DOI remain pending; no arXiv identifier is asserted.

## Acknowledgments

The manuscript acknowledges support from NSFC (62372155, 62302149), the Basic Research Program of Jiangsu (BK20250188), Jiangsu Hydraulic Research Institute (2025z065), the Qinghai Central Government Guided Local Science and Technology Development Fund (2026-GX-Z26), and China Postdoctoral Science Foundation (2025M771578).

This work builds on the models, DPO methods, and benchmark resources cited in the paper. Paper figures and COCO images retain their original rights; third-party software and data retain their own licenses. [Figure provenance](FIGURES.md) · [Camera-ready update notes](CHANGELOG.md)
