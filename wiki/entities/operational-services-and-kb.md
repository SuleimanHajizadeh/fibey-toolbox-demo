---
title: "Operational Microservices & Foundry IQ Knowledge Base"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: entity
languages: [en, az]
tags: [llm-wiki, entity, mcp, openapi, ai-search, foundry-iq, microservices]
created: 2026-12-20
updated: 2026-12-20
---

# Operational Microservices & Foundry IQ Knowledge Base / Əməliyyat Mikroservisləri və Foundry IQ Bilik Bazası

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

### 1. Inventory MCP Service (`services/inventory-mcp/server.py`)
- **Runtime:** `FastMCP(name="fiber-inventory", host="0.0.0.0", port=8001, stateless_http=True)` backed by static `data/inventory.json` (`PARTS_BY_ID`).
- **Authentication:** `ApiKeyMiddleware` checks `x-api-key` via `hmac.compare_digest` on all paths except `/health`; when `REQUIRE_API_KEY=true`, enforces key length >= 32 characters.
- **Capabilities:** Exposes inventory search/lookup/stock-check tools plus `get_network_status()`, which fetches `STATUS_DASHBOARD_URL` over `httpx` and strips `<script>`/`<style>` via `DashboardText(HTMLParser)` — explicitly not browser automation.

### 2. Work Orders OpenAPI Service (`services/work-orders-api/server.py`)
- **Runtime:** FastAPI (`Work Orders API`, port `8002`, external ingress) loading synthetic `WO-###` records from `data/work_orders.json` into in-memory `app.state.work_orders` at `lifespan` startup.
- **Models & Auth:** Pydantic v2 `WorkOrder`, `WorkOrderCreate`, `WorkOrderUpdate` (`extra="forbid"`), `PartNeeded` (`FIB-###`), statuses (`open`, `in_progress`, `completed`, `cancelled`), priorities (`low`, `medium`, `high`, `critical`), protected by `APIKeyHeader(name="x-api-key")` + `require_api_key`.
- **State Behavior:** Mutations modify process memory only; restarting the container reloads seed JSON, whereas `Reset chat` in the UI does not reset work orders.

### 3. Status Dashboard (`services/status-dashboard/`) & Foundry IQ Docs (`services/foundry-iq-docs/`)
- **Status Dashboard (port `8003`, internal ingress):** Nginx serving synthetic FiberNet status HTML (`public/index.html`) consumed by `inventory-mcp`.
- **Foundry IQ Knowledge Base (`services/foundry-iq-docs/docs/`):** 8 synthetic fiber-operations Markdown guides (`cable-types-reference.md`, `equipment-specifications.md`, `fiber-splicing-procedures.md`, `installation-standards.md`, `network-architecture.md`, `otdr-testing-guide.md`, `safety-protocols.md`, `troubleshooting-guide.md`) uploaded to private Blob container `foundry-iq-docs` and indexed by Azure AI Search (`foundry-iq-docs-ds` -> `foundry-iq-docs-indexer` -> `foundry-iq-docs-index` -> `fibey-field-ops-ks` -> `fibey-field-ops-kb`).

**Cross-Links:** [Wiki Index](../index.md) · [Foundry Toolbox & MCP](../concepts/foundry-toolbox-and-mcp.md) · [Identity & Access Boundaries](../concepts/identity-and-access-boundaries.md) · [Demo Boundaries](../syntheses/demo-boundaries-and-production-readiness.md) · [Foundry IQ Docs README](../../services/foundry-iq-docs/README.md)

---

## 🇦🇿 Azərbaycan dili

### 1. Inventory MCP Xidməti (`services/inventory-mcp/server.py`)
- **İş mühiti:** `FastMCP(name="fiber-inventory", port=8001, stateless_http=True)` və `data/inventory.json` məlumat bazası.
- **Autentifikasiya:** `ApiKeyMiddleware` `/health` istisna olmaqla bütün sorğularda `x-api-key` başlığını `hmac.compare_digest` ilə yoxlayır (`REQUIRE_API_KEY=true` olduqda açar >= 32 simvol olmalıdır).
- **İmkanlar:** Anbar axtarışı və ehtiyat yoxlaması ilə yanaşı `get_network_status()` alətini təqdim edir; bu alət konfiqurasiya edilmiş `STATUS_DASHBOARD_URL` səhifəsini `httpx` ilə oxuyur (brauzer avtomatlaşdırması deyil).

### 2. Work Orders OpenAPI Xidməti (`services/work-orders-api/server.py`)
- **İş mühiti:** Port `8002` üzərində FastAPI (`Work Orders API`) xidməti; başlanğıcda `data/work_orders.json` faylından sintetik `WO-###` tapşırıqlarını yaddaşa yükləyir.
- **Modellər və Təhlükəsizlik:** Pydantic v2 `WorkOrder`, `WorkOrderCreate`, `WorkOrderUpdate` (`extra="forbid"`), `PartNeeded` (`FIB-###`) sxemləri və `x-api-key` qoruması. Dəyişikliklər yalnız yaddaşda saxlanılır; konteynerin yenidən başlaması ilkin JSON-u bərpa edir.

### 3. Status Lövhəsi (`services/status-dashboard/`) və Foundry IQ Sənədləri (`services/foundry-iq-docs/`)
- **Status Dashboard (port `8003`, daxili ingress):** `inventory-mcp` tərəfindən oxunan sintetik HTML status səhifəsi.
- **Foundry IQ Bilik Bazası (`services/foundry-iq-docs/docs/`):** Şəxsi `foundry-iq-docs` Blob konteynerinə yüklənən və Azure AI Search (`foundry-iq-docs-index`, `fibey-field-ops-kb`) ilə indekslənən 8 fiber-optik əməliyyat sənədi.

**Əlaqəli Səhifələr:** [Wiki İndeksi](../index.md) · [Foundry Toolbox və MCP](../concepts/foundry-toolbox-and-mcp.md) · [Kimlik və Giriş Sərhədləri](../concepts/identity-and-access-boundaries.md) · [Demo Sərhədləri](../syntheses/demo-boundaries-and-production-readiness.md) · [Foundry IQ Docs README](../../services/foundry-iq-docs/README.md)
