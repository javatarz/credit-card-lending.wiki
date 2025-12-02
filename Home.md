# Credit Card Lending Platform

Welcome to the Credit Card Lending Platform documentation.

## Quick Links

- [[Architecture]] - System architecture and design
- [[Features]] - High-level features and epics
- [[MVP]] - MVP scope and definition
- [[Context-Documentation]] - Context system for intelligent Engineering (iE) tools

## Overview

We are building a **Credit Card Issuer System** that:
- Manages the full credit card application lifecycle
- Makes lending decisions and owns credit risk
- Integrates with an external processor for transaction handling
- Handles billing, payments, and account management
- Performs fraud detection using in-house ML

## Tech Stack

| Component | Choice |
|-----------|--------|
| Language | Java 25 LTS |
| Framework | Spring Boot 4.x |
| Database | PostgreSQL 16.x (RDS) |
| Build | Gradle 9.x (Kotlin DSL) |
| Migrations | Liquibase |
| Infrastructure | Terraform |
| Deployment | AWS ECS Fargate |

## Documentation Structure

| Type | Location | Audience |
|------|----------|----------|
| ADRs | `docs/adr/` in repo | Humans & iE tools |
| Context docs | `docs/context/` in repo | iE tools (Claude Code) |
| Design docs | This Wiki | Humans |
| API docs | Swagger (auto-generated) | Humans & iE tools |
| Epics/Stories | GitHub Issues | Humans & iE tools |

## Repository

- [GitHub Repository](https://github.com/javatarz/credit-card-lending)
- [Issues](https://github.com/javatarz/credit-card-lending/issues)
