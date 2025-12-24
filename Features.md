# High-Level Features & Epics

## Overview

This document outlines all high-level features (epics) for the Credit Card Lending Platform. Each epic represents a significant business capability that will be broken down into user stories.

## Epic Index

| ID | Epic | Module | MVP | Priority |
|----|------|--------|-----|----------|
| E01 | Customer Onboarding | customer | Yes | P0 |
| E02 | Credit Application | application | Yes | P0 |
| E03 | Credit Decisioning | decisioning | Yes | P0 |
| E04 | Account Management | account | Yes | P0 |
| E05 | Card Issuance | account | Yes | P0 |
| E06 | Transaction Authorization | transaction | Yes | P0 |
| E07 | Transaction Posting | transaction | Yes | P0 |
| E08 | Statement Generation | billing | Yes | P0 |
| E09 | Payment Processing | payment | Yes | P0 |
| E10 | Application Fraud Detection | fraud | Yes | P0 |
| E11 | Transaction Fraud Detection | fraud | Yes | P0 |
| E12 | Processor Simulation | processor-sim | Yes | P0 |
| E13 | Card Controls | account | No | P1 |
| E14 | Dispute Management | support | No | P1 |
| E15 | Customer Support Cases | support | No | P1 |
| E16 | Collections | billing | No | P2 |
| E17 | Account Closure | account | No | P1 |
| E18 | Rewards Program | account | No | P2 |
| E19 | Credit Limit Management | account | No | P1 |
| E20 | Notifications | infrastructure | No | P1 |

## Epic Dependency Graph

```
E01 Customer Onboarding
 └── E02 Credit Application
      ├── E10 Application Fraud ──┐
      └── E03 Credit Decisioning ←┘
           └── E04 Account Management
                ├── E05 Card Issuance
                │    ├── E13 Card Controls
                │    └── E06 Transaction Authorization ← E12 Processor Sim
                │         ├── E11 Transaction Fraud
                │         └── E07 Transaction Posting
                │              ├── E08 Statement Generation
                │              ├── E14 Dispute Management
                │              └── E18 Rewards Program
                ├── E09 Payment Processing
                │    └── E16 Collections
                ├── E17 Account Closure
                └── E19 Credit Limit Management

E15 Customer Support Cases ← E01
E20 Notifications (cross-cutting)
```

## Epic Details

For detailed epic information, see the GitHub Issues:
- [All Epics](https://github.com/javatarz/credit-card-lending/issues?q=label%3Aepic)
- [MVP Epics](https://github.com/javatarz/credit-card-lending/issues?q=label%3Aepic+label%3Amvp)

### E01: Customer Onboarding

**Module**: customer | **MVP**: Yes | **Priority**: P0

Enable new customers to register and establish their identity in the system. Entry point for all credit card applicants.

**Key Capabilities**: Registration, email verification, KYC data collection, SSN validation, address verification, profile management

**GitHub Issue**: [#1](https://github.com/javatarz/credit-card-lending/issues/1)

---

### E02: Credit Application

**Module**: application | **MVP**: Yes | **Priority**: P0

Allow customers to apply for a credit card by submitting financial and personal information.

**Application States**: `DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED/DECLINED/REFERRED → EXPIRED`

**GitHub Issue**: [#2](https://github.com/javatarz/credit-card-lending/issues/2)

---

### E03: Credit Decisioning

**Module**: decisioning | **MVP**: Yes | **Priority**: P0

Automated credit decision engine that evaluates applications and determines approval, credit limit, and APR.

**Decision Outputs**: Approve with credit limit/APR, Decline with reason codes, Refer for manual review

**GitHub Issue**: [#3](https://github.com/javatarz/credit-card-lending/issues/3)

---

### E04: Account Management

**Module**: account | **MVP**: Yes | **Priority**: P0

Manage credit card accounts throughout their lifecycle from creation to closure.

**Account States**: `PENDING_ACTIVATION → ACTIVE → SUSPENDED → CLOSED`

**GitHub Issue**: [#4](https://github.com/javatarz/credit-card-lending/issues/4)

---

### E05: Card Issuance

**Module**: account | **MVP**: Yes | **Priority**: P0

Issue virtual and physical credit cards to approved customers.

**Security**: PAN stored in isolated vault, CVV never stored after issuance, tokenization for display

**GitHub Issue**: [#5](https://github.com/javatarz/credit-card-lending/issues/5)

---

### E06: Transaction Authorization

**Module**: transaction | **MVP**: Yes | **Priority**: P0

Process authorization requests from the processor and make real-time approve/decline decisions.

**Performance**: < 100ms p99 latency, 500 RPS throughput

**GitHub Issue**: [#6](https://github.com/javatarz/credit-card-lending/issues/6)

---

### E07: Transaction Posting

**Module**: transaction | **MVP**: Yes | **Priority**: P0

Post settled transactions to accounts and manage the transaction lifecycle.

**Transaction States**: `AUTHORIZED (Hold) → POSTED → DISPUTED → RESOLVED`

**GitHub Issue**: [#7](https://github.com/javatarz/credit-card-lending/issues/7)

---

### E08: Statement Generation

**Module**: billing | **MVP**: Yes | **Priority**: P0

Generate monthly billing statements with all transactions, fees, and payment information.

**GitHub Issue**: [#8](https://github.com/javatarz/credit-card-lending/issues/8)

---

### E09: Payment Processing

**Module**: payment | **MVP**: Yes | **Priority**: P0

Accept and process customer payments toward their credit card balance.

**Payment Allocation**: 1. Fees → 2. Interest → 3. Principal (highest APR first)

**GitHub Issue**: [#9](https://github.com/javatarz/credit-card-lending/issues/9)

---

### E10: Application Fraud Detection

**Module**: fraud | **MVP**: Yes | **Priority**: P0

Detect fraudulent credit card applications using ML-based scoring and rules.

**GitHub Issue**: [#10](https://github.com/javatarz/credit-card-lending/issues/10)

---

### E11: Transaction Fraud Detection

**Module**: fraud | **MVP**: Yes | **Priority**: P0

Real-time fraud detection for transaction authorizations. < 50ms scoring latency.

**GitHub Issue**: [#11](https://github.com/javatarz/credit-card-lending/issues/11)

---

### E12: Processor Simulation

**Module**: processor-sim | **MVP**: Yes | **Priority**: P0

Simulate card network processor behavior for testing and development.

**Simulation Modes**: Always approve, Always decline, Rule-based, Random

**GitHub Issue**: [#12](https://github.com/javatarz/credit-card-lending/issues/12)

---

### Post-MVP Epics

| Epic | GitHub Issue |
|------|--------------|
| E13: Card Controls | [#13](https://github.com/javatarz/credit-card-lending/issues/13) |
| E14: Dispute Management | [#14](https://github.com/javatarz/credit-card-lending/issues/14) |
| E15: Customer Support Cases | [#15](https://github.com/javatarz/credit-card-lending/issues/15) |
| E16: Collections | [#16](https://github.com/javatarz/credit-card-lending/issues/16) |
| E17: Account Closure | [#17](https://github.com/javatarz/credit-card-lending/issues/17) |
| E18: Rewards Program | [#18](https://github.com/javatarz/credit-card-lending/issues/18) |
| E19: Credit Limit Management | [#19](https://github.com/javatarz/credit-card-lending/issues/19) |
| E20: Notifications | [#20](https://github.com/javatarz/credit-card-lending/issues/20) |
