# Lightrail

Lightrail is a protocol-aware data-plane sidecar for AI agents. It is designed to capture agent egress, evaluate structured policy, broker secrets without exposing them to the agent, validate payloads, and emit traces plus tamper-evident audit events.

## License

Copyright (c) 2026 alserok

This project is licensed under the [Creative Commons Attribution-NoDerivatives 4.0 International License](https://creativecommons.org). See the [LICENSE](./LICENSE) file for details.



## What works today

- Strict, versioned YAML configuration validation: `lightrail config validate`
- Structured policy DSL with lint, tests, explanation, and formatting:
  - `lightrail policy lint`
  - `lightrail policy test`
  - `lightrail policy explain`
  - `lightrail policy fmt`
- Deny-by-default evaluation with priorities and deny-on-tie semantics
- Typed obligations for secret injection, masking, audit levels, response limits, SQL settings, and timeouts
- Unit tests, fuzz seeds, and a cross-platform CI workflow
- Example policy, test suite, evaluation input, and configuration

Not implemented yet: traffic interception, MCP/HTTP/gRPC/SQL adapters, secret providers, telemetry exporters, and audit sinks. The configuration and policy schemas are already shaped around them.

## Quick start

```bash
go run ./cmd/lightrail config validate --config examples/config.yaml
go run ./cmd/lightrail policy lint examples/policy.yaml
go run ./cmd/lightrail policy test --policy examples/policy.yaml --tests examples/policy-tests.yaml
go run ./cmd/lightrail policy explain --policy examples/policy.yaml --input examples/input.json
```

Build a local binary:

```bash
go build -trimpath -o bin/lightrail ./cmd/lightrail
```

## Architecture direction

```
app containers ── egress TCP ──▶ netfilter redirect (pod netns)
                                      │
                                      ▼
                          Lightrail transparent listeners
                          demux: port · SNI/ALPN · magic bytes
                          ┌────────┬────────┬────────┬────────┐
                          MCP      HTTP     gRPC     SQL
                          └────────┴────┬───┴────────┴────────┘
                                        ▼
                       identity → policy → secrets → validate
                                        ▼
                       telemetry/audit → upstream (TLS/mTLS)
```

Key decisions:

- **Transparent egress capture** using netfilter inside the pod or local network namespace. No Envoy or Istio dependency.
- **Manual Kubernetes injection**: an init container installs redirect rules; a non-root sidecar does the proxying.
- **MITM allowlist**: TLS is intercepted only for configured upstreams; everything else passes through.
- **Structured YAML policy**, not a scripting language. Rules are typed, linted, tested, and fuzzed.
- **Secrets are references**, never configuration values. Injection happens at egress.
- **One binary**, no control plane. Configuration and policy travel through GitOps/CI.
- **Egress only** in v1.

Read the detailed decisions in [docs/adr/0001-transparent-interception.md](docs/adr/0001-transparent-interception.md) and [docs/adr/0002-policy-dsl.md](docs/adr/0002-policy-dsl.md).

## Repository layout

| Path | Purpose |
|---|---|
| `cmd/lightrail` | CLI entrypoint |
| `internal/cli` | Cobra command tree |
| `internal/config` | Strict configuration schema and validation |
| `internal/policy` | Policy DSL parser, compiler, evaluator, tests |
| `internal/logging` | Structured logging with redaction |
| `internal/version` | Build metadata |
| `examples` | Runnable configuration and policy examples |
| `docs` | Architecture decisions, policy spec, threat model, roadmap |
| `deploy` | Container packaging |
| `test` | Reserved for e2e and conformance suites |

## Development

```bash
go test ./...
go test -race ./...
go vet ./...
gofmt -l cmd internal
```

See [docs/roadmap.md](docs/roadmap.md) for the milestone plan and [docs/policy-spec.md](docs/policy-spec.md) for the policy language.

## Security

Lightrail handles credentials and authorization decisions. Do not put secret values in configuration or policy files. See [docs/threat-model.md](docs/threat-model.md) and [SECURITY.md](SECURITY.md).
