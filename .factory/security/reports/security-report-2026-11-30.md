# Security Scan Report

**Generated:** 2026-11-30
**Scan Type:** Weekly Scheduled
**Repository:** EffortlessMetrics/tokmd
**Severity Threshold:** medium
**Scope:** Last 7 days of commits (2026-11-23 → 2026-11-30)

## Executive Summary

| Severity | Count | Auto-fixed | Manual Required |
|----------|-------|------------|-----------------|
| CRITICAL | 0     | 0          | 0               |
| HIGH     | 0     | 0          | 0               |
| MEDIUM   | 0     | 0          | 0               |
| LOW      | 0     | 0          | 0               |

**Total Findings:** 0
**Auto-fixed:** 0
**Manual Review Required:** 0

**Summary:** No vulnerabilities at or above the `medium` severity threshold were
identified during this scan. The 7-day window (2026-11-23 → 2026-11-30) contains
**zero commits** on `main`. The most recent commit is `ff05889 import: finalize
stable release after consumer proof` dated 2026-08-05 — approximately 117 days
before this scan and outside the scan window.

Because no new code or configuration entered the branch during the scan window,
this scan performed a **full repository-wide re-verification** of every
standing defense against the current source rather than a diff-scoped review.
The threat model was **regenerated** this cycle (the prior revision was
generated 2026-08-02, exceeding the 90-day freshness window by roughly 30
days) and now reflects six surfaces that did not exist in the prior revision:
`tokmd-envelope`, `tokmd-sensor`, the `tokmd-gate` ratchet evaluator,
`tokmd-core/src/context_git`, the `handoff`/`packet`/`baseline`/
`evidence_packet` CLI commands, and the composite action's `runtime=container`
mode.

All defenses were verified by reading current source **and** by executing the
corresponding test suites. Zero regressions were found. One substantive
correction was made to the threat model: the git subprocess environment
isolation is now **stronger** than previously documented (15 stripped
variables, up from 9), and the prior revision's claim that all third-party
GitHub Actions are SHA-pinned was inaccurate and has been corrected.

## Critical Findings

*None.*

## High Findings

*None.*

## Medium Findings

*None.*

## Low Findings

*None.*

## Observations (Below Threshold — Not Reported As Findings)

These items were considered during the scan but do not meet the `medium`
severity threshold. They are recorded here for traceability and for the next
scheduled scan. All are unchanged from the 2026-07-27 baseline; no new
informational observations were introduced this cycle.

### OBS-001 (carried): FFI JSON payload size not bounded

| Attribute | Value |
|-----------|-------|
| **Severity** | LOW (informational) |
| **STRIDE Category** | Denial of Service |
| **File** | `crates/tokmd-core/src/ffi/mod.rs` (`run_json_inner`) |
| **Status** | Not patched — design choice |

**Description:** The `run_json(mode, args_json)` FFI entrypoint accepts a JSON
string of arbitrary size. Individual in-memory `inputs[].path` is bounded to
4096 bytes (`MAX_IN_MEMORY_INPUT_PATH_BYTES` in
`crates/tokmd-core/src/ffi/inputs.rs`), but the outer JSON envelope is not.
`serde_json::from_str` is recursive with no depth limit.

**Why not a finding:** The caller controls the input. Allocation is
predictable and linear in input size; there is no algorithmic blowup and no
amplification. Reaching the surface requires the caller to opt in by
supplying an oversized payload. Out of scope per `SECURITY.md`.

**Recommended fix (optional, future):** Add a soft cap on `args_json.len()`
(e.g. 8 MiB) returning a typed
`TokmdError::invalid_field("args", "JSON args exceed 8 MiB cap")` from
`run_json_inner`.

### OBS-002 (carried): Transitive `RUSTSEC-2020-0163` advisory

| Attribute | Value |
|-----------|-------|
| **Severity** | LOW (transitive) |
| **STRIDE Category** | Elevation of Privilege |
| **File** | `Cargo.lock` (transitive `term_size` via `tokei`) |
| **Status** | Documented in `deny.toml` |

**Description:** `term_size` is a transitive dependency of `tokei` and has an
unmaintained advisory (`RUSTSEC-2020-0163`).

**Why not a finding:** Already documented in `deny.toml` with an explicit
rationale ("transitive via tokei; revisit when upstream removes it"). The
crate is not reachable from untrusted input in a way that grants privilege.
Out of scope per `SECURITY.md`.

**Recommended action:** Track upstream `tokei` for a `term_size` removal.

### OBS-003 (carried): GitHub Actions pinning is mixed (tag + SHA)

| Attribute | Value |
|-----------|-------|
| **Severity** | LOW (informational) |
| **STRIDE Category** | Spoofing / Tampering |
| **File** | `.github/workflows/*.yml` (28 workflows) |
| **Status** | Not patched — mixed strategy |

**Description:** The Droid workflows (`droid.yml`, `droid-review.yml`,
`droid-security-scan.yml`), plus `promote-release-aliases.yml` and
`release-consumer-smoke.yml`, are 100% SHA-pinned — including the
highest-privilege third-party surface, the custom
`EffortlessMetrics/droid-action-safe@7c1377ccbacddc95560d1570547a5baa51de01ec`.
The remaining workflows use a mix of SHA pins and release tags. Tag-pinned
actions are all well-known upstream: `dtolnay/rust-toolchain@stable` (34),
`actions/upload-artifact@v7` (26), `Swatinem/rust-cache@v2` (24),
`taiki-e/install-action@v2` (5), `DeterminateSystems/*` (8),
`codecov/codecov-action@v7` (2), `actions/setup-node@v7` (2),
`docker/*` (4), `softprops/action-gh-release@v3` (1),
`peter-evans/create-pull-request@v8` (1),
`thollander/actions-comment-pull-request@v3` (1), `crate-ci/typos@v1` (1),
`actions/download-artifact@v8` (1), `actions/cache@v6` (1),
`actions/attest-build-provenance@v4` (1), `EndBug/label-sync@v2` (1).

**Why not a finding:**
- Tag-pinned first-party actions (`actions/*`) are a widely accepted practice
  with low residual risk, matching GitHub's own recommended baseline.
- The custom Droid action — the highest-privilege third-party surface — IS
  SHA-pinned.
- The workflows that perform privileged actions (release, promote-aliases,
  consumer-smoke) are SHA-pinned.
- Below the `medium` severity threshold. The prior threat model's blanket
  claim of workspace-wide SHA pinning was inaccurate and has been corrected
  in this cycle's threat model revision.

**Recommended action (optional, future):** Either convert the remaining
third-party actions to SHA-pinned references, or codify the mixed-pinning
policy explicitly in `.factory/rules/`.

### OBS-004 (carried): `web/runner` browser code does not pin GitHub API base URL

| Attribute | Value |
|-----------|-------|
| **Severity** | LOW (informational) |
| **STRIDE Category** | Spoofing |
| **File** | `web/runner/ingest.js` |
| **Status** | Not patched — review for future |

**Description:** The browser-side runner fetches repository content via
`fetch()` calls to `api.github.com`. The token (when supplied) is stored in
`sessionStorage` (not `localStorage`) and used as a `Bearer` header. There is
no Subresource Integrity pinning or origin allow-listing on the client-side
fetch surface.

**Why not a finding:**
- All sensitive fetches target `api.github.com`, which is HTTPS and
  well-known. `owner`/`repo` path segments are passed through
  `encodeURIComponent`.
- The token lifetime is bounded to a single browser tab (`sessionStorage`).
- No DOM injection surfaces observed: all dynamic data is rendered via
  `textContent`. A repository-wide grep for `innerHTML`, `outerHTML`,
  `insertAdjacentHTML`, `eval(`, `new Function`, and `document.write` across
  `web/runner/` returns **no matches**.
- The worker protocol allowlists modes via
  `SUPPORTED_MODES = Object.freeze(["lang", "module", "export", "analyze"])`
  and `SUPPORTED_ANALYZE_PRESETS = Object.freeze(["receipt", "estimate"])`.
- Browser-side runner runs entirely in the user-agent sandbox; no filesystem,
  no subprocess.
- Below the `medium` severity threshold; informational only.

**Recommended action (optional):** Consider an explicit allowlist of fetch
origins and a CSP `connect-src` directive in the runner's served HTML to
defend against supply-chain injection via a compromised `<script>`/module.

### OBS-005 (carried): `action.yml` install step performs `curl | sh` style download

| Attribute | Value |
|-----------|-------|
| **Severity** | LOW (informational) |
| **STRIDE Category** | Tampering / Information Disclosure |
| **File** | `action.yml` (composite step `Install tokmd`) |
| **Status** | Not patched — verified checksums |

**Description:** The composite GitHub Action downloads a pre-built `tokmd`
binary from `github.com/EffortlessMetrics/tokmd/releases/...` and verifies it
against `checksums.txt` (sha256) using `sha256sum`/`shasum`/`Get-FileHash`.
It does not verify a cryptographic signature on the checksum file or on the
release itself. The download URL is interpolated from a user-supplied `version`
input without shell-unsafe character filtering.

**Why not a finding:**
- The action is a published action; consumers control which version they pin
  to. The version is bounded to a `MAJOR.MINOR.PATCH`-style string via the
  `${ver#v}` prefix logic.
- `curl -fsSL` rejects HTTP errors and follows redirects (only to HTTPS GitHub
  release endpoints in practice).
- Build provenance is separately attested via
  `actions/attest-build-provenance` in `release.yml`.
- The `runtime=container` path — added since the prior scan — is materially
  hardened: it accepts only an explicit verification-gated tag allowlist
  (`1.14.0 1.15.0`), rejects mutable aliases such as `latest`, and pulls
  anonymously through an isolated `docker --config` directory so ambient
  registry credentials cannot influence resolution.
- Below the `medium` severity threshold.

**Recommended action (optional):** Add explicit format validation for the
`version` input (e.g. regex `^v?\d+\.\d+\.\d+(-[A-Za-z0-9.-]+)?$`) and reject
anything else before constructing the URL.

## Standing Defenses Verified (No Regression)

Every defense below was re-verified against current source during this scan.
Where a defense has a runtime test, the test was executed and its result is
recorded in the "Verified" column.

| ID | Defense | Location | Verified |
|----|---------|----------|----------|
| D-01 | `unsafe_code = "forbid"` workspace lint (plus `unsafe_op_in_unsafe_fn = "deny"`) | `Cargo.toml` `[workspace.lints.rust]` | ✓ read |
| D-02 | `unwrap_used`, `expect_used`, `panic`, `unreachable`, `dbg_macro`, `todo`, `unimplemented` lints denied | `Cargo.toml` `[workspace.lints.clippy]` | ✓ read |
| D-03 | Git subprocess env isolation (`GIT_REPO_SHAPING_ENV`, **15 vars**) | `crates/tokmd-git/src/command.rs`, `crates/tokmd/src/git_support.rs`, `crates/tokmd-scan/src/walk/git.rs` | ✓ read + **tests pass** |
| D-04 | Git ref validation (`env_base_ref_is_safe` + `--end-of-options`) | `crates/tokmd-git/src/refs.rs` | ✓ read + tests pass |
| D-05 | Bounded path canonicalization under root (incl. symlink escape) | `crates/tokmd-scan/src/path/bounded_path.rs` | ✓ read + **28 tests pass** |
| D-06 | FFI in-memory input path validation (`MAX_IN_MEMORY_INPUT_PATH_BYTES = 4096`) | `crates/tokmd-core/src/ffi/inputs.rs` | ✓ read |
| D-07 | Strict JSON parsing with type validation | `crates/tokmd-core/src/ffi/parse.rs` | ✓ read + tests pass |
| D-08 | Per-family schema versioning (`SCHEMA_VERSION=2`, `COCKPIT_SCHEMA_VERSION=3`, `HANDOFF_SCHEMA_VERSION=5`, `CONTEXT_SCHEMA_VERSION=4`, `CONTEXT_BUNDLE_SCHEMA_VERSION=2`, `ANALYSIS_SCHEMA_VERSION=9`) | `crates/tokmd-types/src/`, `crates/tokmd-analysis-types/src/lib.rs` | ✓ read + **schema sync tests pass** |
| D-09 | SHA-pinned Droid-related and privileged workflows; mixed tag/SHA elsewhere | `.github/workflows/droid*.yml`, `promote-release-aliases.yml`, `release-consumer-smoke.yml` | ✓ read (see OBS-003) |
| D-10 | Branch protection on `main` (CODEOWNERS, 1 approval, CI required) | `.github/settings.yml` | ✓ read |
| D-11 | `cargo-deny` advisory + license allowlist | `deny.toml` | ✓ read |
| D-12 | BLAKE3 redaction with extension allowlist | `crates/tokmd-format/src/redact/mod.rs`, `extensions.rs` | ✓ read + **31 tests pass** |
| D-13 | Content reads bounded by `ContentLimits` (`DEFAULT_MAX_FILE_BYTES = 128 KiB`) | `crates/tokmd-analysis/src/content/mod.rs` | ✓ read |
| D-14 | PyO3 FFI invariants (no panic, GIL release via `py.detach()`, error translation) | `crates/tokmd-python/src/lib.rs` | ✓ read (no `unwrap`/`expect`/`panic!` in binding source) |
| D-15 | WASM performs no host filesystem access | `crates/tokmd-wasm/src/lib.rs` | ✓ read (no `std::fs` usage) |
| D-16 | `web/runner` uses `textContent` (no `innerHTML`/`eval`/`new Function`/`document.write`) | `web/runner/` | ✓ grep (no matches) |
| D-17 | `web/runner` token stored in `sessionStorage` (not `localStorage`) | `web/runner/auth.js` | ✓ read |
| D-18 | `web/runner` worker protocol allowlists modes & presets | `web/runner/messages.js` | ✓ read |
| D-19 | Composite action installs tokmd with sha256 checksum verification | `action.yml` | ✓ read |
| D-20 | Custom Droid action SHA-pinned across all Droid workflows | `.github/workflows/droid*.yml` | ✓ read |
| D-21 | `cargo audit` invoked with structured `--json` output, malformed JSON treated as Pending | `crates/tokmd-cockpit/src/supply_chain.rs` | ✓ read |
| D-22 | `run_json` top-level JSON must be an object (strict shape check) | `crates/tokmd-core/src/ffi/mod.rs::run_json_inner` | ✓ read |
| D-23 | Author DAG import via true-merge commits (no force-push of publication history) | repository topology | ✓ read |
| D-24 | RFC 6901 JSON Pointer implemented iteratively (no ReDoS surface) | `crates/tokmd-gate/src/pointer.rs` | ✓ read + tests pass |
| D-25 | Composite action container runtime restricted to verification-gated tag allowlist; anonymous pull via isolated docker config | `action.yml` | ✓ read |
| D-26 | Composite action `output-dir` rejects absolute paths and `..` segments | `action.yml` | ✓ read |
| D-27 | Handoff/packet artifact paths are hard-coded literals — no user-supplied segment reaches `Path::join` | `crates/tokmd/src/commands/handoff/output.rs` | ✓ read (all call sites) |
| D-28 | No network egress in shipped crate code (no `reqwest`/`ureq`/`TcpStream`) | `crates/` | ✓ grep |
| D-29 | No `unsafe` blocks outside test code (only `std::env::set_var` in tests) | workspace-wide | ✓ grep |
| D-30 | `cargo semver-checks` invoked with fixed arguments and explicit `current_dir` | `crates/tokmd-cockpit/src/gates/contracts.rs` | ✓ read |

## Appendix

### Threat Model

- **Status:** Regenerated this scan
- **Location:** `.factory/threat-model/threat-model.md`
- **Last Modified:** 2026-11-30
- **Prior Revision:** 2026-08-02 (120 days old — exceeded the 90-day
  freshness window by ~30 days, triggering regeneration)
- **Methodology:** STRIDE
- **Next review:** 2027-02-28 (90-day cadence) or upon architecture change
- **Scope corrected:** The prior revision scoped the model to
  `EffortlessMetrics/tokmd-swarm`; it now correctly scopes to the
  publication repository `EffortlessMetrics/tokmd`.

### Scan Metadata

- **Commits Scanned:** 0 — the 7-day window `git log --since="7 days ago"`
  returns no commits. The most recent commit on `main` is
  `ff0588903142cedda2dbc4903bbb7128fa1cbb3e`
  (`import: finalize stable release after consumer proof`) dated
  2026-08-05 01:44:26 -0400, approximately 117 days before this scan and
  outside the scan window.
- **Remote state:** `git fetch origin --prune` confirmed `origin/main` is
  identical to local `main` (`git diff main..origin/main` is empty). No
  unpublished or unpushed commits exist locally.
- **Files in scope:** Not applicable — no commit diff. A full
  repository-wide defense re-verification was performed instead, covering all
  18 crates, 28 GitHub Actions workflows, `action.yml`, `deny.toml`,
  `Cargo.toml`, the `web/runner/` browser bundle, and the CLI command surface.
- **Scan Duration:** ~18m (threat model regeneration + full defense
  re-verification + test execution)
- **Skills Used:** threat-model-generation, commit-security-scan,
  vulnerability-validation, security-review
- **Manual Reviewers:** 1 (Droid scheduled security scan)
- **False Positive Filter:** applied — see Observations above

### Scan Coverage Matrix

| Area | Files reviewed | Findings |
|------|----------------|----------|
| Workspace lints / unsafe surface | `Cargo.toml`, workspace-wide `unsafe` grep | 0 |
| Subprocess invocation (git) | `crates/tokmd-git/src/command.rs`, `refs.rs`, `lib.rs`, `crates/tokmd/src/git_support.rs`, `crates/tokmd-scan/src/walk/git.rs`, `crates/tokmd-core/src/context_git/mod.rs` | 0 |
| Subprocess invocation (cargo) | `crates/tokmd-cockpit/src/supply_chain.rs`, `crates/tokmd-cockpit/src/gates/contracts.rs` | 0 |
| Path handling | `crates/tokmd-scan/src/path/` (`bounded_path.rs`, `validated_root.rs`), `crates/tokmd-scan/src/walk/` | 0 |
| FFI inputs | `crates/tokmd-core/src/ffi/` (`mod.rs`, `inputs.rs`, `parse.rs`, `byte_mode.rs`, `settings_parse.rs`), `crates/tokmd-envelope/src/ffi.rs` | 0 |
| Gate policy / JSON Pointer | `crates/tokmd-gate/src/` (`pointer.rs`, `evaluate.rs`, `numeric.rs`, `types.rs`, `ratchet.rs`) | 0 |
| File content reads | `crates/tokmd-analysis/src/content/` (`mod.rs`, `io.rs`, `io/bytes.rs`) | 0 |
| Redaction / hashing | `crates/tokmd-format/src/redact/` | 0 |
| CLI commands | `crates/tokmd/src/commands/` (incl. `handoff/`, `packet.rs`, `evidence_packet.rs`, `baseline.rs`, `sensor/`, `gate/`) | 0 |
| Sensor / envelope contracts | `crates/tokmd-sensor/src/`, `crates/tokmd-envelope/src/` | 0 |
| Language bindings | `crates/tokmd-python/src/lib.rs`, `crates/tokmd-node/src/lib.rs`, `crates/tokmd-wasm/src/lib.rs` | 0 |
| GitHub workflows | `.github/workflows/*.yml` (28 files), `.github/settings.yml`, `action.yml` | 0 |
| Build / supply chain | `Cargo.toml`, `Cargo.lock`, `deny.toml`, `clippy.toml`, `vendor/home-0.5.12` | 0 |
| Web runner (browser) | `web/runner/` (`main.js`, `worker.js`, `auth.js`, `messages.js`, `runtime.js`, `ingest.js`) | 0 |
| Threat model | `.factory/threat-model/threat-model.md` | regenerated |

### Commit-level Analysis

The 7-day window (2026-11-23 → 2026-11-30) contains no commits on `main` in
this repository:

```
$ git log --since="7 days ago" --pretty=format:"%H %ad %s" --date=iso
(no output)

$ git log --since="7 days ago" --oneline | wc -l
0
```

The branch head is:

```
ff0588903142cedda2dbc4903bbb7128fa1cbb3e
Author: Steven Zimmerman, CPA <15812269+EffortlessSteven@users.noreply.github.com>
Date:   Wed Aug 5 01:44:26 2026 -0400
Subject: import: finalize stable release after consumer proof
```

This commit predates the scan window by roughly 117 days and was already
covered by the 2026-07-27 weekly scan's baseline verification. No new code
or configuration entered the branch during the scan window, so a
diff-scoped review would have produced an empty result by construction.

Rather than report an empty scan on that basis alone, this cycle performed a
**full repository-wide re-verification** of every standing defense against the
current source, executed the corresponding test suites, and regenerated the
stale threat model. That work is what the coverage matrix above records.

**No security findings in this scan window.**

### Validation Evidence

Commands executed during the scan, with results:

| Command | Result |
|---------|--------|
| `cargo build --workspace` | Finished successfully (1m 25s) |
| `cargo clippy --workspace --all-features --all-targets` | 0 errors, 0 code warnings (only cosmetic `package.homepage` manifest warnings) |
| `cargo test -p tokmd-git -p tokmd-core -p tokmd-gate --all-features` | All suites `ok` (187, 3, 2, 11, 19, 1, 66, 24, 15, 26 tests; 14 + 4 doctests) — 0 failures |
| `cargo test -p tokmd-scan --all-features --test walk_git_env_boundaries` | 5 passed, 0 failed |
| `cargo test -p tokmd-cockpit --all-features --test git_env_boundaries` | 1 passed, 0 failed |
| `cargo test -p tokmd-scan --all-features bounded` | 28 passed, 0 failed |
| `cargo test -p tokmd-scan --all-features --test walk` | 29 passed, 0 failed |
| `cargo test -p tokmd-core --all-features ffi` | All FFI/parse suites `ok` — 0 failures |
| `cargo test -p tokmd-format --all-features redact` | 31 passed, 0 failed |
| `cargo test -p tokmd-types --all-features schema` | 6 passed + schema sync tests, 0 failed |
| `cargo test -p tokmd-types -p tokmd-scan -p tokmd-analysis -p tokmd-cockpit --all-features` | All suites `ok` — 0 failures |
| `cargo test -p tokmd --all-features` | All suites `ok` — 0 failures |

The two runtime git-environment-isolation suites (`walk_git_env_boundaries`,
`git_env_boundaries`) directly exercise the D-03 defense by setting hostile
`GIT_DIR`/`GIT_WORK_TREE` values in the ambient environment and asserting
that the git-backed file listing and file-stats paths ignore them. Both pass.

### Patches Generated

No patches were generated this scan (no findings at or above `medium`).

### Next Scan

The next scheduled security scan runs Monday, 2026-12-07 via
`.github/workflows/droid-security-scan.yml` (cron `0 8 * * 1`).

## References

- [CWE Database](https://cwe.mitre.org/)
- [STRIDE Threat Model](https://docs.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Rust Security Advisory Database](https://rustsec.org/)
- [CII Best Practices](https://www.bestpractices.dev/)
- Repository security policy: `SECURITY.md`
- Repository threat model: `.factory/threat-model/threat-model.md`
- Previous scans: `.factory/security/reports/security-report-2026-06-01.md`,
  `security-report-2026-06-08.md`, `security-report-2026-06-29.md`,
  `security-report-2026-07-06.md`, `security-report-2026-07-13.md`,
  `security-report-2026-07-20.md`, `security-report-2026-07-27.md`
