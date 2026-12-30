# José Carlos Perales Quiroga
**Independent Researcher — Theoretical Biology, Viability Control, Agent-Based Modeling, & Open-Weight AI**

[![Zenodo Archive](https://img.shields.io/badge/Zenodo-Preprints-blue)](https://zenodo.org/search?q=metadata.creators.person_or_org.name:%22Jos%C3%A9%20Carlos%20Perales%20Quiroga%22)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-JPQ24-yellow)](https://huggingface.co/JPQ24)
[![GitHub](https://img.shields.io/badge/GitHub-Repositories-black)](https://github.com/JPQ-exp)
[![X / Contact](https://img.shields.io/badge/Contact-X%20%2F%20Email-informational)](https://x.com/PeralesQuiroga)

---

## Welcome

Welcome to my research hub. Across a unified program spanning mathematical biology, non-equilibrium thermodynamics, agent-based modeling (ABM), and open-weight language models, my work investigates a central foundational question:

> **How do open, resource-constrained systems preserve physical viability inside strict survival boundaries while reasoning and adapting in an uncertain world?**

Rather than treating agency, purpose, or safety as detached abstractions, this work grounds them in conservation laws, geometric viability cones, controlled ablation benchmarks, and compact deployable models. Whether you are visiting from theoretical biology, control engineering, complexity science, or open-source AI, the guide below points directly to the best entry points.

---

## Start Here: Research Pillars & Entry Points

### 1. Theoretical Biology & Biosemiotics (*Axiomatic Dissipative Agency*)
A formal mathematical framework unifying Aubin’s viability theory, Kooijman’s dynamic energy budgets, Riemannian optimal control, and measurable semiotic closure—published in both a complete foundational treatise and an accessible undergraduate-level formulation.

* **Foundational Treatise (Full Proofs & Benchmarks):** *Axiomatic Dissipative Agency: A Thermodynamic, Semiotic, and Variational Foundation for Embodied Autonomous Systems*  
  [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24200136.svg)](https://doi.org/10.5281/zenodo.24200136)
* **Accessible Mathematical Introduction:** *A Vector-Geometric Framework for Autonomous Viability and Metabolic Allocation*  
  [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24883060.svg)](https://doi.org/10.5281/zenodo.24883060)

# Autonomous Viability 2

**A Complete Vector-Geometric and Differential Framework Across Biological Scales**

📄 **[Read the Paper (PDF)](./Autonomous_Viability_2.pdf)** | 🔗 **[[Zenodo DOI](https://doi.org/10.5281/zenodo.XXXXXXX)](https://doi.org/10.5281/zenodo.25811517)]**

## Overview

*Autonomous Viability 2* is a self-contained mathematical framework connecting physical conservation laws, prebiotic reaction kinetics, cellular homeostasis, layered sensory–control agency, and ecological carrying capacity. Rather than relying on ad-hoc reward functions or advanced mathematical machinery, every scale is formulated using undergraduate linear algebra, multivariable gradients, single-variable optimization, and two-dimensional differential and difference equations.

## What Is Covered

* **Physical Rules & Fission:** Finite-temperature thermal noise and Landauer belief-update costs, additive mass conservation, and column-sum conditions for mass-preserving division.
* **Thermodynamic Gates & Horizons:** Smooth Boltzmann/sigmoid switching, spherical cooling ceilings, signaling limits, optimal cruise speeds, Kramers memory–catalysis separation, and symmetric barrier-graph basins.
* **Prebiotic Kinetics:** Leaky nucleation breaking the zero state, unique self-inhibited waste equilibria, and Perron–Frobenius catalytic ignition.
* **Cellular Homeostasis:** Logarithmic barrier shadow prices, dynamic valuation-covector conservation, orthogonal drift-free projection, autophagy passivity, and energy-observability stabilization.
* **Layered Agency & Ecology:** Scalar sensory cone collapse, damped second-order tracking with Jury stability and entropy export, deadbeat noise amplification, and Liebig energetic–spatial carrying capacity.

## Compile from Source

To build the PDF locally from the LaTeX source, run `pdflatex Autonomous_Viability_2.tex` (run twice to resolve cross-references and citations).

---

### 2. Open-Weight Systems & Reasoning LLMs (`JPQ24` on Hugging Face)
Alongside theoretical and simulation work, I fine-tune, benchmark, and release quantized open-weight models and curated datasets on Hugging Face under **[`JPQ24`](https://huggingface.co/JPQ24)**—focusing on systems thinking, open-system thermodynamics, anti-sycophancy, and edge deployment.

| Model / Artifact | Foundation & Focus | Verified Highlights | Link |
| :--- | :--- | :--- | :--- |
| **`Granite-4.1-3B-Natural-Synthesis-ADA-Q4_K_M-GGUF`** | `ibm-granite/granite-4.1-3b` (`--imatrix` GGUF, ~2.16 GiB) blending *Thinking in Systems* & `ADA 2.0` | **82.35%** on Open-Systems Thermo & Flow probe (+11.76 pts vs. vanilla `Q4_K_M`), **+6.52 pts** `tinyArc`, **100%** `<synthesis>` + JSON tool compliance | [`JPQ24/Granite-4.1-3B-Natural-Synthesis-ADA-Q4_K_M-GGUF`](https://huggingface.co/JPQ24/Granite-4.1-3B-Natural-Synthesis-ADA-Q4_K_M-GGUF) 
| **`Contrarian-GGUF`** | `Meta-Llama-3.1-8B-Instruct` LoRA-merged GGUF (`Q4_K_M`, `Q5_K_M`, `Q8_0`) | Sycophancy-resistant dialectical reasoning, eliminates false-positive over-refusals, **78.47%** College Biology, **81.84%** `tinyHellaswag`, **67.91%** `tinyGSM8k` | [`JPQ24/Contrarian-GGUF`](https://huggingface.co/JPQ24/Contrarian-GGUF) |
|

---

## Archive Overview

| Platform | Scope | Access |
| :--- | :--- | :--- |
| **Zenodo** | ~30 formal preprints, mathematical addenda, and technical reports | [Zenodo Archive](https://zenodo.org/search?q=metadata.creators.person_or_org.name:%22Jos%C3%A9%20Carlos%20Perales%20Quiroga%22]) |
| **GitHub** | 15+ simulation engines, ABM environments, and reproducible benchmarks | [`github.com/JPQ-exp`](https://github.com/JPQ-exp) |
| **Hugging Face** | 83+ open-weight model releases and versioned research datasets | [`huggingface.co/JPQ24`](https://huggingface.co/JPQ24) |

---

## Collaboration & Open Science

All theoretical derivations, evaluation transcripts, and simulation benchmarks are shared openly for independent inspection, replication, and critique.

If you are a researcher, student, or engineer working in **viability theory, agent-based modeling, safe robotics, biosemiotics, or compact reasoning LLMs**, you are warmly invited to run the benchmarks, test the `JPQ24` GGUF models locally via `llama.cpp` or Ollama, or reach out to discuss collaborations.

* **X (Twitter):** [`@PeralesQuiroga`](https://x.com/PeralesQuiroga)
* **Email:** `[jose_cpq2@hotmail.com]`
