<p align="center">
  <img src="./docs/assets/readme-cover.webp" alt="ASX Investigation Agent: a magnifying glass over rock strata" width="100%">
</p>

# ASX Investigation Agent

**A stock jumped. Prove why, or say you cannot.**

Give it an ASX ticker and a trading day. It rebuilds the move, searches seven fixed places for a cause, challenges its own best answer, and publishes only what a frozen source can support. When the evidence falls short, the report says so.

It does not forecast prices, recommend trades or execute orders.

<p align="center">
  <img src="./docs/assets/figure-case-dossier.svg" alt="Case file for BHP on 20 August 2026, a synthetic recorded demo. The move: up 10.0 percent, 9.0 percent against the market. Seven places searched: issuer disclosure returned one source, four found nothing, commodity and FX was not applicable, analyst events were not licensed. Evidence E1 was published at 08:30, before the 10:00 open. Verdict: Explained, High. With the same evidence and no reasoning step the verdict is Insufficient evidence, Low." width="100%">
</p>

[Run this case](#open-the-case-yourself) · [Architecture](docs/architecture.md) · [Evaluation](docs/evaluation.md) · [Release status](docs/release-status.md)

## Four questions a chart cannot answer

| | The question | What enforces it |
|---:|---|---|
| **1** | Was the source public in time? | Every passage is checked against the ASX session, in AEST or AEDT. Anything published after the close cannot explain that day. |
| **2** | Is the source authoritative? | A search snippet can point to a document. It can never serve as proof. |
| **3** | Does the cause fit the move? | Gap, intraday move, turnover and market-relative return are computed in code before any reasoning starts. |
| **4** | Were the alternatives checked? | All seven lanes end as complete, partial, failed or skipped, each with a reason in the report. |

Two data providers that disagree are never averaged. The conflict stays visible and caps the confidence.

## What the model is allowed to do

Gemini has two jobs: rank the hypotheses, then attack the leading one. It picks from numbered assertions that already exist.

| The model may | Only code may |
|---|---|
| Select registered assertion IDs | Fetch data or call a provider |
| Rank competing explanations | Calculate a return |
| Name one missing piece of evidence | Create an evidence ID or change a source's role |
| Challenge its own first answer | Set confidence and publish the claim |

The final sentence is compiled from validated spans, so the report contains no free-form causal prose from the model.

## Open the case yourself

The recorded BHP case needs no market-data or model credentials. Its prices, announcement and reasoning step are scripted, so it demonstrates the workflow and the evidence rules, not model quality.

You need Python 3.12, Node.js 22 and pnpm 10.

```bash
git clone https://github.com/MavCui/ASX-Investigation-Agent.git
cd ASX-Investigation-Agent

python3.12 -m venv .venv
.venv/bin/python -m pip install --upgrade pip==25.3
.venv/bin/python -m pip install -e '.[dev]'
pnpm --dir web install --frozen-lockfile

cp .env.example .env
PYTHONPATH=src .venv/bin/uvicorn asx_investigator.main:app --reload
```

In a second terminal:

```bash
pnpm --dir web dev
```

Open `http://localhost:5173`, choose **Recorded case**, and investigate `BHP` on `2026-08-20`. The recorded path requires no financial-data or model credentials.

![The research workbench with a completed recorded BHP investigation](docs/assets/workbench-overview.png)

<details>
<summary><b>Use live providers</b></summary>

Secrets are backend-only environment variables. Fill in only the providers you intend to use in the ignored `.env` file:

```dotenv
GEMINI_API_KEY=
GEMINI_MODEL=gemini-3-flash-preview
EODHD_API_KEY=
MARKETSTACK_API_KEY=
TAVILY_API_KEY=
```

EODHD is the primary market source and Marketstack a governed fallback. External gold evaluation also needs a versioned AUD pricing schedule; read [Evaluation](docs/evaluation.md) before running a paid model path.

</details>

## What has been proven, and what has not

| Gate | Result | What it tells you |
|---|---|---|
| Tests, lint, frontend and build | `PASS` | The release-candidate contracts hold |
| Recorded policy cases | `24/24 PASS` | Workflow and safety rules are reproducible on synthetic cases |
| External development set, 24 cases | `NOT_RUN` | Real attribution accuracy is unmeasured |
| Sealed holdout, 12 cases | `NOT_RUN` | Generalisation is unmeasured |
| Live provider approval | `NOT_RUN` | Live operation is not approved |

`LOW`, `MEDIUM` and `HIGH` rank the strength of evidence. They are uncalibrated and are not probabilities. The current record is in [Release status](docs/release-status.md).

## Inside the machine

A Python 3.12 state machine behind FastAPI, SQLite for cases and evidence, and a React 19 workbench. Four decisions shape it, explained in [one short document](docs/decisions/four-core-decisions.md): bounded tools, small typed context, non-causal memory and separated evaluation.

<details>
<summary><b>One investigation, step by step</b></summary>

```mermaid
sequenceDiagram
    actor Analyst
    participant UI as Research Workbench
    participant API as FastAPI
    participant CaseManager
    participant Repo as SQLiteCaseRepository
    participant Service as InvestigationService
    participant K as Investigation Kernel
    participant P as LiveToolGateway
    participant A as ArtifactStore
    participant G as GeminiInvestigationReasoner
    participant EvidenceRegistry as SQLiteEvidenceRegistry

    Analyst->>UI: ASX ticker + trading date
    UI->>API: POST investigation request
    API->>CaseManager: create(request)
    CaseManager->>Repo: Create version and append queued event
    CaseManager->>Service: investigate(request, persist_stage callback)
    Service->>K: run typed state machine
    K->>P: Resolve instrument, session and market facts
    P->>A: Freeze raw response and document bytes by SHA-256
    P-->>K: Typed outcomes, artifact hashes and EvidenceItems
    K->>P: Execute eligible retrieval lanes
    P-->>K: Evidence IDs, timing, authority and locators
    K->>G: generate(packet with allowed assertion IDs)
    opt One justified evidence gap
        G-->>K: Targeted lane request
        K->>P: One bounded follow-up
    end
    K->>G: challenge(packet, ID-only prior decision)
    G-->>K: Selection and challenge result
    K->>K: Mechanism, timing, citation and confidence checks
    alt Publication contract passes
        K-->>Service: Cited report + confidence band
    else Evidence or coverage is inadequate
        K-->>Service: Audited abstention or incomplete report
    end
    Service-->>CaseManager: InvestigationReport
    CaseManager->>EvidenceRegistry: Persist version-scoped exact passages
    CaseManager->>Repo: Save checkpoints, events and completed report
    UI->>API: GET case version
    API->>Repo: Load immutable report
    API-->>UI: Allowlisted public projection
```

</details>

<details>
<summary><b>Main components</b></summary>

```mermaid
classDiagram
    direction LR

    class CaseManager {
      +create(request)
      +create_version(case_id, refinement)
      +retry(case_id)
    }
    class InvestigationService {
      +investigate(ticker, trade_date, ...)
    }
    class InvestigationKernel {
      +run(ticker, trade_date, ...)
    }
    class RetrievalPlanner {
      +build(instrument, session_date, move, context_facts)
    }
    class InvestigationTools {
      <<Protocol>>
      +resolve_instrument(ticker)
      +execute_retrieval_task(ticker, date, task)
      +targeted_retrieve(ticker, date, query, purpose)
    }
    class LiveToolGateway {
      +get_market_data(ticker, date)
      +get_corporate_actions(ticker, date)
      +execute_retrieval_task(ticker, date, task)
    }
    class InvestigationReasoner {
      <<Protocol>>
      +generate(packet)
      +challenge(packet, hypotheses)
    }
    class GeminiInvestigationReasoner {
      +generate(packet)
      +challenge(packet, hypotheses)
    }
    class SQLiteCaseRepository {
      +create_case(...)
      +save_checkpoint(checkpoint)
      +complete_version(version_id, report)
    }
    class ArtifactStore {
      +put(content, mime_type)
      +get(artifact_id)
    }
    class SQLiteEvidenceRegistry {
      +register(version_id, evidence)
      +get(version_id, evidence_id)
      +search(version_id, query)
    }
    class SharedMemoryRepository {
      +put_reference_fact(...)
      +list_context_facts(ticker, as_of)
    }

    CaseManager --> InvestigationService
    InvestigationService *-- InvestigationKernel
    InvestigationKernel --> RetrievalPlanner
    InvestigationKernel --> InvestigationTools
    InvestigationKernel --> InvestigationReasoner
    GeminiInvestigationReasoner ..|> InvestigationReasoner
    CaseManager --> SQLiteCaseRepository
    CaseManager --> SQLiteEvidenceRegistry
    CaseManager --> SharedMemoryRepository
    LiveToolGateway ..|> InvestigationTools
    LiveToolGateway --> ArtifactStore
```

</details>

<details>
<summary><b>What memory may carry between cases</b></summary>

Provider health, source policy, calendar rules and reviewed calibration metadata may persist. Past causal claims, model summaries and sealed labels may not, so one investigation cannot bias the next.

```mermaid
flowchart LR
    subgraph Runtime[Investigation runtime]
        RunState[Typed run state] --> Checkpoints[Hashed checkpoints]
        Checkpoints --> CaseMemory[Immutable case versions]
        SharedMemory[SharedMemory<br/>allowlisted + expiring] -->|CONTEXT_ONLY| RunState
        Blocked[Prior claims, summaries,<br/>ticker conclusions, holdout labels] -. rejected .-> SharedMemory
    end

    subgraph Evidence[Evidence plane]
        Providers[InvestigationTools outcomes] --> ArtifactStore[ArtifactStore<br/>raw SHA-256 snapshots]
        Providers --> EvidenceItems[Case-scoped EvidenceItems]
        EvidenceItems --> Assertions[Time-eligible assertions]
        Assertions --> RunState
    end

    subgraph Evaluation[Evaluation plane]
        Recorded[24 recorded policy sentinels] --> ReleaseGates[ReleaseGates]
        Development[24 external development cases] --> ReleaseGates
        Holdout[12 sealed holdout cases] --> BlindGrader[External blind grader]
        BlindGrader --> ReleaseGates
        Live[Credentialed Live canaries] --> ReleaseGates
    end

    CaseMemory -. public allowlist .-> Report[JSON / Markdown / UI]
    ReleaseGates -. reviewed calibration metadata only .-> SharedMemory
```

</details>

## Limits

- Single-user software for local or controlled review. There is no authentication or tenant boundary.
- Search is bounded and can miss a real catalyst. Abstaining is the intended result when support is weak.
- Older cases may lack point-in-time primary sources.
- This is investigation support, not investment advice.

Report security issues through [GitHub Security Advisories](https://github.com/MavCui/ASX-Investigation-Agent/security/advisories/new); see [SECURITY.md](SECURITY.md).

**Read further:** [Product](docs/product.md) · [Product design](docs/product-design.md) · [Development plan](MASTER_DEVELOPMENT_PLAN.md) · [All documents](docs/README.md)

## License status

Copyright © 2026 Zhanlin Cui. No open-source license has been granted. You may inspect this repository, but reuse, redistribution and derivative works require explicit permission from the copyright holder.
