---
title: "나노 바나나 3는 이미지 모델이 아니라 플랫폼이다: 사진 한 장을 3D 세계로 바꾼 playbanana3"
date: 2026-12-11 14:00:00 +0900
categories: [IT, AI]
tags: [Nano Banana 3, Gemini, playbanana3, 3D, AI 이미지 편집]
---

구글이 2026년 12월 8일, 이미지 모델 나노 바나나 3(Nano Banana 3)를 공개했습니다. 그런데 출시 3일 만에 가장 임팩트 있었던 건 구글의 공식 데모가 아니었습니다. **개발자들이 나노 바나나 3로 직접 만든 프로젝트**였습니다.

이 글은 기능 나열이 아닙니다. 나노 바나나 3로 만들어진 실제 프로젝트 3개를 먼저 보여드리고, 왜 이게 가능한지 정리합니다. **아래 이미지는 제가 만든 이미지가 아니라, 각 프로젝트에 있는 실제 이미지·예시입니다.** 출처를 함께 적었습니다.

## 1. playbanana3 — 사진 한 장을 돌아다닐 수 있는 3D 세계로

**프로젝트:** [playbanana3](https://github.com/xikhar/playbanana3) — 개발자 Shikhar(xikhar)
**라이브 데모:** [https://xikhar.github.io/playbanana3/](https://xikhar.github.io/playbanana3/)
**공개일:** 2026년 12월 8일, MIT 라이선스

playbanana3는 사진 한 장과 나노 바나나 3가 만든 맵(depth, normals, segments, layers)을 이용해, 돌아다닐 수 있는 3D 장면을 만듭니다.

![playbanana3 샘플 장면 — attic, 원본 사진 (출처: xikhar/playbanana3, MIT)](/assets/img/2026-12-11-playbanana3-attic-color.jpg)

*위 사진은 playbanana3에 번들로 들어 있는 샘플 장면 중 하나입니다. 이 사진에서 나노 바나나 3가 만든 깊이 맵을 이용해 3D 장면을 다시 만듭니다.*

![playbanana3 샘플 장면 — attic, 깊이 맵 (출처: xikhar/playbanana3, MIT)](/assets/img/2026-12-11-playbanana3-attic-depth.png)

**데모에서 할 수 있는 것:**

- **둘러보기:** 장면을 궤도처럼 돌리고, 확대하고, 날아다니며 볼 수 있습니다. 표면 메시나 포인트 클라우드로 봅니다.
- **조명 바꾸기:** 태양을 움직이고, 어둡게 하고, 최대 8개의 컬러 포인트 라이트를 3D 공간에서 끌어다 놓을 수 있습니다.
- **공 던지기:** 농구공을 던지면 표면에 튀고, 굴러서 멈추고, 부드러운 그림자를 만듭니다. 페인트볼을 던지면 벽에 페인트가 터지고 흘러내립니다. 글로우볼은 방을 비추며 튑니다.
- **GLB로 내보내기:** 만든 3D 표면을 Blender에서 열 수 있는 GLB 파일로 저장할 수 있습니다.

**왜 임팩트가 큰가:** 보는 시점에서는 서버도, 모델 호출도 없습니다. 사진과 맵만 있으면 브라우저가 직접 지오메트리를 다시 만듭니다. 즉, 맵을 만드는 데만 비용이 들고, 그 뒤에 보는 것은 무료입니다.

**어떻게 만드나:** 번들 샘플은 fal의 나노 바나나 3로 만들었습니다. 사진은 `google/nano-banana-3`, 깊이·법선·인스턴스 분할은 `google/nano-banana-3/dense-perception`, 비워진 배경은 `google/nano-banana-3/layer-decomposition`으로 만들었습니다. 색상과 깊이만 있으면 됩니다.

**한계도 솔직합니다:** 한 시점에서만 찍은 사진이라, 카메라가 보지 못한 표면은 없습니다. 넓은 각도로 돌리면 가장자리가 찢어집니다. 완성된 제품이 아니라 실험입니다. 그래도 "사진 한 장으로 3D 방을 만든다"는 데모 자체가 강합니다.

## 2. Banana Parallax Studio — 평면 그림을 4개 레이어 패럴랙스로

**프로젝트:** Banana Parallax Studio — Guillaume Laforge
**라이브 앱:** [nb3-parallax.cloud.run](https://nb3-parallax.cloud.run)
**소스:** [github.com/glaforge/nb3-parallax](https://github.com/glaforge/nb3-parallax)
**글:** [Nano Banana 3 Transparency and Multi-Layer Decomposition](https://glaforge.dev/posts/2026/12/09/nano-banana-3-transparency-and-layers-for-parallax-scenes/)

나노 바나나 3의 투명 배경과 레이어 분해를 시험하기 위해 만든 웹 앱입니다. 장면 설명을 입력하면, 세 마리의 바나나가 주인공인 4개 레이어 패럴랙스 일러스트로 만듭니다. 하와이에서 서핑하는 바나나 장면이 대표 예시입니다.

![Banana Parallax Studio — 하와이 서핑 바나나, 4개 레이어 패럴랙스 애니메이션 (출처: Guillaume Laforge, glaforge.dev)](/assets/img/2026-12-11-parallax-waikiki.gif)

![Banana Parallax Studio — 나노 바나나 3가 돌려준 실제 4개 레이어, 투명 배경 체커보드 위에 표시 (출처: Guillaume Laforge, glaforge.dev)](/assets/img/2026-12-11-parallax-waikiki-4-layers.png)

**파이프라인:** 먼저 Gemini Decision 1이 부적절한 프롬프트를 걸러내고, Gemini 4 Hydrogen이 짧은 아이디어를 4개 깊이 평면(먼 지평선, 중간 배경, 주인공 바나나, 가까운 전경)으로 된 장면 계획으로 확장합니다. 마지막으로 나노 바나나 3가 마스터 일러스트를 그리고, 이를 4개의 투명 PNG 레이어로 나눕니다.

**왜 중요한가:** 예전에는 평면 그림을 만들고, 배경 제거 스크립트를 따로 돌려야 했습니다. 이제는 모델이 직접 투명 PNG 레이어로 나눠줍니다. 그 레이어를 쌓고 움직이면, 정지 이미지가 패럴랙스 영상이 됩니다.

## 3. Live2D Studio — 그림을 살아 움직이는 VTuber 아바타로

**프로젝트:** [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) — Misakago
**라이브 데모:** [https://langcore-live2d-studio.togetherconsider.workers.dev](https://langcore-live2d-studio.togetherconsider.workers.dev)

그림 한 장을 살아 움직이는 2D VTuber 아바타로 바꾸는 프로젝트입니다. 나노 바나나 3가 캐릭터 시트 한 장을 47개의 픽셀 정렬된 RGBA 레이어로 나누고, 눈·입·머리 등을 움직이는 파츠로 만듭니다. 웹캠 얼굴 추적으로 실시간 움직입니다. 출시 31시간 만에 1,500개가 넘는 스타를 받았습니다.

![LangCore Live2D Studio — 커버 이미지 (출처: Misakago/langcore-live2d-studio)](/assets/img/2026-12-11-live2d-og-cover.jpg)

**왜 중요한가:** 나노 바나나 3가 그림을 "그림"이 아니라 "움직일 수 있는 부품"으로 나눠주기 때문입니다. 레이어 분해와 투명 배경이 없었다면, 그림을 일일이 잘라서 리깅해야 했습니다.

## 왜 이런 프로젝트가 지금 나온 건가

이 3개 프로젝트는 모두 같은 지점을 파고듭니다. 나노 바나나 3가 이미지뿐 아니라 **구조화된 장면 데이터**를 돌려주기 때문입니다.

- **깊이(Depth):** 사진 속 각 픽셀이 얼마나 먼지, 미터 단위로 알려줍니다. playbanana3는 이걸로 3D 지오메트리를 만듭니다.
- **법선(Normals):** 표면이 어느 방향을 향하는지 알려줍니다. 조명과 그림자를 계산합니다.
- **분할(Segmentation):** 물체 하나하나를 구분합니다. 원하는 물체만 골라서 편집할 수 있습니다.
- **레이어 분해(Layer Decomposition):** 평면 이미지를 배경·물체·텍스트 레이어로 나눕니다. 가려진 배경까지 채워줍니다.
- **투명 배경:** 스티커·아이콘·로고용 투명 PNG를 바로 만듭니다.

즉, 나노 바나나 3는 "예쁜 그림을 뽑는 모델"에서 **"앱을 만들 수 있는 재료(맵·레이어·투명 PNG)를 주는 플랫폼"**으로 바뀌고 있습니다.

## 나노 바나나 3, 무엇이 새로 나왔나

구글 공식 발표가 "What's new"로 꼽은 것은 이렇습니다.

- **물체 하나만 골라서 편집:** 탭·스케치·프롬프트로 물체의 경계를 골라, 그 부분만 바꾸고 나머지는 그대로 두기
- **이미지를 레이어로 나누기:** 배경·물체·텍스트로 분리하고, 가려졌던 배경까지 채워주기
- **HEX 색상·폰트 지정:** 색을 HEX 코드로, 글자를 폰트 이름으로 정확히 지정하기
- **투명 배경 네이티브 지원:** 스티커·아이콘·로고용 투명 PNG 바로 만들기
- **편집 가능한 SVG:** API·Flow에서 글자를 직접 고칠 수 있는 벡터 파일로 내보내기

여기에 네이티브 1K·2K 생성, 최대 8K 업스케일, 최대 14장 참조 이미지, 여러 번 고쳐도 유지되는 멀티턴 일관성이 더해졌습니다.

## 무료로 써보기 — Gemini 앱에서, 만 18세 이상

- **Gemini 앱:** 만 18세 이상이면 무료로 사용 가능. 프롬프트 하나로 최대 4장까지 동시에 생성합니다. AI Pro·Ultra는 최대 10장까지 만들 수 있습니다.
- **이용처:** Gemini 앱, Google Search, Gemini Notebook, Google Flow 등에서 순차 적용 중입니다.
- **API는 유료 전용:** 무료 티어가 없습니다.

### API 요금

| 해상도 | 표준 요금 (장당) |
|---|---|
| 1K (1024×1024) | 약 $0.0336 |
| 2K (2048×2048) | 약 $0.0504 |
| 4K (4096×4096) | 약 $0.113 |
| 8K (8192×8192) | 약 $0.3402 |

## 결론 — 모델이 아니라, 만들 수 있는 것

playbanana3를 보고 나면 나노 바나나 3의 의미가 달라집니다. "이미지를 더 잘 만드는 모델"이 아니라, **"사진 한 장으로 3D 세계를 만들고, 평면 그림을 패럴랙스로 만들고, 그림을 아바타로 만드는 재료"**입니다.

직접 해보고 싶다면, playbanana3 라이브 데모부터 열어보세요. 설치도, 계정도 필요 없습니다. 사진 한 장이 3D 방이 되는 것을 보는 것이, 기능 목록을 읽는 것보다 빠릅니다.

출처: [Google, Nano Banana 3 소개](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/), [playbanana3 GitHub](https://github.com/xikhar/playbanana3), [Banana Parallax Studio 글](https://glaforge.dev/posts/2026/12/09/nano-banana-3-transparency-and-layers-for-parallax-scenes/), [LangCore Live2D Studio GitHub](https://github.com/Misakago/langcore-live2d-studio)
