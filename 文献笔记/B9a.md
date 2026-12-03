# B9a Denoising Diffusion Probabilistic Models (DDPM)

- 完整标题：Denoising Diffusion Probabilistic Models
- 作者：Jonathan Ho, Ajay Jain, Pieter Abbeel（UC Berkeley）
- 出处：NeurIPS 2020；arXiv:2006.11239v2
- 本地文件：B9a_DDPM_去噪扩散概率模型_NeurIPS2020.pdf
- 来源链接：https://arxiv.org/abs/2006.11239

## 一句话定位
扩散生成模型的奠基论文，定义 α_t/β_t 噪声调度、简化训练目标与反向采样过程，是本项目所有扩散类对照模型的**采样基础**。

## 核心方法（预填，待阅读修正）
- 前向过程：逐步加高斯噪声 q(x_t|x_{t−1})，由 β_t 调度；可用 ᾱ_t 直接采样任意步。
- 反向过程：学习 p_θ(x_{t−1}|x_t) 的均值/方差，等价于预测噪声 ε_θ。
- 训练目标：加权变分下界，最终采用简化的 L_simple = E||ε − ε_θ(x_t, t)||²（与去噪分数匹配/Langevin 动力学相关）。
- 采样：T 步迭代去噪；T 通常取 1000，是「慢」的根源。

## 数据集与指标
- CIFAR-10：Inception Score 9.46、FID 3.17（无对抗训练）。
- LSUN 256×256：样本质量与 ProgressiveGAN 相当。
- 代码：https://github.com/hojonathanho/diffusion（论文给出）。

## 与本项目的关系
提供**采样机制与噪声调度的理论语言**。本项目讨论「采样步数」时必须回到这里的 T 步反向过程；讨论「输入退化」时可视为在前向过程上叠加额外退化算子的对照。

## 本项目要检验的参数空白
- DDPM 的 T=1000 与少步采样（DDIM/flow matching）在本项目 pipeline 中的质量-耗时换算关系。
- 噪声调度（linear/cosine）与退化强度叠加时的相互作用（论文未涉及）。

## 阅读状态
- [ ] 摘要
- [ ] 方法
- [ ] 已记录可调参数