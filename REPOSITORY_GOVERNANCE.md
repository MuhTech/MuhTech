# GitHub repository governance

Last reviewed: 2026-12-11

This document is the working inventory for the MuhTech GitHub portfolio. It separates active products from experiments and legacy code. A repository is not considered retired until its unique code, deployment dependencies, secrets, data, and history have been reviewed and a safe archive decision has been made.

## Operating standards

- Use `main` for stable, releasable code.
- Use short-lived branches named `feat/`, `fix/`, `docs/`, or `chore/`.
- Merge through pull requests after CI passes; do not push unfinished work directly to `main`.
- Keep README, setup instructions, environment-variable examples, license, security policy, and CI current.
- Never commit credentials, service-role keys, private keys, production database dumps, or real `.env` files.
- Keep active product repositories separate. Do not combine unrelated products merely to reduce repository count.
- Archive legacy repositories only after their unique functionality and operational dependencies are accounted for.

## Current repository inventory

| Repository | Portfolio role | Current direction |
|---|---|---|
| `MuhTech/Kazilink` | KaziLink Tanzania | Canonical job platform repository. Keep active. |
| `MuhTech/kazilink-connect` | Earlier KaziLink implementation | Legacy/duplicate candidate. Preserve until remaining unique features and migrations are checked. |
| `MuhTech/SOKO` | Marketplace | Keep active; CI was repaired and verified. Production marketplace work remains. |
| `MuhTech/AI-Business-OS` | AI business operating system | Keep active; repair workspace lint dependencies and frozen lockfile together. |
| `MuhTech/TradingBot` | Trading automation | Keep separate; private repository. |
| `MuhTech/muhpips` | Trading/market tooling | Keep separate pending feature-level comparison with TradingBot. |
| `MuhTech/zion-restaurant-frontend` | Client website frontend | Keep; backend is maintained separately and access is not currently available here. |
| `MuhTech/muhtechdigital` | Company website/business work | Keep; private repository. |
| `MuhTech/MuhTech` | Developer profile and portfolio index | Keep as the central public project directory. |
| `MuhTech/AI` | AI project/experiments | Inspect scope and dependencies before deciding whether to merge or retire. |
| `MuhTech/login-ui` | Authentication UI component/project | Keep as a supporting project pending dependency review. |
| `MuhTech/Bot` | X-Asena WhatsApp bot | Strongest current bot-maintenance candidate due to modular structure, docs, security guidance, tests/ops foundations. |
| `MuhTech/Whatsapp-Bot` | Arrow-MD WhatsApp bot | Separate upstream/codebase. Legacy candidate only after feature and deployment comparison. |
| `MuhTech/Whatsapp_Bot` | KHAN-MD WhatsApp bot | Separate upstream/codebase. Legacy candidate only after feature and deployment comparison. |
| `MuhTech/BYTE-MD` | BYTE-MD WhatsApp bot | Separate codebase; review usage and deployment before retirement. |
| `MuhTech/hermit-md` | WhatsApp bot project | Inspection is blocked by a GitHub repository restriction; do not alter until access is restored. |
| `MuhTech/Phoenix-MD` | WhatsApp bot project | Inspection is blocked by a GitHub repository restriction; do not alter until access is restored. |

The Foundix website is maintained separately under the `Foundix-tech` organization and is not part of this 17-repository personal-owner inventory.

## Consolidation decisions

### KaziLink

`MuhTech/Kazilink` is canonical. The privacy-first CV-to-job matching utility and its Vitest tests have been ported from `kazilink-connect` and merged into the canonical repository after CI passed. Continue checking the old repository for unique job ingestion, database migrations, integrations, and deployment workflows before archiving it.

### WhatsApp bot family

The repositories are not identical forks by name alone. `Bot` (X-Asena) currently has the clearest maintainable structure, including modular plugins, database adapters, enterprise controls, issue templates, and security documentation. Treat it as the leading candidate for future investment, not as an automatic replacement for the other bot projects. Compare command coverage, active users, upstream license obligations, session handling, hosting, and deployment secrets before any archive.

### Trading projects

Keep `TradingBot` and `muhpips` separate until strategy code, broker integrations, backtesting, and live deployment responsibilities are compared.

## Retirement checklist

Before archiving any repository:
1. Identify unique features and copy/port only what is needed into the canonical repository.
2. Preserve license notices and upstream attribution.
3. Verify deployments, scheduled jobs, webhooks, domains, and external integrations.
4. Rotate any exposed credentials; remove secrets from current files and address history exposure separately.
5. Add a clear archived/redirect notice and link to the canonical project.
6. Confirm there are no production users or data dependencies.
7. Archive only after the owner has reviewed the final retirement list.

## Known limitations and open work

- Repository deletion/archiving is not currently available through the connected GitHub actions used for this maintenance.
- `AI-Business-OS` needs a lockfile-safe dependency repair before its lint pipeline can be trusted.
- `SOKO` CI is green, but CI success does not mean marketplace production readiness.
- `Kazilink` PR #22 is pending CI/review.
