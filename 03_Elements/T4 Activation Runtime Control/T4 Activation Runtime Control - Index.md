---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: tier-index
layer: T4
element_id: 
element_name: T4 Activation Runtime Control - Index
status: draft
owner: TBD
priority: P1
maturity: concept
related_requirements:[]
related_gates:[]
tags:
  - HyundaiFON
  - FeatureOps
  - TierIndex
  - T4
updated: 2026-05-01
---

# T4 Activation Runtime Control - Index

## Purpose
차량/사용자/구독/안전상태/진단상태/지역/정책 조건을 기반으로 Feature 활성화 여부를 runtime에서 평가하고 적용한다.

## Element List
| Element ID | Element | Role | Status |
| --- | --- | --- | --- |
| T4-01 | [[T4-01 Feature Policy Management]] | Feature policy 생성, 승인, versioning, 배포 준비를 관리한다. | Draft |
| T4-02 | [[T4-02 Feature Flag Management]] | Feature의 runtime activation, rollout, kill switch 실행 메커니즘을 관리한다. | Draft |
| T4-03 | [[T4-03 Flag Type Lifecycle Policy]] | Release, experiment, operational, permission, kill_switch flag 유형과 lifecycle을 관리한다. | Draft |
| T4-04 | [[T4-04 Features-on-Demand Management]] | FoD 상품화 기능의 구매, 활성화, 만료를 관리한다. | Draft |
| T4-05 | [[T4-05 Entitlement Subscription Management]] | 고객/차량별 권한, 구독, trial, 만료 상태를 관리한다. | Draft |
| T4-06 | [[T4-06 Targeting Segmentation]] | VIN, region, model, trim, cohort 기반 대상 선정을 수행한다. | Draft |
| T4-07 | [[T4-07 Policy Evaluation Order Specification]] | Global override → gate → entitlement → targeting → rollout 등 평가 우선순위를 정의한다. | Draft |
| T4-08 | [[T4-08 Runtime Evaluation Engine]] | 차량 runtime에서 최종 activation decision을 계산한다. | Draft |
| T4-09 | [[T4-09 Edge SDK Vehicle Agent]] | 차량 내 policy 수신, cache, evaluation, telemetry agent 역할을 수행한다. | Draft |
| T4-10 | [[T4-10 Local Policy Cache]] | Offline 상태에서도 검증된 정책을 사용할 수 있게 한다. | Draft |
| T4-11 | [[T4-11 Offline Safe Default Management]] | 통신 불가 또는 policy 불가 시 안전한 default 동작을 적용한다. | Draft |
| T4-12 | [[T4-12 Diagnostics Restriction Availability Gate]] | DTC, restricted function, availability 기반 기능 제한을 수행한다. | Draft |
| T4-13 | [[T4-13 Vehicle State Context Provider]] | 차량 상태를 runtime evaluation에 제공한다. | Draft |
| T4-14 | [[T4-14 Kill Switch Management]] | 문제 발생 시 기능을 긴급 비활성화한다. | Draft |
| T4-15 | [[T4-15 Inverted Long-lived Kill Switch Pattern]] | 기본 inactive, 활성 시 기능 차단하는 kill switch pattern을 정의한다. | Draft |
| T4-16 | [[T4-16 Policy Rollback Management]] | 이전 policy version으로 복구한다. | Draft |
| T4-17 | [[T4-17 Incident Response Workflow]] | 장애 발생 시 탐지, triage, 대응, 복구, 사후 분석 흐름을 관리한다. | Draft |
| T4-18 | [[T4-18 Dealer Service Feature State Interface]] | 서비스센터/딜러에서 feature 상태 조회 및 제한적 조치를 가능하게 한다. | Draft |

## Key Responsibilities
- Layer 소속 element의 목적과 책임 범위 정의
- Element 간 interface와 dependency 관리
- Requirement, governance gate, evidence와의 traceability 유지
- 변경 시 관련 ADR 및 CHANGELOG 업데이트

## Related Architecture
- [[Architecture - Full Structure]]
- [[Architecture - End-to-End Flow]]
- [[Architecture - Relationship Model]]
- [[Traceability - Element Relationship Map]]

## Change History
| Date | Version | Change |
| --- | --- | --- |
| 2026-05-01 | v3.6 | Initial tier index created |
