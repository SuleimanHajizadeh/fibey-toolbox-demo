---
title: "Synthesis: Hosted vs. Local vs. ContainerApp Execution Modes"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: synthesis
languages: [en, az]
tags: [llm-wiki, synthesis, agent-mode, hosted, local, containerapp]
created: 2026-12-20
updated: 2026-12-20
---

# Hosted vs. Local vs. ContainerApp Execution Modes / Hosted, Local və ContainerApp İcra Rejimləri

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

`src/fibey/gateway/api_server.py` supports three `AGENT_MODE` values across different runtime topologies:

| Dimension | `AGENT_MODE=hosted` (Cloud Default) | `AGENT_MODE=local` (Loopback Dev / CLI) | `AGENT_MODE=containerapp` (Legacy/Local) |
| :--- | :--- | :--- | :--- |
| **Agent Entrypoint** | `fibey.agent.hosted` (`ResponsesHostServer`, Foundry compute) | `fibey.agent.agent` (`run_agent`, in-process or `fibey.agent.main`) | `fibey.agent.service` (`Dockerfile.agent-service`) |
| **Protocol & Transport** | Foundry Responses `2.0.0` (`v1`, HTTPS + Entra bearer) | In-process Python async generator + `MCPStreamableHTTPTool` | FastAPI HTTP/SSE (`CONTAINERAPP_AGENT_URL`) |
| **Toolbox Auth** | `FoundryToolbox` (runtime identity + call ID forwarding) | `AzureCliCredential` / `DefaultAzureCredential` or `TOOLBOX_API_KEY` | Same as `agent.py` |
| **Skills Loading** | `FibeySkillsSource` (`auto`: MCP published override + bundled fallback) | Bundled files + legacy `mcp_skills_source.py` (`resources/list`) | Same as `agent.py` |
| **Session & History** | Dual `previous_response_id` + `agent_session_id` in gateway | `AgentSession` stored in gateway `sessions[session_id]` | In-memory `sessions` in `service.py` |
| **Deployed by `azure.yaml`?** | **Yes** (`fibey-agent`, `gateway`, 4 other ACA services) | No (developer workstation loopback only) | **No** (explicitly excluded from `azure.yaml`) |

Note that `local` mode still calls cloud Azure Foundry / Toolbox endpoints (it is not an offline mock), and `gateway` + `ui` must run on loopback (`127.0.0.1:8080` and `localhost:5173`) locally because the local setup lacks the cloud Entra boundary.

**Cross-Links:** [Wiki Index](../index.md) · [Hosted Agent & Skills](../entities/hosted-agent-and-skills.md) · [Gateway & Web UI](../entities/gateway-and-web-ui.md) · [SSE Streaming & Session State](../concepts/sse-streaming-and-session-state.md) · [docs/local-development.md](../../docs/local-development.md)

---

## 🇦🇿 Azərbaycan dili

`src/fibey/gateway/api_server.py` üç `AGENT_MODE` rejimini dəstəkləyir:

| Xüsusiyyət | `AGENT_MODE=hosted` (Bulud Standartı) | `AGENT_MODE=local` (Lokal / CLI) | `AGENT_MODE=containerapp` (Köhnə/Lokal) |
| :--- | :--- | :--- | :--- |
| **Giriş Nöqtəsi** | `fibey.agent.hosted` (`ResponsesHostServer`, Foundry) | `fibey.agent.agent` (daxili proses və ya `fibey.agent.main`) | `fibey.agent.service` (`Dockerfile.agent-service`) |
| **Protokol** | Foundry Responses `2.0.0` (`v1`, HTTPS + Entra token) | Daxili Python generator + `MCPStreamableHTTPTool` | FastAPI HTTP/SSE (`CONTAINERAPP_AGENT_URL`) |
| **Toolbox Autentifikasiyası** | `FoundryToolbox` (platforma konteksti və call ID) | `AzureCliCredential` / `DefaultAzureCredential` və ya `TOOLBOX_API_KEY` | `agent.py` ilə eyni |
| **Bacarıqların Yüklənməsi** | `FibeySkillsSource` (`auto`: MCP + lokal ehtiyat) | Lokal fayllar + köhnə `mcp_skills_source.py` | `agent.py` ilə eyni |
| **Sessiya Vəziyyəti** | İkili `previous_response_id` + `agent_session_id` | Şlüz `sessions[session_id]` daxilində `AgentSession` | `service.py` yaddaşında `sessions` |
| **`azure.yaml` ilə yerləşdirilir?** | **Bəli** (`fibey-agent` + 5 ACA servisi) | Xeyr (yalnız lokal inkişaf) | **Xeyr** (`azure.yaml`-da yoxdur) |

Qeyd: `local` rejimi yenə də bulud Azure Foundry/Toolbox uclarını çağırır (oflayn simulyasiya deyil) və lokalda Entra qoruması olmadığı üçün yalnız `127.0.0.1` üzərində işlədilməlidir.

**Əlaqəli Səhifələr:** [Wiki İndeksi](../index.md) · [Hosted Agent və Bacarıqlar](../entities/hosted-agent-and-skills.md) · [Gateway və Veb UI](../entities/gateway-and-web-ui.md) · [SSE Axını və Sessiya Vəziyyəti](../concepts/sse-streaming-and-session-state.md) · [docs/local-development.md](../../docs/local-development.md)
