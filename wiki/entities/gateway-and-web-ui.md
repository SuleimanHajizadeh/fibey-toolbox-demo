---
title: "FastAPI SSE Gateway & React Web UI"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: entity
languages: [en, az]
tags: [llm-wiki, entity, fastapi, sse, react, nginx, gateway]
created: 2026-12-20
updated: 2026-12-20
---

# FastAPI SSE Gateway & React Web UI / FastAPI SSE Gateway və React Veb UI

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

### 1. FastAPI SSE Gateway (`src/fibey/gateway/api_server.py`)
The gateway runs as an internal-ingress Azure Container App on port `8000` (or `127.0.0.1:8080` locally) built from `Dockerfile`:
- **Execution Modes (`AGENT_MODE`):** Validates `SUPPORTED_MODES = {"local", "hosted", "containerapp"}` at FastAPI `lifespan` startup.
- **Strict URL & CORS Guards:** `_hosted_responses_url()` accepts only HTTPS endpoints (without embedded credentials or fragments), appends `/agents/<HOSTED_AGENT_NAME>/endpoint/protocols/openai/responses` when a project URL is given, and enforces `api-version=v1`. `_cors_origins()` rejects wildcards (`*`), paths, queries, or credentials in `CORS_ORIGINS`.
- **Hosted Session Tracking:** Maintains in-memory dicts `_hosted_sessions` (mapping local `session_id` to `previous_response_id`), `_hosted_compute_sessions` (mapping to `x-agent-session-id` / `agent_session_id`), and `_active_sessions` (preventing concurrent overlapping turns/resets for a session).
- **Bearer Auth:** Uses `azure.identity.aio.DefaultAzureCredential` with `get_bearer_token_provider(..., "https://ai.azure.com/.default")` in `hosted` mode and enforces `HOSTED_TIMEOUT_SECONDS` (`0 < t <= 600`).

### 2. React Web UI & Nginx Proxy (`ui/`)
- **Entry & State (`ui/src/App.tsx`, `ui/src/hooks/useChat.ts`, `ui/src/api/client.ts`):** Provides a split-pane chat experience with `ChatPanel`, `ChatInput`, `MessageBubble`, `PromptSuggestions`, a collapsible `ActivitySidebar` displaying live tool calls, and light/dark theming (`useTheme.ts`).
- **Nginx Reverse Proxy (`ui/nginx.conf`, external port `80`):** Serves the static Vite bundle and proxies `/api/` over HTTPS to `GATEWAY_HOST` / `GATEWAY_URL` with SNI, 600-second streaming support, and `proxy_ssl_verify_depth 3`. Authentication is enforced at the ACA UI boundary via Microsoft Entra ID and an allowed-user object ID (`AZURE_PRINCIPAL_ID`).

**Cross-Links:** [Wiki Index](../index.md) · [SSE Streaming & Session State](../concepts/sse-streaming-and-session-state.md) · [Identity & Access Boundaries](../concepts/identity-and-access-boundaries.md) · [Hosted Agent & Skills](hosted-agent-and-skills.md) · [README.md](../../README.md)

---

## 🇦🇿 Azərbaycan dili

### 1. FastAPI SSE Şlüzü (`src/fibey/gateway/api_server.py`)
Şlüz `Dockerfile`-dan qurularaq ACA daxili ingress arxasında `8000` portunda (lokalda `127.0.0.1:8080`) işləyir:
- **İcra Rejimləri (`AGENT_MODE`):** Başlanğıcda `SUPPORTED_MODES = {"local", "hosted", "containerapp"}` dəyərlərini yoxlayır.
- **Sərt URL və CORS Yoxlamaları:** `_hosted_responses_url()` yalnız HTTPS uclarını qəbul edir və `api-version=v1` əlavə edir; `_cors_origins()` `CORS_ORIGINS` daxilində `*` və qeyri-dəqiq mənşələri rədd edir.
- **Hosted Sessiya İzləməsi:** Yaddaşdaxili `_hosted_sessions` (`previous_response_id`), `_hosted_compute_sessions` (`x-agent-session-id` / `agent_session_id`) və `_active_sessions` strukturlarını saxlayır.
- **Autentifikasiya:** `hosted` rejimində `https://ai.azure.com/.default` hədəfi üçün `DefaultAzureCredential` daşıyıcı tokeni yaradır (`HOSTED_TIMEOUT_SECONDS` `0 < t <= 600`).

### 2. React Veb UI və Nginx Proksisi (`ui/`)
- **İnterfeys (`ui/src/App.tsx`, `useChat.ts`, `client.ts`):** `ChatPanel`, `MessageBubble`, `PromptSuggestions` və canlı alət çağırışlarını göstərən `ActivitySidebar` panellərindən ibarətdir.
- **Nginx Əks Proksisi (`ui/nginx.conf`, xarici port `80`):** Statik Vite paketini təqdim edir və `/api/` sorğularını SNI, 600 saniyəlik axın və `proxy_ssl_verify_depth 3` ilə daxili şlüzə ötürür. Giriş ACA sərhədində Microsoft Entra ID və icazə verilən istifadəçi ID-si (`AZURE_PRINCIPAL_ID`) ilə qorunur.

**Əlaqəli Səhifələr:** [Wiki İndeksi](../index.md) · [SSE Axını və Sessiya Vəziyyəti](../concepts/sse-streaming-and-session-state.md) · [Kimlik və Giriş Sərhədləri](../concepts/identity-and-access-boundaries.md) · [Hosted Agent və Bacarıqlar](hosted-agent-and-skills.md) · [README.md](../../README.md)
