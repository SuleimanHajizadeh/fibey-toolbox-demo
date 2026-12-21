---
title: "Azure Bicep, azure.yaml & Deployment Scripts"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: entity
languages: [en, az]
tags: [llm-wiki, entity, azure, bicep, azd, deployment, tests]
created: 2026-12-20
updated: 2026-12-20
---

# Azure Bicep, `azure.yaml` & Deployment Scripts / Azure Bicep, `azure.yaml` və Yerləşdirmə Skriptləri

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

### 1. Declarative Manifest (`azure.yaml`)
`azure.yaml` is the authoritative deployment manifest (`azd >=1.34.0`, `azure.ai.agents >=1.0.0-beta.9`):
- **`ai-project` (`azure.ai.project`):** Deploys `gpt-5.4-mini` (version `2026-03-17`, GlobalStandard `100`) and `optimizer-gpt-5.4` (`gpt-5.4`, `2026-03-05`, GlobalStandard `100`).
- **`fibey-agent` (`azure.ai.agent`, `kind: hosted`):** Built remotely via `Dockerfile.agent`, `responses` `2.0.0`, `1` CPU, `2Gi` memory, `python -m fibey.agent.hosted`.
- **5 ACA `containerapp` Services:** `gateway`, `inventory-mcp`, `status-dashboard`, `ui`, `work-orders-api` (remote ACR builds).
- **2 Infra Layers:** `foundry` (`infra/foundry/`) and `infra` (`infra/main.bicep` depending on `foundry`).

### 2. Bicep Modules (`infra/` & `infra/foundry/`)
- `infra/foundry/`: Provisions ACR (`acr.bicep`), Foundry account/project (`resources.bicep`, key auth disabled), network/private-endpoint DNS/subnet templates, and `acr-pull-role-assignment.bicep`.
- `infra/main.bicep` & `infra/apps.bicep`: Subscription-scoped entrypoint invoking `infra/modules/` (`container-apps-environment.bicep`, `container-app.bicep`, `storage-account.bicep`, `ai-search.bicep`, `log-analytics.bicep`, `access.bicep`). Note: Log Analytics (30-day retention) is provisioned; Application Insights is **not** provisioned by Bicep.

### 3. Staged Rollout, Scripts & Tests
As enforced in [deployment_guide.md](../../deployment_guide.md):
1. `azd provision foundry`
2. `azd provision infra` (creates placeholder port-80 ACA apps + system identities + `AcrPull` roles)
3. `azd publish` for all 5 supporting services (`status-dashboard`, `inventory-mcp`, `work-orders-api`, `gateway`, `ui`)
4. Second `azd provision infra` (switches images, target ports `8003`/`8001`/`8002`/`8000`/`80`, and health probes)
5. `pwsh -File scripts/setup-knowledge-base.ps1` -> `pwsh -File scripts/setup-toolbox.ps1` (with `-CheckOnly` support)
6. `azd deploy fibey-agent`

Additional Python utilities & tests: `scripts/probe_toolbox_resources.py`, `scripts/smoke_mcp_skills.py`, and `tests/` (`test_gateway_runtime.py`, `test_hosted_runtime.py`, `test_local_runtime.py`, `test_tool_services.py`).

**Cross-Links:** [Wiki Index](../index.md) · [Identity & Access Boundaries](../concepts/identity-and-access-boundaries.md) · [Demo Boundaries](../syntheses/demo-boundaries-and-production-readiness.md) · [deployment_guide.md](../../deployment_guide.md) · [docs/architecture.md](../../docs/architecture.md)

---

## 🇦🇿 Azərbaycan dili

### 1. Deklarativ Manifest (`azure.yaml`)
`azure.yaml` əsas yerləşdirmə mənbəyidir (`azd >=1.34.0`, `azure.ai.agents >=1.0.0-beta.9`):
- **`ai-project`:** `gpt-5.4-mini` (`2026-03-17`, GlobalStandard `100`) və `optimizer-gpt-5.4` (`gpt-5.4`, `2026-03-05`, GlobalStandard `100`) modellərini yerləşdirir.
- **`fibey-agent`:** `Dockerfile.agent` ilə uzaqdan qurulur, `responses` `2.0.0`, `1` CPU, `2Gi` yaddaş, `python -m fibey.agent.hosted`.
- **5 ACA Xidməti:** `gateway`, `inventory-mcp`, `status-dashboard`, `ui`, `work-orders-api`.
- **2 İnfrastruktur Qatı:** `foundry` (`infra/foundry/`) və `infra` (`infra/main.bicep`).

### 2. Bicep Modulları (`infra/` və `infra/foundry/`)
`infra/foundry/` ACR və Foundry hesab/layihəsini (açar autentifikasiyası söndürülmüş), `infra/main.bicep` + `apps.bicep` isə ACA mühitini, 5 tətbiqi, `StorageV2` yaddaşını, `Azure AI Search` xidmətini, 30 günlük `Log Analytics`-i və `access.bicep` RBAC rollarını qurur (Application Insights bu repo tərəfindən yaradılmır).

### 3. Mərhələli Yerləşdirmə, Skriptlər və Testlər
[deployment_guide.md](../../deployment_guide.md) üzrə ardıcıllıq: `azd provision foundry` -> `azd provision infra` (port-80 yer tutucular) -> 5 dəstəkləyici servis üçün `azd publish` -> ikinci `azd provision infra` (əsl portlar `8003`/`8001`/`8002`/`8000`/`80`) -> `setup-knowledge-base.ps1` -> `setup-toolbox.ps1` -> `azd deploy fibey-agent`. Python yoxlama skriptləri (`probe_toolbox_resources.py`, `smoke_mcp_skills.py`) və `tests/test_*.py` testləri də mövcuddur.

**Əlaqəli Səhifələr:** [Wiki İndeksi](../index.md) · [Kimlik və Giriş Sərhədləri](../concepts/identity-and-access-boundaries.md) · [Demo Sərhədləri](../syntheses/demo-boundaries-and-production-readiness.md) · [deployment_guide.md](../../deployment_guide.md) · [docs/architecture.md](../../docs/architecture.md)
