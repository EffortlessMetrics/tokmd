# Threat Model — tokmd

**Generated:** 2026-11-30
**Scope:** Repository-wide STRIDE analysis for `EffortlessMetrics/tokmd`
**Methodology:** STRIDE (Microsoft Threat Modeling)
**Last Reviewed:** 2026-11-30

## 1. System Overview

**tokmd** is a Rust workspace that wraps the `tokei` library to generate
"inventory receipts" and analytics of code repositories. It produces:

- Human-readable summaries (Markdown, TSV)
- Machine-friendly datasets (JSON, JSONL, CSV, CycloneDX SBOM)
- Library facades for Python, Node.js, and WASM consumers
- A CLI binary (`tokmd`) and library API (`tokmd-core`)

**Distribution surfaces:**

| Surface | Mechanism | Trust boundary |
|---------|-----------|----------------|
| CLI binary `tokmd` | Local execution, package managers (cargo, brew, AUR, Docker) | User → tool |
| `tokmd-core` Rust library | Crates.io, source builds | Library user → tool |
| `tokmd-python` (PyO3) | PyPI | Python user → tool |
| `tokmd-node` (napi-rs) | npm | JS user → tool |
| `tokmd-wasm` (wasm-bindgen) | npm (browser/worker) | Web user → tool |
| GitHub Action `action.yml` | GitHub Marketplace | CI pipeline → tool |
| Sensor envelope output | CI artifact consumption | CI → downstream consumers |

**Crates at a glance (18 total):** `tokmd-types`, `tokmd-analysis-types`,
`tokmd-settings`, `tokmd-envelope`, `tokmd-io-port` (Tier 0);
`tokmd-scan`, `tokmd-model`, `tokmd-sensor` (Tier 1); `tokmd-format`,
`tokmd-git` (Tier 2); `tokmd-analysis`, `tokmd-cockpit`, `tokmd-gate`
(Tier 3); `tokmd-core` (Tier 4); `tokmd`, `tokmd-python`, `tokmd-node`,
`tokmd-wasm` (Tier 5).

## 2. Trust Boundaries

| ID | Boundary | Crossed by |
|----|----------|------------|
| TB-1 | User shell → CLI argv | CLI flags, paths, globs |
| TB-2 | Untrusted repository contents → tokmd file walker | Filesystem, symlinks, `.gitignore` |
| TB-3 | tokmd → external `git` binary | `git log`, `git diff`, `git rev-parse`, `git ls-files` (via `std::process::Command`) |
| TB-4 | tokmd → external `cargo` binary | `cargo audit` (cockpit supply-chain gate), `cargo semver-checks` (cockpit contracts gate) |
| TB-5 | Python/Node → tokmd FFI | JSON-string args to `run_json()` |
| TB-6 | CI workflow → repository secrets | `secrets.*` (e.g., `MINIMAX_API_KEY`, `FACTORY_API_KEY`) |
| TB-7 | Scanner → output destination | User-specified `--output`, `--bundle-dir`, `--log` paths |
| TB-8 | Untrusted inputs (paths) → inclusion policy | `--paths`, `--include`, in-memory `inputs[]` |
| TB-9 | In-memory mode → boundary path canonicalization | ReDoS on path normalization |
| TB-10 | WASM host → in-memory filesystem | Sandboxed JS environment |
| TB-11 | Browser runner → GitHub API | `fetch()` to `api.github.com` with an optional user-supplied bearer token |
| TB-12 | CI → container registry | `docker pull` of a pinned `ghcr.io` image tag in the composite action |
| TB-13 | Policy file → gate evaluation | TOML gate policy with RFC 6901 JSON Pointer rules |
| TB-14 | Sensor substrate → diff range | Git-derived changed-file set feeding sensor findings |
| TB-15 | Bundle output → downstream consumers | Handoff/packet bundle directories written to disk and uploaded as artifacts |

## 3. STRIDE Analysis

### Spoofing (S)

| Threat | Severity | Mitigation | Residual risk |
|--------|----------|------------|---------------|
| Fake git history impersonation | LOW | Git is invoked as a subprocess; tokmd reads stdout, not metadata. No trust placed in commit author fields beyond display. | Author field displayed in receipts; do not gate on it. |
| Impersonation via FFI arg fields | LOW | Strict JSON parsing with explicit type validation in `tokmd-core/src/ffi/parse.rs` rejects type mismatches. | Low — caller controls input. |
| GitHub Action impersonation | LOW | The custom `EffortlessMetrics/droid-action-safe` action is SHA-pinned (`7c1377ccbacddc95560d1570547a5baa51de01ec`) in all three Droid workflows. Other workflows pin a mix of SHA and release tags. | Low — supply chain still trusted. |
| Container image substitution in the composite action | LOW | `action.yml` `runtime=container` accepts only an explicit verification-gated tag allowlist (`1.14.0 1.15.0`); mutable aliases such as `latest` are rejected outright. The pull uses an isolated `docker --config` dir so ambient registry credentials cannot influence resolution. | Low — allowlist is a hardcoded constant that must be updated deliberately as tags are verified. |
| Repository/ref substitution via ambient git env | LOW → MITIGATED | All three git spawn sites (`tokmd-git/src/command.rs`, `tokmd/src/git_support.rs`, `tokmd-scan/src/walk/git.rs`) `env_remove` the same 15 `GIT_REPO_SHAPING_ENV` variables, covering repository, index, object-store, discovery, and execution-helper overrides. | Low — defense in depth; verified by `walk_git_env_boundaries` and `git_env_boundaries` tests. |
| Browser runner token misuse | LOW | Token is stored in `sessionStorage` (tab-scoped), not `localStorage`. | Low — a compromised same-origin script could still read it. |

**Result:** Low residual risk. No `medium` or higher spoofing vectors.

### Tampering (T)

| Threat | Severity | Mitigation | Residual risk |
|--------|----------|------------|---------------|
| Unsanitized git refs becoming shell args | HIGH (if reached) → MITIGATED | `tokmd-git/src/command.rs` uses `Command::new("git").arg()` (not shell). `tokmd-git/src/refs.rs::env_base_ref_is_safe` rejects `--`, whitespace, control, and `\\` in refs. `--end-of-options` separator used. `GIT_REPO_SHAPING_ENV` is `env_remove`'d. | LOW — defense in depth applied. |
| Path traversal via scan roots | HIGH (if reached) → MITIGATED | `tokmd-scan/src/path/bounded_path.rs` rejects empty paths, `..` segments, absolute paths. `ValidatedRoot` requires canonicalization. `BoundedPath::existing_relative` enforces `ensure_under_root`. | LOW — tested, including symlink escape. |
| Path traversal via FFI in-memory inputs | HIGH (if reached) → MITIGATED | `tokmd-core/src/ffi/inputs.rs::validate_in_memory_input_path` rejects: empty, >4096 bytes, control chars, leading `/` or `\\`, Windows drive prefixes, `..` segments (checked both via `Path::components()` and a `split(['/','\\'])` pass), all-`.` paths. | LOW — exhaustive rejection. |
| File content write at attacker-chosen path | MEDIUM (if reached) → MITIGATED | `tokmd/src/commands/run.rs` writes to user-provided `--output-dir` or `.runs/tokmd/<id>/` (no traversal). `--output`, `--bundle-dir`, `--log` are added to exclude patterns to prevent recursive read. | LOW — output dirs are user-chosen. |
| Artifact write via handoff/packet bundle paths | MEDIUM (if reached) → MITIGATED | `tokmd/src/commands/handoff/output.rs` joins only hard-coded literal artifact names (`map.jsonl`, `intelligence.json`, `code.txt`, `manifest.json`, `review-links.json`, `proof-links.json`, `evidence-packet-links.json`, `work-order.md`) into the output directory — no user-supplied segment reaches `Path::join`. The composite action additionally rejects an absolute `output-dir` and any `..` segment before invoking `tokmd packet generate`. | LOW — verified by reading every call site. |
| Cargo lockfile tampering | MEDIUM | `tokmd-cockpit/src/supply_chain.rs` invokes `cargo audit --json` and parses structured output. `parse_audit_output` tolerates malformed JSON by returning `Pending`, never `Pass`. | LOW — supply-chain evidence is informational. |
| Workspace lint bypass via file mutation | LOW | `cargo xtask lint-fix` and `cargo xtask gate --check` run as pre-push hooks. CI requires both. | LOW. |
| Injection into .tokeignore / config files | LOW | `.tokeignore` patterns are passed to `tokei`/`ignore` crate, not eval'd. `ConfigMode::Auto` reads tokei config files; `ConfigMode::None` skips. | LOW. |
| Gate policy tampering | LOW | Gate policies are read from a local TOML file and evaluated purely; `tokmd-gate` has no side effects and performs no I/O or subprocess calls. | LOW — policy authoring is a trusted operation. |
| Release binary substitution in the composite action | MEDIUM (if reached) → PARTIALLY MITIGATED | `action.yml` downloads the release asset over HTTPS and verifies it against `checksums.txt` (sha256) using `sha256sum`/`shasum`/`Get-FileHash`. The checksum file itself is not cryptographically signed at the point of use; build provenance is attested separately via `actions/attest-build-provenance` in `release.yml`. | LOW — documented best-practice coverage; see OBS-005. |

**Result:** All `high`/medium tampering vectors are mitigated with defense in depth.

### Repudiation (R)

| Threat | Severity | Mitigation | Residual risk |
|--------|----------|------------|---------------|
| "I never ran that scan" claims | LOW | Receipts include `schema_version`, `generated_at_ms`, scan args, and tool metadata. | LOW — receipts are not cryptographically signed. |
| Audit log tampering | LOW | `cargo xtask gate --check` is the gate; receipts are deterministic. | LOW. |
| Gate verdict tampering | LOW | Gate verdicts are written as JSON artifacts and, in the composite action, uploaded and echoed into the workflow summary. Bundle artifacts carry BLAKE3 hashes in their manifests. | LOW — hashes are not signed. |

**Result:** LOW residual risk. Receipts are auditable but not signed.

### Information Disclosure (I)

| Threat | Severity | Mitigation | Residual risk |
|--------|----------|------------|---------------|
| Secrets in redacted output | MEDIUM (if reached) → MITIGATED | `tokmd-format/src/redact/mod.rs` uses BLAKE3, 16-char prefix, with extension-preserving allowlist (`tokmd-format/src/redact/extensions.rs`). Reverts to bare hash for unknown/unsafe compound suffixes. | LOW — non-allowlisted extensions get bare hash. |
| Path disclosure via receipts | LOW | `--redact=paths|all` mode available. Receipts do not include file contents by default (only counts). | LOW. |
| File content disclosure via `--content` analysis | MEDIUM (if reached) → MITIGATED | `tokmd-analysis/src/content/mod.rs` uses `ContentLimits` (default `max_file_bytes=128KiB`, total `max_bytes`) to bound read. `is_text_like` (null-byte + valid-UTF-8 check) skips binary blobs. | LOW — content is read once into memory. |
| Environment variable leakage into receipts | MEDIUM (if reached) → MITIGATED | `tokmd-git/src/command.rs` strips `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_OBJECT_DIRECTORY`, `GIT_ALTERNATE_OBJECT_DIRECTORIES`, `GIT_COMMON_DIR`, `GIT_CEILING_DIRECTORIES`, `GIT_SSH`, `GIT_SSH_COMMAND`, `GIT_ASKPASS`, `GIT_PAGER`, `GIT_EDITOR`, `GIT_PROXY_COMMAND`, and `GIT_EXTERNAL_DIFF` before spawning git. | LOW — env is not propagated to receipts. |
| Stderr exposure of repository internals | LOW | `git log` runs with `Stdio::null()` for stderr; only stdout is parsed. | LOW. |
| Information disclosure via error messages | LOW | Errors return `TokmdError` enum with typed codes; internal paths not exposed. | LOW. |
| Envelope error leakage in FFI | LOW | `tokmd-envelope/src/ffi.rs` extracts only `data`/`error` fields from the response envelope and formats errors with a typed message plus optional GitHub rate-limit guidance (`retry_after`). | LOW — no raw internal stack or path exposure. |

**Result:** All `medium`/high I-disclosure vectors mitigated.

### Denial of Service (D)

| Threat | Severity | Mitigation | Residual risk |
|--------|----------|------------|---------------|
| Pathological regex via exclude patterns | MEDIUM (if reached) → MITIGATED | `tokmd-scan/src/exclude/` normalizes patterns. `tokmd-scan/src/walk/` uses bounded traversal. | LOW. |
| ReDoS in path normalization | LOW | `tokmd-format/src/redact/mod.rs::clean_path` uses bounded loops with `String::replace` for `/./`. Bounded by input length. | LOW. |
| ReDoS in JSON Pointer evaluation | LOW | `tokmd-gate/src/pointer.rs` implements RFC 6901 iteratively (no recursion, no backtracking) over a fixed token split. | LOW. |
| Resource exhaustion via large git history | MEDIUM (if reached) → MITIGATED | `tokmd-git/src/lib.rs::collect_history` honors `max_commits` and `max_commit_files`. Streaming `BufReader` does not load full history. | LOW. |
| Resource exhaustion via large file read | MEDIUM (if reached) → MITIGATED | `tokmd-analysis/src/content/mod.rs` enforces `DEFAULT_MAX_FILE_BYTES = 128 KiB` and total `max_bytes` limit. | LOW. |
| Pathological FFI JSON payload | LOW | `serde_json::from_str` is recursive; no DoS-specific bounds. The 4 KiB path limit bounds `inputs[]`; arbitrary JSON `args` size is not bounded by the FFI layer itself. | MEDIUM — large-but-valid JSON could spike memory. Observed but not at severity threshold for a finding. See OBS-001. |
| Fuzz target coverage | LOW | 9 fuzz targets in `fuzz/` directory, including `fuzz_entropy` over the content reader. | LOW. |

**Result:** All `medium`/high DoS vectors mitigated or have explicit resource limits. One observation noted but not at severity threshold.

### Elevation of Privilege (E)

| Threat | Severity | Mitigation | Residual risk |
|--------|----------|------------|---------------|
| Code execution via git hooks | MEDIUM (if reached) → MITIGATED | `GIT_REPO_SHAPING_ENV` (15 variables, see Spoofing) is `env_remove`'d before every git subprocess, including `GIT_SSH`, `GIT_SSH_COMMAND`, `GIT_ASKPASS`, `GIT_PAGER`, `GIT_EDITOR`, `GIT_PROXY_COMMAND`, `GIT_EXTERNAL_DIFF`. | LOW. |
| Code execution via Python `pyo3` bindings | MEDIUM (if reached) → MITIGATED | `tokmd-python/src/lib.rs` documents FFI safety invariants. `?` operator used for error propagation; no `unwrap`/`expect`/`panic!` in the binding source. GIL released via `py.detach()` for long scans. | LOW. |
| Code execution via `Command::new` arg construction | HIGH (if reached) → MITIGATED | All `Command::new` invocations in the shipped crates use `.arg()`/`.args()` with fixed literal arguments; none use `sh -c` or `bash -c`, and no user-controlled string is shell-interpolated. The only shell invocations are inside `action.yml`, where inputs are passed as positional parameters and quoted. | LOW. |
| Unsafe memory access | HIGH (if reached) → MITIGATED | `unsafe_code = "forbid"` at the workspace lint level; `undocumented_unsafe_blocks`, `multiple_unsafe_ops_per_block`, and `mem_forget` are denied. The only `unsafe` blocks in the tree are `std::env::set_var` in test code. | LOW. |
| Privilege escalation via supply chain | MEDIUM | `Cargo.lock` is committed. `deny.toml` enforces an advisory check (cargo-deny) with a permissive-license allowlist. `RUSTSEC-2020-0163` (transitive `term_size` via `tokei`) is documented as an upstream limitation with an explicit ignore rationale. | MEDIUM — transitive advisory remains. Observed but not at severity threshold for a finding. See OBS-002. |
| Code execution via WASM host | MEDIUM (if reached) → MITIGATED | `tokmd-wasm` performs no host filesystem access; it operates purely on in-memory inputs. Sandboxed by the WASM runtime. | LOW. |
| Code execution via Node.js bindings | MEDIUM (if reached) → MITIGATED | `tokmd-node` dispatches work through `spawn_blocking` on a Tokio runtime and surfaces errors as JS exceptions; the `expect` calls in the source are all inside `mod tests`. | LOW. |
| Container escape via the composite action | MEDIUM (if reached) → MITIGATED | The container runtime binds only `$GITHUB_WORKSPACE` into the container, runs as the host uid/gid, and pulls from a verification-gated tag allowlist. | LOW — container privileges are the runner's own. |

**Result:** All `high` elevation vectors mitigated. One supply-chain observation noted.

## 4. Out-of-Scope

- Issues in third-party crates (report upstream; not actionable here), except the
  vendored `home-0.5.12` patch, which is intentional and tracked in
  `Cargo.toml` `[patch.crates-io]`.
- Theoretical attacks without realistic exploitation paths.
- Performance regressions that are not denial-of-service.
- GitHub Actions that are pinned by release tag rather than commit SHA, where
  the action is a widely-used first-party upstream (`actions/*`) — see OBS-003.
- Browser-side code in `web/runner/` beyond the client-side trust boundary:
  it runs in the user's own browser with no server-side component.

## 5. Standing Defenses

These defenses are baked into the workspace and should not regress:

1. **Workspace lints** (`Cargo.toml`): `unsafe_code = "forbid"`,
   `unsafe_op_in_unsafe_fn = "deny"`, `unused_must_use = "deny"`,
   `const_item_interior_mutations = "deny"`,
   `function_casts_as_integer = "deny"`, plus a large `clippy` deny list
   including `unwrap_used`, `expect_used`, `panic`, `unreachable`,
   `dbg_macro`, `todo`, `unimplemented`, `indexing_slicing`, `exit`,
   `path_buf_push_overwrite`, `join_absolute_paths`, `float_cmp`,
   `mem_forget`, `await_holding_lock`, `let_underscore_must_use`,
   `unused_result_ok`, and `map_err_ignore`.
2. **Git subprocess isolation**: `git_cmd()` in `tokmd-git/src/command.rs`,
   `tokmd/src/git_support.rs`, and `tokmd-scan/src/walk/git.rs` strips the
   same 15 `GIT_REPO_SHAPING_ENV` variables.
3. **Git ref validation**: `env_base_ref_is_safe` plus the
   `--end-of-options` separator in `rev_exists`.
4. **Bounded path handling**: `BoundedPath` enforces the canonical
   under-root invariant, including symlink-escape rejection.
5. **FFI input validation**: `validate_in_memory_input_path` rejects every
   known bypass path; `run_json_inner` requires a top-level JSON object.
6. **Receipt schema versioning**: Per-family constants in `tokmd-types` and
   `tokmd-analysis-types` — `SCHEMA_VERSION=2`, `COCKPIT_SCHEMA_VERSION=3`,
   `HANDOFF_SCHEMA_VERSION=5`, `CONTEXT_SCHEMA_VERSION=4`,
   `CONTEXT_BUNDLE_SCHEMA_VERSION=2`, `ANALYSIS_SCHEMA_VERSION=9` — kept in
   sync with `CLAUDE.md` by a `tokmd-types` test.
7. **Pinned GitHub Actions**: The Droid workflows pin
   `EffortlessMetrics/droid-action-safe` by SHA; other workflows mix SHA pins
   with first-party release tags (see OBS-003).
8. **License allowlist + advisory check**: `deny.toml` configures
   `cargo-deny`.
9. **Branch protection policy**: the checked-in settings require 1 PR approval
   with CODEOWNERS review and the `Tokmd Rust Result` status check. Live
   protection is repository-specific control-plane state and must be queried
   separately; the settings file is not proof that public `main` is currently
   protected.
10. **Constrained merge policy**: normal swarm and public development PRs use
    squash merges; the publication repository also permits deliberate
    two-parent merge commits for swarm imports so the shared graph is
    preserved. Direct pushes, unrelated merge commits, and force-pushes remain
    prohibited by operating policy and branch controls.
    `allow_merge_commit = true` and `required_linear_history = false` are
    topology requirements for that import path, not standing security
    defenses.
11. **Composite action hardening** (`action.yml`): container runtime is
    restricted to a verification-gated tag allowlist, pulls anonymously via an
    isolated docker config, and `output-dir` rejects absolute paths and `..`
    segments.
12. **Deterministic, bounded output**: `BTreeMap` ordering throughout, sorted
    receipts, and artifact BLAKE3 hashes recorded in bundle manifests.

## 6. Review Cadence

- **Regenerate when:** architecture changes, new external surface added, new
  subprocess invocation, or 90 days since last review.
- **Source:** weekly `droid-security-scan` workflow
  (`.github/workflows/droid-security-scan.yml`).
- **Owner:** EffortlessMetrics maintainers.
- **Last regenerated:** 2026-11-30 (previous: 2026-08-02, exceeded the
  90-day window by ~30 days).
- **Next review:** 2027-02-28, or earlier if the architecture changes.

### Changes since the 2026-08-02 revision

This revision corrects and extends the prior model:

- **Scope corrected**: the prior revision scoped the model to
  `EffortlessMetrics/tokmd-swarm`; this revision scopes it to the
  publication repository `EffortlessMetrics/tokmd`.
- **Git env isolation expanded**: the prior revision listed 9
  `GIT_REPO_SHAPING_ENV` variables. The current code strips **15**,
  adding `GIT_INDEX_FILE`, `GIT_OBJECT_DIRECTORY`,
  `GIT_ALTERNATE_OBJECT_DIRECTORIES`, `GIT_COMMON_DIR`, and
  `GIT_CEILING_DIRECTORIES`. The defense is stronger than previously
  documented.
- **New surfaces added to the model**: `tokmd-envelope` (sensor report
  contract and FFI envelope extraction), `tokmd-sensor` (repo substrate),
  `tokmd-gate` ratchet evaluation, `tokmd-core/src/context_git` (a git
  scoring surface that delegates to `tokmd-git` and therefore inherits the
  subprocess isolation), the `handoff`/`packet`/`baseline`/`evidence_packet`
  CLI commands, and the composite action's `runtime=container` mode.
- **Action pinning corrected**: the prior revision's blanket claim that all
  third-party actions are SHA-pinned was not accurate. The Droid workflows,
  `promote-release-aliases.yml`, and `release-consumer-smoke.yml` are
  fully SHA-pinned; the remainder use a mix of SHA pins and first-party
  release tags.
