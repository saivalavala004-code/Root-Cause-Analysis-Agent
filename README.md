# 🧭 AI-Powered Root Cause Analysis Automation

> Correlates logs, code changes and issue history into an evidence-based RCA draft.

**Agentic AI** · **Highlight:** Faster incident investigation

`n8n` · `Splunk` · `Git` · `Jira` · `LLM` · `RAG`

## Overview

| | |
|---|---|
| **Problem** | Engineers manually correlated logs, recent code changes and ticket history across separate tools. |
| **Solution** | An n8n workflow gathers evidence from Splunk, Git and Jira, correlates it, and has an LLM draft candidate causes for engineer review. |
| **Users** | Application support engineers, SRE teams and incident responders |

## Impact

- Accelerated investigation through automated correlation
- One consolidated evidence view per incident

## Architecture

```mermaid
flowchart TB
  T([🚨 Alert or analyst request]):::io --> N[⚙️ n8n orchestration]:::app
  subgraph EV[Evidence sources]
    S[(Splunk logs)]:::data
    G[(Git history)]:::data
    J[(Jira issues)]:::data
  end
  N --> S & G & J
  S & G & J --> C[🔗 Evidence correlation]:::app
  C --> L[🧠 LLM analysis<br/>candidate causes]:::ai
  L --> H{{👤 Engineer review}}:::guard
  H --> R([📝 Final RCA]):::io
  classDef io fill:#E3F2FD,stroke:#1565C0,color:#0D2B45,stroke-width:2px
  classDef app fill:#E0F7FA,stroke:#00838F,color:#0D2B45
  classDef ai fill:#EDE7F6,stroke:#5E35B1,color:#0D2B45,stroke-width:2px
  classDef data fill:#FFF3E0,stroke:#EF6C00,color:#0D2B45
  classDef guard fill:#FFEBEE,stroke:#C62828,color:#0D2B45,stroke-width:2px
```

## End-to-end call flow

```mermaid
sequenceDiagram
  autonumber
  actor E as Engineer
  participant N as n8n
  participant S as Splunk
  participant G as Git
  participant J as Jira
  participant L as LLM
  E->>N: Start investigation
  par Logs
    N->>S: Query events
    S-->>N: Log evidence
  and Code changes
    N->>G: Look up recent changes
    G-->>N: Change metadata
  and Issues
    N->>J: Look up history
    J-->>N: Related tickets
  end
  N->>N: Correlate evidence
  N->>L: Incident context
  L-->>E: RCA draft with candidate causes
  E->>E: Validate and finalize
```

## AI and engineering concepts

| Concept | How it applies |
|---|---|
| **Workflow orchestration** | n8n coordinates the multi-source evidence collection. |
| **LLM synthesis** | Scattered signals become a readable set of hypotheses. |
| **Decision support** | No automatic remediation. An engineer confirms the cause. |

### Step by step

1. Incident responder or alert starts the investigation.
2. Workflow engine starts and coordinates the RCA process.
3. Fetch log evidence relevant to the incident context.
4. Collect related code-change metadata.
5. Collect relevant issue and work-item history.
6. Align the retrieved signals into an investigation context.
7. Summarize evidence and propose candidate contributing factors.
8. Engineer checks evidence and finalizes the root-cause analysis.

## Tech stack

| Layer | Technology |
|---|---|
| Orchestration | n8n |
| Sources | Splunk, Git, Jira |
| AI | LLM and RAG-based analysis |

## Techniques used

- Workflow orchestration
- Multi-source evidence collection
- Cross-source correlation
- LLM summarization
- Engineer validation

## Hybrid search and reranking (proposed design)

This is a suggested retrieval upgrade, not a documented part of the delivered solution.

```mermaid
flowchart LR
  Q([Query]):::io --> B[BM25 keyword search]:::app
  Q --> V[Vector search]:::ai
  B --> F[Reciprocal rank fusion]:::app
  V --> F
  F --> R[Cross-encoder reranker]:::ai
  R --> C[Top-k context to LLM]:::io
  classDef io fill:#E3F2FD,stroke:#1565C0,color:#0D2B45,stroke-width:2px
  classDef app fill:#E0F7FA,stroke:#00838F,color:#0D2B45
  classDef ai fill:#EDE7F6,stroke:#5E35B1,color:#0D2B45,stroke-width:2px
  classDef data fill:#FFF3E0,stroke:#EF6C00,color:#0D2B45
  classDef guard fill:#FFEBEE,stroke:#C62828,color:#0D2B45,stroke-width:2px
```

- **Hybrid search:** keyword search catches error strings, commit IDs and ticket keys, while vector search matches meaning across logs, commits and tickets.
- **Fusion:** reciprocal rank fusion merges the two rankings without having to compare their raw scores.
- **Reranking:** a cross-encoder rescores a short candidate list so only the most relevant items reach the model.
- **How to prove it helps:** compare recall@k, MRR and latency for vector-only, hybrid, and hybrid with reranking.

## Evals (proposed)

Evidence-link precision; relevant-event recall; engineer-rated hypothesis usefulness; unsupported-cause rate; investigation lead time; workflow completion rate; and connector failure rate.

| Metric | What it measures |
|---|---|
| Evidence precision and recall | Relevant events are linked |
| Unsupported-cause rate | Causes without evidence |
| Usefulness rating | Engineer judgement |
| Lead time | Speed of investigation |

## Observability (proposed)

Capture workflow execution ID, connector status, query duration, item counts, model latency, and analyst disposition. Redact log payloads, tokens, repository paths, ticket contents, and secrets.

| Stage | Signals to capture |
|---|---|
| Workflow | Execution ID, step status |
| Connectors | Query time, item counts, failures |
| Model | Latency, tokens |

## Safety and guardrails (recommended)

Treat retrieved logs and tickets as untrusted input; guard against prompt injection and secret leakage; scope connector permissions; keep RCA as decision support rather than automatic remediation; require engineer validation before changes.

## Production hardening (next steps)

- Treat logs and tickets as untrusted input
- Scope connector permissions and redact secrets

---
*Sanitized case study. No proprietary code, data or internal identifiers are included.*

[← Back to portfolio](../../README.md)
