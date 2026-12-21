---
title: "Fibey Toolbox Demo — Project Overview"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: overview
languages: [en, az]
tags: [llm-wiki, overview, fibey, foundry, mcp, azure-container-apps]
created: 2026-12-20
updated: 2026-12-20
---

# Project Overview / Layihə İcmalı — `fibey-toolbox-demo`

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

### 1. What Fibey Is
**Fibey Field Ops** is a synthetic-data field-operations assistant for a fictional fiber network (`FiberNet`). It helps a technician prepare for jobs by combining work orders, spare-parts inventory, documented fiber-splicing/safety procedures, and network status in one conversation with live tool-activity visibility.

Its architectural goal is to demonstrate **Microsoft Foundry Hosted Agents** (`Responses 2.0.0` protocol, `gpt-5.4-mini`, 1 CPU / 2 GiB) integrated with **Foundry Toolbox (MCP)**, **Azure Container Apps (ACA)**, and **Azure AI Search (Foundry IQ)**, deployed declaratively via `azure.yaml` and Bicep.

### 2. Core Topology (1 Hosted Agent + 5 ACA Services)
1. **UI Container App (`ui/`, port `80`, external ingress):** React 18 / TypeScript / Vite / Tailwind SPA behind Nginx with Microsoft Entra ID sign-in and single-user object-ID allowlist; proxies `/api/` to the internal gateway.
2. **Gateway Container App (`src/fibey/gateway/api_server.py`, port `8000` cloud / `8080` local, internal ingress):** FastAPI server translating Foundry Responses SSE streams into `delta`, `activity`, `citation`, `error`, and `done` events.
3. **Foundry Hosted Agent (`src/fibey/agent/hosted.py`, Foundry-managed compute):** `fibey-agent` running `FoundryToolbox` + `ResponsesHostServer.run_async()`, loading `.agent_configs/baseline/` and 5 skills (`inventory-lookup`, `work-order-management`, `knowledge-retrieval`, `work-order-preparation`, `field-briefing`).
4. **Inventory MCP (`services/inventory-mcp/server.py`, port `8001`, external ingress, `x-api-key`):** Stateless Streamable HTTP `FastMCP` server exposing inventory and `get_network_status` tools.
5. **Work Orders API (`services/work-orders-api/server.py`, port `8002`, external ingress, `x-api-key`):** FastAPI OpenAPI service managing in-memory synthetic `WO-###` records.
6. **Status Dashboard (`services/status-dashboard/`, port `8003`, internal ingress):** Nginx serving synthetic FiberNet HTML status read by `inventory-mcp`.
7. **Foundry IQ Knowledge Base (`services/foundry-iq-docs/`):** 8 Markdown operational manuals stored in private Azure Blob Storage (`foundry-iq-docs`) and indexed by Azure AI Search (`foundry-iq-docs-index`, `fibey-field-ops-kb`).

### 3. Technology Stack
- **Python 3.12+** managed with `uv` (`pyproject.toml`, `uv.lock`, `requirements.txt`): `fastapi`, `uvicorn`, `httpx`, `pydantic`, `agent-framework-core==1.18.0`, `agent-framework-foundry==1.13.0`, `agent-framework-foundry-hosting==1.0.0b260910`, `azure-ai-agentserver-optimization==1.0.0b1`, `azure-ai-projects`, `azure-identity`, `mcp>=1.24.0,<2`.
- **Frontend (`ui/`):** React, TypeScript, Vite, Tailwind CSS.
- **Infrastructure & Ops:** `azd >=1.34.0`, `azure.ai.agents >=1.0.0-beta.9`, Bicep (`infra/`, `infra/foundry/`), PowerShell 7.2+ (`scripts/setup-knowledge-base.ps1`, `scripts/setup-toolbox.ps1`).

### 4. Verification & Local Checks
```bash
uv sync --frozen
uv run --frozen python -m unittest discover -s tests -p "test_*.py"
```

**Related Wiki Pages:** [Index](index.md) · [Raw Sources](raw/README.md) · [Hosted Agent & Skills](entities/hosted-agent-and-skills.md) · [Gateway & UI](entities/gateway-and-web-ui.md) · [Operational Services & KB](entities/operational-services-and-kb.md) · [Azure Bicep & Deployment](entities/azure-bicep-and-deployment.md)

---

## 🇦🇿 Azərbaycan dili

### 1. Fibey Nədir?
**Fibey Field Ops** sintetik fiber-optik şəbəkə (`FiberNet`) üçün hazırlanmış sahə-əməliyyatları köməkçisidir. Texnikə iş tapşırıqlarını (work orders), anbar ehtiyatlarını, sənədləşdirilmiş təhlükəsizlik/qaynaq prosedurlarını və şəbəkə statusunu canlı alət-fəaliyyəti paneli ilə vahid söhbətdə birləşdirməyə kömək edir.

Əsas mühəndislik məqsədi **Microsoft Foundry Hosted Agents** (`Responses 2.0.0`, `gpt-5.4-mini`, 1 CPU / 2 GiB) texnologiyasını **Foundry Toolbox (MCP)**, **Azure Container Apps (ACA)** və **Azure AI Search (Foundry IQ)** ilə `azure.yaml` və Bicep üzərindən idarə olunan nümunə kimi göstərməkdir.

### 2. Əsas Topologiya (1 Hosted Agent + 5 ACA Xidməti)
1. **UI Container App (`ui/`, port `80`, xarici ingress):** Microsoft Entra ID girişi və istifadəçi icazə siyahısı ilə Nginx arxasında React/TypeScript/Vite/Tailwind SPA; `/api/` sorğularını daxili şlüzə (gateway) yönəldir.
2. **Gateway Container App (`src/fibey/gateway/api_server.py`, buludda port `8000` / lokalda `8080`, daxili ingress):** Foundry Responses SSE axınlarını `delta`, `activity`, `citation`, `error` və `done` kadrlarına çevirən FastAPI serveri.
3. **Foundry Hosted Agent (`src/fibey/agent/hosted.py`, Foundry idarəli hesablama):** `.agent_configs/baseline/` və 5 bacarığı (`inventory-lookup`, `work-order-management`, `knowledge-retrieval`, `work-order-preparation`, `field-briefing`) yükləyən `fibey-agent`.
4. **Inventory MCP (`services/inventory-mcp/server.py`, port `8001`, xarici ingress, `x-api-key`):** Anbar və `get_network_status` alətlərini təqdim edən stateless Streamable HTTP `FastMCP` serveri.
5. **Work Orders API (`services/work-orders-api/server.py`, port `8002`, xarici ingress, `x-api-key`):** Yaddaşdaxili sintetik `WO-###` qeydlərini idarə edən FastAPI OpenAPI xidməti.
6. **Status Dashboard (`services/status-dashboard/`, port `8003`, daxili ingress):** `inventory-mcp` tərəfindən oxunan sintetik HTML status lövhəsi.
7. **Foundry IQ Bilik Bazası (`services/foundry-iq-docs/`):** Şəxsi Azure Blob Storage (`foundry-iq-docs`) konteynerində saxlanılan və Azure AI Search (`foundry-iq-docs-index`, `fibey-field-ops-kb`) ilə indekslənən 8 əməliyyat sənədi.

### 3. Texnoloji Stek
- **Python 3.12+** (`uv`, `pyproject.toml`, `uv.lock`, `requirements.txt`): `fastapi`, `uvicorn`, `httpx`, `pydantic`, `agent-framework-core==1.18.0`, `agent-framework-foundry==1.13.0`, `agent-framework-foundry-hosting==1.0.0b260910`, `azure-ai-agentserver-optimization==1.0.0b1`, `azure-ai-projects`, `azure-identity`, `mcp>=1.24.0,<2`.
- **Frontend (`ui/`):** React, TypeScript, Vite, Tailwind CSS.
- **İnfrastruktur və Əməliyyatlar:** `azd >=1.34.0`, Bicep (`infra/`, `infra/foundry/`), PowerShell 7.2+ (`scripts/setup-knowledge-base.ps1`, `scripts/setup-toolbox.ps1`).

### 4. Yoxlama və Lokal Testlər
```bash
uv sync --frozen
uv run --frozen python -m unittest discover -s tests -p "test_*.py"
```

**Əlaqəli Wiki Səhifələri:** [İndeks](index.md) · [Xam Mənbələr](raw/README.md) · [Hosted Agent və Bacarıqlar](entities/hosted-agent-and-skills.md) · [Gateway və UI](entities/gateway-and-web-ui.md) · [Əməliyyat Xidmətləri və KB](entities/operational-services-and-kb.md) · [Azure Bicep və Yerləşdirmə](entities/azure-bicep-and-deployment.md)
