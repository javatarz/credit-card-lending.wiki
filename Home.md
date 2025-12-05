# Credit Card Lending Platform

Welcome to the Credit Card Lending Platform documentation.

## Quick Links

- [[intelligent-Engineering]] - What is iE and how we use it (start here!)
- [[Architecture]] - System architecture and design
- [[Features]] - High-level features and epics
- [[MVP]] - MVP scope and definition
- [[Context-Documentation]] - Context system for iE tools

## Overview

This repository demonstrates **[intelligent Engineering (iE)](https://sahaj.ai/intelligent-engineering/)** practices - a framework for AI-augmented software delivery across the entire SDLC.

The **Credit Card Issuer System** serves as the learning vehicle:
- Manages the full credit card application lifecycle
- Makes lending decisions and owns credit risk
- Integrates with an external processor for transaction handling
- Handles billing, payments, and account management
- Performs fraud detection using in-house ML

See [[intelligent-Engineering]] for how we apply iE in this project.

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
