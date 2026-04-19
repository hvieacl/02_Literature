# Literature File Index

本文档是 `02_Literature/` 作为独立 GitHub 仓库上传时的文件地图。

## 1. 文献索引

| 文件 | 说明 |
|---|---|
| `Index/README.md` | 文献索引目录入口，说明引用指导文件职责和阅读顺序 |
| `Index/可引用论文总表.md` | 当前可引用论文总表，列出论文、来源、用途和简述 |
| `Index/可引用论文分区对照表.md` | 按 Introduction / Related Work 写作位置组织的引用对照 |
| `Index/核心引用优先级-RelatedWork.md` | Related Work 核心引用优先级和 must-use 论文 |
| `AI文献解析汇总.md` | 早期 AI 文献解析汇总，作为历史参考 |
| `RelatedWork实验设置共性整理.md` | Related Work 论文实验设置共性整理，服务后续 Experiments 设计 |

## 2. 结构化文献整理

| 路径 | 说明 |
|---|---|
| `文献整理/文献整理汇总表.xlsx` | 当前结构化文献整理主表，按写作位置分子表 |
| `文献整理/1_基础表示(NeRF& Gaussian Splatting)/` | 基础表示相关单篇文献总结 |
| `文献整理/2_自动驾驶 4D 动态场景重建与仿真/` | 自动驾驶 4D 动态场景重建与仿真相关总结 |
| `文献整理/3_前馈式泛化重建与 Driving Feed-Forward Reconstruction/` | 前馈式泛化重建相关总结 |
| `文献整理/4_生成式先验、World Model 与 Novel-Trajectory 补全/` | 生成式先验、world model 和轨迹外补全相关总结 |
| `文献整理/5_几何先验、Pseudo-GT 过滤与 Gaussian 密化/` | 几何先验、pseudo-GT 过滤和 Gaussian densification 相关总结 |

## 3. 本地论文 PDF

| 路径 | 说明 |
|---|---|
| `papers/README.md` | 本地 PDF 清单和使用规则 |
| `papers/1/` | 本地论文 PDF，默认不提交 |
| `papers/2/` | 本地论文 PDF，默认不提交 |
| `papers/3/` | 本地论文 PDF，默认不提交 |
| `papers/4/` | 本地论文 PDF，默认不提交 |

## 4. GitHub 配置

| 文件 | 说明 |
|---|---|
| `README.md` | 本目录独立仓库首页 |
| `FILE_INDEX.md` | 本文件 |
| `.gitignore` | 忽略 PDF、临时文件和备份文件 |
| `.gitattributes` | 标记 Markdown 文本和 Office / PDF 二进制文件 |

## 5. 当前目录职责

| 路径 | 说明 |
|---|---|
| `Index/` | 引用论文指导性文件目录，用于正文引用选择、分区引用和 Related Work 引用压缩 |
| `文献整理/` | 单篇论文阅读总结和结构化汇总表 |
| `papers/` | 本地 PDF 存放目录，默认不提交 PDF |

## 6. 上传策略

公开仓库默认提交 Markdown 索引、结构化文献整理表和文献总结；不提交 `papers/**/*.pdf`。如果需要保留 PDF，应使用私有仓库并确认上传权限。
