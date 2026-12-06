<div align="center">

![AutoRisk-DPO](hero.svg)

# AutoRisk-DPO
### 从幻觉检测到风险校准的幻觉缓解

**Fan Liu · Daojie Zhou · Chuanyi Zhang · Yi Xu · Yuhui Zheng**

**AAAI 2027 已录用**

[论文 PDF](https://openreview.net/pdf?id=2iK94fCnoQ) · [项目主页](https://crazcyu.github.io/AutoRisk-DPO/) · [English](README.md) · [环境说明](ENVIRONMENT.md)

</div>

> [!IMPORTANT]
> 当前仓库提供论文展示、实验结果、引用信息与作者提供的 LLaVA-1.5 环境快照。**算法实现、训练/评测脚本、偏好数据和模型权重尚未发布**，正在整理中，暂不承诺发布日期。

## 核心思路

AutoRisk-DPO 将对象级幻觉风险转化为偏好学习信号，先学习**哪些完整回答不可靠**，再学习**哪些局部对象描述需要修正、修正多强**，从而缓解大型视觉语言模型中的对象幻觉，并保留有图像依据的细节。

| LLaVA-1.5-7B 指标 | 基础模型 | AutoRisk-DPO | 变化 |
| :--- | ---: | ---: | ---: |
| CHAIRs ↓ | 54.7% | **8.0%** | 相对下降 **85.4%** |
| CHAIRi ↓ | 16.3% | **1.83%** | 下降 14.47 个百分点 |
| 对象精确率 ↑ | 73.90% | **95.54%** | 提升 **21.64 个百分点** |

CHAIR 指标来自论文表 1，对象精确率来自表 4，均遵循固定的 COCO2014 val500 CHAIR 协议。这些数值来自论文，当前仓库尚未独立复现实验。

## 方法流程

![论文图 2：AutoRisk-DPO 完整流程](pipeline.png)

1. **混合注意力幻觉检测器**：融合图像、指令和已生成文本区域的注意力，为对象提及预测幻觉风险。检测器训练使用 COCO 对象标注。
2. **风险校准偏好构建**：控制候选回答的长度差异，选择风险差较大的偏好对，并通过 Otsu 方法从数据中计算筛选边界。
3. **粗粒度偏好学习**：使用风险差清晰的偏好对进行响应级 DPO 训练。
4. **局部幻觉细化**：在 DPO 目标之外，仅对高风险对象对应的 token 施加局部惩罚，并根据风险差的 ECDF 排名自适应调整权重。

检测器与数据构建位于离线训练阶段，推理时只需最终模型。每个目标模型都需要单独进行构建，不能将跨架构效果理解为直接复用同一个检测器或数据集。

## 结果展示

![跨架构 CHAIRs 结果与 LLaVA-1.5 对象精确率](results.png)

| 模型 | CHAIRs：基础模型 → AutoRisk-DPO | AMBER Score：基础模型 → AutoRisk-DPO |
| :--- | :---: | :---: |
| LLaVA-1.5-7B | 54.7 → **8.0** | 84.3 → **92.0** |
| Qwen3-VL-8B | 56.6 → **18.2** | 91.8 → **94.9** |
| InternVL3.5-8B | 42.4 → **14.1** | 91.6 → **94.3** |

完整对比与评测说明见 [英文 README](README.md#results) 和论文表 1、表 2。MMHal-Bench 使用 GPT-4.1 统一评测，不应将其绝对分数与使用原始评审模型的结果直接比较。

## 环境与发布进度

已提供 [LLaVA-1.5 完整环境快照](environment.llava15.snapshot.yml) 及 [环境说明](ENVIRONMENT.md)。快照来源为作者的 `conda env export -n zdj`，保留版本记录和 channel，移除了机器专用的 `prefix`。

它记录的是已有环境中的安装情况，**并非已验证可一键重建的最小依赖清单**。CUDA 驱动、系统工具链、LLaVA 源码版本及干净安装流程尚待随代码发布核验；也不能据此断言该环境适用于 Qwen3-VL 或 InternVL。

| 内容 | 状态 |
| :--- | :--- |
| 论文介绍、方法图、实验结果、引用信息 | 已发布 |
| 中英文说明和 LLaVA-1.5 环境快照 | 已发布 |
| 算法、数据构建、训练与评测代码 | 整理中 |
| 偏好数据、模型权重、代码许可证 | 后续公布 |

可通过仓库的 **Watch → Custom → Releases** 关注后续发布。论文或发布相关问题请提交至 [Issues](https://github.com/Crazcyu/AutoRisk-DPO/issues)。

## 引用

请使用 [paper.bib](paper.bib) 或仓库右侧的 **Cite this repository**。作者顺序与 AAAI 2027 录用信息由作者确认；尚未填入未发布的 DOI、页码或 arXiv 编号。
