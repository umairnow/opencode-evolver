# Module design

This is the implementation contract for `src/opencode_evolver`. Private helper
modules are allowed, but no layer may bypass the interfaces below.

```mermaid
flowchart TD
  CLI[cli] --> App[application]
  App --> Domain[domain]
  App --> Ports[ports]
  Adapters[adapters] --> Ports
  Adapters --> Domain
  Config[config] --> CLI
```

`domain` uses only the standard library. `ports` imports domain types only.
`application` depends on domain and ports, never a provider SDK. `cli` is the
composition root that loads configuration and wires adapters.

| Module | Responsibility | Public operations/types |
|---|---|---|
| `domain.models` | immutable values, lifecycle enums | `Item`, `Run`, `Claim`, `RunState`, `ValidationReport`, `Publication` |
| `domain.policy` | pure eligibility, retries, paths, transitions | `can_transition`, `retry_decision`, `evaluate_diff_policy` |
| `ports.engine` | coding-engine boundary | `execute(task, sink)`, `cancel(run_id)` |
| `ports.store` | transactional persistence/leases | `claim_item`, `transition_run`, `append_artifact`, `release_claim` |
| `ports.source` | discovery boundary | `discover(cursor)` |
| `ports.workspace` | isolated Git boundary | `prepare`, `diff`, `run_check`, `commit`, `cleanup` |
| `ports.publisher` | remote publication boundary | `publish(commit, branch, metadata)` |
| `application.discovery` | polling, normalization, deduplication | `DiscoveryService.poll` |
| `application.scheduler` | ordering, limits, claims | `Scheduler.next_run` |
| `application.runner` | execute one state machine | `RunService.execute` |
| `application.worker` | loop, signals, concurrency | `Worker.start`, `Worker.stop` |
| `adapters.*` | Git, store, sources, engines, host integrations | adapter factories |
| `config` | load, merge, validate, redact settings | `Settings`, `load_settings` |
| `cli` | commands and exit codes | `run`, `worker`, `list`, `show` |

## Core contracts

`Item` has stable `key`, source, title/body, priority, payload hash and source
metadata. Source adapters create the key; the scheduler never infers it.
`Run` has UUID, item key, increasing attempt, state, worker/lease, revisions,
timestamps, and failure detail. Domain methods reject invalid state edges.

`EngineTask` is the only task visible to an engine adapter: workspace path,
task text, repository/base metadata, allowed paths, validation descriptions,
deadline, correlation ID—never secret values. `EngineResult` contains provider
run ID, terminal outcome, summary, usage, retry class, artifact references.
`EngineEvent` is one of `started`, `message`, `tool_call`, `tool_result`,
`progress`, `completed`, or `failed`.

All ports are asynchronous, accept cancellation/deadline context, map provider
exceptions to domain errors, and are concurrent-safe across run IDs. A workspace
is single-run. The store's claim is atomic and transitions are CAS. The publisher
is idempotent for branch and commit SHA. Workspace command output is a bounded
artifact, not a raw thrown exception.

## Concrete adapter rules

Initial source is `adapters.sources.filesystem`: fixed repository-relative task
directory, no symlink escape, stable declared ID or canonical path/content key,
no execution of task content. Initial workspace adapter uses noninteractive Git,
verifies repository identity, fetches only configured remote/base ref, and stores
the created branch. Engine adapters own auth, provider retry/error mapping,
event normalization, cancellation, and version capture; native path controls are
defense in depth, while validation is final enforcement.

## CLI and tests

`worker` continuously polls/executes. `run ITEM_KEY` performs one eligible item.
`list` filters items/runs; `show RUN_ID` reports redacted details/artifacts.
`--dry-run` may plan but never create worktree, call engine, commit, push, or PR.
Human output goes stdout and structured logs stderr. Exit: 0 success, 2 bad
arguments/settings, 3 no item, 4 execution/validation failure, 5 infrastructure.

Unit-test policy/state edges; contract-test each port including cancellation and
idempotency; integration-test fake engine + temporary worktree + local bare
remote. End-to-end tests prove duplicate claims are blocked, expired claims are
recovered, validation blocks publication, and lost acknowledgements do not
duplicate PRs.
