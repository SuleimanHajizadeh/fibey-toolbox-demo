---
title: "Fibey Toolbox Demo — Raw Sources Catalog"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: raw-index
languages: [en, az]
tags: [llm-wiki, raw-sources, fibey]
created: 2026-12-20
updated: 2026-12-20
---

# Raw Sources Catalog / Xam Mənbələr Kataloqu (`fibey-toolbox-demo`)

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English — Layer 1 Immutable Source Inventory

### Root, Packaging & Config
- [README.md](../../README.md), [deployment_guide.md](../../deployment_guide.md), `LICENSE`
- `azure.yaml` — Authoritative `azd` manifest (`ai-project`, `fibey-agent`, `gateway`, `inventory-mcp`, `status-dashboard`, `ui`, `work-orders-api`, `infra`, `infra/foundry`)
- `pyproject.toml`, `uv.lock`, `requirements.txt`, `.python-version`, `.env.example`
- `Dockerfile`, `Dockerfile.agent`, `Dockerfile.agent-service`, `.dockerignore`
- `.agent_configs/baseline/instructions.md`, `.agent_configs/baseline/metadata.yaml`
- [.github/copilot-instructions.md](../../.github/copilot-instructions.md), `.github/skills/*`

### Agent & Gateway (`src/fibey/`)
- `src/fibey/agent/hosted.py` — Foundry-hosted Responses `2.0.0` entrypoint (`FibeySkillsSource`, `FoundryToolbox`, `ResponsesHostServer`, `OptimizationConfig`)
- `src/fibey/agent/agent.py` — Local/CLI `Agent` with `MCPStreamableHTTPTool` and fallback AI Search function tool
- `src/fibey/agent/main.py` — Terminal REPL entrypoint
- `src/fibey/agent/service.py` — Legacy/local `containerapp` FastAPI SSE wrapper
- `src/fibey/agent/mcp_skills_source.py` — Legacy `resources/list` MCP skills adapter
- `src/fibey/agent/prompts/system_prompt.md` and `src/fibey/agent/skills/` (`field-briefing`, `inventory-lookup`, `knowledge-retrieval`, `work-order-management`, `work-order-preparation`)
- `src/fibey/gateway/api_server.py` — FastAPI SSE gateway (`local`, `hosted`, `containerapp`)

### Supporting Services (`services/`) & Web UI (`ui/`)
- `services/inventory-mcp/` — `server.py`, `data/inventory.json`, `Dockerfile`, `pyproject.toml`, `uv.lock`
- `services/work-orders-api/` — `server.py`, `data/work_orders.json`, `Dockerfile`, `pyproject.toml`, `uv.lock`
- `services/status-dashboard/` — `Dockerfile`, `nginx.conf`, `public/index.html`
- `services/foundry-iq-docs/` — [README.md](../../services/foundry-iq-docs/README.md) + 8 Markdown docs (`cable-types-reference.md`, `equipment-specifications.md`, `fiber-splicing-procedures.md`, `installation-standards.md`, `network-architecture.md`, `otdr-testing-guide.md`, `safety-protocols.md`, `troubleshooting-guide.md`)
- `ui/` — `package.json`, `vite.config.ts`, `nginx.conf`, `Dockerfile`, `src/App.tsx`, `src/api/client.ts`, `src/hooks/` (`useChat.ts`, `useTheme.ts`), `src/components/` (`ActivitySidebar.tsx`, `ChatInput.tsx`, `ChatPanel.tsx`, `MessageBubble.tsx`, `PromptSuggestions.tsx`)

### Infrastructure, Scripts, Tests & Docs
- `infra/` — `main.bicep`, `main.parameters.json`, `apps.bicep`, `modules/` (`access.bicep`, `ai-search.bicep`, `container-app.bicep`, `container-apps-environment.bicep`, `log-analytics.bicep`, `storage-account.bicep`), `foundry/` (`main.bicep`, `main.parameters.json`, `abbreviations.json`, `modules/*.bicep`), `infra-agent/README.md`
- `scripts/` — `setup-knowledge-base.ps1`, `setup-knowledge-base.sh`, `setup-toolbox.ps1`, `setup.sh`, `start-dev.sh`, `probe_toolbox_resources.py`, `smoke_mcp_skills.py`
- `tests/` — `test_gateway_runtime.py`, `test_hosted_runtime.py`, `test_local_runtime.py`, `test_tool_services.py`
- `docs/` — [architecture.md](../../docs/architecture.md), [deployment.md](../../docs/deployment.md), [local-development.md](../../docs/local-development.md), [session-overview.md](../../docs/session-overview.md), [toolbox-integration.md](../../docs/toolbox-integration.md), [blog/fibey-hosted-agents-mcp.md](../../docs/blog/fibey-hosted-agents-mcp.md), `blog/fibey-hosted-agents-mcp.html`, `images/*`, `slides/fibey-hosted-agents-mcp.pptx`

**Back to Wiki:** [Index](../index.md) · [Overview](../overview.md) · [Log](../log.md)

---

## 🇦🇿 Azərbaycan dili — Qat 1 Dəyişməz Mənbə Siyahısı

### Kök, Paketləmə və Konfiqurasiya
- [README.md](../../README.md), [deployment_guide.md](../../deployment_guide.md), `LICENSE`
- `azure.yaml` — Əsas `azd` manifesti (`ai-project`, `fibey-agent`, `gateway`, `inventory-mcp`, `status-dashboard`, `ui`, `work-orders-api`, `infra`, `infra/foundry`)
- `pyproject.toml`, `uv.lock`, `requirements.txt`, `.python-version`, `.env.example`, `Dockerfile*`
- `.agent_configs/baseline/instructions.md`, `.agent_configs/baseline/metadata.yaml`, [.github/copilot-instructions.md](../../.github/copilot-instructions.md)

### Agent və Şlüz (`src/fibey/`)
- `src/fibey/agent/hosted.py`, `agent.py`, `main.py`, `service.py`, `mcp_skills_source.py`, `prompts/system_prompt.md`, `skills/*` (5 bacarıq)
- `src/fibey/gateway/api_server.py` — FastAPI SSE şlüzü (`local`, `hosted`, `containerapp`)

### Dəstəkləyici Xidmətlər (`services/`) və Veb UI (`ui/`)
- `services/inventory-mcp/`, `services/work-orders-api/`, `services/status-dashboard/`, `services/foundry-iq-docs/` (8 sahə sənədi)
- `ui/` — React/TypeScript/Vite/Tailwind interfeysi və `nginx.conf`

### İnfrastruktur, Skriptlər, Testlər və Sənədlər
- `infra/` və `infra/foundry/` — Bicep modulları, `infra-agent/README.md`
- `scripts/` — PowerShell və Python quraşdırma/yoxlama skriptləri
- `tests/` — 4 Python unittest modulu (`test_gateway_runtime.py`, `test_hosted_runtime.py`, `test_local_runtime.py`, `test_tool_services.py`)
- `docs/` — [architecture.md](../../docs/architecture.md), [deployment.md](../../docs/deployment.md), [local-development.md](../../docs/local-development.md), [session-overview.md](../../docs/session-overview.md), [toolbox-integration.md](../../docs/toolbox-integration.md), [blog/fibey-hosted-agents-mcp.md](../../docs/blog/fibey-hosted-agents-mcp.md)

**Wiki-yə qayıdış:** [İndeks](../index.md) · [İcmal](../overview.md) · [Jurnal](../log.md)
