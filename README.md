# CRM Data Cleanup

One-off, reversible CRM cleanup for Malaysian teams: merge duplicates, standardise values, fix ownership gaps, with a human-approved change log.

## What it does

A CRM edited by several people fills with duplicates, inconsistent names, dead owners, and blank
lifecycle fields. Reports then disagree with reality, scoring learns from noise, and routing
duplicates accounts. This skill performs a **one-off, retrospective repair**: it finds duplicate
clusters, standardises values, fixes ownership gaps, and produces a reversible change log a human
approves — a governed migration, not a silent bulk delete.

## When to use

**Use when:**
- Two or more records clearly represent the same company or person.
- Field values are inconsistent ("Sdn Bhd", "S/B", "Sdn. Bhd." in one column).
- Lifecycle stage, owner, or source is blank across many records.
- A fresh import created noise before scoring or routing is switched on.

**Do not use when:**
- The user wants an ongoing stale-record audit. Use `pipeline-hygiene-review`.
- The user wants a call summary written into a record. Use `call-notes-to-crm`.
- The user wants scraped emails or phone numbers appended. Stop; that needs a lawful basis.
- The user wants to delete records without an export. Refuse; offer backup-then-archive.

Trigger phrases: "clean up our CRM", "too many duplicates", "fix our company names",
"merge these contacts".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/crm-data-cleanup` | `.claude/skills/crm-data-cleanup` |
| OpenAI Codex | `~/.agents/skills/crm-data-cleanup` | `.agents/skills/crm-data-cleanup` |
| OpenCode | `~/.config/opencode/skills/crm-data-cleanup` | `.opencode/skills/crm-data-cleanup` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/crm-data-cleanup.git ~/.claude/skills/crm-data-cleanup
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/crm-data-cleanup.git ~/.agents/skills/crm-data-cleanup
```

Older Codex builds read `~/.codex/skills/crm-data-cleanup` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/crm-data-cleanup.git ~/.config/opencode/skills/crm-data-cleanup
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

A cleanup pack with labelled sections:

```
## Cleanup Summary
## Duplicate Clusters
## Field Standard
## Merge & Edit Plan
## Change Log
## Do-Not-Touch
## Rollback
## Next Step
```

Worked example (fictional, illustrative): **Selasih Digital Sdn Bhd**, a fictional Klang Valley
software house, exports its companies after two webinar imports.

| Cluster | Records | Shared signal | Proposed action | Confidence |
|---|---|---|---|---|
| Selasih Digital variants | 3 | same domain and phone | merge into richest, keep owner | high |
| Two "Aroma" companies | 2 | same name, different states | do not merge; different entities | low |

The field standard maps "S/B", "Sdn. Bhd.", and "SDN BHD" to "Sdn Bhd"; the change log lists
each merge with before/after values and the approving person.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 95.8) on 2026-12-06.

## Regional notes

Malaysia-first: use Malaysian states, "Sdn Bhd" conventions, and SSM registration numbers where
available. Currency is RM; do not assume Singapore entity types or phone formats.

PDPA: minimise personal data, process only what the cleanup needs, and do not export sensitive
personal data. Never enrich records without a lawful basis. Do not move client personal data
into a third-party model; redact identifiers first.

**Portability notes (SEA):** entity suffixes, registries, and data-protection law change by
country; keep the method and swap local references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
