# docs/updates: update log index

`progress.md` holds only work that is **not done yet**. Everything that *was* done (what changed, measured numbers, decisions, snapshots) is recorded here: **one batch file per month**, one entry per piece of work, each entry with a fixed-format ID and tags, and one row per entry in the index below.

> No TODOs here. If an entry mentions something still open, it only points to it (e.g. "open item: `progress.md` #3"); the item itself lives in `progress.md`.

## How to query

Run from the repository root:

| To find | Command |
|---|---|
| every entry, one line each | `rg -n "^## U-2" docs/updates` |
| entries of one type | `rg -n "^## U-2.*#done" docs/updates` |
| entries with a topic tag | `rg -n "^## U-2.*#<tag>" docs/updates` |
| one day or one month | `rg -n "^## U-202609" docs/updates` |
| the full text of one entry | `rg -n -A 60 "^## U-20260922-01" docs/updates` |
| any keyword | `rg -n "keyword" docs/updates` |

Without `rg`: `git grep -n "^## U-2" -- docs/updates`, or in PowerShell `Select-String -Path docs/updates/*.md -Pattern '^## U-2'`.

## Entry format

```markdown
## U-YYYYMMDD-NN · YYYY-MM-DD · one-line title · #type #topic

- **What**: ...
- **Result / numbers**: ...
- **Files**: `path` ...
- **Evidence**: commit, file:line, link ...
- **Open items**: none / see `progress.md` ...
```

- **ID**: `U-` + date + two-digit sequence for that day. IDs are never renumbered or reused, so code comments and other documents can cite them.
- **Type tag** (exactly one): `#done` finished `progress.md` item, `#snapshot` measurement or inventory, `#decision`, `#incident`, `#migration`, `#docs`, `#release`.
- Topic tags are free-form (`#mcp`, `#wayland`, ...).
- Keep conclusions, numbers, files and evidence; drop the reasoning trail and dead ends.

## Batch rules

1. One file per month: `docs/updates/YYYY-MM.md`. Append new entries at the end.
2. Over about 800 lines, continue in `YYYY-MM-b.md` (then `-c`) and list it in the batch table below.
3. **Claim the ID under a lock.** Several sessions may write this log at the same time (for example parallel autonomous runs), and without a lock two of them pick the same number:
   1. `mkdir docs/updates/.id-lock`. Creating a directory is atomic, so only one writer succeeds. If it already exists, someone else is claiming: wait a few seconds and retry. A lock older than 10 minutes is stale and may be removed.
   2. Find the day's last number with `rg -n "^## U-YYYYMMDD" docs/updates` and write the heading line and the index row.
   3. `rmdir docs/updates/.id-lock`, then fill in the body. Git never tracks the empty lock directory.
   4. Before committing, `rg -c "^## U-<your ID>" docs/updates` must report one match in total. If not, renumber your entry under the lock and fix its index row. Whoever merges a branch renumbers entries that reuse an ID.
4. **One line per index row**: title only (about 60 characters), no summary.
5. Never rewrite a recorded entry. Correct it with a new `#decision` or `#incident` entry and add "→ corrected in U-..." to the old one.

## When a `progress.md` item is done

In the same commit: delete the item from `progress.md`, add a `#done` entry here that names it, and add its index row.

---

## Index (newest first)

| ID | Date | Title | Tags | Batch |
|---|---|---|---|---|
| U-20261022-01 | 2026-10-22 | Give roadmap sections unique headings | #bugfix #deps #ci | [2026-10](2026-10.md) |
| U-20261001-01 | 2026-10-01 | Every workflow job has a timeout | #ci #tests | [2026-10](2026-10.md) |
| U-20260925-03 | 2026-09-25 | Redaction test builds its AWS example keys; setup.md link fix lands | #tests #security #docs | [2026-09](2026-09.md) |
| U-20260925-02 | 2026-09-25 | setup.md links the research-extensions doc that exists | #docs #tests | [2026-09](2026-09.md) |
| U-20260925-01 | 2026-09-25 | Dependabot waits 7 days before proposing a new release | #ci #security #deps | [2026-09](2026-09.md) |
| U-20260924-02 | 2026-09-24 | anyio 4.15.1 in the CI and runner locks | #deps #security | [2026-09](2026-09.md) |
| U-20260924-01 | 2026-09-24 | Workflows: no file names in shell, per-job permissions, pinned actions | #ci #security | [2026-09](2026-09.md) |
| U-20260923-06 | 2026-09-23 | attest-build-provenance v4 merged; peft 0.21 refused | #done #deps | [2026-09](2026-09.md) |
| U-20260923-05 | 2026-09-23 | prthinker mcp runs on mcp 1.x and 2.x; extra allows <3 | #done #mcp #compat | [2026-09](2026-09.md) |
| U-20260923-04 | 2026-09-23 | Three Actions bumps merged; transformers <6 refused | #done #deps | [2026-09](2026-09.md) |
| U-20260923-03 | 2026-09-23 | Dependabot backlog cleared; updates now target dev | #done #ci #deps | [2026-09](2026-09.md) |
| U-20260923-02 | 2026-09-23 | Keep the mcp extra on the 1.x SDK and test the server end to end | #done #mcp #bugfix | [2026-09](2026-09.md) |
| U-20260923-01 | 2026-09-23 | Write down what PyBreeze sends prthinker | #docs #pybreeze | [2026-09](2026-09.md) |
| U-20260922-06 | 2026-09-22 | Thesis v3.33 field caches refreshed | #done #paper | [2026-09](2026-09.md) |
| U-20260922-05 | 2026-09-22 | ContextBench cache under D:\tmp deleted by mistake | #incident #benchmarks | [2026-09](2026-09.md) |
| U-20260922-04 | 2026-09-22 | Drop the three old stashes | #done #housekeeping | [2026-09](2026-09.md) |
| U-20260922-03 | 2026-09-22 | Stop tracking .idea/ | #done #housekeeping | [2026-09](2026-09.md) |
| U-20260922-02 | 2026-09-22 | Ablation results included in thesis v3.33 | #done #paper | [2026-09](2026-09.md) |
| U-20260922-01 | 2026-09-22 | Adopt progress/architecture/docs-updates rules | #docs #migration | [2026-09](2026-09.md) |

## Batches

| File | Period | Entries |
|---|---|---:|
| [2026-10.md](2026-10.md) | 2026-10 | 1 |
| [2026-09.md](2026-09.md) | 2026-09 | 17 |
