# AI Agent Standardisation

**Source:** [How I Use AI – Integralist](https://www.integralist.co.uk/posts/how-i-use-ai/#standardisation)

## 1. What Is AI Agent Standardisation?

AI agent standardisation is the practice of creating consistent instructions, workflows, rules, and skills that can be reused across different AI coding agents.

- Different AI tools have different interfaces, features, and configuration systems.
- Instead of building workflows around one specific AI tool, standardise the underlying instructions.
- This makes it easier to switch between AI tools without rebuilding your entire workflow.

**Main idea:** Standardise the instructions and workflows, not the AI tool itself.

## 2. Why Is Standardisation Important?

Popular AI coding agents include:
- Claude Code
- GitHub Copilot
- Gemini CLI
- OpenCode
- Pi

Without standardisation:
- Instructions may need to be rewritten for different tools.
- Workflows become dependent on a particular AI platform.
- Maintaining multiple sets of instructions becomes difficult.
- Different agents may follow inconsistent coding standards.

With standardisation:
- Instructions can be reused across different AI tools.
- Coding conventions remain consistent.
- Workflows become easier to maintain.
- Switching between AI tools becomes easier.

## 3. Agent Skills

**Agent Skills** provide a standardised way of defining reusable instructions and workflows for AI agents.

A skill is essentially a collection of instructions that tells an AI agent how to perform a particular task.

Examples:
- Code review
- Writing documentation
- Debugging
- Database management
- Testing
- Project planning

Skills can contain:
- Instructions explaining how to perform a task.
- Supporting documentation.
- Scripts and resources.
- Rules and conventions the agent must follow.

The benefit is that the same skill can be reused across compatible AI agents rather than recreated for each platform.

## 4. Example: Standardised Project Structure

A repository can separate shared instructions from individual AI tool configurations.

```text
.agents/
├── AGENTS.md
└── skills/
    └── shared/

.claude/
├── CLAUDE.md
├── rules/
└── skills -> ../.agents/skills

.pi/
└── agent/
    └── settings.json
```

**Understanding the structure:**

| File / Directory | Purpose |
|---|---|
| `.agents/` | Stores shared AI instructions and configurations. |
| `AGENTS.md` | Contains general operational rules for AI agents. |
| `skills/` | Stores reusable AI skills. |
| `.claude/` | Contains Claude Code-specific configuration. |
| `CLAUDE.md` | Provides Claude Code with project instructions. |
| `.pi/` | Contains Pi-specific configuration. |

The important distinction is that the actual skills are stored centrally, while individual AI tools access them through their own configuration systems.

This avoids maintaining duplicate instructions.

## 5. Standardising Instructions and Rules

Some important practices when creating AI agent instructions:

- **Keep instructions concise:** Avoid unnecessary explanations and overly complicated instructions.
- **Use shared conventions:** Store common instructions in one location so multiple skills can reference them.
- **Avoid tool-specific dependencies:** Keep core instructions independent of a particular AI platform.
- **Use clear descriptions:** Skills should have clear descriptions so agents know when they should be activated.
- **Control permissions:** Restrict AI agents to approved tools and operations instead of giving them unrestricted access.

## 6. Key Takeaways

- AI agent standardisation makes workflows portable between different AI tools.
- Shared instructions reduce duplication and maintenance.
- Agent Skills allow reusable task-specific instructions.
- Project-level instructions help maintain consistent behaviour across agents.
- Tool-specific configuration should act as a bridge to shared instructions rather than duplicating them.

**Overall takeaway:** Build AI workflows that are independent of any single AI provider. This makes your development environment more flexible, maintainable, and consistent.