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
  - FeatureOps
---

# Hyundai F-ON Blueprint

## 1. Executive Intent

Hyundai F-ON은 현대자동차의 **SDV FeatureOps Platform**으로서, 디지털 기능을 상품화하고, One-Binary 기반 SW Package로 생산하며, OTA와 Policy-only 방식으로 배포하고, 차량 Runtime에서 안전하게 활성화/비활성화하며, 전 과정을 모니터링·감사·롤백하는 **Feature Lifecycle & Policy Control Platform**이다.

Blueprint는 이 플랫폼을 단순 Architecture가 아니라 **전사 실행 설계서**로 정의한다. 즉, 왜 필요한지, 현재 한계가 무엇인지, 어떤 요구사항을 만족해야 하는지, 어떤 구조로 설계해야 하는지, 무엇을 PoC로 검증하고 어떤 Roadmap으로 확장할지를 포함한다.

## 2. Blueprint vs Architecture

| 구분 | Blueprint | Architecture |
|---|---|---|
| 핵심 질문 | 왜, 무엇을, 어떤 순서로 추진할 것인가 | 어떤 구조로 만들 것인가 |
| 범위 | Business, Requirements, Architecture, PoC, Roadmap, KPI | Tier, Element, Interface, Flow, Governance Gate |
| 주 독자 | 경영층, 본부장, 실장, 현업 조직, 아키텍트 | 아키텍트, 개발, 품질, 안전/보안, 시스템 엔지니어 |
| 산출물 | 문제정의, 요구사항, 목표 구조, 실행계획, 성과지표 | 구조도, element 설명, relationship model, runtime/deployment flow |
| 위치 | 상위 실행 설계서 | Blueprint의 Target Architecture 챕터 |

## 3. Target Architecture Reference

- [[Architecture - Full Structure]]
- [[Architecture - End-to-End Flow]]
- [[Architecture - Blueprint Positioning]]

~~~text
Hyundai F-ON Blueprint
 ├─ Business Rationale
 ├─ As-Is / To-Be
 ├─ Requirements
 ├─ Target Architecture
 │   ├─ Executive / Business Impact Layer
 │   ├─ T0. Engineering & One-Binary Backbone
 │   ├─ T1. Catalog & Topology Tier
 │   ├─ T2. Architecture & Eligibility Tier
 │   ├─ T3. Release & Deployment Tier
 │   ├─ T4. Activation & Runtime Control Tier
 │   ├─ T5. Observability & Governance Tier
 │   └─ Cross-Cutting Governance Gates
 ├─ QW PoC Strategy
 ├─ Governance Model
 ├─ Roadmap
 └─ KPI / Expected Benefits
~~~

## 4. Required Blueprint Sections

| Chapter | Purpose | Main Linked Notes |
|---|---|---|
| Executive Summary | 핵심 결론, 의사결정 요청 | [[Hyundai F-ON - Executive Summary]] |
| Problem Statement | As-Is 한계와 추진 필요성 | [[Blueprint - Problem Statement]] |
| As-Is / To-Be | 현재 구조와 목표 구조 비교 | [[Blueprint - As-Is To-Be Concept]] |
| Business Impact | 매출, 속도, 리스크, 재사용, 고객경험 | [[Business Impact Summary]] |
| Requirements | One-Binary, Mono Repo, OTA, Feature Flag, Safety/Security 요구사항 | [[Blueprint - Requirements Summary]] |
| Target Architecture | T0~T5 + Governance 구조 | [[Architecture - Full Structure]] |
| Feature Control Architecture | Feature Flag, Variant Coding, Runtime Evaluation | [[T4 Activation Runtime Control - Index]] |
| Build & Deployment Flow | Build → Test → Package → OTA → Policy-only | [[Architecture - End-to-End Flow]] |
| Operation & Governance | 승인, Audit, Rollback, RBAC, Evidence | [[Blueprint - Governance and Execution Model]] |
| QW PoC Scenario | IVI Class 0~2, Policy-only, CCS/OTA 매핑 | [[Blueprint - QW PoC Strategy]] |
| Roadmap | 단기 PoC, 중기 고도화, 장기 확산 | [[Blueprint - Roadmap and Milestones]] |
| KPI | 기대효과와 성과지표 | [[Blueprint - KPI and Expected Benefits]] |

## 5. Key Design Principles

1. Hyundai F-ON은 단순 Feature Flag 도구가 아니라 SDV FeatureOps Platform이다.
2. Feature Flag는 T4의 하위 element이며 전체 플랫폼명이 아니다.
3. One-Binary와 Policy-only Deployment를 분리한다.
4. Variant Coding, Configuration, Feature Flag를 분리한다.
5. Class 4~5 안전/형식승인 기능은 일반 policy-only plane에서 제어하지 않는다.
6. 모든 기능 상태 전이와 정책 변경은 traceability와 audit evidence를 생성해야 한다.
7. Blueprint 변경은 관련 Architecture, Requirement, ADR, Traceability에 영향을 주는지 검토해야 한다.
