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
  - Requirements
---

# Blueprint - Requirements Summary

## 1. Requirement Groups

| Group | Summary | Primary Architecture Mapping |
|---|---|---|
| One-Binary | 차종/트림/지역별 개별 바이너리 분리 최소화 | [[T0-01 One-Binary Strategy Management]] |
| Mono Repository | Apps, Services, Platform, Drivers, Libs, Tools 통합 관리 | [[T0-02 Mono Repository Management]] |
| Build System | One-Binary 생성을 위한 orchestrated build | [[T0-04 Build System Build Orchestrator]] |
| CI/CD/CT | Build → Unit Test → Integration Test → Package → Deploy 자동화 | [[T0-06 CI-CD-CT Pipeline Management]] |
| OTA Deployment | Binary OTA와 Policy-only Deploy 분리 | [[T3 Release Deployment - Index]] |
| Feature Flag / Variant Coding | Runtime policy와 baseline coding 분리 | [[T2-04 Variant Coding Management]], [[T4-02 Feature Flag Management]] |
| Operations | 정책 승인, 배포, rollback, audit | [[T4 Activation Runtime Control - Index]], [[T5 Observability Governance - Index]] |
| Safety / Security | safety class, RBAC, integrity, tamper protection | [[Cross-Cutting Governance Gates - Index]] |

## 2. Requirement Writing Rule

~~~text
REQ-<DOMAIN>-<NUMBER>
The platform shall ...
~~~

한국어 내부 검토용은 다음 형식도 허용한다.

~~~text
REQ-<DOMAIN>-<NUMBER>
플랫폼은 ... 할 수 있어야 한다.
~~~

## 3. Traceability Rule

모든 requirement는 최소 하나 이상의 Architecture Element에 연결되어야 한다.

~~~text
Requirement → Tier → Element → Governance Gate → Evidence
~~~

## 4. Linked Requirement Notes

- [[REQ - One-Binary]]
- [[REQ - Mono Repository]]
- [[REQ - Build System]]
- [[REQ - CI-CD-CT Pipeline]]
- [[REQ - OTA Deployment]]
- [[REQ - Feature Flag and Variant Coding]]
- [[REQ - Operations Policy Management]]
- [[REQ - Safety Security]]
