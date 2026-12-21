---
title: "Identity, RBAC & Access Boundaries"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: concept
languages: [en, az]
tags: [llm-wiki, concept, security, entra-id, rbac, managed-identity, api-key]
created: 2026-12-20
updated: 2026-12-20
---

# Identity, RBAC & Access Boundaries / Kimlik, RBAC və Giriş Sərhədləri

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

### 1. Layered Authentication Separation
Fibey separates authentication across five distinct boundaries rather than sharing one credential:
1. **Browser -> UI Container App:** Single-tenant Microsoft Entra ID sign-in plus explicit allowed-user object ID (`AZURE_PRINCIPAL_ID`).
2. **UI -> Gateway & Inventory -> Status Dashboard:** Internal ACA ingress only; UI proxies `/api/` via Nginx (`proxy_ssl_verify_depth 3`), and Inventory calls `STATUS_DASHBOARD_URL`.
3. **Gateway -> Foundry Hosted Agent:** Gateway's system-assigned managed identity holds **Azure AI User** (`53ca6127-db72-4b80-b1b0-d745d6d5456d`) on the Foundry project and acquires bearer tokens for `https://ai.azure.com/.default`.
4. **Foundry Toolbox -> Operational Backends:** Credentials live inside Foundry **Project Connections**, never in prompts or toolbox JSON:
   - `fibey-inventory-mcp` & `fibey-work-orders-api`: Distinct >=32-char `x-api-key` secrets (`project_connection` for OpenAPI, checked via `hmac.compare_digest`).
   - `kb-fibey-field-ops-kb`: Project managed identity with **Search Index Data Reader** (`1407120a-92aa-4202-b7e9-c0e197c71c8f`).
5. **Ingestion & Image Pull:** Search's managed identity holds **Storage Blob Data Reader** on `foundry-iq-docs` (shared/anonymous keys disabled on Storage, Search, and Foundry); all 5 ACA identities hold **AcrPull** on ACR with `identity: system`.

### 2. Important Non-Boundaries
- **Skills are NOT security boundaries:** They are Markdown instructions inside one `Agent`.
- **External ingress on Inventory & Orders:** Required so cloud Foundry Toolbox can reach them, mitigated only by `x-api-key` (not a private VNet).
- **Write approvals are NOT enforced:** `require_approval` is `never` in `setup-toolbox.ps1` because the UI has no approval round-trip.

**Cross-Links:** [Wiki Index](../index.md) · [Azure Bicep & Deployment](../entities/azure-bicep-and-deployment.md) · [Foundry Toolbox & MCP](foundry-toolbox-and-mcp.md) · [Demo Boundaries](../syntheses/demo-boundaries-and-production-readiness.md) · [deployment_guide.md](../../deployment_guide.md)

---

## 🇦🇿 Azərbaycan dili

### 1. Çoxqatlı Autentifikasiya Ayrılması
Fibey tək etimadnamə əvəzinə beş ayrı sərhəd saxlayır:
1. **Brauzer -> UI Container App:** Tək-tenantlı Microsoft Entra ID girişi və konkret icazə verilən istifadəçi obyekt ID-si (`AZURE_PRINCIPAL_ID`).
2. **UI -> Şlüz və Anbar -> Status Lövhəsi:** Yalnız daxili ACA ingress; UI Nginx üzərindən TLS/SNI (`proxy_ssl_verify_depth 3`) ilə əlaqə qurur.
3. **Şlüz -> Hosted Agent:** Şlüzün idarə olunan kimliyi Foundry layihəsində **Azure AI User** roluna malikdir və `https://ai.azure.com/.default` tokeni alır.
4. **Foundry Toolbox -> Arxa Xidmətlər:** Açarlar promptda yox, Foundry layihə bağlantılarında saxlanılır (`x-api-key` >= 32 simvol `inventory-mcp` və `work-orders-api` üçün; layihə kimliyi **Search Index Data Reader** isə bilik bazası üçün).
5. **İndeksləmə və İmaj Çəkmə:** Search **Storage Blob Data Reader** roluna, 5 ACA tətbiqi isə **AcrPull** roluna malikdir; Storage, Search və Foundry-də lokal açar girişi söndürülüb.

### 2. Vacib Qeyri-Sərhədlər
- Bacarıqlar (skills) təhlükəsizlik sərhədi deyil.
- Inventory və Work Orders ucları Foundry Toolbox-un çata bilməsi üçün xarici ingress istifadə edir (`x-api-key` ilə qorunur).
- Əməliyyat yazıları üçün insan təsdiqi məcburi deyil (`require_approval: never`).

**Əlaqəli Səhifələr:** [Wiki İndeksi](../index.md) · [Azure Bicep və Yerləşdirmə](../entities/azure-bicep-and-deployment.md) · [Foundry Toolbox və MCP](foundry-toolbox-and-mcp.md) · [Demo Sərhədləri](../syntheses/demo-boundaries-and-production-readiness.md) · [deployment_guide.md](../../deployment_guide.md)
