---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
version: v3.6
type: architecture-flow
status: current
tags:
  - HyundaiFON
  - Architecture
  - Flow
updated: 2026-05-01
---

# Architecture - End-to-End Flow

```text
Business Strategy
  ↓
Feature Topology / Catalog
  ↓
Engineering & One-Binary Backbone
  ↓
Architecture / Eligibility
  ↓
Binary OTA Package + Policy Bundle
  ↓
Vehicle Runtime Evaluation
  ↓
Feature Activation / Kill Switch / Rollback
  ↓
Monitoring / Audit / Evidence
  ↓
Business Feedback / Feature Improvement
```

## Detailed Flow

```text
1. 상품/기획이 Feature를 정의한다.
2. T1에서 Feature ID와 Topology를 등록한다.
3. T0에서 One-Binary 기반 SW Package를 만든다.
4. T2에서 차량/지역/트림/Variant/Capability 적합성을 판단한다.
5. T3에서 Binary OTA와 Policy-only 배포를 분리한다.
6. T4에서 차량 내 Runtime Engine이 정책을 평가한다.
7. T5에서 결과를 모니터링하고 evidence를 남긴다.
8. Cross-Cutting Gate가 전 과정의 안전/보안/법규/권한을 통제한다.
```

## Key Principle

Feature Flag는 전체 플랫폼명이 아니라 T4 Activation & Runtime Control Tier 내부의 하위 실행 element이다.
