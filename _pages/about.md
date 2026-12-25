---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

I am a Ph.D. student at the Media Synthesis and Forensics Lab (formerly known as Multimedia Computing Group),[Institute of Computing Technology, Chinese Academy of Sciences (ICT, CAS)](http://www.ict.ac.cn/), advised by Professor [Juan Cao](http://scholar.google.com/citations?user=fSBdNg0AAAAJ) and Associate Professor [Qiang Sheng](https://sheng-qiang.github.io/). Previously, I received my B.S. in E-commerce Engineering and Law from Beijing University of Posts and Telecommunications.

> My research interests include LLM-generated text detection, LLM safety, efficient long-context inference, and hybrid sparse attention.
>
> Feel free to ask me anything about my works! (Email: yangyehan25z@ict.ac.cn)


# 🔥 News
-  *2026.12*: 🎉 Our new work, [**Gated Delta Hyper-Connections: Separating Residual Mixing from State Retention**](https://arxiv.org/pdf/2612.29156), was accepted to ICLR 2027. In collaboration with the ERNIE Team, this work addresses efficient and stable training for large language models. We hope Decay and Erase become standard building blocks for foundation models.
-  *2026.08*:  🎉 One Co-author Paper, [**Deconstructing Off-Policy Ratios: Entropy-Scaled Trust Regions for Asynchronous Reinforcement Learning**](https://arxiv.org/pdf/2607.22186), is now available.
-  *2026.07*: 🏆 One co-author paper [**Beyond the Final Actor: Modeling the Dual Roles of Creator and Editor for Fine-Grained LLM-Generated Text Detection**](https://race.yang-li.cn/) received an ACL 2026 <span class="award-highlight">Outstanding Paper Award</span> and was also selected as an <span class="award-highlight">SAC Highlight</span>.
-  *2026.06*: 🎉 Our new work, [**Autonomy-of-Heads: Data-Free Sparse Attention from Frozen Query-Key Geometry**](https://undground.fun/aoh/), is now available. Developed in collaboration with Baidu’s ERNIE pre-training team, it is open for the community to explore, try, and use.
- *2026.03*: **[Beyond the Final Actor](https://aclanthology.org/2026.acl-long.235.pdf)** was accepted to ACL 2026 as an oral presentation and nominated for an award.
- *2025.09*: One Co-author Paper:[**From Judgment to Interference**](https://scm.yang-li.cn/) was accepted to NeurIPS 2025 as a poster presentation.
- *2025.06*: 🎉 [**PhantomHunter: Detecting Unseen Privately-Tuned LLM-Generated Text via Family-Aware Learning**]({{ '/assets/papers/phantomhunter.pdf' | relative_url }}) is now available.

# 📝 Publications 

<div class='paper-box'>
<div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src="{{ '/images/publications/GDHC.png' | relative_url }}" alt="Gated Delta Hyper-Connections architecture figure" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[Gated Delta Hyper-Connections: Separating Residual Mixing from State Retention](https://arxiv.org/pdf/2612.29156)**

**Junyuan Shang, Zhuangfei Hu, <u>Yehan Yang</u>, Yinqi Yang, Shuohuan Wang, Dianhai Yu, Yongqi Zhang**<br>

In collaboration with the ERNIE Team, we propose Gated Delta Hyper-Connections, which add explicit retention control to multi-stream residual architectures through global decay and write-aligned erasure. The method addresses efficient and stable training for large language models and supports Decay and Erase as standard building blocks for foundation models.
</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src="{{ '/images/publications/AoH.svg' | relative_url }}" alt="Autonomy-of-Heads attention head visualization" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[Autonomy-of-Heads: Data-Free Sparse Attention from Frozen Query-Key Geometry](https://undground.fun/aoh/)**

**<u>Yehan Yang</u>, Junyuan Shang, Guanqun Zhao, Dianhai Yu, Shuohuan Wang** <br>

We introduce a data-free hybrid sparse attention method that identifies retrieval-oriented and streaming attention heads directly from the spectral geometry of frozen Query-Key projection matrices. At 256K context, the method achieves up to **3.24× Prefill acceleration**, **9.14× Decode acceleration**, and nearly **4× lower KV-cache memory**.
</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src="{{ '/images/publications/ESTR.png' | relative_url }}" alt="Synchronous vs. asynchronous agentic RL" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[Deconstructing Off-Policy Ratios: Entropy-Scaled Trust Regions for Asynchronous Reinforcement Learning](https://arxiv.org/pdf/2607.22186)**

**Guanqun Zhao, Zijun Xie, Binbin Zheng, <u>Yehan Yang</u>, Jiafeng Lu, Aoqi Hu, Enlei Gong, Zeyu Chen**<br>

We introduce ESTR, an entropy-scaled trust region that stabilizes asynchronous LLM reinforcement learning by filtering low-entropy off-policy noise while preserving high-entropy exploration. ESTR achieves 37.34 avg@1 on BrowseComp-Plus, 95.69 avg@4 on multi-turn GSM8K, and 28.38 average pass@4 across AIME 2024–2026, matching synchronous GRPO while delivering a 2.6× training speedup.
</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'><div><div class="badge">ACL 2026</div><div class="award-badge">Outstanding Paper Award</div><img src="{{ '/images/publications/race.svg' | relative_url }}" alt="RACE fine-grained detection architecture" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[Beyond the Final Actor: Modeling the Dual Roles of Creator and Editor for Fine-Grained LLM-Generated Text Detection](https://race.yang-li.cn/)**

**Yang Li, Qiang Sheng, Zhengjia Wang, <u>Yehan Yang</u>, Danding Wang, Juan Cao** <br>

<span class="award-highlight"><strong>🏆 ACL 2026 Outstanding Paper Award!</strong></span>

RACE distinguishes human text polished by an LLM from LLM-generated text polished by a human through joint modeling of creator logic and editing style at the EDU level.
</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src="{{ '/images/publications/SCM.svg' | relative_url }}" alt="Streaming Content Monitor illustration" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[From Judgment to Interference: Early Stopping LLM Harmful Outputs via Streaming Content Monitoring](https://streaming-content-monitor.github.io/)**

<strong>Yang Li, Qiang Sheng, <u>Yehan Yang</u>, Xueyao Zhang, Juan Cao</strong> <br>

A streaming content monitoring system that reaches full-text-level safety performance after observing an average of only **18% of output tokens**, using the 29K-sample FineHarm dataset.
</div>
</div>

- <span class="publication-badge">arXiv 2026</span> [PhantomHunter: Detecting Unseen Privately-Tuned LLM-Generated Text via Family-Aware Learning]({{ '/assets/papers/phantomhunter.pdf' | relative_url }})<br>
  <strong><u>Yehan Yang</u><sup>*</sup>, Yuhui Shi<sup>*</sup>, Qiang Sheng, Hao Mi, Beizhe Hu, Chaoxi Xu, and Juan Cao</strong>

- <span class="publication-badge">arXiv 2025</span> [JingFang: A Traditional Chinese Medicine Large Language Model of Expert-Level Medical Diagnosis and Syndrome Differentiation-Based Treatment](https://arxiv.org/abs/2502.04345)<br>
  <strong><u>Yehan Yang</u><sup>*</sup>, Tianhao Ma<sup>*</sup>, Ruotai Li, Xinhan Zheng, Guodong Shana</strong><br>
  <small><sup>*</sup> Equal contribution.</small>

# 🎖 Honors and Awards
- *2026-07*, ACL 2026 Outstanding Paper Award, Association for Computational Linguistics.
- *2025-09*, HICOOL Youth Entrepreneurship Dream Plan, **Dream Supernova Award**.
- 9th China International College Students' "Internet+" Innovation and Entrepreneurship Competition, **National Gold Award**.
- National Computer Design Competition for College Students, **National Bronze Award**.
- Capital College Students' Challenge Cup, **Beijing Special Prize**.
- Beijing-Taiwan Student Innovation and Entrepreneurship Competition, **Outstanding Project** at the finals.

# 📖 Educations
- *2025.09 - present*, **Ph.D. in Computer Science**, Institute of Computing Technology, Chinese Academy of Sciences.
- *2021.09 - 2025.06*, **B.S. in E-commerce Engineering and Law**, Beijing University of Posts and Telecommunications.

# 📚 Academic Services
- <span class="service-badge">Reviewer</span>
  - ACL Rolling Review (Jul. 2026)
  - Association for the Advancement of Artificial Intelligence (AAAI) Reviewer (2026)

# 💼 Experience
- *2026.03 - 07*, **Baidu ERNIE Pre-training Team** — Intern. Researching efficient architectures for next-generation long-context reasoning models under the mentorship of [Junyuan Shang](https://x.com/junyuan_shang).
- *2024.04 - 2024.06*, **Microsoft STAC Innovation Program** — Intern. Explored SLM-for-RAG and graph retrieval pre-classification, and developed the Javis-AI assistant workflow for voice-based task planning and reminder emails.
- *2023.05*, **AnglePro Tech** — Project Lead. Built a traditional Chinese medicine corpus from 700+ books and 80,000 prescriptions, and developed a herb Pretrain foundation model [HeBERTa](https://huggingface.co/collections/XiaoEnn/jingfang-herbal-pretrain-model-family) and [JingFang Syndrome Differentiation](https://huggingface.co/collections/XiaoEnn/jingfang-syndrome-differentiation-models) model families.
