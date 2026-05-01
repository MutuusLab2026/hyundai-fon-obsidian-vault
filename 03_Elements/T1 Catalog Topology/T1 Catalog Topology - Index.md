---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: tier-index
layer: T1
element_id: 
element_name: T1 Catalog Topology - Index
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
  - T1
updated: 2026-05-01
---

# T1 Catalog Topology - Index

## Purpose
Feature를 상품, 고객, 차량, 시스템, SW, 정책, 배포, runtime, evidence 단위로 정의하고 공통 ID 체계로 연결한다.

## Element List
| Element ID | Element | Role | Status |
| --- | --- | --- | --- |
| T1-01 | [[T1-01 Feature Topology Registry]] | Business, Customer, Vehicle, System, Software, Policy, Deployment, Runtime, Evidence 단위를 연결한다. | Draft |
| T1-02 | [[T1-02 Customer Vehicle Feature Catalog]] | 고객이 인식하는 기능과 차량 서비스 기능을 정의한다. | Draft |
| T1-03 | [[T1-03 Digital Product FoD Catalog]] | FoD, 구독, 옵션, trial, digital product를 관리한다. | Draft |
| T1-04 | [[T1-04 Feature Classification Model]] | 기능 유형을 UX, Connected, FoD, Vehicle UI, Driving Control, Homologation 등으로 분류한다. | Draft |
| T1-05 | [[T1-05 Safety Class Model]] | Class 0~5 기반 control mode와 approval path를 결정한다. | Draft |
| T1-06 | [[T1-06 Feature Lifecycle State Management]] | Feature lifecycle state를 proposed부터 archived까지 관리한다. | Draft |
| T1-07 | [[T1-07 Feature Ownership RACI]] | Business, engineering, safety, cyber, privacy, supplier owner를 지정한다. | Draft |
| T1-08 | [[T1-08 Feature Debt Sunset Planning]] | Stale flag, 오래된 feature, sunset 대상 기능을 관리한다. | Draft |
| T1-09 | [[T1-09 Federated Registry Policy Distribution Model]] | 중앙 registry와 regional/cloud/vehicle/dealer replica 구조를 정의한다. | Draft |
| T1-10 | [[T1-10 Source of Truth Field Authority Management]] | PLM, ALM, Manifest, OTA, Store 등 필드별 authoritative source를 정의한다. | Draft |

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
