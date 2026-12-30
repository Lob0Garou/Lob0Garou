<a href="https://yuriqueiroz.com.br">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Lob0Garou/Lob0Garou/main/dark_mode.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Lob0Garou/Lob0Garou/main/light_mode.svg" />
    <img alt="Yuri Queiroz — Harness engineering and applied security" src="https://raw.githubusercontent.com/Lob0Garou/Lob0Garou/main/light_mode.svg" width="100%" />
  </picture>
</a>

# Yuri Queiroz

**Harness engineering & applied security — agent runtimes, blind review, evidence gates. TypeScript / .NET / Python. Fortaleza.**

I build the control plane around AI agents: how they select targets, capture evidence, get independently reviewed, and stop before an unproven claim reaches a human. The same discipline — explicit state, reproducible evidence, tests that fail closed — runs through the products and back-end systems below.

My route into software came through 8+ years running high-pressure retail operations: conversion, staffing, inventory, daily targets. I am at my best turning a messy workflow into a working system and measuring the result instead of assuming it.

**Currently:** Full-Stack Software Engineer at [PageForce](https://pageforce.com.br) · back-end work under NDA (.NET 8 / EF Core / MySQL) · operating [Entrevista Mapeada](https://entrevistamapeada.com.br) in production · evolving [Escala que Converte](https://escalaqueconverte.com.br)

## Agent harness & evidence

- **[DSH-Auto-BugBounty](https://github.com/Lob0Garou/DSH-Auto-BugBounty)** — evidence-gated bug-bounty harness: target radar, autonomous hunting, A×B object-lifecycle checks, blind review and submission readiness. 119/119 tests, 3 UI plugins, CI on Windows; its submission gate stops at a human click.
- **[deep-asset-hunt](https://github.com/Lob0Garou/deep-asset-hunt)** — one-asset persistent assessment loop: sealed packets, blind dual-model review over identical bytes, and a decision engine that fails closed. 13/13 tests; measured 3 cases → 11 reviewer calls → 6 decisions → 0 advances. The invariants are the deliverable; the finding pipeline is unproven.
- **[dsh-persistent-mode](https://github.com/Lob0Garou/dsh-persistent-mode)** — multi-round execution for DSH with an operator-only verification gate, restart-safe state, read-only specialist teams, and interruptible waits. 15 tests; CI on Node 22/24, Ubuntu and Windows.
- **[dsh-hyper-browser](https://github.com/Lob0Garou/dsh-hyper-browser)** — three-tier browser routing for DSH: stealth headless CDP, live Chrome through an extension bridge, a fresh visible Chrome window, and isolated incognito contexts. Nine `hb_*` tools; 4 bridge scenarios plus 23 real-Chrome end-to-end checks.

## Security & bug bounty

The first 20-case private campaign through DSH-Auto is frozen at **2 approved packages awaiting human submission, 4 logged submissions, 14 frozen or duplicate cases, and 0 confirmed payouts** (snapshot 2026-12-29). The harness proves process discipline and evidence handling; it does not prove a bounty rate. Program names, target details, proof-of-concepts and platform receipts stay private.

## Products & back-end

### Products I build and operate

- **[Entrevista Mapeada](https://entrevistamapeada.com.br)** — B2C interview-prep product, live in production. Next.js + Turso (libSQL) + Cloudflare R2 + Resend. Payment webhook triggers an automated document-generation pipeline (LLM with output validation) feeding a customer delivery portal.
- **Escala que Converte** — retail scheduling intelligence: parses store sales and staffing spreadsheets, scores coverage in 15-minute slots, and optimizes schedules against each seller's conversion curve. React + Node. Used across 40+ stores, with a historical observed gain of +0.86 percentage point in conversion in the analyzed context. ([case](https://yuriqueiroz.com.br/projetos/escala-que-converte))
- **[PageForce](https://pageforce.com.br)** — websites and growth systems for local businesses. Vite/React/Tailwind/GSAP landing pages, Next.js client portal, n8n automations, and an internal pipeline built on the Claude Agent SDK — with tool whitelists, structured logs and human review on everything that reaches a client.

### Public code

- **[code-replay](https://github.com/Lob0Garou/code-replay)** — auditable replay of code changes with guided narrative and diffs.
- **[relayforge](https://github.com/Lob0Garou/relayforge)** — reliable webhook delivery and replay platform built with .NET 8 and React.
- **[retail-orders-api](https://github.com/Lob0Garou/retail-orders-api)** — production-grade .NET 8 reference API: retail orders and stock with exact-cent installment math, no-oversell optimistic concurrency, a strict order state machine, property-based tests (xUnit + FsCheck) and Testcontainers integration tests against real MySQL.
- **[sales-performance-calendar](https://github.com/Lob0Garou/sales-performance-calendar)** — splits a monthly sales target across days via weekday weights and commercial-date boosts. Largest-remainder allocation: daily targets sum to the monthly target exactly, enforced by a 300-case randomized test. Vanilla JS, zero dependencies, `node --test`. ([live demo](https://lob0garou.github.io/sales-performance-calendar/))
- **[pageforce-seo-cro-checklist](https://github.com/Lob0Garou/pageforce-seo-cro-checklist)** — interactive SEO/CRO audit checklist with live scoring. Single-file vanilla HTML/CSS/JS, zero dependencies, no build step, deployed via GitHub Pages. ([live demo](https://lob0garou.github.io/pageforce-seo-cro-checklist/))

### Private client work

Client repos are private and names are withheld by agreement. I'm happy to walk through architecture and sanitized code in a call.

- **Back-end module for a platform in a regulated market** (Brazil, under NDA) — .NET 8, EF Core, MySQL. Spec-driven implementation with risk-tiered review and property-based tests (xUnit + FsCheck). The same conventions, in the open: [retail-orders-api](https://github.com/Lob0Garou/retail-orders-api).
- **Logistics & inventory analytics dashboard** (national retail chain) — turns ERP and spreadsheet exports into replenishment and transfer decisions by crossing stock coverage and logistics flow with each category's share of revenue. React, Recharts, CSV/spreadsheet parsing. Built and evolved across multiple store operations.
- **Sales performance calendar** (retail leadership) — generates a month view that distributes the sales target across days using the store's historical sales curve and commercial dates, then tracks target vs. actual per day. Rebuilt generic in public: [code](https://github.com/Lob0Garou/sales-performance-calendar) · [live demo](https://lob0garou.github.io/sales-performance-calendar/).
- **Marketplace MVP for a gaming startup** — Next.js, TypeScript, mock-first architecture designed to swap in the real backend without UI rewrites. Typed end to end, green build.
- **Desktop automation assistant** — Python, Tesseract OCR, keyboard/mouse control with failsafe hotkeys and per-machine calibration config.
- **Data pipeline for a sports-analytics spreadsheet product** — Google Apps Script importing CSV exports from Drive into structured analysis tabs, safe to re-run.

Most of my work is client delivery, so it stays in private repositories on purpose. This profile shows enough to evaluate how I build; the rest I show on request.

## Stack

- **Harness & review:** custom Node.js CLIs, `node:sqlite`, SHA-256 sealed packets, blind dual-model review, evidence gates, Windows CI
- **Languages:** TypeScript/JavaScript, C#, Python, SQL
- **Frontend:** React, Next.js, Vite, Tailwind, GSAP, Recharts
- **Backend:** Node.js, .NET 8 / EF Core, REST APIs, webhooks
- **Data:** PostgreSQL, MySQL, SQLite, Turso/libSQL, Supabase, spreadsheet/CSV/PDF parsing
- **Testing:** xUnit, FsCheck (property-based), Playwright
- **Infra:** Vercel, Cloudflare R2, GitHub Pages, CI on GitHub
- **AI tooling:** LLM APIs and agent pipelines (Claude Agent SDK) treated as engineering components — logged, sandboxed, human-reviewed — never as a black box owning business rules

## Open for work

Freelance and contract. Best fit:

- Agent harness and evaluation infrastructure — evidence pipelines, blind review, fail-closed gates
- Security workflow automation and reporting
- Web apps and MVPs (Next.js/React or .NET)
- Automation of real business processes — data pipelines, integrations, bots
- Dashboards and internal tools over messy operational data
- Conversion-focused websites and landing pages

Contact: [yuriqueiroz.com.br](https://yuriqueiroz.com.br)
