---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: tier-index
layer: T5
element_id: 
element_name: T5 Observability Governance - Index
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
  - T5
updated: 2026-05-01
---

# T5 Observability Governance - Index

## Purpose
Feature 배포, 활성화, 실패, rollback, audit, evidence, compliance 이력을 관찰하고 추적한다.

## Element List
| Element ID | Element | Role | Status |
| --- | --- | --- | --- |
| T5-01 | [[T5-01 Monitoring Telemetry Management]] | Feature usage, vehicle state, policy result, diagnostics event를 수집한다. | Draft |
| T5-02 | [[T5-02 Feature Exposure Event Tracking]] | 어떤 차량/사용자에게 feature가 노출되었는지 추적한다. | Draft |
| T5-03 | [[T5-03 Activation Success Failure Tracking]] | Activation decision과 실제 적용 성공/실패를 비교 추적한다. | Draft |
| T5-04 | [[T5-04 Diagnostics Correlation]] | DTC/restriction과 feature 상태의 상관관계를 분석한다. | Draft |
| T5-05 | [[T5-05 Synthetic Verification]] | Kill switch/rollback/policy 적용 후 의도된 효과를 검증한다. | Draft |
| T5-06 | [[T5-06 Reachable Activation State Verification]] | 실제 도달 가능한 flag 조합만 검증하고 invalid combination을 차단한다. | Draft |
| T5-07 | [[T5-07 Post-deployment Review]] | 배포 후 issue, performance, customer impact를 리뷰한다. | Draft |
| T5-08 | [[T5-08 Audit Log Append-only Event Store]] | 변경 이력, actor, timestamp, reason, approval, VIN/group를 append-only로 저장한다. | Draft |
| T5-09 | [[T5-09 Traceability Evidence Archive]] | Requirement-feature-package-policy-vehicle evidence를 연결해 보관한다. | Draft |
| T5-10 | [[T5-10 ASPICE SUP8 Configuration Evidence]] | Configuration item, baseline, status accounting 증적을 생성한다. | Draft |
| T5-11 | [[T5-11 ASPICE SUP10 Change Request Evidence]] | Change request, impact analysis, approval, closure 증적을 생성한다. | Draft |
| T5-12 | [[T5-12 SUMS R156 Audit Evidence]] | Software update, campaign, RXSWIN, post-update verification 증적을 관리한다. | Draft |
| T5-13 | [[T5-13 Privacy Consent Evidence]] | Consent, legal basis, data retention, telemetry class 증적을 관리한다. | Draft |
| T5-14 | [[T5-14 Experiment AB Test Governance]] | Hypothesis, metric, MDE, sample size, stop condition을 관리한다. | Draft |
| T5-15 | [[T5-15 Flag Debt Detection]] | Stale flag, 100%/0% flag, cleanup candidate를 식별한다. | Draft |
| T5-16 | [[T5-16 Archive EoL Management]] | Retired feature, archived policy, evidence closure를 관리한다. | Draft |
| T5-17 | [[T5-17 Warranty Insurance Incident Evidence Link]] | VIN별 활성화 이력, 사고/보증/보험 분석 evidence를 연결한다. | Draft |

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
