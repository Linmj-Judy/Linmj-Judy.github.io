---
permalink: /
title: "Mujie Lin"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="home-page" markdown="1">

I am **Mujie Lin (林慕婕)**, a master’s student in Computer Science and Technology at [Peking University](https://www.pku.edu.cn/). I work with [Prof. Jie Chen](https://www.ece.pku.edu.cn/info/1046/2492.htm) in the [AIMIA Lab](https://aimia-pku.github.io/) and am co-supervised by [Prof. Youdong Mao](https://www.aais.pku.edu.cn/info/1424/2799.htm). I studied biotechnology and minored in computer science at [South China University of Technology](https://www.scut.edu.cn/).

I study **generative models and reasoning agents for scientific discovery**. In BioDynaSpec, I developed a diffusion model for how proteins move over time. In BeziCast, I worked on making diffusion inference faster for images and video. My work at MiniMax and iQuestLab asks how a model can use computational feedback to check its reasoning and improve its next attempt.

## Research Interests

* **Generative models and scientific foundation models.** I study how to represent molecular motion across time scales and how to reduce the cost of diffusion inference. See [BioDynaSpec](/publication/2026-icml-biodynaspec), [BeziCast](/publication/2026-bezicast), and [PhiFold](/publication/2026-phifold).
* **Scientific reasoning and agents.** I study how agents use tools, keep track of evidence across experiments, and test scientific claims. See [SciGap](#scigap) and [OpenAI4S](/publication/2026-openai4s).
* **Foundation model post-training and evaluation.** I build tasks whose results can be checked by running code or scientific tools. At iQuestLab, I use this feedback to train scientific language models.

## Selected Research

<div class="home-publication" markdown="1">
<div class="home-pub-venue">ICML 2026</div>
<div class="home-pub-body" markdown="1">
**[BioDynaSpec](/publication/2026-icml-biodynaspec)**

**Mujie Lin**, Yutian Liu, Yudi Guo, et al. · **First author**

Proteins move on several time scales. I developed the spatio-spectral autoregressive diffusion framework and independently implemented the full pipeline, from molecular dynamics preprocessing to training, sampling, and trajectory evaluation.

[Paper](https://proceedings.mlr.press/v306/lin26x.html) · [Code](https://github.com/Linmj-Judy/BioDynaSpec)
</div>
</div>

<div class="home-publication" markdown="1">
<div class="home-pub-venue">NeurIPS 2026</div>
<div class="home-pub-body" markdown="1">
**[BeziCast](/publication/2026-bezicast)**

Lei Zhu, **Mujie Lin**, Ruochong Zheng, et al. · **Co-first author**

We forecast intermediate denoising representations along Bézier curves to skip computation during diffusion sampling. Without retraining, BeziCast speeds up FLUX.1 by up to 4.79× and HunyuanVideo by up to 4.11×.

[Paper](https://arxiv.org/abs/2610.16448)
</div>
</div>

<div class="home-publication" markdown="1">
<div class="home-pub-venue">arXiv 2026</div>
<div class="home-pub-body" markdown="1">
**[PhiFold](/publication/2026-phifold)**

Yutian Liu, **Mujie Lin**, Lanqian Zhang, et al. · **Co-first author**

We model a protein backbone together with the correlated motion of its residues, so a design can specify both a structure and how it fluctuates.

[Paper](https://arxiv.org/abs/2609.32309)
</div>
</div>

<div class="home-publication" markdown="1">
<div class="home-pub-venue">arXiv 2026</div>
<div class="home-pub-body" markdown="1">
**[OpenAI4S](/publication/2026-openai4s)**

Gongbo Zhang, Hao Li, Yu Wang, **Mujie Lin**, et al.

A scientific agent runs code in a persistent workspace and records each action, so a researcher can inspect or resume an experiment across sessions.

[Paper](https://arxiv.org/abs/2609.15096) · [Code](https://github.com/PKU-YuanGroup/OpenAI4S)
</div>
</div>

<div class="home-publication" markdown="1">
<div class="home-pub-venue">Findings of NAACL 2025</div>
<div class="home-pub-body" markdown="1">
**[SciAssess](/publication/2025-sciassess)**

Hengxing Cai, Xiaochen Cai, Junhan Chang, et al., including **Mujie Lin**

I helped build biology tasks that test whether language models can recover scientific evidence from text and figures, including gene–disease relationships and molecular structures in patents.

[Paper](https://aclanthology.org/2025.findings-naacl.125/) · [Code](https://github.com/sci-assess/SciAssess)
</div>
</div>

<div class="home-publication" markdown="1">
<div class="home-pub-venue">Technical reports</div>
<div class="home-pub-body" markdown="1">
**MiniMax-M1 and M2**

Aili Chen, Aonian Li, et al., including **Mujie Lin**

I built reasoning and coding evaluations and concurrent execution sandboxes to help distinguish model errors from errors in the evaluation software.

[M1 report](/publication/2025-minimax-m1) · [M2 report](/publication/2026-minimax-m2)
</div>
</div>

Earlier work includes [MalariaFlow](/publication/2024-malariaflow) (first author) and [DeepCancerMap](/publication/2023-deepcancermap) (co-first author). [Full publication list](/publications/)

### SciGap
{: #scigap}

I proposed and led SciGap at MiniMax to study whether an agent can independently test a finding from the scientific literature. I built a pipeline that turns published findings into executable tasks and designed evaluations that check both the experimental steps and the final result.

## Research Experience
{: #research-experience}

**iQuestLab (UbiQuant) · Life Science LLM Research Intern**<br>
Sep 2026 – present. I develop verifiable reasoning data for scientific LLM post-training and build distributed services that use scientific models and tools to evaluate candidate answers.

**MiniMax · LLM Algorithm Intern, Foundation Language Model Team**<br>
Feb – Sep 2025. I led [SciGap](#scigap) and built evaluation infrastructure for the MiniMax-M1 and M2 series, including test-based verification of generated code.

**Syneron Bio & KAUST Center of Excellence on Generative AI · Machine Learning Research Intern**<br>
Dec 2024 – Mar 2025. I contributed to [SyntheticBench](/publication/2026-syntheticbench), curating data and comparing structure prediction methods for chemically modified peptides.

**Westlake University · Visiting Student, AI Computational Biology Lab**<br>
Jul – Aug 2024.

**DP Technology · AI for Science Research Intern**<br>
Jul 2023 – Mar 2024. I developed biology evaluation tasks for [SciAssess](/publication/2025-sciassess) and [Uni-SMART](/publication/2024-uni-smart), covering scientific text and molecular diagrams.

[Research engineering projects](/engineering/)

## News

* **Oct 2026** · [BeziCast](/publication/2026-bezicast) was accepted to NeurIPS.
* **Sep 2026** · We released the [PhiFold preprint](/publication/2026-phifold).
* **Sep 2026** · We released [OpenAI4S](/publication/2026-openai4s) and its [code](https://github.com/PKU-YuanGroup/OpenAI4S).
* **Jun 2026** · [SyntheticBench](/publication/2026-syntheticbench) was accepted to *Genomics, Proteomics & Bioinformatics*.
* **May 2026** · [BioDynaSpec](/publication/2026-icml-biodynaspec) was accepted to ICML.

## Education

* **Peking University** · M.Phil. in Computer Science and Technology, Sep 2025 – Jun 2028 (expected). First-year rank **10/115 (top 8.7%)**.
* **South China University of Technology** · B.S. in Biotechnology, minor in Computer Science, Sep 2021 – Jun 2025.

## Honors and Awards

* **2026:** Peking University Merit Student
* **2024:** **National College Student Innovation Training Program, Outstanding Completion | Project Leader**<br>
  Project: [*Application of a Multitask Deep Learning Algorithm for PI3K/AKT/mTOR (PAM) Pathway Inhibitor Activity Prediction and Development of a Cloud Computing Platform*](https://www.gjcxcy.cn/ZPZS/GGCG/Detail?XaBaZWAVWb1xqQ0hBBvLREBkPM1Mjfn2p9Hm4q8aStIhy7vmV7p010RBMUOz2o07) (Project No. 202310561121).<br>
  Selected as a Reform Achievement Showcase Project at the National College Students' Innovation Annual Conference, one of only four projects selected university-wide.
* **2023:** **National Grand Prize, 18th "Challenge Cup" China College Students' Extracurricular Academic Science and Technology Contest | Team Leader**<br>
  Historic achievement: First Grand Prize since 2011 and only the 3rd in university history (out of 1,000+ competing universities).<br>
  Project: [*"Jingcheng Smart Medicine, AI Empowerment" — Deep Learning-Driven Drug Design and Discovery: Methods and Applications*](https://mp.weixin.qq.com/s/dfnudr_sg4otRnXWMi9Xhw)
* **2022–2023:** Chinese National Scholarship


## Academic Service

* **Journal reviewer:** *Scientific Reports*, *Bioinformatics*, *Molecular Diversity*
* **Conference reviewer:** ACM MM 2026, NeurIPS 2026, AAAI 2026

</div>
