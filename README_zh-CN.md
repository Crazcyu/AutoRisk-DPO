<div align="center">

![AutoRisk-DPO](hero.svg?v=20261214)

# AutoRisk-DPO
### 从幻觉检测到风险校准的幻觉缓解

**Fan Liu<sup>1,2</sup> · Daojie Zhou<sup>1</sup> · Chuanyi Zhang<sup>1</sup> · Yi Xu<sup>1</sup> · Yuhui Zheng<sup>3,*</sup>**

¹ Hohai University  
² Key Laboratory of Water Big Data Technology of Ministry of Water Resources  
³ Nanjing University of Posts and Telecommunications  
Corresponding author: [Yuhui Zheng](mailto:zhengyh@vip.126.com)

**AAAI 2027 · Camera-ready**

[最终版论文 PDF](AutoRisk-DPO_AAAI2027_CameraReady.pdf) · [项目主页](https://crazcyu.github.io/AutoRisk-DPO/) · [English](README.md) · [完整实验记录](EXPERIMENTS.md)

</div>

> [!NOTE]
> 已根据 AAAI 2027 Camera-ready 同步论文全文、全部六幅原图、实验表格与指标解释。算法实现、训练/评测脚本、偏好数据及模型权重仍在整理中。

## 核心思路

AutoRisk-DPO 用轻量级混合注意力检测器，将对象级幻觉风险贯穿于偏好对构建、错误片段定位和修正强度校准。训练先判断**哪些回答不可靠**，再学习**在哪些 token 上、以多大强度进行局部修正**。

| LLaVA-1.5-7B 指标 | 基础模型 | AutoRisk-DPO | 变化 |
| :--- | ---: | ---: | ---: |
| CHAIRs ↓ | 54.7% | **8.0%** | 相对下降 **85.4%** |
| 集合级对象精确率 ↑ | 73.92% | **95.54%** | 提升 **21.62 个百分点** |
| HallusionBench aAcc. ↑ | 47.58% | **54.92%** | 提升 7.34 个百分点 |

数值来自最终稿表 1、表 4，不代表本次仓库更新重新运行了实验。最终稿明确：**集合级对象精确率 95.54% 不等于 1 − CHAIRi**；后者是提及级精确率，为 98.17%。表 1 将 CHAIRi 四舍五入为 1.8%，正文与表 4 保留为 1.83%。

## 方法流程

![最终稿图 2：完整方法流程](pipeline.png?v=20261214)

1. **对象风险检测**：在对象 token 和注意力头上取平均，融合全部 32 层对图像、指令与已生成文本的注意力。COCO 对象标注提供检测器训练标签。
2. **风险校准偏好构建**：先约束回答长度差，再选择风险差最大的偏好对，通过 Otsu 方法从数据中确定边界。
3. **粗粒度偏好学习 M₀ → M₁**：使用清晰风险差的偏好对训练，冻结的参考模型为 **M₀**。
4. **局部幻觉细化 M₁ → M₂**：从 M₁ 初始化，冻结的参考模型为 **M₁**，将 DPO 与高风险对象片段上的惩罚结合，用风险差的 ECDF 排名自适应调整权重。

构建从 **10,000** 张 COCO train2014 图像得到 **9,600** 个筛选后的偏好对，分别形成 **2,538** 个粗粒度对与 **4,320** 个细粒度对；这两个集合并非互斥分区，数量不能直接相加。推理时仅使用最终模型 M₂，每个目标架构都需要单独完成构建。

## 实验与消融

| 模型 | CHAIRs：基础模型 → AutoRisk-DPO | AMBER Score：基础模型 → AutoRisk-DPO |
| :--- | :---: | :---: |
| LLaVA-1.5-7B | 54.7 → **8.0** | 84.3 → **92.0** |
| Qwen3-VL-8B | 56.6 → **18.2** | 91.8 → **94.9** |
| InternVL3.5-8B | 42.4 → **14.1** | 91.6 → **94.3** |

最终稿在 LLaVA-1.5 上新增 **RLHF-V** 基线，其 CHAIRs 为 44.6%。MMBench 需保留正确比较：AutoRisk-DPO 为 75.1，CSR 为 75.2。

![最终稿结果概览](results.png?v=20261214)

![最终稿图 6：去除错误对象并保留真实细节](figure-6-examples.png)

图 6 中，AutoRisk-DPO 去除了虚构的 bench/table，同时保留了粗粒度方法遗漏的 dog/blue bag。

![最终稿表 4：消融概览](ablation.png)

新增对照涵盖单独 span loss、反向训练顺序、继续 DPO（w=0）、固定权重（w=1）、初始梯度幅度匹配（λg=0.94）以及 all-token 惩罚。完整的五张表、检测器数值与协议见 [EXPERIMENTS.md](EXPERIMENTS.md)，机器可读转录见 [research-data.json](research-data.json)。

<details>
<summary><b>查看其余最终稿原图（图 1、图 3–5）</b></summary>

![图 1：研究动机](figure-1-motivation.png)

![图 3：检测器 ROC 与 PR 曲线](figure-3-detector.png)

![图 4：风险差可靠性与权重校准](figure-4-calibration.png)

![图 5：风险分布与偏好筛选](figure-5-risk.png)

</details>

**评测解释。** MMHal-Bench 对所有方法统一使用 GPT-4.1，不能将其绝对分数与原始评审模型的结果直接比较。不进行长度匹配的 DPO 虽达到 1.8% CHAIRs，但输出长度从 103.7 缩至 11.2，必须结合内容长度判断，不能将其视为更好的详细描述结果。

## 环境与发布状态

保留 [LLaVA-1.5 完整环境快照](environment.llava15.snapshot.yml) 和 [环境说明](ENVIRONMENT.md)。快照来源于作者的 `zdj` 环境，移除了机器专用路径；尚未完成干净安装验证，也不代表 Qwen3-VL 或 InternVL 的通用环境。

最终稿 PDF、六幅原图、中英文文档、交互主页和表格转录已提供；算法代码、数据构建脚本、评测脚本、权重与代码许可证后续发布。可通过 **Watch → Custom → Releases** 关注进度。

## 引用

请使用 [paper.bib](paper.bib) 或 GitHub 的 **Cite this repository**。主要论文入口已切换为本轮提供的 Camera-ready PDF；未填入尚未确认的会议卷号、页码、DOI 或 arXiv 编号。

## 致谢与图源

作者单位、通讯作者和资助信息以最终稿为准，详见论文首页和致谢部分。原图直接截取自作者提供的最终稿，未改写图中实验内容。参见 [图源记录](FIGURES.md) 与 [更新记录](CHANGELOG.md)。
