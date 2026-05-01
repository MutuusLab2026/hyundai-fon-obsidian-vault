---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: traceability
layer: Relationship
element_id: 
element_name: Element Relationship Map
status: draft
owner: TBD
priority: P1
maturity: concept
related_requirements:[]
related_gates:[]
tags:
  - HyundaiFON
  - Traceability
updated: 2026-05-01
---

# Traceability - Element Relationship Map

| Source Element | Relationship | Target Element | Meaning |
| --- | --- | --- | --- |
| [[T1-01 Feature Topology Registry]] | defines | [[T4-02 Feature Flag Management]] | Feature ID와 Flag Key 연결 |
| [[T0-08 SW Package Generation]] | produces | [[T3-02 OTA Package Deployment Unit Mapping]] | SW Package를 OTA 배포 단위와 연결 |
| [[T2-07 Vehicle Eligibility Engine]] | constrains | [[T4-08 Runtime Evaluation Engine]] | 차량 적합성 조건으로 runtime decision 제한 |
| [[T4-14 Kill Switch Management]] | emits | [[T5-08 Audit Log Append-only Event Store]] | Kill switch 변경 이력 저장 |
| [[G-03 SUMS R156 ISO24089 Gate]] | governs | [[T3-03 Binary OTA Management]] | R156 관련 binary OTA 승인 |
| [[G-11 RBAC Policy Integrity Tamper Protection Gate]] | governs | [[T3-05 Policy Bundle Signing Distribution]] | 정책 무결성/서명 관리 |

## Relationship Types

| Relationship | Meaning |
|---|---|
| defines | 기준 또는 식별자를 정의한다 |
| consumes | 입력으로 사용한다 |
| produces | 산출한다 |
| validates | 검증한다 |
| governs | 제약 또는 승인한다 |
| triggers | 후속 동작을 트리거한다 |
| records | 이력을 기록한다 |
| archives | 증적을 보관한다 |
| constrains | 실행 가능 조건을 제한한다 |
