# ADR 0001: Use a stable engine abstraction

- Status: Accepted
- Date: 2026-07-30
- Decision makers: opencode-evolver maintainers

## Context

Coding engines may be local CLIs, hosted APIs, or interactive protocols. Their
authentication, streaming, cancellation, sandboxing, metrics, and failure
semantics differ and evolve faster than orchestration policy. Direct provider
calls in the scheduler/run service would spread volatile types through safety,
persistence, validation, and CLI code, making replacement risky.

## Decision

Core application code depends on an `Engine` port and provider-neutral domain
types; concrete adapters are selected by `engine.name` in the composition root.
The port accepts `EngineTask` plus event sink, supports cancellation, and returns
`EngineResult`. It normalizes provider run ID, terminal outcome, summary, usage,
artifacts, retry class, and bounded typed events. Adapter code owns SDK/CLI,
credentials, option schema, authentication refresh, provider retry, and error
mapping.

The task contains workspace path, task text, base revision, allowed paths,
deadline, and check descriptions. An adapter may change only its workspace. It
may not publish, transition a run, or decide a diff is acceptable. Native engine
sandboxing is defense in depth; validation is final path enforcement. Provider
options remain under `engine.options` and do not leak to orchestration types.

## Consequences

Benefits: engines can change without changing scheduler/store/policy; fake
engines can test all lifecycle paths; run history is consistent; credentials
reach only the engine adapter. Costs: not every provider feature fits; adapters
need cancellation/event/error/redaction contract tests; a capability registry
must reject settings requiring unavailable features (streaming, cancellation,
path sandboxing, usage reporting).

## Alternatives

Directly binding one engine is faster for a prototype but couples policy to a
volatile API. A generic shell-command interface lacks reliable events,
cancellation, capability, and error semantics. A universal agent protocol is not
yet broad enough; it may later be implemented as one adapter.

## Acceptance criteria

No domain/application module imports a provider SDK; a fake engine drives a full
successful run; swapping engines changes only configuration/composition; and all
persisted provider events conform to the normalized event schema.
