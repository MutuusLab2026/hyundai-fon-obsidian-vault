---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: tier-index
layer: T3
element_id: 
element_name: T3 Release Deployment - Index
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
  - T3
updated: 2026-05-01
---

# T3 Release Deployment - Index

## Purpose
T0에서 생성된 SW Package와 별도 Policy Bundle을 Binary OTA 또는 Policy-only 경로로 배포하고, SUMS/R156/RXSWIN Gate를 통과시킨다.

## Element List
| Element ID | Element | Role | Status |
| --- | --- | --- | --- |
| T3-01 | [[T3-01 Delivery Mode Management]] | Feature별 binary_only, policy_only, binary_then_policy, mixed 전달 방식을 결정한다. | Draft |
| T3-02 | [[T3-02 OTA Package Deployment Unit Mapping]] | Feature와 OTA package, deployment unit을 연결한다. | Draft |
| T3-03 | [[T3-03 Binary OTA Management]] | SW package OTA 배포를 관리한다. | Draft |
| T3-04 | [[T3-04 Policy-only Deployment Management]] | Binary 재배포 없이 policy bundle을 배포한다. | Draft |
| T3-05 | [[T3-05 Policy Bundle Signing Distribution]] | 정책 bundle signing, integrity validation, distribution을 수행한다. | Draft |
| T3-06 | [[T3-06 SUMS R156 Release Gate]] | R156 software update 해당 여부와 SUMS 승인을 관리한다. | Draft |
| T3-07 | [[T3-07 RXSWIN Binding Gate]] | Release가 RXSWIN과 어떻게 binding되는지 관리한다. | Draft |
| T3-08 | [[T3-08 Post-update Verification Gate]] | OTA 또는 policy 적용 후 의도대로 적용되었는지 검증한다. | Draft |
| T3-09 | [[T3-09 Anti-rollback Secure Package Control]] | 보안 패키징, anti-rollback, version protection을 관리한다. | Draft |
| T3-10 | [[T3-10 CI-CD-CT Quality Gate]] | 배포 전 build/test/package 품질 gate를 확인한다. | Draft |
| T3-11 | [[T3-11 Policy Delivery Performance Gate]] | 정책 배포 지연/성능 기준을 검증한다. | Draft |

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
