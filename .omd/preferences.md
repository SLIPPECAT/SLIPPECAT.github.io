---
schema: omd.preferences/v1
design_md_hash_at_creation: 8edd38f9cfcd
---

# Preference Log

## 2026-07-31T09:12:56.204Z — introduced-off-palette-color-s-161b22-0d

```omd-meta
id: pref_ms8q5ll8_6aa1f673
timestamp: 2026-07-31T09:12:56.204Z
scope: color
signal: ambient
confidence: inferred
status: pending
source_agent: claude-code
source_context: "/Users/ryujun-yeong/projects/SLIPPECAT.github.io/assets/style.css"
```

Introduced off-palette color(s) #161b22, #0d1117, #e6edf3 in /Users/ryujun-yeong/projects/SLIPPECAT.github.io/assets/style.css — not in DESIGN.md

## 2026-07-31T09:13:16.715Z — keep-dark-mode-support-with-derived-pale

```omd-meta
id: pref_ms8q61da_d06aae0f
timestamp: 2026-07-31T09:13:16.715Z
scope: color
signal: user-statement
confidence: explicit
status: pending
source_agent: claude-code
source_context: "/Users/ryujun-yeong/projects/SLIPPECAT.github.io/assets/style.css"
```

Keep prefers-color-scheme dark mode support even though Wanted (the bootstrapped reference) has no evidenced dark variant in DESIGN.md. The dark palette (#161b22 canvas, #0d1117 subtle-surface, #e6edf3 heading, #58a6ff primary, etc.) is an intentional engineering extension that mirrors the same token relationships as the light DESIGN.md tokens (canvas/subtle-surface/heading/body/secondary/hairline/primary), not a new brand color choice. Do not flag or strip dark-mode tokens as drift; only re-derive them if the light tokens change.

## 2026-07-31T09:58:00.000Z — dont-overstate-role-frame-as-maintenance

```omd-meta
id: pref_ms8rw5dg_47e1af56
timestamp: 2026-07-31T09:58:00.000Z
scope: voice
signal: user-correction
confidence: explicit
status: pending
source_agent: claude-code
source_context: "index.html, _data/career.yml, DESIGN.md"
```

User corrected the 큐리온 work framing: the search API/system "설계·구현" (design/build) language overstated it — 큐리온 work should be framed as 유지보수 (maintenance), and the 다우기술 메일 검색엔진 line should be dropped entirely since there's no shippable result to point to. Also explicitly asked to remove the "백엔드 · 검색 엔지니어" hero kicker/title for now — it felt premature to claim. General rule: don't attach a professional title or "design/build" verbs to work unless the user is comfortable claiming it and there's a concrete shipped result; default to modest, literal verbs (유지보수, 참여) over senior-sounding ones (설계, 구현, 엔지니어) until corrected otherwise.

## 2026-07-31T10:05:00.000Z — dont-claim-specific-technical-tasks-at-c

```omd-meta
id: pref_ms8s090l_024d4b32
timestamp: 2026-07-31T10:05:00.000Z
scope: voice
signal: user-correction
confidence: explicit
status: pending
source_agent: claude-code
source_context: "index.html, _data/career.yml, DESIGN.md"
```

Follow-on correction: even "검색 시스템 유지보수" was too specific/certain — user said he didn't directly maintain the search system at 큐리온. When it's unclear exactly what technical work was done, don't assert a specific task/system at all; fall back to company + title + project names only (e.g. "책임연구원으로 근무했습니다", "파마브로스, 더자람 프로젝트 지원"). Prefer unclaimed, general phrasing over any specific verb (유지보수/설계/구현/개발) unless the user explicitly confirms the specific task.
