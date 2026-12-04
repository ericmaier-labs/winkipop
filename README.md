# Winkipop — Agentic Spec Factory

Winkipop is a spec-driven, governance-enforced agentic orchestration platform built on .NET 10. It coordinates heterogeneous AI agents (LLM-backed workers, lead planners, human reviewers) through a structured batch-job pipeline with full audit trail, artifact provenance, and a multi-store knowledge base. The runtime is designed to be trustworthy enough for supervised execution against real branches and progressively hardened toward autonomous operation.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         INPUT CHANNELS                                   │
│                                                                           │
│   Meeting Transcript ──┐   YAML BatchSpec ──┐   Human Upload / Edit ──┐ │
│   (Phase 12 — wkp-batch│   (primary today)  │   (Blazor Web UI)       │ │
└───────────────────────┬┘───────────────────┬┘───────────────────────┬─┘ │
                        │                    │                         │    
                        ▼                    ▼                         ▼    
              ┌──────────────────────────────────────────────────────────┐  
              │             Winkipop.SpecParser                          │  
              │   YAML → BatchSpec / JobSpec / AgentSpec (+ validation) │  
              └──────────────────────────┬───────────────────────────────┘  
                                         │                                   
                                         ▼                                   
              ┌──────────────────────────────────────────────────────────┐  
              │              Winkipop.Batch  (BatchManager)              │  
              │                                                          │  
              │  register → plan → prep → run → review → apply          │  
              │  ↑                                                       │  
              │  Hard registration boundary — every spec validated here  │  
              └───┬──────────────────┬──────────────┬────────────────────┘  
                  │                  │               │                       
                  ▼                  ▼               ▼                       
    ┌─────────────────┐  ┌──────────────────┐  ┌──────────────────────────┐ 
    │ Winkipop.       │  │ Winkipop.Runtime │  │   Winkipop.Governance    │ 
    │ Governance      │  │                  │  │                          │ 
    │                 │  │ RuntimeEngine    │  │  WorkflowMachine         │ 
    │  GovernanceApi  │  │ TopologicalExec  │  │  TransitionRules         │ 
    │  TaskMaster     │  │ AgentLoader      │  │  GovernanceApi           │ 
    │  WorkflowMachine│  │ ConsultProtocol  │  │  Audit Trail (SQLite)    │ 
    └─────────────────┘  └───────┬──────────┘  └──────────────────────────┘ 
                                  │                                           
                    ┌─────────────┴────────────┐                             
                    ▼                          ▼                             
         ┌──────────────────┐      ┌────────────────────┐                   
         │ Winkipop.Agents  │      │  Winkipop.Context  │                   
         │                  │      │                    │                   
         │ GenericWorker    │◄─────│  ContextCompiler   │                   
         │ LeadAgent        │      │  OnnxEmbeddings    │                   
         │ ReviewPipeline   │      │  PostgresFact/Vec/ │                   
         │ ArtifactManifest │      │  Edge/LexicalStore │                   
         │ LLM Clients      │      │  RepoIngester      │                   
         └──────────────────┘      └────────────────────┘                   
                                                                             
              ┌──────────────────────────────────────────────┐              
              │               Winkipop.Web (Blazor)          │              
              │  Dashboard · Work Queue · Audit              │              
              │  BatchDetail · JobDetail · SpecEditor        │              
              │  Agents · Knowledge · Settings               │              
              │  ControlPlaneService (state-machine-driven)  │              
              └──────────────────────────────────────────────┘              
```

---

## Phase 12 Pipeline: Transcript → Spec → Execution

The centerpiece of Phase 12 is a new input channel that turns meeting transcripts into governed batch specs, preserving every existing safety invariant.

```
Meeting Transcript
       │
       ▼
 TranscriptIngester ──────────────────────────────┐
       │   chunks transcript, embeds via           │
       │   OnnxEmbeddingProvider                  │
       ▼                                          ▼
  wkp_facts           wkp_vectors           wkp_edges
  (transcript +        (384-dim HNSW)        (has_chunk,
   chunk facts)                               derived_from)
       │
       ▼
 ITranscriptSpecExtractor
  ├── RuleBasedTranscriptSpecExtractor  (Phase 12 v1)
  └── LlmTranscriptSpecExtractor        (Phase 12 v2)
       │
       ▼
 ProposedBatchSpec × N variants
 (Conservative / Decomposed / GovernanceHeavy)
       │
       ├──▶ SpecQualityScorer         → quality score, gaps, suggestions
       └──▶ ISpecCostForecaster       → cost forecast (job/dep/token features)
       │
       ▼
 Human Review
 (Blazor proposal cards or wkp-batch CLI)
       │  approve
       ▼
 ProposedSpecMaterializer
  └── ToBatchSpec() → ToYaml()
  └── Validates with SpecParser + BatchSpecValidator   ← hard gate
       │
       ▼
 specs/<proposal-id>.yaml
       │
       ▼
 BatchManager.RegisterAsync()   ◄══ SAME HARD BOUNDARY AS HAND-WRITTEN SPECS
       │
       ▼
 plan → prep → run → review → apply
 (WorkflowMachine governs every state transition)
```

Rejected variants remain queryable in the KB (`rejected_as` edge); they are never runnable. The `RegisterAsync` boundary is never bypassed — auto-generated specs go through identical validation and governance as hand-authored ones.

---

## Roadmap & Phase Status

| Phase | Name | Status |
|-------|------|--------|
| 0–9 | Foundation, multi-agent architecture, YAML spec model, LLM client abstraction, generator, batch lifecycle, review pipeline, artifact provenance | ✅ Complete |
| 10 | .NET 10 port | ✅ Complete |
| Hardening (P1) | `WorkflowMachine` as live authoritative guard; `TransitionRules` slim; state-machine live guards on all transitions | ✅ Complete |
| Hardening (P2) | Mature batch status: `DeriveBatchStatus` precedence, `SetBatchLifecycleStatus`, `SpecFileService` DB-first, human-waiting detection | ✅ Complete |
| Hardening (P3–P4) | Governance gate enforcement on all surfaces; `PathPolicy` hardening (web UI, agent service, batch ops, spec file service) | ✅ Complete |
| Hardening (P5) | `FallbackResult` removed; explicit `AgentExecutionException` on null LLM / empty outputDir / undeclared deliverables; `PathSafety.IsUnderDir`; `OfflineLlmClient`; manifest integrity checks in review pipeline; `LlmParseException` for structured-output diagnostics | ✅ Complete |
| 11 | Multi-Layer Knowledge & Context System: Postgres facts/JSONB + pgvector/HNSW + custom edges + ONNX embeddings (`all-MiniLM-L6-v2`) + `ContextCompiler` + `RepoIngester` | 🔵 Infrastructure complete, integration ongoing |
| 12 | Transcript-Driven Spec Intelligence: `TranscriptIngester` → `ProposedBatchSpec` → quality/cost scoring → multi-variant → materialized YAML → governed execution via `wkp-batch ingest-transcript / approve-proposal / materialize-proposal / register` | ✅ Complete |
| 13 | Web GUI Upgrade — state-machine-aware control plane: `ControlPlaneService`, `RequestJobTransitionAsync`, Work Queue, Audit page, 6 shared components, transition-driven actions throughout | ✅ Complete |
| 13.1 | Agent-Testable Blazor Control Plane: `Winkipop.Web.Tests` (Playwright + bUnit), stable `data-testid` selectors, deterministic GUI fixtures (`src/fixtures/gui/`), component + E2E browser tests, `gui-agent-test` runner scripts, `gui-test-manifest.json` | ✅ Complete |
| 13.2 | GUI Agent Repair Loop: `gui-agent-diagnose.sh` failure classifier, artifact-first diagnosis, failure taxonomy (missing-selector / strict-mode / route-navigation / console-error / …), `docs/gui-agent-repair-loop.md` | ✅ Complete |
| 13.3 | Phase 12 Transcript Proposal UI: `/phase12` Blazor page — ingest/propose/approve/materialize/register workflow in-browser; `Phase12WebService`, `ProposalCard`, quality + cost panels, E2E browser test | ✅ Complete |
| 14A | Web Apply UX Hardening: apply readiness summary, explicit confirmation gate, undeclared-output warnings, blocked-reason clarity — all driven strictly by `GetApplyPreviewAsync`; Apply button remains hard-gated by `CanApply` | ✅ Complete |
| 14B | Failure Evidence Hardening: natural-sorted attempt files, copy/export failure context packet, stable `data-testid` selectors on all failure evidence elements | ✅ Complete |
| 14C | Human-Waiting Workflow Clarity: `HumanWaitingPanel` component, waiting-reason + next-action selectors on WorkQueue human rows and JobDetail human tab, per-row testids | ✅ Complete |
| 14D | Audit Filtering and Transition Trace Clarity: stable selectors on all Audit filter controls, result count, empty state, and per-row sub-elements (trigger, actor, result, reason, risk, job link) | ✅ Complete |

---

## Solution Map

| Project | Binary | Core Responsibility |
|---------|--------|---------------------|
| `Winkipop.SpecParser` | lib | YAML → typed `BatchSpec` / `JobSpec` / `AgentSpec` + FluentValidation |
| `Winkipop.Governance` | lib | State machine, audit trail, `GovernanceApi` trust boundary (SQLite/EF Core) |
| `Winkipop.Agents` | lib | Agent hierarchy, LLM clients, `ArtifactManifest`, `ReviewPipeline`, `PathSafety` |
| `Winkipop.Runtime` | lib | Topological job execution, `AgentLoader`, communication + consult protocol |
| `Winkipop.Batch` | `wkp-batch` CLI | `BatchManager` lifecycle orchestrator |
| `Winkipop.Context` | lib | Multi-store KB: facts + vectors + edges + lexical; `ContextCompiler`; `RepoIngester` |
| `Winkipop.Knowledge` | lib | KB manifest registry, session context, token estimation |
| `Winkipop.Generator` | `wkp-generate` CLI | Project scaffolding from `ProjectSpec` YAML (Roslyn-validated) |
| `Winkipop.Web` | Blazor server | State-machine-aware control plane: Work Queue, Audit, transition-driven job actions, apply safety preview |
| `Winkipop.Tests` | xUnit | Fast unit + integration tests across all layers (governance, agents, batch, spec parser, context, Phase 12 pipeline) |
| `Winkipop.Web.Tests` | xUnit + Playwright + bUnit | GUI regression harness: bUnit component tests, Playwright E2E browser tests, `TestBatchSeeder`, `RealKestrelServer`, `PlaywrightArtifactCollector` |

---

## Key Design Invariants

**1. Validate before side effects.** Every spec — whether hand-authored or generated — passes `SpecParser` + `BatchSpecValidator` before `RegisterAsync` is called. No code path bypasses this.

**2. `RegisterAsync` is the hard boundary.** Governance rows are never created except through `BatchManager.RegisterAsync`. This is the single controlled entry point into the execution pipeline.

**3. WorkflowMachine is authoritative.** State transitions (`pending → in_progress → review → approved → done`) are enforced by `WorkflowMachine.CanFire(...)` with role, relationship, and gate checks. No transition happens outside this machine.

**4. Failures throw, not return.** `AgentExecutionException` is raised on null LLM, missing output dir, undeclared deliverables, and LLM parse failures (`LlmParseException`). `FallbackResult` was explicitly removed. Silent success on misconfiguration is not possible.

**5. Path containment.** Every file write goes through `PathSafety.IsUnderDir(root, dest)` and `PathPolicy` — directory traversal is rejected at the boundary.

**6. Artifact provenance.** `ArtifactManifest` (SHA-256 per file, `DeclaredDeliverable` flag, `UndeclaredArtifacts` list, `ContextSourceIds`) is written after every successful execution. `ManifestConsistencyCheck` in the review pipeline verifies hash integrity, path safety, job ID match, and declared deliverable coverage before any approval.

---

## Repository Layout

```
winkipop_dotnet/
├── src/
│   ├── Winkipop.SpecParser/
│   ├── Winkipop.Governance/
│   ├── Winkipop.Agents/
│   ├── Winkipop.Runtime/
│   ├── Winkipop.Batch/
│   ├── Winkipop.Context/
│   ├── Winkipop.Knowledge/
│   ├── Winkipop.Generator/
│   ├── Winkipop.Web/
│   ├── Winkipop.Web.Tests/  # Playwright + bUnit GUI regression harness
│   ├── Winkipop.Tests/
│   └── fixtures/gui/        # deterministic batch specs for GUI tests
├── specs/examples/          # canonical example batch specs
├── scripts/                 # gui-agent-test.sh / gui-agent-diagnose.sh / phase12-smoke.sh
├── docs/                    # gui-agent-repair-loop.md and other supplementary docs
├── artifacts/gui-tests/     # failure evidence from Playwright runs (gitignored except README)
├── agents/                  # per-agent compiled DLL drop zone
├── models/                  # ONNX model files (all-MiniLM-L6-v2)
├── plans/                   # implementation plans per phase
├── code-reviews/            # external review artifacts
└── Winkipop.slnx
```
