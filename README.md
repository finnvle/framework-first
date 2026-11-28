# Framework First

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/agent%20skill-SKILL.md-8A2BE2.svg)](skills/framework-first/SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-D97757.svg)](https://code.claude.com/docs/en/skills)
[![Codex](https://img.shields.io/badge/Codex-compatible-000000.svg)](https://developers.openai.com/codex/skills)

> An agent skill that finds custom runtime layers, wrappers, plugins and repeated work that your project's **pinned framework** already covers, then proves the benefit before anything is removed.

Fewer classes or plugins is not evidence of a better design. Framework First looks for the smallest runtime design that still preserves the product's required behavior. It uses framework-owned mechanics where their real contracts fit, and keeps thin adapters where the framework does not own the requirement.

## What it does

When you ask an agent to simplify an architecture, Framework First makes it:

1. **Scope** the work to the subsystem behind your concern, and follow your mode (audit and recommend, or implement).
2. **Map ownership**: for each custom component, who calls it, what behavior is required, and what the *pinned* framework version actually provides.
3. **Choose a disposition from evidence**: Remove, Consolidate, Use the framework, or Keep.
4. **Substantiate** the benefit with the cheapest observation that answers the claim (call sites, traces, counters, an isolated fixture, a controlled benchmark).
5. **Implement** the smallest coherent replacement, only when authorized.
6. **Report** a reviewable Markdown table with the evidence, risks and next steps.

### Dispositions

| Disposition | Meaning |
| --- | --- |
| **Remove** | No required consumer or behavior remains. The whole obsolete path is identified. |
| **Consolidate** | Responsibilities share a lifecycle and can have one clear owner without changing ordering or visibility. |
| **Use the framework** | Pinned native behavior satisfies the contract. Any small adapter still needed is described. |
| **Keep** | Domain requirements or measured benefits justify the custom code. The specific framework gap is named. |

### Typical findings

- Wrappers, registries, lifecycle dispatch, retry state or scheduling the framework already supplies.
- Several hooks reading the same authority or context snapshot, or projecting the same events.
- Write handlers that do enrichment no consumer uses, or that the next read recomputes.
- Identical data carried in tool responses, history, checkpoints and injected prompt sections.
- Old interfaces, flags, selectors, registrations and tests kept only for a superseded path.

These are candidates, not deletion rules. Fresh authorization checks, distinct consistency snapshots, durable provenance and intentional prefetching can justify work that looks repeated.

## Design principles

- **Evidence over intuition.** Source of the installed or locked framework version is the authority for behavior; official, version-appropriate docs are the authority for supported usage. Verified behavior and inference are kept apart.
- **Contracts, not names.** Before replacing a mechanism it compares callback order, error transformation, retry key, cancellation, state lifetime, cleanup, concurrency, persistence, crash recovery and privacy defaults.
- **Honest measurement.** Reduced I/O or payload is reported as reduced I/O or payload. It is not presented as faster turns, fewer agent loops or better model quality unless that was measured, with sample size and conditions.
- **No scope creep.** An audit stays an audit: no rewrite, dependency upgrade, deployment or billable/live workload run unless you ask.
- **Keep decisions are first-class.** Necessary adapters are listed so they are not proposed for removal again.

## Installation

### Quick install (npx)

With the open-source [`skills` CLI](https://github.com/vercel-labs/skills) (a third-party tool from Vercel Labs):

```bash
npx skills add finnvle/framework-first
```

It finds the skill in this repo's `skills/` folder and asks which agents to install it for. Useful options:

```bash
npx skills add finnvle/framework-first --list                  # preview, install nothing
npx skills add finnvle/framework-first -g -a claude-code       # user-wide, Claude Code only
npx skills add finnvle/framework-first -g -a codex             # user-wide, Codex only
npx skills add finnvle/framework-first --skill framework-first -y   # skip prompts
```

Without `-g` it installs into the current project. By default the CLI symlinks agent folders to one copy; add `--copy` if your setup does not support symlinks.

Update or remove it later:

```bash
npx skills check
npx skills update
npx skills remove framework-first
```

### Manual install

The skill is the [`skills/framework-first`](skills/framework-first) folder. It uses the standard `SKILL.md` format with `name` and `description` frontmatter.

```bash
git clone https://github.com/finnvle/framework-first.git
```

#### Claude Code

Personal (all projects):

```bash
mkdir -p ~/.claude/skills
cp -R framework-first/skills/framework-first ~/.claude/skills/
```

Project only (commit it so your team gets it too):

```bash
mkdir -p .claude/skills
cp -R /path/to/framework-first/skills/framework-first .claude/skills/
```

#### Codex

User scope (all repositories):

```bash
mkdir -p ~/.agents/skills
cp -R framework-first/skills/framework-first ~/.agents/skills/
```

Repository scope: copy the same folder to `.agents/skills/` in your repo. Restart Codex if the skill does not appear.

#### Stay up to date with a symlink

```bash
ln -s "$PWD/framework-first/skills/framework-first" ~/.claude/skills/framework-first   # or ~/.agents/skills/
git -C framework-first pull
```

Keep the folder name `framework-first`, matching the `name` in `SKILL.md`.

## Usage

Invoke it explicitly:

| Agent | Command |
| --- | --- |
| Claude Code | `/framework-first` |
| Codex | `$framework-first` |

Or just describe the job and let the agent pick the skill from its description:

```text
Use framework-first to find custom layers we can remove, consolidate, or replace
with our pinned framework, and substantiate the benefits.
```

```text
Audit the agent runtime in this repo: which hooks, wrappers and plugins duplicate
what the framework already does? Recommend only, don't change anything yet.
```

```text
Our request path reads the same context snapshot in four hooks. Consolidate them
and show the I/O we saved with a fixture.
```

The report follows your language for headings and prose and keeps code and API names as written.

## Example output

The shape of an audit report (illustrative; the content below is made up):

> Two of four custom layers can go; one adapter should stay.

| Priority | Component / source | Recommendation | Evidence / benefit | Risk / next step |
| --- | --- | --- | --- | --- |
| 1 | `RetryManager` | **Use the framework**: replace with the framework's built-in retry policy | Same retry key and allowance; one fewer state store. *Measured:* 3 fewer DB reads per request on the fixture | Cancellation path differs; add a test through the real framework chain |
| 2 | `ContextHook`, `AuditHook` | **Consolidate** into one owner | Both read the same snapshot on every call. *Estimate:* one read removed | Ordering must not change; check callback short-circuiting |
| 3 | `LegacySelector` | **Remove** | No registered consumer; only a retired test uses it | Keep persisted identifiers readable |

| Component | Keep because | Framework gap |
| --- | --- | --- |
| `TenantAuthority` | Needs a fresh authorization check per call | Framework caches the first result for the whole session |

For completed work the table becomes `Item | Change | Observed result | Verification | Remaining limits`.

## When not to use it

- Ordinary dead-code cleanup: use a linter or your usual refactoring flow.
- Installing or configuring plugins.
- Dependency upgrades or migrations to a newer framework release. Features in another SDK or a newer version are migration options, not available replacements.

## Repository layout

```text
.
├── README.md
├── LICENSE
└── skills/
    └── framework-first/
        ├── SKILL.md            # the skill: frontmatter + instructions
        └── agents/
            └── openai.yaml     # optional UI metadata (display name, short description, default prompt)
```

`agents/openai.yaml` is optional UI metadata for OpenAI's Codex and ChatGPT desktop apps; the skill works without it. See the [Codex skills docs](https://developers.openai.com/codex/skills) for the other options the file supports, such as an invocation policy.

## Contributing

Issues and pull requests are welcome, especially:

- Real-world cases where the skill proposed removing something it should have kept (or the reverse).
- Framework-specific contract checklists (ordering, retries, cancellation, persistence).
- Wording that makes the report easier to review.

Keep `SKILL.md` focused: instructions an agent follows, not background reading.

## License

[MIT](LICENSE)
