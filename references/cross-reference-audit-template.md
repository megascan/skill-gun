# Cross-Reference Audit Template

Use after authoring multi-document skill output. Catches contradictions between artifacts.

---

## Cross-Reference Audit: [Skill Name]

**Artifacts audited:** [list every document/file]
**Audit agents dispatched:** [N*(N-1)/2 pairwise + N extraction agents]

---

### Pairwise Contradiction Check

| Pair | Contradictions found | Status |
|------|---------------------|--------|
| Doc A ↔ Doc B | [N] | [ ] resolved |
| Doc A ↔ Doc C | [N] | [ ] resolved |
| Doc B ↔ Doc C | [N] | [ ] resolved |

### Contradiction Details

#### Contradiction 1
- **Doc A, Section X:** "[verbatim quote]"
- **Doc B, Section Y:** "[verbatim quote]"
- **Type:** number / term / promise-disclosure / scope / process / vague-xref
- **Resolution:** [what was changed and where]

#### Contradiction 2
...

### Promise-Disclosure Completeness

Items extracted from each artifact, diffed for gaps:

#### Data Collection Points
| Data point | Mentioned in | Missing from | Status |
|-----------|-------------|-------------|--------|
| [e.g., hardware ID] | TOS Section 8 | Privacy Policy | [ ] fixed |
| [e.g., synthetic email] | Auth code | Privacy Policy | [ ] fixed |

#### Enforcement Actions
| Action | Authorized in | Disclosed in | Status |
|--------|-------------|-------------|--------|
| [e.g., ban sharing] | TOS Section 8.5 | Privacy Policy: NO | [ ] fixed |
| [e.g., hardware ban] | AUP Section 3 | Privacy Policy: NO | [ ] fixed |

#### Third-Party Sharing
| Recipient | Mentioned in | Disclosed in | Status |
|-----------|-------------|-------------|--------|
| [e.g., "affiliated platforms"] | TOS | Privacy Policy: NO | [ ] fixed |

#### User-Facing Promises
| Promise | Doc A says | Doc B says | Consistent? |
|---------|-----------|-----------|-------------|
| [e.g., notice period] | 30 days | 14 days | NO — [ ] fixed |
| [e.g., amendment process] | clickwrap | continued use | NO — [ ] fixed |

### Vague Reference Check

| Reference | In Doc | Points to | Actually exists? |
|-----------|--------|----------|-----------------|
| "as described in the Privacy Policy" | TOS | Privacy Policy Section X | [ ] yes / [ ] no |

---

## Audit Result

- [ ] Zero contradictions remaining
- [ ] All promise-disclosure gaps closed
- [ ] All vague references point to real content
- [ ] Number consistency verified (dates, periods, limits)
- [ ] Term consistency verified (same concept = same name everywhere)

**GATE: Do not proceed to codebase sweep until all boxes are checked.**
