---
project: Hyundai F-ON
platform: SDV FeatureOps Platform
architecture_subtitle: Feature Lifecycle & Policy Control Platform
version: v3.6
type: architecture-overview
status: current
tags:
  - HyundaiFON
  - Architecture
updated: 2026-05-01
---

# Architecture - Full Structure

```text
Hyundai F-ON
SDV FeatureOps Platform
Feature Lifecycle & Policy Control Platform

Executive / Business Impact Layer
 ├─ Digital Feature Revenue Impact
 ├─ Feature Launch Lead Time Impact
 ├─ Quality / Warranty / Recall Risk Impact
 ├─ Platform Reuse Impact
 └─ Customer Experience Impact

T0. Engineering & One-Binary Backbone
 ├─ One-Binary Strategy Management
 ├─ Mono Repository Management
 ├─ Trunk-Based Development Strategy
 ├─ Build System / Build Orchestrator
 ├─ Dependency & Version Validation
 ├─ CI/CD/CT Pipeline Management
 ├─ Unit / Integration / Regression Test Automation
 ├─ SW Package Generation
 ├─ Release Branch / Tag Management
 └─ Build Artifact Traceability

T1. Catalog & Topology Tier
 ├─ Feature Topology Registry
 ├─ Customer / Vehicle Feature Catalog
 ├─ Digital Product / FoD Catalog
 ├─ Feature Classification Model
 ├─ Safety Class Model
 ├─ Feature Lifecycle State Management
 ├─ Feature Ownership / RACI
 ├─ Feature Debt / Sunset Planning
 ├─ Federated Registry & Policy Distribution Model
 └─ Source of Truth / Field Authority Management

T2. Architecture & Eligibility Tier
 ├─ E/E Architecture Mapping
 ├─ AUTOSAR AP Activation Primitive Mapping
 ├─ Service / API / Manifest Mapping
 ├─ Variant Coding Management
 ├─ Vehicle Capability Baseline
 ├─ Configuration / Parameter Baseline
 ├─ Vehicle Eligibility Engine
 ├─ Vehicle Context Model Management
 ├─ Domain Bounded Context Governance
 ├─ Region / Market / Regulation Eligibility
 ├─ RXSWIN / Type Approval Eligibility
 └─ Supplier / Tier-1 Contract Binding

T3. Release & Deployment Tier
 ├─ Delivery Mode Management
 ├─ OTA Package / Deployment Unit Mapping
 ├─ Binary OTA Management
 ├─ Policy-only Deployment Management
 ├─ Policy Bundle Signing & Distribution
 ├─ SUMS / R156 Release Gate
 ├─ RXSWIN Binding Gate
 ├─ Post-update Verification Gate
 ├─ Anti-rollback / Secure Package Control
 ├─ CI/CD/CT Quality Gate
 └─ Policy Delivery Performance Gate

T4. Activation & Runtime Control Tier
 ├─ Feature Policy Management
 ├─ Feature Flag Management
 ├─ Flag Type & Lifecycle Policy
 ├─ Features-on-Demand Management
 ├─ Entitlement / Subscription Management
 ├─ Targeting & Segmentation
 ├─ Policy Evaluation Order Specification
 ├─ Runtime Evaluation Engine
 ├─ Edge SDK / Vehicle Agent
 ├─ Local Policy Cache
 ├─ Offline Safe Default Management
 ├─ Diagnostics / Restriction / Availability Gate
 ├─ Vehicle State Context Provider
 ├─ Kill Switch Management
 ├─ Inverted Long-lived Kill Switch Pattern
 ├─ Policy Rollback Management
 ├─ Incident Response Workflow
 └─ Dealer / Service Feature State Interface

T5. Observability & Governance Tier
 ├─ Monitoring / Telemetry Management
 ├─ Feature Exposure Event Tracking
 ├─ Activation Success / Failure Tracking
 ├─ Diagnostics Correlation
 ├─ Synthetic Verification
 ├─ Reachable Activation State Verification
 ├─ Post-deployment Review
 ├─ Audit Log / Append-only Event Store
 ├─ Traceability / Evidence Archive
 ├─ ASPICE SUP.8 Configuration Evidence
 ├─ ASPICE SUP.10 Change Request Evidence
 ├─ SUMS / R156 Audit Evidence
 ├─ Privacy / Consent Evidence
 ├─ Experiment / A-B Test Governance
 ├─ Flag Debt Detection
 ├─ Archive / EoL Management
 └─ Warranty / Insurance / Incident Evidence Link

Cross-Cutting Governance Gates
 ├─ Functional Safety Gate
 ├─ Cybersecurity Gate
 ├─ SUMS / R156 / ISO 24089 Gate
 ├─ RXSWIN / Type Approval Gate
 ├─ Privacy / Consent Gate
 ├─ Homologation / Region Regulation Gate
 ├─ Supplier Governance Gate
 ├─ Experiment Governance Gate
 ├─ Sustainability / EoL Gate
 ├─ Tool Confidence / ISO 26262 Tool Qualification Gate
 └─ RBAC / Policy Integrity / Tamper Protection Gate
```

## Definition

Hyundai F-ON은 현대자동차의 SDV FeatureOps Platform으로서, 디지털 기능을 상품화하고, One-Binary 기반 SW Package로 생산하며, OTA와 Policy-only 방식으로 배포하고, 차량 Runtime에서 안전하게 활성화·비활성화하며, 전 과정을 모니터링·감사·롤백하는 Feature Lifecycle & Policy Control Platform이다.

## Related Indexes
- [[Executive Business Impact Layer - Index]]
- [[T0 Engineering One-Binary Backbone - Index]]
- [[T1 Catalog Topology - Index]]
- [[T2 Architecture Eligibility - Index]]
- [[T3 Release Deployment - Index]]
- [[T4 Activation Runtime Control - Index]]
- [[T5 Observability Governance - Index]]
- [[Cross-Cutting Governance Gates - Index]]
