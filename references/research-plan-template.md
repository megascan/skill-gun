# Research Plan Template

Use this template when decomposing a skill topic into research queries.

## Skill: [name]
## Brief: [one-line purpose]

---

### Axis 1: Best Practices
| # | Query | Agent type | Priority |
|---|-------|-----------|----------|
| 1 | "[topic] best practices 2025" | WebSearch | high |
| 2 | "[topic] conventions guide" | WebSearch | high |
| 3 | "[topic] style guide" | WebSearch | medium |

### Axis 2: Tooling & Libraries
| # | Query | Agent type | Priority |
|---|-------|-----------|----------|
| 4 | "best [topic] tools comparison" | WebSearch | high |
| 5 | "[library-name]" | Context7 | high |
| 6 | "[tool] vs [tool] 2025" | WebSearch | medium |

### Axis 3: Patterns & Architecture
| # | Query | Agent type | Priority |
|---|-------|-----------|----------|
| 7 | "[topic] design patterns" | WebSearch | high |
| 8 | "[topic] architecture" | WebSearch | medium |
| 9 | "[topic] implementation example" | WebSearch | medium |

### Axis 4: Pitfalls & Debugging
| # | Query | Agent type | Priority |
|---|-------|-----------|----------|
| 10 | "[topic] common mistakes" | WebSearch | high |
| 11 | "[topic] debugging" | WebSearch | medium |
| 12 | "[topic] gotchas" | WebSearch | medium |

### Axis 5: Community Experience
| # | Query | Agent type | Priority |
|---|-------|-----------|----------|
| 13 | "[topic] in production lessons learned" | WebSearch | medium |
| 14 | "[topic] at scale" | WebSearch | medium |
| 15 | "[topic] case study" | WebSearch | low |

### Axis 6: Competing Approaches
| # | Query | Agent type | Priority |
|---|-------|-----------|----------|
| 16 | "[approach A] vs [approach B]" | WebSearch | high |
| 17 | "when to use [X] over [Y]" | WebSearch | medium |

### Axis 7: Security (if applicable)
| # | Query | Agent type | Priority |
|---|-------|-----------|----------|
| 18 | "[topic] security best practices" | WebSearch | high |
| 19 | "[topic] vulnerabilities" | WebSearch | medium |

### Axis 8: Existing Codebase
| # | Query | Agent type | Priority |
|---|-------|-----------|----------|
| 20 | Search for existing patterns in repo | Grep/Glob | high |
| 21 | Check existing skills for overlap | Glob | high |

---

## Dispatch Batches

**Batch 1 (high priority):** Queries #1, 2, 4, 5, 7, 10, 16, 18, 20, 21
**Batch 2 (medium priority):** Queries #3, 6, 8, 9, 11, 12, 13, 14, 17, 19
**Batch 3 (low priority, if gaps remain):** Query #15 + follow-up queries from batch 1-2 contradictions

## Follow-up Query Template

When initial research reveals gaps or contradictions:

```
Original finding: [what agent X reported]
Contradiction: [what agent Y reported]
Follow-up query: "[specific question to resolve contradiction]"
```
