# ledgeway-architecture

Proposed AWS architecture for the [Ledgeway](https://github.com/CloudPros-Org) fintech platform: a Week 10 DevOps Bootcamp deliverable.

This repository does not deploy anything. It documents the AWS architecture I would use to run Ledgeway's existing microservices (web app, API gateway, auth, customer/KYC, wallet-ledger, transfer orchestration, notifications, and operations/audit) in production.

## Architecture Diagram

![Ledgeway AWS architecture diagram](diagrams/ledgeway-aws-architecture.png)

## Contents

```
ledgeway-architecture/
├── docs/
│   └── ledgeway-aws-architecture.md
└── diagrams/
    └── ledgeway-aws-architecture.png
```

- [`docs/ledgeway-aws-architecture.md`](docs/ledgeway-aws-architecture.md): platform overview, functional and non-functional requirements, back-of-the-envelope sizing calculations, the proposed AWS architecture and rationale, and the assumptions/trade-offs behind it.
- [`diagrams/ledgeway-aws-architecture.png`](diagrams/ledgeway-aws-architecture.png): the architecture diagram, showing public/private network boundaries, all 8 services, data stores, and request/communication paths.

## Summary

Ledgeway is a gateway-first platform: a public ALB routes browser traffic to a web app and API gateway, the gateway fans authenticated requests into six private domain services, PostgreSQL (RDS, schema-per-service) holds durable business state, Redis (ElastiCache) backs sessions and async queues, S3 holds KYC artifacts, and notifications can optionally move through SQS. wallet-ledger-service is the source of truth for financial state. Compute runs on ECS Fargate rather than EKS, chosen for the platform's current traffic scale and service count. Full reasoning is in the docs file above.
