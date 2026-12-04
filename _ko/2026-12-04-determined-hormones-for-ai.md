---
layout: post
lang: ko
title: "'Determined'를 읽다가: 인공지능에도 호르몬을 넣을 수 있을까"
date: 2026-12-04 09:00:00+0900
permalink: /blog/ko/determined-hormones-for-ai/
description: 로버트 새폴스키의 'Determined'를 읽으며 노트에 적어 둔 생각입니다. 책이 말하는 결정론과 불확실성이 묘하게 지금의 인공지능과 닮아 있어서, 모델이 답을 '선택'하는 과정에 호르몬 같은 요인을 넣어 보면 어떨까 하는 상상을 해 보았습니다.
tags: reading-list llm UQ trustworthy-AI korean
thumbnail: assets/img/determined-thumb.jpg
og_image: /assets/img/determined-thumb.jpg
giscus_comments: true
related_posts: false
published: true
---

<p class="text-center"><small><em>English version: <a href="{{ '/blog/2026/determined-hormones-for-ai/' | relative_url }}">Reading 'Determined': Could We Give AI Hormones?</a></em></small></p>

{% include figure.liquid loading="eager" path="assets/img/determined-hero.jpg" class="img-fluid rounded z-depth-1" alt="모눈 노트에 파란 펜으로 'Determined'를 읽으며 든 생각을 손글씨로 적어 둔 모습" %}

요즘 인공지능 이야기를 하다 보면 '이 모델이 왜 이런 답을 냈을까'라는 질문을 자주 만나게 되는데요, 다만 오늘은 논문이 아니라 책 이야기입니다. 로버트 새폴스키(Robert M. Sapolsky)의 [Determined: A Science of Life Without Free Will](https://www.penguinrandomhouse.com/books/592344/determined-by-robert-m-sapolsky/9780593153253)을 읽으면서 노트에 끄적여 둔 생각들을 옮겨 봅니다. 뇌과학 책인데, 읽다 보니 자꾸 인공지능이 떠올라서요.

## 모든 것은 결정되어 있다?

"모든 것은 결정되어 있다. 사람의 자유의지는 없는 것일까?" 이 책은 이 질문을 매우 진지하게, 여러 이론과 논리를 통해서 다룹니다. 저자가 강조하는 건, 인간의 행동은 자유의사로 결정되는 것이 아니라 입력에 대한 반응이 출력으로 나타날 뿐이라는 점인데요. 우리가 외부에서 받는 자극이나 지식은 감각기관을 통해 어딘가에 기록되고, 그것이 하나의 지식으로 구성되며, 이후의 모든 활동은 자극에 대한 반응으로 결정된다는 것이죠.

같은 상황에서 서로 다른 결정을 내리는 사람들의 차이도, 저자에 따르면 본인의 의지(정확히는 자유의지)가 아니라 그 사람이 살아오며 학습한 자극들에 대한 반응일 뿐입니다. 극단적인 예로 범죄를 저지른 사람조차 그것을 자유의지로 결정한 것이 아니라, 그런 자극이 들어왔을 때 그런 반응을 보이도록 그 사람의 삶의 과정이 기록되어 있었을 뿐이라는 거구요.

그렇다면 사람의 공과 과에 대해 그 사람에게 책임을 물어서는 안 되는 걸까요? 뭐, 이런 심오한 질문에 대한 답은 철학 시간으로 넘기도록 하고...

## 묘하게 닮은 인공지능

제가 재미있었던 건, 이 책에서 말하는 결정론과 불확실성이 묘하게 인공지능의 그것과 닮아 있다는 점이었어요. 인간의 '결정의 원리'를 소프트웨어로 옮겨 보려던 오랜 노력들은 뇌와 사유의 절차를 뉴런이라는 소프트웨어적 기법으로 모사하는 데까지 왔구요, 이제는 수십억 개가 넘는 연결들이 상호작용하고, 기록을 공유하고, 자극에 반응하는 초대형 모델들을 만들어 내고 있습니다.

Transformer 같은 지금의 모델들은 붓이나 펜을 든 적도 없이 글과 그림을 내놓는데요, 그 방식이 입력에 대해 '불확실하게 결정론적'으로 반응한다는 느낌입니다. "강아지 그림을 그려 줘"라는 자극(입력)에 강아지 그림이 돌아올 것은 결정되어 있죠. 하지만 그 강아지가 포메라니안일지 요크셔테리어일지, 순한 강아지일지 사람을 무는 강아지일지는 그 모델이 그동안 받은 자극과 그 기록에 따라 달라지고, 밖에서는 알 수 없는 불확실한 부분으로 남습니다. 지난여름 [UAI 2026 이야기]({{ '/blog/ko/uai-2026-uncertainty/' | relative_url }})에서 적었던 불확실성과도 이어지는 지점인 것 같아요.

새폴스키가 사람에 대해 하는 이야기를 모델에 그대로 옮겨도 문장이 크게 어색하지 않다는 게 신기했습니다. 모델의 답은 모델의 '의지'가 아니라 학습한 자극들의 기록에서 나오는 것이니까요.

## 자극이 흘러가는 길, 그리고 호르몬

책에서는 그 자극이 흘러가는 과정에 대해, 특히 인간의 특성 측면에서 다양한 호르몬과 신경전달물질이 언급됩니다. 어떤 것은 대뇌피질에 작용해서 이성적이고 합리적인 판단을 돕고, 또 어떤 것은 감정적인 반응을 더 쉽게 이끌어 낸다고 하죠. 같은 기록을 가진 같은 사람이라도 그 순간의 몸 상태에 따라 다른 답을 내게 되는 셈입니다.

여기서 지금의 인공지능 연구가 겹쳐 보였어요. 최근에는 신경망 모델 안에서 특정 자극에 반응하는 뉴런들을 찾아내 제거하는 연구들도 나오고 있는데요, 지난달 [CCS 2026 글]({{ '/blog/ko/ccs-2026-notes/' | relative_url }})에서 소개한 [TwinBreak](https://www.usenix.org/conference/usenixsecurity25/presentation/krauss)가 그런 예입니다. 이런 연구를 보고 있으면, 전기 자극이나 탐침으로 뇌를 건드려 보던 19세기 후반을 그린 영화를 보는 듯한 느낌이 들기도 합니다. 그만큼 우리가 모델의 속을 아직 잘 모른다는 뜻이기도 하겠죠.

## '선택'의 과정에 넣어 볼 수 있을까요?

학습 모델도 어차피 인간의 뇌와 생각의 방법을 모사해서 구현된 것이라면, 한 걸음 더 나아가 볼 수 있지 않을까요? 지금의 모델 구성을 극단적으로 단순화해서, 지식으로부터 후보를 도출하는 과정과 그 후보 중에서 답을 선택하는 과정으로 나눠 본다면 말이죠.

이 '선택'의 과정에 세로토닌, 도파민, 노르에피네프린, 당질코르티코이드 같은 '결정에 영향을 주는 요인'을 넣을 수 있을까요?

지금도 비슷한 방법이 없는 건 아닙니다. 답을 선택할 때 얼마나 과감하게 선택할지 정하는 temperature 같은 값이 있으니까요. 다만 이건 바깥에서 사람이 한 번 정해 주는 숫자 하나에 가깝고, 상황에 따라 스스로 올라가고 내려가는 호르몬과는 거리가 있어 보입니다. 위험한 동작을 앞두고는 신중해지고, 가벼운 대화에서는 조금 더 자유로워지는, 그런 상태값이 모델 안이나 모델 옆에 있다면 어떨까 하는 상상이에요.

물론 이게 좋은 방향인지는 잘 모르겠습니다. 사람도 호르몬 때문에 후회할 결정을 내리곤 하니까요 :) 그래도 모델이 '무엇을 아는가'와 별개로 '지금 어떤 상태에서 선택하는가'를 따로 떼어 다뤄 볼 수 있다면, 모델의 불확실성을 이해하고 다루는 데에도 하나의 실마리가 될 수 있을 것 같습니다. 로봇이나 에이전트처럼 실행의 무게가 큰 곳에서는 더 그렇구요.

책은 아직 읽는 중입니다. 자유의지에 대한 답은 여전히 철학 시간의 몫으로 남겨 두고, 저는 당분간 이 상상을 조금 더 굴려 보려고 합니다.

## 참고 문헌

1. Robert M. Sapolsky, [Determined: A Science of Life Without Free Will](https://www.penguinrandomhouse.com/books/592344/determined-by-robert-m-sapolsky/9780593153253), Penguin Press, 2023
2. Krauß et al., [TwinBreak: Jailbreaking LLM Security Alignments based on Twin Prompts](https://www.usenix.org/conference/usenixsecurity25/presentation/krauss), USENIX Security 2025
