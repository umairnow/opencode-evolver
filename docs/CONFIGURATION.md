# Configuration

Settings come from TOML, environment, and CLI flags. Unknown keys are errors
except provider-owned `engine.options`. Precedence is defaults < file < env <
flags. Env names are `OPENCODE_EVOLVER_` plus uppercase dotted key with dots as
double underscores, e.g. `OPENCODE_EVOLVER_WORKER__MAX_CONCURRENCY=4`. Env lists
are JSON; durations are seconds or ISO-8601. File paths resolve beside the file;
CLI/env paths resolve from current directory.

## Minimum configuration

```toml
[repository]
path = "/srv/repos/example"
remote = "origin"
base_branch = "main"
[engine]
name = "example-engine"
[store]
url = "postgresql://evolver@db/evolver"
```

Repository must be a clean non-bare checkout. `expected_remote_url`, when set,
is a safety pin. PostgreSQL is required for multiple workers; SQLite only permits
`worker.max_concurrency = 1`.

| Key | Default | Rule |
|---|---:|---|
| `repository.path` | — | required checkout path |
| `repository.remote` | `origin` | existing remote |
| `repository.base_branch` | `main` | branch without `refs/heads/` |
| `repository.expected_remote_url` | unset | canonical remote safety pin |
| `repository.allowed_paths` | `[]` | globs; empty permits tracked paths except `.git` |
| `repository.forbidden_paths` | `[]` | deny globs evaluated after allow-list |
| `workspace.root` | system temporary directory | writable, outside controller checkout |
| `workspace.retention` | `on_failure` | `never`, `on_failure`, `always` |
| `source.type` | `filesystem` | registered source adapter |
| `source.path` | `.opencode-evolver/tasks` | filesystem source directory |
| `source.poll_interval` | `60s` | positive duration |
| `scheduler.max_attempts` | `3` | integer 1–20 per payload version |
| `scheduler.cooldown` | `1h` | non-retryable failure delay |
| `scheduler.lease_duration` | `15m` | at least 20% longer than engine+validation timeout |
| `worker.max_concurrency` | `1` | integer 1–64; SQLite requires 1 |
| `worker.shutdown_grace` | `60s` | positive duration |
| `engine.name` | — | required registered adapter |
| `engine.timeout` | `20m` | positive and less than lease |
| `engine.options` | `{}` | provider-owned JSON-compatible options |
| `validation.commands` | `[]` | ordered commands; `name` and `argv` required |
| `validation.require_nonempty_diff` | `true` | reject no-change success |
| `validation.secret_scan` | `true` | scan added content before commit |
| `validation.max_output_bytes` | `1048576` | per-stream capture cap |
| `git.commit_enabled` | `false` | permits commit after validation |
| `git.author_name` / `git.author_email` | — | required when committing |
| `publish.enabled` | `false` | requires commit enabled |
| `publish.provider` | — | required when publishing |
| `publish.draft` | `true` | new PRs default draft |
| `observability.log_format` | `json` | `json` or `text`; worker requires JSON |
| `artifacts.root` | `.opencode-evolver/artifacts` | writable; never inside worktree |

Each validation command has unique `name`, nonempty literal-argument `argv`,
optional timeout, `required` (true by default), and non-secret `env`. Shell
strings are forbidden. Nonzero exit, timeout, output overflow, or start failure
is failure. Optional failure is retained but cannot override required failure.

Secrets are references only: `secret://NAME` uses the selected secret provider;
the default reads environment variable `NAME`. Only provider credentials/options
may be secret references. Redacted settings and reference names (never values)
are persisted. Task text, output, and engine events are redacted before storage.

## Example

```toml
[repository]
path = "/srv/repos/payments-api"
expected_remote_url = "git@github.com:acme/payments-api.git"
allowed_paths = ["src/**", "tests/**", "docs/**"]
forbidden_paths = [".github/workflows/**", "infra/**"]
[workspace]
root = "/var/lib/opencode-evolver/worktrees"
[engine]
name = "codex"
timeout = "15m"
[engine.options]
api_key = "secret://CODEX_API_KEY"
[[validation.commands]]
name = "test"
argv = ["uv", "run", "pytest", "-q"]
[git]
commit_enabled = true
author_name = "opencode-evolver"
author_email = "automation@example.com"
[publish]
enabled = true
provider = "github"
draft = true
```

Startup logs a settings fingerprint and redacted resolved settings; a fingerprint
change represents a new execution policy for audit purposes.
