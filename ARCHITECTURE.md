# Architecture Specification: oenexa-validator

> **Domain:** Blockchain/L1  
> **Status:** APPROVED & ACTIVE  
> **Classification:** Enterprise Architecture Baseline  

## 1. Domain Purpose & Responsibilities
Proof-of-Stake / Proof-of-Authority validator daemon responsible for signing blocks and producing consensus

## 2. Architectural Boundaries & Invariants
- **Single Responsibility:** oenexa-validator manages exclusively its bounded context.
- **Data Sovereignty:** Exclusively owns its datastore (db_oenexa_validator). Zero cross-service database access.
- **Inter-service Communication:** Strictly via REST/gRPC synchronous APIs or CloudEvents asynchronous message bus.
- **Secret Management:** Dynamically fetched via Vault; zero static credentials.

## 3. Component Architecture & Data Flow
```mermaid
flowchart LR
    Client["Client / API Gateway"] -->|"REST / gRPC"| Service["oenexa-validator"]
    Service -->|"Read/Write"| DB[("Private Datastore")]
    Service -->|"CloudEvents"| Kafka["Kafka / NATS Event Bus"]
```
