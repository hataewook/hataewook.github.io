---
title: "연구 노트 & 에디토리얼 스타일 가이드"
published: false
date: 2026-12-08 21:40:00 +0900
permalink: /writing/ko/editorial-style-guide/
lang: ko
translation_key: editorial-style-guide
excerpt: "Tufte 스타일 측면 각주, 콜아웃 박스, 수식, 코드 블록과 한/영 전환이 어떻게 보이는지 확인하는 샘플 노트입니다."
tags:
  - notes
  - spatial-computing
---

연구 노트 공간에 오신 것을 환영합니다.<sup class="footnote-ref">1</sup><span class="marginnote"><strong>1.</strong> Tufte 스타일의 측면 각주입니다. 데스크톱에서는 본문 오른쪽 여백에 나란히 표시되며, 각주 번호나 노트에 마우스를 올리면 서로 하이라이트됩니다.</span>
이곳에는 **3D 장면 이해**, **인간–장면 상호작용(Human–Scene Interaction)**, 그리고 **혼합현실(MR)**에 관한 직관과 구현 메모를 기록합니다.

## 콜아웃 블록

라이트/다크 모드에 자동으로 맞춰지는 시맨틱 콜아웃 패널로 정의, 예시, 요약을 깔끔하게 구분할 수 있습니다.

<div class="note-definition" markdown="1">
<span class="note-label">Definition — 3D Intention Area</span>
희소한 머리–손 움직임 단서 $M_{1:t}$와 3차원 장면 기하 정보 $\mathcal{S} \subset \mathbb{R}^3$가 주어졌을 때, 의도 예측 모델은 시간 지평 $\Delta t$ 이내의 향후 상호작용 영역 분포 $p(x \mid M_{1:t}, \mathcal{S})$를 추정합니다.
</div>

<div class="note-example" markdown="1">
<span class="note-label">Example — Cross-Attention Fusion</span>
모든 객체 인스턴스를 사전에 명시적으로 분할하는 대신, 모션 토큰으로 장면 포인트 클라우드 토큰에 직접 질의하면 복잡하거나 처음 보는 장면에서도 기하적 맥락을 온전히 유지할 수 있습니다.
</div>

<div class="note-recap" markdown="1">
<span class="note-label">Recap</span>
수식은 간결하게, 가정은 명확하게 적고, 복잡한 표기보다 기하학적 직관을 우선합니다.
</div>

## 이미지와 캡션

일반 마크다운 이미지(`![alt](경로)`)는 본문 폭에 맞춰 깔끔하게 들어갑니다:

![DeWorldSG 개요](/images/deworldsg2026.png)

`<figure>`와 `<figcaption>`을 사용하면 캡션이 달린 논문 스타일 그림으로 표현할 수 있습니다:

<figure>
  <img src="/images/snapphysics2026.jpg" alt="SnapPhysics 파이프라인 개요">
  <figcaption>Figure 1. 단일 RGB 이미지에서 3D 객체와 물리 속성을 추정하는 SnapPhysics 개요.</figcaption>
</figure>

## 코드와 인용문

> "단순함이란 뻔한 것을 덜어내고 의미 있는 것을 남기는 것이다."

```python
# 간단한 어텐션 가중치 계산 예시
scores = (motion_q @ scene_k.T) / (d_k ** 0.5)
attn = softmax(scores, dim=-1)
intention_feat = attn @ scene_v
```

*(직접 글을 쓰기 시작하시면 `_posts/2026-12-08-editorial-style-guide*.md` 샘플 파일들은 자유롭게 수정하거나 삭제하셔도 됩니다.)*
