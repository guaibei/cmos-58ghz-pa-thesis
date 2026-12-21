# 5.8 GHz 65nm CMOS Wideband RF Power Amplifier — Thesis Summary

> Public summary of my **Sun Yat-sen University Outstanding Undergraduate Thesis** (2026.01–2026.06).  
> **NDA / PDK Notice**: No foundry PDK files, device models, raw Cadence OA libraries, or transistor-level schematics are published here.

## Motivation

Narrowband input matching limits the usable bandwidth of compact CMOS power amplifiers near 5.8 GHz. This thesis studies whether **even/odd-mode pole-interleaving** input matching combined with **Cripps load-pull** output matching can widen large-signal input bandwidth without sacrificing output power or efficiency.

## High-Level Topology

```mermaid
flowchart LR
  IN["RF Input"] --> BAL1["Input Balun +<br/>Pole-Interleaving Network"]
  BAL1 --> AMP["1.8 V Differential Cascode<br/>(Class-AB Bias)"]
  AMP --> BAL2["Output Transformer<br/>(Cripps Load-Pull Match)"]
  BAL2 --> OUT["RF Output (50 Ω)"]
```

## Key Schematic Pre-Simulation Results (TT, 27 °C, 1.8 V Supply)

*All metrics below are **ideal-passive schematic pre-simulation** results comparing the proposed wide-spacing pole-interleaving topology against a conventional single-pole baseline.*

| Metric | Single-Pole Baseline | Wide-Spacing Pole-Interleaving | Change |
| :--- | :---: | :---: | :---: |
| Large-signal input matching BW (`\|S11,LS\| ≤ −10 dB`) | 2.03 GHz | **3.00 GHz** | **+47.8%** |
| Peak large-signal gain | 16.2 dB | **17.9 dB** | **+1.7 dB** |
| Saturated output power (`Psat`) | — | **17.2 dBm** | — |
| Peak Power-Added Efficiency (`PAE`) | — | **36.5%** | — |

Ablation variants (narrow-spacing coupling and removing the auxiliary inductive peaking branch) were also compared to verify the physical mechanism behind the dual-pole response.

## Honest Engineering Reflection (Why Layout Was Stopped)

While the pole-interleaving mechanism proved feasible in principle and in schematic-level ablation, evaluating the passive assumptions prior to physical layout showed that the required high-`Q` inductors / ideal transformer coupling factors are overly optimistic for direct realization in a real 65nm silicon layout. Rather than pursuing an unrealistic layout claim, the work concludes honestly at the schematic feasibility stage and documents the gap between ideal-passive pre-sim and realizable EM/PEX-verified silicon.

## 📄 Full Thesis PDF (70 pages, Chinese)

👉 **[SYSU_Undergraduate_Thesis_5.8GHz_CMOS_PA.pdf](docs/SYSU_Undergraduate_Thesis_5.8GHz_CMOS_PA.pdf)**

## Contact

- Author: Yu Jilie (B.Eng., Sun Yat-sen University → M.Eng., Peking University) · `2601210535@pku.edu.cn`
