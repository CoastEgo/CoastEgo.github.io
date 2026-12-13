---
title: "Gradient-based inference for two microlensing events"
date: 2026-03-02
draft: false
math: true
featured: 2
short_title: "Event modeling"
topic: "Gradient-based inference"
description: "Hamiltonian Monte Carlo samples both Point and Finite modes of the close planetary solution in KMT-2025-BLG-1314."
images: ["/images/mcmc-vs-hmc.png"]
paper_title: "KMT-2025-BLG-1314 and KMT-2025-BLG-1392: two microlensing planetary/brown-dwarf candidates analyzed with differentiable code"
authors: "Haibin Ren, Weicheng Zang, Wei Zhu et al."
journal: "RAA"
paper_url: "https://doi.org/10.1088/1674-4527/ae6f92"
arxiv: "2603.01735"
code_url: "https://github.com/CoastEgo/microlux"
---

We used [microlux](/works/microlux/) to model KMT-2025-BLG-1314 and KMT-2025-BLG-1392. Both events admit several solutions. For the close planetary solution of KMT-2025-BLG-1314, we tested whether Hamiltonian Monte Carlo (HMC) could sample both modes of the Point/Finite degeneracy.

![MCMC vs HMC](/images/mcmc-vs-hmc.png)

Caption: Comparison of a traditional ensemble MCMC sampler (left) and HMC (right) for KMT-2025-BLG-1314. The two runs are initialized at the Planet Close Point and Planet Close Finite modes. With gradients from the differentiable model, HMC converges to a consistent posterior, while the conventional sampler remains strongly initialization-dependent.

Accurate derivatives from `microlux` help HMC explore correlated, high-dimensional parameter spaces efficiently. The mixing result above applies specifically to the two modes shown. Other discrete solutions may still require separate searches.

Astrophysically, the favored solutions correspond to \(\log q \sim -3.5\) for the planetary branch of KMT-2025-BLG-1314, \(\log q > -1.5\) for the binary branch, and \(\log q \sim -1.3\) for KMT-2025-BLG-1392.
