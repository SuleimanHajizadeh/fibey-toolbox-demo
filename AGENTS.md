---
title: "AGENTS.md — Fibey Toolbox Demo LLM Wiki Schema"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, fibey, foundry, mcp, azure]
created: 2026-12-20
updated: 2026-12-20
---

# AGENTS.md — LLM Wiki Schema (`SuleimanHajizadeh/fibey-toolbox-demo`)

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English — Karpathy LLM Wiki Schema & Agent Rules

This repository implements **Fibey Field Ops**, a protected, synthetic-data sample demonstrating **Microsoft Foundry Hosted Agents** (Responses `2.0.0`, `gpt-5.4-mini`) with **Model Context Protocol (MCP)** via **Foundry Toolbox**, five supporting Azure Container Apps, Azure AI Search knowledge retrieval, and Bicep/azd deployment. The `wiki/` directory implements the three-layer **Karpathy LLM Wiki Architecture**.

### 1. Three-Layer Architecture
1. **Layer 1 — Raw Sources (`../src/`, `../services/`, `../ui/`, `../infra/`, `../scripts/`, `../tests/`, `../docs/`, `../azure.yaml`):** Immutable repository sources. Agents MUST NOT modify existing code, Bicep, scripts, tests, or `.agent_configs/` during wiki maintenance. Cataloged in [wiki/raw/README.md](wiki/raw/README.md).
2. **Layer 2 — The Wiki (`wiki/`):** Bilingual (EN + AZ), cross-linked knowledge base:
   - [wiki/index.md](wiki/index.md) — Master catalog of all wiki pages and repository Markdown docs.
   - [wiki/overview.md](wiki/overview.md) — Architecture summary, stack, services, and local/cloud workflows.
   - [wiki/log.md](wiki/log.md) — Append-only chronological audit trail.
   - `wiki/entities/*.md` — Hosted agent & skills, FastAPI SSE gateway & React UI, operational microservices & KB, and Azure Bicep/azd deployment layer.
   - `wiki/concepts/*.md` — Foundry Toolbox & MCP protocol, identity/access boundaries, and SSE streaming/session state.
   - `wiki/syntheses/*.md` — Execution mode comparisons (`hosted` vs. `local` vs. `containerapp`) and demo-vs-production readiness boundaries.
3. **Layer 3 — The Schema (`AGENTS.md`, `CLAUDE.md`):** Rules for Ingest, Query, Lint, YAML frontmatter, bilingual EN+AZ parity, and relative Obsidian linking.

### 2. Three Core Operations
- **Ingest:** Inspect changed files under `src/`, `services/`, `ui/`, `infra/`, `scripts/`, `docs/`, or `azure.yaml`; extract only verified symbols, ports, API versions, and security boundaries; update `wiki/entities/`, `wiki/concepts/`, `wiki/syntheses/`, `wiki/raw/README.md`, and `wiki/index.md`; append `## [YYYY-MM-DD] ingest | ...` to `wiki/log.md`.
- **Query:** Traverse `wiki/index.md` -> `wiki/overview.md` -> specific pages, cross-checking claims against `azure.yaml`, `src/fibey/`, `infra/`, and `docs/`. Never claim multi-agent coordination, durable storage, or enforced write approvals are deployed when the repo explicitly marks them as non-deployed/gaps.
- **Lint:** Validate YAML frontmatter, EN+AZ bilingual completeness, relative Markdown links, zero orphan pages, and strict consistency with `azure.yaml` and `docs/architecture.md`. Log results under `## [YYYY-MM-DD] lint | ...` in `wiki/log.md`.

### 3. Mandatory Conventions
- **Bilingual Parity (EN + AZ):** Every wiki file MUST include full English (`🇬🇧 English`) and Azerbaijani (`🇦🇿 Azərbaycan dili`) sections.
- **YAML Frontmatter:** Every wiki `.md` file MUST include `title`, `repo: "SuleimanHajizadeh/fibey-toolbox-demo"`, `organization: "SuleimanHajizadeh"`, `type`, `languages: [en, az]`, `tags`, `created`, and `updated`.
- **Relative Links & Graph Hygiene:** Use `[Label](relative/path.md)` links only; connect every page in `wiki/index.md` and across related domain pages.

---

## 🇦🇿 Azərbaycan dili — Karpathy LLM Wiki Sxemi və Agent Qaydaları

Bu repozitoriya **Microsoft Foundry Hosted Agents** (Responses `2.0.0`, `gpt-5.4-mini`) və **Foundry Toolbox** üzərindən **Model Context Protocol (MCP)** nümayişini təqdim edən **Fibey Field Ops** sintetik sahə-əməliyyatları köməkçisini, beş Azure Container Apps xidmətini, Azure AI Search bilik bazasını və Bicep/azd infrastrukturunu ehtiva edir. `wiki/` qovluğu üçqatlı **Karpathy LLM Wiki Arxitekturasını** tətbiq edir.

### 1. Üçqatlı Arxitektura
1. **Qat 1 — Xam Mənbələr (`../src/`, `../services/`, `../ui/`, `../infra/`, `../scripts/`, `../tests/`, `../docs/`, `../azure.yaml`):** Dəyişməz ilkin fayllar. Agentlər wiki baxımı zamanı mövcud kodlara, Bicep şablonlarına, skriptlərə və testlərə toxunmamalıdır. Kataloq: [wiki/raw/README.md](wiki/raw/README.md).
2. **Qat 2 — Wiki (`wiki/`):** İkidilli (EN + AZ) və çarpaz əlaqəli bilik qatı:
   - [wiki/index.md](wiki/index.md) — Bütün wiki səhifələrinin və repo `.md` sənədlərinin baş kataloqu.
   - [wiki/overview.md](wiki/overview.md) — Arxitektura icmalı, texnoloji stek, xidmətlər və işəsalma.
   - [wiki/log.md](wiki/log.md) — Yalnız əlavə edilən xronoloji jurnal.
   - `wiki/entities/*.md`, `wiki/concepts/*.md`, `wiki/syntheses/*.md` — Varlıqlar, anlayışlar və arxitektura sintezləri.
3. **Qat 3 — Sxem (`AGENTS.md`, `CLAUDE.md`):** Ingest, Query, Lint əməliyyatlarını, YAML frontmatter və ikidilli EN+AZ qaydalarını müəyyən edir.

### 2. Üç Əsas Əməliyyat
- **Ingest:** Dəyişmiş mənbə fayllarını oxuyun, təsdiqlənmiş simvolları, portları, API versiyalarını və təhlükəsizlik sərhədlərini çıxarın, wiki səhifələrini yeniləyin və `wiki/log.md`-yə `## [YYYY-MM-DD] ingest | ...` yazın.
- **Query:** `wiki/index.md` -> `wiki/overview.md` -> uyğun səhifələr üzrə cavab verin; faktları `azure.yaml`, `src/fibey/`, `infra/` və `docs/` ilə təsdiqləyin. Yerləşdirilməmiş funksiyaları (çox-agentli koordinasiya, davamlı verilənlər bazası, təsdiq iş axını) mövcud kimi təqdim etməyin.
- **Lint:** YAML frontmatter, EN+AZ tamlığı, nisbi keçidlər, sıfır yetim səhifə və `azure.yaml`/`docs/architecture.md` uyğunluğunu yoxlayın; nəticəni `wiki/log.md`-yə `## [YYYY-MM-DD] lint | ...` kimi əlavə edin.
