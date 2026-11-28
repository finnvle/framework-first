---
name: framework-first
description: Find custom runtime layers, wrappers, plugins, and repeated work that can be removed, consolidated, or replaced by a project's pinned framework. Use for architecture simplification and framework-reuse audits, including redundant I/O or agent context assembly. Ordinary dead-code cleanup and plugin installation are outside this skill's focus.
---

# Framework First

Find the smallest runtime design that preserves the product's required behavior. Prefer framework-owned mechanics when their actual contracts fit; keep thin application adapters for requirements the framework does not own. Fewer classes or plugins alone is not evidence of improvement.

## Scope the work

Follow the user's requested mode: investigate and recommend for an audit; implement when the user asks for changes or has already authorized them in the active task. Do not turn an audit into a rewrite, dependency upgrade, deployment, or live workload run. Preserve the user's chosen stack and repository boundaries.

Start with the subsystem behind the concern. Read its repository guidance, composition root, dependency pins, and closest contracts. Trace a representative request from entry to durable outcome. Expand only where that path reveals related duplication. Avoid loading the entire repository or every historical plan into context.

## Establish what owns each behavior

Build a compact map as needed:

| Custom component | Callers and consumers | Required behavior | Pinned framework equivalent | Remaining gap or cost |
| --- | --- | --- | --- | --- |

Check implementations and runtime registration, including dynamic registration, generated bindings, persisted identifiers, and background paths. A name such as `legacy`, `extension`, `manager`, or `plugin` is only a search lead. An interface may have a useful trust boundary despite having one implementation.

Inspect the installed or locked framework source for behavior, and official version-appropriate documentation for supported usage. Record the version and relevant source anchors. Features in another language SDK or a newer release are possible migration options, not available replacements. Separate verified behavior from inference; when sources are unavailable, label the gap instead of inventing equivalence.

Look for work that repeats along the same request path:

- Wrappers, registries, lifecycle dispatch, retry state, or scheduling already supplied by the framework.
- Several hooks reading the same authority or context snapshot, or projecting the same events.
- Write handlers doing enrichment that no consumer uses, or that the next read immediately recomputes.
- Identical data carried in tool responses, history, checkpoints, and injected prompt sections.
- Old interfaces, flags, selectors, registrations, and tests retained solely for a superseded path.

These are candidates, not deletion rules. Fresh authorization checks, distinct consistency snapshots, durable provenance, and intentional prefetching may justify apparently repeated work.

## Choose a disposition from evidence

For each candidate, choose one:

- **Remove:** no required consumer or behavior remains; identify the whole obsolete path.
- **Consolidate:** responsibilities share a lifecycle and can have one clear owner without changing ordering or visibility.
- **Use the framework:** pinned native behavior satisfies the contract; describe any small adapter still needed.
- **Keep:** domain requirements or measured benefits justify the custom code; explain the specific gap.

Before replacing a runtime mechanism, compare the contracts that matter on this path: callback order and short-circuiting, error transformation, retry key and allowance, cancellation, state lifetime, cleanup, concurrency, persistence, and crash recovery. Inspect defaults for logging, reflection, or serialization of arguments and errors; a native replacement must preserve existing privacy behavior.

For agent systems, additionally trace when prompts, tools, history, receipts, and context budgets are assembled. Moving logic to a global hook can change which inputs it sees. A framework summary or artifact service may not provide bounded reads, immutable proof references, fresh authority, or durable checkpoint fencing. Keep those responsibilities with their existing domain owner unless an equivalent is demonstrated.

Treat pinned persisted versions and immutable history separately from active code. A retired implementation can sometimes be removed while historical identifiers remain readable. Make that cutover narrow and explicit; do not accept arbitrary unknown versions or weaken validation to get startup passing. Follow the project's migration policy.

## Substantiate the benefit

Use the cheapest observation that answers the claim: existing call sites and consumers, a trace, counters, an isolated fixture, or a controlled benchmark. Measure the cost being removed, such as database/RPC calls, response bytes, context tokens, model calls, or elapsed time. Preserve required output, reference identity, and completion behavior in the comparison.

Use equivalent inputs and fixtures for baseline and candidate. For latency or model-quality claims, account for variability and report sample size and conditions. Reduced I/O or payload is a measured result; it does not by itself prove faster turns, fewer agent loops, or better model quality. Do not run billable models, live targets, or production mutations solely because the skill suggests measurement.

Exercise meaningful behavior through the actual framework chain when ordering, reflection, or cleanup is at issue. Direct callback unit tests can miss errors that are transformed before later callbacks. Use synthetic inputs for sensitive flows. If a fixture fails after a contract change, inspect whether it asserts a product requirement or relies on an obsolete internal side effect; do not weaken the product contract merely to restore the fixture.

## Implement when authorized

Make the smallest coherent replacement. Retire superseded callers, interfaces, registrations, tests, and documentation in the same change, subject to real persistent-contract requirements. Avoid compatibility aliases with no consumer, a new home-grown plugin manager, or one giant callback that hides unrelated owners.

Run focused behavioral checks and the repository's required gates. Check completion and recovery as well as happy-path output where the changed mechanism owns them. Report failures and limitations accurately; repeat tests when a fix or unresolved concern justifies it. Leave unrelated cleanup and speculative optimizations outside the batch.

## Report a reviewable result

Present the main results as a readable Markdown table, using the user's language for headings and prose while preserving code and API names. Lead with one short sentence stating the outcome. Prioritize rows by demonstrated waste or risk and confidence, not by code volume.

For an audit or recommendation, use this shape:

| Priority | Component / source | Recommendation | Evidence / benefit | Risk / next step |
| --- | --- | --- | --- | --- |

Name the disposition explicitly: **Remove**, **Consolidate**, **Use the framework**, or **Keep**. Link the concrete source in the component cell; name the pinned native API in the recommendation when relevant. Distinguish measured results, estimates and unverified hypotheses. State the smallest change and the validation or cutover requirement that matters.

For completed implementation, use this shape:

| Item | Change | Observed result | Verification | Remaining limits |
| --- | --- | --- | --- | --- |

Report actual completion and failed or pending checks honestly. Include measurement conditions beside numbers or in a short note immediately below the table; reduced I/O alone must not become a claim of faster turns or better model quality.

Keep cells to short phrases, use concise link labels, and move lengthy reasoning below the table under the matching item name. For a large audit, split tables by subsystem or priority rather than widening them. Include important **Keep** decisions in the main table or a separate compact `Component | Keep because | Framework gap` table, so necessary adapters are not repeatedly proposed for removal.

If no useful simplification is established, say so without manufacturing rows or an empty findings table. Do not require a fixed number of findings. Honor a different output format when the user explicitly requests one.
