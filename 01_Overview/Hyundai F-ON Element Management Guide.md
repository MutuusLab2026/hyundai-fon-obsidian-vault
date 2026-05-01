---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: overview
layer: Overview
element_id: 
element_name: Hyundai F-ON Element Management Guide
status: draft
owner: TBD
priority: P1
maturity: concept
related_requirements:[]
related_gates:[]
tags:
  - HyundaiFON
  - Overview
updated: 2026-05-01
---

# Hyundai F-ON Element Management Guide

이 Vault는 Hyundai F-ON 아키텍처의 각 element를 별도 Markdown 파일로 관리하기 위한 Obsidian 구조이다.

## Core Principle

각 element는 설명 문서가 아니라 mini-blueprint로 작성한다. 따라서 Purpose, Scope, Responsibilities, Inputs/Outputs, Data Objects, Interfaces, Workflow, Governance Rules, Failure Modes, Verification/Evidence, KPI, Owner/RACI, Related Requirements, Related Elements를 포함한다.

## How to Update

```text
1. 변경 내용 수집
2. 영향 받는 Element 식별
3. Element Note 수정
4. Tier Index 확인
5. Requirement / Governance / Traceability 업데이트
6. 필요 시 ADR 작성
7. CHANGELOG 반영
```

## Canonical Naming

- Hyundai F-ON: canonical platform brand name
- SDV FeatureOps Platform: platform category
- Feature Lifecycle & Policy Control Platform: architecture subtitle
- SDV Feature Platform: historical alias only
- Feature Flag Management: T4 sub-element only
