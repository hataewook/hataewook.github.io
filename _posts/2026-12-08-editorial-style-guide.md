---
title: "Research Notes & Editorial Style Guide"
published: false
date: 2026-12-08 21:40:00 +0900
permalink: /writing/editorial-style-guide/
lang: en
translation_key: editorial-style-guide
excerpt: "A short sample note showing how Tufte-inspired typography, callouts, margin notes, math, and code look in this blog."
tags:
  - notes
  - spatial-computing
---

Welcome to the research notes section.<sup class="footnote-ref">1</sup><span class="marginnote"><strong>1.</strong> This is a Tufte-style margin note — hover the footnote number above to highlight it. Use it for side remarks, citations, or intuition without breaking the main prose flow.</span>
Here I jot down intuition, reading notes, and implementation details on **3D scene understanding**, **human–scene interaction**, and **Mixed Reality**.

## Callout Blocks

You can structure research notes using lightweight semantic callout panels that adapt automatically to both light and dark modes.

<div class="note-definition" markdown="1">
<span class="note-label">Definition — 3D Intention Area</span>
Given a sparse stream of head–hand motion cues $M_{1:t}$ and scene geometry $\mathcal{S} \subset \mathbb{R}^3$, an intention predictor estimates the spatial distribution $p(x \mid M_{1:t}, \mathcal{S})$ over upcoming interaction regions within horizon $\Delta t$.
</div>

<div class="note-example" markdown="1">
<span class="note-label">Example — Cross-Attention Fusion</span>
Instead of explicitly segmenting every object instance beforehand, querying scene point-cloud tokens directly with motion tokens preserves geometric context even in cluttered or unseen scenes.
</div>

<div class="note-recap" markdown="1">
<span class="note-label">Recap</span>
Keep equations concise, state assumptions explicitly, and prefer geometric intuition over dense notation.
</div>

## Figures & Images

Plain Markdown images scale cleanly to the prose column width:

![DeWorldSG Overview](/images/deworldsg2026.png)

And `<figure>` with `<figcaption>` adds a clean centered caption:

<figure>
  <img src="/images/snapphysics2026.jpg" alt="SnapPhysics pipeline overview">
  <figcaption>SnapPhysics reconstructs 3D objects and estimates physical properties from a single RGB image.</figcaption>
</figure>

## Code & Quotes

> "Simplicity is about subtracting the obvious and adding the meaningful."

```python
# Minimal attention weight illustration
scores = (motion_q @ scene_k.T) / (d_k ** 0.5)
attn = softmax(scores, dim=-1)
intention_feat = attn @ scene_v
```

*(Feel free to edit or delete `_posts/2026-12-08-editorial-style-guide.md` once you start writing your own posts.)*
