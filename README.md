# mobile-center-stack

A Claude Code skill for client websites: under 1024px (phones and tablets) everything is centre-aligned and in a single column; desktop keeps its layout.

It covers the layout rule, the mobile hero (photo on top, text below), the overlap trap with hanging images, how to word the rule for GHL AI Studio, and how to audit a preview at 375px and 768px.

## Install

Copy the `mobile-center-stack` folder into your skills folder:

- Personal (all projects): `~/.claude/skills/mobile-center-stack/`
- One project: `<project>/.claude/skills/mobile-center-stack/`

```bash
git clone https://github.com/zairenadelawork/mobile-center-stack.git
cp -r mobile-center-stack/mobile-center-stack ~/.claude/skills/
```

Claude Code picks it up automatically; it triggers on requests like "make it mobile optimised", "tablet view", "center aligned" or "single column".

The skill itself is in [mobile-center-stack/SKILL.md](mobile-center-stack/SKILL.md).
