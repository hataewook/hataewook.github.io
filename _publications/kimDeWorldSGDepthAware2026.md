---
title: "DeWorldSG: Depth-Aware 3D Semantic Scene Graph Generation via World-Model Priors"
collection: publications
permalink: /publication/kimDeWorldSGDepthAware2026
excerpt: ''
date: 2026-09-10
venue: 'European Conference on Computer Vision (ECCV), 2026'
paperurl: 'https://link.springer.com/chapter/10.1007/978-3-032-37356-4_1'
imgurl: 'deworldsg2026.png'
authors:
  - name: Seok-Young Kim
    link: https://seokyoung.com/
  - name: Abdelrahman Elskhawy
    link: https://hex-lab.io/author/abdelrahman-boody-elskhawy/
  - name: Taewook Ha
    link: 
  - name: Dooyoung Kim
    link: https://scholar.google.com/citations?hl=en&user=2DwDeKIAAAAJ
  - name: Eunjae Shin
    link: mailto:ejshin@kaist.ac.kr
  - name: Benjamin Busam
    link: https://www.cs.cit.tum.de/camp/members/benjamin-busam/
  - name: Woontack Woo
    link: https://scholar.google.com/citations?hl=en&user=s3Z4Q1oAAAAJ
links:
  - name: paper
    link: https://link.springer.com/chapter/10.1007/978-3-032-37356-4_1
  - name: arXiv
    link: https://arxiv.org/abs/2607.00889
  - name: project page
    link: https://deworldsg2026.github.io/
  - name: code
    link: https://github.com/SeokyoungXR/DeWorldSG
---

We present DeWorldSG, a novel framework that generates spatio-temporally robust 3D Semantic Scene Graphs from RGB-D sequences. Existing methods often struggle to construct reliable 3D scene graphs due to unstable 3D object representations and missing relations caused by frame-wise inference. DeWorldSG addresses these issues by estimating instance-level geometric 3D Gaussian distributions through depth-guided filtering and representing each object as a probabilistic 3D node rather than a single projected point. To mitigate relational sparsity from frame-wise inference, our framework further aggregates spatiotemporal evidence across object pairs and refines relations using contextual priors derived from a world model (V-JEPA 2). Experiments on the 3DSSG and ReplicaSSG datasets demonstrate state-of-the-art performance in both object and predicate prediction, while producing temporally consistent scene structures. In particular, our method improves triplet recall by 77.4% and predicate recall by 23.2% over prior state-of-the-art approaches, making it suitable for robotic manipulation and AR applications.
