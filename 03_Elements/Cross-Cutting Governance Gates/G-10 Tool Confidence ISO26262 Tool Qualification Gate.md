---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: governance-gate
layer: Cross-Cutting Governance Gates
element_id: G-10
element_name: Tool Confidence ISO26262 Tool Qualification Gate
status: draft
owner: TBD
priority: P1
maturity: concept
related_requirements:[]
related_gates:[]
tags:
  - HyundaiFON
  - FeatureOps
  - GovernanceGate
  - G
updated: 2026-05-01
---

# G-10 Tool Confidence ISO26262 Tool Qualification Gate

## 1. Gate Overview
Tool Confidence ISO26262 Tool Qualification Gate는 Hyundai F-ON의 모든 Tier에 가로로 적용되는 Governance Gate이다. 목적은 TI/TD/TCL, qualification evidence, independent verification을 검토한다.

## 2. Purpose
TI/TD/TCL, qualification evidence, independent verification을 검토한다.

## 3. Applicable Scope
### Included
- 관련 Feature, Policy, Package, Runtime Decision에 대한 gate 적용
- Entry/Review/Exit Criteria 정의
- Required Evidence와 Approval Authority 관리

### Excluded
- 각 Tier element의 세부 구현 책임
- 승인 없는 예외 처리

## 4. Entry Criteria
| Criteria | Description |
|---|---|
| Change identified | Feature, policy, package, runtime behavior 변경이 식별되어야 한다. |
| Impact scope known | 영향 Feature, 차량군, 지역, SW package, policy bundle 범위가 정의되어야 한다. |
| Owner assigned | Responsible owner와 approver가 지정되어야 한다. |

## 5. Review Criteria
| Criteria | Description |
|---|---|
| Input data | Tool impact, error detection, safety relevance |
| Review focus | TI/TD/TCL, qualification evidence, independent verification을 검토한다. |
| Related elements | T0-06 CI-CD-CT Pipeline Management; T4-08 Runtime Evaluation Engine; G-01 Functional Safety Gate |

## 6. Exit Criteria
| Criteria | Description |
|---|---|
| Decision recorded | 승인/거절/조건부 승인 결과가 기록되어야 한다. |
| Evidence linked | Required evidence가 T5 Evidence Archive에 연결되어야 한다. |
| Blocking issue closed | Blocking condition이 해결되거나 exception이 승인되어야 한다. |

## 7. Required Evidence
- Tool confidence analysis; qualification evidence
- Approval record
- Audit log
- Traceability link

## 8. Approval Authority
| Role | Responsibility |
|---|---|
| Gate Owner | Gate 기준 정의 및 최종 승인 |
| Architecture Owner | 구조 영향 검토 |
| Quality / Compliance Owner | 감사 및 증적 검토 |

## 9. Blocking Conditions
- Required evidence 누락
- 승인자 미지정
- High-risk impact 미검토
- Related governance gate conflict 발생

## 10. Exception Handling
Exception은 ADR 또는 승인된 deviation record로 관리한다. Exception에는 만료일, 책임자, 보완 조치, 재검토 일정이 포함되어야 한다.

## 11. Failure Modes / Risks
| FM ID | Failure Mode | Cause | Effect | Detection | Mitigation |
|---|---|---|---|---|---|
| FM-G-10-001 | Safety-related decision tool 미검증 | 입력 데이터 오류 또는 책임 경계 불명확 | 기능 활성화/배포/감사 결과가 의도와 달라질 수 있음 | Element-specific validation 및 telemetry/audit 확인 | Governance rule, approval, traceability 적용 |
| FM-G-10-002 | 증적 또는 로그 누락 | T5 evidence archive 또는 audit log 연계 누락 | 품질/법규/보증 대응 시 근거 부족 | Evidence completeness check | T5-08/T5-09 연계 및 자동 검증 |
| FM-G-10-003 | 관련 Element와 interface 불일치 | 상위/하위 Element의 data object 또는 version 불일치 | Policy 적용 실패 또는 운영 판단 오류 | Interface contract validation | Source of Truth와 interface schema 정합화 |

## 12. KPI / Success Criteria
| KPI | Target / Direction |
|---|---|
| Gate pass quality | 재작업 없는 gate 통과율 향상 |
| Evidence completeness | Required evidence 누락 최소화 |
| Blocking issue closure | Blocking issue closure lead time 단축 |
| Specific KPI | Qualification coverage; independent verification completion |

## 13. Related Architecture Elements
- [[Architecture - Full Structure]]
- [[Traceability - Element to Governance Gate]]

## 14. Open Issues / Decisions
| ID | Issue | Owner | Status |
|---|---|---|---|
| OI-G-10-001 | Gate별 detailed checklist 정의 필요 | TBD | Open |

## 15. Change History
| Date | Version | Change |
|---|---|---|
| 2026-05-01 | v3.6 | Initial gate note created |
