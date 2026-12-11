---
title: "메타버스는 정의된 적이 있었을까 — 포스트메타버스를 묻기 전에"
published: true
date: 2026-12-08
permalink: /writing/ko/postmetaverse-definitions/
lang: ko
translation_key: postmetaverse-definitions
excerpt: "포스트메타버스를 정의하기에 앞서, 1992년 『스노 크래시』부터 2025년의 서베이까지 메타버스의 정의들을 톺아보고, 그 안에서 반복되는 키워드들을 정리해 본다."
tags:
  - metaverse
  - postmetaverse
  - mixed-reality
---

'메타버스'라는 단어는 2021년 무렵에 세상을 바꿀 것처럼 등장했지만, 이제는 생성형 AI에 밀려서 사장된 유행어 정도의 취급을 받게 되었다. 이미 단어의 라이프 사이클이 탄생에서 죽음까지 지나버린 이 시점에서도 "그래서 메타버스가 정확히 뭔데?"라는 질문에는 답하기가 어렵다. 아니, 정정하자면 "그래서 메타버스가 정확히 뭐였는데?"일까.

이 글은 2025년 12월에 KAIST [UVR Lab](https://uvrlab.org/) 세미나에서 발표한 내용을 글로 다시 정리한 것이다. 연구실에서는 메타버스의 '이후', 즉 포스트메타버스를 정의하고 평가하는 작업을 하고 있다. 그런데 '포스트'라는 접두사를 붙이려면 기준점이 있어야 한다. 메타버스는 과연 정의된 적이 있었을까? 과거에는 어떻게 정의되었고, 지금은 어떻게 정의되며, 사람들은 그것을 어떻게 인식해 왔을까? 세미나 발표에서는 이 질문을 다루어보았다.

이 발표에선 메타버스라는 개념의 시작이 된 1992년의 소설 한 권부터 2025년의 서베이 논문까지, 각종 연구들에서 메타버스를 어떻게 서술했는지 시간 순서대로 따라가 보았다. 그리고 거기서 반복해서 등장하는 키워드들을 모아서 메타버스의 요소를 정의해보았다.

<!-- 고, 그 이후 단계로 나아간 포스트메타버스는 어떤 모습일지를 제안해보았다. -->

<div class="note-callout" markdown="1">
<span class="note-label">Note</span>
여기서 등장하는 문헌들은 체계적으로 리뷰된 문헌이 아닌 단순 검색과 매뉴얼한 확인을 통해서 수집된 문헌들로, systematic review paper의 역할을 하지 못한다는 점을 알린다.

또한, 이 내용은 연구실이 나아가는 방향성에 나의 생각을 더한 내용으로, 연구실의 공식 의견과는 관계없다는 점을 알린다.
</div>

## 서론: 파편화된 메타버스
메타버스에 관한 연구는 많지만, 대부분은 정의나 이론, 혹은 교육·마케팅·의료 같은 특정 응용 영역에 국한된 단편적인 접근이었다. 메타버스 전체를 하나의 체계로 바라보는 관점은 의외로 드물다. 메타버스 서비스 또한 XR과 AI 기술을 기반으로 빠르게 늘어났지만, 저마다 공통적인 요소 없이 각 서비스의 필요와 파편적인 목적에 맞춰 산발적으로 발전해왔다. 이러한 현황에 따라 UVR 연구실에서는 포스트메타버스를 다루기 전에 먼저 메타버스 서비스<sup class="footnote-ref">1</sup><span class="marginnote"><strong>1.</strong> 논문에서는 '메타버스 플랫폼'이라고 표현했다.</span>를 평가하기 위한 기준을 제안하는 연구를 진행했다.<sup class="footnote-ref">2</sup><span class="marginnote"><strong>2.</strong> Shin et al. (2024), <em>IEEE Consumer Electronics Magazine</em>.</span>

<figure>
<img src="/posts_dir/postmetaverse_261208/images/shin2024-evaluation-factors.png" alt="메타버스 플랫폼 평가 요인 표: 시스템 수준의 Virtual-Real Convergence, Interoperability, Economic System과 사용자 수준의 Avatar Embodiment, Connectivity, Creative Activity">
<figcaption>그림 1. 메타버스 플랫폼 평가 요인. 시스템 수준(가상–현실 융합, 상호운용성, 경제 시스템)과 사용자 수준(아바타 체화, 연결성, 창작 활동)의 여섯 요인으로 구성된다. 출처: Shin et al. (2024).</figcaption>
</figure>

그리고 이러한 메타버스에 대한 리뷰와 평가를 통해서 메타버스 이후의 포스트메타버스에 대한 밑그림을 그릴 수 있었고, 이는 마찬가지로 UVR 연구실에서 작성한 '메타 객체(Meta Object)'<sup class="footnote-ref">3</sup><span class="marginnote"><strong>3.</strong> Kim et al. (2025), <em>IEEE Computer Graphics and Applications</em>.</span>에 대한 논문에서 처음 제시되었다.

<div class="note-definition" markdown="1">
<span class="note-label">Definition — Post-Metaverse (Kim et al., 2025)</span>
"The post-metaverse is a reality–virtuality convergence economic platform that transcends the constraints of space and time to connect, communicate, and collaborate with people."
</div>

여기서 정의된 바에 따르면 포스트메타버스는 시공간의 제약을 넘어 사람들이 사회적으로 연결되고, 소통하고, 협업할 수 있게 하는 현실-가상 융합 경제 플랫폼이라고 볼 수 있다. 이 한 줄은 명쾌하지만, 사실 이 정의는 메타버스의 정의라고 해도 이상한 점을 느낄 수가 없고, 심지어는 SNS의 정의라고 해도 이상한 점이 없다. 왜 그럴까.

그 이유는 어쩌면 포스트메타버스는 SNS 혹은 메타버스가 극한으로 발전한 이상향을 얘기하고 있기 때문일 수 있다. 즉, 포스트메타버스는 기존의 정의들과 요소를 달리하는 것이 아니라 각 요소들의 레벨을 다르게 해서 정의해야 한다는 것이고, 메타버스를 정의할 수 있는 요소들이 있다면 각 요소들이 이상적으로 발전한 것을 포스트메타버스라고 할 수 있을 것이다. 말 그대로 메타버스의 "포스트"라고도 할 수 있겠다. 그렇다면 그 메타버스를 정의할 수 있는 요소들이란 무엇일까?

## 메타버스 정의의 계보
### 1990년대: 소설에서 학술 논문으로
메타버스라는 단어는 (너무나 많이 알려졌듯이) 닐 스티븐슨(Neal Stephenson)의 1992년 SF 소설 『스노 크래시(Snow Crash)』에서 처음 등장했다.<sup class="footnote-ref">4</sup><span class="marginnote"><strong>4.</strong> Stephenson (1992), <em>Snow Crash</em>.</span> 소설 속 인물들은 아바타의 모습으로 컴퓨터가 만들어 낸 3차원 가상 공간에 접속해 일하고, 어울리고, 거래한다.

그렇다면, 학술 논문에서는 언제 어디서 처음 등장한 걸까. 학술 문헌에 이 단어가 처음 등장한 것은<sup class="footnote-ref">5</sup><span class="marginnote"><strong>5.</strong> Jauhiainen et al. (2022), <em>Sustainability</em>에 따르면.</span> 그로부터 3년 뒤다. Web of Science와 Scopus 기준으로 메타버스를 주제로 한 최초의 문헌은 1995년 『뉴 사이언티스트(New Scientist)』에 실린 「How to build a metaverse」다.<sup class="footnote-ref">6</sup><span class="marginnote"><strong>6.</strong> Flower (1995), <em>New Scientist</em>.</span> 흥미롭게도 이 글이 다룬 것은 하나의 가상세계에서 다른 가상세계로 넘어가는 문제였고, 이는 이후에 상호운용성(interoperability)으로 다뤄지는 요소로, 이 요소가 1995년의 첫 문헌에서부터 등장한 셈이다.

이러한 메타버스라는 개념의 등장 시기가 또 흥미로운 것은 이 시기가 실시간 3D 그래픽스의 기반이 갖춰지던 때이기도 하다는 것이다. OpenGL이 1992년, DirectX가 1995년에 공개되었고, 1999년에는 NVIDIA가 "세계 최초의 GPU"로 GeForce 256을 내놓았다. 소설 속 상상을 실제로 구현해 볼 수 있는 도구들이 등장하기 시작한 것이다.

### 2000년대: 가상세계 안의 사회
2000년대로 넘어가면서 Active Worlds 같은 3D 가상 커뮤니티에서 사람들이 공간을 어떻게 쓰고 서로 어떻게 상호작용하는지를 관찰하는 연구가 등장했다.<sup class="footnote-ref">7</sup><span class="marginnote"><strong>7.</strong> Schroeder et al. (2001), <em>Futures</em>.</span> 가상 공간에서의 사회 활동이 본격적인 연구 대상이 되기 시작한 것이다.

같은 무렵 SIGGRAPH에 발표된 논문에서는 메타버스를 이렇게 설명한다.<sup class="footnote-ref">8</sup><span class="marginnote"><strong>8.</strong> Jaynes et al. (2002), <em>SIGGRAPH 2002 Abstracts</em>.</span>

> "The Metaverse is a synthesized world that combines computer generated elements with the real-world to either augment or supplant a user's view of reality. To fully participate in this meta-world, users must access it through a unique interface that is visually immersive and non-restrictive, interactive and collaborative."

메타버스를 컴퓨터가 만든 요소와 현실 세계를 결합한 합성 세계로 보고, 그것이 사용자의 현실을 증강할 수도, 대체할 수도 있다고 얘기하고 있다. 2002년의 정의에서는 오히려 현실 세계의 축을 두고 메타버스를 설명하고자 하였는데, 이는 완전한 가상세계처럼 메타버스를 묘사하는 최근의 정의들과 재밌는 대비를 보여준다. 같은 저자진은 이후 2004년 CHI에서 다시 메타버스를 “a synthesized world that combines computer generated elements and real-world elements, allowing them to co-exist thereby breaking the physical barriers of time and space that would normally constrain them”, 즉 컴퓨터 생성 요소와 실제 세계 요소가 공존하며 시간과 공간의 제약을 넘을 수 있게 해주는 합성 세계라고 정의하며 그 정의를 더 확장했다.<sup class="footnote-ref">9</sup><span class="marginnote"><strong>9.</strong> Mazur &amp; Lio (2004), <em>CHI '04 Extended Abstracts</em>.</span>

2003년에는 Active Worlds에 이어서 세컨드 라이프(Second Life)가 출시된다. 아바타로 접속해 땅을 사고, 건물을 짓고, 물건을 만들어 팔 수 있는 이 가상세계는 이후 몇 년간 사실상 메타버스의 대명사가 되며, 많은 메타버스 연구, 가상세계 안에서의 사회적 관계 형성이나 사회 활동에 대한 연구의 테스트베드가 되었다.

2007년에는 메타버스 담론에서 자주 인용되는 대표적인 문헌 중 하나인 메타버스 로드맵(Metaverse Roadmap)이 발표된다.<sup class="footnote-ref">10</sup><span class="marginnote"><strong>10.</strong> Smart et al. (2007), <em>Metaverse Roadmap</em>.</span> 여기서는 메타버스를 이렇게 정의한다: 가상으로 강화된 물리적 현실과, 물리적으로 지속되는 가상 공간의 융합.

> "The Metaverse is the convergence of 1) virtually-enhanced physical reality and 2) physically persistent virtual space."

로드맵은 여기에 더해 증강(Augmentation)–시뮬레이션(Simulation), 내밀(Intimate)–외부(External)라는 두 축을 교차시켜 증강현실, 라이프로깅, 거울세계, 가상세계라는 네 가지 시나리오를 제시했다.

<figure>
  <img src="/posts_dir/postmetaverse_261208/images/smart2007-metaverse-roadmap.png" style="max-width: 420px;" alt="Augmentation–Simulation 축과 External–Intimate 축이 만드는 네 사분면에 Augmented Reality, Lifelogging, Mirror Worlds, Virtual Worlds가 배치된 그림">
  <figcaption>그림 2. 메타버스 로드맵의 네 가지 시나리오. 증강–시뮬레이션 축과 외부–내밀 축이 만드는 사분면에 증강현실, 라이프로깅, 거울세계, 가상세계가 놓인다. 출처: Smart et al. (2007).</figcaption>
</figure>

여기서 짚어 둘 점은, 이 로드맵이 이 시나리오들을 "가능한 미래를 탐색하기 위한 도구"라고 분명히 말한다는 것이다. 즉, 메타버스가 향할 수 있는 네 가지 방향성을 얘기하며, 어느 시나리오든 메타버스의 시나리오라는 것을 로드맵에서는 얘기하였다. 그러나, 많은 인용에서 이것을 단순히 네 가지의 독립된 종류(type)라고 오독하면서 메타버스에 대한 혼란이 더욱 커져갔다.

이 이후 2000년대 후반 학계에서는 세컨드 라이프의 영향인지 현실과의 융합보다는 완전한 가상세계 쪽으로 메타버스를 바라보기 시작했다.

- Leenes(2007)는 메타버스를 플레이어가 아바타로 돌아다니는 컴퓨터 생성 3D 환경(computer generated 3D environment)으로 보았다.<sup class="footnote-ref">11</sup><span class="marginnote"><strong>11.</strong> Leenes (2007), <em>IFIP Summer School</em>.</span>
- Bardzell과 Shankar(2007)는 대규모 다중 사용자 온라인 게임(MMOG)의 한 변형으로서, 참여자가 직접 만들어 가는 가상 공간(participant-created virtual space)이라고 했다.<sup class="footnote-ref">12</sup><span class="marginnote"><strong>12.</strong> Bardzell &amp; Shankar (2007), <em>ICVR</em>.</span>
- Wright 등(2008)은 많은 사람이 동시에 사회적 상호작용을 할 수 있는 광범위한 3D 네트워크 가상세계로 정의하면서, 가상과 현실이 겹쳐지는 새로운 사회적 상호작용을 '증강된 이중성(augmented duality)'이라 불렀다.<sup class="footnote-ref">13</sup><span class="marginnote"><strong>13.</strong> Wright et al. (2008), <em>ACE</em>.</span>
- Frey 등(2008)은 단일 인터페이스로 접근할 수 있는, 사용자가 만든 수많은 가상세계들의 상호연결된 시스템이라는 정의를 내렸다. 그리고 이 정의에 따르면 오늘날 존재하는 유일한 메타버스는 월드와이드웹뿐이라고 덧붙였다.<sup class="footnote-ref">14</sup><span class="marginnote"><strong>14.</strong> Frey et al. (2008), <em>MMVE Workshop</em>.</span>
- Lombardi와 Lombardi(2009)는 이 용어가 서로 호환되지 않는 수많은 아바타 기반 가상세계에 너무 쉽게 붙여지고 있다고 비판하며, 열린 메타버스의 조건으로 개방적·비독점적 기술, 웹 브라우저에 대응하는 가상세계 브라우저, 그리고 가상세계 사이를 넘나드는 3D 하이퍼링크를 제시했다.<sup class="footnote-ref">15</sup><span class="marginnote"><strong>15.</strong> Lombardi &amp; Lombardi (2009), <em>Online Worlds</em>.</span>
- Prisco(2009)는 수십억 명의 사용자가 아바타로 일과 여가를 보내는 세계를 그렸고,<sup class="footnote-ref">16</sup><span class="marginnote"><strong>16.</strong> Prisco (2009), <em>Online Worlds</em>.</span> Bourlakis 등(2009)은 경제·사회·여가 활동을 위한 새로운 차원과 영역을 더해 물리적 세계를 확장하는 가상세계로 보았다.<sup class="footnote-ref">17</sup><span class="marginnote"><strong>17.</strong> Bourlakis et al. (2009), <em>Electronic Commerce Research</em>.</span>

이 시기의 관점을 가장 잘 요약하는 것은 Davis 등(2009)의 정의다.<sup class="footnote-ref">18</sup><span class="marginnote"><strong>18.</strong> Davis et al. (2009), <em>JAIS</em>.</span>

> "Metaverses are immersive three-dimensional virtual worlds (VWs) in which people interact as avatars with each other and with software agents, using the metaphor of the real world but without its physical limitations."

즉, 이때의 메타버스는 '현실에서 벗어나 물리적 제약은 없는, 아바타로 살아갈 수 있는 현실을 닮은 몰입형 3D 가상세계'로 정의되었다. 더 나아가서는, 2010년의 한 연구는 메타버스를 아예 현실을 닮은 동기적(synchronous) 3D 가상세계, 즉 소셜 미디어의 한 종류로 분류하기도 했다.<sup class="footnote-ref">19</sup><span class="marginnote"><strong>19.</strong> Kanematsu et al. (2010), <em>KES</em>.</span>

### 2010년대: 폭풍전야의 시기

2012년, 오큘러스(Oculus)가 킥스타터 캠페인으로 Rift를 공개하면서 상용 HMD가 다시 주목을 받기 시작했다. 하지만, 메타버스는 여전히 그저 사람들이 마치 현실에서처럼 공유하고 상호작용할 수 있는 컴퓨터 생성 세계였다.<sup class="footnote-ref">20</sup><span class="marginnote"><strong>20.</strong> Vernaza et al. (2012), <em>TAEE</em>.</span>

이 시기 가장 체계적인 정리는 Dionisio 등(2013)의 ACM Computing Surveys 논문이었는데,<sup class="footnote-ref">21</sup><span class="marginnote"><strong>21.</strong> Dionisio et al. (2013), <em>ACM Computing Surveys</em>.</span> 이들은 실현 가능한 메타버스의 핵심 구성 요소로 네 가지를 꼽았다.

1. **실재감(Realism)**: 사용자가 심리적·정서적으로 몰입할 수 있을 만큼 가상 공간이 충분히 사실적인가?
2. **편재성(Ubiquity)**: 데스크톱부터 모바일까지 모든 디지털 기기로 접근할 수 있고, 그 사이를 오가는 동안 사용자의 가상 정체성이 유지되는가?
3. **상호운용성(Interoperability)**: 디지털 자산이 구현체에 상관없이 호환되고, 사용자가 몰입을 깨지 않고 장소 사이를 이동할 수 있는가?
4. **확장성(Scalability)**: 엄청난 수의 사용자가 동시에 접속해도 시스템의 효율과 사용자 경험이 유지되는가?

2010년대 후반에는 상용 HMD의 등장과 함께 누구나 VR을 체험할 수 있게 되면서 메타버스가 여러 응용 영역으로 퍼져 나간다. 비콘과 HMD를 결합한 박물관 전시 연구는 메타버스를 VR과 AR의 융합으로 만들어진 공간으로 설명했고,<sup class="footnote-ref">22</sup><span class="marginnote"><strong>22.</strong> Choi &amp; Kim (2017), <em>IJIM</em>.</span> 전자상거래와 마케팅 분야에서는 메타버스를 독특하게 몰입적이고 광대한 디지털 생태계, 혹은 사용자가 컴퓨터 생성 환경 및 다른 사용자와 상호작용하는 몰입형 VR 공간으로 보았다.<sup class="footnote-ref">23</sup><span class="marginnote"><strong>23.</strong> Rathore (2017a), <em>IJNMS</em>.</span><sup class="footnote-ref">24</sup><span class="marginnote"><strong>24.</strong> Rathore (2017b), <em>IJNMS</em>.</span> 같은 저자의 2018년 논문에서는 메타버스 로드맵의 정의를 이어받아, 메타버스를 여러 개의 지속적인 VR 환경이 매끄럽게 연결된 집합적 가상 공유 공간이자 잠재적으로 물리 세계 전체를 덮는 공간으로 설명하였다.<sup class="footnote-ref">25</sup><span class="marginnote"><strong>25.</strong> Rathore (2018), <em>Eduzone</em>.</span>

그리고, 이 사이에 코로나19 바이러스가 유행하면서 분명하게 메타버스에 대한 관심에 큰 영향을 끼쳤을 것이다. 그러나 많은 사회학자들이 이를 다루기에 여기선 기술과 관련된 내용만 다루도록 하고자 한다. 

### 2021년: 폭발

2021년 10월, 페이스북은 사명을 메타(Meta)로 바꾸고 메타버스를 회사의 미래로 선언했다. 검색 관심도는 수직으로 치솟았다.

<figure>
  <img src="/posts_dir/postmetaverse_261208/images/google-trends-metaverse.png" alt="2004년부터의 구글 트렌드 metaverse 검색 관심도 그래프. 2021년 말 급등 후 하락">
  <figcaption>그림 3. 구글 트렌드의 'metaverse' 검색 관심도 추이(2004년~). 2021년 10월 페이스북의 사명 변경 직후 급등했다가 빠르게 내려온다. 출처: Google Trends.</figcaption>
</figure>

관심이 폭발하자 정의도 쏟아졌다. 2021년 한 해에 나온 정의들만 모아 보아도 다음과 같다.

- 현실 세계의 시뮬레이션으로서 인간과 사회에 관한 모든 영역을 포괄하는 연구 플랫폼. AR/VR, 다중 사용자 온라인 게임, 디지털 트윈, 블록체인이 그 구성 요소이며, 완전한 실현을 위해서는 5G, AR/VR 하드웨어와 콘텐츠의 보급, P2P 기술의 확산이 필요하다.<sup class="footnote-ref">26</sup><span class="marginnote"><strong>26.</strong> Narin (2021), <em>Journal of Metaverse</em>.</span>
- 물리 세계와 연결된, 가설적인 합성 환경(hypothetical synthetic environment linked to the physical world).<sup class="footnote-ref">27</sup><span class="marginnote"><strong>27.</strong> Nalbant &amp; Uyanık (2021), <em>Journal of Metaverse</em>.</span>
- AR과 VR 서비스의 도움으로 모든 활동이 이루어지는 3D 가상 공유 세계.<sup class="footnote-ref">28</sup><span class="marginnote"><strong>28.</strong> Damar (2021), <em>Journal of Metaverse</em>.</span>
- 탈중앙화되고 오래 지속되는 3D 가상환경을 지원하는, 앞으로 올 인터넷의 다음 버전.<sup class="footnote-ref">29</sup><span class="marginnote"><strong>29.</strong> George et al. (2021), <em>IJARTET</em>.</span>
- 사용자가 아바타로서 서로, 그리고 소프트웨어 애플리케이션과 상호작용하는 3D 가상 공간 기반의 차세대 인터넷.<sup class="footnote-ref">30</sup><span class="marginnote"><strong>30.</strong> Duan et al. (2021), <em>ACM Multimedia</em>.</span>
- 아바타로 상호작용하는 차세대 인터넷. 완전히 작동하는 메타버스는 진정성(authenticity), 편재성, 상호연결성, 다재다능성(versatility)을 갖추어야 하며, 블록체인이 디지털 자산의 고유성·지속성·거래 가능성을 보장한다.<sup class="footnote-ref">31</sup><span class="marginnote"><strong>31.</strong> Lippert et al. (2021), <em>IEEE SPICSCON</em>.</span>
- 가상세계, 확장된 현실, 인터넷의 집합을 포함하는 집합적 가상 공유 공간. 영속성(Permanence), 분산성(Distributed), 그리고 현실과의 공진화(Co-evolution)라는 세 가지 특성을 가진다.<sup class="footnote-ref">32</sup><span class="marginnote"><strong>32.</strong> Wang, Yan &amp; Zhou (2021), <em>CECIT</em>.</span>
- 인터넷 발전의 필연적 종착지(endgame). 현실과 섞이지만 현실에 의존하지는 않는 고도로 발달한 인공 가상세계로, 시간이 지나면 현실에 기대면서도 독립적인 '가상 문명'으로 발전한다.<sup class="footnote-ref">33</sup><span class="marginnote"><strong>33.</strong> Fang &amp; Shen (2021), <em>Metaverse</em>.</span>

같은 해 Parisi가 블로그에 작성한 '메타버스의 일곱 가지 규칙'<sup class="footnote-ref">34</sup><span class="marginnote"><strong>34.</strong> 이 규칙이 정말 의미가 있는 규칙인지는 차치하더라도</span>은 당시의 메타버스를 "탈중앙화된" 세계로 바라보는 분위기를 잘 보여준다.<sup class="footnote-ref">35</sup><span class="marginnote"><strong>35.</strong> Parisi (2021), <em>Medium</em>. <a href="https://medium.com/meta-verses/the-seven-rules-of-the-metaverse-7d4e06fa864c">링크</a></span> 메타버스는 단 하나뿐이고, 모두를 위한 것이며, 누구도 통제하지 않는다. 메타버스는 개방되어 있고, 하드웨어에 독립적이며, 네트워크다. 그리고, 메타버스는 인터넷이다.

2021년 arXiv에 처음 공개되어 2024년 정식 출판된 서베이 논문은 이 시기의 정의 중 가장 포괄적이다.<sup class="footnote-ref">36</sup><span class="marginnote"><strong>36.</strong> Lee et al. (2024), <em>Foundations and Trends in HCI</em>.</span> 이들은 메타버스를 인터넷·웹 기술과 확장현실(XR)의 융합으로 가능해진, 물리와 디지털이 섞인 가상 환경으로 보며, 모든 사용자는 자신의 물리적 자아에 대응하는 아바타를 소유하고, 현실 세계를 닮은 가상 속에서 또 다른 삶을 경험할 수 있다고 보았다.

2021년의 정의들에서는 두 가지 큰 흐름을 볼 수 있다. 하나는 메타버스를 '차세대 인터넷'으로 보는 프레임이고, 다른 하나는 블록체인, 탈중앙화, 경제 시스템이라는 키워드의 부상이다. 세컨드 라이프 시절의 '가상세계'가 이제는 인터넷 전체를 대체할 무언가가 된 것이다.

### 2022년 이후: 종합의 시도, 흔들리는 정의

정의가 넘쳐나자, 이번에는 이를 종합하려는 시도가 이어졌고, 메타버스의 정의는 더더욱 복잡해져갔다.

Buchholz 등(2022)은 논문 제목부터 "메타버스는 하나가 아니다(There's more than one metaverse)"라고 말한다.<sup class="footnote-ref">37</sup><span class="marginnote"><strong>37.</strong> Buchholz et al. (2022), <em>i-com</em>.</span> Parisi의 첫 번째 규칙과 정반대의 입장이다. 이들이 제시한 일곱 가지 특성은 이렇다.
  - 메타버스는 가상세계와 증강된 현실 세계의 결합으로, 닫힌 시스템이 아니라 서로 그리고 현실과 연결되어 있다.
  - 사람들이 상호작용하고, 소통하고, 협업하며, 거래하고 소유하는 소셜 미디어다.
  - 지속적이지만 일시적인 세션도 포함할 수 있다.
  - XR 등의 기술을 활용하는 통합 시스템으로서 가능한 한 개방적이고 상호운용 가능해야 한다.
  - 사용자와 실제 환경의 상태를 캡처하는 것이 핵심이다.
  - 아바타를 통해 다양한 정도와 형태로 참여할 수 있다.
  - 현실과 긴밀하게 결합되어, 디지털 트윈 등을 통해 두 세계가 서로 영향을 주고받는다.

Wang 등(2022)은 메타버스를 "물리적으로 지속되는 가상 공간과 가상으로 강화된 물리적 현실의 융합으로 만들어진, 자기 지속적이고 초시공간적인 3D 몰입형 가상 공유 공간"으로 정의하고, 핵심 특성으로 몰입성(Immersiveness), 초시공간성(Hyper spatiotemporality), 지속가능성(Sustainability), 상호운용성(Interoperability), 확장성(Scalability), 이질성(Heterogeneity)의 여섯 가지를 들었다.<sup class="footnote-ref">38</sup><span class="marginnote"><strong>38.</strong> Wang et al. (2022), <em>IEEE Communications Surveys &amp; Tutorials</em>.</span>

Weinberger(2022)는 질적 메타종합(qualitative meta-synthesis)을 통해 다음과 같은 정의를 도출했다.<sup class="footnote-ref">39</sup><span class="marginnote"><strong>39.</strong> Weinberger (2022), <em>Future Internet</em>.</span>

> "The Metaverse is an interconnected web of ubiquitous virtual worlds partly overlapping with and enhancing the physical world. These virtual worlds enable users represented by avatars to connect and interact with each other, to experience and consume user-generated content in an immersive, scalable, synchronous and persistent environment. An economic system provides incentives for contributing to the Metaverse."

Park과 Kim(2022)은 메타버스가 AR·VR과 구별되는 세 지점을 짚었다.<sup class="footnote-ref">40</sup><span class="marginnote"><strong>40.</strong> Park &amp; Kim (2022), <em>IEEE Access</em>.</span> VR 연구가 물리적 접근과 렌더링에 집중하는 반면 메타버스는 지속 가능한 콘텐츠와 사회적 의미를 가진 '서비스'의 성격이 강하다는 것, 메타버스가 반드시 AR이나 VR 기술을 써야 하는 것은 아니라는 것, 그리고 사회적 의미를 갖기 위해서는 많은 사람을 수용할 수 있는 확장 가능한 환경이 필수라는 것이다. Xu 등(2022)은 메타버스를 "인터넷의 체화된(embodied) 버전"이라 부르며, 체화, 매끄러운 상호운용, 몰입, 공유, 그리고 가치 이전이 가능한 생태계를 핵심으로 꼽았다.<sup class="footnote-ref">41</sup><span class="marginnote"><strong>41.</strong> Xu et al. (2022), <em>IEEE Communications Surveys &amp; Tutorials</em>.</span>

그리고 2022년 11월, ChatGPT가 공개된다. 기술 업계와 대중의 관심은 빠르게 생성형 AI로 옮겨 갔다.

그 뒤로도 정의는 계속 나왔지만, 서로 맞지 않는 지점들이 점점 분명해진다. 체계적 문헌 고찰로 정의를 도출한 Ritterbusch와 Teichmann(2023)은 메타버스를 "현실의 물리 세계로부터 분리된(decoupled from the real physical world)" 가상 공간에서 아바타가 사회·경제적으로 참여하는, 지속적이고 몰입적인 3D 온라인 환경으로 정의했다.<sup class="footnote-ref">42</sup><span class="marginnote"><strong>42.</strong> Ritterbusch &amp; Teichmann (2023), <em>IEEE Access</em>.</span> 반면 Gao 등(2024)은 메타버스를 "현실 세계와 통합된(integrated with the real world) 가상세계"로 정의한다.<sup class="footnote-ref">43</sup><span class="marginnote"><strong>43.</strong> Gao et al. (2024), <em>Journal of Computer Information Systems</em>.</span> 비슷한 시기의 문헌 리뷰 두 편이 현실과의 관계에 대해서는 정반대의 결론을 내린 셈이다. 그 사이에도 메타버스를 컴퓨터 생성 요소, 가상 환경, 디지털 사물, 사용자가 조종하는 아바타로 이루어진 합성 공간으로 보는 정의,<sup class="footnote-ref">44</sup><span class="marginnote"><strong>44.</strong> Ali et al. (2023), <em>IEEE Communications Surveys &amp; Tutorials</em>.</span> 다중 기술 융합성, 사회성, 그리고 현실과 병렬적이면서 밀접하게 연결된 초시공간성으로 특징짓는 정의<sup class="footnote-ref">45</sup><span class="marginnote"><strong>45.</strong> Wang et al. (2023), <em>IEEE Internet of Things Journal</em>.</span> 등이 나란히 나왔다.

Dolata와 Schwabe(2023)는 이 혼란 자체를 연구 대상으로 삼았다.<sup class="footnote-ref">46</sup><span class="marginnote"><strong>46.</strong> Dolata &amp; Schwabe (2023), <em>Journal of Information Technology</em>.</span> 누가 메타버스를 정의하려 하는지를 추적한 끝에 이들은 이렇게 결론 내린다.

> "The analysis revealed that definitions of the Metaverse have not yet stabilized. Many mutually exclusive metaphors, explanations, and claims exist in parallel."

이들에 따르면 메타버스는 (1) 시간과 공간의 측면에서 물리적 현실을 초월하는 무언가, (2) 물리적 우주와는 구별되지만 그것을 요약·압축·묘사하는 또 하나의 우주, (3) 기존 우주에 대한 하나 이상의 가능한 대안이라는, 서로 겹치는 의미를 가진다고 하며, 물리 세계와의 관계가 메타버스를 정의하는 핵심 요소라고 얘기하고 있다.

> “In sum, metaverse can carry several related and overlapping meanings. (1) It can be something that transcends physical reality described in terms of time and space. (2) It can denote a universe distinct from the physical universe but referring to it by summarizing, condensing, or depicting its various aspects. (3) It can refer to one or more potential possible alternatives to the existing universe. These definitions highlight various possible relationships between physical reality and the Metaverse, and put them at the core of the term’s meaning.”

가장 최근인 2025년, 생성형 AI와 메타버스를 함께 다룬 리뷰는 메타버스를 가상과 물리 세계를 모두 통합해 몰입적이고, 공유되며, 상호운용 가능하고, 확장 가능한 3차원 공간을 이루는 포괄적 생태계로 정의한다.<sup class="footnote-ref">47</sup><span class="marginnote"><strong>47.</strong> Wang, Wang &amp; Siau (2025), <em>IJHCI</em>.</span> 그 안에서 사용자는 아바타로 체화되어 사회·직업·오락·창작 활동을 한다.

## 그래서, 메타버스는 무엇이었나

30여 년치 정의를 늘어놓고 나면, 처음 질문에 대한 답은 오히려 분명해진다. 메타버스는 하나로 정의된 적이 없다. 하지만 정의들 사이에서 반복해서 등장하는 표현들은 있다. 이 표현들을 비슷한 것끼리 묶어 보면 다음의 12개 키워드로 정리할 수 있다.

| 키워드 | 문헌 속 대표 표현 |
|---|---|
| **Virtuality** (가상성) | "synthetic world", "computer-generated 3D environment", "virtual worlds", "3D networked virtual world" |
| **Avatar** (아바타) | "represented by avatars", "user-controlled avatars", "embodied", "avatar-mediated" |
| **Immersive** (몰입) | "immersive", "3D", "XR", "visually immersive", "metaphor of the real world without its physical limitations" |
| **Persistent** (지속성) | "persistent", "long-lasting", "always-on", "physically persistent virtual space" |
| **Social** (사회성) | "interact", "collaborate", "socialize", "social medium", "social interaction at scale" |
| **Reality** (현실성) | "virtually-enhanced physical reality", "physically persistent virtual space", "blending physical and digital" |
| **Interoperability** (상호운용성) | "interconnected virtual worlds", "linked with each other", "interoperable", "seamlessly-linked environments" |
| **Creation** (창작) | "participant-created", "user-generated worlds", "build their own virtual dreams", "content creation" |
| **Economic** (경제) | "value transfer", "trade and own property", "economic system", "decentralized design of blockchains", "incentives" |
| **Scalability** (확장성) | "large number of people simultaneously", "thousands of users co-exist", "billions of users" |
| **Shared** (공유) | "collective virtual shared space", "shared globally", "shared virtual ecosystems" |
| **Hyper-spatiotemporality** (초시공간성) | "breaking physical barriers of time and space", "hyper spatiotemporal", "beyond physical limitations" |

어떤 정의도 이 12개를 모두 담고 있지는 않다. 각각의 정의는 이 키워드들의 서로 다른 조합이고, 시대와 저자의 관심에 따라 강조점이 달라졌을 뿐이다. 2000년대 후반에는 가상성과 아바타가, 2021년에는 경제와 상호운용성이 전면에 섰다. 그리고 가장 의견이 갈리는 것은 현실성, 즉 현실과의 관계다. 2002년의 Jaynes나 2007년의 로드맵처럼 현실을 정의의 중심에 두는 쪽이 있는가 하면, 2023년의 Ritterbusch와 Teichmann처럼 아예 현실과 분리된 공간으로 보는 쪽도 있다.

## 결론: 다시 포스트메타버스로

30여 년의 정의를 따라오며 얻은 답은 단순하다. 메타버스는 한 번도 하나로 정의된 적이 없다. 그렇다고 아무것도 아니었던 것은 아니다. 시대와 저자에 따라 강조점은 달랐어도, 정의들 안에서는 앞의 12개 키워드가 계속해서 반복된다. 메타버스는 하나의 문장으로 고정된 개념이라기보다, 이 요소들이 저마다 다른 비율로 섞인 스펙트럼에 가까웠던 셈이다.

이렇게 보면 서론에서 던졌던 질문, 즉 포스트메타버스의 정의가 왜 메타버스나 SNS의 정의처럼 읽히는지에 대한 답도 조금 더 분명해진다. 그 정의가 말하는 현실-가상 융합, 시공간 제약의 초월, 사람들 사이의 연결·소통·협업, 그리고 경제 플랫폼은 새로운 요소가 아니라, 메타버스를 이루던 요소들이 도달해야 할 수준을 가리키고 있었던 것이다. 그렇다면 포스트메타버스를 정의하는 일은 결국 두 가지 질문으로 좁혀진다. 이 요소들을 어떤 구조로 묶어 볼 것인가, 그리고 각 요소가 '이상적으로 발전했다'는 것은 어떤 상태인가.

이 두 질문에 대한 답은 현재 연구실에서 논문으로 준비하고 있어서 여기서 자세히 다루지는 못한다. 대략적인 방향만 얘기하자면, 앞서 정리한 키워드들을 몇 개의 축으로 묶고 각 축마다 발전 단계를 정의하는 방식이다. 이렇게 하면 지금의 메타버스 플랫폼들이 각 축에서 어느 단계에 와 있는지 짚어 볼 수 있고, 앞으로 어느 방향으로 나아가야 하는지도 그려 볼 수 있다. 그리고 모든 축이 이상적인 단계에 도달한 지점, 그곳을 포스트메타버스라고 정의하고자 한다. 구체적인 축과 단계는 논문이 나오면 다시 글로 정리해 보려 한다.

메타버스는 정의가 안정되기도 전에 유행의 정점을 지나 버렸다. 그렇다고 그것이 던진 질문까지 사라진 것은 아니다. 현실과 가상을 어떻게 잇고, 그 안에서 세계와 사람들이 어떻게 연결될 것인가라는 질문은 메타버스든 포스트메타버스든 혹은 어쩌면 아예 다른 또 다른 이름이든 여전히 탐구 대상일 것이다. 

## 참고문헌

<div class="references" markdown="1">

- Ali, M., Naeem, F., Kaddoum, G., & Hossain, E. (2023). Metaverse communications, networking, security, and applications: Research issues, state-of-the-art, and future directions. <em>IEEE Communications Surveys & Tutorials</em>, 26(2), 1238–1278.
- Bardzell, S., & Shankar, K. (2007). Video game technologies and virtual design: A study of virtual design teams in a metaverse. In <em>International Conference on Virtual Reality</em> (pp. 607–616). Springer.
- Bourlakis, M., Papagiannidis, S., & Li, F. (2009). Retail spatial evolution: Paving the way from traditional to metaverse retailing. <em>Electronic Commerce Research</em>, 9(1), 135–148.
- Buchholz, F., Oppermann, L., & Prinz, W. (2022). There's more than one metaverse. <em>i-com</em>, 21(3), 313–324.
- Choi, H. S., & Kim, S. H. (2017). A content service deployment plan for metaverse museum exhibitions—Centering on the combination of beacons and HMDs. <em>International Journal of Information Management</em>, 37(1), 1519–1527.
- Damar, M. (2021). Metaverse shape of your life for future: A bibliometric snapshot. <em>Journal of Metaverse</em>, 1(1), 1–8.
- Davis, A., Murphy, J., Owens, D., Khazanchi, D., & Zigurs, I. (2009). Avatars, people, and virtual worlds: Foundations for research in metaverses. <em>Journal of the Association for Information Systems</em>, 10(2), 1.
- Dionisio, J. D. N., Burns III, W. G., & Gilbert, R. (2013). 3D virtual worlds and the metaverse: Current status and future possibilities. <em>ACM Computing Surveys</em>, 45(3), 1–38.
- Dolata, M., & Schwabe, G. (2023). What is the metaverse and who seeks to define it? Mapping the site of social construction. <em>Journal of Information Technology</em>, 38(3), 239–266.
- Duan, H., Li, J., Fan, S., Lin, Z., Wu, X., & Cai, W. (2021). Metaverse for social good: A university campus prototype. In <em>Proceedings of the 29th ACM International Conference on Multimedia</em> (pp. 153–161).
- Fang, L., & Shen, H. (2021). Changes in technology and civilization—A conceptual study of the metaverse. <em>Metaverse</em>, 2(2), 18.
- Flower, J. (1995). How to build a metaverse. <em>New Scientist</em>, 32.
- Frey, D., Royan, J., Piegay, R., Kermarrec, A.-M., Anceaume, E., & Le Fessant, F. (2008). Solipsis: A decentralized architecture for virtual environments. In <em>1st International Workshop on Massively Multiuser Virtual Environments</em>.
- Gao, H., Chong, A. Y.-L., & Bao, H. (2024). Metaverse: Literature review, synthesis and future research agenda. <em>Journal of Computer Information Systems</em>, 64(4), 533–553.
- George, A. H., Fernando, M., George, A. S., Baskar, T., & Pandey, D. (2021). Metaverse: The next stage of human culture and the internet. <em>International Journal of Advanced Research Trends in Engineering and Technology</em>, 8(12), 1–10.
- Jauhiainen, J. S., Krohn, C., & Junnila, J. (2022). Metaverse and sustainability: Systematic review of scientific publications until 2022 and beyond. <em>Sustainability</em>, 15(1), 346.
- Jaynes, C., Mazur, J., & Lio, C. (2002). Towards visualizing HCI for immersive environments: The meta-situational tracker. In <em>ACM SIGGRAPH 2002 Conference Abstracts and Applications</em> (p. 269).
- Kanematsu, H., Fukumura, Y., Barry, D. M., Sohn, S. Y., & Taguchi, R. (2010). Multilingual discussion in metaverse among students from the USA, Korea and Japan. In <em>International Conference on Knowledge-Based and Intelligent Information and Engineering Systems</em> (pp. 200–209). Springer.
- Kim, D., Ha, T., Hong, J., Kim, S., Choi, S., Ko, H., & Woo, W. (2025). Meta-Objects: Interactive and multisensory virtual objects learned from the real world for use in augmented reality. <em>IEEE Computer Graphics and Applications</em>, 45(3), 134–143.
- Lee, L.-H., Braud, T., Zhou, P., Wang, L., Xu, D., Lin, Z., ... & Hui, P. (2024). All one needs to know about metaverse: A complete survey on technological singularity, virtual ecosystem, and research agenda. <em>Foundations and Trends® in Human–Computer Interaction</em>, 18(2–3), 100–337.
- Leenes, R. (2007). Privacy in the metaverse: Regulating a complex social construct in a virtual world. In <em>IFIP International Summer School on the Future of Identity in the Information Society</em> (pp. 95–112). Springer.
- Lippert, K., Khan, M. N. R., Rabbi, M. M., Dutta, A., & Cloutier, R. (2021). A framework of metaverse for systems engineering. In <em>2021 IEEE International Conference on Signal Processing, Information, Communication & Systems (SPICSCON)</em> (pp. 50–54).
- Lombardi, J., & Lombardi, M. (2009). Opening the metaverse. In <em>Online Worlds: Convergence of the Real and the Virtual</em> (pp. 111–122). Springer.
- Mazur, J. M., & Lio, C. H. (2004). Learner articulation in an immersive visualization environment. In <em>CHI '04 Extended Abstracts on Human Factors in Computing Systems</em> (pp. 1355–1358).
- Nalbant, K. G., & Uyanık, Ş. (2021). Computer vision in the metaverse. <em>Journal of Metaverse</em>, 1(1), 9–12.
- Narin, N. G. (2021). A content analysis of the metaverse articles. <em>Journal of Metaverse</em>, 1(1), 17–24.
- Parisi, T. (2021, October 22). The seven rules of the metaverse. <em>Medium</em>. <a href="https://medium.com/meta-verses/the-seven-rules-of-the-metaverse-7d4e06fa864c">https://medium.com/meta-verses/the-seven-rules-of-the-metaverse-7d4e06fa864c</a>
- Park, S.-M., & Kim, Y.-G. (2022). A metaverse: Taxonomy, components, applications, and open challenges. <em>IEEE Access</em>, 10, 4209–4251.
- Prisco, G. (2009). Future evolution of virtual worlds as communication environments. In <em>Online Worlds: Convergence of the Real and the Virtual</em> (pp. 279–288). Springer.
- Rathore, B. (2017a). Virtual consumerism: An exploration of e-commerce in the metaverse. <em>International Journal of New Media Studies</em>, 9.
- Rathore, B. (2017b). Exploring the intersection of fashion marketing in the metaverse: Leveraging artificial intelligence for consumer engagement and brand innovation. <em>International Journal of New Media Studies</em>, 4(2), 51–60.
- Rathore, B. (2018). Metaverse marketing: Novel challenges, opportunities, and strategic approaches. <em>Eduzone</em>, 7(2), 72–82.
- Ritterbusch, G. D., & Teichmann, M. R. (2023). Defining the metaverse: A systematic literature review. <em>IEEE Access</em>, 11, 12368–12377.
- Schroeder, R., Huxor, A., & Smith, A. (2001). Activeworlds: Geography and social interaction in virtual reality. <em>Futures</em>, 33(7), 569–587.
- Shin, J. E., Kim, H., Yoon, B., Park, J., & Woo, W. (2024). Evaluating metaverse platforms: Status, direction, and challenges. <em>IEEE Consumer Electronics Magazine</em>, 13(3), 46–52.
- Smart, J., Cascio, J., & Paffendorf, J. (2007). <em>Metaverse Roadmap: Pathways to the 3D Web</em>. A Cross-Industry Public Foresight Project.
- Stephenson, N. (1992). <em>Snow Crash</em>. Bantam Books.
- Vernaza, A., Armuelles, V. I., & Ruiz, I. (2012). Towards to an open and interoperable virtual learning environment using Metaverse at University of Panama. In <em>2012 Technologies Applied to Electronics Teaching (TAEE)</em> (pp. 320–325).
- Wang, D., Yan, X., & Zhou, Y. (2021). Research on metaverse: Concept, development and standard system. In <em>2021 2nd International Conference on Electronics, Communications and Information Technology (CECIT)</em> (pp. 983–991). IEEE.
- Wang, H., Ning, H., Lin, Y., Wang, W., Dhelim, S., Farha, F., ... & Daneshmand, M. (2023). A survey on the metaverse: The state-of-the-art, technologies, applications, and challenges. <em>IEEE Internet of Things Journal</em>, 10(16), 14671–14688.
- Wang, Y., Su, Z., Zhang, N., Xing, R., Liu, D., Luan, T. H., & Shen, X. (2022). A survey on metaverse: Fundamentals, security, and privacy. <em>IEEE Communications Surveys & Tutorials</em>, 25(1), 319–352.
- Wang, Y., Wang, L., & Siau, K. L. (2025). Human-centered interaction in virtual worlds: A new era of generative artificial intelligence and metaverse. <em>International Journal of Human–Computer Interaction</em>, 41(2), 1459–1501.
- Weinberger, M. (2022). What is metaverse?—A definition based on qualitative meta-synthesis. <em>Future Internet</em>, 14(11), 310.
- Wright, M., Ekeus, H., Coyne, R., Stewart, J., Travlou, P., & Williams, R. (2008). Augmented duality: Overlapping a metaverse with the real world. In <em>Proceedings of the 2008 International Conference on Advances in Computer Entertainment Technology</em> (pp. 263–266).
- Xu, M., Ng, W. C., Lim, W. Y. B., Kang, J., Xiong, Z., Niyato, D., ... & Miao, C. (2022). A full dive into realizing the edge-enabled metaverse: Visions, enabling technologies, and challenges. <em>IEEE Communications Surveys & Tutorials</em>, 25(1), 656–700.

</div>
