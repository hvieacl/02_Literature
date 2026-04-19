# Related Work 核心引用优先级

更新时间：2026-04-19

本文档只回答一个问题：**Related Work 正文篇幅有限时，哪些论文必须保留，哪些只作背景，哪些不要抢占主线。**

三份索引的分工如下：

1. `可引用论文总表.md`：全量候选库，回答“这篇论文能不能用、用来支撑什么”。
2. `可引用论文分区对照表.md`：按 Introduction / Related Work 段落组织引用，回答“这段该引用谁”。
3. `核心引用优先级-RelatedWork.md`：压缩 Related Work 时使用，回答“只能保留少量引用时保谁”。

## 1. 总原则

1. Related Work 主标题围绕 `4D Dynamic Scene Reconstruction for Autonomous Driving`。
2. 2.1 的主线是 driving / urban dynamic reconstruction，不是泛泛 NeRF / 3DGS 综述。
3. 2.2 的主线是 driving-specific feed-forward 3D/4D reconstruction；通用 DUSt3R / VGGT 系列是基础背景，不替代 driving 方法。
4. 2.3 的主线是 generative priors / world models 如何服务 off-trajectory 补全，而不是 diffusion 综述。
5. 2.4 的主线是 pseudo-GT filtering、geometry priors 和 targeted Gaussian spawning。
6. 每个自然段优先保留 3-5 篇代表性工作，避免弱相关论文堆砌。

## 2. Related Work 最小引用集

如果 Related Work 需要压到最紧，优先保留下列组合：

| 小节 | 必保引用 | 用途 |
|---|---|---|
| 2.1 Driving 4D reconstruction | DrivingGaussian, Street Gaussians, OmniRe, STORM, DriveSplat, IDSplat / DIAL-GS | 建立 per-scene driving 3DGS / 4DGS 主线，并覆盖近期动态实例建模趋势。 |
| 2.2 Feed-forward reconstruction | VGGT, DynamicVGGT, StreetForward, ReconDrive, DGGT, UniSplat, EVolSplat4D | 承认前馈几何和 driving 4DGS 的快速发展，并说明本文路线选择。 |
| 2.3 Generative priors | StreetCrafter, SGD, DriveDreamer4D, DreamDrive, WorldSplat | 支撑生成式先验可补全轨迹外内容，但需要几何约束与过滤。 |
| 2.4 Filtering / geometry / densification | 3DGS, AbsGS, AutoSplat, DepthSplat, TCLC-GS, DensifyBeforehand, Depth Anything 3 | 支撑 reference-free filtering 与 geometry-guided targeted spawning。 |

## 3. 2.1 引用优先级：自动驾驶 4D 动态场景重建

### Tier 1：正文主引

| 论文 | 为什么必须保留 |
|---|---|
| DrivingGaussian | per-scene optimized driving 3DGS 的基础代表，直接连接静态背景、动态对象、LiDAR / box 等驾驶数据。 |
| Street Gaussians | dynamic urban scenes with Gaussian Splatting 的代表工作，可与 DrivingGaussian 并列建立 driving GS 主线。 |
| OmniRe | 近期高保真 urban scene reconstruction 代表，和本文主题、英文风格参考关系最直接。 |
| STORM | 位于 outdoor 4D reconstruction 与 feed-forward 3D Gaussian prediction 的交界处，可跨 2.1 / 2.2 使用。 |
| DriveSplat | 统一 static / dynamic driving Gaussian 表示，并引入 LOD、object-centric Gaussians 和 geometry priors。 |
| IDSplat / DIAL-GS | 支撑 instance-level dynamic modeling、label-free / self-supervised dynamic instance decomposition 与可编辑性趋势。 |

### Tier 2：强推荐

| 论文 | 使用方式 |
|---|---|
| EmerNeRF, NeuRAD, SUDS | 作为 driving neural rendering / dynamic decomposition 背景，不要展开成 NeRF 大综述。 |
| 4DGS, Deformable 3D Gaussians, PVG | 作为 dynamic Gaussian representation 背景。 |
| S3Gaussian, DeSiRe-GS, BezierGS, MTGS, Flux4D | 用于补充弱监督、自监督、动静态解耦、轨迹建模、多 traversal 和无监督 4D 重建趋势。 |
| MARS, HUGSIM, SplatAD, Pseudo-Simulation | 如果 2.5 不展开，可在 2.1 或 Introduction 中点到 closed-loop simulation / sensor-realistic simulation 背景。 |

### Tier 3：只作背景

NeRF, D-NeRF, NSFF, COLMAP, Urban-NeRF, Block-NeRF, Neural Scene Graphs。

这些可以用来铺垫技术谱系，但不应成为 2.1 的主体。

## 4. 2.2 引用优先级：前馈式泛化重建与单场景优化

### Tier 1：driving-specific 主引

| 论文 | 为什么必须保留 |
|---|---|
| StreetForward | pose-free / tracker-free feed-forward dynamic street reconstruction，适合作为前馈 dynamic street reconstruction 最新主线。 |
| DynamicVGGT | 将 VGGT 扩展到自动驾驶动态点图和 4DGS，直接支撑 dynamic driving feed-forward reconstruction。 |
| ReconDrive | fast feed-forward 4DGS for autonomous driving，可作为本文 per-scene optimization 的核心对照。 |
| DGGT | pose-free feed-forward 4D driving reconstruction，对本文“前馈路线很强但目标不同”的论述很关键。 |
| DrivingForward | 直接面向 flexible surround-view driving input 的 feed-forward 3DGS baseline。 |
| UniSplat | 面向 automated driving 的 spatio-temporal fusion，可处理 sparse / non-overlapping multi-camera views 和超出 camera coverage 的渲染。 |
| EVolSplat4D | 体素、动态 actor 和远场分支组成的前馈 4D urban Gaussian 框架，适合做近期竞品。 |

### Tier 2：前馈几何基础模型

| 论文 | 使用方式 |
|---|---|
| VGGT | 2.2 中的核心通用几何基础模型；也是 ReconDrive / DynamicVGGT 等工作的上游语境。 |
| DUSt3R, MASt3R, MV-DUSt3R+, Fast3R | 用于说明 feed-forward geometry foundation model 谱系，不要写成 driving 4DGS 直接竞品。 |
| MapAnything, WorldMirror, Pow3R, Depth Anything 3 | 可支撑几何先验、metric depth、camera / scene priors 和 pseudo-GT 过滤背景。 |
| AnySplat, DepthSplat, pixelSplat, MVSplat | 用于连接 feed-forward reconstruction 与 Gaussian representation，优先级低于 driving-specific 方法。 |

### 写作取舍

2.2 的重点不是否定前馈方法，而是说明：它们在速度、泛化和几何预测上很强，但本文目标是 closed-loop simulation 中的 per-scene high-fidelity refinement、显式可编辑性、多模态几何约束和 off-trajectory robustness。

## 5. 2.3 引用优先级：生成式先验与时空一致性

### Tier 1：与本文最直接

| 论文 | 为什么必须保留 |
|---|---|
| StreetCrafter | 针对 street-view / off-trajectory synthesis，引入 LiDAR point cloud rendering 作为条件，直接服务本文 generative pseudo-GT 动机。 |
| SGD | 将 Gaussian Splatting、LiDAR depth 和 diffusion prior 结合，是本文“扩散先验辅助轨迹外重建”的直接前序。 |
| DriveDreamer4D | 用 world model 生成 novel-trajectory videos 并增强 4D driving scene representation。 |
| DreamDrive | 从 street-view images 生成 4D driving scenes，并沿 ego trajectory 渲染 3D-consistent videos。 |
| WorldSplat | 将 4D Gaussian 表示和视频扩散结合，适合说明生成式 4D driving scene generation 趋势。 |

### Tier 2：背景与补充

DrivingDiffusion, DriveDreamer, DriveDreamer2, MagicDrive, MagicDrive3D, S-NeRF++, UniSim, NeoVerse。

### Tier 3：通用生成模型背景

Latent Diffusion / Stable Diffusion, Flow Matching, DiT, Zero-1-to-3, MVDream, DreamGaussian, DiffSplat, Instruct-NeRF2NeRF, ViewCrafter, SpatialCrafter, ReconX。

这些只能支撑“generative priors can hallucinate missing content”的背景，不能占据 driving Related Work 主线。

## 6. 2.4 引用优先级：Pseudo-GT 过滤、几何先验与 Gaussian 密化

### Tier 1：必须保留

| 论文 / 工具 | 为什么必须保留 |
|---|---|
| 3DGS | adaptive densification 的基础引用，用于引出标准 clone / split / prune 的局限。 |
| AbsGS | 支撑 Gaussian densification 改进方向。 |
| AutoSplat | 使用道路/天空几何约束和反射一致性改善自动驾驶场景未见区域，与本文几何约束动机高度相关。 |
| DepthSplat | 连接 depth prior 与 Gaussian reconstruction，支撑 depth-anchored spawning。 |
| TCLC-GS | LiDAR-camera tightly coupled 3DGS，直接支撑 LiDAR / depth 几何先验。 |
| DensifyBeforehand | LiDAR-assisted content-aware densification，和 targeted Gaussian spawning 的动机最贴近。 |
| Depth Anything 3 | 强深度 / 空间一致几何先验背景。 |

### Tier 2：推荐补充

ADGaussian, Li-GS, MapAnything, WorldMirror, SparseGS, MCGS, S3Gaussian, HO-Gaussian, EasySplat。

### Tier 3：工具 / 指标背景

LPIPS, CLIP-IQA, MUSIQ, NerfBaselines。

这些主要服务 filtering / evaluation，不应在 Related Work 主体中喧宾夺主。

## 7. 不建议抢占正文主线的引用

| 类型 | 处理方式 |
|---|---|
| 纯 object-level text-to-3D / image-to-3D | 只在 2.3 背景中一句带过。 |
| 室内 SLAM / RGB-D reconstruction | 除非写 online mapping 或实验协议，否则不展开。 |
| UAV localization / cross-view geo-localization | 与本文 closed-loop driving 4D reconstruction 主线距离较远。 |
| 泛 image editing / LLM scene agents | 可作为场景编辑背景，但不进入核心 Related Work。 |
| CSDN、知乎、博客、GitHub awesome 列表 | 只能作为发现线索，正文引用必须回到论文、项目页或正式出版源。 |

## 8. 待核验项

1. 补齐 `OmniRe`, `STORM`, `DGGT`, `ReconDrive`, `StreetForward`, `DynamicVGGT`, `UniSplat`, `EVolSplat4D` 的正式 BibTeX key。
2. 核验 `Omni-Scene`, `MuDG`, `Generative Densification`, `MASt3R+`, `VGGT+`, `MapAnything+` 是否有稳定论文标题与 arXiv / venue。
3. 检查本地 `papers/` 是否补齐 2.1 / 2.2 Tier 1 论文 PDF。
