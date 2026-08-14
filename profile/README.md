# AISH

**AI for Sustainable Human wellbeing**

AISH는 AI가 사용자를 대신해 건강 상태를 단정하는 것이 아니라, 사용자가 자신의 신호를 이해하고 더 나은 다음 행동을 선택하도록 돕는 제품을 만듭니다.

## Morrow

Morrow는 Apple Watch의 생체 신호, iPhone의 HealthKit 데이터, 사용자의 짧은 체크인을 연결하는 크로스디바이스 AI 웰니스 어시스턴트입니다. 개인 기준선과 피드백을 활용해 설명 가능한 다음 회복 행동을 제안하고, Watch·iPhone·웹에서 하나의 계정·타임라인·개인화 맥락을 공유합니다.

[웹 데모 열기](https://aish-official.github.io/morrow-frontend/)

## Repositories

| Repository | Responsibility |
| --- | --- |
| [morrow-frontend](https://github.com/AISH-Official/morrow-frontend) | React 웹, SwiftUI iPhone·Apple Watch 앱, HealthKit·WatchConnectivity |
| [morrow-backend](https://github.com/AISH-Official/morrow-backend) | Spring API, 사용자별 AI 개인화, 데이터 동기화, APNs 알림 |
| [morrow-docs](https://github.com/AISH-Official/morrow-docs) | 제품 사양, 아키텍처, API 계약, 안전·개인정보, 데모 문서 |

## How it works

`Apple Watch + iPhone → Morrow API → 개인 기준선·AI 개인화 → Watch + iPhone + Web`

- Watch와 iPhone이 동의받은 건강 요약, 수면 구간·단계, 운동 종류·강도 및 사용자 체크인을 수집합니다.
- 백엔드가 개인 기준선, 체크인, 추천 피드백을 설명 가능한 계정별 메모리로 정리합니다.
- 같은 사용자 세션으로 연결된 Watch, iPhone, 웹이 타임라인과 추천을 공유합니다.
- AI가 상황과 과거 효과를 반영한 짧은 회복 행동을 고르고, 로컬 알림과 APNs가 iPhone·Apple Watch에서 바로 실행할 수 있게 전달합니다.

## Principles

- **Human-confirmed:** 생체 신호만으로 상태를 단정하지 않습니다.
- **Explainable:** 추천에는 근거와 예상 소요 시간을 함께 제공합니다.
- **Private by design:** 필요한 최소 데이터만 사용하고 확인·수정·삭제 제어를 제공합니다.
- **Safety first:** 의료 진단을 제공하지 않으며 위기 표현에는 전문 지원 안내를 우선합니다.
- **Cross-device continuity:** 기기가 달라도 하나의 사용자 맥락과 피드백 루프를 유지합니다.

## Collaboration

구현은 프론트엔드와 백엔드 저장소에서 독립적으로 개발·검증하고, 공통 API 계약과 제품 결정은 문서 저장소에 기록합니다. API·건강 데이터·AI 개인화·알림 변경은 관련 저장소와 안전 문서를 함께 갱신합니다.
