# Hi, I'm Sanchay 👋

B.Tech CSE student (3rd year) building backend systems in **Java and Spring Boot** — the kind that move money and messages reliably: payments, ledgers, webhooks, retries and reconciliation.

## Featured projects

### 💳 [SettleCore](https://github.com/sanchayjangra2002/settlecore)
Payment Processing & Reconciliation Platform — Java 21 / Spring Boot with a React dashboard.
- Merchant auth with JWT, roles and hashed API keys
- Idempotent payment creation, strict payment state machine, partial/full refunds
- Double-entry ledger (money in integer paise, never floats)
- Signed webhooks with retries and replay
- Settlement-file reconciliation against the ledger

### 🛩️ [Webhook Flight Recorder](https://github.com/sanchayjangra2002/webhook-flight-recorder)
Captures incoming webhooks and makes delivery failures debuggable — Java / Spring Boot, PostgreSQL, Flyway.
- Raw-byte event capture, saved atomically with its delivery job
- Durable job queue with `FOR UPDATE SKIP LOCKED` worker claims
- Exponential-backoff retries, per-attempt records, dashboard replay
- Duplicate-replay protection with database-enforced replay tokens

## Tech I work with

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat&logo=junit5&logoColor=white)

## Currently

- Looking for software engineering internships
- Going deeper on distributed-systems basics: idempotency, queues, exactly-once illusions
