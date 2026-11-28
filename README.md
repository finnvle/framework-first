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

Uses the third-party [`skills` CLI](https://github.com/vercel-labs/skills). Add `-g` for user-wide, `-a claude-code` or `-a codex` to pick an agent, `--list` to preview.

<details>
<summary>Manual install</summary>

```bash
git clone https://github.com/finnvle/framework-first.git
mkdir -p ~/.claude/skills && cp -R framework-first/skills/framework-first ~/.claude/skills/   # Claude Code
mkdir -p ~/.agents/skills && cp -R framework-first/skills/framework-first ~/.agents/skills/   # Codex
```

</details>

## Usage

Run `/framework-first` in Claude Code or `$framework-first` in Codex, or just ask:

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

After an implementation the columns become `Item | Change | Observed result | Verification | Remaining limits`.

## License

[MIT](LICENSE)
