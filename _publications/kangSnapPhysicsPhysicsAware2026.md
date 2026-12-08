---
title: "SnapPhysics: A Physics-Aware Scene Graph from a Single View for Interactive Mixed Reality Scenes"
collection: publications
permalink: /publication/kangSnapPhysicsPhysicsAware2026
excerpt: ''
date: 2026-10-01
venue: 'IEEE International Symposium on Mixed and Augmented Reality (ISMAR), 2026'
paperurl: 'https://doi.org/10.1109/ISMAR70079.2026.00076'
imgurl: 'snapphysics2026.jpg'
authors:
  - name: Suji Kang
    link: https://www.linkedin.com/in/kangsuji/
  - name: Seok-Young Kim
    link: https://seokyoung.com/
  - name: Young Bin Kim
    link: https://youngbin0212.github.io/
  - name: Taewook Ha
    link: 
  - name: Dieter Schmalstieg
    link: https://schmalstieg.github.io/
  - name: Shohei Mori
    link: https://mugichoko445.github.io/
  - name: Woontack Woo
    link: https://scholar.google.com/citations?hl=en&user=s3Z4Q1oAAAAJ
links:
  - name: paper
    link: https://doi.org/10.1109/ISMAR70079.2026.00076
  - name: arXiv
    link: https://arxiv.org/abs/2609.19815
  - name: project page
    link: https://snapphysics-ismar2026.github.io/
  - name: video
    link: https://youtu.be/yspCycKY7Do
---

We propose SnapPhysics, a training-free framework that reconstructs 3D objects and estimates their physical properties such as mass, friction, and center of gravity from a single image. For physically coherent interactions in mixed reality (MR), such properties are as important as geometry. Prior approaches infer them by analyzing object dynamics in video, which is computationally costly, or by querying vision-language models (VLMs) on single images, which lacks geometric grounding and inter-object relationships. We address these limitations by combining instance-level 3D reconstruction and spatial alignment with a physics-aware scene graph that encodes these relationships and per-object metric geometry as structured context for VLM-based property reasoning. Experiments on 3D-FRONT show that SnapPhysics improves scene-level F-Score by 18.6% over the best learning-based method, and on real captured scenes with ground-truth mass, it reduces the mean absolute log difference error (mALDE) by up to 20.5% and improves log-scale correlation by up to 19.6% over VLM-only estimation. SnapPhysics enables physically interactive MR experiences without manual parameter tuning.
