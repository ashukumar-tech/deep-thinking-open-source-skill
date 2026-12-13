# Deep Thinking Open-Source Skill (`deep-thinking-open-source-skill`)

Forces structured reasoning, codebase-first verification, and anti-hallucination discipline for fast AI models and agentic coding workflows (Antigravity, Claude Code, Cursor, Codex, etc.) across open-source repositories.

## What It Enforces
1. **Think-First Analysis:** Problem & constraints, files & facts to check, failure modes/edge cases, and exact verification plan before editing.
2. **Truth-First & Anti-Bluff Rules:** Never invent numbers, test passes, file paths, or deployment outcomes.
3. **Clean Implementation & Proof:** Minimal, well-typed changes verified with real commands.

## How to Use

### Antigravity / Agents Skills
Copy `SKILL.md` into your global skills directory:
```bash
mkdir -p ~/.agents/skills/deep-thinking-open-source-skill
cp SKILL.md ~/.agents/skills/deep-thinking-open-source-skill/SKILL.md
```

### Claude Code / Cursor / Any Repo
Drop `SKILL.md` into your repository root (or reference it from `AGENTS.md` / `CLAUDE.md`).
