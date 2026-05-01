---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: adr
status: draft
owner: TBD
priority: P1
maturity: concept
updated: 2026-05-01
tags:
  - HyundaiFON
  - ADR
  - Blueprint
  - Architecture
---

# ADR-0008 Blueprint and Architecture Separation

## Status

Accepted

## Context

Hyundai F-ON 문서 체계가 확장되면서 Architecture, Requirements, PoC, Roadmap, Report 자료가 하나의 문서에 혼재될 위험이 생겼다. Architecture는 Target Structure를 설명하지만, 센터장 보고와 QW PoC 실행에는 추진 배경, Business Impact, 요구사항, Roadmap, KPI까지 포함하는 상위 실행 설계서가 필요하다.

## Decision

Blueprint와 Architecture를 분리한다.

- **Blueprint**는 Hyundai F-ON을 왜, 무엇으로, 어떤 순서로 추진할지 설명하는 상위 실행 설계서로 정의한다.
- **Architecture**는 Blueprint의 Target Architecture 챕터로 정의하고, T0~T5 및 Cross-Cutting Governance Gates 구조를 관리한다.
- Obsidian에서는 02_Blueprint/와 02_Architecture/, 03_Elements/를 분리 관리한다.

## Consequences

### Positive

- 경영진 보고, PoC 실행, Architecture 상세 설계를 문서상 분리할 수 있다.
- Architecture 변경과 Business/Roadmap 변경의 영향도를 분리할 수 있다.
- Requirements와 Traceability를 Blueprint 기준으로 정렬할 수 있다.

### Negative / Risk

- 문서 수가 증가한다.
- Blueprint와 Architecture 간 traceability를 유지해야 한다.

## Required Follow-up

- [[Blueprint MOC]] 생성
- [[Traceability - Blueprint to Architecture]] 생성
- [[Traceability - Blueprint to Requirements]] 생성
- [[Architecture - Blueprint Positioning]] 생성
