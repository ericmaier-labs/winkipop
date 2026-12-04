# Winkipop .NET — Usage Guide

## Prerequisites

- .NET 10 SDK
- (Optional) An LLM provider key — Groq, xAI, Ollama (local), or GitHub Copilot. Mock mode works without any key.

## Build

```bash
dotnet build                                   # build everything
dotnet test                                    # run the full xUnit suite
```

Outputs two executables under the respective `bin/Debug/net10.0/` folders:
- `wkp-batch` — batch lifecycle manager
- `wkp-generate` — project scaffolding generator

## LLM provider setup

Set the env var your spec references. Default `api_key_env` is `GROQ_API_KEY`.

| Provider | Env var(s) | Notes |
|---|---|---|
| `groq` | `GROQ_API_KEY` | Default |
| `xai` | `XAI_API_KEY` (or whatever `api_key_env` says) | |
| `ollama` / `local` | — | Needs a running Ollama daemon; set `base_url` in spec |
| `copilot` | `COPILOT_API_KEY` → `GITHUB_TOKEN` → `gh auth token` | Falls back in that order |
| `mock` | — | Offline; deterministic stub responses |

Pass `--offline` to force mock mode regardless of spec.

## Batch CLI (`wkp-batch`)

Canonical lifecycle:

```bash
# 1. Register: parse spec, create dir tree, init governance DB
dotnet run --project src/Winkipop.Batch -- \
    --register --project-root ./work path/to/batch.yaml

# 2. Plan: have the lead produce plan.md for each job
dotnet run --project src/Winkipop.Batch -- \
    --plan --project-root ./work --offline path/to/batch.yaml
# flags: --job <id>  --force  --groq  --offline

# 3. Prep: report per-worker context status (stub/no-op by default)
dotnet run --project src/Winkipop.Batch -- \
    --prep --project-root ./work path/to/batch.yaml

# 4. Run: execute all jobs via the runtime engine
dotnet run --project src/Winkipop.Batch -- \
    --run --project-root ./work path/to/batch.yaml
# flags: --no-plan (skip plan.md check)  --no-prep-check  --groq

# 5. Review: lead reviews jobs in REVIEW state (if auto_approve disabled)
dotnet run --project src/Winkipop.Batch -- \
    --review --project-root ./work path/to/batch.yaml
# flags: --review-job <id>  --groq

# Utility
dotnet run --project src/Winkipop.Batch -- --status  --project-root ./work path/to/batch.yaml
dotnet run --project src/Winkipop.Batch -- --list    --project-root ./work
dotnet run --project src/Winkipop.Batch -- --cost-estimate path/to/batch.yaml
dotnet run --project src/Winkipop.Batch -- --purge   --project-root ./work path/to/batch.yaml
dotnet run --project src/Winkipop.Batch -- --register --reset --project-root ./work path/to/batch.yaml
```

### Directory layout after `--register`

```
<project-root>/batches/<batch-id>/
├── batch.yaml                    # copy of the spec
├── status.yaml                   # { id, status }
├── governance_data/task_master.db
├── workers/<worker-id>/
│   ├── agent.mdc                 # parsed by the runtime
│   └── knowledge/session/current.md
└── tasks/<job-id>/
    ├── spec.yaml
    ├── plan.md                   # written by --plan
    ├── review.md                 # written by --review
    ├── scratchpad/
    ├── output/
    └── human_input/
```

### Worker fallback

If no compiled agent DLL is found for a worker, the runtime instantiates a built-in `GenericWorkerAgent` that completes the task via the LLM (or a stub in offline mode). Drop a compiled per-agent DLL at `batches/<batch-id>/workers/<worker-id>/<worker-id>.dll` to override.

## Phase 12: Meeting Transcript to BatchSpec (`wkp-batch`)

Turn a meeting transcript into a governed batch spec without any LLM, ONNX, or database required. The Phase 12 subcommands use deterministic heuristics by default.

```bash
# 1. Ingest: extract proposals (3 strategy variants) from a transcript file
dotnet run --project src/Winkipop.Batch -- \
    ingest-transcript /path/to/meeting.txt \
    --source-id t-2026-05-27 \
    --title "Sprint Planning" \
    --data-dir .winkipop

# 2. Review the extracted proposals
dotnet run --project src/Winkipop.Batch -- \
    list-proposals --source-id t-2026-05-27 --data-dir .winkipop

# 3. Approve the chosen variant (conflicts are reported; use --force to supersede)
dotnet run --project src/Winkipop.Batch -- \
    approve-proposal ps-<id> --data-dir .winkipop

# 4. Materialize to a validated BatchSpec YAML
#    --write writes ./generated-specs/spec-<8hex>.yaml
#    File name, YAML id, and registered batch id are all the same spec id.
dotnet run --project src/Winkipop.Batch -- \
    materialize-proposal ps-<id> --write --spec-dir ./generated-specs --data-dir .winkipop

# 5. Register — goes through the same BatchManager.RegisterAsync boundary as hand-authored specs
dotnet run --project src/Winkipop.Batch -- \
    register ./generated-specs/spec-<8hex>.yaml --project-root ./work

# 6. Continue with the normal batch lifecycle
dotnet run --project src/Winkipop.Batch -- \
    --plan --offline --project-root ./work ./generated-specs/spec-<8hex>.yaml
```

### Proposal store

Proposals persist to `.winkipop/proposals.json` (or the directory set by `--data-dir`). This file survives across CLI invocations so the `ingest → list → approve → materialize → register` steps can happen in separate terminal sessions.

### Force-approving an alternative variant

```bash
# If a different variant was already approved:
dotnet run --project src/Winkipop.Batch -- \
    approve-proposal ps-<new-id> --force --data-dir .winkipop
# The previously-approved proposal becomes 'superseded'. Only one approved variant per transcript.
```

---

## Phase 15A: Execution Outcome Analysis (`wkp-batch`)

After a batch has been registered and executed, use the outcome analysis commands to get a deterministic, read-only summary of what happened: job completion counts, review churn, artifact discipline, and failure reasons.

**These commands never mutate governance state, never re-run jobs, never call an LLM, and never invoke `ApplyAsync`.**

### `analyze-outcome` — raw batch

Works for any batch, whether it came from a transcript proposal or a hand-authored YAML.

```bash
dotnet run --project src/Winkipop.Batch -- \
    analyze-outcome spec-a1b2c3d4 --project-root ./work

# With JSON output
dotnet run --project src/Winkipop.Batch -- \
    analyze-outcome spec-a1b2c3d4 --project-root ./work --json

# With proposal store linked (auto-discovers proposal → transcript chain)
dotnet run --project src/Winkipop.Batch -- \
    analyze-outcome spec-a1b2c3d4 --project-root ./work --data-dir .winkipop
```

**Options:**

| Option | Default | Description |
|--------|---------|-------------|
| `<batch-id>` | _(required)_ | The batch ID (same as the directory name under `batches/`) |
| `--project-root` | `.` | Root directory containing the `batches/` tree |
| `--json` | false | Print the full `ExecutionOutcomeSummary` as JSON instead of human-readable text |
| `--data-dir` | _(none)_ | Path to the proposal store. When supplied, the analyzer looks up any proposal linked to this batch |

**Example output:**

```
Execution Outcome Summary
Batch:    spec-a1b2c3d4
Proposal: ps-1234abcd
Transcript: meeting-2026-05-27
Outcome:  complete_with_warnings
Score:    0.78

Jobs:
  Total:         5
  Done:          4
  In Progress:   0
  Review:        0
  Failed:        1
  Rejected:      0
  Blocked:       0
  Human Waiting: 0

Audit:
  Accepted transitions: 12
  Rejected transitions: 2
  Review send-backs:    1

Artifacts:
  Declared deliverables: 6
  Produced artifacts:    7
  Undeclared artifacts:  1
  Missing deliverables:  0

Apply:
  Applied files:    unknown
  Skipped unsafe:   unknown

Warnings:
  - 1 undeclared artifact(s) produced.
  - 1 review send-back(s) recorded.
  - Apply result evidence not found.
```

### `analyze-proposal-outcome` — proposal-backed batch

Use this when the batch was registered through the Phase 12 transcript pipeline. In addition to printing the summary, it persists compact outcome metadata (`LastOutcomeKind`, `LastOutcomeScore`, `LastOutcomeAt`, `LastOutcomeDiagnostics`) back onto the proposal record without changing its lifecycle state (`registered` stays `registered`).

```bash
dotnet run --project src/Winkipop.Batch -- \
    analyze-proposal-outcome ps-aabbccdd --project-root ./work --data-dir .winkipop

# With JSON output
dotnet run --project src/Winkipop.Batch -- \
    analyze-proposal-outcome ps-aabbccdd --project-root ./work --data-dir .winkipop --json
```

**Options:**

| Option | Default | Description |
|--------|---------|-------------|
| `<proposal-id>` | _(required)_ | The proposal ID (e.g. `ps-aabbccdd`) |
| `--project-root` | `.` | Root directory containing the `batches/` tree |
| `--data-dir` | `.winkipop` | Path to the proposal store |
| `--json` | false | Print JSON instead of human-readable text |

**Error cases:**

```
# Proposal has no RegisteredBatchId (not yet materialized + registered):
Error: Proposal 'ps-aabbccdd' has no RegisteredBatchId. Materialize and register it first.

# Proposal ID does not exist in the store:
Error: Proposal 'ps-missing' not found.
```

### Outcome kinds

The `OutcomeKind` field is a string constant — one of:

| Kind | Meaning |
|------|---------|
| `not_started` | All jobs are in `pending` state; execution has not begun |
| `in_progress` | At least one job is actively running, in review, or approved |
| `complete` | All jobs reached `done` with no warnings |
| `complete_with_warnings` | All jobs reached `done` but warnings were recorded (e.g. undeclared artifacts, review churn, missing apply evidence) |
| `failed` | At least one job reached `failed` state |
| `human_waiting` | A send-back or rejection signal indicates the batch is waiting for human input |
| `needs_revision` | At least one job was permanently rejected and not all jobs are done |
| `blocked` | At least one job is in `blocked` state and not all jobs are done |
| `applied` | The batch effective status from the governance DB is `applied` |
| `unknown` | Batch directory not found, no jobs registered, or state cannot be determined |

### OutcomeScore

`OutcomeScore` is a float in `[0.0, 1.0]`. It is a **deterministic heuristic**, not an ML prediction.

```
score = CompletionRatio  (DoneCount / JobCount)
      - 0.20  if FailedCount > 0
      - 0.10  if RejectedCount > 0
      - 0.10  if ReviewSendBackCount > 0
      - 0.15  if MissingDeliverableCount > 0
      - 0.10  if UndeclaredArtifactCount > 0
      - 0.15  if SkippedUnsafeCount > 0
      clamped to [0.0, 1.0]
```

A score of `1.0` means every job completed, no failures, no rejections, no churn, and all declared deliverables were produced. Lower scores indicate problems that warrant review. The formula is intentionally simple and is documented as `v1` — it may be refined in later phases.

### Read-only guarantee

`ExecutionOutcomeAnalyzer` is strictly read-only:

- It **reads** the governance DB, task directories, `spec.yaml` files, `manifest.json` files, and `apply_results/latest.json`.
- It **never** calls `GovernanceApi.TransitionJobAsync`, `SetBatchStatus`, or `SetBatchLifecycleStatus`.
- It **never** calls `BatchManager.ApplyAsync`, `RunAsync`, or `RegisterAsync`.
- It **never** modifies any files in the batch directory.
- The only write that happens is `SetExecutionOutcomeAsync` on the proposal record (metadata only, lifecycle state preserved), and only when `analyze-proposal-outcome` is used.

---

## Phase 15B: Durable Apply Result Records

`ApplyAsync` now writes a JSON record after every apply invocation. This makes apply evidence available to later outcome analysis without re-running or re-applying anything.

### Where the record lives

```
batches/<batchId>/apply_results/
  latest.json                              — always the most recent apply result
  apply-20260528T143012.1234567Z.json      — timestamped history file
```

`latest.json` is a copy (not a pointer) so the analyzer can read it with a single open.

### What the record contains

| Field | Meaning |
|-------|---------|
| `Status` | `applied`, `apply-blocked`, or `apply-noop` |
| `AppliedFileCount` | Number of files actually copied to the project root |
| `SkippedNotDoneCount` | Jobs not yet in `done` state — their files were not copied |
| `SkippedNotDeclaredCount` | Files present in output but not in the job's `deliverables` list |
| `SkippedUnsafeCount` | Files blocked by path-escape, hash-mismatch, or empty-path checks |
| `AppliedFiles` | List of relative paths that were applied |
| `Warnings` | Per-file warning messages emitted during apply |
| `ApplySucceeded` | `true` when at least one file was applied and no unsafe skips occurred |

### Outcome analysis with apply evidence

Once `latest.json` exists, `analyze-outcome` automatically reads it:

```
Apply:
  Applied files:    3
  Skipped unsafe:   0
```

Without the record (batch not yet applied), outcome analysis still works and reports:

```
Apply:
  Applied files:    unknown
  Skipped unsafe:   unknown
```

A malformed `latest.json` adds a diagnostic message and leaves apply fields as `unknown` without failing the analysis.

---

## Phase 15C: Forecast-vs-Actual Calibration (`wkp-batch`)

After a batch finishes, `calibrate-proposal` compares what the proposal pipeline predicted (quality score, cost confidence) against what actually happened (job outcomes, failures, review churn, artifact discipline). The result is a **deterministic, non-ML calibration record** stored on the proposal.

```bash
wkp-batch calibrate-proposal ps-<id> --project-root ./work --data-dir .winkipop

# With JSON output
wkp-batch calibrate-proposal ps-<id> --project-root ./work --data-dir .winkipop --json
```

**Options:**

| Option | Default | Description |
|--------|---------|-------------|
| `<proposal-id>` | _(required)_ | Proposal ID (e.g. `ps-aabbccdd`) |
| `--project-root` | `.` | Root directory containing the `batches/` tree |
| `--data-dir` | `.winkipop` | Path to the proposal store |
| `--json` | false | Print JSON instead of human-readable text |

**Example output:**

```
Forecast vs Actual Calibration
Proposal: ps-aabbccdd
Batch:    spec-12345678
Kind:     underestimated_risk
Score:    0.45

Forecast:
  Quality/confidence: 0.90
  Estimated cost: $0.0123
  Estimated tokens: 24500

Actual:
  Outcome: failed
  Outcome score: 0.45
  Review send-backs: 2
  Failed jobs: 1
  Missing deliverables: 1

Signals:
  - Forecast risk low but actual execution showed significant problems.
  - Review churn exceeded expected complexity.
  - Missing deliverables indicate acceptance criteria/spec mismatch.
```

### Calibration kinds

| Kind | Meaning |
|------|---------|
| `accurate` | Forecast risk band matched actual execution risk |
| `optimistic` | Forecast risk was low but failures/rejections occurred |
| `pessimistic` | Forecast risk was high but batch completed cleanly |
| `underestimated_risk` | Actual risk exceeded forecast risk by ≥ 0.25 |
| `overestimated_risk` | Forecast risk exceeded actual risk by ≥ 0.25 |
| `insufficient_data` | Proposal has no quality score or cost confidence to compare |
| `unknown` | Default (should not appear after calibration runs) |

### Calibration score

`CalibrationScore` is a float in `[0.0, 1.0]`. It is a **deterministic closeness heuristic**, not an ML prediction:

```
CalibrationScore = 1.0 - |actualRisk - forecastRisk|
clamped to [0.0, 1.0]
```

A score of `1.0` means the forecast perfectly predicted actual risk. Lower scores indicate the forecast was farther from reality.

### Actual risk formula

```
actualRisk =
    0.25  if FailedCount > 0
  + 0.20  if RejectedCount > 0
  + 0.20  if ReviewSendBackCount > 0
  + 0.15  if AuditRejectedCount > 0
  + 0.10  if MissingDeliverableCount > 0
  + 0.10  if SkippedUnsafeCount > 0
  (clamped to [0.0, 1.0])
```

### Forecast risk formula

```
forecastRisk = 1.0 − Quality.OverallScore   if Quality exists
             = 1.0 − CostForecast.Confidence if CostForecast exists (and Quality absent)
             = null                           → insufficient_data
```

### What gets persisted

`calibrate-proposal` stores compact metadata on the proposal without changing its lifecycle state:

| Field | What it records |
|-------|----------------|
| `LastCalibrationKind` | Classification string (see table above) |
| `LastCalibrationScore` | Closeness score `[0, 1]` |
| `LastCalibrationAt` | When calibration was last run |
| `LastCalibrationSignals` | Short signal strings explaining the classification |

---

## Phase 15D: Proposal Correction Memory (`wkp-batch`)

Correction memory stores concise, human-authored notes tied to a generated proposal — what was wrong, what was missing, or what needed clarification. It is **append-only evidence**; it does not automatically change future proposals or generator behavior.

### Adding a correction

```bash
wkp-batch add-proposal-correction ps-<id> \
  --summary "Extractor job should depend on transcript chunker completion." \
  --kind missing_dependency \
  --tag dependency --tag transcript-extraction \
  --job extractor \
  --field dependencies \
  --author alice \
  --data-dir .winkipop
```

| Option | Default | Description |
|--------|---------|-------------|
| `<proposal-id>` | _(required)_ | Proposal ID to attach the correction to |
| `--summary` | _(required)_ | Short human-written description of the correction |
| `--kind` | `general` | Correction kind (see table below) |
| `--tag` | _(none)_ | Tag(s), comma-separated |
| `--job` | _(none)_ | Affected job ID(s), comma-separated |
| `--field` | _(none)_ | Affected field(s), comma-separated |
| `--author` | _(none)_ | Author name |
| `--data-dir` | `.winkipop` | Proposal store directory |

On success, prints the generated correction ID (`pcm-<timestamp>-<hash>`).

### Listing corrections

```bash
# By proposal
wkp-batch list-proposal-corrections ps-<id> --data-dir .winkipop

# By transcript (returns all corrections for any proposal from that transcript)
wkp-batch list-proposal-corrections --transcript-id t-2026-05-28 --data-dir .winkipop
```

### Correction kinds

| Kind | Meaning |
|------|---------|
| `general` | Unclassified correction |
| `missing_job` | A necessary job was absent from the proposal |
| `extra_job` | A job was included that should not have been |
| `wrong_dependency` | A declared dependency was incorrect |
| `missing_dependency` | A dependency was omitted |
| `wrong_owner` | Job or artifact owner was wrong |
| `weak_acceptance_criteria` | Acceptance criteria were vague or incomplete |
| `missing_risk` | A risk factor was not identified in the proposal |
| `over_scoped` | Proposal included too much work |
| `under_scoped` | Proposal did not capture enough work |
| `human_clarification_needed` | Proposal needed clarification before execution |
| `cost_forecast_wrong` | Cost estimate was significantly off |
| `quality_forecast_wrong` | Quality score was inconsistent with actual outcome |
| `artifact_discipline_issue` | Declared deliverables did not match produced artifacts |

### What a correction includes

Each `ProposalCorrectionMemory` record captures:
- Proposal ID, transcript ID, batch ID, strategy
- `CorrectionKind` and `Summary`
- `Tags`, `AffectedJobIds`, `AffectedFields`
- `OutcomeKind`/`OutcomeScore` and `CalibrationKind`/`CalibrationScore` — copied from the proposal at the time the correction is added, if available
- `Author`, `CreatedAt`

### Storage

Corrections are written to `.winkipop/proposal-corrections.json` (separate from `proposals.json`) via an atomic write (`.tmp` → rename). Corrections are append-only; no existing correction is ever overwritten.

### Privacy guidance

Correction memory must not include:
- Full transcript or conversation text
- Full generated artifacts or scratchpad content
- Private secrets or credentials

Only include: proposal/batch/transcript IDs, correction kind, a short summary, job IDs, field names, and tags.

### Deterministic hint generator

`ProposalCorrectionHintGenerator` produces **unsaved** candidate hints from outcome and calibration data. Hints are returned as a list — they are never persisted automatically. Use them to review what corrections might be appropriate, then add them manually via `add-proposal-correction`:

| Trigger | Suggested kind |
|---------|---------------|
| `MissingDeliverableCount > 0` | `artifact_discipline_issue` |
| `ReviewSendBackCount > 0` | `human_clarification_needed` |
| `CalibrationKind == underestimated_risk` | `quality_forecast_wrong` |

---

## Generator CLI (`wkp-generate`)

Scaffold a fresh project from a `ProjectSpec` YAML:

```bash
dotnet run --project src/Winkipop.Generator -- \
    --spec path/to/project.yaml \
    --output-root ./generated
# --dry-run    prints summary without writing files
```

Emits per-agent `<PascalId>Agent.cs` stubs + `.cursor/rules/<id>.mdc` definitions + `README.md`. All generated C# is validated via Roslyn before write — any syntax error aborts with `InvalidOperationException`.

## Quick smoke test (offline)

```bash
mkdir -p /tmp/wkp && cp <some>/gp-100.yaml /tmp/wkp/
dotnet run --project src/Winkipop.Batch -- --register --project-root /tmp/wkp /tmp/wkp/gp-100.yaml
dotnet run --project src/Winkipop.Batch -- --plan --offline --project-root /tmp/wkp /tmp/wkp/gp-100.yaml
dotnet run --project src/Winkipop.Batch -- --run  --no-prep-check --project-root /tmp/wkp /tmp/wkp/gp-100.yaml
dotnet run --project src/Winkipop.Batch -- --status --project-root /tmp/wkp /tmp/wkp/gp-100.yaml
```

Expected final status: `complete`.

## Live run (Groq example)

```bash
export GROQ_API_KEY=sk-...
dotnet run --project src/Winkipop.Batch -- --plan --groq --force --project-root ./work batch.yaml
dotnet run --project src/Winkipop.Batch -- --run  --groq --project-root ./work batch.yaml
```

## Solution layout

| Project | Role |
|---|---|
| `Winkipop.SpecParser` | YAML → `ProjectSpec` / `BatchSpec` |
| `Winkipop.Knowledge` | Knowledge manifests + session context |
| `Winkipop.Governance` | EF Core + SQLite WAL, `GovernanceApi` trust boundary |
| `Winkipop.Agents` | `BaseAgent`, `WorkerAgent`, `LeadAgent`, `GenericWorkerAgent`, LLM clients |
| `Winkipop.Runtime` | `RuntimeEngine` (topological exec), `AgentLoader`, communication + consult |
| `Winkipop.Batch` | `wkp-batch` CLI + `BatchManager` |
| `Winkipop.Generator` | `wkp-generate` CLI + 4-stage pipeline with Roslyn validation |
| `Winkipop.Tests` | xUnit suite (governance, agents, batch, spec parser, context, Phase 12) |
| `Winkipop.Web.Tests` | GUI regression harness (bUnit component tests + Playwright E2E) |

## Troubleshooting

- **`Agent class not found for id ...`** — there is no `.mdc` at `batches/<id>/workers/<worker>/agent.mdc`. Re-run `--register`.
- **`Missing API key for <provider>`** — set the env var declared in the spec's `llm.api_key_env`, or use `--offline` / provider `mock`.
- **`Plans required. Missing/empty plan.md ...`** — run `--plan` first, or pass `--run --no-plan` to skip the check.
- **`table "tasks" already exists`** — stale SQLite pool after DB path reuse; `GovernanceApi.ResetForTests()` clears it (already called in test fixtures).
- **Review does nothing** — `auto_approve_reviews: true` in the spec skips the REVIEW state entirely; set it to `false` to exercise the lead review path.
