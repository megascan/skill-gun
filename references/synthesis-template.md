# Research Synthesis Template

After all research agents return, consolidate findings into this format.

---

## Research Synthesis: [Skill Name]

**Queries dispatched:** [N]
**Agents returned:** [N]
**High-confidence results:** [N]
**Discarded (low confidence/no sources):** [N]
**Citations requiring verification:** [N]

---

### Key Themes

Themes that appeared across 3+ independent sources:

1. **[Theme]** — found in [N] results
   - [supporting evidence summary]
   - Sources: [list]

2. **[Theme]** — found in [N] results
   - [supporting evidence summary]
   - Sources: [list]

### Contradictions

Findings where agents returned conflicting information:

| Topic | Position A | Position B | Resolution |
|-------|-----------|-----------|------------|
| [X] | [claim] (source) | [claim] (source) | [which is correct and when] |

### Best Practices (Consensus)

Items cited by 3+ sources as recommended:

- [ ] Practice 1 — [why, source count]
- [ ] Practice 2 — [why, source count]

### Anti-Patterns (Consensus)

Items cited by 3+ sources as things to avoid:

- [ ] Anti-pattern 1 — [why it fails]
- [ ] Anti-pattern 2 — [why it fails]

### Tooling Landscape

| Tool/Library | Strengths | Weaknesses | Best for |
|-------------|-----------|------------|----------|
| [A] | | | |
| [B] | | | |

### Code Patterns Worth Including in Skill

Verbatim patterns from research that should go into the skill:

```
Pattern 1: [name]
Source: [URL/name]
[code]
```

### Required Structural Elements

Items that MUST be present in skill output (from regulatory/completeness research):

- [ ] Element 1 — required by [source/law/standard]
- [ ] Element 2 — required by [source/law/standard]
- [ ] Element 3 — required by [source/law/standard]

### Jurisdiction-Specific Requirements

| Requirement | EU | US | UK | Source |
|-------------|----|----|-----|--------|
| [requirement] | [rule] | [rule] | [rule] | [citation — VERIFIED?] |

### Citation Verification Queue

Every specific law, directive, article, or RFC cited by research agents:

| Citation | Claimed by agent | Verified? | Correct? | Notes |
|----------|-----------------|-----------|----------|-------|
| [Art. X of Directive Y] | Agent #N | [ ] | [ ] | |
| [RFC NNNN] | Agent #N | [ ] | [ ] | |

**RULE: No unverified citation makes it into the final skill.**

### Enforceability Qualifiers Needed

Absolute statements that need jurisdiction-specific softening:

| Statement | Qualifier needed | Jurisdiction |
|-----------|-----------------|-------------|
| "Users may not reverse engineer" | "except as permitted by applicable law" | EU (Directive 2009/24/EC) |
| "perpetual, irrevocable license" | "to the maximum extent permitted by applicable law" | EU |
| [statement] | [qualifier] | [jurisdiction] |

### Gaps — Needs Follow-Up

Topics where research was insufficient:

- [ ] [Gap 1] — suggested follow-up query: "[query]"
- [ ] [Gap 2] — suggested follow-up query: "[query]"

### Scope Assessment

**Single skill?** [yes/no]
**If no, suggested split:**
- Sub-skill A: [scope]
- Sub-skill B: [scope]
**Reasoning:** [why split is needed]
