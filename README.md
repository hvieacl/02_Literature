# 4D Dynamic Scene Reconstruction Literature Notes

本目录是可单独上传到 GitHub 的文献整理仓库入口，用于和合作者共享当前论文的文献索引、结构化阅读结果和引用支撑。

当前主题：

**4D Dynamic Scene Reconstruction for Autonomous Driving**

重点服务 Introduction 与 Related Work 写作，尤其是 closed-loop autonomous driving simulation、off-trajectory novel view synthesis、per-scene optimized 4DGS、generative priors / world models、pseudo-GT filtering 和 geometry-guided Gaussian spawning。

## 目录说明

| 路径                       | 内容                                        | GitHub 策略                 |
| ------------------------ | ----------------------------------------- | ------------------------- |
| `Index/`                  | 引用论文指导性索引，包括总表、分区对照表和 Related Work 核心引用优先级 | 可提交，写正文引用时优先参考 |
| `文献整理/`                  | AI 文献阅读工具输出的单篇总结与结构化汇总表                   | 可提交，正式写作优先参考              |
| `papers/`                | 本地论文 PDF 目录与清单                            | 默认不提交 PDF，仅提交 `README.md` |
| `RelatedWork实验设置共性整理.md` | Related Work 论文的 baseline、dataset、metric 共性整理 | 可提交，后续 Experiments 写作参考 |
| `AI文献解析汇总.md`            | 早期 AI 文献解析汇总                              | 可提交，但质量需二次核验              |
| `FILE_INDEX.md`          | 本目录独立上传时的文件地图                             | 可提交                       |

## 当前主表

结构化文献整理主表：

`文献整理/文献整理汇总表.xlsx`

该表按 Introduction 与 Related Work 写作位置分子表，是当前写正文和复核引用支撑时最重要的结构化资料。

## 推荐阅读顺序

1. `FILE_INDEX.md`
2. `Index/README.md`
3. `Index/可引用论文总表.md`
4. `Index/可引用论文分区对照表.md`
5. `Index/核心引用优先级-RelatedWork.md`
6. `文献整理/文献整理汇总表.xlsx`
7. 需要设计实验部分时读取 `RelatedWork实验设置共性整理.md`
8. 需要追溯单篇细节时再读取 `文献整理/` 下的五个主题子目录。

## PDF 版权与体积说明

`papers/` 下的 PDF 仅作为本地阅读材料。公开 GitHub 仓库默认不提交这些 PDF，原因包括：

1. 论文 PDF 可能涉及版权。
2. 多个 PDF 体积较大，不利于仓库维护。
3. GitHub diff 无法有效展示 PDF 内容变化。
