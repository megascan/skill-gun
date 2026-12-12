# ![skill-gun — Turn a prompt into a research-backed skill.](assets/skill-gun.webp)

<p align="center">
  <a href="#install"><strong>Install</strong></a> &nbsp;·&nbsp;
  <a href="#use">Try it</a> &nbsp;·&nbsp;
  <a href="#workflow">Nine-step workflow</a> &nbsp;·&nbsp;
  <a href="SKILL.md">Read the skill</a> &nbsp;·&nbsp;
  <a href="LICENSE">MIT license</a>
</p>

**skill-gun helps coding agents write and test new skills.** Describe a task you want to repeat. Once you approve the brief, your agent checks sources in parallel, writes a compact `SKILL.md`, and runs the same task with and without the new skill.

Use it when the answer depends on current documentation, conventions in your repository, or rules that vary by jurisdiction.

## Install

Install for all [Claude Code](https://claude.com/claude-code) projects on your machine.

```bash
git clone https://github.com/megascan/skill-gun.git ~/.claude/skills/skill-gun
```

<details>
<summary>One project, Codex, or Antigravity</summary>

**Claude Code, one project** — run this from the project root.

```bash
git clone https://github.com/megascan/skill-gun.git .claude/skills/skill-gun
```

**Codex**

```bash
git clone https://github.com/megascan/skill-gun.git ~/.agents/skills/skill-gun
```

**Antigravity**

```bash
git clone https://github.com/megascan/skill-gun.git ~/.gemini/config/skills/skill-gun
```

For other agents, clone the repository into the directory where the agent looks for skills.

</details>

The full workflow uses parallel agents, web search, documentation lookup, and local code search. Depending on scope, the [research phase](SKILL.md#phase-3-research-blitz) can call for 20 to 100 or more agents in batches. Check your tool access and usage budget before starting.

## Use

Type `/skill-gun` in Claude Code, or ask your agent to build a research-backed skill. Try the example from the animation in a repository with release tags.

```text
Build a skill that turns commits since the last release tag into release notes.
Group features and fixes, link each entry to its commit, and follow the format
of this project's changelog.
```

**You approve the brief before research starts.** For this example, decide whether to include prerelease tags and how to handle a change that was reverted before release.

<p align="center">
  <img src="assets/workflow.webp" width="736" alt="Animated example showing a release-notes prompt moving through nine stages, from intake and research to an audited and tested SKILL.md.">
</p>

## Workflow

| Step | What happens |
| :--- | :--- |
| **01 · Intake** | Agree on the audience, trigger, expected files, and boundaries. |
| **02 · Decompose** | Break the brief into independent questions using the [research plan](references/research-plan-template.md). |
| **03 · Research blitz** | Send [focused prompts](references/agent-prompt-templates.md) to parallel agents. Check citations and discard unsupported findings. |
| **04 · Synthesize** | Resolve conflicting advice and record the evidence in a [research summary](references/synthesis-template.md). |
| **05 · Scope check** | Split the skill if distinct audiences or workflows need different instructions. |
| **06 · Author skill** | Aim for a `SKILL.md` under 500 words. Put longer examples, checklists, and templates in `references/`. |
| **07 · Cross-reference audit** | If the skill produces multiple files, [compare every pair](references/cross-reference-audit-template.md) for conflicting rules, terms, and promises. |
| **08 · Codebase alignment** | If the output makes claims about a repository, [check them against the code](references/codebase-sweep-template.md) and report discrepancies. |
| **09 · Verify** | Run the same scenario with and without the skill. Check that the agent performs the applicable audits under pressure. |

For the release-notes example, a useful test is a feature commit followed by a revert. Does the new skill keep that feature out of the shipped changes? Can a reader trace every remaining entry back to a commit?

## What's inside

[`SKILL.md`](SKILL.md) contains the instructions, batching rules, and checks for each phase. The five [reference templates](references/) are linked beside the steps that use them. Verification uses `superpowers:writing-skills` as described in [phase 9](SKILL.md#phase-9-verify).

## License

[MIT](LICENSE)
