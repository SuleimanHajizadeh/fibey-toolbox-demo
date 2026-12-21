---
title: "CLAUDE.md — Fibey Toolbox Demo Agent Instructions"
repo: "SuleimanHajizadeh/fibey-toolbox-demo"
organization: "SuleimanHajizadeh"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, claude, fibey]
created: 2026-12-20
updated: 2026-12-20
---

# CLAUDE.md — Repository & LLM Wiki Guide (`SuleimanHajizadeh/fibey-toolbox-demo`)

🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**

---

## 🇬🇧 English — Operational Instructions

This guide complements [AGENTS.md](AGENTS.md) and aligns with the repository's existing engineering guidance in [.github/copilot-instructions.md](.github/copilot-instructions.md).

### Grounding & Security Boundaries
1. **Source of Truth:** Treat [azure.yaml](azure.yaml), [docs/architecture.md](docs/architecture.md), [deployment_guide.md](deployment_guide.md), and the code under `src/fibey/`, `services/`, `ui/`, `infra/`, and `scripts/` as authoritative.
2. **Never Leak Secrets or Claim Unimplemented Controls:** Do not fabricate endpoints, keys, or production guarantees. Explicitly preserve the repo's documented boundaries: synthetic data only, single-replica in-memory gateway/work-orders state, no per-user session ownership, no enforced write-approval UI, and multi-agent coordination documented only as an extension design.
3. **Immutable Raw Layer:** Do not modify existing code, Bicep, skills, or docs during wiki updates.
4. **Bilingual Wiki Standard:** Maintain full **English** + **Azerbaijani** parity, valid YAML frontmatter, relative links, and chronological entries in [wiki/log.md](wiki/log.md).

### Quick Navigation
- [Wiki Index](wiki/index.md) · [Overview](wiki/overview.md) · [Raw Sources](wiki/raw/README.md) · [Log](wiki/log.md) · [AGENTS.md](AGENTS.md)

---

## 🇦🇿 Azərbaycan dili — Əməliyyat Təlimatları

Bu bələdçi [AGENTS.md](AGENTS.md) sxemini tamamlayır və [.github/copilot-instructions.md](.github/copilot-instructions.md) faylındakı mühəndislik qaydaları ilə uzlaşır.

### Əsaslılıq və Təhlükəsizlik Sərhədləri
1. **Həqiqət Mənbəyi:** [azure.yaml](azure.yaml), [docs/architecture.md](docs/architecture.md), [deployment_guide.md](deployment_guide.md) və `src/fibey/`, `services/`, `ui/`, `infra/`, `scripts/` qovluqlarındakı kodu əsas götürün.
2. **Məxfi Məlumatları Yaymayın və Mövcud Olmayan Nəzarətləri İddia Etməyin:** Uydurma uclar, açarlar və ya istehsalat zəmanətləri yazmayın. Yalnız sintetik məlumatlar, tək-replika yaddaşdaxili vəziyyət, sessiya sahibliyinin olmaması və təsdiq UI-nin olmamasını açıq qeyd edin.
3. **Dəyişməz Xam Qat:** Wiki yeniləmələri zamanı mövcud kod, Bicep, bacarıq və sənədlərə toxunmayın.
4. **İkidilli Wiki Standartı:** Tam **İngilis** + **Azərbaycan** uyğunluğu, düzgün YAML frontmatter, nisbi keçidlər və [wiki/log.md](wiki/log.md) qeydlərini qoruyun.

### Sürətli Keçidlər
- [Wiki İndeksi](wiki/index.md) · [İcmal](wiki/overview.md) · [Xam Mənbələr](wiki/raw/README.md) · [Jurnal](wiki/log.md) · [AGENTS.md](AGENTS.md)
