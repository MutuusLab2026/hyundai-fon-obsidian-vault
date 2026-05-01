---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: tier-index
layer: T2
element_id: 
element_name: T2 Architecture Eligibility - Index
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
  - T2
updated: 2026-05-01
---

# T2 Architecture Eligibility - Index

## Purpose
정의된 Feature가 실제 차량 아키텍처, 차량 capability, variant, configuration, region, RXSWIN, supplier 조건에서 가능한지 판단한다.

## Element List
| Element ID | Element | Role | Status |
| --- | --- | --- | --- |
| T2-01 | [[T2-01 E-E Architecture Mapping]] | Feature를 HPVC, Zone Controller, ECU, Domain Controller, Cloud에 매핑한다. | Draft |
| T2-02 | [[T2-02 AUTOSAR AP Activation Primitive Mapping]] | ara::exec, ara::sm, Function Group State, Service Discovery 기반 활성화 primitive를 정의한다. | Draft |
| T2-03 | [[T2-03 Service API Manifest Mapping]] | Software Feature와 API, Service, Execution/Service/Machine Manifest를 연결한다. | Draft |
| T2-04 | [[T2-04 Variant Coding Management]] | 차량별 기본 기능 구성 및 EOL/dealer/service coding을 관리한다. | Draft |
| T2-05 | [[T2-05 Vehicle Capability Baseline]] | HW/SW/sensor/ECU capability 기준을 관리한다. | Draft |
| T2-06 | [[T2-06 Configuration Parameter Baseline]] | Calibration, threshold, restricted function config를 관리한다. | Draft |
| T2-07 | [[T2-07 Vehicle Eligibility Engine]] | VIN, model, trim, region, SW version, entitlement, RXSWIN 기반 기능 가능 여부를 판단한다. | Draft |
| T2-08 | [[T2-08 Vehicle Context Model Management]] | VIN 기반 vehicle context model을 관리한다. | Draft |
| T2-09 | [[T2-09 Domain Bounded Context Governance]] | IVI, ADAS, Body, Powertrain, Charging 별 governance 경계를 정의한다. | Draft |
| T2-10 | [[T2-10 Region Market Regulation Eligibility]] | KR/EU/US/CN 등 지역별 기능 허용 여부를 판단한다. | Draft |
| T2-11 | [[T2-11 RXSWIN Type Approval Eligibility]] | Feature 변경이 RXSWIN/type approval에 영향을 주는지 판단한다. | Draft |
| T2-12 | [[T2-12 Supplier Tier-1 Contract Binding]] | Tier-1 기능 소유권, evidence, rollback authority, SLA를 관리한다. | Draft |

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
