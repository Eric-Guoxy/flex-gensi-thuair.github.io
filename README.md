<div align="center">

<img src="asset/AIRlogo.png" height="80px" alt="AIR">
<img src="asset/gensi_logo_black.png" height="80px" alt="GenSI" style="margin: 0 50px;">
<img src="asset/seed_logo.png" height="80px" alt="ByteDance Seed">

---

# FLEX: Inheritable Intelligence via Forward Learning from Scaling Experience

**Zhicheng Cai<sup>1,3,\*</sup>, Xinyuan Guo<sup>1,4,\*</sup>, Yu Pei<sup>1\*</sup>, Jiangtao Feng<sup>1,†</sup>, Ya-Qin Zhang<sup>1,3</sup>,**  
**Wei-Ying Ma<sup>1,3</sup>, Mingxuan Wang<sup>2,3</sup>, Hao Zhou<sup>1,3,‡</sup>**

<sup>1</sup>Institute for AI Industry Research (AIR), Tsinghua University  
<sup>2</sup>ByteDance Seed  
<sup>3</sup>SIA-Lab of Tsinghua AIR and ByteDance Seed  
<sup>4</sup>University of Chinese Academy of Sciences

<sup>\*</sup>Equal Contribution, <sup>†</sup>Project Lead, <sup>‡</sup>Corresponding Author

✉️ **Correspondence:** [zhouhao@air.tsinghua.edu.cn](mailto:zhouhao@air.tsinghua.edu.cn)

[Website](https://gensi-thuair.github.io/FLEX) | [Paper](https://github.com/GenSI-THUAIR/FLEX) | [Code](https://github.com/GenSI-THUAIR/FLEX)

</div>

---

## 📋 Table of Contents

- [Introduction](#introduction)
- [Key Contributions](#key-contributions)
- [Methodology](#methodology)
- [Main Results](#main-results)
- [The Scaling Law of Experience](#the-scaling-law-of-experience)
- [Inheritance of the Experience Library](#inheritance-of-the-experience-library)
- [Case Study](#case-study)
- [Discussion](#discussion)
- [Citation](#citation)

---

## 🎯 Introduction

Welcome to **F**orward **L**earning from **Ex**perience (FLEX), a novel learning paradigm that shifts learning from modifying model parameters to constructing and leveraging an evolvable experience library.

By continuously expanding and refining this library, agents can progressively acquire deeper insights and knowledge, enhancing their cognitive capabilities with accumulated experiences.

<div align="center">
<img src="asset/front_pic.png" alt="FLEX Overview" width="800px">
<br>
<em>Overview of the FLEX paradigm showing the interaction between agents and the experience library</em>
</div>

### 🎯 Experimental Results

We conduct extensive experiments across diverse challenging scientific domains:

- **AIME25** (Olympiad-level mathematics): Improvement from **40% to 63.3%**
- **USPTO50k** (Chemical retrosynthesis): Improvement from **20% to 30%**
- **ProteinGym** (Protein fitness prediction): Substantial improvements in capacity of reasoning and knowledge leverage

---

## 🌟 Key Contributions

### 1️⃣ A New Learning Paradigm for the Agentic Era
We propose **FLEX**, a new learning paradigm for the agentic era. It redefines learning as a forward exploration and experience distillation process, enabling LLM agents to evolve dynamically without gradient-based tuning.

### 2️⃣ Comprehensive Framework
We provide a comprehensive framework for FLEX, including a unified mathematical formulation with theoretical justifications, a practical instantiation with concrete mechanisms, and an empirical demonstration of its effectiveness on diverse scientific benchmarks.

### 3️⃣ Scaling Law Discovery
We discover and empirically validate a **scaling law** for the experience library, showing that agent performance scales predictably with accumulated knowledge and revealing a path towards a collaborative experience ecosystem.

### 4️⃣ Intelligence Inheritance
We introduce and demonstrate the principle of **intelligence inheritance**, where distilled experience can be transferred between agents in a plug-and-play manner, enabling instant knowledge assimilation and bypassing redundant learning.

---

## 🔬 Methodology

FLEX introduces a fundamentally different approach to machine learning by focusing on **experience accumulation** rather than parameter optimization.

<div align="center">
<img src="asset/method_pic.png" alt="FLEX Methodology" width="800px">
<br>
<em>Comparison between gradient-based learning and FLEX, highlighting the interaction among the actor π, updater μ, and experience library ℰ</em>
</div>

The system comprises three main components:

- **`π` (Actor)**: Executes tasks using available experience
- **`μ` (Updater)**: Refines and expands the experience library
- **`ℰ` (Experience Library)**: Stores and organizes learned knowledge

---

## 📊 Main Results

FLEX achieves **consistent and significant improvements** across diverse scientific domains, demonstrating its effectiveness as a universal learning paradigm.

### Domain Highlights

#### 🔢 Mathematics (AIME25 • GSM8k)
- **Peak Improvement**: 40% → 63.3%
- **GPT-4 on GSM8k**: 93.8% → 95.9%
- **Relative Gain**: +58.7%

#### ⚗️ Chemistry (USPTO50k Retrosynthesis)
- **Best Model Gain**: 20% → 30%
- **Gemini-2.5-Pro**: 9% → 18%
- **Relative Gain**: +100%

#### 🧬 Biology (ProteinGym Fitness)
- **Average Improvement**: +10.8 points
- **Claude-Sonnet-4**: 46.0 → 59.7
- **Improvement**: +0.10 Spearman ρ

### Detailed Results Table

| Benchmark | Models | LLM | ICL | ReAct | FLEX |
|-----------|--------|-----|-----|-------|------|
| **Math** |
| AIME25 | Claude-Sonnet-4 | 40.0 | 30.0 (-10.0) | 50.0 (+10.0) | **63.3 (+23.3)** |
| AIME25 | DeepSeek-V3.1-Terminus | 56.7 | 53.3 (-3.3) | 60.0 (+3.3) | **66.6 (+10.0)** |
| GSM8k | GPT-3.5 | 80.8 | 81.4 (+0.6) | 78.5 (-2.3) | **83.3 (+3.3)** |
| GSM8k | GPT-4 | 93.8 | 94.2 (+0.4) | 94.0 (+0.2) | **95.9 (+2.1)** |
| GSM8k | Llama-3.2-1B | 74.3 | 75.8 (+1.5) | 71.0 (-3.3) | **80.9 (+6.6)** |
| GSM8k | Llama-3.2-3B | 78.4 | 78.8 (+0.4) | 74.5 (-3.9) | **81.1 (+2.7)** |
| **Chemistry** |
| USPTO50k | GPT-5 | 9.0 | 14.0 (+5.0) | 12.0 (+3.0) | **16.0 (+7.0)** |
| USPTO50k | Gemini-2.5-Pro | 9.0 | 15.0 (+6.0) | 12.0 (+3.0) | **18.0 (+9.0)** |
| USPTO50k | Claude-Sonnet-4.5 | 20.0 | 24.0 (+4.0) | 23.0 (+3.0) | **30.0 (+10.0)** |
| **Biology** |
| ProteinGym | DeepSeek-V3.1-Terminus | 47.9 | 48.9 (+1.0) | 48.6 (+0.7) | **56.8 (+8.9)** |
| ProteinGym | GPT-OSS-120B | 47.7 | 49.8 (+2.1) | 51.5 (+3.8) | **57.3 (+9.6)** |
| ProteinGym | Claude-Sonnet-4 | 46.0 | 49.8 (+3.8) | 50.2 (+4.2) | **59.7 (+13.7)** |

### 💡 Key Takeaways

✓ **Sample Efficiency**: FLEX learns from only 49-50 examples per benchmark, achieving substantial improvements without massive datasets

✓ **Universal Paradigm**: Consistent gains across diverse domains (Math, Chemistry, Biology) demonstrate broad applicability

✓ **Parameter-Free Learning**: All improvements achieved without gradient-based updates or model fine-tuning

---

## 📈 The Scaling Law of Experience

FLEX demonstrates **predictable scaling behavior**: agent performance improves systematically as the experience library grows, revealing three distinct scaling regimes.

<div align="center">
<img src="asset/fig-td.png" alt="Scaling Law" width="800px">
<br>
<em>Training dynamics on GSM8K across 5 epochs showing how performance scales with experience library size</em>
</div>

### Three Scaling Regimes

#### 📈 Training Scaling
Power-law relationship between library size and training accuracy
- **Performance**: 81.2% → 94.2%
- **Library Growth**: 1,001 → 1,904 items

#### 🎯 Generalization Scaling
Consistent test accuracy improvement with reduced variance
- **Test Performance**: 81.3% → 83.3%
- **Baseline**: Beats 80.8% with stable predictions

#### 🔄 Experience Growth
Logistic curve: rapid expansion then selective refinement
- **Growth Rate**: +576 (Epoch 1→2) → +64 (Epoch 4→5)
- **Behavior**: Intelligent coverage and quality refinement

### 💡 A New Scaling Paradigm

Beyond traditional scaling (parameters, compute), FLEX introduces **scaling with experience** — a principled framework for continuous improvement through knowledge accumulation, offering predictable performance gains without parameter updates.

---

## 🔄 Inheritance of the Experience Library

The experience library is **portable and reusable** — it can be seamlessly transferred across different agents, enabling two powerful effects that transcend traditional model boundaries.

### 📥 Distillation Effect (Strong → Weak)

Expertise from top-performing models can **uplift weaker ones** without individual fine-tuning. One powerful agent's exploration benefits an entire fleet.

**🔬 USPTO50k Example:**
- Claude-4.5 → Gemini-2.5-Pro: **+11 points**
- Cost-Effective Path: **1 train → N deploy**

### 📤 Generality Effect (Weak → Strong)

Experience from weaker models provides **substantial benefits to stronger ones**. Learned strategies are model-agnostic, capturing fundamental reasoning patterns.

**🔢 AIME25 Example:**
- Claude-4 → DeepSeek-V3.1: **+6.7 points**
- Performance Match: **= Self-trained**

### Detailed Transfer Results

<details>
<summary><b>📊 View Detailed Transfer Tables</b></summary>

#### AIME25 Transfer Results

| Model | ReAct | + Claude | + DeepSeek |
|-------|-------|----------|------------|
| Claude-Sonnet-4 | 50.0 | 63.3 (+13.3) | 66.7 (+16.7) |
| DeepSeek-V3.1-Terminus | 60.0 | 66.7 (+6.7) | 66.7 (+6.7) |

#### USPTO50k Transfer Results

| Model | ReAct | + GPT | + Gemini | + Claude |
|-------|-------|-------|----------|----------|
| GPT-5 | 12.0 | 16.0 (+4.0) | 18.0 (+6.0) | 15.0 (+3.0) |
| Gemini-2.5-Pro | 12.0 | 14.0 (+2.0) | 18.0 (+6.0) | 23.0 (+11.0) |
| Claude-Sonnet-4.5 | 23.0 | 28.0 (+5.0) | 30.0 (+7.0) | 30.0 (+7.0) |

#### ProteinGym Transfer Results

| Model | ReAct | + Qwen | + DeepSeek |
|-------|-------|--------|------------|
| GPT-OSS | 51.5 | 55.0 (+3.5) | 56.6 (+5.1) |

</details>

### 🌐 Towards Universal Experience Libraries

These inheritance properties open a path to creating **universal experience libraries** — single, reusable knowledge modules that can enhance entire AI ecosystems without individual training, enabling a collaborative intelligence paradigm.

---

## 🔍 Case Study

Explore how FLEX's experience library **corrects critical failures** across three scientific domains by injecting domain-specific knowledge and procedural guidance.

### 🔢 Mathematics: Geometric Constraint Reasoning

<div align="center">
<img src="asset/aime_case.png" alt="Mathematics Case Study" width="800px">
</div>

The problem-solving trajectories reveal **fundamental reasoning gaps** in baseline approaches. The naive LLM fails by **decoupling geometric constraints**, leading to infeasible side lengths. The ReAct agent, while more structured, drifts into **special-case assumptions** without verifying global consistency.

FLEX transforms this process by **injecting structured procedural knowledge**. By retrieving a **reusable algebraic template** and **critical feasibility checks**, it directly addresses core LLM limitations of logical drift and constraint violation. The distilled experience transforms the agent's process from heuristic-driven exploration into a **deterministic solve-verify loop**, enabling systematic discovery of correct parameters.

### ⚗️ Chemistry: Retrosynthesis Disconnection Strategy

<div align="center">
<img src="asset/retro_case.png" alt="Chemistry Case Study" width="800px">
</div>

The trajectories expose a **critical gap in domain-specific reasoning**. Both naive LLM and vanilla ReAct make the same fundamental error: despite correctly identifying the **mesylate group**, they misidentify the disconnection point by prioritizing a plausible but incorrect **N-alkylation pathway**.

FLEX succeeds by leveraging its experience library to **bridge this knowledge gap**. It retrieves an **explicit template** that overrides the flawed heuristic and enforces the canonical **O-S bond disconnection**. The experience library functions as an **external knowledge substrate**, injecting proven procedural scaffolds and domain-specific constraints into the agent's workflow.

### 🧬 Biology: Protein Fitness Landscape Navigation

<div align="center">
<img src="asset/protein_case.png" alt="Biology Case Study" width="800px">
</div>

This case demonstrates how agents learn from a **deliberately designed experience library** — golden rules, warnings, and core know-how. Unlike math and retrosynthesis, protein-fitness prediction rarely admits absolute right/wrong answers; instead, useful guidance must be distilled from **empirical trial trajectories** and **cross-validation signals**.

The library captures those trajectories as **reusable micro-strategies** and **failure patterns**, enabling the agent to adapt a generic regression objective to the idiosyncrasies of specific proteins. By overlaying **proven procedural scaffolds** onto the frozen LLM's reasoning, the experience library encourages more valuable and diverse explorations of the fitness landscape.

---

## 💭 Discussion

The aspiration to create intelligent agents that **evolve through lived experience** is a **long-standing** and **central theme** in artificial intelligence. This discussion connects our research to this enduring quest, reflecting on potential futures and historical context. We frame our contributions not as conclusions, but as a humble step in an ongoing, collective journey.

### 🔄 Toward Continuous Learning

**🎯 Goal:** A central goal in AI is to enable agents to **learn continuously from their interactions**, much like living organisms do. This pursuit hints at a future where AI systems are not static artifacts, but dynamic partners capable of adapting in real time.

**📚 Historical Context:** For years, the research community has explored various avenues toward this goal, often seeking learning paradigms that are more **"forward-looking" than traditional back-propagation**. However, most approaches have been constrained to numerical optimization tasks.

**✨ Our Contribution:** The semantic capabilities of modern LLMs offer a new lens for this quest. It becomes possible to explore learning not only as a numerical optimization task but as a **process of reasoned reflection**. Our explorations suggest this is a worthwhile direction, raising the possibility for a new generation of AI systems whose learning processes are **inherently more auditable and aligned with a lifelong learning model**.

### 🌐 Heading to a Collective Wisdom

**🎯 Goal:** Beyond individual capability, another grand challenge is fostering a form of **collective intelligence**, mirroring how human progress is built upon shared knowledge. One can envision a future where a global network of specialized agents collaborate, forming a collective scientific mind to accelerate progress on humanity's greatest challenges.

**📚 Historical Context:** A key historical obstacle to this vision has been the **absence of a robust medium to inherit wisdom across distinct AI agents**. Traditional approaches embedded knowledge within model parameters, making transfer and collaboration difficult.

**✨ Our Contribution:** The concept of **decoupling learned experience from an agent's internal parameters** represents a hopeful path forward. Our explorations suggest that distilled experience can indeed serve as a **viable medium for inheritance**, adding a small contribution to the larger effort of building a foundation upon which a more synergistic AI ecosystem might one day be built.

### 🔍 Learning in a Transparent Way

**🎯 Goal:** Integral to the future of AI is the development of systems whose **reasoning is transparent**. This points toward a future where human-AI collaboration is built on a foundation of shared understanding, which is crucial for their integration into critical societal functions.

**📚 Historical Context:** The **"black box" nature of many deep learning models** has presented a persistent barrier to this goal. Understanding why a model makes certain decisions has remained a fundamental challenge in the field.

**✨ Our Contribution:** An experience-driven learning paradigm inherently addresses this challenge. When an agent's growth is chronicled as a series of **explicit, human-readable experiences**, its evolution becomes an open book. This transparency provides a direct mechanism for **meaningful human-in-the-loop interaction**, allowing experts to understand, guide, and even enrich an agent's learning journey. It represents a step toward a more white-box model of AI development, where the process of learning is as important as the final performance.

---

> _In conclusion, the ideas explored here are offered as a contribution to an ongoing conversation. It is our sincere hope that this work serves as one humble effort for the field, contributing to a future where AI evolves as a more dynamic, collaborative, and transparent partner in the human endeavor._

---

## 🚀 Getting Started

### Installation

```bash
# Clone the repository
git clone https://github.com/GenSI-THUAIR/FLEX.git
cd FLEX

# Install dependencies
pip install -r requirements.txt
```

### Quick Start

```python
# Coming soon - example code will be added
```

---

## 📚 Citation

If you use FLEX in your research, please cite our paper.

```bibtex
@article{flex2025,
  title={FLEX: Inheritable Intelligence via Forward Learning from Scaling Experience},
  author={Cai, Zhicheng and Guo, Xinyuan and Pei, Yu and Feng, Jiangtao and Zhang, Ya-Qin and Ma, Wei-Ying and Wang, Mingxuan and Zhou, Hao},
  journal={arXiv preprint},
  year={2025}
}
```

---

## 📬 Contact

For questions and discussions, please contact:
- **Hao Zhou**: [zhouhao@air.tsinghua.edu.cn](mailto:zhouhao@air.tsinghua.edu.cn)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**[⭐ Star on GitHub](https://github.com/GenSI-THUAIR/FLEX)** | **[📖 Read the Paper](#)** | **[🌐 Visit Website](https://gensi-thuair.github.io/FLEX)**

**Made with ❤️ by the FLEX Team**

© 2025 FLEX Project. All rights reserved.

</div>
