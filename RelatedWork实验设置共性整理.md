# Related Work 实验设置共性整理

来源文件：

`02_Literature/文献整理/文献整理汇总表.xlsx`

读取范围：

1. `RelatedWork2.1`
2. `RelatedWork2.2-A`
3. `RelatedWork2.2-B`
4. `RelatedWork2.3`
5. `RelatedWork2.4`

本文档用于服务后续 Experiments 部分设计，重点回答三个问题：

1. 相关工作通常选哪些方法作为对比基准。
2. 相关工作通常在哪些数据集上评估。
3. 相关工作通常用哪些指标评价方法好坏。

说明：本文档基于现有 AI 文献整理表归纳而来，适合作为实验设计草案参考；正式写论文前，具体 baseline、数据划分、指标定义和数值应回到原论文或官方代码进一步核验。

## 1. 总体结论

从当前 Related Work 文献整理看，自动驾驶 4D 动态场景重建、新视角合成和 Gaussian densification 相关工作在实验设置上有比较明显的共性。

第一，**PSNR / SSIM / LPIPS 是几乎所有新视角合成工作的核心三件套**。无论是 NeRF-based、3DGS-based、driving reconstruction，还是 feed-forward reconstruction，大多数论文都以这三项作为图像质量主指标。

第二，**Waymo Open Dataset 和 KITTI / KITTI-360 是出现最频繁的自动驾驶数据集**。Waymo 常用于多相机、LiDAR、动态目标和大规模驾驶场景评估；KITTI / KITTI-360 常用于与早期 NeRF、3DGS、street-view synthesis 方法对齐。

第三，**主流 baseline 通常按方法家族分组**，而不是只挑同一小方向的方法。常见分组包括：

1. 基础 NeRF / 3DGS 表示方法。
2. 自动驾驶 NeRF / neural rendering 方法。
3. 自动驾驶 3DGS / 4DGS per-scene optimization 方法。
4. 前馈式泛化 3D / 4D reconstruction 方法。
5. 生成式 street-view / world-model 方法。
6. 几何先验、LiDAR-camera fusion 和 densification 方法。

第四，**真正系统评估 off-trajectory novel views 的工作仍然有限**。多数论文主要报告 recorded / near-trajectory held-out views 上的 PSNR、SSIM 和 LPIPS；只有少数工作单独关注侧向移动、偏移视角、动态区域或无真实参考的新视角质量。这正好可以作为本文实验部分的差异化重点。

第五，**动态目标、几何合理性、时序稳定性和效率指标常被提到，但量化方式不统一**。例如 Street Gaussians 使用动态区域 PSNR*，BezierGS 使用 Dyn-PSNR，MTGS 使用 DINOv2 feature similarity，部分工作报告 FPS、训练时间或高斯数量。本文如果能把 off-trajectory、dynamic-region、geometry、temporal consistency 和 efficiency 组织成统一协议，会比只报 PSNR / SSIM / LPIPS 更有说服力。

## 2. 高频数据集

根据当前汇总表最后一列的出现频率，实验数据集大致分为以下几类。

| 数据集 | 当前出现情况 | 常见用途 | 对本文实验的启示 |
|---|---:|---|---|
| Waymo Open Dataset | 最高频 | 自动驾驶动态场景重建、多相机 NVS、LiDAR / 3D box 约束、dynamic-region evaluation | 应作为主实验数据集优先考虑。适合支撑 closed-loop driving simulation、multi-camera 和 dynamic actors。 |
| KITTI / KITTI Tracking | 高频 | 早期 street-view / driving reconstruction、NeRF / 3DGS baseline 对齐 | 适合作为与经典方法对齐的补充数据集。 |
| KITTI-360 | 中高频 | street-view synthesis、生成式先验微调和测试、大规模城市序列 | 适合用于 street-view / off-trajectory qualitative comparison。 |
| nuScenes | 高频 | surround-view driving scene reconstruction、LiDAR-camera fusion、closed-loop simulation 背景 | 如果方法支持多相机环视，应作为第二主数据集或泛化验证。 |
| PandaSet | 中频 | 4D reconstruction、AutoSplat、Flux4D 等 driving reconstruction 工作 | 可作为补充验证或跨数据集泛化。 |
| Argoverse 2 | 中频 | feed-forward / unsupervised 4D reconstruction、场景流估计 | 适合泛化或 scene flow / geometry 相关评估。 |
| Waymo-NOTR / NOTR | 中频 | challenging dynamic scenes，包括 high-speed、exposure mismatch、night / rainy 等 | 适合强调动态和复杂条件下的稳定性。 |
| nuPlan | 少量但相关 | 多遍历、路线外推、closed-loop / trajectory-level evaluation | 与 off-trajectory 和多遍历外推高度相关，后续可重点核验是否适合本文。 |
| CARLA | 少量 | zero-shot transfer、可控仿真、可生成轨迹外 GT | 若需要真实 off-trajectory GT，可考虑用 CARLA 做补充实验。 |
| RealEstate10K / ACID | 少量 | 通用 feed-forward NVS，不是 driving 主任务 | 只适合作为 feed-forward 3D 背景，不建议作为本文主实验。 |
| Mip-NeRF360 / Tanks&Temples / Deep Blending / Blender / D-NeRF / Plenoptic Video | 背景类 | 通用 NVS、静态或动态 NeRF / 3DGS 基础评估 | 可用于基础方法背景，不应抢占自动驾驶主实验位置。 |

## 3. 常见 Baseline 家族

### 3.1 基础表示与通用 NVS baseline

这些方法常用于说明基础表示能力和渲染质量，不是本文最核心的直接竞品。

| 家族 | 代表方法 | 常见用途 |
|---|---|---|
| 原始 NeRF / fast NeRF | NeRF, Instant-NGP, Mip-NeRF, Mip-NeRF360, NeRF-W, Point-NeRF, Zip-NeRF | 作为 neural rendering 基础 baseline，主要用于图像质量对比。 |
| 原始 3DGS | 3DGS | 几乎所有 Gaussian 相关工作的基础 baseline。 |
| 动态 NeRF / dynamic NVS | D-NeRF, HyperNeRF, TiNeuVox, K-Planes, HexPlane, NSFF | 用于 4DGS、DeformableGS、dynamic reconstruction 对比。 |

### 3.2 自动驾驶 NeRF / neural rendering baseline

这些是 driving scene reconstruction 的传统强对比对象。

| 家族 | 代表方法 | 常见用途 |
|---|---|---|
| 早期 driving neural rendering | NSG, MARS, S-NeRF, StreetSurf, SUDS, EmerNeRF, NeuRAD | 支撑自动驾驶场景重建和仿真主线。 |
| 静动分解 / instance-aware 方法 | NSG, MARS, EmerNeRF, SUDS, NeuRAD | 用于对比动态目标、实例级控制和场景分解能力。 |

### 3.3 自动驾驶 3DGS / 4DGS per-scene optimization baseline

这是本文最核心的 baseline 池。

| 家族 | 代表方法 | 常见用途 |
|---|---|---|
| 动态 Gaussian 基础 | 4DGS, DeformableGS, PVG | 对比动态高斯表示、时序形变和动态场景渲染。 |
| driving Gaussian reconstruction | DrivingGaussian, Street Gaussians, OmniRe, DeSiRe-GS, S3Gaussian, AutoSplat | 与本文 per-scene optimized 4DGS 路线最接近。 |
| 近期 dynamic / instance-aware driving GS | DIAL-GS, DriveSplat, IDSplat, MTGS, Flux4D, BezierGS | 可作为最新相关工作或补充 baseline，需核验代码和数据划分可用性。 |

### 3.4 Feed-forward / generalizable reconstruction baseline

这些方法主要用于回应“为什么不用前馈大模型”的路线对比。

| 家族 | 代表方法 | 常见用途 |
|---|---|---|
| 通用几何基础模型 | DUSt3R, MASt3R, MV-DUSt3R+, Fast3R, VGGT, MapAnything | 用于说明前馈几何能力和 metric geometry prior。 |
| 通用 feed-forward 3DGS | pixelSplat, MVSplat, DepthSplat, AnySplat | 用于连接 feed-forward reconstruction 与 Gaussian representation。 |
| driving-specific feed-forward | STORM, DGGT, ReconDrive, StreetForward, DynamicVGGT, DrivingForward, UniSplat, ADGaussian, SpectralSplat | 与本文路线选择最相关，可作为效率和泛化路线的对比对象。 |

### 3.5 生成式先验 / street-view synthesis baseline

这些方法用于支撑 generative priors 对轨迹外补全的价值和风险。

| 家族 | 代表方法 | 常见用途 |
|---|---|---|
| 生成式 street-view / pseudo-view | SGD, StreetCrafter | 与本文 weak pseudo-GT 和 off-trajectory generation 最直接相关。 |
| driving world model / video generation | DriveDreamer, DriveDreamer2, DriveDreamer4D, MagicDrive, MagicDrive3D, UniSim | 可用于说明生成式先验和 novel-trajectory generation，但不一定适合作为 reconstruction baseline。 |
| 通用 image / video generation | Stable Diffusion / Latent Diffusion, Flow Matching, DiT, ViewCrafter, SpatialCrafter, ReconX | 主要作为背景或组件引用，不宜作为本文主 baseline。 |

### 3.6 几何先验、LiDAR-camera fusion 和 densification baseline

这些方法可用于本文 targeted Gaussian spawning、filtering 和 geometry prior 的消融或相关对比。

| 家族 | 代表方法 | 常见用途 |
|---|---|---|
| Gaussian densification 改进 | AbsGS, DensifyBeforehand, SparseGS, MCGS, FSGS | 支撑“标准密化在盲区缺少梯度来源”的动机。 |
| depth / LiDAR guided GS | DepthSplat, ADGaussian, TCLC-GS, Li-GS, AutoSplat | 与本文 depth / LiDAR / box guided spawning 直接相关。 |
| reference-free quality | CLIP-IQA, MUSIQ, LPIPS | 可作为 filtering 或 no-reference evaluation 的工具背景。 |

## 4. 常见评价指标

### 4.1 图像新视角合成质量

这是所有论文最共同的指标组。

| 指标 | 趋势 | 用途 |
|---|---|---|
| PSNR | 越高越好 | 像素级重建质量，几乎所有 NVS 工作都报告。 |
| SSIM | 越高越好 | 结构相似性，常与 PSNR 一起报告。 |
| LPIPS | 越低越好 | 感知质量，能补充 PSNR 对纹理和感知差异不敏感的问题。 |

建议：本文主表必须包含 `PSNR / SSIM / LPIPS`，并分别报告 near-trajectory held-out views 和 off-trajectory views。如果 off-trajectory 没有真实 GT，需要单独说明该组指标如何获得。

### 4.2 动态区域和实例级质量

部分 driving GS 工作开始单独评价动态目标区域。

| 指标 / 做法 | 出现来源 | 用途 |
|---|---|---|
| PSNR* | Street Gaussians 等 | 在 moving-object / dynamic region 上单独计算 PSNR。 |
| Dyn-PSNR | BezierGS 等 | 在 3D bounding boxes 投影到 2D 后的动态区域中计算质量。 |
| mask-based PSNR / SSIM / LPIPS | 可由 3D boxes、semantic masks 或 instance masks 构造 | 适合本文强调车辆、行人和遮挡区域的重建质量。 |

建议：本文应报告至少一组 dynamic-region metrics。否则方法对动态目标和闭环仿真的优势难以和普通 NVS 区分。

### 4.3 生成式和无参考质量

对于没有真实参考图像的轨迹外视角，传统 PSNR / SSIM / LPIPS 不一定可用。

| 指标 / 信号 | 用途 |
|---|---|
| FID | AutoSplat 等用于侧向移动或生成质量评估；适合评估分布级视觉真实性。 |
| FVD | 更适合视频生成和 temporal realism；当前汇总表中不高频，但若本文评估 novel-view videos，可考虑加入。 |
| CLIP-IQA / MUSIQ | reference-free image quality，可用于 pseudo-GT filtering 或无参考质量分析。 |
| semantic confidence | 判断道路、车辆、边界等语义结构是否合理。 |

建议：无参考指标更适合作为 `Pseudo-GT filtering` 或 qualitative support，不宜替代有 GT 时的 PSNR / SSIM / LPIPS。

### 4.4 几何质量

当前 Related Work 中几何指标没有图像指标统一，但本文方法有 depth / LiDAR / box guided spawning，因此应主动补充几何评价。

| 指标 / 信号 | 用途 |
|---|---|
| rendered depth vs. LiDAR residual | 评价深度和绝对尺度是否合理。 |
| depth RMSE / AbsRel / SqRel | 如果有 dense 或 pseudo dense depth，可用于深度误差。 |
| Chamfer / point-to-plane distance | 如果能从重建结果或 LiDAR 点云构造几何对齐评估，可用于 3D 几何质量。 |
| 3D box consistency / object depth consistency | 适合动态目标和 targeted spawning 区域。 |
| occlusion / unobserved mask metrics | 可验证本文对盲区和遮挡区域的收益。 |

建议：本文至少应报告 `LiDAR depth residual` 或 `depth error`，否则 targeted Gaussian spawning 的几何价值只靠图像质量不够充分。

### 4.5 时序稳定性

很多论文在动机中提到 flicker，但量化指标不统一。本文若主打 4D 动态场景和生成式 pseudo-GT 吸收，应补充 temporal metrics。

| 指标 / 做法 | 用途 |
|---|---|
| temporal LPIPS / temporal perceptual difference | 衡量相邻帧感知变化是否稳定。 |
| warping error | 用光流、scene flow 或动态目标轨迹对齐后计算前后帧误差。 |
| flicker score | 统计相邻帧颜色或特征变化的异常波动。 |
| scene flow EPE | 如果有场景流 GT 或可估计参考，可用于动态几何一致性。 |

建议：本文至少加入一个 temporal consistency 指标或视频定性对比，否则“减少跨帧闪烁”的 claim 支撑不足。

### 4.6 效率和资源开销

3DGS / feed-forward 相关工作普遍重视效率。

| 指标 | 用途 |
|---|---|
| FPS | 渲染速度，3DGS 系工作高频报告。 |
| training time | per-scene optimization 成本，本文单卡约束下很重要。 |
| inference time | feed-forward baseline 常用。 |
| GPU memory | 单卡消费级部署可行性需要报告。 |
| number of Gaussians | densification / spawning 方法必须报告，防止质量提升来自无约束增加 primitives。 |
| second-stage optimization time | 本文二阶段管线的额外成本。 |

建议：本文应同时报告渲染 FPS、训练时间、显存和高斯数量，尤其要证明 targeted spawning 不是简单全局加密。

## 5. 按 Related Work 小节归纳的实验共性

| Related Work 小节 | 常见对比方法 | 常见数据集 | 常见指标 | 对本文实验的启示 |
|---|---|---|---|---|
| 2.1 4D Dynamic Scene Reconstruction for Autonomous Driving | NSG, MARS, SUDS, EmerNeRF, NeuRAD, DrivingGaussian, Street Gaussians, OmniRe, PVG, DeformableGS, S3Gaussian, DeSiRe-GS, AutoSplat | Waymo, KITTI, KITTI-360, nuScenes, PandaSet, NOTR | PSNR, SSIM, LPIPS, FPS, dynamic-region PSNR | 主实验必须覆盖 driving-specific per-scene methods，不能只对比通用 3DGS。 |
| 2.2 Feed-forward Generalizable 3D Models vs. Per-scene Optimization | DUSt3R, MASt3R, VGGT, DepthSplat, MVSplat, STORM, DGGT, ReconDrive, StreetForward, UniSplat, ADGaussian | Waymo, nuScenes, Argoverse2, CARLA, KITTI Tracking, RealEstate10K / ACID | PSNR, SSIM, LPIPS, depth error, inference time | 需要把 feed-forward 方法作为效率 / 泛化路线对照，但要明确它们与本文任务设定不同。 |
| 2.3 Generative Priors and Spatio-Temporal Consistency | SGD, StreetCrafter, DriveDreamer4D, UniSim, NeuRAD, ViewCrafter, Zip-NeRF, MARS | KITTI, KITTI-360, Waymo, nuScenes | PSNR, SSIM, LPIPS, FID, qualitative video | 生成式 baseline 应重点看 off-trajectory 和 temporal stability，而不只是单帧图像质量。 |
| 2.4 Pseudo-GT Filtering and Gaussian Densification | 3DGS, AbsGS, DepthSplat, ADGaussian, AutoSplat, TCLC-GS, DensifyBeforehand, SparseGS, MCGS | Waymo, nuScenes, KITTI, PandaSet, self-collected RGB-LiDAR scenes | PSNR, SSIM, LPIPS, depth residual, FPS, training time, number of Gaussians | 本文需要把 filtering 和 spawning 的收益通过消融、几何指标和资源开销一起展示。 |

## 6. 建议本文采用的实验结构

### 6.1 主对比表

建议主表分成三组 baseline，而不是混在一起排序：

| 组别 | 建议方法 | 比较目的 |
|---|---|---|
| Observation-driven per-scene reconstruction | 3DGS, 4DGS, PVG, DeformableGS, EmerNeRF, MARS, Street Gaussians, DrivingGaussian, OmniRe, DeSiRe-GS, AutoSplat | 证明本文在 per-scene optimized 4DGS 主线上的改进。 |
| Feed-forward / generalizable reconstruction | STORM, ReconDrive, StreetForward, DynamicVGGT, UniSplat, ADGaussian, DepthSplat / MVSplat | 说明本文不是追求一次前馈速度，而是在可控、几何约束和 off-trajectory 上更稳。 |
| Generative / pseudo-view methods | SGD, StreetCrafter, DriveDreamer4D 或可运行的 driving generation baseline | 证明本文不是直接把生成图当 GT，而是通过 filtering 和 spawning 安全吸收。 |

实际选择时应按代码可用性、数据集重合度和算力成本删减。最低限度建议保留：

1. 一个基础 3DGS / 4DGS baseline。
2. 两到三个 driving per-scene baseline，例如 DrivingGaussian、Street Gaussians、OmniRe / DeSiRe-GS / AutoSplat。
3. 一个 feed-forward baseline，例如 ReconDrive / StreetForward / STORM / UniSplat。
4. 一个生成式或 pseudo-view baseline，例如 SGD / StreetCrafter。

### 6.2 数据集选择

建议组合：

1. **主数据集：Waymo Open Dataset**
   - 理由：当前相关工作出现频率最高，支持多相机、LiDAR、3D boxes 和动态场景。
   - 适合评估：near-trajectory NVS、off-trajectory shifted views、dynamic-region metrics、LiDAR depth residual。

2. **补充数据集：KITTI / KITTI-360**
   - 理由：许多经典 driving NeRF / GS / street-view synthesis 方法使用，便于对齐早期 baseline。
   - 适合评估：单前向相机设置、街景新视角、与 SGD / MARS / NSG / SUDS 等方法比较。

3. **可选泛化数据集：nuScenes / PandaSet / Argoverse2**
   - 理由：用于证明不是只在单一数据集有效。
   - 适合评估：surround-view、多传感器、跨场景泛化。

4. **可选仿真数据集：CARLA**
   - 理由：可构造真实 off-trajectory GT。
   - 适合评估：大幅轨迹偏移下的 PSNR / SSIM / LPIPS，而不完全依赖无参考指标。

### 6.3 评价协议

建议至少设计四类 evaluation setting：

| 设置 | 目的 | 推荐指标 |
|---|---|---|
| Near-trajectory held-out views | 与现有论文公平对齐 | PSNR, SSIM, LPIPS, FPS |
| Off-trajectory shifted views | 评估本文核心场景 | 有 GT 时用 PSNR / SSIM / LPIPS；无 GT 时用 FID / CLIP-IQA / MUSIQ / multi-view consistency / LiDAR residual |
| Dynamic-region evaluation | 验证动态目标稳定性 | mask-based PSNR / SSIM / LPIPS, PSNR*, Dyn-PSNR, temporal LPIPS |
| Occlusion / unobserved-region evaluation | 验证 targeted spawning 价值 | local LPIPS, depth residual, mask-based image metrics, qualitative zoom-in |

### 6.4 消融实验

本文方法至少应有以下 ablation：

| Ablation | 目的 |
|---|---|
| Base 4DGS only | 证明原始 observation-driven 4DGS 在 off-trajectory 下不足。 |
| + generated pseudo-GT without filtering | 证明直接使用生成结果会引入结构幻觉或时序问题。 |
| + reference-free filtering only | 证明过滤能提升 pseudo-GT 可靠性。 |
| + targeted Gaussian spawning only | 证明主动初始化 primitives 能改善盲区几何支撑。 |
| + filtering + spawning | 展示完整方法收益。 |
| depth-only spawning vs. depth + LiDAR scale alignment | 证明 LiDAR 绝对尺度的必要性。 |
| without 3D boxes / object constraints | 证明动态目标和实例边界约束的价值。 |
| varying number of spawned Gaussians | 证明不是靠无限增加高斯数量换质量。 |

### 6.5 定性展示

建议图和视频重点展示：

1. 原始轨迹和偏移轨迹对比。
2. 大幅侧向视角下，baseline 的空洞、车辆背面塌陷、道路边界错位。
3. 本文经过 pseudo-GT filtering 后保留 / 删除的样例。
4. targeted Gaussian spawning 前后的 Gaussian 分布或深度图。
5. 动态车辆跨帧稳定性对比。
6. 遮挡区域和未观测区域的局部 zoom-in。

## 7. 逐篇实验设置摘录

下表只整理当前汇总表中已经明确记录了对比设置的代表性论文。空白或未充分整理的论文需要后续回到原文补齐。

| 论文 / 方法 | 对比基准共性 | 数据集 | 指标 |
|---|---|---|---|
| 3DGS | Mip-NeRF360, InstantNGP, Plenoxels, Point-NeRF | Mip-NeRF360, Tanks&Temples, Deep Blending, Blender | PSNR, SSIM, LPIPS |
| 4DGS | D-NeRF, HyperNeRF, TiNeuVox, K-Planes, HexPlane, FFDNeRF, 3DGS | D-NeRF synthetic, real dynamic scenes | PSNR, SSIM, LPIPS, FPS |
| PVG | S-NeRF, StreetSurf, MARS, 3DGS, NSG, SUDS, EmerNeRF, StreetGaussian, HUGS, OmniRe | Waymo, KITTI, Plenoptic Video | PSNR, SSIM, LPIPS, FPS |
| EmerNeRF | D2NeRF, HyperNeRF, StreetSurf, iNGP, NSFP | Waymo subset / NOTR | NVS quality, scene flow quality |
| NeuRAD | Instant-NGP+, UniSim, Mip360+, S-NeRF, SUDS+, MARS | nuScenes, PandaSet, Argoverse2, KITTI, ZOD | PSNR, SSIM, LPIPS |
| SUDS | Mega-NeRF variants, SRN, NeRF, NeRF+Time, NSG, PNF | City-1M, KITTI, Virtual KITTI 2 | PSNR, SSIM, LPIPS, training speed |
| DrivingGaussian | Instant-NGP, NeRF+Time, Mip-NeRF, Urban-NeRF, S-NeRF, SUDS, EmerNeRF, 3DGS, 4DGS | nuScenes, KITTI-360 | PSNR, SSIM, LPIPS, simulation examples |
| Street Gaussians | NSG, MARS, 3DGS, EmerNeRF | Waymo, KITTI | PSNR, SSIM, LPIPS, PSNR*, FPS |
| AutoSplat | NeRF, NSG, MARS, SUDS, EmerNeRF | PandaSet, KITTI | PSNR, SSIM, LPIPS, FID |
| DeSiRe-GS | 3DGS, StreetSurf, MARS, SUDS, EmerNeRF, S3Gaussian, PVG, OmniRe, StreetGS, HUGS | Waymo, KITTI | PSNR, SSIM, LPIPS |
| BezierGS | HUGS, Street Gaussians, OmniRe, DeformableGS, PVG | Waymo, nuPlan | PSNR, SSIM, LPIPS, Dyn-PSNR |
| STORM | EmerNeRF, 3DGS, PVG, DeformableGS, LGM, GS-LRM, NSFP, NSFP++ | Waymo, nuScenes, Argoverse2 | reconstruction quality, dynamic-region quality, scene flow, inference time |
| DIAL-GS | S-NeRF, StreetSurf, NSG, MARS, SUDS, EmerNeRF, 3DGS, PVG, DeSiRe-GS | Waymo | PSNR, SSIM, LPIPS |
| DriveSplat | 3DGS, GaussianPro, Octree-GS, 4D-GS, Deform-GS, S3Gaussian, PVG, StreetGS, OmniRe, DeSiRe-GS | Waymo, KITTI | PSNR, SSIM, LPIPS, temporal / geometry qualitative |
| IDSplat | SplatAD, DeSiRe-GS, AD-GS, CoDa-4DGS, SplatFlow, MARS, PVG, EmerNeRF, S3Gaussian, StreetGS, 4DGS, Grid4D | Waymo splits, NOTR, PVG split | PSNR, SSIM, LPIPS |
| StreetForward | STORM, DGGT, AnySplat, DepthAnythingV3, VGGT, Pi3, PVG | Waymo, CARLA | NVS quality, depth estimation, generalization |
| DynamicVGGT | VGGT, StreamVGGT, 3DGS, DeformableGS, GS-LRM, STORM, DUSt3R, MASt3R, MonST3R | driving datasets | reconstruction accuracy, depth metrics |
| DGGT | EmerNeRF, 3DGS, PVG, DeformableGS, LGM, GS-LRM, MVSplat, NoPoSplat, DepthSplat, STORM, NSFP | Waymo, nuScenes, Argoverse2 | reconstruction quality, motion / scene flow, inference time |
| ReconDrive | Street Gaussians, PVG, DeformableGS, OmniRe, DrivingForward | nuScenes | reconstruction, synthesis, 3D perception metrics, efficiency |
| UniSplat | MVSplat, DepthSplat, EVolSplat, DriveRecon, pixelSplat, Omni-Scene | Waymo, nuScenes | NVS quality, out-of-camera-coverage generalization |
| SpectralSplat | UniSplat, MVSplat, DepthSplat, pixelSplat, Omni-Scene, WildGaussians | Waymo, nuScenes | reconstruction / NVS quality, appearance transfer |
| VGGT | COLMAP, Gipuma, MVSNet, DUSt3R, MASt3R, MV-DUSt3R, CUT3R, FLARE, Fast3R, SuperGlue, LoFTR | broad 3D vision benchmarks | camera pose, depth, point maps, tracking |
| DUSt3R | HLoc, DSAC*, HSCNet, PixLoc, NeuMaps, RelPose, PixSfM, PoseDiffusion | visual localization / multiview benchmarks | pose, depth, 3D reconstruction |
| DepthSplat | DeMoN, BA-Net, DeepV2D, NeuralRecon, DRO, UniMatch, pixelNeRF, GPNR, AttnRend, MuRF, pixelSplat, MVSplat | sparse-view NVS benchmarks | PSNR, SSIM, LPIPS, depth / speed |
| pixelSplat | pixelNeRF, light-field Transformer methods, GPNR | RealEstate10K, ACID | PSNR, SSIM, LPIPS |
| MVSplat | pixelNeRF, MuRF, GPNR, AttnRend, pixelSplat | RealEstate10K, ACID | PSNR, SSIM, LPIPS, inference FPS |
| StreetCrafter | 3DGS, Street Gaussians, EmerNeRF, UniSim, NeuRAD, ViewCrafter, DriveDreamer4D | driving street-view settings | PSNR, LPIPS, qualitative video |
| SGD | 3DGS, Zip-NeRF, MARS | KITTI, KITTI-360 | PSNR, SSIM, LPIPS |
| AutoSplat / 2.4 | NeRF, NSG, MARS, SUDS, EmerNeRF | PandaSet, KITTI | PSNR, SSIM, LPIPS, FID |
| ADGaussian | MVSplat, DepthSplat, CFormer*, BPNet* | Waymo, KITTI Tracking | PSNR, SSIM, LPIPS |
| DensifyBeforehand | 3DGS, Pixel-GS, Taming 3DGS, LightGaussian | self-collected RGB-LiDAR scenes | PSNR, SSIM, LPIPS, Gaussian count, training / resource cost |
| TCLC-GS | 3D-GS, NeRF, NeRF-W, Instant-NGP, Point-NeRF, NPLF, Mip-NeRF, Mip-NeRF360, DNMP | Waymo, nuScenes | PSNR, SSIM, LPIPS, depth / rendering FPS |

## 8. 当前需要补齐或核验的实验信息

当前汇总表中部分论文的“对比方法共性”列仍为空或信息不足。若这些论文进入最终 Related Work 或实验 baseline，需要优先补齐：

1. `DrivingForward`
2. `EVolSplat4D`
3. `WorldSplat`
4. `Omni-Scene`
5. `DriveDreamer4D`
6. `S-NeRF++`
7. `DrivingDiffusion`
8. `DriveDreamer / DriveDreamer2`
9. `MagicDrive / MagicDrive3D`
10. `ViewCrafter / SpatialCrafter / ReconX`
11. `AbsGS`
12. `Depth Anything / Depth Anything 3`
13. `Li-GS`
14. `SparseGS / MCGS / FSGS`
15. `CLIP-IQA / MUSIQ`

优先补齐顺序建议：

1. 如果要写实验 baseline，先补齐 `ReconDrive`、`StreetForward`、`STORM`、`UniSplat`、`SGD`、`StreetCrafter` 的官方实验设置。
2. 如果要写 geometry / spawning ablation，补齐 `AbsGS`、`DensifyBeforehand`、`TCLC-GS`、`DepthSplat`、`ADGaussian`。
3. 如果要写 no-reference filtering，补齐 `CLIP-IQA`、`MUSIQ` 和相关 IQA 指标的正式定义。

## 9. 一句话实验设计建议

后续 Experiments 不应只复刻常规 NVS 表格，而应形成如下评估闭环：

`near-trajectory NVS 指标` + `off-trajectory shifted-view 指标` + `dynamic-region 指标` + `geometry / LiDAR residual 指标` + `temporal consistency 指标` + `efficiency / Gaussian count 指标`。

这样才能对应 Introduction 和 Related Work 中已经建立的核心 claim：本文不是简单提升 recorded views 的渲染质量，而是通过 geometry-constrained pseudo-GT filtering 和 targeted Gaussian spawning，改善闭环仿真中偏移视角、遮挡区域和动态目标的 4D 重建质量。
