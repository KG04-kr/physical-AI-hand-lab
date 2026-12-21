# 🦾 Physical AI Hand Lab

> 테슬라 옵티머스부터 엔비디아 Isaac Lab까지 — 로봇 손(Dexterous Manipulation)과 피지컬 AI를 공부하고 직접 구현하는 기록

인공지능을 전공하며 피지컬 AI와 로봇 손(Dexterous Manipulation)을 공부하는 학부생의 연구·구현 노트입니다.
논문과 공식 기술 문서를 읽고 정리한 핵심 원리부터 Isaac Lab·MuJoCo 시뮬레이션 실습, 직접 설계한 제어·정책 비교 실험의 시행착오까지 단계별로 쌓아갑니다.

📓 **연구 노트(블로그)**: [Velog 연구 노트](https://velog.io/@gp-ai-h1217/posts) · [손끝의 Physical AI (Tistory)](https://dexterous-notes.tistory.com)

---

## 🗺️ 4단계 로드맵

| 단계 | 주제 | 주요 내용 | 상태 |
|:---:|:---|:---|:---:|
| **Phase 1** | 세팅 및 첫 분석 노트 | Tesla Optimus Hand (Gen 2 11-DoF / 2024-11 신형 22-DoF) 하드웨어 구조 분석, NVIDIA Isaac Lab 아키텍처 파악, 개발 환경 세팅 | 🚧 진행 중 |
| **Phase 2** | 핵심 원리 정복 | Kinematic / Dynamic 모델링, DoF·텐던 구동, 촉각 센서·힘 제어, Sim-to-Real, VLA·RL 기초 | ⏳ 예정 |
| **Phase 3** | 시뮬레이션 실습 | Isaac Lab / MuJoCo 환경 구축, 로봇 손 제어와 파지(Grasping) 예제 실행, 코드·영상 정리 | ⏳ 예정 |
| **Phase 4** | 나만의 실험 완성 | 제어·정책 비교 실험 설계·구현(예: 파지 성공률 비교) 및 결과 분석 정리 | ⏳ 예정 |

---

## 📂 폴더 구조

```text
physical-AI-hand-lab/
├── 01-papers-and-notes/   # 논문·공식 문서를 읽고 정리한 분석 노트 (Phase 1~2)
├── 02-simulations/        # Isaac Lab·MuJoCo 환경 구축과 로봇 손 제어 실습 (Phase 3)
├── 03-experiments/        # 직접 설계한 제어·정책 비교 실험과 결과 (Phase 4)
├── scripts/               # 환경 세팅·데이터 변환·시각화 등 재사용 스크립트
└── README.md
```

| 폴더 | 무엇을 담나요 |
|:---|:---|
| `01-papers-and-notes/` | 옵티머스 손·Isaac Lab·VLA/RL 관련 논문과 공식 문서를 읽고 정리한 마크다운 노트 |
| `02-simulations/` | 시뮬레이터 설치·환경 설정 기록, 로봇 손 URDF/MJCF, 제어·파지 예제 코드 |
| `03-experiments/` | 실험 가설 → 조건 → 결과(그래프·영상) → 회고 순으로 정리한 실험 로그 |
| `scripts/` | 여러 실습에서 다시 쓰는 유틸리티 스크립트 |

---

## 🔧 다루는 것

- **로봇 손**: Tesla Optimus Hand (Gen 2 11-DoF / 2024-11 신형 22-DoF, 텐던 구동), 엔비디아 로봇 손 연구 동향
  - Gen 2 손(2023-12 공개): 11-DoF. 2024-11 신형 손: 손 22-DoF(+ 손목·전완 3), 액추에이터를 전완부로 옮긴 텐던 구동. 두 세대는 별개다.
  - 수치는 테슬라 발표를 인용한 언론 보도 기준이며 공식 사양서는 공개되지 않았다. ([Electrek, 2024-11-29](https://electrek.co/2024/11/29/tesla-unveils-upgraded-optimus-robot-hand-but-impressive-demo-is-again-teleoperated/))
- **시뮬레이션**: NVIDIA Isaac Lab, MuJoCo
- **학습·제어**: 강화학습(RL), Sim-to-Real, VLA(Vision-Language-Action)
- **논문 리뷰·자료 정리**: arXiv / alphaXiv에서 논문을 찾아 읽고, 핵심 원리와 실험 조건을 마크다운 노트로 정리

---

## 🔗 Links

- 📓 Velog 연구 노트: <https://velog.io/@gp-ai-h1217/posts>
- ✍️ 손끝의 Physical AI (Tistory): <https://dexterous-notes.tistory.com>
- 💻 GitHub 저장소: <https://github.com/KG04-kr/physical-AI-hand-lab>

> 각 단계의 자세한 공부 기록과 해석은 Velog와 Tistory 블로그에, 코드와 실험 결과는 이 저장소에 정리합니다.
