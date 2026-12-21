---
title: "SSE Streaming & Dual Session State"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: concept
languages: [en, az]
tags: [llm-wiki, concept, sse, streaming, session-state, responses-api]
created: 2026-12-20
updated: 2026-12-20
---

# SSE Streaming & Dual Session State / SSE Axını və İkili Sessiya Vəziyyəti

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

### 1. Gateway SSE Event Contract
In `src/fibey/gateway/api_server.py` and `docs/toolbox-integration.md`, the gateway translates Foundry Responses stream frames into five UI-facing SSE event types:
- `delta` — Incremental assistant text chunks.
- `activity` — Tool execution telemetry (`tool`, `call_id`, `status`, `detail`, `args`, `result`, `results`) rendered in `ActivitySidebar.tsx`.
- `citation` — Grounded document references (`source`, `url`) from Foundry IQ.
- `error` — Explicit failure reporting on premature EOF, malformed JSON, timeout, or upstream response errors (never emits a false success).
- `done` — Single terminal completion marker after a completed response.

The gateway validates UUID `session_id` values, returns `X-Session-Id`, rejects overlapping turns/reset calls via `_active_sessions`, and never logs user message text.

### 2. Dual Foundry Session Identifiers & `store` Semantics
In `hosted` mode, conversation continuity and compute sandbox affinity are tracked separately:
- **`_hosted_sessions[session_id]` -> `previous_response_id`:** Maintains conversation history across turns (with `store: true` on gateway Responses requests, distinct from the agent's internal model-call `default_options={"store": False}`).
- **`_hosted_compute_sessions[session_id]` -> `agent_session_id` (`x-agent-session-id`):** Preserves Foundry compute-sandbox affinity across turns.

Both dicts live in process memory on a **single gateway replica**. Clicking **New Chat / Reset chat** clears local history, `previous_response_id`, and `agent_session_id` mappings so the next turn starts clean, but does **not** delete the remote Foundry sandbox or reset in-memory work orders.

**Cross-Links:** [Wiki Index](../index.md) · [Gateway & Web UI](../entities/gateway-and-web-ui.md) · [Hosted vs. Local Modes](../syntheses/hosted-vs-local-execution-modes.md) · [Demo Boundaries](../syntheses/demo-boundaries-and-production-readiness.md)

---

## 🇦🇿 Azərbaycan dili

### 1. Şlüz SSE Hadisə Müqaviləsi
`src/fibey/gateway/api_server.py` və `docs/toolbox-integration.md` üzrə şlüz Foundry Responses axınını beş SSE hadisə növünə çevirir:
- `delta` — Mətn hissələri.
- `activity` — `ActivitySidebar.tsx` panelində görünən alət icra məlumatları (`tool`, `call_id`, `status`, `args`, `result`).
- `citation` — Foundry IQ bilik bazasından mənbə istinadları (`source`, `url`).
- `error` — Vaxtından əvvəl kəsilmə, pozulmuş məlumat və ya vaxt aşımı zamanı açıq xəta bildirişi.
- `done` — Tamamlanmış cavabın yeganə yekun işarəsi.

Şlüz UUID `session_id` dəyərlərini yoxlayır, `X-Session-Id` qaytarır, `_active_sessions` ilə paralel ziddiyyətli sorğuları bloklayır və istifadəçi mətnini loqlamır.

### 2. İkili Foundry Sessiya İdentifikatorları və `store` Məntiqi
`hosted` rejimində iki ayrı identifikator saxlanılır:
- **`_hosted_sessions` (`previous_response_id`):** Söhbət tarixçəsini davam etdirir (şlüz sorğusunda `store: true`, agentin model çağırışında isə `store: false`).
- **`_hosted_compute_sessions` (`x-agent-session-id` / `agent_session_id`):** Foundry hesablama sandbox yaxınlığını qoruyur.

Hər iki lüğət **tək şlüz replikasının** yaddaşında saxlanılır. **New Chat / Reset chat** yalnız söhbət və sessiya xəritələrini təmizləyir; iş tapşırıqlarını sıfırlamır və uzaq sandbox-u silmir.

**Əlaqəli Səhifələr:** [Wiki İndeksi](../index.md) · [Gateway və Veb UI](../entities/gateway-and-web-ui.md) · [Hosted və Local Rejimlər](../syntheses/hosted-vs-local-execution-modes.md) · [Demo Sərhədləri](../syntheses/demo-boundaries-and-production-readiness.md)
