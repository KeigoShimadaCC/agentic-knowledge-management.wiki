# Cost Estimate

This page estimates the replacement cost to create the current KnowledgeOS repository from scratch. It is not an accounting record of actual historical spend. The estimate is a 2026-05-16 working-tree snapshot and should be refreshed after large phases land.

## Scope Counted

| Scope | Files | Lines | Notes |
| --- | ---: | ---: | --- |
| Frontend app | 161 | 14,278 | `apps/web/src` TypeScript/TSX/CSS and related source. |
| API service | 103 | 10,934 | `services/api/app`. |
| Worker | 14 | 1,021 | `services/worker/kos_worker`. |
| MCP server | 6 | 2,233 | `services/mcp/kos_mcp`. |
| Scripts/infra | 6 | 612 | `scripts`, `infra` source/config files. |
| Production surface | 290 | 29,078 | Frontend, API, worker, MCP, scripts, infra. |
| Tests | 65 test/spec files | 21,497 | `tests`, `services/mcp/tests`, web tests, excluding generated/temp dirs. |
| Total textual repo snapshot | 439 | 66,095 | Python/TS/TSX/MD/config/text files, excluding common generated dirs. |

The main checkout was dirty during the count, with unrelated unresolved conflicts. Treat these numbers as a current working-tree estimate, not a clean release baseline.

## Rate Assumptions

The estimate uses a loaded software-delivery rate of **$100-$175/hour**. This is higher than raw wages because it includes taxes, benefits, management overhead, equipment, meetings, review, QA, and project risk. As an external wage anchor, the BLS May 2025 OEWS table reports `Software and web developers, programmers, and testers` at mean hourly wage `$51.36` and annual mean wage `$106,830`; loaded/contract delivery rates are intentionally above wage-only cost.

## Method 1: Quantitative LOC Productivity

This method estimates hours from production source lines. It is blunt, but it is useful as a sanity check.

| Assumption | Low | Mid | High |
| --- | ---: | ---: | ---: |
| Production lines | 29,078 | 29,078 | 29,078 |
| Net delivered LOC/hour | 12 | 8 | 5 |
| Engineering hours | 2,423 | 3,635 | 5,816 |
| Cost at $100/hour | $242k | $363k | $582k |
| Cost at $175/hour | $424k | $636k | $1.02M |

Interpretation: **$350k-$1.0M** is a practical replacement range from LOC productivity alone. The low end assumes strong reuse of frameworks, AI assistance, and a senior engineer. The high end reflects slower delivery with more review and integration time.

## Method 2: Quantitative COCOMO II-Style Parametric Estimate

COCOMO II estimates effort from size in thousands of source lines of code. For this repo, the production surface is about **29 KSLOC**. A nominal COCOMO run is too conservative for a modern framework-heavy repo with AI-assisted development, so this estimate shows both calibrated and nominal ranges.

Formula used:

```text
person_months = 2.94 * EAF * KSLOC^1.0997
```

| Scenario | EAF | Person-months | Cost at $100/hour, 152h/month | Cost at $175/hour, 152h/month |
| --- | ---: | ---: | ---: | ---: |
| High reuse / AI-assisted | 0.35 | 42 | $636k | $1.11M |
| Framework-heavy normal | 0.50 | 60 | $909k | $1.59M |
| More validation/integration | 0.65 | 78 | $1.18M | $2.07M |
| Nominal COCOMO reference | 1.00 | 120 | $1.82M | $3.18M |

Interpretation: **$650k-$2.1M** is the calibrated COCOMO-style range. The nominal range is documented as an upper reference, not the recommended estimate.

## Method 3: Qualitative Bottom-Up Feature Build

This method estimates the project as a set of shipped capabilities rather than lines of code.

| Capability area | Replacement effort |
| --- | ---: |
| Local-first monorepo setup, Docker, package management, repo conventions | 1-2 person-months |
| FastAPI auth, sessions, models, migrations, service layer | 3-5 person-months |
| Object/page/source/asset/edge CRUD and soft-delete behavior | 3-5 person-months |
| Ingestion worker and extractors | 2-4 person-months |
| Search, chunks, embeddings, Qdrant integration | 2-4 person-months |
| Next.js app shell, editor, lists, graph/search/source UI | 4-7 person-months |
| Chat import and structured summary workflows | 2-4 person-months |
| Career memory, AI generators, artifacts | 2-4 person-months |
| MCP read/write tools and safety gates | 2-4 person-months |
| Test infrastructure, fixtures, E2E coverage, docs/wiki | 3-6 person-months |

Qualitative total: **24-45 person-months**, or about **$365k-$1.20M** at the loaded rate range.

## Method 4: Qualitative Market Replacement Scenarios

This method asks what kind of team would be hired to recreate the repo to the same practical state.

| Scenario | Team shape | Calendar | Cost range | Tradeoff |
| --- | --- | ---: | ---: | --- |
| AI-assisted senior solo/founder build | 1 senior full-stack engineer using existing frameworks and AI coding tools | 4-7 months | $120k-$300k | Fast and lean, but documentation, tests, design polish, and edge cases are likely thinner. |
| Small product team | 2 engineers plus fractional design/PM/QA | 5-8 months | $450k-$950k | Most realistic for recreating the repo with tests, docs, and maintainable architecture. |
| Agency/consultancy rebuild | 3-5 blended engineers/design/PM/QA with margin | 4-7 months | $750k-$1.6M | Faster coordination but higher overhead and handoff cost. |

Interpretation: **$450k-$950k** is the most realistic market replacement scenario if the goal is comparable maintainability, tests, and documentation.

## Reconciled Estimate

| View | Range |
| --- | ---: |
| Lean AI-assisted rebuild | $150k-$350k |
| Realistic replacement by a small experienced team | $450k-$950k |
| Conservative enterprise/agency or nominal parametric build | $1.0M-$2.0M+ |

Recommended planning number: **about $700k** to recreate the current repository with comparable architecture, runtime surfaces, tests, docs, and maintainability.

Use **$450k-$950k** as the working range. Use the lower lean range only if accepting founder-style shortcuts and reduced validation. Use the conservative range when budgeting for formal delivery, audits, procurement overhead, or production-hardening beyond the current repo.

## What Would Move the Estimate

| Factor | Moves cost down | Moves cost up |
| --- | --- | --- |
| Reuse | Existing code/design copied or generated from this repo | Clean-room implementation required |
| Quality bar | Prototype acceptable | Full tests, docs, migrations, accessibility, E2E, security hardening |
| AI usage | Senior engineer uses AI heavily | Manual implementation and review only |
| Deployment target | Local-only Docker appliance | Public multi-tenant SaaS with observability, billing, HA, backups |
| Team | One senior owner | Cross-functional team with PM, design, QA, DevOps |

## References

- BLS OEWS May 2025 wage table: `https://www.bls.gov/news.release/pdf/ocwage.pdf`
- COCOMO II model definition references: `https://1library.net/document/qmvro84q-cocomo-ii-model-definition-manual.html`
