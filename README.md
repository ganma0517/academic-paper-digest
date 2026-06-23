# academic-paper-digest

> A Claude Code skill that turns a single academic paper PDF into a **structured Mandarin report** with APA 7th citations, per-reference online verification, and a theory-literature relationship diagram.
> 把一篇學術論文 PDF 整理成結構化繁體中文報告：含 APA7 引用、逐筆參考文獻連網查證、理論—文獻關係圖（Mermaid）。

---

## What it does

- Reads any academic paper PDF and extracts key information (title, authors, DOI, abstract, methods, findings)
- **Verifies every reference** against Crossref — catching fake DOIs, wrong authors ("author swapping"), and retracted papers
- Produces a consistent 8-block Markdown report saved to `~/Downloads/`
- Builds a Mermaid diagram of how the paper's theory is constructed across three layers: theoretical sources → operationalization → relationship to findings

Trigger: just hand Claude a paper PDF (or DOI) and say "整理這篇" or "make a digest of this paper."

---

## Workflow

```
┌──────────────────────────────────────────────────────────────┐
│ Step 1 · Read PDF                                             │
│   Read tool (paginated for >10 pages)                        │
│   Priority: title page, abstract, references list             │
└────────────────────────┬─────────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────────┐
│ Step 2 · Produce 8-block report                               │
│   1 Article info (APA7)    2 Abstract (Chinese paraphrase)   │
│   3 Research question      4 Theoretical framework           │
│   5 Methods & findings     8 Notes & concerns                │
└────────────────────────┬─────────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────────┐
│ Step 3 · Per-reference verification  ← ANTI-HALLUCINATION    │
│                                                               │
│   Transcribe references verbatim from PDF                     │
│   → Build JSON (id / authors / year / title / journal / doi) │
│   → python3 scripts/verify_refs.py refs.json (Crossref)      │
│                                                               │
│   AUTHOR_MISMATCH  → flag ❌  (author swapping detected)     │
│   DOI_INVALID      → flag ❌  (fabricated DOI)               │
│   AUTHOR_UNKNOWN   → flag ⚠️  (Chinese journal, manual check)│
│   VERIFIED         → ✅  (write authoritative citation)       │
│                                                               │
│   + JCR tier (Q1–Q4) + SSCI/SCI status for each ✅           │
└────────────────────────┬─────────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────────┐
│ Step 4 · Theory-literature diagram (Mermaid graph TD)         │
│   L1: Theoretical sources (seminal works)                     │
│   L2: Operationalization sources (scales, variables)          │
│   L3: Relationship to findings (supported / challenged)       │
└────────────────────────┬─────────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────────┐
│ Step 5 · Archive & report                                     │
│   ~/Downloads/<FirstAuthorYear>_digest.md                     │
│   Summary: verified / uncertain / not-found counts           │
└──────────────────────────────────────────────────────────────┘
```

---

## Anti-hallucination strategy

The most insidious error in paper summaries is not fabricating the paper itself, but **misattributing a citation** (right title, wrong authors) or **silently skipping verification** (making unchecked references look verified).

| Defense | What it blocks |
|---|---|
| **Verbatim transcription** | References are copied character-by-character from the PDF, never reconstructed from the model's memory |
| **Crossref API verification** | `verify_refs.py` retrieves authoritative author list and DOI from Crossref — catches swapped authors, invalid DOIs |
| **Author-match required** | Title match alone is NOT sufficient for ✅; authors must also match. The #1 hallucination is "right title, wrong first author." |
| **Explicit status labels** | Every reference gets `✅ verified / ❓ uncertain / ❌ not found`. `❌` is flagged as possible fabricated citation. |
| **Rate limit honesty** | If the network is unavailable, references are marked "verification incomplete" — never silently skipped to look clean |
| **Large reference sets** | For >30 references, core theoretical citations are verified first; the rest are explicitly noted "not individually verified" |

---

## Report template (8 blocks)

| Block | Content |
|---|---|
| 1. Article info | APA 7th full citation · DOI · journal · JCR tier |
| 2. Abstract | Chinese paraphrase (not verbatim translation) |
| 3. Research questions / hypotheses | |
| 4. Theoretical framework | |
| 5. Methods & findings | design · sample · variables · analysis · key results |
| 6. Reference verification table | per-reference: APA · in-text page · journal · JCR · SSCI · status · source |
| 7. Theory-literature diagram | Mermaid `graph TD` + correspondence table |
| 8. Notes & concerns | method limitations · suspicious citations · pending checks |

---

## File layout

```
academic-paper-digest/
├── SKILL.md                        Full 5-step workflow + verification rules
├── references/
│   ├── apa-format.md               APA 7th format rules + examples by source type
│   └── verification.md             Tool priority, JCR query, retraction check
└── scripts/
    └── verify_refs.py              Crossref / doi.org verifier (pure stdlib, no install)
```

---

## Quick start

```bash
git clone <this-repo-url> ~/.claude/skills/academic-paper-digest
```

Restart Claude Code, then hand Claude a PDF:

> *"整理這篇論文：[drag paper.pdf here]"*
> *"Make a digest of this paper and verify all references."*

Output goes to `~/Downloads/<FirstAuthor><Year>_digest.md`.

---

## Dependencies

| Tool | Purpose | Notes |
|---|---|---|
| `python3` | `verify_refs.py` | Pre-installed on macOS; needs `certifi` for SSL (auto-fallback without it) |
| `firecrawl` MCP | Manual verification branch for unresolved refs | Optional but recommended |

---

## When to use / not use

**Use:** digesting any academic journal article or conference paper PDF; verifying whether references in a paper are real; building a theory map of how a paper constructs its argument.

**Don't use:** multi-paper literature synthesis → `literature-review-hardened`; single-paper forensic decomposition with full grounding conditions → `literature-single-paper-decompose`; course syllabus design → `course-syllabus`.

---

## 中文摘要

把一篇學術論文 PDF 整理成結構化的繁體中文報告。核心流程：① 讀取 PDF → ② 產出 8 區塊報告（APA7 書目、摘要、研究問題、理論建構、方法與發現）→ ③ **逐筆連網查證參考文獻（verify_refs.py：擋張冠李戴、假 DOI、撤稿）** → ④ 建立理論—文獻三層關係圖（Mermaid）→ ⑤ 存檔到 `~/Downloads/`。

防幻覺核心：書目從 PDF **逐字謄寫**（不靠記憶），Crossref 取回**權威作者列**核對——標題符合 ≠ 已驗證，作者也要相符才能標 ✅。

---

*Provided as-is · MIT*
