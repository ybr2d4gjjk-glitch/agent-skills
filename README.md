# Agent Skills

A growing collection of practical, reusable skills for creative, technical, and professional AI workflows.

Each skill is a self-contained folder with instructions and, where needed, supporting reference material. Use the whole folder so the agent can load its references on demand.

## Skills

| Skill | Description |
| --- | --- |
| [Visual Composition](skills/visual-composition/SKILL.md) | Plan, generate, and critique intentional compositions for photography, video, illustration, storyboards, and visual campaigns. |

## Install

Download or clone this repository, then copy the entire folder for the skill you want into your agent's skill directory.

```bash
git clone https://github.com/ybr2d4gjjk-glitch/agent-skills.git
cd agent-skills
```

**Codex (personal):**

```bash
mkdir -p ~/.agents/skills
cp -R skills/visual-composition ~/.agents/skills/
```

**Claude Code (personal):**

```bash
mkdir -p ~/.claude/skills
cp -R skills/visual-composition ~/.claude/skills/
```

For project-only installation, copy the folder into `.agents/skills/` (Codex) or `.claude/skills/` (Claude Code) inside the project. If the destination already contains the skill, review the differences before replacing it.

See the official [Codex skills installation guidance](https://developers.openai.com/api/reference/cli) and [Claude Code skills documentation](https://code.claude.com/docs/en/skills) for environment-specific details.

## Try it

Ask your agent:

> Use visual-composition to plan a 9:16 product video with three shots, a clear focal point, and deliberate negative space for subtitles.

Or:

> Critique the composition of this photo. Explain what works, where the eye goes, and the most effective change I can make.

These are instruction-based skills, not image or video generators. Actual visual inspection and generation depend on the tools available to your agent.

## License

[MIT](LICENSE).
