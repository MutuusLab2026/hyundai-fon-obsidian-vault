---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: blueprint
status: draft
owner: TBD
priority: P1
maturity: concept
updated: 2026-05-01
tags:
  - HyundaiFON
  - Blueprint
  - PoC
---

# Blueprint - QW PoC Strategy

## 1. PoC Intent

QW PoC는 Hyundai F-ON 전체 양산 구조를 한 번에 구현하는 것이 아니라, **IVI Class 0~2 영역에서 policy-only feature activation 메커니즘과 실제 CCS/OTA 환경 매핑 가능성**을 검증하는 것이다.

## 2. PoC Scope

| Scope | Description |
|---|---|
| Target Domain | IVI / Pleos Connect 대상 앱 또는 서비스 |
| Safety Class | Class 0~2 중심 |
| Deployment Mode | Policy-only 중심, Binary OTA와 명시적으로 분리 |
| Runtime | Local cache, offline default, runtime evaluation 검증 |
| Operation | Kill Switch, rollback, telemetry, audit trail 검증 |

## 3. PoC Exclusion

- Class 4~5 주행/제어/형식승인 기능
- ASIL 기능의 일반 feature flag plane 제어
- RXSWIN 변경이 필요한 기능 활성화
- Full One-Binary production rollout
- Trunk-based 전사 전환

## 4. Real Environment Mapping

| PoC Component | Real Environment Mapping | Expected Verification |
|---|---|---|
| IVI App Feature | Pleos Connect / IVI runtime | Application-level feature control |
| Policy Bundle | CCS/backend policy channel | Policy-only deploy 가능성 |
| Local Cache | Vehicle edge runtime | Offline behavior |
| Kill Switch | Incident response mechanism | Fast disable / rollback |
| Telemetry | Monitoring / Data platform | Activation result 확인 |
| Audit Trail | SUP.8/SUP.10/SUMS-compatible evidence | 운영 증적 생성 |

## 5. Acceptance Criteria

| Criteria | Directional Target |
|---|---|
| Policy deployment | 정책 변경 후 차량/IVI 반영 확인 |
| Rollback | Kill Switch / rollback 동작 확인 |
| Offline behavior | cache/default 동작 확인 |
| Audit trail | 누가/언제/왜/무엇을 변경했는지 기록 |
| Field explainability | 차량개발조직에 실제 환경 매핑 설명 가능 |
