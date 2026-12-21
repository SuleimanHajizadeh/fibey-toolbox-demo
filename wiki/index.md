---
title: "Fibey Toolbox Demo — LLM Wiki Index"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: index
languages: [en, az]
tags: [llm-wiki, index, fibey, foundry, mcp, azure]
created: 2026-12-20
updated: 2026-12-20
---

# Fibey Toolbox Demo — LLM Wiki Index / LLM Wiki İndeksi

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English — Master Knowledge Catalog

Welcome to the bilingual LLM Wiki for **`SuleimanHajizadeh/fibey-toolbox-demo`** (**Fibey Field Ops**: Microsoft Foundry Hosted Agents, Foundry Toolbox MCP, Azure Container Apps, and Azure AI Search). All entries are grounded directly in repository source files.

### Layer 3 — Schema & Governance
- [AGENTS.md](../AGENTS.md) — Three-layer Karpathy LLM Wiki schema, Ingest/Query/Lint rules, bilingual & linking conventions.
- [CLAUDE.md](../CLAUDE.md) — Agent operational instructions and security/grounding boundaries.

### Layer 2 — Wiki Core
- [Project Overview](overview.md) — Solution overview, 5 ACA apps + 1 hosted agent topology, stack, and local/cloud usage.
- [Chronological Log](log.md) — Append-only ingest and lint history.
- [Raw Sources Catalog](raw/README.md) — Complete inventory of immutable source, infra, script, test, and doc files.

### Entities (`entities/`)
- [Hosted Agent & Five Instruction Skills](entities/hosted-agent-and-skills.md) — `hosted.py`, `agent.py`, `main.py`, `service.py`, `mcp_skills_source.py`, `FibeySkillsSource`, `.agent_configs/baseline/`, and the 5 skills under `src/fibey/agent/skills/`.
- [FastAPI SSE Gateway & React Web UI](entities/gateway-and-web-ui.md) — `src/fibey/gateway/api_server.py` (`local`/`hosted`/`containerapp`), SSE framing, and the React/Vite/Tailwind `ui/` (`App.tsx`, `ActivitySidebar.tsx`, `useChat.ts`, `nginx.conf`).
- [Operational Microservices & Foundry IQ Knowledge Base](entities/operational-services-and-kb.md) — `services/inventory-mcp/server.py` (`8001`), `services/work-orders-api/server.py` (`8002`), `services/status-dashboard/` (`8003`), and `services/foundry-iq-docs/` (8 fiber-ops docs).
- [Azure Bicep, `azure.yaml` & Deployment Scripts](entities/azure-bicep-and-deployment.md) — `azure.yaml`, `infra/` & `infra/foundry/`, PowerShell setup scripts, verification scripts, and `tests/test_*.py`.

### Concepts (`concepts/`)
- [Foundry Toolbox & Model Context Protocol (MCP)](concepts/foundry-toolbox-and-mcp.md) — `fibey-toolbox` (`v1`), 11 direct operational tools vs. `tool_search`/`call_tool`, `query_variants` KB schema, and Search `2026-04-01` vs. `2026-08-01-preview` contracts.
- [Identity, RBAC & Access Boundaries](concepts/identity-and-access-boundaries.md) — Entra ID allowlist, internal vs. external ACA ingress, `x-api-key` Foundry connections, managed identities (`AcrPull`, Azure AI User, Search Index Data Reader), and disabled local keys.
- [SSE Streaming & Dual Session State](concepts/sse-streaming-and-session-state.md) — `delta`/`activity`/`citation`/`error`/`done` SSE frames, `agent_session_id` vs. `previous_response_id`, `store: true` vs. `store: false`, and in-memory reset semantics.

### Syntheses (`syntheses/`)
- [Hosted vs. Local vs. ContainerApp Execution Modes](syntheses/hosted-vs-local-execution-modes.md) — Architectural comparison of `AGENT_MODE=hosted`, `AGENT_MODE=local`, and `AGENT_MODE=containerapp` across auth, skills, history, and telemetry.
- [Demo Boundaries & Production Readiness Gaps](syntheses/demo-boundaries-and-production-readiness.md) — What Fibey demonstrates end-to-end versus explicit non-production gaps (in-memory state, single replica, unapproved writes, preview APIs, extension-only multi-agent design).

### Layer 1 — Existing Repository Markdown Documents
- [README.md](../README.md) · [Deployment Guide](../deployment_guide.md) · [Engineering Architecture](../docs/architecture.md) · [Toolbox Integration](../docs/toolbox-integration.md) · [Local Development](../docs/local-development.md) · [Session Overview](../docs/session-overview.md) · [Technical Blog](../docs/blog/fibey-hosted-agents-mcp.md) · [Foundry IQ Docs README](../services/foundry-iq-docs/README.md) · [Infra Agent README](../infra-agent/README.md) · [Copilot Instructions](../.github/copilot-instructions.md)

---

## 🇦🇿 Azərbaycan dili — Baş Bilik Kataloqu

**`SuleimanHajizadeh/fibey-toolbox-demo`** (**Fibey Field Ops**: Microsoft Foundry Hosted Agents, Foundry Toolbox MCP, Azure Container Apps və Azure AI Search) üçün ikidilli LLM Wiki-yə xoş gəlmisiniz. Bütün məqalələr birbaşa repozitoriyadakı mənbə fayllarına əsaslanır.

### Qat 3 — Sxem və İdarəetmə
- [AGENTS.md](../AGENTS.md) — Üçqatlı Karpathy LLM Wiki sxemi, Ingest/Query/Lint qaydaları, ikidilli və keçid standartları.
- [CLAUDE.md](../CLAUDE.md) — Agent əməliyyat təlimatları və təhlükəsizlik/əsaslılıq sərhədləri.

### Qat 2 — Wiki Özəyi
- [Layihə İcmalı](overview.md) — Həll icmalı, 5 ACA tətbiqi + 1 hosted agent topologiyası, texnoloji stek və lokal/bulud işəsalma.
- [Xronoloji Jurnal](log.md) — Yalnız əlavə edilən daxiletmə və yoxlama tarixçəsi.
- [Xam Mənbələr Kataloqu](raw/README.md) — Mənbə kodu, Bicep, skriptlər, testlər və sənədlərin tam siyahısı.

### Varlıqlar (`entities/`)
- [Hosted Agent və Beş Təlimat Bacarığı (Skills)](entities/hosted-agent-and-skills.md) — `hosted.py`, `agent.py`, `main.py`, `service.py`, `mcp_skills_source.py`, `FibeySkillsSource`, `.agent_configs/baseline/` və `src/fibey/agent/skills/` altındakı 5 bacarıq.
- [FastAPI SSE Gateway və React Veb UI](entities/gateway-and-web-ui.md) — `src/fibey/gateway/api_server.py` (`local`/`hosted`/`containerapp`), SSE axını və React/Vite/Tailwind `ui/` (`App.tsx`, `ActivitySidebar.tsx`, `useChat.ts`, `nginx.conf`).
- [Əməliyyat Mikroservisləri və Foundry IQ Bilik Bazası](entities/operational-services-and-kb.md) — `services/inventory-mcp/server.py` (`8001`), `services/work-orders-api/server.py` (`8002`), `services/status-dashboard/` (`8003`) və `services/foundry-iq-docs/` (8 fiber sənədi).
- [Azure Bicep, `azure.yaml` və Yerləşdirmə Skriptləri](entities/azure-bicep-and-deployment.md) — `azure.yaml`, `infra/` və `infra/foundry/`, PowerShell quraşdırma skriptləri, yoxlama skriptləri və `tests/test_*.py`.

### Anlayışlar (`concepts/`)
- [Foundry Toolbox və Model Context Protocol (MCP)](concepts/foundry-toolbox-and-mcp.md) — `fibey-toolbox` (`v1`), 11 birbaşa əməliyyat aləti və `tool_search`/`call_tool`, `query_variants` KB sxemi, Search `2026-04-01` vs. `2026-08-01-preview`.
- [Kimlik, RBAC və Giriş Sərhədləri](concepts/identity-and-access-boundaries.md) — Entra ID icazə siyahısı, daxili vs. xarici ACA ingress, `x-api-key` Foundry bağlantıları, idarə olunan kimliklər (`AcrPull`, Azure AI User, Search Index Data Reader) və söndürülmüş lokal açarlar.
- [SSE Axını və İkili Sessiya Vəziyyəti](concepts/sse-streaming-and-session-state.md) — `delta`/`activity`/`citation`/`error`/`done` SSE kadrları, `agent_session_id` vs. `previous_response_id`, `store: true` vs. `store: false` və yaddaşdaxili sıfırlama.

### Sintezlər (`syntheses/`)
- [Hosted, Local və ContainerApp İcra Rejimləri](syntheses/hosted-vs-local-execution-modes.md) — `AGENT_MODE=hosted`, `local` və `containerapp` rejimlərinin autentifikasiya, bacarıqlar, tarixçə və telemetriya üzrə müqayisəsi.
- [Demo Sərhədləri və İstehsalat Hazırlığı Boşluqları](syntheses/demo-boundaries-and-production-readiness.md) — Fibey-in bu gün sübut etdikləri ilə sənədləşdirilmiş qeyri-istehsalat məhdudiyyətləri (yaddaşdaxili vəziyyət, tək replika, təsdiqsiz yazılar, preview API-lər).

### Qat 1 — Mövcud Repozitoriya Markdown Sənədləri
- [README.md](../README.md) · [Yerləşdirmə Bələdçisi](../deployment_guide.md) · [Mühəndislik Arxitekturası](../docs/architecture.md) · [Toolbox İnteqrasiyası](../docs/toolbox-integration.md) · [Lokal İnkişaf](../docs/local-development.md) · [Sessiya İcmalı](../docs/session-overview.md) · [Texniki Bloq](../docs/blog/fibey-hosted-agents-mcp.md) · [Foundry IQ Docs README](../services/foundry-iq-docs/README.md) · [Infra Agent README](../infra-agent/README.md) · [Copilot Təlimatları](../.github/copilot-instructions.md)
