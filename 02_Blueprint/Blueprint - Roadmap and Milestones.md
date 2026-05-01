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
  - Roadmap
---

# Blueprint - Roadmap and Milestones

## 1. Roadmap Principles

Hyundai F-ON은 Big Bang 방식이 아니라, QW PoC로 낮은 위험 영역을 검증한 후 현업 인터뷰와 governance 고도화를 거쳐 전사 확장하는 방식이 적합하다.

## 2. Roadmap

| Phase | Scope | Output | Decision Point |
|---|---|---|---|
| Phase 0 | Blueprint 정합화 | 용어, 구조, Obsidian KB 정리 | Hyundai F-ON naming 확정 |
| Phase 1 | QW PoC | IVI Class 0~2 policy-only 검증 | 실환경 매핑 가능성 판단 |
| Phase 2 | 현업 인터뷰 | 상품기획/차량개발/OTA/품질 Feature 정의 수집 | Feature Topology 보완 |
| Phase 3 | Architecture Pilot | T0~T5 일부 element 파일럿 적용 | 운영 복잡도와 책임 분담 검증 |
| Phase 4 | Governance 확장 | Safety/Cyber/R156/Privacy/RBAC gate 강화 | 전사 적용성 검토 |
| Phase 5 | Enterprise Scaling | 브랜드/차종/지역 확장 | 플랫폼화 의사결정 |

## 3. Short / Mid / Long Term

| Horizon | Focus |
|---|---|
| Short-term | QW PoC, CCS/OTA mapping, executive reporting |
| Mid-term | Feature Topology 고도화, supplier governance, registry schema 정합화 |
| Long-term | One-Binary/Mono Repo/CI/CD/CT와 FeatureOps 운영체계 통합 |
