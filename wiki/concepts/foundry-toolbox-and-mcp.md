---
title: "Foundry Toolbox & Model Context Protocol (MCP)"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: concept
languages: [en, az]
tags: [llm-wiki, concept, mcp, foundry-toolbox, openapi, ai-search]
created: 2026-12-20
updated: 2026-12-20
---

# Foundry Toolbox & Model Context Protocol (MCP) / Foundry Toolbox və MCP Protokolu

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

### 1. Single-Endpoint Tool Aggregation
In [docs/toolbox-integration.md](../../docs/toolbox-integration.md), Fibey connects to a single Microsoft Foundry Toolbox MCP endpoint (`fibey-toolbox`, `api-version=v1`, local header `Foundry-Features: Toolboxes=V1Preview`). Behind this endpoint, the toolbox aggregates three distinct operational backends:
1. **Inventory MCP (`fibey-inventory-mcp`):** 6 inventory and status tools (`list_parts`, `get_network_status`, etc.) via remote Streamable HTTP MCP.
2. **Work Orders OpenAPI (`fibey-work-orders-api`):** 4 OpenAPI operations registered from the live OpenAPI schema using `project_connection` auth.
3. **Foundry IQ Knowledge Base (`kb-fibey-field-ops-kb`):** 1 MCP knowledge-retrieval tool backed by Azure AI Search.

### 2. Direct Operational Tools vs. Discovery Meta-Tools
The deployed `fibey-toolbox` exposes all **11 operational tools directly** in MCP tool enumeration, so the agent invokes advertised tool names directly without needing `tool_search` / `call_tool` meta-tools. Fibey's prompt and five skills support both patterns without failing if discovery wrappers are absent.

### 3. API Version & Schema Contracts
- **Toolbox MCP & Hosted Responses:** `v1` (never date-based versions).
- **Azure AI Search Objects (index, indexer, datasource, knowledge source):** `2026-04-01` (GA).
- **Foundry IQ Knowledge Base & MCP Retrieval:** `2026-08-01-preview` with `retrievalReasoningEffort.kind: minimal` and `outputMode: extractiveData` (default cap: 3 documents, 6,000 output tokens, avoiding a second reasoning model). Retrieval requests require a one-element `query_variants` array matching the advertised schema.

**Cross-Links:** [Wiki Index](../index.md) · [Hosted Agent & Skills](../entities/hosted-agent-and-skills.md) · [Operational Services & KB](../entities/operational-services-and-kb.md) · [Identity & Access Boundaries](identity-and-access-boundaries.md) · [docs/toolbox-integration.md](../../docs/toolbox-integration.md)

---

## 🇦🇿 Azərbaycan dili

### 1. Tək-Uclu Alət Birləşdirilməsi
[docs/toolbox-integration.md](../../docs/toolbox-integration.md) sənədinə əsasən Fibey bir Foundry Toolbox MCP ucuna (`fibey-toolbox`, `api-version=v1`, lokal başlıq `Foundry-Features: Toolboxes=V1Preview`) qoşulur. Bu uc arxasında üç sistem birləşdirilir:
1. **Inventory MCP (`fibey-inventory-mcp`):** 6 anbar və şəbəkə statusu aləti.
2. **Work Orders OpenAPI (`fibey-work-orders-api`):** Canlı OpenAPI sxemindən qeydiyyatdan keçən 4 əməliyyat.
3. **Foundry IQ Bilik Bazası (`kb-fibey-field-ops-kb`):** Azure AI Search üzərindən 1 bilik axtarışı aləti.

### 2. Birbaşa Alətlər və Kəşf Meta-Alətləri
Yerləşdirilmiş `fibey-toolbox` bütün **11 əməliyyat alətini birbaşa** təqdim edir; yəni agent `tool_search`/`call_tool` meta-alətləri olmadan reklam olunan adları birbaşa çağırır.

### 3. API Versiya və Sxem Müqavilələri
- **Toolbox MCP və Hosted Responses:** `v1`.
- **Azure AI Search obyektləri:** `2026-04-01` (GA).
- **Foundry IQ Bilik Bazası və MCP:** `2026-08-01-preview` (`retrievalReasoningEffort.kind: minimal`, `outputMode: extractiveData`, maksimum 3 sənəd / 6,000 token) və bir-elementli `query_variants` massivi.

**Əlaqəli Səhifələr:** [Wiki İndeksi](../index.md) · [Hosted Agent və Bacarıqlar](../entities/hosted-agent-and-skills.md) · [Əməliyyat Xidmətləri və KB](../entities/operational-services-and-kb.md) · [Kimlik və Giriş Sərhədləri](identity-and-access-boundaries.md) · [docs/toolbox-integration.md](../../docs/toolbox-integration.md)
