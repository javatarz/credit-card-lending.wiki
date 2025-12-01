# MVP Scope Definition

## Overview

This document defines the Minimum Viable Product (MVP) for the Credit Card Lending Platform. The MVP represents the thinnest possible slice that delivers end-to-end value.

## MVP Goal

**Enable a customer to apply for a credit card, receive a decision, use the card for transactions, receive a statement, and make a payment.**

This covers the complete credit card lifecycle in its simplest form.

## MVP User Journey

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Register   │───▶│   Apply     │───▶│  Decision   │───▶│ Card Issued │
│  (E01)      │    │  (E02)      │    │  (E03)      │    │  (E05)      │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                                                               │
                                                               ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Payment   │◀───│  Statement  │◀───│   Posted    │◀───│ Transaction │
│   (E09)     │    │   (E08)     │    │   (E07)     │    │   (E06)     │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

## MVP Epics

| Epic | Scope for MVP |
|------|---------------|
| E01: Customer Onboarding | Basic registration, simplified KYC |
| E02: Credit Application | Single product application form |
| E03: Credit Decisioning | Rules-based decision, no manual review |
| E04: Account Management | Basic account creation and status |
| E05: Card Issuance | Virtual card only |
| E06: Transaction Authorization | Basic auth with credit check |
| E07: Transaction Posting | Simple posting, no categorization |
| E08: Statement Generation | Basic statement, no PDF |
| E09: Payment Processing | One-time ACH payment (simulated) |
| E10: Application Fraud | Simple rules + basic ML score |
| E11: Transaction Fraud | Simple rules + basic ML score |
| E12: Processor Simulation | Basic auth/settle simulation |

## Decision Rules (MVP)

- Annual income >= $25,000
- No existing account
- Fraud score < threshold
- Age >= 18

### Credit Limits (MVP)

| Income Range | Credit Limit |
|--------------|--------------|
| $25K - $50K | $1,000 |
| $50K - $100K | $3,000 |
| $100K+ | $5,000 |

## API Endpoints (MVP)

```
# Customer
POST   /api/v1/customers/register
POST   /api/v1/customers/verify-email
GET    /api/v1/customers/profile
PUT    /api/v1/customers/profile

# Application
POST   /api/v1/applications
GET    /api/v1/applications/{id}
GET    /api/v1/applications/{id}/decision

# Account
GET    /api/v1/accounts/{id}
GET    /api/v1/accounts/{id}/balance

# Card
GET    /api/v1/accounts/{id}/card
POST   /api/v1/accounts/{id}/card/reveal

# Transactions
GET    /api/v1/accounts/{id}/transactions

# Statements
GET    /api/v1/accounts/{id}/statements
GET    /api/v1/accounts/{id}/statements/{statementId}

# Payments
POST   /api/v1/accounts/{id}/payments
GET    /api/v1/accounts/{id}/payments

# Processor Simulation (Internal)
POST   /api/internal/processor/authorize
POST   /api/internal/processor/settle
```

## Database Schema (MVP)

```sql
-- Core tables needed for MVP
customers
applications
application_decisions
accounts
cards (vault schema)
transactions
transaction_holds
statements
payments
fraud_scores
```

## Infrastructure (MVP)

- Single ECS service (modular monolith)
- Separate ECS service for fraud scoring (placeholder)
- RDS PostgreSQL (single instance, multiple schemas)
- ALB for API gateway
- Basic CloudWatch logging

## MVP Phases

### Phase 1: Foundation
- Project scaffolding
- Database setup
- Authentication
- E01: Customer Onboarding

### Phase 2: Application Flow
- E02: Credit Application
- E10: Application Fraud
- E03: Credit Decisioning

### Phase 3: Account & Card
- E04: Account Management
- E05: Card Issuance

### Phase 4: Transactions
- E12: Processor Simulation
- E11: Transaction Fraud
- E06: Transaction Authorization
- E07: Transaction Posting

### Phase 5: Billing & Payment
- E08: Statement Generation
- E09: Payment Processing

### Phase 6: Integration & Polish
- End-to-end testing
- API documentation
- Basic monitoring

## Success Criteria

MVP is complete when:
1. A user can register and complete onboarding
2. A user can submit a credit application
3. Application receives automated decision
4. Approved user gets a virtual card
5. User can make simulated transactions
6. Transactions post to account
7. Monthly statement generates
8. User can make a payment
9. All flows have basic fraud checks

## Out of Scope (Post-MVP)

- Physical cards
- Multiple card products
- Interest calculation
- Fee assessment
- Disputes
- Collections
- Rewards
- Mobile app
- Card controls
- Customer support portal
- Advanced fraud ML
- Notifications
