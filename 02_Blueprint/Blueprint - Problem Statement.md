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
  - ProblemStatement
---

# Blueprint - Problem Statement

## 1. Problem Definition

현대자동차의 SDV 전환에서는 차량 기능이 개발 후 고정되는 산출물이 아니라, 출시 이후에도 상품화, 배포, 활성화, 모니터링, 롤백, 폐기되는 운영 대상이 된다. 기존 EOL/CCS/OTA 중심 구조만으로는 차종·트림·향지별 기능 차이와 디지털 기능 상품화, 빠른 롤백, 증적 기반 운영을 충분히 지원하기 어렵다.

## 2. As-Is Limitations

| Limitation | Description | Impact |
|---|---|---|
| 차종/향지/트림별 SW 분기 | 기능 차이를 개별 binary나 EOL coding에 과도하게 의존 | 빌드/검증/배포 복잡도 증가 |
| CCS/OTA 제어 범위 제한 | 일부 connected service 중심 제어 | Application level feature 제어 한계 |
| Binary deploy와 release 혼재 | 코드를 배포하는 것과 기능을 출시하는 것이 구분되지 않음 | 출시 리드타임 증가, rollback 어려움 |
| Feature 정의 불일치 | 상품기획, 개발, OTA, 품질이 다른 단위로 기능을 이해 | FoD/구독/검증/배포 정합성 저하 |
| Evidence 부족 | 정책 변경, 활성화, rollback 이력이 통합되지 않음 | 품질/보증/감사 대응 어려움 |

## 3. Target Problem to Solve

~~~text
Feature를 고객/상품/차량/SW/정책/배포/런타임/evidence 단위로 연결하고,
One-Binary 기반으로 SW를 생산하며,
Binary OTA와 Policy-only release를 분리하고,
차량 Runtime에서 안전하게 활성화/비활성화하며,
모든 상태 전이와 정책 변경을 모니터링·감사·롤백 가능하게 만든다.
~~~

## 4. Related Architecture

- [[T0 Engineering One-Binary Backbone - Index]]
- [[T1 Catalog Topology - Index]]
- [[T3 Release Deployment - Index]]
- [[T4 Activation Runtime Control - Index]]
- [[T5 Observability Governance - Index]]
