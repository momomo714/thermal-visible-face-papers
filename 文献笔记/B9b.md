# B9b Denoising Diffusion Implicit Models (DDIM)

- 完整标题：Denoising Diffusion Implicit Models
- 作者：Jiaming Song, Chenlin Meng, Stefano Ermon（Stanford University）
- 出处：ICLR 2021；arXiv:2010.02502v4（2022-10 修订，补充了与 ODE 的联系并修正证明笔误）
- 本地文件：B9b_DDIM_去噪扩散隐式模型_ICLR2021.pdf
- 来源链接：https://arxiv.org/abs/2010.02502

## 一句话定位
用非马尔可夫扩散过程把采样从「千步」压到「几十步」，并给出确定性采样与质量/算力权衡，是本项目「采样步数」实验的**理论依据**。

## 核心方法（预填，待阅读修正）
- 构造一族非马尔可夫前向过程，训练目标与 DDPM 相同，但反向过程可跳步采样（子序列 τ）。
- 反向过程方差可设为 0 → 确定性采样（隐式模型），同一初始噪声可复现结果，支持隐空间语义插值。
- 实测比 DDPM 快 10×–50×（wall-clock），质量随步数单调可控。

## 数据集与指标
- 生成质量（FID/IS，CIFAR-10、LSUN、CelebA 等）+ 采样耗时对比（具体数值待阅读核实）。

## 与本项目的关系
提供「步数↔质量/速度」权衡的形式化框架。本项目的「采样步数」维度如果用的是 FLUX 的 flow-matching Euler 采样，需要在方法章说明：DDIM 的结论是**类比依据**，不是严格等价（flow matching 的 time schedule 与 DDIM 的 η=0 采样不同）。

## 本项目要检验的参数空白
- 在 flow-matching（FLUX）骨干上，步数-质量曲线的拐点是否与 DDIM 报告的规律一致。
- 步数与路由强度（LoRA-MoE 每步重算路由）是否存在耦合——每步都重算路由意味着少步采样会显著改变路由的累积行为，这是本项目可做的原创观察点。

## 阅读状态
- [ ] 摘要
- [ ] 方法
- [ ] 已记录可调参数