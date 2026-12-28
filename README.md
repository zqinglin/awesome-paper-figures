<div align="center">

# Awesome Paper Figures

**A curated index of inspiring figures from AI research papers.**<br>
Find ideas for communicating a problem, explaining a method, or telling a visual story.

[English](README.md) · [简体中文](README.zh-CN.md) · [Paper Figure Design](#paper-figure-design) · [Contribute](CONTRIBUTING.md)

[![Figures](https://img.shields.io/badge/figures-8-4263eb?style=flat-square)](#figure-index)
[![Topics](https://img.shields.io/badge/topics-CV%20%7C%20Agent-0d9488?style=flat-square)](#figure-index)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-f59e0b?style=flat-square)](CONTRIBUTING.md)

</div>

---

## A glimpse inside

<table><tr><td width="50%"><img src="assets/showcase/kabb-fig2.png" alt="KABB multi-agent coordination diagram" /></td><td width="50%"><img src="assets/showcase/harness-s-fig2.jpg" alt="Harness-S evolution and agent training diagram" /></td></tr></table>

<sub>Left: [KABB, Figure 2](https://arxiv.org/abs/2502.07350v2) — Jusheng Zhang, Zimeng Huang, Yijia Fan, Ningyuan Liu, Mingyan Li, Zhuojie Yang, Jiawei Yao, Jian Wang, Keze Wang. Right: [Harness-S, Figure 2](https://arxiv.org/abs/2611.04277v1) — Kangning Zhang, Wenxiang Jiao, Bowen Fang, Shuai Shao, Jiachen Zhu, Rong Shan, Shijian Wang, Hao Wang, Yuan Lu, Weiwen Liu, Weinan Zhang. Both: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cropped from the respective papers; the original caption is retained for KABB and omitted for Harness-S. No endorsement implied.</sub>

## Paper Figure Design

Use the [Paper Figure Design skill](skills/paper-figure-design/SKILL.md) to turn a manuscript section and selected references into an editable figure. In collaborative mode, choose the references and then the composition. The agent draws, compares revisions, and checks the figure at publication size. You can also request a critique or delegate the full process.

**Try it in Codex.** Copy the entire [paper-figure-design directory](skills/paper-figure-design) into `~/.agents/skills/`, including `references/`. Restart Codex if the skill does not appear. The skill provides design guidance. Rendering and export depend on your available drawing tools.

> $paper-figure-design Read Section 4 of my survey. Show me three visually distinct references for comparing communication methods. I like the character illustrations in KABB. Let's discuss the layout before drawing.

[Composition and scientific reasoning](skills/paper-figure-design/references/design.md) · [Illustration and typography](skills/paper-figure-design/references/illustration.md) · [Review and print checks](skills/paper-figure-design/references/evaluation.md)

## Explore

- [Computer Vision](#computer-vision) — video diffusion and video understanding
- [Agents & Reinforcement Learning](#agents--reinforcement-learning) — multi-agent coordination and agent training
- [How to contribute](#contribute)

Each row points to a **specific figure** in the paper. Tags describe its visual structure, so you can look for an approach across research areas. Papers listed as *arXiv* have no verified conference venue in this index.

## Figure Index

### Computer Vision

| Paper | Venue | Figure | Purpose | Visual tags | Source |
|:---|:---|:---:|:---|:---|:---:|
| **DisCa** | CVPR 2026 | 1 | Motivation | Trajectory comparison · Error arrows | [Paper](https://arxiv.org/abs/2602.05449) |
| **DisCa** | CVPR 2026 | 2 | Method overview | Four panels · Pipeline · Trajectories | [Paper](https://arxiv.org/abs/2602.05449) |
| **Image-First Video Encoding** | arXiv 2026 | 1 | Concept | Video frames · Detail insets | [Paper v3](https://arxiv.org/html/2610.06616v3) |
| **Image-First Video Encoding** | arXiv 2026 | 2 | Method & results | Pipeline · Performance comparison | [Paper v3](https://arxiv.org/html/2610.06616v3) |
| **Image-First Video Encoding** | arXiv 2026 | 3 | Method comparison | Three-way comparison · Pipeline | [Paper v3](https://arxiv.org/html/2610.06616v3) |
| **QASK-Edit** | arXiv 2026 | 2 | Method overview | Three-stage pipeline · Color-coded blocks | [Paper](https://arxiv.org/abs/2611.20704) |

### Agents & Reinforcement Learning

| Paper | Venue | Figure | Purpose | Visual tags | Source |
|:---|:---|:---:|:---|:---|:---:|
| **KABB** | ICML 2025 | 2 | Method overview | Character illustration · Layered structure | [Paper](https://arxiv.org/abs/2502.07350) |
| **Harness-S** | arXiv 2026 | 2 | Method overview | Three columns · Pipeline | [Paper](https://arxiv.org/abs/2611.04277) |

## Related Projects

- [CodeArtist](https://github.com/sirujiang/CodeArtist) by [@sirujiang](https://github.com/sirujiang) — Create illustrations in code. Its [research branch](https://github.com/sirujiang/CodeArtist/tree/research) includes scientific icons and hand-drawn styles.
- [figure-skill](https://github.com/zqinglin/figure-skill) by [@zqinglin](https://github.com/zqinglin) — Choose a chart for your data and apply publication-ready palettes, typography, and layout settings in Matplotlib.

## Contribute

Have a figure worth sharing? Suggest a paper and figure number, its research area, and a few concise visual tags. See [CONTRIBUTING.md](CONTRIBUTING.md) for the format.

## Attribution

The index links to original papers. The showcase reproduces the credited figures under their stated licenses; other paper figures are not redistributed. Copyright in each figure remains with its respective rights holder. See [the license review](版权核查.md) for notes on the locally collected references.
