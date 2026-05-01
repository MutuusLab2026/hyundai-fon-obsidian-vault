---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: traceability
status: draft
owner: TBD
priority: P1
maturity: concept
updated: 2026-05-01
tags:
  - HyundaiFON
  - Traceability
  - Blueprint
  - Architecture
---

# Traceability - Blueprint to Architecture

| Blueprint Topic | Architecture Layer / Tier | Primary Element / Index | Notes |
|---|---|---|---|
| Business Impact | Executive / Business Impact Layer | [[Executive Business Impact Layer - Index]] | C-level value framing |
| One-Binary | T0 | [[T0-01 One-Binary Strategy Management]] | SW production backbone |
| Mono Repository | T0 | [[T0-02 Mono Repository Management]] | engineering integration |
| CI/CD/CT | T0/T3 | [[T0-06 CI-CD-CT Pipeline Management]], [[T3-10 CI-CD-CT Quality Gate]] | build vs release gate 분리 |
| Feature Topology | T1 | [[T1-01 Feature Topology Registry]] | common feature language |
| Vehicle Eligibility | T2 | [[T2-07 Vehicle Eligibility Engine]] | VIN/region/trim/SW/RXSWIN decision |
| Binary OTA | T3 | [[T3-03 Binary OTA Management]] | heavy deployment path |
| Policy-only Deploy | T3/T4 | [[T3-04 Policy-only Deployment Management]], [[T4-01 Feature Policy Management]] | lightweight release path |
| Feature Flag | T4 | [[T4-02 Feature Flag Management]] | sub-element, not platform name |
| Runtime Evaluation | T4 | [[T4-08 Runtime Evaluation Engine]] | in-car decision |
| Monitoring / Audit | T5 | [[T5-08 Audit Log Append-only Event Store]], [[T5-09 Traceability Evidence Archive]] | evidence backbone |
| Safety / Cyber / R156 / Privacy | Cross-Cutting Gates | [[Cross-Cutting Governance Gates - Index]] | all-tier governance |
