# 핵심 용어 노트: DoF · Tendon-driven · Tactile Sensor · VLA · Sim-to-Real

- 작성일: 2026-12-21
- 연결 글: Velog [Physical AI #2] 1편 쓰면서 막혔던 용어 5개
- 범위: 1편(피지컬 AI와 로봇 손)에서 처음 접한 용어 5개를 다시 정리한 노트
- 참고 자료: 논문, 공식 문서, MuJoCo Menagerie Shadow Hand XML. 아래 Shadow Hand 모델 값은 공식 문서와 GitHub XML 파일을 찾아 확인한 값이며(아직 직접 실행 전), 확인 코드는 내 환경에서 아직 돌려 보지 않았다.

## 핵심 요약

1. **DoF는 "몇 개냐"보다 "무엇을 셌느냐"가 먼저다.** Shadow Hand는 관절 24개 중 모터로 직접 제어하는 건 20개(나머지 4개는 결합된 under-actuated 관절)다.
2. **텐던 구동은 모터를 팔뚝 쪽에 두고 케이블로 손가락을 당기는 방식**이다. 시뮬레이터는 이걸 그대로 모델링하지 않는 경우가 많고(OpenAI 2018은 관절 토크로 대체), 이 차이가 Sim-to-Real gap의 한 원인이 된다.
3. **촉각 센서는 접촉면의 분포를, VLA는 행동 출력을, Sim-to-Real은 시뮬레이션과 현실의 차이를 다룬다.** 세 용어 모두 "손이 물체를 가려서 안 보이고, 접촉 물리가 복잡하다"는 손 조작의 병목과 연결된다.

## 용어별 정리표

| 용어 | 한 줄 정의 | 처음 헷갈렸던 점 | 지금의 이해 | 손 조작과의 연결 | 대표 근거 |
|---|---|---|---|---|---|
| **DoF** (Degree of Freedom) | 시스템 자세를 정하는 독립 변수의 수 | DoF = 관절 수 = 모터 수라고 생각함 | 운동학적 DoF와 구동 DoF를 구분해야 함 (Shadow Hand 24 vs 20) | 구동 DoF = 정책 출력(행동) 차원 → 탐색·데이터 비용 증가 | Shadow Robot 제품 페이지, MuJoCo Menagerie XML |
| **Tendon-driven** | 원격 모터가 케이블(텐던)로 관절을 당기는 구동 방식 | 센서/소재 이름인 줄 알았고, MuJoCo의 `<tendon>`이 실제 케이블 모델인 줄 앎 | MuJoCo fixed tendon은 "관절 결합 관계"를 선형식으로 표현한 것 | 손가락을 가볍게 만들지만 마찰·늘어남·결합 때문에 모델링이 어려움 | Shadow Robot, arXiv:1808.00177 §2.1–2.2 |
| **Tactile Sensor** | 접촉 위치·압력 분포·미끄러짐·형상을 재는 센서 | 힘/토크 센서와 같은 것이라 생각함 | F/T 센서는 한 점의 합력, 촉각 센서는 접촉면 분포. GelSight는 엘라스토머 변형을 카메라로 찍음 | 쥐는 순간 손이 물체를 가림(self-occlusion) → 손끝 정보 필요 | Yuan 외, Sensors 2017 |
| **VLA** (Vision-Language-Action) | 이미지+언어 입력 → 로봇 행동을 직접 출력하는 모델 | VLM이 텍스트 계획을 내고 다른 프로그램이 실행하는 구조라고 생각함 | 구분 기준은 출력이 "행동"이라는 점. RT-2는 행동을 텍스트 토큰으로 표현 | 행동 차원이 크고 제어가 빨라야 해서 느린 VLM + 빠른 행동 모듈 이중 구조가 등장 | RT-2 arXiv:2307.15818, GR00T N1 arXiv:2503.14734 |
| **Sim-to-Real** | 시뮬레이션에서 학습한 정책을 실제 로봇으로 옮기는 것과 그 격차를 줄이는 기법 | "모델 파일을 실제 로봇에 복사하는 단계"로 이해함 | 단계가 아니라 문제 이름. 시뮬레이터 정밀화 / 도메인 랜덤화 / 실데이터 보정 | 접촉이 많아 마찰·질량·지연 오차가 누적됨 | Tobin 외 arXiv:1703.06907, arXiv:1808.00177 |

## 용어 간 관계 (내 정리)

```text
높은 구동 DoF ──► 행동 차원↑ ──► 데이터 부족 ──► 시뮬레이션 학습 필요 ──► Sim-to-Real gap
      ▲                                                          ▲
텐던 구동(결합 관절) ──── 시뮬레이터가 다르게 모델링 ─────────────────┘
촉각 센서 ──► 가려진 접촉 상태 관측 ──► VLA·정책의 입력(관측) 보강
VLA ──► 언어 명령 → 행동 출력, 손 제어는 빠른 별도 모듈로 분리하는 추세
```

> 위 관계도는 논문 내용을 바탕으로 한 내 해석이다.

## 테슬라·엔비디아 자료에서의 등장 위치

| 용어 | 테슬라 (Optimus) | 엔비디아 |
|---|---|---|
| DoF | Gen 2 손(2023-12) 11-DoF (**보도 기준**) → 신형 손(2024-11) 손 22-DoF + 손목·전완 3 (**보도 기준**, 테슬라 발표 인용) | 손 하드웨어 제품 없음 (**공개 자료에서 확인되지 않음**) |
| Tendon-driven | 신형 손(2024-11): 액추에이터 전완부 이동, 텐던 구동 (**보도 기준**, 적용 단계는 **확인 필요**) | 해당 없음 |
| Tactile Sensor | Gen 2 "모든 손가락 촉각 센싱" (**보도 기준**), 센서 방식 미공개 | Isaac Lab 시각-촉각 센서 지원 (**공식 문서·논문 기준**) |
| VLA | **공개 자료에서 확인되지 않음** | GR00T N1 / N1.6 오픈 VLA (**공식 확인**) |
| Sim-to-Real | **공개 자료에서 확인되지 않음** | Isaac Lab GPU 병렬 시뮬레이션 (**공식 확인**, 성능 수치는 회사 주장) |

## 확인 코드 (아직 직접 실행 전)

```python
# pip install mujoco
# git clone https://github.com/google-deepmind/mujoco_menagerie
import mujoco as mj

m = mj.MjModel.from_xml_path("mujoco_menagerie/shadow_hand/right_hand.xml")
print("joints:", m.njnt, "actuators:", m.nu, "tendons:", m.ntendon)
for i in range(m.ntendon):
    print(mj.mj_id2name(m, mj.mjtObj.mjOBJ_TENDON, i))
```

공식 문서와 GitHub XML 파일(`right_hand.xml`, 2026-12 기준)을 찾아 확인한 값. 아직 직접 실행 전이므로 아래는 실행했을 때 나와야 할 출력:

```text
joints: 24 actuators: 20 tendons: 4
rh_FFJ0
rh_MFJ0
rh_RFJ0
rh_LFJ0
```

각 fixed tendon은 `right_hand.xml`에서 손가락의 J2와 J1을 `coef="1"`로 묶고, 액추에이터 `rh_A_FFJ0` 등이 관절이 아니라 이 텐던을 구동한다(`actuator_trntype == 3`, 즉 tendon). 관절 24 − 액추에이터 20 = 결합 관절 4라는 계산이 여기서 맞아떨어진다.

> 시뮬레이션 모델 기준 값이며, 실제 하드웨어를 측정한 결과가 아니다. 다음 실습에서 직접 실행해 보고 결과를 이 노트에 업데이트할 예정이다.

## 다음에 해 볼 것 (계획, 결과 아님)

- **실험:** `rh_A_FFJ0` 하나에 명령을 줬을 때 FFJ1, FFJ2 각도가 어떻게 나뉘어 움직이는지 시계열로 기록
- **가설:** fixed tendon 때문에 두 관절 각도의 합이 명령값을 따라간다
- **도구:** Colab, `mujoco`, matplotlib / **예상 시간:** 약 1시간 (내 예상)

## 근거 수준 요약

| 표기 | 의미 | 이 노트의 해당 항목 |
|---|---|---|
| 공식 확인 | 제조사·회사 공식 자료로 확인 | Shadow Hand 사양, GR00T N1, Isaac Lab |
| 논문 기준 | 논문 원문(초록·해당 절)으로 확인 | RT-2, OpenAI 2018, GelSight, Tobin 2017(요지만) |
| 보도 기준 | 언론 보도로만 확인 | 테슬라 Gen 2 손 11-DoF·촉각 센싱, 신형 손(2024-11) 22-DoF·텐던 구동 |
| 확인 필요 | 공식 근거 없음 | 테슬라 신형 손 텐던의 적용 단계, Optimus V3 손 사양, 촉각 센서 방식 |
| 공식 문서·GitHub XML 확인 | 공개된 모델 XML 파일을 찾아 읽어 확인 (아직 직접 실행 전) | MuJoCo Shadow Hand 관절·액추에이터·텐던 수 |

## 참고 출처

- Shadow Robot, *Shadow Dexterous Hand* — https://www.shadowrobot.com/dexterous-hand/
- MuJoCo Menagerie, Shadow Hand — https://github.com/google-deepmind/mujoco_menagerie/tree/main/shadow_hand
- OpenAI 외, *Learning Dexterous In-Hand Manipulation*, arXiv:1808.00177 (2018) — https://arxiv.org/abs/1808.00177
- Brohan 외, *RT-2*, arXiv:2307.15818 (2023-07-28) — https://arxiv.org/abs/2307.15818
- Yuan, Dong, Adelson, *GelSight*, Sensors 17(12):2762 (2017) — https://www.mdpi.com/1424-8220/17/12/2762
- Tobin 외, *Domain Randomization*, arXiv:1703.06907 (2017) — https://arxiv.org/abs/1703.06907
- *GR00T N1*, arXiv:2503.14734 — https://arxiv.org/abs/2503.14734
- *Isaac Lab*, arXiv:2511.04831 — https://arxiv.org/abs/2511.04831
- Not a Tesla App, *Tesla Unveils Optimus Robot Gen 2* (2023-12-13) — https://notateslaapp.com/news/1821/tesla-unveils-optimus-robot
- Electrek, *Tesla unveils upgraded Optimus robot hand, but impressive demo is again teleoperated* (2024-11-29) — https://electrek.co/2024/11/29/tesla-unveils-upgraded-optimus-robot-hand-but-impressive-demo-is-again-teleoperated/
- The Decoder, *Tesla gives Optimus robot a new hand with improved grip and sensors* (2024-11) — https://the-decoder.com/tesla-gives-optimus-robot-a-new-hand-with-improved-grip-and-sensors/
