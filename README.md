# Skills

Claude skills by Tomas Jurka.

## jigx-wireframe

Turns an idea or brief into a clickable Jigx mobile mockup on a Claude Design canvas, built from the real Jigx components and limited to what `@jigx/core-sdk` can build.

### Install (Claude Code)

```
npx skills add "TomJurka/skills" --skill jigx-wireframe --agent claude-code --global --yes
```

Restart Claude Code, then type `/jigx-wireframe` followed by one or two sentences describing the screen or flow. Run the same command again to update.

### Before first use

- You need access to the Jigx Mobile design system artifact: https://claude.ai/artifact/93CbsFDKsspJmf4FcthJAC. Ask Tomas if it does not open. It is shared inside Jigx only.
- The skill builds on a Claude Design canvas. If your session cannot create one, use it in the regular Claude chat instead (upload `skills/jigx-wireframe/SKILL.md` as a skill there).
- Optional: read access to `jigx-com/jigx-sdk` for the SDK check.

### What to expect

1. A screen list, a component map and questions. Answer them, or say "continue with your assumptions".
2. A clickable canvas: each screen clean and annotated, with open decisions listed.
3. One approval prompt when the canvas is published.

The mockup is checked in Claude's workspace, not on a device. Use made-up data only.
