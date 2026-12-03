# Medical Aesthetics Workbench — Product Prototype

> **Status: prototype. The AI features are simulated. No model is connected.**
>
> `fetch(` appears 0 times in the file. Every "AI" output you see is front-end mock
> data. This page documents the product thinking, not an AI implementation.

## What this is

A three-role workbench design for a medical aesthetics clinic: consultant,
physician, and clinic director. Built as a single self-contained HTML file
(1.25 MB, ~11.9k lines, zero external requests).

| Role | Modules |
|---|---|
| Consultant | 9 — dashboard, patient 360, scheduling, consultation records, treatment plans, follow-up management, billing, reports, settings |
| Physician | 7 — waiting list, schedule, consultation, treatment execution, follow-up, reports, settings |
| Director | 7 — overview, business metrics, approvals, inventory, staff, configuration, audit |

## Why it is a prototype and not a product

During development I wrote a discrepancy audit comparing the implementation
against the specification: **16 gaps, 6 of them blocking.** That document is the
most useful thing here, more than the prototype.

Three examples, all found by static analysis rather than by trying it:

**1. Split data sources.** Patients lived in two parallel structures — a
`patients[]` array and a legacy `PATIENTS{}` object. Nine read sites referenced
the legacy one. Writes went to both. The effect: a write-back appeared to succeed
and then vanished on refresh. Root cause was leftover references from an earlier
iteration, not a design decision.

**2. State written to DOM, not to storage.** The "adopt AI suggestion" and
"commit to chart" flows modified the DOM and logged an audit line, but never
wrote to the store. The feature looked complete and persisted nothing.

**3. Specification contradicted the code.** The spec said a confirmed treatment
plan advances the patient to state P3. The state machine's own text said
"plan confirmed + quoted → awaiting treatment (P4)". Both cannot be true. This
needed a decision, not a merge, so it was escalated rather than silently
resolved.

## What it demonstrates

- Information architecture for a three-role system with different permissions
- Closing the business loop: consultation → plan → payment → treatment → follow-up
- Designing an AI assistant panel that does not over-reach: three sections
  (completed / suggested / needs human confirmation) instead of ten
- **Self-auditing before delivery** — writing the gap list myself rather than
  letting a reviewer find it

## What it does not demonstrate

- Any AI capability
- Data persistence (no backend, no durable store)
- Production readiness of any kind

## Why publish it as documentation rather than code

Shipping the file would be a mistake: a reader would reasonably assume the AI
features work. A screenshot plus this description makes the same point without
the false impression. The product thinking is the transferable part; the mock
data is not.

## Screenshots

Not included in this repository. The working file lives in a private workspace;
if you want to see it, ask and I will walk you through it live.
