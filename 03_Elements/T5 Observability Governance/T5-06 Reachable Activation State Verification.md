---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: architecture-element
layer: T5
element_id: T5-06
element_name: Reachable Activation State Verification
status: draft
owner: TBD
priority: P1
maturity: concept
related_requirements:
  - REQ-OPS
  - REQ-SAF
  - REQ-SEC
related_gates:[]
tags:
  - HyundaiFON
  - FeatureOps
  - T5
  - ReachableActivationStateVerification
updated: 2026-05-01
---

# T5-06 Reachable Activation State Verification

## 1. Element Overview
Reachable Activation State Verification는 Hyundai F-ON의 **T5 Observability Governance**에 속하는 architecture element이다. 이 element는 실제 도달 가능한 flag 조합만 검증하고 invalid combination을 차단한다.

## 2. Purpose
실제 도달 가능한 flag 조합만 검증하고 invalid combination을 차단한다.

이 element가 없으면 관련 FeatureOps 활동이 개별 조직/도구 단위로 분산되어, 기능 정의, SW 생산, 배포, 활성화, 운영 증적 간의 traceability가 약해질 수 있다.

## 3. Scope

### Included
- Element 고유 책임 정의
- 관련 data object 및 interface 관리
- 운영 workflow와 governance rule 정의
- 검증/evidence 및 failure mode 관리

### Excluded
- 타 Element의 소유 기능 직접 수행
- 승인권한 없는 policy/binary 변경
- Safety Class 4~5 기능의 일반 policy-only 직접 제어

## 4. Key Responsibilities
| Responsibility | Description |
| --- | --- |
| Define | Reachable Activation State Verification와 관련된 기준, 데이터 객체, 운영 규칙을 정의한다. |
| Manage | Element의 상태, version, owner, 연계 정보를 관리한다. |
| Validate | 입력 데이터와 관련 gate 조건을 검증한다. |
| Trace | Feature, requirement, package, policy, evidence 간 연결을 유지한다. |
| Report | 운영 결과를 telemetry, audit, evidence 형태로 전달한다. |

## 5. Inputs / Outputs
| Type | Item | Source / Target |
| --- | --- | --- |
| Input | Flag constraints, feature dependencies, conflict rules | Upstream architecture elements / external systems |
| Output | Reachable state set, invalid combination report | Downstream elements / monitoring / evidence archive |

## 6. Main Data Objects
| Data Object | Description |
| --- | --- |
| Feature ID | Feature Topology Registry에서 관리되는 canonical identifier |
| Policy / Package / Context ID | Element 성격에 따라 policy, package, vehicle context, evidence와 연결되는 identifier |
| Owner / Approval Record | RACI 및 governance approval 이력 |
| Evidence ID | T5 Evidence Archive에 저장되는 검증/감사 증적 identifier |

## 7. Interfaces / Dependencies
| Connected Element | Relationship | Description |
| --- | --- | --- |
| T0-07 Unit Integration Regression Test Automation; T4-07 Policy Evaluation Order Specification; T1-05 Safety Class Model | interfaces_with | 주요 연결 element 및 external system |
| [[T1-01 Feature Topology Registry]] | defines | Feature ID와 topology 기준 제공 |
| [[T5-08 Audit Log Append-only Event Store]] | records | 변경/승인/운영 이벤트 저장 |
| [[T5-09 Traceability Evidence Archive]] | archives | 검증 및 추적 증적 보관 |

## 8. Operating Workflow
```text
Reachable Activation State Verification 입력 수집
 → Source of Truth / Field Authority 확인
 → 관련 Eligibility / Governance Gate 검토
 → Element 책임 범위 내 처리
 → 결과를 연계 Element로 전달
 → Telemetry / Audit / Evidence 기록
```

## 9. Governance Rules
| Rule | Description |
| --- | --- |
| Canonical Naming | Hyundai F-ON을 canonical platform name으로 사용한다. SDV Feature Platform은 historical alias로만 사용한다. |
| Traceability | 모든 주요 입력과 출력은 requirement, feature, package, policy, evidence 중 하나 이상과 연결되어야 한다. |
| Approval | Safety/Cyber/R156/Privacy/RBAC 영향이 있는 경우 관련 governance gate 승인이 필요하다. |
| Auditability | 정책, package, eligibility, runtime decision 변경은 audit log 또는 evidence archive에 기록되어야 한다. |

## 10. Failure Modes / Risks
| FM ID | Failure Mode | Cause | Effect | Detection | Mitigation |
|---|---|---|---|---|---|
| FM-T5-06-001 | 2^N 전체 조합 검증 불가능 | 입력 데이터 오류 또는 책임 경계 불명확 | 기능 활성화/배포/감사 결과가 의도와 달라질 수 있음 | Element-specific validation 및 telemetry/audit 확인 | Governance rule, approval, traceability 적용 |
| FM-T5-06-002 | 증적 또는 로그 누락 | T5 evidence archive 또는 audit log 연계 누락 | 품질/법규/보증 대응 시 근거 부족 | Evidence completeness check | T5-08/T5-09 연계 및 자동 검증 |
| FM-T5-06-003 | 관련 Element와 interface 불일치 | 상위/하위 Element의 data object 또는 version 불일치 | Policy 적용 실패 또는 운영 판단 오류 | Interface contract validation | Source of Truth와 interface schema 정합화 |

## 11. Verification / Evidence
| Evidence | Description |
| --- | --- |
| Element Definition Review | Element purpose, scope, interface, responsibility가 검토됨 |
| Traceability Evidence | Requirement, Feature ID, 관련 Element, Gate와 연결됨 |
| Operational Evidence | Reachable state model; constraint solver result |
| Audit Evidence | 변경 이력, 승인자, timestamp, reason이 저장됨 |

## 12. KPI / Success Criteria
| KPI | Target / Direction |
| --- | --- |
| Specific KPI | Reachable state coverage; invalid combination count |
| Traceability Coverage | 관련 requirement와 element 연결 누락 최소화 |
| Evidence Completeness | 검증/감사 증적 누락 최소화 |
| Issue Response | Element 관련 문제의 owner 지정 및 closure lead time 단축 |

## 13. Owner / RACI
| Role | Responsible Organization |
| --- | --- |
| Business Owner | TBD |
| Engineering Owner | TBD |
| Quality / Compliance Owner | TBD |
| Supplier Owner | TBD, if applicable |

## 14. Related Requirements
- [[Traceability - Requirement to Element]]

## 15. Related Architecture Elements
- [[Architecture - Full Structure]]
- [[Architecture - Relationship Model]]
- [[Traceability - Element Relationship Map]]

## 16. Open Issues / Decisions
| ID | Issue | Owner | Status |
| --- | --- | --- | --- |
| OI-T5-06-001 | Element 상세 owner 및 source-of-truth 확정 필요 | TBD | Open |

## 17. Change History
| Date | Version | Change |
| --- | --- | --- |
| 2026-05-01 | v3.6 | Initial element note created |
