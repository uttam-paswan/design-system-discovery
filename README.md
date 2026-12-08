# Design System Discovery

A skill that interviews you **before** you build a design system, then writes a brief for you to approve. It settles the decisions that are cheap to change on paper and expensive to change once tokens and components exist.

## What it covers

1. Purpose and audience
2. Visual identity
3. Platform and layout
4. Token architecture
5. Component scope
6. Interactive states
7. Accessibility
8. Release and ownership
9. Process

It recommends a default for most choices, skips what doesn't apply to you, and lets you say "you decide". You end up with a **Design System Brief** that lists your decisions, the assumed defaults and any open questions.

It handles discovery only. It does not build the design system.

## Install

**Claude Code**, for all your projects:

```bash
git clone https://github.com/uttam-paswan/design-system-discovery.git ~/.claude/skills/design-system-discovery
```

To use it in one project only, clone into `.claude/skills/design-system-discovery` inside that project.

**Claude app:** put `SKILL.md` in a folder named `design-system-discovery`, zip the folder, and upload it as a skill. Availability depends on your plan and organization settings.

**Other AI tools:** attach `SKILL.md` to your chat, or paste it in as instructions.

## Use

Start with something like:

> I want to create a design system for my product. Run discovery first.

## Make it yours

The defaults (such as two token tiers, WCAG AA and 375 / 768 / 1440 breakpoints) are starting points. Edit `SKILL.md` to match how you or your team work.

## License

[MIT](LICENSE)
