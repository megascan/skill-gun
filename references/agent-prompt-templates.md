# Agent Prompt Templates

Ready-to-adapt prompts for research blitz agents.

## WebSearch Research Agent

```
Research "[specific query]" via web search.

Context: I'm building a Claude Code skill about [topic]. This covers the [axis name] dimension.

Instructions:
1. Search for: "[query string]"
2. Read 2-3 of the most relevant results
3. Return structured findings

Format your response as:

**Key Findings:**
- Finding 1 (source: [URL or name])
- Finding 2 ...
- Finding 3 ...

**Code Patterns** (if any):
```code
[paste verbatim, cite source]
```

**Gotchas/Warnings:**
- Warning 1
- Warning 2

**Confidence:** [high/medium/low] — [why]

Stay under 300 words. Research only — do NOT write code or make file changes.
```

## Context7 Documentation Agent

```
Look up documentation for [library/framework name] using Context7.

Context: Building a skill about [topic]. Need official docs on [specific aspect].

Steps:
1. Resolve library ID for "[library name]" using resolve-library-id
2. Query docs for: "[specific topic/API/concept]"
3. Return key documentation excerpts

Format:
**Official Docs Summary:**
- [Key point 1]
- [Key point 2]

**API/Config Reference:**
[relevant snippets]

**Version Notes:**
[if docs mention version-specific behavior]

Research only — no file changes.
```

## Codebase Pattern Search Agent

```
Search the current codebase for existing patterns related to [topic].

Look for:
- Files matching: [glob patterns]
- Code containing: [grep patterns]
- Existing implementations of: [concept]

Return:
**Existing Patterns Found:**
- [file:line] — [what it does]

**Conventions Observed:**
- [naming, structure, style patterns]

**Overlap with Existing Skills:**
- [skill name] — [how it overlaps]

Research only — no changes.
```

## Deep-Dive Follow-Up Agent

```
Previous research on [topic] found a contradiction:
- Source A says: [claim A]
- Source B says: [claim B]

Search specifically for: "[targeted query to resolve this]"

Return:
**Resolution:**
- The correct approach is [X] because [evidence]
- Source A is right when [context]
- Source B is right when [different context]

**Nuance:**
- [when each approach applies]

Stay under 200 words. Research only.
```

## Batch Dispatch Example

When launching 20 agents simultaneously, use a single message with multiple Agent tool calls:

```
Agent 1: WebSearch — "[topic] best practices 2025"
Agent 2: WebSearch — "[topic] anti-patterns"
Agent 3: WebSearch — "best tools for [topic]"
Agent 4: Context7 — resolve + query [library] docs
Agent 5: WebSearch — "[topic] design patterns"
...
Agent 20: Grep — search codebase for [pattern]
```

All 20 fire in one tool-call block. Wait for all to return, then dispatch batch 2.
