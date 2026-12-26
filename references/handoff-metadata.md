# Handoff metadata — making trust legible between stages

Optional hardening. ICM tells an agent *where* to look; it never tells the agent whether what it finds is current, whether a human actually signed off, or whether the number in it was computed or guessed. This file closes that gap using the Open Knowledge Format (OKF) — Google Cloud's markdown+YAML convention for labeling knowledge ([v0.3 spec](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md); v0.3 announced 2026-11-18).

ICM is **position-addressed**: where a file sits says what stage it belongs to. OKF is **label-addressed**: what a file's header says is what it is. They compose cleanly — OKF headers on ICM stage outputs, nothing else changes.

## Do not reach for this by default

Most workspaces should not. A three-stage content pipeline where one person runs every stage in an afternoon gets nothing from provenance frontmatter but maintenance burden — and the skill's own "don't over-structure" guardrail applies to metadata exactly as it applies to folders.

Add it when at least one is true:

- **Consequences.** Outputs feed decisions with money, legal, or compliance weight. A wrong number that looks confident is worse than a missing one.
- **Re-runs against moving source data.** Stage 2's output is still sitting in `output/` from March; it is now July. Nothing in plain ICM stops stage 3 from consuming it.
- **More than one person, or an agent running unattended.** The human gate happened — but a later reader cannot tell.
- **The workspace emits reference material another workspace consumes.** L3 that travels needs a label saying what it is and when it expires.

Add only the fields that earn their place. `stale_after` alone, on one input, is a legitimate stopping point.

## The fields

Only `type:` is required by OKF. Everything below is optional; pick what you need.

```yaml
---
type: Reconciled Ledger          # required — free-form, you name your own types
title: Smith Bakery Q4 Books
status: stable                   # draft | stable | deprecated
generated: { by: agent/reconciler, at: 2026-02-15T11:00:00Z }
verified:
  - { by: human:sara, at: 2026-02-15T14:30:00Z }
  - { by: process:balance-check, at: 2026-02-15T14:31:00Z }
stale_after: 2026-04-15          # absolute YYYY-MM-DD, not a TTL
sources:
  - id: raw-intake
    resource: ../01_intake/output/bank_transactions.md
    title: Raw Bank Transactions 2025
---
```

Field notes that matter:

- **`verified:` is a list.** Each entry is `{ by, at }`. `by` is an actor string — `human:name`, `agent/name`, `process:name`. This is the important one for ICM: it is **the human gate, written down**. Invariant 6 requires a person as the check where an output carries money, tax, legal or compliance weight; a `verified` entry with a `human:` actor is that fact made checkable by the next stage instead of assumed. A script or model check still writes `check.md`, and may add a `process:` entry. A single mapping (`verified: { by: …, at: … }`) is also valid, but prefer the list — a human sign-off and a machine check are two different entries.
- **A sign-off expires when the output is regenerated.** A `verified` entry counts only if its `at` is on or after `generated.at`. Older entries stay as history. Regenerating after a source change therefore needs a new sign-off.
- **Only `human:` counts as a person.** A `team:` actor (new in v0.3) is not a person's sign-off.
- **`stale_after:` is an absolute date, deliberately.** Not a TTL. Staleness becomes a plain date comparison with no reference to when the file happened to be read.
- **`sources:` is provenance, and it is the audit trail.** Relative paths to the upstream stage outputs this was derived from, resolved from the file that holds them (v0.3; a leading `/` means the bundle root). When someone asks "where did this figure come from," the chain walks backward without anyone remembering.
- **`generated:` is a single mapping**, unlike `verified:`.

## Wiring it into a stage contract

The metadata is inert unless a contract tells the agent to read it. Two additions to the standard Inputs / Process / Outputs / Check shape:

```markdown
## Inputs
- Working (this run): ../02_reconciliation/output/reconciled_ledger.md
  - Before using: check `stale_after` against today. If past, STOP and report — do not compute on expired books.
  - Before using: check `verified` contains a `human:` entry with `at` on or after `generated.at`. If absent, the stage-2 check has not happened. STOP.
- Reference (every run): ../../_config/chart_of_accounts.md

## Outputs
- tax_computation_draft.md → output/, carrying: type, generated, sources (pointing at every input above), stale_after
```

Two rules keep this honest:

- **The agent writes `generated:` and `sources:`. It never writes a `human:` entry in `verified:`.** An agent asserting a human verified something is the one failure that makes the whole mechanism worthless. The person adds that line when they finish reviewing — or a script does, on their explicit action.
- **A failed check stops the pipeline; it does not branch around it.** Auto-routing to a remediation stage on a stale input is automated mid-pipeline branching, which is where ICM loses (see Guardrails in `SKILL.md`). Stop and report. The human decides.

## Deterministic stages — when the model must not compute

The sharpest version of the problem: an LLM asked for a tax liability, a reconciliation total, or a dosage will produce a confident number. It has no way to signal it estimated rather than calculated.

ICM's stage contract has no way to say *this stage's Process is a script, not a judgment call*. OKF's **Attested Computation** type is that missing declaration — it binds a sanctioned calculation to a runtime, typed parameters, the code, an executor, and a deterministic checker:

```yaml
---
type: Attested Computation
title: Federal Business Income Tax Calculation
status: stable
runtime: python
parameters:
  - { name: net_income, type: float, required: true }
  - { name: deductions, type: float, required: true }
computation: ../../_config/computations/tax_2025.py   # the sanctioned code itself
executor:
  resource: ../../_config/skills/run-python.md        # the harness that runs it
  receipt: [run_id, input_values, calculated_tax]     # what the run must report back
attester:
  resource: ../../_config/attesters/verify_tax.py     # deterministic re-check of the receipt
---
```

`computation:` is the code. `executor.resource` is the harness that invokes it and `executor.receipt` names the fields the run must emit. `attester.resource` is a separate deterministic script that re-checks the receipt afterward. Keep those three distinct — collapsing `computation` into `executor` is the easy mistake, and it removes the thing being attested.

The plain-ICM version of the same discipline, if you want the pattern without the vocabulary: the stage's **Process is one numbered step — "run `<script>` with these inputs"** — its **Outputs carry the script's actual output verbatim**, and its **Check verifies the receipt, not the reasoning**. The model orchestrates; it does not arithmetic. That much is worth doing even in a workspace using none of the rest of this file.

Where this fits the existing invariants: this is invariant 9 ("status lives on disk") extended one step — the script is deterministic, so its output is a fact about the inputs rather than a model artifact, and re-running it is free.

## L3 reference material as a portable bundle

`core.md` defines L3 as the factory — voice, schema, rules, stable across runs. `forms.md` has several pipelines sharing one reference layer. Neither says how L3 travels *between* workspaces, so in practice it gets copied and drifts, against invariant "one home per fact; a link beats a copy."

An OKF bundle is just a directory of markdown files, each with a `type:`. That makes a shared L3 layer publishable once and mounted into many workspaces' `references/` — the same fact, one home, several consumers. Worth doing when the same reference material is already living in three places, or when someone outside the workspace needs to consume it. Not worth doing for one workspace's `voice.md`.

This also gives an answer to the request the ICM forms handle badly: **static, portable, cross-team knowledge that is not sequenced.** If the goal is knowledge other systems consume rather than a pipeline that runs, a flat labeled OKF bundle beats a numbered ICM tree. Say so rather than reaching for the Knowledge bundle form by reflex.

## Walk test additions

When a workspace uses this file, add to the standard walk:

- Pick any stage output. Can a cold agent tell who produced it, when, from what, and whether a human signed off — without opening another file?
- Pick any contract whose input carries `stale_after`. Does the contract say what to do when the check fails, and is that answer "stop," not "route elsewhere"?
- Does any agent-written step claim a `human:` verification? That is a defect, not a shortcut.
- Any stage producing a load-bearing number: is it computed by a named script, or by the model?
