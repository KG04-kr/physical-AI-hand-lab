# 피지컬 AI란 무엇이고, 왜 하필 '로봇 손'이 제일 어려울까?

2026-12-18 작성. 논문, 공식 발표, 기사를 읽으면서 정리한 첫 공부 노트다. 아직 직접 실험한 결과는 없고, 실험을 하게 되면 다음 글부터 따로 표시하려고 한다.

요즘 "피지컬 AI"라는 말을 정말 자주 본다. 나는 로봇 손(Dexterous Manipulation) 쪽에 관심이 있어서 이 블로그를 시작했는데, 첫 글은 큰 그림부터 잡고 가는 게 맞는 것 같아서 "피지컬 AI가 정확히 뭔지"와 "왜 하필 손이 제일 어렵다고 하는지"를 정리해 봤다.

---

## TL;DR (세 줄 요약)

1. 피지컬 AI는 센서로 실제 세계를 보고 **행동(action)**까지 내놓는 AI다. LLM이 "다음 토큰"을 뽑는다면, 피지컬 AI는 "다음 관절 명령"을 뽑는다고 보면 된다.
2. 로봇 손은 **높은 자유도(DoF), 접촉이 많은 동역학, 부족한 촉각·힘 정보**가 한꺼번에 겹쳐서 걷기보다 어렵고, 그래서 피지컬 AI의 마지막 병목으로 많이 꼽힌다.
3. 나는 로봇 하드웨어가 없어서, 이 시리즈에서는 시뮬레이션(**MuJoCo → Isaac Lab**)과 제어·학습 위주로 손 조작을 직접 해 볼 생각이다.

---

## 1. 화면 밖으로 나온 AI: LLM/VLM → Physical AI

### 1-1. 입력과 출력으로 비교해 보면
처음엔 LLM, VLM, VLA가 다 비슷해 보였는데, 입력과 출력을 나란히 놓고 보니 차이가 확실히 보였다.

| 구분 | 입력 | 출력 | 예시 |
| :--- | :--- | :--- | :--- |
| LLM | 텍스트 | 텍스트 토큰 | 챗봇 |
| VLM (Vision-Language Model) | 이미지 + 텍스트 | 텍스트 토큰 | 사진 설명, 시각 QA |
| VLA (Vision-Language-Action) | 이미지 + 텍스트 + 로봇 상태(관절각 등) | 연속적인 행동 벡터 (관절 목표값, 손가락 위치 등) | Figure Helix, NVIDIA GR00T N1 |

엔비디아는 피지컬 AI를 이렇게 정의한다.
> "Physical AI enables autonomous machines to perceive, understand, and perform complex actions in the real (physical) world." (NVIDIA Glossary, What is Physical AI?)

비슷한 말로 **Embodied AI(체화된 AI)**도 있다. 학계에서 더 오래 쓰던 말이고, "몸(embodiment)을 가진 에이전트가 환경과 부딪히면서 배우고 행동한다"는 쪽에 무게가 있다. 내가 찾아본 바로는 피지컬 AI는 산업계(특히 엔비디아)가 이 흐름을 넓게 부르는 이름에 더 가까운 것 같다. 두 용어의 경계가 딱 정해져 있는 건 아니라서, 이건 내 해석으로 봐 주면 좋겠다.

### 1-2. 어떻게 돌아가나: 지각 → 판단 → 행동 루프
피지컬 AI 시스템은 대충 이런 루프를 계속 돈다.

```text
센서(카메라, 관절 엔코더, 촉각/힘 센서)
   → 상태 추정 (지금 물체와 손은 어디에 있나)
   → 정책(policy) π(a | o, 명령)  ← 학습된 신경망
   → 행동 a (관절 목표 위치/토크)
   → 저수준 제어기 (PD 제어 등) → 모터
   → 환경 변화 → 다시 센서
```

정리하면서 LLM이랑 제일 다르다고 느낀 건 세 가지였다.
- **실시간성**: 챗봇 답이 1초 늦는 건 괜찮은데, 손가락은 물체가 미끄러지는 수십 ms 안에 반응해야 한다.
- **되돌릴 수 없음**: 문장은 지우고 다시 쓰면 되는데, 떨어뜨린 컵은 되돌릴 수 없다.
- **데이터 비용**: 텍스트는 인터넷에 이미 쌓여 있지만, 로봇 행동 데이터는 사람이 원격조종(teleoperation)하거나 시뮬레이션으로 직접 만들어야 한다.

### 1-3. 최근 모델들의 공통점: "느린 두뇌 + 빠른 손"
최근 공개된 휴머노이드 VLA들을 보면 두 속도로 도는 **이중 구조**를 공통으로 쓰고 있었다.

- **Figure Helix (2025-02-20 공개)**: S2는 7B 파라미터 VLM으로 7~9Hz, S1은 80M 파라미터 트랜스포머로 200Hz에서 돌면서 35-DoF 상반신 행동 공간을 제어한다고 한다. 학습 데이터는 약 500시간 분량의 원격조종 데이터라고 밝혔다. (Figure, Helix)
- **NVIDIA Isaac GR00T N1 (2025-03-18 공개)**: VLM 기반의 "System 2(느린 사고)"와 행동을 만드는 "System 1(빠른 사고)"로 구성된 오픈 휴머노이드 파운데이션 모델이다. (NVIDIA Newsroom, arXiv:2503.14734)

S2/System 2가 "뭘 할지"를 정하고, S1/System 1이 "손가락을 어떻게 움직일지"를 맡는 구조다. 이 구조만 봐도 **손 제어는 언어 추론보다 훨씬 빠른 루프가 필요하다**는 게 느껴진다.

---

## 2. 모라벡의 역설과 마지막 병목, Dexterous Hand

### 2-1. 모라벡의 역설 (Moravec's Paradox)
"컴퓨터에게는 체스나 정리 증명처럼 사람에게 어려운 일이 오히려 쉽고, 걷기·물건 집기처럼 한 살 아이도 하는 감각-운동 기술이 오히려 어렵다."

로봇공학자 한스 모라벡(Hans Moravec)이 *Mind Children*(1988)에서 제시한 관찰로 알려져 있다. LLM이 긴 보고서랑 코드를 척척 써내는 지금도 "처음 보는 컵을 안 깨뜨리고 집어서 식기세척기에 넣기"는 여전히 연구 주제다. 이걸 보면 이 역설이 아직도 꽤 유효한 것 같다.

### 2-2. 손이 특히 어려운 이유 세 가지

1. **자유도(DoF)가 높다 → 탐색 공간이 폭발한다**
   - 사람 손은 흔히 약 20~27 자유도라고 한다. 연구용으로 많이 쓰는 Shadow Hand의 MuJoCo 모델(MuJoCo Menagerie) 스펙을 찾아보니 관절 24개(손목 2개 포함), 액추에이터 20개로 되어 있다고 한다. 관절보다 모터가 적은 건 일부 손가락 끝 관절이 커플링(연동)되어 있어서라는데, 이건 나중에 직접 모델을 띄워서 확인해 보려 한다.
   - 산업용 2-핑거 그리퍼는 사실상 1 DoF(열기/닫기)다. 20 DoF짜리 손은 행동 공간이 그만큼 고차원이라 강화학습 탐색도, 모방학습용 데이터 수집도 다 어려워진다.

2. **접촉(contact)이 많고 불연속이다 → 제어도 시뮬레이션도 어렵다**
   - 손으로 뭔가를 조작하면 손가락 여러 개가 물체에 붙었다 떨어졌다를 계속 반복한다. 접촉이 생기는 순간 동역학이 바뀌는 불연속(hybrid) 시스템이다.
   - 마찰, 미끄러짐, 물체 변형은 시뮬레이터마다 근사하는 방식이 다르다. 그래서 시뮬레이션에서는 잘 되던 정책이 실제 로봇에서 실패하는 **Sim-to-Real gap**이 제일 크게 드러나는 영역이 손 조작이다.

3. **촉각·힘 정보가 부족하다 → "안 보이는 곳"을 다뤄야 한다**
   - 물체를 쥐는 순간 손이 물체를 가려 버린다(self-occlusion). 카메라만으로는 어디가 닿았는지, 힘이 얼마나 걸렸는지 알기 어렵다.
   - 그래서 **힘 제어(force/impedance control)**가 필요하다. 위치만 정확히 따라가는 제어로는 달걀 같은 약한 물체는 깨뜨리고, 단단한 물체는 놓치기 쉽다.

---

## 3. 테슬라와 엔비디아는 어떻게 접근하고 있나 (공개 자료 기준)

| 항목 | 테슬라 (Optimus) | 엔비디아 | (참고) Figure AI |
| :--- | :--- | :--- | :--- |
| 역할 | 휴머노이드 완제품 개발 | 플랫폼(칩·시뮬레이터·파운데이션 모델) 제공 | 휴머노이드 완제품 + 자체 VLA |
| 손 하드웨어 | Gen 2 (2023-12 공개 영상): 11-DoF 손, 모든 손가락 촉각 센싱 (보도 기준) / 이후 차세대 22-DoF·텐던 구동 손 공개 | 직접 만든 손 제품 없음 | Figure 03 (2025-10-09): 손끝 센서 약 3g 힘 감지, 손바닥 카메라 내장 (회사 주장) |
| 학습 방법 | 상세 기술 문서는 비공개 | GR00T N1 → N1.6 (오픈 VLA), Isaac Lab (GPU 병렬 시뮬레이션, 시각-촉각 센서 지원) | Helix VLA (S1 200Hz, 35-DoF 제어) (회사 주장) |

엔비디아는 2026-01-05 CES에서 **GR00T N1.6**과 **Isaac Lab-Arena**(시뮬레이션 기반 정책 평가·벤치마크 프레임워크)를 발표했다.

내 생각(해석): 테슬라는 "손 하드웨어를 직접 설계해서 수직 통합"하는 쪽이고, 엔비디아는 "누가 만든 손이든 학습시킬 수 있는 시뮬레이터랑 파운데이션 모델을 공급"하는 쪽에 가까워 보인다. 다만 테슬라는 학습 파이프라인 공개 정보가 적어서 같은 기준으로 비교하기는 어렵다.

---

## 4. 학부생 실습 포인트: 앞으로 여기서 해 볼 것

하드웨어가 없는 학부생 입장에서 손 조작을 직접 만져 볼 수 있는 제일 현실적인 방법은 **시뮬레이션**이라고 생각한다. 그래서 대충 이런 순서로 가 보려고 한다.

| 단계 | 도구 | 하드웨어 요구 | 목표·확인할 결과 |
| :--- | :--- | :--- | :--- |
| 1 | MuJoCo + Shadow Hand | CPU, Colab 가능 | 손 모델 구조(관절·액추에이터·접촉) 이해, PD 제어로 쥐기 동작 |
| 2 | Isaac Lab | NVIDIA GPU(RTX급) 필요 | GPU 병렬 환경에서 강화학습으로 in-hand 물체 회전 학습 |
| 3 | GR00T N1.6 / LeRobot | GPU 필요 | 공개 VLA가 행동을 어떻게 출력하는지 관찰 |

직접 해 보면서 답을 찾고 싶은 질문들:
- 같은 쥐기 동작에서 **위치 제어**랑 **임피던스(힘) 제어**는 결과가 어떻게 다를까?
- 촉각 관측을 빼면 강화학습 정책 성공률이 얼마나 떨어질까?
- 시뮬레이터 마찰 계수를 바꿔 가며 학습하면(domain randomization) 정책이 얼마나 튼튼해질까?

---

## 참고 출처
- NVIDIA, What is Physical AI? — https://www.nvidia.com/en-us/glossary/physical-ai/
- Figure, Helix: A Vision-Language-Action Model for Generalist Humanoid Control (2025-02-20) — https://www.figure.ai/news/helix
- Figure, Introducing Figure 03 (2025-10-09) — https://www.figure.ai/news/introducing-figure-03
- NVIDIA Newsroom, NVIDIA Isaac GR00T N1 open humanoid robot foundation model (2025-03-18) — https://nvidianews.nvidia.com/news/nvidia-isaac-gr00t-n1-open-humanoid-robot-foundation-model-simulation-frameworks
- GR00T N1: An Open Foundation Model for Generalist Humanoid Robots, arXiv:2503.14734 — https://arxiv.org/abs/2503.14734
- NVIDIA Newsroom, NVIDIA Releases New Physical AI Models (2026-01-05) — https://nvidianews.nvidia.com/news/nvidia-releases-new-physical-ai-models-as-global-partners-unveil-next-generation-robots
- Isaac Lab: A GPU-Accelerated Simulation Framework for Multi-Modal Robot Learning, arXiv:2511.04831 (2025-11-06) — https://arxiv.org/abs/2511.04831
- Isaac Lab 문서 — https://docs.nvidia.com/isaaclab
- Google DeepMind, MuJoCo Menagerie — Shadow Hand — https://github.com/google-deepmind/mujoco_menagerie/tree/main/shadow_hand

다음 글에서는 낯선 용어들부터 내 말로 하나씩 정리해 보고, 그다음엔 MuJoCo로 Shadow Hand 모델을 직접 띄워서 관절이랑 모터가 어떻게 연결돼 있는지 확인해 볼 생각이다.
