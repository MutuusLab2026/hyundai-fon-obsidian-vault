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
  - Architecture
---

# Blueprint - Architecture Relationship

## 1. Summary

Blueprint와 Architecture는 같은 문서가 아니다. Blueprint는 Hyundai F-ON을 추진하기 위한 상위 실행 설계서이고, Architecture는 그 안의 Target Architecture 모델이다.

~~~text
Blueprint = Why + What + Requirements + Architecture + PoC + Roadmap + KPI
Architecture = Target structure + Elements + Interfaces + Flows + Gates
~~~

## 2. Difference Table

| 관점 | Blueprint | Architecture |
|---|---|---|
| 목적 | 추진 방향과 실행 전략 정의 | 목표 시스템 구조 정의 |
| 핵심 질문 | 왜 해야 하는가? 무엇을 검증할 것인가? 어떤 순서로 확장할 것인가? | 어떤 구성요소로 만들 것인가? 각 element는 무엇을 책임지는가? |
| 산출물 | 문제정의, 요구사항, PoC, Roadmap, KPI | Layer/Tier, Element, Interface, Governance Gate |
| 변경 영향 | 사업/전략/실행계획까지 영향 | 구조/설계/인터페이스에 영향 |
| Obsidian 위치 | 02_Blueprint | 02_Architecture, 03_Elements |

## 3. Mapping

| Blueprint Chapter | Architecture Mapping |
|---|---|
| Business Impact | Executive / Business Impact Layer |
| To-Be Concept | T0~T5 전체 구조 |
| One-Binary 요구사항 | T0 Engineering & One-Binary Backbone |
| Feature Topology 요구사항 | T1 Catalog & Topology Tier |
| Vehicle Eligibility 요구사항 | T2 Architecture & Eligibility Tier |
| OTA / Policy-only 요구사항 | T3 Release & Deployment Tier |
| Runtime Activation 요구사항 | T4 Activation & Runtime Control Tier |
| Monitoring / Audit 요구사항 | T5 Observability & Governance Tier |
| Safety / Cyber / R156 / Privacy 요구사항 | Cross-Cutting Governance Gates |

## 4. Update Rule

Blueprint가 변경되면 다음 문서를 함께 확인한다.

1. [[Architecture - Full Structure]]
2. 관련 Tier Index
3. 관련 Element Note
4. [[Traceability - Blueprint to Architecture]]
5. [[Traceability - Blueprint to Requirements]]
6. 관련 ADR
7. CHANGELOG
