<div align="center">

![AutoRisk-DPO](hero.svg)

# AutoRisk-DPO
### 从幻觉检测到风险校准的幻觉缓解

**Fan Liu · Daojie Zhou · Chuanyi Zhang · Yi Xu · Yuhui Zheng**

**AAAI 2027 已录用**

[论文 PDF](https://openreview.net/pdf?id=2iK94fCnoQ) · [项目主页](https://crazcyu.github.io/AutoRisk-DPO/) · [English](README.md) · [环境说明](ENVIRONMENT.md)

</div>

> [!IMPORTANT]
> 当前仓库提供论文展示、实验结果、引用信息，以及 llava-1.5-7B 对应的环境快照。我们将在近期开源完整的代码库及相关配套资源。

## 核心思路

AutoRisk-DPO 将对象级幻觉风险转化为偏好学习信号，先学习**哪些完整回答不可靠**，再学习**哪些局部对象描述需要修正、修正多强**，从而缓解大型视觉语言模型中的对象幻觉，并保留有图像依据的细节。

| LLaVA-1.5-7B 指标 | 基础模型 | AutoRisk-DPO | 变化 |
| :--- | ---: | ---: | ---: |
| CHAIRs ↓ | 54.7% | **8.0%** | 相对下降 **85.4%** |
| CHAIRi ↓ | 16.32% | **1.83%** | 下降 14.49 个百分点 |
| 集合级对象精确率 ↑ | 73.92% | **95.54%** | 提升 **21.62 个百分点** |

CHAIRs 来自论文表 1；详细 CHAIRi 与集合级对象精确率来自表 4，均遵循固定的 COCO2014 val500 CHAIR 协议。表 1 将 AutoRisk-DPO 的 CHAIRi 四舍五入为 1.8%，正文与表 4 保留 1.83%。集合级精确率沿用 PAS 定义，不等于 1 − CHAIRi。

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

完整对比与评测说明见 [英文 README](README.md#results) 和论文表 1、表 2。最终稿在 LLaVA-1.5 对比中新增 RLHF-V，其 CHAIRs / CHAIRi 分别为 44.6% / 12.5%，AutoRisk-DPO 对应为 8.0% / 1.8%（表 1 舍入值）。MMHal-Bench 使用 GPT-4.1 统一评测，不应将其绝对分数与使用原始评审模型的结果直接比较。

## 环境与发布进度

已提供 [LLaVA-1.5 完整环境快照](environment.llava15.snapshot.yml) 及 [环境说明](ENVIRONMENT.md)。

它记录的是已有环境中的安装情况，**为：可一键重建的最小依赖清单**。CUDA 驱动、系统工具链、LLaVA 源码版本及干净安装流程可待代码发布时核验。

| 内容 | 状态 |
| :--- | :--- |
| 论文介绍、方法图、实验结果、引用信息 | 已发布 |
| 中英文说明和 LLaVA-1.5 环境快照 | 已发布 |
| 算法、数据构建、训练与评测代码 | 整理中 |
| 偏好数据、模型权重、代码许可证 | 后续公布 |

可通过仓库的 **Watch → Custom → Releases** 关注后续发布。论文或发布相关问题请提交至 [Issues](https://github.com/Crazcyu/AutoRisk-DPO/issues)。

## 引用

请使用 [paper.bib](paper.bib) 或仓库右侧的 **Cite this repository**。
