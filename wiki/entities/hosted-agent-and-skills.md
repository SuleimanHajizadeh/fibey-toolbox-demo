---
title: "Hosted Agent & Five Instruction Skills"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: entity
languages: [en, az]
tags: [llm-wiki, entity, hosted-agent, skills, foundry, opentelemetry]
created: 2026-12-20
updated: 2026-12-20
---

# Hosted Agent & Five Instruction Skills / Hosted Agent və Beş Təlimat Bacarığı

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

### 1. Hosted Entrypoint (`src/fibey/agent/hosted.py`)
`fibey-agent` runs on Microsoft Foundry's managed hosted-agent compute (`azure.yaml`: `Responses 2.0.0`, `1` CPU, `2Gi` memory, startup `python -m fibey.agent.hosted`, built from `Dockerfile.agent`).
- **SDK Integration:** Uses `AIProjectClient`, `FoundryChatClient`, `FoundryToolbox`, `Agent` (with `default_options={"store": False}`), and `ResponsesHostServer.run_async()`.
- **Optimization Config (`_load_optimization_config`):** Loads model (`gpt-5.4-mini`) and system prompt from `.agent_configs/baseline/` (or `OPTIMIZATION_LOCAL_DIR` / `OPTIMIZATION_CONFIG`) via `azure.ai.agentserver.optimization.load_config`. Rejects candidates attempting to replace skills or tools (`has_skills` / `tool_definitions`), and fails explicitly instead of falling back to baseline when a specific `OPTIMIZATION_CANDIDATE_ID` is missing.
- **OpenTelemetry:** Calls `configure_otel_providers(enable_sensitive_data=sensitive, enable_message_events=sensitive)` where `ENABLE_SENSITIVE_TELEMETRY` defaults to `"false"`.

### 2. Five Instruction Skills & `FibeySkillsSource`
Five bundled Markdown skill documents live under `src/fibey/agent/skills/`:
1. `inventory-lookup`
2. `work-order-management`
3. `knowledge-retrieval`
4. `work-order-preparation`
5. `field-briefing`

As emphasized in [README.md](../../README.md) and [docs/toolbox-integration.md](../../docs/toolbox-integration.md), a skill is an instruction document loaded by one `Agent`, **not** a separate agent or security boundary. `FibeySkillsSource` supports `SKILLS_SOURCE`:
- `auto` (default): Loads bundled `FileSkillsSource`, queries `MCPSkillsSource` on the connected `FoundryToolbox` session (30s timeout), and overrides matching skill names with published versions while keeping remaining bundled skills.
- `file`: Uses bundled skills only (deterministic local/rehearsal mode).
- `mcp`: Requires published toolbox skills and raises on failure.

### 3. Local & Legacy Variants
- `src/fibey/agent/agent.py`: Local `Agent` connecting via `MCPStreamableHTTPTool` (`_ToolboxAuth` Entra bearer or `_ToolboxApiKeyAuth`), with a direct Azure AI Search fallback tool when `TOOLBOX_MCP_URL` is absent.
- `src/fibey/agent/main.py`: Terminal REPL (`uv run --frozen python -m fibey.agent.main`).
- `src/fibey/agent/service.py` + `src/fibey/agent/mcp_skills_source.py`: Legacy/local `containerapp` FastAPI SSE wrapper (not deployed by `azure.yaml`).

**Cross-Links:** [Wiki Index](../index.md) · [Foundry Toolbox & MCP](../concepts/foundry-toolbox-and-mcp.md) · [Hosted vs. Local Modes](../syntheses/hosted-vs-local-execution-modes.md) · [Gateway & Web UI](gateway-and-web-ui.md) · [docs/toolbox-integration.md](../../docs/toolbox-integration.md)

---

## 🇦🇿 Azərbaycan dili

### 1. Hosted Giriş Nöqtəsi (`src/fibey/agent/hosted.py`)
`fibey-agent` Microsoft Foundry-nin idarə olunan hesablama mühitində işləyir (`azure.yaml`: `Responses 2.0.0`, `1` CPU, `2Gi` yaddaş, `python -m fibey.agent.hosted`, `Dockerfile.agent`).
- **SDK İnteqrasiyası:** `AIProjectClient`, `FoundryChatClient`, `FoundryToolbox`, `Agent` (`default_options={"store": False}`) və `ResponsesHostServer.run_async()` komponentlərini birləşdirir.
- **Optimallaşdırma Konfiqurasiyası (`_load_optimization_config`):** `.agent_configs/baseline/` qovluğundan modeli (`gpt-5.4-mini`) və sistem təlimatını yükləyir. Bacarıqları və ya alətləri dəyişdirməyə çalışan namizədləri rədd edir və tələb olunan `OPTIMIZATION_CANDIDATE_ID` tapılmadıqda baza konfiqurasiyaya geri dönmədən xəta verir.
- **OpenTelemetry:** `configure_otel_providers` funksiyasını çağırır; `ENABLE_SENSITIVE_TELEMETRY` susmaya görə `"false"` olaraq qalır.

### 2. Beş Təlimat Bacarığı və `FibeySkillsSource`
`src/fibey/agent/skills/` altında beş bacarıq sənədi mövcuddur: `inventory-lookup`, `work-order-management`, `knowledge-retrieval`, `work-order-preparation` və `field-briefing`. [README.md](../../README.md) və [docs/toolbox-integration.md](../../docs/toolbox-integration.md) sənədlərində qeyd edildiyi kimi, bacarıqlar ayrıca agent və ya təhlükəsizlik sərhədi deyil, təlimat sənədləridir. `FibeySkillsSource` `SKILLS_SOURCE` rejimini (`auto`, `file`, `mcp`) idarə edir.

### 3. Lokal və Köhnə Variantlar
- `src/fibey/agent/agent.py`: `MCPStreamableHTTPTool` və ehtiyat Azure AI Search funksiyası ilə lokal agent.
- `src/fibey/agent/main.py`: Terminal REPL rejimi.
- `src/fibey/agent/service.py` və `mcp_skills_source.py`: `azure.yaml` tərəfindən yerləşdirilməyən köhnə/lokal `containerapp` FastAPI SSE adapteri.

**Əlaqəli Səhifələr:** [Wiki İndeksi](../index.md) · [Foundry Toolbox və MCP](../concepts/foundry-toolbox-and-mcp.md) · [Hosted və Local Rejimlər](../syntheses/hosted-vs-local-execution-modes.md) · [Gateway və Veb UI](gateway-and-web-ui.md) · [docs/toolbox-integration.md](../../docs/toolbox-integration.md)
