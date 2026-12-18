# AR-Doppel-NPC

내 방(AR) 안에 놓은 LLM NPC를 사람이 어떻게 느끼는지 측정하는 시제품.

> 상태: **계획 단계**. 아직 구현·측정 결과 없음. 확인한 것만 아래 "결과"에 적는다.

## 질문

AR 공간에서 LLM이 실시간으로 행동을 결정하는 NPC는 (1) 기술적으로 쓸 만한가, (2) 사람에게 어떻게 느껴지는가?

이전 연구와의 연결
- [Unity-AI-NPC-System](https://github.com/Lezo-Jong/Unity-AI-NPC-System): 플레이 로그 모방 학습 NPC
- [LLM-unity-DualArena](https://github.com/Lezo-Jong/LLM-unity-DualArena): 소형 로컬 LLM의 실시간 전투 의사결정

## 범위

| 하는 것 | 안 하는 것 (이번 시제품) |
|---|---|
| AR 바닥 인식 + NPC 1명 배치 | 아이폰 실기기 테스트 |
| LLM 의사결정 연결 (추론 결과 → 행동) | 햅틱(타격감) 하드웨어 |
| 지연·형식 오류 측정 | 대규모 사용자 실험 |
| 설문 문항 설계 | 분신(플레이어 모방) 학습 |

## 환경

- Unity 6.3 LTS (6000.3), AR Foundation 6.3
- 테스트: Unity 에디터 XR Simulation, 안드로이드 에뮬레이터 `[?]`

## 측정 지표

- 결정 지연 (ms)
- 형식 오류율 (%)
- 추론 결과가 실제 행동에 쓰인 비율 (연결 검증)
- 설문: 몰입감, 사람처럼 느끼는 정도 (실험은 입학 후 연구윤리 심의 후)

## 결과

아직 없음.

## 한계

- 실기기(아이폰·안드로이드) 검증 없음
- 사용자 평가 없음
- 1인 개발

## 로드맵

[docs/MILESTONES.md](docs/MILESTONES.md)
