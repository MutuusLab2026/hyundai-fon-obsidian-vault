---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: tier-index
layer: T0
element_id: 
element_name: T0 Engineering One-Binary Backbone - Index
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
  - T0
updated: 2026-05-01
---

# T0 Engineering One-Binary Backbone - Index

## Purpose
One-Binary 기반 SW Package를 생산, 검증, 추적하여 FeatureOps가 정책 기반 기능 제어를 수행할 수 있게 하는 Engineering Backbone이다.

## Element List
| Element ID | Element | Role | Status |
| --- | --- | --- | --- |
| T0-01 | [[T0-01 One-Binary Strategy Management]] | 차종/트림/지역별 개별 바이너리 분리를 줄이고 기능 차이를 정책/Variant로 제어하는 전략을 정의한다. | Draft |
| T0-02 | [[T0-02 Mono Repository Management]] | Apps, Services, Platform, Drivers, Libs, Tools를 논리적으로 통합 관리한다. | Draft |
| T0-03 | [[T0-03 Trunk-Based Development Strategy]] | 짧은 branch와 빠른 trunk 통합으로 One-Binary 개발 속도와 통합 품질을 확보한다. | Draft |
| T0-04 | [[T0-04 Build System Build Orchestrator]] | 전체 SW 구성요소의 의존성과 빌드 순서를 제어한다. | Draft |
| T0-05 | [[T0-05 Dependency Version Validation]] | GOC, QNX, NDAS, 공통 라이브러리, 제어기별 플랫폼 의존성을 검증한다. | Draft |
| T0-06 | [[T0-06 CI-CD-CT Pipeline Management]] | Build → Test → Package → Deploy 흐름을 자동화한다. | Draft |
| T0-07 | [[T0-07 Unit Integration Regression Test Automation]] | One-Binary 및 Feature 조합의 unit, integration, regression 검증을 자동화한다. | Draft |
| T0-08 | [[T0-08 SW Package Generation]] | OTA 대상 One-Binary SW Package를 생성한다. | Draft |
| T0-09 | [[T0-09 Release Branch Tag Management]] | 배포 가능한 SW package를 release branch/tag로 식별하고 baseline을 관리한다. | Draft |
| T0-10 | [[T0-10 Build Artifact Traceability]] | Build/Test/Package/Policy/Feature 간 추적성을 연결한다. | Draft |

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
