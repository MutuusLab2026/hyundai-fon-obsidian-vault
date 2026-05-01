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
  - KPI
---

# Blueprint - KPI and Expected Benefits

## 1. KPI Philosophy

초기 단계에서는 근거 없는 정량 KPI를 확정하지 않고, 방향성 KPI와 PoC acceptance criteria를 우선 정의한다. 실제 수치는 QW PoC와 현업 인터뷰 결과를 기반으로 baseline을 잡는다.

## 2. Business KPIs

| KPI | Meaning |
|---|---|
| Digital Feature Revenue | FoD/구독/디지털 옵션 매출 가능성 |
| Feature Launch Lead Time | 기능 기획~출시 리드타임 |
| Platform Reuse Rate | 차종/브랜드/지역 간 기능 재사용률 |
| Customer Feature Adoption | 고객 기능 사용/구매/활성화율 |

## 3. Engineering KPIs

| KPI | Meaning |
|---|---|
| Binary Variant Reduction | 개별 binary 조합 감소 |
| Build Success Rate | CI/CD/CT build 성공률 |
| Test Automation Coverage | Unit/Integration/Regression 자동화 범위 |
| Traceability Coverage | Feature → Requirement → Package → Policy 연결률 |

## 4. Operations KPIs

| KPI | Meaning |
|---|---|
| Policy Deployment Time | policy-only 변경 반영 시간 |
| Kill Switch Response Time | 긴급 비활성화 소요 시간 |
| Rollback Success Rate | 정책 rollback 성공률 |
| Audit Completeness | 변경 이력 누락 여부 |
| Stale Flag Count | 관리되지 않는 flag debt 수준 |

## 5. Risk KPIs

| KPI | Meaning |
|---|---|
| Eligibility Error Rate | 부적격 차량 활성화/적격 차량 차단 오류 |
| Governance Gate Bypass Count | 승인 gate 우회 건수 |
| Incident Response Lead Time | field issue 대응 리드타임 |
| Warranty Investigation Lead Time | 보증/사고 원인 분석 시간 |
