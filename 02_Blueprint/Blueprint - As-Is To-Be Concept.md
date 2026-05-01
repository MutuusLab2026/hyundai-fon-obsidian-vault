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
  - AsIsToBe
---

# Blueprint - As-Is To-Be Concept

## 1. As-Is

~~~text
EOL / 개별 설정 중심
 → 차종·향지·트림별 기능 차이 관리
 → 기능 변경 시 코드 수정 / 재빌드 / 재배포 발생
 → CCS/OTA 제어는 일부 서비스 중심
 → Application level 동적 제어 한계
 → 변경 이력과 운영 증적 분산
~~~

## 2. To-Be

~~~text
One-Binary + Mono Repository + CI/CD/CT
 → SW Package는 공통화하고 기능 차이는 Variant / Configuration / Policy로 제어
 → Binary OTA와 Policy-only Deploy 분리
 → Feature Flag / Entitlement / Vehicle Context 기반 Runtime Activation
 → Kill Switch / Rollback / Local Cache / Offline Safe Default 제공
 → Telemetry / Audit / Evidence 기반 운영
~~~

## 3. Key Transition Themes

| Transition | From | To | Related Architecture |
|---|---|---|---|
| SW 생산 | variant별 binary | One-Binary + policy/variant control | [[T0 Engineering One-Binary Backbone - Index]] |
| Feature 정의 | 조직별 상이한 기능 단위 | Feature Topology Registry | [[T1 Catalog Topology - Index]] |
| Release | binary deploy와 기능 출시 혼재 | Binary OTA / Policy-only 분리 | [[T3 Release Deployment - Index]] |
| Runtime | 코드 내부 분기 중심 | Runtime Evaluation Engine | [[T4-08 Runtime Evaluation Engine]] |
| 운영 | 분산 로그 | Audit / Evidence Archive | [[T5-09 Traceability Evidence Archive]] |

## 4. Decision Implication

이 To-Be 구조를 채택하면 Hyundai F-ON은 단순 Feature Flag 도구가 아니라, SW 생산 체계와 차량 Runtime 운영 체계를 연결하는 FeatureOps Platform이 된다.
