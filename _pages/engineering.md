---
permalink: /engineering/
title: "Research Engineering"
author_profile: true
redirect_from:
  - /engineering.html
---

### BioDynaSpec · Protein dynamics generation

I independently implemented the research codebase. The preprocessing pipeline aligns molecular dynamics trajectories and decomposes them into frequency bands. The same codebase handles distributed training, sampling, and evaluation against held-out trajectories. [Paper](/publication/2026-icml-biodynaspec) · [Code](https://github.com/Linmj-Judy/BioDynaSpec)

### SciGap · Executable experiments

I built a workflow that turns scientific findings into tasks an agent can investigate with code. Its evaluation captures the steps an agent took and whether those steps support the reported result. [Project overview](/#scigap)

### MiniMax · Foundation model evaluation

I built concurrent code execution sandboxes and test harnesses for reasoning and coding benchmarks. By replaying failed runs, we could identify errors in the harness before using the scores to compare model versions. [M1 report](/publication/2025-minimax-m1) · [M2 report](/publication/2026-minimax-m2)

### iQuestLab · Scientific feedback for post-training

I built distributed verification services that run scientific models and tools on batches of candidate answers. The resulting feedback supports reward modeling and post-training for scientific reasoning.
