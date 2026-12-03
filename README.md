# 热红外→可见光人脸翻译：论文与代码资源清单

> 项目：热红外到可见光人脸生成与评测系统（SRTP）
> 整理日期：2026-12-03
> 用途：线上会议分享 · 共 11 篇论文 + 8 个代码仓库 + 3 个数据集

## 本仓库内容

| 目录 | 内容 |
|------|------|
| `文献PDF/` | **11 篇论文全文 PDF**，按编号命名（A1.pdf、A2.pdf、A4.pdf、B6.pdf…），共 64 MB |
| `文献笔记/` | 11 篇论文的要点笔记（md），编号与开题报告引用一一对应 |
| 本 README | 论文清单、代码仓库、数据集、权重链接 |

**配套的平台代码仓库**（热红外→可见光生成与评测系统，Streamlit 实现）：
https://github.com/momomo714/thermal-visible-face-system

---

## 一、核心文献（3 篇）

| 编号 | 年份 | 作者 | 论文 | 发表 | 一句话要点 | 链接 |
|------|------|------|------|------|-----------|------|
| A1 | 2026 | Li 等 | Frequency Routing and Identity Conditioning for Thermal-to-Visible Face Translation（FreqID-Control） | arXiv 预印本 | 冻结 FLUX 主干，频率路由 LoRA-MoE + 独立跨光谱身份条件；本项目主对象 | [全文PDF](文献PDF/A1.pdf) · [arXiv:2610.17859](https://arxiv.org/abs/2610.17859) |
| A2 | 2026 | Xia 等 | MTVDiff: Multimodal Conditional Latent Diffusion for Enhanced Thermal-to-Visible Face Translation | ECCV 2026 | 双分支交叉注意力融合热红外+深度+文本三模态；多模态对照 | [全文PDF](文献PDF/A2.pdf) · [arXiv:2607.19886](https://arxiv.org/abs/2607.19886) · [会议页](https://eccv.eventhosts.cc/virtual/2026/poster/4826) |
| A4 | 2023 | Nair 等 | T2V-DDPM: Thermal to Visible Face Translation using Denoising Diffusion Probabilistic Models | IEEE FG 2023 | 首个用条件 DDPM 做热转可见光人脸，含面向任务的加速推理；本项目基线 | [全文PDF](文献PDF/A4.pdf) · [arXiv:2209.08814](https://arxiv.org/abs/2209.08814) |

## 二、其余文献（8 篇）

| 编号 | 年份 | 作者 | 论文 | 发表 | 一句话要点 | 链接 |
|------|------|------|------|------|-----------|------|
| B6 | 2022 | George 等 | Prepended Domain Transformer: Heterogeneous Face Recognition without Bells and Whistles | IEEE TIFS | 冻结 FR 模型前插轻量 PDT 块；随文发布主数据集 MCXFace | [全文PDF](文献PDF/B6.pdf) · [arXiv:2210.06529](https://arxiv.org/abs/2210.06529) |
| B7 | 2021 | Abdrakhmanova 等 | SpeakingFaces: A Large-Scale Multimodal Dataset of Voice Commands with Visual and Thermal Video Streams | Sensors | 142 人 3.8TB 严格对齐的热红外/可见光/音频数据集 | [全文PDF](文献PDF/B7.pdf) · [arXiv:2012.02961](https://arxiv.org/abs/2012.02961) |
| B8 | 2021 | Poster 等 | A Large-Scale, Time-Synchronized Visible and Thermal Face Dataset (ARL-VTF) | WACV 2021 | 395 人 54.9 万图，含官方 gallery/probe 协议，可作第三方泛化评测 | [全文PDF](文献PDF/B8.pdf) · [arXiv:2101.02637](https://arxiv.org/abs/2101.02637) |
| B9a | 2020 | Ho 等 | Denoising Diffusion Probabilistic Models (DDPM) | NeurIPS 2020 | 扩散模型奠基：前向加噪、反向去噪、简化训练目标；采样基础 | [全文PDF](文献PDF/B9a.pdf) · [arXiv:2006.11239](https://arxiv.org/abs/2006.11239) |
| B9b | 2021 | Song 等 | Denoising Diffusion Implicit Models (DDIM) | ICLR 2021 | 非马尔可夫跳步采样，千步压到几十步；采样步数实验依据 | [全文PDF](文献PDF/B9b.pdf) · [arXiv:2010.02502](https://arxiv.org/abs/2010.02502) |
| B10 | 2022 | Ho 等 | Classifier-Free Diffusion Guidance (CFG) | arXiv | 条件/无条件分数线性外推调节保真度与多样性；引导强度来源 | [全文PDF](文献PDF/B10.pdf) · [arXiv:2207.12598](https://arxiv.org/abs/2207.12598) |
| B11a | 2021 | Immidisetti 等 | Simultaneous Face Hallucination and Translation for Thermal to Visible Face Verification using Axial-GAN | IJCB 2021 | 低分辨率热红外直接生成高分辨率可见光；GAN 路线代表作 | [全文PDF](文献PDF/B11a.pdf) · [arXiv:2104.06534](https://arxiv.org/abs/2104.06534) |
| B12 | 2024 | Wang 等 | DiffX: Guide Your Layout to Cross-Modal Generative Modeling | arXiv | 模态共享潜空间 + 联合模态嵌入，覆盖 MCXFace，有公开代码 | [全文PDF](文献PDF/B12.pdf) · [arXiv:2407.15488](https://arxiv.org/abs/2407.15488) |

## 三、代码仓库（8 个）

| 用途 | 仓库 | 链接 |
|------|------|------|
| FreqID-Control 骨干（FLUX） | black-forest-labs/flux | https://github.com/black-forest-labs/flux |
| 基线模型（本项目已下载） | Nithin-GK/T2V-DDPM | https://github.com/Nithin-GK/T2V-DDPM |
| 数据集（本项目已下载） | IS2AI/SpeakingFaces | https://github.com/IS2AI/SpeakingFaces |
| 评测指标 LPIPS（本项目已下载） | richzhang/PerceptualSimilarity | https://github.com/richzhang/PerceptualSimilarity |
| 评测指标 torchmetrics（本项目已下载） | Lightning-AI/torchmetrics | https://github.com/Lightning-AI/torchmetrics |
| 跨模态生成（B12 配套） | zeyuwang-zju/DiffX | https://github.com/zeyuwang-zju/DiffX |
| 同类工作：身份保持热转可见光（MM 2024） | Jonyond-lin/DiffTV | https://github.com/Jonyond-lin/DiffTV |
| 同类工作：级联扩散 | ChocoLab-Q/IRCasDiff | https://github.com/ChocoLab-Q/IRCasDiff |
| 同类工作：多模态热转可见光（A2） | XZYuann/MTVDiff | https://github.com/XZYuann/MTVDiff |

## 四、数据集（3 个）

| 数据集 | 规模 | 获取方式 |
|--------|------|----------|
| MCXFace | 51 人，多通道，含 VIS-THERMAL 协议 | https://www.idiap.ch/en/scientific-research/data/mcxface |
| SpeakingFaces | 142 人，约 3.8TB，热/可见/音频严格对齐 | https://issai.nu.edu.kz/download-speaking-faces/ |
| ARL-VTF | 395 人，549,712 图，含官方 gallery/probe 协议 | 需签协议申请，见 [B8 论文](https://arxiv.org/abs/2101.02637) |

## 五、可下载的预训练权重

| 模型 | 权重 | 链接 |
|------|------|------|
| T2V-DDPM（THVIS） | 公开 | https://www.dropbox.com/sh/dimitdov2uvy785/AACu-pniISP89kkvBZvQfD7na?dl=0 |
| T2V-DDPM（ARL-VTF） | 公开 | https://www.dropbox.com/sh/6ur7cuml3vnuffg/AAAVm32o2N6eRZbuEzahchxOa?dl=0 |
| FreqID-Control（A1） | **未公开** |  |

## 六、说明

- 文献笔记（含每篇的核心方法、数据集指标、与本项目关系）见 `文献笔记/` 目录。
- 编号 A1/A2/A4/B6… 与项目开题报告的参考文献编号一一对应，方便汇报时引用。
- 关于 A1 权重：见 `权重仓库搜索记录与备用方案.md`（在原始项目目录），已做过全渠道检索，公开渠道确认无权重。
