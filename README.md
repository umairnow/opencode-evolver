# opencode-evolver

`opencode-evolver` is a production orchestration service that repeatedly improves
a target codebase through a controlled change loop. It discovers eligible work,
prepares an isolated workspace, invokes a pluggable coding engine, validates the
result, and optionally publishes a pull request.

It is an orchestrator, not an AI agent: policy, safety, persistence, lifecycle,
and observability are core responsibilities; a coding engine adapter owns the
provider-specific interaction.

## Lifecycle

1. Discover work from configured sources (initially repository-local files).
2. Apply repository, priority, cooldown, concurrency, and safety policy.
3. Atomically claim the item and record a durable run.
4. Create an isolated Git worktree at the selected base revision.
5. Invoke the chosen engine with a normalized task contract.
6. Validate the diff and run configured checks.
7. Commit, push, and create/update a draft PR only when explicitly enabled.
8. Persist artifacts, metrics, terminal status, and retry eligibility.

An engine response is not success. A run succeeds only after the engine has
completed, the diff is policy-compliant, and all required checks have passed.

## Operating model

Deploy it as a trusted CI worker or dedicated automation host with a controlled
Git checkout, a disposable worktree root, least-privilege engine/Git credentials,
a persistent state store shared by all workers, and centralized logs/metrics.

It also supports a one-shot local mode: process one selected item, use the same
state machine and checks as the worker, print the run identifier/outcome, exit.

## Documentation

- [Architecture](docs/ARCHITECTURE.md): components, data flow, lifecycle,
  persistence, failure recovery, and operating guarantees.
- [Modules](docs/MODULES.md): Python package boundaries and contracts.
- [Configuration](docs/CONFIGURATION.md): precedence, settings, validation, and
  secrets.
- [ADR 0001](docs/adr/0001-engine-abstraction.md): coding-engine abstraction.

## Non-goals

The first production release does not autonomously merge PRs or bypass branch
protection, execute untrusted arbitrary work, manage multiple repositories in a
single run, expose an HTTP control plane, or make provider prompt formats part
of the core model.

## Safety invariants

- Each mutating capability—commit, push, PR creation, and engine tool access—is
  separately enabled.
- Every run uses a disposable worktree; the controller checkout remains clean.
- Only one active attempt may hold a logical item claim.
- Inputs, redacted resolved configuration, engine events, checks, revisions, and
  publication URLs are retained as run artifacts.
- Invalid configuration, unknown state, missing required validation, or failed
  persistence prevents publication.

An implementation must offer `run`, `worker`, `list`, and `show` CLI commands,
structured JSON logs, deterministic dry-run planning, graceful shutdown, and
integration tests using a fake engine and local bare Git remote.
