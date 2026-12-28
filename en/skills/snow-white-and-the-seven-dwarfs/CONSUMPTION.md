# How much the skill costs

_Measured on version 1.21.1 (28 December 2026). Characters are counted on the files; tokens are an
**estimate** (in English roughly one token per 3.5–4 characters), not a measurement. For an exact
figure, run `/context` in Claude Code before and after «ACTIVATE the dwarves»._

## At a glance

| When | What enters the context | Tokens (estimate) |
|---|---|---|
| The skill is installed but you are not using it | Only its description (976 characters) | 240–280 per conversation |
| You say «ACTIVATE the dwarves» | `SKILL.md` (19,718 characters) | 4,900–5,600 |
| First time on a project | + `rules/memory.md` and the template `CLAUDE-dwarfs-project.md` | + 3,200–3,700 |
| A dwarf starts (Claude Code, real agents) | Its card, **in the dwarf's own context**, not the main one | 1,600–3,600 per dwarf |
| In a chat without agents (claude.ai) | The cards of the dwarves SNOW WHITE plays | 1,600–3,600 per card |

Before 1.16.0, `SKILL.md` was 30,215 characters (7,500–8,600 tokens): the core is now about a third lighter.

## The layered skill

`SKILL.md` keeps only the core: start-up, roles, modes, chain of checks, tiers, honesty rules, brief and
report. The rest lives in files that are read **only when needed**:

| File | Characters | Tokens (estimate) | Who reads it, and when |
|---|---:|---:|---|
| `rules/dwarves-skills.md` | 6,961 | 1,700–2,000 | SNEEZY every time he runs; SNOW WHITE when she writes a brief |
| `rules/sneezy-skills.md` | 5,404 | 1,400–1,500 | SNEEZY only, only when needed: skills off the list and their conditions |
| `rules/memory.md` | 8,157 | 2,000–2,300 | SNOW WHITE the first time on a project and before a handoff |
| `rules/other-uses.md` | 3,231 | 810–920 | Beyond code, «dwarves in person», new project |
| `rules/on-watch.md` | 6,932 | 1,700–2,000 | Only in the «on watch» rounds |
| `rules/karpathy.md` | 2,374 | 590–680 | HAPPY always; SNOW WHITE when she writes a plan |
| `rules/clear-writing.md` | 1,632 | 410–470 | DOC always |
| `rules/certainty.md` | 1,661 | 420–470 | Whenever a certainty grade is given |
| `rules/hats/` (one file per dwarf) | 2,130–2,731 each | 530–780 each | Only in decision mode: each dwarf reads their own |
| `templates/` (brief, reports, handoff) | 1,109–1,686 each | 280–480 each | When that document is written |

## The dwarves' cards

| Card | Characters | Tokens (estimate) |
|---|---:|---:|
| SNOW WHITE | 8,506 | 2,100–2,400 |
| SLEEPY | 8,877 | 2,200–2,500 |
| DOPEY | 6,409 | 1,600–1,800 |
| HAPPY | 6,931 | 1,700–2,000 |
| GRUMPY | 7,793 | 1,900–2,200 |
| DOC | 9,866 | 2,500–2,800 |
| BASHFUL | 12,094 | 3,000–3,500 |
| SNEEZY | 12,768 | 3,200–3,600 |

With real agents (Claude Code) each card stays in its dwarf's context, together with the card's
preloaded skills; only the report comes back to the main context.

## `dwarves-tools` (recommended)

It is not preloaded. When a dwarf opens it, `SKILL.md` comes in (6,185 characters, 1,500–1,800 tokens),
then **only the file of the tool it needs**: 4,997 to 21,859 characters (1,200–6,200 tokens).

## How to spend less

1. **Launch only the dwarves you need.** Each extra dwarf is one more card, and one more report to read.
2. **Pick the right tier.** The light tier runs fewer checks and fewer reports; keep the full tier for where the damage justifies it.
3. **Read the memory files only in part.** STATUS, LOG and DECISIONS grow: read the header and what bears on the job, not the whole file (§9.1). After a few weeks they are the heaviest item.
4. **Uninstall the skills you do not use.** Every installed skill costs its description in every conversation, even when it never runs.
