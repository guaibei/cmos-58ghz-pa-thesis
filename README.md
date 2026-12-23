<div align="center">

# 5.8 GHz 65nm CMOS Wideband RF Power Amplifier

**高输入带宽高效率 5.8 GHz CMOS 射频功率放大器设计 · 中山大学校级优秀本科毕业论文**

<p>
  <a href="#中文解读">中文解读</a> &nbsp;·&nbsp; <a href="#english-summary">English Summary</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="docs/SYSU_Undergraduate_Thesis_5.8GHz_CMOS_PA.pdf"><b>📄 阅读完整论文 PDF (70 页)</b></a>
</p>

<p>
  <img src="https://img.shields.io/badge/SYSU-Outstanding_Thesis_2026-111827?style=flat-square" alt="Thesis" />
  <img src="https://img.shields.io/badge/Supply-1.8_V-1E3A5F?style=flat-square" alt="Supply" />
  <img src="https://img.shields.io/badge/BW_in,LS-3.00_GHz_(%2B47.8%25)-0F766E?style=flat-square" alt="BW" />
  <img src="https://img.shields.io/badge/Peak_PAE-36.5%25-475569?style=flat-square" alt="PAE" />
</p>

</div>

---

## 抽象拓扑与消融对比 / Topology & Ablation

<div align="center">
  <img src="assets/pa_topology.svg" alt="5.8 GHz CMOS PA Abstract Topology" width="100%" />
  <br /><br />
  <img src="assets/pa_ablation.png" alt="Input Bandwidth and Gain Ablation" width="100%" />
</div>

---

<a id="中文解读"></a>

## 中文解读

**本科毕业设计 · 2026.01–2026.06 · Cadence SpectreRF · 65 nm CMOS**

四组对照采用[论文表 4-7，PDF 第 58 页](docs/SYSU_Undergraduate_Thesis_5.8GHz_CMOS_PA.pdf#page=58)，输入功率为 8.5 dBm。表 4-8 用于跨文献对比，所列 18.5 dB 未用于下述同条件增益比较。

### 1. 研究背景与核心思路

紧凑型 CMOS 射频功放在 **5.8 GHz** 附近常受限于输入匹配带宽偏窄，导致宽带信号失真与回波损耗恶化。本论文设计了一款 **1.8 V 供电**的全差分 Cascode（Class-AB 偏置）功放架构，重点通过**奇偶模极交错（Pole-Interleaving）宽带输入匹配网络**配合 **Cripps 负载牵引输出匹配**，在保持增益与效率的同时大幅拓宽大信号输入匹配带宽。

### 2. 主要原理图前仿结果（TT 27 °C，理想无源假设）

| 指标 | 极点重合基准 | 本文宽间距极交错 | 变化 |
| :--- | :---: | :---: | :---: |
| 大信号输入匹配带宽（`\|S11,LS\| ≤ −10 dB`） | `2.03 GHz` | **`3.00 GHz`** | **+47.8%** |
| 大信号峰值增益 | `16.2 dB` | **`17.9 dB`** | **+1.7 dB** |
| 饱和输出功率（`Psat`） | — | **`17.2 dBm`** | — |
| 峰值功率附加效率（`PAE`） | — | **`36.5%`** | — |

论文同时补充了**去除二次谐波加强支路（2.39 GHz / 16.5 dB）**与**窄间距交错（2.71 GHz / 17.2 dB）**两组消融对照，从物理上验证了双极点交错拓宽带宽的机理。

### 3. 工程反思：为什么未继续推进物理版图？

本课题在原理分析、对照实验和原理图前仿结果上均验证了可行性；但在准备迈入物理版图阶段时，我评估发现所设定的无源电感/变压器参数（如高 Q 值与理想耦合假设）在真实 65nm 硅片版图和电磁寄生环境下难以直接实现。因此，论文务实止步于原理图可行性验证阶段，没有强行拼接失真的版图闭环。

---

<a id="english-summary"></a>

## English Summary

### Motivation & Architecture

Compact CMOS power amplifiers near **5.8 GHz** often suffer from narrow input matching bandwidth. This **Sun Yat-sen University Outstanding Undergraduate Thesis** investigates a **1.8 V** differential Cascode (Class-AB biased) PA combining an **even/odd-mode pole-interleaving** input balun network with a **Cripps load-pull** output transformer.

### Ablation results at 8.5 dBm input, TT 27 °C

The four-way schematic comparison uses Table 4-7 of the thesis, with ideal passive components.

| Metric | Coincident poles | No second-harmonic enhancement branch | Narrow-Spacing | Wide-Spacing (Proposed) |
| :--- | :---: | :---: | :---: | :---: |
| Large-signal input BW (`\|S11,LS\| ≤ −10 dB`) | `2.03 GHz` | `2.39 GHz` | `2.71 GHz` | **`3.00 GHz (+47.8%)`** |
| Peak large-signal gain | `16.2 dB` | `16.5 dB` | `17.2 dB` | **`17.9 dB (+1.7 dB)`** |

Additional key metrics: **`Psat = 17.2 dBm`**, **peak `PAE = 36.5%`**.

### Honest Engineering Reflection (Schematic vs. Layout)

The pole-interleaving principle proved effective in theory and schematic ablation. Before proceeding to physical layout, evaluating the required passive `Q` and coupling assumptions showed they were overly optimistic for direct realization in real 65nm silicon. Rather than making an unrealistic layout claim, this thesis intentionally concludes at the schematic feasibility stage and notes the gap between ideal-passive pre-sim and EM/PEX-verified tapeout silicon.

> **NDA Notice**: No foundry PDK files, raw Cadence OA libraries, or transistor-level layouts are hosted in this repository.

---

<div align="center">
  <sub>Author: Yu Jilie (B.Eng., Sun Yat-sen University → M.Eng., Peking University) · <a href="mailto:2601210535@stu.pku.edu.cn">2601210535@stu.pku.edu.cn</a></sub>
</div>
