# Framework First

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/agent%20skill-SKILL.md-8A2BE2.svg)](skills/framework-first/SKILL.md)

> An agent skill that finds custom runtime layers, wrappers and repeated work your project's **pinned framework** already covers, and proves the benefit before anything is removed.

Fewer classes is not evidence of a better design. This skill has the agent map what each custom component does, check what the pinned framework version really provides, and choose a disposition from evidence:

| Disposition | Meaning |
| --- | --- |
| **Remove** | No required consumer or behavior remains. |
| **Consolidate** | Shared lifecycle, one clear owner, same ordering and visibility. |
| **Use the framework** | Pinned native behavior satisfies the contract. |
| **Keep** | Domain needs or measured benefits justify the custom code. |

Results come back as a Markdown table (priority, component, recommendation, evidence, risk) in your language. An audit stays an audit: nothing changes unless you ask.

## Install

```bash
npx skills add finnvle/framework-first
```

Uses the third-party [`skills` CLI](https://github.com/vercel-labs/skills). Add `-g` for user-wide, `-a <agent>` to pick an agent, `--list` to preview.

<details>
<summary>Manual install</summary>

```bash
git clone https://github.com/finnvle/framework-first.git
cp -R framework-first/skills/framework-first <your-agent-skills-dir>/
```

Common skills folders: `~/.claude/skills/` or `~/.agents/skills/` (user-wide), `.claude/skills/` or `.agents/skills/` (inside a project).

</details>

## Usage

Invoke it as `/framework-first` (or `$framework-first`, depending on your agent), or just ask:

```text
Use framework-first to find custom layers we can remove, consolidate, or replace
with our pinned framework, and substantiate the benefits.
```

## Example output

Shape of an audit report (illustrative, the content is made up):

> Three of four findings simplify the runtime; one adapter should stay.

| Priority | Component | Recommendation | Evidence / benefit | Risk / next step |
| --- | --- | --- | --- | --- |
| 1 | `RetryManager` | **Use the framework**: built-in retry policy | Same retry key and allowance. *Measured:* 3 fewer DB reads per request on the fixture | Cancellation differs; test through the real framework chain |
| 2 | `ContextHook`, `AuditHook` | **Consolidate** into one owner | Both read the same snapshot on every call. *Estimate:* one read removed | Keep callback ordering |
| 3 | `LegacySelector` | **Remove** | No registered consumer; only a retired test uses it | Keep persisted identifiers readable |
| 4 | `TenantAuthority` | **Keep** | Needs a fresh authorization check per call | Framework caches the first result for the session |

Once the changes are made, the report switches to this shape (same illustrative items):

> All three changes are in and the tests pass; one effect is still unmeasured.

| Item | Change | Observed result | Verification | Remaining limits |
| --- | --- | --- | --- | --- |
| `RetryManager` | Replaced with the framework's retry policy; a thin adapter keeps the existing retry key | 3 fewer DB reads per request (same fixture, 20 runs) | Unit tests pass; integration test through the real framework chain passes | Mid-retry cancellation is covered by the fixture only, not a live run |
| `ContextHook`, `AuditHook` | Merged into one hook; callback order unchanged | One snapshot read per call instead of two (counter) | Ordering test passes | Latency effect not measured |
| `LegacySelector` | Removed with its registration and its retired test | No consumer left | Full suite passes; old persisted identifiers still load | None known |

## Use cases (From real codebase)

Excerpts of audits run on real projects. Open one to read it.

<details>
<summary><b>1. Duplication and drift</b> · a Go, C# and GDScript project · 4 of 7 findings</summary>

Excerpt of an audit: 4 of 7 findings, translated to English.

> 7 items worth addressing, mostly duplication and small drift rather than large architectural problems. Read-only: nothing was changed and no tests were run.

| Priority | Component / source | Recommendation | Evidence / benefit | Risk / next step |
| --- | --- | --- | --- | --- |
| P1 | `terraincache/atomic.go`, `imagerycache/fetch.go`, `servertls/servertls.go`, `desktop/config.go`, `lock_unix.go` / `lock_windows.go` | **Consolidate** into one leaf package (`WriteFileAtomic`, `WriteJSONAtomic`, `LockFile`) | Write-temp-then-rename is repeated in 6 places. The two packages' lock files are identical line for line except error messages (a comment says "Copied from"). fsync behavior has already started to diverge | Low-medium. Grep tests that assert the "another terrain/imagery … is running" messages, then run the backend test suite |
| P2 | `relief.go` (Go), `RegionTerrainCache.cs` (C#), `imagery_tiles_runner.gd` (GDScript) | **Consolidate**: one set of golden vectors read by Go, C# and GDScript | Tile-check rules stay in sync only through a "change both" comment, and the GDScript test checks the Go rules by reading the Go test source as text | Low, no behavior change. Compare both sides' case lists first (not done yet) |
| P3 | `ConnectionReadiness`, `CommandCursorController`, `ui_shell.gd`, `tactical_app.gd` | **Consolidate (decouple)**: one model at a time, starting by giving `ConnectionReadiness` a read-only snapshot instead of the whole `app` | `ConnectionReadiness` references `app.*` 28 times, including `app.tactical_map.core_terrain`. `ui_shell.gd` uses 53 members of the app and `tactical_app.gd` 32 members of the shell. Tests need a fake controller | Medium. Readiness semantics must not change (project rules). Don't rewrite everything: re-count references after the first model |
| P4 | `4.7.2` in `ceasar.sh`, `README` and `PACKAGING.md`; Buf `v1.60.0` in `ceasar.sh` and `Makefile` | **Consolidate**: have usage read `$ARDUPILOT_VERSION`, keep the Buf pin in one place | The real ArduPilot pin lives in `tools/lib/ardupilot.sh` but is repeated as a literal in 3 more files with no test tying them together. The Buf pin is repeated in 4 places | Low. Same approach as an earlier change that made the tooling test read from `ceasar.sh` |

Kept on purpose:

| Component | Keep because | Framework gap |
| --- | --- | --- |
| `*_dialog.gd` / `*_modal.gd` pairs (3) | The dialog holds identity capture, `_submitting` and the freshness checks the project rules require; the modal is only a view | Godot has no equivalent |
| `terraincache` and `imagerycache` as two packages | Different provider, token, monthly cap and LRU; share only the file primitives (P1) | None |

</details>

<details>
<summary><b>2. Test and CI gates</b> · a local gate and CI flow · 3 of 7 findings</summary>

Excerpt of an audit: 3 of 7 findings and 1 of 4 keep decisions.

> The biggest waste is on the local workstation, not in CI. Every PR candidate gets gated twice (`make verify`, then `make local-gate`), and each gate spends about 170 s in a contract suite that mostly sits idle. That suite also runs even when no CI-infrastructure file changed, and CI itself skips it in that case. Audit only: nothing in the repo was changed.

| Priority | Component / source | Recommendation | Evidence / benefit | Risk / next step |
| --- | --- | --- | --- | --- |
| 1 | `Makefile` `local-gate` vs `scripts/ci-change-selection.sh` | **Consolidate:** have the local gate pick its tiers with the same selector CI uses, against `merge-base origin/main`, and pass `CI_QUALITY_INFRA` | Replaying the selector over the last 78 merges to main: the infra checks were needed in 28, the DB tier in 65, acceptance in 63, web in 37. Locally, the infra checks (~170 s) sit on the gate's serial path | The clean-room run keeps its own selection. Update the plan assertions in `dev-cli-test.sh` |
| 2 | `tests/contracts/tooling.sh` → `test_ci_ephemeral_runner.py`, `test_integration_host_runner.py` | **Consolidate:** create the stub scripts once per test class (reuse or symlink) instead of writing new ones for every test | Each suite takes ~95 s of wall time but uses only ~10% CPU. Per run they create 434 and 785 new executable files. On the test Mac, running a newly written script the first time costs 0.12–0.16 s; after that, 0.004 s. A symlink or `bash file` costs 0.004–0.007 s | The stubs' `$0` and PATH behaviour must not change (a quick prototype broke them). The saving is an estimate until re-timed |
| 3 | `docs/DEVELOPMENT.md` + `scripts/post-local-gate-status.sh` | **Remove** the duplicate run: run `local-gate` on the clean committed HEAD before pushing, then push and post. Keep `verify` for the inner loop | The documented flow is "verify → push → gate", and `ci` already covers everything `verify` does. Same-work log pairs: verify 263–355 s, then gate 364–423 s | Saves about one `verify` (4–6 min) per candidate. The Go test cache already absorbs the repeated Go tests |

| Component | Keep because | Gap |
| --- | --- | --- |
| Clean-room run repeating every tier | It is the only independent attestation for delivery; the `local-gate` status is honour-system | None |

Measurement notes:
- **Local timings:** from `.runtime` log timestamps and the integration timing JSON on a 10-core Mac. A 423 s gate run splits into ci-quality ~170 s, the DB tier ~139 s, and acceptance, packaging and the squash proof ~50 s. Go was warm from the earlier `verify`.
- **What these numbers cover:** gate wall time only.

</details>

## License

[MIT](LICENSE)
