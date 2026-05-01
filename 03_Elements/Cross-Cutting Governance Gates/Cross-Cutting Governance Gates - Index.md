---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: tier-index
layer: G
element_id: 
element_name: Cross-Cutting Governance Gates - Index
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
  - G
updated: 2026-05-01
---

# Cross-Cutting Governance Gates - Index

## Purpose
모든 Tier에 가로로 적용되는 안전, 보안, 형식승인, 개인정보, 공급사, 실험, 지속가능성, 권한/무결성 Gate를 정의한다.

## Element List
| Element ID | Element | Role | Status |
| --- | --- | --- | --- |
| G-01 | [[G-01 Functional Safety Gate]] | ASIL, Safety Class, freedom from interference, safe default, Class 4~5 hard rule을 검토한다. | Draft |
| G-02 | [[G-02 Cybersecurity Gate]] | R155, ISO/SAE 21434, TARA, attack surface, policy tampering 위험을 검토한다. | Draft |
| G-03 | [[G-03 SUMS R156 ISO24089 Gate]] | Software update 판단, SUMS approval, update history, post-update verification을 관리한다. | Draft |
| G-04 | [[G-04 RXSWIN Type Approval Gate]] | Type approval impact, RXSWIN binding, homologation 영향성을 검토한다. | Draft |
| G-05 | [[G-05 Privacy Consent Gate]] | GDPR/PIPA/PIPL, consent, data minimization, retention을 검토한다. | Draft |
| G-06 | [[G-06 Homologation Region Regulation Gate]] | Market/region rule, legal restriction, feature availability를 검토한다. | Draft |
| G-07 | [[G-07 Supplier Governance Gate]] | Tier-1 ownership, evidence responsibility, rollback authority를 관리한다. | Draft |
| G-08 | [[G-08 Experiment Governance Gate]] | A/B test design, hypothesis, metric, sample size, stop rule을 검토한다. | Draft |
| G-09 | [[G-09 Sustainability EoL Gate]] | Long-term support, orphan flag, EoL support period를 관리한다. | Draft |
| G-10 | [[G-10 Tool Confidence ISO26262 Tool Qualification Gate]] | TI/TD/TCL, qualification evidence, independent verification을 검토한다. | Draft |
| G-11 | [[G-11 RBAC Policy Integrity Tamper Protection Gate]] | Role-based access, signing, integrity, tamper detection을 관리한다. | Draft |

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
