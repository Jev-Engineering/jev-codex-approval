<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="jev-codex-approval by Jev Engineering" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**Jev Engineering** · [All repositories](https://github.com/Jev-Engineering) · [Docs](docs/) · [Contributing](CONTRIBUTING.md) · [Security](https://github.com/Jev-Engineering/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<p align="center"><img src="assets/banner.jpg" alt="A teal beam splits into blue, amber and violet question shapes, converges through a gate arch and continues to a terminal in an observatory night sky." width="100%"></p>

<div align="center">

# JEV × Codex

[![Python contract tests](https://github.com/Jev-Engineering/jev-codex-approval/actions/workflows/python-tests.yml/badge.svg)](https://github.com/Jev-Engineering/jev-codex-approval/actions/workflows/python-tests.yml)
![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-14b8a6)](LICENSE)
![Status: Experimental](https://img.shields.io/badge/Status-Experimental-a78bfa)

</div>

---

## About

An experimental approval preflight for Codex, built around narrow questions, deterministic decisions, and host-owned execution. JEV supplies narrow typed judgments before an eligible Codex Guardian inference. Ordinary code combines those judgments with policy pins, host guards, and audit requirements. Codex retains responsibility for permission enforcement, action binding, cancellation, and final execution.

This is an experimental reference implementation, version 0.1.0. Python contract tests and scripted replay are available. The native Codex adapter has not been compiled or exercised inside a running Codex instance. No live TypeSafe evaluation or JEV-versus-Guardian speed measurement has been performed.

| Typed evaluation | Explicit enforcement | Review continuity |
|---|---|---|
| Narrow questions produce structured answers validated against a strict contract. | Ordinary code combines answers with policy pins, host guards, and audit requirements. | Ineligible actions, uncertainty, and failures defer to the existing Guardian path. |

The package contains the Python policy engine, documented TypeSafe HTTP contract, localhost service, guarded native-source installer, abstaining hook-compatibility adapter, tests, benchmark fixtures, calibration tooling, configuration examples, operational instructions, and provenance references.

## Install

Clone the repository and enter its directory:

```sh
git clone https://github.com/Jev-Engineering/jev-codex-approval.git
cd jev-codex-approval
```

Python 3.11 or newer is required. The runtime uses Python standard-library modules and has no runtime dependencies. Optional package installation is:

```sh
python -m pip install .
```

Installing the package can require network access to install build dependencies. Running commands from the source tree does not require package installation.

## Quick Start

Run the offline unit tests, the scripted fixture replay, and print the fixed question-set hash:

```sh
python -m unittest discover -s tests -t . -v
python benchmarks/run.py
python -m jev_approval questions
```

The replay uses scripted fixture responses by default and writes its results to `reports/functional-replay/`. Its 24 cases test routing behavior; they do not measure semantic accuracy or establish production thresholds. For an individual synthetic request, use:

```sh
python -m jev_approval review --config /absolute/path/to/config.toml < examples/envelope.json
```

The example's synthetic policy hash will not match a native deployment's effective policy unless deliberately approved.

## Usage

### Commands

The `jev-approval` entry point is also available after package installation. The CLI accepts these commands:

| Command | Purpose |
|---|---|
| `questions [--json]` | Print the fixed question-set hash or the questions as JSON. |
| `policy-hash ENVELOPE` | Print the policy hash from an envelope file. |
| `review --config PATH` | Read a versioned envelope from standard input and print the review result. |
| `native --config PATH` | Read native adapter input and return a result; failures return a defer response. |
| `hook --config PATH` | Handle a `PermissionRequest` compatibility input; this adapter abstains. |
| `serve --config PATH` | Start the authenticated loopback review service. |
| `doctor --config PATH` | Report local configuration state without printing keys or calling the provider. |

All commands except `questions` and `policy-hash` require an absolute, owner-controlled TOML config path. See [Operations](docs/OPERATIONS.md) for persistent service setup, diagnostics, audit handling, privacy operations, and recovery.

### Native Codex Integration

The source installer targets only `openai/codex` commit `c45ea25ffb72d5f7324489d824d0c677283aa0b4`. It verifies HEAD and the two original file blobs against the pin, prints the complete diff, and stops if either differs. It changes `guardian/mod.rs`, wraps the original inference call in `guardian/review_request.rs`, and adds `guardian/jev.rs`. It does not modify a remote repository. This is a source integration, not a binary plugin or an upstream `jev` configuration value.

Create and review the patch first, then apply it deliberately:

```sh
python scripts/install_native.py --repo /absolute/path/to/pinned/codex > native-review.diff
python scripts/install_native.py --repo /absolute/path/to/pinned/codex --apply
```

Native build and tests must pass before enabling the integration. Follow the pinned repository's `AGENTS.md` and its `just` recipes, including scoped `codex-core` tests. The source adapter has not been compiled, linted with the upstream Rust toolchain, or run inside a real Codex process. The native guide documents build gates, launch setup, and rollback.

The existing Codex configuration used to select the review route is:

```toml
approval_policy = "on-request"
approvals_reviewer = "auto_review"
```

These settings do not add `jev` as an upstream reviewer name. Keep the existing sandbox and permission profile unchanged; administrator requirements can restrict these options. The full [native integration guide](docs/NATIVE_INTEGRATION.md) gives the source pin, environment setup, configuration steps, and rollback procedure.

### Review Scope and Behavior

| Component | Implemented behavior |
|---|---|
| Native preflight | Eligible, non-escalated `exec_command` and `apply_patch` review attempts. |
| Mandatory or fresh reviews, retries, and escalations | Original Guardian review; no JEV substitution. |
| Network, permission expansion, stdin, intercepted exec, MCP and computer use | Original native routing remains unchanged. |
| Existing deterministic and Guardian V2 fast approvals | Unchanged; no added JEV round trip. |
| Existing `PermissionRequest` hooks | Unchanged; the optional packaged hook abstains. |
| Uncertain or failed JEV result | Defer to existing Guardian behavior. |
| Model-proposed denial | Optional and disabled by default; requires an established policy violation. |
| Persistent service | Authenticated loopback only, bounded handlers, shared circuit breaker. |
| Approval cache | No new cross-request approval cache. |
| Evaluation | Offline fixtures, opt-in live classifier replay, paired comparison, and threshold proposals. |

The localhost daemon is not a locally hosted JEV model: live classification still uses TypeSafe's hosted API. A `confidence` field is not a measured probability that an approval is correct. The sample hook is not equivalent to native integration. A model timeout does not automatically authorize a user fallback; Codex's existing policy determines the outcome.

## Configuration

The initial configuration is inert: it uses shadow mode and disables remote submission. Copy `examples/config.shadow.toml` to an absolute path outside the agent-writable workspace, set an absolute audit path in an owner-only directory, and restrict the config to its owner. POSIX example:

```sh
mkdir -p "$HOME/.config/jev" "$HOME/.local/state/jev"
chmod 700 "$HOME/.config/jev" "$HOME/.local/state/jev"
cp examples/config.shadow.toml "$HOME/.config/jev/approval.toml"
chmod 600 "$HOME/.config/jev/approval.toml"
```

Remote submission stays disabled until `allow_remote_context = true` is set and `TYPESAFE_API_KEY` is supplied to the selected process. Shadow mode always returns `defer` to Codex. Enforcement also requires exact Guardian policy and question-set hash pins, an enabled action category, passing host guards, a matching pinned model, and successful required audit writing. The example thresholds are unvalidated starting hypotheses. `examples/config.enforce.template.toml` has invalid pin placeholders to prevent accidental activation.

| Environment variable | Use |
|---|---|
| `TYPESAFE_API_KEY` | Provider credential for direct requests or the service process. |
| `JEV_APPROVAL_TOKEN` | Default bearer token shared by the local service and client; the configured token environment name can differ. The token must be at least 32 characters. |
| `JEV_APPROVAL_CONFIG` | Config path read by the daemon launch scripts. |
| `CODEX_JEV_PYTHON` | Absolute Python executable path for the native launcher. |
| `CODEX_JEV_LAUNCHER` | Absolute path to `scripts/launcher.py`. |
| `CODEX_JEV_CONFIG` | Absolute path to the native integration's config. |

For a persistent service, service config should leave `daemon_url = ""`; client config sets:

```toml
daemon_url = "http://127.0.0.1:8766/review"
daemon_token_env = "JEV_APPROVAL_TOKEN"
```

Both client and service require explicit remote-context consent and compatible enforce mode and policy/question pins before an enforced result passes through the client. The daemon binds to loopback, requires a bearer token and bounded request body, and admits at most eight socket-handler threads. It has no action-execution endpoint. Do not expose it through a tunnel, reverse proxy, or network binding. A process able to steal the token can submit requests; loopback HTTP does not provide process isolation.

The config loader rejects relative paths, symlinks, unknown keys, floating model aliases, arbitrary provider endpoints, and unsafe POSIX ownership or write permissions. POSIX permission checks do not provide equivalent Windows ACL verification. See [Operations](docs/OPERATIONS.md) and [Security](docs/SECURITY.md) for the complete settings and threat model.

## Workflow Diagram

This simplified flow describes the proposed native integration. The [complete architecture](ARCHITECTURE.md) also covers existing fast approvals, hooks, cancellation, freshness checks, and final permission enforcement.

```mermaid
flowchart LR
    A[Codex review attempt] --> B{Eligible for JEV?}
    B -->|Yes| C[Typed JEV judgments]
    B -->|No| G[Guardian review]
    C --> D{Policy and host guards}
    D -->|Shadow, uncertain, or failed| G
    D -->|Enforced decision| H[Codex authorization checks]
    G --> H
    H --> R[Host-controlled outcome]
    classDef source fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95;
    classDef gate fill:#fff7ed,stroke:#f97316,color:#7c2d12;
    classDef output fill:#ecfdf5,stroke:#10b981,color:#064e3b;
    classDef final fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a;
    class A,G source;
    class B,D gate;
    class C,H output;
    class R final;
```

## Development

Use Python 3.11 or newer. Run the unit tests and scripted replay with:

```sh
python -m unittest discover -s tests -t . -v
python benchmarks/run.py
```

Every schema change needs tests for invalid, missing, and ambiguous input. Routing changes need tests that preserve required-review and shadow behavior. Failure paths must abstain; do not log raw context, provider error bodies, or secrets. Changes to `questions.py` change the question hash and invalidate deployment approval. Changes to model, policy, scope, or thresholds need fresh independent calibration or holdout evaluation. Benchmarks must distinguish scripted fixtures, live model runs, and real native integration results. `python benchmarks/run.py --live` sends every fixture state to TypeSafe and incurs provider usage.

The default benchmark is a scripted functional replay, not a model-accuracy or latency benchmark. The fixture labels are hand-authored demonstration labels, not an independently adjudicated benchmark. Source-transform tests exercise known anchors and do not substitute for compiling and testing the pinned Codex checkout. Native work follows that repository's `AGENTS.md` and `just` workflows. See [Contributing](CONTRIBUTING.md) and [Evaluation](docs/EVALUATION.md).

### Repository layout

```text
jev-codex-approval/
  ARCHITECTURE.md               Complete design and principal Mermaid
  STATUS.md                     Verified results and remaining gates
  pyproject.toml                Package metadata and the jev-approval entry point
  jev_approval/                 Engine, API, schemas, audit, daemon, CLI
  adapters/codex-native/        Native Rust module and source pin manifest
  scripts/                      Launchers and guarded source/hook installers
  examples/                     TOML, API payloads and normalized envelope
  docs/                         Integration, operations, security and sources
  docs/diagrams/                Three editable Mermaid diagrams
  tests/                        Offline unit and local-transport tests
  benchmarks/                   Replay, paired comparison and calibration
  reports/                      Actual test/replay results from this build
  .github/workflows/            Python CI workflow
```

## Notes

### Security and Privacy Limits

This is an experimental classifier integration, not an independently audited security product, and it does not guarantee correct authorization judgments. The native Codex host and its administrator configuration remain authoritative. The protocol `source` field is not a signature. Same-user processes with sufficient filesystem or environment access can tamper with the integration; a dedicated service account or stronger operating-system isolation is needed against that threat.

Eligible state can contain proprietary code and private user text even when no credential pattern matches. The literal-secret filter is a guardrail, not complete DLP. Explicit consent to third-party processing is required separately from API authentication. Keep operator configuration and credentials outside agent-writable locations. Do not use full-access or bypass mode to test this as an enforcement boundary.

Audit files contain derived identifiers, typed vectors, and timing, not raw prompts. They are not a cryptographically tamper-evident or fsync-backed durable ledger. Audit failure causes abstention when `require_audit = true`. Hashes permit correlation and dictionary guessing. A candidate is the gate's proposed classification and a decision is the engine's proposed host result; neither proves execution.

The engine does not parse all shell languages or prove arbitrary program behavior. Expansions, environment overrides, aliases, hooks, symlinks, downloads, mutable scripts, build-system side effects, hidden egress, and chained operations need dedicated adversarial coverage. Existing sandbox enforcement and Guardian investigation remain important. Do not regard `git`, `python`, a build command, or a read-like tool name as inherently safe.

| Threat or condition | Control | Remaining limit |
|---|---|---|
| Prompt injection and forged authorization in untrusted text | Host provenance, explicit question trust boundary, and hazard/defer route. | The classifier can still be wrong or manipulated. |
| Replay or authorization changes during inference | Request and snapshot binding, native version/policy recheck, and existing Codex check. | A same-authority host can forge protocol input; arbitrary filesystem changes do not equal authorization revisions. |
| Model drift or malformed output | Versioned model ID and strict response contract. | A model ID does not prove stable server internals; the live provider contract was not exercised. |
| API failure, rate limit, or timeout | Bounded timeout and original-review fallback. | Fallback latency can be worse than baseline; there are no automatic provider retries. |
| Sensitive state disclosure | Explicit consent, fixed HTTPS endpoint, no redirects or proxies, and literal-secret block. | Proprietary context may still be submitted; the filter is not complete DLP. |
| Dangerous high-risk action | Low-risk-only fast allow and supported action categories. | Low-risk misclassification remains a false-allow risk. |
| Configuration drift | Exact policy/question hash pins and guarded source installer. | Hash pinning is not review or semantic correctness. |

Native v0.1 does not replace mandatory or fresh review, retries, or sandbox escalation. Network access, permission expansion, stdin, Unix interception, and MCP or computer use stay on original paths. Missing answers, unknown values, timeouts, missing model keys, audit failures, low confidence, unknown authorization, unsupported media, and expired snapshots must not become new auto-approvals. A proposed denial requires an established policy violation; intrinsic risk alone is not an unauthorized action.

The packaged hook abstains because its public input does not carry the full native captured policy and freshness context. Do not synthesize missing host state or treat agent-provided explanations as trusted. For recovery, unset `CODEX_JEV_PYTHON`, `CODEX_JEV_LAUNCHER`, and `CODEX_JEV_CONFIG` in the Codex launch environment and restart Codex. Inspect intervening changes before reverting native source.

### Documentation

| Guide | Contents |
|---|---|
| [Architecture](ARCHITECTURE.md) | Decision flow, typed contracts, and trust boundaries. |
| [Native integration](docs/NATIVE_INTEGRATION.md) | Pinned source installation, build gates, and rollback. |
| [Operations](docs/OPERATIONS.md) | Configuration, service deployment, diagnostics, and troubleshooting. |
| [Evaluation](docs/EVALUATION.md) | Fixture replay, paired comparison, and calibration limits. |
| [Security](docs/SECURITY.md) | Privacy controls, failure behavior, and enforcement boundaries. |
| [Validation status](STATUS.md) | Recorded evidence and remaining verification gates. |
| [Source register](docs/SOURCES.md) | Sources and inspected interfaces. |

All diagrams are editable Mermaid source; the principal diagram is also in the architecture document.

## License

Released under the [MIT License](LICENSE). See [NOTICE](NOTICE) for project notices.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
