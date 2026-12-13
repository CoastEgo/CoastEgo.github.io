---
title: "CausticFlow for binary microlensing"
date: 2026-07-06
draft: false
math: true
featured: 3
short_title: "CausticFlow"
topic: "Neural posterior estimation"
description: "Find starting points for binary-lens modeling from irregular light curves. Local refinement recovered 7 of 10 real events in our test."
images: ["/images/causticflow-overview.png"]
paper_title: "CausticFlow: An Efficient Machine Learning Framework Combining Neural Differential Equations and Normalizing Flows for Binary Microlensing Parameter Inference"
authors: "Haibin Ren and Wei Zhu"
journal: "AJ"
paper_url: "https://doi.org/10.3847/1538-3881/aeb115"
arxiv: "2607.04955"
---

In this [paper](https://doi.org/10.3847/1538-3881/aeb115), we introduce `CausticFlow`, a machine-learning framework for binary microlensing inference that combines Neural CDEs with normalizing flows. The model is designed for irregularly sampled light curves with gaps, and it learns posterior distributions that can capture both parameter correlations and multi-modal structure.

The main idea is not to replace detailed event modeling, but to make it much faster to find good solutions. Once trained on simulated KMTNet-like light curves, `CausticFlow` can generate posterior samples in a fraction of a second and provide strong initial guesses for downstream local optimization. With ten posterior-guided local optimizations, the workflow recovers the input-model fit quality for about 80% of simulated events and improves the precision of key binary-lens parameters such as \(q\) and \(s\).

We also test the framework on 10 real binary microlensing events from the 2023--2025 seasons. Despite mismatches between the simulations and real observations, the method recovers the reference solutions, light-curve morphology, and lens geometry for 7 of the 10 events after simple local refinement, with a computational cost of about 10 CPU minutes per event. This makes `CausticFlow` a practical proposal engine for systematic modeling in future large microlensing surveys such as Roman, CSST, and ET.

![CausticFlow overview](/images/causticflow-overview.png)

Caption: Schematic overview of `CausticFlow`. The framework first encodes an irregular microlensing light curve with a Neural CDE-based representation, then uses a conditional normalizing flow to generate samples from the learned binary-lens posterior.
