---
name: skill-gun
description: Use when creating a new skill that requires deep research, when building skills for unfamiliar domains, when a skill topic needs comprehensive web research before authoring, or when the user says "skill-gun" or "research-backed skill"
---

# Skill Gun

Build research-backed skills by flooding a topic with parallel research agents, synthesizing findings, and producing battle-tested skills.

**Core principle:** A skill is only as good as the research behind it. Shallow skills produce shallow agent behavior. Skill Gun ensures every skill is grounded in current best practices, real-world patterns, and community knowledge — then stress-tested for internal consistency, codebase alignment, and jurisdiction-specific correctness.

## Core Workflow

```dot
digraph skill_gun {
    rankdir=TB;
    "1. Intake" -> "2. Decompose";
    "2. Decompose" -> "3. Research Blitz";
    "3. Research Blitz" -> "4. Synthesize";
    "4. Synthesize" -> "5. Scope Check";
    "5. Scope Check" -> "6. Author Skill" [label="single skill"];
    "5. Scope Check" -> "5b. Split" [label="too broad"];
    "5b. Split" -> "3. Research Blitz" [label="per sub-skill"];
    "6. Author Skill" -> "7. Cross-Reference Audit";
    "7. Cross-Reference Audit" -> "8. Codebase Alignment Sweep";
    "8. Codebase Alignment Sweep" -> "9. Verify";
}
```

## Phase 1: Intake

Ask the user targeted questions to understand:

1. **What** the skill should do (core capability)
2. **When** it triggers (situations, symptoms, user phrases)
3. **Who** uses it (experience level, context)
4. **Why** existing skills/knowledge are insufficient
5. **Boundaries** — what it explicitly should NOT do
6. **Output artifacts** — what documents/files does the skill produce? (If multi-document: this drives cross-reference requirements in Phase 7)
7. **Jurisdiction/domain constraints** — does the output need to be correct under specific legal frameworks, standards bodies, or compliance regimes?

Produce a **Skill Brief** (markdown, ~200 words) summarizing answers. Get user approval before proceeding.

```markdown
## Skill Brief: [name]
- **Purpose:** One sentence
- **Triggers:** When X, when Y, when Z
- **Target user:** Persona
- **Gap:** Why this doesn't exist yet
- **Non-goals:** What's out of scope
- **Output artifacts:** List every document/file the skill produces
- **Cross-reference requirements:** Which artifacts must stay consistent with each other?
- **Domain constraints:** Legal frameworks, standards, compliance regimes that apply
- **Expected output format:** What the skill produces
```

## Phase 2: Decompose into Research Axes

Break the skill topic into **research axes** — independent dimensions that need investigation. Each axis becomes a batch of agent queries.

**Axis categories:**

| Category | What to research | Example queries |
|----------|-----------------|-----------------|
| **Best practices** | Industry standards, conventions | "X best practices 2025", "X anti-patterns" |
| **Tooling** | Libraries, CLIs, frameworks | "best tools for X", "X vs Y comparison" |
| **Patterns** | Architecture, code patterns | "X design patterns", "X implementation strategies" |
| **Pitfalls** | Common mistakes, gotchas | "X common mistakes", "X debugging", "X fails because" |
| **Community** | Opinions, experience reports | "X in production", "X at scale", "X lessons learned" |
| **Docs** | Official documentation | Context7 queries for relevant libraries |
| **Competing approaches** | Alternatives, tradeoffs | "X vs Y vs Z", "when to use X over Y" |
| **Security** | Vulnerabilities, hardening | "X security", "X OWASP", "X CVE" |
| **Regulatory/compliance** | Jurisdiction-specific requirements | "X GDPR requirements", "X CCPA", "X [framework] compliance checklist" |
| **Structural completeness** | Required boilerplate for domain | "X required clauses", "X checklist", "what must X include" |

**MANDATORY for any skill that produces documents with legal, regulatory, or compliance implications:**
- Dedicate 20%+ of research budget to regulatory axis
- Research EACH jurisdiction separately (EU, US, UK, etc.)
- Research required boilerplate/structural elements as a distinct axis — "what MUST be present" not just "what's best practice"

**Output:** A research plan listing 15-50+ specific queries grouped by axis.

## Phase 3: Research Blitz

Launch **massive parallel research**. This is the core of Skill Gun.

### Agent Dispatch Strategy

```
Per axis → 3-10 WebSearch agents (different query angles)
Per axis → 1-3 Context7 agents (library docs)
Per axis → 1-2 WebFetch agents (known authoritative URLs)
Cross-cutting → 2-5 codebase search agents (existing patterns)
```

**Target: 20-100+ concurrent research agents depending on topic breadth.**

### How to dispatch

Use the Agent tool with `subagent_type: "general-purpose"` for each query. Run ALL independent queries in a single message block for maximum parallelism.

Each agent gets a focused prompt:

```markdown
Research task: [specific query]
Context: Building a skill about [topic]. This query covers [axis].

Search the web for: "[query string]"

Return a structured summary:
- **Key findings** (3-5 bullets, with source)
- **Code patterns** (if any, paste verbatim)
- **Gotchas/warnings** (if any)
- **Confidence** (high/medium/low — how authoritative were sources?)

Keep response under 300 words. Focus on actionable, specific findings.
Do NOT write code or make changes. Research only.
```

### Batching rules

- Max ~20 agents per dispatch message (tool call limit)
- Fire multiple rounds if needed: batch 1 (20 agents) → batch 2 (20 agents) → ...
- All agents within a batch run in parallel
- Wait for each batch to complete before launching the next
- Use `run_in_background: true` for later batches while processing earlier results

### Research quality gates

After all agents return:

- **Discard** low-confidence results with no sources
- **Flag** contradictions between agents (these are gold — they reveal nuance)
- **Identify gaps** — axes with thin results need follow-up queries
- **Verify citations** — if an agent cites a specific law, directive, or article number, dispatch a follow-up agent to confirm the citation is correct. Wrong citations are worse than no citations.

## Phase 4: Synthesize

Consolidate all research into a **Research Synthesis Document**.

```markdown
## Research Synthesis: [skill name]

### Key Themes
1. Theme A — supported by N agents, sources: [...]
2. Theme B — ...

### Contradictions Found
- Agent X says A, Agent Y says B → Resolution: [...]

### Best Practices (consensus)
- Practice 1 (cited by 5+ sources)
- Practice 2 ...

### Anti-Patterns (consensus)
- Anti-pattern 1
- ...

### Tooling Landscape
| Tool | Pros | Cons | When to use |
|------|------|------|-------------|

### Code Patterns Worth Including
- Pattern A (from [source])
- Pattern B ...

### Required Structural Elements
Items that MUST be present in output (from regulatory/completeness research):
- Element 1 — required by [source/law]
- Element 2 — required by [source/law]

### Jurisdiction-Specific Requirements
| Requirement | EU | US | UK | Source |
|-------------|----|----|-----|--------|
| [requirement] | [rule] | [rule] | [rule] | [citation] |

### Gaps Remaining
- Topic X needs deeper research
- No consensus on Y
```

Write this document to a temp file for the user to review if they want.

## Phase 5: Scope Check

**CRITICAL DECISION POINT.** Before writing the skill, evaluate scope.

### Scope signals — SPLIT if:

- Research synthesis has **3+ distinct workflow paths** that don't share steps
- The skill would exceed **500 words** even after compression
- Two audiences need fundamentally **different instructions** (e.g., setup vs daily use)
- The topic has **independent sub-domains** (e.g., "API security" = auth + input validation + rate limiting + CORS — each is its own skill)
- Testing would require **different pressure scenarios per section**

### Scope signals — KEEP as one skill if:

- All research converges on a **single workflow**
- Content fits in **<500 words** comfortably
- One audience, one trigger, one output

### If splitting:

1. Define sub-skills with clear boundaries
2. Each sub-skill gets its own Skill Brief
3. Return to Phase 3 (targeted research for gaps)
4. Author each sub-skill independently
5. Add cross-references between related skills

Tell the user: "This topic is too broad for one skill. I'm splitting into N skills: [list]. Proceeding with [first]."

## Phase 6: Author Skill

Write the SKILL.md following **skill-creator** conventions:

1. **Frontmatter** — name, description (triggers only, no workflow summary per CSO rules)
2. **Overview** — core principle, 1-2 sentences
3. **When to Use** — flowchart if decision non-obvious
4. **Core Workflow** — numbered steps
5. **Patterns/Templates** — from research synthesis
6. **Best Practices** — consensus items from research
7. **Common Mistakes** — anti-patterns from research
8. **Output Checklist** — verification items

### Writing rules:

- Ground EVERY recommendation in research (no "I think" — cite what agents found)
- Code examples must be production-ready (pulled from research, not invented)
- Compress aggressively — target <500 words for the skill body
- Use research to write the rationalization table (real gotchas, not hypothetical)
- If research found conflicting advice, document BOTH with when-to-use guidance
- Every specific citation (law, article, directive, RFC) must have been verified in Phase 3's citation check
- If the skill produces multi-document output, the skill MUST include a cross-reference matrix (Phase 7) as a mandatory step
- If the skill touches regulated domains, include a **jurisdiction-specific enforceability checklist** as a reference file

### Enforceability qualifiers:

If the skill produces output that touches legal/regulatory domains, the skill MUST instruct the agent to:

- Add "to the maximum extent permitted by applicable law" to any absolute prohibition that may be overridden by local statute
- Add "except as required by applicable law" to any blanket restriction on user rights
- Add jurisdiction-specific carve-outs where research identified them (e.g., EU decompilation rights, GDPR withdrawal rights)
- Never use "indefinite" for retention periods — always "duration of [purpose], reviewed [frequency]"
- Mark unbuilt/future features explicitly as "not yet active" to avoid premature contractual obligations

### Reference files:

If research produced heavy reference material (API docs, comprehensive examples, tool comparisons), put them in `references/` as separate files. Keep SKILL.md lean.

## Phase 7: Cross-Reference Audit

**This phase catches internal contradictions. It runs AFTER authoring, BEFORE verification.**

When a skill produces multiple output artifacts (documents, configs, code files), contradictions between them are the #1 source of real-world failures. This phase exists because:
- A human writing one document at a time will contradict themselves across documents
- An agent writing one document at a time will do the same thing, faster
- The only fix is a dedicated pass that reads ALL outputs together

### The audit

Launch **dedicated cross-reference agents** — one per artifact pair:

```
Artifact A + Artifact B → Agent checks for contradictions
Artifact A + Artifact C → Agent checks for contradictions
Artifact B + Artifact C → Agent checks for contradictions
```

For N artifacts, this is N*(N-1)/2 agents, all parallel.

Each cross-reference agent gets:

```markdown
You are a consistency auditor. Read these two documents and find every contradiction.

Document 1: [full text of artifact A]
Document 2: [full text of artifact B]

Check for:
1. **Number conflicts** — dates, days, percentages, limits, thresholds that differ
2. **Term conflicts** — same concept called different names, or same name meaning different things
3. **Promise/disclosure gaps** — something promised/authorized in Doc 1 that isn't disclosed/mentioned in Doc 2 (and should be)
4. **Scope conflicts** — rights/restrictions in Doc 1 that contradict rights/restrictions in Doc 2
5. **Process conflicts** — procedures described differently (e.g., "30 days notice" vs "14 days notice")
6. **Vague cross-references** — Doc 1 says "as described in [Doc 2]" but Doc 2 doesn't actually describe it

For EACH contradiction found, report:
- Doc 1 location (section/line)
- Doc 2 location (section/line)
- The contradiction (verbatim quotes from both)
- Suggested resolution

Research only. Do NOT make changes.
```

### Promise-disclosure completeness check

For skills that produce documents with commitments (legal, API contracts, SLAs):

Every **capability, data collection, or enforcement action** mentioned in ANY artifact must be **disclosed** in ALL relevant artifacts.

Launch an agent per artifact that extracts:
- Every data point collected
- Every enforcement action possible
- Every third-party sharing
- Every user-facing promise

Then diff across artifacts. Any item in one list but missing from another is a gap.

### The skill MUST include this audit as a mandatory step

When authoring the skill in Phase 6, build the cross-reference audit into the skill's own workflow as a required step — not optional, not "if you have time." The skill's output checklist must include: "Cross-reference audit completed, zero contradictions remaining."

## Phase 8: Codebase Alignment Sweep

**This phase catches mismatches between documentation/config and actual code. Runs after cross-reference audit.**

When a skill's output makes claims about a codebase (what data is collected, what features exist, what technology is used), those claims must be verified against actual code. This phase exists because:
- Reading a file once and summarizing ≠ exhaustive inventory
- Agents miss things that aren't in the file they happened to read
- The only fix is targeted, exhaustive grep patterns

### Exhaustive inventory sweeps

For each category of claim the skill's output makes about the codebase, launch a **dedicated grep agent** with explicit patterns:

```markdown
Exhaustively search the codebase for ALL instances of [category].

Search patterns (run ALL of these):
- grep for: [pattern 1]
- grep for: [pattern 2]  
- grep for: [pattern 3]
- glob for: [file pattern]

Return a COMPLETE inventory — every single match, with file:line.
Do NOT summarize. Do NOT skip "obvious" ones. List every match.

Research only. Do NOT make changes.
```

**Example sweep categories:**

| If skill output claims... | Grep for... |
|--------------------------|-------------|
| "We collect these cookies" | `cookie`, `setCookie`, `Set-Cookie`, `__cf`, `document.cookie` |
| "We store these in localStorage" | `localStorage.setItem`, `localStorage.getItem`, `localStorage` |
| "We collect this user data" | `email`, `userId`, `username`, `hardwareId`, `fingerprint`, `ip`, `@` |
| "We use these third-party services" | domain names, SDK imports, API endpoints |
| "These features exist" | route definitions, feature flags, config keys |
| "This is how auth works" | auth flow files, session handling, token generation |

### Synthetic/generated data detection

Specifically search for code that **generates** data the skill claims is "user-provided":
- Search for email generation (`@fake`, `@local`, `@synthetic`, `@steam`, `noreply`)
- Search for ID generation, token minting, placeholder values
- Search for any `// generated`, `// synthetic`, `// placeholder` comments

### Delta report

Compare grep inventory against skill output claims. Report:
- Items in code but NOT in skill output (undisclosed)
- Items in skill output but NOT in code (phantom claims)
- Items where code behavior differs from skill's description

The skill MUST include codebase alignment as a mandatory step in its workflow.

## Phase 9: Verify

**REQUIRED SUB-SKILL:** Use superpowers:writing-skills for TDD-based verification.

1. Run baseline scenario WITHOUT skill
2. Run same scenario WITH skill
3. Verify agent follows the skill correctly
4. **Specifically test:** Does the agent run Phase 7 (cross-reference audit)? Does it run Phase 8 (codebase sweep)? These are the phases most likely to be skipped under time pressure.
5. Close loopholes found during testing

## Quick Reference

| Phase | Output | Agent count |
|-------|--------|-------------|
| Intake | Skill Brief | 0 (conversation) |
| Decompose | Research Plan | 0 (planning) |
| Research Blitz | Raw findings | 20-100+ |
| Synthesize | Research Synthesis | 0 (analysis) |
| Scope Check | Split decision | 0 (decision) |
| Author | SKILL.md + refs | 0 (writing) |
| Cross-Ref Audit | Contradiction report | N*(N-1)/2 per artifact pair |
| Codebase Sweep | Alignment delta | 5-20 grep agents |
| Verify | Tested skill | 2-5 (subagent tests) |

## Red Flags — STOP

| Thought | Reality |
|---------|---------|
| "I know enough about this topic" | Your training data is stale. Research anyway. |
| "5 searches is enough" | 5 searches = surface knowledge. Go deeper. |
| "Research is overkill for this" | Shallow research = shallow skill. Always research. |
| "I'll research as I write" | Research THEN write. Mixing produces gaps. |
| "The first page of results is fine" | Query from multiple angles. One angle = one perspective. |
| "Let me just write it quickly" | Speed without research = rework later. |
| "The cross-reference audit found nothing" | Try harder. Read the actual text. Zero findings on multi-doc output = audit failure. |
| "I read the auth file, that covers it" | One file ≠ exhaustive. Grep the entire codebase. |
| "The citation looks right from memory" | Verify every citation. Wrong cite > no cite. |
| "This jurisdiction exception doesn't apply" | If research found it, include the carve-out. Let a lawyer remove it. |
| "The codebase sweep is overkill" | 3 of 25 real failures were missed greps. Sweep is mandatory. |
| "I already checked for cookies/storage" | Did you grep? Or did you read one file? Grep every pattern. |
