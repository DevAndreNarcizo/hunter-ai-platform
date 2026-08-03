# HunterAI Platform

[English](README.md) | [Português](README.pt-BR.md)

B2B lead acquisition, qualification and outreach platform designed as an evolvable SaaS architecture.

> This public repository is a sanitized engineering case study. Operational configuration,
> customer data and the complete private implementation are intentionally excluded.

## Product scope

- Lead capture and qualification
- Configurable scoring rules
- Assisted message generation
- Outreach governance and anti-spam throttling
- Initial CRM dashboard and conversion landing page
- Product and campaign organization
- Auditable lead origin and consent tracking

## Technology stack

| Component | Technologies |
|---|---|
| Web | Next.js, React, TypeScript |
| API | Node.js, TypeScript |
| Qualification worker | Python, FastAPI |
| Data | PostgreSQL |
| Async processing | Redis, BullMQ-compatible design |
| Infrastructure | Docker Compose |

## Architecture

```mermaid
flowchart LR
    Landing["Next.js Landing Page"] --> API["Node.js API"]
    Dashboard["CRM Dashboard"] --> API
    API --> DB["PostgreSQL"]
    API --> Queue["Redis / Job Queue"]
    Queue --> Worker["Python / FastAPI Worker"]
    Worker --> Scoring["Lead Scoring"]
    Worker --> Messaging["Assisted Messaging"]
```

## Domain boundaries

- **Leads:** identity, source, consent, status and qualification
- **Products:** offers and value propositions used during qualification
- **Outreach:** channel, message, throttling and delivery state
- **Qualification:** enrichment, deterministic scoring and assisted text generation

The boundaries allow the initial modular monolith to evolve into independent services only where
operational scale justifies the additional complexity.

## Engineering decisions

- TypeScript contracts shared between web and API layers
- Python worker isolated for enrichment and qualification workloads
- Queue-oriented design for retryable and rate-limited processing
- PostgreSQL as the source of truth and Redis for transient workloads
- Gradual multi-tenant evolution instead of premature service fragmentation
- Explicit consent and origin tracking to support privacy and outreach compliance
- Manual approval points for sensitive outbound communication

## Evolution roadmap

1. Lead capture, scoring and initial CRM workflow
2. Persistent queues, authentication and operational metrics
3. Multi-tenant isolation, billing and configurable product modules
4. Observability, provider failover and workload-based scaling

## What this project demonstrates

This case study demonstrates system decomposition, SaaS evolution planning, asynchronous workflows,
polyglot service design, compliance-aware product decisions and pragmatic scalability.

## Author

André Narcizo — [GitHub](https://github.com/DevAndreNarcizo) ·
[LinkedIn](https://linkedin.com/in/andrenarcizo)
