# Environment Adaptation

Read this before scaffolding or restructuring, right after picking a mode. ICM assumes a real filesystem — a folder tree an agent can list, write to, and reorganize at runtime. Not every surface has one. Detect which surface you're in before choosing how to instantiate the form.

## Detect

- **Real filesystem** — bash/file-write tools are available (Claude Code, Cowork). The workspace can be actual numbered folders. Everything in SKILL.md and forms.md applies as written; nothing in this file changes.
- **Claude Project** — no bash/file-write tools, but there's a persistent Project with a Custom Instructions field and an uploaded Project Knowledge file set. No live folder tree; the agent reads whatever's uploaded, on every turn, flat.
- **Bare chat, no Project** — no persistence at all. Out of scope: don't scaffold an ICM here. If asked, say so and suggest a Project or a real-fs surface instead.

If unsure which of the first two you're in, ask rather than guess — the translation below only applies to the Project case, and applying it needlessly in a real-fs environment throws away numbering, live edit-in-place, and the rest of what makes ICM work.

## The translation (Project case only)

Every invariant still holds in spirit. What changes is the mechanism:

| Invariant | Real filesystem | Claude Project |
|---|---|---|
| Small, stable entry file | `AGENTS.md`, a file | Condensed into **Custom Instructions** — same job (where am I, where do I go), much smaller budget. Target under 200 words; this field has a hard length cap and competes with nothing else, so every word here is expensive. |
| Numbering encodes order | Folder prefixes (`01_research/`) | No folder to number. Encode order in the **file title itself**: `01-research-contract.md`, `02-script-contract.md`. Sort-by-name in the Knowledge panel becomes the only ordering signal — pick titles that sort correctly. |
| Folder-level contracts | A `CONTEXT.md` per folder | One uploaded file per contract, same content (Inputs / Process / Outputs / Check), just not nested inside anything — it's a flat sibling of every other uploaded file. |
| Factory vs. product | Separate top-level trees | Factory files (voice, rules, schema) are uploaded once and stay. Product — the per-run output — has **nowhere to live as a file the next stage reads automatically**. This is the real loss; see below. |
| Every step ends at a check | Human edits the file in place; next stage reads it | The person copies the model's output out of chat (or an artifact), edits it, and **re-uploads it** as a Knowledge file before the next stage can use it as input. Same check, one extra manual step, no way around it. No scripts run here, so a person or the model does each check. |
| Filesystem is the state machine | Scan `output/` for what exists | Nothing to scan. State is only whatever's currently uploaded — the Custom Instructions should say plainly "if file X isn't uploaded yet, we're before stage N" rather than promising a live status check. |
| Instantiate by copying | Copy a template folder | Copy a template *file*, rename it, fill it in, upload it as the new record/stage. Works fine — just file-to-file instead of folder-to-folder. |

## What this means for form choice

Pipeline (including several under one catalog) holds up reasonably well in a Project — few enough files that flat-and-uploaded doesn't get unwieldy, and the manual re-upload cost is paid once per stage boundary, not continuously.

Record library, Knowledge bundle, Context map, and System map lean harder on volume — many records, many nodes, many cards — and a flat upload list degrades faster as that count grows. They're not disqualified, but say so up front: "this form works here, but past roughly a dozen files the Knowledge panel stops being browsable and you'll want to move to a real filesystem." Don't discover that limit for the person after they've built forty node files.

## Restructure mode in a Project

"Existing folder to audit" can mean an existing Project's already-uploaded, already-messy file pile. The audit and classification steps (catalog / contract / factory / product / dead) apply unchanged — you're just classifying uploaded files instead of files-in-folders, and the migration map's "new path" column becomes "new filename + updated Custom Instructions row" instead of a folder move.
