# Hi, I'm Liu Jitao

**AI Product / AI Application engineer in the making.** Currently an AI product intern in medical aesthetics, working on agent pipelines, competitive-intelligence systems and internal AI tooling.

I care about one thing in AI systems: **making them fail loudly instead of quietly**. Most of what I've built is less about "AI" and more about the plumbing that stops a plausible-looking wrong answer from reaching a user.

---

## Selected Work

**Document automation** — turning document production into a gated pipeline

| Project | What it is | Why it's interesting |
|---|---|---|
| [complex-doc-engine](https://github.com/solataloc/complex-doc-engine) | State-machine driven engine that turns a configuration table plus a rule library into a set of cross-referenced documents | Three stages are hard-blocked until the previous one is confirmed; every cited regulation must be independently retrievable, or generation stops |
| [doc-agent-skill](https://github.com/solataloc/doc-agent-skill) | The agent-side protocol: when writing may start, what may be written, what may be said | Configuration table first, facts and rules on separate tracks, whitelisted chat surface. Ships an executable config-table validator with 16 tests |
| [doc-output-gates](https://github.com/solataloc/doc-output-gates) | Deterministic gates that run after generation | Message-noise detection, placeholder residue, stage guards backed by evidence rather than intent |

**Intelligence and data**

| Project | What it is | Why it's interesting |
|---|---|---|
| [daily-intel-pipeline](https://github.com/solataloc/daily-intel-pipeline) | Deduplication core for a daily industry-intelligence feed | Four dedup rules, two guard rails (date-token and entity conflict), trust-tiered survivor selection, and a merge that keeps every source |
| [people-flow-board](https://github.com/solataloc/people-flow-board) | Single-page board for headcount, leadership changes and hiring signals | Confirmed and derived figures are kept strictly apart; a test fails if the two calibrations of the same metric ever get reconciled |
| [public-intel-dashboard](https://github.com/solataloc/public-intel-dashboard) | Two single-page intelligence dashboards on listed medical-aesthetics device makers (InMode / Alma) | Every figure resolves to an SEC or HKEX filing; confirmed and inferred never share a visual treatment. Ten data-contract assertions fail the build when provenance, a formula or a unique id goes missing |

**Agent applications and prototypes**

| Project | What it is | Why it's interesting |
|---|---|---|
| [meeting-task-tracker](https://github.com/solataloc/meeting-task-tracker) | Local-first web tool: meeting transcript -> structured, traceable tasks | Three programmatic gates make LLM extraction verifiable; an audit row on every state change; golden regression suite |
| [ai-project-portfolio](https://github.com/solataloc/ai-project-portfolio) | Methodology skills plus four runnable skeletons: prompt, prototype, data and execution layers | Each project is rewritten around a generic problem rather than copied from real work; limitations are stated, not hidden |
| [clinic-workbench](https://github.com/solataloc/clinic-workbench) | Single-file, three-role clinic workbench prototype | Sliced sources assembled by a build script that enforces a structural gate. **Prototype**: all data is mock, no model is connected |
| [rag-research-agent](https://github.com/solataloc/rag-research-agent) | Document Q&A over RAG (ChromaDB + sentence-transformers) | Where I learned chunking, embedding and retrieval. **Learning project** -- small and imperfect, kept as a record of the learning path |

> **Repository status:** every repository above except `rag-research-agent` and `public-intel-dashboard` is a clean-room rebuild or a sanitised extract: credentials removed, real business data, third-party personal data and company identifiers excluded, figures replaced with synthetic ones. Where a repo is a prototype rather than a working system, its README says so.
>
> `public-intel-dashboard` goes the other way on purpose. Its subjects are public companies and its contents are regulatory filings, so the real names stay: renaming the company would not sanitise the data, it would fabricate a regulatory record. What it does exclude is everything that was never public in the first place -- no internal analysis, no contact details, no non-disclosed figures.
>
> Product prototypes and design docs are documented rather than published as code:
> [medical-aesthetics workbench prototype](projects_workbench-prototype.md) — a three-role
> clinic workbench design. The useful part is the self-written gap audit, not the mock UI.

---

## Core Skills

**Actually used, in shipped code**

- Python · Flask · SQLite · REST API design
- LLM API integration (OpenAI-compatible): structured JSON output, temperature control, prompt versioning
- Anti-hallucination validation: grounding checks, deterministic post-processing, audit logging
- State machines as a correctness mechanism: staged gates, explicit refusal states, resumable checkpoints
- Data pipelines: collection, deduplication, fingerprinting, source-trust tiering
- Web automation, headless-browser probing, local ASR (faster-whisper)
- Single-file HTML/JS applications, inlined SVG data visualization
- Windows ops: launch scripts, scheduled tasks, background service supervision

**Learning / in progress**

- FastAPI · SQL beyond SQLite · Docker · tool-calling patterns · agent workflow design

---

## How I Work

- **Audit before polish.** My most-used artifact in a project is a discrepancy report, not a README. On the workbench project I wrote up 16 gaps between spec and implementation, 6 of them blocking, before writing any code.
- **Silent failure is the enemy.** If a stage can return zero, it writes a row saying why. On the intelligence pipeline, rejected items go to their own table with a reason; that's what makes "why was the count low today" answerable instead of guessable.
- **Honest over impressive.** I'd rather ship a limitation list than a feature list that breaks on contact with an interviewer.

---

## Currently

- Building AI tooling for a medical-aesthetics group
- Learning FastAPI and Docker properly
- Writing about agent reliability, mostly for myself

MIT licensed.
