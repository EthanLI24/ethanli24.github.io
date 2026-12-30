---
permalink: /
title: "Ethan Zhen LI"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

## About me
- I am a second-year Ph.D. candidate in Artificial Intelligence at [The Hong Kong Polytechnic University](https://www.polyu.edu.hk/), fortunately supervised by [Prof. Hongxia Yang](https://www4.comp.polyu.edu.hk/~hongxyang/) at PolyU and <a href="https://pacman.cs.tsinghua.edu.cn/~cwg/" target="_blank">Prof. Wenguang Chen</a> at Tsinghua University.
- Earlier, I received my Master’s degree in Artificial Intelligence from the [University of Science and Technology of China (USTC)](https://en.ustc.edu.cn/), supervised by [Prof. Yong Wang](https://en.auto.ustc.edu.cn/2021/0616/c26828a513186/page.htm).
- I work on systems for low-precision LLM training and reinforcement learning, with a focus on numerical alignment between learners and samplers and efficient native NVFP4 execution on Blackwell GPUs.

**I am actively looking for academic collaboration. We are working with NVIDIA H- and B-series GPU platforms, including DGX Spark, B200/H200, GB200 and B300 systems. Feel free to contact me if you are interested in NVFP4/FP4/MXFP8 end-to-end training, low-bit RL, or efficient reasoning models.**

## Recent Updates
- **Dec 2026** · I recently moved to the San Francisco Bay Area, California. If you’re nearby, feel free to reach out for a coffee chat or a hike!
- **Dec 2026** · Three of our papers ([TRIAGE](https://arxiv.org/abs/2610.07043), [miniTE](https://arxiv.org/abs/2610.23928), and [SMAT](https://arxiv.org/html/2609.33437v1)) were accepted to **ICLR 2027**. See you in San Francisco!
- **Oct 25, 2026** · Our technical report on stable and efficient native NVFP4 reinforcement learning appeared on LMSYS. [Technical report](https://www.lmsys.org/blog/2026-10-25-minite/)
- **Oct 2026** · Our TRIAGE and miniTE preprints are available on arXiv. [TRIAGE](https://arxiv.org/abs/2610.07043) · [miniTE](https://arxiv.org/abs/2610.23928)

## Research Interests
- **Low-precision LLM training** · FP4 and FP8 pretraining, mixed-precision recipes, and quantization-aware training.
- **LLM reinforcement learning** · Learner–sampler alignment, optimization stability, and efficient low-precision rollouts.
- **AI infrastructure** · GPU kernels, distributed training, and performance profiling.

## Research Highlights
- **TRIAGE — Direction-aware stabilization for native NVFP4 RL** \
  TRIAGE identifies response segments where policy updates can amplify learner–sampler mismatch and adjusts those updates while preserving native NVFP4 W4A4 forward execution on both engines. In the reported 8×B300 experiment at global batch size 512, NVFP4 with TRIAGE achieved **2.30× rollout throughput** and a **1.30× end-to-end RL iteration speedup** over BF16. \
  [Paper](https://arxiv.org/html/2610.07043v2) · [Code](https://github.com/InfiXAI/TRIAGE)

- **miniTE — Numerical alignment and efficient execution for native NVFP4 RL** \
  miniTE provides tools for diagnosing cross-engine numerical differences, along with per-token quantization and native W4A4 grouped GEMM. On Qwen3-30B-A3B with 8×B300 GPUs and BF16 backward, the two miniTE configurations achieved **1.33–1.37× BF16 throughput for complete learner updates** in repeated fixed-text benchmarks. \
  [Paper](https://arxiv.org/abs/2610.23928) · [Code](https://github.com/InfiXAI/miniTE) · [Technical report](https://www.lmsys.org/blog/2026-10-25-minite/)

- **Ultra-Low-Bit LLM Pretraining in NVFP4 with System-Level Optimization**: Designed end-to-end NVFP4 training pipelines with framework-level optimization, investigated per-token scaling, block-level scaling and module-sensitive precision allocation, and explored scalable low-bit training on large GPU clusters.
- **End-to-End FP8 Training for Reasoning-Capable LLMs at Scale**: Developed FP8 training recipes covering continual pretraining, supervised fine-tuning, evaluation and deployment-oriented precision consistency, with hybrid-granularity FP8 quantization and BF16-level reasoning performance.
- **INT4 RL with Real W4A16 Rollout for Train-Inference Alignment**: Built an INT4 QAT-RL pipeline that combines training-side fake quantization with serving-side real W4A16 rollout, improving rollout throughput on Qwen3-30B-A3B while keeping reasoning performance stable.


## Publications and Manuscripts
(\* Equal contribution)

- **[TRIAGE: Direction-Aware Mismatch Stabilization of Native NVFP4 Reinforcement Learning](https://arxiv.org/abs/2610.07043)** \
  **_ICLR 2027_** \
  **Zhen Li**\*, Shuai Zhang\*, Yanggan Gu, Yiming Zhang, Yang Yu, Mingfa Feng, Congkai Xie, Shuang Yu, Junjie Lai, Hongxia Yang \
  [Code](https://github.com/InfiXAI/TRIAGE)

- **[miniTE: Diagnosing and Bridging the Execution Gap in Native NVFP4 Reinforcement Learning](https://arxiv.org/abs/2610.23928)** \
  **_ICLR 2027_** \
  **Zhen Li**, Mingfa Feng, Yiming Zhang, Yang Yu, Changhai Zhou, Pengxiang Li, Dongkuan Wu, Congkai Xie, Hongxia Yang \
  [Code](https://github.com/InfiXAI/miniTE) · [Technical report](https://www.lmsys.org/blog/2026-10-25-minite/)

- **[SMAT: Simple and Efficient Merge-Aware Training](https://arxiv.org/html/2609.33437v1)** \
  **_ICLR 2027_** \
  Yanggan Gu\*, Yuanyi Wang\*, **Zhen Li**, Shuo Cai, Yuhang Liu, Junzhuo Li, Zihao Wang, Hongxia Yang \
  [Code](https://github.com/egangu/smat)

- **[BPDQ: Bit-Plane Decomposition Quantization on a Variable Grid for Large Language Models](https://proceedings.mlr.press/v306/chen26bt.html)** \
  **_ICML 2026_** \
  Junyu Chen, Jungang Li, Jing Xiong, Wenjie Wang, Qingyao Yang, He Xiao, **Zhen Li**, Taiqiang Wu, Mengzhao Chen, Zhen Peng, Chaofan Tao, Long Shi, Hongxia Yang, Ngai Wong \
  [Code](https://github.com/KingdalfGoodman/BPDQ)

- **[PTQTP: Post-Training Quantization to Trit-Planes for Large Language Models](https://arxiv.org/abs/2509.16989)** \
  **_2025 arXiv_** \
  He Xiao, Runming Yang, Qingyao Yang, Wendong Xu, **Zhen Li**, Yupeng Su, Zhengwu Liu, Hongxia Yang, Ngai Wong \
  [Code](https://github.com/HeXiao-55/PTQTP)

- **[InfiR2: A Comprehensive FP8 Training Recipe for Reasoning-Enhanced Language Models](https://arxiv.org/abs/2509.22536)** \
  **_2025 arXiv_** \
  Authors: _Wenjun Wang, Shuo Cai, Congkai Xie, Mingfa Feng, Yiming Zhang, **Zhen Li**, Kejing Yang, Ming Li, Jiannong Cao, Yuan Xie, Hongxia Yang✉_

- **[Democratizing AI Through Model Fusion: A Comprehensive Review and Future Directions](https://www.cell.com/nexus/fulltext/S2950-1601(25)00049-X)** \
  **_2025 Nexus_** \
  Authors: _Qi Zhou, Yiming Zhang, Yanggan Gu, Yuanyi Wang, Zhijie Sang, Zhaoyi Yan, **Zhen Li**, Shengyu Zhang, Fei Wu, Hongxia Yang✉_


- **[Quantization Meets Reasoning: Exploring and Mitigating Degradation of Low-Bit LLMs in Mathematical Reasoning](https://arxiv.org/abs/2505.11574)** \
  **_2025 arXiv_** · arXiv:2505.11574 \
  Authors: _**Zhen Li***, Yupeng Su*, Songmiao Wang, Runming Yang, Congkai Xie, Aofan Liu, Ming Li, Jiannong Cao, Yuan Xie, Ngai Wong✉, Hongxia Yang✉_


- **[MD3R: Minimizing Data Distribution Discrepancies to Tackle Inconsistencies in Multilingual Query-Code Retrieval](https://openreview.net/forum?id=xdVLvWZcUe)** \
  **_2025 ACL@KnowFM_** \
  Authors: _Aofan Liu, Yuguo Yin, Hongjian Xing, **Zhen Li**, Yiyan Qi✉_

- **[InfiR: Crafting Effective Small Language Models and Multimodal Small Language Models in Reasoning.](https://arxiv.org/abs/2502.11573)** \
  **_2025 arXiv_** \
  Authors: _Congkai Xie, Shuo Cai, Wenjun Wang, Pengxiang Li, Zhijie Sang, Kejing Yang, Yiming Zhang, **Zhen Li**, Guanghao Zhu, Zeyu Liu, Yang Yu, Yuhang Liu, Su Lu, Baoyi He, Qi Zhou, Xiaotian Han, Jianbo Yuan, Shengyu Zhang, Fei Wu, Hongxia Yang✉_

## Patents
- **InfiDeck: An AI Operating System with Integrated Hardware Extensions** · China Patent
- **Reinforcement Learning Model Training Method and Device** · U.S., China and Singapore Patent

## Grants
- **Numerical Stability and End-to-End Performance Optimization of Low-Bit Mixed-Precision Training for Large Language Models** · Tsinghua-PolyU Joint Research Initiative Fund
- **Scaling Low-Bit Training for Efficient Large Model Deployment** · General Research Funding
- **Dynamic Precision-Aware Low-Bit Training for Multimodal LLMs on Blackwell GPUs** · NVIDIA Academic Grant Program Award


## Industrial Experiences
- **Applied Scientist Intern** @[**Amazon Web Service (AWS) AGI**](https://aws.amazon.com/) · 2027.01 onward
- **Research Intern / Member of Technical Staff (Intern)** @[**InfiX.ai**](https://infix-ai.com/) · 2024.11 - Present
- **Algorithm Engineer** @[**Tencent** Interactive Entertainment Group (IEG)](https://www.tencent.com/en-us/about.html) · 2024.07 - 2024.11
- **AI Infra Engineer (Intern)** @[**Ant Group** NextEVO Research Center](https://www.antgroup.com/en) · 2023.06 - 2024.04
- **Research Intern** @[**AMD** Xilinx DeePhi](https://www.amd.com/en.html) · 2022.10 - 2023.05
- **Research Intern** @[**iFlytek** Technology Research Institute](https://www.iflytek.com/en/) · 2022.03 - 2022.06

## Project Experiences
<a href="https://github.com/InfiXAI/TRIAGE" target="_blank">
  <img src="https://img.shields.io/github/stars/InfiXAI/TRIAGE?style=social" alt="TRIAGE GitHub stars" style="vertical-align: middle;"/>
</a> <span style="font-weight:bold; font-size:1.1em;">TRIAGE</span>: A Slime policy-loss extension for stabilizing native NVFP4 reinforcement learning.

<a href="https://github.com/InfiXAI/miniTE" target="_blank">
  <img src="https://img.shields.io/github/stars/InfiXAI/miniTE?style=social" alt="miniTE GitHub stars" style="vertical-align: middle;"/>
</a> <span style="font-weight:bold; font-size:1.1em;">miniTE</span>: A framework for cross-engine numerical diagnostics and efficient native NVFP4 operators.

<a href="https://github.com/intelligent-machine-learning/atorch" target="_blank">
  <img src="https://img.shields.io/github/stars/intelligent-machine-learning/atorch?style=social" alt="ATorch GitHub stars" style="vertical-align: middle;"/>
</a> <span style="font-weight:bold; font-size:1.1em;">ATorch</span>: Make large model training more efficient and reproducible for everyone

<a href="https://github.com/intelligent-machine-learning/dlrover" target="_blank">
  <img src="https://img.shields.io/github/stars/intelligent-machine-learning/dlrover?style=social" alt="DLRover GitHub stars" style="vertical-align: middle;"/>
</a> <span style="font-weight:bold; font-size:1.1em;">DLRover</span>: An automatic distributed deep learning system

<a href="https://github.com/Xilinx/Vitis-AI" target="_blank">
  <img src="https://img.shields.io/github/stars/Xilinx/Vitis-AI?style=social" alt="Vitis-AI GitHub stars" style="vertical-align: middle;"/>
</a> <span style="font-weight:bold; font-size:1.1em;">Vitis-AI</span>: An Integrated Development Environment that can be leveraged to accelerate AI inference on AMD adaptable platforms

<a href="https://github.com/alipay/PainlessInferenceAcceleration" target="_blank">
  <img src="https://img.shields.io/github/stars/alipay/PainlessInferenceAcceleration?style=social" alt="Lookahead GitHub stars" style="vertical-align: middle;"/>
</a> <span style="font-weight:bold; font-size:1.1em;">Lookahead</span>: A toolkit to accelerate LLM inference without headache (🤯) and tears (😭) .



## Awards
- **PolyU Research Postgraduate Scholarship**, 2025
- **Outstanding Postgraduate Student of USTC**, 2024
- **1st-Class Academic Scholarship of USTC**, 2021-2024
- **Merit Student Award of the Province**, 2021
- **Annual Outstanding Student of the Province**, Province Level · 2019
- **Merit Student Award**, 2019
- **Outstanding Student Leader Award**, 2021

## Teaching
- **Teaching Assistant**, COMP6713 - Advanced Large Language Model and Beyond, PolyU · 2026 Spring
- **Teaching Assistant**, COMP2021 – Object-oriented Programming, PolyU · 2025 Fall
- **Teaching Assistant**, ML4432 – Machine Learning, PolyU · 2025 Spring
- **Teaching Assistant**, CONT010177 – Modern Control Theory, USTC · 2022 Fall

## Skills
- **Programming**: Python, C++, CUDA, Golang
- **Systems and Frameworks**: Megatron-LM, DeepSpeed, vLLM, Ray, Triton
- **Expertise**: Ultra-low-bit LLM training, FP8/FP4/NVFP4, quantization-aware training, distributed training systems, inference optimization, profiling and memory optimization

## Extracurricular Activities
- **President of the University Student Union**


<h2>Statistics<a name="statistics"></a>&nbsp;&nbsp;&nbsp;<a style=" color:#9D849A; font-size:15px;" href="#top">[back top]</a></h2>
<script type="text/javascript" id="clustrmaps" src="//clustrmaps.com/map_v2.js?d=8XUJt78JnIpud0P_IOPz5eSdAo1rjKWQqPvdNl_qz78&cl=ffffff&w=a"></script>




<!--
 Most recent publications on [Google Scholar](https://scholar.google.com/citations?user=wt2iQjYAAAAJ). \

This is the front page of a website that is powered by the [Academic Pages template](https://github.com/academicpages/academicpages.github.io) and hosted on GitHub pages. [GitHub pages](https://pages.github.com) is a free service in which websites are built and hosted from code and data stored in a GitHub repository, automatically updating when a new commit is made to the respository. This template was forked from the [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/) created by Michael Rose, and then extended to support the kinds of content that academics have: publications, talks, teaching, a portfolio, blog posts, and a dynamically-generated CV. You can fork [this repository](https://github.com/academicpages/academicpages.github.io) right now, modify the configuration and markdown files, add your own PDFs and other content, and have your own site for free, with no ads! An older version of this template powers my own personal website at [stuartgeiger.com](http://stuartgeiger.com), which uses [this Github repository](https://github.com/staeiou/staeiou.github.io).

A data-driven personal website
======
Like many other Jekyll-based GitHub Pages templates, Academic Pages makes you separate the website's content from its form. The content & metadata of your website are in structured markdown files, while various other files constitute the theme, specifying how to transform that content & metadata into HTML pages. You keep these various markdown (.md), YAML (.yml), HTML, and CSS files in a public GitHub repository. Each time you commit and push an update to the repository, the [GitHub pages](https://pages.github.com/) service creates static HTML pages based on these files, which are hosted on GitHub's servers free of charge.

Many of the features of dynamic content management systems (like Wordpress) can be achieved in this fashion, using a fraction of the computational resources and with far less vulnerability to hacking and DDoSing. You can also modify the theme to your heart's content without touching the content of your site. If you get to a point where you've broken something in Jekyll/HTML/CSS beyond repair, your markdown files describing your talks, publications, etc. are safe. You can rollback the changes or even delete the repository and start over -- just be sure to save the markdown files! Finally, you can also write scripts that process the structured data on the site, such as [this one](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb) that analyzes metadata in pages about talks to display [a map of every location you've given a talk](https://academicpages.github.io/talkmap.html).

Getting started
======
1. Register a GitHub account if you don't have one and confirm your e-mail (required!)
1. Fork [this repository](https://github.com/academicpages/academicpages.github.io) by clicking the "fork" button in the top right. 
1. Go to the repository's settings (rightmost item in the tabs that start with "Code", should be below "Unwatch"). Rename the repository "[your GitHub username].github.io", which will also be your website's URL.
1. Set site-wide configuration and create content & metadata (see below -- also see [this set of diffs](http://archive.is/3TPas) showing what files were changed to set up [an example site](https://getorg-testacct.github.io) for a user with the username "getorg-testacct")
1. Upload any files (like PDFs, .zip files, etc.) to the files/ directory. They will appear at https://[your GitHub username].github.io/files/example.pdf.  
1. Check status by going to the repository settings, in the "GitHub pages" section

Site-wide configuration
------
The main configuration file for the site is in the base directory in [_config.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_config.yml), which defines the content in the sidebars and other site-wide features. You will need to replace the default variables with ones about yourself and your site's github repository. The configuration file for the top menu is in [_data/navigation.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_data/navigation.yml). For example, if you don't have a portfolio or blog posts, you can remove those items from that navigation.yml file to remove them from the header. 

Create content & metadata
------
For site content, there is one markdown file for each type of content, which are stored in directories like _publications, _talks, _posts, _teaching, or _pages. For example, each talk is a markdown file in the [_talks directory](https://github.com/academicpages/academicpages.github.io/tree/master/_talks). At the top of each markdown file is structured data in YAML about the talk, which the theme will parse to do lots of cool stuff. The same structured data about a talk is used to generate the list of talks on the [Talks page](https://academicpages.github.io/talks), each [individual page](https://academicpages.github.io/talks/2012-03-01-talk-1) for specific talks, the talks section for the [CV page](https://academicpages.github.io/cv), and the [map of places you've given a talk](https://academicpages.github.io/talkmap.html) (if you run this [python file](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.py) or [Jupyter notebook](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb), which creates the HTML for the map based on the contents of the _talks directory).

**Markdown generator**

I have also created [a set of Jupyter notebooks](https://github.com/academicpages/academicpages.github.io/tree/master/markdown_generator
) that converts a CSV containing structured data about talks or presentations into individual markdown files that will be properly formatted for the Academic Pages template. The sample CSVs in that directory are the ones I used to create my own personal website at stuartgeiger.com. My usual workflow is that I keep a spreadsheet of my publications and talks, then run the code in these notebooks to generate the markdown files, then commit and push them to the GitHub repository.

How to edit your site's GitHub repository
------
Many people use a git client to create files on their local computer and then push them to GitHub's servers. If you are not familiar with git, you can directly edit these configuration and markdown files directly in the github.com interface. Navigate to a file (like [this one](https://github.com/academicpages/academicpages.github.io/blob/master/_talks/2012-03-01-talk-1.md) and click the pencil icon in the top right of the content preview (to the right of the "Raw | Blame | History" buttons). You can delete a file by clicking the trashcan icon to the right of the pencil icon. You can also create new files or upload files by navigating to a directory and clicking the "Create new file" or "Upload files" buttons. 

Example: editing a markdown file for a talk
![Editing a markdown file for a talk](/images/editing-talk.png)

For more info
------
More info about configuring Academic Pages can be found in [the guide](https://academicpages.github.io/markdown/). The [guides for the Minimal Mistakes theme](https://mmistakes.github.io/minimal-mistakes/docs/configuration/) (which this theme was forked from) might also be helpful.

-->
