# Architecture Overview

## System Context

We are building a **Credit Card Issuer System** that:
- Manages the full credit card application lifecycle
- Makes lending decisions and owns credit risk
- Integrates with an external processor for transaction handling
- Handles billing, payments, and account management
- Performs fraud detection using in-house ML

## Architecture Decision Records

Key architectural decisions are documented as ADRs in the repository:

| ADR | Title | Summary |
|-----|-------|---------|
| [ADR-001](https://github.com/javatarz/credit-card-lending/blob/main/docs/adr/ADR-001-modular-monolith.md) | Modular Monolith | Start with modular monolith, extractable boundaries |
| [ADR-002](https://github.com/javatarz/credit-card-lending/blob/main/docs/adr/ADR-002-data-isolation.md) | Data Isolation | Separate PostgreSQL schemas for PCI compliance |
| [ADR-003](https://github.com/javatarz/credit-card-lending/blob/main/docs/adr/ADR-003-technology-stack.md) | Technology Stack | Java 25 LTS, Spring Boot 4.x, PostgreSQL 16, Terraform |
| [ADR-004](https://github.com/javatarz/credit-card-lending/blob/main/docs/adr/ADR-004-fraud-module-extraction.md) | Fraud Module | Separate deployment for ML model serving |
| [ADR-005](https://github.com/javatarz/credit-card-lending/blob/main/docs/adr/ADR-005-processor-simulation.md) | Processor Simulation | Mock processor for Visa/MC behavior |
| [ADR-006](https://github.com/javatarz/credit-card-lending/blob/main/docs/adr/ADR-006-event-driven-communication.md) | Event Communication | Spring events internally, broker later |

## Module Structure

```
credit-card-platform/
├── modules/
│   ├── customer/          # Customer identity & profile
│   ├── application/       # Credit application processing
│   ├── decisioning/       # Credit decision engine
│   ├── account/           # Account & card management
│   ├── transaction/       # Transaction processing
│   ├── billing/           # Statements & billing
│   ├── payment/           # Payment processing
│   ├── fraud/             # Fraud detection (extractable)
│   ├── support/           # Customer support
│   └── processor-sim/     # Processor simulation
├── shared/
│   ├── kernel/            # Shared domain primitives
│   ├── infrastructure/    # Cross-cutting concerns
│   └── events/            # Internal event definitions
└── platform/
    └── api-gateway/       # API entry point
```

## System Architecture Diagram

```mermaid
flowchart TB
    subgraph "API Layer"
        GW[API Gateway]
    end

    subgraph "Feature Modules"
        CUST[Customer]
        APP[Application]
        DEC[Decisioning]
        ACCT[Account]
        TXN[Transaction]
        BILL[Billing]
        PAY[Payment]
    end

    subgraph "Extractable Services"
        FRAUD[Fraud Service]
        PROC[Processor Sim]
    end

    subgraph "External Systems"
        CB[Credit Bureau]
        NETWORK[Card Network]
    end

    subgraph "Data Layer"
        DB[(PostgreSQL)]
    end

    GW --> CUST & APP & ACCT & TXN & BILL & PAY
    APP --> DEC
    APP & TXN --> FRAUD
    DEC --> CB
    TXN --> PROC
    PROC --> NETWORK
    CUST & APP & ACCT & TXN & BILL & PAY --> DB
    FRAUD --> DB
```

## Transaction Authorization Flow

```mermaid
sequenceDiagram
    participant N as Card Network
    participant P as Processor Sim
    participant T as Transaction Module
    participant F as Fraud Service
    participant A as Account Module
    participant DB as Database

    N->>P: Authorization Request
    P->>T: Forward Auth Request
    T->>F: Get Fraud Score
    F-->>T: Score + Recommendation
    T->>A: Check Available Credit
    A->>DB: Query Balance
    DB-->>A: Current Balance
    A-->>T: Credit Available/Denied
    T-->>P: Approve/Decline
    P-->>N: Authorization Response
```

## Data Architecture

```
Database: credit_card_platform
├── schema: customer        # Customer PII
├── schema: application     # Application data
├── schema: account         # Account data
├── schema: card_vault      # PCI-sensitive card data (isolated)
├── schema: transaction     # Transaction records
├── schema: billing         # Billing & statements
├── schema: payment         # Payment records
├── schema: fraud           # Fraud scores & decisions
├── schema: support         # Support cases
└── schema: audit           # Immutable audit logs
```

## Non-Functional Requirements

### Performance Targets

| Metric | Target |
|--------|--------|
| New applications/day | 1,000 |
| Active cardholders | 1,000,000 |
| Transaction throughput | 500 RPS |
| Authorization latency | < 100ms p99 |
| API response time | < 200ms p95 |

### Compliance Requirements

- **PCI-DSS**: Level 1 compliance for card data handling
- **KYC/AML**: Identity verification and suspicious activity monitoring
- **Fair Lending**: ECOA/FCRA compliance for credit decisions
- **Data Retention**: 7-year retention for financial records

### Availability

- Target: 99.9% uptime
- RTO: 4 hours
- RPO: 1 hour

## Infrastructure Overview

```
┌─────────────────────────────────────────────────────────────┐
│                         AWS Cloud                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    VPC                               │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │ Public      │  │ Private     │  │ Database    │  │   │
│  │  │ Subnet      │  │ Subnet      │  │ Subnet      │  │   │
│  │  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │  │   │
│  │  │ │   ALB   │ │  │ │ECS Tasks│ │  │ │   RDS   │ │  │   │
│  │  │ └─────────┘ │  │ └─────────┘ │  │ │PostgreSQL│ │  │   │
│  │  └─────────────┘  └─────────────┘  │ └─────────┘ │  │   │
│  │                                     └─────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Open Questions

1. **Message Broker Selection**: When we need async processing at scale, Kafka vs SQS?
2. **Secrets Management**: AWS Secrets Manager vs HashiCorp Vault?
3. **Observability Stack**: CloudWatch vs Datadog vs Grafana?

These will be decided as we progress beyond MVP.
