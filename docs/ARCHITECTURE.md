# Architecture

## Terms and scope

An **item** is requested repository work; a **run** is one attempt to process an
item; an **engine** is a coding system; a **workspace** is a disposable Git
worktree; a **publisher** performs remote Git/PR actions. One configuration
operates on one repository, identified by canonical remote URL and base branch.
Those identifiers are persisted with every run.

## Components

```mermaid
flowchart LR
  Source[Work sources] --> Discovery[Discovery]
  Discovery --> Scheduler[Scheduler and claim manager]
  Scheduler --> Orchestrator[Run orchestrator]
  Orchestrator --> Git[Workspace manager]
  Orchestrator --> Engine[Engine adapter]
  Orchestrator --> Validator[Validator]
  Orchestrator --> Publisher[Publisher]
  Orchestrator --> Store[(State and artifacts)]
  Engine --> Provider[Coding provider]
  Publisher --> Hosting[Git hosting]
```

| Component | Owns | Must not own |
|---|---|---|
| Discovery | normalization, deduplication, eligibility tags | scheduling/execution |
| Scheduler | priority, limits, durable leases | Git or engine calls |
| Orchestrator | one lifecycle state machine, compensation | provider protocols |
| Workspace manager | worktrees, diff inspection, checks, commit | selection/PR creation |
| Engine adapter | provider calls and normalized events | policy/state transitions |
| Validator | command and diff policy | commits/publication |
| Publisher | push and idempotent PR creation | validation |
| Store | transactional runs, claims, artifacts | business policy |

Only the orchestrator transitions run state. Adapters report typed facts.

## State machine

Terminal states are `succeeded`, `failed`, `cancelled`, and `skipped`; every
transition is persisted before the next side effect.

```mermaid
stateDiagram-v2
  [*] --> discovered
  discovered --> claimed
  discovered --> skipped
  claimed --> preparing
  preparing --> executing
  executing --> validating
  validating --> committing
  committing --> publishing
  publishing --> succeeded
  validating --> succeeded: publication disabled
  claimed --> cancelled
  preparing --> failed
  executing --> failed
  validating --> failed
  committing --> failed
  publishing --> failed
  failed --> discovered: retry eligible
```

Claims have an expiry. The worker renews a claim at least every third of its
lease. A reclaimer first fails the expired attempt with `lease_expired`, then
creates a new attempt; it never reuses its workspace. Shutdown stops new claims,
cancels active engines, waits `shutdown_grace`, then releases claims or permits
their expiry.

## Run sequence

1. Scheduler orders candidates by priority descending, source time ascending,
   then stable item key.
2. In one transaction it inserts/updates the item, acquires its repository/item
   lease, and creates a run. Active claims, cooldowns, retry limits, and
   concurrency caps prevent a claim.
3. The run snapshots source payload, resolved redacted settings, policy version,
   engine identity, and base SHA.
4. Workspace manager fetches the base branch, verifies any pinned SHA, creates
   `worktree.root/<run-id>`, and makes a unique branch.
5. Engine receives title/body, repository/base metadata, workspace path, allowed
   paths, check descriptions, deadline, and correlation ID. It returns normalized
   events and one terminal result.
6. Validator rejects forbidden paths, missing/empty diff (when required), binary
   artifacts, secrets, failed/timed-out checks, or absent required check output.
7. A verified diff is committed only when enabled. Publisher pushes that exact
   SHA, then idempotently creates or updates the PR for repository/item key.
8. Store final revisions, result summary, artifacts, timestamps, retry decision;
   release claim; clean workspace under retention policy.

## Persistence

Use PostgreSQL in production; SQLite is permitted only for single-worker local
development. Migrations are mandatory.

| Entity | Required fields |
|---|---|
| `items` | stable item key, source ID, payload hash, priority, first/last seen, disposition |
| `runs` | UUID, item key, attempt, state, worker/lease, engine/version, settings fingerprint, base/head SHA, failure code, timestamps |
| `claims` | repository ID, item key, run ID, lease token/expiry; unique repository/item |
| `artifacts` | run ID, type, URI, SHA-256, size, redaction state, creation time |
| `publications` | run ID, remote branch, pushed SHA, provider ID, URL, state |

Claim acquisition and run creation share one transaction. Transitions use a
compare-and-set `(run_id, current_state)` and append a transition event. Large
payloads are object/filesystem artifacts; the store retains hashes and metadata.

## Failure and recovery

Stable codes: `configuration_invalid`, `source_unavailable`, `claim_conflict`,
`workspace_error`, `engine_timeout`, `engine_error`, `validation_failed`,
`commit_failed`, `publish_failed`, and `cancelled`. Automatic retries apply only
to source/workspace failure, timeout, and provider-marked transient engine error;
they use bounded exponential backoff with full jitter. Policy/validation failures
need changed payload or explicit operator retry.

When push or PR acknowledgement is lost, recovery queries the remote by recorded
commit/branch or deterministic item marker before retrying. A crashed process
cannot cause duplicate publication: the store is authoritative and worktrees are
disposable caches.

## Security and operations

Source content and engine output are untrusted text; they cannot alter resolved
paths, commands, publication settings, or policy. Commands use explicit working
directory, sanitized environment, bounded output, and timeout. Secrets go only
to the adapter needing them and are redacted from logs, artifacts, and settings.

Logs include run ID, item key, repository, component, attempt. Emit counters for
discovered/claimed/completed/failed/retried/published runs, phase duration and
queue-delay histograms, active lease/workspace gauges, and distributed trace
spans. Readiness fails for invalid settings or state-store failure.
