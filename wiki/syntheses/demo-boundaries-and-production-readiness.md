---
title: "Synthesis: Demo Boundaries & Production Readiness Gaps"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: synthesis
languages: [en, az]
tags: [llm-wiki, synthesis, production-readiness, governance, security, limitations]
created: 2026-12-20
updated: 2026-12-20
---

# Demo Boundaries & Production Readiness Gaps / Demo Sərhədləri və İstehsalat Hazırlığı Boşluqları

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English

### 1. What Is Verified Today vs. What Is Explicitly Out of Scope
Both [README.md](../../README.md), [deployment_guide.md](../../deployment_guide.md), and [docs/session-overview.md](../../docs/session-overview.md) are explicit about the boundary between the working governed prototype and production engineering requirements:

| Area | Implemented Today in `fibey-toolbox-demo` | Required Before Production |
| :--- | :--- | :--- |
| **State & Persistence** | In-memory `gateway` session dicts & `work_orders.json` in-memory list (1 replica) | Durable transactional storage, externalized session store, multi-replica concurrency |
| **Authorization** | UI Entra sign-in + single allowed-user object ID; `x-api-key` on external services | Per-user session ownership checks and fine-grained authorization |
| **Operational Writes** | Work-order `POST`/`PATCH` execute unattended (`require_approval: never`) | Enforced human approval workflow & immutable audit trail |
| **Agent Topology** | Single `Agent` routing 5 Markdown skills over 11 toolbox tools | Multi-agent handoffs remain an **extension design only**, not deployed |
| **Networking & Secrets** | Inventory & Work Orders use external ACA ingress; Bicep takes raw keys/secrets | Private networking/VNet egress controls, secret rotation, Key Vault integration |
| **APIs & CI/CD** | Preview Search KB (`2026-08-01-preview`), manual `azd` + PowerShell scripts | GA API validation, automated CI/CD gates, GitOps reconciliation, load testing |
| **Observability** | OpenTelemetry configured; ACA Log Analytics (30d); no Bicep App Insights | Verified linked telemetry sink, alerts, latency/token SLOs |

**Cross-Links:** [Wiki Index](../index.md) · [Overview](../overview.md) · [Identity & Access Boundaries](../concepts/identity-and-access-boundaries.md) · [Azure Bicep & Deployment](../entities/azure-bicep-and-deployment.md) · [deployment_guide.md](../../deployment_guide.md)

---

## 🇦🇿 Azərbaycan dili

### 1. Bu Gün İşləyən İmkanlar və Açıq İstehsalat Boşluqları
[README.md](../../README.md), [deployment_guide.md](../../deployment_guide.md) və [docs/session-overview.md](../../docs/session-overview.md) sənədləri işləyən demo prototipi ilə istehsalat tələbləri arasındakı fərqi açıq göstərir:

| Sahə | `fibey-toolbox-demo`-da Mövcud Vəziyyət | İstehsalatdan Əvvəl Tələb Olunanlar |
| :--- | :--- | :--- |
| **Vəziyyət və Saxlama** | Yaddaşdaxili `gateway` sessiyaları və `work_orders` siyahısı (1 replika) | Davamlı tranzaksiya bazası, xarici sessiya saxlayıcısı, çox-replika dəstəyi |
| **Səlahiyyətləndirmə** | UI-da Entra ID + icazə verilən istifadəçi ID-si; xarici API-lərdə `x-api-key` | İstifadəçi üzrə sessiya sahibliyi yoxlaması və incə-dənəli səlahiyyətlər |
| **Əməliyyat Yazıları** | İş tapşırığı dəyişiklikləri təsdiqsiz icra olunur (`require_approval: never`) | Məcburi insan təsdiqi iş axını və dəyişməz audit jurnalı |
| **Agent Topologiyası** | 11 alət üzərində 5 Markdown bacarığını idarə edən tək `Agent` | Çox-agentli koordinasiya yalnız **genişləndirmə dizaynıdır**, yerləşdirilməyib |
| **Şəbəkə və Məxfi Açarlar** | Inventory və Work Orders xarici ACA ingress istifadə edir | Şəxsi şəbəkə (VNet) izolyasiyası, açar rotasiyası, Key Vault |
| **API-lər və CI/CD** | Preview Search KB (`2026-08-01-preview`), əllə `azd` + PowerShell | GA API keçidi, avtomatlaşdırılmış CI/CD qapıları, yük testləri |
| **Müşahidəolunma** | OpenTelemetry qoşulub; ACA Log Analytics (30 gün); App Insights Bicep-də yoxdur | Təsdiqlənmiş telemetriya hədəfi, xəbərdarlıqlar və SLO-lar |

**Əlaqəli Səhifələr:** [Wiki İndeksi](../index.md) · [İcmal](../overview.md) · [Kimlik və Giriş Sərhədləri](../concepts/identity-and-access-boundaries.md) · [Azure Bicep və Yerləşdirmə](../entities/azure-bicep-and-deployment.md) · [deployment_guide.md](../../deployment_guide.md)
