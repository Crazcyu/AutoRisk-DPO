# Camera-ready experiment record

Source: [AAAI 2027 camera-ready manuscript](AutoRisk-DPO_AAAI2027_CameraReady.pdf). This document and [research-data.json](research-data.json) transcribe the manuscript; they are not newly reproduced experiments or raw evaluation outputs.

## Reading the metrics

- ↓ lower is better; ↑ higher is better. Values retain the manuscript's printed precision and native metric scales.
- **CHAIRi rounding:** Table 1 prints AutoRisk-DPO as **1.8%**; the main-results text and Table 4 give **1.83%**.
- **Set-level object precision:** **73.92% → 95.54%**, a **21.62 percentage-point** increase. It follows PAS and has a different denominator from mention-level precision. For AutoRisk-DPO, mention-level precision is **1 − CHAIRi = 98.17%**.
- MMHal-Bench uses **GPT-4.1** for every method and target model. Absolute scores should not be compared directly with evaluations using the original judge.
- CHAIR uses fixed COCO2014 val500 image IDs and up to 512 new tokens. Other benchmarks follow their official datasets and evaluators with consistent settings across compared methods.

## Table 1 · LLaVA-1.5-7B · page 5

| Method | CHAIRs ↓ | CHAIRi ↓ | AMBER Acc. ↑ | AMBER F1 ↑ | AMBER CHAIR ↓ | AMBER Score ↑ | POPE Adv. ↑ | POPE Pop. ↑ | POPE Rand. ↑ | MMBench ↑ | HallusionBench aAcc. ↑ | MMHal Hal. ↓ | MMHal Score ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base model | 54.7 | 16.3 | 73.1 | 76.2 | 7.7 | 84.3 | 80.49 | 85.57 | 87.30 | 74.2 | 47.58 | 0.65 | 2.09 |
| +RLHF | 45.3 | 14.0 | 74.2 | 78.6 | 7.2 | 85.7 | 81.43 | 86.30 | 88.37 | 74.1 | 48.65 | 0.61 | 2.13 |
| +RLHF-V | 44.6 | 12.5 | 74.5 | 79.0 | 6.8 | 86.2 | 82.10 | 86.88 | 88.91 | 74.4 | 50.94 | 0.58 | 2.16 |
| +CSR | 22.7 | 5.2 | 74.1 | 77.4 | 3.9 | 86.8 | 81.53 | 86.68 | 88.43 | 75.2 | 47.86 | 0.60 | 2.15 |
| +VCD | 59.0 | 17.5 | 74.5 | 77.2 | 7.0 | 85.1 | 78.92 | 83.58 | 86.01 | 74.3 | 47.65 | 0.59 | 2.19 |
| +POVID | 39.4 | 9.0 | 73.2 | 76.4 | 5.7 | 85.4 | 81.43 | 86.57 | 88.32 | 74.7 | 47.93 | 0.57 | 2.23 |
| +V-DPO | 19.3 | 4.8 | 76.9 | 81.6 | 5.6 | 88.0 | 82.37 | 87.53 | 89.26 | 74.8 | 52.03 | 0.57 | 2.21 |
| +HA-DPO | 45.9 | 14.4 | 71.9 | 76.0 | 6.5 | 84.8 | 82.21 | 87.06 | 88.71 | 74.5 | 49.12 | 0.58 | 2.19 |
| +AutoRisk-DPO | 8.0 | 1.8 | 81.2 | 86.2 | 2.2 | 92.0 | 83.47 | 87.70 | 90.10 | 75.1 | 54.92 | 0.42 | 2.58 |

The camera-ready adds the RLHF-V baseline. AutoRisk-DPO has the best hallucination metrics among these methods; MMBench is **75.1**, while CSR obtains **75.2**.

## Table 2 · Cross-architecture evaluation · page 5

### Qwen3-VL-8B

| Method | CHAIRs ↓ | CHAIRi ↓ | AMBER Acc. ↑ | AMBER F1 ↑ | AMBER CHAIR ↓ | AMBER Score ↑ | POPE Adv. ↑ | POPE Pop. ↑ | POPE Rand. ↑ | MMBench ↑ | HallusionBench aAcc. ↑ | MMHal Hal. ↓ | MMHal Score ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base model | 56.6 | 10.2 | 88.8 | 91.5 | 7.9 | 91.8 | 86.93 | 89.20 | 92.27 | 87.1 | 72.98 | 0.31 | 4.68 |
| +RLHF-V | 48.2 | 8.9 | 89.3 | 91.8 | 7.6 | 92.1 | 87.05 | 89.26 | 93.01 | 86.7 | 75.38 | 0.29 | 4.78 |
| +AutoRisk-DPO | 18.2 | 3.8 | 91.4 | 93.2 | 3.5 | 94.9 | 88.25 | 91.19 | 94.56 | 88.0 | 79.84 | 0.20 | 4.86 |

### InternVL3.5-8B

| Method | CHAIRs ↓ | CHAIRi ↓ | AMBER Acc. ↑ | AMBER F1 ↑ | AMBER CHAIR ↓ | AMBER Score ↑ | POPE Adv. ↑ | POPE Pop. ↑ | POPE Rand. ↑ | MMBench ↑ | HallusionBench aAcc. ↑ | MMHal Hal. ↓ | MMHal Score ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base model | 42.4 | 10.3 | 88.1 | 90.8 | 7.7 | 91.6 | 85.57 | 88.27 | 91.40 | 85.5 | 70.42 | 0.31 | 3.93 |
| +RLHF-V | 35.3 | 8.7 | 88.7 | 91.0 | 7.5 | 91.8 | 85.74 | 88.39 | 92.33 | 85.0 | 73.87 | 0.30 | 4.13 |
| +AutoRisk-DPO | 14.1 | 4.0 | 90.7 | 92.0 | 3.4 | 94.3 | 87.93 | 90.35 | 93.47 | 86.9 | 77.68 | 0.22 | 4.19 |

Each model's detector-guided construction runs on its own outputs. These results do not imply sharing one detector, dataset, or numerical threshold across architectures.

## Table 3 · Candidate budget · page 6

| K | Valid coverage (%) | Informative coverage (%) | Mean risk gap | Relative cost |
| :--- | ---: | ---: | ---: | ---: |
| 2 | 82.5 | 20.0 | 0.21 | 0.67 |
| 3 | 96.0 | 26.4 | 0.28 | 1.00 |
| 4 | 96.8 | 27.2 | 0.30 | 1.33 |
| 5 | 97.4 | 27.8 | 0.31 | 1.67 |
| 6 | 97.9 | 28.4 | 0.32 | 2.00 |

K = 3 is selected from construction statistics without DPO retraining or held-out evaluation. Increasing K from 3 to 6 doubles the reported construction cost with smaller additional coverage gains.

## Table 4 · Components, weighting, and localization · page 6

| Method | CHAIRs ↓ | CHAIRi ↓ | Set-level precision ↑ | Length |
| :--- | ---: | ---: | ---: | ---: |
| Base | 54.7 | 16.32 | 73.92 | 103.7 |
| +Coarse | 9.6 | 2.84 | 87.65 | 120.6 |
| +Span loss only | 12.4 | 3.04 | 89.12 | 117.6 |
| +Coarse → span loss | 9.1 | 2.28 | 92.18 | 126.5 |
| +Fine | 9.0 | 2.14 | 89.73 | 122.5 |
| +Fine → Coarse | 8.7 | 2.06 | 93.86 | 134.2 |
| +Coarse → Fine (w=0) | 9.4 | 2.78 | 88.42 | 124.3 |
| +Coarse → Fine (w=1) | 8.8 | 2.31 | 91.64 | 132.9 |
| +Coarse → Fine (matched λg=0.94) | 8.4 | 2.05 | 93.42 | 133.7 |
| +Coarse → Fine (all-token) | 8.5 | 2.20 | 92.98 | 127.4 |
| AutoRisk-DPO | 8.0 | 1.83 | 95.54 | 135.6 |

- `w=0` retains the fine-stage DPO term and controls for continued response-level training.
- `w=1` tests a uniform localized penalty.
- Matched λg = 0.94 controls the **initial gradient magnitude** of the fixed-weight variant.
- All-token masking penalizes every rejected-response token instead of detected hallucinated spans.
- Reversing the curriculum gives 8.7% CHAIRs, versus 8.0% for AutoRisk-DPO.

## Table 5 · Length matching · page 7

| Method | CHAIRs ↓ | CHAIRi ↓ | Set-level precision ↑ | Length | Chosen length | Rejected length |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Base | 54.7 | 16.32 | 73.92 | 103.7 | — | — |
| +DPO (w/o length matching) | 1.8 | 1.34 | 98.64 | 11.2 | 72.10 | 94.88 |
| +Coarse | 9.6 | 2.84 | 87.65 | 120.6 | 91.66 | 93.03 |

Without length matching, the 1.8% CHAIRs result accompanies output length 11.2 versus 103.7 for the base model. It should be interpreted alongside the severe brevity shortcut, not as a directly preferable detailed-captioning result.

## Figure 3 · Detector quality · page 6

| Detector | AUROC ↑ | AP ↑ |
| :--- | ---: | ---: |
| PAS-L0 | 0.838 | 0.559 |
| ML-PAS | 0.853 | 0.597 |
| ML-PAS+Inst | 0.873 | 0.648 |
| Hybrid detector (ours) | 0.883 | 0.670 |

Evaluation covers 33,303 aligned object mentions. Chance AUROC is 0.500 and chance AP is 0.243. Original curves: [figure-3-detector.png](figure-3-detector.png).

## Reported training and construction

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

The manuscript reports two reruns of key experiments with fixed seeds differing by less than 0.1 percentage points. This is a paper-reported stability check, not a validation run performed for this repository update. The supplied environment snapshot is documented separately in [ENVIRONMENT.md](ENVIRONMENT.md).

## Provenance

The numeric strings in `research-data.json` preserve printed trailing zeros. The source PDF's SHA-256 is `178c16f702545aa3fe18b38b5bbbc73447ac671b146dcf5c4617607e1fc3a6d4`. No raw data points have been reconstructed from the scatter plots or density curves.
