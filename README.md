# Contract Intelligence Platform

A purpose-built platform for managing a business's entire contract estate. Where a document extractor is a tool you use once per document, the Contract Intelligence Platform is a system a business lives inside continuously.

---

## What It Does

- Accepts PDF contract uploads and extracts structured data using Claude — parties, dates, liability caps, auto-renewal clauses, termination rights, and risk flags
- Presents extractions for human review side by side with the original document
- Stores confirmed contracts in a persistent library backed by PostgreSQL
- Allows the library to be browsed, filtered, and searched
- Monitors contracts continuously and raises proactive alerts — expiring contracts, approaching auto-renewals, unusual liability caps, and missing clauses
- Phase 2: natural language querying across the entire contract library using semantic search powered by ChromaDB

---

## Why I Built This

Businesses lose money on contracts. Renewal dates get missed, auto-renewal clauses trigger unnoticed, liability exposure goes untracked, and legal obligations get forgotten. The problem is not that contracts are hard to read — it is that nobody has a system for monitoring them at scale.

This platform is designed to solve that. The value compounds over time: the more contracts a client adds, the more useful and indispensable the platform becomes. It is built from the start to support a retainer commercial model.

The core extraction engine — PDF processing, LLM extraction, and human-in-the-loop review — is taken directly from the [Document Extractor](https://github.com/jack-topping/document-extraction). The Contract Intelligence Platform adds the library, the monitoring, the alerts, the persistent storage, and the semantic search layer on top.

---

## Design Principles

**Persistent contract library** — every confirmed contract is stored and queryable. The system builds institutional memory over time rather than treating each document as a one-off event.

**Proactive monitoring** — the platform does not wait for users to ask questions. It watches the contract library continuously and surfaces what matters before it becomes a problem.

**Human in the loop** — extracted data is always reviewed against the original document before being committed to the library. The system surfaces what it found; a human confirms it.

**Compounding value** — the platform is designed as a SaaS product a business subscribes to and uses every day. A single contract extraction has limited value. A monitored, searchable library of 500 contracts is a business asset.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python) |
| Frontend | React |
| LLM | Claude (Anthropic API) |
| PDF Processing | pdfplumber |
| Database | PostgreSQL |
| Semantic Search (Phase 2) | ChromaDB |
| Containerisation | Docker |
| Deployment | Railway (configured) |
| CI/CD | GitHub Actions |

---

## Architecture Overview

```
PDF Upload (React)
      ↓
FastAPI Backend
      ↓
pdfplumber → Raw Text Extraction
      ↓
Claude API → Structured Contract Extraction
(parties, dates, liability caps, auto-renewals, termination rights, risk flags)
      ↓
Human Review Interface — side by side with original document (React)
      ↓
Confirmed Contract → PostgreSQL Library
      ↓
Continuous Monitoring → Proactive Alerts
      ↓
Phase 2: ChromaDB → Natural Language Querying
```

---

## Extracted Contract Fields

| Field | Description |
|---|---|
| Parties | Contracting entities |
| Effective Date | Contract start date |
| Expiry Date | Contract end date |
| Auto-Renewal Clause | Whether auto-renewal is present and on what terms |
| Termination Rights | Conditions under which either party may terminate |
| Liability Cap | Maximum liability exposure |
| Risk Flags | Unusual clauses or missing standard protections |

---

## Monitoring and Alerts

The platform monitors the contract library continuously and raises alerts for:

- Contracts approaching expiry
- Auto-renewal windows opening
- Liability caps outside normal ranges
- Missing clauses expected for a given contract type

---

## Project Status

Phase 1 is fully built and running locally. Configured for deployment on Railway with a CI/CD pipeline via GitHub Actions.

Phase 2 (ChromaDB semantic search) is on the roadmap as the next major iteration.

---

## Repository

The source code for this project is kept private for client confidentiality reasons. This README documents the project for portfolio purposes.

For questions or a walkthrough, feel free to reach out via [LinkedIn](https://www.linkedin.com/in/jacktopping) or [jacktopping56@gmail.com](mailto:jacktopping56@gmail.com).
