---
permalink: /
author_profile: true
stylesheets:
  - /assets/css/home.css
redirect_from: 
  - /about/
  - /about.html
---
<h1 class="main-heading">Hi there <img src="images/Hi.gif" width="40px"> Welcome to my Homepage!</h1>

About Me
---------------

Hi! I’m **Zhengxian Wu**, a third-year master’s student in the Artificial Intelligence program at **Tsinghua Shenzhen International Graduate School (Tsinghua SIGS)**. I am currently a member of the **Future Media Lab**. Before joining Tsinghua, I received my bachelor’s degree from **Hefei University of Technology**.

My research interests lie in **recursive self-improvement (RSI) systems** and the stability of agents performing long-horizon tasks. I am also exploring hybrid human–AI collaboration scenarios, including cowork-style tasks, as well as broader and more flexible forms of search. In addition, I am currently a Research Intern at **Ant Group**, where I work on multimodal search.

I am currently open to full-time opportunities and would be delighted to connect with people who share similar research interests. Please feel free to reach out to me at **[zx-wu24@mails.tsinghua.edu.cn](mailto:zx-wu24@mails.tsinghua.edu.cn)**!

News
---------------
<div class="news-box">
  <ul class="news-list">
    <li><span class="news-date"><em>2026.11</em></span> 🎉🎉 One paper (VisSearch-Bench) was accepted to AAAI 2027.</li>
    <li><span class="news-date"><em>2026.08</em></span> 🎉🎉 Two papers (CSRS and DBAgent) were accepted to EMNLP 2026.</li>
    <li><span class="news-date"><em>2026.08</em></span> 🎉🎉 One paper (KBMR) was accepted to ACM MM 2026.</li>
    <li><span class="news-date"><em>2026.07</em></span> 🚀 We open-sourced SearchOS, a large-scale agent for broad information gathering.</li>
    <li><span class="news-date"><em>2026.07</em></span> 🎉🎉 One paper (ProMSA) was accepted to ECCV 2026.</li>
    <li><span class="news-date"><em>2026.06</em></span> 🎉🎉 One paper was accepted to a SIGIR 2026 Workshop.</li>
    <li><span class="news-date"><em>2026.03</em></span> 🎉🎉 One paper (UniPR) was accepted to CVPR 2026.</li>
    <li><span class="news-date"><em>2026.02</em></span> 🎉🎉 Two papers (R3G and PSGait) were accepted to ICASSP 2026.</li>
    <li><span class="news-date"><em>2025.11</em></span> 🎉🎉 One paper (LMGait) was accepted to AAAI 2026.</li>
    <li><span class="news-date"><em>2025.05</em></span> 🎉🎉 DAGait was selected for an oral presentation at ICME 2025.</li>
    <li><span class="news-date"><em>2025.03</em></span> 🎉🎉 One paper (DAGait) was accepted to ICME 2025.</li>
  </ul>
</div>

Experience
--------------

- **05/2026–Present**, Research Intern at **Ant Group**.
- **08/2025–03/2026**, Research Intern at **OPPO**.

Projects
--------
<div class="project-card" data-category="project">
  <div style="display: flex; align-items: center;">
    <div class="project-media-video">
      <video class="project-demo-video" autoplay muted loop playsinline controls preload="metadata" oncanplay="this.play().catch(function() {})" aria-label="SearchOS demonstration video">
        <source src="videos/searchos-demo.mp4" type="video/mp4">
        Your browser does not support embedded videos.
      </video>
    </div>
    <div>
      <strong>SearchOS-V1: Towards Robust Open-Domain Information-Seeking Agent Collaboration</strong><br>
      SearchOS is a system-level multi-agent framework for robust open-domain information seeking. It externalizes search progress into shared structured state, coordinates pipeline-parallel agents, and grounds collected evidence with citations.<br>
      <b><i style="color:#83a1c7;">Project &nbsp;</i></b>
      <a href="https://github.com/antins-labs/SearchOS" target="_blank" rel="noopener noreferrer"><em>[code]</em></a>
      <a class="github-star-badge" href="https://github.com/antins-labs/SearchOS/stargazers" target="_blank" rel="noopener noreferrer" aria-label="SearchOS GitHub stars"><img src="https://img.shields.io/github/stars/antins-labs/SearchOS?style=flat&amp;label=stars&amp;color=ca6f6f" alt="GitHub stars" loading="lazy"></a>
      <a href="https://arxiv.org/abs/2607.15257" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
      <a href="https://mp.weixin.qq.com/s/kaXWvYBERJYi2uSwafQqlg" target="_blank" rel="noopener noreferrer" aria-label="机器之心 article">🧠 <em>[机器之心]</em></a>
    </div>
  </div>
</div>

Publications
--------------
<div class="pub-button-container">
  <span class="pub-button active">Core Publications</span>
</div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="VisSearch-Bench/assets/figures/overview.webp" alt="VisSearch-Bench Figure 2 shows seven examples across five types of visual search tasks" loading="lazy"></div>
  <div class="publication-card__content"><strong>VisSearch-Bench: Evaluating Long Horizon Visual Search in Multimodal Agents</strong><br>
  <i class="publication-authors"><strong class="publication-author-me"><a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Wu,+Z" target="_blank" rel="noopener noreferrer">ZhengXian Wu†</a></strong>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Nie,+Q" target="_blank" rel="noopener noreferrer">Qianhao Nie†</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Chen,+Z" target="_blank" rel="noopener noreferrer">Zhuohong Chen†</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Gao,+J" target="_blank" rel="noopener noreferrer">Junjie Gao</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Zhang,+Y" target="_blank" rel="noopener noreferrer">Yuyao Zhang</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Yu,+Y" target="_blank" rel="noopener noreferrer">Yunyao Yu</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Xu,+H" target="_blank" rel="noopener noreferrer">Hangrui Xu</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Cheng,+C" target="_blank" rel="noopener noreferrer">Cheng Cheng</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Ma,+G" target="_blank" rel="noopener noreferrer">Guiyu Ma</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Zhang,+J" target="_blank" rel="noopener noreferrer">Jin Zhang</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Xu,+X" target="_blank" rel="noopener noreferrer">Xingzhong Xu</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Yang,+K" target="_blank" rel="noopener noreferrer">Kai Yang✉</a>, <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Wang,+H" target="_blank" rel="noopener noreferrer">Haoqian Wang✉</a>.</i><br>
  VisSearch-Bench uses 204 human-written tasks to test how well multimodal agents connect visual clues across multiple web searches.<br>
  <b><i class="publication-venue">AAAI 2027</i></b>
  <a href="https://arxiv.org/abs/2611.04894" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://huggingface.co/datasets/antins-labs/VisSearch-Bench-v1" target="_blank" rel="noopener noreferrer"><em>[Hugging&nbsp;Face]</em></a>
  <a href="https://dingwu1021.github.io/VisSearch-Bench/" target="_blank" rel="noopener noreferrer"><em>[project]</em></a>&nbsp;<a href="https://github.com/antins-labs/VisSearch-Bench-v1" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/promsa.png" alt="Overview of the ProMSA progressive multimodal search agent" loading="lazy"></div>
  <div class="publication-card__content"><strong>ProMSA: Progressive Multimodal Search Agents for Knowledge-Based Visual Question Answering</strong><br>
  <i class="publication-authors"><strong class="publication-author-me">Zhengxian Wu†</strong>, Hangrui Xu†, Kai Shi†, Zhuohong Chen, Yunyao Yu, Chuanrui Zhang, Zirui Liao, Jun Yang, Zhenyu Yang, Haonan Lu, Haoqian Wang✉.</i><br>
  ProMSA progressively selects image search, text search, or stopping actions, learning efficient multimodal tool use under explicit interaction budgets.<br>
  <b><i class="publication-venue">ECCV 2026</i></b>
  <a href="https://arxiv.org/abs/2606.27974" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://github.com/DingWu1021/Promsa" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/kbmr.png" alt="Overview of the KBMR framework with hard negative sampling and continuous semantic distillation" loading="lazy"></div>
  <div class="publication-card__content"><strong>Beyond Visual Similarity: Entity-Aligned Retrieval for Knowledge-Based Visual Question Answering</strong><br>
  <i class="publication-authors">Hangrui Xu†, <strong class="publication-author-me">Zhengxian Wu†</strong>, Yunyao Yu†, Zhuohong Chen, Rui Cong, Xiangwen Deng, Zhifang Liu, Peng Jiao, Haoqian Wang✉.</i><br>
  KBMR learns entity-aligned multimodal embeddings and uses continuous semantic distillation to improve Wikipedia-scale retrieval beyond surface-level visual similarity.<br>
  <b><i class="publication-venue">ACM MM 2026</i></b>
  <a href="https://arxiv.org/abs/2608.21450" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://github.com/realHarryX/KBMR" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/selfjudge.png" alt="Overview of the Self-Judge framework for unsupervised multimodal self-evolution" loading="lazy"></div>
  <div class="publication-card__content"><strong>When Models Judge Themselves: Unsupervised Self-Evolution for Multimodal Reasoning</strong><br>
  <i class="publication-authors"><strong class="publication-author-me">Zhengxian Wu†</strong>, Kai Shi†, Chuanrui Zhang, Zirui Liao, Jun Yang, Ni Yang, Qiuying Peng, Luyuan Zhang, Hangrui Xu, Tianhuang Su, Zhenyu Yang, Haonan Lu, Haoqian Wang✉.</i><br>
  We introduce an unsupervised self-evolution framework that combines actor self-consistency with a bounded self-judge signal to improve multimodal reasoning without annotated answers.<br>
  <b><i class="publication-venue">arXiv</i></b>
  <a href="https://arxiv.org/abs/2603.21289" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://github.com/OPPO-Mente-Lab/LLM-Self-Judge" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/csrs.png" alt="Overview of the CSRS framework" loading="lazy"></div>
  <div class="publication-card__content"><strong>Stabilizing Unsupervised Self-Evolution of MLLMs via Continuous Softened Retracing reSampling</strong><br>
  <i class="publication-authors">Yunyao Yu†, <strong class="publication-author-me">Zhengxian Wu†</strong>, Zhuohong Chen†, Hangrui Xu, Zirui Liao, Xiangwen Deng, Zhifang Liu, Senyuan Shi, Haoqian Wang✉.</i><br>
  CSRS stabilizes unsupervised multimodal self-evolution through retracing-based exploration, softened frequency rewards, and visual semantic perturbation.<br>
  <b><i class="publication-venue">EMNLP 2026</i></b>
  <a href="https://arxiv.org/abs/2604.03647" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://github.com/yyy195/CSRS" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/dbagent.png" alt="Overview of the DBAgent framework" loading="lazy"></div>
  <div class="publication-card__content"><strong>Learning to Search: A Decision-Based Agent for Knowledge-Based Visual Question Answering</strong><br>
  <i class="publication-authors">Zhuohong Chen†, <strong class="publication-author-me">Zhengxian Wu†</strong>, Yunyao Yu†, Hangrui Xu, Zirui Liao, Zhifang Liu, Xiangwen Deng, Peng Jiao, Haoqian Wang✉.</i><br>
  DBAgent turns knowledge-based visual question answering into a multi-step decision process that adaptively chooses when and how to retrieve evidence.<br>
  <b><i class="publication-venue">EMNLP 2026</i></b>
  <a href="https://arxiv.org/abs/2604.07146" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <span class="pub-link-disabled"><em>[code coming soon]</em></span></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/lmgait.png" alt="Overview of the LMGait architecture" loading="lazy"></div>
  <div class="publication-card__content"><strong>Language-Guided and Motion-Aware Gait Representation for Generalizable Recognition</strong><br>
  <i class="publication-authors"><strong class="publication-author-me">Zhengxian Wu†</strong>, Chuanrui Zhang†, Shenao Jiang†, Hangrui Xu, Zirui Liao, Luyuan Zhang, Huaqiu Li, Peng Jiao, Haoqian Wang✉.</i><br>
  LMGait uses language-derived motion cues together with motion-aware alignment and temporal modeling to learn more generalizable gait representations.<br>
  <b><i class="publication-venue">AAAI 2026</i></b>
  <a href="https://arxiv.org/abs/2601.11931" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://github.com/DingWu1021/LMGait" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/dagait.png" alt="Overview of skeleton-guided data alignment in DAGait" loading="lazy"></div>
  <div class="publication-card__content"><strong>DAGait: Generalized Skeleton-Guided Data Alignment for Gait Recognition</strong><br>
  <i class="publication-authors"><strong class="publication-author-me">Zhengxian Wu†</strong>, Chuanrui Zhang†, Hangrui Xu, Peng Jiao, Haoqian Wang✉.</i><br>
  DAGait uses skeleton-guided affine alignment to reduce spatial and temporal distribution inconsistencies in unconstrained gait sequences.<br>
  <b><i class="publication-venue">ICME 2025 · Oral</i></b>
  <a href="https://arxiv.org/abs/2503.18830" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://github.com/DingWu1021/DAGait" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/silent-failures.png" alt="Taxonomy of silent failures in multimodal agentic search" loading="lazy"></div>
  <div class="publication-card__content"><strong>Silent Failures in Multimodal Agentic Search: A Diagnostic Taxonomy and Cross-Judge Evaluation</strong><br>
  <i class="publication-authors"><strong class="publication-author-me">Zhengxian Wu</strong>, Junjie Gao, Kai Yang✉.</i><br>
  We introduce a six-category taxonomy and trajectory-level evaluation pipeline for detecting groundedness and faithfulness failures hidden by final-answer accuracy.<br>
  <b><i class="publication-venue">SIGIR 2026 SynthIR Workshop</i></b>
  <a href="https://arxiv.org/abs/2607.19793" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://github.com/DingWu1021/silent-failures-multimodal-agentic-search" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/unipr.png" alt="Overview of the UniPR real-to-sim reconstruction framework" loading="lazy"></div>
  <div class="publication-card__content"><strong>UniPR: Unified Object-level Real-to-Sim Perception and Reconstruction from a Single Stereo Pair</strong><br>
  <i class="publication-authors">Chuanrui Zhang†, Yingshuang Zou†, <strong class="publication-author-me">Zhengxian Wu†</strong>, Yonggen Ling, Yuxiao Yang, Ziwei Wang✉.</i><br>
  UniPR jointly reconstructs every object in a scene from one stereo pair while preserving real-world scale through geometric constraints.<br>
  <b><i class="publication-venue">CVPR 2026</i></b>
  <a href="https://arxiv.org/abs/2603.19616" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://github.com/DingWu1021/unipr" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>

<div class="publication-card"><div class="publication-card__inner">
  <div class="pub-media-rotator"><img src="images/publications/r3g.png" alt="Overview of the R3G reasoning, retrieval, and reranking pipeline" loading="lazy"></div>
  <div class="publication-card__content"><strong>R3G: A Reasoning–Retrieval–Reranking Framework for Vision-Centric Answer Generation</strong><br>
  <i class="publication-authors">Zhuohong Chen†, <strong class="publication-author-me">Zhengxian Wu†</strong>, Zirui Liao, Shenao Jiang, Hangrui Xu, Yang Chen, Chaokui Su, Xiaoyu Liu, Haoqian Wang✉.</i><br>
  R3G plans the visual evidence it needs, retrieves candidate images, and reranks them for sufficiency before producing an answer.<br>
  <b><i class="publication-venue">ICASSP 2026</i></b>
  <a href="https://arxiv.org/abs/2602.00104" target="_blank" rel="noopener noreferrer"><em>[arXiv]</em></a>
  <a href="https://github.com/czh24/R3G" target="_blank" rel="noopener noreferrer"><em>[code]</em></a></div>
</div></div>
