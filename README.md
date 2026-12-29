# Payment Quality Platform

An end-to-end Quality Engineering and SDET portfolio monorepo focused on financial correctness, payment gateway reliability, and cloud-native test automation.

## Domain Focus
- **Payment Flows:** Authorization, capture, refunds, network tokenization (TMS), and 3D Secure (3DS) challenge/frictionless flows.
- **Financial Correctness:** Integer-based minor-unit arithmetic (zero floating-point drift), idempotency key enforcement, and concurrency/race-condition testing.
- **Security & Compliance:** PCI DSS v4.0.1 hygiene (no PAN/CVV logging, secret scanning, strict environment isolation).

## Tech Stack
- **Language & Runtime:** TypeScript, Node.js (Active LTS)
- **Test Automation:** Playwright (API & E2E), k6 (Performance & Load)
- **Data & Infrastructure:** PostgreSQL, Docker, AWS, Terraform
- **CI/CD:** GitHub Actions

## Repository Structure
```text
payment-quality-platform/
├── apps/
│   ├── payment-api/        # Mock payment gateway & ledger service
│   ├── e2e-playwright/     # API contract & browser E2E test suites
│   └── perf-k6/            # Load, stress, and idempotency concurrency scripts
├── packages/
│   └── shared-types/       # Shared TypeScript domain models & contracts
├── infra/                  # Docker & Terraform IaC definitions
├── .github/workflows/      # CI/CD quality gates
└── STATE.md                # Milestone tracker and session handoff log