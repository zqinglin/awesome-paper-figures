<div align="center">

# Awesome Paper Figures

**精选 AI 论文配图参考索引。**<br>
为问题表达、方法讲解和视觉叙事寻找灵感。

[English](README.md) · [简体中文](README.zh-CN.md) · [科研绘图 Skill](#科研绘图-skill) · [参与贡献](CONTRIBUTING.md)

[![收录图数](https://img.shields.io/badge/figures-8-4263eb?style=flat-square)](#配图索引)
[![研究方向](https://img.shields.io/badge/topics-CV%20%7C%20Agent-0d9488?style=flat-square)](#配图索引)
[![欢迎贡献](https://img.shields.io/badge/contributions-welcome-f59e0b?style=flat-square)](CONTRIBUTING.md)

</div>

---

## 精选一览

<table><tr><td width="50%"><img src="assets/showcase/kabb-fig2.png" alt="KABB 多智能体协作示意图" /></td><td width="50%"><img src="assets/showcase/harness-s-fig2.jpg" alt="Harness-S 演化与训练示意图" /></td></tr></table>

<sub>左：[KABB，Figure 2](https://arxiv.org/abs/2502.07350v2) — Jusheng Zhang、Zimeng Huang、Yijia Fan、Ningyuan Liu、Mingyan Li、Zhuojie Yang、Jiawei Yao、Jian Wang、Keze Wang。右：[Harness-S，Figure 2](https://arxiv.org/abs/2611.04277v1) — Kangning Zhang、Wenxiang Jiao、Bowen Fang、Shuai Shao、Jiachen Zhu、Rong Shan、Shijian Wang、Hao Wang、Yuan Lu、Weiwen Liu、Weinan Zhang。均采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；图片从论文裁出，KABB 保留 caption，Harness-S 未包含 caption。作者未表示对本项目的认可。</sub>

## 科研绘图 Skill

[Paper Figure Design](skills/paper-figure-design/SKILL.md) 帮助你结合论文内容和参考图设计可编辑的科研插图。协作时，你先挑选参考图，再确定构图方案。之后由 Agent 绘制、对照修改，并按论文实际尺寸检查排版。你也可以只请它评图，或委托它自主完成整个流程。

**在 Codex 中使用**　将整个 [paper-figure-design 目录](skills/paper-figure-design) 复制到 `~/.agents/skills/`，保留其中的 `references/`。如果技能没有出现，请重启 Codex。该技能提供设计指导，实际绘制与导出需要环境中有相应的工具。

> $paper-figure-design 阅读我综述的第 4 节，找三张构图差异明显、适合比较通信方法的参考图。我喜欢 KABB 的角色插画。先展示原图并讨论布局，暂时不要画。

[构图与科学表达](skills/paper-figure-design/references/design.md) · [插画与排版](skills/paper-figure-design/references/illustration.md) · [评图与印刷检查](skills/paper-figure-design/references/evaluation.md)

## 浏览

- [计算机视觉](#计算机视觉) — 视频扩散与视频理解
- [智能体与强化学习](#智能体与强化学习) — 多智能体协作与智能体训练
- [参与贡献](#参与贡献)

每一行对应论文中的**一张图**，画法标签描述其视觉结构，方便跨方向查找。标为 *arXiv* 的论文在本索引中尚未核实会议归属。

## 配图索引

### 计算机视觉

| 论文 | 会议 / 来源 | 图号 | 图的类型 | 画法标签 | 原文 |
|:---|:---|:---:|:---|:---|:---:|
| **DisCa** | CVPR 2026 | 1 | 问题动机 | 轨迹对比 · 误差箭头 | [论文](https://arxiv.org/abs/2602.05449) |
| **DisCa** | CVPR 2026 | 2 | 方法总览 | 四分图 · 流程示意 · 轨迹 | [论文](https://arxiv.org/abs/2602.05449) |
| **Image-First Video Encoding** | arXiv 2026 | 1 | 概念示意 | 视频帧 · 局部放大 | [论文 v3](https://arxiv.org/html/2610.06616v3) |
| **Image-First Video Encoding** | arXiv 2026 | 2 | 方法与结果 | 流程示意 · 性能对比 | [论文 v3](https://arxiv.org/html/2610.06616v3) |
| **Image-First Video Encoding** | arXiv 2026 | 3 | 方法对比 | 三路对比 · 流程示意 | [论文 v3](https://arxiv.org/html/2610.06616v3) |
| **QASK-Edit** | arXiv 2026 | 2 | 方法总览 | 三阶段流程 · 色块编码 | [论文](https://arxiv.org/abs/2611.20704) |

### 智能体与强化学习

| 论文 | 会议 / 来源 | 图号 | 图的类型 | 画法标签 | 原文 |
|:---|:---|:---:|:---|:---|:---:|
| **KABB** | ICML 2025 | 2 | 方法总览 | 拟物插画 · 分层结构 | [论文](https://arxiv.org/abs/2502.07350) |
| **Harness-S** | arXiv 2026 | 2 | 方法总览 | 三栏布局 · 流程示意 | [论文](https://arxiv.org/abs/2611.04277) |

## 友情链接

- [CodeArtist](https://github.com/sirujiang/CodeArtist) · [@sirujiang](https://github.com/sirujiang)　用代码绘制插画。[科研绘图分支](https://github.com/sirujiang/CodeArtist/tree/research)提供科研图标和彩铅等手绘风格。
- [figure-skill](https://github.com/zqinglin/figure-skill) · [@zqinglin](https://github.com/zqinglin)　根据实验数据选择合适的图表，使用 Matplotlib 统一论文图表的配色、字体与版式。

## 参与贡献

发现值得参考的图？欢迎推荐论文和图号，并注明研究方向及简短的画法标签。投稿格式见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 来源与版权

索引链接至论文原文；首页精选图片依据各自许可转载并注明出处，其余论文图片不在公开仓库转载。图片版权归原作者或相应权利人所有。本地参考图的许可核查记录见[版权核查](版权核查.md)。
