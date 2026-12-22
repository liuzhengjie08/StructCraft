<div align="center">

## Structure as Code: Discovering Structural Design Strategies with Large Language Models

**Zhengjie Liu**<sup>1,2</sup> · **Zhiyuan Liu**<sup>1</sup> · **Ruifeng Luo**<sup>3</sup> · **Xianzhong Zhao**<sup>1,✉</sup>

<sup>1</sup> Tongji University &nbsp; · &nbsp; <sup>2</sup> Shanghai Innovation Institute  
<sup>3</sup> Arcplus ArcTron Data & Innovation Technology Co., Ltd.

[![arXiv](https://img.shields.io/badge/arXiv-2612.33462-B31B1B)](https://arxiv.org/abs/2612.33462)    [![Read the paper](https://img.shields.io/badge/Read_the_paper-PDF-126D76)](https://arxiv.org/pdf/2612.33462)    [![BibTeX](https://img.shields.io/badge/Cite-BibTeX-203B53)](#citation)

</div>

Structural design shapes building safety, material use and construction costs. As design variables, constraints and objectives change, even leading design and optimization methods struggle to consistently outperform others. StructCraft starts with each design problem and lets a large language model (LLM) discover algorithms tailored to it.

- 💻 **A structural design harness.** The LLM develops a design strategy for each task in executable code and refines it using structural analysis and design checks.
- 🧩 **A composable representation of design logic.** An executable graph lets the LLM edit, reuse and recombine individual code blocks.
- 🌱 **A branching mechanism guided by engineering feedback.** StructCraft focuses its analysis budget on promising branches and combines useful code across them.
- 🏆 **Benchmark results.** StructCraft beat all six ISCSO winning scores from 2021 to 2026 and outperformed published designs on 14 of 29 benchmarks, cutting mass by up to 59.9%.

## How StructCraft works

<p align="center">
  <img src="assets/method/01-problem.gif" width="49%" alt="1. The AI considers supports, loads, roof coverage, clearance and deflection limits.">
  <img src="assets/method/02-code.gif" width="49%" alt="2. A grid spacing function becomes C1. Five more code blocks join it to form an executable design graph.">
  <br>
  <img src="assets/method/03-simulation.gif" width="49%" alt="3. The roof deflects under load as three illustrative checks track displacement, stress and buckling.">
  <img src="assets/method/04-search.gif" width="49%" alt="4. Strategies branch and merge. StructCraft uses solver feedback to select the most promising paths.">
</p>

- **Member sizing.** The program adjusts member sizes using force and displacement checks. Between trials, the LLM revises the sizing rules.
- **Code reuse.** The LLM can combine one branch’s node placement rule with another’s sizing rule and test them together.
- **Branch selection.** With a fixed analysis budget, StructCraft prioritizes feasible branches while keeping complementary strategies in play.
- **Design selection.** StructCraft can explore heavier layouts while retaining the lightest verified design and its code.

## ISCSO 2021–2026

The International Student Competition in Structural Optimization (ISCSO) pits teams worldwide against each other to design lighter trusses.

- 🏆 **StructCraft surpassed the winning scores from all six editions.**

<img src="assets/ISCSO-2021-2026.gif" width="100%" alt="StructCraft truss designs for all six ISCSO challenges from 2021 to 2026">

| Edition | Metric | Published winner | StructCraft |
| :--- | :--- | ---: | ---: |
| [ISCSO-2021](https://www.brightoptimizer.com/winner-of-iscso-2021/) | Mass (kg) ↓ | 3,977.26 | **3,926.13** |
| [ISCSO-2022](https://www.brightoptimizer.com/winner-of-iscso-2022/) | Mass (kg) ↓ | 5,976.51 | **5,961.11** |
| [ISCSO-2023](https://www.brightoptimizer.com/winner-of-iscso-2023/) | Mass (kg) ↓ | 6,619.66 | **6,590.15** |
| [ISCSO-2024](https://www.brightoptimizer.com/winner-of-iscso-2024/) | Hypervolume (kg·mm) ↑ | 475,473 | **480,541** |
| [ISCSO-2025](https://www.brightoptimizer.com/winner-of-iscso-2025/) | Hypervolume (kg·mm) ↑ | 636,740 | **652,312** |
| [ISCSO-2026](https://www.brightoptimizer.com/winner-of-iscso-2026/) | Mass (kg) ↓ | 14,144.25 | **13,799.14** |

## Structural design benchmarks

| Design task | Cases | Best results | References |
| :--- | ---: | :--- | :--- |
| G1 · Steel frames and components | 8 | **17.2–59.9% lighter** than the stronger published GA or RL baseline | [Du 2025](https://doi.org/10.1016/j.engstruct.2025.120991) |
| G2 · Fixed-connectivity trusses | 14 | **All 14** within 0.01% of the best published mass | [Öztürk 2023](https://doi.org/10.1016/j.asoc.2023.110573) · [Fakhimi 2022](https://doi.org/10.1007/s11081-021-09672-6) · [Kaveh 2016](https://doi.org/10.3311/PPci.8222) · [Pham 2024](https://doi.org/10.1155/2024/4216718) · [Sadollah 2015](https://doi.org/10.1016/j.compstruc.2014.12.003) |
| G3 · Variable-topology trusses | 7 | **6 lighter designs and 1 tie** against published results | [Du 2023](https://doi.org/10.24963/ijcai.2023/407) · [Rahami 2008](https://doi.org/10.1016/j.engstruct.2008.01.012) · [Tejani 2018](https://doi.org/10.1016/j.jcde.2017.10.001) |
| G4 · Spatial roofs | 12 | **50.7–68.4% lighter** than the median feasible design generated directly by the same LLM | [This paper](https://arxiv.org/pdf/2612.33462) |

### Design gallery

<a href="assets/gallery/index.jpg"><img src="assets/gallery/carousel.svg" width="100%" alt="Scrolling gallery of all 41 designs. Click for the full grid."></a>

## Availability

- [x] Paper ([arXiv](https://arxiv.org/abs/2612.33462) · [PDF](https://arxiv.org/pdf/2612.33462)) and [design gallery](#design-gallery)
- [ ] Benchmark tasks and evaluation environments
- [ ] StructCraft harness source code

## Citation

~~~bibtex
@misc{liu2026structureascode,
  title         = {Structure as Code: Discovering Structural Design Strategies with Large Language Models},
  author        = {Zhengjie Liu and Zhiyuan Liu and Ruifeng Luo and Xianzhong Zhao},
  year          = {2026},
  eprint        = {2612.33462},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2612.33462}
}
~~~
