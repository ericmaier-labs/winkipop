# Winkipop: A Spec-Driven Meta-Agentic Factory for Governed, Knowledge-Aware Software Production

**Author:** Eric / Winkipop Research Draft  
**Date:** 2026-05-26  

---

## Abstract

The central thesis is that reliable agentic software production requires more than model calls. It requires typed specifications, validated state transitions, durable task ownership, dependency-aware execution, contextual retrieval, auditability, human review, cost awareness, and feedback loops. Winkipop already implements many of these components in C# / .NET 10, with a governance layer backed by SQLite, a context layer backed by PostgreSQL and pgvector, local and cloud LLM client abstractions, ONNX-based embeddings, Blazor-based control-plane work, and a task-centric batch runtime transforming unstructured meeting discourse into reviewable candidate specifications, recording human corrections and execution outcomes, and using those signals to improve future specification generation.

---

# 0. Systems Inventory

## 0.1 Built Systems

| System | Status | Description | Primary Implementation |
|---|---:|---|---|
| Specification System | Built | Parses YAML/JSON project and batch specifications into typed C# records; validates semantic constraints. | `Winkipop.SpecParser`, YamlDotNet `17.0.1`, FluentValidation `12.1.1` |
| Agent Model System | Built | Represents coordinators, leads, workers, priorities, jobs, dependencies, deliverables, acceptance criteria, and consultation paths. | `AgentSpec`, `JobSpec`, `BatchSpec`, `ProjectSpec` |
| Generator System | Built | Converts concept-level specifications into generated agent projects through concept analysis, role design, agent generation, and optimization. | `Winkipop.Generator`, Roslyn `Microsoft.CodeAnalysis.CSharp 5.3.0` |
| Runtime Execution System | Built | Executes jobs in topological order with concurrency limits, dependency resolution, worker loading, and message backends. | `Winkipop.Runtime`, `RuntimeEngine`, `AgentLoader` |
| Batch Lifecycle System | Built | Provides CLI-driven register, plan, prep, run, review, status, list, and purge operations. | `Winkipop.Batch`, `wkp-batch`, System.CommandLine `3.0.0-preview.3.26207.106` |
| Task-Centric Filesystem System | Built | Stores plans, scratchpads, outputs, reviews, human input, and job specs under task directories rather than worker directories. | `batches/<batch_id>/tasks/<job_id>/...` |
| Lead Planning System | Built | Requires leads to write execution plans before workers execute, unless explicitly overridden. | `LeadPlanner`, `plan.md` enforcement |
| Governance State Machine System | Built | Centralizes state transitions, audit trails, authorization boundaries, and batch status derivation. | `Winkipop.Governance`, EF Core SQLite `10.0.6`, Stateless `5.20.1` |
| Mature Batch Status System | Built | Derives runtime health from job states and recent audit transitions while reserving explicit writes for lifecycle phase changes. | `TaskMaster.DeriveBatchStatus`, `SetBatchLifecycleStatus`, DB-first status reads |
| LLM Provider Abstraction System | Built | Provides mock, Groq, xAI, Ollama/local, and Copilot-compatible client paths through a common interface. | `Winkipop.Agents`, `ILLMClient`, `LlmClientFactory`, Polly `8.6.6` |
| Knowledge Library System | Built | Curated markdown knowledge bases with frontmatter, registry, installation manifests, and `@train` directive support. | `Winkipop.Knowledge`, `KbRegistry`, `KbInstaller`, `TrainDirectiveParser` |
| Multi-Store Context System | Partially Built / Emerging | Stores canonical facts, vector chunks, relational edges, and lexical search over PostgreSQL. | `Winkipop.Context`, Npgsql `9.0.3`, Pgvector .NET `0.2.0` |
| ONNX Embedding System | Built | Produces 384-dimensional embeddings using ONNX Runtime and a BERT tokenizer. | `Microsoft.ML.OnnxRuntime 1.26.0`, `Microsoft.ML.Tokenizers 2.0.0`, `all-MiniLM-L6-v2` |
| PostgreSQL Context Store System | Built / Emerging | Creates `wkp_facts`, `wkp_vectors`, and `wkp_edges`; enables HNSW vector indexing and lexical search. | PostgreSQL, pgvector extension, HNSW index, `to_tsvector` lexical search |
| Context Compiler System | Built / Emerging | Combines vector recall, lexical recall, graph expansion, ranking, token budgeting, and citations into prompt context packs. | `ContextCompiler`, `ContextPack`, `ContextQuery` |
| Web Control Plane System | In Progress | Blazor UI for dashboard, batches, jobs, state badges, transition actions, work queue, audit, knowledge, agents, specs, and settings. | `Winkipop.Web`, Blazor Server / Razor components, .NET 10 |
| State-Machine-Aware GUI Components | In Progress | Renders transitions, state badges, attention summaries, failure evidence, dependency graph view, and apply safety tables. | `StateBadge`, `TransitionActions`, `AttentionSummary`, `JobGraphLite`, `ApplySafetyTable`, `FailureEvidencePanel` |
| Path Safety System | Built / Hardened | Guards web-driven and batch file operations against unsafe project roots and traversal. | `PathPolicy`, `PathSafety` |
| Testing System | Built | xUnit-based tests covering parser, runtime, governance, batch manager, agents, knowledge, context, planner, and generator behavior. | `Winkipop.Tests`, xUnit `2.9.3`, Moq `4.20.72`, coverlet `6.0.4` |

## 0.2 Infrastructure and Runtime Systems

| Infrastructure System | Status | Description |
|---|---:|---|
| Primary Language Runtime | Built | C# on .NET `10.0` target framework across solution projects. |
| Web Runtime | Built / In Progress | ASP.NET Core / Blazor Server-style interactive Razor components, served at configured URL such as `http://localhost:5050`. |
| Local LLM Runtime | Built as integration path | Ollama-oriented local model routing with model/port assignments for concept analysis, role design, agent generation, and optimization. |
| Cloud LLM Runtime | Built as integration path | Groq, xAI, and Copilot-compatible client paths via environment variables and provider selection. |
| Governance Database Runtime | Built | SQLite via EF Core, WAL-mode-oriented batch-scoped governance databases under batch directories. |
| Context Database Runtime | Built / Emerging | PostgreSQL database named `winkipop` by default with user/password `winkipop` unless overridden. |
| Vector Search Runtime | Built / Emerging | PostgreSQL `vector` extension, `vector(384)`, HNSW cosine index, Pgvector .NET bindings. |
| Embedding Runtime | Built | ONNX Runtime in-process sessions for `all-MiniLM-L6-v2`, with BERT tokenization and mean pooling. |
| Filesystem Runtime | Built | Human-readable batch/task/worker directories with plans, output, scratchpads, reviews, and knowledge. |
| Azure VM Deployment Footprint | Planned / Assumed | Long-running batch and database footprint is designed to fit self-managed Azure VM operation. |

## 0.3 Systems Not Yet Built or Not Yet Complete

| Future System | Status | Purpose | Notes |
|---|---:|---|---|
| Transcript-to-Spec Intelligence | Planned | Convert meeting transcripts into candidate executable specifications. | Phase 12 candidate. |
| ProposedSpec Repository System | Planned | Store transcript-derived proposed specs, proposed jobs, quality scores, and cost forecasts as facts, vectors, and edges. | Should reuse `wkp_*` tables first. |
| Proposal Review and Promotion System | Planned | Let humans approve/reject/supersede spec variants and materialize approved YAML. | Must never bypass `SpecParser`, `SpecValidator`, or `RegisterAsync`. |
| Proposal-to-Approved Diff System | Planned | Record how human-edited approved specs differ from generated proposals. | Essential for self-improvement. |
| Execution Outcome Feedback System | Planned | Store actual runtime, cost, errors, review outcomes, and forecast deltas. | Needed before ML forecasting becomes meaningful. |
| Quantitative Cost Forecasting System | Planned | Estimate tokens, VM hours, CPU/memory, runtime, and dollar cost per candidate spec. | Begin heuristic; later train/export ONNX model. |
| Quality Scoring System | Planned | Score completeness, clarity, ownership, dependency coverage, acceptance criteria, risk coverage, and human-review need. | Begin deterministic; later model-assisted. |
| Meeting Claim / Decision Extraction System | Planned | Extract claims, decisions, risks, unresolved questions, and implied work from discourse. | Should precede or accompany candidate spec generation. |
| Full Self-Improving Feedback Loop | Planned | Retrieve previous proposal corrections and outcome deltas during future spec generation. | The main research frontier. |
| In-Database ONNX Inference | Research Only | Run ONNX inference from PostgreSQL via pg_onnx or related extensions. | Not required for v1; service-side ONNX is preferred. |
| Dedicated Graph Database / AGE / Cypher Layer | Research Only | Enable deeper graph traversal if relational edge queries become insufficient. | Not required for v1. |
| Dedicated ProposedSpec Tables | Deferred | Add typed tables if JSONB facts become operationally painful. | Start with facts/edges/vectors. |
| Public API Layer | Partial / Future | Expose control-plane and ingestion APIs beyond CLI and Blazor. | Not central to Phase 12. |
| Full Cost Telemetry Store | Planned | Persist actual resource usage and cloud cost at batch/job granularity. | Required for forecast validation. |
| Canary and Model Evaluation Dashboard | Planned | Track proposal approval rate, quality score drift, forecast MAE, and transcript noise handling. | Should arrive with Phase 12 hardening. |

## 0.4 Current Solution Map

```mermaid
flowchart TB
    subgraph Solution[Winkipop .NET Solution]
        SP[Winkipop.SpecParser]
        KN[Winkipop.Knowledge]
        CX[Winkipop.Context]
        GOV[Winkipop.Governance]
        AG[Winkipop.Agents]
        RT[Winkipop.Runtime]
        BA[Winkipop.Batch / wkp-batch]
        GEN[Winkipop.Generator / wkp-generate]
        WEB[Winkipop.Web]
        TST[Winkipop.Tests]
    end

    SP --> GEN
    SP --> BA
    SP --> RT
    SP --> GOV
    KN --> RT
    KN --> CX
    GOV --> AG
    GOV --> BA
    AG --> RT
    AG --> BA
    RT --> BA
    CX --> BA
    CX --> WEB
    BA --> WEB
    TST -. validates .-> SP
    TST -. validates .-> GOV
    TST -. validates .-> BA
    TST -. validates .-> CX
```

---

# 1. Introduction

Agentic software engineering systems are increasingly capable of generating code, plans, reviews, documentation, tests, and operational artifacts. However, many such systems remain fragile because they emphasize individual model responses rather than durable production structure. Reliable autonomous or semi-autonomous work requires more than a language model. It requires a way to define work, validate work, assign work, coordinate work, audit work, review work, and learn from work.

Winkipop addresses this challenge by treating software production as a governed, spec-driven, task-centric process. A human or system writes a declarative specification. Winkipop validates it, generates or loads agents, registers a batch, produces execution plans, runs jobs in dependency order, routes work through governance transitions, stores output artifacts, and supports human review. The system is not designed as a chatbot wrapper; it is designed as an operational substrate for structured work.

The long-term research direction is to make the system self-improving. In this context, self-improvement does not mean uncontrolled self-modification. It means that the system records proposal decisions, human corrections, execution outcomes, failure evidence, and cost deltas as durable knowledge. Future planning and generation then retrieve those signals through a context compiler. The resulting loop gradually improves specification generation, planning quality, risk detection, and resource forecasting while preserving the human and governance boundaries that make the system safe.

## 1.1 Research Thesis

The thesis of this paper is:

> A reliable meta-agentic software factory must make intent, plans, transitions, context, output, and feedback explicit. When these artifacts are stored and connected, agentic software production becomes auditable, reviewable, repeatable, and progressively improvable.

## 1.2 Contributions

This paper contributes:

1. A systems-level description of Winkipop as a layered meta-agentic factory.
2. A current-state inventory separating implemented, emerging, and planned systems.
3. A governance-centered account of agentic execution safety.
4. A knowledge architecture combining canonical facts, vector recall, relational edges, and lexical search.
5. A research chapter on meeting-to-spec intelligence as a feedback-driven input layer.
6. A roadmap for moving from manual specs toward self-improving executable-intent generation.

---

# 2. Conceptual Model: From Specification to Governed Execution

Winkipop begins with the premise that work should be expressed as a specification before it is executed. The specification is not merely documentation. It is the execution contract that determines agents, jobs, dependencies, deliverables, acceptance criteria, governance settings, and LLM configuration.

```mermaid
flowchart LR
    A[Human or System Intent] --> B[Project / Batch Spec]
    B --> C[Parse]
    C --> D[Validate]
    D --> E[Register Batch]
    E --> F[Generate or Load Workers]
    E --> G[Create Governance Tasks]
    G --> H[Lead Planning]
    H --> I[Worker Execution]
    I --> J[Review]
    J --> K[Approved Deliverables]
    K --> L[Apply or Archive]
```

The design differs from pure conversational agents in three ways.

First, work is structured before execution. Second, jobs execute under a state machine rather than free-form control flow. Third, task artifacts persist in human-readable directories and databases, allowing review and recovery.

## 2.1 Batch/Job Orientation

The batch is the unit of coordinated work. The job is the unit of executable responsibility. A batch contains workers, jobs, consultation paths, governance configuration, and optional LLM configuration. Jobs define dependencies, priorities, deliverables, and acceptance criteria.

## 2.2 Task-Centric Artifacts

Winkipop stores plans and outputs under the task rather than under the worker. This is a critical design choice: workers are disposable, but tasks are durable. The task owns the plan, scratchpad, output, review notes, and human input.

```mermaid
flowchart TD
    B[Batch Directory] --> T[Tasks]
    T --> J1[Job Directory]
    J1 --> S[spec.yaml]
    J1 --> P[plan.md]
    J1 --> X[scratchpad]
    J1 --> O[output]
    J1 --> R[review.md]
    J1 --> H[human_input]
    B --> W[Workers]
    W --> A[agent definition]
    W --> K[installed knowledge]
    B --> G[governance_data/task_master.db]
```

This separation supports repeatability. A worker can fail, be regenerated, or be replaced without losing the canonical plan and task evidence.

---

# 3. Layered Architecture

The system can be read bottom-up as infrastructure, parsing, knowledge, governance, communication, runtime, and user interfaces.

```mermaid
flowchart TB
    L6[Layer 6: CLI, Web Control Plane, API Surface]
    L5[Layer 5: Runtime Engine and Batch Manager]
    L15[Layer 1.5: Knowledge and Context]
    L4[Layer 4: Governance State Machine]
    L3[Layer 3: Communication Backends]
    L2[Layer 2: Generator Pipeline]
    L1[Layer 1: Specification Parser]
    L0[Layer 0: LLM Infrastructure]

    L6 --> L5
    L5 --> L15
    L5 --> L4
    L5 --> L3
    L2 --> L1
    L5 --> L1
    L5 --> L0
    L2 --> L0
```

## 3.1 Layer 0: LLM Infrastructure

The LLM infrastructure supplies reasoning and generation capabilities through a common `ILLMClient` interface. The current system supports mock, Groq, xAI, Ollama/local, and Copilot-compatible clients. This abstraction prevents higher layers from depending directly on a single model provider.

The local model configuration is role-oriented:

| Agent Role | Model | Port | Purpose |
|---|---:|---:|---|
| concept-analyzer | `mistral:7b` | `11600` | Analyze input concepts |
| role-designer | `llama3.1:8b` | `11601` | Design roles and hierarchy |
| agent-generator | `codellama:7b` | `11602` | Generate agent code/files |
| system-optimizer | `mistral:7b` | `11603` | Optimize generated systems |

The abstraction matters because Winkipop treats models as replaceable reasoning engines, not as the system boundary.

## 3.2 Layer 1: Specification Parser

The parser transforms YAML/JSON into typed records and applies validation. This layer is the first safety boundary. It rejects inconsistent, incomplete, or structurally invalid work before runtime side effects occur.

Core concepts include:

- `AgentSpec`
- `JobSpec`
- `GovernanceConfig`
- `LLMConfig`
- `BatchSpec`
- `ProjectSpec`

## 3.3 Layer 2: Generator Pipeline

The generator creates runnable projects and agent structures from validated specifications. Its pipeline consists of concept analysis, role design, agent generation, and system optimization. It uses Roslyn to validate generated C# where applicable.

```mermaid
flowchart LR
    CA[Concept Analyzer] --> RD[Role Designer]
    RD --> AG[Agent Generator]
    AG --> SO[System Optimizer]
    SO --> GP[Generated Project]
```

## 3.4 Layer 3: Communication

Winkipop supports file-based and in-memory communication backends. File-based communication is intentionally human-readable and debuggable. In-memory communication supports faster tests and local workflows.

## 3.5 Layer 4: Governance

Governance is the trust boundary. External callers do not freely mutate task state. They request transitions through the governance API and state machine. The workflow machine and transition rules determine legality.

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> in_progress: claim
    in_progress --> review: submit
    review --> approved: approve
    approved --> done: complete
    review --> rejected: reject
    in_progress --> rejected: fail_or_reject
    rejected --> in_progress: retry_or_revision
```

The mature status model separates explicit lifecycle states from derived runtime health. Runtime states such as `running`, `failed`, `human-waiting`, and `complete` are derived from job states and audit trails. Lifecycle states such as `registered`, `planned`, `prepped`, `reviewed`, `applied`, and `purged` are explicit phase markers.

## 3.6 Layer 5: Runtime Engine

The runtime engine schedules jobs in dependency order, executes work with concurrency control, invokes agents, supports consultation, and records outputs. It integrates with governance for state transitions.

## 3.7 Layer 6: CLI and Web Control Plane

The CLI is the operational entry point for batch lifecycle actions. The web control plane is evolving into a state-machine-aware operations console that displays allowed transitions rather than inferring them locally.

---

# 4. Governance as the Safety Core

The central safety claim of Winkipop is that agentic execution must be governed by explicit state transitions. Model output may propose work, but it does not own lifecycle truth.

```mermaid
flowchart TD
    U[User / CLI / Web / Agent] --> API[GovernanceApi]
    API --> WM[WorkflowMachine]
    WM --> TR[TransitionRules]
    WM --> DB[(SQLite Governance DB)]
    DB --> TM[TaskMaster]
    TM --> DS[Derived Batch Status]
    API --> AU[Audit Trail]
```

## 4.1 Why Centralized Transitions Matter

Without centralized transitions, each subsystem can develop its own informal interpretation of task state. That leads to inconsistent status, invalid apply operations, skipped review, and unrecoverable failure modes. Winkipop avoids this by making `WorkflowMachine` authoritative for transition legality and `TaskMaster` responsible for low-level persistence and derived status.

## 4.2 Batch Status Derivation

The mature batch status model reduces scattered explicit writes. Instead of having runtime code repeatedly write transient states, Winkipop derives batch health from the current job graph. Strong failure or human-waiting signals have higher precedence than routine running signals.

```mermaid
flowchart LR
    JS[Job States] --> D[DeriveBatchStatus]
    AT[Recent Audit Signals] --> D
    D --> P{Precedence}
    P --> F[failed]
    P --> H[human-waiting]
    P --> R[running]
    P --> C[complete]
    P --> N[needs_revision]
    LC[Lifecycle Status] --> E[Effective Status]
    P --> E
```

## 4.3 Human Review and Auto-Approval

Winkipop supports both human review and auto-approval. Auto-approval can unblock automated runs, but the system still routes state transitions through governance. This preserves an audit trail and makes later inspection possible.

---

# 5. Knowledge and Context Architecture

Winkipop's knowledge architecture is moving from static file-copy knowledge bases toward a multi-store context system. The key distinction is that embeddings are not the source of truth. Canonical facts live in PostgreSQL. Embeddings enable recall. Edges encode relationships. Lexical search protects exact identifiers.

```mermaid
flowchart TB
    Q[Context Query] --> CC[Context Compiler]
    CC --> FS[(Postgres Facts / JSONB)]
    CC --> VS[(pgvector Embeddings)]
    CC --> ES[(Relational Edge Tables)]
    CC --> LS[(Lexical Full-Text Search)]
    FS --> R[Ranked Context Pack]
    VS --> R
    ES --> R
    LS --> R
    R --> P[Prompt Section with Citations]
```

## 5.1 Canonical Fact Store

The fact store persists entities, documents, decisions, specs, events, and memories as JSONB facts with kind/key identity, validity intervals, source, owner, and timestamps.

## 5.2 Vector Store

The vector store embeds chunks using ONNX Runtime and stores `vector(384)` embeddings in PostgreSQL. HNSW indexing supports approximate nearest-neighbor retrieval using cosine distance.

## 5.3 Edge Store

The edge store represents relationships as relational edges: `from_kind`, `from_key`, `relation`, `to_kind`, `to_key`, `weight`, and metadata. This preserves graph-like navigation without requiring a separate graph database.

## 5.4 Lexical Store

The lexical store uses PostgreSQL full-text search over keys, titles, and JSON bodies. This is necessary because embeddings often miss exact identifiers, error codes, file names, or API names.

## 5.5 Context Compiler

The context compiler is the payoff of the knowledge system. It receives an intent, agent, task, and token budget; performs hybrid recall; expands relationships; ranks evidence; compresses content; and returns a context pack suitable for prompt insertion.

---

# 6. Runtime Execution and Task Evidence

Winkipop's runtime model is explicitly evidence-oriented. Each task accumulates evidence: plan, scratchpad, output, review, and human input. This evidence is useful both for humans and for future agents.

```mermaid
sequenceDiagram
    participant CLI as wkp-batch
    participant BM as BatchManager
    participant GOV as GovernanceApi
    participant LP as LeadPlanner
    participant RT as RuntimeEngine
    participant WK as WorkerAgent
    participant LD as LeadAgent

    CLI->>BM: register(spec)
    BM->>GOV: create tasks
    CLI->>BM: plan(spec)
    BM->>LP: generate plan.md per job
    CLI->>BM: run(spec)
    BM->>RT: execute dependency graph
    RT->>GOV: claim task
    RT->>WK: execute with plan/context
    WK->>LD: consult if blocked
    WK->>GOV: submit for review
    LD->>GOV: approve/reject
    GOV-->>BM: derived batch status
```

The system can recover from failures because task directories and governance state are durable. A job can be retried or revised with access to its prior plan, scratchpad, and review notes.

---

# 7. Web Control Plane as Operational Interface

The web UI is evolving into a state-machine-aware control plane. Its purpose is not to invent legality; it asks the governance layer what transitions are allowed and renders those actions.

```mermaid
flowchart TD
    UI[Blazor UI] --> CPS[ControlPlaneService]
    CPS --> SFS[SpecFileService]
    CPS --> GOV[Governance Data]
    CPS --> WM[Workflow Rules / Transition Options]
    UI --> TA[TransitionActions Component]
    TA --> BOS[BatchOperationService]
    BOS --> GOVAPI[GovernanceApi]
```

The control plane contributes operational visibility:

- dashboard summaries,
- attention cards,
- work queues,
- audit views,
- job details,
- failure evidence,
- apply safety,
- dependency visualization,
- state badges,
- transition buttons with allowed/blocked reasons.

This matters because human operators need to understand where the system is waiting, blocked, failed, or safe to apply.

---

# 8. Chapter: From Meeting Discourse to Executable Intent

The next major research direction is to treat meetings as primary input events for the software factory. Meetings are where teams negotiate intent, discover dependencies, assign informal ownership, raise risks, and make decisions. However, transcripts are usually passive records. Winkipop can convert them into structured, reviewable, executable intent.

This chapter extends the full system rather than replacing it. Transcript-derived proposals remain draft intelligence. Approved specs remain execution contracts. Governance remains the runtime truth.

## 8.1 Problem Statement

Given a raw meeting transcript, produce one or more candidate executable specifications that are:

1. faithful to the transcript,
2. explicit about uncertainty,
3. decomposed into actionable jobs,
4. linked by dependencies,
5. scored for quality and cost,
6. reviewable by humans,
7. promotable through the existing validation and registration boundary, and
8. useful as future knowledge even when rejected.

The research question is:

> How can a software factory convert unstructured meeting discourse into structured, reviewable, executable intent while improving over time from human corrections and execution outcomes?

## 8.2 Intent Normalization Loop

```mermaid
flowchart TD
    A[Raw Meeting Transcript] --> B[Transcript Chunks]
    B --> C[Embeddings and Retrieval Units]
    B --> D[Observed Claims]
    D --> E[Decisions, Risks, Questions]
    E --> F[Candidate Proposed Specs]
    F --> G[Quality Scoring]
    F --> H[Cost and Resource Forecasting]
    G --> I[Human Review]
    H --> I
    I -->|Approve| J[Materialized BatchSpec YAML]
    I -->|Reject or Supersede| K[Rejected Proposal Knowledge]
    J --> L[Existing Register and Governance Pipeline]
    L --> M[Execution Outcomes]
    M --> N[Feedback Signals]
    K --> N
    N --> O[Reusable Context for Future Meetings]
    O --> F
```

The system is intentionally cyclical. The first version may use deterministic extraction and heuristic scoring. The long-term value comes from preserving correction signals that improve future generations.

## 8.3 Draft Intelligence Must Not Bypass Governance

A transcript-derived proposal is not runnable state. It may only become executable through materialized YAML and existing validation.

```mermaid
flowchart LR
    P[ProposedSpec] -->|materialize| Y[BatchSpec YAML]
    Y -->|parse + validate| V[SpecParser / SpecValidator]
    V -->|valid only| R[BatchManager.RegisterAsync]
    R --> G[Governance DB]
    P -. forbidden .-> G
```

This invariant is essential. Meeting intelligence can enrich the system without weakening the state machine.

## 8.4 Proposed Meeting Intelligence Data Model

| Fact Kind | Description |
|---|---|
| `meeting_transcript` | Raw or normalized transcript metadata |
| `transcript_chunk` | Chunked text suitable for embedding and retrieval |
| `meeting_claim` | Extracted statement that may imply work, risk, or context |
| `meeting_decision` | Explicit or inferred decision from the meeting |
| `meeting_open_question` | Unresolved question requiring clarification |
| `meeting_risk` | Risk, blocker, or uncertainty signal |
| `proposed_spec` | Candidate executable specification |
| `proposed_job` | Candidate job within a proposed spec |
| `spec_quality_review` | Quality score and improvement suggestions |
| `spec_cost_forecast` | Estimated tokens, cost, runtime, and resource usage |
| `spec_feedback_signal` | Difference between proposal, approval, and outcome |

| Edge Relation | Meaning |
|---|---|
| `derived_from` | Proposal or claim came from a transcript or chunk |
| `has_chunk` | Transcript contains chunk |
| `proposes` | Meeting proposes a candidate spec |
| `variant_of` | Proposal is an alternate interpretation of another proposal |
| `has_job` | Proposed spec contains proposed job |
| `depends_on` | Proposed job depends on another job |
| `has_quality_review` | Proposal has quality evaluation |
| `has_cost_forecast` | Proposal has cost forecast |
| `approved_as` | Proposal became an approved spec artifact |
| `rejected_as` | Proposal was rejected with rationale |
| `corrected_by` | Human correction modifies generated proposal |
| `resulted_in` | Approved spec produced an execution outcome |

```mermaid
graph TD
    T[meeting_transcript] -->|has_chunk| C1[transcript_chunk]
    T -->|has_chunk| C2[transcript_chunk]
    C1 -->|derived_from| CL[meeting_claim]
    C2 -->|derived_from| D[meeting_decision]
    C2 -->|derived_from| R[meeting_risk]
    T -->|proposes| S1[proposed_spec: conservative]
    T -->|proposes| S2[proposed_spec: implementation-oriented]
    T -->|proposes| S3[proposed_spec: governance-heavy]
    S1 -->|variant_of| S2
    S2 -->|variant_of| S3
    S2 -->|has_job| J1[proposed_job]
    S2 -->|has_job| J2[proposed_job]
    J2 -->|depends_on| J1
    S2 -->|has_quality_review| Q[spec_quality_review]
    S2 -->|has_cost_forecast| F[spec_cost_forecast]
    S2 -->|approved_as| B[BatchSpec YAML]
    B -->|resulted_in| O[execution_outcome]
    O -->|produces| FS[spec_feedback_signal]
```

## 8.5 Multi-Variant Proposal Generation

A single meeting rarely implies only one valid plan. The system should produce several interpretations:

1. **Conservative**: minimal inferred work, high transcript fidelity.
2. **Implementation-oriented**: more decomposition, clearer deliverables.
3. **Governance-heavy**: explicit review, validation, and clarification jobs.
4. **Cost-aware**: minimized runtime and LLM usage, where appropriate.
5. **Risk-reduction**: front-loads unknowns, spikes, tests, and dependency checks.

The first version can generate variants deterministically. Later versions can use model sampling, prompt variation, or ensemble extraction.

## 8.6 Feedback as the Main Research Asset

The self-improving value of the system comes from recording differences:

```mermaid
flowchart LR
    PS[Proposed Spec] --> D1[Proposal-to-Approved Diff]
    AS[Approved Spec] --> D1
    AS --> EX[Execution]
    EX --> OUT[Outcome]
    OUT --> D2[Forecast-vs-Actual Delta]
    RV[Human Review] --> D3[Review Rationale]
    D1 --> FB[Feedback Signals]
    D2 --> FB
    D3 --> FB
    FB --> CC[Future Context Compiler Retrieval]
    CC --> NG[Next Generation]
```

Feedback signals include:

- generated jobs deleted by humans,
- jobs added by humans,
- dependencies added or removed,
- acceptance criteria strengthened,
- owner assignments corrected,
- cost forecasts that proved inaccurate,
- jobs that required unexpected human clarification,
- recurring missing-information patterns.

This is not uncontrolled learning. It is retrieval-augmented learning through stored evidence. Future proposal generation uses prior corrections as context.

## 8.7 Phase 12 Implementation Boundary

The first implementation should be minimal-disruption:

- service-side .NET extraction and ONNX embeddings,
- existing PostgreSQL facts/vectors/edges,
- deterministic extraction first,
- heuristic quality and cost scoring first,
- human review mandatory,
- approved proposals materialize YAML only,
- YAML must pass existing parser and validator,
- `RegisterAsync` remains the execution boundary.

---

# 9. Quantitative Forecasting and Cost Awareness

Winkipop already tracks LLM usage statistics through client abstractions and contains a heuristic batch cost estimate path. The research direction is to make cost forecasting a first-class system.

## 9.1 Initial Heuristic Features

A first-stage forecaster can use:

- job count,
- worker count,
- dependency count,
- maximum dependency depth,
- parallel layer count,
- deliverable count,
- acceptance criteria count,
- estimated prompt/context tokens,
- human-review job count,
- prior similar spec outcomes.

## 9.2 Forecast Outputs

| Output | Meaning |
|---|---|
| estimated tokens | Expected LLM token consumption |
| estimated LLM cost | Dollar cost if cloud models are used |
| estimated VM hours | Infrastructure runtime estimate |
| estimated CPU hours | Compute estimate |
| estimated memory GB-hours | Memory pressure estimate |
| confidence | Estimated reliability of the forecast |
| feature attribution | Inputs that drove the forecast |

## 9.3 Later ONNX Regression

Once sufficient historical telemetry exists, the heuristic model can be replaced or augmented by a trained regression model exported to ONNX. This should not be attempted before telemetry exists. The first task is instrumentation.

```mermaid
flowchart TD
    SPEC[BatchSpec / ProposedSpec] --> FE[Feature Extractor]
    HIST[(Historical Outcomes)] --> TRAIN[Train Regression Model]
    TRAIN --> ONNX[Export ONNX Forecast Model]
    FE --> H[Heuristic Forecast]
    FE --> M[ONNX Forecast]
    H --> COMP[Compare / Calibrate]
    M --> COMP
    COMP --> CF[Cost Forecast Fact]
```

---

# 10. Evaluation Framework

A system like Winkipop should be evaluated at multiple levels: parser correctness, transition safety, runtime reliability, context quality, proposal usefulness, and long-term feedback improvement.

## 10.1 Existing Evaluation Categories

| Category | Evaluation |
|---|---|
| Parser | YAML/JSON parse and validation tests |
| Runtime | Dependency execution and worker behavior tests |
| Governance | Transition legality, audit, derived status, lifecycle correctness |
| Batch Manager | Registration, planning, execution, review, output handling |
| Knowledge | KB registry, installer, token budgeting, directives |
| Context | PostgreSQL facts, vectors, edges, lexical search, compiler behavior |
| Web Control Plane | Service and UI behavior, path safety, transition request routing |

## 10.2 Meeting Intelligence Evaluation

| Metric | Purpose |
|---|---|
| proposal validity rate | Percentage of generated proposals that parse and validate |
| approval rate | Percentage of generated proposals selected by humans |
| edit distance to approved spec | How much humans must change generated proposals |
| missing dependency rate | How often dependencies are added after generation |
| acceptance criteria gap rate | How often criteria must be added manually |
| forecast MAE | Mean absolute error between forecast and actual cost/runtime |
| clarification rate | How often proposal requires human clarification |
| retrieval usefulness | Whether future generations use relevant prior correction signals |

```mermaid
flowchart LR
    T[Gold Transcript] --> G[Generate Proposals]
    G --> V[Validate YAML]
    G --> H[Human Review]
    H --> A[Approved Spec]
    G --> D[Diff Against Approved]
    A --> E[Execute]
    E --> O[Outcome Metrics]
    O --> F[Forecast Error]
    D --> S[Learning Signal Quality]
    F --> S
```

---

# 11. Research Roadmap

## 11.1 Completed Foundation

The completed foundation includes specification parsing, generator pipeline, runtime engine, batch/job architecture, golden path execution, task-centric organization, lead planning, curated knowledge bases, agent hardening, .NET 10 migration, and governance hardening.

## 11.2 Active and Emerging Work

The emerging work includes the multi-store context system and the state-machine-aware web control plane. These systems are critical prerequisites for higher-order intelligence because they give agents access to fresh, cited, relationship-aware context and give humans operational visibility.

---

# 12. Threats to Validity and Engineering Risks

## 12.1 Model Reliability

Generated plans can be incomplete or wrong. Winkipop mitigates this by requiring validation, human review, and governance transitions. Meeting-derived proposals should be treated as drafts, not truth.

## 12.2 Context Drift

Knowledge stores can become stale. Facts need timestamps, owners, validity intervals, and source attribution. Context compiler ranking should account for freshness and relevance.

## 12.3 Over-Automation

The most dangerous failure mode is bypassing review because generated artifacts appear plausible. The system must preserve the distinction between proposal and executable contract.

## 12.4 Telemetry Scarcity

Forecasting cannot be accurate until actual outcomes are collected. Early cost models should be labeled heuristics, not empirical predictors.

## 12.5 Operational Complexity

Adding PostgreSQL, pgvector, ONNX, Blazor, local LLMs, and cloud LLMs increases operational surface area. The design should keep optional systems optional and preserve local/mock modes for testing.

---

# 13. Discussion

Winkipop's architectural value lies in its refusal to reduce agentic production to prompt-response loops. It insists that work must become a structured, governed, inspectable artifact. This makes the system heavier than a chatbot, but the weight is purposeful. The goal is not a single impressive answer. The goal is a production system that can plan, execute, recover, explain, and improve.

The meeting-to-spec chapter highlights the broader vision. Organizations often lose intent between conversation and execution. Winkipop can become a bridge: it can convert discourse into candidate work structures, expose gaps, preserve decisions, forecast cost, and learn from the difference between generated proposals and real outcomes.

The deeper research opportunity is the construction of an executable organizational memory. Every spec, plan, review, correction, dependency, failure, and meeting decision becomes part of the next generation's context. This suggests a practical path toward self-improving engineering systems that remain governed by explicit human-readable contracts.

---

# 14. Conclusion

Winkipop is a spec-driven, governance-first meta-agentic factory. Its implemented systems already cover specification parsing, generation, runtime execution, task-centric artifacts, lead planning, curated knowledge, state-machine governance, LLM provider abstraction, ONNX embeddings, PostgreSQL context storage, and an emerging Blazor control plane. The planned systems extend this foundation toward transcript-driven spec intelligence, quantitative forecasting, quality scoring, proposal feedback, and self-improving context retrieval.

The core architectural lesson is that reliable agentic production requires boundaries. Models may generate proposals, but specifications define contracts. Agents may execute, but governance controls transitions. Embeddings may recall relevant content, but facts remain the source of truth. Meetings may contain intent, but only validated specs become executable.

If developed carefully, Winkipop can become a research-grade example of governed autonomous software production: a system that not only performs work, but records how work was understood, corrected, executed, reviewed, and improved.

---

# Appendix A: Technology and Version Ledger

| Area | Technology / Package | Version / Detail |
|---|---|---|
| Language/runtime | C# / .NET | `net10.0` |
| Web | ASP.NET Core / Blazor / Razor Components | .NET 10 project SDK |
| YAML parsing | YamlDotNet | `17.0.1` |
| Validation | FluentValidation | `12.1.1` |
| CLI | System.CommandLine | `3.0.0-preview.3.26207.106` |
| Generator validation | Microsoft.CodeAnalysis.CSharp | `5.3.0` |
| Governance ORM | Microsoft.EntityFrameworkCore.Sqlite | `10.0.6` |
| State machine | Stateless | `5.20.1` |
| HTTP clients | Microsoft.Extensions.Http | `10.0.6` |
| Retry policy | Polly | `8.6.6` |
| Context DB client | Npgsql | `9.0.3` |
| Vector binding | Pgvector .NET | `0.2.0` |
| Embedding runtime | Microsoft.ML.OnnxRuntime | `1.26.0` |
| Tokenizer | Microsoft.ML.Tokenizers | `2.0.0` |
| Test SDK | Microsoft.NET.Test.Sdk | `17.14.1` |
| Unit tests | xUnit | `2.9.3` |
| Test runner | xunit.runner.visualstudio | `3.1.4` |
| Mocking | Moq | `4.20.72` |
| Coverage | coverlet.collector | `6.0.4` |
| Context database | PostgreSQL | Default connection `Host=localhost;Database=winkipop;Username=winkipop;Password=winkipop` |
| Vector extension | pgvector | `CREATE EXTENSION IF NOT EXISTS vector` |
| Vector schema | `wkp_vectors.embedding` | `vector(384)` |
| Vector index | HNSW cosine | `USING hnsw (embedding vector_cosine_ops)` |
| Lexical search | PostgreSQL full-text | `to_tsvector('english', ...)`, `plainto_tsquery('english', ...)` |
| Governance DB | SQLite | Batch-scoped `governance_data/task_master.db` |
| Embedding model | all-MiniLM-L6-v2 | ONNX model + vocab, 384 dimensions |
| Local LLM target | Ollama | Role-specific model/port routing |
| Cloud LLM targets | Groq, xAI, Copilot | Provider abstraction through `ILLMClient` |

---

# Appendix B: Proposed Phase 12 Minimal Implementation Contract

The meeting intelligence system should begin with this minimal contract:

```mermaid
flowchart TD
    U[Upload / Paste Transcript] --> TI[TranscriptIngester]
    TI --> H[Stable Hash + Idempotency]
    H --> F[(meeting_transcript fact)]
    TI --> C[Chunk Transcript]
    C --> V[(wkp_vectors)]
    TI --> E[ITranscriptSpecExtractor]
    E --> P[ProposedSpec Variants]
    P --> Q[Quality Scorer]
    P --> CF[Cost Forecaster]
    Q --> FS[(spec_quality_review fact)]
    CF --> FC[(spec_cost_forecast fact)]
    P --> PF[(proposed_spec facts)]
    P --> PE[(proposal edges)]
    P --> UI[Human Review UI]
    UI -->|Approve| Y[Materialize BatchSpec YAML]
    Y --> VAL[SpecParser + SpecValidator]
    VAL --> REG[BatchManager.RegisterAsync]
```

Non-negotiable constraints:

1. No proposal creates runnable batch state directly.
2. Approved proposals materialize YAML under allowed spec roots only.
3. YAML must parse and validate before registration.
4. Registration remains the governance boundary.
5. Rejected variants remain queryable as learning evidence.
6. Re-ingestion is idempotent by source and transcript hash.
7. Phase 0 may use synthetic transcripts; gold transcripts are required for later validation.
