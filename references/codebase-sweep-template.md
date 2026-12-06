# Codebase Alignment Sweep Template

Use after cross-reference audit. Catches mismatches between skill output claims and actual code.

---

## Codebase Sweep: [Skill Name]

**Claim categories swept:** [N]
**Grep agents dispatched:** [N]
**Undisclosed items found:** [N]
**Phantom claims found:** [N]

---

### Sweep Plan

For each category of claim the skill output makes about the codebase:

| # | Claim category | Grep patterns | Glob patterns | Agent assigned |
|---|---------------|---------------|---------------|----------------|
| 1 | Cookies | `cookie`, `setCookie`, `Set-Cookie`, `__cf`, `document.cookie` | `**/*.ts`, `**/*.js` | Agent 1 |
| 2 | localStorage | `localStorage.setItem`, `localStorage.getItem`, `localStorage` | `**/*.ts`, `**/*.tsx` | Agent 2 |
| 3 | User data collection | `email`, `@`, `userId`, `username`, `hardwareId`, `fingerprint` | `**/*.ts` | Agent 3 |
| 4 | Third-party services | domain names, SDK imports, fetch URLs | `**/*.ts`, `**/*.json` | Agent 4 |
| 5 | Auth/session | `session`, `token`, `jwt`, `auth`, `sign-in`, `login` | `**/*.ts` | Agent 5 |
| 6 | Generated/synthetic data | `@fake`, `@local`, `@synthetic`, `noreply`, `generated`, `placeholder` | `**/*.ts` | Agent 6 |
| 7 | Feature routes | route definitions, page exports | `**/app/**`, `**/routes/**` | Agent 7 |
| 8 | Config/env | `process.env`, `c.env`, `.dev.vars`, `wrangler` | `**/*.ts`, `**/*.toml` | Agent 8 |

### Agent Prompt (copy-paste per category)

```markdown
Exhaustively search the codebase for ALL instances of [CATEGORY].

Run ALL of these grep patterns — do not stop after finding some matches:
- [pattern 1]
- [pattern 2]
- [pattern 3]

Also glob for: [file patterns]

Return a COMPLETE inventory:
- file:line — what it does (one line each)
- Do NOT summarize or group. List EVERY match.
- Do NOT skip matches that seem "obvious" or "standard"

This is an exhaustive audit. Missing even one match is a failure.
Research only. Do NOT make changes.
```

### Delta Report

#### Undisclosed (in code, NOT in skill output)

| Item | Found in | Category | Status |
|------|---------|----------|--------|
| `app-region` in localStorage | `src/store.ts:42` | localStorage | [ ] added to output |
| `@steam.local` synthetic email | `api/auth/steam.ts:18` | Generated data | [ ] added to output |

#### Phantom Claims (in skill output, NOT in code)

| Claim | Claimed in | Grep result | Status |
|-------|-----------|-------------|--------|
| "users may optionally provide email" | Privacy Policy | Email is auto-generated, never user-provided | [ ] corrected |

#### Behavior Mismatches (code does something different than described)

| Skill says | Code actually does | Location | Status |
|-----------|-------------------|----------|--------|
| "cookie listed in table" | Cookie mentioned in prose but not in table | Doc Section 5 | [ ] fixed |

---

## Sweep Result

- [ ] All code-collected data points disclosed in output
- [ ] All output claims verified against actual code
- [ ] No phantom claims remaining
- [ ] Generated/synthetic data explicitly disclosed
- [ ] Third-party service inventory matches code imports
- [ ] Feature list matches actual routes/capabilities

**GATE: Do not proceed to verification until all boxes are checked.**
