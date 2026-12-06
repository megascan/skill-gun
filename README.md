# skill-gun

A skill for [Claude Code](https://claude.com/claude-code) and other coding-agent harnesses that builds research-backed skills instead of letting the model wing it from training memory.

When you ask an agent to write a new skill for an unfamiliar, fast-moving, or regulated domain, it normally does two web searches and writes from stale priors. `skill-gun` forces a research-first pipeline: decompose the domain into independent axes, fan out parallel research agents across web sources, official docs, and the local codebase, verify citations, check whether the scope should split, and only then author `SKILL.md`. Multi-artifact skills must also clear a pairwise cross-reference audit and an exhaustive codebase alignment sweep.

## Install

Global install for Claude Code:

```bash
git clone https://github.com/megascan/skill-gun ~/.claude/skills/skill-gun
```

Project-local install:

```bash
git clone https://github.com/megascan/skill-gun .claude/skills/skill-gun
```

Other skill harnesses (Antigravity, Codex, etc.): clone into your harness's skills directory (for example `~/.gemini/config/skills/skill-gun` or `~/.agents/skills/skill-gun`).

## Use

Invoke it directly or ask for a research-backed skill:

```text
/skill-gun
```

It also triggers on requests like "create a skill that needs deep research", "build a research-backed skill for X", or authoring skills in unfamiliar or regulated domains.

## Workflow

`skill-gun` runs nine phases in order:

1. **Intake.** Ask targeted questions (capability, triggers, target user, non-goals, output artifacts, jurisdiction or compliance constraints) and get sign-off on a short Skill Brief.
2. **Decompose.** Split the topic into independent research axes: best practices, tooling, patterns, pitfalls, production experience reports, official docs, tradeoffs, security, regulatory requirements, and required boilerplate.
3. **Research Blitz.** Dispatch parallel batches of research agents (20 to 100+ total depending on breadth) covering web searches, library docs, authoritative URLs, and codebase pattern searches. Filter out unsourced low-confidence returns, flag contradictions, and verify every cited law, article, or RFC before keeping it.
4. **Synthesize.** Consolidate consensus practices, anti-patterns, resolved contradictions, tooling tradeoffs, required structural elements, and per-jurisdiction rules into a Research Synthesis document.
5. **Scope Check.** Keep it as one skill if it converges on a single workflow under ~500 words; split into separate sub-skills if there are 3+ unrelated paths, conflicting audiences, or independent sub-domains.
6. **Author Skill.** Write a lean `SKILL.md` grounded strictly in verified research and move heavy material (comparisons, full templates, jurisdiction checklists) into `references/`.
7. **Cross-Reference Audit.** For skills that output multiple documents or files, launch `N*(N-1)/2` pairwise consistency agents plus promise-disclosure extractors to catch conflicting numbers, terms, processes, or undisclosed behaviors.
8. **Codebase Alignment Sweep.** For skills whose output makes claims about a codebase, run exhaustive grep agents across cookies, storage, user data, third-party SDKs, synthetic/generated data, routes, and auth flows, then emit a delta report of undisclosed items and phantom claims.
9. **Verify.** Test baseline (without skill) vs. with-skill behavior, checking specifically that the agent runs the cross-reference audit and codebase sweep instead of skipping them under pressure.

## What's inside

| File | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Full 9-phase workflow, batching rules, quality gates, and red-flag table |
| [`references/research-plan-template.md`](references/research-plan-template.md) | Research axis breakdown and prioritized dispatch batch template |
| [`references/agent-prompt-templates.md`](references/agent-prompt-templates.md) | Copy-ready prompts for web search, Context7 docs, codebase grep, and contradiction follow-ups |
| [`references/synthesis-template.md`](references/synthesis-template.md) | Research synthesis layout with citation verification queue and enforceability qualifiers |
| [`references/cross-reference-audit-template.md`](references/cross-reference-audit-template.md) | Pairwise contradiction matrix and promise-disclosure diff template |
| [`references/codebase-sweep-template.md`](references/codebase-sweep-template.md) | Exhaustive grep sweep plan and undisclosed/phantom-claim delta report |

## License

MIT. See [LICENSE](LICENSE).
