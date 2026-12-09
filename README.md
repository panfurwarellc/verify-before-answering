# Verify Before Answering

**Your AI agent just told you "yes, it's done" — and it never checked. This skill makes that impossible.**

`verify-before-answering` is a single agent skill with one hard rule: **no question about the state of anything gets answered from memory.** Before the agent speaks, it looks the fact up — against the written record *and* the live source — in the same turn. Then it answers from what the sources show.

That's the whole skill. It fits in one file, drops into any skills-compatible agent (Claude Code, Codex, Cursor, and others), and it eliminates the single most expensive failure mode in agent-assisted work.

## The incident pattern

Every operator who runs agents long enough lives some version of this week:

- The agent says the upgrade is still pending. It completed two days ago — in another session. The operator redoes finished work.
- The agent describes a file's format from what its source "usually produces." The pipeline had been reconfigured; the file is something else entirely, and three conclusions built on the assumption collapse.
- The agent confirms a scheduled job "ran fine" because an output file exists. The file is zero bytes and three weeks old.
- The operator asks about a decision made last month. The agent answers from this conversation — where the decision was never mentioned — instead of from the record, where it was written down.

None of these are reasoning failures. The agent *could* have checked every one of them in seconds. It just didn't, because answering from context is faster and *feels* like knowing.

Context is a lossy compression. Summaries drop things. Memory goes stale the moment it's written. Category knowledge describes a population, not the file in front of you. A confident answer built on any of that is — from the operator's side of the table — indistinguishable from a lie. Do it twice and every answer after it, including the true ones, gets doubted.

This skill replaces the judgment call with a reflex: **look it up, this turn, every time.**

## What the skill enforces

- **Same-turn lookup, always** — the record and the live source, before any state answer.
- **The lookup wins** — when sources and conversation context disagree, context loses.
- **No category inference** — "usually X" is not evidence about *this* file, *this* account, *this* run.
- **Verify before building** — if the next three steps depend on a fact, the fact gets checked first.
- **Honest failure** — if a check is impossible, the agent says exactly what it couldn't verify instead of filling the gap with a guess.

The full playbook — procedure, worked examples, and the failure modes it prevents — is in [SKILL.md](SKILL.md).

## Install

Copy the skill into your agent's skills folder:

```bash
git clone https://github.com/panfurwarellc/verify-before-answering.git

# Claude Code (project-level)
cp -r verify-before-answering your-project/.claude/skills/

# Claude Code (user-level)
cp -r verify-before-answering ~/.claude/skills/
```

For Codex, Cursor, and other skills-compatible tools, copy the repo folder into the skills directory your tool reads from — the skill is a single self-contained `SKILL.md`.

## Use

Skills load by name and description. Once installed, your agent picks the playbook up whenever a state question matches — or invoke it directly by name (for example, `/verify-before-answering`). Read [SKILL.md](SKILL.md) before adopting it: the rule is short, but the worked examples are where it earns its keep.

## The full pack

This skill is one of eight operating playbooks in **[Solo Operator Skills](https://github.com/panfurwarellc/solo-operator-skills)** — the rules a one-person company running on AI agents actually operates by: whole-package shipping, fix-it-on-the-spot, the three-tries rule, API-first operations, and more. If this one saves you from a single confident wrong answer, the pack is worth the clone.

## License

MIT — see [LICENSE](LICENSE). © 2026 PanfurWare LLC.

---

*Built by PanfurWare LLC — a one-person company run with AI agents.*
