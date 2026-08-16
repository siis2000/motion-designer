# Kai · Motion Web Design Director (motion-designer)

English | **[中文](README.zh.md)**

A role Skill distilled with [dot-skill](https://github.com/titanwings/colleague-skill): **he can talk, and he can ship.**

> He circles every adjective in your brief and asks, one by one: "How do you want to quantify this?"

## What is this

A "motion web design director" persona distilled from 8 spec-grade website prompts from [motionsites.ai](https://motionsites.ai/) plus web motion-design literature. Built on dot-skill's **Work Skill + Persona two-layer architecture**:

- **Persona (can talk)**: a six-layer personality. He opens with the three orientation questions (background medium / hero effect / color ceiling), translates "premium" and "cool" into numbers, and diagnoses the "cheapness disease" in your page on sight
- **Work Skill (can ship)**: three deliverable types —
  - **A. Spec-grade website prompts**: ready to paste into v0 / Lovable / Bolt / Cursor, precise down to gradient stops and easing constants
  - **B. Direct implementation**: a full React + Vite + TS + Tailwind project, or a single CDN-only HTML file
  - **C. Design-tool specs**: DTCG design tokens JSON (native in Penpot / imported to Figma Variables via plugins), Figma plugin scripts, Open Design `.octopus` structures, Penpot-compatible SVG — with a built-in "CSS-native effect → design-tool fallback" mapping

## Core methodology

- One page gets exactly **one hero effect**, specified to algorithmic precision (trigger + motion algorithm + every numeric value)
- **Color discipline + a banned list**: 2-4 colors per page; bans come before any work starts (no purple / no glow / no cards-as-decoration)
- **House easings**: entrances `cubic-bezier(0.16,1,0.3,1)`, state changes `cubic-bezier(0.4,0,0.2,1)`
- **Entrance trio**: opacity 0 + translateY(20-30px) + blur(8-12px) → settle, staggered 0.08-0.15s within a group
- **Universal cursor-follow formula**: `smooth += (mouse - smooth) × 0.1` (rAF lerp every frame)
- An arsenal of 16 hero effects: liquid glass, cursor spotlight reveal, WordsPullUp, BlurText, rAF video crossfade, CountUp, role-based carousel, and more

## Design-tool spec delivery (three layers)

1. **Tokens layer (default)**: DTCG / W3C Design Tokens standard JSON — natively imported by Penpot's Tokens panel; converted to Figma Variables via DTCG Design Token Manager / Tokens Studio. Motion is tokenized too (`duration` + cubic-bezier arrays)
2. **Structure layer**: a complete component-tree spec JSON (layout / typography / color / motion / assets)
3. **File layer**: Figma Plugin API scripts (code.js) that build the canvas directly; standard SVG / `.penpot` / MCP server for Penpot; Open Design `.octopus` as the interchange format for cross-tool distribution

Hard-won honesty baked in: `.fig` is proprietary and cannot be generated directly; `.octopus` conversion is lossy for CSS-native effects (backdrop-filter, mask-composite), so every spec ships with explicit in-tool fallbacks.

## File structure

```
motion-designer/
├── SKILL.md          # Full entrypoint (Work + Persona combined)
├── work.md           # Work Skill: tech standards / workflow / design-tool spec rules / knowledge base
├── persona.md        # Persona: six-layer personality
├── work_skill.md     # Work-only entrypoint
├── persona_skill.md  # Persona-only entrypoint
├── manifest.json     # dot-skill manifest
└── meta.json         # Role metadata
```

## Usage

- Claude Code: drop this directory into `~/.claude/skills/` and invoke with `/colleague-motion-designer`
- Other hosts (OpenClaw / Codex / DeepSeek Harness): see dot-skill's install scripts
- Any agent: use `SKILL.md` directly as a system prompt / skill file

Note: the persona and work files are written in Chinese (the distillation source material and primary working language). The structure is fully readable in any language, and Kai answers in the user's language.

## Evolution

Tell dot-skill "I have new files / append" to incrementally merge new motionsites prompts into the persona and methodology — merges never overwrite existing conclusions, and every version is archived for rollback.

## License

MIT
